— Proyecto CABA Pro

## 1. Nombres claros y consistentes

- **Paquetes** → siempre en minúsculas.  
  Ejemplo:  
  ```java
  com.proyecto.cabapro.service
````

* **Clases y Enums** → usar PascalCase (cada palabra inicia en mayúscula).
  Ejemplo:

  ```java
  PartidoService, Escalafon
  ```

* **Métodos** → usar camelCase (primera palabra minúscula y las siguientes en mayúscula).
  Ejemplo:

  ```java
  calcularPagoFinal()
  ```

* **Plantillas Thymeleaf** → usar kebab-case (minúsculas con guiones).
  Ejemplo:

  ```html
  listar-arbitros.html
  ```

Esto facilita la lectura y todos sabemos dónde encontrar cada cosa.

---

## 2. Una clase pública por archivo

* Cada archivo `.java` debe contener **una sola clase pública**.
* El nombre del archivo debe coincidir exactamente con el de la clase.

Ejemplo:

```java
// Usuario.java
public class Usuario { }
```

---

## 3. Formato del código

* Llaves en la misma línea que la instrucción:

```java
if (activo) {
    procesarUsuario();
} else {
    otroProceso();
}
```

* Espacios para legibilidad → alrededor de operadores y después de comas.
  Ejemplo:

  ```java
  int total = precio + impuesto;
  ```
---

## 4. Comentarios 

* Escribir algunos comentarios **útiles** que den a entender qué realiza.

```
