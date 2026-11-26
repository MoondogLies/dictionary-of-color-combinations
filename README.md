# Dizionario delle combinazioni di colori

Le 348 combinazioni di colori di Sanzo Wada (*A Dictionary of Color Combinations*, 配色事典): scegli un colore e vedi tutte le palette che lo contengono, con i codici da copiare e le proporzioni d'uso per grafica e fotografia.

<a href="https://github.com/MoondogLies/dictionary-of-color-combinations/archive/refs/heads/main.zip"><img alt="Scarica l'app" src="https://img.shields.io/badge/Scarica_l'app-ultima_versione-233a6e?style=for-the-badge"></a>

Il pulsante scarica sempre l'ultima versione su `main`, come file .zip. Estrai lo zip e apri `index.html` con doppio clic: l'app parte nel browser.

## Cosa fa

- **Per colore**: i 159 colori del libro, divisi nelle sei famiglie dell'indice (rossi e porpora, gialli e bruni, verdi, blu, viola, bianco-grigi-nero). Cliccando un colore si apre la sua scheda: nome giapponese con la lettura in kana, nome inglese, codici e tutte le combinazioni che lo contengono, filtrabili per 2, 3 o 4 colori.
- **Codici**: HEX, RGB, CMYK (il valore stampato nel libro), HSL, HSB, Lab, LCH, RGB %, Swift e Kotlin, ognuno con il suo pulsante di copia, più il contrasto WCAG su bianco e su nero.
- **Ricerca**: per nome inglese, kanji, kana, numero o HEX. **Più vicino a** trova i tre colori del libro più simili a un colore qualsiasi (distanza ΔE in Lab).
- **Tutte le combinazioni**: le 348 palette nell'ordine del libro.
- **Link diretti**: `#colore-114` apre un colore, `#combinazione-42` una combinazione.

## Proporzioni

Il pulsante **Proporzioni** su ogni combinazione calcola quanto usare di ogni colore, con quattro regole:

| Regola | 2 colori | 3 colori | 4 colori |
|---|---|---|---|
| Wada (grande, medio, piccolo) | 75 / 25 | 65 / 27 / 8 | 55 / 27 / 13 / 5 |
| 60-30-10 | 70 / 30 | 60 / 30 / 10 | 60 / 25 / 10 / 5 |
| Sezione aurea | 62 / 38 | 50 / 31 / 19 | 44 / 27 / 17 / 10 |
| Peso visivo (Itten) | calcolata per ogni palette | | |

- **Wada**: nel capitolo *彩色の量と配色* del libro Wada scrive che le aree uguali dei campioni vanno evitate nell'uso reale, con l'esempio del kimono (kimono e haori, poi obi, poi il colletto in quantità minima). La gerarchia è sua; le percentuali sono una nostra traduzione in numeri.
- **Peso visivo**: il contrasto di quantità di Goethe e Itten. L'area di ogni colore è inversa al suo peso, calcolato da luminosità e saturazione, così nessun colore prevale.

I ruoli (dominante, secondario, supporto, accento) sono assegnati in automatico: il colore meno saturo domina, il più saturo o contrastato fa da accento. Si possono scambiare con le frecce. Il pannello mostra la barra delle percentuali, un'anteprima grafica e una fotografica con le aree in scala (anche in scala di grigi), l'uso consigliato di ogni ruolo e alcuni controlli: contrasto chiaro/scuro, colore leggibile per il testo, saturazione dell'accento.

## Copia delle palette

Ogni combinazione si copia con ruoli, **percentuali** (secondo la regola scelta) e **saturazione** (HSB, come in Photoshop e Procreate, e HSL, come nel web), in uno di questi formati: Testo, HEX, CSV, JSON, variabili CSS, SCSS, Tailwind, CMYK. Esempio in formato Testo:

```
Combinazione N° 272 · proporzioni Wada
Dominante 55% · #97ACC8 · Salvia Blue (空色) · saturazione 25% HSB / 31% HSL · C41 M25 Y10 K0
Secondario 27% · #B5DECC · Turquoise Green (白緑) · saturazione 18% HSB / 38% HSL · C29 M0 Y24 K0
Supporto 13% · #FFEFAE · Pale Lemon Yellow (淡卵色) · saturazione 32% HSB / 100% HSL · C0 M4 Y38 K0
Accento 5% · #F37420 · Orange (橙色) · saturazione 87% HSB / 90% HSL · C0 M68 Y100 K0
```

Tutti i formati con gli HEX si incollano in **Incolla palette** del [Dattilogramma](https://github.com/MoondogLies/Dattilogramma), con le combinazioni da 2 o 3 colori: il colore dominante diventa il foglio, gli altri gli inchiostri dei due testi, le percentuali la loro superficie massima.

## Dati

`data/colors.json` contiene i 159 colori, uno per riga: numero, nome inglese, nome giapponese con lettura in kana, famiglia, HEX, RGB, CMYK e numeri delle combinazioni in cui compaiono. La pagina ha gli stessi dati al suo interno, così si apre anche senza server.

- Nomi inglesi, CMYK e combinazioni vengono dal dataset [mattdesl/dictionary-of-colour-combinations](https://github.com/mattdesl/dictionary-of-colour-combinations) (licenza MIT, © 2020 Matt DesLauriers), confrontato con l'indice dell'edizione Seigensha: valori CMYK e numeri coincidono, e i totali sono gli stessi (120 combinazioni da 2 colori, 120 da 3, 108 da 4).
- I nomi giapponesi e le letture sono trascritti dall'indice del libro (pp. 260–281).
- Il CMYK è quello stampato nel libro. HEX, RGB, HSL, HSB e Lab sono conversioni approssimate per lo schermo: per la stampa conviene partire dal CMYK.

Fonte originale: Sanzo Wada, *Haishoku Sōkan* (配色總鑑), 6 volumi, 1933–34; edizione Seigensha, *A Dictionary of Color Combinations*, 2010.

## Uso in locale

È un unico file, `index.html`, senza dipendenze da installare: aprilo nel browser. I caratteri (Shippori Mincho B1, Zen Kaku Gothic New, IBM Plex Mono) arrivano da Google Fonts, quindi serve la connessione; senza, la pagina usa i caratteri di sistema.
