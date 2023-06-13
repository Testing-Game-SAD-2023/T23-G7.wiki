# Fase di Analisi

Il seguente capitolo specifica la progettazione di analisi che è stata eseguita dal team al fine di chiarire la documentazione delle funzionalità e dei
servizi che sono contenuti all’interno del sistema. I diagrammi riportati all’interno di questo capitolo fanno riferimento alla notazione UML messa a
disposizione dal tool Visual Paradigm. La modellazione di tali diagrammi è
stata effettuata considerando esclusivamente soltanto uno scenario di successo. Per dettagli di scenari alternativi si faccia riferimento alla Fase di Progettazione
## Use Case Diagrams

Gli attori che interagiscono con il sistema sono:

• Student: studente che intende registrarsi all’applicazione.

• Registered Student: studente registrato che intende autenticarsi per
accedere alla dashboard, oppure, che ha la possibilità di cambiare la
propria password.

Sono stati analizzati tre casi d’uso differenti :

• Registration: lo studente non registrato potrà inserire i propri dati
personali al fine della registrazione; in seguito lo studente confermerà
la propria email tramite URL inviato dal sistema;

• Login: lo studente che ha già effettuato la registrazione potrà autenticarsi ed accedere alle funzionalità di gioco dell’applicazione.

• Change Password: lo studente che ha già effettuato la registrazione potrà cambiare la propria password, utilizzando l’URL di verifica
ricevuto tramite email.

