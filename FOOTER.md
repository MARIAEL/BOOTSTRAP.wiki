Este sería el código básico de un footer  

```html
	<!--footer start-->
<div class="container-fluid footer">
	<div class="container">
		<div class="row">
			<footer>
				<div class="pull-left ft_space">
					<address>
						<h3>Tame</h3>
						<span class="glyphicon glyphicon-map-marker" aria-hidden="true"></span> 
						Gregorio Gea, 61 <br>
						&nbsp&nbsp&nbsp Mislata </a> <br>
						<a href="mailto: tame@formacion.com">
						<span class="glyphicon glyphicon-envelope" aria-hidden="true"></span> tame@formacion.com</a> <br>
						<a href="tel: 96 3597244">
						<span class="glyphicon glyphicon-phone" aria-hidden="true"></span> 96 3597244</a> <br>
					</address>
				</div>
				<div class="pull-right ft_space">
					<img src="http://indinet.es/codiad/workspace/IFCT0110/img/moveMe.png" class= "img-responsive" alt="">
					<p>&copy; Copyright 2015</p>
				</div>
			</footer>
		</div>
	</div>
</div>
	<!--footer end-->

```

En el navegador veríamos  

![](http://grabilla.com/05c10-ebac254f-69c9-44ef-af25-807db66d6f90.png)

El código completo de la web con los estilos que hemos definido sería el siguiente:  

```html
<!DOCTYPE html>
<html lang="es">
<head>

  <title>navegación</title>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <link href='https://fonts.googleapis.com/css?family=Lato:400,300' rel='stylesheet' type='text/css'>
  <link href='https://fonts.googleapis.com/css?family=Abel' rel='stylesheet' type='text/css'>
  <link rel="stylesheet" href="http://maxcdn.bootstrapcdn.com/bootstrap/3.3.5/css/bootstrap.min.css">
  <script src="https://ajax.googleapis.com/ajax/libs/jquery/1.11.3/jquery.min.js"></script>
  <script src="http://maxcdn.bootstrapcdn.com/bootstrap/3.3.5/js/bootstrap.min.js"></script>

  <style type="text/css">

  html,body{
  	font-family: 'lato', sans-serif;
  	font-weight: 300;
  	font-size: 16px;
  	line-height:1.7;
  	background-color: #eeefe9;
  }
  h1, h2, h3, h4{
  	font-family: 'Abel', sans-serif;
  }
  b, strong{
  	font-weight: 400;
  }
  hr{
  	border-top: 1px solid #c9c9c9;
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
  .marketing{
  	background-color: #e9e6df;
  }
  .info{
  	background: #ffa753 url(http://indinet.es/codiad/workspace/IFCT0110/img/skyline.png) repeat-x bottom;
  	padding: 100px 0;
  }
  .info small{
  	color:  #e9e6df;
  }
  .info a{
  	color: #fff;
  }
  .info a:hover{
  	color: #333;
  }
  .tab-pane{
  	padding: 40px 10px 0 10px;
  }
  
  .footer{
  	background: url(http://indinet.es/codiad/workspace/IFCT0110/img/shattered.png) repeat;
  	padding: 50px 0 30px;
  }
  .footer address, .footer a, .footer p{
  	color:#fff;
  }
  .ft_space{
  	padding: 0 10px;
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
					<h3>Muévete <span>tu compañía</span></h3>
					<p>Con quijotipsum obtendrás <strong>dos ventajas:</strong> texto entendible por ti, tus compañeros y tu familia y un texto fresco, novedoso y alegre en puro castellano, con tildes para probar la codificación</p>
				</div>
			</div>
		</div>
	
	</div>
	<!-- intro end -->
	
	<!--contenido start-->
	<div class="container">
		<div class="row"></div>
		</div>
	<!--contenido end-->
	
	<!--marketing start-->
	<div class="marketing">
		<div class="container">
		    	<div class="row">
		    		<div class="col-sm-6">
		    			<img class="img-responsive" src="http://indinet.es/codiad/workspace/IFCT0110/img/app.png" alt="publicidad">	
		    		</div>
		    		<div class="col-sm-6">
		    			<h3>Siempre a mano</h3>
		    			<hr>
		    			<p>En un lugar de <b>la Mancha</b>, de cuyo nombre no quiero acordarme, no ha mucho tiempo que vivía un hidalgo de los de lanza en astillero, adarga antigua, rocín flaco y galgo corredor. Una olla de algo más vaca que carnero, salpicón las más noches, duelos y quebrantos los sábados, lantejas los viernes, algún palomino de añadidura los domingos, consumían las tres partes de su hacienda. El resto della concluían sayo de velarte, calzas de velludo para las fiestas, con sus pantuflos de lo mesmo, y los días de entresemana se honraba con su vellorí de lo más fino. Tenía en su casa una ama que pasaba de los cuarenta, y una sobrina que no llegaba a los veinte, y un mozo de campo y plaza, que así ensillaba el rocín como tomaba la podadera. Frisaba la edad de nuestro hidalgo con los cincuenta años; era de complexión recia, seco de carnes, enjuto de rostro, gran madrugador y amigo de la caza. Quieren decir que tenía el sobrenombre de Quijada, o Quesada, que en esto hay alguna diferencia en los autores que deste caso escriben; aunque, por conjeturas verosímiles, se deja entender que se llamaba Quejana. Pero esto importa poco a nuestro cuento; basta que en la narración dél no se salga un punto de la verdad. 
						</p>
						<a href="#" class="btn btn-md btn-primary">Quédatelo</a>
		    		</div>
		    	</div>
		 </div>
	</div>
    <!--marketing end-->
   
   <!--info start-->
    <div class="info">
	    <div class="container">
	    	<div class="row">
	    		<div class="col-sm-6 tabbable">
	    			<!--aquí irán tabs-->
	    			<ul class="nav nav-tabs">
					  <li class="active"><a href="#android" data-toggle="tab">Android</a></li>
					  <li><a href="#ios" data-toggle="tab">Ios</a></li>
					  <li><a href="#win" data-toggle="tab">windows</a></li>
					  <li><a href="#bb" data-toggle="tab">Blackberry</a></li>
					</ul>
					<div class="tab-content">
						<div class="tab-pane fade in active" id="android">
							<h3>Android</h3>
							<span class="glyphicon glyphicon-star" aria-hidden="true"></span>
							<span class="glyphicon glyphicon-star" aria-hidden="true"></span>
							<span class="glyphicon glyphicon-star" aria-hidden="true"></span>
							<span class="glyphicon glyphicon-star" aria-hidden="true"></span>
							<span class="glyphicon glyphicon-star-empty" aria-hidden="true"></span>
						<hr>	
							<p>Con estas razones perdía el pobre caballero el juicio, y desvelábase por entenderlas y desentrañarles el sentido, que no se lo sacara ni las entendiera el mesmo Aristóteles, si resucitara para sólo ello.
						<hr>
							<img src="http://www.android.com/media/android_vector.jpg" width="200" class="pull-right" alt="logo"></p>
						</div>
						<div class="tab-pane fade in" id="ios">
							<h3>Ios</h3>
							<span class="glyphicon glyphicon-star" aria-hidden="true"></span>
							<span class="glyphicon glyphicon-star" aria-hidden="true"></span>
							<span class="glyphicon glyphicon-star" aria-hidden="true"></span>
							<span class="glyphicon glyphicon-star" aria-hidden="true"></span>
							<span class="glyphicon glyphicon-star-empty" aria-hidden="true"></span>
						<hr>	
							<p>Con estas razones perdía el pobre caballero el juicio, y desvelábase por entenderlas y desentrañarles el sentido, que no se lo sacara ni las entendiera el mesmo Aristóteles, si resucitara para sólo ello.
						<hr>
							<img src="http://www.famouslogos.org/wp-content/uploads/2013/04/ios-logo.jpg" width="200" class="pull-right" alt="logo"></p>
						</div>	
						<div class="tab-pane fade in" id="win">
							<p>Windows <img src="https://encrypted-tbn1.gstatic.com/images?q=tbn:ANd9GcRZJ5gyzKcBq0HS25QgdtImSmm06uQvsvmpMP8eBFzRKBbcPcJz" width="200" class="pull-right" alt="logo"></p>
						</div>	
						<div class="tab-pane fade in" id="bb">
							<p>Blackberry <img src="https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQbFmt_-oEWLmmGEIVGxTTuO_K37HmLaZXjnSiryUyrRa8afhBrFg" width="200" class="pull-right" alt="logo"></p>
						</div>
					</div>
	    		</div>
	    		<div class="col-sm-4 col-sm-offset-2">
	    			<!--notas aquí-->
	    			<blockquote>
	    				<p>Es, pues, de saber que este sobredicho hidalgo, los ratos que estaba ocioso, que eran los más del año, se daba a leer libros de caballerías, con tanta afición y gusto, que olvidó casi de todo punto el ejercicio de la caza, y aun la administración de su hacienda. </p>
	    				<small>Gerónimo,<cite>me gusta</cite></small>
	    			</blockquote>
	    		</div>
	    	</div>
	    </div>
    </div>
	<!--end info-->

	<!--footer start-->
<div class="container-fluid footer">
	<div class="container">
		<div class="row">
			<footer>
				<div class="pull-left ft_space">
					<address>
						<h3>Tame</h3>
						<span class="glyphicon glyphicon-map-marker" aria-hidden="true"></span> 
						Gregorio Gea, 61 <br>
						&nbsp&nbsp&nbsp Mislata </a> <br>
						<a href="mailto: tame@formacion.com">
						<span class="glyphicon glyphicon-envelope" aria-hidden="true"></span> tame@formacion.com</a> <br>
						<a href="tel: 96 3597244">
						<span class="glyphicon glyphicon-phone" aria-hidden="true"></span> 96 3597244</a> <br>
					</address>
				</div>
				<div class="pull-right ft_space">
					<img src="http://indinet.es/codiad/workspace/IFCT0110/img/moveMe.png" class= "img-responsive" alt="">
					<p>&copy; Copyright 2015</p>
				</div>
			</footer>
		</div>
	</div>
</div>
	<!--footer end-->
</body>
</html>
```

En el navegador:  

![](http://grabilla.com/05c10-29b40499-7300-4f87-b7e3-96551a45aec8.png)