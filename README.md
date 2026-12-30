# Rap vs K-pop: análise de letras

Comparação de 8.334 letras (4.167 de rap e 4.167 de k-pop, com a mesma distribuição de anos) em sentimento, emoções, temas, estrutura, vocabulário, relação entre letra e som e mudança ao longo do tempo.

As letras vêm do Genius, em inglês. As de k-pop são traduções, o que deve ser considerado na leitura dos resultados.

## Principais resultados

- **Sentimento:** o k-pop é mais positivo, com 69% das músicas positivas contra 23% no rap.
- **Emoções:** o rap tem mais palavras de raiva e o k-pop mais de alegria. A vantagem do rap em raiva diminui sem os palavrões, mas continua.
- **Temas:** dinheiro aparece em 69% das músicas de rap e em 7% das de k-pop, e amizade em 58% contra 11%. Amor aparece mais no k-pop (77% contra 58%), mas essa vantagem vem quase toda das palavras "love" e "heart".
- **Estrutura:** o rap tem letras mais longas (mediana de 526 palavras contra 339) e o k-pop repete mais linhas (32% contra 22%). O vocabulário do rap é um pouco mais variado.
- **Letra vs som:** o sentimento da letra quase não acompanha o do som. A correlação é de 0,10 no k-pop e de 0,04 no rap, esta sem significância.
- **Evolução:** de 2010-2014 para 2020+ os temas mudaram pouco. Só amizade e crítica social mudaram de forma detectável, ambas em queda no k-pop.

Abaixo, dois desses resultados em gráfico. Os demais gráficos estão nos notebooks.

### Sentimento das letras

![Proporção de músicas negativas, neutras e positivas por gênero](imagens/sentimento.png)

A maioria das músicas de k-pop é positiva, enquanto no rap há mais negativas que positivas.

### Diferença nos temas

![Diferença entre rap e k-pop em cada tema](imagens/efeito_temas.png)

Barras para a direita indicam temas mais presentes no k-pop, e para a esquerda, no rap. Quanto maior a barra, maior a diferença. Os pontos pretos mostram o resultado sem as palavras que dominam o tema (ex: em amor, as palavras dominantes são "love" e "heart").

## Notebooks

| notebook | o que faz |
|---|---|
| 01_coleta_filtragem | baixa o dataset do Genius e separa rap e k-pop |
| 02_preprocessamento | limpa as letras e monta a amostra equilibrada |
| 03_sentimentos | sentimento, intensidade e emoções |
| 04_temas | 10 temas por listas de palavras (ex: amor, dinheiro, religião) |
| 05_estrutura | tamanho, repetição, seções e vocabulário |
| 06_letra_som | sentimento da letra contra o som (dados do Spotify) |
| 07_evolucao | mudança dos temas ao longo dos anos |

## Limitações

- As letras de k-pop são traduções do Genius, então os resultados refletem também as escolhas dos tradutores.
- Os temas e a solidão são medidos por listas de palavras próprias, que não capturam contexto nem ironia.
- Só entrou rap com pelo menos 10 mil views no Genius, então os resultados valem para músicas mais populares.
- Na análise de letra vs som, só 53% das músicas de k-pop e 19% das de rap foram encontradas nas bases do Spotify.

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

`pip install -r requirements.txt`

A pasta data/ não vai pro repositório. Rodar os notebooks na ordem, de 01 a 07: os primeiros geram os arquivos que os seguintes leem, também dentro de data/.