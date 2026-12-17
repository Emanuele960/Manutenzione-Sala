# Manutenzione struttura

App web per la manutenzione della struttura: controlli periodici con schede da compilare dal telefono, calendario delle giornate di manutenzione, segnalazione dei guasti con foto e registro delle attività.

- **Hosting:** GitHub Pages (file statici)
- **Dati:** Firebase Firestore
- **Foto e PDF:** Firebase Storage
- **Accesso:** nome e cognome + codice numerico (uno per i volontari, uno per i gestori)

## File

| File | A cosa serve |
|---|---|
| `index.html` | L'app |
| `firebase.js` | Collegamento a Firebase |
| `firebase-config.js` | Configurazione del progetto (già compilata) |
| `firestore.rules` | Regole di sicurezza del database |
| `storage.rules` | Regole di sicurezza per foto e PDF |
| `cors.json` | Impostazione per aprire i PDF dentro l'app (passo 8) |

> **I dati non stanno su GitHub.** Il file `dati-iniziali.json` e i PDF delle schede sono in un pacchetto a parte (`dati-da-importare.zip`): **non caricarlo nel repository**, perché un repository pubblico è visibile a tutti. Tienilo sul telefono o sul computer e importalo dall'app (passo 7).

## Configurazione (una volta sola, circa 15 minuti)

### 1. Collega l'app al progetto Firebase
1. Apri la [console Firebase](https://console.firebase.google.com) e scegli il progetto.
2. ⚙ **Impostazioni progetto** → **Le tue app** → se non c'è, aggiungi un'**app web** (icona `</>`).
3. Il file `firebase-config.js` è già compilato con i dati del progetto **manutenzione-sala**: non serve fare niente.

> Questi valori non sono segreti: la sicurezza la garantiscono le regole del punto 4.

### 2. Attiva l'accesso anonimo
**Authentication** → **Metodo di accesso** → **Anonimo** → Attiva.

Poi, in **Authentication** → **Impostazioni** → **Domini autorizzati**, aggiungi il dominio di GitHub Pages, per esempio `tuonome.github.io`.

### 3. Crea database e spazio file
- **Firestore Database** → Crea database (modalità produzione; regione in Europa, per esempio `eur3`, va bene: la quota gratuita vale ovunque).
- **Storage** → Inizia. Richiede il piano **Blaze**, ma resta gratuito fino a 5 GB **solo se scegli una regione USA** (`us-central1`, `us-east1` o `us-west1`). In Europa si paga da subito.
- Consigliato: in Google Cloud → Fatturazione → **Budget e avvisi**, imposta un avviso a 1 € per ricevere una mail se qualcosa inizia a costare.

### 4. Pubblica le regole di sicurezza
- **Firestore Database** → scheda **Regole** → incolla tutto il contenuto di `firestore.rules` → **Pubblica**.
- **Storage** → scheda **Regole** → incolla tutto il contenuto di `storage.rules` → **Pubblica**.

### 5. Imposta i codici di accesso
In **Firestore Database** → **Dati**:
1. **Avvia raccolta** con ID `segreti`.
2. ID documento: `accesso`.
3. Aggiungi due campi di tipo **string**:
   - `codiceVolontari` → per esempio `482915`
   - `codiceGestori` → un codice diverso, per esempio `730264`

Usa codici di **almeno 6 cifre** e non scriverli in chat di gruppo. In seguito i gestori possono cambiarli dall'app.

### 6. Pubblica su GitHub Pages
1. Carica nel repository **solo i file di questo pacchetto** (non `dati-da-importare.zip`).
2. Repository → **Settings** → **Pages** → Source: *Deploy from a branch* → branch `main`, cartella `/ (root)`.
3. Dopo un minuto l'app è su `https://tuonome.github.io/nome-repository/`.
4. Firebase → Authentication → Impostazioni → **Domini autorizzati** → aggiungi `tuonome.github.io`.

### 7. Primo accesso e importazione dei dati
1. Estrai `dati-da-importare.zip` sul telefono o sul computer.
2. Apri l'app, scrivi nome e cognome e il **codice gestori**.
3. Vai su **Controlli** → **Importa i dati iniziali** e seleziona **insieme** `dati-iniziali.json` e i PDF.
4. L'app carica i PDF su Firebase (protetti) e li collega ai controlli giusti: 31 controlli, scheda e DC-85 della 4.4.07.
5. Vai su **Calendario** → **Proponi date** per creare le giornate dell'anno.

### 8. Aprire i PDF dentro l'app (importante, 2 minuti)
Tutti i PDF (schede, DC-85) stanno in Firebase Storage. Per vederli **dentro** l'app, con lo zoom, Storage deve permettere la lettura dalla pagina:

1. Apri [console.cloud.google.com](https://console.cloud.google.com) e scegli il progetto **manutenzione-sala**.
2. In alto a destra tocca l'icona **Cloud Shell** `>_` e aspetta che si apra il terminale.
3. Incolla queste due righe e premi Invio:

```
echo '[{"origin":["*"],"method":["GET"],"maxAgeSeconds":3600}]' > cors.json
gcloud storage buckets update gs://manutenzione-sala.firebasestorage.app --cors-file=cors.json
```

Se salti questo passo l'app funziona lo stesso, ma i PDF (compreso il DC-85 da vedere prima di iniziare) si apriranno con il pulsante "Apri nel browser" invece che dentro l'app.

## Cosa fa l'app

- **Oggi:** controlli da fare e in ritardo, prossima giornata, guasti aperti (i riquadri portano alle pagine).
- **Calendario:** giornate di manutenzione (massimo una ogni 2 mesi), schede da fare per ogni giornata secondo i trimestri del piano, mensili da fare a parte.
- **Schede:** prima di iniziare tutti i volontari devono vedere il **DC-85** (la scheda si apre solo dopo); voci OK / Non OK / N/A con foto; ogni "Non OK" apre una segnalazione.
- **Correzioni:** chi ha inviato una scheda può correggerla entro 24 ore, i gestori sempre; i gestori possono anche annullarla. Tutto resta nel Registro.
- **Guasti:** con foto prima e dopo l'intervento.

## Come funziona l'accesso

- Si entra con **nome e cognome + codice**. Il telefono resta collegato finché non si preme "Esci".
- **Codice volontari:** compilano le schede, segnalano i guasti, li segnano come sistemati e aggiungono foto.
- **Codice gestori:** possono anche modificare controlli, calendario e impostazioni, eliminare segnalazioni e gestire i codici.
- I permessi li controllano le **regole di Firebase**, non solo l'app: chi non ha il codice giusto non può né leggere né scrivere i dati.
- Profilo (in alto a destra) → **Gestisci codici e persone**: i gestori vedono chi ha accesso e possono **rimuovere** una persona, che dovrà rientrare con il codice. Se un codice circola dove non deve, cambialo.

## Note

- Le foto vengono ridotte sul telefono prima del caricamento, così occupano poco spazio.
- I link a foto e PDF funzionano solo per chi li ha: non condividerli fuori dal gruppo.
