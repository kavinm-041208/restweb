# Ex.05 Complex Problem: Restaurant Website
## Date:10/12/2026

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
home.html
<html>
    <head>
        <title>home</title>
        <link rel="stylesheet" href="style.css">
    </head>
    <body>
        <div class="home">
            <div class="name">
                <br>
                <h1>THE TASTE OF TAMILNADU</h1>
                <div class="side">
                    <a href="home.html">Home</a> <a href="menu.html">Menu</a> <a href="admin.html">Admin</a> <a href="contact.html">Contact</a>
                </div>
                <div class="p1">
                    <p>....The Soul of TAMILNADU on your plate....</p>
                </div>
                <div class="d1">
                    <p>"Experience authentic SOUTH INDIAN flavors served with the warmth and tradition of Tamil culture"</p>
                </div>
                <br>
                <br>
                <br>
                <br>
                <br>
                <br>
                <br>
                <br>
                <br>
                <br>
                <br>
                <br>
                <br>
                <br>
                <br>
                <br>
                <br>
                <br>
                <br>
                <br>
            
                <footer>
            <p>&copy;RITHANI.P (25017521)</p>
        </footer>

            </div>
                
            </div>
            
                 
        </div>
        
    </body>
</html>
style.css
.home {
    background:url(home\ page.jpeg);
    height:700px;
    background-position:center;
    background-size:cover;
    text-align:center;
    color:brown;
    font-family: 'Times New Roman', Times, serif;
    font-size:larger;
}

.side {
    text-align:end;
    position:relative;
    bottom:20px;
    font-size:larger;
    color:red;
    word-spacing:20px;
    font-family:Georgia, 'Times New Roman', Times, serif;
    
}

.p1 {
    font-family:'Lucida Sans', 'Lucida Sans Regular', 'Lucida Grande', 'Lucida Sans Unicode', Geneva, Verdana, sans-serif;
    color:blueviolet;
    position:relative;
    bottom:50px;
    
}

.d1{
    font-family:'Gill Sans', 'Gill Sans MT', Calibri, 'Trebuchet MS', sans-serif;
    color:rgb(107, 47, 47);
    font-size:large;
    position:relative;
    bottom:30px;

}


.image {
    position:relative;
    bottom: 30px;
}

footer {
    background-color:antiquewhite;
    font-family:'Times New Roman', Times, serif;
    color:black;
    position:relative;
    top:10px;
    text-align:center;

}

menu.html
<html>
    <head>
        <title>menu</title>
        <link rel="stylesheet" href="style1.css">
    </head>
    <body>
        <div class="menu">
            <div class="name1">
                <br>
                <h1>MENU</h1>
                </div>
        
                  <div class="side1">
                  <a href="home.html">Home</a> <a href="menu.html">Menu</a> <a href="admin.html">Admin</a> <a href="contact.html">Contact</a>
                  </div>
                  <div class="menugrid">
                    <div class="menuitem">
                        <img src="dosa.jpg" width="300" height="150">
                        <h1>DOSA</h1>
                        <p>Rs.100</p>
                    </div>
                    <div class="menuitem">
                        <img src="meals.avif" width="300" height="150">
                        <h1>Special Meals</h1>
                        <p>Rs.200</p>
                    </div>
                    <div class="menuitem">
                        <img src="idli.jpeg" width="300" height="150">
                        <h1>Idly</h1>
                        <p>Rs.50</p>
                    </div>
                    
                    <div class="menuitem">
                        <img src="icecreams.jpeg" width="300" height="150">
                        <h1>Icecreams</h1>
                        <p>Rs.100</p>
                    </div>
                    <div class="menuitem">
                        <img src="mini tiffin.png" width="300" height="150">
                        <h1>Mini Tiffin</h1>
                        <p>Rs.180</p>
                    </div>
                    <div class="menuitem">
                        <img src="Cakes.jpeg" width="300" height="150">
                        <h1>Desserts</h1>
                        <p>Rs.150</p>
                    </div>
                  </div>
                  <footer>
            <p>&copy;RITHANI.P (25017521)</p>
        </footer>

            
    </body>
</html>

style1.css
.menu {
    background-image:url(menu\ page.jpeg) ;
    background-position: center;
    background-size:cover;
    position:relative;
    height:700px;
    
}

.name1 {
    text-align:center;
    font-size:larger;
    font-family:fantasy;
    letter-spacing:15px ;
    color:lightcoral;
    font-size:larger;
}

.side1{
    position:relative;
    bottom:70px;
    text-align:end;
    font-size:large;
    word-spacing:15px ;
    font-family:Georgia, 'Times New Roman', Times, serif;

}

.menugrid {
    display:grid;
    grid-template-columns: repeat(auto-fit,minmax(80px,1fr));
    gap:40px;
    justify-items: center;
    padding:15px;
    width:auto;
    position:relative;
    top:40px;
    
}

.menuitem {
    background-color:pink;
    border-radius: 5px;
    text-align:center;
    padding:10px;
    width:100%;
}

.menuitem img {
    border-radius:5px;
    width:100%;
    height:190px;
    object-fit: cover;
}

.menuitem h1 {
    font-size: 1.5em;
    color:black;
    margin-top: 15px;
    font-family:'Times New Roman', Times, serif;
}

.menuitem p {
    color:black;
    margin-bottom: 0px;
    font-size:larger;
}


footer {
    background-color:antiquewhite;
    font-family:'Times New Roman', Times, serif;
    color:black;
    position:relative;
    top:210px;
    text-align:center;
    letter-spacing:3px;
    font-size:larger;
}

