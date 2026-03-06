<!DOCTYPE html>
<html>
<head>
<title>ShowStock Central</title>

<style>
body{
font-family: Arial;
margin:0;
background:#111;
color:white;
}

header{
background:url("https://images.unsplash.com/photo-1601758123927-1961c5c9c3ab");
background-size:cover;
padding:120px;
text-align:center;
}

nav{
background:black;
padding:15px;
text-align:center;
}

nav a{
color:white;
margin:20px;
text-decoration:none;
font-size:18px;
}

.section{
padding:40px;
text-align:center;
}

.animals{
display:flex;
justify-content:center;
gap:30px;
flex-wrap:wrap;
}

.card{
background:#222;
padding:20px;
border-radius:10px;
width:250px;
}

.card img{
width:100%;
border-radius:10px;
}
</style>
</head>

<body>

<header>
<h1>ShowStock Central</h1>
<p>Find Show Animals & Winning Tips</p>
</header>

<nav>
<a href="#">Pigs</a>
<a href="#">Lambs</a>
<a href="#">Goats</a>
<a href="#">Tips</a>
</nav>

<div class="section">

<h2>Show Animals</h2>

<div class="animals">

<div class="card">
<img src="https://images.unsplash.com/photo-1589927986089-35812388d1f4">
<h3>Show Pigs</h3>
<p>Feeding, training, and breeder listings.</p>
</div>

<div class="card">
<img src="https://images.unsplash.com/photo-1548767797-d8c844163c4c">
<h3>Show Lambs</h3>
<p>Bracing tips and muscle building.</p>
</div>

<div class="card">
<img src="https://images.unsplash.com/photo-1516467508483-a7212febe31a">
<h3>Show Goats</h3>
<p>Leading training and feeding tips.</p>
</div>

</div>

</div>

</body>
</html>
