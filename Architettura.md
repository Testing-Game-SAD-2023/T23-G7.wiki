# Introduzione ai patterns Architetturali e di Design utilizzati
L'architettura del progetto è stata realizzata seguendo il **pattern architetturale MVC**, il quale si presta molto bene per lo sviluppo di applicazioni web, utilizzando il framework **Spring Web MVC**. Questo tipo di pattern specifica tre diversi blocchi funzionali al fine di separare i dati dalla logica di business: 

* **Model**
* **View**
* **Controller**

In particolare, sono definiti nel progetto come package.

I Model, che  che sono responsabili della gestione dei dati, mettono a disposizione i metodi per l'intefacciamento su Database attraverso i design pattern **Data Access Object (DAO)**, per il recupero dei dati, e **Data Transfer Object (DTO)**, per il loro trasferimento da e verso il **Database**.

Le View si occupano delle interazioni con gli studenti, permettono la visualizzazione dei dati e ricevono i comandi dagli studenti da inoltrare ai controllers. In Spring Web MVC le Views non sono delle vere e proprie classi Java, bensì sono le pagine **HTML**. 

I Controller invece si occupano della recezione delle richieste HTTP inoltrate dalle views e richiamano i **servizi** implementati nei models. Nella fattispecie, sono stati implementati diversi controllers per far fronte ai diversi servizi richiesti dalle specifiche di progetto.

## Model

Il package model è suddiviso in due ulteriori package, il package DTO e il DAO.
### DTO
Il package DTO contiene le classi adibite al trasferimento dei dati ai moduli dell'applicazione.
* Role: classe che consente di creare, gestire e usare i ruoli.
* Student: classe che consente di gestire e passare le informazioni dello studente tra le classi dell'applicazione.

### DAO
Il package DAO contiene le classi adibite alla persistenza dei dati, ovvero l'accesso al database e il trasferimento delle informazioni alle classi DTO in particolare dello studente. **Spring Data MongoDB** mette a disposizione delle classi che implementano automaticamente le operazioni sulla base dati. Per fare ciò bisogna creare delle _interface_ che ereditano le classi native di MongoDB. Le _interface_ sono le seguenti: 
* **IRoleDAO**: classe che gestisce l'accesso alle informazioni dei ruoli contenute nella base dati.
* **IStudentDAO**: classe che gestisce l'accesso alle informazioni degli studenti contenute nella base dati.

## View
In questo caso, il package view è la directory resources/templates, che contiene tutte le varie viste dell'applicazione.
* _registration.html_: contiene il form per permettere allo studente di registrarsi all'applicazione web.
* _login.html_: contiene il form per permettere allo studente _registrato_ di accedere al gioco.
* _dashboard.html_: pagina del profilo al quale si giunge una volta effettuato l'accesso tramite la pagina login.html.
* _changePassword.html_: contiene il form per inserire l'email e ricevere il link con un token per cambiare la password.
* _changePasswordProcess.html_: pagina che viene concatenata al token ricevuto tramite email. Contiene il form per cambiare la password.
* _wrongUser.html_: pagina di errore che viene restituita allo studente se l'email inserita in changePassword non è presente nella base dati.

## Controller
Il package controller contiene tutte le classi che intercettano le richieste di tipo GET e POST, richiamando i servizi per soddisfare le varie richieste e restituire la view interessata. I controller sono i seguenti:

* **ConfirmationController**: Questo controller acquisisce mediante URL il token inviato allo studente tramite email ed effettua una ricerca su database dello studente con quel token;

* **DashboardController**: restituisce la View del profilo dello studente una volta effettuato il login.

* **LoginController**: restituisce il form di autenticazione dello studente. Il metodo POST, implementato direttamente in Spring Security, verifica l'autenticità dello studente che sta effettuando il login.

* **RegistrationController**: intercetta le richieste di tipo GET e POST sulla pagina di registrazione dello studente. In particolare, la GET restituisce il form adibito alla registrazione; la POST richiama i servizi di controllo di esistenza dello studente nella base dati, e, se esso non è presente, procede a richiamare il servizio di salvataggio su quest'ultima.

* **ChangePasswordController**: questo controller  restituisce il form per l'immissione della mail alla quale inviare il token per il cambio password. Dopodiché il controller effettua una ricerca sul database dello studente con quella mail e, in base al risultato della ricerca, restituisce la schermata di login, in caso di successo, o di errore in caso contrario.

* **ChangePasswordProcessController**: controller che viene attivato da una GET sulla pagina _changePasswordProcess_. Acquisice il token presente nell'URL e fornisce il form per poter cambiare la password dello studente. Il token serve a identificare univocamente lo studente che ha effettuato la richiesta del cambio password, inviata tramite POST.
