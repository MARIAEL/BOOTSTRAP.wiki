```html
<!doctype html>
<html lang="en">
<head>
	<meta charset="UTF-8">
	<meta name="viewport" content="width=device-width, initial-scale=1">
  <link rel="stylesheet" href="http://maxcdn.bootstrapcdn.com/bootstrap/3.3.5/css/bootstrap.min.css">
  <script src="https://ajax.googleapis.com/ajax/libs/jquery/1.11.3/jquery.min.js"></script>
  <script src="http://maxcdn.bootstrapcdn.com/bootstrap/3.3.5/js/bootstrap.min.js"></script>
	<title>Document</title>
</head>
<body>
<div class="container">
	
	<div class="row">

		<div class="col-xs-6 col-md-3">
			<img src="https://encrypted-tbn2.gstatic.com/images?q=tbn:ANd9GcSWZi98POWfvGg7Dn16LcllpDdRZ-wBtSuqbKFy5pvDXvywW_RvYQ" class="img-responsive" alt="perrito">
		</div>
		<div class="col-xs-6 col-md-3">
			<img src="http://www.recreoviral.com/wp-content/uploads/2014/11/076655cf4a415fa3d0d7fabe0dbbf728_650x.jpg" class="img-responsive" alt="perrito">
		</div>
		<div class="clearfix hidden-md hidden-lg"></div>
		<div class="col-xs-6 col-md-3">
			<img src="http://www.recreoviral.com/wp-content/uploads/2014/11/076655cf4a415fa3d0d7fabe0dbbf728_650x.jpg" class="img-responsive" alt="perrito">
		</div>
		<div class="col-xs-6 col-md-3">
			<img src="http://www.recreoviral.com/wp-content/uploads/2014/11/076655cf4a415fa3d0d7fabe0dbbf728_650x.jpg" class="img-responsive" alt="perrito">
		</div>
	</div>
	
	
	
</div>
</body>
</html>
```  

En el navegador veríamos  

![](http://grabilla.com/05c0a-1d8395e4-0fcd-4442-a098-f68da7f082aa.png)

Hemos de poner la class clearfix  
  ```<div class="clearfix hidden-md hidden-lg"></div>```  

delante de la foto que queramos que baje.   

Pondremos hidden para los tamaños en que queremos que no se aplique.

En este ejemplo delante de la tercera imagen.  

Nótese que al poner la imagen, hemos de poner la ```class="img-responsive"``` para que se adapte a los dispositivos pequeños.