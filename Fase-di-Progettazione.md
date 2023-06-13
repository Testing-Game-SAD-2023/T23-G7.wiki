# Fase di Progettazione
Il seguente capitolo specifica la fase di progettazione che è stata eseguita
dal team, partendo dai diagrammi di analisi. La documentazione di progettazione fornirà una descrizione dettagliata della progettazione del sistema,
compresi i requisiti, le scelte architetturali, la struttura dei componenti, i
flussi di dati e le interazioni tra le parti del sistema.
## Pattern Architetturale MVC
Il **modello MVC (Model-View-Controller)** è un pattern architetturale ampiamente utilizzato nel processo di sviluppo del software. Suddivide il si-
stema in tre componenti principali: Model, View e Controller. Il Pattern
architetturale MVC separa in modo chiaro la logica di business dai dettagli dell’interfaccia utente. Ciò consente una maggiore modularità, facilità di
manutenzione e riutilizzo del codice. Inoltre, permette lo sviluppo parallelo
di diverse componenti, poiché ognuna ha una responsabilità specifica.
### Spring MVC
**Spring MVC** è un framework utilizzato per realizzare applicazioni web
basate sul modello MVC. Il framework Web MVC di Spring, è guidato dalle
request, progettato attorno a un Servlet centrale che invia le richieste ai
controller e offre alte funzionalità che facilitano lo sviluppo di applicazioni
Web. In figura  viene mostrato il flusso di elaborazione delle richieste di
Spring Web MVC **DispatcherServlet**.
I vantaggi principali nell’utilizzo di Spring MVC sono stati:
• Separazione dei compiti: adattamento al pattern architetturale MVC
che consente di separare le diverse responsabilità dell’applicazione.
• Ampia flessibilità: eterogeneità nella scelta degli strumenti e delle
tecnologie da utilizzare nell’applicazione; facile integrazione con altri
framework e librerie.
• Gestione delle richieste e delle risposte: fornisce un sistema di
gestione delle richieste e delle risposte che consente di mappare richieste
HTTP a metodi specifici del controller utilizzando annotazioni come
@RequestMapping.


