# GPT-6.3 Astra · ¿Dónde se atasca la cola?

[![Astra](capa/capa.png)](https://linnoff88-dev.github.io/arckhe-astra63-criatividade/guia/es/)

[PT](README.md) · [EN](README.en.md) · [ES](README.es.md) · [Guía](https://linnoff88-dev.github.io/arckhe-astra63-criatividade/guia/es/) · [Construir desde cero](PLAYBOOK.es.md) · [Abrir el kit en portugués](https://linnoff88-dev.github.io/arckhe-astra63-criatividade/kit/)

Cada esfera representa una solicitud. Intenta predecir cuántas seguirán esperando después de diez minutos.

Una demostración visual inspirada en las posibilidades creativas de Astra. Cada esfera representa una solicitud. Cambia los datos de entrada, mira cómo crece la cola y comprueba tu predicción.

## El proceso, de principio a fin

1. 🧠 Abre el ejemplo en el navegador · `kit/index.html`
2. ⚙️ Comprueba el resultado esperado · Prueba con 6 y 4. Luego prueba con 0 y 12. Ninguna cola puede tener un tamaño negativo.
3. 🤖 Compara con otros datos de entrada · Simula diez minutos. Llegan seis pedidos por minuto y la capacidad es de cuatro. Repite la simulación con ocho plazas. Muestra los pedidos recibidos, los atendidos y los pendientes en cada minuto, y comprueba que todos queden contabilizados.

## Límites

La cámara gira alrededor de una fila de esferas en tres dimensiones. Usa el control para cambiar el ángulo. La simulación representa la conservación del total de solicitudes procesadas por lotes, sin gravedad, colisiones ni tiempos de atención aleatorios. En clase, pide una predicción antes de mostrar el resultado. Para comprobar lo aprendido, cambia los números y pide que hagan el cálculo sin la animación.

[OpenAI · GPT-6.3 Astra](https://openai.com/index/introducing-gpt-6-3-astra/)

<!-- VIDEO: astra63-criatividade -->
