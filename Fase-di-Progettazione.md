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

![springMVC](https://github.com/Testing-Game-SAD-2023/T23-G7/assets/134618934/c9edbba8-f715-4cec-9417-56a69a7fc44d)

## Sequence Diagram: Progettazione
Il team ha lavorato al raffinamento dei sequence diagram di analisi seguendo il pattern architetturale MVC ed introducendo vari scenari alternativi.

### Sequence Diagram: Registration

![Sequence_HighLevel_Registration](https://github.com/Testing-Game-SAD-2023/T23-G7/assets/134618934/1b1cda84-f5d2-439c-8c16-d322c3ee3899)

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

![Sequence_HighLevel_Login](https://github.com/Testing-Game-SAD-2023/T23-G7/assets/134618934/0266d984-63ee-4d5c-8cf5-1591dba355e9)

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

![Sequence_HighLevel_ChangePassword](https://github.com/Testing-Game-SAD-2023/T23-G7/assets/134618934/71832f69-f822-494b-9e57-fa6e2438ab61)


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

Il package diagram mostra l’organizzazione e le dipendenze tra i package
in un sistema o un’applicazione software. In particolare, esso fornisce una
panoramica sul raggruppamento dei diversi package nel sistema e sulle loro
interazioni. Il package diagram in figura, mostra come i moduli sono
stati ripartiti all’interno del progetto rispettando il pattern MVC.

![Package_diagram (1)](https://github.com/Testing-Game-SAD-2023/T23-G7/assets/134618934/cd333549-8f44-4264-967e-8599acc42629)

Nel caso specifico, le View sono contenute nel package "Resources", che
contiene tutte le User Interfaces con le quali lo studente registrato/non regi-
strato interagisce. In definitiva, tale pattern permette una separazione netta
tra i componenti di controllo, presentazione e gestione dei dati. In riferimento
alla figura, si distinguono quattro pattern differenti:

• **Model**: Nel contesto del pattern MVC il model si occupa di effettuare
le operazioni sui dati tramite i servizi che offre ai Controller. In questo
caso, il package Model include diversi componenti correlati al Model:
1.  _Servizi_ (_Services_): Gestiscono i dati, le operazioni richieste dai
Controller e si occupano della comunicazione con altre componenti del sistema. In particolare, tali servizi forniscono funzionalità
specifiche per l’applicazione, come ad esempio la gestione degli
studenti, la gestione dei servizi di mail ecc..
2.  _DTO_ (_Data Transfer Objects_): I DTO sono oggetti utilizzati per
trasferire dati tra le diverse componenti dell’applicazione. Servono come contenitori per le informazioni necessarie durante la
comunicazione tra il Model, la View e il Controller.
3. _DAO_ (_Data Access Objects_): I DAO sono responsabili dell’accesso
ai dati persistenti, come ad esempio un database. Questi oggetti
forniscono metodi per recuperare, salvare, aggiornare o eliminare
dati dallo storage persistente. Nel nostro progetto, i DAO presenti nel package "model" consentono al Model di interagire con il
database o altre fonti di dati per effettuare operazioni di lettura
o scrittura.

• **Controller**: Il suo compito principale è quello di ricevere le richieste dell’utente provenienti dalla View, elaborarle e prendere le decisioni adeguate per soddisfare tali richieste. In particolare, si occupa di
coordinare il flusso dei dati tra il Model e la View. Quando l’utente
interagisce con l’interfaccia utente, ad esempio inviando un modulo o
cliccando su un pulsante, la View cattura questa azione e la comunica
al Controller. Il Controller, che analizza la richiesta, determina quale
operazione deve essere eseguita sul Model, infatti, una volta che il Controller ha elaborato la richiesta, comunica con il Model per ottenere o
aggiornare i dati necessari.

• **View**: Nel contesto del pattern MVC, la View rappresenta la componente responsabile della presentazione dell’interfaccia utente e della
visualizzazione dei dati provenienti dal Model. La sua funzione principale è quella di mostrare le informazioni in un formato comprensibile
e interattivo. Tipicamente, la View si occupa di rendere visibili gli elementi dell’interfaccia utente, come pulsanti, caselle di testo, tabelle e
grafici, consentendo all’utente di interagire con essi. Per questo motivo,
essa può essere implementata utilizzando tecnologie come HTML, CSS
e JavaScript per creare pagine web.

• **Utility**: Il package "Utility" è stato aggiunto per fornire funzioni di
utilità all’interno dell’applicazione, in particolare per la configurazione
di aspetti di sicurezza e di definizione di eventuali errori che si possono
presentare.

## WebApp Class Diagram

![ClassDiagram_Detail](https://github.com/Testing-Game-SAD-2023/T23-G7/assets/134618934/5901bbff-1f4d-451f-a85c-973d90093707)

Il diagramma in figura mostra, insieme ai Package relativi al Modello
MVC, il package "Utility", il quale contiene le classi di utilità relative alla
gestione delle eccezioni e alla sicurezza dell’intera applicazione offrendo vari
servizi, tra cui quelli di crittografia (per la password utente). In particolare,
questo package verrà utilizzato da Model in accordo con le dipendenze d’uso
in figura. Di seguito, si analizza nel dettaglio ognuno dei package,
evidenziando la relazione d’uso con gli altri.
### View
All’interno della View, sono presenti le diverse pagine con cui lo studente
può interagire mentre naviga nella nostra WebApp. Tali pagine sono caratterizzate da diversi elementi come bottoni, text field. Sono state utilizzate diverse UI per le varie finestre di navigazione in cui, ad ogni bottone, è associato
un handler specifico per la gestione dei click su di esso. In particolare:

• _Registration Page_: La pagina di registrazione presenta un Form in
cui lo studente inserisce tutti i dati personali, la propria mail e la password con cui intende registrarsi al sito. È presente un bottone "Register" che, una volta cliccato, permette di avviare il processo di registrazione al sistema. In più è presente anche un collegamento "Annulla"
che permette di annullare l’operazione di registrazione e tornare alla
schermata principale di login. 

• _Login Page_: La pagina di login presenta due "text field" adibiti all’in-
serimento rispettivamente della mail e della password. In particolare è
presente: un tasto Login che, una volta cliccato, avvia il processo di au-
tenticazione per mostrare la dashboard personale dello studente; un link
"Forgot Password", che permette di essere reindirizzati alla pagina di
cambio password; un link "create new Account" che permette di essere
reindirizzati alla pagina di registrazione di cui sopra. 

• _Dashboard Page_ : Questa pagina rappresenta il "profilo" dello studente
nel quale esso può visualizzare la propria mail, il punteggio accumulato nel gioco e due bottoni che permettono rispettivamente di unirsi
ad un nuovo gioco o visualizzare lo storico delle partite. Infine, è presente anche un collegamento "logout" che permette allo studente di
disconnettersi dal sistema.

• _ChangePassword Page_: La pagina di cambio password prevede inizialmente un text field nel quale lo studente inserisce la propria mail per
il recupero password e un bottone "Send Mail" che avvia la procedura
di invio mail contenente il link per il cambio password. 

• _ChangePasswordProcess Page_: Questa pagina viene mostrata in risposta ad un click sul link di cambio password. In particolare, essa è
formata da due text field adibiti all’inserimento della password e alla
sua conferma. Infine, è presente un bottone "Reset" che provvede ad
avviare la procedura di aggiornamento della password sulla base dati.

### Controller
Il controller viene chiamato in causa dalla View. Per semplificare le chiamate e rendere indipendente la gestione di ogni caso d’uso nel package Controller, sono stati inseriti diversi controller ognuno dei quali adibito ad una
specifica funzione. In questo modo, quindi, è stato ridotto l’accoppiamento
tra le varie classi. In particolare, le classi deputate al ruolo di controller sono
le seguenti:

• **RegistrationController** intercetta le richieste di tipo GET e POST
sulla pagina di registrazione dello studente. In particolare, la GET
restituisce il Form adibito alla registrazione mentre la POST richiama il
servizio di registratione dello stesso sulla base dati e gestendo eventuali
errori;

• **LoginSpringController** Intercetta richieste di tipo POST, ed è implementato direttamente in Spring Security. Verifica l’autenticità dello
studente che sta effettuando il login;

• **ConfirmationController** acquisisce mediante URL il confirmationToken inviato allo studente tramite email ed effettua una ricerca sul
database dello studente con quel token e lo abilita,in caso di token
errato, restituisce errore;

• **ChangePasswordController** restituisce il Form per l’immissione della mail alla quale inviare il token per il cambio password. Dopodiché
il controller effettua una ricerca sul database dello studente con quella
mail e, in caso di successo, restituisce la schermata di login, inviando una email con il passwordToken, che servirà a generare una view
in cui immettere la nuova password; mentre in caso di ricerca fallita,
restituisce errore;

• **ChangePasswordProcessController** viene attivato da una GET sulla pagina changePasswordProcess. Acquisice il passwordToken presente
nell’URL e fornisce il form per poter cambiare la password dello studente. Il token serve a identificare univocamente lo studente che ha
effettuato la richiesta del cambio password, inviata tramite POST;

• **DashboardController** restituisce la View del profilo dello studente
una volta effettuato il login;

• **LogoutController** che si occupa di disconnettere lo studente dal sistema all’atto della pressione sul link "logout";

### Model
Il package Model, come accennato in precedenza, contiene al suo interno
tre tipi di package: Service, DTO e DAO.
Service Il package Service contiene le classi che forniscono i servizi principali che vengono utilizzati dai controller. Come mostra la figura mostrata in precedenza, i controller utilizzano questi servizi che, a loro volta, utilizzano i package DTO,
DAO e utils. In particolare:

• **RegistrationService**, consente di gestire l’operazione di salvataggio
sulla base dati dello studente che sta effettuando la registrazione.

• **ChangePasswordService**, consente di gestire l’operazione iniziale di
cambio password attraverso l’invio di una mail contenente un link per
il cambio password all’indirizzo di posta inserito nell’apposito form.
Nel caso in cui la mail inserita non sia presente nel database o non sia
valida,restituisce una schermata di errore.

• **AuthService**, consente di gestire l’autenticazione dello studente e fornire attraverso un’apposita funzione l’ID dello studente autenticato.

Le rispettive interfacce dei servizi presentati implementano le rispettive interfacce contenute all’interno del rispettivo package "Interfaces". Un ulteriore
package presente all’interno del Service è il package "utils" che contiene le
seguenti classi:

• **FindInfoService** contiene tutti metodi CRUD per l’accesso al database.

• **StudentDetailsService** permette di caricare lo studente dalla base
dati a partire dalla sua mail utilizzando gli appositi metodi messi a
disposizione dallo StudentDAO.

• **ConfirmationService** permette di gestire ed effettuare la conferma
dell’account attraverso l’apposita funzione che riceve in ingresso il token
per la conferma della registrazione.

• **UtilityService** permette di gestire l’abilitazione dello studente quando
egli clicca sul link di verifica account ricevuto tramite mail;

• **EmailService** permette di gestire l’invio della mail ad uno specifico
account allegando al suo interno un link specifico a seconda che questo
servizio venga chiamato per la conferma della registrazione o per il
cambio password.

DTO Il package DTO contiene le classi adibite al trasferimento dei dati ai
moduli dell’applicazione. In particolare:

• _Role_: classe che consente di creare, gestire e utilizzare i ruoli all’interno
del sistema.

• _Student_: classe che consente di gestire e passare le informazioni dello
studente tra le classi dell’applicazione.

• _StudentDetails_: classe che contiene diversi metodi che permettono di
mappare i livelli di autorità dello studente, ritornare/settare l’ID dello
studente.
DAO Il package DAO contiene le classi adibite alla persistenza dei dati, ovvero l’accesso al database e il trasferimento delle informazioni alle classi DTO
in particolare dello studente. Nel nostro caso, Spring Data MongoDB mette
a disposizione delle classi che implementano automaticamente le operazioni
sulla base dati. Per fare ciò bisogna creare delle interfacce che ereditano le
classi native di MongoDB. In particolare:

• IRoleDAO classe che gestisce l’accesso alle informazioni dei ruoli contenute nella base dati.

• IStudentDAO classe che gestisce l’accesso alle informazioni degli studenti contenute nella base dati.

### Utility

Il package utiliy è stato introdotto per contenere le classi relative alla
gestione delle eccezioni e alla configurazione della sicurezza. In particolare
sono stati definiti ulteriori due package: "config" ed "exceptions". Per quanto
riguarda il package "config":

• **SecurityConfig **implementa le impostazioni di sicurezza attraverso il
metodo FilterChain che permette di filtrare le richieste e gli accessi
a specifici indirizzi in base alle autorizzazioni messe a disposizione da
SpringSecurity. Inoltre implementa anche la logica per gestire il login
e il logout.
Per quanto riguarda il package "exceptions":

• **ConfirmationTokenNotFoundException** è un’eccezione lanciata quando il token di conferma non viene trovato.

• **StudentAlreadyRegisteredException** è un’eccezione lanciata quando uno studente già registrato con quella specifica mail cerca di registrarsi nuovamente.

• **PasswordTokenNotFoundException** è un’eccezione lanciata quando il token relativo al cambio password non viene trovato all’interno
della base dati.

• **StudentNotEnabledException** è un’eccezione lanciata quando uno
studente, che non ha provveduto a confermare la propria mail, tenta di
accedere al sistema mediante login.

• **StudentNotFoundException** è un’eccezione lanciata quando lo studente non viene trovato all’interno della base dati.


## Class Diagram con dipendenze di ciascun Controller

Si riportano nei seguenti sottocapitoli le dipendenze di ciascun Controller
verso ciascuna classe.

### RegistrationController

![RegistrationController Class Diagram](https://github.com/Testing-Game-SAD-2023/T23-G7/assets/134618934/0515c109-7866-4eaf-9757-6448b3cbf3ff)

### ConfirmationController

![ConfirmationController Class Diagram](https://github.com/Testing-Game-SAD-2023/T23-G7/assets/134618934/d3038421-84bb-4b63-b2e8-e26b54e2ed92)

### LoginController

![LoginController Class Diagram](https://github.com/Testing-Game-SAD-2023/T23-G7/assets/134618934/01742587-7647-4f58-be80-12f881e01b99)

### ChangePasswordController

![ChangePasswordController Class Diagram](https://github.com/Testing-Game-SAD-2023/T23-G7/assets/134618934/d2f97e78-106d-4734-ae15-db4ddecb906f)

### ChangePasswordProcessController

![ChangePasswordProcessController Class Diagram](https://github.com/Testing-Game-SAD-2023/T23-G7/assets/134618934/8224694e-dc09-4b4a-8af5-834cfef75fc0)

### LogoutController

![LogoutController Class Diagram](https://github.com/Testing-Game-SAD-2023/T23-G7/assets/134618934/48b8351f-568d-4efd-9915-c2a4b5898de2)


