Welcome to the html wiki!
<!DOCTYPE html>
<html>
<head>
	<title>my page</title>
	<link rel="stylesheet" type="text/css" href="css/mypage.css">
</head>
<body>
	<header>
		<div class="main">
			<div class="logo">
				<img src="logo.png">
			</div>
			<ul>
				<li><a class="active" href="file:///C:/Users/kapil/Desktop/html/mypage.html">Home</a></li>
				<li><a href="#">Gallary</a></li>
				<li><a href="#">About</a></li>
				<li><a href="#">Contact</a></li>
				<li><a href="#">Services</a></li>
			</ul>
		</div>
		<div class="title">
			<h1>NATURES WONDER</h1>
		</div>
		<div class="button">
			<ul>
				<li>
			<a  href="file:///C:/Users/kapil/Desktop/html/login.html" class="bro">LOGIN</a>
			<a  href="file:///C:/Users/kapil/Desktop/html/explore.html" class="bro">EXPLORE</a>
		</li>
		</ul>
		</div>

	</header>

</body>
</html>
<style>
*{
	margin:0;
	padding:0;
	font-family: Century Gothic;

}
body{
	background-image:linear-gradient(rgba(0,0,0,0.3),
		             rgba(0,0,0,0.3)), url(../img1.jpeg);

	background-size: cover;
	background-position:center;
	height:100vh;
	display:flex;
	flex-direction: column;
	justify-content:left; 
	align-items: left;
	padding:10px 20px;



}
ul{
	float:right;
	margin-top: 25px;
	margin-right: 20px;
	font-size: 30px;
}
ul li{
	display:inline-block;
}
ul li a{
	text-decoration:none;
	color:white;
	padding:10px 30px;
	border:1px solid transparent;
	transition: 0.6s ease;
	cursor: pointer;
	border-radius: 30px;

}
ul .active:hover{
	background-color: green;
}
.logo img{
	float: left;
	width:80px;
	height:100px;
	margin-left: 20px;
	margin-top: 20px;
}
.title{
	position: absolute;
	top: 40%;
	left:45%;
	transform: translate(-40%,-40%);
	color: white;}
.button{
	position: absolute;
	top: 53%;
	left:45%;
	transform: translate(-40%,-40%);
	}
.bro{
	
	padding: 30px 50px;
	text-shadow: 0 0px 10px white;
	border:1px solid transparent;
	transition: 0.6s ease;
    border-radius: 50px;

}
ul li a:hover{
	background: linear-gradient(90deg,#f441a5,#ffeb3b,#ffeb3b,#03a9f4,#f441a5);
	background-size:400%;
	}
ul li a:hover{
   animation: animate 8s linear infinite;
}
@keyframes animate
{
	0%
	{
		background-position: 0%;
	}
	100%
	{
		background-position: 400%;
	}
}

h1:before{
	content: 'NATURES WONDER';
	position: absolute;
	mix-blend-mode: multiply;
    
	filter: blur(3px);
	background:linear-gradient(114.90912979828818deg, rgba(244, 72, 105,1) 5.273809523809524%,rgba(159, 1, 234,1) 97.17857142857142%);
	-webkit-text-fill-color:transparent;
	-webkit-background-clip:text;
}

h1{
	font-size:100px;
    text-shadow: -3px -3px 0px white;

}
ul li a:hover{
box-shadow: 0 5px 50px 0 #87cefa inset,0 5px 50px 0 #87cefa,
	            0 5px 50px 0 #87cefa inset,0 5px 50px 0 #87cefa;


	        }
text-shadow: -3px -3px 0px white;
</style>