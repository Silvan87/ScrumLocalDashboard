# Bacheca locale per Agile Scrum
[![en](https://img.shields.io/badge/lang-en-blue.svg)](https://github.com/Silvan87/ScrumLocalDashboard/blob/master/README.md)
[![it](https://img.shields.io/badge/lang-it-green.svg)](https://github.com/Silvan87/ScrumLocalDashboard/blob/master/README.it.md)

In alternativa a piattaforme complesse, che richiedono un server, volevo una bacheca per supportare Agile Scrum in piccoli progetti personali. Volevo che fosse un semplice file html da integrare nei propri progetti, accompagnato con un file javascript contenente i dati di tutte le storie utente che si desidera creare. Proprio per la natura di questi progetti volontari che avanzano nel tempo libero, ho implementato una variante di [Agile Scrum](https://github.com/Silvan87/TaggedText/wiki/Agile-method-adopted-IT#agile-scrum) che ho chiamato [Slow Agile Scrum](https://github.com/Silvan87/TaggedText/wiki/Agile-method-adopted-IT#slow-agile-scrum), la cui differenza è che non c'è una scadenza di tempo per gli sprint e non serve stimare le storie utente. Nel link trovate una presentazione più dettgliata.

## Come usare la bacheca e le caratteristiche principali

Al momento c'è solo una versione di questa bacheca che in futuro si dovrebbe poter configurare in vari modi. I file "Software Analysis.html" e "work_items.js" vanno collocati insieme in una cartella del proprio progetto e si lavora direttamente sul browser aprendo il file html. Ecco le caratteristiche principali:
- Bacheca progettata per lavorare con 2 lingue: inglese e italiano.
- Presenta una scheda "Vision" dove descrivere l'obiettivo di medio e lungo termine del vostro progetto. Serve come una bussola per la direzione che volete seguire. Attualmente è necessario aprire manualmente il file "work_items.js" ed editare il campo "vision" con la prima stringa in italiano e la seconda in inglese.
- Tre schede sono dedicate al Done backlog, Product backlog, Sprint backlog.
- Lo smistamento nei vari backlog (registri) è automatico. Se tutte le sotto attività mostrano lo stato "fatto", allora l'elemento di lavoro apparità nella Done backlog ed essi saranno ordinati per ID (di fatto corrisponderà ad un ordine cronologico di creazione degli elementi di lavoro). Se almeno una delle sotto attività mostra uno di questi stati: in sviluppo, da revisionare, in revisione, da testare, sotto test, da rilasciare, allora comparirà nello Sprint backlog. Quindi per spostare un elemento di lavoro nello Sprint backlog, anche se in quell'istante non è iniziato lo sviluppo, ma sarà il prossimo passo nell'immediato futuro, impostate lo stato "in sviluppo". In tutti gli altri casi, l'elemento di lavoro comparirà nel Product backlog (ovvero gli stati: bozza, pronta da sviluppare, sospesa, bloccata). Negli ultimi due backlog l'ordinamento è basato prima sulla priorità e poi sull'ID.
- Potete creare nuovi elementi con una maschera di inserimento oppure premere sull'ID degli elementi esistenti per modificarli o eliminarli.
- Ciò che si crea è considerato in astratto un "elemento di lavoro" e può essere una storia utente, una richiesta di ristrutturazione del codice (refactoring), un difetto da correggere, un test da aggiungere, un'integrazione alla documentazione tecnica o un'integrazione al manuale dell'utente.
- Tutti gli elementi di lavoro hanno la stessa struttura: ID (automatico), tipo di elemento, priorità, nome del creatore dell'elemento, ruolo del creatore, titolo in italiano e in inglese, descrizione estesa in italiano e in inglese, data di creazione, data di inizio dello sviluppo o presa in carico, data di fine (completamento di tutte le sotto attività). C'è anche una check list (lista di controllo) molto importante perché separa ed elenca tutte le specifiche attività che serve portare a termine per concludere ciascun elemento di lavoro.
- Ogni elemento di lavoro ha due campi automatici e nascosti, l'ora UTC di quando è stato creato e dell'ultima modifica ricevuta, servono in futuro se si volesse combinare più versioni della stessa bacheca provenienti da diversi autori ed avere in automatico tutti gli elementi di lavoro al loro stato più aggiornato.
- Ogni elemento della check list va creato con un titolo in italiano e in inglese, si inserisce il nome dell'assegnatario, il suo ruolo e lo stato della sotto attività.
- La priorità può essere alta, media o bassa.
- Creatori e assegnatari possono avere i seguenti ruoli: committente (o Product Owner o qualsiasi istanza che tramite feedback arriva dagli utenti finali), analista, sviluppatore, tester.
- Lo stato delle sotto attività può essere: bozza, pronta da sviluppare, in sviluppo, da revisionare, in revisione, da testare, sotto test, da rilasciare, fatto, sospesa, bloccata.
- I dati restano nella memoria volatile, non viene utilizzata la cache permanente del browser, quindi se create o modificate qualcosa, vicino alla voce "Scarica i dati" comparirà un triangolo di avvertimento che vi ricorda di dover salvare i dati per non perderli. Cliccando su questa voce verrà avviato un download contenente tutti i dati vecchi e nuovi e dovrete salvare questo file "work_items.js" sovrascrivendo quello vecchio nella stessa cartella del file html aperto. Il triangolo di avvertimento sparirà e, se aggiornate la pagina o riaprite il file dopo aver chiuso il browser, troverete tutti i dati aggiornati e permanenti.
- Attenzione, per ragioni di sicurezza il browser non comunica alla pagina se avete annullato il salvataggio di "work_items.js" e il triangolo di avvertimento sparirà comunque (perché si suppone che avrete fatto 'salva' e non 'annulla'), in tal caso, dovete ripetere il salvataggio, oppure aggiornando la pagina o riaprendo il file perderete i progeressi inseriti.

## Caratteristiche secondarie

- La bacheca è responsiva anche se verosimilmente verrà usata solo su schermi grandi.
- Quando si crea un nuovo elemento, la data di creazione viene compilata automaticamente con la data di oggi.
- I campi data di inizio e di fine, mostrano un pulsante laterale 'OGGI', che se premuto inserisce nel rispettivo campo la data di oggi.
- Se il creatore e/o l'assegnatario sono unici tra tutti i dati in bacheca, viene automaticamente inserito.
- Quando si seleziona il ruolo del creatore, prima del titolo, verrà automaticamente aggiunta l'etichetta "Come creatore di contenuti," o "Come sviluppatore," ecc., così che potrete scrivere direttamente la richiesta o l'obiettivo dell'elemento di lavoro saltando il classico inizio del titolo di una storia utente. L'etichetta sarà subito visibile ricordandovi che non dovete fare questa aggiunta.
- La lingua di default viene presa dalla lingua del browser, se la lingua del browser non è italiana, allora viene impostato l'inglese. Cliccando sulla bandierina sopra il menu a schede, potete impostare la lingua desiderata.
- Scrivendo una descrizione estesa si possono mettere due ritorni a capo e questi verranno interpretati come una separazione tra paragrafi del testo. Il codice html inserito viene interpretato, ma si consiglia di usarlo al minimo, giusto per qualche stile semplice o un elenco.

## Personalizzare la bacheca

Al momento la personalizzazione deve essere fatta manualmente intervenendo sul codice della pagina html, in particolare negli script JavaScript inclusi al suo interno. In futuro potrebbe essere utile avere uno script python che a seconda delle richieste sulla lingua, i tipi di elementi di lavoro, le priorità, gli stati, ecc., genera una versione personalizzata e pronta di questa bacheca.

## Idee per sviluppi futuri

- La classificazione delle storie utente in epiche è stata tralasciata perché per piccoli progetti è poco utile, ma si potrebbe aggiungere.
- Il nome del creatore o dell'assegnatario, oltre ad essere precompilato se è unico, andrebbe suggerito tra tutti quelli attualmente esistenti, con la possibilità di scrivere uno nuovo ovviamente.
- Selezionando lo stato "sospeso" o "bloccato" si dovrebbe poter inserire una nota che spieghi il motivo dell'impedimento. Attualmente si può modificare la descrizione estesa e aggiungere lì informazioni utili sugli attuali problemi correnti.
- Un campo per la stima dei punti delle storie utente potrebbe tornare utile e andrebbe reso disponibile (comunque facoltativo).
- Quando una check list viene scritta, si possono aggiungere ed eliminare sotto attività, ma non si possono ordinare, servono due pulsanti per spostare su e già le sotto attività nella check list.
- Lo stato delle sotto attività si può modificare modificando l'intero elemento di lavoro, sarebbe comodo poter cliccare su di esso e cambiarlo velocemente.
- La descrizione estesa accetta e interpreta il codice html, ma andrebbe limitato a pochi elementi sicuri (essendo un file locale non ci sono rischi, però si potrebbe pasticciare l'interfaccia grafica degli elementi di lavoro in bacheca). Inoltre, anziché una semplice area di testo, si potrebbe fornire qualche comando per gli stili in html più semplici e raccomandabili.
- Una nuova scheda Kanban sarebbe utile per selezionare un singolo assegnatario e vedere tutte le sotto attività a suo carico non ancora completate. A seconda degli stati delle sotto attività verrebbero automaticamente incolonnate nel loro percorso di avanzamento.
