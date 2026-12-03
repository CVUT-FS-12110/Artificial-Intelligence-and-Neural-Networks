# 11 — Vícevrstvé sítě, konvoluční sítě a autoenkodéry / Multilayer, convolutional networks and autoencoders

## Česky

Cvičení navazuje na přednášku 11 a má dvě části (90 minut):

1. **Edukační část (asi 35 min):** [vizualizace](mlp-cnn-ae-visual-cz.ipynb). Síť pro XOR a skrytý prostor, aktivační funkce
   a počet neuronů, aproximace po částech pomocí ReLU, zpětné šíření krok za krokem (příklad z přednášky), optimalizátory v protáhlém údolí,
   přeučení, předčasné ukončení a L2 regularizace, konvoluce a sdružování na číslicích, autoenkodér a neviděná číslice.
   Vše v NumPy a scikit-learn, ovládací prvky Jupyteru; start trvá asi minutu (modely se učí předem).
2. **Praktická část (asi 50 min):** [MLP, CNN a autoenkodér v PyTorchi](mlp-cnn-ae-practice-cz.ipynb). Ručně psané číslice 8 × 8 na plátně 12 × 12:
   MLP → CNN (počet parametrů ručně i výpočtem) → posunuté číslice → **rozšiřování dat** → závěrečný test → autoenkodér, který pozná
   neviděnou číslici 8 (rozšiřující). Data a učicí smyčka jsou připravené, sítě a pokusy píšete sami.

Vzorové řešení s výstupy a poznámkami: [CZ](mlp-cnn-ae-practice-solution-cz.ipynb) / [EN](mlp-cnn-ae-practice-solution-en.ipynb).

**MLP a domácí úkol:** [notebook](mlp-pieces-homework-cz.ipynb). Aproximace sinusovky po částech: síť 1–8–1 rozebraná neuron po neuronu
(vážené součty, aktivace ReLU, vážené příspěvky, součet), síť 1–16–8–1 se dvěma skrytými vrstvami, chování mimo data a srovnání s tanh.
Příklady využití: číslice MNIST (síť z původního notebooku, Adam proti SGD, předpovědi, chyby, matice záměn, váhy skrytých neuronů)
a poruchy čerpadel ze cvičení 10 (vliv standardizace). **Domácí úkol:** hraní si s architekturou – šířka, hloubka, aktivace a dropout
na aproximaci a na MNIST, výběr podle validačních dat. MNIST (asi 12 MB) se stáhne při prvním spuštění; potřebuje `torchvision`.
Výsledky neuronových sítí mírně závisí na počítači, poznámky proto uvádějí rozsahy.

### Spuštění

```bash
python -m pip install jupyter ipywidgets numpy pandas matplotlib scikit-learn
python -m pip install torch torchvision --index-url https://download.pytorch.org/whl/cpu
```

Data (číslice 8 × 8) jsou součástí scikit-learn, nic se nestahuje. Každý model se na procesoru učí několik sekund.

## English

The lab follows lecture 11 and has two parts (90 minutes):

1. **Educational part (about 35 min):** [visualisation](mlp-cnn-ae-visual-en.ipynb). The XOR network and the hidden space, activation functions
   and the number of neurons, approximation by ReLU pieces, backpropagation step by step (the lecture example), optimisers in an elongated valley,
   overfitting, early stopping and L2 regularisation, convolution and pooling on digits, the autoencoder and an unseen digit.
   All in NumPy and scikit-learn with Jupyter controls; the start takes about a minute (models are trained in advance).
2. **Practical part (about 50 min):** [MLP, CNN and an autoencoder in PyTorch](mlp-cnn-ae-practice-en.ipynb). Handwritten 8 × 8 digits on a 12 × 12 canvas:
   MLP → CNN (parameter counts by hand and computed) → shifted digits → **data augmentation** → final test → an autoencoder that detects
   the unseen digit 8 (extension). Data and the training loop are prepared; you write the networks and experiments.

Worked solution with outputs and notes: [CZ](mlp-cnn-ae-practice-solution-cz.ipynb) / [EN](mlp-cnn-ae-practice-solution-en.ipynb).

**MLP and homework:** [notebook](mlp-pieces-homework-en.ipynb). Approximation of the sine curve by pieces: the network 1–8–1 taken apart neuron
by neuron (weighted sums, ReLU activations, weighted contributions, sum), the network 1–16–8–1 with two hidden layers, behaviour outside the data
and a comparison with tanh. Applications: MNIST digits (the network of the original notebook, Adam versus SGD, predictions, errors, confusion
matrix, weights of hidden neurons) and pump faults from lab 10 (effect of standardisation). **Homework:** playing with the architecture – width,
depth, activation and dropout on the approximation and on MNIST, chosen by validation data. MNIST (about 12 MB) is downloaded on the first run;
it needs `torchvision`.
Results of neural networks depend slightly on the machine; the notes therefore give ranges.

### Running the notebooks

Install the packages above. The digits come with scikit-learn; nothing is downloaded. Each model trains in a few seconds on a CPU.

## Reference documentation / Dokumentace

- [PyTorch: Build the neural network](https://pytorch.org/tutorials/beginner/basics/buildmodel_tutorial.html)
- [PyTorch: Optimizing model parameters](https://pytorch.org/tutorials/beginner/basics/optimization_tutorial.html)
- [scikit-learn: Neural network models](https://scikit-learn.org/stable/modules/neural_networks_supervised.html)
