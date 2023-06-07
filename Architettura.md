# Introduzione ai patterns Architetturali e di Design utilizzati
L'architettura del progetto è stata realizzata seguendo il pattern architetturale MVC, il quale si presta molto bene per lo sviluppo di applicazioni web, utilizzando il framework Spring Web MVC. Questo tipo di pattern specifica tre diversi blocchi funzionali al fine di separare i dati dalla logica di business: 

* Model;
* View;
* Controller,

ognuno con una specifica responsabilità.

I Models, che sono responsabili della gestione dei dati, mettono a disposizione i metodi per l'intefacciamento su Database attraverso i design pattern Data Access Object (DAO), per il recupero dei dati, e Data Transfer Object (DTO), per il loro trasferimento da e verso il Database.

Le Views si occupano delle interazioni con gli studenti, permettono la visualizzazione dei dati e ricevono i comandi dagli studenti da inoltrare ai controllers. In Spring Web MVC le Views non sono delle vere e proprie classi Java, bensì sono le pagine HTML. 

I Controllers invece si occupano della recezione delle richieste HTTP inoltrate dalle views e richiamano i servizi implementati nei models. Nella fattispecie, sono stati implementati diversi controllers per far fronte ai diversi servizi richiesti dalle specifiche di progetto.

# Model

# View

# Controller



