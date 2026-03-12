<template>
  <!-- Barra lateral izquierda -->
  <div class="sidebar">
    <h3>Menú</h3>
    <a href="#intro">Introducción</a>
    <a href="#tipos">Tipos de Datos</a>
    <a href="#estructuras">Estructuras</a>
    <a href="#funciones">Funciones</a>
    <a href="#modulos">Módulos</a>
    <a href="#oop">OOP</a>
    <a href="#fechas">Fechas</a>
    <a href="#regex">Regex</a>
    <a href="#multimedia">Multimedia</a>
    <a href="#peticiones">Peticiones</a>
    <a href="#webapi">Web API</a>
    <a href="#avanzado">Temas Avanzados</a>
    <a href="#">Avisos</a>
    <a href="#">Privacidad</a>
    <a href="#">Referencias</a>
  </div>

  <div class="main-content">
    <div class="header" @click="scrollTop">
      <h1>JAVASCRIPT</h1>
      <input type="text" class="search-bar" placeholder="Buscar " />
    </div>

    <div class="section" id="intro">
      <h2>1. Introducción a JavaScript</h2>
      <p>JavaScript es un lenguaje de programación versátil, interpretado y de alto nivel. Originalmente diseñado para hacer páginas web interactivas, hoy impulsa aplicaciones del lado del cliente y del servidor (Node.js), móviles, escritorio e incluso IoT.</p>
      <p>Características clave: dinámico, débilmente tipado, orientado a objetos basado en prototipos, y compatible con estándares modernos (ES6+).</p>
      <div class="code-box">console.log("¡Bienvenido al Reino de JavaScript!");</div>
      <button class="execute-btn" @click="ejecutarEjemplo(`console.log('¡Bienvenido al Reino de JavaScript!');`)">Ejecutar</button>
    </div>

    <div class="section" id="tipos">
      <h2>2. Tipos de Datos Primitivos y Objetos</h2>
      <p>JavaScript tiene 7 tipos primitivos: <code>string</code>, <code>number</code>, <code>bigint</code>, <code>boolean</code>, <code>null</code>, <code>undefined</code>, y <code>symbol</code>. Todo lo demás es un objeto.</p>
      <div class="code-box" v-html="tiposCode"></div>
      <button class="execute-btn" @click="mostrarTipos">Mostrar tipos</button>
    </div>

    <div class="section" id="estructuras">
      <h2>3. Estructuras de Datos</h2>
      <h3>Arrays</h3>
      <p>Lista ordenada de elementos, accesibles por índice.</p>
      <div class="code-box" v-html="arraysCode"></div>
      <button class="execute-btn" @click="ejecutarEjemplo(`let hechizos = ['Fuego','Hielo','Curación']; hechizos.push('Teletransporte'); alert(JSON.stringify(hechizos));`)">Ejecutar</button>

      <h3>Objetos</h3>
      <p>Colecciones de pares clave-valor.</p>
      <div class="code-box" v-html="objetosCode"></div>
      <button class="execute-btn" @click="ejecutarEjemplo(`let dragon = {nombre:'Smaug',tesoro:10000,volar:()=>'¡Soy un dragón!'}; alert(dragon.volar());`)">Ejecutar</button>
    </div>

    <div class="section" id="funciones">
      <h2>4. Funciones: Flecha, Declaración y Expresión</h2>
      <p>JavaScript admite múltiples formas de definir funciones.</p>
      <div class="code-box" v-html="funcionesCode"></div>
      <button class="execute-btn" @click="ejecutarFunciones">Ejecutar</button>
    </div>

    <div class="section" id="modulos">
      <h2>5. Módulos (ESM)</h2>
      <p>Permiten dividir el código en archivos reutilizables.</p>
      <div class="code-box" v-html="modulosCode"></div>
      <p>⚠️ Los módulos requieren un servidor HTTP para ejecutarse en el navegador.</p>
    </div>

    <div class="section" id="oop">
      <h2>6. Programación Orientada a Objetos</h2>
      <p>Con clases, herencia y encapsulamiento.</p>
      <div class="code-box" v-html="oopCode"></div>
      <button class="execute-btn" @click="ejecutarOOP">Ejecutar</button>
    </div>

    <div class="section" id="fechas">
      <h2>7. Fechas y Tiempo</h2>
      <div class="code-box" v-html="fechasCode"></div>
      <button class="execute-btn" @click="ejecutarFechas">Ejecutar</button>
    </div>

    <div class="section" id="regex">
      <h2>8. Expresiones Regulares</h2>
      <p>Patrones para validar o extraer texto.</p>
      <div class="code-box" v-html="regexCode"></div>
      <button class="execute-btn" @click="ejecutarRegex">Ejecutar</button>
    </div>

    <div class="section" id="multimedia">
      <h2>9. Multimedia y Canvas</h2>
      <p>Aunque no se puede dibujar aquí sin un canvas real, puedes interactuar con él vía JS.</p>
      <canvas ref="miCanvas" width="200" height="100" style="border:1px solid #000; display:block; margin:10px 0;"></canvas>
      <button class="execute-btn" @click="dibujarCanvas">Dibujar Rectángulo</button>
    </div>

    <div class="section" id="peticiones">
      <h2>10. Peticiones HTTP (Fetch API)</h2>
      <p>Ejemplo simulado (Fetch real requiere servidor):</p>
      <div class="code-box" v-html="fetchCode"></div>
      <button class="execute-btn" @click="simularFetch">Simular Fetch</button>
    </div>

    <div class="section" id="webapi">
      <h2>11. Web APIs del Navegador</h2>
      <p>Ejemplos con <code>localStorage</code> y DOM.</p>
      <button class="execute-btn" @click="guardarEnStorage">Guardar en LocalStorage</button>
      <button class="execute-btn" @click="leerDeStorage">Leer de LocalStorage</button>
      <div style="margin-top:10px; padding:8px; background:#e0f7fa;">{{ storageOutput }}</div>
    </div>

    <div class="section" id="avanzado">
      <h2>12. Temas Avanzados</h2>
      <h3>Promesas y Async/Await</h3>
      <div class="code-box" v-html="asyncCode"></div>
      <button class="execute-btn" @click="ejecutarAsync">Ejecutar Async</button>
    </div>

    <div class="section">
      <h2>🧪 Prueba tu Código</h2>
      <textarea id="codigo" class="code-box" rows="6" placeholder="Escribe tu código JavaScript aquí..."></textarea><br>
      <button class="execute-btn" @click="ejecutarCodigo">Ejecutar</button>
      <div id="resultado"></div>
    </div>
  </div>

  <!-- Barra lateral derecha -->
  <div class="sidebar" style="right:0; left:auto; border-left:2px solid #8d6e63; border-right:none;">
    <h3>Enlaces Útiles</h3>
    <a href="https://developer.mozilla.org/es/docs/Web/JavaScript" target="_blank">MDN Web Docs</a>
    <a href="https://javascript.info" target="_blank">JavaScript.info</a>
    <a href="https://es6.io" target="_blank">ES6+ Guía</a>
    <a href="#">API Medieval</a>
    <a href="#">Biblioteca Real</a>
  </div>

  <!-- Footer -->
  <div class="footer">
    <div>&copy; 2025 Scriptum Medieval. Todos los derechos reservados.</div>
    <div>
      <a href="#">Política de Privacidad</a>
      <a href="#">Términos de Uso</a>
      <a href="#">Referencias</a>
    </div>
    <div>
      <a href="https://wa.me/5544955868" target="_blank">WhatsApp: 5544955868</a>
    </div>
    <div>
      <a href="#">Facebook</a>
      <a href="#">Twitter</a>
      <a href="#">YouTube</a>
    </div>
  </div>
