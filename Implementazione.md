# Implementazione
## Introduzione
In questo capitolo, viene presentata l'implementazione del nostro progetto introducendo i relativi diagrammi di sequenza di dettaglio. Tuttavia, prima di vedere nello specifico i diagrammi di sequenza è importante fornire un contesto adeguato. A tale scopo, è doveroso introdurre il framework principale per gestire la sicurezza all'interno dell'applicazione, ossia Spring Security.

## Spring Security

**Spring Security** è un framework di sicurezza potente e altamente personalizzabile che fornisce funzionalità di autenticazione, autorizzazione e protezione delle risorse per le applicazioni Spring. In particolare,
Spring Security fornisce i seguenti servizi:

* **Autenticazione** : Spring Security supporta diversi meccanismi di autenticazione tra cui autenticazione basata su form, su token e altri tipi di tecniche. 
* **Autorizzazione** : Spring Security consente di definire regole di autorizzazione per proteggere le risorse dell’applicazione. Tali regole possono essere definite utilizzando espressioni basate su
ruoli, basate su **ACL (Access Control List)** o personalizzate. Questo permette di limitare l’accesso alle funzionalità dell’applicazione solo agli utenti
autorizzati.
* **Protezione da attacchi**: Spring Security permette di proteggere l’applicazione
da attacchi di **cross-site scripting (XSS)**,
di **injection SQL** e **attacchi di falsificazione di richieste tra siti (CSRF)**.

Infine, è importante sottolineare la gestione delle sessioni in quanto Spring Security offre funzionalità per gestire le sessioni degli utenti  attraverso cookies e timeout.

## Sequence Diagram di Dettaglio
I Sequence Diagram di dettaglio sono un tipo di diagramma dinamico che
forniscono una visione dettagliata dell’interazione tra gli oggetti all’interno di
un sistema software. Questi diagrammi mostrano le chiamate di metodo tra
gli oggetti nel corso del tempo e illustrano l’ordine e il flusso delle operazioni.
Nei prossimi paragrafi verranno presentati i Sequence Diagram di
dettaglio per illustrare l’interazione tra gli oggetti nel nostro sistema.
### Sequence Diagram: Registration

