## Introducció

A Terracub, abans de construir res cal picar pedra i fer-se les eines. Les
tres pràctiques del Sprint 3 necessiten dues màquines virtuals, i en aquest
document les fabriquem des de zero.

La primera és el **servidor**, un Ubuntu Server sense entorn gràfic, només
amb pantalla negra, que és com són els servidors de veritat. La segona és el
**client**, un Ubuntu Desktop amb escriptori, que farà d'ordinador de joc.
Quan acabem tindrem les dues instal·lades, actualitzades i amb una
instantània per poder tornar enrere.

### Què necessitem

- El nostre ordinador físic, amb Ubuntu i VirtualBox instal·lat.
- Uns 50 GB lliures al disc, per a les dues màquines i les dues imatges.
- Connexió a internet.

### Com es lliura

Aquest document no es lliura. És la preparació. La feina es comprova al
final de la pràctica 1, que fa servir aquestes dues màquines.

### Les dues màquines

| | El servidor | El client |
|---|---|---|
| **Sistema** | Ubuntu Server 26.04, sense entorn gràfic | Ubuntu Desktop 26.04 |
| **Nom a VirtualBox** | `terracub-servidor` | `terracub-client` |
| **Memòria** | 2048 MB | 4096 MB |
| **Processadors** | 2 | 2 |
| **Disc** | 20 GB | 25 GB |
| **Nom de l'equip** | `terracub` | `client` |
| **Usuari** | El vostre nom, en minúscules i sense accents, a les dues màquines. Apunteu-vos la contrasenya. | |

> Ubuntu demana 2 GB de memòria o més per al servidor i 25 GB de disc per a
> l'escriptori. La resta de xifres són les que recomanem per a aquestes
> pràctiques. Si l'ordinador va just de memòria, no engegueu les dues
> màquines alhora fins que calgui.

Els noms de les pantalles dels instal·ladors són els de la documentació
oficial d'Ubuntu, en anglès. Si instal·leu en un altre idioma, les pantalles
són les mateixes i surten en el mateix ordre.

## Nivell 0 · Les imatges

Baixarem les dues imatges d'instal·lació i comprovarem que han arribat
senceres.

Una imatge ISO és el disc d'instal·lació, però en un fitxer. Abans de
fer-la servir mirem que no s'hagi trencat pel camí, com qui mira que el pic
no tingui cap esquerda.

**On som:** Al nostre ordinador físic.

1. Obrim el navegador i anem a la pàgina oficial de la versió 26.04:
   `https://releases.ubuntu.com/26.04/`

2. Baixem tres fitxers a la mateixa carpeta. La imatge de l'escriptori, que
   acaba en `desktop-amd64.iso`, la del servidor, que acaba en
   `live-server-amd64.iso`, i el fitxer `SHA256SUMS`, que és la llista de
   comprovació.

   > Ara mateix es diuen `ubuntu-26.04.1-desktop-amd64.iso` i
   > `ubuntu-26.04.1-live-server-amd64.iso`. El número del mig pot ser més
   > alt quan ho feu.

3. Obrim un terminal i entrem a la carpeta on s'han baixat. Si el vostre
   Ubuntu està en un altre idioma, la carpeta es pot dir `Descargas` o
   `Downloads`.

```
cd ~/Baixades
```

4. Comprovem les dues imatges contra la llista. Triga una mica, perquè ha
   de llegir els fitxers sencers.

```
sha256sum -c SHA256SUMS --ignore-missing
```

Resultat esperat:

```
ubuntu-26.04.1-desktop-amd64.iso: OK
ubuntu-26.04.1-live-server-amd64.iso: OK
```

> **Pista:** `sha256sum` calcula una empremta de cada fitxer i la compara
> amb la que publica Ubuntu. Si un sol bit fos diferent, l'empremta no
> coincidiria. L'opció `--ignore-missing` fa que no es queixi de les
> imatges de la llista que no hem baixat.

**Comprovació:** Les dues línies acaben en `OK`. Si alguna diu `FAILED`,
tornem a baixar aquella imatge.

## Nivell 1 · La màquina del servidor

Crearem a VirtualBox la màquina virtual on anirà el servidor.