</template>

<script setup>
import { ref } from 'vue'

const storageOutput = ref('')
const miCanvas = ref(null)

const tiposCode = `let nombre = "Merlín";        // string<br>
let edad = 300;               // number<br>
let esMago = true;            // boolean<br>
let poder = 123456789012345n; // bigint<br>
let simbolo = Symbol("magia"); // symbol<br>
let nada = null;              // null<br>
let indefinido;               // undefined`

const arraysCode = `let hechizos = ["Fuego", "Hielo", "Curación"];<br>
hechizos.push("Teletransporte");<br>
console.log(hechizos);`

const objetosCode = `let dragon = {<br>
&nbsp;&nbsp;nombre: "Smaug",<br>
&nbsp;&nbsp;tesoro: 10000,<br>
&nbsp;&nbsp;volar: () => "¡Soy un dragón!"<br>
};<br>
console.log(dragon.volar());`

const funcionesCode = `// Declaración<br>
function saludar(nombre) { return \`Hola, \${nombre}\`; }<br><br>
// Expresión<br>
const despedir = function(nombre) { return \`Adiós, \${nombre}\`; };<br><br>
// Flecha<br>
const gritar = (mensaje) => \`¡\${mensaje.toUpperCase()}!\`;`

const modulosCode = `// math.mjs<br>
export const sumar = (a, b) => a + b;<br><br>
// main.mjs<br>
import { sumar } from './math.mjs';<br>
console.log(sumar(5, 3)); // 8`

