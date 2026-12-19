# 8x8 Media Player — KvizRadio

Pustanje online radija tokom pab kviza: muzika izmedju rundi i u pauzama, sa
dugmetom koje voditelj moze da pritisne bez gledanja.

Isti stil kao [PabKviz8x8Hub](https://github.com/neonknight4/PabKviz8x8Hub)
(paket `its.*`, programski JavaFX UI, podesavanja u APPDATA), pa `radio` i
`player` paket mogu kasnije da udju u HUB kao modul - nijedna klasa u njima ne
zna za JavaFX.


> **English summary.** KvizRadio is a desktop internet-radio player (Java 17, JavaFX) for our pub quiz nights: music between rounds, with a button the host can press without looking.
>
> - stations from the Radio Browser API, with mirror discovery and failover, search by genre / country / name, 24h cache
> - playback through vlcj (libVLC), automatic reconnect with backoff (2s, 4s, 8s, 15s, then every 30s), fade-out
> - current song from ICY stream metadata, or audio recognition (shazamio) for stations that don't send it
> - favourites in groups, ad skipping, spectrum visualiser, history of played songs, keyboard shortcuts
> - Windows installer (bundles VLC, Python and ffmpeg) and Linux `.deb`, both built by GitHub Actions from a version tag
>
> About 40 classes. The `radio` and `player` packages have no JavaFX dependency, so they can later move into the HUB (a private repository) as a module. The rest of this README is in Serbian.

## Sta radi

- **Radio Browser API** (https://api.radio-browser.info) - mirror discovery sa
  failoverom, pretraga po zanru / drzavi / imenu, brojac klikova, kes 24h
- **vlcj** (libvlc) za zvuk - `javafx.scene.media` ne svira Icecast pouzdano
- **auto-reconnect** kad strim pukne: 2s, 4s, 8s, 15s, pa svakih 30s
- **fade out** ~2s pa stop, i momentalni stop
- **naziv pesme** koja ide: iz ICY metapodataka strima, a za stanice koje ih ne
  salju prepoznavanje zvuka - samo, na svakih 90s, ili dugmetom PREPOZNAJ
  (shazamio, besplatno)
- mute pored VOL; fade out; sekcije Domace (Pop/Rock/Folk/Ex-Yu), Zanrovi,
  Bez reklama, Omiljene, Sakrivene
- **grupe omiljenih** (Pauza, Zagrevanje...): desni klik na karticu u omiljenima
- **spektar** u donjem baru dok muzika svira - zlatne trake, brojevi iz VLC-a
- **preskakanje reklama** (dugme BEZ REKLAMA): kad stanica javi da pesma ne
  ide, prelazi na sledecu iz istog spiska - samo stanice koje salju naziv
- **slusane pesme**: svaka pesma sa trake (izvodjac i naslov) upise se sa
  vremenom i stanicom u `pesme.txt`; klik na krug sa logom stanice otvara spisak
- precice: `Space` play/stop, `F` fade out, strelice jacina

## Instalacija

Gotovi instaleri stoje na [Releases](https://github.com/neonknight4/8x8-Media-Player/releases/latest);
oba fajla pravi GitHub Actions iz istog taga (`v1.7`, `v1.8`...). Java se ne
instalira ni u jednom slucaju - instaler nosi svoj runtime. Za build iz izvora
vidi *Zahtevi*.

| gde | fajl | sta jos treba |
|---|---|---|
| Windows 10/11 (64-bit) | `KvizRadio-<verzija>.exe` | nista - nosi svoj VLC, Python i ffmpeg |
| Linux (Ubuntu 24.04 / Debian, amd64) | `kvizradio_<verzija>_amd64.deb` | `vlc` (apt ga povuce sam) |

### Windows

1. Sa [Releases](https://github.com/neonknight4/8x8-Media-Player/releases/latest)
   skini `KvizRadio-<verzija>.exe` (~160 MB).
2. Dupli klik. Instaler nije potpisan, pa Windows moze da javi
   *"Windows protected your PC"* - **More info** -> **Run anyway**.
3. Izaberi folder (podrazumevano `%LOCALAPPDATA%\KvizRadio`) i da li hoces
   precicu na desktopu. Instalira se samo za tvog korisnika, administratorska
   prava ne trebaju.
4. Pokretanje: Start meni -> **KvizRadio**, ili precica na desktopu.

Prepoznavanje pesme (dugme PREPOZNAJ) radi odmah, ne postavlja se nista.

**Nova verzija:** pokreni noviji `.exe` preko postojeceg - prepozna staru
instalaciju i zameni je. Podesavanja i omiljene ostaju (`%APPDATA%\KvizRadio`).

**Uklanjanje:** Settings -> Apps -> Installed apps -> **KvizRadio** ->
Uninstall. Folder `%APPDATA%\KvizRadio` ostaje; obrisi ga rucno ako hoces i
podesavanja da nestanu.

### Linux (Debian / Ubuntu)

1. Sa [Releases](https://github.com/neonknight4/8x8-Media-Player/releases/latest)
   skini `kvizradio_<verzija>_amd64.deb` (~35 MB).
2. Instaliraj iz foldera gde je fajl. `./` ispred imena mora - bez njega apt
   trazi paket u repozitorijumu, ne fajl:

   ```bash
   cd ~/Downloads
   sudo apt install ./kvizradio_*_amd64.deb
   ```

   apt sam povuce `vlc` ako ga nema.
3. Pokretanje: meni -> **KvizRadio**, ili iz terminala
   `/opt/kvizradio/bin/KvizRadio`.

Paket je gradjen na Ubuntu 24.04; na starijim izdanjima (22.04) ne mora da
prodje, jer `Depends` nosi imena paketa sa 24.04 (vidi *Linux instaler*).

**Prepoznavanje pesme (opciono).** Naziv pesme iz samog strima radi i bez
ovoga; ovo treba samo za dugme PREPOZNAJ i stanice koje naziv ne salju.
`postavi-shazam.sh` nije u `.deb`-u, skida se iz repoa:

```bash
sudo apt install python3-venv ffmpeg
curl -LO https://raw.githubusercontent.com/neonknight4/8x8-Media-Player/main/postavi-shazam.sh
bash postavi-shazam.sh
```

Skripta napravi venv u `~/.config/KvizRadio/venv`, gde ga aplikacija sama
nadje - u konfiguraciji se ne upisuje nista.

**Nova verzija:** isto kao instalacija, `sudo apt install ./kvizradio_<nova>_amd64.deb`.
Verzija mora biti veca od instalirane. Podesavanja ostaju (`~/.config/KvizRadio`).

**Uklanjanje:**

```bash
sudo apt remove kvizradio
```

`~/.config/KvizRadio` (podesavanja, omiljene, venv za Shazam) ostaje; obrisi
ga rucno ako hoces sve da nestane.

## Naziv pesme

Prvo se cita sa samog strima, iz ICY metapodataka (`StreamTitle`). To se radi
sopstvenim zahtevom, ne preko VLC-a: mereno na istim stanicama, vlcj daje naziv
za 5 od 14, a direktno citanje za 7 od 13 - ukljucujuci SomaFM i SWR3, gde vlcj
vraca prazno. Cita se jedan blok pa se veza zatvara, na svakih 15 sekundi, da se
ne trosi slusalacko mesto na manjim stanicama.

Za stanice koje naziv uopste ne salju (OK radio, Naxi, Pink, 202...) pesma se
prepoznaje sama: prvi put 20 sekundi posle pocetka, pa na svakih 90 dok
stanica svira, da naziv ne ostane od pesme koja je prosla. Ako ne prepozna
(reklama, prica), stari naziv se brise. Razmak se menja kljucem
`prepoznavanje.auto` u konfiguraciji, a `0` ga gasi. Uvek postoji i dugme
**PREPOZNAJ** u donjem baru.

Prepoznaje se preko biblioteke [shazamio](https://github.com/shazamio/ShazamIO),
u zasebnom Python procesu - isto kao sto HUB zove yt-dlp i ffmpeg. Skripta snimi
12 sekundi strima i vrati izvodjaca i naslov.

**Koristi Shazamov nezvanicni API.** To krsi njihove uslove koriscenja i puca kad
promene protokol - za licnu upotrebu je to tvoja odluka, ne za deljenje dalje.

Mereno, u istom trenutku sa onim sto javlja sam strim:

| stanica | ICY kaze | Shazam kaze |
|---|---|---|
| Cool Radio | Henny - Sava i Dunav | Henny & Breskvica - Sava i Dunav |
| Naxi Radio | *(ne salje nista)* | Oliver Mandic - Poludecu |
| Yu Eco | Jelena Rozga - Ljubi me | *(nije prepoznata)* |

Priprema: na Windowsu nikakva - instaler nosi svoj Python sa `shazamio`-om i
`ffmpeg`. Na Linuxu jedna komanda:

```bash
./postavi-shazam.sh
```

Putanja do Pythona se ne upisuje rucno. Trazi se redom:

| # | gde | ko to pravi |
|---|---|---|
| 1 | `prepoznavanje.python` iz konfiguracije | ti, ako hoces svoj |
| 2 | `python\` u instalaciji | Windows instaler |
| 3 | `~/.config/KvizRadio/venv/` | `postavi-shazam.sh` |
| 4 | `python3` / `python` sa PATH-a | sistemski, retko ima shazamio |

Probani su i **AudD** (placen, radjen bas za radio) i **AcoustID** (besplatan) -
oba izbacena. AcoustID za radio ne radi: na SomaFM strimu gde ICY javlja tacan
naziv (`Electric Skychurch - Heaven`) vraca `{"results": []}` i za 20s i za 60s
otiska, jer indeksira otiske **celih snimaka** i poredi ih po trajanju. To se ne
popravlja podesavanjem.

## Preskakanje reklama

Dugme **BEZ REKLAMA** u donjem baru, levo od VOL; zlatno je kad je ukljuceno i
pamti se izmedju pokretanja. Kad na stanici krenu reklame, prelazi se na
sledecu stanicu **iz istog spiska odakle je pustena**: zanr, domace, omiljene -
u omiljenima ista grupa (Pauza, Zagrevanje...). Spisak se pamti u trenutku
klika, pa vazi i posle Stop/Space kad se u medjuvremenu ode na drugu sekciju.

Reklama se ne cuje, nego se zakljucuje iz naziva koji stanica salje (ICY):
umesto `Izvodjac - Naslov` stigne prazan naslov, ime stanice, sajt
(`Radio 021 - www.021.rs`) ili tekst bez izvodjaca (Play: `Instaliraj PLAY
radio aplikaciju za Iphone i Android`). Kad tako ostane 30s, prelazi se -
dzingl izmedju pesama je kraci (na 021 ~10s). Uzivo: 021 je presao na pauzu u
17:19:38, aplikacija je presla na sledecu stanicu u 17:20:12.

**Radi samo na stanicama koje salju naziv pesme.** Mereno 25 minuta na 14
domacih stanica (23.10.2026): salju ga Play, Cool, 021 i Kiss FM; ostale
(Naxi, OK, Lola, S kanali, Pink...) salju prazno ili nista, i na njima dugme
ne radi nista.

Za te stanice je probano sa Shazamom (dva promasaja zaredom = reklama) i
izbaceno. Uzivo, za 13 minuta na "Sve domace", preskocio je tri stanice, svaki
put na kraju pesme: dzingl, voditelj ili domaca pesma koju Shazam ne zna
izgledaju isto kao reklama. Morava je 5 minuta zaredom bila "nepoznata", a
isecak bez pauza kakve ima govor - verovatno lokalna muzika. Obrnuto, dzingl
na produkcijskoj muzici ume da "prepozna" (`Suncatcher - Good Times` na folk
stanici), pa reklamu sa poznatom podlogom ne bi preskocio. Na kvizu je
skakanje usred muzike gore od propustene reklame.

Preskocena stanica se 5 minuta ne bira ponovo (reklamni blok traje par minuta).
Kad su sve u spisku na reklamama, ostaje se gde jeste. Stanica pustena sa
`Space` odmah posle pokretanja (ona od prosli put) nema spisak, pa se ne
preskace dok se ne klikne neka kartica.

Ogranicenja:

- isto izgleda i prica voditelja ili vesti, pa se i to preskace;
- stanica koja tokom reklama ostavi naziv poslednje pesme se ne prepoznaje -
  Cool radio, sudeci po merenju (jedna pesma stoji 5 minuta);
- naslov bez " - " se racuna kao "nije pesma", pa stanica koja pesme salje
  kao ime fajla (Kiss FM preko zeno.fm: `magla-krive-drine-album-...`) moze
  da bude preskocena usred pesme;
- ako se stanica pusti usred reklama, prelaz ceka prvu pesmu - tek tada se
  zna da stanica salje nazive.

## Zahtevi

### Linux

Provereno na Ubuntu 24.04. Ovo treba samo ako gradis iz izvora - gotov `.deb`
nosi svoj runtime i trazi samo `vlc` (vidi *Linux instaler*).

```bash
sudo apt install openjdk-21-jdk maven vlc
```

| paket | zasto |
|---|---|
| `openjdk-21-jdk` | projekat se gradi za Javu 17, radi i na 21 |
| `maven` | build |
| `vlc` | donosi `libvlc.so.5` i dekodere - vlcj svira preko njega, `javafx.scene.media` ne ume Icecast pouzdano |

`libvlc-dev` ne treba: vlcj trazi po obrascu `libvlc\.so(?:\.\d)*`, sto hvata i
`libvlc.so.5` koji dolazi uz `vlc`. Provera:

```bash
ls -l /usr/lib/x86_64-linux-gnu/libvlc.so*
```

Ako toga nema, aplikacija se ne pokrece nego javi da VLC nije nadjen.

#### Prepoznavanje pesme (opciono)

Samo ako hoces dugme PREPOZNAJ; naziv pesme iz samog strima radi i bez ovoga.

```bash
sudo apt install python3-venv ffmpeg
./postavi-shazam.sh
```

U konfiguraciji se **ne upisuje nista**. Skripta pravi venv na dogovorenom mestu
(`~/.config/KvizRadio/venv`) koje aplikacija sama nadje, isto kao sto na Windowsu
nadje Python iz instalera. Zavrsava sa `import shazamio`, pa pukne odmah ako
nesto fali, umesto da dugme tiho ne radi.

Zasto venv a ne sistemski pip: Ubuntu od 24.04 ima `EXTERNALLY-MANAGED`
(PEP 668), pa `pip install shazamio` van venv-a odbije sa
`error: externally-managed-environment`.

### Windows

- JDK 17+ i Maven za build; JDK 21 + WiX 3.x za pravljenje instalera
- VLC ne mora rucno: instaler nosi svoj libvlc (vidi *Windows instaler*)
- za prepoznavanje pesme ne treba nista rucno: instaler nosi svoj Python sa
  `shazamio`-om i `ffmpeg.exe` (vidi *Windows instaler*). Rucno se postavlja
  samo ako se pokrece iz razvojnog okruzenja, bez instalera.

## Pokretanje

```bash
mvn clean package
mvn javafx:run
```

U NetBeans-u Run radi direktno: glavna klasa je `its.kvizradio.Pokretac`, koja
ne nasledjuje `Application` - inace JVM odbija pokretanje sa classpath-a
porukom "JavaFX runtime components are missing".

CLI provera API-ja i zvuka, bez UI-ja:

```bash
java -cp "target/classes:target/libs/*" its.kvizradio.Cli -rs -n 10 -sviraj 20
java -cp "target/classes:target/libs/*" its.kvizradio.Cli -tag jazz -sviraj 0
```

## Linux instaler (.deb)

Pravi ga GitHub Actions (`.github/workflows/linux-installer.yml`), rucno ili na
tag `v1.1`, isti tag kao Windows instaler - na jednom Release-u stoje oba fajla.
Instalacija:

```bash
sudo apt install ./kvizradio_1.1-1_amd64.deb
```

Aplikacija ide u `/opt/kvizradio`, u meni je stavka **KvizRadio**, iz terminala
`/opt/kvizradio/bin/KvizRadio` (jpackage ne pravi link u `/usr/bin`). Java se ne
instalira - `.deb` nosi svoj runtime (~30 MB).

Za razliku od Windows-a, ovde se uz aplikaciju ne pakuje nista:

| sta | odakle | zasto ne u paketu |
|---|---|---|
| libvlc | `Depends: vlc` | VLC je u repozitorijumu, vlcj nadje `libvlc.so.5` sam |
| shazamio | `./postavi-shazam.sh` | PEP 668 trazi venv, a venv ide u home korisnika |

Build se vrti na **ubuntu-24.04**, ne `ubuntu-latest`: jpackage upisuje `Depends`
sa imenima paketa sa build masine (`libasound2t64`, `libglib2.0-0t64`...). Kad
GitHub pomeri "latest" na sledece izdanje, imena se promene i paket prestane da
se instalira na 24.04, a da se u repou nista nije menjalo. Iz istog razloga
paket gradjen na 24.04 ne mora da prodje na 22.04.

`--add-modules jdk.unsupported` mora: JavaFX-ov Marlin rasterizer trazi
`sun.misc.Unsafe`, pa se bez tog modula aplikacija digne i pukne na prvom
crtanju sa `NoClassDefFoundError: sun/misc/Unsafe`.

## Windows instaler

```
build-windows.bat 1.0
```

Pokrece se **na Windowsu**, treba JDK 21 (jpackage), Maven i WiX Toolset 3.x.
Izlaz je `dist\KvizRadio-1.0.exe`.

Instaler nosi sve sto aplikaciji treba - na tudjem laptopu u kafani se ne racuna
na to da je bilo sta instalirano, ni koja je verzija. Skripta sve skine sama pri
prvom pokretanju, u `tools\` (gitignore-ovan):

| sta | gde zavrsi | zasto |
|---|---|---|
| **VLC** `libvlc.dll`, `libvlccore.dll`, `plugins\` | `app\vlc\` | sviranje; kao sto HUB nosi yt-dlp |
| **vlc-cache-gen.exe** + `plugins\plugins.dat` | `app\vlc\` | kes plugina - bez njega je start spor (vidi nize) |
| **Python 3.12 embeddable** + `shazamio` | `app\python\` | prepoznavanje pesme bez instaliranog Pythona |
| **ffmpeg.exe** | `app\` | skripta njime snima isecak strima |

Python je 3.12, ne 3.13: `numpy` i `aiohttp` imaju gotove `cp312` wheel-ove za
`win_amd64`, pa pip nista ne kompajlira na build masini. Embeddable distribucija
nema pip i **ne gleda `site-packages`** dok se u `python312._pth` ne odkomentarise
`import site` - bez toga `import shazamio` puca iako je paket na disku. Build to
radi sam, pa proveri sa `python.exe -c "import shazamio"` i pukne ako ne prolazi.

Aplikacija bundlovani Python nalazi preko `Alati.nadjiFolder("python")`, isto kao
VLC. `prepoznavanje.python` u konfiguraciji i dalje pretegne, ako hoces svoj.

Cena je velicina: instaler poraste sa ~100 MB na ~320 MB.

VLC je pinovan na **3.0.x**: vlcj 4 radi sa libvlc 3, sa libvlc 4 ne.

### Kes VLC plugina (brzina pokretanja)

VLC-ov win64 zip **nema** `plugins\plugins.dat` - pravi ga tek VLC-ov instaler.
Bez njega libvlc pri svakom pokretanju ucita svih ~360 plugin DLL-ova da sazna
sta koji ume (a Defender skenira svaki), pa je KvizRadio na Windowsu dugo
stajao pre nego sto se prozor pojavi. Sam libvlc kes ne upisuje; to radi samo
`vlc-cache-gen.exe`, koji je u istom zip-u.

- build ga pokrene nad `tools\vlc\plugins` i pukne ako `plugins.dat` ne nastane;
- generator ide i u instalaciju, a `VlcKes` posle prikaza prozora napravi kes
  ponovo kad ga nema ili je od druge verzije (`plugins.dat.verzija`). Kes pamti
  vreme izmene svakog plugina, a to posle instalacije/update-a ne mora da bude
  ono iz build-a - tada bi libvlc tiho ucitavao sve kao bez kesa.

U logu stoji `libvlc spreman za N ms` i `KvizRadio ... - spreman za X s`.

**Za testirati (27.9.2026):** na Windowsu uporediti vreme pokretanja pre i posle
ove izmene - prvo pokretanje posle instalacije, pa drugo (tek tada je kes
sigurno vazeci).

`--add-modules jdk.unsupported` mora, isto kao kod `.deb`-a: JavaFX-ov Marlin
rasterizer trazi `sun.misc.Unsafe`, pa se bez tog modula aplikacija digne i
pukne na prvom crtanju sa `NoClassDefFoundError: sun/misc/Unsafe`.

U workflow-u sva imena promenljivih idu u vitice - `${env:VLC_VERSION}`, ne
`$env:VLC_VERSION`. PowerShell posle `$env:` cita ime dokle god nailazi na
dozvoljene znake, a crtica i kosa crta to jesu: `"vlc-$env:VLC_VERSION-win64.zip"`
je promenljiva `VLC_VERSION-win64.zip`, koje nema, pa preuzimanje ode na 404.

Isto radi i GitHub Actions (`.github/workflows/windows-installer.yml`), rucno
ili na tag `v1.1`; instaler ide kao Release asset.

## Spektar

VLC-ov modul `visual` crta spektar kao sliku; aplikacija iz te slike cita samo
visine po opsezima, a trake crta sama - zlatno na crnom, u istim bojama kao
ostatak. Sama VLC-ova slika (sarena, zeleno-zuta) se nigde ne prikazuje.

Dve stvari koje su morale da se rese:

- opcije idu na **fabriku** (instancu libvlc-a), ne na medij. Kao opcije medija
  se ne primene i ne stigne nijedan kadar;
- radijski zvuk je jako kompresovan, pa sve trake stoje izmedju 0.7 i 0.8 -
  bez rastezanja opsega se ne bi videlo da se mrdaju. Zato UI vodi klizni
  minimum i maksimum, pa preko njih rasteze prikaz.

## Podesavanja

Stoje van instalacije, u `%APPDATA%\KvizRadio` (Windows) odnosno
`~/.config/KvizRadio` (Linux):

| fajl | sta |
|---|---|
| `kvizradio.properties` | levi meni: grupe, stavke, tagovi po stavci |
| `mreze.json` | mreze bez reklama (Radio Caprice, SomaFM, Radio Paradise...) |
| `omiljene.json` | omiljene stanice |
| `omiljene-grupe.json` | koja omiljena stanica ide u koju grupu |
| `stanje.properties` | jacina, poslednja stanica, preskakanje reklama |
| `pesme.txt` | slusane pesme: `2026-11-12 21:42:05 \| Naxi Radio \| Oliver Mandić - Poludeću` |
| `kes/` | odgovori API-ja, vaze 24h |

Prve dve se prvi put prekopiraju iz aplikacije i posle su tvoje - tagovi na
Radio Browser-u su neuredni ("folk", "narodna", "turbo folk"), pa se dopunjuju
bez rekompajliranja.

## Struktura

```
its/kvizradio/
  radio/    RadioBrowserService, Stanica, Sekcija, Meni, Odeljak,
            BezReklama, FavoritesStore     - API i podaci, bez JavaFX-a
  player/   PlayerService                  - vlcj, bez JavaFX-a
  ui/       Sidebar, PlayerBar, Kartica    - JavaFX
  KvizRadioApp, Podesavanja, Alati, Json, Cli
```
