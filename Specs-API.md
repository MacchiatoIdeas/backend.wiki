# Endpoints

## API de material

### `http://127.0.0.1:8000/material/contents/`

(Debería ser profe para que funcione esto)

```json
{
    "unit": <id_unidad>,
    "subtitle": "Texto subtítulo",
    "summary": "Texto sumario",
    "text": "JSON en forma de string con schema de entries."
}
```
# Schemas

## Schema de entries

El schema de entries es una lista de elementos que están presentes en los campos `text` de los Content y los campos  `text` de los AutomatedExercise. Los elementos pueden ser de tres tipos, `"text"`, `"image"` y `"geogebra"`.

Ejemplo de string:
```
[{"schema":"text","text":"Esto es texto con $$x_2$$ Latex"},
{"schema":"geogebra","image":"4FAB323...","editable":"5E310..."},
{"schema":"text","text":"Esto es más texto."},
{"schema":"image","url":"https://onehdwallpaper.com/wp-content/uploads/2016/04/Happy-Wallpapers-Free-Download-624x351.jpg"}]
```