const oopCode = `class Guerrero {<br>
&nbsp;&nbsp;constructor(nombre) { this.nombre = nombre; }<br>
&nbsp;&nbsp;atacar() { return \`\${this.nombre} ataca con espada!\`; }<br>
}<br>
class Mago extends Guerrero {<br>
&nbsp;&nbsp;lanzarHechizo() { return \`\${this.nombre} lanza un hechizo!\`; }<br>
}<br>
let gandalf = new Mago("Gandalf");<br>
console.log(gandalf.atacar(), gandalf.lanzarHechizo());`

const fechasCode = `let hoy = new Date();<br>
let navidad = new Date('2025-12-25');<br>
console.log(\`Hoy: \${hoy.toDateString()}\`);<br>
console.log(\`Días hasta Navidad: \${Math.ceil((navidad - hoy) / (1000*60*60*24))}\`);`

const regexCode = `let email = "caballero@reino.com";<br>
let patron = /^[\\w.-]+@[\\w.-]+\\.[a-zA-Z]{2,}$/;<br>
console.log("¿Email válido?", patron.test(email));`

const fetchCode = `// fetch('https://jsonplaceholder.typicode.com/posts/1')<br>
//   .then(res => res.json())<br>
//   .then(data => console.log(data.title));`

const asyncCode = `async function obtenerTesoro() {<br>
&nbsp;&nbsp;return new Promise(res => setTimeout(() => res("¡Oro encontrado!"), 1000));<br>
}<br>
(async () => {<br>
&nbsp;&nbsp;console.log("Buscando...");<br>
&nbsp;&nbsp;let tesoro = await obtenerTesoro();<br>
&nbsp;&nbsp;console.log(tesoro);<br>
})();`

function scrollTop() {
  window.scrollTo({ top: 0, behavior: 'smooth' })
}

function ejecutarEjemplo(codigo) {
  try {
    eval(codigo)
  } catch (e) {
    console.error('Error:', e)
    document.getElementById('resultado').innerText = 'Error: ' + e.message
  }
}

function ejecutarCodigo() {
  const codigo = document.getElementById('codigo').value
  const resultadoDiv = document.getElementById('resultado')
  try {
    let resultado = eval(codigo)
    resultadoDiv.innerText = resultado !== undefined ? String(resultado) : '(sin resultado)'
  } catch (e) {
    resultadoDiv.innerText = 'Error: ' + e.message
  }
}

function mostrarTipos() {
  let tipos = {
    nombre: typeof 'Merlín',
    edad: typeof 300,
    esMago: typeof true,
    poder: typeof 123n,
    simbolo: typeof Symbol('magia'),
    nada: typeof null,
    indefinido: typeof undefined
  }
  console.log(tipos)
  alert(JSON.stringify(tipos, null, 2))
}

function ejecutarFunciones() {
  function saludar(n) { return `Hola, ${n}` }
  const despedir = function(n) { return `Adiós, ${n}` }
  const gritar = m => `¡${m.toUpperCase()}!`
  alert(`${saludar('Arturo')} | ${despedir('Arturo')} | ${gritar('dragón')}`)
}

function ejecutarOOP() {
  class Guerrero {
    constructor(n) { this.nombre = n }
    atacar() { return `${this.nombre} ataca con espada!` }
  }
  class Mago extends Guerrero {
    lanzarHechizo() { return `${this.nombre} lanza un hechizo!` }
  }
  let g = new Mago('Gandalf')
  alert(`${g.atacar()} | ${g.lanzarHechizo()}`)
}

function ejecutarFechas() {
  let hoy = new Date()
  let navidad = new Date('2025-12-25')
  alert(`Hoy: ${hoy.toDateString()}\nDías hasta Navidad: ${Math.ceil((navidad - hoy) / (1000 * 60 * 60 * 24))}`)
}