admin.html
<html>
    <head>
        <title>admin</title>
        <link rel="stylesheet" href="style2.css">
    </head>
    <body>
        <div class="admin">
            <div class="name">
                <br>
                ADMINS
            </div>
                    <div class="side">
                <a href="home.html">Home</a> <a href="menu.html">Menu</a> <a href="admin.html">Admin</a> <a href="contact.html">Contact</a>
            </div>
            <div class="admingrid">
                <div class="adminlist">
                    <img src="Founder.jpeg" width="140" height="250">
                    <h1>RITHANI</h1>
                    <p class="post">Founder</p>
                </div>
                <div class="adminlist">
                    <img src="CEO .jpeg" width="140" height="250">
                    <h1>KRISHVITHA</h1>
                    <p class="post">CEO</p>
                </div>
                <div class="adminlist">
                    <img src="Brand Ambassador.jpeg" width="140" height="250">
                    <h1>JOTHI PRIYA</h1>
                    <p class="post">Brand Ambassador</p>
                </div>
                <div class="adminlist">
                    <img src="Chef.jpeg" width="140" height="250">
                    <h1>KRISHNA VENI</h1>
                    <p class="post">Chef</p>
                </div>
                <div class="adminlist">
                    <img src="Co-Chef.jpeg" width="140" height="250">
                    <h1>SARAVANA KUMAR</h1>
                    <p class="post">Co-Chef</p>
                </div>
                <div class="adminlist">
                    <img src="Managing Director.jpeg" width="140" height="250">
                    <h1>PERIYASAMY</h1>
                    <p class="post">Managing Director</p>
                </div>
            </div>
            <div class="footer">
            <p>&copy;RITHANI.P (25017521)</p>
        </footer>
        </div>
    </body>
</html>
style2.css
.admin {
    background-image:url(admin\ page.jpeg);
    background-position: center;
    background-size: cover;
    position:relative;
    height:700px;
}

.name {
    font-family:Impact, Haettenschweiler, 'Arial Narrow Bold', sans-serif;
    text-align:center;
    font-size:50px;
    position:relative;
    bottom:55px;
    letter-spacing:25px;
}

.side {
    text-align:end;
    position:relative;
    bottom:20px;
    font-size:larger;
    word-spacing:15px;
    font-family:Georgia, 'Times New Roman', Times, serif;
}

.admingrid {
    display:grid;
    grid-template-columns:repeat(auto-fit,minmax(90px,1fr));
    gap:50px;
    justify-items: center;
    padding:20px;
    margin-top:-50px;
    position:relative;
    top:50px;
}

.adminlist {
    background-color:bisque;
    border-radius: 10px;
    text-align: center;
    padding: 20px;
    width:100%;
}

.adminlist img {
    border-radius: 10px;
    width:100%;
    height:350px;
    object-fit: cover;
    border-radius: 50%/35%;
}

.adminlist h1 {
    font-size:larger;
    color:black;
    margin-top: 15px;
    font-family:Georgia, 'Times New Roman', Times, serif;
}

.adminlist p {
    color:black;
    margin-bottom: 0px;
    font-size:20px;
    font-family: fantasy;
}

.footer {
    background-color:beige;
    font-family:'Times New Roman', Times, serif;
    color:black;
    position:relative;
    top:70px;
    text-align:center;
    font-size: larger;
    letter-spacing: 3px;

}
contact.html
<html>
    <head>
        <title>Restaurant</title>
        <link rel="stylesheet" href="style3.css">
    </head>
    <body>
       
       <h1>Contact Us</h1><br>
                <div class="menu">
                    
                <a href="home.html" title="Home">Home</a>
                 <a href="menu.html" title="Menu">Menu</a>
                 <a href="admin.html" title="Admin">Admin</a>
                 <a href="contact.html" title="Contact">Contact</a>
                 
            </div>
            <div class="container">
                <div class="address">
                    <h2>Contact Us</h2><br>
                    Visit us at:<br>
                    123, Laxmi nagar,Amman nagar,Tirupur.<br>
                    Phone:8056911014<br>
                    Email:tasteoftamilnadu@gmail.com
                </div>
                 <div class="footer">
                <footer>&copy; RITHANI.P(25017521)</footer>
            </div>
            </div>
            </body>
            </html>


style3.css
body{
     background:url(contact\ page.jpeg) no-repeat center/cover;
     height: 5px;
     margin: 0;
}
.container{
    display:flex;
    flex-wrap: wrap;
    background-color: peachpuff;
    width: 100%;  
    gap: 20px; 
    align-items: center; 

}

h1{
    text-align: center;
    margin-top: 7px;
    color: white;
}
.menu{
    position: absolute;
    top: 7%;
    left: 39%;
    font-size: 25px;
    display: flex;
    gap: 18px;
    
}
a{
    color: black;
    text-decoration: none;
    
}
a:hover{
    color:rgb(255, 0, 17);
}
.footer{
    margin-top: 1275px;
    position: absolute;
    left: 0;
    text-align: center;
    width: 100%;
    background-color: peachpuff;
    font-size: 23px;
     
}
.address{
    text-align: center;
    position: absolute;
    left: 40%;
    margin-top: 500px;
    font-size: 20px;
    width: 300px;     
    color: white;     
}


## OUTPUT:

<img width="1920" height="1200" alt="image" src="https://github.com/user-attachments/assets/ad34522f-3024-4492-b07f-e11b1c2ba845" />
<img width="1920" height="1200" alt="image" src="https://github.com/user-attachments/assets/7799c790-e6ed-48db-a3df-f17c377626ce" />

<img width="1920" height="1200" alt="image" src="https://github.com/user-attachments/assets/2f85d98d-1449-41b2-997b-309e257cab0a" />

<img width="1920" height="1200" alt="image" src="https://github.com/user-attachments/assets/a25230ae-882f-4eba-9597-6e38547c1434" />



## RESULT:
The program for designing static Restaurant website using HTML and CSS is completed successfully.
