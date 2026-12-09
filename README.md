# Quiz Annuale 3/5 · Tre Quinti Trekking Team

Quiz live per la cena sociale di fine anno. I soci giocano dal telefono, la regia lancia una domanda alla volta e vede le statistiche in diretta. Più rispondi veloce, più punti fai. Alla fine c'è il podio e ognuno può scaricare la sua Story 1080x1920.

- **Sito**: GitHub Pages (`index.html`, un solo file)
- **Sincronizzazione live**: Firebase Realtime Database (piano gratuito Spark) con accesso anonimo
- **Domande e risultati**: Google Sheet tramite Apps Script (facoltativo)

Link utili
- Soci: `https://mbbflash.github.io/app-quiz-annuale-3-5/`
- Regia: `https://mbbflash.github.io/app-quiz-annuale-3-5/?admin=1`

## 1. Firebase

1. Su [console.firebase.google.com](https://console.firebase.google.com) crea un progetto (Analytics non serve).
2. **Build > Authentication > Inizia > Metodo di accesso**: attiva **Anonimo**.
   In **Impostazioni > Domini autorizzati** aggiungi `mbbflash.github.io`.
3. **Build > Realtime Database > Crea database**, località `europe-west1`, avvio in **modalità bloccata**.
4. Scheda **Regole**: incolla il contenuto di `database.rules.json` e pubblica.
5. Scheda **Dati**: alla radice aggiungi la chiave `adminPin` con il PIN della regia come **stringa** (meglio una frase che 4 cifre). Questo valore non è leggibile dai telefoni.
6. **Impostazioni progetto > Le tue app > Web (</>)**: registra l'app e copia l'oggetto `firebaseConfig` in `index.html`, costante `FIREBASE_CONFIG`.

Come funziona la sicurezza
- Ogni telefono entra con un ID anonimo; un socio può scrivere solo il proprio profilo, la propria meta 2027 e una sola risposta per domanda.
- Fase di gioco, domande e reset sono scrivibili solo dalla regia. La regia si sblocca scrivendo il PIN in `admins/<id>`: le regole accettano la scrittura solo se coincide con `adminPin`.
- Il PIN non compare nel codice pubblico. Per revocare tutte le regie basta cambiare `adminPin`.

## 2. Google Sheet (facoltativo)

1. Apri il foglio, **Estensioni > Apps Script**, incolla `apps-script/Code.gs` e salva.
2. In cima allo script, nella riga `var PIN = 'CAMBIAMI';`, sostituisci CAMBIAMI con lo **stesso PIN** usato su Firebase. Solo lì, e solo nell'editor Apps Script (non su GitHub).
3. Esegui la funzione `setup` e autorizza. Crea le schede Domande (con le 10 domande originali più 3 proposte dal gruppo da verificare) e Risultati.
4. **Distribuisci > Nuova distribuzione > App web**, esegui come "Me", accesso "Chiunque". Copia l'URL che finisce con `/exec` in `index.html`, costante `SHEETS_API_URL`.

In regia compaiono i pulsanti "Carica dal foglio", "Salva nel foglio" (domande) e "Salva su Google Sheet" (classifica e mete 2027).

## 3. Prima della serata

- Apri il link regia, inserisci il PIN: la prima volta la regia crea la stanza.
- Controlla le domande (scheda Gestione Domande) e fai una prova con 2 o 3 telefoni.
- A fine prova usa "Nuova Partita / Reset".

Senza `FIREBASE_CONFIG` l'app funziona in modalità locale (utile solo per provare su un dispositivo).
