## Schema de entries

El schema de entries es una lista de elementos que están presentes en los campos `text` de los Content y los campos  `text` de los AutomatedExercise. Los elementos pueden ser de cuatro tipos, `"text"`, `"title"`, `"image"` y `"geogebra"`.

Ejemplo de string:
```
[{"schema":"text","text":"Esto es texto con $$x_2$$ Latex"},
{"schema":"geogebra","image":"4FAB323...","editable":"5E310..."},
{"schema":"text","text":"Esto es más texto."},
{"schema":"title","title":"Esto es un título."},
{"schema":"image","url":"https://onehdwallpaper.com/wp-content/uploads/2016/04/Happy-Wallpapers-Free-Download-624x351.jpg"}]
```

## Schema de exercises

El esquema de exercises es uno de los siguientes:

```
{"schema":"alternatives","alts":["alt1","alt2",...]}
{"schema":"matching","sideA":["sa1","sa2",...],"sideB":["sb1","sb2",...]}
{"schema":"completion","text":"Texto con símbolos ?? cada vez que hay un ítem por rellenar ?? yey!"}
{"schema":"trueorfalse","sentences":["sentence1","sentence2",...]}
{"schema":"written"}
```
### answers

Cada uno de los schemas anteriores tiene un schema de answers asociado (tanto para la respuesta correcta almacenada en el ejercicio como para las respuestas de los alumnos):

```
{"schema":"alternatives","answer":0}
{"schema":"matching","matchs":[3,1,0,2,...]}
{"schema":"completion","words":["word1","word2",...]}
{"schema":"trueorfalse","choices":[true,true,false,...]}
{"schema":"written","draft":"Because I am a badass this is my solution $$\frac{20}{x}$$"}
```
