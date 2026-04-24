# ✨ Grimorio Simulativo

> Un gestore di grimori basato su browser per un gioco di ruolo personalizzato online. Costruito come strumento personale per simulare la memorizzazione degli incantesimi, l'armonizzazione delle sfere, la pianificazione dei reagenti e i preset del grimorio  tutto senza backend.

**Creato:** 2 Novembre 2025  
**Stack tecnologico:** Vanilla HTML · CSS · JavaScript (ES6+) · JSON · localStorage  
**Online su:** [zeth.altervista.org/grimorio](https://zeth.altervista.org/grimorio)

---

## Panoramica

Questo progetto risolve un problema molto concreto: gestire il grimorio di un mago in un gioco con vincoli rigidi imposti dalle regole. Il gioco definisce:

- Un limite massimo di **120 punti memoria** (ogni incantesimo consuma un costo fisso)
- Un **livello di potere** (8 / 10 / 12) derivato dalla combinazione delle sfere magiche selezionate
- Un **sistema di opposizione** tra sfere (es. Fuoco ↔ Acqua) che penalizza le combinazioni incompatibili
- **Requisiti di reagenti** per-incantesimo da procurarsi prima di una sessione

Invece di tracciare tutto questo manualmente, questo strumento automatizza ogni calcolo in tempo reale, mostra lo stato corrente del grimorio e permette di salvare, caricare, rinominare, importare ed esportare configurazioni del grimorio (preset).

---

## Architettura

L'intera applicazione risiede in un singolo file `index.html`. Si tratta di un vincolo deliberato dato l'ambiente di hosting (un server statico condiviso), e dimostra la capacità di produrre un prodotto pulito e manutenibile senza l'impalcatura di un framework.

```
index.html
├── <style>          Tutto il CSS (proprietà custom, layout, animazioni, responsive)
├── <body>           Struttura HTML (layout a due colonne, modali, toast di notifica)
└── <script>         Tutta la logica applicativa
    ├── Costanti     OPPOSITIONS, SPHERE_COLORS, MUST_HAVE, OFFENSIVE_SPELLS, MAX_MEMORY
    ├── Stato        DATA[], spells[], selected[], presets{}
    ├── Bootstrap    caricaIncantesimi() → fetch JSON → init()
    ├── Rendering    renderSpellList(), renderSelectedList(), renderPresetsList(), renderSphereCount(), renderReagentSummary()
    ├── Logica       addSpellToGrimoire(), removeSpellFromGrimoire(), computePowerLevel(), calcolaLivelloPotere()
    ├── Persistenza  savePresetsToStorage(), loadPresets(), savePreset(), loadPreset()
    ├── I/O          exportPresetsToFile(), importPresetsFromFile(), exportSinglePreset()
    └── Helper UI    showNotification(), showConfirm(), showMessage(), showPromptCustom(), escapeHtml()

incantesimi.json     Database incantesimi (array di oggetti con nome, sfera, memorizzazione, studia, reagenti)
```

Il flusso di dati è strettamente unidirezionale:

```
Fetch JSON → DATA[] → spells[] (copia di lavoro)
                           ↓
          interazione utente → selected[] mutato
                           ↓
                       updateUI() → re-render di tutti i componenti dipendenti
```

`selected[]` è l'unica fonte di verità. Ogni pannello (lista grimorio, barra memoria, livello potere, distribuzione sfere, riepilogo reagenti) viene derivato da essa ad ogni chiamata di `updateUI()`, nessuna cache, nessun aggiornamento parziale.

---

## Decisioni di Design Principali

### 1. Architettura a file singolo, zero dipendenze
Nessuno step di build, nessun npm, nessun framework. L'hosting è un semplice server statico senza Node.js. Il compromesso è che il file è lungo (~1480 righe), ma è completamente verificabile e portabile. Qualsiasi sviluppatore può aprirlo e comprendere l'intero sistema senza clonare un repository.

### 2. Dati degli incantesimi esternalizzati in JSON
`incantesimi.json` viene caricato a runtime tramite fetch anziché essere hardcoded nello script. Questo significa che il database degli incantesimi può essere aggiornato indipendentemente dalla logica applicativa. Il fetch è avvolto in un corretto blocco `try/catch/finally`, in modo critico, `init()` viene eseguito nel blocco `finally` così l'interfaccia si inizializza sempre anche se la chiamata di rete fallisce (degradazione elegante con lista incantesimi vuota).

### 3. Livello di potere come calcolo derivato, non stato memorizzato
`computePowerLevel()` viene chiamata ad ogni `updateUI()`. Il livello di potere non viene mai memorizzato in `selected[]`, viene sempre ricalcolato dall'insieme delle sfere attive. Questo elimina un'intera classe di bug da stato obsoleto. La funzione `calcolaLivelloPotere()` codifica esplicitamente tutte le regole di gioco:
- 0 sfere → `"—"`
- 1 sfera, o 2 sfere di cui una è Arcana → `12` (+20% effetto)
- 2+ sfere con qualsiasi coppia opposta → `8` (−20% effetto)
- Tutto il resto → `10` (base)

### 4. Priorità reagenti tramite accumulazione pesata
I reagenti vengono aggregati da tutti gli incantesimi selezionati in una mappa piatta `{ nomeReagente: { qty, offensive } }`. Gli incantesimi offensivi applicano un moltiplicatore `×3` alle quantità dei propri reagenti per riflettere le priorità in sessioni di combattimento. La mappa risultante viene ordinata per quantità totale decrescente e suddivisa in etichette di priorità:
- `qty >= 7` → Alta 🔴
- `qty >= 4` → Media 🟠
- `< 4` → Bassa ⚪
- `offensive === true` → Massima 🔷 (sovrascrive tutte le altre etichette)

L'array `OFFENSIVE_SPELLS` è una allowlist hardcoded, una scelta deliberata rispetto a un campo JSON, poiché lo stato offensivo è una regola di gioco, non una proprietà dell'incantesimo.

### 5. Polimorfismo del formato reagenti
Il campo reagenti nel JSON supporta tre formati:
- Una stringa con prefisso di quantità: `"2 Scaglia di Drago"`
- Una stringa semplice (quantità predefinita 1): `"Occhio di tritone"`
- Un oggetto: `{ "nome": "Scaglia di Drago", "quantita": 2 }`

Il parser gestisce tutti e tre con un singolo blocco. Questa era una decisione di design difensiva per accomodare le inconsistenze nei dati reali del JSON senza dover normalizzare il file sorgente.

### 6. localStorage per la persistenza offline
Tutti i preset vengono memorizzati sotto la chiave `grimorio_presets` in `localStorage`. I preset memorizzano solo i **nomi** degli incantesimi (non gli oggetti incantesimo completi), quindi se il JSON viene aggiornato, il caricamento di un preset reidrata gli incantesimi dai dati correnti. Questo previene dati di preset obsoleti mantenendo un impatto minimo sullo storage.

### 7. Modale riutilizzato per tre pattern UX distinti
Un singolo `<div id="modal">` gestisce i dialoghi di conferma, i messaggi informativi e gli input prompt personalizzati. Il modale viene riconfigurato a runtime da `showConfirm()`, `showMessage()` e `showPromptCustom()`. Questo evita di duplicare la struttura DOM, ma richiede un attento cleanup dello stato (es. ripristino di `okBtn.textContent` e `cancelBtn.style.display` dopo un messaggio informativo).

---

## Guida alla Lettura del Codice

Per uno sviluppatore che si avvicina a questa codebase per la prima volta:

1. **Inizia da `caricaIncantesimi()`**, questo è il punto di ingresso dell'applicazione (`window.onload`). Esegue il fetch del JSON, chiama `buildSphereFilter()` e `attachListeners()`, poi prosegue con `init()`.

2. **Comprendi il modello di stato**, tre variabili mutabili guidano tutto:
   - `DATA[]`, immutabile dopo il caricamento; catalogo completo degli incantesimi
   - `selected[]`, contenuto corrente del grimorio; mutato da aggiungi/rimuovi/carica
   - `presets{}`, configurazioni persistenti; sincronizzate con localStorage ad ogni scrittura

3. **Segui `updateUI()`**, chiamata dopo ogni cambio di stato, orchestra tutti i render in ordine: lista selezionati → riepilogo reagenti → barra memoria → livello potere → stato pulsante salva → distribuzione sfere.

4. **Leggi `calcolaLivelloPotere()`**, la funzione con più regole di gioco. La matrice di opposizione `OPPOSITIONS` è una rappresentazione a lista di adiacenza. Per `n >= 3` sfere, la funzione esegue un controllo a coppie O(n²), accettabile dato che un mago può realisticamente avere al massimo 10–15 sfere distinte.

5. **Esamina `renderReagentSummary()`**, la funzione di render più complessa. Presta attenzione a come il flag `isOffensive` cortocircuita la suddivisione in priorità.

---

## Guida alla Modifica

### Aggiungere nuovi incantesimi
Modifica `incantesimi.json`. Ogni voce deve seguire questo schema:

```json
{
  "nome": "Palla di Fuoco",
  "sfera": "Fuoco",
  "memorizzazione": 10,
  "studia": "Lancia una sfera di fuoco sul bersaglio.",
  "reagenti": ["2 Zolfo", "1 Ala di Pipistrello"]
}
```

### Aggiungere una nuova sfera magica
1. Aggiungi la sfera e le sue opposizioni all'oggetto `OPPOSITIONS`.
2. Aggiungi un colore esadecimale a `SPHERE_COLORS`.
3. La funzione `buildSphereFilter()` la rileverà automaticamente dai dati JSON.

### Cambiare il limite massimo di memoria
Modifica la costante `MAX_MEMORY` in cima allo script. L'interfaccia è guidata interamente da questo valore.

### Contrassegnare un incantesimo come offensivo
Aggiungi il suo `nome` all'array `OFFENSIVE_SPELLS`. Questo attiva il moltiplicatore ×3 sui reagenti e l'etichetta di priorità "Massima".

### Aggiungere una voce alla lista curata "Più Utilizzati"
Aggiungi il `nome` dell'incantesimo all'array `MUST_HAVE`. Apparirà sotto il filtro "⭐ Più utilizzati".

---

## Debug e Risoluzione dei Problemi

### "Gli incantesimi non si caricano" alla prima apertura
Il JSON viene caricato da un URL assoluto (`zeth.altervista.org`). Se eseguito localmente, questo fallirà a causa del CORS. Soluzione: servi `incantesimi.json` localmente e aggiorna l'URL del fetch, oppure usa un percorso relativo se servito dallo stesso origin.

### Il preset si carica con meno incantesimi del previsto
`loadPreset()` risolve i nomi degli incantesimi rispetto all'attuale `spells[]`. Se un incantesimo è stato rinominato o rimosso dal JSON dopo che il preset era stato salvato, la ricerca lo salta silenziosamente. Questo è un comportamento accettabile per la migrazione dei dati, ma non viene mostrato alcun avviso all'utente. Una correzione futura potrebbe confrontare `p.incantesimi.length` con `newSelected.length` e notificare l'utente.

### La barra di memoria mostra un overflow (> 120) ma il salvataggio è comunque bloccato
Il pulsante salva viene disabilitato quando `totalMemoryUsed() > MAX_MEMORY`. La barra può visualmente superare il 100% (usa `Math.min(100, pct)` per la larghezza visiva, quindi si blocca al massimo), ma diventa rossa per segnalare lo stato di overflow. Non è possibile aggiungere incantesimi una volta raggiunto il limite, il controllo in `addSpellToGrimoire()` lo impedisce.

### Perdita di stato del modale
Se `showMessage()` viene chiamata e l'utente la chiude, `cancelBtn.style.display` viene ripristinato in un callback `setTimeout`. Se un secondo modale viene aperto prima che la transizione da 300ms sia completata, il pulsante annulla potrebbe rimanere nascosto. Una correzione più robusta ripristinerebbe tutto lo stato del modale incondizionatamente all'inizio di ogni funzione `show*`, anziché nel callback di chiusura.

### Superficie XSS in `showMessage()`
`showMessage()` imposta `innerHTML` direttamente con il contenuto `sp.studia` proveniente dal JSON. Se il JSON venisse manomesso, questo potrebbe eseguire HTML arbitrario. `showConfirm()` usa `textContent` ed è sicura. La superficie di attacco è bassa (JSON self-hosted), ma un passaggio di sanitizzazione sui campi `studia` sarebbe la correzione corretta.

---

## Limitazioni e Miglioramenti Futuri

| Area | Stato attuale | Miglioramento |
|---|---|---|
| **Sorgente dati** | JSON remoto singolo, nessun versioning | Aggiungere un campo versione al JSON; avvertire in caso di mismatch preset/dati |
| **Duplicati incantesimi** | Bloccati dalla ricerca per nome | Il modello attuale assume che i nomi siano chiavi uniche  un campo UUID sarebbe più robusto |
| **UX mobile** | Responsive ma non ottimizzato per il touch | Swipe per rimuovere gli incantesimi selezionati; target di tocco più grandi |
| **Avviso incantesimi mancanti** | Skip silenzioso al caricamento preset | Mostrare un diff degli incantesimi mancanti quando si carica un preset obsoleto |
| **Stato modale** | Modale singolo condiviso con cleanup manuale | Un corretto stack modale o un componente dialog leggero |
| **Formato reagenti** | Parser polimorfico gestisce 3 formati | Normalizzare il JSON a un solo formato per ridurre la complessità del parser |
| **Nessun ordinamento incantesimi** | L'ordine della lista rispecchia il JSON | Permettere l'ordinamento per nome, sfera o costo memoria |
| **Quota localStorage** | Nessuna gestione di `QuotaExceededError` | Avvolgere `localStorage.setItem` in try/catch con messaggio visibile all'utente |
| **Supporto offline** | Fallisce silenziosamente se il fetch JSON fallisce | Includere il JSON inline o usare un Service Worker per il vero supporto offline |

---

*Costruito con cura per un mondo di gioco. 2 Novembre 2025.*
