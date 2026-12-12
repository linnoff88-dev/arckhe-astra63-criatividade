# Construir desde cero · ¿Dónde se atasca la cola?

Cada esfera representa una solicitud. Intenta predecir cuántas seguirán esperando después de diez minutos.

```text
Haz una predicción → kit/index.html → Mira el resultado en el kit → Comprueba el límite
```

## Construcción

Crea una carpeta vacía. Guarda en ella el bloque completo de abajo como index.html. Abre el archivo en el navegador. Si prefieres reconstruir la página en lugar de copiarla, dale a tu agente la solicitud de abajo y el bloque de código como referencia. Los datos de la página ya están incluidos en el código. Para que funcionen los enlaces a las hojas de cálculo, guarda los archivos de la lista de descargas en la misma carpeta.

1. Crea kit/index.html con dos campos numéricos de cero a doce, un botón y un área de dibujo. Empieza con cero pedidos en cola y cero atendidos. En cada ronda, añade a la cola los pedidos que llegan. Atiende tantos pedidos como permita la capacidad, hasta agotar la cola.
2. Resta de la cola los pedidos atendidos, actualiza el acumulado y dibuja una esfera por cada pedido en espera. Repite diez veces. Después de cada ronda, comprueba que la suma de los pedidos en cola y los atendidos sea igual al total recibido. Al reiniciar, cancela el temporizador anterior.

## 1 · 🧠 Abre el ejemplo en el navegador

Copia el ejemplo de abajo para crear la página. Para obtener la versión lista para usar, ve al repositorio. Ejecuta el comando localmente desde la raíz del proyecto. Abre la dirección que aparece abajo.

```sh
git clone https://github.com/linnoff88-dev/arckhe-astra63-criatividade.git
cd astra63-criatividade
python3 -m http.server 8091 --bind 127.0.0.1
```

