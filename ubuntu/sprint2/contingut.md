## Particions i sistemes de fitxers

Un disc nou no es pot fer servir directament: primer es **parteix** (es crea la taula
de particions), després es **formata** cada partició (se li posa un sistema de
fitxers) i finalment es **munta** en una carpeta de l'arbre de Linux.

### Conceptes bàsics

- **Disc**: el dispositiu sencer, físic o virtual (`/dev/sda`, `/dev/sdb`...).
- **Taula de particions**: l'índex al principi del disc que diu on comença i on
  acaba cada partició (MBR o GPT).
- **Partició**: un tros continu del disc que el sistema tracta com un disc
  independent (`/dev/sdb1`).
- **Sistema de fitxers**: l'estructura que es posa a la partició en formatar-la
  perquè s'hi puguin guardar fitxers i carpetes (ext4, NTFS, FAT32...).
- **Sector**: la unitat física més petita que el disc pot llegir o escriure (512
  bytes tradicionalment, 4096 bytes als discos moderns).
- **Bloc**: la unitat amb què treballa el sistema de fitxers, un grup de sectors
  consecutius (normalment 4096 bytes a ext4). Un fitxer sempre ocupa blocs sencers,
  encara que no els ompli del tot — l'espai que es perd es diu **fragmentació
  interna**.
- **Punt de muntatge**: la carpeta de l'arbre de Linux on s'entra al contingut
  d'una partició (`/var/particio1`). A Linux no hi ha lletres com `C:` o `D:`.

### El sector

Abans de tocar res, a classe hem mirat el sector amb el disc del propi
sistema (`sda`), amb ordres que només consulten i no canvien res:

```
lsblk -e7
sudo fdisk -l /dev/sda
```

![Terminal amb fdisk -l /dev/sda mostrant la taula GPT, sda1 i sda2, i la mida de sector de 512 bytes](captures/68-particions-sector-sda.png)

El disc té 104.857.600 sectors de 512 bytes cadascun: 104.857.600 × 512 =
53.687.091.200 bytes, els 50 GiB que surten a `lsblk`. La taula és **GPT**,
amb `sda1` d'1 MiB (partició d'arrencada) i `sda2` amb la resta (50 GiB,
on hi ha el sistema de fitxers arrel). `fdisk -l` dona a més la mida de
sector lògic i físic (512/512 en aquest disc virtual): als discos moderns
sol ser 512 bytes lògics i 4096 físics, però com que `sda` és un disc
virtual de VirtualBox, aquí els dos surten iguals.

### L'exercici del disc del servidor de l'acadèmia

A classe hem fet primer la demostració de la fragmentació interna amb un
fitxer de prova. He creat `prova.txt` amb només 5 bytes i he mirat la seva
mida amb diferents ordres:

![Mida real amb du -b i mida en blocs amb du -h](captures/38-particions-blocsize-dush-prova.png)

Amb `ls -l` i `du -b`/`du -bh` es veu la mida real del fitxer (5 bytes),
però amb `du -h`/`du -sh` surt 4,0K: el sistema de fitxers no reserva mai
menys d'un bloc sencer per a un fitxer, encara que només hi càpiguen 5
bytes. Ho he confirmat mirant la mida de bloc del disc:

![tune2fs mostrant la mida de bloc de 4096 bytes](captures/39-particions-blocsize-tune2fs.png)

`tune2fs -l /dev/sdb2 | grep Block` diu que la mida de bloc és de 4096
bytes, que són exactament els 4,0K que es veien amb `du -h`. Aquí és on es
nota la fragmentació interna: els 4091 bytes que sobren dins d'aquell bloc
es perden, no es poden fer servir per a cap altre fitxer.

