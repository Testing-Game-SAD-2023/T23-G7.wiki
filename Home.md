# Tasks 2 & 3 : Requisiti sulla Registrazione ed Autenticazione dei Giocatori

## Gruppo 7 
* Luca Comentale M63001520
* Carmine De Monaco M63001414
* Emanuele Di Maio M63001427
* Roberta Di Marino M63001523
* Giovanni Dioguardi M63001418

# Specifiche di progetto
## Utenti del sistema
Gli utilizzatori dell’applicazione si dividono in due tipologie principali di
utenti:
* Studente non registrato: non ha accesso ai servizi del sistema. Al
momento dell’accesso alla pagina di registrazione sarà data loro la possibilità di effettuare la registrazione inserendo i propri dati personali, in
particolare l’email e la password che saranno necessarie per autenticarsi
successivamente.
* Studente registrato: ha accesso alle funzionalità del sistema. A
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
3
• L’applicazione deve consentire ad uno studente di autenticarsi inserendo le proprie credenziali di accesso, ossia email e password.
• L’applicazione deve consentire ad uno studente autenticato di poter
accedere ad una schermata per l’accesso alle funzionalità di gioco o di
consultazione delle sessioni di gioco passate. Inoltre, lo studente deve
avere la possibilità di effettuare il logout.
• L’applicazione deve consentire ad uno studente di poter effettuare un
cambio della propria password. Lo studente è tenuto a inserire l’e-
mail associata all’account di cui vuole cambiare la password. All’atto
della richiesta, il sistema invierà all’email fornita un URL che indirizzerà ad una pagina dedicata all’operazione di ripristino della password;
in particolar modo, allo studente viene richiesta la nuova password e
quest’ultima verrà aggiornata nel sistema.
## Storie utente
Storie utente
* Come studente non registrato, voglio accedere alla pagina di registrazione
dell’applicazione,in modo da potermi registrare.
* Come studente registrato, voglio accedere alla pagina di autenticazione
dell’applicazione, in modo da potermi autenticare.
* Come studente registrato, voglio accedere alla pagina di cambio password
dell’applicazione, in modo da poter cambiare la password.

## Requisiti Non Funzionali
### Sicurezza
Per soddisfare i requisiti di sicurazza si richiede all’applicazione che :
* Uno studente non autenticato non deve poter accedere alla schermata
per l’accesso alle funzionalità di gioco, di consultazione delle sessioni di
gioco passate e di logout.
* Uno studente autenticato non deve poter accedere alla schermata di
login
* Uno studente che intende registrarsi non deve poter registrarsi senza
aver effettuato la conferma della propria email.
* Uno studente registrato che intede cambiare la propria password non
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
* Affidabilità: tolleranza ai guasti, capacità di recupero e la robustezza
del sistema in caso di errori o interruzioni.
* Manutenibilità: facilità di manutenzione del sistema, modularità del
codice, la documentazione e la facilità di individuazione e correzione
degli errori

