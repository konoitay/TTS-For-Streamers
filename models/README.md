# Models

`renikud.onnx` is the ReNikud Hebrew grapheme-to-phoneme model (unmodified, SHA-256 8b881a3a8f00283d86c6d1feea44d37e09c1ea6609a4de7d820d937e7f3dbbca), by Maxim Melichov, Yakov Kolani and Morris Alper, from https://huggingface.co/renikud/renikud. License: CC BY 4.0. Voicebox uses it in the browser to work out Hebrew vowels and stress before the free AI voices speak.

The voices themselves are downloaded from Hugging Face the first time they are used:
- Piper voices, https://huggingface.co/rhasspy/piper-voices (MIT), including the Hebrew voice he_IL-saspeech-medium.
- Noa, https://huggingface.co/thewh1teagle/piper-he-noa (CC BY 4.0).
