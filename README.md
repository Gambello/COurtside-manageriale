# Courtside Manager 1.0.3 — Shot Selection

Gestionale cestistico single-player, in italiano, con giocatori fittizi. Aprire `index.html` in un browser moderno. Non richiede installazione o server applicativo.

## Novità
- Lettura del traffico in area: scarichi verso una posizione di tiro alternativa quando la penetrazione è ostruita.
- Rosa, statistiche di squadra e lega ordinabili per ruolo e cognome, medie, percentuali e attributi; direzione selezionabile. Giocatori senza statistiche in fondo all'ordinamento numerico.
- Ritmo dei possessi e probabilità di tiro ricalibrati. Nelle gare CPU le mancate realizzazioni vengono campionate separatamente per due punti, triple e liberi; il punteggio resta invariato rispetto al generatore del risultato.
- Compatibile con il formato di salvataggio precedente. Le statistiche già archiviate non vengono alterate.

## GitHub Pages
Creare un nuovo repository `courtside-manager` (pubblico per GitHub Pages gratuito), caricare `index.html` e questo README nella radice di `main`, poi Settings > Pages > Deploy from a branch > main > / (root) > Save. Il sito è statico. Per trasferire una carriera tra file locale e sito online, esportarla in JSON e importarla sul sito. I loghi remoti possono non essere disponibili; sono presenti stemmi alternativi locali. Nessun servizio a pagamento richiesto.

## Collaudo
Test Chromium: ordinamento in entrambe le direzioni, visualizzazione 540 giocatori, area congestionata, partita completa con continuità fra possessi, simulazione rapida, stagione da 1.230 partite e postseason. Confronto su 24 gare controllate per versione: 76,2 → 89,3 FGA per squadra, FG% 53,6 → 45,6, 3P% 41,2 → 38,6, punti 104,3 → 112,1. Campione non rappresentativo di ogni possibile carriera. Il motore è procedurale; non è una simulazione fisica o un sistema completo di regolamento NBA. La persistenza a lungo termine e il caricamento dei loghi ufficiali non sono stati verificati.
