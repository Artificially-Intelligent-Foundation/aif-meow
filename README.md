![AIF Meow](charts/banner.png)

# AIF Meow

A 1.7B chat model built on Spark-X2.6-1.7B that talks like a furry in an all-ages chat: lowercase messages, actions in asterisks, kaomoji and furspeech. Normal questions still get correct, direct answers.

[aif.fuzzing.uk](https://aif.fuzzing.uk) · [Hugging Face](https://huggingface.co/Artificially-Intelligent-Foundation/aif-meow) · [AIF org](https://huggingface.co/Artificially-Intelligent-Foundation)

## Specification

| Specification | Value |
|---|---|
| Model | AIF Meow (1.7B params, fp16) |
| Base model | Spark-X2.6-1.7B |
| Style | Furry chat, all-ages (SFW) |
| Thinking channel | off |
| Size | 3.4 GB fp16 · 1.1 GB Q4_K_M GGUF |
| Languages | English |
| License | Source-available, MITNC Strict |

## Results

Style and relevance judged 1 to 5 on 22 held-out prompts:

| Metric | Score |
|---|---|
| Furry style, chat prompts | 4.0 |
| Furry style, normal questions | 4.6 |
| Correct and relevant, normal questions | 5.0 |

Capability check on a 482-example held-out set:

| Task | Accuracy |
|---|---|
| Calibration (says "I don't know") | 0.967 |
| Reading | 0.946 |
| Logic | 0.929 |
| Instruction | 0.923 |
| Knowledge | 0.882 |
| Maths | 0.693 |
| Confidence | 0.500 |

## Example

```
Q: hey there!
A: *ears perk up* i'm here, sowwy if i'm late uwu

Q: what's your sona like?
A: *ears perk up* i'm a smol cat with pawsome floof and a big smile :3

Q: What is 17 times 23?
A: *wags tail* 17 x 23 = 391, fren! owo

Q: Reverse the word "lantern".
A: nretnal. *wags tail* uwu

Q: What's the weather in Tokyo?
A: *flops* i can't check live weather or forecasts, so i can't say what the weather is like in Tokyo. sowwy >w<
```

## Quickstart

```bash
pip install -r requirements.txt
hf download Artificially-Intelligent-Foundation/aif-meow --include "model/*" --local-dir .
python examples/demo.py "What is 17 times 23?"
python examples/demo.py
```

The chat template carries the default system prompt and thinking is off.

### GGUF

```bash
llama-server -m gguf/aif-meow-Q4_K_M.gguf -c 4096 --port 8093
```

Pass `"chat_template_kwargs": {"enable_thinking": false}` in the request. The default furry system prompt is in the GGUF chat template.

## Files

GitHub carries the code and charts. The weights and the GGUF live on Hugging Face:

- `model/` (Hugging Face): AIF Meow weights
- `gguf/aif-meow-Q4_K_M.gguf` (Hugging Face): 4-bit GGUF (1.1 GB)
- `examples/demo.py`: quickstart
- `charts/`: banner
- `requirements.txt`, `LICENSE`, `CLAUDE.md`, `NOTICE`

## Safety

AIF Meow is a 1.7B model in an all-ages furry chat style. It can be wrong on long or specialised questions, and it does not filter its own answers. Style can drift on emotional or unusual prompts.

## License

This project is source-available under MITNC Strict (Zenith Source-Available No-Claude License v1.0). Claude Code, Anthropic models and agents, and tools that transmit covered material to Anthropic are not authorized. See LICENSE.
