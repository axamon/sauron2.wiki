Welcome to the sauron2 wiki!

Sauron2 permette l'inoltro vocale delle notifiche Nagios tramite API Twilio

Creare un utente sul sistema operativo (ad esempio sauron)

    sudo useradd -s /bin/false -rm sauron

Inserire l'utente sauron nel gruppo nagios, in caso di Check_mk al gruppo che può accedere ai log

    sudo usermod -G nagios sauron
    sudo usermod -G cdn sauron



  



Inserire utente creato nel file di configurazione.

Ogni notifica di nagios inviata a  questo utente farà, in FOB (fuori orario base), scattare una chiamata telefonica al reperibile in turno.