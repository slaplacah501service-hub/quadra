# Tabella degli alimenti di QuadraGest (Diete e nutrizione)

QuadraGest controlla una volta al giorno `https://slaplacah501service-hub.github.io/quadra/alimenti/manifest.json`. Se trova una versione più nuova della sua, scarica il file, ne verifica l'impronta SHA-256 e aggiorna la tabella degli alimenti. Gli alimenti aggiunti dallo studio («I miei alimenti») e i piani già fatti non cambiano.

## Per pubblicare un aggiornamento
1. Rigenera il file con `crea-pacchetto.py` (cartella `quadra-lavori/diete-9.1/`) partendo dalle nuove tabelle CIQUAL (xlsx) e USDA Foundation Foods (json), con una versione nuova, per esempio `2027.1.1`:
   `python3 crea-pacchetto.py ciqual.xlsx foundation.json traduzioni 2027.1.1 alimenti-2027.1.1.json`
2. In `manifest.json` metti la nuova `versione`, la `data`, il nuovo `url` e lo `sha256` del file (su Windows: `certutil -hashfile alimenti-2027.1.1.json SHA256`).
3. Carica i due file sulle Pages, nella cartella `alimenti/`.

## Fonti
- CIQUAL 2025, ANSES (Francia), Licence Ouverte Etalab 2.0: https://ciqual.anses.fr/
- USDA FoodData Central, Foundation Foods, pubblico dominio (CC0): https://fdc.nal.usda.gov/
Nomi tradotti in italiano da QuadraGest. Gli alimenti nuovi senza traduzione nella cartella `traduzioni` restano col nome originale: aggiungi le righe `codice|nome italiano`.
