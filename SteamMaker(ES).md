Bienvenido a la Wiki de SteamMaker!

# ¿Qué es SteamMaker?
SteamMaker es una forma sencilla de conseguir una Steam Machine **basada en windows** y al contrario que en SteamOS, todos los juegos son compatibles. Con SteamMaker, sólo necesitas encender el ordenador y se cargará automáticamente lo imprescindible del sistema para presentar la interfaz BigPicture de Steam. Los recursos innecesarios así como el Escritorio no se cargan. El pc arranca directamente con la animación de Steam como una videoconsola.

Desde el punto de vista técnico, SteamMaker crea un usuario nuevo para evitar problemas y sustituye en él al shell de windows por la interfaz grafica de Steam en modo Bigpicture al arrancar el ordenador y evita cargar el escritorio al arranque del ordenador. Tambien hace uso de netplwiz para cambiar el autologin a la nueva cuenta al arrancar el ordenador. Al salir de Steam desde el menú, un proceso en espera te devuelve al selector de usuarios para que puedas cargar tu usuario de siempre y tu escritorio con toda la potencia de un ordenador.

# Instrucciones de instalación
En primer lugar **_debes tener instalado Steam_**, puedes descargarlo desde la página oficial en "[este](http://store.steampowered.com/about/)" enlace.

Puedes descargar **SteamMaker** de "[aquí](https://github.com/moracabanas/SteamMaker/archive/master.zip)" o clonar el repositorio.

1. Crea un usuario en tu ordenador llamado "Steam", sin escribir comillas, es importante que sea un usuario **local** y que se llame exactamente así respetando las mayusculas y minusculas. Debes crearlo **sin contraseña** y con **privilegios de administrador**. Puedes buscar en panel de control, opciones de usuarios...etc

2. Inicia sesión en el nuevo usuario que has creado.

3. Copia la carpeta _source_ en C:\ **sin cambiarle el nombre**. De otra manera no funcionará.

4. Ejecuta el archivo "SetSteamShell.vbs", se abrirá una ventana, selecciona la cuenta de usuario "Steam" que has creado y desmarca la casilla de la parte superior, se abre otra ventana. Deja la contraseña en blanco y pulsa aceptar en ambas ventanas.

Todo listo, reinicia y tu ordenador iniciará con steam.