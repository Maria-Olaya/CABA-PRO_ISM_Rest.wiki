¡Excelente! Te ayudo a darle mejor estética para que quede como un documento claro, bien organizado y agradable a la vista. Te lo dejo con títulos, bullets consistentes, ejemplos bien presentados y algunos íconos para resaltar.

---

# 🏀 Proyecto **CABA Pro**

## ✨ 1. Nombres claros y consistentes

* **Paquetes** → siempre en minúsculas.
  📌 Ejemplo:

  ```java
  com.proyecto.cabapro.service
  ```

* **Clases y Enums** → usar *PascalCase* (cada palabra inicia en mayúscula).
  📌 Ejemplo:

  ```java
  PartidoService, Escalafon
  ```

* **Métodos y variables** → usar *camelCase* (primera palabra minúscula y las siguientes en mayúscula).
  📌 Ejemplo:

  ```java
  calcularPagoFinal()
  ```

* **Plantillas Thymeleaf** → usar *kebab-case* (minúsculas con guiones).
  📌 Ejemplo:

  ```
  listar-arbitros.html
  ```

👉 Esto facilita la lectura y todos sabemos dónde encontrar cada cosa.

---

## 📄 2. Una clase pública por archivo

* Cada archivo `.java` debe contener **una sola clase pública**.
* El nombre del archivo debe coincidir exactamente con el de la clase.

📌 Ejemplo:

```java
// Archivo: Usuario.java
public class Usuario {
    // código de la clase
}
```

---

## 🎨 3. Formato del código

* **Llaves en la misma línea** que la instrucción:

  ```java
  if (activo) {
      procesarUsuario();
  } else {
      otroProceso();
  }
  ```

* **Espacios para legibilidad** → usar espacios alrededor de operadores y después de comas.
  📌 Ejemplo:

  ```java
  int total = precio + impuesto;
  ```

---

## 📝 4. Comentarios

* Escribir comentarios **útiles** que expliquen la intención.

📌 Ejemplo:

```java
// Calcula el pago final con impuestos
calcularPagoFinal();
```

---

# 📗 Reglas de Programación — CABA Pro

Estas son las **reglas de programación** que seguimos en el proyecto **CABA Pro**.
Son simples, claras y aseguran que el sistema se mantenga ordenado, seguro y fácil de mantener.

---

## 🎯 1. Controladores (`@Controller`)

* Los controladores **no tienen lógica de negocio**.
* Solo reciben peticiones, validan con `@Valid` y llaman a un servicio.
* Cada ruta debe tener su controlador.
* Formularios Thymeleaf deben incluir el **token CSRF** para seguridad.

📌 Ejemplo:
`PartidoController` no calcula pagos; solo llama a `PartidoService`.

---

## ⚙️ 2. Servicios (`@Service`)

* Contienen la **lógica de negocio** (cálculos, validaciones, reglas).
* Usar `@Transactional` en métodos que guarden o modifiquen datos.
* Reglas importantes en CABA Pro:

  * Solo generar tarifas y liquidaciones si el partido está en estado **FINALIZADO**.
  * No permitir liquidaciones **duplicadas** para el mismo partido y árbitro.

---

## 🗄️ 3. Repositorios (`@Repository` / `JpaRepository`)

* Solo se encargan del **acceso a datos** (consultas, guardar).
* No deben tener lógica de negocio.
* Usar métodos con nombres claros, ejemplo:

  ```java
  List<Arbitro> findByEscalafon(Escalafon escalafon);
  ```
* Evitar `EAGER` innecesario para no tener problemas de rendimiento (**N+1**).

---

## 🧩 4. Entidades JPA (`@Entity`)

* Representan las tablas de la base de datos.
* Definir relaciones con anotaciones (`@OneToMany`, `@ManyToOne`).
* Incluir validaciones básicas (`@NotNull`, `@Size`, `@Email`).
* No deben contener lógica de negocio.

---

## 💻 5. Vistas Thymeleaf (`.html`)

* Solo muestran datos preparados; no deben tener lógica de negocio.
* Usar **fragments** para header, menú y footer.
* Nombres simples en *kebab-case*:

  ```
  crear-partido.html, listar-arbitros.html
  ```

---

## 🔒 6. Seguridad y configuración

* Usar **inyección de dependencias por constructor**, no crear objetos manualmente con `new`.
* No guardar contraseñas o secretos en el repositorio, usar **variables de entorno**.
* Manejar errores con `@ControllerAdvice` para mostrar mensajes claros al usuario.

---

👉 Con esta guía, el proyecto **CABA Pro** mantiene un estilo uniforme y una estructura de programación limpia, siguiendo las buenas prácticas de **Java + Spring Boot + Thymeleaf**.

---

¿Quieres que te lo convierta directamente en un documento **Markdown (`STYLEGUIDE.md`)** listo para agregar al repo, con esta misma estética?
