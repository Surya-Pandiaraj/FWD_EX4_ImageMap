### NAME: SURYA P <br>
### REG NO: 212224230280 <br> 
### Date: 25/09/2025

## EX. No. 4 : IMAGE MAP

# AIM : 
To develop a website to display details about the places around my house.

# DESIGN STEPS :

### STEP 1
Create a Django admin interface.

### STEP 2
Download your city map from Google.

### STEP 3
Using <map> tag name the map.

### STEP 4
Create clickable regions in the image using <area> tag.

### STEP 5
Write HTML programs for all the regions identified.

### STEP 6
Execute the programs and publish them.

# CODE :
```html
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Coimbatore Tourism</title>

<style>
  /* Same colour scheme */
  :root{
    --card-bg: #ffffff;
    --page-bg-from: #fff4e6;
    --page-bg-to: #ffe6f0;
    --header: #40312f;
    --accent: #ffb366;
    --accent-2: #ffd699;
    --muted: #666;
  }

  body{
    margin:0;
    padding:0;
    font-family: "Segoe UI", Roboto, Arial, sans-serif;
    background: linear-gradient(135deg, var(--page-bg-from), var(--page-bg-to));
  }

  .navbar{
    background: var(--accent);
    padding:14px;
    text-align:center;
    font-size:18px;
    font-weight:600;
  }

  .navbar a{
    margin:0 15px;
    text-decoration:none;
    color:#000;
    padding:6px 12px;
    border-radius:6px;
  }

  .navbar a:hover{
    background: var(--accent-2);
  }

  .container{
    max-width:1100px;
    margin: 20px auto;
    background: var(--card-bg);
    border-radius:12px;
    padding:22px;
    box-shadow: 0 8px 30px rgba(0,0,0,0.12);
  }

  h1, h2{
    color: var(--header);
    text-align:center;
  }

  .place-card{
    display:flex;
    background:#fff;
    margin:16px 0;
    padding:12px;
    border-radius:10px;
    box-shadow:0 6px 20px rgba(0,0,0,0.1);
  }

  .place-card img{
    width:260px;
    height:180px;
    object-fit:cover;
    border-radius:10px;
    margin-right:15px;
  }

  .map{
    width:100%;
    height:260px;
    border-radius:12px;
    margin-top:10px;
  }

  /* Page switching */
  .page{
    display:none;
  }
  .active{
    display:block;
  }
</style>

</head>
<body>

<!-- Navigation -->
<div class="navbar">
  <a href="#" onclick="showPage('home')">Home</a>
  <a href="#" onclick="showPage('places')">Famous Places</a>
  <a href="#" onclick="showPage('about')">About Coimbatore</a>
</div>

<!-- HOME PAGE -->
<div id="home" class="page active">
  <div class="container">
    <h1>Welcome to Coimbatore</h1>
    <p style="text-align:center; font-size:17px; color:var(--muted);">
      Explore the Manchester of South India — its mountains, temples, waterfalls, food, culture, and energy!
    </p>
    <img src="coimbatore.jpg" style="width:100%; border-radius:12px;">
  </div>
</div>

<!-- PLACES PAGE -->
<div id="places" class="page">
  <div class="container">
    <h2>Famous Places in Coimbatore</h2>

    <!-- Marudhamalai -->
    <div class="place-card">
      <img src="images/marudhamalai.jpg">
      <div>
        <h3>Marudhamalai Temple</h3>
        <p>A beautiful hill temple dedicated to Lord Murugan.</p>
      </div>
    </div>
    <iframe class="map" src="https://www.google.com/maps/embed?pb=!1m18!1m12!1m3!1d3936.48!2d76.89!3d11.06!2m3!1f0!2f0!3f0!3m2!1i1024!2i768!4f13.1!3m3!1m2!1s0x3ba8592de87c4acf%3A0x64b0e8!2sMarudhamalai%20Temple!5e0!3m2!1sen!2sin!4v170"></iframe>

    <!-- Velliangiri -->
    <div class="place-card">
      <img src="images/velliangiri.jpg">
      <div>
        <h3>Velliangiri Hills</h3>
        <p>Known as the Kailash of the South. A divine trekking destination.</p>
      </div>
    </div>
    <iframe class="map" src="https://www.google.com/maps/embed?..."></iframe>

    <!-- Brookefields -->
    <div class="place-card">
      <img src="images/brookefields.jpg">
      <div>
        <h3>Brookefields Mall</h3>
        <p>The most popular mall in Coimbatore with cinema, shopping & food courts.</p>
      </div>
    </div>
    <iframe class="map" src="https://www.google.com/maps/embed?..."></iframe>

    <!-- Perur Temple -->
    <div class="place-card">
      <img src="images/temple_perur.jpg">
      <div>
        <h3>Perur Pateeswarar Temple</h3>
        <p>An ancient & culturally important Shiva temple.</p>
      </div>
    </div>
    <iframe class="map" src="https://www.google.com/maps/embed?..."></iframe>

    <!-- Siruvani -->
    <div class="place-card">
      <img src="images/siruvani.jpg">
      <div>
        <h3>Siruvani Waterfalls</h3>
        <p>Famous for its scenic beauty and the sweetest water in the world.</p>
      </div>
    </div>
    <iframe class="map" src="https://www.google.com/maps/embed?..."></iframe>

    <!-- Codissia -->
    <div class="place-card">
      <img src="images/codissia.jpg">
      <div>
        <h3>CODISSIA Trade Centre</h3>
        <p>Major events, expos & business fairs are held here.</p>
      </div>
    </div>
    <iframe class="map" src="https://www.google.com/maps/embed?..."></iframe>

  </div>
</div>

<!-- ABOUT PAGE -->
<div id="about" class="page">
  <div class="container">
    <h2>About Coimbatore</h2>
    <p style="font-size:17px; line-height:1.6; color:var(--muted);">
      Coimbatore, also known as Kovai, is the second largest city in Tamil Nadu. 
      It is famous for its textile industries, educational institutions, pleasant climate, 
      engineering hub, and spiritual places like Marudhamalai and Isha Yoga Center.
      The city is surrounded by the Western Ghats and has beautiful natural attractions 
      such as waterfalls, hills, and forests.
    </p>
  </div>
</div>

<script>
function showPage(page){
  document.querySelectorAll('.page').forEach(p => p.classList.remove('active'));
  document.getElementById(page).classList.add('active');
}
</script>

</body>
</html>
```

### OUTPUT:

<img width="1908" height="1031" alt="image" src="https://github.com/user-attachments/assets/1f68faea-c581-439c-b35f-3cc557d71941" />

<img width="1894" height="1027" alt="image" src="https://github.com/user-attachments/assets/0e1043ea-4c38-4b90-8ad1-b0958a60a762" />

###  RESULT :
The program for implementing image maps using HTML is executed successfully.
