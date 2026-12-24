# 24 dicembre 2026: immagine di anteprima del Diario

- Motivo: l’articolo del 21 dicembre sul volume per seduta puntava a un file inesistente nei tag `og:image` e `twitter:image`.
- File modificato: `diario/serie-per-seduta-cosa-dice-lo-studio-2026/index.html`. Entrambi i tag ora indicano il WebP già usato come immagine principale dell’articolo. Testo, immagini visibili e URL della pagina restano invariati.
- Backup locale: `backup-pre-social-diario-20261224` (`94bddc3`).
- Controlli prima della pubblicazione: l’HTML live conteneva entrambi i percorsi errati; il vecchio URL immagine restituiva 404 e quello corretto 200 `image/webp`. Validati title e meta description; la modifica HTML tocca solo i due tag social.
- Verifica dopo il deploy: controllare entrambi i tag nel sorgente live e la risposta dell’URL immagine. Le piattaforme social possono conservare la propria anteprima in cache.
