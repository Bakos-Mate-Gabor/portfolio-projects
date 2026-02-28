\## Nginx webserver automatizált telepítése Ansible-lel



Projekt célja



A projekt célja, hogy \*\*Ansible segítségével automatizáltan telepítse, konfigurálja és monitorozza a Nginx webszervert két elkülönített Docker konténerben, Ubuntu 22.04 alapokon.

A megoldás role-alapú Ansible struktúrát használ, újra futtatható (idempotens), és támogatja a konfigurációk frissítését újratelepítés nélkül.



Megvalósított funkciók:



* Nginx automatikus telepítése és konfigurálása konténereken belül



* Egyedi nginx.conf és index.html sablonok használata (Jinja2)



* Egyszerű monitorozó script telepítése és futtatása



* Szolgáltatás újraindítása változás esetén (handlers)



* Több célgép kezelése inventory-n keresztül



* Role-alapú Ansible projektstruktúra



Projekt felépítése



project/

├── ansible/

│   ├── ansible.cfg

│   ├── inventory.ini

│   ├── playbook.yml

│   └── roles/

│       └── webserver/

│           ├── tasks/main.yml

│           ├── templates/

│           │   ├── index.html.j2

│           │   ├── monitor.sh.j2

│           │   └── nginx.conf.j2

│           ├── handlers/main.yml

│           └── vars/main.yml

└── docker/

&nbsp;   └── Dockerfile

