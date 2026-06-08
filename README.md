# CS2031 DBP — Backend Semana 12

API REST de referencia para el laboratorio de la semana 12 del curso **Desarrollo Basado en Plataformas (CS2031)** — UTEC, ciclo 2026-1.

Este backend **ya está completamente implementado**. El objetivo del lab es conectarlo con una aplicación móvil React Native + Expo; los estudiantes no necesitan modificar este proyecto.

---

## Stack

| Tecnología | Versión |
|------------|---------|
| Java | 21 |
| Spring Boot | 3.3.4 |
| Spring Data JPA | (incluido en Spring Boot) |
| Base de datos | H2 in-memory |

---

## Prerrequisitos

- JDK 21 instalado. Verificar con:
  ```bash
  java -version
  ```

---

## Cómo ejecutar

### 1. Clona el repositorio

```bash
git clone https://github.com/CS2031-DBP/cs2031-2026-1-week12-backend.git
cd cs2031-2026-1-week12-backend
```

### 2. Inicia el servidor

```bash
./mvnw spring-boot:run
```

El servidor queda disponible en `http://localhost:8080`.

### 3. Verifica que funciona

Abre en tu navegador o con `curl`:

```bash
curl http://localhost:8080/student
```

Deberías recibir un JSON con la lista de estudiantes semilla.

La consola H2 (para inspeccionar la base de datos en el navegador) está en:
`http://localhost:8080/h2-console`

Parámetros de conexión para H2 Console:
- **JDBC URL:** `jdbc:h2:mem:labdb`
- **User:** `sa`
- **Password:** *(vacío)*

> La base de datos es in-memory: los datos se pierden al detener el servidor y se recrean automáticamente al volver a arrancar.

---

## Estructura del proyecto

```
src/main/java/lab/week11/backend/
├── student/
│   ├── domain/          Student.java, StudentService.java
│   ├── application/     StudentController.java
│   ├── infrastructure/  StudentRepository.java
│   └── exception/       NotFoundException.java
├── course/
│   ├── domain/          Course.java, CourseService.java
│   ├── application/     CourseController.java
│   ├── infrastructure/  CourseRepository.java
│   └── exception/       CourseNotFoundException.java
├── auth/                AuthController.java, RegisterRequest.java, AuthResponse.java
├── config/              CorsConfig.java
├── DataInitializer.java
├── GlobalHandleExceptions.java
└── LabWeek11BackendApplication.java
```

| Package | Responsabilidad |
|---------|----------------|
| `student` | Entidad `Student` con sus campos y relación ManyToMany con `Course`; CRUD completo y lógica de matrícula |
| `course` | Entidad `Course` (nombre, descripción, créditos); CRUD completo |
| `auth` | Endpoint de registro de nuevos estudiantes |
| `config` | Configuración de CORS |

---

## Datos semilla

Al arrancar, `DataInitializer` inserta automáticamente los siguientes registros:

### Cursos

| id | Nombre | Descripción | Créditos |
|----|--------|-------------|----------|
| 1 | Desarrollo Basado en Plataformas | Curso de desarrollo full-stack con Spring Boot y React | 4 |
| 2 | Algoritmos y Estructuras de Datos | Fundamentos de algoritmia y estructuras de datos | 4 |
| 3 | Bases de Datos | Diseño y gestión de bases de datos relacionales | 3 |

### Estudiantes

| id | Nombre | Email | Teléfono | Edad | Cursos matriculados |
|----|--------|-------|----------|------|---------------------|
| 1 | Ana García | ana.garcia@utec.edu.pe | 987654321 | 20 | DBP, AED |
| 2 | Carlos López | carlos.lopez@utec.edu.pe | 912345678 | 21 | DBP, Bases de Datos |
| 3 | Lucía Martínez | lucia.martinez@utec.edu.pe | 998877665 | 19 | *(ninguno)* |

---

## Endpoints

### Estudiantes (`/student`)

| Método | URL | Descripción | Body (JSON) |
|--------|-----|-------------|-------------|
| `GET` | `/student` | Listar todos los estudiantes | — |
| `GET` | `/student/{id}` | Obtener un estudiante por id | — |
| `POST` | `/student` | Crear un estudiante | Ver abajo |
| `PUT` | `/student/{id}` | Actualizar un estudiante (reemplaza todos los campos) | Ver abajo |
| `DELETE` | `/student/{id}` | Eliminar un estudiante | — |
| `GET` | `/student/{id}/courses` | Listar los cursos de un estudiante | — |
| `POST` | `/student/{studentId}/enroll/{courseId}` | Matricular estudiante en un curso | — |
| `DELETE` | `/student/{studentId}/enroll/{courseId}` | Desmatricular estudiante de un curso | — |

