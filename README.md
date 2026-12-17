# Ex.05 Complex Problem: Restaurant Website
## Date:17.12.2026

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
        <title>My web page</title>
        <link href="home.css" rel="stylesheet">
    </head>
        <body align ="center">
            
            <nav>
               <a href="home.html">HOME</a>
               <a href="menu.html">MENU</a>
               <a href="admin.html">ADMIN</a>
               <a href="contact.html">CONTACT</a>
            </nav>
            
            <h1>German delicioso</h1>
        
        <div class="container">
             <div class="image">
                 <img src="german.jpg">
             </div>

            <div class="content">

            <h2>GERMAN RESTAURANT</h2>

            <p><b>Welcome to our restaurant!
            </b>
            </p>

            <p>
                <b>A beautiful blend of flavours</b>
            </p>

            <p>
                <b>"Indulge in a culinary journey that combines the best of MEXICAN cuisines"</b>
                <br>
            </p>
            <p>
                
            <b>we serve the best food </b>
           
            </p>

           </div>
    </div>
            <footer>
                &copy; Jhanani K - 26013893
            </footer>

    </body>
  
</html>

body
{
    background-color:skyblue;
    padding: 20px;
    font-family:system-ui, -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Oxygen, Ubuntu, Cantarell, 'Open Sans', 'Helvetica Neue', sans-serif;
    text-align: center;
}
nav
{
    background-color:purple;
    padding: 10px;
    text-align: center;
    position:fixed;
    top:0;
    left:0;
    width: 100%;

}
nav a
{
    color:white;
    margin: 30px;
    font-size: 18px;
    font-family: 'Gill Sans', 'Gill Sans MT', Calibri, 'Trebuchet MS', sans-serif;
    
   
}
h1
{
    color:purple;
    text-align:center;
    font-size: 38px;
    font-family:'Gill Sans', 'Gill Sans MT', Calibri, 'Trebuchet MS', sans-serif;
    padding: 20px;
}


.container {
    display: flex;
    align-items: center;
    justify-content: space-around;
    padding: 10px;
    font-size: 18px;
    font-family:Cambria, Cochin, Georgia, Times, 'Times New Roman', serif;
}
.image {
    width: 85%;
}
.image img {
    width: 100%;
    height: 600px;
    border-radius: 18px;
}
.content {
    width: 50%;
    text-align: center;
    padding: 10px;
}

h2
{
    font-size: 28px;
    color:purple;
    text-align:center;
}
.content p {
    font-size: 20px;
}
footer
{
    background-color:purple;
    color: white;
    text-align: center;
    padding: 15px;
    position:fixed;
    bottom:0;
    width: 100%;
    left:0;
}

<html>
    <head>
        <title> web page</title>
        <link href="menu.css" rel="stylesheet">
    </head>
        <body align ="center">
            
            <nav>
               <a href="home.html">HOME</a>
               <a href="menu.html">MENU</a>
               <a href="admin.html">ADMIN</a>
               <a href="contact.html">CONTACT</a>
            </nav>
            <div class="food">
            <h1>MENU</h1>
            <div class="menu-item">
                <img src="tacos.jpeg">
                <h2>Tacos</h2>
                <p>Price:180</p>
            </div>
            <div class="menu-item">
                <img src="buritos.jpeg">
                <h2>Burritos</h2>
                <p>Price:250</p>
            </div>
            <div class="menu-item">
                <img src="nachos.jpeg" >
                <h2>Nachos</h2>
                <p>Price:200</p>
            </div>
            <div class="menu-item">
                <img src="quesalidas.jpeg">
                <h2>Quesadillas</h2> 
                <p>Price:150</p> 
            </div>
            <div class="menu-item">
                <img src="enchiladas.jpeg">
                <h2>Enchiladas</h2>
                <p>Price:220</p>

            </div> 
<footer>
                &copy; Jhanani K - 26013893
            </footer>

    </body>
  
</html>

body
{

    background-image: url("restaurant.jpeg");
    background-position: center;
    padding: 20px;
    font-family: 'Times New Roman', Times, serif;
    text-align: center;
}
nav
{
    background-color: purple;
    padding: 10px;
    text-align: center;
    position:fixed;
    top:0;
    left:0;
    width: 100%;

}
nav a
{
    color:white;
    margin: 30px;
    font-size: 18px;
    font-family: 'Gill Sans', 'Gill Sans MT', Calibri, 'Trebuchet MS', sans-serif;

}
.food h1
{
    color:skyblue;
    font-size: 40px;
    margin: 30px;
}

.menu-item
{
    background-color: white;
    display: inline-block;
    width: 170px;
    margin: 20px;
    padding: 10px;
    border-radius: 15px;
    border: 2px solid purple;
    height: 380px;
    font-family: Impact, Haettenschweiler, 'Arial Narrow Bold', sans-serif;
    background-color:skyblue;

}

.menu-item img
{
    width: 170px;
    height: 190px;
    border-radius: 12px;

}
.menu-item h2
{
    color:purple;
}

footer
{
    background-color: purple;
    color: white;
    text-align: center;
    position:fixed;
    bottom:0;
    height: 50px;
    width: 100%;
    left:0;
}


