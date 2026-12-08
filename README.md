# Ex.05 Complex Problem: Restaurant Website
## Date:07/12/2026

## AIM:
To develop a static Restaurant website to display the food items and services provided by them.

## DESIGN STEPS:

### Step 1:
Requirement collection.

### Step 2:
Creating the layout using HTML and CSS.

### Step 3:
Updating the sample content.

### Step 4:
Choose the appropriate style and color scheme.

### Step 5:
Validate the layout in various browsers.

### Step 6:
Validate the HTML code.

### Step 7:
Publish the website in Localhost.

## PROGRAM:
```
<html>
<head>
    <title>Food Paradise</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>

    <div class="navbar">
        <h2 align="'center">FOOD PARADISE</h2>
        <a href="saranya.html">HOME</a>
        <a href="menu.html">MENU</a>
        <a href="admin.html">ADMIN</a>
        <a href="contact.html">CONTACT</a>">
    </div>

    <h1>WELCOME TO FOOD PARADISE</h1>
    <h3>Enjoy Your Favourite Food!</h3>

    <p>
        We serve delicious pizza, burger, sushi and pasta.
        Enjoy tasty food with your family and friends.
    </p>

    <img src="images/pizza.jpg.jpeg" width="350">
    <img src="images/burger.jpg.jpeg" width="350" >

    <h2>THANK YOU FOR VISITING US!</h2>

</body>
</html>


<html>
<head>
    <title>Food Menu</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>

<div class="food">

    <div class="food-item">
        <img src="images/pizza.jpg.jpeg">
        <h2>Pizza</h2>
        <p>Price: ₹450</p>
    </div>

    <div class="food-item">
        <img src="images/burger.jpg.jpeg">
        <h2>Burger</h2>
        <p>Price: ₹250</p>
    </div>

    <div class="food-item">
        <img src="images/sushi.jpg.jpeg">
        <h2>Sushi</h2>
        <p>Price: ₹500</p>
    </div>

    <div class="food-item">
        <img src="images/pasta.jpg.jpeg">
        <h2>Pasta</h2>
        <p>Price: ₹300</p>
    </div>

</div>
</body>
</html>

<html>
<head>
    <title>Admin Team</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>

    <div class="navbar">
        <h2>FOOD PARADISE</h2>
        <a href="home.html">HOME</a>
        <a href="menu.html">MENU</a>
        <a href="admin.html">ADMIN</a>
        <a href="contact.html">CONTACT</a>
    </div>

    <h1>OUR SPECIAL GUESTS</h1>
    <h3>Meet Our Favourite Stars!</h3>

    <div class="food">
        <div>
        <img src="images/mamitha.jpg.jpeg" width="180" height="180">
        <h2>Mamitha Baiju</h2>
        <p>Special Guest</p>
    </div>

    <div>
        <img src="images/vijay.jpg.jpeg" width="180" height="180">
        <h2>Thalapathy Vijay</h2>
        <p>Special Guest</p>
    </div>

    <div >
        <img src="images/samantha.jpg.jpeg" width="180" height="180">
        <h2>Samantha</h2>
        <p>Special Guest</p>
    </div>

    <div>
        <img src="images/saipallavi.jpg.jpeg" width="180" height="180">
        <h2>Sai Pallavi</h2>
        <p>Special Guest</p>
    </div>

    <div >
        <img src="images/nazriya.jpg.jpeg" width="180" height="180">
        <h2>Nazriya</h2>
        <p>Special Guest</p>
    </div>

</body>
</html>

<html>
<head>
    <title>Contact Us</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>

    <div class="navbar">
        <h2>FOOD PARADISE</h2>
        <a href="home.html">HOME</a>
        <a href="menu.html">MENU</a>
        <a href="admin.html">ADMIN</a>
        <a href="contact.html">CONTACT</a>
    </div>

    <h1>CONTACT US</h1>

    <h2>Visit Our Restaurant</h2>

    <p>Food Paradise</p>
    <p>123, Chennai, Tamil Nadu, India</p>

    <h2>Phone Number</h2>
    <p>+91 9876543210</p>

    <h2>Email ID</h2>
    <p>foodparadise@gmail.com</p>

    <h2>Opening Hours</h2>
    <p>Monday - Sunday</p>
    <p>10 AM - 10 PM</p>

</body>
</html>

body {
    background-color: #fff8e7;
    text-align: center;
    font-family: Arial;
}

.navbar {
    background-color: #263b35;
    padding: 20px;
}

.navbar h2 {
    color: white;
}

.navbar a {
    color: white;
    margin: 20px;
    text-decoration: none;
}

h1 {
    color: brown;
    font-size: 40px;
}

p {
    font-size: 18px;
    color: #333333;
}

h2 {
    color: brown;
}

.food {
    display: flex;
    justify-content: center;
    gap: 15px;
    flex-wrap: nowrap;
    width: 100%;
}

.food-item {
    background-color: white;
    width: 220px;
    padding: 10px;
    border: 1px solid gray;
    border-radius: 10px;
    flex-shrink: 0;
}

.food-item img {
    width: 180px;
    height: 150px;
    margin: 10px;
    border-radius: 10px;
}

```

## OUTPUT:
![alt text](image-2.png)
![alt text](image-1.png)
![alt text](image-4.png)
![alt text](image-3.png)
## RESULT:
The program for designing static Restaurant website using HTML and CSS is completed successfully.
