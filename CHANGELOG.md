# Ändringshistorik – Svinstark

Här finns hela resan för träningsappen **Svinstark**, med den senaste versionen överst. Appen är byggd för att fungera helt utan nätverk på gymmet och bevarar all träningshistorik vid uppdatering.

---

## v4.4.2 – Kvalitets- och stabiliseringsuppdatering (2026-12-27 – 2026-12-28)
*Samma versionsnummer (`versionName 4.4.2`, `versionCode 21`) med 58 riktade förbättringar och buggfixar efter djupgranskning och testning.*

### Nya funktioner & förbättringar
- **Passvy och loggning:**
  - Klara set kan fällas ihop för bättre överblick under passet.
  - Frivilligt viktförslag på nästa öppna arbetsset när det finns användbar tidigare progression (ändrar aldrig redan klara set eller reps).
  - Automatisk rullning till nästa set efter KLAR, både i vanliga övningar, i superset och i liggande läge.
  - Kraftigt snabbare öppning och redigering av pass även med flera års träningshistorik.
  - Stöd för att ta bort och ångra ett felaktigt tillagt set, samt varning om en orimligt hög vikt skrivs in av misstag.
  - Tangentbordet döljer inte längre KLAR-knappen eller textfält; i liggande läge samsas musik- och verktygsraden så att hela setet syns.
- **Säkerhetskopia & återställning:**
  - Tydlig förhandsgranskning av datum och innehåll med bekräftelse innan en kopia läses in.
  - Valbart per export att ta med privata framstegsbilder i ett lokalt ZIP-arkiv (avstängt som standard; annars vanlig JSON-fil).
  - Varje sparad kopia kontrolleras direkt efter skrivning så att tomma eller skadade filer aldrig räknas som giltiga backuper.
- **Löpning & GPS:**
  - Pågående GPS-runda sparas löpande på telefonen och överlever om appen stängs mitt i löpningen, och visas som pågående/pausad på startsidan.
  - Riktig GPX-import på telefon inklusive snitt- och maxpuls från Garmin-filer.
  - Bättre filtrering av GPS-hopp, mer exakt beräkning av höjdmeter och aktuellt tempo, samt automatiskt dubblettskydd mellan telefon, klocka och GPX-fil.
  - Källhänvisning för OpenStreetMap direkt på kartan och sparat val för röstcoachen.
- **Klocksynk (Health Connect):**
  - Läser sträcka och kalorier från källappen så pass inte får 0 km eller felaktig kaloriberäkning.
  - Känner igen boxning korrekt och skriver aldrig över egna ändringar eller borttagna pass vid nästa synk.
  - Håller alla läsningar inom en tydlig rullande 30-dagarsgräns och visar genväg till Health Connect om behörighet nekats.
- **Timrar (vila & rondtimer):**
  - Rondtimern minns egna ronder och signalval efter omstart och visar större siffror under passet.
  - Förebygger att en ny vila fryser eller avbryts av slutsignalen från förra vilan, och ser till att Stoppa/Nollställ alltid tar bort både notis och bakgrundstjänst.
- **Statistik, Coach, Programguide & Kompisar:**
  - Tidsproportionerliga grafer i Statistik och sammanslagen historik per övning.
  - Coachråd baseras endast på nattens färska sömn, din egen normala vilopuls och senaste månadens löpning.
  - Bättre viktförslag när en vikt varit för tung, bevarade veckopoäng och fungerande streak-sköldar.
  - Mer varierade pass i Programguiden samt varning innan osparade ändringar i programbyggare, hemmagym eller formulär tappas.
  - Tydligare delningsbilder som inte kapar långa namn eller värden, veckosvit i veckor och begripliga svenska felmeddelanden i kompisgruppen.
- **Tillgänglighet & gränssnitt:**
  - Uppmätt och förbättrad färgkontrast i alla 9 teman, skärmläsarnamn på alla ikonknappar och full läsbarhet med 200 % textstorlek.
  - Ingen vit startblixt vid öppning av appen, bevarad rullposition och filter när du byter flik samt korrekt statusrad på vikbara telefoner.

