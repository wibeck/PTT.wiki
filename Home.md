Welcome to the PTT wiki!
(PTT = **P**roto**T**ype **T**ester)
* Deployment:
   * The backend should be hosted on a Java EE-Server, e.g. Wildfly, JBoss
     * Two RESTful services are required for running PTT: QuestionService, HintService. Those should be deployed on a EE-Container. 
     * Database Structure: coming soon ...
   * The front-end should be hosted on the destination-webserver where the Prototype is hosted on
