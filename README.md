# CSLR Polito 2026: manuale di Cybersecurity Laws and Regulations

Manuale in LaTeX, scritto da studenti, del corso **Cybersecurity Laws and Regulations** (Politecnico di Torino,
A.A. 2026/27, Prof. Giuseppe Vaciago; laboratori con Gianluca Gilardi; AI Act e DORA con Michele Pellerzi). Copre GDPR e data breach, ISO/IEC 27001 e
risk management, Cyber Resilience Act, Cybersecurity Act, NIS2, DORA, AI Act e protezione dei dati sul luogo di lavoro.
Si aggiorna lezione per lezione.

## 📄 Scarica il PDF

**[Manuale_CSLR.pdf](https://github.com/marco-pedron/CSLR_Polito_2026/releases/latest/download/Manuale_CSLR.pdf)**: l'ultima versione compilata,
sempre allineata a `main`.

Il PDF non è nel repository: lo genera una GitHub Action (`.github/workflows/manuale.yml`) a ogni push su `main` che
tocca `manuale/`, e lo pubblica nella release [`latest`](https://github.com/marco-pedron/CSLR_Polito_2026/releases/latest)
con data e commit di origine. Se la compilazione fallisce, la scheda *Actions* mostra l'errore e resta il PDF
precedente. Per rigenerarlo a mano: *Actions → Manuale PDF → Run workflow*.

> ⚠️ **Non è materiale ufficiale.** Sono appunti rielaborati: possono contenere errori. Per l'esame fanno fede le
> slide, i testi normativi e le indicazioni del docente. Le parti aggiunte da noi, cioè non dette a lezione e non
> presenti nelle slide, sono sempre in un riquadro viola **"Integrazione – non dal corso"**. I punti incerti sono
> nei riquadri arancioni **"Da verificare"**.

## Struttura del repository

```
CSLR_Polito_2026/
├── README.md
├── .gitignore              whitelist: entrano solo i sorgenti .tex, latexmkrc e il workflow
├── .github/workflows/
│   └── manuale.yml         compila il manuale e pubblica il PDF nella release "latest"
└── manuale/
    ├── main.tex            documento principale: ordine delle parti e degli \input
    ├── preambolo.tex       pacchetti, riquadri (esame, integrazione, verifica, …), macro
    ├── premessa.tex        "Come leggere questo manuale": legenda e fonti
    ├── latexmkrc           configurazione di latexmk (output in build/)
    ├── lezioni/            Parte I  – Diario: una lezione per file, AAAA-MM-GG.tex (+ _template.tex)
    ├── manuale/            Parte II – Manuale: un capitolo per norma, 01-introduzione … 10-lavoro
    ├── laboratori/         Parte III – Laboratori: lab-NN-nome.tex
    ├── ripasso/            Parte IV – Schemi di ripasso: scadenze, mappe, schede
    ├── esame/              Parte V – Quiz ed esame: formato, tema precedente, simulazioni, quiz
    └── appendice/          Glossario e acronimi
```

### Le parti del manuale

| Parte | Contenuto |
|---|---|
| **Diario delle lezioni** | Cronaca lezione per lezione: sintesi, avvisi pratici, contenuti, punti segnalati per l'esame. Serve a seguire il corso in tempo reale. |
| **Manuale del corso** | Un capitolo per norma che unisce lezioni, slide e testi normativi, con rimandi al diario. |
| **Laboratori** | I casi del venerdì: contesto, consegna, metodo (es. severità ENISA, risk register, audit CRA), soluzione ragionata. |
| **Schemi di ripasso** | Tabella comparativa delle notifiche, mappe concettuali, schede. |
| **Quiz ed esame** | Formato dell'esame, tema precedente, simulazioni, quiz per argomento con soluzioni e rimando alla lezione. |
| **Appendice** | Glossario e acronimi. |

### Riquadri (definiti in `preambolo.tex`)

| Riquadro | Uso |
|---|---|
| `esame` (rosso) | punto indicato dal docente come rilevante per l'esame |
| `integrazione[titolo]` (viola) | contenuto aggiunto dai redattori, **non dal corso** |
| `verifica` (arancione) | informazione non confermata: da controllare |
| `nota[titolo]` (grigio) | nota generica, fonti |
| `soluzione[titolo]` (verde) | soluzioni di quiz, simulazioni, lab |
| `\dacompletare{…}` (giallo) | parte ancora da scrivere |
| `\lezione{data}{titolo}{docenti}{argomenti}` | intestazione di una voce del diario |
| `domanda[tema]` + `opzioni`, `\rif{AAAA-MM-GG}{GG/MM}` | domande dei quiz e rimando cliccabile alla lezione |

## Copertura attuale

25 lezioni, dal 21/09 al 14/12/2026, tutte nel diario, inclusi i 7 laboratori.

| Data | Argomento |
|---|---|
| 21/09 | Lezione introduttiva: i regimi del corso, approccio basato sul rischio |
| 25/09, 28/09 | GDPR: ruoli, principi, basi giuridiche, diritti, accountability, art. 32, DPIA |
| 02/10 | Severity assessment ENISA (simulazione) |
| 05/10 | DPIA e data breach (artt. 33–34) |
| 09/10 | Lab 1: caso Arvenza (data breach) |
| 12/10 | Debrief del Lab 1, introduzione a ISO/IEC 27001 |
| 16/10 | Lab 2: caso Sylvane Retraite (severità, notifica) |
| 19/10, 23/10 | ISO/IEC 27001: clausole, Annex A, controlli 8.x |
| 26/10 | Risk management ISO, introduzione al CRA |
| 30/10 | Lab 3: risk register ISO 27001 |
| 02/11 | CRA e simulazione Pulse K (CRA + GDPR) |
| 06/11 | Lab 4: conformity audit CRA (Sestante Mobility) |
| 09/11 | Hard e soft law; Cybersecurity Act |
| 13/11 | NIS2 (I): calendario, cooperazione, ambito, soggetti essenziali e importanti, notifiche |
| 16/11 | NIS2 (II): governance, misure, notifiche, vigilanza, sanzioni; caso Microsoft 365; presentazione del Lab 5 |
| 20/11 | Lab 5: notifiche NIS2 e GDPR (EnergiaTech) |
| 23/11 | AI Act (I): il regolamento in sintesi; avvisi su calendario ed esame |
| 27/11 | AI Act (II): art. 25, autorità e calendario; obblighi di provider e deployer nell'alto rischio, FRIA e DPIA |
| 30/11 | AI Act (III): correzione di Banca Aurora; cybersicurezza (art. 15, presunzioni di conformità); incidenti gravi (art. 73), termini, regimi di settore, dovere di allarme del deployer |
| 04/12 | Lab 6: AI Act e GDPR (caso Talent Assistant), individuale; correzione dell'esercizio TalentScore |
| 07/12 | Correzione del Lab 6; DORA: resilienza operativa digitale, governance e rischio ICT, test, terze parti e fornitori critici, incidenti gravi e tre scadenze |
| 11/12 | Lab 7: DORA e GDPR (caso Banca Aurora, esercitazione a 10 inject), a gruppi; soluzioni il 14/12 |
| 14/12 | Correzione del Lab 7; protezione dei dati sul luogo di lavoro (Statuto dei lavoratori, casi Selectra e Myndoor) |

Il capitolo NIS2 integra le due lezioni (13/11 e 16/11) e le slide NIS2 ufficiali, compreso il caso del disservizio Microsoft 365 e la tassonomia ACN degli incidenti (IS-1…IS-4); il capitolo CSA è rivisto
sulle slide ufficiali e include il caso dell'ospedale. Il capitolo AI Act segue le slide delle lezioni 1, 2 e 3 (testo
modificato dal Reg. 2026/1744) e le lezioni del 23/11, del 27/11 e del 30/11: regime dell'alto rischio (obblighi di
provider e deployer, FRIA), cybersicurezza (art. 15) e incidenti gravi (art. 73), con l'esercizio TalentScore per il
laboratorio del 4/12. Il capitolo DORA segue le slide e la lezione del 7/12 (incidente grave, soglie di rilevanza,
scadenze 4 h/24 h, 72 h, 1 mese; clausole contrattuali; fornitori critici). Il Lab 6 (Talent Assistant) riporta la
correzione in aula e uno svolgimento dei redattori; il Lab 7 (Banca Aurora, DORA e GDPR) ha la soluzione
ufficiale presentata il 14/12, con i commenti in aula; il Lab 5 ha uno svolgimento dei redattori, in attesa della
soluzione ufficiale. Il nuovo capitolo 10 tratta i dati dei lavoratori (basi giuridiche, art. 4 e 8 dello Statuto dei
lavoratori, linee guida del Garante sulla posta, casi Selectra e Myndoor, IA al lavoro). Le slide DORA, il testo del Lab 6 e le linee guida
della Commissione sull'AI Act (definizione, pratiche vietate, bozze sull'alto rischio) sono stati confrontati con
il manuale il 16/12.

