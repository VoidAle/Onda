# Onda 0.9.0

Onda 0.9.0 fa ripartire i brani di YouTube, che non si sentivano più, e rende l'app più veloce.

**Scarica**

| Sistema | File |
| --- | --- |
| Windows 10/11 (64 bit) | **Onda-Setup.exe** |
| macOS 10.15+ (Apple Silicon e Intel) — sperimentale | **Onda-macOS.dmg** |
| Linux 64 bit — sperimentale | **Onda-Linux.deb** (Ubuntu, Debian, Mint) · **Onda-Linux.rpm** (Fedora) · **Onda-Linux.AppImage** (tutte) |

Le istruzioni per ogni sistema sono nel [README](https://github.com/VoidAle/Onda#readme). Se qualcosa non va, scrivimi su [Discord](https://discord.gg/SE4Q9gt3j).

**Se hai già Onda 0.7.0 o 0.8.0** su Windows o con l'AppImage, si aggiorna da sola quando la chiudi. Negli altri casi installa sopra la versione nuova. Libreria, statistiche e download restano.

## Correzioni

- **Brani che non partivano** («Failed to load because no supported source»): YouTube ha cambiato il modo in cui distribuisce l'audio e blocca i vecchi indirizzi dopo circa un minuto di musica. Onda ora usa un altro flusso, con la stessa qualità, e i brani si sentono dall'inizio alla fine.
- **Download da YouTube**: usano lo stesso flusso nuovo, quindi i brani si scaricano interi.
- **Dissolvenza**: un brano scelto da te parte subito a volume pieno. L'entrata graduale resta nei passaggi automatici.

## Miglioramenti

- **Salti immediati**: ogni brano viene preparato per intero, così puoi spostarti in qualsiasi punto senza attese. I due successivi in coda si preparano in anticipo. Un brano non ancora pronto può impiegare qualche secondo a partire.
- **Riascolto più rapido**: gli ultimi 80 brani ascoltati o preparati restano pronti sul computer.
- **Pagine di artisti e album** già visitate: si riaprono subito e si aggiornano in sottofondo.
- **Avvio più leggero**: la Home si prepara con calma, senza rallentare il primo brano o la prima ricerca.

Onda non è firmata digitalmente. Nessun account, nessuna registrazione, dati solo sul tuo computer. Verifica i download con `SHA256SUMS.txt`.