Primer la caixa, després el que hi va a dins. Una màquina virtual és un
ordinador de mentida que viu dins del nostre.

**On som:** A VirtualBox, al nostre ordinador físic.

1. Obrim VirtualBox i premem **Nueva** per crear una màquina.

2. Li posem el nom `terracub-servidor` i, on demana la imatge ISO, triem
   la del servidor, la que acaba en `live-server-amd64.iso`.

3. Marquem la casella **Omitir instalación desatendida**. Si no la marquem,
   VirtualBox instal·larà el sistema pel seu compte, sense deixar-nos triar
   res, i no ens servirà.

4. Al maquinari, posem **2048 MB** de memòria i **2 processadors**.

5. Al disc dur, deixem que en creï un de nou, de **20 GB**.

6. Acabem l'assistent. La màquina apareix a la llista de l'esquerra, apagada.

> **Pista:** No toquem res de la xarxa. VirtualBox ja hi posa un adaptador
> de tipus NAT, que és el que dona internet a la màquina. La xarxa interna
> del clan l'afegirem a la pràctica 1.

> **Compte:** L'assistent canvia una mica d'una versió de VirtualBox a una
> altra. Si no trobeu alguna cosa amb aquest nom, el que compta és el que
> posem (nom, imatge, sense instal·lació automàtica, memòria, processadors
> i disc). Tot es pot canviar després a **Configuración**, amb la màquina
> apagada.

## Nivell 2 · Instal·lar Ubuntu Server

Instal·larem Ubuntu Server seguint les pantalles de l'instal·lador.

Aquest instal·lador no té ratolí. Ens movem amb les fletxes i amb Tab,
marquem amb la barra d'espai i acceptem amb Enter. Al cap de cinc minuts
ja no es troba a faltar.

**On som:** A la finestra de la màquina `terracub-servidor`.

1. Seleccionem la màquina i premem **Iniciar**. Al menú negre que surt
   deixem la primera opció i premem Enter. Al cap d'una estona comença
   l'instal·lador.

2. Anem passant les pantalles amb aquesta taula. A cada pantalla, quan hem
   acabat, baixem fins a **Done** i premem Enter.

| Pantalla | Què hi fem |
|---|---|
| **Welcome!** | Triem English. Deixem el servidor en anglès, que és el més habitual i fa que tot es digui igual que a les guies. |
| **Installer update available** | Només surt de vegades. Continuem sense actualitzar l'instal·lador. |
| **Keyboard configuration** | A Layout i a Variant triem Spanish, perquè el teclat sí que és el nostre. |
| **Tipus d'instal·lació** | Si surt una pantalla per triar-lo, deixem la instal·lació normal d'Ubuntu Server. |
| **Network connections** | No toquem res. Ha de sortir una targeta amb una adreça que comença per `10.0.2.`, que vol dir que té internet. |
| **Configure proxy** | El deixem buit. |
| **Configure Ubuntu archive mirror** | Esperem que acabi la prova i continuem. |
| **Storage configuration** | Deixem marcat **Use an entire disk**. A la pantalla següent, que és el resum, continuem, i quan demana confirmació acceptem. El disc és el de la màquina virtual, no el nostre. |
| **Profile setup** | El nostre nom, el nom del servidor, que serà `terracub`, el nom d'usuari i la contrasenya dues vegades. |
| **Ubuntu Pro** | Si ho pregunta, diem que ho deixem per a més endavant. |
| **SSH Setup** | Marquem amb la barra d'espai la casella per instal·lar el servidor OpenSSH (**Install OpenSSH server**). És la pantalla més important. |
| **Featured Server Snaps** | No en marquem cap. |
| **Installing system** | Esperem. Quan acaba, a baix apareix l'opció de reiniciar, i la triem. |

3. En reiniciar demana que traiem el disc d'instal·lació i premem Enter.
   VirtualBox ja l'ha tret tot sol, així que només premem Enter.

> **Compte:** Si ens oblidem de marcar l'OpenSSH no cal tornar a instal·lar.
> A la pràctica 1 expliquem com afegir-lo després. El nom del servidor sí
> que val la pena posar-lo bé ara, perquè sortirà a les pantalles de
> comprovació de les pràctiques.

