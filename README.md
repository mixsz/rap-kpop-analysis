## Dados
- Letras: https://www.kaggle.com/datasets/carlosgdcj/genius-song-lyrics-with-language-information
  - o notebook 01 baixa o dataset sozinho com o kagglehub (pode pedir login no Kaggle)
  - o arquivo filtrado rap_en.csv sozinho tem 2,1 GB, então é preciso ter espaço livre em disco
- NRC Emotion Lexicon: http://saifmohammad.com/WebPages/NRC-Emotion-Lexicon.htm
  - clicar em "Download the NRC Word-Emotion Association Lexicon";
  - dentro do zip, usar o arquivo NRC-Emotion-Lexicon-Wordlevel-v0.92.txt;
  - colocar direto em data/ (data/NRC-Emotion-Lexicon-Wordlevel-v0.92.txt)
- Spotify ([Tracks Dataset](https://huggingface.co/datasets/maharshipandya/spotify-tracks-dataset) e [1 Million Tracks](https://www.kaggle.com/datasets/amitanshjoshi/spotify-1million-tracks)): o notebook 06 já carrega sozinho

## Installs
Python 3.13

`pip install pandas numpy matplotlib seaborn scipy vaderSentiment nltk kagglehub ipykernel`

A pasta data/ não vai pro repositório. Rodar os notebooks na ordem 01, 02, 03 e 04: cada um gera os arquivos que o próximo lê, também dentro de data/.