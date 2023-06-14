#  Application Programming Interface
Le API dei servizi implementati sono state pensate per essere utilizzate dai nello stesso ambiente di sviluppo da noi utilizzato. Per sapere i requisiti tecnici e le tecnologie implementate si faccia riferimento a [Tecnologie Utilizzate](https://github.com/Testing-Game-SAD-2023/T23-G7/wiki/Tecnologie-utilizzate)

I servizi implementati sono i seguenti:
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

    //Informazioni del profilo
    private String email; //email fornita in fase di registrazione
    private String password; //password per accedere al profilo
    private String confirmToken; //token di conferma generato all'atto della registrazione per verificare il profilo. Usato con l'URL del sito. Cancellato una volta effettuato il processo. Invalidato dopo un certo tempo.
    private String passwordToken; //token generato all'atto del cambio password per creare un URL unioco che permette di accedere alla pagina di cambio. Cancellato una volta effettuato il processo. Invalidato dopo un certo tempo.
    private boolean enabled; //flag che indica se il profilo è stato abilitato (verificato).
    private List<Role> roles = new ArrayList<>(); //lista di ruoli associati allo studente (in questo caso "STUDENTE")

### Role
La struttura dati utilizzata per memorizzare le informazioni per la gestione del ruolo dello studente sull'applicazione è la seguente:

    private long int id
    private String name; //nome del ruolo

I servizi espongono i seguenti metodi:

## Registrazione

### Salvataggio dello studente nella base dati 
    model.dto.Student registerStudent(model.dto.Student studentForm)
Metodo che permette di salvare lo studente sulla base dati. Come parametro di ingresso deve essere passato un oggetto di tipo _Student _con tutti i campi popolati escluso l'_id_, che verrà creato e associato allo studente automaticamente, operazione che viene svolta dalla base dati. Inoltre viene generato un token di conferma dell'identità, che viene inviato tramite email allo studente appena registrato al fine di verificare la sua identità. L'oggetto _studentForm _ può essere popolato da un apposito form.

**Input**: _studentForm_ oggetto di tipo {@code Student} che deve contenere i campi pieni, al fine di salvare lo studente sulla base dati.

**Return type**: Non ritorna valori. Eventuali errori che possono presentarsi, sono eccezioni che devono che devono essere opportunamente gestite con try-catch.

**Exception type**: _StudentAlreadyRegisteredException_ si sta tentato di salvare nella base dati uno studente con una email già registrata.

## Login

### Autenticazione dello studente
L'autenticazione dello studente viene gestita dal framework Spring Security, il quale fornisce un' _interface_ chiamata _UserDetailsService, che mette a disposizione tutte le funzioni per la gestione del login. In particolare, nel nostro caso, è stata utilizzata quest' interfaccia per la creazione di una classe ad hoc per l' autenticazione della Web App. 
    public class CustomUserDetailsService implements UserDetailsService{...}
Questa classe utilizza il metodo _loadUserbyUsername(String email)_ la quale cerca per email lo studente nel database. In caso la ricerca abbia successo, carica le informazioni dello studente nella sessione della Web App, altrimenti lancia l'eccezione _UsernameNotFoundException_ .

## Cambio Password
### Richiesta del cambio password
    public void sendEmailChangePassword(String email) throws utility.exceptions.StudentNotFoundException
Metodo che permette di cominciare la procedura di cambio password. In particolare, viene generato un token di una pagina univoca, chiamato token password, il quale viene salvato sulla base dati e inviato tramite email allo studente.

**Input**: _email_ parametro di tipo _String_ che permette di cercare sulla base dati lo studente a cui inviare il token da cliccare.

**Return type**: Non ritorna valori. Le eccezioni che possono presentarsi devono essere opportunamente gestite con try-catch.

**Exception type**: _StudentNotFoundException_ eccezione restituita quando l'email fornita in ingresso non corrisponde a nessuno studente nella base dati.
***
    public void changePassword(String passwordToken, String newPassword) throws utility.exceptions.PasswordTokenNotFoundException
Metodo che permette di effettuare il salvataggio della nuova password sulla base dati. In particolare, riceve in input il  token della password, preso dall'URL della pagina univoca e la nuova password in chiaro (NON cifrata). Alla fine della procedura, il token viene cancellato dal database.

**Input**:

_passwordToken_ parametro di tipo _String_ che funge da chiave di ricerca per selezionare lo studente che ha richiesto il cambio.

_newPassword_ parametro di tipo _String_, ed è la nuova password scritta in chiaro (NON cifrata) da salvare nella base dati allo studente che ha richiesto il cambio.

**Return type**: Non ritorna valori.  Le eccezioni che possono presentarsi devono essere opportunamente gestite con try-catch.

**Exception type**: _PasswordTokenNotFoundException_ eccezione restituita quando il token della password fornito in input non esiste nella base dati.