## Nivell 3 · Primera arrencada del servidor

Entrarem al servidor per primera vegada, l'actualitzarem i en farem una
instantània.

Pantalla negra i un cursor que parpelleja. No s'ha penjat, és així.
Benvinguts a un servidor.

**On som:** A la finestra de la màquina `terracub-servidor`.

1. Quan surt `terracub login`, escrivim el nostre nom d'usuari i premem
   Enter. Després la contrasenya, que no es veu mentre l'escrivim.
   Si passen missatges per sobre i no es veu la línia, premem Enter i
   tornarà a sortir.

2. Comprovem el nom de l'equip:

```
hostname
```

Resultat esperat: `terracub`

3. Comprovem la versió:

```
lsb_release -d
```

Ha de dir Ubuntu 26.04, amb un número més al darrere si n'hi ha, i LTS.

4. Actualitzem la llista de paquets:

```
sudo apt update
```

5. Instal·lem les actualitzacions. Quan pregunta si volem continuar, premem
   Enter:

```
sudo apt upgrade
```

6. Comprovem que el servidor escolta pel port de l'SSH, que és el 22:

```
ss -ltn | grep ":22 "
```

Ha de sortir almenys una línia amb `LISTEN`. Si no surt res, no vam marcar
l'OpenSSH, i ho arreglarem a la pràctica 1.

7. Apaguem el servidor:

```
sudo poweroff
```

8. A VirtualBox, amb la màquina apagada i seleccionada, anem a
   **Instantáneas** i premem **Tomar**. Li posem el nom `servidor net`.

> **Pista:** Una instantània és un punt de guardat, com el llit on
> reapareixes quan et mata un monstre. Si a les pràctiques fem un disbarat,
> podem tornar exactament a aquest moment sense haver d'instal·lar de nou.

**Comprovació:** El servidor es diu `terracub`, està actualitzat i té la
instantània `servidor net`.

## Nivell 4 · La màquina del client

Crearem la segona màquina virtual, la de l'ordinador de joc.

La mateixa recepta d'abans, amb més ingredients. Un escriptori gasta més
memòria i més disc que una pantalla negra.

**On som:** A VirtualBox, al nostre ordinador físic.

1. Premem **Nueva**. Li posem el nom `terracub-client` i triem la imatge de
   l'escriptori, la que acaba en `desktop-amd64.iso`.

2. Marquem també **Omitir instalación desatendida**.

3. Al maquinari, posem **4096 MB** de memòria i **2 processadors**.

4. Al disc dur, en creem un de nou de **25 GB**.

5. Acabem l'assistent.

## Nivell 5 · Instal·lar Ubuntu Desktop

Instal·larem Ubuntu Desktop seguint les pantalles de l'instal·lador.

Aquest instal·lador sí que té ratolí, i fins i tot fa bonic. Les pantalles
són poques i gairebé sempre val el que ve marcat.

**On som:** A la finestra de la màquina `terracub-client`.

1. Seleccionem la màquina i premem **Iniciar**. Al menú negre deixem la
   primera opció i premem Enter. Al cap d'una estona s'obre l'instal·lador.

2. Anem passant les pantalles amb aquesta taula:

| Pantalla | Què hi fem |
|---|---|
| **Choose your language** | Triem Español. Les pantalles següents ja sortiran en castellà. |
| **Accessibility** | Continuem sense canviar res, si no ens cal. |
| **Keyboard layout** | Triem el teclat espanyol i el provem al quadre de text. |
| **Internet connection** | Deixem la connexió per cable, que és la que VirtualBox dona a la màquina. |
| **Try or install Ubuntu** | Triem instal·lar Ubuntu. |
| **Type of installation** | Deixem la instal·lació interactiva. Quan pregunta per les aplicacions, deixem la selecció per defecte, que és la curta. |
| **Disk setup** | Triem esborrar el disc i instal·lar Ubuntu, sense xifratge. El disc és el de la màquina virtual, no el nostre. |
| **Create your account** | El nostre nom, el nom de l'equip, que serà `client`, el nom d'usuari i la contrasenya. Deixem marcat que demani la contrasenya per entrar. |
| **Select your timezone** | Ha de dir Madrid. Si no, el marquem al mapa. |
| **Ready to install** | Repassem el resum i premem el botó d'instal·lar. |
| **Installation complete** | Premem el botó de reiniciar. |

