# PRÁCTICA FLASKR — GIT, GITHUB Y EJECUCIÓN EN LOCAL

---

## OBJETIVO

El objetivo de la práctica es clonar el proyecto Flask, crear una copia propia en GitHub, modificar el README con nuestro nombre, hacer un commit y un push, y conseguir que el tutorial Flaskr funcione en nuestro ordenador.

Al finalizar debemos haber conseguido:
Clonar Flask → crear nuestro repositorio → modificar README → commit → push → instalar dependencias → ejecutar tests → comprobar coverage → inicializar BD → arrancar Flask → probar Flaskr en localhost.

---

## 1. PREPARAR EL PC

Necesitamos:

* Git.
* Python.
* Cuenta de GitHub.
* Visual Studio Code, recomendado.
* Internet.

Comprobar Git:

```bash
git --version

```

Comprobar Python:

```bash
python --version

```

Si ambos comandos muestran una versión, podemos continuar.

---

## 2. IR A LA CARPETA DE PROYECTOS

Primero debemos situarnos en la carpeta donde queremos guardar el proyecto.

En nuestro PC de casa utilizamos:
`C:\Users\orang\Desktop\Provençana\Entornos de Desarrollo\Proyectos`

En otro ordenador la ruta probablemente será diferente.

En Git Bash:

```bash
cd "C:/Users/NOMBRE_USUARIO/Desktop/Proyectos"

```

Si la carpeta contiene espacios, debemos utilizar comillas.

Podemos comprobar dónde estamos con:

```bash
pwd

```

Y podemos ver qué hay dentro con:

```bash
ls

```

---

## 3. CLONAR FLASK

El profesor proporciona esta ubicación del tutorial:
`[https://github.com/pallets/flask/tree/main/examples/tutorial](https://github.com/pallets/flask/tree/main/examples/tutorial)`

**IMPORTANTE:** no clonamos solamente la carpeta examples/tutorial. Clonamos el repositorio completo de Flask.

Desde nuestra carpeta de proyectos:

```bash
git clone https://github.com/pallets/flask.git

```

Después:

```bash
cd flask

```

La carpeta tendrá una estructura parecida a:

* `flask/`
* `docs/`
* `examples/`
* `src/`
* `tests/`
* `README.md`
* `pyproject.toml`
* `...`

El repositorio Git está en la carpeta flask.

**NO** debemos crear otro repositorio Git dentro de `examples/tutorial`.

---

## 4. CREAR NUESTRO REPOSITORIO EN GITHUB

En GitHub creamos un repositorio **NUEVO**.

Ejemplo:
`flask_tutorial_JC`

Al crearlo debe estar vacío:

* No añadir README.
* No añadir .gitignore.
* No añadir licencia.

Esto es importante porque ya tenemos el proyecto localmente.

La URL será similar a:
`[https://github.com/TU_USUARIO/flask_tutorial_JC.git](https://github.com/TU_USUARIO/flask_tutorial_JC.git)`

---

## 5. CAMBIAR EL REMOTE ORIGIN

Al hacer git clone, Git configura automáticamente un repositorio remoto llamado origin.

Comprobamos cuál es:

```bash
git remote -v

```

Inicialmente será el repositorio oficial de Flask:
`[https://github.com/pallets/flask.git](https://github.com/pallets/flask.git)`

Como ahora queremos trabajar con nuestro propio repositorio, cambiamos origin:

```bash
git remote set-url origin https://github.com/TU_USUARIO/flask_tutorial_JC.git

```

Ejemplo:

```bash
git remote set-url origin https://github.com/JonnyBcN/flask_tutorial_JC.git

```

Comprobamos:

```bash
git remote -v

```

Ahora origin debe apuntar a nuestro repositorio.

---

## 6. MODIFICAR README.MD

El profesor pide hacer un commit modificando README.md y añadiendo nuestro nombre.

El archivo correcto es:
`flask/README.md`

**NO** debemos confundirlo con:
`flask/examples/tutorial/README.rst`

Abrimos README.md con VS Code y añadimos nuestro nombre.

Ejemplo:
Nombre: TU NOMBRE

Guardamos el archivo.

---

## 7. COMPROBAR, HACER COMMIT Y SUBIR A GITHUB

