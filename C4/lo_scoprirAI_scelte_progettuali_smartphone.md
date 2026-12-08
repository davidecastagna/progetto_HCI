# Lo scoprirAI – Scelte progettuali del prototipo mid-fidelity per smartphone

Il prototipo affianca l'esperienza museale con gli Smart Glasses, utilizzando lo smartphone per configurare la visita, consultare contenuti, conservare riflessioni personali e proseguire la scoperta culturale anche dopo la visita.

## 1. Organizzazione dei contenuti e layout

- **Struttura verticale:** schermate da 430 × 932 px, con margini e allineamenti ricorrenti. I contenuti più estesi sono organizzati in liste a scorrimento verticale.
- **Griglia a due colonne:** utilizzata per le preferenze iniziali (correnti artistiche, temi e tipologie di opere), con selezione multipla, per rendere le opzioni confrontabili e limitare lo spazio occupato.
- **Card e sezioni:** raggruppano informazioni correlate, come opere, musei e approfondimenti. Le schede delle opere seguono una struttura ricorrente: immagine, titolo, autore, informazioni contestuali e azioni disponibili.
- **Gerarchia visiva:** titoli, sottotitoli, spaziature e separatori distinguono i livelli informativi. La palette scura, con accenti azzurri per le azioni principali, rende riconoscibili i comandi e mantiene la coerenza tra schermate.

## 2. Navigazione

- **Navigazione globale:** barra inferiore ricorrente con quattro aree, identificate da icona ed etichetta:
  - **Musei / Riprendi:** scelta del museo oppure ritorno alla visita in corso.
  - **Cronologia:** opere incontrate, conversazioni, riepiloghi delle visite e contenuti salvati.
  - **Diario:** raccolta delle proprie interpretazioni, con gestione della visibilità.
  - **Impostazioni:** informazioni e gestione dell'account.
- **Navigazione locale:** frecce e comandi di ritorno permettono di risalire dalle schermate di dettaglio; i pulsanti «Opera precedente» e «Opera successiva» consentono di muoversi nel percorso.
- **Flusso principale:**

  `Caricamento → Scelta del museo → Preferenze → Percorso suggerito → Visita delle opere → Riepilogo → Continua a scoprire`

  Durante la visita, dalla scheda di ciascuna opera si accede alla conversazione con l'AI, alle fonti e alle interpretazioni degli altri visitatori. È possibile consultare le altre aree e riprendere la visita.

## 3. Meccanismi di interazione

- **Navigazione fluida e manipolazione diretta:** selezione tramite tap su card, pulsanti, checkbox e segnalibri, con aggiornamento degli stati visibili. I pulsanti principali sono enfatizzati, mentre le azioni secondarie hanno minore peso visivo.
- **Personalizzazione e controllo:** l'utente può combinare più preferenze, saltarle per seguire il percorso predefinito o modificarle prima di iniziare. La prossima opera è evidenziata rispetto alle tappe successive.
- **Interazione conversazionale multimodale:** la conversazione vocale prevista tramite Smart Glasses è rappresentata sul telefono come trascrizione contestualizzata all'opera. I turni dell'AI e dell'utente sono visivamente distinti. Le domande invitano a osservare dettagli, formulare interpretazioni e riflettere, anziché ricevere soltanto spiegazioni. La riflessione trascritta può essere salvata nel Diario.
- **Condivisione e pluralità di prospettive:** le interpretazioni degli altri visitatori sono separate dalla conversazione con l'AI. Dal Diario l'utente può gestire la visibilità delle proprie riflessioni, con conferma prima della pubblicazione.
- **Approfondimento post-visita:** «Continua a scoprire» propone risorse collegate alle opere incontrate (libri, film, audio, articoli e documentari). Due filtri combinabili, per tipologia e argomento, consentono di restringere la ricerca. Le risorse possono essere salvate o aperte alla fonte originale.

## 4. Feedback, prevenzione degli errori e coerenza

- Stati di connessione degli Smart Glasses, selezioni evidenziate, segnalibri e indicazione dell'area corrente rendono visibile lo stato del sistema.
- Dialoghi in overlay per saltare le preferenze, terminare la visita e pubblicare un'interpretazione, con possibilità di annullare.
- Avvisi per preferenze mancanti e occhiali disconnessi; in quest'ultimo caso è possibile proseguire sul telefono senza sincronizzazione vocale.
- Stati vuoti per Diario, Cronologia e contenuti salvati; messaggio di assenza di risultati e comando di azzeramento dei filtri per gli approfondimenti.
- Coerenza interna di icone, etichette, card, pulsanti e modalità di ritorno, per favorire riconoscibilità, apprendimento e controllo dell'utente.

## 5. Livello di fedeltà

Il prototipo simula i flussi tramite transizioni, variabili, condizioni e overlay di Figma. Il Museo degli Sguardi è il percorso dimostrativo effettivamente collegato; conversazioni, sincronizzazione con gli occhiali e personalizzazione sono simulate. L'obiettivo è valutare struttura, navigazione e interazione, non il funzionamento reale dell'AI o dei dispositivi.
