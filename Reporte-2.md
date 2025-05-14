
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

1. **Accede a GitHub:** Inicia sesión en tu cuenta de GitHub. 
2. **Crear un nuevo repositorio:** Haz clic en el ícono de tu perfil en la esquina superior derecha y selecciona "Your repositories". Luego, pulsa el botón **"New"** para crear un nuevo repositorio.
3. **Configurar el repositorio:** Ingresa un nombre para el repositorio y una breve descripción (opcional). Decide si quieres que sea público o privado.
4. **Crear el repositorio:** Haz clic en **"Create repository"**.
5. **Agregar archivos:** 




  - Generar una clave SSH
Si aún no tienes una clave SSH, créala con:
```bash
ssh-keygen -t ed25519 -C "124050107@upq.edu.mx"

```
Si necesitas otro tipo de clave, puedes usar:
```bash
ssh-keygen -t rsa -b 4096 -C "124050107@upq.edu.mx"
```
Guarda la clave en su ubicación predeterminada (`C:\Users\Monsee/.ssh/id_ed25519`).

  - Acceder a la carpeta SSH y verificar archivos
Dirígete a la carpeta donde se guardó la clave SSH:
```bash
cd .ssh
```
Muestra los archivos dentro de la carpeta para asegurarte de que la clave está creada:
```bash
dir
```

  - Obtener la clave pública para agregarla a GitHub
Muestra el contenido de la clave pública para copiarla:
```bash
cat id_ed25519.pub
```

Ve a [[GitHub SSH Keys](https://github.com/settings/keys)](https://github.com/settings/keys), haz clic en **"New SSH Key"**, pega la clave y guarda.

  - Activar el agente SSH**
Inicia el agente SSH para que pueda gestionar la clave:
```bash
eval "$(ssh-agent -s)"
```
Luego, agrega la clave al agente:
```bash
ssh-add id_ed25519
```

  - Configurar Git para usar SSH
En lugar de `https://`, usa la URL SSH para conectar tu repositorio:
```bash
git remote add origin git@github.com:Monse-Alarcon/Tryout_215.git
```

  - Subir archivos con SSH
A partir de aquí, cada vez que hagas `git push`, GitHub usará la clave SSH y no te pedirá contraseña:
```bash
git push -u origin main
```

***

_Nota:_ Para las próximas veces que ocupes subir algo solo necesitas seguir estos comandos
```git status -s
git add .
git status -s
git commit -m "Pones comentario"
git push
git pull
```
![Captura de pantalla 2025-05-14 165829](https://github.com/user-attachments/assets/bedce0ae-b644-4450-9f5e-39f70a5857db)
   