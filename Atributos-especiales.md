La librería de toda de ciertas etiquetas para manipular de una forma mas comoda como lo hace la librería de angular .js .

### x-component

El uso de **x-component** como atributo en el HTML es identificar que el elemento HTML será administrado por la librería

```html
<div x-component="ComponentePrincipal" >
</div>
```


### x-start

El atributo x-start es utilizado para ejecutar código javascript como si de un evento load se tratase.

```html
<div x-component="ComponentePrincipal" x-start="main();">
</div>
```

### x-value

El atributo x-value es utilizado para administrar el elemento html como si de un objeto se tratase dígase el valor del control se podría acceder sin tener que buscar a dicho control primero, la forma en que se agregaría a la biblioteca serian en el [[Door]].

**Nota: para que se vincule el control con [[Door]] es requerido que el control se encuentre en un bloque que contenga el atributo x-component.**

```html
<input id="Nombre" x-value="Nom">
```



En el siguiente codigo de ejemplo muestra las funcionalidades de los atributos expuestos anteriormente.

**Nota: Para mas usos del [[Door]] favor de consultar la documentacion de este**
```html
<!DOCTYPE html>

<html>

  

<head>

    <script src="https://cdn.jsdelivr.net/gh/Tendor1989/OneRom/OneRom/src/OneRom.js" type="text/javascript"></script>

  

    <meta charset="utf-8">

</head>

<body x-component="formulario" x-start="main();">
    <br>
    <br>

    <label>
        Nombre
    </label>
    <input type="text" x-value="Nombre" onchange="CambiaNombre();" />
    <hr>
    <br>
    <label>
        Apellidos
    </label>
    <input type="text" x-value="Apellidos" onchange="CambiaApellidos();" />
    <hr>
    <br>
    <label>
        Sexo
    </label>
    <select x-value="Sexo" onchange="CambiaSexo();" />
        <option value="H">Hombre</option>
        <option value="M">Mujer</option>
    </select>
    <hr>
    <br>
    <input type="button" value="Mostrar Valores" onclick="MostrarValores();" />

    <script>

        async function main() {
            await sleep(100);
            console.log("El valor de door fue cargado :", Door);
        }

        function CambiaNombre() {
            console.log("El valor del control Nombre es:", Door.Nombre);
        }

        function CambiaApellidos() {
            console.log("El valor del control Apellidos es:", Door.Apellidos);
        }

        function CambiaSexo() {
            console.log("El valor del control Sexo es:", Door.Sexo);
        }

        function MostrarValores(){
            console.log("El valor de door fue cargado :", Door);
        }

    </script>
</body>

</html>
```
