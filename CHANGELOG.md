# ARTUR – historie verzí

Číslování: HLAVNÍ.ETAPA.OPRAVA. Druhé číslo odpovídá etapě vývoje, třetí opravám a drobnostem v ní.
Každá verze je na GitHubu označená tagem `vX.Y.Z` a její kopie je ve složce FAKTUR\ARTUR-verze.

## 0.6.15 (2026-12-02)
- Vyhledávání ve Fakturách a Adresáři: pole se už po každém písmenu nepřekresluje – lze napsat celé slovo či číslo najednou, filtruje se jen tabulka pod ním. Esc hledání vymaže.

## 0.6.14 (2026-12-01)
- Měsíční fakturace: pod koncepty je rozbalovací „Zahozené koncepty“ s tlačítkem Obnovit – vrátí přesně zahozený koncept (i s úpravami), nezávisle na šabloně.

## 0.6.13 (2026-12-01)
- Zahozený koncept ze šablony jde v Měsíční fakturaci vytvořit znovu (v sekci 1 je označen „koncept byl zahozen“ a jde zaškrtnout). Automatická příprava ho dál sama nevytváří. Potvrzení zahození to vysvětluje.

## 0.6.12 (2026-12-01)
- Když uživatel ještě nemá klíč ke Společnému adresáři, nevidí zákazníky (v konceptu nejde vybrat odběratele). ARTUR to teď v Adresáři, v konceptu faktury a v Měsíční fakturaci řekne a poradí, kdo mu má klíč udělit.

## 0.6.11 (2026-12-01)
- Odesílání: chybová hláška říká, ve kterém kroku selhalo (PDF faktury / Gmail / záznam o odeslání), podrobnosti jdou do konzole prohlížeče.
- E-mail k odeslání lze označit „Odeslal(a) jsem mimo ARTURa“ – zapíše se do historie faktury a zmizí ze seznamu, nic se neposílá.

## 0.6.10 (2026-12-01)
- Odesílání: při výpadku spojení s Gmailem („Failed to fetch“) srozumitelná hláška s radou zkontrolovat Odeslanou poštu a případně odeslat znovu. Neodeslaný e-mail zůstává v seznamu k odeslání.

## 0.6.9 (2026-12-01)
- Odesílání přes Gmail: okno Google pro povolení odesílání se otevírá hned po kliknutí (před potvrzovacím dotazem a před tvorbou PDF), aby ho prohlížeč nezablokoval; knihovna Google se načítá předem. Srozumitelná hláška, když prohlížeč okno zablokuje nebo ho uživatel zavře.

## 0.6.8 (2026-12-01)
- Oprava: koncept (i ze šablony), jehož odběratel v adresáři je archivovaný nebo sloučený, šel uložit jen po ručním výběru odběratele. Teď se předvybere platný záznam (podle sloučení, IČO nebo názvu). Totéž v editoru šablon; nové koncepty ze šablon dostanou rovnou platný záznam.

## 0.6.7 (2026-12-01)
- E-maily: příjemci se berou z platného záznamu zákazníka i tehdy, když faktura odkazuje na sloučený/archivovaný záznam nebo na zákazníka z vlastního adresáře subjektu – dohledá se podle sloučení, IČO nebo názvu ve společném adresáři. Sloučení si nově pamatuje cílový záznam.

## 0.6.6 (2026-12-01)
- Změny ostatních uživatelů se projeví bez nového přihlášení: společný adresář se při přechodu mezi obrazovkami načte znovu nejpozději po 30 s, faktury a ostatní doklady subjektu po 3 minutách.

## 0.6.5 (2026-12-01)
- Oprava: „E-mail pro zaslání“ a „Jen k tisku“ jsou i v Úpravě vystavené faktury (v 0.6.4 se omylem objevily dvakrát v konceptu a v úpravě chyběly).

## 0.6.4 (2026-12-01)
- E-maily k odeslání: u e-mailu s více fakturami lze fakturu odškrtnutím vyjmout – dostane vlastní e-mail s upravitelnou adresou (a jde vrátit zpět).
- Šablona i faktura: „E-mail pro zaslání“ (má přednost před adresářem, hodí se, když stejný zákazník dostává faktury z různých subjektů na různé adresy) a „Jen k tisku – neposílat e-mailem“. Takové faktury jsou v Měsíční fakturaci v sekci „Jen k tisku“ s tlačítkem pro stažení PDF.

## 0.6.3 (2026-11-05)
- Měsíční fakturace: šipky předchozí/následující měsíc jsou vlevo a vpravo od pole s měsícem.

## 0.6.2 (2026-11-05)
- Uživatelé aplikace: u každého uživatele lze upravit jméno a poznámku (tlačítko Upravit), poznámku lze zadat i při povolení. E-mail se měnit nedá (je na něj vázané heslo a přístup k subjektům).

