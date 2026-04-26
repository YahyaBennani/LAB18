
depuis jadx-gui
mainactivity.java 
<img width="968" height="763" alt="image" src="https://github.com/user-attachments/assets/c95ca2b6-dfb8-42bb-82cb-2a70f9d4cefc" />
Analyse de l’application
Une fonction appelée Password() existe mais elle n’est jamais appelée
Elle récupère des chaînes depuis le fichier strings.xml
Elle utilise une fonction native generateRandomStrings provenant de la bibliothèque firestorm

Le mot de passe est donc généré mais non exploité directement par l’application.

La solution consiste à forcer l’exécution de cette fonction avec Frida.
<img width="713" height="375" alt="image" src="https://github.com/user-attachments/assets/46f56685-7917-4fb8-a4bd-719bbd1da0dd" />

<img width="1456" height="385" alt="image" src="https://github.com/user-attachments/assets/a29c9456-d960-483b-ad14-7d3e99132e60" />
Résultat

Le mot de passe Firebase est extrait grâce à l’exécution forcée de la fonction.

Étape suivante : exploitation de Firebase

Dans le fichier strings.xml, on trouve :

La configuration Firebase
Une adresse email

On dispose donc des informations nécessaires pour s’authentifier.
<img width="695" height="400" alt="image" src="https://github.com/user-attachments/assets/2d41d10b-64fd-43d8-9c6a-3dad1e01e1e6" />
FLAG: PWNSEC{C0ngr4ts_Th4t_w45_4N_345y_P4$$w0rd_t0_G3t!!!_0R_!5_!t???}

