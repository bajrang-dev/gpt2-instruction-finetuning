# Instruction fine-tuning with GPT-2

I fine-tuned GPT-2 medium (355M) for 2 epochs. I used 935 examples for training, 55 for validation and 110 for testing.

I asked it to rewrite “The car is very fast” using a simile.

- **Before fine-tuning** it wrote “The car is very slow.” Then it started writing another instruction.
- **After fine-tuning** it wrote “The car is as fast as a bullet.”

It also told me the symbol for chlorine was C.

![A stick figure stirs a pile of linear algebra until the answers look right](assets/machine-learning.png)

*[Machine Learning](https://xkcd.com/1838/) by Randall Munroe, [CC BY-NC 2.5](https://xkcd.com/license.html)*

## Run it

Use Python 3.12. If you're using an NVIDIA GPU, install [PyTorch with CUDA](https://pytorch.org/get-started/locally/) first.

```bash
python -m pip install -r requirements.txt
jupyter lab instruction_fine_tune.ipynb
```

Run [the notebook](instruction_fine_tune.ipynb) from top to bottom. It downloads the data and GPT-2 weights, then saves the fine-tuned model, loss plot and test responses. Scoring with Ollama is optional.

If you run out of GPU memory, try `gpt2-small (124M)` and set `batch_size = 1`.

I followed [Chapter 7](https://github.com/rasbt/LLMs-from-scratch/tree/main/ch07/01_main-chapter-code) of Sebastian Raschka's *Build a Large Language Model (From Scratch)* and used his instruction data. The GPT-2 code comes from [llm_from_scratch](https://github.com/bajrang-dev/llm_from_scratch).
