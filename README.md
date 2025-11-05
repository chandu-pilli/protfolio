<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Calculator</title>
  <style>
    * {
      margin: 0px;
      box-sizing: border-box;
      font-family: "Poppins", sans-serif;
      font-weight: 400;
      font-style: normal;
    }

    body {
      display: flex;
      justify-content: center;
      align-items: center;
      height: 100vh;
      margin: 0;
      line-height: 28px;
      font-family: "Poppins", sans-serif;
      background-color: rgb(19, 19, 19);
    }

    .container {
      display: flex;
      justify-content: center;
      border-radius: 10px;
      box-shadow: 0px 0px 5px rgb(0, 0, 0);
    }

    .container form {
      width: 450px;
      height: 650px;
      padding: 20px;
      background-color: rgb(22, 22, 22);
      display: flex;
      flex-direction: column;
      align-items: center;
      position: relative;
      box-sizing: border-box;
      border-radius: 10px;
      border: 1px solid rgb(44, 44, 44);
      box-shadow: inset 0px 0px 4px rgb(30, 30, 30);
    }

    .result {
      margin: 10px;
      width: 90%;
      height: 100px;
      background-color: rgba(36, 36, 36, 0.799);
      color: white;
      border: 0;
      text-align: right;
      font-size: 50px;
      border-radius: 10px;
      box-shadow: 0px 0px 3px rgb(0, 0, 0);
    }

    .result:focus {
      border: 2px solid #a9baed;
    }

    .btn,
    .btn-opr {
      width: 80px;
      height: 80px;
    }

    .btn,
    .btn-cal,
    .btn-opr {
      border-radius: 16px;
      margin: 10px 5px;
      background-color: rgb(32, 32, 32);
      color: rgb(255, 255, 255);
      font-size: 26px;
      border: 0;
      box-shadow: 0px 0px 4px rgb(9, 9, 9);
    }

    .btn-cal {
      width: 170px;
      height: 80px;
      background-color: rgb(41, 41, 41);
    }

    .btn-opr {
      background-color: rgb(45, 45, 45);
    }

    .btn-opr:hover {
      background-color: rgb(32, 32, 32);
      box-shadow: inset 0px 0px 10px rgb(30, 30, 30);
    }

    .btn:hover {
      background-color: rgb(45, 45, 45);
      box-shadow: inset 0px 0px 6px rgb(0, 0, 0);
    }
  </style>
</head>
<body>
  <div class="container">
    <form onsubmit="return false">
      <input type="text" id="result" class="result" value="0" readonly>

      <div>
        <button type="button" class="btn" onclick="clearResult()">C</button>
        <button type="button" class="btn" onclick="DeleteN()">⌫</button>
        <button type="button" class="btn-opr" onclick="addOperation('%')">%</button>
        <button type="button" class="btn-opr" onclick="addOperation('/')">÷</button>
      </div>

      <div>
        <button type="button" class="btn" onclick="addNumber('7')">7</button>
        <button type="button" class="btn" onclick="addNumber('8')">8</button>
        <button type="button" class="btn" onclick="addNumber('9')">9</button>
        <button type="button" class="btn-opr" onclick="addOperation('*')">×</button>
      </div>

      <div>
        <button type="button" class="btn" onclick="addNumber('4')">4</button>
        <button type="button" class="btn" onclick="addNumber('5')">5</button>
        <button type="button" class="btn" onclick="addNumber('6')">6</button>
        <button type="button" class="btn-opr" onclick="addOperation('-')">−</button>
      </div>

      <div>
        <button type="button" class="btn" onclick="addNumber('1')">1</button>
        <button type="button" class="btn" onclick="addNumber('2')">2</button>
        <button type="button" class="btn" onclick="addNumber('3')">3</button>
        <button type="button" class="btn-opr" onclick="addOperation('+')">+</button>
      </div>

      <div>
        <button type="button" class="btn-cal" onclick="addNumber('0')">0</button>
        <button type="button" class="btn" onclick="addNumber('.')">.</button>
        <button type="button" class="btn-opr" onclick="Calculate()">=</button>
      </div>
    </form>
  </div>

  <script>
    let result = document.getElementById("result");

    function addOperation(str) {
      let laststr = result.value[result.value.length - 1];
      if (result.value == '' || result.value == 0) {
        result.value = "";
      } else {
        if (["+", "-", "*", "/", "%"].includes(laststr)) {
          result.value = result.value.substring(0, result.value.length - 1);
          result.value += str;
        } else {
          result.value += str;
        }
      }
    }

    function DeleteN() {
      result.value = result.value.substring(0, result.value.length - 1);
      if (result.value === "") result.value = "0";
    }

    function clearResult() {
      result.value = 0;
    }

    function addNumber(N) {
      if (result.value == 0) {
        result.value = '';
        result.value += N;
      } else {
        result.value += N;
      }
    }

    function Calculate() {
      try {
        result.value = eval(result.value);
      } catch (error) {
        result.value = "Error";
      }
    }
  </script>
</body>
</html>
