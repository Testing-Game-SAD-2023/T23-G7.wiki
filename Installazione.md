# Installazione
 Il presente capitolo
si concentra sull’importanza e sul processo di installazione del software
esplorando i passaggi necessari per l’installazione e l’esecuzione della web
Application.

## Installazione software in locale

Per quanto riguarda l’installazione in locale del software, l’applicazione
viene fornita attraverso un file JAR denominato testgame-1.0-alpha.jar. In
particolare, attraverso il file di configurazione denominato application.properties
è possibile configurare opportunamente diversi parametri tra cui: il mail server,
il database e la connessione a quest’ultimo. Ovviamente, bisogna assicurarsi
che tale file si trovi nella stessa cartella in cui si trova il file.jar per poter
garantire un corretto funzionamento. Dal punto di vista della compatibilità,
il sistema sul quale il software viene installato deve avere necessariamente
una versione di Java 17 o superiore e un database documentale MongoDB. È
importante sottolineare che eventuali modifiche al progetto iniziale
comportano necessariamente la rigenerazione del file jar.

### Generazione del file jar 

Utilizzando un IDE come SpringToolSuite4 fornito
da Spring e reperibile al sito https://spring.io/tools, dal momento
che all’interno del progetto è stato utilizzato Maven come tool di build
automation, per la generazione del file Jar bisogna seguire i seguenti passi:

1. Importare il progetto all’interno dell’IDE. A tale scopo: File -> Import
-> Maven -> Existing Maven Project e selezionare la cartella definita
come Root.

2. Una volta che il progetto viene caricato e le dipendenze risolte bisogna
cliccare sulla root principale con il tasto destro. Sul menù a tendina
che si apre: Run As -> Maven Clean;

3. Infine, nuovamente: Tasto destro -> Run As -> Maven Install e attendere
il messaggio Build Success in console.

### Esecuzione con Docker Desktop 
Docker Desktop è un’applicazione che
permette di istanziare ed eseguire degli oggetti in un ambiente virtuale. In
questo caso, tali oggetti, chiamati Docker, sono l’applicazione web e il Database
MongoDB. Per la loro creazione, è necessario definire in un apposito
file, chiamato docker-compose.yml, i parametri di configurazione. Questi
parametri definiscono le dipendenze necessarie per permettere l’esecuzione
dell’applicazione. In un ulteriore file chiamato Dockerfile vengono specificati
i parametri del container che si vuole generare, questi parametri riguardano
le porte esposte all’esterno, il file eseguibile, l’ambiente in cui il file testgame-
1.0-alpha.jar deve essere eseguito e l’entry point, ovvero un file che specifica
al docker cosa eseguire come file principale. Il docker-compose.yml possiede
due sezioni: la prima contiene la configurazione dell’applicazione principale,
la seconda specifica la configurazione del Database.
Per l’installazione nel Docker è necessario creare i file docker-compose.yml
e Dockerfile.

#### Esecuzione con parametri di Default 
In questo caso l’applicazione è
già fornita di file docker-compose.yml e Dockerfile pronti all’esecuzione. Per
poter generare il container e i suoi Docker bisogna eseguire nella cartella che
contiene la directory chiamata target, che contiene l’eseguibile, il comando
docker−compose up
con privilegi di amministratore.

### Esecuzione con parametri personalizzati 
Nel caso si volessero modificare
i parametri di default bisogna modificare il dockerfile in questo modo:

• FROM : impostare l’ambiente di esecuzione;

• ARG JAR_FILE : specificare il percorso e il file eseguibile dell’applicazione;

• COPY JAR_FILE: specificare il file eseguibile per il docker;

• EXPOSE : porte esposte all’esterno dell’applicazione;

• ENTRYPOINT : comando e parametri del comando per eseguire il
programma specificato nel COPY .

e poi specificare le porte esposte alla rete interna al container nel dockercompose.
yml.
Ricompilare il progetto ed esegure il comando docker-compose come specificato
in precedenza.
## Esecuzione tramite SpringToolSuite4
Per esguire la web Application direttamente dall’IDE SpringToolSuite4
si seguano i seguenti passi:

1. File -> Import -> Maven -> Existing Maven Project

2. Dal Project Explorer espandere il progetto e la cartella src/main/java

3. Espandere il package com.testgame.gseven

4. Tasto destro sul file GsevenApplication.java -> Run As -> Java Application

5. Attendere che sulla console si visualizzi il seguente messaggio: Application
availability

6. Aprire il browser e lanciare "localhost:8080/login" per la schermata
iniziale.