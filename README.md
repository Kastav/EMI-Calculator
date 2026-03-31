<!DOCTYPE html>
<html>
<head>
  <title>EMI Calculator</title>
</head>
<body>

<h2>EMI Calculator</h2>

<input type="number" id="loan" placeholder="Loan Amount"><br><br>
<input type="number" id="rate" placeholder="Interest Rate (%)"><br><br>
<input type="number" id="time" placeholder="Time (years)"><br><br>

<button onclick="calcEMI()">Calculate EMI</button>

<p id="result"></p>

<script>
function calcEMI(){
  let P = document.getElementById("loan").value;
  let r = document.getElementById("rate").value / 100 / 12;
  let n = document.getElementById("time").value * 12;

  let EMI = (P*r*Math.pow(1+r,n))/(Math.pow(1+r,n)-1);

  document.getElementById("result").innerText = "EMI: " + EMI.toFixed(2);
}
</script>

</body>
</html># EMI-Calculator
