Welcome to the in.html wiki!
<!DOCTYPE html>
<html>
<head>
	<link href="https://cdnjs.cloudflare.com/ajax/libs/normalize/8.0.1/normalize.min.css" rel="stylesheet">
	
	<script src="https://ajax.googleapis.com/ajax/libs/jquery/3.6.0/jquery.min.js"></script>
	 <script src="https://cdnjs.cloudflare.com/ajax/libs/jquery-easing/1.4.1/jquery.easing.min.js"></script>
	 <script src="qsli.js"></script>
	<style type="text/css">
		body{
			padding: 100px;background-color: skyblue;
		}
		#slider{ 
		width: 400px;overflow: hidden;
		border: 10px solid pink;
		height: 266px;position: relative;
		margin: auto; }
		#slider ul{
			list-style-type: none;
			margin: 0;
			padding: 0;position: absolute;
			top: 0;left: 0;display: flex;
		}
		#links{
			background-color: pink;
		width: 420px;
	display: flex;
		height: 26px;
		margin: 0 auto;		
		text-decoration: none;list-style-type: none;
		}
		#slider ul li img{
			display: block;
		}
	</style>
</head>


<div id="slider">
	
<ul>
	<li><img src="https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcTibP8BHKkcs9tCT2MwmY-cQ3JiDHLqekSnK7I5y-ZID1eYwm4d6_FL55EUpk1qWUxUaSw&usqp=CAU"></li>
	<li><img src="https://imgcp.aacdn.jp/img-a/1720/auto/global-aaj-front/article/2016/01/56adc4c2f23c6_56adc291074f0_1334700083.jpg"></li>
	<li><img src="https://rimage.gnst.jp/livejapan.com/public/article/detail/a/00/03/a0003040/img/basic/a0003040_main.jpg"></li>
	
	<li><img src="https://savorjapan.com/gg/content_image/t0315_002.jpg"></li>
</ul>
</div>
<p id="links"><a href="#" id="prev">Previous</a>
	<a href="#" id="next">Next</a></p><script>
	$(window).on('load',function(){
		'use strict';
	const imgcount=$('#slider ul li').length;
	const imgwidth=$('#slider ul li img').first().width();
	//alert(imgwidth);
	const totalwidth=(imgwidth*imgcount)+'px';
	
	let leftposition=0;
	let counter=0;
	$('#slider ul').css("width",totalwidth);
	$("#next").click(function(){
		counter++;
		if(counter===imgcount){
			counter=0;
		}
		leftposition=`-${counter*imgwidth}px`;
		$('#slider ul').animate({left:leftposition},700,'easeInQuad');
	});

});</script>
</body>
</html>