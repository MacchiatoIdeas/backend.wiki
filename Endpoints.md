## Endpoints root:

```
http://127.0.0.1:8000/material/
http://127.0.0.1:8000/exercises/
http://127.0.0.1:8000/courses/
http://127.0.0.1:8000/users/
http://127.0.0.1:8000/gallery/
```

## Endpoints no listados:

```
http://127.0.0.1:8000/exercises/recommended/(?P<subject>\w+)
http://127.0.0.1:8000/exercises/myanswers/(?P<id_ejercicio>[0-9]+)
http://127.0.0.1:8000/users/teachers/register
http://127.0.0.1:8000/users/students/register
http://127.0.0.1:8000/users/me/
```

## Búsqueda

En los siguientes endpoints se pueden realizar búsquedas asignando el parámetro `s`:

```
http://127.0.0.1:8000/exercises/exercises/?s=hola
http://127.0.0.1:8000/material/contents/?s=hola
http://127.0.0.1:8000/material/guide/?s=hola
```

## API de material

Notar que el campo `text` debe tener un JSON con [schema de entries](https://github.com/MacchiatoIdeas/backend/wiki/Schemas#schema-de-entries).

* Crear (`POST`) `http://127.0.0.1:8000/material/contents/`
* Listado (`GET`) `http://127.0.0.1:8000/material/contents/`
