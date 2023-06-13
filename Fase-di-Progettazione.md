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

![springMVC](https://github.com/Testing-Game-SAD-2023/T23-G7/assets/134618934/c9edbba8-f715-4cec-9417-56a69a7fc44d)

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


## Sequence Diagram: Progettazione
Il team ha lavorato al raffinamento dei sequence diagram di analisi seguendo il pattern architetturale MVC ed introducendo vari scenari alternativi.

### Sequence Diagram: Registration

![Sequence_Detail_Registration](https://github.com/Testing-Game-SAD-2023/T23-G7/assets/134618934/5101f200-98cf-4db4-9dbe-3edc865905e2)
![Sequence_Detail_Confirmation](https://github.com/Testing-Game-SAD-2023/T23-G7/assets/134618934/7c1dc9f9-b7d0-45a4-bf20-de5450211e32)


In figura , viene riportato il sequence diagram del caso d’uso "Registration". Lo studente inserisce le proprie informazioni e clicca il pulsante di
registrazione sulla pagina di registrazione fornita da una View; viene inviata
una richiesta di registrazione al Controller, il quale, avvierà le operazioni
di registrazione dello studente tramite il Model. Quest’ultimo, effettua una
verifica sulla base dati, per controllare se lo studente non sia già registrato
all’applicazione. Se lo studente è già registrato, gli verrà mostrata una pagina di errore, altrimenti, i dati dello studente saranno salvati sulla base dati.
Il Model contiene tutti i servizi offerti ai Controller per l’accesso ai dati e
le funzionalità di gestione della loro persistenza. In particolare, dal Model,
verrà richiesto il servizio di invio di conferma email per validare l’email dello
studente. In attesa di validazione della propria email, lo studente verrà indirizzato sulla pagina di login. Tramite URL, lo studente confermerà la propria
email e il Controller darà il permesso di abilitazione alla registrazione. A quel
punto, il Model abiliterà lo studente e salverà l’abilitazione sulla base dati. A
registrazione completata, lo studente verrà indirizzato sulla pagina di login.

### Sequence Diagram: Login

![Sequence_Detail_Login](https://github.com/Testing-Game-SAD-2023/T23-G7/assets/134618934/ed49f3b3-8ef7-4c8a-9bb1-ac241433ae3c)


In figura viene riportato il sequence diagram del caso d’uso "Login". Lo studente registrato, inserisce la propria email e la password e preme
il bottone di login che è visibile sulla pagina Login fornita dalla View. Al
Controller arriva una richiesta di autenticazione, quindi, si avvierà la verifica dell’autenticazione. In particolare, tramite Model si ricercherà se l’email
dello studente è presente all’interno della base dati. Se lo studente non è registrato, oppure, se le credenziali inserite non sono associate a nessuno studente
abilitato nella base dati, quest’ultimo verrà indirizzato su pagina di login che
mostrerà una notifica di errore di credenziali non valide. Se la verifica va
a buon fine, verrà creata una sessione per quale lo studente risulta essere
autenticato e gli verrà mostrata la dashboard contenente le funzionalità di
gioco e lo storico delle partite giocate.

### Sequence Diagram: Change Password

![Sequence_Detail_ChangePassword](https://github.com/Testing-Game-SAD-2023/T23-G7/assets/134618934/3f171d63-a0e0-4052-ae85-998f9c671879)


In figura viene riportato il sequence diagram del caso d’uso "Change
Password". Lo studente registrato, inserisce l’email su una pagina dedicata
alla verifica dell’email; una volta premuto il bottone "Send Email", attende una email contenente un URL che consentirà di avviare la procedura di
cambio password. Una volta che lo studente ha inserito la propria email, la
richiesta di cambio password arriva al Controller, il quale, avvierà l’operazione di cambio password. Tramite Model, si controlla se lo studente che
intende cambiare la propria password, sia uno studente già registrato all’applicazione. Se lo studente non è registrato, visualizzerà una notifica di errore
e verrà indirizzato sulla pagina di login. Viceversa, se lo studente è registrato, gli verrà inviata tramite il servizio MailService, una email contenente
un URL. Nell’attesa, lo studente visualizzerà la pagina di login. Lo studente
tramite URL, verrà indirizzato ad una pagina fornita dalla View dedicata al
cambio password, in cui inserirà la nuova password che intende salvare. La
View, mediante il click originato sul pulsante di "Reset Password", inoltrerà
al Controller, una richiesta di update della password. Il Controller avvierà
le operazioni di aggiornamento mediante il Model. La password verrà aggiornata e salvata sul database; infine, lo studente verrà indirizzato sulla pagina
login.

## Package Diagram

![Package_diagram](https://github.com/Testing-Game-SAD-2023/T23-G7/assets/134618934/f8b2d3e8-eb36-4ce5-8ae0-fa454a5f22e8)

Il package diagram mostra l’organizzazione e le dipendenze tra i package
in un sistema o un’applicazione software. Fornisce una panoramica su come
i diversi package nel sistema siano raggruppati e interagiscano tra loro. Il
package diagram in figura, dettaglia come i moduli sono stati ripartiti
all’interno del progetto rispettando il pattern MVC.

