<div align="center">
<img src="./assets/maring-boy-modern-hero.gif" width="100%" alt="Maring Boy — Creator of MaringGPT" /><br/>
<a href="https://github.com/Maringboy1"><img src="./assets/btn-github.svg" width="220" alt="GitHub — @Maringboy1" /></a>&nbsp;&nbsp;<a href="https://komostore.vercel.app/"><img src="./assets/btn-website.svg" width="220" alt="KomoStore — komostore.vercel.app" /></a><br/>
<a href="https://x.com/maringboy99"><img src="./assets/btn-x.svg" width="220" alt="X — @maringboy99" /></a>&nbsp;&nbsp;<a href="https://www.linkedin.com/in/komomoko/"><img src="./assets/btn-linkedin.svg" width="220" alt="LinkedIn — komomoko" /></a>&nbsp;&nbsp;<a href="https://www.youtube.com/@maringnagaboy"><img src="./assets/btn-youtube.svg" width="220" alt="YouTube — @maringnagaboy" /></a>
</div>

## About

**Maring Boy** · `@komo moko mike` · **Creator of MaringGPT**

**Building:** **MaringGPT**, **Maring Translator** (`mT5`), **KomoTokenizer** (`BPE`), and **HealthPulse Manipur**

<div align="center">
<img src="./assets/mission-banner.svg" width="100%" alt="Mission: I build AI and NLP tools for Maring — a low-resource indigenous language — to give it a real digital presence and help preserve it for the community" />
</div>

## Main Focus

<div align="center">
<a href="https://github.com/Maringboy1?tab=repositories"><img src="./assets/focus-projects.svg" width="100%" alt="Main focus projects — NLP: MaringGPT, Maring Translator (English ↔ Maring with mT5), KomoTokenizer (BPE tokenizer GUI); App Development: HealthPulse Manipur (Kotlin, Compose, Firebase); Linux, Security and Networking" /></a>
<img src="./assets/focus-strip.svg" width="100%" alt="Cyber Security, NLP, Computer Networking, App Development, Vibe Coding" />
</div>

## How Tokenization Works

Before a language model can read or generate text, text has to become numbers. A **tokenizer** breaks raw text into reusable subword units called **tokens** and maps each token to an integer **token ID** from a fixed vocabulary.

- **Pre-tokenization:** Text is first split into natural chunks (such as words along with their leading spaces) so learned merges never cross chunk boundaries.
- **Byte-Pair Encoding (BPE):** Starting from characters or bytes, BPE repeatedly merges the highest-priority adjacent pair into a new subword. Frequent words become single tokens; rare or unfamiliar words are built from smaller known pieces.
- **Token IDs:** Each final subword maps to an integer ID that indexes the model's embedding table. A token is a vocabulary entry — not always a whole word, character, or syllable.

I build **KomoTokenizer**, a GUI for training and experimenting with BPE tokenizers, while **Maring Translator** uses `mT5` (which tokenizes with SentencePiece). The example below uses OpenAI's `cl100k_base` encoding via `tiktoken` on an English string — all three pre-tokenized chunks and all seven token IDs are exact, computed with `tiktoken` (each model uses its own tokenizer's vocabulary).

<div align="center">
<img src="./assets/anim-tokenization.svg" width="100%" alt="Animated step-by-step BPE tokenization pipeline: 'MaringGPT tokenizes text' (24 characters, 24 UTF-8 bytes) splits into 3 pre-tokenized chunks, merges by real BPE rules into 7 subword tokens, and maps to real cl100k_base token IDs 44, 3329, 38, 2898, 4037, 4861, 1495" />
</div>

## How Text Generation Works

Text generation is **autoregressive next-token prediction**: given the tokens so far, a language model scores every token in its vocabulary, selects one, appends it to the context, and repeats.

