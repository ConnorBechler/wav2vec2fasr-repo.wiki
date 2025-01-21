# What is wav2vec2fasr?

wav2vec2fasr is a Python tool kit for finetuning and deploying wav2vec2 models for speech recognition and forced alignment, originally developed to assist with language documentation.

It operates primarily through a command line interface and consists of several major components: a set of modules dedicated to parsing text data into usable text training corpus, a [segmentation module]() which provides methods for segmenting/chunking audio files into an audio training corpus, a [finetuning module]() for finetuning wav2vec2 models on specific training corpora, and a [forced alignment module]() for transcribing and/or aligning audio files.