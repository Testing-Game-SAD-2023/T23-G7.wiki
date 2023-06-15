#  Application Programming Interface
Le seguenti API sono state pensate per essere utilizzate da altri moduli nello stesso ambiente utilizzato durante lo sviluppo. Per sapere i requisiti tecnici e le tecnologie implementate si faccia riferimento a [Tecnologie Utilizzate](https://github.com/Testing-Game-SAD-2023/T23-G7/wiki/Tecnologie-utilizzate)

Le API offrono l'accesso ai seguenti servizi:
* Registrazione
* Login
* Cambio Password

## Strutture dati
### Student
La struttura dati utilizzata per memorizzare le informazioni personali e del profilo dello studente è la seguente:

    //Informazioni personali
    private String name;
    private String surname;
    private String gender;
    private String nationality;
    private String studyTitle;
    private String dateOfBirth;

    //Informazioni del profilo utente
    private String email; //email fornita in fase di registrazione
    private String password; //password per accedere al profilo
    private String confirmToken; //token di conferma generato all'atto della registrazione per verificare il profilo. Usato con l'URL del sito. Cancellato una volta effettuato il processo. Invalidato dopo un certo tempo.
    private String passwordToken; //token generato all'atto del cambio password per creare un URL unioco che permette di accedere alla pagina di cambio. Cancellato una volta effettuato il processo. Invalidato dopo un certo tempo.
    private boolean enabled; //flag che indica se il profilo è stato abilitato (verificato).
    private List<Role> roles = new ArrayList<>(); //lista di ruoli associati allo studente (in questo caso "STUDENT")

### Role
La struttura dati utilizzata per memorizzare le informazioni per la gestione del ruolo dello studente sull'applicazione è la seguente:

    private long int id
    private String name; //nome del ruolo

I servizi espongono i seguenti metodi:

# Services
## Registrazione

### Salvataggio dello studente nella base dati 
    void registerStudent(model.dto.Student studentForm, String URLweb, String URLpath)
Metodo che permette di salvare lo studente sulla base dati. Come parametro di ingresso deve essere passato un oggetto di tipo _Student _con tutti i campi popolati escluso l'_id_, che verrà creato e associato allo studente automaticamente. Inoltre viene generato un token di conferma dell'identità, che viene inviato tramite email allo studente appena registrato al fine di verificare la sua identità. L'oggetto _studentForm _ può essere popolato da un apposito form.

**Input**:
* _studentForm_ oggetto di tipo {@code Student} che deve contenere i campi pieni, al fine di salvare lo studente sulla base dati.

* _URLweb_ parametro che verrà inserito nel corpo dell'email, e funge da link di conferma per confermare l'identità dello studente.

* _URLpath_ parametro che verrà inserito nel corpo dell'email, concatenato con URLweb, che indica un percorso del sito che effettuerà l'abilitazione dello studente.

**Return type**: Non ritorna valori. Eventuali errori che possono presentarsi, sono eccezioni che devono che devono essere opportunamente gestite con try-catch.

**Exception type**: _StudentAlreadyRegisteredException_ si sta tentato di salvare nella base dati uno studente con una email già registrata.

## Login

### Autenticazione dello studente
L'autenticazione dello studente viene gestita dal framework Spring Security, il quale fornisce un' _interface_ chiamata _UserDetailsService, che mette a disposizione tutte le funzioni per la gestione del login. In particolare, nel nostro caso, è stata utilizzata quest' interfaccia per la creazione di una classe ad hoc per l' autenticazione della Web App. 

    public class CustomUserDetailsService implements UserDetailsService{...}

Questa classe utilizza il metodo _loadUserbyUsername(String email)_ la quale cerca per email lo studente nel database. In caso la ricerca abbia successo, carica le informazioni dello studente nella sessione della Web App, altrimenti lancia l'eccezione _UsernameNotFoundException_ .

***
	public String getStudentId()
Metodo che permette di ricavare l'ID dello studente registrato dalla sessione.

**Return type**: Ritorna un valore di tipo String che rappresetna l'ID univoco associato all'utente autenticato nella sessione corrente, null se non è autenticato.

***
    public boolean isStudentAuthenticated(org.springframework.security.core.Authentication authentication)
Metodo che restituisce true se nella sessione corrente uno studente è autenticato. Se non è autenticato restituisce {@code false}.

**Input**: _authentication_ istanza di tipo Authentication di Spring Security che permette di ricavare le informazioni della sessione corrente.

**Return type**: Se nella sessione corrente, uno studente è loggato, allora ritorna true, altrimenti false.

## Cambio Password
### Richiesta del cambio password
    public void beginChangePassword(String email, String URLweb, String URLpath)
Metodo che permette di cominciare la procedura di cambio password. In particolare, controlla prima che lo studente sia registrato e che sia abilitato, e se vengono passati con successo genera un token di una pagina univoca, chiamato token password. Il token viene salvato sulla base dati e inviata tramite email allo studente. Se i controlli falliscono, restituisce le eccezioni descritte.
**Input**:
* _email_ parametro di tipo {@code String} che permette di cercare sulla base dati lo studente e inviare il token da cliccare.
* _URLweb_ url del sito su cui utilizzare il servizio (es. http://www.miosito.it).
* _URLpath_ url del percorso che verrà concatenato con URLsite per creare la pagina di procedura di cambio password. (es. /changePasswordProcess/").

**Return type**: Non ritorna valori.

**Exception type**: 
* _StudentNotFoundException_ eccezione restituita quando l'email fornita in ingresso non corrisponde a nessuno studente nella base dati. 
* _StudentNotEnabledException_ eccezione resistuita quando lo studente trovato con l'email fornita in ingresso non è abilitato.

**Input**: _email_ parametro di tipo _String_ che permette di cercare sulla base dati lo studente a cui inviare il token da cliccare.

**Return type**: Non ritorna valori. Le eccezioni che possono presentarsi devono essere opportunamente gestite con try-catch.

**Exception type**: _StudentNotFoundException_ eccezione restituita quando l'email fornita in ingresso non corrisponde a nessuno studente nella base dati.
***
    public void changePassword(String passwordToken, String newPassword)
Metodo che permette di effettuare il salvataggio della nuova password sulla base dati. In particolare, viene fornito il  token della password, preso dall'URL della pagina univoca e la nuova password in chiaro (NON cifrata). Alla fine del cambio, il token viene cancellato. Se il token della password non viene trovato, verrà restituita una eccezione.

**Input**:
* _passwordToken_ : parametro di tipo String che funge da chiave di ricerca per selezionare lo studente che ha richiesto il cambio.

* _newPassword_: parametro di tipo String. È la nuova password scritta in chiaro (NON cifrata) da salvare nella base dati allo studente che ha richiesto il cambio.

**Return type**: Non ritorna valori. In caso di errori, restituisce le eccezioni
che devono che devono essere opportunamente gestite con try-catch.

**Exception type**: _PasswordTokenNotFoundException_ ,eccezione restituita quando il token della password fornito in input non viene trovato nella base dati.

# Utils
Di seguito vengono riportate le API dei servizi di Utilità.

## ConfirmationService
    
    public void confirmStudentByToken(String confirmationToken);
Cerca nella base dati lo studente con il token fornito in input e in caso di studente lo abilita, altrimenti ritorna un'eccezione.

**Input**: _confirmationToken_ chiave di ricerca dello studente nella base dati.

**Return type**: Non restituisce valori.

**Exception type**: _ConfirmationTokenNotFoundException_, Eccezione restituita nel caso in cui non viene trovato il token nella base dati

## EmailService

    public void sendEmailResetPassword(String email, String URLweb, String URLpath, String passwordToken)
Metodo che sfrutta la SendMail per inviare una mail con uno specifico link atto al cambio della password.

**Input**:
* _email_ Parametro di tipo String che indica l'indirizzo email dell'utente a cui mandare la mail.

* _URLweb_ Parametro di tipo String che indica l'URL del sito web sul quale collegarsi per ricevere il servizio.

* _URLpath_ Parametro di tipo String che specifica il percorso "URLweb:8080/URLpath" al quale fare riferimento.

* passwordToken Parametro di tipo String che indica il token randomico per poter verificare la email dello studente in maniera univoca.

**Return type**: Il metodo non ritorna nessun parametro.

    public void sendConfirmationEmail(String email, String URLweb, String URLpath, String confirmationToken)

 Metodo che sfrutta la SendMail per inviare una mail all'indirizzo di posta elettronica inserito dall'utente per verificare la sua validità.

**Input**:
* _email_ Parametro di tipo String che indica l'indirizzo email dell'utente a cui mandare la mail.

* _URLweb_ Parametro di tipo String che indica l'URL del sito web sul quale collegarsi per ricevere il servizio.

* _URLpath_ Parametro di tipo String che specifica la pagina web dove avviare la conferma del servizio.

* confirmationToken Parametro di tipo String che indica il token randomico per poter verificare la email dello studente in maniera univoca.

**Return type**: Il metodo non ritorna nessun parametro.

    private void sendEmail(String to, String subject, String body)
Metodo che viene utilizzato per inviare effettivamente una mail all'indirizzo di posta elettronica passato in ingresso.

**Input**:

* _email_ Parametro di tipo String che indica l'indirizzo email dell'utente a cui mandare la mail.

* _subject_ Parametro di String che indica il nome dell'oggetto della mail inviata dal servizio.

* _body_ Parametro di tipo code String che rappresenta il body, ossia il corpo, del messaggio inviato tramite posta elettronica.

**Return** : Il metodo non ritorna nessun parametro.

## FindInfoService

    deleteStudentByEmail(String email);
Cerca nella base dati lo studente con l'email fornita in ingresso e lo cancella dalla base dati.

**Input**: _email_, chiave di ricerca dello studente nella base dati.

**Return**: Nessun valore.

    public Student getStudentByEmail(String email)
Cerca nella base dati lo studente con l'email fornita in ingresso e restituisce un oggetto Student popolato dalle informazioni trovate nella base dati. Restituisce null se l'email non corrisponde a nessuno studente.

**Input**: _email_, chiave di ricerca dello studente nella base dati.

**Return**: Restituisce un oggetto Student con i campi popolati se viene trovato oppure NULL se non viene trovato.

    public Student getStudentByConfirmationToken(String confirmationToken)
Cerca nella base dati lo studente con il token di conferma fornito in ingresso e restituisce un oggetto Student popolato dalle informazioni trovate nella base dati.

**Input** : _confirmationToken_ ,che funge da chiave di ricerca dello studente nella base dati.

**Return** : Restituisce un oggetto Student con i campi popolati se viene trovato oppure NULL se non viene trovato.

**Exception type**: _ConfirmationTokenNotFoundException_, restituita quando nonn viene trovato lo studente sulla base dati cercandolo tramite il confirmationToken

    public Student getStudentByPasswordToken(String passwordToken) 
Cerca nella base dati lo studente con il token della password fornito in ingresso e restituisce un oggetto Student popolato dalle informazioni trovate nella base dati.

**Input**: _passwordToken_ , che funge da chiave di ricerca dello studente nella base dati.

**Return** : Restituisce un oggetto Student con i campi popolati se viene trovato oppure NULL se non viene trovato.

    public Student getStudentById(String id) 
Cerca nella base dati lo studente usando l'id fornito in ingresso e restituisce un oggetto Student popolato dalle informazioni trovate nella base dati.

**Input**: _id_ che funge da chiave di ricerca dello studente nella base dati.

**Return** : Restituisce un oggetto Student con i campi popolati se viene trovato oppure NULL se non viene trovato.

    public boolean isStudentRegistered(String email)
Cerca nella base dati lo studente con l'email fornita in ingresso e restituisce true se viene trovato, altrimenti false.

**Input**: _email_ che funge da chiave di ricerca dello studente nella base dati.

**Return** : _true_, se viene trovato uno studente con questa email, _false_ se non viene trovato.

    public boolean doesConfirmationTokenExists(String confirmationToken) 
Cerca nella base dati il token di conferma dell'identità associato a un qualsiasi studente, e se viene trovato restituisce true, altrimenti false.

**Input**: _confirmationToken_ che funge da chiave di ricerca dello studente nella base dati.

**Return** : _true_, se il token esiste, _false_ altrimenti.

    public boolean doesPasswordTokenExists(String passwordToken) 
Cerca nella base dati il token della password associato a un qualsiasi studente, e se viene trovato restituisce true, altrimenti false. Il token della password associato a uno studente registrato serve a generare una pagina web univoca per poter cambiare la password dello studente.

**Input**: _PasswordToken_ che funge da chiave di ricerca dello studente nella base dati.

**Return** : _true_, se il token esiste, _false_ altrimenti.

## StudentDetailService
Questi metodi servono per creare la sessione che dovrà poi essere gestita da Spring Security.

    public UserDetails loadUserByUsername(String email)
Metodo che carica lo StudentDetails a partire dalla sua email, che viene passata come parametro di ingresso.

**Input**: _email_ ,parametro di tipo String che permette di cercare sulla base dati lo studente attraverso la sua email.

**Return** : Ritorna l'oggetto StudentDetails, ereditata da UserDetails.

**Exception**: UsernameNotFoundException, eccezione restituita quando l'email fornita in ingresso non corrisponde a nessuno studente nella base dati.

## UtilityService
Questo metodo serve per abilitare lo studente registrato dopo aver confermato l'email.

    public void enableStudent(Student student)
Metodo che permette di abilitare il nuovo studente registrato. L'abilitazione viene effettuata passando lo studente da abilitare come parametro {@code String}. Esso verrà abilitato settando a {code true} il campo enabled, e dopodiché salvato sulla base dati. Uso tipico: dal controller, per ottenere lo studente si può chiamare getStudentByConfirmationToken() e dopodiché passarlo come parametro.

**Input**: _student_ parametro di tipo Student e rappresenta lo studente che deve essere abilitato.
**Return**: Non ritorna valori.

