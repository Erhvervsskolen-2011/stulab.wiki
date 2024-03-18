# Installer RaspberryPiOs Headless

På denne side forklarer jeg hvor dan du bruger RaspberryPi's Imager til at klargøre et MicroSD kort, så det kan fungere som Pi'ens system-medie (aka "HardDisk"). 
Samtidig sætter vi pi'en op til at tilslutte skolens WiFi, så den tilslutter på WiFiet automatisk første gang du starter maskinen.

At Pi'en kører _headless_, betyder at vi vælger _ikke_ at installere en windows agtigt grafisk brugerflade. Maskinen kan derfor _kun_ bruges fra konsol/terminal, med kommandoer. Lidt som `cmd` i windows.

* Download og installer
* Åbn imager, og vælg
    * Pi model
    * OS
    * medie (at skrive på)
    * Flere indstillinger...
* Start op
* Test net
* Tilslut med `ssh`

## Download og installer
Imager downloades fra <https://www.raspberrypi.com/software/>

![](assets/2024-03-18-14-48-45.png)

Find installationsprogrammet i toppen (chrome), i bunden (firefox) eller naviger selv hen til `Overførsler` på hardisken, og kør installationsprogrammet. Tryk Ja/Ok/Accepter/next et par gange.

## Åbn imager, og vælg

Imager starter automatisk første gang efter installation. Ellers tryk på windows-tasten og skriv imager. Start!

Når _RaspberryPi Imager_ starter har du tre valgmuligheder
![](assets/2024-03-18-14-55-11.png) 

### Pi model
Vælg model 5, 4 eller afhængigt af hvilken en du har. Kig på undersiden af tingen, og læs (med småt), eller spærg nogen.

### OS

Her skal vi bruge `RASPBERRY PI OS LITE (64-bit)`. På ældre maskiner kan det være en fordel med 32-bit.

### medie (at skrive på)

Sæt et micro-SD kort i en USB-kortlæser og sæt den i din pc.

Nu skulle du gerne kunne vælge det micro-SD du har sat i, på listen.
Undgå at vælge PC'ens harddisk (sandsynligvis er den skjult).

### Flere indstillinger...

![](assets/2024-03-18-15-01-28.png)

Når de tre ovenstående er valgt, trykker du på __NEXT__.

![](assets/2024-03-18-14-59-31.png)

Vælg __EDIT SETTINGS__

Her er tre faner. Den første er den vigtigste:

![](assets/2024-03-18-15-10-03.png)

___Udfyld alle felter!___

___Skriv ned på papir___. Hvis du glemmer det, kan vi ikke få oplysnigerne tilbage. Vi kan _kun_ skrive OS'et på SD-kortet igen. Altså; forfra.

#### Hostname
Din pi _skal_ have et hostname der ikke er i brug, så du kan lige så godt finde på noget unikt.  
Vi skal _Hostname_ til at tilslutte til pi'en om lidt så hvis flere maskiner hedder det samme, kan vi ikke finde den rigtige...

#### Username
Opret gerne en bruger der hedder `stulab`.

#### Password
Brug det password du bruger på PC'en (se klistermærket).

#### SSID 
Skriv `Glasvej`. Hvis du er på Glasvej... ellers det du bruger på din PC.  
Er ofte for-udfyldt, fra PC'ens wifi indstilliger.

#### Password (til wifi)
Skriv det password du kan se på skiltet på væggen.

#### Wireless LAN country
___SKAL___ være `DK`!

#### Locale Settings
Sæt den bare til `Europe/Copenhagen` og `dk`.  
Kan ændres senere...

På den næste fane, __SERVICES__

![](assets/2024-03-18-15-20-48.png)

#### SSH

SSH ___skal___ være enabled, med __password__.

### Start op
Sæt kortet i PI'en og sæt strøm til.  
Vent til den lyser fast grønt.

### Test net
I `cmd` eller i `powershell` prøver vi om der hul igennem på netværket:

    ping testpi

![](assets/2024-03-18-15-39-43.png)

### Tilslut med `ssh`

For at få forbindelse til Pi'en tilslutter vi med _SSH_ (Secure SHell).

I skabelonen her udskftes \<username> og \<hostname> med de rigtige, som du har angivet ovenfor _og skrevet ned_.

    ssh <username>@<hostname>

bliver f.eks. til

    ssh stulab@rottepi.local

![](assets/2024-03-18-15-57-24.png)

Nu har vi en linux `bash`-prompt, så nu kan vi gøre (næsten) _alt_, på pi'en'.