Antes de hacer el commit es recomendable comprobar qué ha detectado Git:

```bash
git status

```

Debería aparecer que README.md ha sido modificado.

Añadimos el archivo:

```bash
git add README.md

```

Creamos el commit:

```bash
git commit -m "Añadir mi nombre al README.md"

```

Antes del push es recomendable volver a comprobar:

```bash
git status

```

También podemos comprobar el último commit:

```bash
git log -1 --oneline

```

Cuando todo esté correcto:

```bash
git push -u origin main

```

Después podemos entrar en GitHub y comprobar que el código aparece en nuestro repositorio.

**IMPORTANTE:** antes de hacer un push, conviene comprobar siempre `git status` y, si es necesario, `git remote -v`, para asegurarnos de que estamos subiendo los cambios al repositorio correcto.

---

## 8. ENTRAR EN EL TUTORIAL

Desde la raíz del repositorio flask:

```bash
cd examples/tutorial

```

Aquí encontraremos aproximadamente:

* `flaskr/`
* `tests/`
* `LICENSE.txt`
* `pyproject.toml`
* `README.rst`

El README que debemos seguir para el tutorial es:
`examples/tutorial/README.rst`

Podemos visualizarlo con:

```bash
cat README.rst

```

---

## 9. INSTALAR LAS DEPENDENCIAS DE TEST

Desde `examples/tutorial`:

```bash
python -m pip install '.[test]'

```

Este comando instala el proyecto flaskr y las dependencias necesarias para ejecutar sus pruebas.

En nuestro PC aparecieron entre ellas Flask y pytest.

**NOTA:** en nuestro ordenador pytest estaba instalado, pero el comando pytest directamente no funcionaba porque la carpeta donde estaba pytest.exe no estaba incluida en el PATH.

Por eso utilizamos:

```bash
python -m pytest

```

en lugar de:

```bash
pytest

```

La misma idea se aplica a Flask:

```bash
python -m flask

```

en lugar de:

```bash
flask

```

Utilizar `python -m` garantiza que estamos ejecutando el módulo utilizando el Python con el que hemos instalado las dependencias.

---

## 10. EJECUTAR LOS TESTS

Ejecutamos:

```bash
python -m pytest

```

Los tests están dentro de la carpeta:
`tests/`

En nuestra ejecución se encontraron 24 pruebas y todas pasaron:
`24 passed`

Esto significa que las pruebas automáticas del proyecto se ejecutaron correctamente.

No debemos ignorar errores si aparecen en otro ordenador. Si falla algún test, hay que leer el mensaje de error y averiguar la causa.

---

## 11. COVERAGE

El README permite ejecutar los tests midiendo la cobertura del código.

Si coverage no está instalado:

```bash
python -m pip install coverage

```

Después:

```bash
python -m coverage run -m pytest

```

Esto ejecuta los tests y, además, registra qué partes del código han sido ejecutadas.

Para ver el informe:

```bash
python -m coverage report

```

En nuestra ejecución obtuvimos:
`TOTAL ... 100%`

También podemos generar un informe visual HTML:

```bash
python -m coverage html

```

Se crea:
`htmlcov/index.html`

Podemos abrir ese archivo en un navegador.

**RESUMEN:**

* `pytest` → comprueba que las pruebas funcionan.
* `coverage` → mide qué partes del código han sido ejecutadas durante esas pruebas.

---

## 12. INICIALIZAR LA BASE DE DATOS

Seguimos dentro de:
`flask/examples/tutorial`

Ejecutamos:

```bash
python -m flask --app flaskr init-db

```

El resultado esperado es:
`Initialized the database.`

Este comando ejecuta el comando `init-db` definido por la propia aplicación Flaskr y prepara su base de datos.

---

## 13. ARRANCAR FLASK

Ejecutamos:

```bash
python -m flask --app flaskr run --debug

```

Si todo funciona correctamente aparecerá algo parecido a:

* `- Serving Flask app 'flaskr'`
* `- Debug mode: on`
* `- Running on [http://127.0.0.1:5000](http://127.0.0.1:5000)`

La aplicación ya está funcionando en nuestro ordenador.

La terminal donde está ejecutándose Flask debe permanecer abierta.

---

