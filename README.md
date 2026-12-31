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

Models read numbers, not letters. A **tokenizer** breaks text into subword **tokens** and maps each token to an integer **token ID**.

- **Pre-tokenization:** Splits text into natural chunks (words plus leading spaces) so merges stay inside chunk boundaries.
- **BPE merges:** Repeatedly merges frequent character pairs into subwords — common words become one token, rare words stay built from smaller pieces.
- **Token IDs:** Each final subword maps to an ID that indexes the model's embedding table.

I build **KomoTokenizer** for training BPE tokenizers, while **Maring Translator** (`mT5`) uses SentencePiece.

<div align="center">
<img src="./assets/02-tokenization-maring-example.gif" width="100%" alt="Animated walkthrough of tokenization turning text into subword tokens and token IDs" />
</div>

## How Text Generation Works

Text generation is **next-token prediction**: given the tokens so far, the model scores its vocabulary, selects one token, appends it to the context, and repeats.

- **Embed and transform:** Token IDs become vectors and pass through **self-attention** and **feed-forward** layers that only look at current and earlier tokens.
- **Probabilities:** Logits become probabilities via **softmax**; **temperature** and **top-p** control sampling randomness.
- **Loop:** Each chosen token is appended and the pass runs again until `EOS` or a length limit.

That loop powers **MaringGPT** and modern decoder-only LLMs.

<div align="center">
<img src="./assets/03-llm-text-generation.gif" width="100%" alt="Animated loop of autoregressive text generation predicting and appending one next token at a time" />
</div>

## How Fine-Tuning Works

**Fine-tuning** continues training a pre-trained model on a smaller, curated dataset so it specializes in a language, domain, or task.

- **Data and loss:** Clean input–target pairs run through the model, and a **loss function** (cross-entropy) measures prediction error.
- **Updates:** **Backpropagation** and an optimizer (like AdamW) adjust trainable weights across many steps to reduce loss.
- **Full vs. LoRA:** Full fine-tuning updates all weights; **LoRA/QLoRA** freeze the base model and train small adapter matrices (`W' = W + BA`).

For **Maring Translator**, fine-tuning `mT5` on verified parallel data adapts it to translation involving Maring.

<div align="center">
<img src="./assets/01-fine-tuning.gif" width="100%" alt="Animated walkthrough of fine-tuning a model on curated examples with decreasing loss and weight updates" />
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
