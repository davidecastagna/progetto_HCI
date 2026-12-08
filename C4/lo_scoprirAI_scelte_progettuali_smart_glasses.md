# Lo scoprirAI – Scelte progettuali del prototipo mid-fidelity

**Dispositivo:** smart glasses con interfaccia in realtà aumentata (AR).  
**Obiettivo:** favorire una fruizione attiva, personale e condivisa delle opere, senza sostituire l'osservazione diretta con una spiegazione continua dell'AI.

## 1. Organizzazione dei contenuti e layout

- **Informazioni sovrapposte all'ambiente reale:** l'opera rimane al centro del campo visivo; i contenuti digitali sono prevalentemente distribuiti ai margini per non disturbare.
- **Layout ricorrente:** evitare il più possibile di cambiare l'ordine e il posto dei pulsanti per non confondere.
- **Analisi progressiva:** dall'osservazione a crudo, con didascalia minima, si passa volontariamente all'esplorazione, agli spunti e ai contenuti più approfonditi.
- **Tre livelli di lettura:** organizzati in una mappa spaziale di hotspot associati all'opera, anziché in un menu tradizionale, come suggerito nella co-progettazione.

## 2. Navigazione e flussi


- **Lasciare spazio all'utente** il comando «Inizia a esplorare» lascia il tempo di analizzare senza essere disturbati, poi rende disponibili «Esplora i livelli», «Rompi il ghiaccio» e «Impressione a caldo», offrendo diversi punti di ingresso.
- **Navigazione libera:** accesso ai livelli tramite hotspot, passaggio al livello successivo e ritorno alla mappa; «Torna a osservare» riduce nuovamente l'interfaccia.
- **Overlay di Figma:** dialoghi, fonti, aiuto e stati vocali si aprono sopra il contesto della visita, con possibilità di chiusura o ritorno al percorso.

**Flusso sintetico** (con diramazioni facoltative):

```text
Percorso AR → Osservazione a crudo → Esplorazione
  ├─ Rompi il ghiaccio → Spunti e domande
  ├─ Mappa dei livelli ↔ Approfondimenti ↔ Dialogo AI
  └─ Impressione a caldo → Salvataggio nel Diario
                         ↓
       Contributo personale → Confronto con altre visioni
                         ↓
          Ritorno all'opera / Tappa successiva
```

## 3. Meccanismi di interazione e coerenza

- **Interazione multimodale:** lo sguardo mette a fuoco l'elemento, il pizzico tra pollice e indice conferma la selezione, la voce consente domande e risposte libere. I chip permettono anche interazioni silenziose.
- **Componenti riutilizzati:** pulsanti e chip arrotondati, icone accompagnate da etichette testuali, pannelli scuri e accenti azzurri mantengono coerenza tra le schermate. Il contorno azzurro segnala il focus o la selezione, secondo il contesto.
- **Feedback e controllo:** stati di attesa, ascolto ed elaborazione, conferme di salvataggio, pausa/ripresa dell'assistente e disattivazione dell'audio. Il microfono viene attivato esplicitamente ed è distinto dall'audio dell'AI.
- **Recupero dagli errori:** in caso di mancato riconoscimento vocale si può riprovare, utilizzare i chip silenziosi o annullare. È previsto anche un caso di domanda fuori dal dominio dell'assistente.

## 4. Struttura dei dialoghi e ruolo dell'AI

- **Iniziativa mista:** l'AI propone indizi e domande aperte per stimolare osservazione e riflessione; l'utente può rispondere, scegliere uno spunto o avviare autonomamente un dialogo.
- **Audio e sottotitoli:** la fascia inferiore accompagna la narrazione senza occupare il centro dell'opera; il dialogo libero mostra lateralmente l'ultimo scambio, con possibilità di proseguire, salvare nel Diario o tornare al quadro.
- **Pluralità e trasparenza:** doppie letture e interpretazioni alternative contrastano la presentazione di un'unica visione. Le etichette distinguono gli «Spunti AI» dalle «Informazioni documentate», con schede delle fonti consultabili.

## 5. Dimensione personale e sociale

- **Diario personale:** salvataggio, aggiunta e modifica delle impressioni e conservazione degli scambi per una fruizione successiva tramite smartphone.
- **Assenza di giudizio** prima del confronto si valorizza una lettura personale; la condivisione avviene mediante voce o due tag emotivi, con anonimato attivo di default e possibilità di annullare.
- **Confronto con gli altri:** sintesi AI e tre macrotemi riassunti dalle tracce degli altri permettono di scoprire interpretazioni diverse senza stabilire quali siano corrette; gli ulteriori contributi sono rimandati all'app smartphone.
- **Sfida di gruppo AI-free:** proposta facoltativa durante il percorso, con tre domande per esplorare autonomamente le sale e ritrovarsi per condividere le proprie scelte. Le impressioni possono poi essere salvate nel Diario.

## Nota sul livello di fedeltà

Dinamiche come la conversazione con l'agente AI, l'audio, la sincronizzazione tra smart glasses e telefono non sono elementi presenti in questo prototipo di Figma. Inoltre, le domande, le informazioni e le fonti sono a discrezione dei musei che possono scegliere di tematizzare i percorsi. Ne abbiamo quindi presentato solo un esempio di nostra inventiva che rimane assolutamente migliorabile. 
