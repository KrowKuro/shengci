# Credits

Shengci is written from scratch. It uses only open data and open-source libraries.

## Data

| What | Source | Licence |
|---|---|---|
| Dictionary | [CC-CEDICT](https://www.mdbg.net/chinese/dictionary?page=cc-cedict). Entries merged and reordered. | CC BY-SA 4.0 |
| HSK levels | [complete-hsk-vocabulary](https://github.com/drkameleon/complete-hsk-vocabulary) | MIT |
| Example sentences | [Tatoeba](https://tatoeba.org). Each sentence links to its page and author; some were converted to simplified characters. | CC BY 2.0 FR |
| Word and syllable recordings | [audio-cmn](https://github.com/hugolpz/audio-cmn). Syllables by Chen Wang, words by Yue Tan. | CC BY-SA |
| Generated voice | Made with [Kokoro v1.1-zh](https://huggingface.co/hexgrad/Kokoro-82M-v1.1-zh), run through [sherpa-onnx](https://github.com/k2-fsa/sherpa-onnx), for words without a recording | Apache 2.0 |
| Generated voice, second model | Made with [Matcha-TTS trained on baker_zh](https://github.com/k2-fsa/icefall/tree/master/egs/baker_zh/TTS) and the [Vocos](https://github.com/gemelo-ai/vocos) vocoder, run through sherpa-onnx, for words Kokoro couldn't say with the right tones. The model was trained on the [Baker Chinese Standard Mandarin Speech Corpus](https://en.data-baker.com/datasets/freeDatasets/). | Corpus: non-commercial use only |
| Stroke order | Character data from [Make Me a Hanzi](https://github.com/skishore/makemeahanzi), packaged as hanzi-writer-data | Arphic Public License |
| Chinese font | [LXGW WenKai GB](https://github.com/lxgw/LxgwWenkaiGB) | SIL Open Font License 1.1 |

The tone checker's model (`src/lib/tone-model.json`) was trained on the audio-cmn recordings.

## Libraries

React, ts-fsrs, Hanzi Writer, pinyin-pro, Vite and vite-plugin-pwa (Workbox) are MIT-licensed. Dexie is under Apache 2.0.