3. En reiniciar demana que traiem el disc d'instal·lació i premem Enter.
   Només premem Enter.

> **Pista:** Posem l'escriptori en castellà perquè les pràctiques diuen els
> noms dels botons en aquest idioma. El servidor l'hem deixat en anglès, i
> no passa res. En una xarxa de veritat conviuen màquines en idiomes
> diferents.

## Nivell 6 · Primera arrencada del client

Entrarem a l'escriptori, l'actualitzarem i en farem una instantània.

**On som:** A la finestra de la màquina `terracub-client`.

1. Entrem amb el nostre usuari. La primera vegada surt una benvinguda amb
   unes quantes preguntes, i les anem passant fins al final.

2. Obrim un terminal amb **Ctrl+Alt+T** i comprovem el nom de l'equip:

```
hostname
```

Resultat esperat: `client`

3. Actualitzem la llista de paquets:

```
sudo apt update
```

4. Instal·lem les actualitzacions:

```
sudo apt upgrade
```

5. Apaguem la màquina:

```
sudo poweroff
```

6. A VirtualBox fem una instantània de la màquina apagada, amb el nom
   `client net`.

### Comprovació final

Abans de començar la pràctica 1, repassem la llista:

- La màquina `terracub-servidor` arrenca amb pantalla negra, es diu
  `terracub` i hi podem entrar amb el nostre usuari.
- La màquina `terracub-client` arrenca amb escriptori i es diu `client`.
- Totes dues estan actualitzades i tenen una instantània.
- Recordem l'usuari i la contrasenya de cadascuna.

## Pràctica 1 · Nivell 0: La xarxa del clan

Amb les dues màquines creades, el primer pas de la pràctica 1 és la xarxa
interna `192.168.56.0/24`, amb una adreça fixa per al servidor.

| Màquina | Adreça a la xarxa interna |
|---|---|
| L'ordinador físic | `192.168.56.1` |
| `terracub-servidor` | `192.168.56.10` (fixa) |
| `terracub-client` | Per DHCP, a partir de `192.168.56.101` |

**A VirtualBox.** La xarxa `vboxnet0` té l'adreça `192.168.56.1` i el
servidor DHCP habilitat. A les dues màquines, l'Adaptador 1 continua en NAT,
que dona internet, i l'Adaptador 2 és de tipus **solo anfitrión**, connectat
a `vboxnet0`.

**Al servidor.** Engeguem la màquina i entrem amb el nostre usuari:

![Pantalla d'inici de sessió d'Ubuntu Server 26.04.1](captures/01-practica1-login-servidor.png)

Mirem les targetes de xarxa i posem l'adreça fixa a la segona, `enp0s8`:

```
ip -br a
sudo netplan set ethernets.enp0s8.dhcp4=false
sudo netplan set "ethernets.enp0s8.addresses=[192.168.56.10/24]"
sudo netplan apply
```

![ip -br a amb enp0s8 a 192.168.56.109 i les ordres de netplan demanant la contrasenya](captures/02-practica1-netplan-adreca-fixa.png)

Abans del canvi, `enp0s8` tenia l'adreça `192.168.56.109`, donada pel DHCP.
Les tres ordres de `netplan` s'han encadenat amb `&&` en una sola línia.

Després del canvi, `enp0s8` ja té l'adreça `192.168.56.10/24`:

