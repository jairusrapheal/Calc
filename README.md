# Ex.06 Design of a Standard Calculator
## Date:06-12-2026

## AIM:
To design a web application for a standard calculator with minimum five operations using JavaScript.

## DESIGN STEPS:

### Step 1:
Clone the github repository and create Django admin interface.

### Step 2:
Change settings.py file to allow request from all hosts.

### Step 3:
Use CSS for creating attractive colors.

### Step 4:
Write JavaScript program for implementing five different operations.

### Step 5:
Validate the HTML and CSS code.

### Step 6:
Publish the website in Localhost.

## PROGRAM :
```

<html>
    <head>
        <title>Calculator</title>
        <link rel="stylesheet" href="calculator.css">
    </head>
    <body>
          <script>
            function Append(x)
            {
                document.getElementById("display").value += x;
            }

            function Clear()
            {
                document.getElementById("display").value = " ";
            }

            function Result()
            {
                var x = document.getElementById("display").value;
                document.getElementById("display").value = eval(x);
            }
        </script>
        
        <div class="container">
            <input type="text" id="display" disabled>

            <div class="parent">
                <div class="child1">
                    <button onclick="Append('1')">1</button>
                </div>
                <div class="child2">
                    <button onclick="Append('2')">2</button>
                </div>
                <div class="child3">
                    <button onclick="Append('3')">3</button>
                </div>
                <div class="child4">
                    <button onclick="Append('+')">+</button>
                </div>
                <br><br>
            </div>

            <div class="parent">
                <div class="child1">
                    <button onclick="Append('4')">4</button>
                </div>
                <div class="child2">
                    <button onclick="Append('5')">5</button>
                </div>
                <div class="child3">
                    <button onclick="Append('6')">6</button>
                </div>
                <div class="child4">
                    <button onclick="Append('-')">-</button>
                </div>
                <br><br>
            </div>

            <div class="parent">
                <div class="child1">
                    <button onclick="Append('7')">7</button>
                </div>
                <div class="child2">
                    <button onclick="Append('8')">8</button>
                </div>
                <div class="child3">
                    <button onclick="Append('9')">9</button>
                </div>
                <div class="child4">
                    <button onclick="Append('*')">x</button>
                </div>
                <br><br>
            </div>

            <div class="parent">
                <div class="child1">
                    <button onclick="Append('0')">0</button>
                </div>
                <div class="child2">
                    <button onclick="Append('/')">/</button>
                </div>
                <div class="child3">
                    <button onclick="Result()">=</button>
                </div>
                <div class="child4">
                    <button onclick="Clear()">AC</button>
                </div>
                <br><br>
            </div>
        </div>

        <footer>
             &copy; JAIRUS RAPHEAL (26011256)
        </footer>


    </body>
</html>

calculator.css
body {
    font-family: Arial;
    background-color: lightgray;
}
.container {
    width: 250px;
    margin: 100px auto;
    padding: 15px;
    background-color: white;
    border: 1px solid black;
}

#display {
    width: 95%;
    height: 40px;
    margin-bottom: 15px;
    font-size: 20px;
    text-align: right;
}

.parent {
    display: flex;
    gap: 5px;
    margin-bottom: 5px;
}

button {
    width: 55px;
    height: 40px;
    font-size: 18px;
    cursor: pointer;
}
```

## OUTPUT:
<img width="1600" height="900" alt="WhatsApp Image 2026-12-12 at 12 22 25 AM" src="https://github.com/user-attachments/assets/ef740067-3417-40ff-8cea-16c77b849851" />

server side:

![alt text](<Screenshot (16).png>)

## RESULT:
The program for designing a standard calculator using HTML, CSS and JavaScript is executed successfully.