[http://127.0.0.1:8091/kit/](http://127.0.0.1:8091/kit/)

## 2 · ⚙️ Construcción

- [kit/index.html](kit/index.html) · HTML + CSS + JavaScript. Con seis entradas y cuatro salidas por minuto, quedan dos pendientes por ronda. En diez rondas, la cola llega a veinte. Mantén las seis entradas. Aumenta la capacidad a ocho. Los dos cupos libres no se convierten en solicitudes atendidas.
- [guia/es/index.html](guia/es/index.html) · Paso a paso
- [guia/assets/](guia/assets/) · JPG

## 3 · 🤖 Solicitud para el agente

> Simula diez minutos. Llegan seis pedidos por minuto y la capacidad es de cuatro. Repite la simulación con ocho plazas. Muestra los pedidos recibidos, los atendidos y los pendientes en cada minuto, y comprueba que todos queden contabilizados.

## 4 · ⚙️ Prueba de aceptación

Prueba con 6 y 4. Luego prueba con 0 y 12. Ninguna cola puede tener un tamaño negativo.

| Escenario | Resultado | Interpretación |
|---|---|---|
| 6 llegan · 4 cupos|40 atendidas|20 en cola |
| 6 llegan · 8 cupos|60 atendidas|0 en cola |

## 5 · 🧠 Límites

La cámara gira alrededor de una fila de esferas en tres dimensiones. Usa el control para cambiar el ángulo. La simulación representa la conservación del total de solicitudes procesadas por lotes, sin gravedad, colisiones ni tiempos de atención aleatorios. En clase, pide una predicción antes de mostrar el resultado. Para comprobar lo aprendido, cambia los números y pide que hagan el cálculo sin la animación.
<!-- local-kit -->
## Código completo

> Crea una página HTML independiente con los datos y las interacciones de la referencia. Usa únicamente HTML, CSS y JavaScript locales. Antes de terminar, ejecuta la prueba de aceptación de abajo en pantallas pequeñas y grandes.

Archivos para descargar · [index.html](kit/index.html)

```html
<!doctype html><html lang="pt-BR"><meta charset="utf-8"><meta name="viewport" content="width=device-width,initial-scale=1"><title>Onde a fila trava?</title><style>
*{box-sizing:border-box}body{background:#0c0c10;color:#f7f6f1;font:18px/1.5 system-ui;margin:0}main{max-width:1020px;margin:auto;padding:4vw 5vw}header{display:flex;justify-content:space-between;border-bottom:1px solid #3a3a40;padding-bottom:14px;font:700 14px monospace;letter-spacing:1px}a,strong,output,b{color:#facc15}h1{font:800 clamp(36px,6vw,70px)/1.05 Sora,system-ui;letter-spacing:-.045em;margin:48px 0 15px}p{max-width:720px;color:#c6c8cf}section{margin:24px 0;background:#18191f;border-radius:18px;padding:clamp(14px,3vw,32px)}label{display:inline-grid;grid-template-columns:minmax(0,1fr);gap:6px;margin:5px 12px 10px 0;max-width:calc(100% - 12px)}button,select,input{font:inherit;min-width:0;max-width:100%;border:1px solid #696970;background:#272932;color:white;padding:10px;border-radius:8px}input{width:110px}button{cursor:pointer;background:#facc15;color:#111;font-weight:700}article{border-bottom:1px solid #424249;padding:16px 0}i{display:block;border-radius:6px;height:9px;margin-top:10px;background:linear-gradient(90deg,#51c9c2,#facc15)}output{display:block;font-size:clamp(21px,3vw,30px);font-weight:bold;margin:18px 0}small,footer{color:#acb0b9;font-size:15px}canvas{display:block;width:100%}summary{cursor:pointer}footer{padding:14px 0}a{overflow-wrap:anywhere}button:focus-visible{outline:3px solid white}
</style><main><header><span>ARCKHÉ AI / ASTRA</span><span>02 — 04</span></header><h1>Onde a fila trava?</h1><p>Uma esfera representa um pedido. Tente prever quantos ainda estarão esperando depois de dez minutos.</p><section><label>Chegam por minuto<input type="number" min="0" max="12" value="6" id="chega"></label><label>Capacidade por minuto<input type="number" min="0" max="12" value="4" id="sai"></label><button id="go">Simular 10 min</button><label>Ângulo da câmera 3D<input type="range" id="angle" min="-90" max="90" value="23"></label><canvas id="scene" width="880" height="340" aria-label="Fila de pedidos em perspectiva"></canvas><output id="out" aria-live="polite"></output></section><p>Chegadas em lote no início de cada minuto. O atendimento usa a capacidade disponível e nunca retira mais pedidos do que existem. Cada nova simulação começa vazia.</p>
<script>
const ctx=scene.getContext('2d');let timer;
let current=[10,20,40]
function frame(t,n,done){
 current=[t,n,done];ctx.clearRect(0,0,880,340)
 const a=Number(angle.value)*Math.PI/180,c=Math.cos(a),s=Math.sin(a),points=[]
 for(let k=0;k<120;k++){
  let x=(k%12-5.5)*40,z=(Math.floor(k/12)-4.5)*40
  let depth=z*c+x*s,side=x*c-z*s
  for(let y of k<n?[0,18]:[0]){
   const d=950+depth*.866-y*.5,scale=826/d
   points.push({x:440+side*scale,y:162-(depth*.5+y*.866)*scale,r:17*scale,d,ball:y>0})
  }
 }
 points.sort((p,q)=>q.d-p.d).forEach(({x,y,r,ball})=>{
  let g=ctx.createRadialGradient(x-r*.35,y-r*.4,1,x,y,r)
  g.addColorStop(0,'#fff9ce');g.addColorStop(.45,'#facc15');g.addColorStop(1,'#ab5903')
  ctx.fillStyle=ball?g:'#404656';ctx.beginPath();ctx.ellipse(x,y,r,ball?r:r*.45,0,0,2*Math.PI);ctx.fill()
 })
 out.textContent=t+' min · '+n+' na fila · '+done+' atendidos'
}
angle.oninput=()=>frame(...current)
go.onclick=()=>{clearInterval(timer);let a=chega.valueAsNumber,b=sai.valueAsNumber,t=0,n=0;if(![a,b].every(x=>Number.isInteger(x)&&x>=0&&x<=12)){out.textContent='Escolha inteiros de 0 a 12.';return}frame(0,0,0);timer=setInterval(()=>{t++;n=Math.max(0,n+a-b);frame(t,n,a*t-n);if(t===10)clearInterval(timer)},250)};frame(10,20,40)</script><footer>ARCKHÉ AI · Estudo de 12/12/2026 · <a href="https://openai.com/index/introducing-gpt-6-3-astra/">Dados e anúncio da OpenAI</a></footer></main></html>
```
