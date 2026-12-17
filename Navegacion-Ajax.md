OneRom trae una funcion Ajax y un sistema de navegacion que conserva el [[Door]] entre paginas sin recargar el documento.

## Ajax

```javascript
Ajax = function (Url, Data, Success, Metod = "POST", RetrivalJson = true)
```

+ **Url**: destino del POST/GET.
+ **Data**: FormData con los objetos a enviar (puede ser null).
+ **Success**: funcion que recibe la respuesta. Si la respuesta es json se pasa ya parseada; si RetrivalJson es true y el parseo falla se llama a AjaxFailServidor y se pasa el texto crudo.
+ **Metod**: "POST" o "GET", default POST.
+ **RetrivalJson**: si false, un parseo fallido no se reporta.

Solo se procesa el estado 200; cualquier otro estado llama a `AjaxFailServidor`.

```javascript
var Call = new Ajax("GET.txt", null, CargarContenido, "GET", false);
Call.Send();
```

Metodos y callbacks del objeto:

+ **Send()**: envia la peticion. Agrega la cookie `tab_session_id` y llama a `AjaxStartServidor`.
+ **UpdateProgress(evt)**: progreso de la subida (personalizable).
+ **TransferComplete(event)**: transferencia terminada.
+ **TransferFailed(event)**: fallo de transferencia.
+ **TransferCanceled(event)**: envio cancelado.

Hooks globales de depuracion (activan con [[Door]].Debug = true): **AjaxStartServidor**, **AjaxFinallyServidor** y **AjaxFailServidor**.

## Navegacion Ajax

La navegacion guarda el estado de navegador (history) con el [[Door]] y el metodo de la pagina, y al navegar con el boton atras/adelante del explorador restaura el Door desde el estado.

+ **ActivaNavegacionAjax(PaginaInicio)**: se llama al cargar la pagina. Lee el parametro `M` de la url; si existe y es distinto de PaginaInicio, restaura el [[Door]] desde sessionStorage y ejecuta `window[M]` con los argumentos, luego [[Room]].Restart. Si no, ejecuta PaginaInicio con los argumentos.
+ **CargarPaginaNavegacionAjax(Door, ParamUrl, EsInicio = false)**: guarda el [[Door]] en sessionStorage y mete el estado al historial (`pushState` o `replaceState` si es la pagina de inicio).

Parametros de la url:

+ **M**: metodo a ejecutar (nombre de funcion global).
+ **F** y **_f**: ignorados por la libreria.
+ Los demas parametros se pasan como argumentos al metodo (parametro repetido = arreglo de valores).

Ejemplo completo:

```javascript
function main() {
    ActivaNavegacionAjax("inicio");
}

function irALista() {
    CargarPaginaNavegacionAjax(Door, "M=lista", false);
    lista();
}

function lista() {
    // pintar la lista con Door y lo que llegue por url
}
```