![Usecase](https://github.com/Testing-Game-SAD-2023/T23-G7/assets/134618934/cf32e4df-94b7-4a63-bcca-2af4b412185e)

## Sequence Diagram
Si riportano i sequence diagram applicati in fase di analisi utilizzati per
descrivere il comportamento del sistema durante un’interazione con gli attori
esterni. Tali diagrammi si concentrano sulla descrizione del comportamento
dinamico di un sistema, mostrando come gli attori del sistema interagiscono
nel tempo per ottenere un determinato risultato.

### Sequence Diagram: Registration

![Sequence_HighLevel_Registration](https://github.com/Testing-Game-SAD-2023/T23-G7/assets/134618934/1b1cda84-f5d2-439c-8c16-d322c3ee3899)


In figura viene riportato il sequence diagram relativo al caso d’uso
"Registration". L’attore è lo studente che intende registrarsi all’applicazione.
L’interazione tra lo studente e il sistema avviene tramite i seguenti passi:

• "Insert Student Information": lo studente inserisce i propri dati personali sull’applicazione.

• "Register student": il sistema avvia il processo di salvataggio dei dati
dello studente.

• "Save Student": il sistema salva temporaneamente i dati dello studente
all’interno della base dati, in attesa della conferma dell’email.

• "Send confirmation email": il sistema avvia la funzionalità di invio
email contenente un URL che lo studente dovrà cliccare per confermare
la validità della propria email.

• "Show login page": studente verrà indirizzato sulla pagina di Login.

• "Land on Confirm page": lo studente conferma la propria email tramite
il collegamento URL.

• "Save enabled student": il sistema effettua il salvataggio permanente
dei dati dello studente all’interno della base dati.

• "Show login page": dopo aver confermato, lo studente viene indirizzato
nuovamente sulla pagina di Login.

### Sequence Diagram: Login

![Sequence_HighLevel_Login](https://github.com/Testing-Game-SAD-2023/T23-G7/assets/134618934/0266d984-63ee-4d5c-8cf5-1591dba355e9)

In figura viene riportato il sequence diagram relativo al caso d’uso
"Login". L’attore è lo studente registrato che intende autenticarsi. L’interazione tra lo studente registrato e il sistema avviene tramite i seguenti
passi:

• "Insert email and password into fields": lo studente registrato inserisce
le proprie credenziali di accesso: email e password.

• "Verify authentication": il sistema avvia le operazioni di verifica delle
credenziali dello studente.

• "Show dashboard page": lo studente verrà indirizzato sulla pagina da-
shboard dedicata alle funzionalità di gioco e alle sessione delle partite
giocate dallo studente.


### Sequence Diagram: Change Password

![Sequence_HighLevel_ChangePassword](https://github.com/Testing-Game-SAD-2023/T23-G7/assets/134618934/71832f69-f822-494b-9e57-fa6e2438ab61)

In figura viene riportato il sequence diagram relativo al caso d’uso
"Change Password". L’attore è lo studente registrato che intende autenticarsi. L’interazione tra lo studente registrato e il sistema avviene tramite i
seguenti passi:

• "Insert email into field": lo studente già registrato inserirà l’email utilizzata in fase di registrazione prima di poter effettuare l’operazione di
cambio password.

• "Check student existence": il sistema controllerà la validità dell’email,verificando se quest’ultima è associata ad un account esistente
nella base dati.

• "Send email to change password": se l’email è valida, il sistema invierà
una email contenente un URL che consentirà allo studente di poter
effettuare il cambio password.

• "Land on change password page": lo studente, tramite URL verrà
indirizzato su una pagina dedicata al cambio password.

• "Insert new password": lo studente inserisce la nuova password e la sua
relativa conferma;

• "Save new password": il sistema avvia le operazioni di salvataggio della
nuova password sulla base dati;

• "Show login page": lo studente verrà indirizzato sulla pagina di Login
a fine operazione.

## Activity Diagram
Per fornire una vista sul flusso di attività di ciasciun caso d’uso e sulla
sincronizzazione tra attore-sistema, si riportano i seguenti activity diagram:

### Activity Diagram: Registration

![ActivityRegistrationAnalisi](https://github.com/Testing-Game-SAD-2023/T23-G7/assets/134618934/5deb4f43-d7a6-4431-bb22-9e01e58b217d)

In figura viene riportato l’activity diagram relativo al caso d’uso
"Registration". Sono state definite due partizioni: la prima rappresenta lo
studente che vuole effettuare la registrazione e la seconda il sistema. Quando
lo studente avvia la registrazione ha il compito di inserire i dati personali, la
cui attività ha come pre-condizione la validità che i dati siano validi. Dopo
l’inserimento dei dati, il diagramma mostra come lo studente è impossibilitato
a confermare la propria email, fin quando il sistema non invia una richiesta
di conferma. Dopo che l’email è stata inviata, lo studente può confermare la
propria email ed infine, il sistema può concludere le operazioni di registrazione
e salvataggio dei dati dello studente all’interno della base dati; tale attività
ha come post-condizione che lo studente sarà registrato.
### Activity Diagram: Login

![ActivityLoginAnalisi](https://github.com/Testing-Game-SAD-2023/T23-G7/assets/134618934/206ecc92-38d5-427b-b05d-e5ed7c24c1c0)

In figura  viene riportato l’activity diagram relativo al caso d’uso
"Login". Sono state definite due partizioni: la prima rappresenta lo studente registrato che vuole effettuare l’autenticazione e la seconda rappresenta il sistema. Lo studente inserisce le proprie credenziali di accesso la cui
pre-condizione è che queste siano valide. In seguito, il sistema provvede ad
autenticare lo studente registrato; tale attività implica come post-condizione
che lo studente risulti autenticato.

### Activity Diagram: Change Password

![ActivityChangePasswordAnalisi](https://github.com/Testing-Game-SAD-2023/T23-G7/assets/134618934/8147c34c-f7e7-4e7c-8f6b-f0488b840ad4)

In figura viene riportato l’activity diagram relativo al caso d’uso
"Change Password". Sono state definite due partizioni: la prima rappresenta lo studente registrato che vuole effettuare il cambio della password e la
seconda rappresenta il sistema. Lo studente inserisce la propria email con
la pre-condizione che l’email sia valida e che sia associata ad uno studente
registrato nella base dati. Lo studente si mette in attesa che il sistema gli
invii una email contenente l’URL per poter continuare l’operazione. Lo studente, tramite URL sarò indirizzato ad una nuova pagina in cui è tenuto ad
inserire la nuova password. Infine, il sistema aggiorna la password dello studente all’interno della base dati; tale attività implica come post-condizione l’avvenuto cambio password.

## System Domain Model

![sys_model](https://github.com/Testing-Game-SAD-2023/T23-G7/assets/134618934/6a4824e0-0ebb-42b8-a8e4-fe8907583994)

Il system domain model descrive gli oggetti, i concetti e le interazioni all’interno del dominio del sistema, senza specificare ancora come questi
saranno implementati come classi e oggetti nel sistema software.
In figura viene riportato il system domain model che presenta una
classe Student contenente come attributi, i dati personali dello studente,
mentre la registration() è definita come responsabilità della classe. La classe RegisteredStudent eredita gli attributi e le responsabilità dalla classe
Student aggiundendo l’attributo id, che rappresenta l’id dello studente. Le
responsabilità associate allo studente registrato sono il login() per l’autenticazione e il changePassword() per il cambio password. Allo studente registrato
vengono associati gli attributi "email" e "password" che sono contenuti nella
classe LoginInformation.
