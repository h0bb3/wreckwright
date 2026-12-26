# Wreckwright

Huvudadressen https://h0bb3.github.io/wreckwright/ visar den version som en främling förstår på telefonen (v1, 24 december 2026). Originalet ligger fryst på https://h0bb3.github.io/wreckwright/v0/. Tobias valde bytet själv samma dag, efter att först ha velat ha ut originalet precis som det var till en video.

- `v0/index.html` är originalfilen `wreckwright-v0.html` (sha256 `cf2b3fe2ecc7d53055662daebb7ab739d4e71b5fb72026a303d7a0721a3e6937`) med två tillägg: raden om att det är en prototyp (dold i strid och svets, där skärmhöjden är uträknad) och en tom ikon så att webbläsaren inte loggar 404. Ändra eller flytta den inte utan att Tobias bett om det.
- `index.html` byggs på datorn homarchy ur `~/circus-inkorg/armada-pitch/tobias-idle/steg1/game` med `tools/bundle.py`. Ändra källan där, inte den byggda filen. Samma fil visas på en sida i circus.
- Källan och `tools/check.py` i steg1 delas av alla grenar. Ett grenbyte här ändrar ingen av dem. Jämför därför ett nybygge med grenens `index.html` före ändringar så att en annan grens opublicerade arbete inte följer med.
- Tobias provade v0 och förstod varken vad som hände eller vad han skulle göra. Regler sedan dess: en lysande knapp per skärm och alltid en, varje val visar sin följd som en siffra före trycket, inga ord som måste förklaras, aldrig ett läge utan nästa steg. Nya regler visas en i taget. Hellre mindre innehåll än mer.
- Ett tryck på ett ensamt skepp i strid låter ledtråden om Fire stå kvar. Råd om placering visas först när det finns fler skepp.
- Kör `tools/check.py URL` i steg1 mot den byggda filen före publicering. Den behöver Playwright, som finns i `~/.cache/circus-suites/venv` på homarchy.
- Pröva ändringar med någon som bara får skärmen och ombeds berätta målet. Lyssna på vad den gissar, inte bara på om den svarar rätt.
- Menyn som öppnas från svetsning, vrak, skeppskort eller reservdelar (`weld`, `loot`, `ship`, `spares`) går med Back tillbaka dit. Skicka aldrig tillbaka spelaren till `join`: den skärmen lägger till ett skepp varje gång den visas.
- Escape följer dialogens knapp före Back. På ”Welcome back” ska det öppna första vraket och släppa spärren på `#app`. Ett långt tryck får bara stänga en nivå. I skeppskortet bläddrar vänster- och högerpil med samma del öppen. På flottans kort i hemvyn och i strid ändrar pilarna fortfarande ordningen.
- Vid svetsning följer Escape `Back` till reservdelarna eller `Other piece` till samma vrak. Saknas båda händer inget. I ett vrak från en räd följer Escape `Later` hem. Undvik `Keep it for later` vid backning eftersom det tar delen ur vraket.
- Ett val av del går att ångra ända tills den svetsas fast, även med ett enda skepp: `Other piece` går till samma vrak. Knappen visas bara när vraket har fler än en del. Vraket visas då redan isär (`stage.over`), utan ny explosion.
- I skeppskortet räknas skadeändringen för det visade skeppet, även när man bläddrar med en del öppen. `Spare parts` visar i stället bästa utfallet i hela flottan. Störst ökning kommer först i båda vyerna. Vid lika värde behålls lagringsordningen. Bara delar av samma typ och nivå räknas ihop som `×2`, `×3` osv.
- Från sektor 2 räknar `Melt … weaker parts` alla exemplar med ±0 eller minus i `Spare parts`. Två i samma rad räcker. Varje exemplar ger sitt smältvärde. En del som ger plus på ett enda skepp ska behållas med sitt ursprung och sin plats i lagringsordningen.
- I skärmprovet gick tre delar att läsa som tre hela rader, även raden med plus. Behåll därför både antalet och `±0 or less` när knappen ber om bekräftelse. Bekräftelsen gäller bara medan samma knapp visas.
- Efter samlad smältning visas bästa kvarvarande del överst och kvittot tar knappens plats ovanför `Back`. `Melt one` behåller rullningsläget.
- Platsen på skeppskortet följer flottans ordning. Använd `firing` med `n:1` som på hemvyn så att en motor som skjuter varannan runda räknas med. Med fler än fem skepp visas `Silent` eller `Jammed` bara om skeppet inte kan skjuta i någon möjlig grupp om fem i den ordningen. När spelaren möter den första fienden med Jammer har flottan redan tio skepp.
- Visa en kort ledtråd bara när skeppet inte kan skjuta. I skärmprovet såg ±0 på `Reinforce` ut som ett räknefel när `Jammed` stod ensamt. Fienden blockerar första platsen även med en starkare del.
- I v1 ger en vunnen strid alla skepp i flottan en seger. Räder under frånvaro räknas inte. Äldre sparningar kan sakna `c.won` eller `p.from`. Visa delens ursprung som vanlig text och rätta `an Copper` och `an Glass` vid visning utan att skriva om sparningen.
- `Reinforce` visar samma mått som reservdelarna även när spelaren inte har råd. `gainOf` räknar skillnaden mellan flottans avrundade skada per runda före och efter en nivåhöjning. Avrundar man själva skillnaden kan siffran avvika från det spelaren ser efter köpet.
- Håll bekräftelsen av `Reinforce` under statusraden och låt den försvinna när spelaren byter skepp eller lämnar skeppskortet så att den inte skymmer nästa val. `Keep it for later` behöver däremot visa sin bekräftelse på nästa skärm.
- v1 sparar i `localStorage` under `wreckwright-2`, v0 under `wreckwright-1`. v1 får läsa v0:s sparning men aldrig ändra den.
- `Transfer fleet` i menyn är hopfälld bredvid `Flight log` när `localStorage` finns (`KEEPS`); utan varaktig lagring (`!KEEPS`) visas samma `.keep`-ruta öppen som förut. `Copy my fleet` använder `navigator.clipboard.writeText` först och faller tillbaka till textfältet + `select()`/`execCommand('copy')`. `Use this fleet` går via `swapFleet` så att tidigare lokal flotta sparas i `wreckwright-2-before` (`Go back to the fleet I had before`), och behåller den överförda flottans giltiga `Flight log` medan enhetens ljudläge ligger kvar.
- Raden om prototyp (`#credit` i menyn i v1) länkar i ny flik (`target="_blank" rel="noopener"`) till Loggen-inlägget `https://h0bb3.github.io/log/2026/12/24/two-games-i-dont-understand.html`.
- Flight log är spelarens egen lista och skickas ingenstans. Ingen telemetri ska läggas till.

## Publicering

Tobias beslutade den 26 december 2026 att arbetaren publicerar testade ändringar i Wreckwright v1 utan att fråga på nytt. Slå ihop ändringen med `main`, pusha till GitHub och kontrollera den publicerade sidan. GitHub Pages läser roten på `main` utan byggsteg. Originalet i `v0/` är fortsatt fryst.
