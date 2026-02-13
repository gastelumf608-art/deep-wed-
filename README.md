# Crear versión optimizada del sistema OCULUS
import zipfile, os

# Código optimizado (más ligero y responsive móvil)
html_content = """
<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>OCULUS - Sistema Global</title>
<link rel="stylesheet" href="https://unpkg.com/leaflet/dist/leaflet.css"/>

<style>
body{
    margin:0;
    background:black;
    color:#00ff00;
    font-family:monospace;
}

header{
    text-align:center;
    padding:8px;
    border-bottom:1px solid #00ff00;
    font-size:14px;
}

#map{
    height:55vh;
}

.panel{
    display:flex;
    flex-direction:column;
    gap:8px;
    padding:8px;
}

canvas{
    background:#001100;
    border:1px solid #00ff00;
    width:100%;
}

.box{
    border:1px solid #00ff00;
    padding:6px;
    height:120px;
    overflow:auto;
    font-size:12px;
}

.alerta{
    position:fixed;
    top:50%;
    left:50%;
    transform:translate(-50%,-50%);
    color:red;
    font-size:22px;
    text-shadow:0 0 15px red;
    animation:blink 1s infinite;
    z-index:9999;
}

@keyframes blink{
    0%{opacity:1;}
    50%{opacity:0.3;}
    100%{opacity:1;}
}
</style>
</head>

<body>

<header>🌐 OCULUS - MONITOREO GLOBAL ACTIVO</header>

<div id="map"></div>

<div class="panel">
    <canvas id="chart" height="120"></canvas>
    <div id="signals" class="box"></div>
    <div id="iaBox" class="box">🧠 IA iniciando...</div>
</div>

<script src="https://unpkg.com/leaflet/dist/leaflet.js"></script>
<script>

var map = L.map('map').setView([20,0],2);
L.tileLayer('https://{s}.basemaps.cartocdn.com/dark_all/{z}/{x}/{y}{r}.png').addTo(map);

var puntos = [
[32.561887,-116.560972],
[32.560304,-116.574931],
[38.072278,-117.237889],
[32.5667,-116.6270]
];

var marcadores=[];
puntos.forEach(p=>{
    var marker=L.circleMarker(p,{radius:5,color:"#00ff00",fillColor:"#00ff00",fillOpacity:0.8}).addTo(map);
    marcadores.push(marker);
});

var lineas=[];
for(let i=0;i<puntos.length;i++){
    for(let j=i+1;j<puntos.length;j++){
        var linea=L.polyline([puntos[i],puntos[j]],{color:"#00ff00",weight:1,opacity:0.3}).addTo(map);
        lineas.push(linea);
    }
}

var canvas=document.getElementById("chart");
var ctx=canvas.getContext("2d");
canvas.width=canvas.offsetWidth;
canvas.height=120;

var data=[];
for(let i=0;i<40;i++){data.push(Math.random()*100);}

function drawChart(){
    ctx.fillStyle="#001100";
    ctx.fillRect(0,0,canvas.width,canvas.height);
    ctx.strokeStyle="#00ff00";
    ctx.beginPath();
    for(let i=0;i<data.length;i++){
        let x=i*(canvas.width/40);
        let y=canvas.height-data[i];
        if(i===0){ctx.moveTo(x,y);} else {ctx.lineTo(x,y);}
    }
    ctx.stroke();
    data.shift();
    data.push(Math.random()*100);
}
setInterval(drawChart,120);

var mensajes=[
"Señal interceptada...",
"Transmisión cifrada...",
"Actividad detectada...",
"Escaneo activo..."
];

function nuevaSeñal(){
    var box=document.getElementById("signals");
    var msg=document.createElement("div");
    msg.innerText="> "+mensajes[Math.floor(Math.random()*mensajes.length)];
    box.prepend(msg);
    if(box.childNodes.length>6){box.removeChild(box.lastChild);}
}
setInterval(nuevaSeñal,3000);

function decisionIA(){
    var nivel=data[data.length-1];
    var ia=document.getElementById("iaBox");

    if(nivel>75){
        ia.innerHTML="🚨 PROTOCOLO ROJO ACTIVADO";
        activarMensaje();
        iluminar();
    } else if(nivel>50){
        ia.innerHTML="⚠ Aumentando vigilancia";
        iluminar();
    } else {
        ia.innerHTML="🟢 Sistema estable";
    }
}
setInterval(decisionIA,2000);

function iluminar(){
    lineas.forEach(l=>{
        l.setStyle({opacity:0.8});
        setTimeout(()=>l.setStyle({opacity:0.3}),400);
    });
}

function activarMensaje(){
    if(!document.getElementById("alerta")){
        var div=document.createElement("div");
        div.id="alerta";
        div.className="alerta";
        div.innerHTML="🕶 ROMINA — ESTO NO ES UN JUEGO";
        document.body.appendChild(div);
        setTimeout(()=>div.remove(),4000);
    }
}

</script>

</body>
</html>
"""

