<!DOCTYPE html><html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Simple Calculator</title>
  <style>
    * {
      box-sizing: border-box;
      font-family: Arial, Helvetica, sans-serif;
    }body {
  height: 100vh;
  display: flex;
  justify-content: center;
  align-items: center;
  background: linear-gradient(135deg, #667eea, #764ba2);
}

.calculator {
  background: #222;
  padding: 20px;
  border-radius: 12px;
  width: 280px;
  box-shadow: 0 10px 25px rgba(0, 0, 0, 0.4);
}

.display {
  width: 100%;
  height: 60px;
  background: #000;
  color: #0f0;
  font-size: 24px;
  text-align: right;
  padding: 10px;
  border-radius: 8px;
  margin-bottom: 15px;
  overflow-x: auto;
}

.buttons {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: 10px;
}

button {
  height: 50px;
  font-size: 18px;
  border: none;
  border-radius: 8px;
  cursor: pointer;
  background: #444;
  color: #fff;
  transition: background 0.2s;
}

button:hover {
  background: #666;
}

.operator {
  background: #ff9500;
}

.operator:hover {
  background: #e08900;
}

.equal {
  background: #28a745;
  grid-column: span 2;
}

.equal:hover {
  background: #218838;
}

.clear {
  background: #dc3545;
}

.clear:hover {
  background: #c82333;
}

  </style>
</head>
<body>
  <div class="calculator">
    <div id="display" class="display">0</div><div class="buttons">
  <button class="clear" onclick="clearDisplay()">C</button>
  <button onclick="appendValue('%')">%</button>
  <button onclick="appendValue('/')" class="operator">÷</button>
  <button onclick="appendValue('*')" class="operator">×</button>

  <button onclick="appendValue('7')">7</button>
  <button onclick="appendValue('8')">8</button>
  <button onclick="appendValue('9')">9</button>
  <button onclick="appendValue('-')" class="operator">−</button>

  <button onclick="appendValue('4')">4</button>
  <button onclick="appendValue('5')">5</button>
  <button onclick="appendValue('6')">6</button>
  <button onclick="appendValue('+')" class="operator">+</button>

  <button onclick="appendValue('1')">1</button>
  <button onclick="appendValue('2')">2</button>
  <button onclick="appendValue('3')">3</button>
  <button onclick="calculate()" class="equal">=</button>

  <button onclick="appendValue('0')">0</button>
  <button onclick="appendValue('.')">.</button>
</div>

  </div>  <script>
    const display = document.getElementById('display');

    function appendValue(value) {
      if (display.innerText === '0' && value !== '.') {
        display.innerText = value;
      } else {
        display.innerText += value;
      }
    }

    function clearDisplay() {
      display.innerText = '0';
    }

    function calculate() {
      try {
        const result = eval(display.innerText);
        display.innerText = result;
      } catch (error) {
        display.innerText = 'Error';
      }
    }
  </script></body>
</html>
