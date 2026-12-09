# 12 — Rekurentní sítě a Transformer / Recurrent networks and the Transformer

## Česky

Cvičení navazuje na přednášku 12 a má dvě části (90 minut):

1. **Edukační část (asi 30 min):** [vizualizace](rnn-transformer-visual-cz.ipynb). Stav rekurentního neuronu (příklad z přednášky),
   gradient v čase a paměťová buňka LSTM, kosinová podobnost vektorů, škálovaná pozornost s maskou dekodéru (příklad z přednášky),
   poziční kódování, výběr dalšího tokenu s teplotou, top-k a top-p. Jen NumPy, ručně zvolené ilustrativní vektory; nic se neučí.
2. **Praktická část (asi 60 min):** [RNN, LSTM, GRU a malý Transformer v PyTorchi](rnn-transformer-practice-cz.ipynb).
   Úloha sčítání: počty parametrů a srovnání RNN, GRU a LSTM pro sekvence délky 10 a 40. Malý znakový dekodér Transformer
   na syntetickém provozním protokolu: tokeny, učení, generování a kontrola, zda vygenerované řádky dodržují skryté pravidlo,
   vliv teploty a top-k. Data, modely a učicí smyčky jsou připravené; úkoly jsou krátké.

**Demonstrace (bez úkolů, prochází vyučující):** [malý jazykový model zevnitř a sentence transformer](llm-inside-cz.ipynb)
([otevřít v Colabu](https://colab.research.google.com/github/CVUT-FS-12110/Artificial-Intelligence-and-Neural-Networks/blob/main/12-RNN-Transformer/llm-inside-cz.ipynb)).
Stáhne předučený model Qwen2.5-0.5B-Instruct (494 milionů parametrů), spustí ho a podívá se dovnitř: tokeny, jeden krok inference, embeddingy
promítnuté pomocí PCA, pohyb vektoru tokenu vrstvami, čtení mezivrstev (logit lens), pozornost. Pak ukáže použití: sémantické vyhledávání
a štítkování větným enkodérem, anonymizaci modelem NER a chat včetně odpovídání podle nalezených záznamů. Komentovaný kód s výstupy,
určený pro Google Colab; na procesoru běží asi minutu po stažení modelů (dohromady asi 2,7 GB).

Vzorové řešení s výstupy a poznámkami: [CZ](rnn-transformer-practice-solution-cz.ipynb) / [EN](rnn-transformer-practice-solution-en.ipynb).
Celé řešení běží na procesoru několik minut.

### Spuštění

```bash
python -m pip install jupyter ipywidgets numpy pandas matplotlib
python -m pip install torch --index-url https://download.pytorch.org/whl/cpu
```

Data vznikají v notebooku, nic se nestahuje. Výjimkou je demonstrace `llm-inside`: potřebuje navíc

```bash
python -m pip install transformers sentence-transformers sentencepiece
```

a při prvním spuštění stáhne tři modely z Hugging Face Hubu. V Google Colabu je vše předinstalované.

## English

The lab follows lecture 12 and has two parts (90 minutes):

1. **Educational part (about 30 min):** [visualisation](rnn-transformer-visual-en.ipynb). The state of a recurrent neuron (lecture example),
   the gradient through time and the LSTM memory cell, cosine similarity, scaled dot-product attention with a causal mask (lecture example),
   positional encoding, choosing the next token with temperature, top-k and top-p. NumPy only, hand-made illustrative vectors; nothing is trained.
2. **Practical part (about 60 min):** [RNN, LSTM, GRU and a small Transformer in PyTorch](rnn-transformer-practice-en.ipynb).
   The adding problem: parameter counts and a comparison of RNN, GRU and LSTM for sequences of length 10 and 40. A small character-level Transformer
   decoder on a synthetic operating log: tokens, training, generation and a check whether generated lines keep a hidden rule, the effect of temperature
   and top-k. Data, models and training loops are prepared; the tasks are short.

**Demonstration (no tasks, walked through by the teacher):** [a small language model from the inside, and a sentence transformer](llm-inside-en.ipynb)
([open in Colab](https://colab.research.google.com/github/CVUT-FS-12110/Artificial-Intelligence-and-Neural-Networks/blob/main/12-RNN-Transformer/llm-inside-en.ipynb)).
It downloads the pretrained model Qwen2.5-0.5B-Instruct (494 million parameters), runs it and looks inside: tokens, one inference step, embeddings
projected by PCA, the path of a token vector through the layers, reading the intermediate layers (logit lens), attention. Then the applications:
semantic search and labelling with a sentence encoder, anonymisation with an NER model, and chat including answers from retrieved notes.
Commented code with outputs, meant for Google Colab; on a CPU it runs for about a minute once the models are downloaded (about 2.7 GB in total).

Worked solution with outputs and notes: [CZ](rnn-transformer-practice-solution-cz.ipynb) / [EN](rnn-transformer-practice-solution-en.ipynb).
The whole solution runs for a few minutes on a CPU.

### Running the notebooks

Install the packages above. The data are generated in the notebook; nothing is downloaded. The exception is the `llm-inside` demonstration:
it also needs `transformers`, `sentence-transformers` and `sentencepiece`, and downloads three models from the Hugging Face Hub on the first run.
Google Colab has everything preinstalled.

## Reference documentation / Dokumentace

- [PyTorch: RNN, GRU, LSTM](https://pytorch.org/docs/stable/nn.html#recurrent-layers)
- [PyTorch: Transformer layers](https://pytorch.org/docs/stable/nn.html#transformer-layers)
- [Hugging Face Transformers](https://huggingface.co/docs/transformers)
- [Sentence Transformers](https://sbert.net)
