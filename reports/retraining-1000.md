# LocalAI retraining report

CPU, 1,820,352 parameters, 812 training examples, 100 pretraining and 900 instruction tuning steps. 68 automated tests passed. Validation loss at steps 200/400/600/800/1000: 2.8071/2.6943/2.7175/2.7128/2.7724. Final held-out test loss 2.71516. Final training loss 0.08419. Evidence of overfitting; answer quality failed.

Raw greedy outputs:
- What is artificial intelligence? Mixing blue and yellow paint usually gives green.
- Explain gravity in simple words. mausicense and moving of data.
- What is 25 multiplied by 12? It is 22 equals 25.
- Write a short story about a robot. Once, a small cloud in a snowy hill lost a special lantern. After a long search, a frog helped to find it. From that day on, they were friends.

This report documents a locally executed build; source and weights are not included in this commit. The 303B model is not trained. More diverse data and model capacity are required.