function ejecutarRegex() {
  let email = 'caballero@reino.com'
  let patron = /^[\w.-]+@[\w.-]+\.[a-zA-Z]{2,}$/
  alert('¿Email válido? ' + patron.test(email))
}

function dibujarCanvas() {
  const canvas = miCanvas.value
  const ctx = canvas.getContext('2d')
  ctx.fillStyle = 'goldenrod'
  ctx.fillRect(20, 20, 100, 50)
}

function simularFetch() {
  setTimeout(() => {
    alert("Simulación: ¡Publicación obtenida!\nTítulo: 'El Códice Perdido'")
  }, 500)
}

function guardarEnStorage() {
  localStorage.setItem('reino', 'Avalon')
  storageOutput.value = 'Guardado: reino = Avalon'
}

function leerDeStorage() {
  const val = localStorage.getItem('reino') || 'No encontrado'
  storageOutput.value = 'Leído: ' + val
}

async function ejecutarAsync() {
  async function obtenerTesoro() {
    return new Promise(res => setTimeout(() => res('¡Oro encontrado!'), 1000))
  }
  console.log('Buscando...')
  let tesoro = await obtenerTesoro()
  alert(tesoro)
}
</script>

<style>
* {
  box-sizing: border-box;
  margin: 0;
  padding: 0;
}
body {
  font-family: 'Georgia', serif;
  background-color: #f9f4e8;
  color: #3e2723;
  line-height: 1.6;
}
#app {
  display: grid;
  grid-template-columns: 200px 1fr 200px;
  grid-template-rows: auto;
  min-height: 100vh;
  align-items: start;
}
.sidebar {
  position: sticky;
  top: 0;
  width: 200px;
  height: 100vh;
  background-color: #d7ccc8;
  padding: 20px 10px;
  overflow-y: auto;
  border-right: 2px solid #8d6e63;
  align-self: start;
}
.sidebar h3 {
  margin-bottom: 15px;
  color: #5d4037;
}
.sidebar a {
  display: block;
  color: #4e342e;
  text-decoration: none;
  padding: 8px 0;
  border-bottom: 1px dashed #bcaaa4;
}
.sidebar a:hover {
  color: #8d6e63;
  font-weight: bold;
}
.main-content {
  padding: 20px;
  min-width: 0;
}
.header {
  text-align: center;
  margin-bottom: 30px;
  padding: 15px;
  background-color: #efebe9;
  border: 2px solid #bcaaa4;
  border-radius: 8px;
  cursor: pointer;
}
.header h1 {
  font-size: 2.5em;
  color: #5d4037;
}
.search-bar {
  width: 80%;
  padding: 8px;
  margin-top: 10px;
  border: 1px solid #bcaaa4;
  border-radius: 4px;
}
.section {
  margin-bottom: 40px;
  padding: 20px;
  background-color: #fff;
  border-radius: 8px;
  box-shadow: 0 2px 6px rgba(0,0,0,0.1);
}
.section h2 {
  color: #5d4037;
  margin-bottom: 15px;
}
.section h3 {
  margin: 15px 0 10px;
  color: #6d4c41;
}
.code-box {
  background-color: #263238;
  color: #eeff41;
  padding: 15px;
  border-radius: 6px;
  font-family: 'Courier New', monospace;
  white-space: pre-wrap;
  margin: 10px 0;
  overflow-x: auto;
  width: 100%;
  display: block;
}
textarea.code-box {
  resize: vertical;
}
.execute-btn {
  background-color: #8d6e63;
  color: white;
  border: none;
  padding: 8px 16px;
  margin-top: 10px;
  border-radius: 4px;
  cursor: pointer;
}
.execute-btn:hover {
  background-color: #6d4c41;
}
#resultado {
  margin-top: 10px;
  padding: 10px;
  background-color: #e8f5e9;
  border-left: 4px solid #4caf50;
  font-family: monospace;
}
.footer {
  text-align: center;
  padding: 20px;
  background-color: #d7ccc8;
  margin-top: 40px;
  border-top: 2px solid #8d6e63;
  grid-column: 1 / -1;
}
.footer a {
  color: #5d4037;
  margin: 0 10px;
  text-decoration: none;
}
.footer a:hover {
  text-decoration: underline;
}
</style>