## Come compilare

Per leggere il manuale non serve compilarlo: basta il [PDF della release](#-scarica-il-pdf). Compila in locale
solo se modifichi i sorgenti.

**In locale (macOS):**

```sh
brew install --cask mactex-no-gui            # una volta (~5 GB; chiede la password)
eval "$(/usr/libexec/path_helper)"           # oppure riapri il terminale
cd manuale && latexmk                        # PDF in manuale/build/main.pdf
```

`latexmkrc` imposta pdfLaTeX e la cartella `build/`, che è esclusa da git. Alternativa leggera senza installare
MacTeX: `brew install tectonic`, poi `cd manuale && tectonic -X compile main.tex --outdir build` (scarica i
pacchetti al primo avvio). Come editor vanno bene VS Code con
l'estensione *LaTeX Workshop* oppure TeXShop. Su Linux si usa TeX Live (`texlive-full`), su Windows MiKTeX.

**Su Overleaf:** crea uno zip della cartella `manuale/`, poi *New Project → Upload Project*. Il documento principale
è `main.tex`.

## Pipeline di lavoro

Il manuale nasce dalle registrazioni delle lezioni:

```
registrazione → audio ottimizzato per ASR → trascrizione (Whisper) → bozza LaTeX → revisione → commit
```

1. **Audio:** si estrae dal video l'audio in FLAC mono a 16 kHz, con filtro passa-alto, riduzione del rumore e
   normalizzazione (ffmpeg).
2. **Trascrizione:** si usa Whisper `large-v3-turbo` (mlx-whisper, in locale su Apple Silicon). Si correggono i loop
   del modello, si tolgono i riempitivi e le parti non utili (pause, prove microfono).
3. **Diario:** per ogni lezione si scrive una voce `lezioni/AAAA-MM-GG.tex` dalla trascrizione, confrontata con le
   slide. Numeri, date e articoli si prendono **sempre** dalle slide o dai testi normativi, perché la trascrizione su
   questi punti è inaffidabile.
4. **Manuale, laboratori, ripasso, quiz:** si aggiornano i capitoli per norma partendo da diario, slide e materiale.
   Ciò che non viene dal corso va nei riquadri `integrazione`.
5. **Controllo:** il documento deve compilare senza errori né riferimenti indefiniti. Si rilegge, poi si fa commit e
   push.
   Dopo il push controlla che l'Action *Manuale PDF* sia verde: il PDF nella release si aggiorna da solo.

**Registrazioni, audio, trascrizioni, slide e materiale del docente non sono e non saranno nel repository**, per
il diritto d'autore dell'ateneo e del docente. Restano solo sul computer di chi cura la pipeline. Il `.gitignore`
lascia entrare solo i sorgenti `.tex`.

## Come contribuire

- Correzioni e aggiunte sono benvenute: crea un branch (`git checkout -b fix/gdpr-art6`), fai le modifiche, compila,
  apri una pull request. Per una segnalazione rapida basta una *issue*. Il PDF della release si rigenera solo dopo
  il merge su `main`.
- **Nuova lezione:** copia `lezioni/_template.tex` in `lezioni/AAAA-MM-GG.tex` e aggiungi
  `\input{lezioni/AAAA-MM-GG}` in `main.tex`, in ordine cronologico.
- Scrivi in italiano. Sintassi LaTeX: `art.~33`, virgolette ``` ``…'' ```.
- Segnala sempre la fonte. Ciò che non viene da lezioni o slide va in `integrazione`, i dubbi in `verifica`.
- Non caricare slide, PDF del corso, registrazioni o trascrizioni. Non scrivere nomi di altri studenti né voti.
