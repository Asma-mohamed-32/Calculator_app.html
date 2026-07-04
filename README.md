# Calculator_app.html
<!DOCTYPE html>
<html>
<head>
    <title>Samsung Calculator</title>
    <link rel="stylesheet" href="s">
    <style>
        body{
    margin:0;
    display:flex;
    justify-content:center;
    align-items:center;
    height:100vh;
    background:rgb(221, 219, 203);
    font-family:Arial, sans-serif;
}

.calculator{
    width:350px;
    background: rgb(47, 46, 46);
    border-radius:20px;
    padding:25px;
}

#display{
    border-radius: 30px;
    width:100%;
    height:90px;
    background:darkgrey;
    color:black;
    font-size:48px;
    text-align:right;
    padding-right:10px;
    box-sizing:border-box;
}

.buttons{
    display:grid;
    grid-template-columns:repeat(4,1fr);
    gap:15px;
}

button{
    height:70px;
    border:none;
    border-radius:100%;
    font-size:26px;
    cursor:pointer;
    color:black;
    font-size: x-large;
    font-weight: 600;
    box-shadow: -2px -2px 2px black;
}

.number{
    background:rgb(86, 111, 111);
    color: white;
    font-weight: 500;
}

.operator{
    background:rgb(133, 130, 130);
}

.function{
    background: rgb(128, 163, 175);
    color:black;
}

.zero{
    grid-column:span 2;
    border-radius:30px;
}
    </style>
</head>
<body>

<div class="calculator">
    <input type="text" id="display" readonly>

    <div class="buttons">
        <button class="function" onclick="clearDisplay()">AC</button>
        <button class="function">+/-</button>
        <button class="function">%</button>
        <button class="operator" onclick="appendValue('/')">/</button>

        <button class="number" onclick="appendValue('7')">7</button>
        <button class="number" onclick="appendValue('8')">8</button>
        <button class="number" onclick="appendValue('9')">9</button>
        <button class="operator" onclick="appendValue('*')">×</button>

        <button class="number" onclick="appendValue('4')">4</button>
        <button class="number" onclick="appendValue('5')">5</button>
        <button class="number" onclick="appendValue('6')">6</button>
        <button class="operator" onclick="appendValue('-')">−</button>

        <button class="number" onclick="appendValue('1')">1</button>
        <button class="number" onclick="appendValue('2')">2</button>
        <button class="number" onclick="appendValue('3')">3</button>
        <button class="operator" onclick="appendValue('+')">+</button>

        <button class="number zero" onclick="appendValue('0')">0</button>
        <button class="number" onclick="appendValue('.')">.</button>
        <button class="operator" onclick="calculate()">=</button>
    </div>
</div>

<script>
    const display = document.getElementById("display");

function appendValue(value){
    display.value += value;
}

function clearDisplay(){
    display.value = "";
}

function calculate(){
    try{
        display.value = eval(display.value);
    }catch{
        display.value = "Error";
    }
}
</script>

</body>
</html>
