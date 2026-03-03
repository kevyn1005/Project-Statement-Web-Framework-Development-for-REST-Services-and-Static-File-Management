# WebFramework Java

Implementación de un servidor web en Java que funciona como un microframework para el desarrollo de aplicaciones con servicios REST y soporte de archivos estáticos.

---

## ¿Qué es este proyecto?

Este proyecto consiste en construir desde cero un framework web minimalista en Java, similar a Spark o Express, que le permite al desarrollador definir rutas REST mediante expresiones lambda y servir archivos estáticos como HTML, CSS e imágenes.

---

## Cómo ejecutarlo

### Paso 1 — Clonar el repositorio
```bash
git clone https://github.com/kevyn1005/Project-Statement-Web-Framework-Development-for-REST-Services-and-Static-File-Management.git
cd Microframeworks-WEB
```

### Paso 2 — Compilar
```bash
mvn compile
```

### Paso 3 — Iniciar el servidor
```bash
mvn exec:java "-Dexec.mainClass=edu.escuelaing.app.App"
```

El servidor quedará disponible en `http://localhost:8080`

---

## Servicios disponibles

| Endpoint            | Método | Respuesta |
|---------------------|--------|-----------|
| `/index.html`       | GET | Página de inicio estática |
| `/hello?name=Pedro` | GET | Saludo personalizado |
| `/pi`               | GET | Valor matemático de Pi |

---

## Diseño y componentes

El sistema está compuesto por cuatro clases principales:

**Request.java**
Se encarga de recibir la solicitud HTTP y extraer los parámetros de la URL. Por ejemplo, para `/hello?name=Juan`, el método `getValues("name")` retorna `"Juan"`.

**Response.java**
Contiene la información de la respuesta que se enviará al cliente, como el código de estado HTTP y el tipo de contenido.

**WebFramework.java**
Es el corazón del sistema. Expone los métodos `get()` y `staticfiles()` que usa el desarrollador para registrar rutas y definir la carpeta de recursos. Internamente levanta un servidor HTTP en el puerto 8080 y despacha cada solicitud al manejador correspondiente.

**App.java**
Es la clase de ejemplo que muestra cómo un desarrollador usaría el framework:

```java
public static void main(String[] args) throws Exception {
    staticfiles("/webroot");

    get("/hello", (req, resp) -> "Hello " + req.getValues("name"));

    get("/pi", (req, resp) -> String.valueOf(Math.PI));

    start();
}
```

### Organización de carpetas

```
src/
├── main/
│   ├── java/edu/escuelaing/
│   │   ├── app/
│   │   │   └── App.java
│   │   └── framework/
│   │       ├── WebFramework.java
│   │       ├── Request.java
│   │       └── Response.java
│   └── resources/
│       └── webroot/
│           └── index.html
└── test/
    └── java/edu/escuelaing/framework/
        └── WebFrameworkTest.java
```

---

## Pruebas

Para correr las pruebas unitarias:
```bash
mvn test
```

### Captura — pruebas unitarias corriendo


![image4.png](images/image4.png)
---

### Capturas — endpoints en el navegador

**Archivo estático `/index.html`**

![image1.png](images/image1.png)

**Servicio REST `/hello?name=Pedro`**


![image2.png](images/image2.png)

**Servicio REST `/pi`**

![image3.png](images/image3.png)

---

## Tecnologías

- Java 11
- Maven
- JUnit Jupiter 5.10.0
- `com.sun.net.httpserver.HttpServer`
