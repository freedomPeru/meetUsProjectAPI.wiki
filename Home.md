# Meet us Project!
The objective is to develop an app that could help meet people in a middle place where they are located at that moment.

![MSA](https://unfvpe-my.sharepoint.com/:i:/g/personal/2011011221_unfv_edu_pe/EWGoUDNLwxZMic4-jX2VxXMBwxghsGar3KAHjlbhA79rIA?e=QfR0ej)

![s](https://unfvpe-my.sharepoint.com/:i:/g/personal/2011011221_unfv_edu_pe/EWGoUDNLwxZMic4-jX2VxXMBwxghsGar3KAHjlbhA79rIA)

## Functionalities

### See common places
The main user could add other users he/she would like to meet and choose for a meeting purpose. Then, the app will show a list of 20 places where they can meet.

#### API
The endpoint that will cover this funcionality will be `POST /places`.

### Search participants
The main user could search for posibles participants by their full name and then add them to the solicitude for seeing places. The app will saved the user id in memory. The main user could look for many participants.

#### API
The endpoint that will cover this funcionality will be `GET /participants`