![enp0s8 amb l'adreça 192.168.56.10/24 i els serveis ssh.socket i ssh.service que no existeixen](captures/03-practica1-ip-fixa-sense-ssh.png)

El `ping` des de l'ordinador físic responia, però `ssh` deia `Connection
refused`. La mateixa captura explica el motiu: `ssh.socket` i `ssh.service`
no existeixen, perquè l'OpenSSH no estava instal·lat. Ho arreglem amb:

```
sudo apt update
sudo apt install openssh-server
```

![Final de la instal·lació d'openssh-server](captures/04-practica1-openssh-installat.png)

**Comprovació:** Des de l'ordinador físic, el servidor respon al `ping` i el
port del SSH ja accepta connexions.

## Pràctica 1 · Nivell 1: El món

Instal·lem el servidor LDAP, que guarda la llista única d'usuaris i grups, i
creem el domini `terracub.cat`.

```
sudo apt install slapd ldap-utils
sudo dpkg-reconfigure slapd
```

A les preguntes de `dpkg-reconfigure` el domini és `terracub.cat` i
l'organització, `Terracub`. Després comprovem que el domini existeix i que hi
podem entrar com a administrador:

![slapcat mostra dc=terracub,dc=cat i ldapwhoami respon cn=admin,dc=terracub,dc=cat](captures/05-practica1-domini-ldapwhoami.png)

`dc=terracub,dc=cat` és el nom complet del domini, i `cn=admin` és l'únic
usuari que pot escriure a la llista. L'opció `-W` fa que demani la
contrasenya en lloc d'escriure-la a la vista.

## Pràctica 1 · Nivell 2: Zones i equips

El fitxer `~/terracub/estructura.ldif` descriu les dues unitats organitzatives
i els tres grups:

| Nom | Tipus | gidNumber |
|---|---|---|
| `ou=jugadors` | Unitat organitzativa | |
| `ou=grups` | Unitat organitzativa | |
| `cn=operadors` | Grup | 10000 |
| `cn=constructors` | Grup | 10001 |
| `cn=miners` | Grup | 10002 |

L'afegim a la llista amb `ldapadd`:

![ldapadd afegint les dues unitats organitzatives i els tres grups](captures/06-practica1-ldapadd-zones-equips.png)

**Comprovació:** `ldapsearch` ensenya sis noms, que són el domini, les dues
zones i els tres equips:

![ldapsearch amb els sis noms del directori](captures/07-practica1-ldapsearch-sis-noms.png)

El `grep .` del final només treu les línies en blanc.

## Pràctica 1 · Nivell 3: El panell

Instal·lem LDAP Account Manager al servidor i hi preparem el castellà:

```
sudo apt install ldap-account-manager
sudo locale-gen es_ES.UTF-8
```

El fitxer `lam.conf` ve preparat per a un domini d'exemple. Amb `sed` hi posem
el nostre domini, l'administrador `admin`, les zones `jugadors` i `grups` i
l'idioma castellà. Ha quedat així:

![Configuració de lam.conf amb el domini terracub.cat, l'idioma es_ES i les zones](captures/08-practica1-lam-conf.png)

Reiniciem el servidor web amb `sudo systemctl restart apache2` i obrim
`http://192.168.56.10/lam` al navegador de l'ordinador físic:

![Pantalla d'entrada de LDAP Account Manager en castellà amb l'usuari admin](captures/09-practica1-lam-login.png)

Entrem amb l'administrador i, a **Cuentas**, **Grupos**, hi ha els tres equips
amb els seus números. El panell llegeix la mateixa llista que `ldapsearch`:

![Llista de grups del panell amb constructors 10001, miners 10002 i operadors 10000](captures/10-practica1-lam-grups.png)

A **Herramientas**, **Visor del arbol** es veu el domini sencer:

![Arbre del domini amb les zones grups i jugadors i els tres equips](captures/11-practica1-lam-arbre.png)

## Pràctica 1 · Nivell 4: El primer jugador

A **Cuentas**, **Usuarios**, **Nuevo usuario** creem en Pixel. A la pestanya
Personal només omplim **Apellido**, que és obligatori. A la pestanya Unix el
grup primari és `miners`:

![Fitxa Unix amb l'usuari pixel, el grup miners, /home/$user i /bin/bash](captures/12-practica1-pixel-fitxa-unix.png)

Li posem la contrasenya amb **Establecer contraseña** i premem **Guardar**.
Fins que no surt aquest missatge, el jugador no existeix:

![Operación de LDAP exitosa. La cuenta se creó exitosamente.](captures/13-practica1-pixel-creat.png)

A l'arbre ja surt dins de `ou=jugadors`:

![Entrada uid=pixel a l'arbre amb el gidNumber 10002 i la carpeta /home/pixel](captures/14-practica1-pixel-arbre.png)

**Comprovació:** Busquem el jugador amb `ldapsearch`:

```
ldapsearch -x -LLL -H ldap://192.168.56.10 -b "ou=jugadors,dc=terracub,dc=cat" uid=pixel
```

```
dn: uid=pixel,ou=jugadors,dc=terracub,dc=cat
objectClass: posixAccount
objectClass: inetOrgPerson
objectClass: organizationalPerson
objectClass: person
loginShell: /bin/bash
homeDirectory: /home/pixel
uid: pixel
cn: Pixel
uidNumber: 10000
gidNumber: 10002
sn: Pixel
```

El `gidNumber` 10002 és el dels miners. La contrasenya no surt, perquè una
cerca anònima no la pot llegir.

## Pràctica 1 · Nivell 5: L'ordinador de joc

Al client comprovem que té adreça a la xarxa interna i que arriba al servidor.
Abans de canviar res, `getent passwd pixel` no respon: per a aquest ordinador,
en Pixel no existeix.

![El client amb l'adreça 192.168.56.110, el ping al servidor i getent passwd pixel sense resposta](captures/15-practica1-client-abans.png)

Instal·lem els paquets que fan de pont amb el servidor i fem que es creï la
carpeta personal de cada jugador la primera vegada que entri:

```
sudo apt install libnss-ldapd libpam-ldapd ldap-utils
sudo pam-auth-update --enable mkhomedir
```

La configuració dels paquets és aquesta:

| Dada | Valor |
|---|---|
| URI del servidor LDAP | `ldap://192.168.56.10/` |
| Base de cerca | `dc=terracub,dc=cat` |
| Serveis de noms | `passwd`, `group` i `shadow` |

**Comprovació:** Ara el client ja coneix en Pixel:

![getent i id mostren en Pixel, grep a /etc/passwd no respon, nsswitch.conf té ldap i su entra com a pixel](captures/16-practica1-client-unit-domini.png)

- `getent passwd pixel` respon amb la seva línia, que ve del servidor.
- `grep pixel /etc/passwd` no respon res, perquè en Pixel no és un usuari local.
- `id pixel` diu que el seu grup és `miners`.
- A `/etc/nsswitch.conf` les tres línies acaben en `ldap`.
- `su - pixel` accepta la contrasenya del domini i entra a `/home/pixel`.

## Pràctica 1 · Nivell 6: Entra en Pixel

A la pantalla d'inici del client premem **¿No está en la lista?**, escrivim
`pixel` i després la seva contrasenya:

![Pantalla d'inici del client demanant la contrasenya del jugador pixel](captures/17-practica1-gdm-pixel.png)

S'obre un escriptori nou, el d'en Pixel, en un ordinador que no té aquest
usuari al seu `/etc/passwd`. Obrim un terminal amb **Ctrl+Alt+T**:

![Terminal de pixel@client amb whoami i l'ordre estat](captures/18-practica1-pixel-whoami.png)

El prompt ja diu `pixel@client`: l'equip es diu `client`, com demana el
document inicial.

**Comprovació final:** Passem la revisió amb `estat` des de l'escriptori
d'en Pixel:

![Resultat de l'ordre estat amb totes les comprovacions OK i SERVIDOR ONLINE](captures/19-practica1-estat-servidor-online.png)

Les quinze comprovacions surten `[ OK ]` i la pantalla diu **SERVIDOR
ONLINE. Practica 1 superada.**

## Fonts

Els enllaços s'han comprovat el 26 de novembre de 2026.

- Imatges oficials d'Ubuntu 26.04 i la seva llista de comprovació:
  `https://releases.ubuntu.com/26.04/`
- Documentació d'Ubuntu Server, instal·lació bàsica i requisits:
  `https://documentation.ubuntu.com/server/tutorial/basic-installation/`
- Guia de l'instal·lador d'Ubuntu Server, pantalla a pantalla:
  `https://canonical-subiquity.readthedocs-hosted.com/en/latest/tutorial/screen-by-screen.html`
- Documentació d'Ubuntu Desktop 26.04, instal·lació:
  `https://documentation.ubuntu.com/desktop/en/latest/tutorial/install-ubuntu-desktop/`
- Manual de VirtualBox:
  `https://www.virtualbox.org/manual/`
