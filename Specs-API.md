# Endpoints

## API de material

### `http://127.0.0.1:8000/material/contents/`

(Debería ser profe para que funcione esto)

#### Creación (`POST`)

```json
{
    "unit": <id_unidad>,
    "subtitle": "Texto subtítulo",
    "summary": "Texto sumario",
    "text": "JSON en forma de string con schema de entries."
}
```

Refererirse a los [schemas](https://github.com/MacchiatoIdeas/backend/wiki/Schemas#schemas).