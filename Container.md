La funcionalidad del container es poder maquetar de manera sencilla usando codigo de javascript.

Cierto es que ya se pueden crear etiquetas en javascript, solo que termina siendo algo metódico el crear por medio de javascript vanilla.

Por ejemplo si intentamos realizar un input con javascript vanilla agregandole un id y valor posterior a esto pintarlo en el body.

**[[Tips and tricks|Tip]]: En la consola del explorador se puede colocar los códigos proporcionados y asi realizar pruebas, siempre y cuando se importe la librería.**

```javascript
var input =document.createElement("input");

input.type="text";

input.value="valor"

input.id="IdInput";

var body = document.body;

body.appendChild(input);
```

Ahora veamos como se manejaria con container's
```javascript
var input = new Container("","input",{"type":"text","value":"valor","id":"IdInput"});

input.Write("body");
```

Container es una clase que te pide ciertos valores en su constructor:
+ Content (Contenido dentro de la etiqueta).
+ Type (Tipo de etiqueta).
+ ObjetosHtmls (Atributos para la etiqueta).

De principio parecen ser exactamente los mismo, la diferencia es la recursividad del container así como su flexibilidad, por ejemplo si queremos hacer un div con un cierto texto y un párrafo el código seria el siguiente.

```javascript
var div = new Container(["esto es un div"],"div");

div.Content.push(new Container("Esto es un parrafor dentro del div","p"));

div.Write("body");
```

Como podemos ver el Content del Container puede resibir los siguiente datos:
+ String (con el cual le podemos dar un texto o html, para tener un buen control del maquetado esto ultimo no es recomendado).
+ Otro Container ( esto de forma recursiva hasta el infinito).
+ Un arreglo (arreglo con string o Container's).


Ahora nos enfocaremos en elementos relaiconado con el Container.
+ [[Helpers]].
+ [[Bindings]].
+ [[RoomJSX]].