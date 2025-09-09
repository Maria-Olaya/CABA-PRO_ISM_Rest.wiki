¡Perfecto! Te lo organicé con una **estructura más estética de títulos, subtítulos y separadores** para que al pegarlo en tu **Wiki de GitHub** se vea mucho más limpio y profesional.

Aquí va la versión ajustada:

---

# 📌 Logo

<img width="472" height="718" alt="image" src="https://github.com/user-attachments/assets/e1e878a7-caa0-4cf6-a559-e1eed3a4dd84" />  

---

# 📖 Modelo verbal definitivo – CABA Pro

---

## 1. ¿En qué consiste el proyecto?

**CABA Pro** es un sistema web para la Asociación CABA de Baloncesto. Es una plataforma centralizada que permite:

* Gestionar árbitros (perfiles, especialidades, escalafones y disponibilidad).
* Programar torneos y partidos con reglas automáticas de validación.
* Asignar árbitros a partidos, garantizando disponibilidad y especialidades correctas.
* Automatizar notificaciones y el ciclo de vida de las asignaciones (aceptar/rechazar).
* Generar tarifas y liquidaciones.

---

## 2. Actores principales

### 👨‍💻 Administrador

* Crea, edita y elimina perfiles de árbitros.
* Define torneos (con fecha inicio/fin, estado automático).
* Gestiona partidos dentro de cada torneo.
* Asigna árbitros a partidos, con validaciones automáticas.
* Define tarifas y genera liquidaciones.

### 🏀 Árbitro

* Solo inicia sesión (no se registra por sí mismo).
* Modifica URL de perfil y disponibilidades.
* Recibe notificaciones por correo de nuevas asignaciones.
* Acepta o rechaza asignaciones dentro de CABA PRO.
* Consulta el estado de sus pagos (Pendiente / Pagado).

---

## 3. Seguridad y rutas

El sistema usa **Spring Security** para proteger rutas:

* `/admin/**` → exclusivas para administradores.
* Los árbitros solo acceden a su perfil.

---

## 4. Torneos y partidos

* Un torneo debe tener **fecha de inicio y fin válidas** (la fecha fin nunca puede ser anterior a la de inicio).
* Un **scheduler** cambia automáticamente el estado del partido a **Finalizado** cuando termina.
* Dentro de cada torneo, se pueden **crear, editar o eliminar partidos**.
* Los partidos deben tener fecha dentro del intervalo del torneo.

---

## 5. Asignación de árbitros

El administrador asigna árbitros a partidos con las siguientes reglas:

* **Un árbitro por especialidad** en cada partido.
* Árbitros no disponibles en la fecha → **deshabilitados**.
* Árbitros cuya especialidad ya está cubierta → **deshabilitados**.
* Árbitros ya asignados al mismo partido → **deshabilitados**.

✅ Solo quedan seleccionables los árbitros realmente disponibles.
📩 Tras la asignación, el árbitro recibe una notificación de la asignación.

---

## 6. Gestión de árbitros

* Al crear un árbitro:

  * Se valida que el correo sea único.
  * Todos los campos son obligatorios.

* Al eliminar un árbitro:

  * Se eliminan también sus asignaciones y relaciones (fechas disponibles, etc.).

---

## 7. Tarifas y liquidaciones

1. Solo se generan liquidaciones para árbitros con **asignaciones aceptadas**.
2. No se permiten liquidaciones duplicadas (si ya se facturó, no se repite).
3. Una vez marcado como **Pagado**, el árbitro ve el estado actualizado en su perfil.

### 💰 Tarifas por categoría de torneo:

* Universitario → **4.500.000**
* Amateur → **3.000.000**
* Profesional → **6.000.000**

### 📊 Escalafones (porcentaje sobre la categoría):

* Internacional FIBA → +30%
* Profesional Nacional → +25%
* Semiprofesional → +20%
* Regional → +15%
* En formación → +10%

⚠️ El proceso de pago real se hace por fuera del sistema.
El administrador solo pulsa **“Pagar”** en CABA Pro para cambiar el estado, y el árbitro lo visualiza en su perfil.

---

## 8. Beneficios del sistema

* ✅ **Reducción de errores** → validaciones aplicadas en interfaz y back-end.
* 👀 **Transparencia** → los árbitros ven el estado de sus asignaciones y pagos.
* 📧 **Comunicación centralizada** → notificaciones automáticas por correo.

---

# 📎 Enlace a diagramas C4

[[🔗 Ver diagramas C4 en Google Drive](https://drive.google.com/file/d/1H21PVPcVJkplhdn5hD0vA_z-s_Bn9CFa/view?usp=sharing)](https://drive.google.com/file/d/1H21PVPcVJkplhdn5hD0vA_z-s_Bn9CFa/view?usp=sharing)

---

# ⚙️ Funcionalidades adicionales implementadas

### ✉️ Notificación por correo al árbitro

Cada vez que se le asigna un partido a un árbitro, el sistema envía automáticamente una **notificación a su correo electrónico registrado**.

### 📅 Gestión de disponibilidad de árbitros

Los árbitros pueden **editar sus fechas disponibles** desde su perfil, con **bloqueo automático** de aquellas fechas en las que ya tienen asignaciones aceptadas.

### 📑 Generación de PDF de liquidación

El sistema genera automáticamente un **archivo PDF** con el detalle de la liquidación correspondiente a cada árbitro, listo para **descarga**.

### 🔄 Actualización automática del estado de los partidos

El estado de cada partido cambia en el flujo natural del evento:
**Programado → En curso → Finalizado**, sin intervención manual.

---

👉 Ahora todo está jerarquizado con **títulos, subtítulos, iconos y listas claras**.

¿Quieres que lo adapte en una **versión resumida estilo “README”** (más corta y ejecutiva) para la portada del repo, o prefieres dejarlo solo para la Wiki completo así?

