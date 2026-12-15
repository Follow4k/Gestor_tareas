# Gestor de Tareas

Gestor de tareas hecho en Python con las acciones básicas (CRUD): crear, ver, marcar como hecha y borrar tareas. Los datos se guardan en una base SQLite.

Se puede usar de dos formas: desde un **menú por consola** o a través de una **API REST** hecha con FastAPI. Incluye **12 tests automatizados** con pytest que verifican el funcionamiento de la API, incluyendo casos de error.

## Tecnologías

- Python
- SQLite
- FastAPI y Pydantic
- Uvicorn
- pytest

## Estructura del proyecto

```
Gestor_tareas/
├── main.py            # Menú por consola
├── api.py             # API REST con FastAPI
├── test_api.py        # Tests automatizados de la API
├── requirements.txt   # Dependencias del proyecto
└── .gitignore         # Archivos que no se suben a GitHub
```

## Instalación

1. Clonar el repositorio.
2. Instalar las dependencias:

```bash
python -m pip install -r requirements.txt
```

## Uso

### Desde la consola

```bash
python main.py
```

Se abre un menú con las opciones:

```
1. Agregar tareas  2. Ver tareas  3. Marcar como hecha  4. Borrar tarea  5. Salir
```

Para salir se puede escribir `5` o `salir`.

### Desde la API

Levantar el servidor:

```bash
python -m uvicorn api:app --reload
```

Con la API corriendo, la documentación interactiva para probar todos los endpoints está en:

```
http://127.0.0.1:8000/docs
```

| Método | Ruta | Qué hace | Respuesta |
|---|---|---|---|
| `GET` | `/` | Mensaje de bienvenida | 200 |
| `GET` | `/tareas` | Lista todas las tareas | 200 |
| `POST` | `/tareas` | Crea una tarea | 201, o 422 si la descripción no es válida |
| `PUT` | `/tareas/{id}/hecha` | Marca una tarea como hecha | 200, o 404 si no existe |
| `DELETE` | `/tareas/{id}` | Borra una tarea | 200, o 404 si no existe |

Para crear una tarea, el cuerpo del pedido es:

```json
{ "descripcion": "comprar pan" }
```

La descripción no puede estar vacía, tener solo espacios ni superar los 100 caracteres. Los espacios de los costados se eliminan automáticamente.

## Tests

Para correr todos los tests:

```bash
python -m pytest -v
```

Cada test usa una base de datos temporal y vacía, así que los tests no modifican la base de datos real (`tareas.db`) y no dependen unos de otros.

Los 12 tests cubren todos los endpoints de la API:

- Crear una tarea, y rechazar descripciones vacías, con solo espacios o de más de 100 caracteres.
- Limpiar los espacios de los costados de la descripción.
- Marcar como hecha y borrar una tarea, verificando el cambio en la base.
- Responder 404 al marcar o borrar una tarea que no existe, o al pedir una ruta inexistente.

## Bugs encontrados y corregidos

### 1. El menú no salía con la opción 5
- **Problema:** el menú mostraba "5. Salir", pero solo salía si escribías la palabra "salir".
- **Solución:** cambié la condición para que acepte las dos opciones: `5` o `salir` (en mayúsculas o minúsculas).

### 2. El programa se rompía con letras
- **Problema:** al marcar o borrar una tarea, si escribías letras en vez de un número, el programa se cerraba con un `ValueError`.
- **Solución:** agregué `try` / `except ValueError` para avisar que no es un número y seguir funcionando.

### 3. No avisaba si la tarea no existía
- **Problema:** al marcar o borrar una tarea inexistente, el programa no hacía nada y no avisaba.
- **Solución:** uso `cursor.rowcount` para saber cuántas filas modificó la base. Si es 0, avisa que la tarea no existe.

### 4. Se podían agregar tareas vacías
- **Problema:** se podían agregar tareas vacías o con solo espacios.
- **Solución:** uso `.strip()` para sacar los espacios de los costados y rechazo la tarea si queda vacía.

### 5. La API fallaba si no existía la tabla
- **Problema:** la tabla solo la creaba `main.py`. Si se levantaba la API primero, respondía error 500.
- **Solución:** agregué en `api.py` una función que crea la tabla al arrancar, con `CREATE TABLE IF NOT EXISTS`.

### 6. Faltaban archivos de configuración del proyecto
- **Problema:** no se sabía qué instalar, y se subían a GitHub la base de datos local y archivos de caché.
- **Solución:** agregué `requirements.txt` para una instalación fácil, y `.gitignore` para no subir `tareas.db`, `__pycache__` ni `.pytest_cache`.

### 7. La API aceptaba descripciones inválidas
- **Problema:** la API aceptaba descripciones vacías, con solo espacios o de más de 100 caracteres.
- **Solución:** agregué reglas con `Field` y `ConfigDict` de Pydantic. Lo resolví con TDD: primero escribí los tests que fallaban y después corregí el código hasta que pasaron.




## Uso de IA

Hice este proyecto con Claude (Anthropic) como tutor. Configuré una skill de
"modo tutor" para que me explicara cada concepto y me diera pistas en lugar
de resolver todo directamente.

- **La IA:** revisó el proyecto e identificó los bugs, me explicó conceptos
  (cursor de SQLite, códigos HTTP, fixtures de pytest, TDD) y me dio parte del
  código cuando era algo nuevo para mí. También me ayudó a redactar este README.
- **Yo:** corregí los bugs, reproduje cada error antes de arreglarlo, escribí
  la mayoría de los tests y verifiqué que cada uno fallara antes de pasar.

Mi objetivo fue entender cada línea del proyecto y poder explicarla.