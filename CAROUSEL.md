Código básico de un carousel  

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <title>Bootstrap Example</title>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <link rel="stylesheet" href="http://maxcdn.bootstrapcdn.com/bootstrap/3.3.5/css/bootstrap.min.css">
  <script src="https://ajax.googleapis.com/ajax/libs/jquery/1.11.3/jquery.min.js"></script>
  <script src="http://maxcdn.bootstrapcdn.com/bootstrap/3.3.5/js/bootstrap.min.js"></script>
	<style>
		.carousel-inner > .item > img,
	  	.carousel-inner > .item > a > img {
	      width: 70%;
	      margin: auto;
	  	}	
	</style>	
</head>
<body>

<div class="container-fluid">
<!--carousel start-->
<div id="myCarousel" class="carousel slide" data-ride="carousel">
	 	 <!-- Indicators -->
	 <ol class="carousel-indicators">
	    <li data-target="#myCarousel" data-slide-to="0" class="active"></li>
	    <li data-target="#myCarousel" data-slide-to="1"></li>
	    <li data-target="#myCarousel" data-slide-to="2"></li>
	    <li data-target="#myCarousel" data-slide-to="3"></li>
	 </ol>

  		<!-- Wrapper for slides -->
	  <div class="carousel-inner" role="listbox">
	    <div class="item active">
		      <img src="http://fotosdefloresyanimales.com/wp-content/uploads/2015/09/ver-fotos-de-flores-2.jpg" alt="Chania">
		    </div>
		
		    <div class="item">
		      <img src="https://encrypted-tbn3.gstatic.com/images?q=tbn:ANd9GcS5tfyO0F7znUsV9mh0QYlfurjJ5yvES4mbM8ZFaCWJ5sM_FDGNQA" alt="Chania">
		    </div>
		
		    <div class="item">
		      <img src="https://encrypted-tbn3.gstatic.com/images?q=tbn:ANd9GcTOf9RJiHg0c37Zz6vtT-MH2w2kWkpdpFkwcMepL6w5Y7QfM1hs" alt="flores">
		    </div>
		
		    <div class="item">
		      <img src="https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcRsmGPsJgpLfzNm_RFg5OT5cfeyr5RRM3KtkL1dIbzYmPnDWUXGKw" alt="flores">
		    </div>
	  </div>

  		<!-- Left and right controls -->
	  <a class="left carousel-control" href="#myCarousel" role="button" data-slide="prev">
	    <span class="glyphicon glyphicon-chevron-left" aria-hidden="true"></span>
	    <span class="sr-only">Previous</span>
	  </a>
	  <a class="right carousel-control" href="#myCarousel" role="button" data-slide="next">
	    <span class="glyphicon glyphicon-chevron-right" aria-hidden="true"></span>
	    <span class="sr-only">Next</span>
	  </a>
</div>
<!--carousel end-->

</div>

</body>
</html>
```
En el navegador veríamos esto:  
![](http://grabilla.com/05c10-5fc6eade-378f-4fe3-aa9d-1fddd6cbcc5b.png)

Nos faltaría ajustar los tamaños de las fotografías para que fueran todas iguales.  

#Otro carousel  

```html

	<!-- carousel start -->
<div id="myCarousel" class="carousel slide">
	<ol class="carousel-indicators">
	        <li data-target="#myCarousel" data-slide-to="0" class="active"></li>
	        <li data-target="#myCarousel" data-slide-to="1"></li>
	        <li data-target="#myCarousel" data-slide-to="2"></li>
	</ol>
	<div class="carousel-inner">
		<div class="item active">
			<img src="./assets/img/slide1.jpg" alt="">
			<div class="container active">
				<div class="carousel-caption">
					<h1>MUÉVEME</h1>
					<p>Lorem ipsum dolor sit amet, consectetur adipisicing elit. Deserunt autem voluptatum voluptatem tenetur laudantium maxime, placeat perferendis soluta recusandae odit? Illo itaque, porro praesentium sunt accusantium eius illum quae harum.</p>
					<p><a href="" class="brn btn-primary btn-large">entra hoy</a></p>
				</div>
			</div>
		</div>
		<div class="item">
			<img src="./assets/img/slide2.jpg" alt="">
			<div class="container">
				<div class="carousel-caption">
						<h1>MUÉVEME</h1>
						<p>Lorem ipsum dolor sit amet, consectetur adipisicing elit. Deserunt autem voluptatum voluptatem tenetur laudantium maxime, placeat perferendis soluta recusandae odit? Illo itaque, porro praesentium sunt accusantium eius illum quae harum.</p>
						<p><a href="" class="brn btn-primary btn-large">entra hoy</a></p>
				</div>
			</div>
		</div>

		<div class="item">
			<img src="./assets/img/slide3.jpg" alt="">
			<div class="container">
				<div class="carousel-caption">
					<h1>MUÉVEME</h1>
					<p>Lorem ipsum dolor sit amet, consectetur adipisicing elit. Deserunt autem voluptatum voluptatem tenetur laudantium maxime, placeat perferendis soluta recusandae odit? Illo itaque, porro praesentium sunt accusantium eius illum quae harum.</p>
					<p><a href="" class="brn btn-primary btn-large">entra hoy</a></p>
				</div>
			</div>
		</div>
	</div>

	<a class="left carousel-control" href="#myCarousel" data-slide="prev"><span class="glyphicon glyphicon-chevron-left"></span></a>
	<a class="right carousel-control" href="#myCarousel" data-slide="next"><span class="glyphicon glyphicon-chevron-right"></span></a>
</div>
	<!-- carousel end -->
```

Y los estilos  

```html
.carousel-caption{
    z-index: 10;
  }
  .carousel-inner > .item >img{
    position: absolute;
    top: 50px;
    left: 0;
    min-width: 100%;
    height: auto;
  }
  .carousel-inner > .item{
    height: 500px;
  }
  @media(min-width: 768px){
    .carousel-inner > .item{
    height: 700px;
    }
  }
```  
Y los scripts  

```html
	<!--footer end-->
	<script>
	$(function(){
		$('.carousel').carousel({
			interval: 4000
		})
	})
	</script>
</body>
</html>
```

En el navegador:  

![](http://grabilla.com/05c15-b9abfa6a-1478-4be4-a5a0-c7203b987539.png)
