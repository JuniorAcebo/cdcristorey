# 🦷 Clínica Dental Cristo Rey

Sistema web desarrollado para la **Clínica Dental Cristo Rey** ubicada en Montero, Bolivia. Permite gestionar citas, pacientes, servicios y operaciones administrativas de manera eficiente, segura y accesible desde dispositivos móviles y de escritorio.

Proyecto universitario desarrollado en la **Universidad Tecnológica Privada de Santa Cruz (UTEPSA)** — Ingeniería de Sistemas, Diciembre 2024.

---

## 📁 Repositorios

| Parte | Descripción | Link |
|-------|-------------|------|
| 🌐 Frontend | Sitio público para pacientes | [ver repo](https://github.com/JuniorAcebo/cdcristo-web-principal) |
| ⚙️ Panel Admin | Sistema de gestión para el dentista | [ver repo](https://github.com/JuniorAcebo/cdcristo-panel-web) |

---

## 🌐 Frontend (Pacientes)

Lo que ve y usa el paciente desde el navegador:

- **Inicio** — Presentación de la clínica con acceso rápido a citas
- **Sobre nosotros** — Historia, valores y equipo de la clínica
- **Servicios** — Catálogo de tratamientos: endodoncia, ortodoncia, limpieza dental, blanqueamiento, prótesis, extracciones y más
- **Nuestro equipo** — Perfil de los odontólogos
- **Blog** — Artículos sobre salud dental
- **Galería** — Fotos de instalaciones y procedimientos
- **Seguros** — Plan dental disponible a Bs. 72.50/mes con cobertura de restauraciones, extracciones y limpiezas
- **Contacto** — Formulario de mensajes con AJAX + mapa de ubicación

---

## ⚙️ Panel Administrativo (Dentista)

Sistema interno de gestión accesible solo para el personal autorizado:

- **Autenticación** — Login seguro con cifrado de contraseñas
- **Dashboard** — Panel principal con resumen de actividad
- **Gestión de pacientes** — Crear, editar y eliminar registros (CI, nombre, teléfono, género, seguro)
- **Gestión de citas** — Calendario interactivo con registro de citas por paciente, odontólogo y servicio
- **Gestión de odontólogos** — Alta y administración del personal médico
- **Solicitud de mensajes** — Bandeja de mensajes enviados desde el formulario de contacto
- **Gestión de servicios** — Administración del catálogo de tratamientos

---

## 🗄️ Base de Datos

Diseño relacional con las siguientes entidades principales:

- **Cita** — fecha, odontólogo, paciente, servicio, estado
- **Paciente** — CI, nombre, teléfono, género, seguro, fechas de vigencia
- **Odontólogo** — nombre, teléfono, usuario asociado, estado
- **Servicio** — nombre, descripción, precio, imagen
- **Usuario** — autenticación y control de acceso
- **Mensaje** — nombre, email, teléfono, asunto, mensaje

---

## 🛠️ Tecnologías utilizadas

| Capa | Tecnologías |
|------|-------------|
| Frontend | HTML5, CSS, JavaScript, Bootstrap |
| Backend | PHP, Laravel (patrón MVC) |
| Base de datos | MySQL |
| Comunicación asíncrona | AJAX |
| Diseño y prototipado | Figma, Canva |
