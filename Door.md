Es un objetos el cual seria la puerta para acceder a los elementos programados por la libreria. Door tiene como principal objetivo atutomatisar la recuperación de los valores de tus inputs programados sin tener que buscar dicho input en el Dom de javascript. 

**Nota :  para que se registre tu elemento en Door es requerido que el elemento se encuentre dentro de un [[Atributos especiales|componente]]**

Por ejemplo si tenemos un input del tipo text al llamar a nuestro elemento del Door este nos devolvera el valor del input:
```html
<input type="text" x-value="Nombre" value="Juanito" onchange="CambiaNombre();" />
<script>
	function CambiaNombre(){
		console.log(Door.Nombre);//El resultado en consola seria: Juanito
	}
</script>
```


Si tenemos un select el resultado del codigo anterior adaptado al control select:
```html
<select x-value="Sexo" onchange="CambiaSexo();" />
        <option value="H" selected>Hombre</option>
        <option value="M">Mujer</option>
</select>
<script>
	 function CambiaSexo() {
            console.log("El valor del control Sexo es:", Door.Sexo);//El resultado en consola seria: H 
     }
</script>
```

Por otra parte si tienes un input de tipo File el resultado seria el siguiente:

```html
<input type="file" x-value="Foto" onchange="CambiaFoto()" />
<script>
	function CambiaFoto(){
            console.log("El valor del control Foto es:", Door.Foto);//El resultado en consola seria: .files del elemento.
	}
</script>
```


Door también cuenta con un mecanismo para obtener el control al cual se encuentra vinculado:

+ SingleGetControls
+ MultiGetControls

El SingleGetControls es una variable boleana a nivel global la cual si se coloca como true, se puede acceder al control en lugar del valor ejemp.
```javascript
SingleGetControls=true;
console.log(Door.Nombre);//El resultado sera el input con el x-value Nombre
```

El MultiGetControls tiene la misma funcionalidad que el single con la peculiarida que se tiene que colocar cambiar el estado a false manualmente ya que siempre optendran los input una vez que se le asigne true
```javascript
MultiGetControls=true;
console.log(Door.Nombre);//El resultado sera el input con el x-value Nombre
console.log(Door.Sexo);//El resultado sera el input con el x-value Sexo
MultiGetControls=false;//Se tiene que desactivar para que door pueda acceder a los valores y no a los controles.
```

## Estructuras del x-value

El nombre del [[Atributos especiales|x-value]] puede crear estructuras dentro de Door:

```html
<input x-value="Dir.Nombre" />      <!-- Door.Dir.Nombre -->
<input x-value="Dir[0].Nombre" />   <!-- arreglos: Dir[0] = objeto, Dir[1] = otro objeto... -->
```

## Comportamiento por tipo de control

+ **text/textarea/number/etc**: el valor del input.
+ **select**: el valor de la opcion seleccionada. Con `multiple`, un arreglo de valores.
+ **radio**: el valor de la opcion marcada (busca entre todos los controles con el mismo x-value).
+ **checkbox**: booleano (checked).
+ **file**: el objeto `.files` del input.
+ El string "null" o "undefined" se convierte a null en Door.

## Escribir en el Door

Asignar a una propiedad del [[Atributos especiales|Door]] escribe el control correspondiente automaticamente:

```javascript
Door.Nombre = "Armando";  // actualiza el input con x-value="Nombre"
Door.Sexo = "H";          // marca el radio con value="H"
```

## Debug

```javascript
Debug = true;
```

Con Debug activo la consola muestra el [[Door]] tras cada cambio y reporta errores como controles inexistentes.