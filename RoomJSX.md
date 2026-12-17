RoomJsx es una clase para declarar elementos html desde javascript de forma reactiva. Se transpila a un [[Container]] automaticamente, y sus propiedades son observables: si cambias Content, Properties, Rows, Headers, Body u Options, el dom se repinta solo.

```javascript
var elemento = new RoomJsx({ "Type": "div", "Content": "Hola" });
elemento.Write("body");
```

## Constructor

```javascript
new RoomJsx({
    Type, Content, Properties = {}, Rows = [], Name, Value = "", Title, Required,
    Icon, Headers = [], Body = [], Options = [], TypeButton
})
```

+ **Type**: tipo de etiqueta o nombre de un helper (HInput, HButton, HTabla, Grid...). Es obligatorio, sin el lanza `RoomJsx() valores minimos de un objeto RoomJsx es RoomJsx({Type:''})`.
+ **Content**: texto o arreglo de textos/RoomJsx anidados. Un numero se convierte a string.
+ **Properties**: atributos de la etiqueta. `Properties.style` debe ser un objeto, se convierte a cadena css automaticamente.
+ **Name / Value / Title / Required**: para los helpers de controles (ver abajo).
+ **Icon**: clase de icono vectorial, usada en HLink y HButton.
+ **Rows**: arreglo bidimensional de celdas, para Type "Grid".
+ **Headers / Body**: arreglos bidimensionales, para Type "HTabla".
+ **Options**: arreglo de objetos `{Valor, Texto}`, para HComboBox y HRadioButon.
+ **TypeButton**: tipo del button, default "button".

Validaciones del constructor: Rows, Headers y Body deben ser arreglos bidimensionales o vacios; Options debe ser arreglo de objetos con Valor y Texto; Properties.style debe ser objeto.

Los Type que existen en [[Room]].Helpers se transpilán con ese helper (HInput, HPasword, HTextArea, HNumeric, HCalendar, HDateTime, HHours, HCheckBox, HFile, HLink, HComboBox, HButton, HRadioButon, HTabla, Grid). Cualquier otro Type se crea como etiqueta normal con Content y Properties.

## Metodos

+ **Write(query = "body", position)**: transpila a Container y escribe en el selector o elemento indicado.
+ **Html()**: devuelve el html (outerHTML) del elemento.
+ **GetElementDom()**: devuelve el elemento dom real del control (para helpers devuelve el input interno).
+ **RoomJsx.AddPropiedades(valor, Propiedades)**: envuelve un valor con propiedades, para filas y celdas con estilo en tablas y grids.

```javascript
var grid = new RoomJsx({ "Type": "Grid", "Rows": [] });
grid.Rows.push(RoomJsx.AddPropiedades(["fila 1", "fila 2"], { "style": { "display": "inline-flex" } }));
```

## Tabla con Ajax

Si `Properties.Ajax` esta definido, la HTabla se carga desde servidor automaticamente en onload:

```javascript
var tabla = new RoomJsx({
    "Type": "HTabla",
    "Headers": [["Nombre", "Edad"]],
    "Body": [["Juan", "30"]],
    "Properties": { "Ajax": true, "AjaxUrl": "datos.php" }
});
tabla.Write("body");
```

Al escribirse la tabla se dispara `CargarDatos`, que hace POST a `AjaxUrl` con FormData: `RoomJsxPaginaActual`, `RoomJsxFiltros` (json) y `RoomJsxOrders` (json). El servidor debe responder json con `Rows`, `PaginaActual`, `TotalPaginas`, `TotalRegistros` y opcionalmente `error`. La respuesta repinta el tbody y genera los controles de paginacion (botones `<<`, `<`, paginas adyacentes, `>`, `>>`) con los estilos de `RoomJsx.EstilosBotonesPaginacion`.

Metodos estaticos relacionados:

+ **RoomJsx.TablaAyaxCargar(Elemento, Url, Filtros, Orders, Pagina = 1)**: carga manual de una tabla.
+ **RoomJsx.BusquedaPaginacion(Elemnt, Pagina)**: paginar desde un control dentro de la tabla.

## Filtros y orden

```javascript
var filtro = RoomJsx.createFiltroTablaRoomJSX("filtroNombre", "Nombre");
var orden = RoomJsx.createOrderTablaRoomJSX("Edad");
```

+ **createFiltroTablaRoomJSX(controlIndentify, functionalFiltrin, propiedades = null, TablaDefault = null)**: crea un HInput tipo filtro. `functionalFiltrin` puede ser el nombre de la propiedad a filtrar o una funcion `CargarFiltros`. `TablaDefault` es el selector de la tabla donde aplica el filtro (si null, la tabla padre).
+ **createOrderTablaRoomJSX(functionalOrder, TablaDefault = null)**: crea un divisor ▲▼ que alterna ASC/DESC. `functionalOrder` puede ser el nombre de la propiedad a ordenar o una funcion `OrdenarTabla`.
+ **RoomJsx.BusquedaFiltros(Elemnt)** y **RoomJsx.OrdenarTabla(Elemnt)**: se usan internamente al cargar los controles; los filtros se recogen con clase RoomJsxFiltro y la tabla se recarga en pagina 1.