## 0.6.1 (2026-11-05)
- Splatnost do konce měsíce se nastavuje automaticky: návrh šablon ji převezme z poslední faktury zákazníka a u starších šablon nabídne Opakované faktury hromadnou opravu jedním tlačítkem. V seznamu šablon je vidět splatnost.

## 0.6.0 (2026-11-05)
- Měsíční fakturace: e-maily se seskupují podle příjemců – faktury se stejnými adresami odejdou v jednom e-mailu se všemi PDF v příloze. Před odesláním je vidět, komu co půjde, text lze upravit a odeslat vybrané e-maily najednou.
- ARTUR sám připraví koncepty ze šablon (od dne vystavení v měsíci) při prvním otevření po přihlášení, ve všech subjektech, kde uživatel smí fakturovat; nahoře ukáže lištu „ke kontrole / k odeslání“. Nic nevystaví ani neodešle bez potvrzení. Měsíc už vyfakturovaný jinak (např. ve vyfakturuj.cz) se nezdvojí.
- Faktury, které půjdou v jednom e-mailu, dostanou při hromadném vystavení čísla po sobě.
- Adresář: oslovení, místo plnění (krátce pro e-mail), „posílat zvlášť“ a vlastní předmět/text e-mailu u zákazníka.
- Šablona e-mailu: nové proměnné {osloveni}, {fakturu}/{Faktura}, {mesic} {rok}, {v_domech}, {seznam_faktur}, {celkem}, {pocet}, {podpis}. Podpis odesílatele v Můj účet.
- Šablona opakované faktury: splatnost „do konce měsíce“.
- Import „ARTUR-adresar-….json“: nastaví e-maily, oslovení a místa zákazníků podle skutečně odeslaných e-mailů a volitelně text e-mailu subjektu.

## 0.5.14 (2026-11-05)
- Oprava textu potvrzení při vystavení faktury (i hromadném): vystavenou fakturu lze upravit, hláška už netvrdí opak.

## 0.5.13 (2026-11-04)
- U úhrady má přednost měsíční výpis: když se platba spáruje z průběžného (denního) výpisu a později přijde měsíční výpis se stejnou platbou, údaj u pohybu i u úhrady faktury se přepíše na měsíční výpis a změna se zapíše do historie faktury. Průběžný výpis nahraný po měsíčním údaj nemění.

## 0.5.12 (2026-11-04)
- Průběžné (denní) výpisy RB mají vlastní číselnou řadu: hlídání chybějících výpisů se týká jen měsíčních; v seznamu výpisů je sloupec Druh (měsíční / průběžný, GPC / PDF).
- Pojistka: platba se stejným číslem transakce se k faktuře nezapíše dvakrát. Ověřeno na denním výpisu č. 146 a měsíčním za říjen 2026 – 7 společných plateb se nezdvojilo.

## 0.5.11 (2026-11-04)
- Tlačítko Zpět (i na myši) a Vpřed přepíná obrazovky ARTURa – faktura → seznam faktur atd. Stránku už neopouští, takže se ARTUR nezamkne.

## 0.5.10 (2026-11-04)
- Z hlavičky odebráno tlačítko „Zamknout“ (matoucí vedle „Odhlásit“). Automatické zamčení po hodině nečinnosti zůstává.

## 0.5.9 (2026-11-04)
- Úhrada z výpisu nese odkaz na výpis, např. „výpis č. 3/2026 (PDF)“ (u starších úhrad se výpis dohledá podle účtu a období); zapisuje se i do historie faktury.
- Kliknutím na výpis u úhrady se otevře detail pohybu na účtu (datum, částka, protiúčet, VS/KS/SS, zpráva, číslo transakce, stav) s odkazem zpět na fakturu.

## 0.5.8 (2026-11-04)
- Banka a úhrady: kromě GPC lze nahrát i výpis z RB v PDF. Čte se přímo v prohlížeči (pdf.js), kontrolují se obraty a zůstatky; tentýž výpis nahraný jednou jako PDF a jednou jako GPC se nezdvojí.

## 0.5.7 (2026-11-04)
- Přehled: sloupec „Výchozí“ – faktury zaškrtnutého subjektu se otevřou hned po přihlášení (volba se pamatuje u uživatele, platí na všech zařízeních).

## 0.5.6 (2026-11-04)
- Rozložení pro telefony a skládací telefony (Fold): kompaktní hlavička, menu jako vodorovný posuvný pruh, který zůstává nahoře při posouvání.

## 0.5.5 (2026-11-03)
- Banka a úhrady: tlačítko „Znovu spárovat“ projde dosud nespárované příjmy proti aktuálním fakturám (např. po doplnění faktur importem).
- Oprava: zvýraznění faktur se shodnou částkou v ručním přiřazení (blokovala ho bezpečnostní politika stránky).

