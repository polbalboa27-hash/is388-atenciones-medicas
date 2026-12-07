# Sistema de Gestión de Atenciones Médicas
Examen final IS-388 · UNSCH · 2026-II. API REST para programar, consultar, actualizar y eliminar atenciones médicas con tres perfiles de acceso. Incluye datos ficticios y una colección de verificación repetible.

## 1. Requisitos
JDK 25, Maven 3.9.x (verificado con 3.9.11) y PostgreSQL 16 para el perfil principal. Para la prueba en memoria basta Java y Maven. Comprueba que `java -version` y `mvn -version` indiquen JDK 25. Postman Desktop o Newman son clientes opcionales.

## 2. Arranque rápido en memoria (H2)
Desde el directorio que contiene pom.xml, en Bash:
```bash
export JWT_SECRET="$(openssl rand -base64 32)"
export SPRING_PROFILES_ACTIVE=h2
mvn clean package
java -jar target/clinica-1.0.0.jar
```
En Windows PowerShell:
```powershell
$key = New-Object byte[] 32
$rng = [System.Security.Cryptography.RandomNumberGenerator]::Create()
$rng.GetBytes($key)
$rng.Dispose()
$env:JWT_SECRET = [Convert]::ToBase64String($key)
$env:SPRING_PROFILES_ACTIVE = 'h2'
mvn clean package
java -jar target/clinica-1.0.0.jar
```
La aplicación escucha en http://127.0.0.1:8080. H2 se reinicia con cada proceso. Mantén abierta la consola del servidor mientras ejecutas las pruebas. Para detenerlo pulsa Ctrl+C. El JAR se compila desde los archivos fuente incluidos.

## 3. Arranque persistente (PostgreSQL)
Conéctate con psql como administrador del servidor PostgreSQL. Ejecuta en una base nueva:
```sql
CREATE ROLE atenciones LOGIN;
\password atenciones
CREATE DATABASE atenciones OWNER atenciones;
```
Establece una contraseña propia en el diálogo. Desde Bash, con el mismo JWT_SECRET del paso 2:
```bash
export SPRING_PROFILES_ACTIVE=postgres
export DB_URL=jdbc:postgresql://localhost:5432/atenciones
export DB_USER=atenciones
read -rsp 'Contraseña PostgreSQL: ' DB_PASSWORD
export DB_PASSWORD
java -jar target/clinica-1.0.0.jar
```
En PowerShell establece las variables con `$env:SPRING_PROFILES_ACTIVE='postgres'`, `$env:DB_URL='jdbc:postgresql://localhost:5432/atenciones'`, `$env:DB_USER='atenciones'` y `$env:DB_PASSWORD=[System.Net.NetworkCredential]::new('',(Read-Host -AsSecureString)).Password`. Ejecuta el mismo JAR. Flyway aplica V1 (esquema) y V2 (data.sql) una vez por base. Hibernate valida el resultado al iniciar. Usa una base dedicada a este laboratorio.

## 4. Arquitectura
El paquete base es com.unsch.atenciones. El controlador recibe records DTO y delega al servicio. La transacción abarca reglas de agenda, consulta o escritura JPA y conversión a la respuesta. Spring MVC serializa esta representación en JSON. Las claves BCrypt y las entidades de autenticación quedan dentro del servidor. La migración Java reside en db.migration, el paquete convencional de Flyway.

```mermaid
erDiagram
  PERSONA ||--o| USUARIO : identifica
  PERSONA ||--o| PACIENTE : registra
  PERSONA ||--o| EMPLEADO : registra
  EMPLEADO ||--o{ MEDICO_ESPECIALIDAD : ejerce
  ESPECIALIDAD ||--o{ MEDICO_ESPECIALIDAD : clasifica
  PACIENTE ||--o{ ATENCION : recibe
  EMPLEADO ||--o{ ATENCION : brinda
```

## 5. Credenciales de demostración
Las cinco cuentas de laboratorio usan la contraseña `Practica14!`. Los hashes BCrypt tienen sales individuales. El login requiere exactamente uno de los perfiles Paciente o Empleado activo y una Persona activa.

| Usuario | Rol | personaId | ID funcional |
|---|---|---:|---|
| admin | ADMIN | 1 | empleado 1 |
| medico | MEDICO | 2 | empleado 2 |
| medico2 | MEDICO | 3 | empleado 3 |
| paciente | PACIENTE | 4 | paciente 1 |
| paciente2 | PACIENTE | 5 | paciente 2 |