- **Embed tokens:** Each token ID is looked up as a dense vector (embedding) with positional information, turning discrete IDs into continuous representations the network can process.
- **Transformer layers:** Stacked **self-attention** and **feed-forward** layers let each position weigh relevant earlier tokens and build contextual representations. Causal masking ensures the model only attends to current and earlier positions — never future tokens.
- **Logits to probabilities:** The final representation is projected into **logits** and converted by **softmax** into probabilities that sum to 1. **Temperature** sharpens or flattens that distribution; **top-p** (nucleus sampling) limits choices to the smallest set of tokens whose probabilities sum to `p`.
- **Sample and append:** One token is sampled or selected, added to the end of the context, and the whole pass runs again until the model emits an end-of-sequence (`EOS`) token or hits a length limit.

That loop is the core of **MaringGPT** and modern decoder-only LLMs. In the animation below, the context tokens and token IDs (`Large`, ` language`, ` models` → `35353, 4221, 4211`) are real `cl100k_base` encodings, while the next-token candidate probabilities and bar lengths are illustrative.

<div align="center">
<img src="./assets/anim-text-generation.svg" width="100%" alt="Animated autoregressive text generation loop: context tokens 'Large language models' map to real token IDs 35353, 4221, 4211 and embedding vectors, pass through Transformer self-attention layers, produce illustrative softmax probabilities over next-token candidates, sample the token 'are', and append it back to the context to repeat" />
</div>

## How Fine-Tuning Works

A pre-trained model already captures broad language structure from large-scale training. **Fine-tuning** continues training on a smaller, curated dataset so the model specializes in a particular language, domain, format, or task — such as translation, summarization, or following instructions.

- **Curated examples:** Training pairs (like source sentences and verified target translations) are cleaned, deduplicated, and split into training and held-out validation sets. Clean, representative data matters more than raw volume.
- **Forward pass and loss:** The model predicts target tokens from the inputs, and a **loss function** (typically cross-entropy) measures the gap between predicted probabilities and the correct targets.
- **Backward pass and updates:** Backpropagation computes gradients of the loss with respect to the weights, and an optimizer (such as AdamW) nudges trainable weights to reduce loss using a small learning rate across many steps and epochs.
- **Full vs. adapter fine-tuning:** Full fine-tuning updates all weights. Parameter-efficient methods like **LoRA** freeze the base weights and learn small low-rank adapter matrices (`W' = W + BA`), and **QLoRA** combines that with quantized base weights to fit training on smaller GPUs.

For **Maring Translator**, fine-tuning a pre-trained `mT5` model on verified parallel data adapts its general sequence-to-sequence knowledge to translation involving Maring. The diagram shows a LoRA setup on a frozen base (full fine-tuning updates `W` directly); the loss curve and axis numbers are illustrative.

<div align="center">
<img src="./assets/anim-fine-tuning.svg" width="100%" alt="Animated fine-tuning diagram showing curated source-target examples feeding a model with frozen pre-trained base weights and trainable LoRA adapter matrices B and A (W' = W + BA), gradients backpropagating only into adapters while an illustrative loss curve decreases, ending in a fine-tuned checkpoint" />
</div>

## Tech Stack

<div align="center">
<img src="./assets/stack-strip.svg" width="100%" alt="Python, Kotlin, Java, PyTorch, Hugging Face, Firebase, SQLite, Android Studio, JavaScript, HTML5, CSS, Linux, Kali Linux, Bash, Git, Docker" />
</div>

## GitHub Stats

<div align="center">
<img src="./assets/top-langs.svg" width="49%" alt="Top programming languages by code size" /> <img src="./assets/activity.svg" width="49%" alt="GitHub contributions over the last 12 months" />
</div>

<p align="center"><img src="./assets/footer-line.svg" width="100%" alt="" /></p>
<p align="center"><strong>Every language deserves a place in the digital world.</strong></p>
<p align="center">Open to connecting with people interested in <strong>indigenous languages</strong>, <strong>NLP</strong>, and <strong>community tech</strong>.</p>
