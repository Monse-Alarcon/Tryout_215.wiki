# Primer Programa y Repositorio de Git ── .✦

## _**Primer programa en java**_ ✮ ⋆ ˚｡𖦹 ⋆｡°✩
**1. Crear el archivo Java 𔓘**

   𔓘 Abre la terminal (`Win + R`, escribe `cmd` y presiona **Enter**).
   - Navega hasta la carpeta donde quieres guardar tu código usando `cd`:
   ```sh
   cd C:\Users\TuUsuario\Documents
   ```
   - Crea un archivo llamado **HelloWorld.java**:
   ```sh
   notepad HelloWorld.java
   ```
   Esto abrirá **Notepad**, donde puedes escribir tu código.



**2. Escribir el código Java**

   - En el archivo **HelloWorld.java**, escribe lo siguiente:
```java
public class HelloWorld {
    public static void main(String[] args) {
        System.out.println("Hello, World!");
    }
}
```
   - Guarda el archivo y cierra **Notepad**.

**3. Compilar el código**
   - En la terminal, compila el archivo con **javac**:
   ```sh
   javac HelloWorld.java
   ```
   Si no hay errores, se generará un archivo **HelloWorld.class**.

**4. Ejecutar el programa**
   - Para ejecutar el programa compilado, usa:
```sh
java HelloWorld
```
Si todo está bien, verás el mensaje en la terminal:
```
Hello, World!
```
![Captura de pantalla 2025-05-08 094308](https://github.com/user-attachments/assets/dc4e53f0-e331-4cf9-8366-4bd992b94b1e)

📌 **Si tienes errores:**  
   - Asegúrate de que **Java JDK** esté instalado y configurado correctamente (`java -version` y `javac -version`).
   - Si la terminal no reconoce `javac`, revisa las **variables de entorno** (`JAVA_HOME` y `Path`).