# Guardar archivo
html_path = "/mnt/data/index.html"
with open(html_path, "w", encoding="utf-8") as f:
    f.write(html_content)

# Crear ZIP
zip_path = "/mnt/data/OCULUS_Optimizado.zip"
with zipfile.ZipFile(zip_path, "w", zipfile.ZIP_DEFLATED) as zipf:
    zipf.write(html_path, "index.html") import zipfile, os

html_content = """<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>OCULUS - Sistema Global</title>
<link rel="stylesheet" href="https://unpkg.com/leaflet/dist/leaflet.css"/>
<style>
body{margin:0;background:black;color:#00ff00;font-family:monospace;}
header{text-align:center;padding:8px;border-bottom:1px solid #00ff00;font-size:14px;}
#map{height:55vh;}
.panel{display:flex;flex-direction:column;gap:8px;padding:8px;}
canvas{background:#001100;border:1px solid #00ff00;width:100%;}
.box{border:1px solid #00ff00;padding:6px;height:120px;overflow:auto;font-size:12px;}
.alerta{position:fixed;top:50%;left:50%;transform:translate(-50%,-50%);
color:red;font-size:22px;text-shadow:0 0 15px red;animation:blink 1s infinite;z-index:9999;}
@keyframes blink{0%{opacity:1;}50%{opacity:0.3;}100%{opacity:1;}}
</style>
</head>
<body>

<header>🌐 OCULUS - MONITOREO GLOBAL ACTIVO</header>
<div id="map"></div>
<div class="panel">
<canvas id="chart" height="120"></canvas>
<div id="signals" class="box"></div>
<div id="iaBox" class="box">🧠 IA iniciando...</div>
</div>

<script src="https://unpkg.com/leaflet/dist/leaflet.js"></script>
<script>
var map=L.map('map').setView([20,0],2);
L.tileLayer('https://{s}.basemaps.cartocdn.com/dark_all/{z}/{x}/{y}{r}.png').addTo(map);

var puntos=[[32.561887,-116.560972],[32.560304,-116.574931],[38.072278,-117.237889],[32.5667,-116.6270]];
var marcadores=[];
puntos.forEach(p=>{var m=L.circleMarker(p,{radius:5,color:"#00ff00",fillColor:"#00ff00",fillOpacity:0.8}).addTo(map);marcadores.push(m);});

var lineas=[];
for(let i=0;i<puntos.length;i++){for(let j=i+1;j<puntos.length;j++){
var l=L.polyline([puntos[i],puntos[j]],{color:"#00ff00",weight:1,opacity:0.3}).addTo(map);lineas.push(l);}};

var canvas=document.getElementById("chart");
var ctx=canvas.getContext("2d");
canvas.width=canvas.offsetWidth;canvas.height=120;
var data=[];for(let i=0;i<40;i++){data.push(Math.random()*100);}

function drawChart(){
ctx.fillStyle="#001100";ctx.fillRect(0,0,canvas.width,canvas.height);
ctx.strokeStyle="#00ff00";ctx.beginPath();
for(let i=0;i<data.length;i++){
let x=i*(canvas.width/40);let y=canvas.height-data[i];
if(i===0){ctx.moveTo(x,y);}else{ctx.lineTo(x,y);}}
ctx.stroke();data.shift();data.push(Math.random()*100);}
setInterval(drawChart,120);

var mensajes=["Señal interceptada...","Transmisión cifrada...","Actividad detectada...","Escaneo activo..."];
function nuevaSeñal(){
var box=document.getElementById("signals");
var msg=document.createElement("div");
msg.innerText="> "+mensajes[Math.floor(Math.random()*mensajes.length)];
box.prepend(msg);if(box.childNodes.length>6){box.removeChild(box.lastChild);}}
setInterval(nuevaSeñal,3000);

function decisionIA(){
var nivel=data[data.length-1];var ia=document.getElementById("iaBox");
if(nivel>75){ia.innerHTML="🚨 PROTOCOLO ROJO ACTIVADO";activarMensaje();iluminar();}
else if(nivel>50){ia.innerHTML="⚠ Aumentando vigilancia";iluminar();}
else{ia.innerHTML="🟢 Sistema estable";}}
setInterval(decisionIA,2000);

function iluminar(){lineas.forEach(l=>{l.setStyle({opacity:0.8});
setTimeout(()=>l.setStyle({opacity:0.3}),400);});}

function activarMensaje(){
if(!document.getElementById("alerta")){
var div=document.createElement("div");div.id="alerta";div.className="alerta";
div.innerHTML="🕶 ROMINA — ESTO NO ES UN JUEGO";
document.body.appendChild(div);
setTimeout(()=>div.remove(),4000);}}
</script>
</body>
</html>"""

html_path="/mnt/data/index.html"
with open(html_path,"w",encoding="utf-8") as f:
    f.write(html_content)

zip_path="/mnt/data/OCULUS_Optimizado.zip"
with zipfile.ZipFile(zip_path,"w",zipfile.ZIP_DEFLATED) as zipf:
    zipf.write(html_path,"index.html")

zip_path


zip_path
