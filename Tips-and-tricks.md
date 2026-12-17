Uso de la consola del explorador:

En la consola del explorador web se puede usar todo tipo de comandos que te ayudaran a utilizar la biblioteca por ejemplo intenta usar el siguiente codigo:

```javascript
Door;//Te mostrara el objeto Door como los elementos

new Container("Prueba","div");//Te mostrara los valores que se le deverian agregar al constructor asi como los valores proporcionado 
```

## Room.Live

`Room.Live(RutaPantalla)` activa un modo de desarrollo: agrega un icono de recarga y un textarea fijo en la esquina superior derecha. Al pulsar el icono se vuelve a cargar el script de la pantalla indicada y se ejecutan los comandos escritos en el textarea (separados por `;`).

```javascript
Room.Live("src/mi_pantalla.js");
```

Solo se activa una vez por pagina (se ignora si el icono ya existe).