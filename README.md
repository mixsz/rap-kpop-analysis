# rap-kpop-analysis

## Links
- Letras: https://www.kaggle.com/datasets/carlosgdcj/genius-song-lyrics-with-language-information (precisa de conta no Kaggle)
  - baixar o CSV do dataset e colocar em data/
- NRC Emotion Lexicon: http://saifmohammad.com/WebPages/NRC-Emotion-Lexicon.htm
  - clicar em "Download the NRC Word-Emotion Association Lexicon";
  - dentro do zip, usar o arquivo NRC-Emotion-Lexicon-Wordlevel-v0.92.txt;
  - colocar direto em data/ (data/NRC-Emotion-Lexicon-Wordlevel-v0.92.txt)

## Installs
Python 3.13

`pip install pandas numpy matplotlib seaborn scipy vaderSentiment ipykernel nltk`

A pasta data/ não vai pro repositório. Depois de baixar os arquivos acima, rodar os notebooks na ordem 01, 02 e 03: cada um gera os arquivos que o próximo lê, também dentro de data/.