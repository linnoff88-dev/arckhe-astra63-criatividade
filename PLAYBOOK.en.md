# Build from scratch · Where does the queue back up?

Each sphere represents a request. Try to predict how many will still be waiting after ten minutes.

```text
Make a prediction → kit/index.html → See the result in the kit → Check the limit
```

## Build

Create an empty folder. Save the entire block below as index.html in that folder. Open the file in your browser. If you want to rebuild the page instead of copying it, give your agent the prompt below and the code block as a reference. The page data is already embedded in the code.

1. Create kit/index.html with two numeric inputs ranging from zero to twelve, a button, and a drawing area. Start with an empty queue and zero orders processed. At each step, add the arrivals to the queue. Process whichever is smaller, the number of orders in the queue or the available capacity.
2. Remove the processed orders from the queue, update the running total, and draw a sphere for each waiting order. Repeat ten times. After each step, check that the queue length plus the number of orders processed equals the total number received. Cancel the previous timer when restarting.

## 1 · 🧠 Open the example in your browser

Copy the example below to build the page. For the ready-to-use version, go to the repository. Run it locally from the project root. Open the address below.

```sh
git clone https://github.com/linnoff88-dev/arckhe-astra63-criatividade.git
cd astra63-criatividade
python3 -m http.server 8091 --bind 127.0.0.1
```

[http://127.0.0.1:8091/kit/](http://127.0.0.1:8091/kit/)

## 2 · ⚙️ Build

- [kit/index.html](kit/index.html) · HTML + CSS + JavaScript. With six arrivals and four completions per minute, two requests are left over each round. After ten rounds, the queue reaches twenty. Keep six arrivals. Raise capacity to eight. The two unused slots don't count as completed requests.
- [guia/en/index.html](guia/en/index.html) · Step by step
- [guia/assets/](guia/assets/) · JPG

## 3 · 🤖 Prompt for the agent

> Simulate ten minutes. Six orders arrive per minute, and the capacity is four. Run it again with capacity for eight. Show arrivals, orders processed, and the queue length each minute, and check that every order has been accounted for.

## 4 · ⚙️ Acceptance test

Test 6 and 4. Then try 0 and 12. The queue length must never go below zero.

| Scenario | Result | Interpretation |
|---|---|---|
| 6 arrivals · 4 slots|40 completed|20 in the queue |
| 6 arrivals · 8 slots|60 completed|0 in the queue |

## 5 · 🧠 Limits

The camera rotates around a row of spheres in three dimensions. Use the control to change the angle. The simulation tracks requests in batches, with no gravity, collisions, or random service times. In class, ask for a prediction before showing the result. To check understanding, change the numbers and ask students to do the math without the animation.
<!-- local-kit -->
## Full code

> Build a standalone HTML page with the data and interactions shown in the reference. Use only local HTML, CSS, and JavaScript. Before you finish, run the acceptance test below on both small and large screens.

Files to download · [index.html](kit/index.html)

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
