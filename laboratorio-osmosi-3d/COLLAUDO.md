# COLLAUDO E STATO DEL PROGETTO

## Funzionalità verificate nell’anteprima Chromium

- Rendering WebGL 2 reale con Three.js r170, ambiente, robot, trasparenze, luci e ombre.
- Trascinamento dell’uovo dal piatto al recipiente dell’aceto.
- Percorso completo delle quattro missioni fino alle quattro stelle.
- Dissoluzione del guscio da 100% a 0% in 48 ore virtuali, bollicine animate.
- Crescita nell’acqua fino a volume relativo 173%; restringimento nello sciroppo fino a 47%. Valori dichiarati simulati.
- Microscopio 3D e confronto delle tre condizioni: meno soluti, più soluti, concentrazioni uguali.
- Risposta errata, nuovo tentativo, risposta corretta e avanzamento senza penalità.
- Traccia MP3 effettivamente in riproduzione: currentTime in avanzamento, durata 1,872 secondi, nessun errore del lettore; pulsante riascolto attivato.
- Presenza di tutte le 24 tracce MP3, nessuna mancante o vuota.
- Impaginazione osservata a 1024×768 e 768×1024; corretta l’inquadratura stretta. Il controllo verticale non sostituisce una prova su tablet fisico.

## Safari

Verificati avvio JavaScript, creazione del contesto WebGL 2, rendering effettivo del laboratorio (61.450 triangoli), pulsante di ingresso e passaggio all’istruzione di immersione.

Corretto il primo rendering: viene disegnato subito anche se Safari apre la pagina in background. Le animazioni restano intenzionalmente sospese quando document.hidden è true.

Limite del collaudo: lo strumento mantiene Safari in background. Non sono certificati fluidità, trascinamento completo e riproduzione audio su Safari in primo piano. Non sono stati provati iPad o tablet Android fisici. È necessaria una breve prova sul dispositivo di destinazione prima dell’uso in classe.

## Correzioni finali

- Allineate tracce MP3 e riferimenti del lettore.
- Aggiunta l’identificazione delle bollicine come anidride carbonica.
- Equilibrio al valore centrale del cursore; confronto delle tre condizioni.
- Eliminata la sovrapposizione dell’aiuto alla legenda del microscopio.
- Annullata la voce ritardata del cursore quando si apre una domanda o si cambia missione.
- Impedita la chiusura con Esc della domanda che avrebbe lasciato la missione bloccata.
- Ripristinata l’etichetta della guida quando si ripete una missione.
- Rimossa la schermata tecnica temporanea di diagnosi.

## Pubblicazione

Non pubblicato. Gli altri due giochi del repository e Super Giuseppe non sono stati modificati. L’approvazione dell’anteprima è ancora necessaria.
