# Pubblicazione su GitHub Pages — Be-Development App

Dominio: `https://bedevelopment-app.github.io/`

## Regole fondamentali prima del caricamento

1. **NON cancellare `/app-ads.txt`** già presente nel repository GitHub (necessario per AdMob).
2. **Lascia intatto `/privacy-policy.html`** già presente nel repository GitHub: è il link ufficiale usato da **Be-PULSE** (`com.aistudio.ritmo.vrkahu`) e da Google Play Console.
3. Carica i file generati in `dist/` **senza** eliminare `app-ads.txt` e `privacy-policy.html`.

## Struttura modulare per future app

Per aggiungere una nuova app (es. `1000-idee`):

1. Duplica la cartella `template-app/` rinominandola con lo slug della nuova app (es. `1000-idee/`).
2. Aggiorna `[NOME APP]`, `[PACKAGE_ID]` e `[DATA AGGIORNAMENTO]` in:
   - `/1000-idee/privacy-policy.html`
   - `/1000-idee/data-deletion.html`
3. Aggiungi la scheda dell'app in `src/data/siteContent.ts` con i percorsi `/1000-idee/privacy-policy.html` e `/1000-idee/data-deletion.html`.

## Contatti

Email ufficiale: `bedevelopment.app@gmail.com`
