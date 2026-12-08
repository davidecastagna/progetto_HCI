
## Visione e Obiettivo del Progetto

Il progetto si concentra su una fetta specifica della cultura: **le visite museali**. L'obiettivo è "svecchiare" l'esperienza senza snaturarla, rispondendo ai bisogni emersi durante la fase di needfinding. I visitatori, in particolare i più giovani, non sono disinteressati alla cultura, ma necessitano di essere ascoltati, accompagnati e coinvolti attivamente.

La soluzione proposta è una **guida museale interattiva basata sull'Intelligenza Artificiale**, concepita come un facilitatore dell'esperienza culturale e dell'interazione umana.

## Target di Riferimento e Bisogni

Il progetto è stato sviluppato sulla base di bisogni specifici raccolti tramite interviste e focus group (coinvolgendo sia utenti target che esperti di dominio):

- **Coinvolgimento:** Ricerca di un approccio emotivo, sensoriale e di apprendimento attivo.
    
- **Personalizzazione:** Desiderio di un percorso di visita su misura, tematizzato in base ai propri interessi.
    
- **Confronto Umano:** Necessità di incentivare il dialogo e il lavoro di gruppo, piuttosto che un'esperienza puramente solitaria.
    
- **Supporto Post-Visita:** Volontà di approfondire quanto visto, anche una volta usciti dal museo.

**Persone Target:** principalmente giovani intorno ai 20 - 25 anni.

## L'Esperienza Utente: I Task Principali

Il sistema è progettato per supportare tre livelli di interazione, mappati in task specifici:

1. **Task Semplice (Analisi dell'Opera):** L'AI non fornisce risposte preconfezionate, ma stimola la curiosità ponendo domande e indizi. Invita il visitatore a osservare i dettagli, formulare interpretazioni personali e approfondire la biografia dell'autore o gli aneddoti sulla realizzazione.
    
2. **Task Moderata (Personalizzazione della Visita):** L'utente può definire i propri interessi (periodi storici, tipologie di opere) all'inizio della visita. Il sistema genera un percorso personalizzato e, al termine, suggerisce approfondimenti multimodali (libri, film, podcast) legati alle opere viste.
    
3. **Task Complessa (Confronto delle Interpretazioni):** L'utente può elaborare la propria visione di un'opera e condividerla in modo anonimo o protetto. Il sistema permette di leggere le interpretazioni di altri visitatori, stimolando un confronto costruttivo e facoltativo.

## Ambiente d'Uso e Vincoli di Progettazione

L'ambiente d'uso primario è lo spazio museale fisico, un contesto che richiede attenzione e rispetto per l'arte.

- **Requisiti di Design:** Lo strumento deve essere tascabile, non ingombrante, personale e trasportabile per tutto il museo. Deve lasciare spazio alle opere, senza rubare la scena, e permettere una conversazione comoda e facile (perlopiù usando interazioni rapide come l'input vocale).
    
- **Scelta della Modalità:** In questo prototipo abbiamo deciso di implementare un approccio ibrido: smart glasses come interfaccia principale, telefono come utilità/interfaccia di fallback. Usando gli smart glasses si ottiene un'esperienza molto più immersiva, il telefono serve più per gestione setting/account ma anche a garantire sia il supporto post-visita (utilizzando la cronologia opere e il diario personale) e una semplice interfaccia secondaria, nel caso non si avessero gli occhiali.

## >> NAVIGAZIONE DEL PROTOTIPO <<

**Lo scoprir.AI è un prototipo interattivo di visita museale in realtà aumentata**, pensato per favorire l’osservazione personale e il dialogo sulle opere, senza imporre un’unica interpretazione.

### Feature Implementate
(Smart Glasses)
- **Osservare liberamente l’opera**, in silenzio, senza interruzioni.
- **spiegazione dell'opera**: da una semplice introduzione ad una analisi multilivello.
- **Esprimere una prima impressione**, confermarla e successivamente modificarla o integrarla.
- **dialogo con AI**, con domande, risposte e inviti a tornare a osservare il quadro.
- **Diario** dove salvi quello che vuoi, visibile dallo smartphone.
- **Lasciare una propria interpretazione**.
- **Vari strumenti per il confronto**: breve sintesi e vari macrotemi per ogni opera, con la possibilità di interagire e confrontarsi con le opinioni degli altri utenti.
- **Accessibilità:** pausa AI, silenziamento, torna indietro.
- **Scoperta personale:** indizi visivi, domande di approfondimento e collegamenti a fonti esterne.
- **Comandi**, una breve spiegazione delle funzioni disponibili
(solo per testing)
- **simulazione di stati di errore:** vari test esterni (menù in giallo) per controllare il comportamento del prototipo in situazioni inaspettate.
(smartphone)
- **ampie funzionalità di personalizzazione visita**
- **guida tascabile**, puoi seguire l'itinerario dal telefono, con informazioni sul quadro attuale.
- **diario personale**, dove si possono vedere le cose che hai salvato.
- **utilità**: setting, gestione account.
- **dialogo con AI**
- **collegamento alle fonti**
- **visualizzazione commenti**, per confrontare la propria opinione con quelle altrui.

### Limitazioni
- **Le interazioni vocali, AI e con altri utenti sono simulate**
- **Per ora, il prototipo da smartphone è diviso da quello degli smart glasses**
- **Le informazioni, le opere, le tematiche e le domande di analisi restano ovviamente a discrezione del museo quindi ne abbiamo presentato solo un esempio, indubbiamente migliorabile**
- **Le interazioni vocali, AI e con altri utenti in Figma sono simulate** (la skill Gemini opzionale permette di testare lo stile conversazionale dell'AI separatamente, ma non è collegata al prototipo Figma, vedere in fondo al documento).


### Istruzioni pratiche per la valutazione

Poiché il sistema è ibrido e i due prototipi Figma (Smartphone e Smart Glasses) sono attualmente separati, si consiglia di testarli seguendo questo ordine:

1. **Pre-visita (Prototipo Smartphone – Task 2):** configura i tuoi interessi e il percorso personalizzato prima di iniziare la visita.
2. **Durante la visita (Prototipo Smart Glasses – Task 1 e Task 3):** esplora le opere e i diversi tipi di analisi, prova il dialogo con l'AI, la condivisione della tua interpretazione e il confronto con gli altri visitatori.
3. **Post-visita (Prototipo Smartphone – Task 2):** consulta il Diario personale per rivedere le opere, gli scambi salvati e gli approfondimenti consigliati.

**Come interagire in Figma:**
- **Smart Glasses:** il clic del mouse simula lo sguardo combinato al gesto del pizzico che sarebbe la modalità di selezione degli smart glasses. I pulsanti vocali aprono pop-up di simulazione pre-impostati (abbiamo cercato di includere anche i casi di errore selezionabili dal menù in giallo).
- **Smartphone:** navigazione classica tramite clic sui controlli dell'interfaccia.

### Prototipo conversazionale AI (extra opzionale)

Oltre ai dialoghi pre-impostati presenti in Figma, è disponibile una mini-skill Gemini dedicata (**Guidamico**) che formalizza il tono, i 3 livelli adattivi e i vincoli tematici dell'assistente. Il valutatore può usarla facoltativamente per testare dal vivo la qualità delle risposte libere e la gestione delle domande fuori tema, indicando il nome dell'opera osservata (es. *"Sto guardando Gli amanti di Magritte"*).