![Sequence_Detail_Registration](https://github.com/Testing-Game-SAD-2023/T23-G7/assets/134618934/5101f200-98cf-4db4-9dbe-3edc865905e2)

In figura viene riportato il primo Sequence Diagram di dettaglio relativo al caso d’uso “Registration”. uno studente non registrato
inserisce le proprie informazioni personali (nome, cognome, data di nascita,
sesso ecc.) all’interno di un apposito form di registrazione presentato attraverso la relativa View "registration". A questo punto, quando lo studente
clicca sul tasto “Register” viene inviata una richiesta HTTP di tipo POST
contenente le informazioni precedentemente inserite nel Form, la quale, viene
gestita inizialmente da un _FrontController_ , in accordo con l’architettura
SpringMVC, e successivamente da uno specifico controller, chiamato _RegistrationController_ mappato tramite una PostMapping sull’URL _“/registration”_. Tale controller, invocando il metodo _registerStudent_ del servizio
RegistrationService, avvia la procedura per l’effettiva registrazione dello
studente sulla base dati. In particolare, attraverso la funzione _isStudentRegistered(email)_ ,che prende in input la mail inserita dallo studente nel
form di registrazione, il sistema controlla se lo studente che sta effettuando
la registrazione è già registrato tramite il metodo _existsByEmail(email)_
dello StudentDAO:

• **Scenario di successo (isRegistered==false)**: Nel caso in cui lo
studente stia effettuando la registrazione per la prima volta, la procedura restituisce
un valore false e il RegistrationService provvede a creare un nuovo studente i cui campi vengono settati attraverso i valori provenienti
dallo StudentForm. Successivamente, RegistrationService
genera un nuovo token di conferma (new Confirmaton Token) e, in
più, essendo lo studente uno “user ” nel sistema, gli verrà associato anche un ruolo che sarà fondamentale per l’autenticazione nel sistema.
A questo punto, dopo aver creato lo studente, il **RegistrationService** invoca il metodo save(student) dello
StudentDAO. Questo metodo provvede a salvare temporaneamente lo
studente sulla base dati impostando a false una variabile chiamata enable
che indica la validità o meno dell’account. Infatti, dopo aver effettuato questo salvataggio temporaneo, il **RegistrationService**, invoca il
metodo _sendConfirmationEmail_, del servizio **EmailService** con lo
scopo di inviare una mail contenente un link di validazione alla casella
postale dello studente. Una volta inviata la mail alla casella
postale dello studente, si ritorna alla schermata di Login.

• **Scenario Alternativo (isRegistered==true)**: Nel caso in cui lo
studente sia già registrato, ovvero la mail sia già presente all’interno del
database, viene lanciata una eccezione _StudentAlreadyRegisteredException()_ che viene catturata dal _RegistrationController_ , il quale fa sì che
venga mostrata una View con il relativo messaggio di errore;

### Sequence Diagram: Confirm Registration

![Sequence_Detail_Confirmation](https://github.com/Testing-Game-SAD-2023/T23-G7/assets/134618934/7c1dc9f9-b7d0-45a4-bf20-de5450211e32)

In figura viene riportato il secondo Sequence Diagram di dettaglio
relativo al caso d’uso “Registration”. In particolare, in questo scenario, dopo
che lo studente clicca sul link di conferma ricevuto tramite email, viene inviata una richiesta HTTP di tipo POST che viene intercettata inizialmente dal
FrontController e successivamente dal controller ConfirmationController attraverso una PostMapping sull’URL _"/confirm/token=..."_ il quale invoca il metodo _confirmStudentByToken(confirmationToken)_ del servizio
ConfirmationService. A questo punto, tale metodo invoca
 _getStudentByConfirmationToken(confirmationToken)_ del
servizio FindInfoService. Successivamente, attraverso la funzione _findByConfirmationToken(confirmationToken)_ dello StudentDAO si effettua una ricerca sul database dello studente che possiede quel **ConfirmationToken** specifico. Allora:

• **Scenario di Successo (student!=NULL)**: In caso di successo tale
metodo restituisce lo studente avente quel determinato token, e, tramite la funzione enableStudent(confirmationToken)
dell’**UtilityService** , viene messa a true la variabile enable per indicare
l’avvenuta convalida. Dopo questa operazione, lo studente viene salvato
sul database attraverso il metodo save(student) delloStudentDAO
e viene restituita la View con la schermata di login.

• **Scenario Alternativo (student==NULL)**: Nel caso in cui lo studente non dovesse essere presente sul database, viene restituito un valore NULL e il _ConfirmationController_ aggiorna la View con una pagina di errore, nello specifico _"wrongUser.html"_. 

### Sequence Diagram: Login

![Sequence_Detail_Login](https://github.com/Testing-Game-SAD-2023/T23-G7/assets/134618934/ed49f3b3-8ef7-4c8a-9bb1-ac241433ae3c)

In figura  viene riportato il Sequence Diagram di dettaglio relativo
al caso d’uso “Login”. In questo scenario, uno studente registrato interagisce
con una View la quale mostra un Form di login dove inserire email
e password. Una volta che lo studente registrato clicca sul tasto “Login”
viene inviata una richiesta HTTP di POST che viene gestita inizialmente da
un _FrontController_ e successivamente da uno specifico controller chiamato
_SpringLoginController_ tramite una PostMapping sull’URL _“/login”_. A questo punto, il controller SpringLoginController, fornito dal framework SpringSecurity,  effettua un'operazione di autenticazione verificando l'autenticità della mail, della password e del ruolo dello studente. Infatti, invocando il metodo _loadUserByUsername(email)_
del servizio **StudentDetailsService** e il metodo _findByEmail(email)_ dello
StudentDAO si effettua una ricerca sulla base dati dello studente che sta
effettuando il Login con quella specifica "email".
Allora:

• **Scenario di Successo (student!=NULL)**: Nel caso in cui lo studente viene trovato all’interno della base dati, il metodo restituisce
un oggetto di tipo Studente. A questo punto, lo _SpringLoginController_ provvede a creare una sessione che sarà mantenuta fin quando
lo studente non effettuerà il logout o finché non verrà chiuso il browser. Una volta creata la sessione, lo studente verrà reindirizzato alla dashboard, dove potrà accedere allo storico delle partite
o giocarne delle nuove attraverso appositi pulsanti.

• **Scenario di Successo (student==NULL)**: Nel caso in cui lo studente con quella determinata email non viene trovato sulla base dati, il
metodo restituisce un valore NULL e lo **StudentDetailService** lancia
un' eccezione **UsernameNotFoundException** che viene "catturata"
dal controller, il quale aggiorna la View di login con un apposito messaggio
di errore: "Invalid Username or Password".

### Sequence Diagram: Change Password

![Sequence_Detail_ChangePassword](https://github.com/Testing-Game-SAD-2023/T23-G7/assets/134618934/3f171d63-a0e0-4052-ae85-998f9c671879)

In figura viene riportato il Sequence Diagram di dettaglio relativo
al caso d’uso “Change Password”. In questo scenario, lo studente registrato, cliccando sul link "Forgot Password? " presente sulla schermata di Login,
viene reindirizzato su una nuova View "_ChangePassword "_. In particolare, dopo aver inserito nell’apposito campo la propria mail per il cambio password ed
 aver cliccato sul tasto _"Send Mail "_ viene inviata una
richiesta HTTP di tipo POST che viene gestita inizialmente dal _FrontController_ e successivamente dal _ChangePasswordController _attraverso il
metodo _changePassword(email_) con una PostMapping sull’URL _"/changePassword"_. A questo punto, il ChangePasswordController invoca il
metodo _beginChangePassword(email,URLweb, URLpath)_ del servizio ChangePasswordService il quale richiama il metodo
_isStudentRegistered(email)_ del servizio **FindInfoService** in modo tale
che quest ultimo, attraverso la funzione _existsByEmail(email)_ dello StudentDAO effettua una ricerca della mail passata come input all’interno del
database. Allora:

• **Scenario Alternativo (isRegistered==false)**: Se la mail non viene trovata all’interno del database, il metodo restituisce un valore tale per cui il ChangePasswordService lancia un' eccezione **StudentNotFoundException** che viene gestita dal _ChangePasswordController_ , il quale ritorna una pagina di errore _wrongUser.html_

• **Scenario di successo(isRegistered==true)**: Se la mail viene trovata all’interno del database vuol dire che lo studente è registrato all’iterno del sistema. Pertanto, il ChangePasswordService invoca il metodo _getStudentByEmail(email)_ del **FindInfoService** che, attraverso la _findByEmail(email)_ della classe StudentDAO effettua la ricerca
dello studente sul database avente quella mail. Allora:

* **Scenario alternativo(Student Enabled==false)**: Se lo studente a è registrato nel sistema
ma non ha ancora confermato la propria mail, il ChangePasswordService lancia una eccezione StudentNotEnabledException che viene gestita dal ChangePasswordController lanciando una schermata di errore "wrongUser.html".

* **Scenario di successo (Student Enabled==true)**: Se lo studente è registrato e abilitato,
viene salvato sulla base dati con un nuovo campo, passwordToken, che servirà per l’invio successivo della mail. Successivamente, attraverso il metodo _sendEmailResetPassword_ del servizio **EmailService**, viene inviata una mail all’indirizzo specificato contenente il link per il cambio password. Una
volta effettuato l’invio della mail e avvisato l’utente attraverso un
popup, si ritorna alla schermata di login.


**ProceduraCambioPassword** Per una questione di leggibilità descriviamo la seconda parte del sequence diagram in questo nuovo paragrafo. In
questo nuovo scenario, lo studente registrato, dopo aver cliccato sul link
di "cambio password" ricevuto tramite email interagisce con una nuova view,
_"ChangePasswordProcess"_, nella quale può inserire e confermare la nuova
password scelta. Dopo aver cliccato sul tasto _"Reset Password"_
viene inviata una richiesta HTTP di tipo POST che viene gestita prima dal FrontController e successivamente dal ChangePasswordProcessController attraverso una PostMapping sull’URL _"/passwordToken"_. A questo punto, viene invocato il metodo _changePassword_ del servizio **ChangePasswordService**, il quale, attraverso il metodo _doesPasswordTokenExists(passwordToken)_” controlla se il token passato tramite l’URL è quello associato allo studente. Allora:

• **Scenario di successo (isPasswordTokenFound==true)**: In caso
di successo il metodo restituisce un valore true e viene invocata la funzione _getStudentByPasswordToken(passwordToken)_ del servizio
**FindInfoService** che, attraverso la _findByPassworkToken_ dello
**StudentDAO** cerca sulla base dati lo studente avente quello specifico token passato come input. Dopodichè viene aggiornato il campi passowrd e lo studente viene salvato sulla base dati  attraverso il metodo save(student) dello StudentDAO. Una volta finito il salvataggio, si ritorna alla schermata principale di Login. 

• **Scenario Alternativo (isPasswordTokenFound==false)**: Nel caso in cui il token non viene trovato all’interno della base dati il metodo
restituisce un valore false, per cui ChangePasswordService
lancia un'eccezione **PasswordTokenNotFoundException** la quale viene gestita dal _ChangePasswordProcessController_ reindirizzando
lo studente sulla schermata di Login.

