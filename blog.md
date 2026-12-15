# Can you tell what a neuron responds to from its weights?

Open the [2019 Raptors example](index.html#raptors), choose Chain, and find neuron 12499 in layer 20. A language model asked to describe its input weights suggests preparation or a player’s mindset. There’s an easy way to get fooled here. You already know the question was about basketball.

What would you predict if you’d only seen that description?

In [a post on X](https://x.com/frnscoz/status/2117478907096035643), Francesco Zaffino proposes that a natural language autoencoder can pick up clues about what excites a neuron from its weights alone. The interesting part of the [accompanying explorer](https://huggingface.co/spaces/epicfz/NLANeurons) is that you can check the guess against passages where the neuron actually fired.

## What the reader gets to see

A natural language autoencoder learns to describe a model’s internal numerical signals in words. The experiment gives its reader an unfamiliar task. Instead of a signal recorded while Qwen was processing a sentence, it gets a vector taken from Qwen’s parameters.

Each neuron offers two views. The **read** comes from a row of the gate projection, which helps determine when the neuron activates. The **write** comes from a column of the down projection, which gives the direction the neuron contributes to the model’s running representation. A fitted mapping translates each vector into the space the reader expects. For an individual description, the reader gets one translated vector at a time alongside a generic instruction.

![Layer 20, neuron 12499. The read suggests player preparation, the write suggests wellness, and the example passages include training, football and gaming.](neuron.svg)

## Check the words around the hit

One passage discusses plyometrics. Another tells how Jim Thorpe was tackled in a football game. A third describes strength training. The sports connection looks promising, but the highlighted tokens include “a” and “during”. The surrounding passage tells you much more than the isolated word. And the arcade example gives you a reason to keep looking.

The write description points toward health and wellness. Compare that with the vocabulary the write direction promotes, which includes Knicks, Canucks and Phillies. You might have guessed sports more quickly from those team names. That makes the vocabulary list a useful baseline for judging how much the reader adds.

## Where the text comes back in

The [notebook](https://colab.research.google.com/drive/19y6ZRPFMKfJttwgxG-UgAppaI0lejbU6?usp=sharing) uses real activations to select neurons for each answer. **Cram** takes 30 strong responders, with up to eight per layer. **Chain** takes one from each of six high-activity layers. Both send the selected read and write vectors to the reader. The selection itself carries information about the answer.

That distinction narrows the claim. The individual description can be generated without showing the reader the passage that activated the neuron. The full experiment still relies on text and activations for calibration, selection and evaluation.

Try a blind test with a friend. Give them the read description and two sets of passages, one from this neuron and one from a different neuron in the same layer. Hide the question and shuffle the sets. Repeat across neurons, then try again with just the promoted words. How often does the description help them pick the right set?

[Explore all eight examples](index.html) · [Download the notebook](build-data.ipynb)
