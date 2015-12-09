[W3SCHOOLS](http://www.w3schools.com/bootstrap/bootstrap_get_started.asp)

Podemos buscar el código básico en este link: [codigo basico](http://www.w3schools.com/bootstrap/bootstrap_get_started.asp)  
```html

<!DOCTYPE html>
<html lang="es">
<head>
  <title>Bootstrap Example</title>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <link rel="stylesheet" href="http://maxcdn.bootstrapcdn.com/bootstrap/3.3.5/css/bootstrap.min.css">
  <script src="https://ajax.googleapis.com/ajax/libs/jquery/1.11.3/jquery.min.js"></script>
  <script src="http://maxcdn.bootstrapcdn.com/bootstrap/3.3.5/js/bootstrap.min.js"></script>
</head>
<body>

<div class="container">
  <h1>My First Bootstrap Page</h1>
  <p>This is some text.</p> 
</div>

</body>
</html>
```  

Cuando creemos una página web, lo primero que hemos de hacer es importar el código de bootstrap indicándolo en el head (tal y como podemos ver más arriba).  

En segundo lugar hemos de crear un **div container**  
Y dentro del container pondremos las **row** que vayamos necesitando.  
(div.row +TAB)  

A continuación seguiremos con el sistema de rejilla, donde tenemos los siguientes tamaños:  

**lg** large  
**md** medium  
**sm** small  
**xs** extra small  

Ahora crearemos un **well** para cada columna  

```html
<div class="container">
	<div class="row">
		<div class="col-lg-6">
		<div class="well">fila 1</div>
		</div>
		<div class="col-lg-6">
		<div class="well">fila 2</div>
		</div>
	</div>
  
</div>
```  

[Más info sobre tamaños ](http://getbootstrap.com/css/#grid-options)  

Si definimos el tamaño md funcionará en lg pero no hacia los tamaños menores.  

Si definimos el tamaño xs funcionará también para el sm si no lo hemos definido. 