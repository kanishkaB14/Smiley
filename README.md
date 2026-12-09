# Ex07 Smiley Drawing using HTML5 Canvas
## Date:8/12/2026
## AIM:
To design a web application to draw a smiley face using HTML5 Canvas and JavaScript.
## DESIGN STEPS:
### Step 1:
Create an HTML5 web page with a Canvas element for drawing the smiley face.

### Step 2:
Set the width and height of the Canvas and define its drawing area.

### Step 3:
Use JavaScript to obtain the Canvas context and draw the circular face using the arc() method.

### Step 4:
Use different colors and drawing methods to create the face, eyes, nose and smiling mouth.

### Step 5:
Use CSS to create an attractive webpage and properly align the Canvas.

### Step 6:
Validate the HTML and CSS code and execute the web application in Localhost.

## PROGRAM
```
<html>
    <head>
        <title>Smiley</title>
        <style>
            canvas
            {
                border: 5px solid rgb(16, 16, 16);
            }
        </style>
    </head>
    <body>
        <h1> KANISHKA B (26010203) </h1>
        <canvas id="myCanvas" width="500" height="500"></canvas>
        <script>
            var c=document.getElementById("myCanvas");
            var ctx=c.getContext("2d");

            ctx.beginPath();
            ctx.arc(250,250,150,0,2*Math.PI);
            ctx.fillStyle="brown";
            ctx.fill();

            ctx.beginPath();
            ctx.arc(200,210,22,0,2*Math.PI);
            ctx.fillStyle="white";
            ctx.fill();

            ctx.beginPath();
            ctx.arc(300,210,22,0,2*Math.PI);
            ctx.fillStyle="white";
            ctx.fill();

            ctx.beginPath();
            ctx.arc(200,210,10,0,2*Math.PI);
            ctx.fillStyle="brown";
            ctx.fill();

            ctx.beginPath();
            ctx.arc(300,210,10,0,2*Math.PI);
            ctx.fillStyle="brown";
            ctx.fill();

            ctx.beginPath();
            ctx.arc(250,260,75,0,Math.PI);
            ctx.fillStyle="white";
            ctx.fill();
        </script>
    </body>
</html>
```


## OUTPUT

![alt text](<Screenshot 2026-12-09 201146.png>)

## RESULT
Thus the program for creating Smiley using HTML5 Canvas graphics is successfully executed.
