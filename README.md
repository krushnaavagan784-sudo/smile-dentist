*{
margin:0;
padding:0;
box-sizing:border-box;
font-family:Arial, Helvetica, sans-serif;
}

body{
background:#f4f9ff;
color:#333;
}

/* Navbar */

nav{
background:#0a74da;
padding:15px 50px;
display:flex;
justify-content:space-between;
align-items:center;
}

nav h1{
color:white;
}

nav ul{
list-style:none;
display:flex;
}

nav ul li{
margin-left:20px;
}

nav ul li a{
color:white;
text-decoration:none;
font-weight:bold;
}

nav ul li a:hover{
text-decoration:underline;
}

/* Hero */

.hero{
height:90vh;
background:linear-gradient(rgba(0,0,0,0.4),rgba(0,0,0,0.4)),url("https://images.unsplash.com/photo-1588776814546-1ffcf47267a5");
background-size:cover;
background-position:center;
display:flex;
justify-content:center;
align-items:center;
text-align:center;
color:white;
}

.hero h2{
font-size:48px;
margin-bottom:20px;
}

.hero p{
font-size:20px;
margin-bottom:20px;
}

.btn{
background:#0a74da;
padding:12px 25px;
color:white;
text-decoration:none;
border-radius:5px;
}

/* Sections */

section{
padding:60px 10%;
}

.section-title{
text-align:center;
margin-bottom:40px;
font-size:32px;
color:#0a74da;
}

/* About */

.about{
display:flex;
gap:40px;
align-items:center;
}

.about img{
width:400px;
border-radius:10px;
}

.about-text{
font-size:18px;
line-height:1.6;
}

/* Form */

form{
max-width:500px;
margin:auto;
display:flex;
flex-direction:column;
}

form input, form textarea{
padding:12px;
margin:10px 0;
border:1px solid #ccc;
border-radius:5px;
}

form button{
background:#0a74da;
color:white;
padding:12px;
border:none;
cursor:pointer;
border-radius:5px;
}

form button:hover{
background:#055bb5;
}

/* Contact */

.contact-box{
text-align:center;
font-size:18px;
}

/* Footer */

footer{
background:#0a74da;
color:white;
text-align:center;
padding:20px;
margin-top:40px;
}

/* Mobile */

@media(max-width:768px){

.about{
flex-direction:column;
}

.hero h2{
font-size:34px;
}

}
<!DOCTYPE html>
<html>
<head>
<title>SmileCare Dental Clinic</title>
<link rel="stylesheet" href="style.css">
</head>

<body>

<nav>
<h1>SmileCare Dental</h1>
<ul>
<li><a href="index.html">Home</a></li>
<li><a href="about.html">About</a></li>
<li><a href="book.html">Book Now</a></li>
<li><a href="contact.html">Contact</a></li>
</ul>
</nav>

<div class="hero">
<div>
<h2>Your Perfect Smile Starts Here</h2>
<p>Professional dental care for the whole family</p>
<a href="book.html" class="btn">Book Appointment</a>
</div>
</div>

<section>
<h2 class="section-title">Welcome to SmileCare</h2>
<p style="text-align:center;font-size:18px;">
We provide high quality dental care with modern technology and experienced dentists.  
Your smile and oral health are our top priorities.
</p>
</section>

<footer>
<p>© 2026 SmileCare Dental Clinic</p>
</footer>

</body>
<!DOCTYPE html>
<html>
<head>
<title>Book Appointment</title>
<link rel="stylesheet" href="style.css">
</head>

<body>

<nav>
<h1>SmileCare Dental</h1>
<ul>
<li><a href="index.html">Home</a></li>
<li><a href="about.html">About</a></li>
<li><a href="book.html">Book Now</a></li>
<li><a href="contact.html">Contact</a></li>
</ul>
</nav>

<section>

<h2 class="section-title">Book Appointment</h2>

<form action="https://formsubmit.co/avagankrushna279@gmail.com" method="POST">

<input type="text" name="name" placeholder="Your Name" required>

<input type="email" name="email" placeholder="Email Address" required>

<input type="tel" name="phone" placeholder="Phone Number" required>

<input type="date" name="date" required>

<textarea name="message" placeholder="Describe your dental problem"></textarea>

<button type="submit">Book Appointment</button>

</form>

</section>

<footer>
<p>© 2026 SmileCare Dental Clinic</p>
</footer>

</body>
</html>
<!DOCTYPE html>
<html>
<head>
<title>Contact Us</title>
<link rel="stylesheet" href="style.css">
</head>

<body>

<nav>
<h1>SmileCare Dental</h1>
<ul>
<li><a href="index.html">Home</a></li>
<li><a href="about.html">About</a></li>
<li><a href="book.html">Book Now</a></li>
<li><a href="contact.html">Contact</a></li>
</ul>
</nav>

<section>

<h2 class="section-title">Contact Us</h2>

<div class="contact-box">

<p><strong>Phone:</strong> +91 9876543210</p>

<br>

<p><strong>Email:</strong> avagankrushna279@gmail.com</p>

<br>

<p><strong>Address:</strong> Your Clinic Address Here</p>

<br>

<iframe 
src="https://www.google.com/maps?q=mumbai&output=embed"
width="100%" 
height="300" 
style="border:0;">
</iframe>

</div>

</section>

<footer>
<p>© 2026 SmileCare Dental Clinic</p>
</footer>

</body>
</html>
</html>
