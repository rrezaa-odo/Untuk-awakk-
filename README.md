<!DOCTYPE html>
<html lang="ms">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Untuk Awak ❤️</title>

<style>
body {
  margin: 0;
  font-family: Arial, sans-serif;
  background: linear-gradient(135deg, #ffd6e7, #ffe9f3);
  text-align: center;
  color: #444;
}

.container {
  padding: 40px 20px;
}

h1 {
  font-size: 2.2em;
}

.card {
  background: white;
  padding: 25px;
  margin: 20px auto;
  border-radius: 20px;
  max-width: 420px;
  box-shadow: 0 10px 25px rgba(0,0,0,0.1);
}

button {
  padding: 12px 20px;
  border: none;
  border-radius: 10px;
  margin: 8px;
  font-size: 1em;
  cursor: pointer;
  background: #ff7aa8;
  color: white;
}

button:hover {
  transform: scale(1.05);
}

.heart {
  font-size: 30px;
  animation: float 2s infinite ease-in-out;
}

@keyframes float {
  0% {transform: translateY(0);}
  50% {transform: translateY(-10px);}
  100% {transform: translateY(0);}
}
</style>
</head>

<body>

<div class="container">

<div class="heart">❤️</div>
<h1>Untuk Cik Jelitaa</h1>

<div class="card">
<p>
Cik jelitaa, maafkan saya yaa.. jangan lah majuk lama sangatt, saya rindukan awakk....
</p>

<p>
Saya mintaa maaf yaa sebab kena layan tetamu dan tak sempat luangkan masa utk awak,  
tapi awakk tetap cinta dan kesayangan saya sampai bila2 lebihh darii semua orang di dunia ni.
</p>

<p>
Saya sayangkan awakk, senyum lah balekk awakk Heheee ❤️
</p>
</div>

<div class="card">
<h3>Pilih satu 😌</h3>
<button onclick="jawab()">Maafkan saya</button>
<button onclick="jawab()">Peluk dulu</button>
<p id="result"></p>
</div>

</div>

<script>
function jawab() {
  document.getElementById("result").innerHTML =
  "Hehe terima kasih… saya janji akan jaga hati awak lebih baik ❤️";
}
</script>

</body>
</html>
