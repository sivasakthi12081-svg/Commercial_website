# Ex02 Commercial Website
## Date: 27-11-2026

## AIM
To create a commercial website using CSS Flexbox.

## ALGORITHM
### STEP 1
Create an HTML file (index.html)

### STEP 2
Create a CSS file (style.css)

### STEP 3
Include a navigation bar with links to different sections.

### STEP 4
Add structured sections for Homepage, Products / Services, About Us, Contact Details and User Account.

### STEP 5
Include social media links at the footer with copyright information.

### STEP 6
Define global styles for fonts, colors, and layout.

### STEP 7
Style the header, navigation bar, and sections.

### STEP 8
Use Flexbox for layout design.

### STEP 9
Add hover effects and transitions for interactivity.

### STEP 10
Add Images and Media.

### STEP 11
Use optimized images for a professional look.

### STEP 12
Open the HTML file in a browser to check layout and functionality.

### STEP 13
Fix styling issues and refine content placement.

### STEP 14
Deploy the website.

### STEP 15
Upload to GitHub Pages for free hosting.

## PROGRAM
```
index.html


<!DOCTYPE html>
<html>
<head>
    <title>SnackZone - Home</title>
    <link rel="stylesheet" href="style.css">
</head>

<body class="home-page">

<header class="main-header">
    <h1>🍿 SNACKZONE</h1>
    <p>Happiness in Every Bite!</p>
</header>

<nav>
    <a class="active" href="index.html">Home</a>
    <a href="products.html">Products</a>
    <a href="offers.html">Offers</a>
    <a href="about.html">About Us</a>
    <a href="contact.html">Contact</a>
</nav>

<section class="home-hero">
    <div class="hero-text">

        <span class="tag">WELCOME TO SNACKZONE</span>

        <h2>
            Make Every Moment<br>
            A <span>Delicious</span> One!
        </h2>

        <p>
            Discover your favourite chips, chocolates,
            cookies and tasty treats all in one place.
        </p>

        <a href="products.html" class="shop-btn">
            Explore Products →
        </a>

    </div>
</section>

<section class="home-bottom">

    <div>
        <h3>🍟 Crunchy Snacks</h3>
        <p>Enjoy every crispy bite</p>
    </div>

    <div>
        <h3>🍫 Sweet Treats</h3>
        <p>Make your day sweeter</p>
    </div>

    <div>
        <h3>🍪 Tasty Cookies</h3>
        <p>Perfect snacks for everyone</p>
    </div>

    <div>
        <h3>🎁 Special Offers</h3>
        <p>More taste, better value</p>
    </div>

</section>

<footer>
    © 2026 SnackZone | Taste the Happiness!
</footer>

</body>
</html>


products.html


<!DOCTYPE html>
<html>
<head>
    <title>SnackZone - Products</title>
    <link rel="stylesheet" href="style.css">
</head>

<body class="products-page">

<header class="main-header">
    <h1>🍿 OUR SNACK COLLECTION</h1>
    <p>Find Your Favourite Taste</p>
</header>

<nav>
    <a href="index.html">Home</a>
    <a class="active" href="products.html">Products</a>
    <a href="offers.html">Offers</a>
    <a href="about.html">About Us</a>
    <a href="contact.html">Contact</a>
</nav>

<h2 class="page-title">Explore Our Delicious Products</h2>
<p class="page-subtitle">Fresh Flavours and Tasty Moments!</p>

<div class="product-grid">

    <div class="product-card">
        <img src="https://images.unsplash.com/photo-1566478989037-eec170784d0b?w=500" alt="Potato Chips">
        <h3>Potato Chips</h3>
        <p>₹50</p>
        <button>Buy Now</button>
    </div>

    <div class="product-card">
        <img src="https://images.unsplash.com/photo-1499636136210-6f4ee915583e?w=500" alt="Cookies">
        <h3>Chocolate Cookies</h3>
        <p>₹80</p>
        <button>Buy Now</button>
    </div>

    <div class="product-card">
        <img src="https://images.unsplash.com/photo-1606313564200-e75d5e30476c?w=500" alt="Chocolate">
        <h3>Chocolate</h3>
        <p>₹100</p>
        <button>Buy Now</button>
    </div>

    <div class="product-card">
        <img src="https://images.unsplash.com/photo-1578849278619-e73505e9610f?w=500" alt="Popcorn">
        <h3>Popcorn</h3>
        <p>₹60</p>
        <button>Buy Now</button>
    </div>

    <div class="product-card">
        <img src="https://images.unsplash.com/photo-1582058091505-f87a2e55a40f?w=500" alt="Candy">
        <h3>Sweet Candies</h3>
        <p>₹30</p>
        <button>Buy Now</button>
    </div>

    <div class="product-card">
        <img src="https://images.unsplash.com/photo-1601050690597-df0568f70950?w=500" alt="Snack Mix">
        <h3>Snack Mix</h3>
        <p>₹90</p>
        <button>Buy Now</button>
    </div>

    <div class="product-card">
        <img src="https://images.unsplash.com/photo-1558961363-fa8fdf82db35?w=500" alt="Biscuits">
        <h3>Biscuits</h3>
        <p>₹40</p>
        <button>Buy Now</button>
    </div>

    <div class="product-card">
        <img src="https://images.unsplash.com/photo-1551024506-0bccd828d307?w=500" alt="Donuts">
        <h3>Donuts</h3>
        <p>₹70</p>
        <button>Buy Now</button>
    </div>

    <div class="product-card">
        <img src="https://images.unsplash.com/photo-1488477181946-6428a0291777?w=500" alt="Dessert">
        <h3>Sweet Dessert</h3>
        <p>₹120</p>
        <button>Buy Now</button>
    </div>

    <div class="product-card">
        <img src="https://images.unsplash.com/photo-1606312619070-d48b4c652a52?w=500" alt="Brownies">
        <h3>Brownies</h3>
        <p>₹90</p>
        <button>Buy Now</button>
    </div>

    <div class="product-card">
        <img src="https://images.unsplash.com/photo-1541783245831-57d6fb0926d3?w=500" alt="Butter Cookies">
        <h3>Butter Cookies</h3>
        <p>₹65</p>
        <button>Buy Now</button>
    </div>

    <div class="product-card">
        <img src="https://images.unsplash.com/photo-1543255006-d6395b6f1171?w=500" alt="Waffles">
        <h3>Waffles</h3>
        <p>₹110</p>
        <button>Buy Now</button>
    </div>

    <div class="product-card">
        <img src="https://images.unsplash.com/photo-1576618148400-f54bed99fcfd?w=500" alt="Ice Cream">
        <h3>Ice Cream</h3>
        <p>₹75</p>
        <button>Buy Now</button>
    </div>

    <div class="product-card">
        <img src="https://images.unsplash.com/photo-1551024601-bec78aea704b?w=500" alt="Sweet Treats">
        <h3>Sweet Treats</h3>
        <p>₹85</p>
        <button>Buy Now</button>
    </div>

    <div class="product-card">
        <img src="https://images.unsplash.com/photo-1511381939415-e44015466834?w=500" alt="Chocolate Treats">
        <h3>Chocolate Treats</h3>
        <p>₹130</p>
        <button>Buy Now</button>
    </div>

</div>

<footer>
    © 2026 SnackZone | All Rights Reserved
</footer>

</body>
</html>


offers.html


<!DOCTYPE html>
<html>
<head>
    <title>SnackZone - Offers</title>
    <link rel="stylesheet" href="style.css">
</head>

<body class="offers-page">

<header class="main-header">
    <h1>🎁 SPECIAL OFFERS</h1>
    <p>More Snacks, More Savings!</p>
</header>

<nav>
    <a href="index.html">Home</a>
    <a href="products.html">Products</a>
    <a class="active" href="offers.html">Offers</a>
    <a href="about.html">About Us</a>
    <a href="contact.html">Contact</a>
</nav>

<section class="offer-banner">
    <h2>SNACK FESTIVAL</h2>
    <h1>UP TO 40% OFF</h1>
    <p>Enjoy Amazing Deals on Your Favourite Snacks!</p>

    <a href="products.html" class="shop-btn">
        Shop Now →
    </a>
</section>

<h2 class="page-title">Today's Special Deals</h2>

<div class="offer-grid">

    <div class="offer-card">
        <h2>🍟</h2>
        <h3>Chips Combo</h3>
        <p>Buy 2 packets and save more!</p>
        <strong>10% OFF</strong>
    </div>

    <div class="offer-card">
        <h2>🍫</h2>
        <h3>Chocolate Treat</h3>
        <p>Special discount on chocolates.</p>
        <strong>20% OFF</strong>
    </div>

    <div class="offer-card">
        <h2>🍪</h2>
        <h3>Cookie Collection</h3>
        <p>Enjoy delicious cookie combos.</p>
        <strong>15% OFF</strong>
    </div>

    <div class="offer-card">
        <h2>🍿</h2>
        <h3>Popcorn Party</h3>
        <p>Special offer on popcorn packs.</p>
        <strong>25% OFF</strong>
    </div>

</div>

<footer>
    © 2026 SnackZone | Enjoy Every Offer!
</footer>

</body>
</html>


about.html


<!DOCTYPE html>
<html>
<head>
    <title>SnackZone - About Us</title>
    <link rel="stylesheet" href="style.css">
</head>

<body class="about-page">

<header class="main-header">
    <h1>ABOUT SNACKZONE</h1>
    <p>Our Story, Our Passion</p>
</header>

<nav>
    <a href="index.html">Home</a>
    <a href="products.html">Products</a>
    <a href="offers.html">Offers</a>
    <a class="active" href="about.html">About Us</a>
    <a href="contact.html">Contact</a>
</nav>

<section class="about-section">

    <div class="about-image">
        <img
        src="https://images.unsplash.com/photo-1547592180-85f173990554?w=900"
        alt="Delicious Food">
    </div>

    <div class="about-content">

        <span class="tag">OUR STORY</span>

        <h2>Welcome to SnackZone!</h2>

        <p>
            SnackZone is an online snacks store created
            for people who love delicious and tasty treats.
        </p>

        <p>
            We offer a wide variety of snacks including
            chips, chocolates, biscuits, cookies, popcorn
            and many more exciting flavours.
        </p>

        <h3>Our Mission</h3>

        <p>
            Our mission is to make snack shopping simple,
            enjoyable and convenient for everyone.
        </p>

        <h3>Why Choose Us?</h3>

        <p>✔ Wide Variety of Snacks</p>
        <p>✔ Affordable Prices</p>
        <p>✔ Attractive Special Offers</p>
        <p>✔ Easy Shopping Experience</p>

        <a href="products.html" class="shop-btn">
            Explore Products →
        </a>

    </div>

</section>

<footer>
    © 2026 SnackZone | All Rights Reserved
</footer>

</body>
</html>


contact.html


<!DOCTYPE html>
<html>
<head>
    <title>SnackZone - Contact</title>
    <link rel="stylesheet" href="style.css">
</head>

<body class="contact-page">

<header class="main-header">
    <h1>CONTACT US</h1>
    <p>We Would Love to Hear From You!</p>
</header>

<nav>
    <a href="index.html">Home</a>
    <a href="products.html">Products</a>
    <a href="offers.html">Offers</a>
    <a href="about.html">About Us</a>
    <a class="active" href="contact.html">Contact</a>
</nav>

<h2 class="page-title">Get In Touch With Us</h2>

<section class="contact-section">

    <div class="contact-info">

        <h2>Let's Connect!</h2>

        <p>📧 Email: snackzone@gmail.com</p>
        <p>📞 Phone: +91 9876543210</p>
        <p>📍 Location: Chennai, Tamil Nadu, India</p>

        <h3>Follow Us</h3>

        <p>Instagram | Facebook | YouTube</p>

    </div>

    <div class="contact-form">

        <h2>Send Us a Message</h2>

        <form onsubmit="alert('Thank you for contacting SnackZone!'); return false;">

            <input type="text"
                   placeholder="Your Name"
                   required>

            <input type="email"
                   placeholder="Your Email"
                   required>

            <input type="text"
                   placeholder="Subject"
                   required>

            <textarea placeholder="Write Your Message"
                      required></textarea>

            <button type="submit">Send Message</button>

        </form>

    </div>

</section>

<footer>
    © 2026 SnackZone | All Rights Reserved
</footer>

</body>
</html>


```

## OUTPUT

![alt text](<Screenshot 2026-11-27 161356.png>)
![alt text](<Screenshot 2026-11-27 161340.png>)
![alt text](<Screenshot 2026-11-27 160918.png>)
![alt text](<Screenshot 2026-11-27 161000.png>)
![alt text](<Screenshot 2026-11-27 161016.png>)

## RESULT
The program for creating commercial website using CSS Flexbox is executed successfully.
