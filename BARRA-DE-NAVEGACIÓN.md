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

  <style type="text/css">

  html,body{
  	height: 1500px;
  }
  #intro{
  	background: url(http://indinet.es/codiad/workspace/IFCT0110/img/purpalt.png) repeat;
  	padding: 100px 15px 60px;
  	color: #fff;
  }
  #footer{
  	background: #96A5CF;
  }

  .texto-claro{
  	color:#e9e6df;
  	font-size: 0.7em;
  }
  .tpad{
  	padding-top: 25px;
  }
  
  </style>
</head>
<body>
	<!-- Navigation start -->
	<nav class="navbar navbar-inverse navbar-fixed-top" role="navigation">
		<div class="navbar-header">
		<button type="button" class="navbar-toggle" data-toggle="collapse" data-target=".navbar-collapse">
		<span class="sr-only"></span>
		<span class="icon-bar"></span>
		<span class="icon-bar"></span>
		<span class="icon-bar"></span>
		</button>	
		<a class="navbar-brand" href="index.html"></a>
		</div>
	<div class="navbar-collapse colapse">
		<ul class="nav navbar-nav">
			<li class="active"><a href="index.html">Inicio</a></li>
			<li><a href="blog.html">Blog</a></li>
			<li><a href="clientes.html">Clientes</a></li>
			<li><a href="contacto.html">Contacto</a></li>
			<!-- class dropdown start -->
			<li class="dropdown">
				<a href="#" class="dopdrown-togle" data-toggle="dropdown">Redes Sociales <b class="caret"></b></a>	
				<ul class="dropdown-menu">
					<li><a href="https://es-es.facebook.com">Facebook</a></li>
					<li><a href="https://www.google.es">Google +</a></li>
					<li><a href="https://twitter.com">Twitter</a></li>
				</ul>
				
			</li>
			<!-- class dropdown end -->
			<li class="dropdown">
				<a href="#" class="dopdrown-togle" data-toggle="dropdown">Entidades Bancarias <b class="caret"></b></a>	
				<ul class="dropdown-menu">
					<li><a href="https://www.bancosantander.es">Santander</a></li>
					<li><a href="https://www.bbva.es">BBVA +</a></li>
					<li><a href="http://caixa.caixaontinyent.es/">Caixa Ontinyent</a></li>
				</ul>
				
			</li>
		</ul>
	</div>	
	</nav>
	<!-- Navigation end -->

	<!-- intro start -->
	<div id="intro">
		<div class="container">
			
			<div class="row">
				<div class="col-xs-3">
					<img class="img-responsive tpad " src="http://indinet.es/codiad/workspace/IFCT0110/img/moveMe.png">
				</div>
				
				<div class="col-xs-9">
					
				</div>
			</div>
		</div>
		<!-- intro end -->
	</div>

	<!-- footer start -->
	<nav class="navbar navbar-inverse navbar-fixed-bottom">
	<div data-role="footer" data-position="fixed">
		<div id="footer">
			<div class="container">
				
				<div class="row">
					<div class="col-xs-4">
						<p> C\ Trencall, 4 <br>
 							962781889<br>
 							conservatori@lliria.es</p>
					</div>
					<div class="col-xs-4">
						<img src="http://conservatoriolliria.com/site/templates/images/pianochello.png">
					</div>
					<div class="col-xs-4">
						<ul>
							<li>Inicio</li>
							<li>Blog</li>
							<li>Clientes</li>
							<li>Contacto</li>
							<li>Redes Sociales</li>

						</ul>
					</div>
				</div>
			</div>
			</div>
		</nav>
		<!-- footer end -->

</body>
</html>
```  

En el navegador veremos:  

![](http://grabilla.com/05c0f-a234332d-ce9a-4b63-99bb-9929535a26f7.png)