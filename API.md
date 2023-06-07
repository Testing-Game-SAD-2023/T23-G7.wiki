#  Application Programming Interface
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

### RoleInfo
La struttura dati utilizzata per memorizzare le informazioni per la gestione del ruolo dello studente sull'applicazione è la seguente:

    private long int id
    private String name; //nome del ruolo

I servizi espongono i seguenti metodi:

## Registrazione

### Salvataggio dello studente nella base dati 
    model.dto.Student saveStudent(model.dto.Student student)
Permette di salvare lo studente nella base dati e di inviare alla sua email, che deve essere fornita in fase di registrazione, un link da cliccare per confermare la sua identità.

**Input**: lo studente con tutti i campi

**Return type**:

**Exception type**: ConnectionErrorException: connessione fallita alla base dati. StudentAlreadyExistsException: lo studente ha fornito una email associata a un profilo già _registrato_ e _verificato_.

## Login
### Autenticazione dello studente
**Non lo fa già Spring?**

## Cambio Password
### Richiesta del cambio password
    void(????) changePassword(String email, String newPassword)
Permette cambiare la password dello studente