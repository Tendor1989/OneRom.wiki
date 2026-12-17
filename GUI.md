GUI de la libreria: alertas de notificacion e iconos vectoriales.

## HAlerta

```javascript
HAlerta = function (type, message, permanent = false)
```

Muestra una alerta fija en la esquina superior derecha del documento.

+ **type**: "error" (fondo rojo claro, icono de warning), "success" (fondo verde claro, icono de checkmark) o cualquier otro valor = informativo (fondo azul claro, icono info).
+ **message**: texto de la alerta.
+ **permanent**: si false, la alerta se retira sola a los 6 segundos; si true, queda hasta que el usuario la cierra.

```javascript
HAlerta("success", "Guardado");
HAlerta("error", "Fallo al guardar");
```

Cada alerta tiene su propia X para cerrarla. Al abrir la primera alerta aparece un boton global para cerrarlas todas; el contador vive en `window.Hmensajeinfo3W`.

## QuitarMensaje

```javascript
Room.QuitarMensaje(Target);
```

Retira con fundido la primera alerta que coincida con el selector Target, y sigue con las restantes.

## Iconos vectoriales

La carpeta `IconosVectoriales/` trae la fuente icomoon (`style.css` y `fonts/`). Las clases de icono empiezan con `icon3W-` (por ejemplo `icon3W-info`, `icon3W-warning`, `icon3W-checkmark2`).

Los helpers [[RoomJSX]].HLink y HButton aceptan `Icon` para poner un icono dentro del control:

```javascript
new RoomJsx({ "Type": "HButton", "Value": "Guardar", "Icon": "icon3W-checkmark2" });
```

El catalogo completo de iconos esta en `IconosVectoriales/demo.html`.