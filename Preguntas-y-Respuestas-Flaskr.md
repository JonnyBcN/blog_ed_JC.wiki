# Preguntas del funcionamiento de Git y Flaskr:
**¿Qué hace exactamente git clone?** <br>
Copia un repositorio remoto completo desde un servidor (como GitHub) al PC para poder empezar a trabajar en él en local. <br><br>
**¿Qué es la carpeta .git?**<br>
Es un directorio oculto que crea Git dentro del proyecto. Contiene toda la base de datos de control de versiones, metadatos, historial de commits, ramas y configuraciones locales. Sin esta carpeta, el directorio sería una simple carpeta de archivos sin memoria de cambios. <br><br>
**¿Qué diferencia hay entre git add, git commit y git push?**<br>
git add: Prepara los archivos modificados para el siguiente commit (los mueve al área de preparación o staging area).<br>
git commit: Guarda de forma permanente los cambios preparados en el historial local, asociándoles un mensaje descriptivo.<br>
git push: Sube los commits que tienes en tu repositorio local hacia el repositorio remoto (ej. GitHub) para compartirlos o respaldarlos.<br><br>

**¿Qué significa origin?**<br>
Es el nombre por defecto (alias) que le asigna Git al repositorio remoto de donde se clonó originalmente el proyecto. Sirve como atajo para no tener que escribir la URL completa cada vez que se hace un git push o git pull. <br><br>
**¿Por qué hemos cambiado el origin de pallets/flask a nuestro repositorio?**<br>
Porque el repositorio original (pallets/flask) pertenece a los creadores de Flask y nosotros no tenemos permisos de escritura (para subir cambios). Al cambiar el origin al nuestro (nuestro fork o repositorio personal), nuestros comandos git push enviarán el código a nuestra cuenta y no al proyecto oficial. <br><br>

**¿Qué significa pip install '.[test]'?**<br>
Instala el paquete actual en modo editable (.) junto con el grupo de dependencias opcionales llamado test (definido en la configuración del proyecto), que incluye herramientas como pytest necesarias para ejecutar las pruebas.<br> <br>
**¿Qué es pyproject.toml?**<br>
Es el archivo de configuración estándar en el ecosistema moderno de Python. Define los metadatos del proyecto, las dependencias, las herramientas de construcción (build system) y cómo debe empaquetarse la aplicación. <br><br>
**¿Por qué pytest no funcionaba directamente pero python -m pytest sí?**<br>
Ocurre porque el ejecutable directo pytest no está registrado en las rutas del sistema (PATH) del entorno virtual activo. Al invocarlo como python -m pytest, le indicas explícitamente a Python que ejecute el módulo de pruebas utilizando el intérprete actual del entorno virtual. <br><br>
**¿Qué significa que pytest haya encontrado 24 tests?**<br>
Significa que la herramienta ha escaneado automáticamente el proyecto y ha localizado 24 funciones de prueba individuales (identificadas por empezar con el prefijo test_) listas para ejecutarse. <br><br>
**¿Qué significa el 100% de coverage?**<br>
Indica que el 100% de las líneas de código fuente de la aplicación fueron ejecutadas al menos una vez durante la ejecución de la suite de pruebas. Es una métrica de calidad que demuestra que no hay código "huérfano" o sin probar. <br><br>
**¿Qué hace python -m flask --app flaskr init-db?**<br>
Ejecuta el comando personalizado init-db definido en la aplicación Flask (flaskr). Este comando se encarga de conectar con la base de datos y ejecutar el script SQL para crear las tablas necesarias (por ejemplo, limpiar y recrear la BD desde cero).<br> <br>


**¿Dónde se ha creado la base de datos?**<br>
Por defecto en la estructura de Flaskr, la base de datos SQLite se crea dentro de la carpeta de instancia del proyecto: instance/flaskr.sqlite.<br><br> 
**¿Qué significa --app flaskr?**<br>
Le indica a la interfaz de línea de comandos de Flask qué paquete o módulo debe cargar como la aplicación principal (en este caso, la carpeta o paquete llamado flaskr). <br><br>
**¿Qué significa run --debug?**<br>
 Inicia el servidor de desarrollo local de Flask activando el modo de        depuración (debug=True). Esto habilita dos ventajas clave:
El servidor se recarga automáticamente cada vez que guardas cambios en el código.
Si ocurre un error en la aplicación, se muestra un depurador interactivo avanzado en el navegador.<br><br>

**¿Qué diferencia hay entre 127.0.0.1 y una dirección pública?**<br>
127.0.0.1 (localhost): Es una dirección de bucle invertido interna. Solo permite que tu propia computadora acceda al servicio web que está corriendo en ella (privado).
Dirección pública: Es una IP accesible desde cualquier dispositivo conectado a internet o a una red externa.<br><br>

**¿Dónde se guarda el usuario cuando hago Register?**<br>
Se guarda en la tabla user de la base de datos SQLite (instance/flaskr.sqlite). <br><br>



**¿Cómo sabe Flask que estoy logueado?**<br>
Mediante el uso de sesiones (session). Cuando un usuario inicia sesión correctamente, Flask guarda su ID de usuario en la cookie de sesión (session['user_id']), la cual está firmada criptográficamente para evitar manipulaciones y se envía en cada petición del navegador. <br><br>
**¿Dónde se guarda el post cuando pulso Save?**<br>
Se guarda en la tabla post de la base de datos SQLite, asociándolo mediante una clave foránea al ID del usuario que ha iniciado sesión (author_id). <br><br>
**¿Cómo recupera Flask los posts de la base de datos para mostrarlos?**<br>
Mediante una consulta SQL (por ejemplo, seleccionando los campos del post y uniéndolos con la tabla de usuarios para obtener el nombre del autor: SELECT p.*, username FROM post p JOIN user u ON p.author_id = u.id ORDER BY created DESC). Esta consulta se ejecuta en la vista principal (index) al renderizar la página. <br><br>
**¿Qué archivos del proyecto se encargan de Register, Login y Posts?**<br>
Register y Login: Se gestionan principalmente en el blueprint de autenticación ubicado en flaskr/auth.py, junto con sus plantillas HTML ubicadas en flaskr/templates/auth/.
Posts (Crear, Editar, Borrar, Ver): Se gestionan en el blueprint del blog ubicado en flaskr/blog.py, junto con sus plantillas HTML ubicadas en flaskr/templates/blog/.