### Viktiga buggfixar
- Ett pågående pass med loggade set sparas nu alltid i historiken i stället för att raderas om du startar ett annat pass.
- Snabba tryck på reps, vikt, KLAR och "+ Set" tappas inte längre när databasen jobbar.
- Passklockan räknar inte längre in långa uppehåll på över tre timmar när ett pass glömts öppet.
- Rättade att framstegsbilder från galleriet fick dagens datum och att nytagna bilder kunde försvinna vid tryck utanför rutan eller rotation.
- Valfri serversynk stängs av direkt när reglaget slås av, avbryter väntande utskick vid ändrad adress/nyckel och skickar aldrig träningsdata vid "Testa anslutning".

---

## v4.4.2 (2026-12-27)
*`versionCode 21`*

### Nya funktioner & förbättringar
- **Övningshistorik över programgränser:** Tidigare loggade vikter, "Senast:"-rader och progressionsförslag följer nu med mellan olika program, passdagar och svenska/engelska övningsnamn — även från delvis genomförda pass.
- **Stärkt passklocka:** Passets aktiva tid sparas löpande så längden inte nollställs om appen laddas om under ett långt gympass.
- **Gemensam uppvärmningslogik:** Enhetliga uppvärmningsset (U-set) i samtliga inbyggda program och i programguiden.
- **Synkad superset-växling:** Växlingen mellan två övningar i ett superset hamnar inte längre i otakt när ena övningen har fler uppvärmningsset.
- **Tydligare svenska i superset:** Rensade bort ordet "partner" i alla knappar och texter för superset.

### Buggfixar
- Bytte teknikvideo för kabel-sidolyft bakom ryggen till en tydlig kortdemo som verkligen visar kabeln bakom ryggen.

---

## v4.4.1 (2026-12-27)
*`versionCode 20`*

### Nya funktioner & förbättringar
- **"Ont / Anpassa" mitt i passet:** Ny funktion under aktivt styrkepass som direkt byter ut eller viktanpassar kvarvarande övningar vid smärta eller stelhet utan att ändra redan klara set, grundprogrammet eller din progressionshistorik.
- **Total videorevision:** Gick igenom alla inbyggda övningslänkar och bytte långa samlingsvideor mot korta, renodlade teknikdemos samt lade in spärr mot långa klipp utan starttid.

---

## v4.4 (2026-12-26)
*`versionCode 19` (versionsnummer 4.3 hoppades över direkt från 4.2.2 till 4.4)*

### Nya funktioner & förbättringar
- **Pålitliga bakgrundstjänster:** Riktiga förgrundstjänster (Foreground Services) för GPS-löpning och rondtimer så att mätning och signaler fortsätter även när skärmen är släckt.
- **Enkelhetsläge:** Valbart avskalat läge för den som vill ha en renare och lugnare vy utan extra moduler.
- **Skivstångsladdning direkt i övningskortet:** Snabb överblick över vilka viktskivor som ska på stången.
- **Backup-förbättringar & Android-regler:** Utökat backupformat (v10) och tydliga regler för Androids automatiska säkerhetskopiering så privata bilder aldrig lämnar telefonen.
- **Valfri egen hälsosynk:** Avancerat tillval (avstängt som standard) för den som vill skicka en sammanfattning till egen HTTPS-mottagare.
- **Tema- och gränssnittsputs:** Finslipade detaljer, ikoner och läsbarhet i samtliga 9 teman.

---

## v4.2.2 (2026-12-26)
*`versionCode 18`*

### Förbättringar & buggfixar
- **Startguiden:** Går nu att bläddra både framåt och bakåt med stöd för systemets bakåtgest samt uppdaterad förklaring av RIR, uppvärmningsset och superset.
- **Renare dialoger:** Tog bort extra hjälptext längst ner i rullbara rutor men behöll tydlig rullist och mjuk toning i nederkant.
- **Strikt RIR-val & teknikruta:** Förtydligad teknikdialog och renare val av RIR i passvyn.
- **Kalender, historik & kompis-synk:** Bättre visning av passlängd i kalender och historik samt stabilare synkning av kompislistan.

---

## v4.2.1 (2026-12-25)
*`versionCode 17`*

