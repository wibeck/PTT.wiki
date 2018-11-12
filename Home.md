Welcome to the PTT wiki!
(PTT = **P**roto**T**ype **T**ester)
* Deployment:
   * The backend should be hosted on a Java EE-Server, e.g. Wildfly, JBoss
     * Two RESTful services are required for running PTT: QuestionService, HintService. Those should be deployed in an EE-Container. 
     * Database Structure: coming soon ...
   * Front-End deployment: The Monitor-HTML should be deployed on the webserver on which the Prototype or the Front-End of  the Web-App to be tested is hosted ([see here](https://github.com/wibeck/PTTfront.git) ) 
