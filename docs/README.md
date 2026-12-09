# Lo scoprir.AI — sito di presentazione

Sito statico responsive in italiano, pronto per GitHub Pages. Nessun framework, build, account, API o dipendenza da CDN. HTML, CSS, JavaScript e immagini locali. La navigazione di base e i link ai prototipi funzionano anche senza JavaScript.

## Pubblicazione su GitHub Pages

1. Crea un repository GitHub (oppure usa quello del progetto).
2. Carica **il contenuto di questa cartella** nella radice del repository: `index.html` deve essere direttamente nella radice, insieme a `styles.css`, `script.js`, `.nojekyll` e `assets/`. Non caricare soltanto lo ZIP.
3. In **Settings → Pages → Build and deployment**, seleziona **Deploy from a branch**.
4. Seleziona il branch contenente i file (per esempio `main`) e la cartella **/(root)**, quindi **Save**.
5. Attendi il completamento della pubblicazione e apri l’indirizzo indicato da GitHub Pages.

Se il repository contiene già altro materiale, puoi mettere tutti questi file in `/docs` e scegliere `/docs` come origine. I percorsi relativi funzionano anche sotto il nome del repository. Non serve impostare un dominio personalizzato.

Istruzioni verificate il 9 dicembre 2026 sulla [documentazione ufficiale GitHub Pages](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site).

## Anteprima locale

Apri `index.html` nel browser oppure esegui, da questa cartella:

```sh
python3 -m http.server 8000
```

Visita `http://localhost:8000`. Nessuna installazione npm necessaria.

## Struttura

- `index.html`: contenuti, link Figma, struttura accessibile e metadati.
- `styles.css`: palette, layout responsive, stampa e preferenza di movimento ridotto.
- `script.js`: menu mobile e schede Prima / Durante / Dopo, con controllo da tastiera.
- `assets/smart-glasses.png`: esportazione del frame Figma `8:2` del prototipo AR.
- `assets/companion-app.png`: esportazione del frame Figma `1:272` dell’app.
- `assets/favicon.svg`: segno grafico creato per il sito, non un logo ufficiale preesistente.
- `SOURCES.md`: provenienza dei contenuti, associazione dei file e limiti della verifica.
- `.nojekyll`: indica la consegna statica senza elaborazione Jekyll.

## Prototipi e accesso

Le associazioni e i punti di ingresso sono stati letti nei file Figma originali, senza modificarli:

| Dispositivo | File | Punto iniziale |
| --- | --- | --- |
| Smart Glasses | `XTvnH75GYL8fDiINEDzIyg` | `2:2`, «01 · Percorso ad hoc», flusso «Identità e sogni» |
| Companion App | `LgR1OcAHLG9xW91OzbNgWY` | `1:33`, «01 · Caricamento», flusso «Lo scoprir.AI · Visita al museo 1» |

- [Apri Smart Glasses](https://www.figma.com/proto/XTvnH75GYL8fDiINEDzIyg?node-id=2-2&starting-point-node-id=2%3A2&scaling=scale-down)
- [Apri Companion App](https://www.figma.com/proto/LgR1OcAHLG9xW91OzbNgWY?node-id=1-33&starting-point-node-id=1%3A33&scaling=scale-down)

**Da controllare prima di condividere il sito:** i permessi di accesso dei due prototipi. Entrambi gli URL sono stati aperti e visualizzati correttamente anche nel browser della sessione: scelta del museo per l’app e ingresso al percorso AR per gli occhiali. Questo controllo non equivale a una verifica in una finestra privata. Prova entrambi i link in una finestra privata; se occorre, abilita in Figma la visualizzazione del prototipo tramite link. Non sono stati cambiati i permessi dei file.

Non sono stati aggiunti nomi di team, persone, contatti, affiliazioni o risultati quantitativi non presenti nelle fonti. I nomi visibili nella schermata dell’app appartengono ai contenuti dimostrativi del prototipo: non sono membri del team o testimonianze.

## Modifiche semplici

- Colori: variabili all’inizio di `styles.css`.
- Testi e URL: modifica `index.html`; gli URL sono link HTML ordinari e funzionano senza JavaScript.
- Schermate: sostituisci i due PNG e aggiorna, se necessario, dimensioni e testi alternativi in HTML.
- Anteprima social: i metadati base sono presenti. Dopo aver conosciuto l’URL pubblico definitivo puoi aggiungere `og:url`, canonical e un `og:image` con URL assoluto.

## Interazione e accessibilità

Menu con stato espanso e chiusura con Escape, link per saltare al contenuto, focus visibile, schede ARIA navigabili con frecce sinistra/destra e Home/End, accordion nativi e testi alternativi. Senza JavaScript tutte le fasi restano leggibili. Le immagini sono anteprime: i controlli al loro interno si usano aprendo i prototipi Figma.

## Ambito della consegna

Il sito è una presentazione del progetto, non un’implementazione dell’AI o della sincronizzazione. I prototipi originali e i file in `sources/` sono rimasti invariati. Non è stato creato un nuovo file Figma perché il sito è stato sviluppato direttamente in HTML/CSS/JS. Nessuna pubblicazione remota è stata eseguita.
