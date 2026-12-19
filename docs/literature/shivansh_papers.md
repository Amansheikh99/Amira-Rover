# Shivansh Tandekar: literature survey

Group G03, AMIRA - AI-Powered Autonomous Human-Interactive Robot for Smart Assistance.
Topic: offline speech recognition and wake-word detection.

## Paper 1
- Title: Robust Speech Recognition via Large-Scale Weak Supervision (Whisper)
- Authors, year: A. Radford, J. W. Kim, T. Xu, G. Brockman, C. McLeavey, I. Sutskever, 2022
- Source and link: ICML 2023; arXiv:2212.04356, https://arxiv.org/abs/2212.04356
- Problem it solves: Speech recognition models usually need task-specific training and fine-tuning to work well on new audio.
- Method or idea: The authors train models simply to predict transcripts of audio found across the internet, using about 680,000 hours of multilingual and multitask data.
- Main finding: The models perform well on standard benchmarks without task-specific fine-tuning, and their accuracy and robustness approach human levels.
- What AMIRA can use: This model family is behind AMIRA's whisper.cpp fallback for longer or harder sentences.
- Limitation or difference: It is heavier than a streaming recognizer, so on the Radxa board it is slower and is used only when needed.

## Paper 2
- Title: Zipformer: A faster and better encoder for automatic speech recognition
- Authors, year: Z. Yao, L. Guo, X. Yang, W. Kang, F. Kuang, Y. Yang, Z. Jin, L. Lin, D. Povey, 2023
- Source and link: ICLR 2024; arXiv:2310.11230, https://arxiv.org/abs/2310.11230
- Problem it solves: Speech recognition encoders need to be both more accurate and faster.
- Method or idea: The authors present a new encoder called Zipformer, together with a new optimizer called ScaledAdam.
- Main finding: Zipformer outperforms other state-of-the-art recognition models on LibriSpeech, Aishell-1 and WenetSpeech, and ScaledAdam converges faster and performs better than Adam.
- What AMIRA can use: Zipformer is the streaming recognizer family AMIRA runs through sherpa-onnx for fast offline speech recognition.
- Limitation or difference: The results are on standard datasets. AMIRA's accuracy in a noisy room with its own microphone must be measured.

## Paper 3
- Title: Speech Commands: A Dataset for Limited-Vocabulary Speech Recognition
- Authors, year: P. Warden, 2018
- Source and link: arXiv:1804.03209, https://arxiv.org/abs/1804.03209
- Problem it solves: Keyword spotting (detecting a few spoken words) needs a specialized dataset, because normal full-sentence speech datasets do not fit it.
- Method or idea: The paper describes an audio dataset of spoken words, how it was collected and verified, and suggests a method for reproducible accuracy metrics.
- Main finding: It reports baseline results from models trained on the dataset.
- What AMIRA can use: The testing method is a model for how to measure and tune AMIRA's wake word 'Hey Amira'.
- Limitation or difference: The dataset has a limited set of words and does not include 'Amira', so AMIRA needs its own recordings for testing.
