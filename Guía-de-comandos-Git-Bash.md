# DICCIONARIO DE COMANDOS (Git Bash)

---

## `pwd`

Significa:
Print Working Directory

Sirve para mostrar la carpeta en la que estamos trabajando.

Ejemplo:

```bash
pwd

```

---

## `ls`

Proviene de list.

Sirve para listar los archivos y carpetas de la ubicación actual.

Ejemplo:

```bash
ls

```

---

## `cd`

Proviene de:
change directory

Sirve para cambiar de carpeta.

Ejemplo:

```bash
cd flask

```

Para subir una carpeta:

```bash
cd ..

```

---

## `cat`

Proviene de concatenate.

Su función original es concatenar archivos, pero en este contexto lo utilizamos para mostrar el contenido de un archivo.

Ejemplo:

```bash
cat README.rst

```

---

## COMANDOS DE GIT

### `git`

Es el programa de control de versiones Git.

### `git clone`

clone significa "clonar".

Copia un repositorio Git existente en nuestro ordenador.

Ejemplo:

```bash
git clone https://github.com/pallets/flask.git

```

### `git status`

status significa "estado".

Muestra el estado actual del repositorio:

* Rama actual.
* Archivos modificados.
* Archivos preparados.
* Cambios pendientes.

Ejemplo:

```bash
git status

```

### `git remote`

remote significa "remoto".

Sirve para consultar o gestionar repositorios remotos asociados al repositorio local.

Ejemplo:

```bash
git remote -v

```

### `origin`

origin no es un comando.

Es el nombre que Git asigna normalmente al repositorio remoto desde el que hemos clonado.

En nuestro caso inicialmente:

* `origin` → repositorio oficial de Flask

Después:

* `origin` → nuestro repositorio de GitHub

### `git remote set-url`

set-url significa "establecer URL".

Permite cambiar la dirección del repositorio remoto.

Ejemplo:

```bash
git remote set-url origin https://github.com/TU_USUARIO/flask_tutorial_JC.git

```

### `git add`

add significa "añadir".

Añade cambios al área de preparación (staging area) para incluirlos en el próximo commit.

Ejemplo:

```bash
git add README.md

```

**IMPORTANTE:** `git add` no sube nada a GitHub.

### `git commit`

commit es un registro de cambios dentro del historial de Git.

Ejemplo:

```bash
git commit -m "Añadir mi nombre al README.md"

```

El cambio queda registrado en el repositorio local.

### `-m`

`-m` significa message.

Permite indicar el mensaje del commit.

Ejemplo:

```bash
git commit -m "Añadir mi nombre al README.md"

```

### `git push`

push significa literalmente "empujar".

En Git se utiliza para enviar nuestros commits locales al repositorio remoto.

Ejemplo:

```bash
git push -u origin main

```

### `-u`

Es la abreviatura de:
`--set-upstream`

Establece la relación entre nuestra rama local y la rama remota.

### `main`

Es el nombre de la rama principal que estamos utilizando.

En nuestro caso:

* `main` → rama principal

### `git log`

log significa "registro" o "historial".

Permite consultar el historial de commits.

Ejemplo:

```bash
git log -1 --oneline

```

### `--oneline`

Significa mostrar el historial de forma resumida, normalmente una línea por commit.

---

## PYTHON Y PIP

### `python`

Ejecuta el intérprete de Python.

Ejemplo:

```bash
python --version

```

### `-m`

Significa ejecutar un módulo de Python.

Ejemplo:

```bash
python -m pytest

```

En lugar de buscar un ejecutable llamado pytest, Python ejecuta directamente el módulo pytest.

### `pip`

Es el gestor de paquetes de Python.

El nombre suele interpretarse como:
Pip Installs Packages

Sirve para instalar paquetes y librerías de Python.

### `pip install`

install significa "instalar".

Ejemplo:

```bash
python -m pip install coverage

```

Instala el paquete coverage.

### `'.[test]'`

En:

```bash
python -m pip install '.[test]'

```

El punto `.` significa:
"el proyecto que está en la carpeta actual".

`[test]` indica las dependencias adicionales necesarias para ejecutar los tests.

Por eso este comando instala el proyecto Flaskr junto con sus dependencias de prueba.

---

## PYTEST

### `pytest`

pytest es una herramienta de testing para Python.

Permite ejecutar automáticamente las pruebas definidas en el proyecto.

Ejemplo:

```bash
python -m pytest

```

En nuestro caso:

* 24 pruebas → 24 correctas

---

## COVERAGE

### `coverage`

coverage es una herramienta que mide cuánto código se ha ejecutado durante los tests.

### `coverage run`

Ejemplo:

```bash
python -m coverage run -m pytest

```

Ejecuta los tests mientras registra la cobertura.

### `coverage report`

Ejemplo:

```bash
python -m coverage report

```

Muestra el informe de cobertura en la terminal.

### `coverage html`

Ejemplo:

```bash
python -m coverage html

```

Genera un informe HTML.

Archivo principal:
`htmlcov/index.html`

---

## FLASK

### `flask`

Flask es el framework web utilizado para crear la aplicación.

En nuestra práctica ejecutamos:

```bash
python -m flask

```

### `--app`

`--app` sirve para indicar a Flask qué aplicación debe utilizar.

Ejemplo:

```bash
python -m flask --app flaskr

```

Aquí indicamos que la aplicación es flaskr.

### `init-db`

init-db es un comando definido por Flaskr.

Sirve para inicializar la base de datos.

Ejemplo:

```bash
python -m flask --app flaskr init-db

```

### `run`

run significa "ejecutar" o "arrancar".

Sirve para iniciar el servidor de desarrollo de Flask.

Ejemplo:

```bash
python -m flask --app flaskr run

```

### `--debug`

Activa el modo de depuración. Ejemplo:

```bash
python -m flask --app flaskr run --debug

```

En desarrollo permite recargar la aplicación cuando se modifica el código y proporciona información adicional para detectar errores.

No debe utilizarse como configuración de producción.

### `127.0.0.1`

Es la dirección de loopback del ordenador. Significa: "este mismo ordenador".

Por eso:
`[http://127.0.0.1:5000](http://127.0.0.1:5000)`
permite acceder al servidor Flask que está funcionando en nuestro propio PC.

### `localhost`

localhost significa literalmente: "el ordenador local".

Por eso:
`http://localhost:5000`
y:
`[http://127.0.0.1:5000](http://127.0.0.1:5000)`
hacen referencia al servidor local.

### `5000`

Es el puerto en el que Flask está escuchando en esta práctica.

Por tanto:

* `127.0.0.1` → nuestro ordenador
* `5000` → puerto utilizado por Flask

### `Ctrl + C`

No es un comando de Git.

En la terminal se utiliza para interrumpir/detener el proceso que está ejecutándose.

En nuestro caso: `Ctrl + C` detiene el servidor Flask.