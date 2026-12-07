## El duel · Windows contra Ubuntu

A l'Sprint 2 ja he fet amb Ubuntu els processos, les particions, els
usuaris, els permisos i les còpies de seguretat. Ara toca el rival: les
mateixes feines a Windows, en cinc assalts, cadascun amb una porta que
un script (`porta.ps1`) comprova automàticament. Si l'assalt està ben
fet, la porta s'obre i em dona una clau. Al final, les cinc claus
formen una frase secreta.

### Preparar el ring

Amb la màquina Windows 11 apagada vaig afegir des de VirtualBox un disc
VDI nou d'1 GB (reservat dinàmicament) al controlador SATA, com a
`disc-duel.vdi`, i vaig fer una instantània `abans-del-duel`. Un cop
engegada, vaig obrir una terminal com a administrador i vaig inicialitzar
el disc amb PowerShell:

```
Get-Disk
Initialize-Disk -Number 1 -PartitionStyle GPT
New-Partition -DiskNumber 1 -UseMaximumSize -DriveLetter G
Format-Volume -DriveLetter G -FileSystem NTFS -NewFileSystemLabel PROVES -Confirm:0
```

Com que a la meva màquina l'`E:` ja estava ocupada per la unitat de
CD-ROM, vaig haver d'utilitzar la lletra `G:` en comptes de la que
suggereix la guia. La resta de la pràctica funciona igual, només cal
canviar `E:` per `G:` a totes les ordres.

Després vaig crear la carpeta de treball del duel i l'script de les
portes:

```
New-Item -ItemType Directory C:\duel
New-Item C:\duel\porta.ps1
notepad C:\duel\porta.ps1
```

