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