### Nya funktioner & förbättringar
- **Fortsätt avbrutet pass:** Möjlighet att ta upp ett påbörjat styrkepass där du slutade utan dubbletter eller dubbel XP.
- **Synlig passlängd:** Visar hur lång tid styrkepass, boxningspass och löprundor tog direkt i Historik.
- **Kompisarnas senaste pass:** Tryck på en kompis i gruppen för att se senaste pass (med integritetsreglage om du själv vill dela dina pass).
- **Uppdaterat 3-dagarsprogram:** Nya magövningar och uppdaterade teknikråd enligt senaste hypertrofiforskningen.
- **Startguide & kalender:** Steg i startguiden om RIR, U-set och superset, tydlig rullist i dialoger och renodlad startsidekalender.

---

## v4.2 (2026-12-21)
*`versionCode 16`*

### Nya funktioner & förbättringar
- **Skarp utrustningsmatchning för hemmagym:** Hård filtrering på din valda hemmautrustning, 39 rena kroppsviktsövningar och utrustningsmatchade YouTube-sökningar.
- **Anatomisk muskelkarta:** Detaljerad, proportionerlig fram- och baksida av kroppen i alla 9 teman.
- **Egna viktsteg & viktmagasin:** Sätt eget viktsteg eller viktmagasin per övning (t.ex. 15 lb-magasin) och skriv vikt direkt i textfältet.
- **Smart Health Connect-matchning:** Automatisk synk av boxning och löpning, granskningsruta med "Hoppa över" för oklara pass och dubblettfri sammanslagning med manuellt loggade pass.
- **Kamerafix för framstegsbilder:** Stabilare fotografering med rätt bildrotation utan onödig kamerabehörighet.
- **Kompisgrupp & enhetligt gränssnitt:** Bekräftelsedialoger vid borttagning, klickbara kompisprofiler, hinder mot att peppa sina egna inlägg och samordnad knappdesign i hela appen.

---

## v4.1 (2026-12-14)
*`versionCode 15`*

### Nya funktioner & förbättringar
- **Gummiband (motståndsband):** Stöd för att registrera egna band och välja bandkombinationer med förankringsnotering under pass.
- **Flera loggningslägen:** Stöd för övningar som loggas med tid (sekunder), motståndsband, kroppsvikt eller isometriskt håll utöver vanlig vikt.
- **Aktiveringsköer:** Korta tekniktips för rätt muskelkontakt på varje övning.
- **Interaktiv programguide:** Skapa skräddarsydda program utifrån mål, antal dagar, fokus och tillgänglig utrustning.
- **Parallella program:** Möjlighet att växla mellan flera aktiva program med egen passkö per program.
- **Gruppflöde i Kompisar:** Dela avklarade pass i kompisgruppen och skicka pepp på varandras pass (med offline-kö).
- **Förbättrad rondtimer:** Bättre kontroll över ronder, pauser och ljudsignaler.

---

## v4.0 (2026-12-14)
*`versionCode 14` — första samlade Git-milstolpen i kodrepot*

### Nya funktioner & förbättringar
- **Hemmagym & "Kör hemma idag":** Ange vilken utrustning du har hemma (hantlar, kettlebells, träningsredskap m.m.) och anpassa pass direkt.
- **Löpcoach & maratonmål:** Automatiska veckomål och vägledning inför lopp eller personliga löpmål.
- **Rondtimer:** Inbyggd timer för boxning och intervallträning.
- **Privata framstegsbilder:** Spara bilder lokalt och helt privat i appens egen lagring (aldrig i telefonens publika galleri eller i molnet).
- **Delningsbara passkort:** Skapa snygga sammanfattningsbilder från avslutade pass.
- **Uppdrag, märken & streak-sköldar:** Veckouppdrag, upplåsbara märken och skydd för din träningsvecka vid sjukdom eller vila.
- **Veckoöversikt & programhantering:** "Idag"-knapp och "+ Logga pass" direkt i veckoöversikten, mjuk arkivering av program så historik alltid bevaras, förbättrad löpsummering efter avslutad runda samt namnbyte av det inbyggda 3-dagarsprogrammet till "Joacims program".