Com que escriure a mà un script tan llarg a través del teclat
emulat de VirtualBox donava molts problemes amb els caràcters especials
(`:`, `\`, `{`, `}`, etc.), vaig acabar transferint-lo codificat en
Base64 des del Bloc de notes i el vaig decodificar amb `certutil`:

```
certutil -decode C:\duel\porta.pem C:\duel\porta.ps1
```

Una vegada tingut l'script, vaig provar la porta 1 abans de fer res per
confirmar que estava tancada:

```
powershell -ExecutionPolicy Bypass -File C:\duel\porta.ps1 1
```

```
La porta 1 continua tancada. Reviseu l'assalt 1.
```

Perfecte, la porta funciona i està tancada. Comencem el duel.

### Assalt 1 · Processos

**Engegar el minador.** Vaig obrir una nova finestra de PowerShell amb
un bucle infinit, igual que els minadors sospitosos de la pràctica
d'Ubuntu:

```
powershell Start-Process powershell -ArgumentList '-NoExit','-Command','while ($true) {}'
```

S'obre una finestra blava que no fa res visible però gasta tota la CPU
que pot. **No la tanco**, perquè la porta 1 comprova que hi hagi un
procés `powershell` amb prioritat `Idle` (baixa).

**Trobar el minador.** Amb `Ctrl + Maj + Esc` vaig obrir
l'Administrador de tasques, vaig anar a la pestanya **Detalles** i hi
vaig ordenar per columna CPU. A dalt del tot apareix `powershell.exe`
amb un PID únic (en el meu cas, 6096) menjant-se ~50 % de CPU. Amb clic
dret → **Establecer prioridad → Baja** vaig abaixar-li la prioritat:

![Pestanya Detalles del Task Manager amb el powershell.exe del minador i la seva prioritat Baja](captures/01-duel-assalt1-prioritat-baja.png)

**Suspendre'l amb el Monitor de recursos.** Amb `Win + R` vaig escriure
`resmon` per obrir el Monitor de recursos, pestanya **CPU**. Allà vaig
buscar el mateix `powershell.exe` i, amb clic dret, **Suspender
proceso** — Windows demana confirmació i quan es confirma, el procés
passa a l'estat `Suspendido` i el seu ús de CPU baixa a 0:

![Monitor de recursos amb powershell.exe suspès i ús de CPU a 0](captures/02-duel-assalt1-resmon-suspes.png)

És l'equivalent del `kill -STOP` d'Ubuntu, però fet amb dos clics en
comptes d'una ordre al terminal. Després clic dret → **Reanudar
proceso**, i torna a funcionar com abans.

**Mirar l'impacte d'arrencada.** A l'Administrador de tasques, pestanya
**Aplicaciones de arranque** (abans es deia **Inicio** a Windows 10),
Windows mostra quins programes es carreguen a l'inici de sessió i quant
retarden l'arrencada: **Alto**, **Medio** o **Ninguno**. Al costat de
cada programa surt també el fabricant, de manera que és molt fàcil
identificar els que es poden desactivar:

![Pestanya Aplicaciones de arranque amb la columna Impacto de inicio](captures/03-duel-assalt1-arrencada-impacte.png)

Al meu sistema, només OneDrive i SecurityHealthSystray tenen impacte
**Medio**; Terminal està deshabilitat perquè no m'interessa que
s'obri cada vegada que inicio sessió.

**Obrir la porta 1.** Amb el minador encara viu i amb prioritat Baja,
vaig executar:

```
powershell -ExecutionPolicy Bypass -File C:\duel\porta.ps1 1
```

```
Porta 1 oberta. Clau de l'assalt 1 = +1000
```

**Primera clau guanyada: `+1000`.**

Un cop oberta la porta (que queda marcada com a oberta amb un fitxer
`C:\duel\porta1.ok`), vaig poder matar el minador des de la pestanya
**Detalles** amb **Finalizar tarea**. L'equivalent amb PowerShell seria
`Stop-Process -Id 6096`.

#### Marcador de l'assalt 1

Windows guanya en veure-ho tot en una sola finestra (Task Manager
+ Monitor de recursos integrats), i també en la mesura d'impacte de
cada programa a l'arrencada, que és molt més visual que mirar
`systemd-analyze blame` a Ubuntu. Ubuntu guanya en poder fer-ho tot amb
ordres curtes des del terminal, i en `nohup` / `disown` per deixar un
procés corrent encara que es tanqui el terminal (a Windows cal un
servei o una tasca programada per aconseguir el mateix).

### Assalt 2 · Formateig

**Concepte clau:** a Windows, igual que a Ubuntu, un **format ràpid** només
esborra l'índex (la taula de fitxers, l'MFT), de manera que les dades segueixen
físicament al disc i es poden recuperar. Un **format complet** sobreescriu tot
el disc amb zeros i ja no es pot recuperar res. Ho vaig comprovar amb
**QPhotoRec** (la versió gràfica de PhotoRec, de la suite TestDisk) en tots dos
casos.

**Preparació dels fitxers de prova.** Vaig copiar `foto.jpg` i `apunts.pdf` a
la unitat `G:` amb l'Explorador de fitxers, i vaig calcular els seus hashes
SHA-256 amb PowerShell, desant-los a `originals.txt` per poder-los comparar
més endavant:

```powershell
Get-FileHash G:\* | Select-Object Hash, Path | Out-File C:\duel\originals.txt
Get-Content C:\duel\originals.txt
```

**Format ràpid.** A l'Explorador vaig fer clic dret sobre `PROVES (G:)`, vaig
triar **Formatear...**, vaig deixar marcat **Formato rápido** i vaig prémer
**Iniciar**. La unitat queda buida en uns instants: igual que `mkfs.ext4` a
Ubuntu, el format ràpid esborra l'índex però no les dades.

**Recuperació amb QPhotoRec.** Vaig descarregar TestDisk per a Windows
(`testdisk-7.2.win64.zip`), el vaig descomprimir a `C:\duel` i vaig executar
`qphotorec_win.exe` com a administrador. Dins del programa vaig seleccionar el
disc d'1 GB, la partició NTFS, el tipus **FAT/NTFS/HFS+/ReiserFS...**, l'opció
**Whole** (que llegeix tota la partició) i la carpeta de destí `C:\duel`.
Vaig prémer **Search**.

Quan va acabar, vaig comprovar els hashes dels fitxers recuperats:

```powershell
Get-FileHash C:\duel\recup_dir.1\* | Select-Object Hash, Path
```

Els hashes de `foto.jpg` i `apunts.pdf` coincidien exactament amb els de
`originals.txt`. El format ràpid només havia esborrat l'índex; les dades
seguien físicament al disc.

**Obrir la porta 2.** Amb els fitxers recuperats a `recup_dir.1`, vaig executar
l'script:

```
powershell -ExecutionPolicy Bypass -File C:\duel\porta.ps1 2
```

```
Porta 2 oberta. Clau de l'assalt 2 = D'AURA
```

**Segona clau guanyada: `D'AURA`.**

![Hashes dels originals i dels fitxers recuperats iguals, i la porta 2 oberta](captures/04-duel-assalt2-hashes-porta.png)

**Format complet.** Vaig tornar a fer clic dret sobre `PROVES (G:)`,
**Formatear...**, però ara vaig **desmarcar** l'opció **Formato rápido** i vaig
prémer **Iniciar**. Va trigar molt més: des de Windows Vista, el format complet
escriu zeros a tot el disc — és l'equivalent del `dd if=/dev/zero` que vaig fer
a Ubuntu, però Windows ho fa sol.

**Recuperació fallida (format complet).** Vaig crear una carpeta nova per al
segon intent:

```powershell
New-Item -ItemType Directory C:\duel\despres
```

Vaig tornar a passar QPhotoRec amb la carpeta de destí `C:\duel\despres`. Quan
va acabar vaig comprovar el resultat:

```powershell
Get-ChildItem C:\duel\despres -Recurse
```

Només sortia `report.xml`. No havia trobat cap fitxer. Els zeros del format
complet havien sobreescrit les dades físiques i ja no es podien recuperar.

![Carpeta despres sense cap fitxer recuperat](captures/05-duel-assalt2-despres-buit.png)

#### Marcador de l'assalt 2

Windows guanya en que el format complet esborra les dades de veritat sense cap
ordre addicional: n'hi ha prou de desmarcar un tiquet. Ubuntu guanya en que
totes les eines (`dd`, `strings`, `sha256sum`) ja estan al sistema sense haver
de descarregar res; a Windows hem hagut de baixar TestDisk d'una web externa.

### Assalt 3 · Particions i sistemes de fitxers

**Concepte clau:** a Windows, igual que a Ubuntu amb `/var/particio2`, un volum
NTFS es pot muntar dins d'una **carpeta buida** en lloc de tenir una lletra de
unitat. La mida dels clústers (blocs d'assignació) determina quan espai ocupa
cada fitxer: amb clústers de 64 KiB, un fitxer de 3.000 bytes ocupa 64 KB en
disc; amb clústers de 4 KiB, el mateix fitxer ocupa 4 KB.

**Creació del punt de muntatge.** Vaig crear la carpeta on muntaré el volum:

```
mkdir C:\duel\radiologia
```

**Muntatge de RADIOLOGIA.** A l'Administración de discos ja existia la partició
RADIOLOGIA (408 MB NTFS, formatada amb clústers de 64 KiB). Amb `diskpart` vaig
assignar-li el punt de muntatge:

```
diskpart
select volume 7
assign mount=C:\duel\radiologia
exit
```

**Verificació dels clústers.** Amb `fsutil` vaig comprovar que la mida del
clúster és realment de 65.536 bytes (64 KiB):

```
fsutil fsinfo ntfsinfo C:\duel\radiologia\
```

La línia clau de la sortida:

```
Bytes por clúster :         65536 (64 KB)
```

**Comparació de mida en disc.** Vaig crear un fitxer de prova de 3.000 bytes
al volum RADIOLOGIA i el vaig copiar a PROVES (G:), que té clústers de 4 KiB:

```
fsutil file createnew C:\duel\radiologia\informe.txt 3000
copy C:\duel\radiologia\informe.txt G:\
```

A les Propiedades de l'Explorador, els dos fitxers mostren **Tamaño: 3.000 bytes**,
però el **Tamaño en disco** és diferent: 4 KB a PROVES (clústers de 4 KiB) i
64 KB a RADIOLOGIA (clústers de 64 KiB). És l'equivalent del que Ubuntu fa amb
`du` i els blocs de 4 KiB del sistema de fitxers ext4.

**Obrir la porta 3.**

```
powershell -ExecutionPolicy Bypass -File C:\duel\porta.ps1 3
```

```
Porta 3 oberta. Clau de l'assalt 3 = DUEL
```

**Tercera clau guanyada: `DUEL`.**

![Bytes por clúster 65536, informe.txt creat i copiat, i la porta 3 oberta](captures/06-duel-assalt3-blocksize-porta.png)

#### Marcador de l'assalt 3

Windows guanya en poder encongir un volum i crear-ne un de nou des d'un assistent
gràfic sense desmuntar res. Ubuntu guanya en que llegeix i escriu NTFS sense cap
configuració addicional; a Windows no es pot muntar un disc ext4 sense eines
de tercers.

### Assalt 4 · Usuaris i permisos

**Concepte clau:** a Windows, igual que a Ubuntu amb `chmod`/`chown`, els permisos
NTFS es gestionen amb `icacls`. La diferència clau és que a Windows es pot
**trencar l'herència** (`/inheritance:r`) d'una carpeta i assignar llistes de
control d'accés (ACL) totalment personalitzades. Els permisos `(OI)(CI)` fan que
s'apliquin als objectes i als contenidors fills, com els bits de directori `r`/`x`
de Unix.

**Creació dels usuaris.** Vaig crear dos usuaris nous amb contrasenya `Pixel.2026`:

```
net user ona Pixel.2026 /add
net user pau Pixel.2026 /add
```

**Creació del grup i assignació.** Vaig crear el grup `artistes` i hi vaig afegir
l'`ona` (però **no** el `pau`, tal com demana el repte):

```
net localgroup artistes /add
net localgroup artistes ona /add
```

**Creació de les carpetes PixelForge.** Vaig crear l'estructura de carpetes:

```
mkdir C:\PixelForge
mkdir C:\PixelForge\art
```

**Trencar l'herència i configurar l'ACL.** Vaig eliminar tots els permisos heretats
i afegir els tres ACE necessaris:

```
icacls C:\PixelForge\art /inheritance:r
icacls C:\PixelForge\art /grant "artistes:(OI)(CI)(M)"
icacls C:\PixelForge\art /grant "NT AUTHORITY\SYSTEM:(OI)(CI)(F)"
icacls C:\PixelForge\art /grant "BUILTIN\Administradores:(OI)(CI)(F)"
```

L'opció `/inheritance:r` elimina tots els ACE heretats del pare (Usuaris i
Usuaris Autenticats queden fora), i les tres ordres `/grant` creen ACE nous:
el grup `artistes` rep permisos de **Modificació** (`M`), mentre que SYSTEM
i els Administradors reben **Control total** (`F`). Tant `(OI)` com `(CI)`
fan que els permisos es propaguin a fitxers i subcarpetes.

**Verificació de l'ACL resultant.**

```
icacls C:\PixelForge\art
```

```
C:\PixelForge\art BUILTIN\Administradores:(OI)(CI)(F)
                   NT AUTHORITY\SYSTEM:(OI)(CI)(F)
                   DESKTOP-TI4JRBU\artistes:(OI)(CI)(M)
```

Exactament els tres ACE demanats, sense cap entrada d'Usuaris ni Usuaris
Autenticats.

**Obrir la porta 4.**

```
powershell -ExecutionPolicy Bypass -File C:\duel\porta.ps1 4
```

```
Porta 4 oberta. Clau de l'assalt 4 = SUPERAT
```

**Quarta clau guanyada: `SUPERAT`.**

![ACL de C:\PixelForge\art amb artistes (M), SYSTEM (F) i Admins (F), i porta 4 oberta](captures/07-duel-assalt4-icacls-porta.png)

#### Marcador de l'assalt 4

Windows guanya en que `icacls` permet ACL molt granulars (OI, CI, IO, NP…) i
en que el Visor de seguretat gràfic mostra les herències clarament. Ubuntu
guanya en que `chmod`/`chown`/`setfacl` és portàtil a qualsevol sistema Unix
i no cal recordar sintaxis específiques de cada cmdlet; a més, `getfacl` mostra
l'ACL en un format molt llegible.

### Assalt 5 · Còpies i tasques programades

**Concepte clau:** a Windows, `robocopy /MIR` fa el mateix que `rsync -a --delete`
d'Ubuntu: copia l'arbre sencer i **esborra del destí** el que ja no hi ha a
l'origen. L'opció `/L` és el `--dry-run`: mostra el que faria sense fer res.
El Programador de tasques és l'equivalent de `cron`, però amb una sola interfície
per a cron i anacron alhora (casella "Ejecutar lo antes posible si no hubo
inicio programado").

**Primera còpia mirall.** Vaig crear la carpeta de destí i vaig fer la primera
còpia de `C:\PixelForge` a `G:\copies\pixelforge`:

```
mkdir G:\copies
robocopy C:\PixelForge G:\copies\pixelforge /MIR
```

La primera execució crea l'estructura de directoris i copia tots els fitxers.
La segona execució no copia res perquè no ha canviat res (`No coincidencia`).

**Simulació d'una pèrdua accidental.** Vaig esborrar `ona.txt` de l'original:

```
Remove-Item C:\PixelForge\art\ona.txt
```

**Verificació en sec** (`/L` = dry-run, com `rsync --dry-run`). Vaig comprovar
sense modificar res que `ona.txt` apareixeria com a fitxer EXTRA a la còpia:

```
robocopy C:\PixelForge G:\copies\pixelforge /MIR /L
```

```
*Archivo EXTRA     5     ona.txt
```

**Restauració des de la còpia.** Vaig recuperar el fitxer esborrat:

```
robocopy G:\copies\pixelforge\art C:\PixelForge\art ona.txt
```

![Sortida del dry-run amb *Archivo EXTRA ona.txt (si executéssim /MIR real l'esborraria de la còpia)](captures/08-duel-assalt5-extra-restore.png)

**Tasca programada.** Vaig crear la tasca "Copia de la nit" amb PowerShell:

```powershell
$a = New-ScheduledTaskAction -Execute robocopy `
     -Argument "C:\PixelForge G:\copies\pixelforge /MIR /LOG+:G:\copies\copia.log"
$t = New-ScheduledTaskTrigger -Daily -At 2am
$s = New-ScheduledTaskSettingsSet -StartWhenAvailable
Register-ScheduledTask -TaskName "Copia de la nit" -Action $a -Trigger $t -Settings $s -Force
```

L'opció `-StartWhenAvailable` és l'equivalent de l'`anacron`: si el PC estava
apagat a les 2h, la tasca s'executa en engegar-lo.
L'opció `/LOG+:` afegeix el resultat de cada còpia al final d'un registre.

**Execució manual i verificació del registre.**

```powershell
Start-ScheduledTask -TaskName "Copia de la nit"
Get-Content G:\copies\copia.log -Tail 8
```

**Obrir la porta 5.**

```
powershell -ExecutionPolicy Bypass -File C:\duel\porta.ps1 5
```

```
Porta 5 oberta. Clau de l'assalt 5 = BRO
```

**Cinquena clau guanyada: `BRO`.**

![Porta 5 oberta; a dalt, confirmació que el script comprova G:\copies\copia.log i StartWhenAvailable](captures/09-duel-assalt5-porta.png)

#### Marcador de l'assalt 5

Windows guanya en que una sola eina fa de cron i d'anacron, i a més pot
engegar una tasca en iniciar sessió o quan passa un esdeveniment, amb un
historial a la vista. Ubuntu guanya en que una tasca de cron és una línia de
text, fàcil de copiar a un altre servidor, i que `rsync` copia directament a
una altra màquina per SSH.

### La porta final

Amb les cinc portes obertes, vaig executar la porta 6 per obtenir la frase secreta:

```
powershell -ExecutionPolicy Bypass -File C:\duel\porta.ps1 6
```

```
Clau de l'assalt 1 = +1000
Clau de l'assalt 2 = D'AURA
Clau de l'assalt 3 = DUEL
Clau de l'assalt 4 = SUPERAT
Clau de l'assalt 5 = BRO
Ultima missio. Envieu una captura d'aquesta finestra a mireiaconsarnau@iesebre.com
amb la frase secreta a l'assumpte i el vostre nom al missatge.
```

**Frase secreta: `+1000 D'AURA DUEL SUPERAT BRO`**

![Les cinc claus i la frase secreta final revelada per la porta 6](captures/09-duel-assalt5-porta-final.png)