<html>
    <head>
        <title>web page</title>
        <link href="admin.css" rel="stylesheet">
    </head>
        <body align ="center">
            
            <nav>
               <a href="home.html">HOME</a>
               <a href="menu.html">MENU</a>
               <a href="admin.html">ADMIN</a>
               <a href="contact.html">CONTACT</a>
            </nav>
            <h1>ADMIN TEAM</h1>
              <div class="admin">
                <div class="admin-item">
                    <img src="jhan.jpeg">
                    <h2>Jhanani.K</h2>
                    <p>CEO</p>
                </div>
                <div class="admin-item">
                    <img src="virat.jpeg">
                    <h2>Virat Kohli</h2>
                    <p>Marketing Manager</p>
                </div>
                <div class="admin-item">
                    <img src="hardik.jpeg">
                    <h2>Hardik pandya</h2>
                    <p>Operations Manager</p>
                </div>
                <div class="admin-item">
                    <img src="shubman.jpeg">
                    <h2>Shubman gill</h2>
                    <p>HR Manager</p>
                </div>
                <div class="admin-item">
                    <img src="dhoni.jpeg">
                    <h2>Dhoni</h2>
                    <p>Executive chef</p>
                </div>
              </div>


<footer>
                &copy; Jhanani K - 26013893
            </footer>

    </body>
  
</html>

body
{
    background-color:skyblue;
    padding: 50px;
    font-family: system-ui, -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Oxygen, Ubuntu, Cantarell, 'Open Sans', 'Helvetica Neue', sans-serif;
    text-align: center;
    
}
h1{
    color:purple;
    text-align:center;
    font-size: 60px;
    font-family:Cambria, Cochin, Georgia, Times, 'Times New Roman', serif;
    padding: 20px;
}
nav
{
    background-color: purple;
    padding: 10px;
    text-align: center;
    position:fixed;
    top:0;
    left:0;
    width: 100%;

}
nav a
{
    color:skyblue;
    margin: 30px;
    font-size: 18px;
    font-family: 'Courier New', Courier, monospace;
   
}
.admin-item
{
    background-color:skyblue;
    display:inline-block;
    width: 160px;
    padding: 10px;
    border-radius: 24px;
    border: 2px solid purple;
    height: 320px;
    font-size: 15px;
    font-family:system-ui, -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Oxygen, Ubuntu, Cantarell, 'Open Sans', 'Helvetica Neue', sans-serif;
    

}
.admin-item img
{
    width: 170px;
    height: 200px;
    border-radius: 12px;
    
}
.admin-item h2
{
    color: purple;
}
.content{
    color : purple;
    font-size: 30px;
    
}

footer
{
    background-color: purple;
    color: white;
    text-align: center;
    padding: 15px;
    position:fixed;
    bottom:0;
    width: 100%;
    left:0;
    
}


<html>
    <head>
        <title>web page</title>
        <link href="contact.css" rel="stylesheet">
    </head>
        <body align ="center">
            
            <nav>
               <a href="home.html">HOME</a>
               <a href="menu.html">MENU</a>
               <a href="admin.html">ADMIN</a>
               <a href="contact.html">CONTACT</a>
            </nav>
            <h1>CONTACT US</h1>
            <p align="left"><b>No. 21,Keera mandapam kanchipuram.</b></p>
            <h2 align="left">Opening hours:</h2>
            <h2>Monday to friday :</h2>
            <h3>10:00 am to 9:00 pm </h3>
            <h2>Weekends:</h2>
            <h3>1:00pm to 8:00pm</h3>
            <br>
            <h2 align="left">Contact Information:</h2>
            <p align="left"><b>Phone: +91 987654321</b></p>
            <p align="left"><b>Email: jhananik@gmail.com</b></p>
            <p><b> Thank you so much for visiting! Please come again!</b></p>
            <br>
            <p><b>We are looking forward for ur arrival!!</b></p>
            <br>
            


<footer>
                &copy; Jhanani K - 26013893
 </footer>

    </body>
  
</html>

body
{ 
    background-color:skyblue;
    font-family: 'Times New Roman', Times, serif;
    text-align: center;
    align-items: center;
    
}
nav
{
    background-color: purple;
    padding: 10px;
    text-align: center;
    position:fixed;
    top:0;
    left:0;
    width: 100%;

}
nav a
{
    color:skyblue;
    margin: 30px;
    font-size: 18px;
    font-family:Cambria, Cochin, Georgia, Times, 'Times New Roman', serif ;
   
}
h1
{
    color:purple;
    text-align:center;
    font-size: 34px;
    font-family:'Courier New', Courier, monospace;

}
p
{
    font-size: 18px;
    font-family:Cambria, Cochin, Georgia, Times, 'Times New Roman', serif;
    text-align: center;
   
}
h2
{
    color:purple;
    text-align:center;
    font-size: 30px;
    font-family:Cambria, Cochin, Georgia, Times, 'Times New Roman', serif;
   

}
h3
{
    color:purple;
    text-align:center;
    font-size: 18px;
    font-family:'Gill Sans', 'Gill Sans MT', Calibri, 'Trebuchet MS', sans-serif


}
footer
{
    background-color:purple;
    color: white;
    text-align: center;
    padding: 12px;
    position:fixed;
    bottom:0;
    width: 100%;
    left:0;
}

```


## OUTPUT:
![alt text](<Screenshot (8).png>)
![alt text](<Screenshot (9).png>)
![alt text](<Screenshot (10).png>)
![alt text](<Screenshot (11).png>)

## RESULT:
The program for designing static Restaurant website using HTML and CSS is completed successfully.
