La libreria agrega metodos utiles al prototipo de varios objetos nativos.

## sleep

```javascript
sleep = function (ms) {
    return new Promise(resolve => setTimeout(resolve, ms));
}
```

Pausa en milisegundos dentro de funciones async.

```javascript
async function main() {
    await sleep(100);
    console.log("sigue despues de 100ms");
}
```

## String

+ **replaceAll(search, replacement)**: sustituye todas las coincidencias (equivalente al nativo moderno).
+ **includesAll(Arreglo)**: true si la cadena contiene alguno de los valores del arreglo.

## Date

**toString(Format = "yyyy/mm/dd")**: formatea la fecha con los tokens `yyyy`, `mm`, `dd`, `hh`, `MM` (minutos) y `ss`.

```javascript
new Date().toString("dd/mm/yyyy hh:MM");
```

## FormData

**add(Nombre, Objeto, ArregloPropiedadesQuitar = [])**: agrega al FormData. Si el valor es objeto, lo agrega como json; las propiedades listadas en ArregloPropiedadesQuitar se excluyen del json (util para quitar controles del [[Door]] antes de enviar).

```javascript
var Dataform = new FormData();
Dataform.add("Dir", Door.Dir);
```

## Element

**parentElementSpecific(Control)**: devuelve el primer elemento padre cuyo tagName coincida con Control.

```javascript
document.querySelector("#miInput").parentElementSpecific("table");
```

## Consola

**console.tablaDoor(Objeto)**: imprime el objeto como tabla en la consola.

```javascript
console.tablaDoor(Door);
```