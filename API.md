#  Application Programming Interface
I servizi implementati sono i seguenti:
* Registrazione
* Login
* Cambio Password

## Strutture dati
### Student
La struttura dati utilizzata per memorizzare le informazioni personali dello studente è la seguente:

	private String name;
	private String surname;
	private String gender;
	private String nationality;
	private String studyTitle;
	private String dateOfBirth;


### RegistrationInfo
La struttura dati utilizzata per memorizzare le informazioni per la gestione del profilo dello studente sull'applicazione è la seguente:

    private String email;
    private String password;
    private String confirmToken;
    private String passwordToken;
    private boolean enabled;
    private List<Role> roles = new ArrayList<>();

### RoleInfo
La struttura dati utilizzata per memorizzare le informazioni per la gestione del ruolo dello studente sull'applicazione è la seguente:

    private long int id
    private String name;

I servizi espongono i seguenti metodi:

## Registrazione

### Salvataggio dello studente nella base dati 
model.dto.Student saveStudent(model.dto.Student student)
Permette di salvare lo studente nella base dati e di inviare 