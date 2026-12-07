# Ex.No:06 JavaScript Calculator
## Date:6/12/26
## AIM

To design and develop a simple calculator using HTML, CSS, and JavaScript to perform basic arithmetic operations such as addition, subtraction, multiplication, and division.

## ALGORITHM

1. Create an HTML page to design the calculator interface.
2. Create a display field to show the numbers and calculation results.
3. Create buttons for digits from 0 to 9 and arithmetic operators.
4. Use CSS to arrange and style the calculator buttons and display.
5. Write JavaScript functions to handle button clicks.
6. Store the entered numbers and operators in the calculator display.
7. Use JavaScript to evaluate the arithmetic expression.
8. Display the calculated result on the calculator screen.
9. Provide a clear button to reset the calculator.
10. Test the calculator with different arithmetic operations.

## PROGRAM
```
<!DOCTYPE html>
<html lang="en">
<head>
    <title>simple calculator</title>
     <style>
        .calc{
            height: 400px;
            width: 300px;
            background-color: palevioletred;
            text-align: center;
            padding: 20px;
            margin: auto;

        }
        input[type="button"]{
            width: 50px;
            height: 40px;
            font-size: 18px;
            margin:3px;


        }
        input[type="text"]{
            width: 230px;
            height: 35px;
            font-size: 20px;
        }
        input[value="c"]{
            background-color: plum;
            color:white;

        }
        input[value="="]{
            background-color: black;
            color:white;
        }
        
    </style>
</head>
<body>
    <div class="calc">
        <h1> SIMPLE CALCULATOR</h1>
        <input type="text" id="cal">
        <div class="row">
            <input type="button" value="1" onclick="cal.value+='1'">
            <input type="button" value="2" onclick="cal.value+='2'">
            <input type="button" value="3" onclick="cal.value+='3'">
            <input type="button" value="+" onclick="cal.value+='+'">
        </div>
        <div class="row">
            <input type="button" value="4" onclick="cal.value+='4'">
            <input type="button" value="5" onclick="cal.value+='5'">
            <input type="button" value="6" onclick="cal.value+='6'">
            <input type="button" value="-" onclick="cal.value+='-'">
       </div>
       <div class="row">
            <input type="button" value="7" onclick="cal.value+='7'">
            <input type="button" value="8" onclick="cal.value+='8'">
            <input type="button" value="9" onclick="cal.value+='9'">
            <input type="button" value="*" onclick="cal.value+='*'">
        </div>
        <div class="row">
            <input type="button" value="0" onclick="cal.value+='0'">
            <input type="button" value="=" onclick="cal.value = eval(cal.value)">
            <input type="button" value="C" onclick="cal.value=''">
            <input type="button" value="/" onclick="cal.value+='/'">
        </div>
    </div>
</body>
</html>
```

## OUTPUT
<img width="1888" height="1046" alt="Screenshot 2026-12-01 085725" src="https://github.com/user-attachments/assets/28607806-5a59-4e3f-a20f-fa1ae1f0bbba" />


## RESULT

Thus, a JavaScript-based calculator was successfully designed and developed to perform basic arithmetic operations using HTML, CSS, and JavaScript.

## RESULT

Thus, a JavaScript-based calculator was successfully designed and developed to perform basic arithmetic operations using HTML, CSS, and JavaScript.
