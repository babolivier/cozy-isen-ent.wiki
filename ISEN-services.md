### Services list

Here are the ISEN-related services that are currently available within the app (**name displayed** - `software used`: description; the software is only filled if the service hasn't been developped by the school):

* **Webmail** - `horde`: An email web client. Is used for reading emails and configure email filters. Is also used by the onboarding to retrieve administrative contacts.
* **Courriel différé** - `Email Reminders`: A tool to send emails at a set date and time.
* **Web Conférence** - `Big Blue Button`: A visioconference tool, allowing the creation and the join of visio chat rooms.
* **Listes de diffusion**: A list all the available mailing lists within the school.
* **WebAurion** - `Aurion`: Education tool with school grades, planning, internships...
* **Trombinoscope**: A trombinoscope of all the students.
* **Evaluation des enseignements**: A place for student to give feedback on courses.
* **Mes cours** - `moodle`: Courses subscriptions on moodle.
* **Plateforme d'enseignement** - `moodle`: A tool for students to download courses materials and to upload projects source code (among other uses).
* **Tests automatiques**: Unit testing platform.
* **Bibliothèque** - `PMB`: A tool to find books in the school's library.
* **Abonnement agenda**: Guidelines on how to import a courses planning as a calendar.
* **Agenda**: An overview of the student's planning.
* **Mes documents** - `phpWebFTP`: A FTP web client.
* **Partage de fichier** - `FileZ`: A file hosting platform.

### Additonal information

We first planned on having the whole school intranet accessible as a service. However, this would require the CAS session to be managed client-side (more info [here](https://github.com/babolivier/cozy-isen-ent/wiki/Basic-CAS-documentation#requesting-a-service)), which is not the case. The result was that the intranet was displayed authenticated but the services within them weren't.

The password change service isn't included in the app as the app has its own password change feature.