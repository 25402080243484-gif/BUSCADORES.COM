# BUSCADORES.COM
sirve para entrar a las paginas 


<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Buscadores - Motor de Búsqueda</title>
<style>
* {
margin: 0;
padding: 0;
box-sizing: border-box;
}

body {
font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
min-height: 100vh;
display: flex;
justify-content: center;
align-items: center;
padding: 20px;
}

.container {
background: white;
border-radius: 20px;
box-shadow: 0 20px 60px rgba(0, 0, 0, 0.3);
padding: 50px;
max-width: 600px;
width: 100%;
}

h1 {
text-align: center;
color: #333;
margin-bottom: 10px;
font-size: 2.5em;
}

.subtitle {
text-align: center;
color: #666;
margin-bottom: 30px;
font-size: 1.1em;
}

.search-box {
display: flex;
gap: 10px;
margin-bottom: 40px;
}

input[type="text"] {
flex: 1;
padding: 15px 20px;
border: 2px solid #667eea;
border-radius: 50px;
font-size: 1em;
transition: border-color 0.3s;
}

input[type="text"]:focus {
outline: none;
border-color: #764ba2;
}

.search-buttons {
display: flex;
gap: 10px;
flex-wrap: wrap;
}

button {
padding: 12px 20px;
border: none;
border-radius: 25px;
font-size: 0.95em;
font-weight: 600;
cursor: pointer;
transition: all 0.3s;
white-space: nowrap;
}

.btn-google {
background: #4285F4;
color: white;
}

.btn-google:hover {
background: #357ae8;
transform: translateY(-2px);
box-shadow: 0 5px 15px rgba(66, 133, 244, 0.4);
}

.btn-bing {
background: #00A4EF;
color: white;
}

.btn-bing:hover {
background: #0090d9;
transform: translateY(-2px);
box-shadow: 0 5px 15px rgba(0, 164, 239, 0.4);
}

.btn-duckduckgo {
background: #DE5833;
color: white;
}

.btn-duckduckgo:hover {
background: #c54625;
transform: translateY(-2px);
box-shadow: 0 5px 15px rgba(222, 88, 51, 0.4);
}

.btn-yahoo {
background: #7B0099;
color: white;
}

.btn-yahoo:hover {
background: #610078;
transform: translateY(-2px);
box-shadow: 0 5px 15px rgba(123, 0, 153, 0.4);
}

.links-section {
margin-top: 40px;
padding-top: 30px;
border-top: 2px solid #f0f0f0;
}

.links-title {
color: #333;
font-size: 1.1em;
margin-bottom: 15px;
font-weight: 600;
}

.links-grid {
display: grid;
grid-template-columns: repeat(2, 1fr);
gap: 10px;
}

.link-btn {
padding: 12px 15px;
text-align: center;
border-radius: 10px;
text-decoration: none;
font-size: 0.95em;
transition: all 0.3s;
font-weight: 500;
}

.link-google {
background: #f0f0f0;
color: #4285F4;
border: 2px solid #4285F4;
}

.link-google:hover {
background: #4285F4;
color: white;
}

.link-bing {
background: #f0f0f0;
color: #00A4EF;
border: 2px solid #00A4EF;
}

.link-bing:hover {
background: #00A4EF;
color: white;
}

.link-duckduckgo {
background: #f0f0f0;
color: #DE5833;
border: 2px solid #DE5833;
}

.link-duckduckgo:hover {
background: #DE5833;
color: white;
}

.link-yahoo {
background: #f0f0f0;
color: #7B0099;
border: 2px solid #7B0099;
}

.link-yahoo:hover {
background: #7B0099;
color: white;
}

@media (max-width: 500px) {
.container {
padding: 30px 20px;
}

h1 {
font-size: 1.8em;
}

.search-box {
flex-direction: column;
}

.search-buttons {
justify-content: center;
}

button {
flex: 1;
min-width: 100px;
}

.links-grid {
grid-template-columns: 1fr;
}
}
</style>
</head>
<body>
<div class="container">
<h1>🔍 Buscadores</h1>
<p class="subtitle">Busca en múltiples motores de búsqueda</p>

<div class="search-box">
<input type="text" id="searchInput" placeholder="Escribe tu búsqueda aquí..." onkeypress="handleKeyPress(event)">
</div>

<div class="search-buttons">
<button class="btn-google" onclick="searchGoogle()">Google</button>
<button class="btn-bing" onclick="searchBing()">Bing</button>
<button class="btn-duckduckgo" onclick="searchDuckDuckGo()">DuckDuckGo</button>
<button class="btn-yahoo" onclick="searchYahoo()">Yahoo</button>
</div>

<div class="links-section">
<p class="links-title">O ve directamente a:</p>
<div class="links-grid">
<a href="https://www.google.com" target="_blank" class="link-btn link-google">Google</a>
<a href="https://www.bing.com" target="_blank" class="link-btn link-bing">Bing</a>
<a href="https://www.duckduckgo.com" target="_blank" class="link-btn link-duckduckgo">DuckDuckGo</a>
<a href="https://www.yahoo.com" target="_blank" class="link-btn link-yahoo">Yahoo</a>
</div>
</div>
</div>

<script>
const searchInput = document.getElementById('searchInput');

function handleKeyPress(event) {
if (event.key === 'Enter') {
searchGoogle();
}
}

function searchGoogle() {
const query = searchInput.value.trim();
if (query) {
window.open(https://www.google.com/search?q=${encodeURIComponent(query)}`, '_blank');
} else {
alert('Por favor, ingresa un término de búsqueda');
}
}

function searchBing() {
const query = searchInput.value.trim();
if (query) {
window.open(https://www.bing.com/search?q=${encodeURIComponent(query)}`, '_blank');
} else {
alert('Por favor, ingresa un término de búsqueda');
}
}

function searchDuckDuckGo() {
const query = searchInput.value.trim();
if (query) {
window.open(https://duckduckgo.com/?q=${encodeURIComponent(query)}`, '_blank');
} else {
alert('Por favor, ingresa un término de búsqueda');
}
}

function searchYahoo() {
const query = searchInput.value.trim();
if (query) {
window.open(https://search.yahoo.com/search?p=${encodeURIComponent(query)}`, '_blank');
} else {
alert('Por favor, ingresa un término de búsqueda');
}
}

// Enfocar el input al cargar la página
searchInput.focus();
</script>
</body>
</html>

