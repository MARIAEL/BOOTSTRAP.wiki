Código básico de una barra de menú en Bootstrap:  

```html
<!DOCTYPE html>
<html lang="es">
<head>
  <title>navegación</title>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <link rel="stylesheet" href="http://maxcdn.bootstrapcdn.com/bootstrap/3.3.5/css/bootstrap.min.css">
  <script src="https://ajax.googleapis.com/ajax/libs/jquery/1.11.3/jquery.min.js"></script>
  <script src="http://maxcdn.bootstrapcdn.com/bootstrap/3.3.5/js/bootstrap.min.js"></script>
</head>
<body>
	<nav class="navbar navbar-default" role="navigation">
		<div class="navbar-header">
		<button type="button" class="navbar-toggle" data-toggle="collapse" data-target=".navbar-collapse">
		<span class="sr-only"></span>
		<span class="icon-bar"></span>
		<span class="icon-bar"></span>
		<span class="icon-bar"></span>
		</button>	
		<a class="navbar-brand" href="index.html">mi logo</a>
		</div>
	<div class="navbar-collapse colapse">
		<ul class="nav navbar-nav">
			<li class="active"><a href="index.html">Inicio</a></li>
			<li><a href="blog.html">Blog</a></li>
			<li><a href="clientes.html">Clientes</a></li>
			<li><a href="contacto.html">Contacto</a></li>
		</ul>
	</div>	
	</nav>


<div class="container-fluid">
 
 	
 
</div>

</body>
</html>
```  

En el navegador veríamos:  

![](http://grabilla.com/05c0e-222b4645-6bca-4103-aecc-1017ae6eabad.png)