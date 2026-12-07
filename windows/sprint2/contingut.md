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
Porta 2 oberta. Clau de l'assalt 2 = ????
```

**Segona clau guanyada: `????`.**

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
