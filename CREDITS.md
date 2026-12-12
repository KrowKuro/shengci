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
| Stroke order | Character data from [Make Me a Hanzi](https://github.com/skishore/makemeahanzi), packaged as hanzi-writer-data | Arphic Public License |
| Chinese font | [LXGW WenKai GB](https://github.com/lxgw/LxgwWenkaiGB) | SIL Open Font License 1.1 |

The tone checker's model (`src/lib/tone-model.json`) was trained on the audio-cmn recordings.

## Libraries

React, ts-fsrs, Hanzi Writer, pinyin-pro, Vite and vite-plugin-pwa (Workbox) are MIT-licensed. Dexie is under Apache 2.0.
