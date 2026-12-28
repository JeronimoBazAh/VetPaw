# 🐾 VetPaw — Plataforma de Gestión Veterinaria

**VetPaw** es una aplicación web desarrollada como Trabajo Final de Graduación de Ingeniería en Software. Su objetivo es digitalizar y optimizar la gestión operativa de una clínica veterinaria, centralizando la administración de pacientes, propietarios, turnos y comunicaciones.

El sistema busca facilitar el trabajo del personal de la clínica, mejorar la organización de la información y ofrecer una gestión más eficiente de la atención veterinaria.

---

## 📌 Tabla de contenidos

- [Descripción del proyecto](#-descripción-del-proyecto)
- [Objetivos](#-objetivos)
- [Funcionalidades](#-funcionalidades-principales)
- [Tecnologías](#-tecnologías-utilizadas)
- [Arquitectura](#-arquitectura-del-proyecto)
- [Requisitos](#-requisitos-previos)
- [Instalación y configuración](#-instalación-y-configuración)
- [Ejecución](#-ejecución-de-la-aplicación)
- [Seguridad](#-seguridad)
- [Autor](#-autor)

---

## 📖 Descripción del proyecto

Las clínicas veterinarias necesitan administrar diferentes procesos relacionados con la atención de sus pacientes, como el registro de mascotas, la información de sus propietarios, la organización de turnos y el seguimiento de las comunicaciones.

VetPaw surge como una solución tecnológica para centralizar estos procesos mediante una aplicación web.

La plataforma permite gestionar la información desde una interfaz intuitiva, utilizando una arquitectura basada en Spring Boot para implementar la lógica de negocio y gestionar la persistencia de datos.

El proyecto integra herramientas del ecosistema Java para desarrollar una solución mantenible, segura y preparada para futuras ampliaciones.

## 🎯 Objetivos

- Digitalizar los procesos administrativos de una clínica veterinaria.
- Centralizar la información de mascotas y propietarios.
- Facilitar la administración y organización de turnos.
- Implementar mecanismos de autenticación y autorización.
- Incorporar notificaciones para mejorar la comunicación.
- Aplicar buenas prácticas de desarrollo de software y una arquitectura organizada por responsabilidades.

## ⚙️ Funcionalidades principales

### 🐶 Gestión de pacientes

- Administración de mascotas registradas en la clínica.
- Gestión de información asociada a los pacientes.
- Vinculación de mascotas con sus respectivos propietarios.

### 👤 Gestión de propietarios

- Administración de los datos de los propietarios.
- Asociación entre propietarios y sus mascotas.
- Centralización de la información de contacto.

### 📅 Gestión de turnos

- Administración de turnos veterinarios.
- Organización de las citas de atención.
- Gestión de la información relacionada con las consultas.

### 🔐 Autenticación y seguridad

- Sistema de autenticación mediante Spring Security.
- Protección de las funcionalidades de la aplicación.
- Gestión de mecanismos de autorización y acceso.

### 📲 Sistema de notificaciones

Integración con **Twilio SDK** para permitir el envío de notificaciones mediante SMS y WhatsApp.

Esta integración busca facilitar la comunicación entre la clínica y sus usuarios.

### 🌐 Interfaz web

- Interfaz desarrollada con HTML y CSS.
- Renderizado dinámico de vistas mediante Thymeleaf.
- Integración entre las vistas y el backend mediante controladores Spring MVC.

---

## 🛠️ Tecnologías utilizadas

| Tecnología | Descripción |
|---|---|
| Java 21 | Lenguaje de programación principal |
| Spring Boot 3.5.4 | Framework principal para el desarrollo backend |
| Spring MVC | Gestión de solicitudes HTTP y controladores |
| Spring Security | Autenticación y autorización |
| Spring Data JPA | Persistencia y acceso a datos |
| Hibernate | ORM para el mapeo objeto-relacional |
| MySQL 8 | Base de datos relacional |
| Thymeleaf | Motor de plantillas para las vistas |
| HTML5 / CSS3 | Desarrollo de la interfaz |
| Lombok | Reducción de código repetitivo |
| Twilio SDK 9.14.1 | Integración de notificaciones |
| Maven | Gestión de dependencias y construcción del proyecto |

---

## 🏗️ Arquitectura del proyecto

VetPaw utiliza una organización por capas, separando las responsabilidades principales de la aplicación para facilitar el mantenimiento, la comprensión y la evolución del código.

La estructura principal sigue una organización basada en el patrón MVC (Model-View-Controller), complementada con capas de servicios y persistencia.

### Responsabilidades de las capas

| Capa | Responsabilidad |
|---|---|
| Controllers | Recibir solicitudes HTTP y coordinar las respuestas de la aplicación. |
| Services | Implementar la lógica de negocio y coordinar operaciones. |
| Repositories | Gestionar el acceso y la persistencia de datos mediante Spring Data JPA. |
| Models | Representar las entidades y modelos del dominio. |
| Views | Presentar la información al usuario mediante plantillas Thymeleaf. |

### Estructura del proyecto

```text
VetPaw/
│
├── src/
│   ├── main/
│   │   ├── java/
│   │   │   └── com/VetPaw/Veterinaria/
│   │   │       │
│   │   │       ├── controllers/
│   │   │       ├── models/
│   │   │       ├── repositories/
│   │   │       ├── services/
│   │   │       │
│   │   │       └── VeterinariaApplication.java
│   │   │
│   │   └── resources/
│   │       ├── templates/
│   │       ├── static/
│   │       └── application.properties
│   │
│   └── test/
│
├── .mvn/
├── mvnw
├── mvnw.cmd
├── pom.xml
└── README.md
```

---

## 💻 Requisitos previos

Para ejecutar el proyecto necesitás tener instalado:

- **Java JDK 21** o superior.
- **MySQL 8.x**.
- **Git**.
- Maven 3.x (opcional, ya que el proyecto incluye Maven Wrapper).
- Una cuenta de Twilio si se desea utilizar la funcionalidad de notificaciones.

---

## 🚀 Instalación y configuración

### 1. Clonar el repositorio

```bash
git clone https://github.com/JeronimoBazAh/VetPaw.git
```

Ingresar al directorio:

```bash
cd VetPaw
```

### 2. Crear la base de datos

Desde MySQL, ejecutar:

```sql
CREATE DATABASE vetpaw;
```

### 3. Configurar la conexión a MySQL

Abrir el archivo:

```text
src/main/resources/application.properties
```

Configurar las credenciales de conexión:

```properties
spring.datasource.url=jdbc:mysql://localhost:3306/vetpaw
spring.datasource.username=TU_USUARIO
spring.datasource.password=TU_CONTRASEÑA
```

### 4. Configurar Twilio

Para habilitar las notificaciones, configurar las credenciales correspondientes:

```properties
twilio.account.sid=TU_ACCOUNT_SID
twilio.auth.token=TU_AUTH_TOKEN
twilio.phone.number=TU_NUMERO_TWILIO
```

**Importante:** No publiques credenciales reales, contraseñas ni tokens en el repositorio. Para un entorno de producción se recomienda utilizar variables de entorno y una configuración segura de secretos.

---

## ▶️ Ejecución de la aplicación

Una vez configurada la base de datos y las propiedades necesarias, iniciar la aplicación desde la terminal.

**Linux / macOS:**

```bash
./mvnw spring-boot:run
```

**Windows:**

```bash
mvnw.cmd spring-boot:run
```

También es posible ejecutar el proyecto utilizando Maven instalado:

```bash
mvn spring-boot:run
```

Una vez iniciada correctamente, la aplicación estará disponible en:

```text
http://localhost:8080
```

---

## 🔒 Seguridad

La aplicación incorpora Spring Security como mecanismo para gestionar la autenticación y protección de los recursos.

La implementación de seguridad forma parte de la arquitectura backend y permite establecer controles de acceso a las funcionalidades del sistema.

---

## 📚 Contexto académico

VetPaw fue desarrollado como Trabajo Final de Graduación de la carrera de Ingeniería en Software.

El proyecto representa la aplicación práctica de conocimientos relacionados con:

- Desarrollo de aplicaciones web.
- Programación orientada a objetos.
- Arquitectura de software.
- Desarrollo backend con Java y Spring Boot.
- Persistencia de datos mediante JPA y MySQL.
- Seguridad y control de acceso.
- Integración con servicios externos.

---

## 👨‍💻 Autor

**Jeronimo Bazan Ahumada**

Ingeniería en Software | Backend Developer

- GitHub: [@JeronimoBazAh](https://github.com/JeronimoBazAh)
- Proyecto: [VetPaw](https://github.com/JeronimoBazAh/VetPaw)

---

## 📄 Licencia

Proyecto desarrollado con fines académicos como Trabajo Final de Graduación.
