# GPT-6.3 Astra · Where does the queue back up?

[![Astra](capa/capa.png)](https://linnoff88-dev.github.io/arckhe-astra63-criatividade/guia/en/)

[PT](README.md) · [EN](README.en.md) · [ES](README.es.md) · [Guide](https://linnoff88-dev.github.io/arckhe-astra63-criatividade/guia/en/) · [Build from scratch](PLAYBOOK.en.md) · [Open the kit in Portuguese](https://linnoff88-dev.github.io/arckhe-astra63-criatividade/kit/)

Each sphere represents a request. Try to predict how many will still be waiting after ten minutes.

A visual demo inspired by Astra's creative possibilities. Each sphere represents a request. Change the inputs, watch the queue grow, and test your prediction.

## The process from start to finish

1. 🧠 Open the example in your browser · `kit/index.html`
2. ⚙️ Check the expected result · Test 6 and 4. Then try 0 and 12. The queue length must never go below zero.
3. 🤖 Compare with a different input · Simulate ten minutes. Six orders arrive per minute, and the capacity is four. Run it again with capacity for eight. Show arrivals, orders processed, and the queue length each minute, and check that every order has been accounted for.

## Limits

The camera rotates around a row of spheres in three dimensions. Use the control to change the angle. The simulation tracks requests in batches, with no gravity, collisions, or random service times. In class, ask for a prediction before showing the result. To check understanding, change the numbers and ask students to do the math without the animation.

[OpenAI · GPT-6.3 Astra](https://openai.com/index/introducing-gpt-6-3-astra/)

<!-- VIDEO: astra63-criatividade -->
