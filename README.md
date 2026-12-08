# Game Center CX: Arino no Chōsenjō 2 — Traduzione italiana

Patch di traduzione in italiano di **Game Center CX: Arino no Chōsenjō 2** (Nintendo DS, 2009,
indies zero / Namco Bandai), il seguito uscito solo in Giappone di *Retro Game Challenge*.

Il Re Demone dei Videogiochi Arinoh trascina di nuovo il giocatore nel passato: per tornare bisogna
superare le sue sfide, giocando accanto al piccolo Arino sulla GameCon, una console immaginaria degli
anni '80, tra riviste, libretti di istruzioni, trucchi e giochi che escono un anno dopo l'altro.

**Versione 1.1 — 8 dicembre 2026.** La patch si scarica dalla pagina [Releases](../../releases)
oppure dalla cartella [`patch`](patch).

| | | |
|---|---|---|
| ![Titolo](immagini/1-titolo.png) | ![Camera](immagini/2-camera.png) | ![Sfida del giorno](immagini/3-sfida.png) |
| ![Rivista](immagini/4-rivista.png) | ![Libretto](immagini/5-libretto.png) | ![Caposezione Detective](immagini/6-caposezione.png) |
| ![Super Demon Returns](immagini/7-super-demon-returns.png) | ![Girijan](immagini/8-girijan.png) | |

## Cosa serve

La ROM giapponese della cartuccia (codice del gioco C2GJ), 64 MB (67.108.864 byte):

| | |
|---|---|
| CRC32 | `1E9A54BD` |
| MD5 | `6AF2F2984A9AAC21C7BB5ABE9FE81877` |
| SHA-1 | `FA6292B2DA9FD75EC571D69F324078F865DDDA33` |

La ROM non è inclusa e non lo sarà mai.

## Come applicare

La patch è in formato xdelta (VCDIFF).

- **Windows**: [Delta Patcher](https://github.com/marco-calautti/DeltaPatcher) o xdelta UI.
  Si sceglie la ROM giapponese, poi il file `.xdelta`.
- **Mac e Linux**, da terminale:
  `xdelta3 -d -s "rom giapponese.nds" "patch.xdelta" "gcx2-ita.nds"`

Se la patch si rifiuta di partire, la ROM di partenza non è quella giusta: controllare il CRC32.

Il risultato, sempre 64 MB:

| | |
|---|---|
| CRC32 | `9EC8FD11` |
| MD5 | `916517BC16AD27ED79A3BEAD6C396B6D` |
| SHA-1 | `10D1AB8E5EA2012215CD43B79F8D5813C473C112` |

## Novità della versione 1.1

- Scaffale delle riviste: tradotti i sommari dei 18 numeri e la data («11/1984»).
- Tradotte le scritte di fine sfida nella camera: «SFIDA SUPERATA!» e «SFIDA ABBANDONATA...».
- Firma «Re Demone Arinoh» ridisegnata a pixel, nitida, sulla carta della sfida e nella scelta del gioco.
- Carattere piccolo: «m» e «W» ridisegnate (prima sembravano una «n» e un blocco).
- Wizman: «verga» ovunque, come nel libretto.

## Cosa è tradotto

Tutto il testo del gioco, e quasi tutta la grafica con scritte:

- **La camera di Arino**: tutti i dialoghi, i menu, gli avvisi, il negozio, le telefonate, gli appunti.
- **Le lettere di Arinoh**, l'introduzione, il finale, l'epilogo e i titoli di coda.
- **Le sfide**, le carte della sfida, le sfide del giorno con la loro guida e il calendario.
- **Le riviste** (18 numeri di Game Fan) e **i libretti di istruzioni** dei giochi, comprese copertine,
  coste, bollini e le scritte dentro le schermate dei giochi stampate nelle pagine.
- **I due giochi con molto testo**: l'avventura *Caposezione Detective* (dialoghi, menu, tastiera,
  biglietti da visita, insegne, logo) e il gioco di ruolo *Guadia Quest* (dialoghi, nomi, oggetti,
  magie, finestre, prologo).
- **Le scritte dei giochini**: Cosmic Gate, Gun Duel, Super Demon Returns, Haggleman, Kung Fu
  Invincibile, Kugure! Girijan MAX, Triotos e Triotos DX.
- Record, impostazioni, test audio, tastiera per il nome con lettere accentate.
- Caratteri nuovi con le lettere accentate.

## Cosa resta in giapponese

- I loghi del gioco e della trasmissione, e i titoli dei giochini sulle loro schermate iniziali:
  sono marchi, lasciati apposta come sono.

## Scelte di traduzione

- I nomi dei personaggi restano quelli originali (Arino, Arinoh, Tojima, Takahashi...).
- La console del gioco è la **GameCon**, la rivista è **Game Fan**.
- Arinoh scrive e parla con l'ultima sillaba in MAIUSCOLO, come nell'originale fa con le sillabe
  in katakana («Ti stavo aspettanDO»).
- Dove lo spazio sullo schermo è quello dell'originale, i nomi nei menu sono abbreviati
  («Caposezione Det. 1»); nei dialoghi sono sempre interi.
- I giochi di parole intraducibili sono adattati con battute italiane equivalenti.

## Il testo

La cartella [`testo`](testo) contiene il testo italiano così come entra nella ROM, file per file:
camera (`room.json`), lettere, sfide, riviste, libretti, Caposezione (`km.json`), Guadia Quest
(`gqs.json`), descrizioni dei giochi, record e titoli di coda.

I codici fra graffe sono comandi del gioco: `{w:..}` è una pausa, `{e}` aspetta un tasto, `{c:0}` è
il nome inserito dal giocatore, `{s:..}` cambia la velocità del testo.

## Note

- Provata in emulazione (DeSmuME): camera, introduzione, sfide del giorno, riviste, libretti,
  Caposezione, Guadia Quest, quasi tutti i giochini, finale, epilogo e titoli di coda.
  Non è ancora stata provata su una console vera né fino in fondo in una partita completa:
  le segnalazioni sono benvenute nelle [Issues](../../issues).
- Esiste anche una traduzione inglese di fan (2014), indipendente da questa.

## Crediti

(C)2026 Ita Translation: Segata Kenshiro

Opera amatoriale gratuita, non affiliata a Bandai Namco, indies zero, Fuji Television né ai titolari
dei diritti di Game Center CX.
