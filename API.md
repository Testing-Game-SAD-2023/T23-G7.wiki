#  Application Programming Interface
I servizi implementati sono i seguenti:
* Registrazione
* Login
* Cambio Password

## Strutture dati
### Studente
La struttura dati utilizzata per memorizzare le informazioni personali dello studente è la seguente:


    private String name
    private String username
    private String gender
    private String 

### SignupInfo
La struttura dati utilizzata per memorizzare le informazioni per la gestione del profilo dello studento sull'applicazione è la seguente:

    private String email
    private String password
    private Role role

### RoleInfo
La struttura dati utilizzata per memorizzare le informazioni per la gestione del ruolo dello studente sull'applicazione è la seguente:

    private long int id
    private String 
I servizi espongono i seguenti metodi:
## Registrazione
### Salvataggio dello studente nella base dati 
saveStudent(String studentForm)
