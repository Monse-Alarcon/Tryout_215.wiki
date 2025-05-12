# Preparación de entorno de desarrollo :mag_right:

Preparar el entorno para realizar las diversas prácticas a realizar durante el cuatrimestre.

***

### Descargar Cmder
1. Visita la página oficial de Cmder en [su sitio web](https://cmder.app/).
1. Elige la versión** que prefieras: la versión **Mini** (~11.7MB) o la versión **Full** (~158MB), que incluye Git para Windows.
1. Descarga el archivo ZIP** correspondiente.
1. Extrae el contenido** en una carpeta de tu elección (por ejemplo, `C:\Cmder`).
1. Ejecuta Cmder** abriendo `Cmder.exe` desde la carpeta donde lo extrajiste.


***

### Instalar Java JDK
1. Descargar el JDK: Ve a la página oficial de Oracle y descarga la última versión del Java Development Kit (JDK) para tu sistema operativo.
1. Ejecutar el instalador: Abre el archivo descargado y sigue las instrucciones en pantalla para instalarlo.
Configurar las variables de entorno**:
   - Abre las propiedades del sistema y accede a "Variables de entorno".
   - Agrega una nueva variable llamada `JAVA_HOME` con la ruta de instalación del JDK.
   - Edita la variable `Path` y añade la carpeta `bin` del JDK.
1. Verificar la instalación:
   - Abre la terminal o símbolo del sistema y ejecuta `java -version` para comprobar que Java está instalado correctamente.
   - Ejecuta `javac -version` para verificar el compilador de Java.


***

### Descarga de IDE (Visual Studio Code)

1. Descargar el instalador**: Ve a la página oficial de [Visual Studio Code](https://code.visualstudio.com/download) y descarga la versión para Windows.
1. Ejecutar el instalador**: Abre el archivo `.exe` descargado y sigue los pasos de instalación.
1. Seleccionar opciones**:
   - Acepta los términos de licencia.
   - Elige la ubicación de instalación (puedes dejar la predeterminada).
   - Marca las opciones recomendadas, como agregar accesos directos y asociar archivos con VS Code.
1. Instalar extensiones**:
   - Una vez instalado, abre **Visual Studio Code**.
   - Dirígete a la pestaña **Extensions** (`Ctrl+Shift+X`).
   - Busca extensiones útiles como **Java Extension Pack**, **Python**, o **C/C++** según tu necesidad.
1. Probar la instalación**:
   - Abre VS Code y crea un archivo de prueba (`Archivo -> Nuevo Archivo`).
   - Escribe un código básico y guárdalo con la extensión correcta (`.java`, `.py`, `.cpp`, etc.).
   - Ejecuta el código desde la terminal integrada (`Ctrl+``).


***

### Descargar GIT

### 1️⃣ Descargar Git
- Ve a la página oficial de [Git](https://git-scm.com/downloads).
- Descarga la versión correspondiente para **Windows**.

### 2️⃣ Ejecutar el instalador
- Abre el archivo `.exe` descargado.
- Selecciona "Next" en la primera pantalla.
- Elige la carpeta de instalación (puedes dejar la predeterminada).

### 3️⃣ Configurar opciones importantes
Durante la instalación, verás varias configuraciones. Aquí te dejo algunas recomendaciones:
- **Editor por defecto:** Selecciona `Visual Studio Code` (o cualquier otro que prefieras).
- **Variante de línea de comandos:** Selecciona "Git from the command line".
- **SSH ejecutable:** Déjalo en la opción predeterminada.
- **Finalización de línea:** Selecciona "Checkout Windows-style, commit Unix-style".

### 4️⃣ Finalizar la instalación
- Haz clic en **"Install"** y espera a que Git se instale.
- Cuando termine, marca la opción para iniciar Git Bash y Git GUI.

### 5️⃣ Verificar la instalación
- Abre **Git Bash** y ejecuta:
  ```bash
  git --version
  ```
  Esto debe mostrar la versión de Git instalada.
***

### Crear una cuenta en GitHub
Ir a la página de registro**  
   - Visita [GitHub](https://github.com/join) y haz clic en **"Sign up"**.

Ingresar tus datos**  
   - Escribe tu **correo electrónico**, **nombre de usuario** y **contraseña**.  
   - GitHub recomienda una contraseña segura con al menos 15 caracteres o 8 caracteres con números y letras.

3. **Verificar tu correo electrónico**  
   - GitHub enviará un código de verificación a tu correo.  
   - Ingresa el código para confirmar tu cuenta.

4. **Elegir un plan**  
   - Puedes seleccionar **GitHub Free** o **GitHub Pro**, según tus necesidades.

5. **Configurar autenticación en dos pasos (2FA)**  
   - Se recomienda activar la **autenticación en dos factores** para mayor seguridad.

6. **Explorar GitHub**  
   - Una vez creada tu cuenta, puedes empezar a crear repositorios y colaborar con otros desarrolladores.  
   - Puedes seguir la guía oficial de GitHub [aquí](https://docs.github.com/es/get-started/start-your-journey/creating-an-account-on-github) para más detalles.


***

### Opcional: Descargar una herramienta para creación de diagramas: puede ser draw.io
### Opcional: Descargar GitHub Desktop


