Welcome to the sauron2 wiki!

Sauron2 permette l'inoltro vocale delle notifiche Nagios tramite API Twilio
---

Creare un utente sul sistema operativo (ad esempio sauron)

    sudo useradd -s /bin/false -rm sauron

Scaricare tramite git il repository e salvarlo in /home/sauron:

    git clone https://github.com/axamon/sauron.git
    

Inserire l'utente sauron nel gruppo nagios, in caso di Check_mk al gruppo che può accedere ai log:

    sudo usermod -G nagios sauron

Copiare il file .sauron2.yaml nella home directory dell'utente creato

Se si vuole usare un altro user modifare il default nel file $HOME/.sauron2.yaml


Ogni notifica di nagios inviata a  questo utente farà, in FOB (fuori orario base), scattare una chiamata telefonica al reperibile in turno.