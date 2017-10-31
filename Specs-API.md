# Endpoints

## API de material

### `http://127.0.0.1:8000/material/contents/`

(Debería ser profe para que funcione esto)

#### Listado (`GET`)

```
[
  {
    "id": 3,
    "unit": 1,
    "title": "Popkis",
    "summary": "asdasd",
    "text": "[{\"schema\":\"text\",\"text\":\"Esto es texto con $$x_2$$ Latex\"},\r\n{\"schema\":\"geogebra\",\"image\":\"4FAB323...\",\"editable\":\"5E310...\"},\r\n{\"schema\":\"text\",\"text\":\"Esto es más texto.\"},\r\n{\"schema\":\"image\",\"url\":\"https://onehdwallpaper.com/wp-content/uploads/2016/04/Happy-Wallpapers-Free-Download-624x351.jpg\"}]",
    "author": {
        "id": 2,
        "first_name": "Juan",
        "last_name": "Pérez",
        "email": ""
    },
    "comments": [],
    "moment": "2017-10-31T02:08:32.427926Z"
  },
  ...
]
```

#### Creación (`POST`)

```json
{
    "unit": <id_unidad>,
    "title": "Texto subtítulo",
    "summary": "Texto sumario",
    "text": "JSON en forma de string con schema de entries."
}
```

Refererirse a los [schemas](https://github.com/MacchiatoIdeas/backend/wiki/Schemas#schemas).