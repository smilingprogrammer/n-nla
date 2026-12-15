# NLA Neurons

[Read the article](blog.md) · [Notebook](build-data.ipynb) · [Original Colab](https://colab.research.google.com/drive/19y6ZRPFMKfJttwgxG-UgAppaI0lejbU6?usp=sharing)

[Live explorer](https://smilingprogrammer.github.io/n-nla/) · [Illustrated article](https://smilingprogrammer.github.io/n-nla/blog.html)

The explorer reads `data.json`, a bundle keyed by each original file path relative to `data/`.

Run `python3 -m http.server 8080` here and open http://localhost:8080/ for the interactive explorer. Opening the file directly can trigger the upstream placeholder mode. GitHub Pages can serve main from the repository root without a build.

The interface and precomputed data come from [epicfz/NLANeurons](https://huggingface.co/spaces/epicfz/NLANeurons/tree/ed1e2eb0baa3cd1dc610a7a1cd52e179890d557b), with an article link added to the header. The notebook is a snapshot of the linked Colab. The article and figure discuss [Francesco Zaffino’s post](https://x.com/frnscoz/status/2117478907096035643). No upstream license was specified in the Space metadata.
