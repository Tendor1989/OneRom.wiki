Room es el objeto central de la libreria. Guarda los componentes, los bindings registrados y las propiedades observadas del [[Door]].

```javascript
Room.Furniture        // nombres de propiedades del Door que estan observadas
Room.FuncionesBinding // bindings registrados (codigo y funciones)
Room.Components       // mapa nombre -> Component
```

## Componentes

Todo elemento con atributo [[Atributos especiales|x-component]] se convierte en un Component al cargar la pagina. Cada Component tiene:

+ **Paint(Container, CleanOtherContainers = true, CleanDoor = false, CleanContainers = true)**: pinta un [[Container]] o [[RoomJSX|RoomJsx]] dentro del componente con fundido de entrada. Limpia los demas componentes y opcionalmente el [[Door]] y el componente actual.
+ **Clear()**: vacía el html del componente.

## Metodos principales

+ **Room.Restart()**: revisa los controles `[x-component] [x-value]` no leidos y construye el [[Door]].
+ **Room.RestartComponents()**: registra componentes nuevos, ejecuta los codigos `x-start`, dispara los onload pendientes y reconstruye las propiedades del Door.

La libreria ejecuta RestartComponents automaticamente con un [[Atributos especiales|MutationObserver]] (ReadyRom) cada vez aparece un `[x-component]` nuevo, asi los componentes declarados desde javascript se registran solos.

## ReadyRom

```javascript
ReadyRom("[x-component]", function () {
    console.log("componente listo");
});
```

Observa el documento y ejecuta la funcion por cada elemento que coincida con el selector, una sola vez por selector.

## RoomMain

Si defines `window.RoomMain` existe, la libreria lo llama automaticamente unos 300ms despues de cargar (mas 50ms por cada componente). Es el punto de entrada tipico para tu codigo de inicio:

```javascript
function RoomMain() {
    console.log("todo listo", Door);
}
```