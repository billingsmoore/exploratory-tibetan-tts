# exploratory-tibetan-tts

Early proof-of-concept notebooks for Tibetan text-to-speech (TTS), built on Microsoft's
[SpeechT5](https://huggingface.co/microsoft/speecht5_tts).

- `SpeechT5-TokenizerTest.ipynb` — checks how SpeechT5's tokenizer handles Tibetan script input
  (tokenization, encoding, and decoding round-trip)
- `SpeechT5_TTS_Fine_tuning.ipynb` — swaps in a custom Tibetan tokenizer
  ([`billingsmoore/getok-v0`](https://huggingface.co/billingsmoore/getok-v0)) on the SpeechT5
  processor as a step toward finetuning the model for Tibetan speech synthesis

This is early exploratory work, not a finished or evaluated TTS system.