## 14. PROBAR FLASKR EN EL NAVEGADOR

Abrimos:
`[http://127.0.0.1:5000](http://127.0.0.1:5000)`

También podemos utilizar:
`http://localhost:5000`

Debe aparecer la aplicación Flaskr.

En la página encontraremos opciones como:

* Register
* Log in
* Posts

Esto confirma que la aplicación Flaskr está funcionando en local.

---

## 15. PROBAR REGISTER, LOGIN Y POSTS

Para comprobar que la aplicación funciona realmente:

1. Pulsar Register.
2. Crear un usuario de prueba.
3. Hacer Log in.
4. Crear un nuevo Post.
5. Introducir un título.
6. Introducir el contenido.
7. Pulsar Save.
8. Comprobar que el Post aparece en la sección correspondiente.

Por ejemplo:

* Title: `Mi primer post`
* Body: `Prueba del tutorial Flaskr.`

El recorrido que hemos comprobado es:
Register → Login → Crear Post → Save → Mostrar Post

No es necesario utilizar datos personales reales para esta prueba.

---

## 16. DETENER FLASK

Cuando terminemos de utilizar Flaskr, volvemos a la terminal donde está ejecutándose Flask.

Pulsamos:
`Ctrl + C`

Esto detiene el servidor.

**NO** elimina:

* El proyecto.
* La base de datos.
* El usuario.
* Los posts.
* El repositorio Git.

Simplemente detiene el servidor local.

Para volver a arrancarlo:

```bash
python -m flask --app flaskr run --debug

```

---

## 17. USAR DOS TERMINALES

Cuando Flask está funcionando, la terminal queda ocupada ejecutando el servidor.

Podemos abrir otra terminal para seguir utilizando Git Bash.

Ejemplo:

* **Terminal 1:** Flask ejecutándose en `[http://127.0.0.1:5000](http://127.0.0.1:5000)`
* **Terminal 2:** Comandos Git como `git status`.

No debemos pulsar `Ctrl + C` en la Terminal 1 si queremos mantener Flask funcionando.

---

## 18. COMPROBACIÓN FINAL DE GIT

Cuando terminemos, podemos volver a la raíz del repositorio:

```bash
cd ../..

```

y ejecutar:

```bash
git status

```

Lo ideal es obtener:
`nothing to commit, working tree clean`

Esto significa que Git no detecta cambios pendientes.

**IMPORTANTE:** si hemos modificado archivos después del último commit, debemos comprobarlos antes de hacer otro add, commit y push.

Nunca conviene hacer un `git add .` o un `git push` sin saber primero qué cambios tenemos.

---

## 19. RESUMEN COMPLETO DE COMANDOS

Esta es la secuencia principal para repetir la práctica desde cero.

Comprobar herramientas:

```bash
git --version
python --version

```

Ir a proyectos:

```bash
cd "RUTA_DE_TU_CARPETA_DE_PROYECTOS"

```

Clonar:

```bash
git clone https://github.com/pallets/flask.git

```

Entrar:

```bash
cd flask

```

Comprobar remote:

```bash
git remote -v

```

Cambiarlo:

```bash
git remote set-url origin https://github.com/TU_USUARIO/flask_tutorial_JC.git

```

Comprobar:

```bash
git remote -v

```

Después de modificar README.md:

```bash
git status

```

Añadir:

```bash
git add README.md

```

Commit:

```bash
git commit -m "Añadir mi nombre al README.md"

```

Comprobar:

```bash
git status

```

Subir:

```bash
git push -u origin main

```

Entrar en el tutorial:

```bash
cd examples/tutorial

```

Instalar dependencias:

```bash
python -m pip install '.[test]'

```

Tests:

```bash
python -m pytest

```

Instalar coverage:

```bash
python -m pip install coverage

```

Tests + coverage:

```bash
python -m coverage run -m pytest

```

Informe:

```bash
python -m coverage report

```

Informe HTML:

```bash
python -m coverage html

```

Inicializar BD:

```bash
python -m flask --app flaskr init-db

```

Arrancar Flask:

```bash
python -m flask --app flaskr run --debug

```

Abrir:
`[http://127.0.0.1:5000](http://127.0.0.1:5000)`

Detener:
`Ctrl + C`