**Body para `POST /student` y `PUT /student/{id}`:**

```json
{
  "firstname": "Ana",
  "lastname": "García",
  "email": "ana.garcia@utec.edu.pe",
  "phone": "987654321",
  "age": 20,
  "description": "Estudiante de ingeniería de software",
  "password": "pass123"
}
```

> Los endpoints `POST` retornan **201 Created** con el recurso creado en el body y la URL en el header `Location`.

---

### Cursos (`/course`)

| Método | URL | Descripción | Body (JSON) |
|--------|-----|-------------|-------------|
| `GET` | `/course` | Listar todos los cursos | — |
| `GET` | `/course/{id}` | Obtener un curso por id | — |
| `POST` | `/course` | Crear un curso | Ver abajo |
| `PUT` | `/course/{id}` | Actualizar un curso | Ver abajo |
| `DELETE` | `/course/{id}` | Eliminar un curso | — |

**Body para `POST /course` y `PUT /course/{id}`:**

```json
{
  "name": "Desarrollo Basado en Plataformas",
  "description": "Curso de desarrollo full-stack con Spring Boot y React",
  "credits": 4
}
```

> Los endpoints `POST` retornan **201 Created** con el recurso creado en el body y la URL en el header `Location`.

---

### Autenticación (`/auth`)

| Método | URL | Descripción | Body (JSON) |
|--------|-----|-------------|-------------|
| `POST` | `/auth/register` | Registrar un nuevo estudiante | Ver abajo |

**Body para `POST /auth/register`:**

```json
{
  "firstname": "Lucía",
  "lastname": "Martínez",
  "email": "lucia.martinez@utec.edu.pe",
  "phone": "998877665",
  "age": 19,
  "description": "Estudiante de primer año",
  "password": "pass789"
}
```

**Respuesta:**

```json
{
  "token": "registered-lucia.martinez@utec.edu.pe"
}
```

---

## CORS

El backend acepta peticiones desde **cualquier origen** (`*`) con los métodos `GET`, `POST`, `PUT`, `DELETE` y `OPTIONS`. Esto permite conectarlo desde aplicaciones móviles (React Native / Expo) sin configuración adicional.

> **Nota:** El campo `password` se incluye en las respuestas JSON. Esto es intencional para simplificar el lab; en una aplicación real se ocultaría con `@JsonIgnore`.

---

## Uso desde React Native / Expo

### URLs según el entorno

- **Emulador Android (Android Studio/Genymotion):** `http://10.0.2.2:8080`
  - `10.0.2.2` es el alias que el emulador usa para conectar a `localhost` en tu máquina host
- **Emulador iOS (Xcode):** `http://localhost:8080` (funciona directamente)
- **Dispositivo real (Expo Go):** `http://192.168.X.X:8080` (reemplaza con tu IP local)
  - Obtén tu IP con `ipconfig` (Windows) o `ifconfig` (Mac/Linux)

En tu código de React Native:

```ts
// src/services/api.ts
const API_URL = 'http://10.0.2.2:8080'; // ajusta según tu entorno
const api = axios.create({ baseURL: API_URL });
```

---

## Propósito en el lab

Este repositorio es la **implementación de referencia** del backend. Los estudiantes:

1. Clonan este repositorio y lo ejecutan con `./mvnw spring-boot:run`.
2. Verifican que los datos semilla están disponibles: `GET http://localhost:8080/student`.
3. Implementan la **aplicación móvil React Native + Expo** en el repositorio [cs2031-2026-1-week12-lab](https://github.com/CS2031-DBP/cs2031-2026-1-week12-lab), conectándola a esta API.

**No es necesario modificar ningún archivo de este proyecto.**

---

## Desarrollo local con hot reload

Si necesitas cambiar el backend durante el lab:

1. Edita los archivos en `src/main/java`
2. El servidor se reinicia automáticamente gracias a Spring Boot DevTools
3. Vuelve a hacer la petición en tu app móvil

Los datos (en-memory) se pierden al reiniciar, pero se regeneran automáticamente desde `DataInitializer.java`.

---

## Inspeccionar la base de datos

Abre `http://localhost:8080/h2-console` en tu navegador:

- **JDBC URL:** `jdbc:h2:mem:labdb`
- **User:** `sa`
- **Password:** *(vacío)*

Desde aquí puedes ejecutar SQL queries para inspeccionar las tablas y datos.
