¡Excelente! Te ayudo a darle mejor estética para que quede como un documento claro, bien organizado y agradable a la vista. Te lo dejo con títulos, bullets consistentes, ejemplos bien presentados y algunos íconos para resaltar.

---

# 🏀 Proyecto **CABA Pro**

## 1. Nombres claros y consistentes

* **Paquetes** → siempre en minúsculas.
  Ejemplo:

  ```java
  com.proyecto.cabapro.service
  ```

* **Clases y Enums** → usar *PascalCase* (cada palabra inicia en mayúscula).
  Ejemplo:

  ```java
  PartidoService, Escalafon
  ```

* **Métodos y variables** → usar *camelCase* (primera palabra minúscula y las siguientes en mayúscula).
  Ejemplo:

  ```java
  calcularPagoFinal()
  ```

* **Plantillas Thymeleaf** → usar *kebab-case* (minúsculas con guiones).
  Ejemplo:

  ```
  listar-arbitros.html
  ```
---

## 2. Una clase pública por archivo

* Cada archivo `.java` debe contener **una sola clase pública**.
* El nombre del archivo debe coincidir exactamente con el de la clase.

Ejemplo:

```java
// Archivo: Usuario.java
public class Usuario {
    // código de la clase
}
```

---

## 3. Formato del código

* **Llaves en la misma línea** que la instrucción:

  ```java
  if (activo) {
      procesarUsuario();
  } else {
      otroProceso();
  }
  ```

* **Espacios para legibilidad** → usar espacios alrededor de operadores y después de comas.
  Ejemplo:

  ```java
  int total = precio + impuesto;
  ```

---

## 4. Comentarios

* Escribir comentarios **útiles** que expliquen la intención.

Ejemplo:

```java
// Calcula el pago final con impuestos
calcularPagoFinal();
```

---

# 📗 Reglas de Programación — CABA Pro
---

## 1. Controladores (`@Controller`)

* Los controladores en la mayoría de lo posible intentan **no tener lógica de negocio**.
* Reciben peticiones  y llaman a un servicio.

---

## 2. Servicios (`@Service`)

* Contienen la **lógica de negocio** (cálculos, validaciones, reglas).
* Usar `@Transactional` en métodos que guarden o modifiquen datos.

---

## 3. Repositorios (`@Repository` / `JpaRepository`)

* Solo se encargan del **acceso a datos** (consultas, guardar).
* No deben tener lógica de negocio.
* Usar métodos con nombres claros, ejemplo:

  ```java
  List<Arbitro> findByEscalafon(Escalafon escalafon);
  ```
---

## 🧩 4. Entidades JPA (`@Entity`)

* Representan las tablas de la base de datos.
* Definir relaciones con anotaciones (`@OneToMany`, `@ManyToOne`) según sea el caso.
* No deben contener lógica de negocio.

---

## 5. Vistas Thymeleaf (`.html`)

* Usar fragments para header y footer, y no repetir el mismo HTML en varias páginas.

---

## 6. Seguridad y configuración

* Usar **inyección de dependencias por constructor**, no crear objetos manualmente con `new`.
* No guardar contraseñas o secretos en el repositorio, usar **variables de entorno**.
