<h1 align="center">FunctionGemma for Neuron</h1>

<p align="center"><b>A small local model that turns one sentence into one Neuron command.</b><br>
FunctionGemma 270M, fine-tuned with LoRA and exported as a single GGUF file.</p>

<p align="center">
<img alt="GGUF F16" src="https://img.shields.io/badge/GGUF-F16-555?style=flat-square">
<img alt="270M parameters" src="https://img.shields.io/badge/parameters-270M-555?style=flat-square">
<img alt="Gemma Terms" src="https://img.shields.io/badge/license-Gemma%20Terms-555?style=flat-square">
</p>

## Features

- **21 commands**: notes, tasks, daily pages, documents and expenses.
- **Five languages**: Italian, English, Spanish, French and German.
- **Fully local**: it runs on the CPU, with no network access.
- **Asks or refuses**: it is trained to stop when a request is unclear or not allowed.

## Results

Held-out test: 834 requests, 585 that need a call and 249 that must not produce one.

| Setup | Correct calls | Correct abstentions |
|---|---|---|
| Model alone, given the right tool group | 472/585 (80.7%) | 200/249 (80.3%) |
| Inside Neuron 0.5.0, with its own checks | 455/585 (77.8%) | 220/249 (88.4%) |

About one request in five is still wrong. Check every call and ask the user before writing anything. This is not a chat assistant.

## Download

You normally do not download anything by hand: press **Download** in Neuron, under Settings. Files are on the [releases page](https://github.com/TrismegistoOpenSource/Neuron-FunctionGemma/releases).

| File | Content |
|---|---|
| `functiongemma-neuron-F16.gguf` | the model, 543 MB |
| `GEMMA-TERMS-OF-USE.html`, `GEMMA-PROHIBITED-USE-POLICY.html` | the terms that apply to the weights |
| `NOTICE`, `MODIFICATIONS.txt` | attribution and list of changes |

Check a file against `SHA256SUMS.txt` with `shasum -a 256 <file>`. The signature is `SHA256SUMS.txt.sig`. Neuron installs the model only if the signature is valid and the file matches it.

## License

Full texts: [LICENSE](LICENSE) (Gemma Terms of Use), [PROHIBITED-USE-POLICY.txt](PROHIBITED-USE-POLICY.txt), [NOTICE](NOTICE) and [MODIFICATIONS.txt](MODIFICATIONS.txt).

Gemma is provided under and subject to the [Gemma Terms of Use](https://ai.google.dev/gemma/terms). By using or redistributing this model you accept those terms, including the [Prohibited Use Policy](https://ai.google.dev/gemma/prohibited_use_policy). The original model is by Google DeepMind; this is a modified version and is not endorsed by Google.