---

## Tidigare milstolpar före Git-baslinjen (2026-12-05 – 2026-12-13)
*Sammanställt utifrån appens databasversioner (Room v1–v7), byggplan och funktioner som byggdes innan Git-repot initierades vid v4.0.*

### v3.3 (`versionCode 13`)
- Interaktiv vektorbaserad muskelkarta (både per övning och som veckovolym-värmekarta i Statistik).
- Offline realtidscoach med dagsformsincheckning (1–5) inför pass.
- Interaktiv startguide för nya användare.
- Buggfixar för löptimer vid sidöppning, användarnamn i Kompisar, datum/tid-knappar för vikt och Health Connect-läsning av sömn och vilopuls.

### v3.2.1 (`versionCode 12`)
- Riktig OpenStreetMap-karta i löpvyn.
- Automatisk Garmin-synk via Health Connect för löppass, puls, vilopuls, sömn och steg.
- Val av datum/tid och möjlighet att radera enskilda viktloggar.
- "Dela kod"-knapp för att bjuda in kompisar via SMS/chatt.

### v3.2 (`versionCode 11`)
- Appen fick namnet **Svinstark** och sin egen adaptiva appikon.
- Kompisar-fliken med privata kompisgrupper och topplistor (offline-first med valfri synk och integritetsval).
- GPS-löpning med ruttinspelning, tempo, höjdmeter, uppskattat VO2 max och GPX-import.
- Nivåer, XP, träningssvit och mediekontroller direkt i passvyn.

### v3.1 (`versionCode 10`)
- Kroppsmått (cm) och kroppssammansättning med synk via Health Connect (bl.a. smart våg).
- Lokal progressionsmotor, veckovolym per muskelgrupp och deload-indikator.
- Komplett tvåspråkig övningskatalog (svenska + engelska) och uppdatering av alla program enligt 2023–2026 års hypertrofiforskning.
- Ny och pålitligare ljudmotor för vilotimerns ljudsignaler.

### v3.0 (`versionCode 9`)
- Rullande passkö utan låsta veckodagar — appen föreslår alltid nästa pass i turordning.
- Programväljare i 3 steg (Skapare → Program → Antal dagar) med öppet publicerade evidensbaserade träningsprogram.
- Byggare för egna pass och övningar med automatisk YouTube-länkning.
- Progressionsgrafer, PB-markering och lokal JSON-backup/import.

### v2.1 – v2.3 (`versionCode 6–8`)
- Nytt stilrent standardtema **Neutralt** (totalt 9 helt olika teman: Neutralt, Winamp Classic, Serietidning, Art Deco, Amiga 500, Pip-Boy, Synthwave, Tivoli och SCUMM).
- Egenritade vektorikoner anpassade för varje tema, inklusive tydliga boxnings- och löpningsikoner.
- 9 unika offline-ljud vid 00:00 i vilotimern samt kort vibration (180 ms).
- Horisontell veckosvepning, indikator på anteckningsknappen när en övning har sparad anteckning och snabbåterställning vid övningsbyte.

### v2.0 (`versionCode 5`)
- Personligt 3-dagarsprogram med YouTube-länkar och moderna tekniktips.
- Stöd för uppvärmningsset (U), dropsets och supersets.
- Utbytesövningar under pågående pass, sparade övningsanteckningar och skivstångskalkylator med valfri stångvikt.
- Förstorade knappar i ytterskärmsläget.

### v1.7 (`versionCode 4`)
- Första stora visuella omarbetningen med 8 genomarbetade retro- och specialteman med egna offline-typsnitt, specialritade bakgrunder och temaanpassade vilomätare.
- Ultrakompakt ytterskärmsläge för vikbara telefoner samt "Håll skärmen vaken under vila".

### v1.0 – v1.6 (Projektstart 2026-12-05, `versionCode 1–3`)
- Offline-first Android-app för styrketräning med inlästa träningsprogram, aktiv passloggning (vikt, reps, förra passets resultat), nedräknande vilotimer med notis/vibration, träningshistorik, veckoöversikt samt loggning av boxning och löpning.
