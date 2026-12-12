# Construir do zero · Onde a fila trava?

Uma esfera representa um pedido. Tente prever quantos ainda estarão esperando depois de dez minutos.

```text
Faça uma previsão → kit/index.html → Veja o resultado no kit → Confira o limite
```

## Construção

Crie uma pasta vazia. Dentro dela, salve o bloco completo abaixo como index.html. Abra esse arquivo no navegador. Se quiser reconstruir em vez de copiar, entregue o pedido abaixo e o bloco como referência ao seu agente. Os dados usados pela página já estão dentro do código.

1. Crie kit/index.html com duas entradas numéricas de zero a doze, um botão e uma área de desenho. Comece com fila e atendidos iguais a zero. A cada rodada some as chegadas à fila. Atenda o menor valor entre a fila disponível e a capacidade.
2. Subtraia os atendidos da fila, atualize o acumulado e desenhe uma esfera para cada pedido em espera. Repita dez vezes. Confira após cada rodada se a soma de fila e atendidos é igual ao total recebido. Ao reiniciar, cancele o temporizador anterior.

## 1 · 🧠 Abra o exemplo no navegador

Copie o exemplo abaixo para construir a página. Para obter a versão pronta, use o repositório. Execute localmente a partir da raiz do projeto. Abra o endereço abaixo.

```sh
git clone https://github.com/linnoff88-dev/arckhe-astra63-criatividade.git
cd astra63-criatividade
python3 -m http.server 8091 --bind 127.0.0.1
```

[http://127.0.0.1:8091/kit/](http://127.0.0.1:8091/kit/)

## 2 · ⚙️ Construção

- [kit/index.html](kit/index.html) · HTML + CSS + JavaScript. Com seis entradas e quatro saídas por minuto, sobram duas por rodada. Em dez rodadas, a fila chega a vinte. Mantenha as seis entradas. Aumente a capacidade para oito. As duas vagas ociosas não se transformam em pedidos atendidos.
- [guia/index.html](guia/index.html) · Passo a passo
- [guia/assets/](guia/assets/) · JPG

## 3 · 🤖 Pedido para o agente

> Simule dez minutos. Chegam seis pedidos por minuto, a capacidade é quatro. Refaça com oito vagas. Mostre entradas, atendidos e saldo a cada minuto e confira se todos os pedidos foram contabilizados.

## 4 · ⚙️ Teste de aceitação

Teste 6 e 4. Depois tente 0 e 12. Nenhuma fila pode ficar negativa.

| Cenário | Resultado | Leitura |
|---|---|---|
| 6 chegam · 4 vagas|40 atendidos|20 na fila |
| 6 chegam · 8 vagas|60 atendidos|0 na fila |

## 5 · 🧠 Limites

A câmera gira em torno de uma fila de esferas em três dimensões. Use o controle para mudar o ângulo. A simulação representa conservação de pedidos em lotes, sem gravidade, colisões ou tempo de serviço aleatório. Numa aula, peça uma previsão antes de mostrar o resultado. Para testar aprendizado, mude os números e peça a conta sem a animação.
<!-- local-kit -->
## Código completo

> Construa uma página HTML independente com os dados e a interação da referência. Use apenas HTML, CSS e JavaScript local. Antes de concluir, reproduza o teste de aceitação abaixo em tela pequena e grande.

Arquivos para baixar · [index.html](kit/index.html)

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