La semilla incorpora dos especialidades, tres asociaciones médico–especialidad y cuatro atenciones. Las fechas iniciales se calculan respecto del momento de la instalación. El perfil PostgreSQL conserva los cambios tras reiniciar.

## 6. Contrato de la API
Base de recursos: /api. Envía JSON y, tras el login, `Authorization: Bearer <token>`. El JWT firmado HS256 dura 900 segundos e incluye username, rol y personaId. El filtro contrasta los claims con el perfil activo en cada solicitud.

| Método y ruta | Acceso | Entrada / resultado |
|---|---|---|
| POST /api/auth/login | Público | usuario, contrasena → 200 con token, rol y expiraEnSegundos |
| GET /api/atenciones | ADMIN | page, size, sort → 200 página global |
| GET /api/atenciones/mias | PACIENTE | 200 página propia, identidad recuperada del contexto |
| POST /api/atenciones | ADMIN y MEDICO | DTO completo → 201, Location y recurso |
| PUT /api/atenciones/{id} | ADMIN y MEDICO | DTO completo → 200 |
| DELETE /api/atenciones/{id} | ADMIN | 204 sin cuerpo |
| GET /api/atenciones/buscar | ADMIN | inicio y fin ISO locales inclusivos → 200 página |
| GET /api/atenciones/medico/{medicoId} | ADMIN | estado obligatorio → 200 página |

Paginación desde cero. El tamaño por defecto de Spring Data es 20 y el máximo es 100. Se admite ordenar por id, fecha, estado y motivo. Ejemplo: `?page=0&size=5&sort=fecha,desc`. El servicio agrega id para desempatar. Los listados devuelven contenido, pagina, tamano, totalElementos y totalPaginas.

Ejemplo de alta. Usa una fecha futura de la agenda local en formato ISO sin huso y los identificadores de paciente y empleado:
```json
{"fecha":"2099-05-12T10:30:00","motivo":"Control de seguimiento","pacienteId":1,"medicoId":2,"estado":"PROGRAMADA"}
```
La fecha enviada en POST o PUT debe ser presente o futura. PUT reemplaza los datos del recurso completo. Estados válidos: PROGRAMADA, ATENDIDA, CANCELADA. Se reserva un único registro por médico e instante, incluso cuando está cancelado. La eliminación física libera el espacio. La versión JPA detecta colisiones entre escrituras simultáneas.

| Código | Interpretación |
|---|---|
| 400 | Cuerpo inválido, fecha pasada, rango invertido o criterio de orden desconocido |
| 401 | Credenciales inválidas o falta autenticación válida |
| 403 | Usuario autenticado sin permiso para la ruta |
| 404 | Atención, paciente o empleado solicitado inexistente |
| 409 | Turno duplicado, rol incompatible, perfil inactivo en la asignación o conflicto de escritura |

## 7. Pruebas con Postman
1. Importa postman_collection.json. En Variables establece baseUrl y deja jwtToken vacío.
2. Ejecuta la colección completa en su orden original con Collection Runner. Cada login guarda el nuevo token. Las pruebas de mutación generan una fecha futura y conservan el ID de la respuesta para el PUT y el DELETE.
3. Comprueba el estado HTTP y las aserciones. Las pruebas de error esperan deliberadamente 400, 401, 403, 404 o 409. Tras la limpieza quedan las cuatro filas de la semilla en una base recién creada.
4. Para una prueba manual, ejecuta el login del rol deseado antes de la petición. Los dos filtros y la agenda propia heredan el token de colección. Para ejecutar en consola:
```bash
npx --yes newman@6 run postman_collection.json
```

## 8. Entrega académica
Consulta docs/GIT.md para la secuencia de commits, docs/INFORME.md para el esquema de Classroom y docs/evidencias para las figuras y resultados. El informe Word desarrolla las decisiones y explica qué verifica cada prueba.

El paquete de entrega incluye un historial Git local. Para restaurarlo, desde la carpeta descomprimida ejecuta `git clone historial.bundle atenciones-git` y entra a `atenciones-git`. En esa copia, cambia el remoto con `git remote set-url origin https://github.com/TU_USUARIO/TU_REPOSITORIO.git` antes de publicar. La carpeta clinica/ permite trabajar directamente con los mismos archivos.
