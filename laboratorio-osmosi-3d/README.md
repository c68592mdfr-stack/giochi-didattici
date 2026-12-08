# IL LABORATORIO MAGICO DELL’OSMOSI

Simulatore didattico tridimensionale per la scuola secondaria di primo grado.

## Avvio

Aprire il gioco da un server HTTP/HTTPS, non facendo doppio clic su index.html: i moduli JavaScript richiedono un’origine web. Nessuna installazione o registrazione è richiesta agli alunni. Three.js e le 24 tracce MP3 italiane sono incluse nel progetto; durante il gioco non vengono interrogati servizi vocali esterni.

Anteprima sul Mac di sviluppo: http://127.0.0.1:8765/laboratorio-osmosi-3d/

## Attività e comandi

- Aceto: trascinare l’uovo nel recipiente illuminato, accelerare 48 ore virtuali, osservare bollicine e dissoluzione del guscio.
- Acqua: osservare l’aumento del volume e il movimento netto dell’acqua verso l’interno.
- Sciroppo concentrato: osservare il restringimento e il movimento netto verso l’esterno.
- Microscopio: confrontare pochi soluti esterni, concentrazioni uguali (cursore al centro), molti soluti esterni.

Il pulsante principale offre un’alternativa al trascinamento. Trascinare lo sfondo per ruotare; usare due dita, rotella o pulsanti per lo zoom. Le frecce della tastiera regolano il cursore. Riascolto, pausa, quattro stelle, risposte con tre opzioni e tentativi illimitati. Nessun dato personale, cookie applicativo, tracciamento o salvataggio dei risultati degli alunni.

## Modello scientifico

L’aceto reagisce con il carbonato di calcio del guscio, producendo bollicine di anidride carbonica. La dissoluzione del guscio non è osmosi. Nell’esperimento reale l’osmosi può avvenire anche durante il bagno nell’aceto: qui le fasi sono separate per chiarezza didattica.

La membrana dell’uovo è rappresentata con una rete fibrosa schematica, non con un doppio strato di membrana cellulare. L’acqua si muove in entrambe le direzioni; cambia il flusso netto. Le particelle non sono in scala. Quantità, tempi, volumi e velocità sono illustrativi e non costituiscono previsioni quantitative. Il volume relativo usa come riferimento l’uovo iniziale senza guscio (100%).

Fonti didattiche consultate:
- https://www.nsta.org/science-scope/science-scope-february-2020/learning-seeing-osmosis
- https://www.mrsec.psu.edu/education-outreach/public/nano-activities-kids/cells/osmosis-eggs

## Componenti

Three.js r170, OrbitControls e RoomEnvironment: licenza MIT in vendor/THREE-LICENSE.txt.
Modelli e ambiente creati proceduralmente in JavaScript. Voce sintetica italiana femminile Elsa, generata in MP3; testi in audio/trascrizioni.json. Il lettore usa file audio locali, non speechSynthesis del dispositivo.

## Stato della consegna

Progetto salvato nel checkout di c68592mdfr-stack/giochi-didattici, nella sola cartella laboratorio-osmosi-3d. Nessuna pubblicazione remota effettuata. È richiesta l’approvazione dell’anteprima prima del rilascio, come indicato dalla committente. Consultare COLLAUDO.md per distinguere controlli completati e limiti.