## 0.5.4 (2026-11-03)
- Přepínač světlého a tmavého režimu v pravém horním rohu (volba se pamatuje v prohlížeči; bez volby se řídí nastavením systému).

## 0.5.3 (2026-11-03)
- Nová rozbalovací sekce menu NASTAVENÍ: Import z vyfakturuj.cz, Členové a přístup, Záchranný klíč a záloha, Uživatelé aplikace, Můj účet, Nový subjekt (poslední dvě admin položky jen pro admina).

## 0.5.2 (2026-11-03)
- Odesílání faktur e-mailem přes Gmail je zapnuté (nastaven OAuth klient projektu artur-postme).

## 0.5.1 (2026-11-03)
- Import dat úhrad převzatých faktur (soubor ARTUR-uhrady-….json připravený ze seznamu faktur ve vyfakturuj.cz) – pro roky bez výpisů GPC.

## 0.5.0 (2026-11-03)
- Etapa 4: Banka a úhrady – nahrání výpisů GPC z Raiffeisenbank (i více souborů najednou), kontrola obratů a zůstatků, hlídání chybějících výpisů.
- Automatické párování příjmů podle VS včetně splátek (více plateb k jedné faktuře) a úhrad převzatých faktur z vyfakturuj.cz.
- Návrhy ke kontrole (přeplatek, platba bez VS ze známého účtu zákazníka), ruční přiřazení nespárovaných příjmů, označení „není úhrada faktury“.
- ARTUR se učí účty zákazníků z výpisů pro příští párování; opakované nahrání stejného výpisu nic nezdvojí.

## 0.4.1 (2026-11-03)
- Společný adresář pro všechny subjekty: vlastní šifrovací klíč, přístup pro všechny uživatele, faktury zůstávají oddělené podle IČO.
- Převod stávajícího adresáře subjektu do společného (sloučení podle IČO / názvu, přepojení faktur a šablon).
- Import z vyfakturuj.cz ukládá nové zákazníky rovnou do společného adresáře.

## 0.4.0 (2026-11-03)
- Etapa 3: opakované faktury – šablony (měsíčně / čtvrtletně / ročně, den vystavení, fakturace za aktuální nebo předchozí měsíc, platnost od–do).
- Proměnné v položkách: {mesic}, {v_mesici}, {rok}, {mm}, {obdobi}, {ctvrtleti}.
- Návrh šablon z posledních faktur (měsíc v textu se sám nahradí proměnnou).
- Měsíční fakturace: koncepty ze šablon → kontrola → hromadné vystavení → hromadné odeslání e-mailem.
- Odeslání faktury e-mailem přes Gmail z účtu přihlášeného uživatele, nastavitelný předmět a text, kopie odesílateli.
- Úprava vystavených i převzatých faktur se záznamem do historie.
- Sloučení zákazníků (např. stejná firma se špatným IČO) včetně převedení faktur a šablon.
- Opravený migrační soubor umí přepsat dosud neupravené převzaté faktury.

## 0.3.0 (2026-11-03)
- Etapa 2: import faktur a adresáře z vyfakturuj.cz (migrační soubor připravený z PDF exportů).
- Převzaté faktury nesou odkaz na originální PDF (soubor a stranu) a stav „Převzatá (úhrada neověřena)“; faktury z posledních 60 dní jako „Vystavená“.
- Číslování po importu automaticky navazuje na poslední převzaté číslo.
- Opakovaný import přeskočí faktury, které už v ARTURovi jsou.

## 0.2.0 (2026-11-03)
- Etapa 1: adresář zákazníků (ARES, e-maily, splatnost, známé účty, archivace, kontrola duplicitního IČO).
- Faktury: koncept → vystavení, číselné řady (faktura, zálohová, opravný doklad), navázání na poslední číslo z vyfakturuj.cz.
- PDF faktury s QR Platbou (SPD), české písmo, náhled a stažení.
- Ruční úhrady včetně částečných, stavy, filtr neuhrazených a po splatnosti, součty.
- Duplikace faktury, storno opravným dokladem, historie každého dokladu.
- Podrobnosti v historii změn jsou nově šifrované.

## 0.1.1 (2026-11-03)
- Zamykání po nečinnosti prodlouženo na 60 minut.
- Verzování: číslo verze v aplikaci, tento přehled změn, upozornění „Je k dispozici nová verze“.

## 0.1.0 (2026-11-03)
- Etapa 0: přihlášení účtem Google, schvalování uživatelů, šifrovací heslo.
- Subjekty (IČO) s oddělenými klíči, role vlastník / účetní / čtenář, udělování přístupu.
- Záchranný klíč subjektu, obnova přístupu, šifrovaná záloha, historie změn.
- Údaje subjektu s načtením z ARES, bankovní účty s IBAN.
