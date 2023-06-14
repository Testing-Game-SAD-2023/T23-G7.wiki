# Specifiche di progetto
## Utenti del sistema
Gli utilizzatori dell’applicazione si dividono in due tipologie principali di
utenti:
* **Studente non registrato**: non ha accesso ai servizi del sistema. Al
momento dell’accesso alla pagina di registrazione sarà data loro la possibilità di effettuare la registrazione inserendo i propri dati personali, in
particolare l’email e la password che saranno necessarie per autenticarsi
successivamente.
* **Studente registrato**: ha accesso alle funzionalità del sistema. A
seguito della fase di login lo studente accederà ad una schermata per
l’accesso alle funzionalità di gioco o di consultazione delle sessioni di
gioco passate.
## Requisiti Funzionali
I requisiti funzionali previsti per la web app sono i seguenti:

• L’applicazione deve consentire agli studenti di potersi registrare inserendo i propri dati personali e le credenziali di accesso. In particolare,
per i dati personali sono richiesti nome, cognome, data di nascita, sesso, nazionalità e istruzione; per le credenziali di accesso, sono richieste
un’email ed una password. Per confermare la registrazione, allo studente è richiesto di confermare la validità della propria email tramite
un url inviato dal sistema all’email fornita all’atto della registrazione.
In seguito alla conferma dell’email, lo studente risulterà registrato ed
eventualmente potrà autenticarsi.

• L’applicazione deve consentire ad uno studente di autenticarsi inserendo le proprie credenziali di accesso, ossia email e password.

• L’applicazione deve consentire ad uno studente autenticato di poter
accedere ad una schermata per l’accesso alle funzionalità di gioco o di
consultazione delle sessioni di gioco passate. Inoltre, lo studente deve
avere la possibilità di effettuare il logout.

• L’applicazione deve consentire ad uno studente di poter effettuare un
cambio della propria password. Lo studente è tenuto a inserire l’email associata all’account di cui vuole cambiare la password. All’atto
della richiesta, il sistema invierà all’email fornita un URL che indirizzerà ad una pagina dedicata all’operazione di ripristino della password;
in particolar modo, allo studente viene richiesta la nuova password e
quest’ultima verrà aggiornata nel sistema.
## Storie utente
Storie utente
* **Come** studente non registrato, **voglio** accedere alla pagina di registrazione
dell’applicazione, **in modo da** potermi registrare.
* **Come** studente registrato, **voglio** accedere alla pagina di autenticazione
dell’applicazione, **in modo da** potermi autenticare.
* **Come** studente registrato, **voglio** accedere alla pagina di cambio password
dell’applicazione, i**n modo da** poter cambiare la password.

## Requisiti Non Funzionali
### Sicurezza
Per soddisfare i requisiti di sicurezza si richiede all’applicazione che :
* Uno studente non autenticato non deve poter accedere alla schermata
per l’accesso alle funzionalità di gioco, di consultazione delle sessioni di
gioco passate e di logout.
* Uno studente autenticato non deve poter accedere alla schermata di
login
* Uno studente che intende registrarsi non deve poter registrarsi senza
aver effettuato la conferma della propria email.
* Uno studente registrato che intende cambiare la propria password non
può terminare l’operazione senza aver effettuato la conferma tramite la
propria email.
* Il sistema deve garantire che la password non sia visibile in chiaro
all’interno del sistema stesso.
### Usabilità
Per soddisfare i requisiti di usabilità si richiede all’applicazione che:
* l’applicazione deve poter essere comprensibile agli studenti che intendono utilizzarla.
* l’applicazione deve avere un "design" di impatto, semplice e allo stesso
tempo originale.
### Altri Requisiti
Il progetto e lo sviluppo del sistema software deve garantire:
* **Affidabilità**: tolleranza ai guasti, capacità di recupero e la robustezza
del sistema in caso di errori o interruzioni.
* **Manutenibilità**: facilità di manutenzione del sistema, modularità del
codice, la documentazione e la facilità di individuazione e correzione
degli errori.

## Stima Dei Costi
Si riporta una stima dei costi del processo di sviluppo del software:

![MicrosoftTeams-image (2)](https://github.com/Testing-Game-SAD-2023/T23-G7/assets/134618934/10eeae0e-a590-4316-bb50-edd35db69219)
![MicrosoftTeams-image](https://github.com/Testing-Game-SAD-2023/T23-G7/assets/134618934/f2cc2151-75a3-478e-9b27-d72f2f069be5)
![MicrosoftTeams-image (1)](https://github.com/Testing-Game-SAD-2023/T23-G7/assets/134618934/12f0a26f-879f-422b-8350-605103957975)



## Visione ad alto livello del sistema
In figura si presenta una vista semplice e chiara dall’esterno del
sistema software, mostrando le User Interface con le quali le entità esterne
interagiscono e i servizi esterni che vengono utilizzati.

### Context Diagram
![ContextDiagram](https://github.com/Testing-Game-SAD-2023/T23-G7/assets/134618934/e8299f6e-4fbe-4be9-96dc-246321c4aa06)

Nel sistema è previsto che tramite il browser si possa accedere alle seguenti
interfacce utente:
* RegistrationUI: dedicata all’inserimento dei dati personali dello studente che intende registrarsi.
* LoginUI: dedicata all’autenticazione dello studente. Risulta essere
l’interfaccia utente principale poichè da quest’ultima uno studente non
registrato, mediante la funzionalità "Create New Account" verrà indirizzato all’interfaccia RegistrationUI e potrà registrarsi; sarà possibile
cambiare la password per uno studente registrato mediante la funzionalità "Forgot Password?" attraverso la quale verrà indirizzato alla pagina ChangePasswordUI; per uno studente autenticato sarà possibile
accedere alla dashboard dedicata alle funzionalità di gioco.
* ChangePasswordUI: dedicata all’inserimento dell’email per avviare
l’operazione di cambio password.
* ChangePasswordUI: dedicata all’operazione effettiva di cambio password.
* DashboardUI: dedicata all’accesso alle funzionalità di gioco, sessione
delle partite passate e al logout.
Nel sistema è previsto che tramite l’external system MailServiceGoogle
è possibile usufruire del servizio email per l’invio della conferma email che
dovrà effettuare lo studente.

### LoginUI 
![Login](https://github.com/Testing-Game-SAD-2023/T23-G7/assets/134618934/6fbf0a3f-f34f-4b32-bd81-a114f03cac8b)


### RegistrationUI
![Register](https://github.com/Testing-Game-SAD-2023/T23-G7/assets/134618934/d85b474f-b918-43d3-b4dc-20bd2ed9327e)


### ChangePasswordUI 
![ChangePassword](https://github.com/Testing-Game-SAD-2023/T23-G7/assets/134618934/85a66db9-7bc2-40fb-aa68-357b59bc2784)


### ChangePasswordProcessUI
![ResetPassword](https://github.com/Testing-Game-SAD-2023/T23-G7/assets/134618934/7a99ce03-3ed6-44d9-a601-9f1b1d37638e)

### DashboardUI





