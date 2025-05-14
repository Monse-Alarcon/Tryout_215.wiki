# Primer Programa y Repositorio de Git ── .✦

## _**Primer programa en java**_ ✮ ⋆ ˚｡𖦹 ⋆｡°✩
**1. Crear el archivo Java**


   𔓘 Abre la terminal de Cmder.

   𔓘 Navega hasta la carpeta donde quieres guardar tu código usando `cd`:
   ```sh
   cd /c/Users/Monsee/OneDrive/Desktop/Monsi/Uni/3er\ Cuatri/Programación
   ```
   𔓘 Crea un carpeta llamada **Programa_01**

   𔓘 Crea un archivo llamado **HelloWorld.java**:
   ```sh
   vim HelloWorld.java
   ```
   Esto abrirá un archivo con el editor vim, donde puedes escribir tu código.



**2. Escribir el código Java**

   𔓘 En el archivo **HelloWorld.java**, escribe lo siguiente:
```java
public class HelloWorld {
    public static void main(String[] args) {
        System.out.println("Hola Mundo");
    }
}
```
   𔓘 Guarda el archivo y ciérralo con `Esc`, luego escribe`:wq`.

**3. Compilar el código**
   𔓘 En la terminal, compila el archivo con **javac**:
   ```sh
   javac HelloWorld.java
   ```
   Si no hay errores, se generará un archivo **HelloWorld.class**.

**4. Ejecutar el programa**

   𔓘 Para ejecutar el programa compilado, usa:
```sh
java HelloWorld
```
Si todo está bien, verás el mensaje en la terminal:
```
Hola Mundo
```
<img src="https://github.com/user-attachments/assets/3d28649e-f9a7-4ef6-a66c-c64e02c2f86f" width="800" height="70">







## _**Repositorio de GitHub**_ ✮ ⋆ ˚｡𖦹 ⋆｡°✩
Para crear un repositorio en GitHub, sigue estos pasos:

1. **Accede a GitHub: ** Inicia sesión en tu cuenta de GitHub. 
2. **Crear un nuevo repositorio:** Haz clic en el ícono de tu perfil en la esquina superior derecha y selecciona "Your repositories". Luego, pulsa el botón **"New"** para crear un nuevo repositorio.
3. **Configurar el repositorio:** Ingresa un nombre para el repositorio y una breve descripción (opcional). Decide si quieres que sea público o privado.
4. **Inicializar con archivos opcionales:** Puedes marcar la opción para inicializar el repositorio con un archivo `README.md`, agregar una licencia y configurar `.gitignore` para excluir archivos no deseados.
5. **Crear el repositorio:** Haz clic en **"Create repository"**.
6. **Clonar o conectar con tu proyecto local:** Si quieres trabajar localmente, copia la URL del repositorio y usa Git en tu terminal:
   ```bash
   git clone https://github.com/tu-usuario/tu-repositorio.git
   ```
7. **Agregar archivos y hacer commits:** Dentro del repositorio clonado, agrega archivos, realiza cambios y confirma con:
   ```bash
   git add .
   git commit -m "Primer commit"
   git push origin main
   ```

¡Y listo! Ahora tienes un repositorio en GitHub. ¿Quieres aprender más sobre cómo gestionarlo?