![Llistat de la carpeta de l'usuari amb el fitxer de prova](captures/40-particions-blocsize-ls-home.png)

Una cosa que m'ha confós és que `prova.txt` surt com a propietat de `root`
(l'he creat amb `sudo`) però es troba dins de la carpeta de l'usuari
`alumnat`, no dins de `/root`:

![echo ~ com a root i com a alumnat](captures/41-particions-blocsize-echo-home.png)

Amb `echo ~` es veu que el `HOME` de `root` és `/root` i el de `alumnat` és
`/home/alumnat`, però `sudo` només canvia qui és el propietari del fitxer
que es crea, no la carpeta on es crea: el fitxer apareix allà on estava
situat el terminal en aquell moment, no al `HOME` de `root`.

### Pràctica guiada: particions MBR amb ext4 i NTFS

Aquesta és la pràctica guiada que hem fet pas a pas a la meva màquina
`ubuntu26original`. Abans de començar vaig apagar la màquina (no
suspendre-la) i vaig fer una instantània anomenada `abans-particions`, i
després vaig afegir un disc nou al controlador SATA: tipus VDI, reservat
dinàmicament, 2 GB, amb el nom `disc-particions`.

**Pas 2. Identificar el disc nou.** Amb la màquina engegada i un terminal
obert, vaig mirar quins discos hi havia:

```
lsblk -e7
sudo fdisk -l /dev/sdd
```

![lsblk -e7 i fdisk -l /dev/sdd mostrant el disc nou de 2 GiB sense particions](captures/70-particions-lsblk-sdd-nou.png)

El disc nou ha sortit com a `sdd` (a la meva màquina ja hi havia altres
discs afegits d'altres exercicis, per això no és `sdb`), de 2 GiB i sense
cap partició encara — `fdisk -l` no diu res de `Disklabel type` perquè
encara no té taula.

**Pas 3. Crear la taula de particions i les particions.** Amb `sudo fdisk
/dev/sdd` he creat una taula **MBR** (ordre `o`) amb dues particions
primàries: `sdd1` d'1 GiB i `sdd2` amb la resta (uns 1023 MiB), i després
li he canviat el tipus a la segona amb `t` i codi `7` (HPFS/NTFS/exFAT):

```
o
n
p
[Enter]
[Enter]
+1G
n
p
[Enter]
[Enter]
[Enter]
t
2
7
p
w
```

![fdisk -l /dev/sdd després de desar, amb sdd1 de 1G tipus Linux i sdd2 de 1023M tipus HPFS/NTFS/exFAT](captures/71-particions-fdisk-l-sdd-taula.png)

`fdisk` no escriu res al disc fins que no es prem `w`: amb `q` s'hauria
sortit sense desar cap canvi. La primera partició comença al sector 2048
(el primer MiB es deixa lliure per a la taula i per alinear), i com que
`sdd1` ocupa exactament 2.097.152 sectors (1 GiB), `sdd2` ja només pot
començar a partir del sector 2.099.200.

**Pas 4. Formatar les particions.** `sdd1` amb `ext4` i mida de bloc de
2048 bytes (en comptes del 4096 per defecte, per veure que es pot triar),
i `sdd2` amb `NTFS`:

```
sudo mkfs.ext4 -b 2048 -L particio1 /dev/sdd1
sudo mkfs.ntfs -f -L particio2 /dev/sdd2
lsblk -f /dev/sdd
sudo tune2fs -l /dev/sdd1 | grep "Block size"
```

![lsblk -f mostrant sdd1 com ext4 i sdd2 com ntfs, cadascuna amb etiqueta i UUID, i tune2fs confirmant el Block size de 2048](captures/72-particions-format-ext4-ntfs.png)

**Pas 5. Muntar a mà i comprovar.** Primer he creat els punts de muntatge
i he fet l'experiment de què passa amb un fitxer que ja hi havia abans de
muntar:

```
sudo mkdir -p /var/particio1 /var/particio2
sudo touch /var/particio1/abans_de_muntar.txt
ls /var/particio1
sudo mount -t ext4 /dev/sdd1 /var/particio1
ls /var/particio1
sudo mount -t ntfs-3g /dev/sdd2 /var/particio2
df -hT | grep sdd
```

![abans de muntar surt abans_de_muntar.txt, després de muntar només lost+found, i df -hT amb les dues particions muntades](captures/73-particions-muntar-abans-despres.png)

El fitxer `abans_de_muntar.txt` no s'ha esborrat: continua existint al
disc del sistema, només que ara queda amagat sota la partició que hi he
muntat a sobre. El `lost+found` és una carpeta que crea `ext4` per si
`fsck` hagués de recuperar trossos de fitxers. A `df -hT`, `sdd2` surt amb
el tipus `fuseblk` perquè l'NTFS es munta a través de FUSE amb el
programa `ntfs-3g`, no amb un driver natiu del nucli.

Després he escrit un fitxer com a usuari normal i he desmuntat per
comprovar que `abans_de_muntar.txt` torna a aparèixer:

```
sudo chown widad:widad /var/particio1
echo "hola" > /var/particio1/prova.txt
cd ~
sudo umount /var/particio1
ls /var/particio1
```

![després de fer umount, abans_de_muntar.txt torna a aparèixer a /var/particio1](captures/74-particions-umount-reapareix-abans.png)

He tret l'`abans_de_muntar.txt` (ja havia fet la seva funció de
demostració) i he desmuntat també `sdd2` abans de passar al muntatge
permanent.

**Pas 6. Muntatge permanent amb `/etc/fstab`.** Primer una còpia de
seguretat de `/etc/fstab` (un error aquí pot deixar la màquina sense
arrencar) i l'UUID de cada partició:

```
sudo cp /etc/fstab /etc/fstab.bak
sudo blkid /dev/sdd1 /dev/sdd2
```

![blkid mostrant l'UUID i l'etiqueta de sdd1 i sdd2](captures/75-particions-blkid-uuid.png)

Amb els UUID he afegit aquestes dues línies a `/etc/fstab`:

```
UUID=ac70f431-53b6-4d35-8bc7-2965d7669838   /var/particio1   ext4      defaults,nofail                     0   2
UUID=4001A4953737383A                       /var/particio2   ntfs-3g   defaults,nofail,uid=1000,gid=1000   0   0
```

![les dues línies noves afegides al final de /etc/fstab](captures/76-particions-fstab-linies-noves.png)

He fet servir l'UUID i no `/dev/sdd1` perquè el nom `sdd` depèn de l'ordre
en què el sistema detecta els discos: si en trec o en poso un altre, la
partició pot acabar dient-se `sde` i l'entrada de `fstab` muntaria el que
no toca (o fallaria). L'UUID es crea en formatar i no canvia mai.

Abans de reiniciar, ho he comprovat sense arriscar-me:

```
sudo systemctl daemon-reload
sudo findmnt --verify
sudo mount -a
df -hT | grep sdd
```

![findmnt --verify amb 0 errors (només avisos sobre ntfs-3g, que no són greus) i mount -a muntant les dues particions sense queixar-se](captures/77-particions-findmnt-mount-a.png)

`findmnt --verify` ha donat 0 errors de sintaxi i només avisos, el de
`ntfs-3g` inclòs (és normal, el nucli no porta suport natiu per escriure
NTFS, per això es fa servir FUSE). Amb `mount -a` les dues particions
s'han muntat soles sense dir res, que vol dir que `fstab` és correcte.

Finalment, el moment de la veritat — reiniciar i comprovar que es munta
tot sol:

```
sudo reboot
df -hT | grep sdd
ls -l /var/particio1 /var/particio2
```

![després de reiniciar, df -hT mostra sdd1 i sdd2 muntades sense haver fet cap mount, i ls -l ensenya prova.txt de l'usuari widad dins de particio1](captures/78-particions-reboot-fstab-persistent.png)

Després de reiniciar, `/var/particio1` i `/var/particio2` ja hi són
muntades soles, sense haver escrit cap ordre `mount`. El `prova.txt` que
havia escrit al Pas 5 continua allà i és propietat de l'usuari `widad`
gràcies al `uid`/`gid` que vaig posar a les opcions de `sdd2`.

### L'exercici del disc de 3 GB

Vaig afegir un disc nou al controlador SATA de la màquina virtual. La
primera vegada el vaig crear amb una mida equivocada (4 MB en comptes de
3 GB) i, a sobre, com a mida fixa, que no es pot redimensionar; el vaig
haver d'eliminar i tornar a crear bé, com a **assignat dinàmicament** i
amb 3072 MB:
```
sudo fdisk -l /dev/sdc
```
```
Disco /dev/sdc: 3,84 GiB, 4120576000 bytes, 8048000 sectores
```

Amb el disc ja bé, vaig crear la taula de particions **GPT** i les quatre
particions amb `sudo fdisk /dev/sdc` (ordre `g` per la taula, `n` per cada
partició nova):
```
g
n [Enter] [Enter] +1G
n [Enter] [Enter] +1G
n [Enter] [Enter] +512M
n [Enter] [Enter] [Enter]
```

![Terminal creant la taula GPT i les particions sdc1 i sdc2 d'1 GiB cadascuna](captures/48-particions-fdisk-sdc1-sdc2-creades.png)

Després vaig canviar el tipus de la partició 3 a **Microsoft basic data**
i el de la 4 a **Linux swap** (ordre `t`, i `L` per buscar el número de
cada tipus a la llista). El resultat final, abans de desar:
```
p
```
```
Dispositiu   Comienzo    Final  Sectores Tamaño Tipo
/dev/sdc1        2048  2099199   2097152     1G Sistema de ficheros de Linux
/dev/sdc2     2099200  4196351   2097152     1G Sistema de ficheros de Linux
/dev/sdc3     4196352  5244927   1048576   512M Datos básicos de Microsoft
/dev/sdc4     5244928  8046591   2801664   1,3G Linux swap
```

![Taula de particions GPT completa amb les 4 particions i els seus tipus](captures/49-particions-taula-gpt-completa.png)

Amb `w` ho vaig desar al disc.

En voler formatar les particions, totes quatre em van sortir com a
"aparentement en ús pel sistema" (ni `partprobe` ni mirar amb `fuser` qui
les tenia bloquejades hi van trobar cap procés), així que vaig haver de
reiniciar la màquina. Després del reinici ja es van poder formatar sense
problema:
```
sudo mkfs.ext4 -b 4096 -L projectes /dev/sdc1
sudo mkfs.ext4 -b 1024 -L petits /dev/sdc2
```

![Terminal formatant sdc1 amb ext4 i blocs de 4096](captures/50-particions-mkfs-ext4-sdc1.png)

![Terminal formatant sdc2 amb ext4 de blocs d'1024 i començant sdc3 amb vfat](captures/51-particions-mkfs-ext4-sdc2-vfat-sdc3.png)

Vaig acabar de formatar la partició 3 (FAT32) i activar la 4 com a swap:
```
sudo mkfs.vfat -F 32 -n INTERCANVI /dev/sdc3
sudo mkswap -L swapextra /dev/sdc4
sudo swapon /dev/sdc4
sudo mkdir -p /srv/projectes /srv/petits /mnt/intercanvi
```

![Terminal formatant sdc3 amb FAT32, activant la swap a sdc4 i creant els punts de muntatge](captures/52-particions-mkfs-vfat-mkswap-swapon.png)

Per muntar-ho de forma permanent, vaig consultar el UUID de cada partició i
afegir-los a `/etc/fstab`:
```
sudo blkid /dev/sdc1 /dev/sdc2 /dev/sdc3 /dev/sdc4
sudo nano /etc/fstab
```

![Editant /etc/fstab amb nano, afegint les quatre línies noves](captures/53-particions-fstab-nano.png)

```
UUID=2b2c18b6-5eb8-40d8-b5c6-b94d0c2f9178  /srv/projectes    ext4  defaults,nofail                             0 2
UUID=ab7233d1-c20e-41d5-ab52-a1f52a18259b  /srv/petits       ext4  defaults,nofail                             0 2
UUID=266D-A34D                             /mnt/intercanvi   vfat  defaults,nofail,uid=1000,gid=1000,umask=022  0 0
UUID=8413f71b-89d9-40d7-b1ee-de828bd0e7ed  none              swap  sw,nofail                                   0 0
```

Després ho vaig comprovar sense reiniciar:
```
sudo systemctl daemon-reload
sudo findmnt --verify
sudo mount -a
df -hT | grep sdc
```

![findmnt --verify amb només avisos, mount -a i df -hT mostrant les tres particions muntades](captures/54-particions-findmnt-mount-df.png)

`findmnt --verify` només va donar dos avisos normals (tenir dues entrades
de swap amb `none` com a destí, i l'avís de l'swap.img que ja hi havia
abans d'Ubuntu), cap error. `df -hT` confirma que `sdc1`, `sdc2` i `sdc3`
ja estan muntats al seu lloc.

Amb `cat /etc/fstab` vaig revisar que les quatre línies havien quedat bé:

![cat /etc/fstab mostrant les quatre línies noves senceres](captures/55-particions-cat-fstab.png)

I amb `swapon --show` vaig confirmar que la swap nova ja estava activa:
```
swapon --show
```

![swapon --show mostrant /dev/sdc4 de 1,3G actiu com a swap](captures/56-particions-swapon-show.png)

Vaig fer la prova final reiniciant la màquina:
```
sudo reboot
```
```
df -hT | grep sdc
swapon --show
```

![Després de reiniciar, df -hT i swapon --show mostrant-ho tot muntat i actiu sense fer res més](captures/57-particions-reinici-df-swapon.png)

Tot es munta sol després de reiniciar, sense haver de fer `mount -a` a mà
ni tornar a activar la swap: les tres particions (`sdc1`, `sdc2`, `sdc3`)
surten muntades i `sdc4` surt activa com a swap.

Per acabar, vaig fer l'experiment de fragmentació interna: crear 1000
fitxers de 100 bytes a cada partició ext4 i comparar l'espai real amb
l'espai ocupat:
```
sudo chown $USER:$USER /srv/projectes /srv/petits
cd /srv/projectes
for i in $(seq 1 1000); do head -c 100 /dev/urandom > fitxer_$i; done
cd /srv/petits
for i in $(seq 1 1000); do head -c 100 /dev/urandom > fitxer_$i; done
cd ~
```

![Terminal creant els 1000 fitxers a /srv/projectes i /srv/petits](captures/58-particions-fragmentacio-crear-fitxers.png)

```
du -sh /srv/projectes /srv/petits
du -sh --apparent-size /srv/projectes /srv/petits
```

![du -sh (espai ocupat) i du -sh --apparent-size (mida real) de les dues carpetes](captures/59-particions-fragmentacio-du-resultats.png)

| Partició | Bloc | Mida real | Espai ocupat | Espai perdut |
|---|---|---|---|---|
| /srv/projectes | 4096 | 98K | 4,0M | ~3,9M |
| /srv/petits | 1024 | 98K | 1,1M | ~1,0M |

Amb les mateixes dades (1000 fitxers de 100 bytes), la partició amb blocs
de 4096 bytes en perd molts més perquè cada fitxer deixa 3996 bytes buits
dins del seu bloc, mentre que amb blocs d'1024 només en deixa 924. Per
això els blocs petits van millor per a moltes dades petites, i els blocs
grans per a fitxers grans (on el cost de gestionar més blocs pesa més que
l'espai perdut).

### Preguntes

**1. Quina mida té el disc en bytes, en sectors i en GB decimals? Quines
ordres has fet servir?**

Amb `sudo fdisk -l /dev/sdc` i `lsblk -e7` vaig veure que el disc fa
4.120.576.000 bytes, 8.048.000 sectors (de 512 bytes) i 3,84 GiB en
binari. En GB decimals són 4.120.576.000 / 1.000.000.000 = **4,12 GB**.

**2. Amb MBR, podries haver fet aquestes quatre particions? I una
cinquena?**

Sí: MBR permet fins a 4 particions primàries, així que les 4 d'aquest
exercici hi càpien totes com a primàries. Per a una cinquena, no
directament: una de les quatre primàries s'hauria de convertir en
**estesa** i crear-hi la cinquena com a lògica (`sdc5`). Amb GPT, com el
que he fet servir, no cal: en permet fins a 128 sense necessitat
d'estendre res.

**3. Omple la taula i explica per què les dues particions ocupen tan
diferent amb les mateixes dades.**

La taula ja és més amunt. Totes dues guarden els mateixos 1000 fitxers
de 100 bytes (98 K reals en total), però `/srv/projectes` (blocs de 4096)
ocupa 4,0 M perquè cada fitxer, per petit que sigui, reserva un bloc
sencer de 4096 bytes; `/srv/petits` (blocs d'1024) només ocupa 1,1 M
perquè el seu bloc és 4 vegades més petit i, per tant, desaprofita molt
menys espai per fitxer.

**4. Per a quin tipus de fitxers triaries blocs de 4096? I de 1024?**

Blocs de 4096 per a fitxers grans (vídeos, bases de dades, imatges de
disc): són més ràpids perquè calen menys blocs per gestionar el mateix
fitxer. Blocs d'1024 per a moltes dades petites (codi font, correu,
fitxers de configuració): es perd molt menys espai per fragmentació
interna.

**5. Per què fem servir l'UUID a `/etc/fstab`? Per a què serveix
`nofail`?**

Perquè el nom del disc (`/dev/sdc`) pot canviar si s'afegeix o es treu
algun altre disc (podria passar a dir-se `/dev/sdd`, per exemple),
mentre que l'UUID es crea en formatar la partició i no canvia mai. I
`nofail` fa que la màquina arrenqui igualment encara que aquell disc no
hi sigui en aquell moment, en comptes de quedar-se penjada esperant-lo.

**6. Per què la swap no té punt de muntatge? Com comproves que està
activa?**

Perquè la swap no té un sistema de fitxers amb carpetes a dins: el nucli
la fa servir directament com a memòria addicional, no com un espai on
guardar fitxers llegibles; per això el seu punt de muntatge és `none`.
Es comprova que està activa amb `swapon --show` (o `free -h`).

## Recuperació de fitxers després d'un formateig

Pràctica independent per comprovar que formatar un disc no esborra els fitxers
de seguida: només esborra l'índex que diu on és cadascun.

### Preparació: tres fitxers de prova

Vaig crear la carpeta `~/practica` i hi vaig posar tres fitxers: una foto i un PDF
copiats amb l'aplicació Fitxers, i un text creat directament des del terminal amb
`echo`:
```
echo "El meu secret és que m'encanta la pizza amb pinya" > notes.txt
```

![Terminal amb ls -l mostrant apunts.pdf, foto.jpg i notes.txt dins de la carpeta practica](captures/01-recuperacio-ls-tres-fitxers.png)

Després en vaig calcular el hash amb `sha256sum`, per poder comprovar més endavant
que els fitxers recuperats són exactament els mateixos:
```
sha256sum foto.jpg apunts.pdf notes.txt > originals.sha
cat originals.sha
```

![Terminal amb sha256sum i cat originals.sha mostrant els tres hashes](captures/02-recuperacio-hashes-originals.png)

### Creació del disc virtual

Vaig crear un fitxer de 200 MB ple de zeros, que fa de disc durant tota la
pràctica:
```
dd if=/dev/zero of=disc.img bs=1M count=200 status=progress
ls -lh disc.img
```

![Terminal amb dd creant disc.img de 200 MB i ls -lh confirmant la mida](captures/03-recuperacio-disc-img-creat.png)

### Formatar, muntar i copiar-hi els fitxers

Vaig formatar el disc virtual amb ext4:
```
mkfs.ext4 disc.img
```

![Terminal amb mkfs.ext4 formatant disc.img](captures/04-recuperacio-mkfs-ext4.png)

Després el vaig muntar i hi vaig copiar els tres fitxers:
```
sudo mkdir -p /mnt/prova
sudo mount -o loop disc.img /mnt/prova
sudo cp foto.jpg apunts.pdf notes.txt /mnt/prova/
ls -l /mnt/prova
```

![Terminal muntant el disc, copiant-hi els fitxers i fent ls -l mostrant els tres fitxers i lost+found](captures/05-recuperacio-mount-copy-ls.png)

### Formateig d'alt nivell

Vaig desmuntar el disc i el vaig tornar a formatar (com si volgués reutilitzar un
USB), confirmant l'avís perquè ja tenia un sistema de fitxers:
```
sudo umount /mnt/prova
mkfs.ext4 -E nodiscard disc.img
```
Després vaig muntar-lo de nou per veure què hi quedava:
```
sudo mount -o loop disc.img /mnt/prova
ls -l /mnt/prova
sudo umount /mnt/prova
```

![Terminal reformatant disc.img i mostrant que només queda lost+found](captures/06-recuperacio-reformat-disc-buit.png)

Els fitxers han desaparegut de l'índex i el disc sembla buit, però encara hi
són físicament — això ho vaig comprovar al pas següent amb `photorec`.

### Recuperació amb photorec

Vaig executar `photorec` sobre el disc, sense necessitar l'índex que s'havia
esborrat:
```
photorec /d recup /cmd disc.img options,fileopt,everything,enable,search
```
![Terminal executant photorec i ls recup.1 mostrant els primers fitxers .dovecot (falsos positius)](captures/79-recuperacio-photorec-recup1-dovecot.png)

Com que vaig activar la recuperació de **tots** els tipus de fitxer
(`everything`), `photorec` també va interpretar com a vàlids molts blocs buits
del disc (zeros) com si fossin capçaleres d'un format de correu (`.dovecot`),
cosa que va generar milers de falsos positius. A més, `photorec` crea una
carpeta nova cada cert nombre de fitxers trobats, així que en comptes d'una sola
carpeta `recup.1` en van sortir sis:
```
ls -d recup.*
```

![Terminal amb ls -d recup.* mostrant les carpetes recup.1 a recup.6](captures/07-recuperacio-ls-recup-carpetes.png)

Per acabar, vaig tornar a muntar el disc (reformatant-lo de nou, com si
tornés a començar) per deixar-ho tot ben documentat pas a pas:

```
sudo mount -o loop disc.img /mnt/prova
sudo cp foto.jpg apunts.pdf notes.txt /mnt/prova/
ls -l /mnt/prova
```

![Muntant disc.img de nou i copiant-hi els tres fitxers originals](captures/80-recuperacio-redo-mount-copy.png)

```
sudo umount /mnt/prova
mkfs.ext4 -E nodiscard disc.img
sudo mount -o loop disc.img /mnt/prova
ls -l /mnt/prova
sudo umount /mnt/prova
```

![Després de reformatar, el disc muntat només ensenya lost+found: l'índex ha desaparegut](captures/81-recuperacio-redo-reformat-buit.png)

Amb el disc ja buit d'índex, vaig tornar a llançar `photorec` i vaig
comparar cada fitxer recuperat amb els hashes originals, en comptes de
mirar-los un per un a ull:

```
grep -f <(cut -d" " -f1 originals.sha) /tmp/recup_hashes.txt
```

![grep trobant el hash de foto.jpg entre els fitxers recuperats](captures/82-recuperacio-redo-hash-foto-trobada.png)

El hash de `foto.jpg` coincideix exactament amb `recup.4/f0262352.webp`:
`photorec` ha recuperat els bytes correctes, només que amb una extensió
equivocada (`.webp` en lloc de `.jpg`, perquè ha confós la capçalera). En
canvi, el hash d'`apunts.pdf` **no surt enlloc** entre els recuperats:
el PDF no s'ha pogut recuperar, probablement perquè els seus blocs van
quedar barrejats amb tants falsos positius que `photorec` no n'ha trobat
mai la capçalera `%PDF` intacta.

El text de `notes.txt` sí que es troba, encara que `photorec` no el
reconegui com a fitxer (un `.txt` no té cap capçalera que el delati):
buscant-lo directament dins del disc amb `strings`:

```
strings disc.img | grep 'pizza amb pinya'
```

![strings i grep trobant la frase de notes.txt directament dins del disc.img](captures/83-recuperacio-redo-strings-grep-text.png)

Finalment, la prova que demostra per què cal esborrar de veritat un disc
abans de llençar-lo o vendre'l: vaig omplir tot `disc.img` de zeros i vaig
repetir les mateixes comprovacions:

```
dd if=/dev/zero of=disc.img bs=1M count=200 conv=notrunc status=progress
strings disc.img | grep -c 'pizza amb pinya'
photorec /d recup /cmd disc.img options,fileopt,everything,enable,search
grep -f <(cut -d" " -f1 originals.sha) /tmp/post_zero.txt
```

![Després d'omplir el disc de zeros: 0 coincidències de text i cap fitxer recuperat coincideix amb els originals](captures/84-recuperacio-redo-zero-fill-res.png)

`photorec` encara "troba" milers de fitxers, però només són blocs de
zeros que torna a confondre amb capçaleres `.dovecot` (el mateix fals
positiu d'abans) — cap d'ells coincideix amb els hashes originals, i la
cerca de text ja no troba la frase enlloc. Això confirma la idea de tota
la pràctica: formatar només esborra l'índex (per això es podia recuperar
la foto i el text sencers), però omplir el disc de zeros de veritat
sobreescriu les dades i aleshores ja no hi ha res a recuperar.

També he instal·lat el paquet `testdisk` (que porta el `photorec`) en un
altre ordinador, per tenir-lo a mà per si el faig servir en aquesta part:

![Terminal instal·lant el paquet testdisk amb apt](captures/42-recuperacio-install-testdisk.png)

### Repetició de la pràctica a l'ordinador de l'institut

Vaig continuar aquesta part a l'ordinador de l'institut, repetint des de
zero la preparació perquè és una màquina diferent del meu portàtil. Vaig
crear la carpeta `~/practica` i hi vaig tornar a posar els mateixos tres
fitxers:
```
mkdir -p ~/practica
cd ~/practica
pwd
```

![Terminal creant i entrant a la carpeta practica, amb pwd confirmant el camí](captures/43-recuperacio-insebre-mkdir-practica.png)

```
echo "El meu secret és que m'encanta la pizza amb pinya" > notes.txt
```

![Terminal creant notes.txt amb echo](captures/44-recuperacio-insebre-echo-notes.png)

![Terminal amb ls -l mostrant apunts.pdf, foto.jpg i notes.txt dins de practica](captures/45-recuperacio-insebre-ls-tres-fitxers.png)

Després vaig tornar a crear i formatar el disc virtual de 200 MB:
```
dd if=/dev/zero of=disc.img bs=1M count=200 status=progress
ls -lh disc.img
mkfs.ext4 disc.img
```

![Terminal creant disc.img de 200 MB amb dd](captures/46-recuperacio-insebre-dd-disc-img.png)

![Terminal formatant disc.img amb mkfs.ext4](captures/47-recuperacio-insebre-mkfs-ext4.png)

Vaig muntar el disc i copiar-hi els tres fitxers, exactament igual que a
la primera vegada:

```
sudo mkdir -p /mnt/prova
sudo mount -o loop disc.img /mnt/prova
sudo cp foto.jpg apunts.pdf notes.txt /mnt/prova/
ls -l /mnt/prova
```

![Muntant disc.img i copiant-hi els tres fitxers originals, a l'ordinador de l'institut](captures/85-recuperacio-institut-mount-copy.png)

Després el vaig desmuntar i reformatar, com si el volgués reutilitzar:

```
sudo umount /mnt/prova
mkfs.ext4 -E nodiscard disc.img
sudo mount -o loop disc.img /mnt/prova
ls -l /mnt/prova
sudo umount /mnt/prova
```

![Després de reformatar, el disc només ensenya lost+found](captures/86-recuperacio-institut-reformat-buit.png)

Amb el disc buit d'índex, vaig llançar `photorec` i comparar els fitxers
recuperats amb els hashes originals:

```
photorec /d recup /cmd disc.img options,fileopt,everything,enable,search
sha256sum recup.*/* > /tmp/recup_inst.txt
grep -f <(cut -d" " -f1 originals.sha) /tmp/recup_inst.txt
```

![grep trobant el hash de foto.jpg entre els fitxers recuperats, a l'ordinador de l'institut](captures/87-recuperacio-institut-hash-foto-trobada.png)

En aquest ordinador `photorec` només ha creat una carpeta (`recup.1`, amb
només 3 fitxers) en comptes de les sis plenes de falsos positius que vaig
tenir al meu portàtil — cada disc té un historial de dades diferent i això
canvia quants blocs buits es confonen amb capçaleres vàlides. Tot i així,
el resultat és el mateix: el hash de `foto.jpg` torna a coincidir exacte
(amb l'extensió canviada a `.webp`), i el d'`apunts.pdf` no hi surt enlloc.

El text de `notes.txt` també es troba directament dins del disc:

```
strings disc.img | grep 'pizza amb pinya'
```

![strings i grep trobant la frase de notes.txt, a l'ordinador de l'institut](captures/88-recuperacio-institut-strings-grep-text.png)

I, com a l'altre ordinador, després d'omplir `disc.img` de zeros ja no es
troba ni el text ni cap fitxer que coincideixi amb els originals:

```
dd if=/dev/zero of=disc.img bs=1M count=200 conv=notrunc status=progress
strings disc.img | grep -c 'pizza amb pinya'
photorec /d recup /cmd disc.img options,fileopt,everything,enable,search
grep -f <(cut -d" " -f1 originals.sha) /tmp/post_zero_inst.txt
```

![Després del zero-fill: 0 coincidències de text i cap fitxer recuperat coincideix amb els originals](captures/89-recuperacio-institut-zero-fill-res.png)

La conclusió és la mateixa a les dues màquines: formatar només esborra
l'índex (per això es podia recuperar tot), però el zero-fill sobreescriu
les dades de veritat i ja no deixa res a recuperar.

## Gestió de processos

Missió «El servidor va lent»: com a administrador d'un servidor Ubuntu, cal
trobar quins processos sospitosos hi ha, investigar-los amb `ps`, passar la
descàrrega legítima a segon pla, donar-li prioritat i neutralitzar els intrusos.

Conceptes clau: un **procés** és un programa mentre s'executa, amb un **PID**
(identificador únic) i un **PPID** (el PID del seu procés pare); si el pare
acaba abans, el procés queda orfe i l'adopta `systemd`. Un procés en **primer
pla** ocupa el terminal; en **segon pla** (`&`) el deixa lliure. Els **senyals**
(`SIGTERM`, `SIGKILL`, `SIGSTOP`, `SIGCONT`...) serveixen per demanar-li a un
procés que acabi, que es pari o que continuï. La **prioritat** (`nice`/`renice`)
decideix quant de CPU rep un procés quan n'hi ha diversos competint.

Vaig crear la carpeta `~/missio` i els cinc scripts del sabotatge (`minador`,
`espia`, `backup_nocturn`, `descarrega.sh` i `sospitosos.sh`), els vaig fer
executables amb `chmod +x` i vaig engegar el sabotatge amb `./sospitosos.sh`:

![Terminal amb ls -l mostrant els cinc scripts amb permís d'execució, i la sortida de sospitosos.sh](captures/60-processos-sospitosos-engegats.png)

### Reconeixement: on s'amaguen els sospitosos

Amb `pstree -p $USER` vaig buscar els sospitosos a l'arbre de processos i no
els vaig trobar penjats del meu `bash`: havien quedat **orfes** (el
`sospitosos.sh` que els va crear ja havia acabat) i els havia adoptat el
`systemd --user` de la meva sessió, exactament com diu la teoria.

![pstree -p $USER filtrat: backup_nocturn, espia i els dos minador pengen directament de systemd](captures/61-processos-pstree-systemd.png)

### Qui consumeix més CPU

Amb `top` vaig veure que els dos `minador` eren els processos que més CPU
feien servir, repartint-se-la al 50% cadascun perquè els vaig engegar amb
`taskset -c 0`, forçats a compartir la mateixa CPU. Filtrant `top` pels seus
dos PID (`top -b -n 1 -p PID1,PID2`) es veu clarament:

![Pantalla de top filtrada pels dos minador, cadascun al 50% de CPU](captures/62-processos-top-minadors.png)

### Filtrar amb ps i pgrep

Amb `pgrep -l 'minador|espia|backup'` vaig trobar els PID dels quatre
sospitosos alhora, i amb
`ps -o pid,ppid,user,stat,etime,%cpu,comm -C minador,espia,backup_nocturn`
vaig veure que tots quatre tenen el mateix **PPID**; comprovant-lo amb
`ps -o pid,comm -p` surt `systemd`, confirmant el que ja havia vist amb
`pstree`.

![Sortida de pgrep -l i ps -o ...-C confirmant que el pare de tots els sospitosos és systemd](captures/63-processos-pgrep-ps-filtrat.png)

### Primer pla, segon pla i prioritat

A un segon terminal vaig deixar `watch -n 1 cat progres.txt` mostrant el
progrés d'una descàrrega legítima (`descarrega.sh`). Al primer terminal la
vaig engegar en primer pla: el terminal va quedar ocupat i el percentatge
pujava. Amb `Ctrl+Z` la vaig deixar **aturada** (`[1]+ Aturat`) i el
percentatge es va congelar; amb `jobs -l` en vaig apuntar el PID. Després la
vaig fer continuar en segon pla amb `bg %1` (torna a pujar el percentatge i
el terminal queda lliure), la vaig tornar a primer pla amb `fg %1`, i
finalment la vaig deixar definitivament en segon pla fent `Ctrl+Z` una altra
vegada i `bg %1`. `jobs` confirma que queda **Funcionant**:

![Seqüència completa: ./descarrega.sh, Ctrl+Z, jobs -l, bg, fg, Ctrl+Z, bg i jobs, amb el progrés pujant a l'altre terminal](captures/64-processos-fg-bg-ctrlz.png)

Vaig intentar pujar la prioritat de la descàrrega amb `renice -n -10`, però
com a usuari normal em va sortir "S'ha denegat el permís": només `root` pot
pujar la prioritat d'un procés. En lloc de fer servir `sudo`, vaig aplicar el
pla alternatiu de **baixar** la dels dos `minador` amb `renice -n 19 -p`. El
resultat és el mateix: la descàrrega passa a fer servir el 100% d'una CPU
(els `minador` queden a `NI 19`) i el percentatge puja molt més ràpid:

![top després del renice: la descàrrega al 100% de CPU i els minador baixats a NI 19](captures/65-processos-renice-prioritat.png)

### Neutralitzar els intrusos

Vaig matar els dos `minador` amb `kill` (SIGTERM) i van desaparèixer a la
primera. Amb l'**espia** no va funcionar: `pgrep -l espia` el seguia
mostrant després del `kill` perquè el seu `trap` li fa ignorar el SIGTERM;
només va desaparèixer amb `kill -9` (SIGKILL, que no es pot ignorar). Al
`backup_nocturn`, que és un procés legítim, no el vaig matar: el vaig posar
en pausa amb `kill -STOP` (estat `T`) i el vaig fer continuar amb
`kill -CONT` (torna a l'estat `S`, dormint normal):

![L'espia sobreviu al kill normal i desapareix amb kill -9; el backup_nocturn passa d'estat T a S](captures/66-processos-kill-sigterm-sigkill.png)

### Que la descàrrega no es perdi

Vaig obrir un terminal nou i hi vaig engegar una descàrrega en segon pla,
**sense** `nohup`. En tancar la finestra, el procés va morir a l'instant: el
`SIGHUP` que envia el terminal en tancar-se el va matar perquè no l'estava
ignorant. Vaig repetir-ho amb `nohup ./descarrega.sh &`: en tancar la
finestra, aquesta vegada la descàrrega **va continuar**, adoptada per
`systemd` igual que els sospitosos inicials. Un `pstree -ps` fet mentre
encara corria ho confirma: `systemd(1)──systemd(2773)──descarrega.sh`, i
l'altre terminal va acabar mostrant "ubuntu.iso COMPLETADA" encara que la
finestra que l'havia engegat ja no existia:

![pstree -ps confirmant que el pare és systemd, i l'altre terminal mostrant la descàrrega COMPLETADA](captures/67-processos-nohup-completada.png)

Per acabar vaig matar tots els processos de la missió que encara quedaven
amb `pkill 'minador|espia|backup_nocturn|descarrega'` i vaig comprovar amb
`pgrep` que no en quedava cap.

## Gestió d'usuaris i grups

Missió «PixelForge» (1a part): aquesta setmana arriben treballadors nous a
l'estudi i jo, com a administradora, he d'anar creant, modificant i
esborrant usuaris i grups seguint una guia pas a pas, sense fer-ho tot a
cop d'intuïció.

Cada usuari té un nom, un número (**UID**, `0` és `root`, de l'1 al 999 són
usuaris del sistema i a partir de 1000 són persones) i un grup principal.
Un grup té un nom i un número (**GID**) i serveix per donar permisos a
diverses persones alhora. Gairebé totes les ordres que toquen usuaris i
grups necessiten `sudo`.

**Nivell 0.** Abans de tocar res, vaig mirar qui era i on era:
```
whoami
id
grep widad /etc/passwd
tail -5 /etc/passwd
```

![Terminal amb whoami, id, grep widad /etc/passwd i tail -5 /etc/passwd](captures/90-usuarisgrups-whoami-id-passwd.png)

El meu UID és 1000 (sóc la primera usuària persona), i a `tail` surten
usuaris de serveis amb UID per sota de 1000 (`vboxadd`, `mysql`, `sshd`),
amb `/bin/false` o `/usr/sbin/nologin` com a shell perquè no són persones
que hagin d'iniciar sessió.

Després vaig comprovar qui pot llegir `/etc/shadow` (només `root`, amb
`sudo`), qui és del grup `sudo`, i què hi ha a la carpeta model `/etc/skel`
(els fitxers que es copien a cada usuari nou):
```
cat /etc/shadow
sudo grep widad /etc/shadow
getent group sudo
ls -a /etc/skel
```

![cat /etc/shadow denegat, sudo grep mostrant la línia xifrada, getent group sudo i ls -a /etc/skel](captures/91-usuarisgrups-shadow-sudo-skel.png)

Pel repte 0, vaig buscar el shell i la carpeta de `root` i el GID del grup
`users`:
```
grep root /etc/passwd
getent group users
```

![grep root /etc/passwd (shell /bin/bash, carpeta /root) i getent group users (GID 100)](captures/92-usuarisgrups-repte0-root-users.png)

**Nivell 1.** Vaig crear la Núria amb `useradd` sense cap opció, per veure
l'error que cal evitar: surt sense shell de debò (`/bin/sh`) i sense
carpeta personal.
```
sudo useradd nuria
grep nuria /etc/passwd
ls /home
```

![useradd nuria sense opcions: shell /bin/sh i sense carpeta a /home](captures/93-usuarisgrups-nuria-correcta.png)

La vaig esborrar i tornar a crear bé, amb carpeta (`-m`), shell `/bin/bash`
(`-s`) i nom complet (`-c`), i li vaig posar la contrasenya de la missió:
```
sudo userdel nuria
sudo useradd -m -s /bin/bash -c "Nuria Vidal" nuria
sudo passwd nuria
grep nuria /etc/passwd
sudo ls -a /home/nuria
```

Amb en Pau vaig fer servir `adduser` en comptes de `useradd`: demana la
contrasenya i el nom complet interactivament i ho crea tot sol (grup
personal, carpeta, fitxers de `/etc/skel`):
```
sudo adduser pau
```

![adduser pau preguntant contrasenya i nom complet, confirmant amb S](captures/94-usuarisgrups-pau-adduser.png)

En Marc el vaig tornar a crear amb `useradd -m -s /bin/bash -c`, ara que ja
sabia quines opcions calien:
```
sudo useradd -m -s /bin/bash -c "Marc Soler" marc
sudo passwd marc
```

![useradd i passwd per a en Marc](captures/95-usuarisgrups-marc-useradd.png)

La Laia la vaig crear des de l'entorn gràfic (Configuració → Sistema →
Usuaris → Afegeix un usuari), que per darrere fa exactament el mateix que
`useradd -m`. Vaig comprovar els quatre usuaris junts:
```
getent passwd nuria pau marc laia
ls /home
```

![getent passwd amb els quatre usuaris i ls /home mostrant les quatre carpetes](captures/96-usuarisgrups-captura2-nuria-pau-marc-laia.png)

**Repte 1.** Vaig crear la Sara (dissenyadora de so) amb `useradd`, amb
carpeta, shell i nom complet, i vaig comprovar que ja hi era amb els
altres:
```
sudo useradd -m -s /bin/bash -c "Sara Ruiz" sara
sudo passwd sara
getent passwd nuria pau marc laia sara
ls /home
```

![useradd de la Sara i getent passwd amb els cinc usuaris](captures/97-usuarisgrups-repte1-sara-useradd.png)

**Nivell 2.** Vaig entrar com a Núria des del terminal amb `su -` (demana
la contrasenya de la Núria, no la meva), vaig comprovar on era i vaig
crear-hi un fitxer:
```
su - nuria
whoami
pwd
touch primer_dia.txt
ls -l
exit
```

![su - nuria, whoami, pwd, ls -l i exit](captures/98-usuarisgrups-captura3-su-nuria.png)

**Repte 2.** Vaig fer el mateix amb la Sara, creant `so_intro.wav`:
```
su - sara
touch so_intro.wav
ls -l
exit
```

![su - sara, creació de so_intro.wav i ls -l mostrant-ne l'usuari i el grup](captures/99-usuarisgrups-repte2-sara-so-intro.png)

**Nivell 3.** Vaig crear els grups dels departaments, un amb `groupadd` i
l'altre amb `addgroup` (que avisa de quin GID ha triat), i vaig crear-ne un
amb el nom mal escrit a propòsit (`progamadors`, sense la segona `r`):
```
sudo groupadd programadors
sudo addgroup artistes
sudo groupadd testers
sudo addgroup becaris
sudo groupadd progamadors
tail -5 /etc/group
```

![tail -5 /etc/group amb els quatre grups bons i el grup mal escrit](captures/100-usuarisgrups-nivell3-grups-creats.png)

El vaig esborrar i comprovar que ja no hi és:
```
sudo groupdel progamadors
getent group progamadors
```

![groupdel del grup mal escrit, sense cap sortida de getent després](captures/101-usuarisgrups-nivell3-groupdel.png)

**Repte 3.** Vaig crear el grup `musica` amb un GID concret (`-g 2000`),
per a quan la Sara hi entrés:
```
sudo groupadd -g 2000 musica
getent group musica
```

**Nivell 4.** Vaig anar afegint cada treballador al grup del seu
departament, amb tres ordres diferents (`usermod -aG`, `gpasswd -a` i
`adduser usuari grup`):
```
sudo usermod -aG programadors nuria
groups nuria
sudo gpasswd -a pau artistes
sudo adduser marc testers
sudo adduser laia becaris
sudo gpasswd -a laia artistes
```

Després vaig provocar a posta l'error típic de `usermod -G` sense la `a`
(«afegeix»): oblidar-la fa que es *substitueixin* tots els grups
secundaris en comptes d'afegir-s'hi. Ho vaig arreglar tornant a fer
`usermod -aG`, i vaig treure la Laia dels artistes perquè ja no els
ajudava:
```
sudo usermod -G testers nuria
groups nuria
sudo usermod -aG programadors nuria
groups nuria
sudo gpasswd -d laia artistes
getent group programadors artistes testers becaris
```

![L'error (nuria només a testers), l'arranjament amb -aG, i els quatre grups finals amb getent](captures/102-usuarisgrups-captura5-nivell4-grups.png)

**Repte 4.** Amb una sola ordre `usermod -aG`, vaig afegir la Sara als
grups `musica` i `artistes` alhora, separats per comes:
```
sudo usermod -aG musica,artistes sara
id sara
```

![usermod -aG musica,artistes sara i id sara mostrant els dos grups nous](captures/103-usuarisgrups-repte4-sara-musica-artistes.png)

**Nivell 5.** En Pau deixa el dibuix i passa a programar, així que li vaig
canviar el **grup principal** (`usermod -g`, en minúscula): abans i
després del canvi vaig entrar-hi i crear un fitxer, per veure que el grup
principal és qui decideix de quin grup surt un fitxer nou.
```
id pau
su - pau
touch dibuix_abans.png
ls -l
exit
sudo usermod -g programadors pau
id pau
```

![id pau abans (grup pau) i després (grup programadors) del canvi](captures/104-usuarisgrups-nivell5-id-abans-despres.png)

```
su - pau
touch codi_despres.py
ls -l
exit
```

![ls -l final dins de la carpeta d'en Pau](captures/105-usuarisgrups-nivell5-ls-final.png)

Una cosa que no esperava: en aquesta màquina, `dibuix_abans.png` (creat
*abans* de canviar el grup principal) va acabar sortint també com a
`programadors` en lloc de quedar-se amb `pau`, cosa que vaig confirmar amb
`stat` perquè no m'ho acabava de creure. Per la teoria, un canvi de grup
principal no hauria d'afectar fitxers que ja existeixen, només els que es
creen després — però aquí, cada cop que vaig tornar a entrar amb `su -`,
els fitxers de la carpeta personal es van re-etiquetar amb el grup
principal actual. Ho vaig reproduir dues vegades (amb en Pau i, més avall,
amb la Sara) així que no va ser un error puntual, sinó un comportament
real d'aquesta imatge d'Ubuntu que no acabo d'explicar-me del tot.

**Repte 5.** Vaig fer el mateix amb la Sara, passant el seu grup principal
a `musica`:
```
sudo usermod -g musica sara
id sara
su - sara
touch cancio.wav
ls -l
exit
```

![id sara amb el nou grup principal musica, i ls -l amb cancio.wav i so_intro.wav tots dos de musica](captures/106-usuarisgrups-repte5-sara-musica.png)

**Nivell 6.** El tràiler del joc s'ha filtrat i les sospites apunten a en
Marc, així que he de bloquejar-li el compte mentre s'investiga. Primer
vaig mirar l'estat (`P` de vàlida), el vaig bloquejar amb `passwd -l` i
vaig mirar què canvia a `/etc/shadow` (apareix un `!` davant la contrasenya
xifrada, que fa que mai pugui coincidir):
```
sudo passwd -S marc
sudo passwd -l marc
sudo passwd -S marc
sudo grep marc /etc/shadow
su - marc
```

![L'estat L, el ! davant la contrasenya a /etc/shadow, i su - marc fallant amb Fallo de autenticación](captures/107-usuarisgrups-captura7-bloquejat-shadow-fallo.png)

La investigació demostra que és innocent, així que el vaig desbloquejar i
vaig comprovar que ja pot tornar a entrar:
```
sudo passwd -u marc
sudo passwd -S marc
su - marc
whoami
exit
```

![passwd -u desbloquejant, l'estat P de nou, i su - marc entrant correctament](captures/108-usuarisgrups-captura7-desbloquejat.png)

**Repte 6.** Vaig fer el mateix amb la Sara però amb l'altra família
d'ordres, `usermod -L`/`usermod -U`, comprovant l'estat amb `passwd -S`
després de cada una:
```
sudo usermod -L sara
sudo passwd -S sara
sudo usermod -U sara
sudo passwd -S sara
```

![usermod -L (estat L) i usermod -U (estat P de nou) per a la Sara](captures/109-usuarisgrups-repte6-sara-bloqueig-usermod.png)

**Nivell 7.** A partir d'ara els noms d'usuari han de ser la inicial del
nom i el cognom, així que la Núria Vidal passa de `nuria` a `nvidal`. Vaig
canviar primer el nom d'usuari (`usermod -l`), que no toca ni el grup
personal ni la carpeta:
```
sudo usermod -l nvidal nuria
id nvidal
grep nvidal /etc/passwd
```

![id nvidal i grep: el nom ja és nvidal però el grup i la carpeta encara diuen nuria](captures/110-usuarisgrups-captura8-nvidal-abans.png)

Després vaig canviar el nom del grup personal (`groupmod -n`) i moure la
carpeta (`usermod -d ... -m`):
```
sudo groupmod -n nvidal nuria
sudo usermod -d /home/nvidal -m nvidal
id nvidal
ls -l /home
```

![id nvidal ja amb tot quadrant, i ls -l /home amb la carpeta nvidal](captures/111-usuarisgrups-captura8-nvidal-despres.png)

I vaig comprovar que encara podia entrar amb el mateix nom nou i la
mateixa contrasenya:
```
su - nvidal
whoami
exit
```

![su - nvidal entrant correctament i whoami confirmant-ho](captures/112-usuarisgrups-captura8-su-nvidal.png)

**Repte 7.** En Marc ha estat ascendit, així que li vaig canviar el nom
complet amb `usermod -c`:
```
sudo usermod -c "Marc Soler cap de testers" marc
grep marc /etc/passwd
```

![usermod -c canviant el comentari, i grep marc /etc/passwd confirmant el nom nou](captures/113-usuarisgrups-repte7-marc-nom-complet.png)

**Nivell 8.** La Laia acaba les pràctiques. Vaig esborrar-la sense `-r`
primer, per veure què passa amb la seva carpeta: es queda òrfena, amb el
propietari mostrat com un número en lloc d'un nom, perquè l'usuari ja no
existeix:
```
ls -l /home
sudo userdel laia
ls -l /home
```

![ls -l /home abans i després de userdel sense -r: la carpeta laia passa a mostrar el propietari com a 1006](captures/114-usuarisgrups-nivell8-userdel-laia-orfe.png)

Vaig esborrar la carpeta òrfena i el grup `becaris` (que ja no calia), i
vaig comprovar l'estat final de la missió:
```
sudo rm -r /home/laia
sudo delgroup becaris
getent group becaris
getent passwd nvidal pau marc
getent group programadors artistes testers
```

![delgroup becaris sense sortida de getent, i la comprovació final amb els tres usuaris i els tres grups](captures/115-usuarisgrups-nivell8-comprovacio-final.png)

**Repte 8.** Vaig provar d'esborrar el grup `musica` amb `groupdel` i, tal
com avisava la pista, no m'ho va deixar fer: és el grup *principal* de la
Sara, i no es pot esborrar el grup principal d'algú que encara existeix.
```
sudo groupdel musica
```

![groupdel musica fallant amb «no se pudo eliminar el grupo primario del usuario «sara»»](captures/116-usuarisgrups-repte8-error-groupdel.png)

Per solucionar-ho (seguint la pista del repte 5), vaig tornar a posar el
grup personal de la Sara com a grup principal, i llavors sí que es va
poder esborrar `musica`:
```
sudo usermod -g sara sara
sudo groupdel musica
getent group musica
```

![usermod -g sara sara, i groupdel musica ja sense error, sense sortida de getent](captures/117-usuarisgrups-repte8-groupdel-arranjat.png)

Amb això la missió PixelForge d'usuaris i grups queda acabada: tres
usuaris finals (`nvidal`, `pau`, `marc`) i tres grups (`programadors`,
`artistes`, `testers`), llestos per a la pràctica de permisos.

## Entorn d'usuari i valors per defecte

Missió «PixelForge» (2a part): ara que els usuaris i grups bàsics ja estan
creats, toca personalitzar l'entorn dels terminals i ajustar els valors per
defecte que rep cada usuari nou quan arriba a l'empresa. Ho faré pas a pas
seguint la guia de la missió.

Cada terminal bash té dos fitxers de configuració clau: **`.bashrc`** (s'executa
en cada terminal nou, no-login) i **`.profile`** (s'executa en les sessions de
login). El directori **`/etc/skel`** conté la plantilla que es copia a la carpeta
personal de cada usuari nou quan es crea el compte.

**Nivell 0.** Vaig explorar els fitxers invisibles de la meva carpeta personal
i el contingut de `/etc/skel` per entendre quin és el punt de partida:
```
ls -a ~
ls -la /etc/skel
sudo diff /etc/skel/.bashrc /home/pau/.bashrc
```

La carpeta `/etc/skel` tenia tres fitxers (`.bash_logout`, `.bashrc` i
`.profile`), i el `diff` va confirmar que la còpia al `/home/pau` era
idèntica a la plantilla, sense cap diferència.

![ls -a de la carpeta personal, ls -la /etc/skel amb tres fitxers, i diff que confirma que els fitxers són iguals](captures/118-entorn-captura1-skel-ls-diff.png)

**Nivell 1.** Vaig llegir la configuració actual del `.bashrc` per entendre
quins àlies i variables d'historial ja hi havia definits:
```
grep -n alias ~/.bashrc
type ll
grep -n HIST ~/.bashrc
```

El `.bashrc` ja tenia àlies per a `fgrep`, `egrep`, `ll` (= `ls -alF`),
`la` i `l`. La variable `HISTCONTROL=ignoreboth` fa que el historial no
desi les línies duplicades ni les que comencen per espai. `HISTSIZE=1000`
limita el nombre d'ordres desades en memòria, i `HISTFILESIZE=2000`
les desades al fitxer.

![grep -n alias mostrant els àlies del .bashrc, type ll i grep -n HIST amb els valors HISTCONTROL, HISTSIZE i HISTFILESIZE](captures/119-entorn-captura2-alias-hist.png)

**Nivell 2.** Vaig personalitzar el meu terminal afegint quatre línies al
final del `.bashrc`:
```bash
PS1="[ADMIN] $PS1"
alias nous='tail -4 /etc/passwd'
echo "Hola, $USER. Recorda que ets l'administrador."
```

En obrir un terminal nou, el `.bashrc` s'executa automàticament: apareix el
missatge de benvinguda i el prompt passa a mostrar `[ADMIN]` al davant.
L'àlies `nous` mostra els quatre últims usuaris creats al sistema:

![Terminal nou amb missatge Hola alumnat, prompt [ADMIN] alumnat@insebre:~$ i resultat de l'àlies nous mostrant ona, quim, biel i jana](captures/120-entorn-captura3-admin-prompt-nous.png)

**Nivell 3.** Vaig aprendre la diferència entre **login shell** i **terminal
normal**. Vaig afegir un missatge de comiat al `.bash_logout`:
```bash
echo 'echo "Fins aviat, $USER. Sessio tancada."' >> ~/.bash_logout
```

Verificació: l'àlies `nous` no existeix per a l'usuari `pau` (que té el
seu propi `.bashrc` sense la personalització). En un terminal normal,
`shopt login_shell` retorna `off`; en un login shell (`bash --login`),
retorna `on`. En tancar el login shell, el `.bash_logout` s'executa i
apareix el missatge de comiat.

![su - pau intentant usar nous i fallant, shopt login_shell off en terminal normal, shopt login_shell on en bash --login, i missatge Fins aviat alumnat en tancar el login shell](captures/121-entorn-captura4-login-shell-comiat.png)

**Nivell 4.** Vaig preparar el **kit de benvinguda** a `/etc/skel` perquè
tots els usuaris nous el rebin automàticament en crear el seu compte:
```bash
sudo tee /etc/skel/BENVINGUDA.txt    # fitxer d'instruccions
sudo mkdir /etc/skel/projectes       # carpeta de projectes
# Al .bashrc del skel:
PS1="[PixelForge] $PS1"
alias projectes='cd ~/projectes'
alias ajuda='cat ~/BENVINGUDA.txt'
```

El `diff` confirma que el `.bashrc` del skel ara té quatre línies noves
respecte a la còpia de seguretat.

![ls -la /etc/skel amb BENVINGUDA.txt i la carpeta projectes, i diff mostrant les quatre línies noves del kit: PS1=[PixelForge], alias projectes i alias ajuda](captures/122-entorn-captura5-skel-kit.png)

**Nivell 5.** Vaig crear l'usuari `ona` amb `adduser` i vaig verificar que
rebia el kit de benvinguda automàticament (gràcies a la còpia de `/etc/skel`).
En canvi, `nvidal`, creat a la pràctica anterior, no tenia el kit perquè va
ser creat abans que el modifiquéssim.

![su - ona amb missatge de benvinguda PixelForge, prompt [PixelForge] ona@insebre, resultat de l'àlies ajuda mostrant BENVINGUDA.txt, i ls /home/nvidal sense el kit](captures/123-entorn-captura6-ona-primer-dia.png)

**Nivell 6.** La comanda `useradd` (sense paràmetres especials) usa
`/bin/sh` com a shell per defecte, però nosaltres volem `/bin/bash`. Vaig
canviar el valor per defecte amb:
```bash
sudo useradd -D -s /bin/bash
```

Prèviament vaig crear `quim` amb `useradd` sense l'opció `-s` per veure
que sortia amb `/bin/sh`, el vaig esborrar i el vaig tornar a crear un cop
fet el canvi de defecte. La segona vegada, `getent passwd quim` ja mostrà
`/bin/bash`, i entrant com a `quim` rebia el kit del skel.

![useradd -D mostrant SHELL=/bin/sh, quim creat amb /bin/sh, canvi a /bin/bash amb useradd -D -s, quim recreat amb /bin/bash i su - quim amb el kit PixelForge](captures/124-entorn-captura7-useradd-quim-bash.png)

**Nivell 7.** La comanda `adduser` pot afegir automàticament els usuaris
nous a grups suplementaris. Vaig configurar `/etc/adduser.conf`:
```bash
EXTRA_GROUPS="pixelforge"
ADD_EXTRA_GROUPS=1
```

Vaig crear l'usuari `biel` amb `adduser` i el sistema el va afegir
automàticament al grup `pixelforge`. L'ordre `id biel` ho confirma:
apareix `1006(pixelforge)` als seus grups, mentre que `id ona` (creada
abans del canvi) no hi pertany.

![adduser.conf amb EXTRA_GROUPS=pixelforge i ADD_EXTRA_GROUPS=1, adduser biel afegint-lo automàticament a pixelforge, i id biel vs id ona mostrant la diferència de grups](captures/125-entorn-captura8-adduser-biel-pixelforge.png)

**Nivell 8.** Vaig establir les **normes de caducitat de contrasenyes** per
a tota l'empresa editant `/etc/login.defs`:
```
PASS_MAX_DAYS   90    # la contrasenya caduca als 90 dies
PASS_MIN_DAYS    0    # es pot canviar en qualsevol moment
PASS_WARN_AGE   14    # avís 14 dies abans que caduqui
```

Aquests valors afecten els usuaris creats a partir d'ara. L'usuari `jana`,
creat amb les normes noves, mostra un màxim de 90 dies i un avís de 14 dies
(`chage -l jana`). En canvi, `ona`, creada amb les normes anteriors, té
99999 dies (pràcticament sense caducitat) i un avís de 7 dies.

![grep PASS_ /etc/login.defs mostrant 90, 0 i 14, chage -l jana amb 90 dies màxim i 14 d'avís, i chage -l ona amb 99999 i 7](captures/126-entorn-captura9-login-defs-chage.png)

Amb això queda completada la missió PixelForge d'entorn d'usuari: cada
treballador nou rep el kit de benvinguda automàticament, el grup
`pixelforge` s'assigna sol, i les contrasenyes segueixen les normes de
l'empresa.

## Gestió de permisos

Missió «PixelForge» (3a part): a l'estudi de videojocs tothom pot llegir i
esborrar els fitxers de tothom, i el codi del joc ha quedat obert a tot
l'estudi. M'ha tocat posar-hi ordre: donar a cada equip la seva carpeta, fer
que els fitxers nous surtin del grup correcte, protegir una carpeta
compartida i donar accés puntual a algú de fora de l'equip.

Cada fitxer té tres permisos (`r` llegir, `w` escriure, `x`
executar/entrar-hi) per a tres destinataris: propietari (`u`), grup (`g`) i
resta (`o`). Es poden escriure en lletres (`-rwxr-xr--`) o en número, sumant
`r`=4, `w`=2, `x`=1 per cada grup de tres; així `chmod 750` és propietari
`rwx`, grup `r-x`, resta sense res. A més hi ha tres permisos especials: el
**SUID** fa que un programa s'executi amb la identitat del seu propietari;
el **SGID** fa que els fitxers nous d'una carpeta heretin el grup de la
carpeta; i el **sticky bit** deixa que tothom creï fitxers en una carpeta
compartida però que cadascú només pugui esborrar els seus (com a `/tmp`).

Vaig començar creant els usuaris i grups que em feien falta, perquè encara
no els tenia de cap pràctica anterior:
```
sudo groupadd programadors
sudo groupadd artistes
sudo groupadd testers
sudo adduser nvidal
sudo adduser pau
sudo adduser marc
sudo adduser biel
sudo usermod -aG programadors nvidal
sudo usermod -aG programadors pau
sudo usermod -aG testers marc
```

![Terminal creant els grups programadors, artistes i testers amb groupadd](captures/18-permisos-prep-groupadd.png)
![Terminal creant l'usuari nvidal amb adduser, amb la contrasenya i les dades opcionals](captures/19-permisos-prep-adduser-nvidal.png)
![Terminal creant els usuaris pau i marc amb adduser](captures/20-permisos-prep-adduser-pau.png)
![Terminal creant l'usuari biel amb adduser](captures/21-permisos-prep-adduser-marc-biel.png)
![Terminal afegint nvidal i pau al grup programadors, i marc al grup testers](captures/22-permisos-prep-usermod-grups.png)

**Nivell 0.** Vaig muntar l'estudi: una carpeta per `/srv/pixelforge` amb
una subcarpeta per equip (`codi`, `art`, `proves`) i una de compartida, amb
un fitxer d'exemple a cada una:
```
sudo mkdir -p /srv/pixelforge
cd /srv/pixelforge
sudo mkdir codi art proves compartit
sudo touch codi/joc.py art/logo.png proves/informe.txt
ls -l /srv/pixelforge
```

![Terminal mostrant ls -l /srv/pixelforge amb les quatre carpetes art, codi, compartit i proves, totes de root root](captures/08-permisos-nivell0-muntar-estudi.png)

Tot surt de `root root` perquè ho he creat amb `sudo`; en els nivells
següents ho vaig donant a cada equip.

**Nivell 1.** Abans de canviar res, vaig practicar llegint permisos: els del
fitxer `joc.py` (`644`, el propietari llegeix i escriu, la resta només
llegeix), els de la carpeta `codi` mateixa amb `-d` (`755`, tothom hi entra
però només `root` hi crea fitxers), i els mateixos amb `stat`, que els dona
en lletres i en número alhora:
```
ls -l /srv/pixelforge/codi/joc.py
ls -ld /srv/pixelforge/codi
stat /srv/pixelforge/codi/joc.py
```

![Terminal amb ls -l del fitxer (644), ls -ld de la carpeta (755) i stat mostrant Access 0644](captures/09-permisos-nivell1-llegir.png)

Pel repte 1 vaig mirar dos fitxers crítics del sistema. `/etc/shadow` és
`640` del grup `shadow`: només `root` i els programes d'aquell grup (com
`passwd`) el poden llegir. `/root` és `700`: ni tan sols el grup hi té cap
permís, només el propietari.
```
ls -l /etc/shadow
ls -ld /root
```

![Terminal amb ls -l /etc/shadow (640, grup shadow) i ls -ld /root (700)](captures/10-permisos-repte1-shadow-root.png)

**Nivell 2.** Amb números, vaig posar `750` a `codi` (amb `-R`, perquè
s'apliqui també al fitxer de dins), `755` a `art` i `640` al fitxer privat
`proves/informe.txt`:
```
sudo chmod -R 750 /srv/pixelforge/codi
ls -ld /srv/pixelforge/codi
ls -l /srv/pixelforge/codi
sudo chmod 755 /srv/pixelforge/art
sudo chmod 640 /srv/pixelforge/proves/informe.txt
ls -l /srv/pixelforge/proves
```

![Terminal amb codi a 750 (carpeta i joc.py), i informe.txt a 640](captures/11-permisos-nivell2-chmod-numeric.png)

**Repte 2.** Calculant el número perquè el propietari fes de tot, el grup
pogués entrar i crear fitxers (sense llegir) i la resta només entrar i
llegir, em va sortir `735`:
```
sudo chmod 735 /srv/pixelforge/compartit
ls -ld /srv/pixelforge/compartit
```

![Terminal amb chmod 735 i ls -ld compartit mostrant drwx-wxr-x](captures/30-permisos-repte2-compartit-735.png)

**Nivell 3.** Amb lletres, en canvi, es poden tocar permisos un a un sense
recalcular tot el número. A `art` vaig treure la `w` del propietari
(`u-w`), i després vaig deixar la resta sense cap permís (`o=`):
```
sudo chmod u-w /srv/pixelforge/art
ls -ld /srv/pixelforge/art
sudo chmod u+w /srv/pixelforge/art
sudo chmod o= /srv/pixelforge/art
ls -ld /srv/pixelforge/art
sudo chmod g+rx,o-w /srv/pixelforge/art
```

![Terminal amb ls -ld d'art després de u-w (dr-xr-xr-x) i després de o= (drwxr-x---)](captures/12-permisos-nivell3-chmod-simbolic.png)

**Repte 3.** Amb una sola ordre amb lletres, vaig deixar `informe.txt` amb
propietari llegir+escriure, grup només llegir i resta sense res — coincideix
amb `640`:
```
sudo chmod u=rw,g=r,o= /srv/pixelforge/proves/informe.txt
ls -l /srv/pixelforge/proves/informe.txt
```

![Terminal amb chmod u=rw,g=r,o= i ls -l informe.txt mostrant rw-r-----](captures/31-permisos-repte3-informe-640.png)

**Nivell 4.** Vaig donar `codi` a en Pau i al grup `programadors`, i vaig
canviar només el grup de `proves` a `testers`:
```
sudo chown -R pau:programadors /srv/pixelforge/codi
ls -l /srv/pixelforge
sudo chgrp -R testers /srv/pixelforge/proves
ls -ld /srv/pixelforge/proves
```

![Terminal amb ls -l /srv/pixelforge mostrant codi de pau:programadors i proves de root:testers](captures/13-permisos-nivell4-chown-chgrp.png)

Per comprovar-ho, vaig entrar com a `pau`: va poder crear un fitxer a
`codi` sense problema, però a `proves` li va sortir `Permission denied`.
```
su - pau
cd /srv/pixelforge/codi
touch nivell1.py
ls -l
touch /srv/pixelforge/proves/intrus.txt
exit
```

![Terminal com a pau creant nivell1.py a codi correctament i rebent Permission denied a proves](captures/14-permisos-nivell4-prova-pau.png)

**Repte 4.** Vaig posar en Biel al grup `artistes` i li vaig donar la
carpeta `art`:
```
sudo usermod -aG artistes biel
sudo chown -R biel:artistes /srv/pixelforge/art
id biel
ls -ld /srv/pixelforge/art
```

![Terminal amb usermod, chown, id biel mostrant el grup artistes i ls -ld art de biel:artistes](captures/32-permisos-repte4-biel-artistes.png)

**Nivell 5.** El problema de l'SGID: amb `codi` ja amb permís d'escriptura
pel grup, quan la Núria (`nvidal`, del grup `programadors`) hi crea un
fitxer, surt del seu grup personal (`nvidal`), no de `programadors`:
```
sudo chmod g+w /srv/pixelforge/codi
ls -ld /srv/pixelforge/codi
su - nvidal
touch /srv/pixelforge/codi/mapa.py
ls -l /srv/pixelforge/codi
exit
```

![Terminal mostrant mapa.py creat per nvidal amb grup nvidal, dins de codi amb permís 770](captures/15-permisos-nivell5-sgid-abans.png)

Posant el bit SGID a la carpeta (la `s` a `drwxrws---`), els fitxers nous ja
surten del grup `programadors` — el fitxer antic `mapa.py` es queda com
estava, perquè l'SGID només afecta el que es crea després:
```
sudo chmod g+s /srv/pixelforge/codi
ls -ld /srv/pixelforge/codi
su - nvidal
touch /srv/pixelforge/codi/so.py
ls -l /srv/pixelforge/codi
exit
```

![Terminal amb la s a ls -ld codi (drwxrws---) i so.py ja amb grup programadors](captures/16-permisos-nivell5-sgid-despres.png)

**Repte 5.** Vaig fer el mateix amb `proves`: permís d'escriptura pel grup
i SGID, i vaig comprovar amb en Marc que els fitxers nous ja surten del
grup `testers`:
```
sudo chmod g+w /srv/pixelforge/proves
sudo chmod g+s /srv/pixelforge/proves
ls -ld /srv/pixelforge/proves
su - marc
touch /srv/pixelforge/proves/test1.py
exit
```

![Terminal amb chmod g+w i g+s a proves, mostrant la s a drwxrwsr-x](captures/33-permisos-repte5-sgid-proves.png)

```
ls -l /srv/pixelforge/proves
```

![Terminal amb ls -l proves mostrant test1.py del grup testers](captures/34-permisos-repte5-test1-testers.png)

**Nivell 6.** Vaig preparar `compartit` amb `777` perquè tothom hi pogués
escriure, i vaig comprovar el problema de no tenir sticky bit: en Marc va
poder esborrar un fitxer d'en Pau només confirmant-ho (`rm` el deixa fer,
només pregunta):
```
sudo chmod 777 /srv/pixelforge/compartit
su - pau
touch /srv/pixelforge/compartit/de_pau.txt
exit
su - marc
rm /srv/pixelforge/compartit/de_pau.txt
```

![Terminal amb compartit a 777, pau creant un fitxer, i marc podent esborrar-lo (rm demana confirmació)](captures/17-permisos-nivell6-abans-sticky.png)

Vaig posar el sticky bit amb `chmod +t`: a `ls -ld` ja surt la `t` al final
(`drwxrwxrwt`).
```
sudo chmod +t /srv/pixelforge/compartit
ls -ld /srv/pixelforge/compartit
```

![Terminal amb chmod +t i ls -ld compartit mostrant drwxrwxrwt, amb la t al final](captures/23-permisos-nivell6-sticky-aplicat.png)

Per comprovar-ho, en Pau va tornar a crear el fitxer i en Marc va provar
d'esborrar-lo igual que abans. Aquesta vegada `rm` ho demana i, encara que
respongui que sí, el sistema no ho deixa: `Operación no permitida`.
```
touch /srv/pixelforge/compartit/de_pau.txt
exit
su - marc
rm /srv/pixelforge/compartit/de_pau.txt
```

![Terminal amb marc intentant esborrar de_pau.txt i rebent Operación no permitida](captures/24-permisos-nivell6-marc-operation-not-permitted.png)

**Repte 6.** Al fer el repte 2 vaig tocar els permisos de `compartit` i, sense
voler, vaig perdre el `777` + sticky bit que havia posat en aquest nivell.
Ho vaig haver de restaurar (`chmod 1777`, que és `777` amb sticky bit en un
sol pas) abans de poder demostrar que en Marc sí que pot esborrar un fitxer
seu:
```
sudo chmod 1777 /srv/pixelforge/compartit
ls -ld /srv/pixelforge/compartit
su - marc
touch /srv/pixelforge/compartit/de_marc.txt
rm /srv/pixelforge/compartit/de_marc.txt
exit
```

![Terminal restaurant compartit a 1777 i marc creant i esborrant el seu propi fitxer sense problema](captures/35-permisos-repte6-marc-propi-fitxer.png)

**Nivell 7.** En Marc, dels testers, havia de poder entrar un moment a
`codi` sense posar-lo al grup `programadors`. Primer vaig comprovar que no
hi podia entrar (`Permiso denegado`), i després li vaig donar accés amb una
ACL:
```
su - marc
ls /srv/pixelforge/codi
exit
sudo setfacl -m u:marc:rx /srv/pixelforge/codi
ls -ld /srv/pixelforge/codi
getfacl /srv/pixelforge/codi
```

![Terminal amb marc sense accés abans, i després setfacl, ls -ld amb el + i getfacl amb user:marc:r-x](captures/25-permisos-nivell7-acl-afegida.png)

Amb l'ACL posada, en Marc ja podia llistar `codi`. Un cop acabada la
revisió, li vaig treure l'accés i vaig comprovar que l'entrada havia
desaparegut de `getfacl`:
```
su - marc
ls /srv/pixelforge/codi
exit
sudo setfacl -x u:marc /srv/pixelforge/codi
getfacl /srv/pixelforge/codi
```

![Terminal amb marc entrant a codi, i després setfacl -x i getfacl sense l'entrada de marc](captures/26-permisos-nivell7-acl-treta.png)

**Repte 7.** Vaig posar una ACL per defecte a `compartit` perquè el grup
`artistes` tingui sempre `rwx` sobre els fitxers nous que s'hi creïn:
```
sudo setfacl -d -m g:artistes:rwx /srv/pixelforge/compartit
getfacl /srv/pixelforge/compartit
```

![Terminal amb setfacl -d i getfacl mostrant default:group:artistes:rwx](captures/36-permisos-repte7-acl-defecte-artistes.png)

**Nivell 8, part A.** Amb la màscara per defecte (`0002`), un fitxer nou
surt `664` i una carpeta `775` — el grup hi pot escriure perquè el meu
grup personal només sóc jo. Canviant la màscara a `027`, en canvi, el
fitxer surt `640` i la carpeta `750`: la resta d'usuaris es queda sense
cap permís.
```
umask
cd ~
touch prova_umask.txt
mkdir prova_umask_dir
ls -ld prova_umask.txt prova_umask_dir
```

![Terminal amb umask 0002 i ls -ld mostrant prova_umask.txt (664) i prova_umask_dir (775)](captures/27-permisos-nivell8-umask-002.png)

```
umask 027
touch prova2.txt
mkdir prova2_dir
ls -ld prova2.txt prova2_dir
```

![Terminal amb umask 027 i ls -ld mostrant prova2.txt (640) i prova2_dir (750)](captures/28-permisos-nivell8-umask-027.png)

**Nivell 8, part B.** `/usr/bin/passwd` té una `s` on aniria la `x` del
propietari (`-rwsr-xr-x`): és el bit SUID, i el propietari és `root`. Per
això, quan un usuari normal executa `passwd` per canviar la seva
contrasenya (que vol dir escriure a `/etc/shadow`, que només `root` pot
tocar), el programa s'executa momentàniament com a `root`.
```
ls -l /usr/bin/passwd
find /usr/bin -perm -4000 2>/dev/null
```

![Terminal amb ls -l /usr/bin/passwd mostrant la s, i find llistant tots els programes amb SUID](captures/29-permisos-nivell8-suid-passwd.png)

**Repte 8.** Amb la màscara `137`, vaig calcular sobre paper que el fitxer
sortiria `640` i la carpeta també `640` — sense la `x` del propietari. Ho
vaig comprovar creant-los i intentant entrar-hi:
```
umask 137
touch provaestranya.txt
mkdir provaestranya_dir
ls -ld provaestranya.txt provaestranya_dir
cd provaestranya_dir
```

![Terminal amb umask 137, els dos ls -ld (640 el fitxer, drw-r----- la carpeta) i el cd fallant amb Permiso denegado](captures/37-permisos-repte8-umask137-cd-denegat.png)

És una màscara estranya perquè, sense el bit `x`, ni tan sols la
propietària pot entrar a la seva pròpia carpeta nova (`cd` dona
`Permiso denegado`), tot i tenir-ne la propietat.

Amb això la missió PixelForge (gestió de permisos) queda completament
acabada: els nou nivells i els vuit reptes.
