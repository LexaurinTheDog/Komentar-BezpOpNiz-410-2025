# Kapitola 1 — Předmět, pojmy, bezpečnostní opatření v režimu nižších povinností, významnost dopadu kybernetického bezpečnostního incidentu, účinnost (§ 1–15)

**Téma kapitoly:** Kapitola zahrnuje celé normativní jádro vyhlášky č. 410/2025 Sb., o bezpečnostních opatřeních poskytovatele regulované služby v režimu nižších povinností (konsolidace k 1. 11. 2025): úvodní ustanovení o předmětu úpravy a pojmech (§ 1–2), část druhou o bezpečnostních opatřeních (§ 3–13), část třetí o stanovení významnosti dopadu kybernetického bezpečnostního incidentu (§ 14) a účinnost (§ 15). Vyhláška je prováděcím předpisem Národního úřadu pro kybernetickou a informační bezpečnost (dále „Úřad“) vydaným podle § 13 odst. 3 a § 15 odst. 3 zákona č. 264/2025 Sb., o kybernetické bezpečnosti (dále „zákon“). Úřad je podle § 42 odst. 1 zákona ústředním správním úřadem pro oblast kybernetické bezpečnosti; jeho normotvorná pravomoc se opírá o čl. 79 odst. 3 Ústavy, podle něhož mohou ministerstva a jiné správní úřady „na základě a v mezích zákona vydávat právní předpisy, jsou-li k tomu zákonem zmocněny“. Vyhláška proto nemůže ukládat povinnosti nad rámec zákona; soud je podle čl. 95 odst. 1 Ústavy oprávněn posoudit soulad jiného právního předpisu se zákonem a vyhláškou, která by zákonné zmocnění překročila, není vázán.

Adresátem je výhradně „povinná osoba“, tj. poskytovatel regulované služby v režimu nižších povinností (§ 8 odst. 1 věta druhá zákona). Zákon pro tento režim v § 14 odst. 2 vyjmenovává třináct organizačních a technických opatření (od „systému zajišťování minimální kybernetické bezpečnosti“ po „kryptografické algoritmy“); vyhláška je obsahově naplňuje a přidává metodiku vyhodnocení významnosti dopadu incidentu, na níž závisí ohlašovací povinnost vůči Národnímu CERT podle § 15 odst. 2 zákona. Oproti vyhlášce č. 409/2025 Sb. pro režim vyšších povinností je úprava zřetelně „minimalistická“: chybí systém řízení bezpečnosti informací, definice řízení rizik, bezpečnostní role či audit kybernetické bezpečnosti a místo toho nastupuje přehled bezpečnostních opatření podle přílohy č. 1, aktualizovaný alespoň jednou ročně. Předchozí právní úprava (zákon č. 181/2014 Sb. a vyhláška č. 82/2018 Sb.) byla zrušena § 72 body 1 a 9 zákona č. 264/2025 Sb.

**ÚVODNÍ USTANOVENÍ**

### § 1 — Předmět úpravy

> **§ 1 — Předmět úpravy**
>
> Tato vyhláška zapracovává příslušný předpis Evropské unie1) a pro poskytovatele regulované služby v režimu nižších povinností (dále jen „povinná osoba“) upravuje
>
> - a) obsah, způsob zavádění a provádění bezpečnostních opatření a
>
> - b) stanovení významnosti dopadu kybernetického bezpečnostního incidentu.

**Výklad:**

#### Zmocnění a dvojí předmět úpravy

Úvodní věta vyhlášky uvádí jako zmocňovací ustanovení § 13 odst. 3 a § 15 odst. 3 zákona. Obě ustanovení jsou v místní konsolidaci zákona účinné od 1. 11. 2025 v platnosti. § 13 odst. 3 zákona zní: „Obsah bezpečnostních opatření a způsob jejich zavádění a provádění stanoví Úřad vyhláškou.“ § 15 odst. 3 věta druhá zákona svěřuje Úřadu stanovit vyhláškou „způsob vyhodnocení významnosti dopadu kybernetického bezpečnostního incidentu na poskytování regulované služby poskytovatelem regulované služby v režimu nižších povinností“. Tomu přesně odpovídá dvojí předmět úpravy v § 1: písm. a) provádí § 13 odst. 3 zákona (část druhá, § 3–13), písm. b) provádí § 15 odst. 3 větu druhou zákona (část třetí, § 14).

Pro srovnání: vyhláška č. 409/2025 Sb. pro režim vyšších povinností je vydána jen podle § 13 odst. 3 zákona a její § 1 upravuje pouze „obsah bezpečnostních opatření a způsob jejich zavádění a provádění“. Zmocnění k metodice významnosti dopadu se totiž týká jen režimu nižších povinností, neboť poskytovatel v režimu vyšších povinností hlásí podle § 15 odst. 1 zákona incidenty bez podmínky významného dopadu.

#### Povinná osoba

Legislativní zkratka „povinná osoba“ označuje výhradně poskytovatele regulované služby v režimu nižších povinností. Regulovanou službou je služba, o které tak rozhodl Úřad podle § 6 odst. 2 zákona (§ 3 zákona); v režimu nižších povinností je poskytovatel, který není v režimu vyšších povinností podle § 8 odst. 1 věty první zákona. Rozdělení do režimů stanoví vyhláška vydaná podle § 8 odst. 2 zákona (vyhláška č. 408/2025 Sb., o regulovaných službách, vydaná podle § 4 odst. 2 a § 8 odst. 2 zákona). Je-li služba registrována podle § 5 zákona, je poskytovatel vždy v režimu vyšších povinností (§ 8 odst. 3 zákona) a vyhláška č. 410/2025 Sb. na něj nedopadá.

Povinnosti z vyhlášky se vztahují jen na aktiva ve „stanoveném rozsahu“ (§ 12 a § 13 odst. 2 zákona) a začínají se plnit nejpozději do 1 roku ode dne doručení rozhodnutí o registraci regulované služby (§ 13 odst. 4 a § 15 odst. 4 zákona).

#### Zvláštní režim digitální infrastruktury (§ 18 zákona)

U regulovaných služeb vyjmenovaných v § 18 odst. 1 zákona (mj. systém překladu doménových jmen, cloud computing, datové centrum, síť pro doručování obsahu, řízené a řízené bezpečnostní služby) se § 13 odst. 2 zákona nepoužije a bezpečnostní opatření se řídí prováděcím předpisem Komise; poskytovatel v režimu nižších povinností se řídí ustanoveními platnými pro „důležité subjekty“ (§ 18 odst. 4 zákona). Prováděcí nařízení Komise (EU) 2024/2690, které je v místní sbírce předpisů EU, v čl. 1 vymezuje své adresáty (mj. poskytovatele služeb DNS, cloud computingu, datových center, sítí pro doručování obsahu a řízených služeb) a stanoví technické a metodické požadavky na opatření podle čl. 21 odst. 2 směrnice NIS 2; v čl. 3 vymezuje významné incidenty. Ve vztahu k těmto službám se tedy část druhá vyhlášky neuplatní a z důvodu § 18 odst. 2 zákona zpravidla ani část třetí. Služby vytvářející důvěru však § 18 odst. 2 zákona ze zvláštního vymezení hlášených incidentů vyjímá; zda se na ně v režimu nižších povinností uplatní § 15 odst. 2 a 3 zákona spolu s § 14 vyhlášky, je výkladovou otázkou.

#### Zapracování práva EU

Odkaz pod čarou č. 1 označuje směrnici (EU) 2022/2555 (NIS 2). Text směrnice je v místní sbírce předpisů EU (v anglickém znění). Opatření uvedená v čl. 21 odst. 2 písm. a) až j) směrnice mají ve vyhlášce věcnou obdobu: řešení incidentů (§ 10), kontinuitu a zálohování (§ 6), bezpečnost dodavatelského řetězce (§ 3 odst. 5, příloha č. 2), akvizici, vývoj a údržbu včetně zranitelností (§ 3 odst. 6, § 12), vyhodnocování účinnosti (§ 3 odst. 2 písm. b), příloha č. 1), kybernetickou hygienu a školení (§ 5, příloha č. 3), kryptografii (§ 13), bezpečnost lidských zdrojů, řízení přístupu a aktiv (§ 3 odst. 4, § 5, § 7) a vícefaktorovou autentizaci a zabezpečenou komunikaci (§ 8 odst. 2, § 13 odst. 2). Kritéria významného incidentu podle čl. 23 odst. 3 směrnice převzal § 15 odst. 3 zákona. Podrobnější srovnávací tabulka zapracování není součástí citovaného znění; komentář netvrdí konkrétní transpoziční vazby nad rámec tohoto textového srovnání. V citaci odkazu pod čarou je uvedena „směrnice (EU) 20/1972“, kdežto název směrnice NIS 2 v místní sbírce EU i odkaz pod čarou č. 2 zákona uvádějí „směrnice (EU) 2018/1972“; jde o místo k ověření v úředním znění.

#### F. Kazuistika

**1. Modelová situace.** Hypotetická společnost A, středně velký podnik v odvětví výrobní průmysl, obdržela 15. 1. 2026 rozhodnutí Úřadu o registraci regulované služby, podle něhož je v režimu nižších povinností. Kromě výroby provozuje pro odběratele i malou cloudovou platformu, kterou vede jako samostatnou službu. Vedení se ptá, zda a odkdy musí plnit vyhlášku č. 410/2025 Sb. a zda se týká i cloudové platformy.

**2. Právní otázka.** Je společnost A „povinnou osobou“ podle § 1 vyhlášky, odkdy plní povinnosti a jak se vyhláška vztahuje k jednotlivým službám?

**3. Použitelné právo.**
- *Komentované ustanovení:* § 1 písm. a) a b) vyhlášky.
- *Zákon:* § 3, § 6 odst. 2, § 8 odst. 1 a 2, § 12, § 13 odst. 2 až 4, § 15 odst. 2 až 4, § 18 odst. 1, 2 a 4 zákona.
- *Související předpisy:* vyhláška č. 408/2025 Sb. (rozdělení do režimů); prováděcí nařízení Komise (EU) 2024/2690; směrnice NIS 2 (čl. 21 a 23); čl. 79 odst. 3 Ústavy.

**4. Subsumpce.** Rozhodnutím o registraci se služba stala regulovanou a A je jejím poskytovatelem v režimu nižších povinností, tedy povinnou osobou. Bezpečnostní opatření a hlášení incidentů musí zahájit nejpozději do 1 roku od doručení rozhodnutí. Cloudová platforma by spadala pod § 18 odst. 1 zákona jen tehdy, byla-li by sama registrována jako regulovaná služba cloud computingu; v takovém případě se na ni místo vyhlášky uplatní nařízení (EU) 2024/2690 v rozsahu pro důležité subjekty.

**5. Řešení.** U výrobní regulované služby plní A § 3 až 14 vyhlášky nejpozději od uplynutí roční lhůty, počítané ode dne doručení rozhodnutí (§ 13 odst. 4 a § 15 odst. 4 zákona). Není-li cloudová platforma sama regulovanou službou, dopadá na ni vyhláška jen v rozsahu, v němž její aktiva souvisejí s poskytováním výrobní regulované služby a jsou součástí stanoveného rozsahu (§ 12 zákona), například sdílí-li s ní technická aktiva.

**6. Varianty.** (a) Bude-li A později zařazena do režimu vyšších povinností, nastoupí vyhláška č. 409/2025 Sb. a nové lhůty podle § 9 odst. 2 zákona. (b) Byla-li A dříve povinnou osobou podle zákona č. 181/2014 Sb., uplatní se do uplynutí lhůt přechodné ustanovení § 71 odst. 1 písm. b) zákona.

#### G. Protiargumenty a rizika

- *„Vyhláška se na nás vztahuje až od jejího vyhlášení, bez ohledu na registraci.“* Neutralizace: povinnosti vznikají až poskytovateli regulované služby a lhůty běží od doručení rozhodnutí o registraci.
- *„Vyhláška ukládá více, než dovoluje zákon.“* Neutralizace: § 1 kopíruje dvojí zmocnění; případný přesah jednotlivého ustanovení se posuzuje izolovaně měřítkem § 13 odst. 3 a § 14 odst. 2 zákona.
- *Riziko:* chybné vymezení, zda jde o službu podle § 18 zákona, vede k aplikaci nesprávného souboru požadavků; při pochybnostech lze doporučit vyžádat si stanovisko Úřadu.

#### H. Praktický závěr

§ 1 vymezuje dvojí předmět úpravy přesně podle zmocnění v § 13 odst. 3 a § 15 odst. 3 zákona a zavádí pojem povinné osoby jen pro režim nižších povinností.

**Checklist (advokát / soud / správní orgán / adresát normy):**
- [ ] Existuje rozhodnutí o registraci regulované služby a jaký režim z něj plyne?
- [ ] Kdy bylo rozhodnutí doručeno (počátek roční lhůty)?
- [ ] Nejde o službu podle § 18 odst. 1 zákona (aplikace nařízení (EU) 2024/2690)?
- [ ] Neuplatní se přechodné ustanovení § 71 odst. 1 zákona?

**Typicky rozhodné důkazy / podklady:** rozhodnutí o registraci a doklad o jeho doručení, ohlášení služby, vymezení stanoveného rozsahu, evidence aktiv.

### § 2 — Vymezení pojmů

> **§ 2 — Vymezení pojmů**
>
> Pro účely této vyhlášky se rozumí
>
> - a) uživatelem fyzická nebo právnická osoba anebo orgán veřejné moci, který využívá aktiva,
>
> - b) privilegovaným uživatelem uživatel nebo jiná osoba, jejíž činnost na technickém aktivu může mít významný dopad na bezpečnost regulované služby,
>
> - c) administrátorem privilegovaný uživatel nebo osoba zajišťující správu, provoz, užívání, údržbu a bezpečnost technického aktiva,
>
> - d) bezpečnostní politikou soubor zásad a pravidel, která určují způsob zajištění ochrany aktiv.

**Výklad:**

#### Funkce a vztah k pojmům zákona

§ 2 zavádí čtyři pojmy „pro účely této vyhlášky“; ostatní pojmy se přebírají ze zákona. Ze zákona jde zejména o „aktivum“ (fyzický nebo digitální prostředek, osoba nebo činnost související se zpracováváním informací a dat v elektronické podobě, § 2 odst. 1 písm. c) zákona), „primární aktivum“ (zpracovávaná informace nebo poskytovaná služba, písm. d)), „podpůrné aktivum“ (mj. zaměstnanec, dodavatel, technické aktivum, budova, písm. e)) a „technické aktivum“ (technický nebo programový prostředek anebo vybavení, písm. f)), dále „kybernetická bezpečnostní událost“, „kybernetický bezpečnostní incident“ (narušení bezpečnosti informací v kybernetickém prostoru) a „zranitelnost“ (§ 2 odst. 2 písm. e), f) a h) zákona). Prováděcí předpis nesmí pojmy zákona měnit; vlastní definice slouží jen k upřesnění okruhu osob, vůči nimž se plní povinnosti řízení přístupu, identit a školení.

#### Jednotlivé pojmy

**Uživatel (písm. a))** je kdokoli, kdo využívá aktiva: fyzická osoba, právnická osoba i orgán veřejné moci, bez ohledu na pracovněprávní vztah k povinné osobě. Uživatelem tedy může být i zaměstnanec dodavatele nebo zákazník přistupující do systému. Od toho je třeba odlišit pojem „uživatel regulované služby“, s nímž pracuje zákon (např. § 19 zákona) a § 14 odst. 1 písm. b) bod 2 vyhlášky; ten označuje příjemce služby, nikoli každého, kdo využívá aktiva.

**Privilegovaný uživatel (písm. b))** je vymezen funkčně: rozhodující je, zda činnost osoby na technickém aktivu „může mít významný dopad na bezpečnost regulované služby“. Pojem se v dalším textu vyhlášky samostatně nepoužívá; slouží jako stavební prvek definice administrátora.

**Administrátor (písm. c))** zahrnuje privilegovaného uživatele nebo osobu zajišťující správu, provoz, užívání, údržbu a bezpečnost technického aktiva. Pojem je klíčový pro oddělení účtů (§ 7 odst. 1 písm. a)), délku hesla 17 znaků (§ 8 odst. 4 písm. a) bod 2), odborná školení (§ 5 odst. 2 písm. d)) a přehled o vzdálené správě (§ 11 písm. d) bod 3). Oproti vyhlášce č. 409/2025 Sb., která v § 2 písm. c) mluví o „jiné osobě“ zajišťující správu, užívá vyhláška č. 410/2025 Sb. jen slovo „osoba“; věcný rozdíl z textu neplyne.

**Bezpečnostní politika (písm. d))** je soubor zásad a pravidel určujících způsob zajištění ochrany aktiv. Její stanovení, přezkoumávání a vynucování ukládá § 3 odst. 3; dílčí politikou je politika bezpečného chování uživatelů (§ 5 odst. 1 písm. a)).

#### Srovnání s režimem vyšších povinností

Vyhláška č. 409/2025 Sb. obsahuje v § 2 osm pojmů (písm. a) až h)), mezi nimi „hodnocení rizik“, „řízení rizik“, „systém řízení bezpečnosti informací“ a „významného dodavatele“. Vyhláška č. 410/2025 Sb. tyto pojmy nezavádí a pracuje jen s „dodavatelem“ do stanoveného rozsahu (§ 3 odst. 5). Pojem „významný dodavatel“ zákon v místní konsolidaci nedefinuje, a v režimu nižších povinností jej proto nelze bez dalšího používat.

#### F. Kazuistika

**1. Modelová situace.** Hypotetická povinná osoba B má externího správce sítě (dodavatele IT služeb), jehož technik se vzdáleně připojuje k serverům, a účetní, která má v ERP systému roli „superuživatele“ umožňující měnit oprávnění ostatních. B pro účely hesel a školení řadí oba mezi běžné uživatele.

**2. Právní otázka.** Jsou technik dodavatele a účetní „administrátory“ podle § 2 písm. c) vyhlášky, s důsledky pro § 7, § 8 a § 11?

**3. Použitelné právo.**
- *Komentované ustanovení:* § 2 písm. a) až c).
- *Související ustanovení vyhlášky:* § 5 odst. 2 písm. d), § 7 odst. 1 písm. a), § 8 odst. 4 písm. a), § 11 písm. d).
- *Zákon:* § 2 odst. 1 písm. c), e) a f) zákona (aktivum, podpůrné aktivum, technické aktivum).

**4. Subsumpce.** Technik zajišťuje správu a provoz technického aktiva — naplňuje druhou alternativu definice administrátora bez ohledu na to, že není zaměstnancem B. Účetní může svou činností na technickém aktivu (změnou oprávnění) významně ovlivnit bezpečnost regulované služby — je privilegovaným uživatelem, a tím i administrátorem podle první alternativy.

**5. Řešení.** Oba účty je nutno vést jako administrátorské: oddělit je od jejich běžných uživatelských účtů (§ 7 odst. 1 písm. a)), při autentizaci heslem vynucovat alespoň 17 znaků (§ 8 odst. 4 písm. a) bod 2), zajistit odpovídající odborná školení (§ 5 odst. 2 písm. d)) a u technika vést přehled o vzdálené správě (§ 11 písm. d) bod 3).

**6. Varianty.** (a) Má-li účetní jen čtecí přístup k reportům, není privilegovaným uživatelem ani administrátorem. (b) Technik, který se k aktivům B nepřipojuje a jen dodává hardware, je dodavatelem (§ 3 odst. 5), nikoli uživatelem.

#### G. Protiargumenty a rizika

- *„Administrátor musí být náš zaměstnanec.“* Neutralizace: definice je funkční; rozhoduje činnost na technickém aktivu, nikoli smluvní vztah.
- *„Privilegovaný uživatel se ve vyhlášce nikde nepoužívá, a nemá tedy význam.“* Neutralizace: pojem rozšiřuje okruh administrátorů o osoby s významným dopadem na bezpečnost.
- *Slabé místo:* „významný dopad na bezpečnost regulované služby“ je neurčitý pojem; jeho vyložení je výkladovou otázkou a lze doporučit vymezit kritéria v bezpečnostní dokumentaci.

#### H. Praktický závěr

Definice jsou funkční a rozhodují o tom, na koho dopadají přísnější požadavky na identitu, hesla, školení a vzdálený přístup.

**Checklist (advokát / soud / správní orgán / adresát normy):**
- [ ] Je zpracován seznam rolí a účtů s rozlišením uživatel / administrátor?
- [ ] Jsou zahrnuty osoby dodavatelů s přístupem k technickým aktivům?
- [ ] Jsou identifikovány role s významným dopadem na bezpečnost (privilegovaní uživatelé)?
- [ ] Odpovídá bezpečnostní politika definici v písm. d)?

**Typicky rozhodné důkazy / podklady:** matice rolí a oprávnění, seznam účtů, smlouvy s dodavateli IT služeb, bezpečnostní politika.

**ČÁST DRUHÁ**

**BEZPEČNOSTNÍ OPATŘENÍ**

### § 3 — Systém zajišťování minimální kybernetické bezpečnosti

> **§ 3 — Systém zajišťování minimální kybernetické bezpečnosti**
>
> (1) Povinná osoba při zajišťování kybernetické bezpečnosti
>
> - a) zavede a provádí bezpečnostní opatření, která jsou přiměřená bezpečnostním potřebám, a
>
> - b) zavede a provádí alespoň bezpečnostní opatření podle odstavců 2 až 6, § 4 až 6 a § 10.
>
> (2) Povinná osoba
>
> - a) stanoví přehled bezpečnostních opatření podle přílohy č. 1 k této vyhlášce, který obsahuje přehled všech bezpečnostních opatření, která
>
> - 1. byla povinnou osobou zavedena, včetně popisu jejich zavedení,
>
> - 2. budou povinnou osobou zavedena, včetně termínů pro jejich zavedení, priority jejich zavedení a určení osoby odpovědné za jejich zavedení, a
>
> - 3. nebyla zavedena, včetně odůvodnění jejich nezavedení,
>
> - b) provede a dokumentuje alespoň jednou ročně aktualizaci přehledu bezpečnostních opatření, včetně vyhodnocení účinnosti zavedených bezpečnostních opatření,
>
> - c) uchovává jednotlivé přehledy bezpečnostních opatření a jejich aktualizace alespoň po dobu 4 let.
>
> (3) Povinná osoba v rámci řízení bezpečnostní politiky a bezpečnostní dokumentace
>
> - a) stanoví bezpečnostní politiku a bezpečnostní dokumentaci k bezpečnostním opatřením požadovaným touto vyhláškou,
>
> - b) pravidelně přezkoumává a aktualizuje pravidla a postupy stanovené v bezpečnostní politice a bezpečnostní dokumentaci a
>
> - c) vynucuje dodržování pravidel a postupů stanovených v bezpečnostní politice a bezpečnostní dokumentaci.
>
> (4) Povinná osoba v rámci řízení aktiv stanoví pravidla pro používání a manipulaci technických aktiv.
>
> (5) Povinná osoba při uzavírání smlouvy s dodavatelem do stanoveného rozsahu podle § 12 zákona zohlední hrozby a zranitelnosti spojené s tímto dodavatelem, celkovou kvalitu produktů a postupů v oblasti kybernetické bezpečnosti tohoto dodavatele, včetně postupů bezpečného vývoje a na základě toho zajistí, aby smlouvy s tímto dodavatelem obsahovaly relevantní požadavky na smluvní ujednaní uvedené v příloze č. 2 k této vyhlášce.
>
> (6) Povinná osoba v souvislosti s plánovanou akvizicí, vývojem a údržbou technických aktiv stanoví bezpečnostní požadavky v oblasti kybernetické bezpečnosti a vymáhá jejich dodržování, přičemž vychází z požadavků na bezpečnostní opatření podle této vyhlášky.

**Výklad:**

#### Systematické postavení

§ 3 provádí první opatření z výčtu § 14 odst. 2 zákona — „systém zajišťování minimální kybernetické bezpečnosti“ (písm. a)) — a zároveň do něj soustřeďuje několik dalších oblastí: řízení bezpečnostní politiky a dokumentace (odst. 3), řízení aktiv (odst. 4, srov. § 14 odst. 2 písm. c) zákona), vztahy s dodavateli (odst. 5, navazuje na § 13 odst. 5 zákona) a akvizici, vývoj a údržbu (odst. 6). Ustanovení tak plní roli „rámce“, do něhož jsou zasazena ostatní opatření.

#### Dvě vrstvy povinností (odst. 1)

Povinná osoba podle odst. 1 písm. a) zavede a provádí bezpečnostní opatření „přiměřená bezpečnostním potřebám“ a podle písm. b) „alespoň“ opatření podle odst. 2 až 6, § 4 až 6 a § 10. Vzniká tím pevné minimum (přehled opatření, bezpečnostní politika a dokumentace, pravidla pro technická aktiva, dodavatelé, akvizice, vrcholné vedení, lidské zdroje, kontinuita činností a řešení incidentů) a vrstva opatření stanovených podle bezpečnostních potřeb.

Výkladovou otázkou je postavení § 7 až 9 a § 11 až 13 (řízení přístupu, identity, detekce, sítě, aplikační bezpečnost, kryptografie), které výčet v odst. 1 písm. b) nezahrnuje. Pro jejich bezpodmínečnou závaznost svědčí jejich rozkazovací formulace („Povinná osoba … zajistí / používá“), skutečnost, že § 14 odst. 2 zákona řadí všech třináct oblastí mezi opatření pro režim nižších povinností, a § 13 odst. 2 zákona. Pro opačný výklad svědčí slovo „alespoň“ v odst. 1 písm. b), které vymezuje jen část opatření jako nepodmíněné minimum, a příloha č. 1, která připouští stav „Nezavedeno“ s odůvodněním a prioritu „nízká“, „není-li bezpečnostní opatření pro poskytování regulované služby relevantní“. Jako obhajitelný se jeví střední výklad: opatření podle § 7 až 9 a § 11 až 13 jsou povinná, avšak jejich rozsah se odvozuje od bezpečnostních potřeb a jejich nezavedení musí být v přehledu bezpečnostních opatření řádně odůvodněno (odst. 2 písm. a) bod 3). Nezavedení bez odůvodnění nese riziko přestupku podle § 59 odst. 2 písm. f) zákona.

**Řízení rizik.** § 14 odst. 2 písm. d) zákona uvádí „řízení rizik“, vyhláška však tuto oblast samostatně neupravuje (slovo „riziko“ se v jejím textu nevyskytuje; na rozdíl od vyhlášky č. 409/2025 Sb. nedefinuje hodnocení ani řízení rizik). Prvky rizikového přístupu obsahuje kritérium přiměřenosti bezpečnostním potřebám (odst. 1 písm. a)), zohlednění hrozeb a zranitelností dodavatele (odst. 5) a stanovení únosné míry újmy (§ 14 odst. 1 písm. a)). Zda povinnost řízení rizik plyne přímo ze zákona a v jakém rozsahu, je výkladovou otázkou; lze doporučit vést alespoň stručné zdokumentované posouzení hrozeb a zranitelností, z něhož se odvozují priority v přehledu bezpečnostních opatření.

#### Přehled bezpečnostních opatření (odst. 2)

Přehled podle přílohy č. 1 je hlavním dokladem o plnění vyhlášky. Musí obsahovat všechna bezpečnostní opatření ve třech kategoriích: zavedená (s popisem zavedení), plánovaná (s termínem, prioritou a odpovědnou osobou) a nezavedená (s odůvodněním). Kategorie odpovídají sloupcům a přípustným hodnotám přílohy č. 1 („Zavedeno“, „V procesu“, „Nezavedeno“). Aktualizace se provádí a dokumentuje „alespoň jednou ročně“ a zahrnuje vyhodnocení účinnosti zavedených opatření; jednotlivé přehledy a jejich aktualizace se uchovávají „alespoň po dobu 4 let“. Na přehled navazuje povinnost vrcholného vedení zajistit zdroje „v souladu s přehledem“ a prokazatelně se seznamovat se stavem plnění (§ 4 písm. c) a d)).

#### Bezpečnostní politika a dokumentace (odst. 3) a řízení aktiv (odst. 4)

Bezpečnostní politika a dokumentace se stanoví „k bezpečnostním opatřením požadovaným touto vyhláškou“ — rozsah dokumentace tedy kopíruje rozsah opatření. Povinnost zahrnuje pravidelné přezkoumávání a aktualizaci a vynucování pravidel; interval vyhláška neurčuje. Odst. 4 ukládá stanovit pravidla pro používání a manipulaci technických aktiv. Evidence aktiv ve stanoveném rozsahu je samostatnou povinností přímo ze zákona (§ 12 odst. 3 zákona) a její porušení je přestupkem podle § 59 odst. 2 písm. e) zákona.

#### Dodavatelé (odst. 5)

Odst. 5 se týká smluv „s dodavatelem do stanoveného rozsahu podle § 12 zákona“, tj. s dodavatelem, jehož plnění směřuje do aktiv souvisejících s poskytováním regulované služby. Zákon přitom řadí dodavatele mezi podpůrná aktiva (§ 2 odst. 1 písm. e) zákona). Před uzavřením smlouvy povinná osoba zohlední hrozby a zranitelnosti spojené s dodavatelem a celkovou kvalitu jeho produktů a postupů v oblasti kybernetické bezpečnosti, včetně postupů bezpečného vývoje, a na tomto základě zajistí, aby smlouva obsahovala „relevantní“ požadavky přílohy č. 2. Ustanovení provádí § 13 odst. 5 zákona (výběr dodavatele a zahrnutí požadavků do smluv); jeho porušení může být přestupkem podle § 59 odst. 2 písm. g) zákona. Slovo „relevantní“ znamená, že ne každá smlouva musí obsahovat všechna ujednání přílohy č. 2; výběr má vycházet z provedeného zohlednění hrozeb a kvality dodavatele a měl by být doložitelný.

Časová působnost odst. 5 se váže k „uzavírání smlouvy“. Zda povinnost dopadá i na smlouvy uzavřené před vznikem povinností, je výkladovou otázkou; text se k ní výslovně nevyjadřuje. Prakticky se doporučuje u stávajících smluv do stanoveného rozsahu provést revizi a nedostatky zachytit v přehledu bezpečnostních opatření jako „V procesu“ s termínem.

Na rozdíl od vyhlášky č. 409/2025 Sb., která v příloze č. 5 vztahuje smluvní požadavky k „významným dodavatelům“, vyhláška č. 410/2025 Sb. pojem významného dodavatele nezná a vztahuje požadavky ke každému dodavateli do stanoveného rozsahu.

#### Akvizice, vývoj a údržba (odst. 6)

V souvislosti s plánovanou akvizicí, vývojem a údržbou technických aktiv povinná osoba stanoví bezpečnostní požadavky a vymáhá jejich dodržování, přičemž vychází z požadavků vyhlášky (např. požadavků na autentizaci podle § 8 nebo na kryptografii podle § 13). Akvizice, vývoj a údržba nejsou v § 14 odst. 2 zákona pro režim nižších povinností uvedeny samostatně (na rozdíl od § 14 odst. 1 písm. a) bodu 10 zákona pro režim vyšších povinností). Odst. 6 je tak třeba chápat jako součást „systému zajišťování minimální kybernetické bezpečnosti“; tento výklad podporuje i čl. 21 odst. 2 písm. e) směrnice NIS 2. Zda tím nedochází k překročení mezí zmocnění, je výkladovou otázkou, riziko však snižuje úzká vazba na ostatní opatření.

#### Sankční a dozorový rámec

Nezavedení nebo neprovádění bezpečnostních opatření podle § 13 odst. 2 zákona je přestupkem podle § 59 odst. 2 písm. f) zákona. Pokutu lze podle § 59 odst. 4 písm. b) zákona uložit do 175 000 000 Kč nebo až do výše 1,4 % čistého celosvětového ročního obratu podniku, podle toho, která částka je vyšší; stejná sazba platí pro přestupek podle písm. g) (dodavatelé). Úřad dále může uložit nápravné opatření (§ 56 zákona). Skutková podstata přestupku je založena zákonem, obsah povinnosti však určuje vyhláška. Správní orgán ani soud proto nemohou trestat porušení požadavku, který by šel nad rámec zákonného zmocnění; soulad vyhlášky se zákonem posuzují samostatně.

#### F. Kazuistika

**1. Modelová situace.** Hypotetická povinná osoba C (menší poskytovatel regulované služby, zhruba 120 zaměstnanců) má roční lhůtu od doručení rozhodnutí o registraci za sebou. Při kontrole podle § 55 zákona předloží přehled bezpečnostních opatření vytvořený před 14 měsíci, který od té doby nebyl aktualizován; u vícefaktorové autentizace (§ 8 odst. 2) je uveden stav „Nezavedeno“ bez odůvodnění a bez termínu. Smlouva s dodavatelem IT služeb, který spravuje servery regulované služby, byla uzavřena po vzniku povinnosti a neobsahuje žádné ujednání o kybernetických bezpečnostních incidentech ani o auditu dodavatele.

**2. Právní otázka.** Porušila C povinnosti podle § 3 odst. 2 a odst. 5 vyhlášky a jaké jsou důsledky?

**3. Použitelné právo.**
- *Komentované ustanovení:* § 3 odst. 1, odst. 2 písm. a) body 2 a 3, písm. b), odst. 5.
- *Související ustanovení vyhlášky:* § 4 písm. c) a d), § 8 odst. 2 až 4, příloha č. 1 (Tab. č. 3 až 6), příloha č. 2 písm. b) a k).
- *Zákon:* § 13 odst. 2, 4 a 5, § 55, § 56, § 59 odst. 2 písm. f) a g), § 59 odst. 4 písm. b) zákona.

**4. Subsumpce.** Aktualizace přehledu nebyla provedena „alespoň jednou ročně“ — povinnost podle odst. 2 písm. b) porušena. U nezavedeného opatření chybí odůvodnění (odst. 2 písm. a) bod 3), a je-li zavedení plánováno, i termín, priorita a odpovědná osoba (bod 2). Dodavatel spravuje servery regulované služby, je tedy dodavatelem do stanoveného rozsahu; ujednání o incidentech souvisejících s plněním a o auditu dodavatele jsou u správy serverů zjevně „relevantní“ — odst. 5 porušen.

**5. Řešení.** Úřad může uložit nápravné opatření (§ 56 zákona) se lhůtou k aktualizaci přehledu a doplnění smlouvy a zahájit řízení o přestupku podle § 59 odst. 2 písm. f) a g) zákona. Při stanovení výměry pokuty bude podstatné, zda C sama nedostatky zjistila a zahájila nápravu (doložené kroky „V procesu“). Doporučený postup C: bezodkladně aktualizovat přehled, doplnit odůvodnění a plán zavedení vícefaktorové autentizace (do té doby postup podle § 8 odst. 3 nebo 4) a dodatkem doplnit smlouvu.

**6. Varianty.** (a) Je-li vícefaktorová autentizace uvedena „V procesu“ s doloženým výběrovým řízením a termínem, nejde o porušení § 3 odst. 2; otázkou zůstává jen plnění § 8. (b) Byla-li smlouva uzavřena před vznikem povinnosti, je použití odst. 5 výkladovou otázkou; revizi smlouvy však lze doporučit.

#### G. Protiargumenty a rizika

- *„Přehled jsme vytvořili, roční aktualizace je jen formalita.“* Neutralizace: aktualizace včetně vyhodnocení účinnosti je samostatnou povinností podle odst. 2 písm. b) a musí být dokumentována.
- *„§ 8 není v minimu podle odst. 1 písm. b), nemusíme jej plnit.“* Neutralizace: i při výkladu, že § 7 až 9 a § 11 až 13 podléhají přiměřenosti, musí být nezavedení odůvodněno v přehledu.
- *„Příloha č. 2 je jen doporučení.“* Neutralizace: odst. 5 ukládá „zajistit“ relevantní požadavky; volnost se týká jen výběru relevantních položek.
- *Slabé místo:* nevyjasněný vztah odst. 1 písm. b) k § 7 až 9 a § 11 až 13 a chybějící úprava řízení rizik; obojí může oslabit postih za nezavedení dílčího technického opatření.

#### H. Praktický závěr

§ 3 je rámcovým ustanovením vyhlášky. Jeho jádrem je přehled bezpečnostních opatření (příloha č. 1), aktualizovaný alespoň jednou ročně a uchovávaný alespoň 4 roky, a smluvní zajištění dodavatelů do stanoveného rozsahu (příloha č. 2).

**Checklist (advokát / soud / správní orgán / adresát normy):**
- [ ] Existuje přehled bezpečnostních opatření ve struktuře přílohy č. 1 a pokrývá všechna opatření vyhlášky?
- [ ] Mají nezavedená opatření odůvodnění a plánovaná termín, prioritu a odpovědnou osobu?
- [ ] Byla aktualizace s vyhodnocením účinnosti provedena a zdokumentována v posledních 12 měsících?
- [ ] Jsou přehledy archivovány alespoň 4 roky?
- [ ] Je stanovena, přezkoumávána a vynucována bezpečnostní politika a dokumentace?
- [ ] Obsahují smlouvy s dodavateli do stanoveného rozsahu relevantní ujednání přílohy č. 2 a je doložen jejich výběr?
- [ ] Jsou při akvizici a vývoji stanoveny bezpečnostní požadavky?

**Typicky rozhodné důkazy / podklady:** přehledy bezpečnostních opatření a jejich verze, záznam o vyhodnocení účinnosti, bezpečnostní politika a dokumentace, smlouvy s dodavateli a podklady k posouzení dodavatele, zadávací dokumentace akvizic.

### § 4 — Požadavky na vrcholné vedení

> **§ 4 — Požadavky na vrcholné vedení**
>
> Statutární orgán povinné osoby nebo jiná osoba anebo skupina osob v obdobném řídícím postavení povinné osoby (dále jen „vrcholné vedení“) s ohledem na zajišťování minimální kybernetické bezpečnosti
>
> - a) určí osobu pověřenou kybernetickou bezpečností, které svěří pravomoci potřebné k řízení a rozvoji kybernetické bezpečnosti, dohledu nad stavem kybernetické bezpečnosti a komunikaci s vrcholným vedením, přičemž pro výkon této činnosti
>
> - 1. absolvuje bez zbytečného odkladu odborné školení podle § 5 odst. 2 písm. d), nebo
>
> - 2. prokáže odbornou znalost v kybernetické bezpečnosti,
>
> - b) absolvuje prokazatelně školení podle § 5 odst. 2 písm. a),
>
> - c) zajistí dostupnost zdrojů potřebných pro zajišťování kybernetické bezpečnosti v souladu s přehledem bezpečnostních opatření,
>
> - d) se prokazatelně seznamuje se stavem plnění bezpečnostních opatření uvedeným v přehledu bezpečnostních opatření podle § 3 odst. 2 písm. a),
>
> - e) prosazuje neustálé zlepšování zajišťování kybernetické bezpečnosti a za tímto účelem podporuje osobu pověřenou kybernetickou bezpečností a jiné relevantní osoby a
>
> - f) stanoví prioritu obnovy primárních aktiv.

**Výklad:**

#### Vrcholné vedení jako adresát povinností

§ 4 provádí opatření „požadavky na vrcholné vedení“ (§ 14 odst. 2 písm. b) zákona). Legislativní zkratka „vrcholné vedení“ zahrnuje statutární orgán povinné osoby nebo jinou osobu či skupinu osob v obdobném řídícím postavení; u subjektů, které statutární orgán v obchodněprávním smyslu nemají, jde o osobu nebo orgán, který skutečně řídí. Povinnosti jsou formulovány jako povinnosti vrcholného vedení, přestupková odpovědnost však podle § 59 odst. 2 zákona stíhá povinnou osobu. Dočasný zákaz výkonu funkce člena statutárního orgánu (§ 58 zákona) lze uložit jen u poskytovatele v režimu vyšších povinností; v režimu nižších povinností připadá v úvahu jen vnitřní odpovědnost členů orgánů podle obecných předpisů.

#### Osoba pověřená kybernetickou bezpečností (písm. a))

Vrcholné vedení určí osobu pověřenou kybernetickou bezpečností a svěří jí pravomoci potřebné k řízení a rozvoji kybernetické bezpečnosti, dohledu nad jejím stavem a komunikaci s vrcholným vedením. Formální jmenování bez skutečných pravomocí (např. bez přístupu k vedení a bez možnosti požadovat zdroje) povinnost nenaplňuje. Kvalifikaci lze splnit dvojím způsobem: absolvováním odborného školení podle § 5 odst. 2 písm. d) „bez zbytečného odkladu“, nebo prokázáním odborné znalosti v kybernetické bezpečnosti. Gramaticky není podmět bodů 1 a 2 zcela jednoznačný; z obsahu (odborné školení podle § 5 odst. 2 písm. d) je určeno administrátorům a osobě pověřené kybernetickou bezpečností) plyne, že se týkají pověřené osoby. Způsob prokázání odborné znalosti vyhláška nestanoví (srov. vyhlášku č. 409/2025 Sb., která u vybraných bezpečnostních rolí požaduje mj. praxi v délce alespoň 3 let; vyhláška č. 410/2025 Sb. délku praxe nestanoví). Zda může být pověřenou osobou i externí osoba (např. pracovník dodavatele), text výslovně neřeší; nevylučuje to, pokud jí budou svěřeny požadované pravomoci.

#### Školení, zdroje a dohled (písm. b) až d))

Vrcholné vedení „prokazatelně“ absolvuje školení podle § 5 odst. 2 písm. a), tj. poučení o svých povinnostech a o bezpečnostní politice formou vstupních a pravidelných školení. Zajišťuje dostupnost zdrojů (finančních, personálních, technických) „v souladu s přehledem bezpečnostních opatření“; přehled tak slouží i jako rozpočtový podklad. Vrcholné vedení se dále „prokazatelně seznamuje“ se stavem plnění opatření uvedeným v přehledu podle § 3 odst. 2 písm. a). Slovo „prokazatelně“ vyžaduje listinnou nebo elektronickou stopu (zápis z jednání, podpis, záznam o školení).

#### Zlepšování a priorita obnovy (písm. e) a f))

Vrcholné vedení prosazuje neustálé zlepšování a podporuje pověřenou osobu a další relevantní osoby. Podle písm. f) stanoví prioritu obnovy primárních aktiv (informací a služeb, § 2 odst. 1 písm. d) zákona). Jde o manažerské rozhodnutí, na které navazuje § 6 písm. a): povinná osoba stanoví prioritu technických aktiv a pořadí jejich obnovy s ohledem na prioritu primárního aktiva.

#### F. Kazuistika

**1. Modelová situace.** Představenstvo hypotetické povinné osoby D určilo jako osobu pověřenou kybernetickou bezpečností vedoucího IT oddělení, aniž mu svěřilo pravomoc předkládat představenstvu zprávy nebo požadovat rozpočet. Členové představenstva školení neabsolvovali; přehled bezpečnostních opatření jim byl zaslán e-mailem, zápis o jeho projednání neexistuje. Priorita obnovy primárních aktiv stanovena není.

**2. Právní otázka.** Splnilo vrcholné vedení D požadavky § 4 písm. a), b), d) a f)?

**3. Použitelné právo.**
- *Komentované ustanovení:* § 4 písm. a) až f).
- *Související ustanovení vyhlášky:* § 3 odst. 2 písm. a), § 5 odst. 2 písm. a) a d), § 5 odst. 3, § 6 písm. a).
- *Zákon:* § 14 odst. 2 písm. b), § 59 odst. 2 písm. f), § 58 zákona (jen pro režim vyšších povinností).

**4. Subsumpce.** Určení osoby proběhlo, chybí však svěření pravomocí k řízení, dohledu a komunikaci s vedením — písm. a) splněno jen formálně. Školení vrcholného vedení neproběhlo — písm. b) porušeno. Zaslání přehledu e-mailem bez doložení seznámení nesplňuje znak „prokazatelně“ — písm. d) porušeno. Priorita obnovy chybí — písm. f) porušeno, a tím i § 6 písm. a), který na ni navazuje.

**5. Řešení.** D se vystavuje riziku nápravného opatření a přestupku podle § 59 odst. 2 písm. f) zákona. Náprava: rozhodnutí představenstva o pověření s výčtem pravomocí, absolvování školení se záznamem (§ 5 odst. 3), projednání přehledu se zápisem a usnesení o prioritě obnovy primárních aktiv.

**6. Varianty.** (a) Pověřenou osobou je externí konzultant s doloženou odbornou znalostí a smluvně zakotvenými pravomocemi — požadavek písm. a) lze považovat za splněný. (b) Pověřená osoba odbornou znalost neprokáže, ale školení podle § 5 odst. 2 písm. d) absolvuje bez zbytečného odkladu po jmenování — kvalifikační podmínka je splněna.

#### G. Protiargumenty a rizika

- *„Přehled jsme představenstvu poslali, to stačí.“* Neutralizace: „prokazatelně se seznamuje“ vyžaduje doklad o seznámení, nikoli jen o odeslání.
- *„Odpovídá IT oddělení, ne vedení.“* Neutralizace: § 4 výslovně adresuje vrcholné vedení; delegace na pověřenou osobu nezbavuje vedení povinností podle písm. b) až f).
- *Slabé místo:* chybějící měřítko „odborné znalosti“ a nejasný podmět v písm. a) bodech 1 a 2 — výkladová otázka.

#### H. Praktický závěr

§ 4 přenáší odpovědnost za kybernetickou bezpečnost na úroveň vrcholného vedení: pověření osoby se skutečnými pravomocemi, vlastní školení, zajištění zdrojů, prokazatelný dohled nad přehledem a stanovení priority obnovy.

**Checklist (advokát / soud / správní orgán / adresát normy):**
- [ ] Existuje písemné pověření osoby s výčtem pravomocí?
- [ ] Je doložena kvalifikace pověřené osoby (školení nebo odborná znalost)?
- [ ] Absolvovali členové vrcholného vedení vstupní a pravidelné školení (záznam podle § 5 odst. 3)?
- [ ] Jsou zápisy o projednání přehledu bezpečnostních opatření a o přidělení zdrojů?
- [ ] Je stanovena priorita obnovy primárních aktiv?

**Typicky rozhodné důkazy / podklady:** usnesení statutárního orgánu, pověřovací listina, záznamy o školení, zápisy z jednání, rozpočet kybernetické bezpečnosti.

### § 5 — Bezpečnost lidských zdrojů

> **§ 5 — Bezpečnost lidských zdrojů**
>
> (1) Povinná osoba v rámci bezpečnosti lidských zdrojů
>
> - a) stanoví politiku bezpečného chování uživatelů, v jejímž rámci zohledňuje relevantní témata uvedená v příloze č. 3 k této vyhlášce,
>
> - b) stanoví pravidla rozvoje bezpečnostního povědomí vrcholného vedení, uživatelů, administrátorů a osoby pověřené kybernetickou bezpečností, včetně pravidel pro tvorbu hesel,
>
> - c) zajistí kontrolu dodržování bezpečnostní politiky ze strany uživatelů, administrátorů a osoby pověřené kybernetickou bezpečností a
>
> - d) stanoví pravidla a postupy pro řešení případů porušení bezpečnostní politiky.
>
> (2) Povinná osoba v souladu s pravidly rozvoje bezpečnostního povědomí zajistí
>
> - a) poučení vrcholného vedení o jeho povinnostech a o bezpečnostní politice, zejména v oblasti zajišťování kybernetické bezpečnosti, formou vstupních a pravidelných školení,
>
> - b) vstupní školení v oblasti kybernetické bezpečnosti,
>
> - c) pravidelná školení v oblasti kybernetické bezpečnosti a
>
> - d) potřebná odborná teoretická i praktická školení administrátorů a osoby pověřené kybernetickou bezpečností v souladu s jejich pracovní náplní.
>
> (3) Povinná osoba vede přehledy o provedených školeních a seznamy školených osob podle odstavce 2.

**Výklad:**

#### Pravidla a politiky (odst. 1)

§ 5 provádí opatření „bezpečnost lidských zdrojů“ (§ 14 odst. 2 písm. e) zákona) a patří do nepodmíněného minima podle § 3 odst. 1 písm. b). Odst. 1 ukládá čtyři normotvorné úkoly uvnitř organizace:

- **politika bezpečného chování uživatelů** (písm. a)), v níž povinná osoba zohlední „relevantní“ témata přílohy č. 3 — nemusí tedy pokrýt všechna písmena a) až y), výběr však musí odpovídat jejímu prostředí (např. téma BYOD podle písm. w) přílohy je relevantní jen tam, kde se soukromá zařízení k práci skutečně používají nebo nejsou spolehlivě vyloučena);
- **pravidla rozvoje bezpečnostního povědomí** (písm. b)) pro čtyři skupiny — vrcholné vedení, uživatele, administrátory a osobu pověřenou kybernetickou bezpečností —, výslovně včetně pravidel pro tvorbu hesel, která musí být v souladu s požadavky § 8 odst. 4;
- **kontrola dodržování bezpečnostní politiky** (písm. c)) ze strany uživatelů, administrátorů a pověřené osoby (vrcholné vedení zde uvedeno není);
- **pravidla a postupy pro řešení porušení bezpečnostní politiky** (písm. d)). U zaměstnanců je musí povinná osoba nastavit v souladu s pracovněprávními předpisy; u osob dodavatelů se prosazují smluvně (příloha č. 2 písm. e) a i)).

#### Školení (odst. 2) a jejich evidence (odst. 3)

V souladu s pravidly rozvoje bezpečnostního povědomí povinná osoba zajistí: poučení vrcholného vedení formou vstupních a pravidelných školení (písm. a), navazuje na § 4 písm. b)), vstupní školení (písm. b)), pravidelná školení (písm. c)) a odborná teoretická i praktická školení administrátorů a pověřené osoby podle jejich pracovní náplně (písm. d), navazuje na § 4 písm. a) bod 1). U písm. b) a c) vyhláška neurčuje okruh školených osob; ze systematiky (odst. 1 písm. b)) plyne, že jde zejména o uživatele. Interval „pravidelných“ školení vyhláška nestanoví a jeho určení je na povinné osobě v pravidlech podle odst. 1 písm. b). Interval by měl být odůvodnitelný bezpečnostními potřebami; téma „aktuální hrozby“ (příloha č. 3 písm. y)) podporuje spíše kratší cyklus.

Povinná osoba vede přehledy o provedených školeních a seznamy školených osob (odst. 3). Dobu uchovávání vyhláška nestanoví. Protože se plnění prokazuje i zpětně (např. při kontrole nebo v přestupkovém řízení), lze doporučit uchovávat záznamy alespoň po dobu, po kterou se uchovávají přehledy bezpečnostních opatření (4 roky podle § 3 odst. 2 písm. c)).

#### Vztah k příloze č. 3 a k režimu vyšších povinností

Témata přílohy č. 3 jsou textově shodná s tématy přílohy č. 6 vyhlášky č. 409/2025 Sb. (písm. a) až y)). Rozdíl mezi režimy proto nespočívá v obsahu povědomí, ale v rozsahu ostatních požadavků na bezpečnost lidských zdrojů.

#### F. Kazuistika

**1. Modelová situace.** Hypotetická povinná osoba E zavedla jednorázové e-learningové školení o phishingu pro všechny zaměstnance. Noví zaměstnanci vstupní školení neabsolvují, administrátoři žádné odborné školení neměli a evidence je vedena jen jako souhrnné číslo „87 % proškoleno“. Po úspěšném phishingovém útoku na účet nové zaměstnankyně Úřad při kontrole zjišťuje plnění § 5.

**2. Právní otázka.** Splnila E povinnosti podle § 5 odst. 1 až 3, zejména ve vztahu k příloze č. 3?

**3. Použitelné právo.**
- *Komentované ustanovení:* § 5 odst. 1 písm. a) a b), odst. 2 písm. b) až d), odst. 3.
- *Související ustanovení vyhlášky:* § 3 odst. 1 písm. b), § 4 písm. a) a b), § 8 odst. 4, příloha č. 3 (zejm. písm. h), i), j), k), t), u)).
- *Zákon:* § 14 odst. 2 písm. e), § 59 odst. 2 písm. f) zákona.

**4. Subsumpce.** Jednorázové školení není pravidelným školením (odst. 2 písm. c)) a nenahrazuje vstupní školení nových zaměstnanců (písm. b)). Chybí odborná školení administrátorů (písm. d)). Souhrnné procento nesplňuje požadavek vést přehled o provedených školeních a seznam školených osob (odst. 3). Zda smí politika bezpečného chování pokrývat jen phishing, je otázkou relevance témat: téma sociálního inženýrství je pokryto, chybí však zjevně relevantní témata hesel, vícefaktorové autentizace a oznamování podezřelého chování (příloha č. 3 písm. i), j), t)).

**5. Řešení.** E porušila § 5 odst. 2 písm. b) až d) a odst. 3; jde o součást nepodmíněného minima. Hrozí nápravné opatření a přestupek podle § 59 odst. 2 písm. f) zákona. Náprava: doplnit pravidla rozvoje povědomí s intervalem pravidelných školení, zavést vstupní školení při nástupu, zajistit odborná školení administrátorů a vést jmenovitou evidenci.

**6. Varianty.** (a) Nová zaměstnankyně byla proškolena, ale útoku přesto podlehla — samotný incident porušení § 5 nezakládá; rozhodující je doložené plnění povinností. (b) Pracovníci dodavatele s přístupem k aktivům — školení lze zajistit smluvně (příloha č. 2 písm. i)), evidence u povinné osoby však má zahrnovat i je, pokud jsou uživateli.

#### G. Protiargumenty a rizika

- *„Vyhláška neříká, jak často školit.“* Neutralizace: interval si povinná osoba musí sama stanovit v pravidlech; jednorázové školení není „pravidelné“.
- *„Příloha č. 3 je jen inspirativní.“* Neutralizace: povinnost je zohlednit „relevantní“ témata; vynechání zjevně relevantního tématu je porušením odst. 1 písm. a).
- *Slabé místo:* neurčitost pojmů „pravidelná“ a „relevantní“ a chybějící doba uchovávání evidence; vše jsou výkladové otázky, které se řeší vnitřními pravidly povinné osoby.

#### H. Praktický závěr

§ 5 požaduje ucelený systém: politiku chování uživatelů opřenou o přílohu č. 3, pravidla rozvoje povědomí pro čtyři skupiny osob, vstupní, pravidelná a odborná školení a jmenovitou evidenci.

**Checklist (advokát / soud / správní orgán / adresát normy):**
- [ ] Existuje politika bezpečného chování uživatelů a je doloženo, která témata přílohy č. 3 jsou relevantní?
- [ ] Obsahují pravidla rozvoje povědomí pravidla pro tvorbu hesel v souladu s § 8 odst. 4?
- [ ] Je stanoven interval pravidelných školení?
- [ ] Probíhají vstupní školení a odborná školení administrátorů a pověřené osoby?
- [ ] Vede se jmenovitý seznam školených osob a přehled školení?
- [ ] Jsou stanovena pravidla pro řešení porušení bezpečnostní politiky?

**Typicky rozhodné důkazy / podklady:** politika bezpečného chování, pravidla rozvoje povědomí, osnovy školení, prezenční listiny a záznamy e-learningu, záznamy o kontrolách dodržování politiky.

### § 6 — Řízení kontinuity činností

> **§ 6 — Řízení kontinuity činností**
>
> Povinná osoba v rámci řízení kontinuity činností
>
> - a) stanoví prioritu technických aktiv, pořadí a postupy jejich obnovy a zohlední přitom stanovenou prioritu relevantního primárního aktiva podle § 4 písm. f),
>
> - b) stanoví povinnosti a odpovědnost konkrétních osob za jednotlivé činnosti pro zajištění kontinuity činností a k obnově podle písmene a) a
>
> - c) vytváří pravidelné zálohy informací, dat, konfigurací a nastavení technických aktiv nezbytných zejména pro účely obnovy regulované služby pro případ kybernetického bezpečnostního incidentu.

**Výklad:**

#### Obsah opatření

§ 6 provádí „řízení kontinuity činností“ (§ 14 odst. 2 písm. f) zákona) a patří do nepodmíněného minima podle § 3 odst. 1 písm. b). Obsahuje tři prvky:

- **Priorita, pořadí a postupy obnovy technických aktiv** (písm. a)) se odvozují od priority primárního aktiva stanovené vrcholným vedením podle § 4 písm. f). Vzniká tak kaskáda: vedení určí, které informace a služby se obnovují přednostně, a povinná osoba z toho odvodí, které servery, aplikace, sítě a další technická aktiva se obnovují v jakém pořadí a jakým postupem.
- **Povinnosti a odpovědnost konkrétních osob** (písm. b)) za činnosti pro zajištění kontinuity a obnovy. Požadavek „konkrétních osob“ vylučuje pouhé obecné odkazy na útvar; lze doporučit určit i zástupce.
- **Pravidelné zálohy** informací, dat, konfigurací a nastavení technických aktiv nezbytných „zejména pro účely obnovy regulované služby pro případ kybernetického bezpečnostního incidentu“ (písm. c)). Zálohovat se mají nejen data, ale i konfigurace a nastavení, bez nichž obnova trvá neúměrně dlouho.

#### Co vyhláška nestanoví

Vyhláška neurčuje interval záloh, počet kopií, jejich umístění, dobu uchování ani povinnost testovat obnovu. Interval „pravidelných“ záloh je třeba odvodit z priorit podle písm. a) a z únosné míry újmy podle § 14 odst. 1 písm. a). Testování obnovy výslovně požadováno není, bez něj však nelze věrohodně vyhodnotit účinnost opatření při roční aktualizaci přehledu (§ 3 odst. 2 písm. b)). Na kontinuitu navazuje § 11 písm. a), který vyžaduje oddělení provozního a zálohovacího prostředí v rámci segmentace sítě; zálohy dosažitelné z provozní sítě bez omezení nesplňují kombinaci § 6 písm. c) a § 11 písm. a). Krizové řízení, které čl. 21 odst. 2 písm. c) směrnice NIS 2 zmiňuje vedle kontinuity, vyhláška samostatně nerozvádí.

#### F. Kazuistika

**1. Modelová situace.** Hypotetická povinná osoba F zálohuje databázi regulované služby každou noc na síťové úložiště ve stejném síťovém segmentu. Ransomware zašifruje servery i úložiště. Konfigurace serverů zálohovány nebyly, plán obnovy ani odpovědné osoby určeny nejsou; obnova trvá devět dní.

**2. Právní otázka.** Splnila F povinnosti podle § 6 a jak se to promítne do posouzení incidentu?

**3. Použitelné právo.**
- *Komentované ustanovení:* § 6 písm. a) až c).
- *Související ustanovení vyhlášky:* § 4 písm. f), § 11 písm. a), § 14 odst. 1 písm. b) bod 3.
- *Zákon:* § 14 odst. 2 písm. f), § 15 odst. 2, § 59 odst. 2 písm. f) zákona.

**4. Subsumpce.** Chybí priorita a pořadí obnovy technických aktiv (písm. a)) a určení odpovědných osob (písm. b)). Zálohy dat existují, ale nezahrnují konfigurace a nastavení (písm. c)); jejich umístění v provozním segmentu odporuje požadavku oddělení zálohovacího prostředí (§ 11 písm. a)).

**5. Řešení.** F porušila § 6 písm. a) až c) a § 11 písm. a). Délka a náročnost obnovy je současně jednou z oblastí posouzení významnosti dopadu (§ 14 odst. 1 písm. b) bod 3); incident je velmi pravděpodobně významný a podléhá hlášení Národnímu CERT, jsou-li splněny i ostatní podmínky § 15 odst. 2 zákona.

**6. Varianty.** (a) F měla oddělené zálohy a obnovila službu do několika hodin — § 6 splněn; i tak je nutno vyhodnotit významnost dopadu. (b) Zálohy zajišťuje cloudový dodavatel — povinnost zůstává na F; smlouva má obsahovat ujednání podle přílohy č. 2 písm. l) a m).

#### G. Protiargumenty a rizika

- *„Zálohovali jsme denně, víc vyhláška nežádá.“* Neutralizace: písm. c) zahrnuje i konfigurace a nastavení a zálohy musí být použitelné k obnově; bez priority a postupů (písm. a)) je opatření neúplné.
- *Slabé místo:* absence konkrétních parametrů (interval, testování) ponechává prostor pro spor o přiměřenost; rozhodující bude soulad s vlastními prioritami a únosnou mírou újmy.

#### H. Praktický závěr

Kontinuita podle § 6 stojí na řetězci priorita primárních aktiv → priorita a postupy obnovy technických aktiv → odpovědné osoby → pravidelné zálohy dat, konfigurací a nastavení.

**Checklist (advokát / soud / správní orgán / adresát normy):**
- [ ] Je stanovena priorita obnovy primárních aktiv (§ 4 písm. f)) a z ní odvozená priorita technických aktiv?
- [ ] Existují postupy obnovy s určením konkrétních odpovědných osob?
- [ ] Zahrnují zálohy i konfigurace a nastavení?
- [ ] Jsou zálohy odděleny od provozního prostředí (§ 11 písm. a))?
- [ ] Je obnova ze záloh ověřována?

**Typicky rozhodné důkazy / podklady:** plán obnovy, seznam priorit, záznamy záloh a testů obnovy, schéma sítě se zálohovacím prostředím, smlouvy s dodavateli záloh.

### § 7 — Řízení přístupu

> **§ 7 — Řízení přístupu**
>
> (1) Povinná osoba řídí přístup k aktivům a v rámci něj
>
> - a) přidělí každému uživateli a administrátorovi přistupujícímu k aktivům přístupová práva a oprávnění na úroveň nezbytně nutnou k výkonu jejich práce a jedinečný identifikátor daného typu účtu, přičemž od sebe odděluje uživatelské a administrátorské účty jedné osoby,
>
> - b) řídí identifikátory, přístupová práva a oprávnění účtů technických aktiv,
>
> - c) zavádí bezpečnostní opatření potřebná pro bezpečné používání mobilních zařízení a jiných obdobných technických aktiv, popřípadě i bezpečnostní opatření spojená s využitím technických aktiv, která povinná osoba nemá ve své správě,
>
> - d) provádí pravidelné přezkoumání nastavení veškerých přístupových práv a oprávnění,
>
> - e) zajistí bezodkladné odebrání nebo změnu přístupových práv a oprávnění při změně pozice nebo zařazení uživatelů nebo administrátorů a
>
> - f) zajistí deaktivaci účtu a bezodkladné odebrání nebo změnu přístupových práv a oprávnění při ukončení nebo změně smluvního vztahu, na jehož základě došlo ke zřízení přístupu k aktivům.
>
> (2) Povinná osoba v rámci zajištění fyzické bezpečnosti zamezí neoprávněnému přístupu ke svým aktivům a předchází poškození, odcizení, zneužití aktiv, neoprávněným zásahům do nich a narušení bezpečnosti poskytování regulované služby.

**Výklad:**

#### Logické řízení přístupu (odst. 1)

§ 7 provádí „řízení přístupu“ (§ 14 odst. 2 písm. g) zákona). K jeho postavení vůči nepodmíněnému minimu viz výklad k § 3 odst. 1. Odst. 1 obsahuje šest požadavků:

- **nejnižší nezbytná oprávnění a jedinečné identifikátory** (písm. a)) — každý uživatel a administrátor dostane práva jen na úroveň „nezbytně nutnou k výkonu jejich práce“ a jedinečný identifikátor daného typu účtu; sdílené účty pro více osob tím vyloučeny jsou. Uživatelské a administrátorské účty téže osoby se oddělují — administrátor pracuje v běžné agendě pod uživatelským účtem a administrátorský účet používá jen ke správě;
- **řízení identifikátorů, práv a oprávnění účtů technických aktiv** (písm. b)) — tj. servisních a systémových účtů, na které navazuje § 8 odst. 4 písm. a) bod 3 (heslo alespoň 22 znaků) a písm. b);
- **mobilní zařízení a cizí technická aktiva** (písm. c)) — opatření pro bezpečné používání mobilních zařízení a obdobných aktiv, „popřípadě“ i pro aktiva, která povinná osoba nemá ve své správě (soukromá zařízení zaměstnanců, zařízení dodavatelů); souvisí s tématy přílohy č. 3 písm. v) a w);
- **pravidelné přezkoumání** nastavení všech přístupových práv a oprávnění (písm. d)); interval vyhláška nestanoví;
- **bezodkladné odebrání nebo změna** práv při změně pozice nebo zařazení (písm. e));
- **deaktivace účtu** a bezodkladné odebrání nebo změna práv při ukončení nebo změně smluvního vztahu, na jehož základě byl přístup zřízen (písm. f)) — dopadá na pracovní poměry i na smlouvy s dodavateli.

„Bezodkladně“ je přísnější než „bez zbytečného odkladu“ a vyžaduje provedení prakticky ihned, jakmile se povinná osoba o změně dozví. Prakticky to předpokládá propojení personálního procesu (nástup, převedení, výstup) a smluvní agendy s procesem správy účtů.

#### Fyzická bezpečnost (odst. 2)

Odst. 2 ukládá zamezit neoprávněnému přístupu k aktivům a předcházet jejich poškození, odcizení, zneužití, neoprávněným zásahům a narušení bezpečnosti poskytování regulované služby. Fyzická bezpečnost není v § 14 odst. 2 zákona pro režim nižších povinností uvedena samostatně (na rozdíl od § 14 odst. 1 písm. b) bodu 1 zákona); vyhláška ji zařazuje pod řízení přístupu. Takové zařazení lze považovat za obsah opatření „řízení přístupu“, protože přístup k aktivům zahrnuje i fyzický přístup; čl. 21 odst. 2 směrnice NIS 2 navíc výslovně zmiňuje ochranu fyzického prostředí systémů. Konkrétní technické prostředky (zámky, kamerové systémy, evidence vstupů) vyhláška nepředepisuje; jejich volba se řídí bezpečnostními potřebami.

#### F. Kazuistika

**1. Modelová situace.** Hypotetická povinná osoba G ukončila smlouvu s dodavatelem IT služeb k 31. 3. Účet jeho technika pro vzdálenou správu zůstal aktivní, protože o konci smlouvy nebyl informován správce účtů. V květnu se přes tento účet někdo přihlásí a změní konfiguraci firewallu. Kromě toho používá celé IT oddělení jeden sdílený administrátorský účet „admin“.

**2. Právní otázka.** Porušila G povinnosti podle § 7 odst. 1 a jaký to má vliv na hodnocení incidentu?

**3. Použitelné právo.**
- *Komentované ustanovení:* § 7 odst. 1 písm. a), d) a f).
- *Související ustanovení vyhlášky:* § 8 odst. 5 písm. d), § 9 odst. 2, § 11 písm. d), § 14 odst. 1 písm. b) bod 6, příloha č. 2 písm. d).
- *Zákon:* § 14 odst. 2 písm. g), § 15 odst. 2, § 59 odst. 2 písm. f) zákona.

**4. Subsumpce.** Ukončením smlouvy, na jejímž základě byl přístup zřízen, vznikla povinnost účet deaktivovat a práva bezodkladně odebrat (písm. f)) — porušena. Sdílený administrátorský účet porušuje požadavek jedinečného identifikátoru (písm. a)) a znemožňuje identifikaci účtu původce v záznamech (§ 9 odst. 2 písm. b) bod 3). Neodhalení zapomenutého účtu po více než měsíci svědčí i o nedostatečném přezkoumávání práv (písm. d)).

**5. Řešení.** Porušení § 7 odst. 1 písm. a) a f) lze považovat za prokázané; zřejmě i písm. d). Incident (neoprávněná změna konfigurace) je třeba posoudit podle § 14; přímou příčinou je pravděpodobně úmyslné jednání (§ 14 odst. 1 písm. b) bod 6), takže úmyslné zavinění nelze vyloučit a je-li dopad významný, vzniká ohlašovací povinnost podle § 15 odst. 2 zákona. Náprava: navázat ukončení smluv na deaktivaci účtů, zrušit sdílený účet, provést mimořádnou revizi práv.

**6. Varianty.** (a) Smlouva s dodavatelem obsahovala ujednání o exit strategii (příloha č. 2 písm. d)) s povinností vrátit přístupy — odpovědnost za deaktivaci přesto nese G. (b) Sdílený účet je technicky nevyhnutelný (např. nouzový účet pro obnovu) — uplatní se § 8 odst. 5 písm. e) a jeho použití musí být omezeno a dohledatelné.

#### G. Protiargumenty a rizika

- *„O konci smlouvy nevěděl správce IT.“* Neutralizace: povinnost stíhá povinnou osobu jako celek; vnitřní nekoordinovanost ji nevyviňuje.
- *„Nejnižší oprávnění je jen doporučení.“* Neutralizace: písm. a) je formulováno jako povinnost („přidělí … na úroveň nezbytně nutnou“).
- *Slabé místo:* chybí interval přezkoumání (písm. d)) a není upřesněno, co znamená „popřípadě“ u aktiv mimo správu povinné osoby (písm. c)); jde o výkladové otázky.

#### H. Praktický závěr

§ 7 vyžaduje řízení životního cyklu účtů od zřízení po deaktivaci, princip nejnižšího oprávnění, jedinečné a oddělené účty a fyzickou ochranu aktiv.

**Checklist (advokát / soud / správní orgán / adresát normy):**
- [ ] Má každý uživatel a administrátor jedinečný identifikátor a jsou oddělené uživatelské a administrátorské účty?
- [ ] Jsou řízeny účty technických aktiv?
- [ ] Je stanoven a dodržován interval přezkoumání práv?
- [ ] Je proces změny pozice a ukončení smluv napojen na změnu a deaktivaci účtů?
- [ ] Jsou přijata opatření pro mobilní a cizí zařízení a pro fyzickou bezpečnost?

**Typicky rozhodné důkazy / podklady:** seznam účtů a oprávnění, záznamy o přezkoumání, personální a smluvní evidence s daty ukončení, záznamy o deaktivaci, pravidla fyzického přístupu.

### § 8 — Řízení identit a jejich oprávnění

> **§ 8 — Řízení identit a jejich oprávnění**
>
> (1) Povinná osoba pro řízení identit, přístupových práv a oprávnění používá nástroj, který zajišťuje
>
> - a) řízení počtu možných neúspěšných pokusů o přihlášení,
>
> - b) opětovné ověření identity po stanovené době nečinnosti,
>
> - c) odolnost uložených a přenášených autentizačních údajů a
>
> - d) řízení přístupových práv, oprávnění pro čtení a zápis informací a dat a změnu oprávnění.
>
> (2) Povinná osoba pro ověření identity administrátorů, uživatelů a technických aktiv využívá autentizační mechanismus, který je založený na vícefaktorové autentizaci s alespoň dvěma různými typy faktorů, nebo využívá autentizační mechanismus, který je založen na aktuálně odolné kontinuální autentizaci založené na modelu nulové důvěry.
>
> (3) Povinná osoba do doby využívání autentizačního mechanismu podle odstavce 2 využívá autentizaci pomocí kryptografických klíčů nebo certifikátů.
>
> (4) Povinná osoba do doby využívání autentizačního mechanismu podle odstavce 3 využívá nástroj založený na autentizaci pomocí identifikátoru účtu a hesla, kdy tento nástroj musí vynucovat pravidla
>
> - a) délky hesla alespoň
>
> - 1. 12 znaků pro účty uživatelů,
>
> - 2. 17 znaků pro účty administrátorů,
>
> - 3. 22 znaků pro účty technických aktiv,
>
> - b) bezodkladné změny výchozího hesla pro ověření identity technických aktiv, přičemž nové heslo musí být vytvořeno náhodným řetězcem složeným z malých a velkých písmen, číslic a speciálních znaků,
>
> - c) neomezující použití malých a velkých písmen, číslic a speciálních znaků,
>
> - d) povinné změny hesla v intervalu alespoň jednou za 18 měsíců a
>
> - e) neumožňující uživatelům a administrátorům
>
> - 1. zvolit si jednoduchá a často používaná hesla,
>
> - 2. tvořit hesla na základě mnohonásobně opakujících se znaků, přihlašovacích jmen, adres elektronické pošty, názvů systémů nebo obdobným způsobem a
>
> - 3. opětovného použití dříve používaných hesel s pamětí alespoň 12 předchozích hesel.
>
> (5) Povinná osoba při řízení identit dále zajistí
>
> - a) důvěrnost při vytváření výchozích autentizačních údajů a při obnově přístupu,
>
> - b) změnu výchozího hesla nebo hesla sloužícího k obnově přístupu po jeho prvním použití,
>
> - c) zneplatnění hesla nebo identifikátoru sloužícího k obnově přístupu nejpozději do 24 hodin od jeho vytvoření,
>
> - d) bezodkladnou změnu přístupového hesla v případě důvodného podezření na jeho kompromitaci a
>
> - e) zabezpečení administrátorských účtů technických aktiv zejména určených pro případ obnovy po kybernetickém bezpečnostním incidentu a využívá tyto účty pouze v nezbytně nutných případech.

**Výklad:**

#### Nástroj pro řízení identit (odst. 1)

§ 8 provádí „řízení identit a jejich oprávnění“ (§ 14 odst. 2 písm. h) zákona). Odst. 1 požaduje nástroj, který zajistí řízení počtu neúspěšných pokusů o přihlášení, opětovné ověření identity po stanovené době nečinnosti, odolnost uložených a přenášených autentizačních údajů a řízení přístupových práv, oprávnění ke čtení a zápisu a změn oprávnění. Konkrétní hodnoty (počet pokusů, délku nečinnosti) vyhláška nestanoví; určí je povinná osoba ve své bezpečnostní dokumentaci.

#### Kaskáda autentizačních mechanismů (odst. 2 až 4)

Vyhláška stanoví tři stupně:

1. **Cílový stav (odst. 2):** vícefaktorová autentizace s alespoň dvěma různými typy faktorů, nebo „aktuálně odolná“ kontinuální autentizace založená na modelu nulové důvěry. Požadavek se vztahuje na ověření identity administrátorů, uživatelů i technických aktiv. Jak naplnit vícefaktorovou autentizaci u technických aktiv (strojových účtů), text neupřesňuje; jde o výkladovou otázku.
2. **Mezistupeň (odst. 3):** „do doby využívání“ mechanismu podle odst. 2 se použije autentizace kryptografickými klíči nebo certifikáty.
3. **Nejnižší stupeň (odst. 4):** „do doby využívání“ mechanismu podle odst. 3 se použije identifikátor účtu a heslo, přičemž nástroj musí vynucovat pravidla:
   - minimální délka hesla **12 znaků** pro účty uživatelů, **17 znaků** pro účty administrátorů a **22 znaků** pro účty technických aktiv (písm. a));
   - bezodkladná změna výchozího hesla technických aktiv na náhodný řetězec z malých a velkých písmen, číslic a speciálních znaků (písm. b));
   - neomezování použití malých a velkých písmen, číslic a speciálních znaků (písm. c));
   - povinná změna hesla „v intervalu alespoň jednou za 18 měsíců“ (písm. d)), tj. nejdéle po 18 měsících;
   - zákaz jednoduchých a často používaných hesel, hesel z mnohonásobně opakujících se znaků, přihlašovacích jmen, adres elektronické pošty, názvů systémů apod. a zákaz opětovného použití hesel s pamětí alespoň **12 předchozích hesel** (písm. e)).

Slova „do doby využívání“ ukazují, že odst. 3 a 4 jsou přechodnými náhradními řešeními. Lhůtu pro přechod na vyšší stupeň vyhláška nestanoví; plán přechodu má být zachycen v přehledu bezpečnostních opatření (termín, priorita, odpovědná osoba podle § 3 odst. 2 písm. a) bodu 2). Výkladovou otázkou je, zda lze odst. 4 použít jen tehdy, nelze-li použít ani odst. 3. Doslovný výklad tomu nasvědčuje, protože hesla jsou přípustná jen „do doby“ klíčů nebo certifikátů. Účelově je třeba dovodit, že kdo přejde rovnou na mechanismus podle odst. 2, nemusí mezistupeň podle odst. 3 zavádět. Otevřené je i to, zda pravidla odst. 4 dopadají na heslo užívané jako jeden z faktorů vícefaktorové autentizace. Doslova nikoli, jejich přiměřené použití však lze doporučit.

Oproti § 19 vyhlášky č. 409/2025 Sb. jsou minimální délky hesel (12/17/22 znaků), interval 18 měsíců a paměť 12 předchozích hesel shodné. Vyhláška pro režim vyšších povinností navíc požaduje, aby nástroj umožňoval zadat heslo o délce alespoň 64 znaků; vyhláška č. 410/2025 Sb. tento požadavek nemá.

#### Další požadavky na správu identit (odst. 5)

Povinná osoba zajistí důvěrnost při vytváření výchozích autentizačních údajů a při obnově přístupu (písm. a)), změnu výchozího nebo obnovovacího hesla po prvním použití (písm. b)), zneplatnění hesla nebo identifikátoru k obnově přístupu **nejpozději do 24 hodin** od jeho vytvoření (písm. c)) a bezodkladnou změnu hesla při důvodném podezření na kompromitaci (písm. d)). Administrátorské účty technických aktiv určené zejména pro obnovu po incidentu (nouzové účty) musí být zabezpečeny a používány jen v nezbytně nutných případech (písm. e)).

#### F. Kazuistika

**1. Modelová situace.** Hypotetická povinná osoba H používá pro přístup do systémů regulované služby jen jméno a heslo. Nástroj vynucuje minimální délku 10 znaků pro všechny účty, změnu hesla každých 24 měsíců a pamatuje si 5 předchozích hesel. Odkazy pro obnovení hesla platí 72 hodin. V přehledu bezpečnostních opatření je vícefaktorová autentizace vedena jako „V procesu“ s termínem zavedení ve třetím čtvrtletí příštího roku.

**2. Právní otázka.** Je postup H v souladu s § 8 odst. 2 až 5 vyhlášky?

**3. Použitelné právo.**
- *Komentované ustanovení:* § 8 odst. 2, 3, 4 písm. a), d) a e) bod 3, odst. 5 písm. c).
- *Související ustanovení vyhlášky:* § 3 odst. 2 písm. a) bod 2, § 5 odst. 1 písm. b), příloha č. 1 (Tab. č. 3 a 5).
- *Zákon:* § 14 odst. 2 písm. h), § 59 odst. 2 písm. f) zákona.

**4. Subsumpce.** Využití hesel je přípustné jen jako nejnižší stupeň kaskády; plán přechodu je v přehledu zachycen, takže samotné dočasné nezavedení vícefaktorové autentizace je doloženo. Nástroj však nevynucuje pravidla odst. 4: délka 10 znaků nedosahuje 12 (uživatelé), 17 (administrátoři) ani 22 znaků (technická aktiva); interval změny 24 měsíců překračuje 18 měsíců; paměť 5 hesel nedosahuje 12. Platnost obnovovacího odkazu 72 hodin překračuje nejzazší lhůtu 24 hodin (odst. 5 písm. c)).

**5. Řešení.** H porušuje § 8 odst. 4 písm. a), d) a e) bod 3 a odst. 5 písm. c). Plán přechodu na vícefaktorovou autentizaci porušení nezhojí, protože po dobu využívání hesel musí být pravidla odst. 4 vynucena. Náprava je technicky nenáročná (změna politiky hesel a platnosti odkazů); současně je nutno upravit pravidla pro tvorbu hesel v pravidlech rozvoje povědomí (§ 5 odst. 1 písm. b)).

**6. Varianty.** (a) H zavedla vícefaktorovou autentizaci pro uživatele, nikoli však pro technická aktiva, kde používá certifikáty — přípustné podle odst. 3. (b) Termín zavedení se opakovaně posouvá bez doložitelných kroků — stav „V procesu“ přestává odpovídat příloze č. 1 (Tab. č. 3) a přehled je nepravdivý.

#### G. Protiargumenty a rizika

- *„Vícefaktorovou autentizaci zavádíme, hesla jsou jen dočasná.“* Neutralizace: po dobu „do doby využívání“ se pravidla odst. 4 uplatní v plném rozsahu.
- *„Vyhláška nestanoví lhůtu pro přechod, můžeme hesla používat neomezeně.“* Neutralizace: kaskáda vyjadřuje dočasnost; neomezené odkládání bez odůvodnění v přehledu je v rozporu s § 3 odst. 2 písm. a).
- *Slabé místo:* nejasnosti u vícefaktorové autentizace technických aktiv a u vztahu odst. 4 k heslu jako faktoru; jde o výkladové otázky.

#### H. Praktický závěr

§ 8 stanoví nejkonkrétnější technické hodnoty celé vyhlášky: kaskádu vícefaktorová autentizace → klíče/certifikáty → hesla, délky 12/17/22 znaků, změnu nejpozději po 18 měsících, paměť 12 hesel a platnost obnovovacích údajů nejvýše 24 hodin.

**Checklist (advokát / soud / správní orgán / adresát normy):**
- [ ] Který stupeň autentizace se používá a je přechod na vyšší stupeň zachycen v přehledu?
- [ ] Vynucuje nástroj délky 12/17/22 znaků podle typu účtu?
- [ ] Je nastavena změna hesla nejpozději po 18 měsících a paměť alespoň 12 hesel?
- [ ] Jsou výchozí hesla technických aktiv bezodkladně měněna na náhodný řetězec?
- [ ] Zneplatňují se obnovovací hesla nejpozději do 24 hodin?
- [ ] Jsou nouzové administrátorské účty zabezpečeny a jejich použití omezeno?

**Typicky rozhodné důkazy / podklady:** konfigurace politiky hesel a vícefaktorové autentizace, export nastavení nástroje pro správu identit, přehled bezpečnostních opatření, záznamy o použití nouzových účtů.

### § 9 — Detekce a zaznamenávání kybernetických bezpečnostních událostí

> **§ 9 — Detekce a zaznamenávání kybernetických bezpečnostních událostí**
>
> (1) Povinná osoba při detekci kybernetických bezpečnostních událostí zajistí
>
> - a) ověření a kontrolu přenášených dat na perimetru komunikační sítě, včetně blokování nežádoucí komunikace,
>
> - b) použití nástroje pro nepřetržitou a automatickou ochranu před škodlivým kódem na technických aktivech, zejména na
>
> - 1. serverech a
>
> - 2. koncových stanicích,
>
> - c) řízení automatického spouštění obsahu, zejména u vyměnitelných zařízení a datových nosičů,
>
> - d) nepřetržité poskytování informací o relevantních detekovaných kybernetických bezpečnostních událostech a včasné varování relevantních osob a
>
> - e) pravidelnou a bezodkladnou aktualizaci nástrojů pro nepřetržitou a automatickou ochranu před škodlivým kódem a dalších detekčních nástrojů a jejich pravidel.
>
> (2) Povinná osoba za účelem detekce kybernetických bezpečnostních událostí zaznamenává
>
> - a) bezpečnostní a relevantní provozní události detekované podle odstavce 1 a bezpečnostní a relevantní provozní události technických aktiv na základě svých bezpečnostních potřeb a
>
> - b) u událostí podle písmene a) následující informace o události:
>
> - 1. datum a čas, včetně specifikace časového pásma,
>
> - 2. typ činnosti,
>
> - 3. jednoznačnou identifikaci technického aktiva a identifikaci účtu původce a
>
> - 4. úspěšnost nebo neúspěšnost činnosti.
>
> (3) Povinná osoba uchovává záznamy bezpečnostních a relevantních provozních událostí po dobu, kterou si stanoví na základě svých bezpečnostních potřeb.

**Výklad:**

#### Detekce (odst. 1)

§ 9 provádí „detekci a zaznamenávání kybernetických bezpečnostních událostí“ (§ 14 odst. 2 písm. i) zákona). Kybernetickou bezpečnostní událostí je událost, která může vyústit v kybernetický bezpečnostní incident (§ 2 odst. 2 písm. e) zákona). Odst. 1 vyžaduje:

- ověřování a kontrolu přenášených dat na perimetru sítě včetně blokování nežádoucí komunikace (písm. a)) — typicky firewall a filtrování provozu;
- nástroj pro nepřetržitou a automatickou ochranu před škodlivým kódem na technických aktivech, „zejména“ na serverech a koncových stanicích (písm. b)); výčet je demonstrativní;
- řízení automatického spouštění obsahu, zejména u vyměnitelných zařízení a datových nosičů (písm. c));
- nepřetržité poskytování informací o relevantních detekovaných událostech a včasné varování relevantních osob (písm. d)). Vyhláška nepožaduje nepřetržitou lidskou službu; požaduje, aby informace o detekci proudily bez přerušení a varování dorazilo včas. Jak má být zajištěna reakce mimo pracovní dobu, je výkladovou otázkou závislou na prioritách podle § 6 a únosné míře újmy podle § 14;
- pravidelnou a bezodkladnou aktualizaci nástrojů ochrany před škodlivým kódem a dalších detekčních nástrojů a jejich pravidel (písm. e)).

#### Zaznamenávání a uchovávání (odst. 2 a 3)

Povinná osoba zaznamenává bezpečnostní a relevantní provozní události detekované podle odst. 1 a dále události technických aktiv „na základě svých bezpečnostních potřeb“ (odst. 2 písm. a)). U každé zaznamenané události se zaznamenají čtyři údaje: datum a čas včetně časového pásma, typ činnosti, jednoznačná identifikace technického aktiva a účtu původce a úspěšnost nebo neúspěšnost činnosti (písm. b)). Identifikace účtu původce předpokládá jedinečné účty podle § 7 odst. 1 písm. a); sdílené účty ji znemožňují.

Dobu uchovávání záznamů si povinná osoba stanoví sama na základě bezpečnostních potřeb (odst. 3). Volnost však není neomezená: doba musí umožnit posouzení incidentu podle § 10 a § 14, vyhotovení oznámení a závěrečné zprávy podle § 16 odst. 3 zákona (závěrečná zpráva nejpozději do 30 dnů od předložení oznámení) a odhalení útoků, které se projeví se zpožděním. Stanovená doba má být zdůvodněna v bezpečnostní dokumentaci.

#### Srovnání s režimem vyšších povinností

Vyhláška č. 409/2025 Sb. (§ 22) požaduje mj. centralizovaný nástroj pro sběr a uchovávání záznamů, uchovávání záznamů alespoň po dobu 18 měsíců, širší okruh zaznamenávaných údajů (včetně jednoznačné identifikace zařízení původce) a nepřetržitou synchronizaci jednotného času technických aktiv. Vyhláška č. 410/2025 Sb. tyto požadavky nestanoví; z povinnosti zaznamenat datum a čas s časovým pásmem však plyne alespoň potřeba, aby záznamy různých aktiv byly časově porovnatelné.

#### F. Kazuistika

**1. Modelová situace.** Hypotetická povinná osoba I uchovává záznamy událostí na jednotlivých serverech po dobu 7 dnů, aniž by tuto dobu jakkoli zdůvodnila. Útočník získá přístup do sítě a únik dat je zjištěn až po třech týdnech. Záznamy z doby průniku už neexistují, takže I nedokáže určit vstupní bod ani zasažené účty a v oznámení podle § 16 odst. 3 písm. a) zákona nemůže uvést indikátory kompromitace.

**2. Právní otázka.** Splňuje sedmidenní doba uchovávání požadavek § 9 odst. 3 a jaké má její nedostatečnost důsledky?

**3. Použitelné právo.**
- *Komentované ustanovení:* § 9 odst. 1 písm. d), odst. 2 a 3.
- *Související ustanovení vyhlášky:* § 10 písm. b) až f), § 14 odst. 1 písm. b) body 4 až 6.
- *Zákon:* § 14 odst. 2 písm. i), § 15 odst. 2, § 16 odst. 1 a 3, § 59 odst. 2 písm. f) zákona.

**4. Subsumpce.** Odst. 3 ponechává délku uchovávání na povinné osobě, ale vyžaduje, aby byla stanovena „na základě svých bezpečnostních potřeb“. Doba, která neumožňuje vyšetřit útok odhalený se zpožděním, s nímž je třeba rozumně počítat, ani splnit obsahové požadavky hlášení, bezpečnostním potřebám neodpovídá. Navíc chybí zdůvodnění.

**5. Řešení.** Porušení § 9 odst. 3 je obhajitelným závěrem, nikoli však jednoznačným, protože vyhláška nestanoví minimální dobu. Pro Úřad je silnějším argumentem vazba na schopnost plnit § 10 a hlásit incident podle § 16 zákona. Lze doporučit stanovit dobu uchovávání s ohledem na reálnou dobu odhalení incidentů a lhůty pro hlášení a zdůvodnit ji v dokumentaci.

**6. Varianty.** (a) I uchovává záznamy 6 měsíců s doloženým zdůvodněním — § 9 odst. 3 je splněn, i kdyby útok zůstal neodhalen déle. (b) I zaznamenává jen neúspěšná přihlášení, nikoli úspěšná — porušení odst. 2 písm. b) bodu 4, který požaduje zaznamenat úspěšnost i neúspěšnost.

#### G. Protiargumenty a rizika

- *„Dobu si určujeme sami, vyhláška žádnou nestanoví.“* Neutralizace: volnost je vázána na bezpečnostní potřeby a na schopnost plnit navazující povinnosti; neodůvodněná krátká doba je nepřiměřená.
- *„Nepřetržitý dohled si nemůžeme dovolit.“* Neutralizace: odst. 1 písm. d) požaduje nepřetržité poskytování informací a včasné varování, nikoli nepřetržitou lidskou službu.
- *Slabé místo:* absence minimální doby a obecnost pojmu „relevantní provozní události“; obojí jsou výkladové otázky.

#### H. Praktický závěr

§ 9 požaduje perimetrovou ochranu, ochranu před škodlivým kódem, řízení automatického spouštění, včasné varování a záznamy se čtyřmi povinnými údaji; dobu uchovávání určuje povinná osoba, ale musí ji umět zdůvodnit.

**Checklist (advokát / soud / správní orgán / adresát normy):**
- [ ] Je na perimetru kontrola a blokování nežádoucí komunikace?
- [ ] Je ochrana před škodlivým kódem nasazena alespoň na serverech a koncových stanicích a pravidelně aktualizována?
- [ ] Je řízeno automatické spouštění u vyměnitelných médií?
- [ ] Obsahují záznamy čas s časovým pásmem, typ činnosti, aktivum, účet a úspěšnost?
- [ ] Je doba uchovávání stanovena a zdůvodněna?

**Typicky rozhodné důkazy / podklady:** konfigurace firewallu a antimalwarového nástroje, vzorky záznamů, pravidla uchovávání, záznamy o varováních.

### § 10 — Řešení kybernetických bezpečnostních incidentů

> **§ 10 — Řešení kybernetických bezpečnostních incidentů**
>
> Povinná osoba při řešení kybernetických bezpečnostních událostí a kybernetických bezpečnostních incidentů
>
> - a) zajistí, že uživatelé, administrátoři, osoby pověřené kybernetickou bezpečností a další zaměstnanci budou oznamovat neobvyklé chování technických aktiv a podezření na jakékoliv zranitelnosti,
>
> - b) vytvoří metodiku pro posuzování kybernetických bezpečnostních událostí a kybernetických bezpečnostních incidentů, včetně posuzování významnosti dopadu kybernetického bezpečnostního incidentu v souladu s § 14,
>
> - c) zajistí detekci kybernetických bezpečnostních událostí,
>
> - d) zajistí posuzování kybernetických bezpečnostních událostí a kybernetických bezpečnostních incidentů v souladu s metodikou podle písmene b),
>
> - e) zajistí hlášení kybernetického bezpečnostního incidentu s významným dopadem podle § 15 zákona,
>
> - f) zajistí vytvoření závěrečné zprávy o vyřešení kybernetického bezpečnostního incidentu s významným dopadem podle § 16 zákona.

**Výklad:**

#### Postavení a obsah

§ 10 provádí „řešení kybernetických bezpečnostních incidentů“ (§ 14 odst. 2 písm. j) zákona) a patří do nepodmíněného minima podle § 3 odst. 1 písm. b). Je spojnicí mezi vnitřními opatřeními povinné osoby a jejími zákonnými ohlašovacími povinnostmi. Obsahuje šest prvků:

- **oznamovací kultura** (písm. a)) — uživatelé, administrátoři, osoby pověřené kybernetickou bezpečností a další zaměstnanci oznamují neobvyklé chování technických aktiv a podezření na zranitelnosti; souvisí s tématy přílohy č. 3 písm. t) a u);
- **metodika posuzování** událostí a incidentů včetně posuzování významnosti dopadu „v souladu s § 14“ (písm. b)) — povinná osoba si tedy musí předem stanovit únosnou míru újmy a oblasti posouzení podle § 14 odst. 1 a promítnout je do písemné metodiky;
- **detekce** událostí (písm. c)), prováděná prostředky podle § 9;
- **posuzování** událostí a incidentů podle metodiky (písm. d));
- **hlášení** incidentu s významným dopadem „podle § 15 zákona“ (písm. e));
- **závěrečná zpráva** o vyřešení incidentu s významným dopadem „podle § 16 zákona“ (písm. f)).

#### Návaznost na zákonnou ohlašovací povinnost

Povinná osoba hlásí Národnímu CERT incidenty, které se projevily ve stanoveném rozsahu, mají původ v kybernetickém prostoru, mají významný dopad na poskytování regulované služby a nelze u nich ve lhůtě podle § 16 odst. 1 zákona vyloučit úmyslné zavinění (§ 15 odst. 2 zákona). Významnost dopadu je jen jednou ze čtyř kumulativních podmínek; metodika podle písm. b) by proto měla pokrýt všechny.

Lhůty plynou ze zákona: prvotní hlášení bez zbytečného odkladu, nejpozději do 24 hodin po zjištění incidentu (§ 16 odst. 1 zákona); oznámení s prvotním posouzením, dopadem a indikátory kompromitace bez zbytečného odkladu, nejpozději do 72 hodin po zjištění (§ 16 odst. 3 písm. a) zákona); průběžná zpráva na výzvu Úřadu nebo Národního CERT (písm. b)); závěrečná zpráva nejpozději do 30 dnů od předložení oznámení, a trvá-li incident, průběžná zpráva a závěrečná zpráva do 30 dnů od vyřešení (písm. c)). Hlásí se prostřednictvím Portálu Úřadu; nelze-li jej využít, povinná osoba hlásí na adresu elektronické pošty Národního CERT určenou pro příjem hlášení nebo do jeho datové schránky (§ 16 odst. 4 zákona). Obsahové náležitosti a formát hlášení stanoví samostatná vyhláška vydaná podle § 16 odst. 5 zákona; vyhláška č. 410/2025 Sb. je neupravuje.

Písm. e) a f) samy o sobě novou povinnost nezakládají; ukládají zajistit organizační předpoklady (určené osoby, přístupy do Portálu Úřadu, šablony), aby zákonné povinnosti mohly být splněny včas. Nesplnění samotného hlášení je přestupkem podle § 59 odst. 2 písm. h) zákona; nezajištění metodiky a postupů je porušením bezpečnostního opatření (§ 59 odst. 2 písm. f) zákona). Národní CERT podle § 43 odst. 1 písm. c) zákona poskytuje poskytovatelům v režimu nižších povinností metodickou podporu, pomoc a součinnost při zvládání incidentu s významným dopadem.

#### F. Kazuistika

**1. Modelová situace.** U hypotetické povinné osoby J zjistí administrátor v sobotu v 8:00, že část serverů regulované služby je zašifrována a na obrazovkách je výzva k zaplacení výkupného. Metodika posuzování incidentů existuje, ale neobsahuje únosnou míru újmy ani kontakty pro hlášení; přístup do Portálu Úřadu má jen pověřená osoba, která je na dovolené. Prvotní hlášení je Národnímu CERT odesláno v pondělí ve 13:00.

**2. Právní otázka.** Splnila J povinnosti podle § 10 vyhlášky a zákonnou lhůtu pro prvotní hlášení?

**3. Použitelné právo.**
- *Komentované ustanovení:* § 10 písm. b), d) a e).
- *Související ustanovení vyhlášky:* § 14 odst. 1 a 2, § 9 odst. 1 písm. d).
- *Zákon:* § 15 odst. 2 a 3, § 16 odst. 1, 3 a 4, § 59 odst. 2 písm. f) a h) zákona.

**4. Subsumpce.** Incident se projevil ve stanoveném rozsahu, má původ v kybernetickém prostoru a úmyslné zavinění vyloučit nelze (výzva k výkupnému). Výpadek regulované služby je provozním dopadem podle § 14 odst. 1 písm. b) bodu 1; i bez stanovené únosné míry újmy lze významný dopad dovodit přímo z § 15 odst. 3 zákona (závažné provozní narušení). Lhůta 24 hodin od zjištění uplynula v neděli v 8:00; hlášení v pondělí ve 13:00 je opožděné. Metodika bez prvků podle § 14 odst. 1 nesplňuje § 10 písm. b); závislost na jediné osobě s přístupem do Portálu nesplňuje § 10 písm. e).

**5. Řešení.** J porušila § 16 odst. 1 zákona (přestupek podle § 59 odst. 2 písm. h)) a § 10 písm. b) a e) vyhlášky (přestupek podle § 59 odst. 2 písm. f)). Dále musí do 72 hodin od zjištění předložit oznámení a do 30 dnů od něj závěrečnou zprávu. Náprava: doplnit metodiku o únosnou míru újmy a oblasti podle § 14, určit zastupitelnost a zajistit přístupy pro hlášení.

**6. Varianty.** (a) Portál Úřadu je nedostupný — J může hlásit e-mailem na adresu Národního CERT nebo do jeho datové schránky (§ 16 odst. 4 zákona). (b) Zašifrován je jen testovací server mimo stanovený rozsah — ohlašovací povinnost podle § 15 odst. 2 zákona nevzniká; dobrovolné hlášení je možné (§ 15 odst. 5 zákona).

#### G. Protiargumenty a rizika

- *„Bez stanovené únosné míry újmy jsme nemohli významnost posoudit.“* Neutralizace: absence vlastní metodiky je sama porušením § 10 písm. b) a nebrání aplikaci zákonné definice v § 15 odst. 3 zákona.
- *„Lhůta běží až od potvrzení, že jde o incident.“* Neutralizace: zákon váže lhůtu na „zjištění kybernetického bezpečnostního incidentu“; odkládání posouzení ji neprodlužuje.
- *Slabé místo:* okamžik „zjištění“ incidentu může být sporný (podezření × potvrzení); jde o výkladovou otázku, kterou lze zmírnit jasným vymezením v metodice.

#### H. Praktický závěr

§ 10 ukládá vybudovat proces od oznámení podezření přes posouzení podle metodiky (včetně § 14) až po včasné hlášení a závěrečnou zprávu podle § 15 a 16 zákona.

**Checklist (advokát / soud / správní orgán / adresát normy):**
- [ ] Jsou zaměstnanci poučeni o oznamování neobvyklého chování a zranitelností?
- [ ] Obsahuje metodika únosnou míru újmy, oblasti podle § 14 odst. 1 písm. b) a ostatní podmínky § 15 odst. 2 zákona?
- [ ] Je zajištěna zastupitelnost a přístup do Portálu Úřadu i náhradní cesty hlášení?
- [ ] Je zdokumentován čas zjištění incidentu a odeslání hlášení?
- [ ] Byla včas předložena oznámení a závěrečná zpráva?

**Typicky rozhodné důkazy / podklady:** metodika posuzování incidentů, záznamy z detekčních nástrojů, časová osa incidentu, potvrzení o odeslání hlášení, závěrečná zpráva.

### § 11 — Bezpečnost komunikačních sítí

> **§ 11 — Bezpečnost komunikačních sítí**
>
> Povinná osoba pro ochranu bezpečnosti komunikační sítě, a to zejména jejího síťového perimetru,
>
> - a) zajistí segmentaci komunikační sítě, včetně oddělení provozního a zálohovacího prostředí,
>
> - b) omezí odchozí a příchozí komunikaci na perimetru komunikační sítě na dobu nezbytně nutnou pro řádné zajištění poskytování regulované služby,
>
> - c) užívá aktuálně odolné a bezpečné komunikační protokoly,
>
> - d) v případě užití vzdáleného připojení do interní komunikační sítě nebo vzdálené správy technických aktiv regulované služby
>
> - 1. omezí tato připojení na nezbytně nutná,
>
> - 2. zavede bezpečnostní opatření, která zajistí důvěrnost a integritu těchto vzdálených připojení a vzdálené správy, a
>
> - 3. má přehled o uživatelích a administrátorech, kteří tato vzdálená připojení nebo vzdálenou správu užívají.

**Výklad:**

§ 11 provádí „bezpečnost komunikačních sítí“ (§ 14 odst. 2 písm. k) zákona) se zvláštním důrazem na síťový perimetr. Požadavky jsou čtyři:

- **segmentace sítě** včetně oddělení provozního a zálohovacího prostředí (písm. a)); míru segmentace vyhláška nestanoví, výslovně však vyžaduje, aby zálohy nebyly ve stejném prostředí jako provoz (vazba na § 6 písm. c));
- **omezení odchozí a příchozí komunikace na perimetru** (písm. b)). Text mluví o omezení „na dobu nezbytně nutnou pro řádné zajištění poskytování regulované služby“. Časové vyjádření („na dobu“) nezapadá zcela přesně do kontextu, který spíše odpovídá omezení rozsahu povolené komunikace; výkladem lze dovodit, že komunikace má být povolena jen v rozsahu a po dobu, kterou poskytování služby vyžaduje (např. dočasně otevřená pravidla se po skončení potřeby uzavřou). Přesný význam je výkladovou otázkou;
- **aktuálně odolné a bezpečné komunikační protokoly** (písm. c)); vyhláška protokoly nevyjmenovává a obsah pojmu „aktuálně odolný“ se mění v čase; vodítkem jsou doporučení Úřadu, na která výslovně odkazuje § 13 odst. 1 písm. c) pro kryptografické algoritmy;
- **vzdálené připojení a vzdálená správa** (písm. d)) — omezení na nezbytně nutná připojení, opatření zajišťující důvěrnost a integritu a přehled o uživatelích a administrátorech, kteří vzdálený přístup používají.

Požadavky se vztahují k ochraně komunikační sítě, kterou povinná osoba využívá pro regulovanou službu ve stanoveném rozsahu. Vzdálená správa dodavatelem spadá pod písm. d) i pod smluvní požadavky přílohy č. 2. Téma vzdáleného připojení je i v příloze č. 3 písm. n).

#### F. Kazuistika

**1. Modelová situace.** Hypotetická povinná osoba K má jednu plochou síť, v níž jsou servery regulované služby, kancelářské stanice i zálohovací úložiště. Dodavatel IT služeb se ke K připojuje přes službu vzdálené plochy zpřístupněnou přímo z internetu bez šifrovaného tunelu; seznam osob dodavatele, které přístup používají, K nevede.

**2. Právní otázka.** Splňuje K požadavky § 11?

**3. Použitelné právo.**
- *Komentované ustanovení:* § 11 písm. a), b) a d).
- *Související ustanovení vyhlášky:* § 6 písm. c), § 7 odst. 1 písm. a) a f), § 8 odst. 2, příloha č. 2.
- *Zákon:* § 14 odst. 2 písm. k), § 59 odst. 2 písm. f) zákona.

**4. Subsumpce.** Chybí segmentace a oddělení zálohovacího prostředí (písm. a)). Zpřístupnění vzdálené plochy z internetu bez omezení zdrojů není omezením komunikace na nezbytně nutnou (písm. b)) a bez šifrovaného tunelu nejsou zajištěny důvěrnost a integrita (písm. d) bod 2). Chybí přehled uživatelů vzdáleného přístupu (písm. d) bod 3).

**5. Řešení.** K porušuje § 11 písm. a), b) a d). Náprava: oddělit segmenty (provoz, kancelář, zálohy), zrušit přímé zpřístupnění vzdálené plochy, zavést zabezpečený vzdálený přístup s vícefaktorovou autentizací (§ 8 odst. 2), vést seznam osob dodavatele a smluvně upravit podmínky přístupu.

**6. Varianty.** (a) Vzdálený přístup je zřízen přes šifrovaný tunel s jmennými účty, ale zůstává trvale otevřen i mimo potřebu servisu — sporné z hlediska písm. b) a d) bodu 1. (b) Síť je segmentována, zálohy jsou však ve stejném segmentu jako servery — porušení písm. a).

#### G. Protiargumenty a rizika

- *„Malá organizace segmentaci nepotřebuje.“* Neutralizace: oddělení provozního a zálohovacího prostředí je výslovným požadavkem, nikoli věcí přiměřenosti.
- *Slabé místo:* časová formulace písm. b) a dynamický pojem „aktuálně odolné“ protokoly; jde o výkladové otázky.

#### H. Praktický závěr

§ 11 vyžaduje segmentaci s oddělenými zálohami, minimalizaci komunikace na perimetru, bezpečné protokoly a řízený, zabezpečený a evidovaný vzdálený přístup.

**Checklist (advokát / soud / správní orgán / adresát normy):**
- [ ] Je síť segmentována a zálohovací prostředí odděleno od provozního?
- [ ] Jsou pravidla na perimetru omezena na nezbytnou komunikaci a revidována?
- [ ] Používají se bezpečné komunikační protokoly?
- [ ] Je vzdálený přístup omezen, zabezpečen a je veden přehled jeho uživatelů?

**Typicky rozhodné důkazy / podklady:** schéma sítě, pravidla firewallu, seznam vzdálených přístupů a jejich uživatelů, konfigurace VPN.

### § 12 — Aplikační bezpečnost

> **§ 12 — Aplikační bezpečnost**
>
> Povinná osoba při zajišťování aplikační bezpečnosti regulované služby
>
> - a) zajistí bezodkladné aplikování schválených bezpečnostních aktualizací vydaných pro technická aktiva,
>
> - b) u technických aktiv, která již nejsou výrobcem, dodavatelem nebo jinou osobou podporována
>
> - 1. vede jejich evidenci,
>
> - 2. zavede bezpečnostní opatření, která zaručí obdobnou nebo vyšší úroveň bezpečnosti, a
>
> - 3. omezí jejich komunikaci v komunikační síti na nezbytně nutnou,
>
> - c) provádí pravidelné skenování zranitelností relevantních technických aktiv a aplikuje přiměřená bezpečnostní opatření na základě zjištěných výsledků.

**Výklad:**

§ 12 provádí „aplikační bezpečnost“ (§ 14 odst. 2 písm. l) zákona) a dopadá na technická aktiva regulované služby. Obsahuje tři povinnosti:

- **Bezodkladné aplikování schválených bezpečnostních aktualizací** (písm. a)). Kdo aktualizace „schvaluje“, text neuvádí. Rozumný je výklad, že jde o aktualizace vydané výrobcem nebo dodavatelem a schválené ve vnitřním procesu povinné osoby (otestování kompatibility, řízení změn). Schvalovací proces však nesmí sloužit k odkládání; slovo „bezodkladné“ se vztahuje k celému postupu. Rozsah „vnitřního schválení“ je výkladovou otázkou.
- **Technická aktiva bez podpory** výrobce, dodavatele nebo jiné osoby (písm. b)). Povinná osoba je eviduje, zavede kompenzační opatření, která „zaručí obdobnou nebo vyšší úroveň bezpečnosti“, a omezí jejich komunikaci v síti na nezbytně nutnou. Provoz nepodporovaných aktiv tedy vyhláška nezakazuje, váže jej však na přísné podmínky. Zda lze kompenzačními opatřeními skutečně dosáhnout „obdobné nebo vyšší“ úrovně, je otázkou odborného posouzení, které by mělo být zdokumentováno.
- **Pravidelné skenování zranitelností** relevantních technických aktiv a přijetí přiměřených opatření podle výsledků (písm. c)). Interval a rozsah skenování vyhláška nestanoví; slovo „relevantních“ umožňuje zaměřit skenování na aktiva podstatná pro regulovanou službu, zejména na aktiva dostupná z internetu.

Ustanovení souvisí s § 3 odst. 6 (bezpečnostní požadavky při akvizici a údržbě, např. požadavek na délku podpory), s přílohou č. 2 písm. g) a n) (licence a bezpečný vývoj) a s tématem aktualizace software v příloze č. 3 písm. e). Věcně odpovídá čl. 21 odst. 2 písm. e) směrnice NIS 2 (zabezpečení akvizice, vývoje a údržby včetně řešení a zveřejňování zranitelností).

#### F. Kazuistika

**1. Modelová situace.** Hypotetická povinná osoba L provozuje řídicí aplikaci regulované služby na serveru s operačním systémem, jehož podporu výrobce ukončil; aplikaci nelze přenést na novější systém. Server je dostupný z celé interní sítě a jeho existence není nikde evidována jako nepodporované aktivum. Skenování zranitelností L neprovádí.

**2. Právní otázka.** Je provoz nepodporovaného serveru v souladu s § 12?

**3. Použitelné právo.**
- *Komentované ustanovení:* § 12 písm. b) a c).
- *Související ustanovení vyhlášky:* § 3 odst. 2 písm. a), § 3 odst. 6, § 11 písm. a) a b).
- *Zákon:* § 14 odst. 2 písm. l), § 59 odst. 2 písm. f) zákona.

**4. Subsumpce.** Provoz nepodporovaného aktiva je přípustný, chybí však evidence (písm. b) bod 1), kompenzační opatření (bod 2) i omezení komunikace (bod 3). Neprovádění skenování porušuje písm. c).

**5. Řešení.** L porušuje § 12 písm. b) a c). Náprava: zapsat server do evidence nepodporovaných aktiv, izolovat jej do samostatného segmentu s povolenou komunikací jen na nezbytné systémy (§ 11), zavést kompenzační opatření (např. omezení přístupu, zvýšené zaznamenávání) a plán náhrady zachytit v přehledu bezpečnostních opatření.

**6. Varianty.** (a) Výrobce vydá kritickou aktualizaci a L ji nasadí až po třech měsících kvůli plánovanému „servisnímu oknu“ — sporné z hlediska bezodkladnosti podle písm. a); obhajitelné jen při doloženém riziku nekompatibility a dočasném kompenzačním opatření. (b) Server je zcela odpojen od sítě — povinnost omezit komunikaci je splněna, evidence však zůstává nutná.

#### G. Protiargumenty a rizika

- *„Aktualizace jsme zatím neschválili.“* Neutralizace: schvalovací proces musí probíhat bezodkladně; nečinnost nelze vydávat za neschválení.
- *Slabé místo:* neurčitost výrazů „schválených“, „obdobnou nebo vyšší úroveň“ a „pravidelné“; jde o výkladové otázky.

#### H. Praktický závěr

§ 12 vyžaduje řízené a rychlé záplatování, zvláštní režim pro nepodporovaná aktiva (evidence, kompenzace, izolace) a pravidelné skenování zranitelností.

**Checklist (advokát / soud / správní orgán / adresát normy):**
- [ ] Existuje proces schvalování a nasazování bezpečnostních aktualizací s doložitelnými časy?
- [ ] Jsou nepodporovaná aktiva evidována, izolována a chráněna kompenzačními opatřeními?
- [ ] Probíhá pravidelné skenování zranitelností a jsou řešeny jeho výsledky?

**Typicky rozhodné důkazy / podklady:** záznamy o nasazení aktualizací, evidence nepodporovaných aktiv, výsledky skenů a plán jejich řešení.

### § 13 — Kryptografické algoritmy

> **§ 13 — Kryptografické algoritmy**
>
> (1) Povinná osoba při zajištění bezpečnosti technických aktiv a jejich komunikace
>
> - a) používá aktuálně odolné kryptografické algoritmy,
>
> - b) prosazuje bezpečné nakládání s kryptografickými algoritmy a
>
> - c) zohledňuje doporučení a metodiky v oblasti kryptografických algoritmů vydané Národním úřadem pro kybernetickou a informační bezpečnost.
>
> (2) Povinná osoba zajišťuje bezpečnou
>
> - a) hlasovou, audiovizuální a textovou komunikaci, a to včetně e-mailové komunikace, a
>
> - b) nouzovou komunikaci v rámci organizace.

**Výklad:**

#### Kryptografie (odst. 1)

§ 13 provádí opatření „kryptografické algoritmy“ (§ 14 odst. 2 písm. m) zákona). Povinná osoba při zajištění bezpečnosti technických aktiv a jejich komunikace používá „aktuálně odolné“ kryptografické algoritmy (písm. a)), prosazuje bezpečné nakládání s nimi (písm. b)), které zahrnuje zejména správu klíčů a certifikátů, a zohledňuje doporučení a metodiky v oblasti kryptografických algoritmů vydané Úřadem (písm. c)).

Vyhláška konkrétní algoritmy ani délky klíčů nestanoví a obsah pojmu „aktuálně odolné“ ponechává na vývoji poznání. Doporučení a metodiky Úřadu nejsou právními předpisy; povinnost je „zohledňovat“, nikoli bezvýhradně dodržovat. Odchylka od nich proto sama o sobě porušením není, povinná osoba ji však musí umět odborně zdůvodnit. Dynamický odkaz na mimoprávní dokumenty je z hlediska právní jistoty výkladovou otázkou; jeho dopad zmírňuje právě formulace „zohledňuje“. Obsah těchto doporučení není v místních zdrojích k dispozici a komentář jej nerozvádí.

#### Bezpečná komunikace (odst. 2)

Povinná osoba zajišťuje bezpečnou hlasovou, audiovizuální a textovou komunikaci včetně e-mailové (písm. a)) a nouzovou komunikaci v rámci organizace (písm. b)). Požadavek věcně odpovídá čl. 21 odst. 2 písm. j) směrnice NIS 2, kde je však doplněn výhradou „where appropriate“; vyhláška tuto výhradu přímo neobsahuje, přiměřenost se však uplatní přes § 3 odst. 1 písm. a). Nouzová komunikace musí fungovat i při výpadku běžných kanálů, typicky při incidentu zasahujícím e-mail nebo telefonii; souvisí s § 6 písm. b) (odpovědné osoby) a s § 10.

#### F. Kazuistika

**1. Modelová situace.** Hypotetická povinná osoba M posílá dodavateli přístupové údaje k serverům běžným e-mailem bez šifrování obsahu. Při ransomwarovém útoku vypadne poštovní server i interní telefonie a krizový tým se nemůže svolat, protože jiný komunikační kanál ani seznam kontaktů mimo zasažené systémy neexistuje.

**2. Právní otázka.** Porušila M § 13 odst. 1 a 2?

**3. Použitelné právo.**
- *Komentované ustanovení:* § 13 odst. 1 písm. b), odst. 2 písm. a) a b).
- *Související ustanovení vyhlášky:* § 6 písm. b), § 8 odst. 1 písm. c) a odst. 5 písm. a), § 10.
- *Zákon:* § 14 odst. 2 písm. m), § 59 odst. 2 písm. f) zákona.

**4. Subsumpce.** Přenos autentizačních údajů nezabezpečeným e-mailem odporuje bezpečnému nakládání a bezpečné textové komunikaci (odst. 1 písm. b), odst. 2 písm. a)) i požadavku na odolnost přenášených autentizačních údajů (§ 8 odst. 1 písm. c)) a důvěrnost výchozích údajů (§ 8 odst. 5 písm. a)). Absence záložního kanálu znamená, že nouzová komunikace zajištěna není (odst. 2 písm. b)).

**5. Řešení.** M porušila § 13 odst. 2 písm. a) a b) a souvisící požadavky § 8. Náprava: zavést šifrovaný kanál pro předávání citlivých údajů, určit nezávislý nouzový kanál (např. oddělenou komunikační platformu nebo mobilní telefony se seznamem kontaktů mimo zasaženou infrastrukturu) a začlenit jej do postupů obnovy.

**6. Varianty.** (a) M používá šifrování přenosu mezi poštovními servery, nikoli však šifrování obsahu — přiměřenost záleží na citlivosti informací; u přístupových údajů je to sporné. (b) M zvolí algoritmus, který Úřad v doporučeních již nepovažuje za vhodný — povinnost „zohlednit“ doporučení nesplní bez odborného zdůvodnění.

#### G. Protiargumenty a rizika

- *„Doporučení Úřadu nejsou závazná.“* Neutralizace: povinnost je zohlednit je; odchylku je třeba zdůvodnit.
- *Slabé místo:* proměnlivost pojmu „aktuálně odolné“ a chybějící výčet algoritmů; jde o výkladové otázky.

#### H. Praktický závěr

§ 13 vyžaduje aktuálně odolnou kryptografii se zohledněním doporučení Úřadu, bezpečnou komunikaci všech druhů a funkční nouzovou komunikaci nezávislou na běžné infrastruktuře.

**Checklist (advokát / soud / správní orgán / adresát normy):**
- [ ] Jsou použité algoritmy a protokoly porovnány s doporučeními Úřadu a odchylky zdůvodněny?
- [ ] Je zavedena správa klíčů a certifikátů?
- [ ] Je zabezpečena e-mailová, hlasová a audiovizuální komunikace?
- [ ] Existuje nouzový komunikační kanál a je otestován?

**Typicky rozhodné důkazy / podklady:** přehled použitých algoritmů a protokolů, politika správy klíčů, nastavení poštovních a komunikačních systémů, plán nouzové komunikace.

**ČÁST TŘETÍ**

**STANOVENÍ VÝZNAMNOSTI DOPADU KYBERNETICKÉHO BEZPEČNOSTNÍHO INCIDENTU**

### § 14

> **§ 14**
>
> (1) Povinná osoba pro potřeby vyhodnocení významnosti dopadu kybernetického bezpečnostního incidentu na poskytování regulované služby stanoví
>
> - a) únosnou míru újmy způsobené kybernetickým bezpečnostním incidentem, v jehož důsledku ještě není ohrožen život nebo zdraví osob nebo schopnost povinné osoby dostát svým závazkům,
>
> - b) oblasti pro posouzení významnosti dopadu kybernetických bezpečnostních incidentů zohledňující zejména
>
> - 1. provozní dopad kybernetického bezpečnostního incidentu na povinnou osobu a její schopnost poskytovat regulovanou službu,
>
> - 2. množství uživatelů regulované služby a jiných orgánů a osob zasažených kybernetickým bezpečnostním incidentem,
>
> - 3. časové, lidské a technické zdroje, které jsou potřebné k obnově poskytování zasažené regulované služby,
>
> - 4. typ a umístění aktiv dotčených kybernetickým bezpečnostním incidentem,
>
> - 5. citlivost informací a dat zasažených kybernetickým bezpečnostním incidentem a újmu, jakou může narušení bezpečnosti těchto informací a dat způsobit povinné osobě nebo jinému orgánu nebo osobě, a
>
> - 6. přímou příčinu kybernetického bezpečnostního incidentu, je-li povinné osobě známo, zda se jedná o lidskou chybu, technickou závadu nebo úmyslné jednání.
>
> (2) Dopad kybernetického bezpečnostního incidentu na poskytování regulované služby je považován za významný, pokud
>
> - a) přesáhne povinnou osobou stanovenou únosnou míru újmy způsobenou kybernetickým bezpečnostním incidentem podle odstavce 1 písm. a) a současně
>
> - b) je oblast pro posouzení významnosti dopadu podle odstavce 1 písm. b) posouzena jako významná.

**Výklad:**

#### Zmocnění a vztah k zákonné definici

§ 14 (bez vlastní rubriky; jeho předmět vyjadřuje nadpis části třetí) provádí § 15 odst. 3 větu druhou zákona. Zákon sám v § 15 odst. 3 větě první definuje, že významný dopad na poskytování regulované služby má incident, „který poskytovateli regulované služby způsobil nebo může způsobit závažné provozní narušení služeb nebo finanční ztráty nebo způsobil nebo může způsobit jiným osobám značnou újmu“. Definice věcně odpovídá čl. 23 odst. 3 směrnice NIS 2. Vyhláška smí stanovit jen „způsob vyhodnocení“; zákonnou definici nemůže zužovat ani rozšiřovat. Metodika podle § 14 je proto nástrojem k aplikaci zákonné definice, nikoli jejím nahrazením.

Vyhláška č. 409/2025 Sb. obdobné ustanovení nemá, protože poskytovatel v režimu vyšších povinností hlásí incidenty podle § 15 odst. 1 zákona bez podmínky významného dopadu. U služeb podle § 18 odst. 1 zákona (s výjimkou služeb vytvářejících důvěru) stanoví způsob určení významnosti prováděcí předpis Komise (§ 18 odst. 2 zákona); nařízení (EU) 2024/2690 vymezuje významné incidenty v čl. 3.

#### Co si povinná osoba stanoví předem (odst. 1)

**Únosná míra újmy (písm. a))** je míra újmy způsobené incidentem, při níž „ještě není ohrožen život nebo zdraví osob nebo schopnost povinné osoby dostát svým závazkům“. Definice vymezuje horní hranici: únosnou míru nelze stanovit tak vysoko, aby zahrnovala ohrožení života, zdraví nebo schopnosti plnit závazky. Pod touto hranicí má povinná osoba prostor pro vlastní kalibraci podle povahy služby, např. délkou výpadku, počtem zasažených uživatelů, výší finanční ztráty nebo kvalitativními stupni. Stanovení únosné míry je současně povinnou součástí metodiky podle § 10 písm. b).

**Oblasti pro posouzení (písm. b))** musí zohledňovat „zejména“ (demonstrativně) šest oblastí:

1. provozní dopad na povinnou osobu a její schopnost poskytovat regulovanou službu;
2. množství zasažených uživatelů regulované služby a jiných orgánů a osob (jde o příjemce služby ve smyslu zákona, nikoli o „uživatele“ aktiv podle § 2 písm. a) vyhlášky);
3. časové, lidské a technické zdroje potřebné k obnově služby;
4. typ a umístění dotčených aktiv;
5. citlivost zasažených informací a dat a újmu, kterou může narušení jejich bezpečnosti způsobit povinné osobě nebo jiným;
6. přímou příčinu incidentu, je-li známa (lidská chyba, technická závada nebo úmyslné jednání).

Pro každou oblast musí metodika určit, kdy je „posouzena jako významná“; jinak nelze odst. 2 aplikovat.

#### Pravidlo významnosti (odst. 2)

Dopad je významný, jsou-li splněny dvě podmínky kumulativně: přesažení únosné míry újmy (písm. a)) „a současně“ posouzení oblasti jako významné (písm. b)). Jednotné číslo „oblast“ vede k výkladu, že postačí, je-li jako významná posouzena alespoň jedna z oblastí; opačný výklad (všechny oblasti) by byl v rozporu se zákonnou definicí, která stačí naplnit jedinou alternativou. Přesný vztah obou podmínek je však výkladovou otázkou.

Zákon zahrnuje i incidenty, které dopad „mohou způsobit“, kdežto odst. 2 písm. a) mluví o tom, že incident únosnou míru „přesáhne“. Výklad souladný se zákonem i se směrnicí NIS 2 („capable of causing“) vyžaduje posuzovat i očekávaný vývoj incidentu, nikoli jen dosavadní škody. Přiměřená prognóza je nutná i proto, že prvotní hlášení musí být podáno do 24 hodin od zjištění (§ 16 odst. 1 zákona), často dříve, než je skutečný rozsah újmy znám.

#### Meze vlastní kalibrace

Únosnou míru újmy si povinná osoba stanoví sama, nemůže ji však nastavit tak, aby se vyhnula hlášení incidentů, které zákonnou definici zjevně naplňují. Metodiku s nepřiměřeně vysokými prahy může Úřad posoudit při kontrole jako nesplnění § 10 písm. b) a § 14. Rozhodující pro vznik ohlašovací povinnosti zůstává § 15 odst. 2 a 3 zákona. Pokud by aplikace vyhlášky vedla k jinému výsledku než zákon, správní orgán i soud musí vyjít ze zákona (čl. 95 odst. 1 Ústavy).

#### F. Kazuistika

**1. Modelová situace.** Hypotetická povinná osoba N poskytuje regulovanou službu prostřednictvím zákaznického portálu. Metodika stanoví únosnou míru újmy jako „nedostupnost portálu nejvýše 8 hodin nebo nedostupnost pro nejvýše 10 % uživatelů regulované služby“ a za významnou považuje oblast podle § 14 odst. 1 písm. b) bodu 2, je-li zasaženo více než 10 % uživatelů. V úterý v 9:00 zjistí N přetěžovací útok, kvůli němuž se 3 hodiny nemůže přihlásit asi 30 % uživatelů. Data únikem ohrožena nejsou.

**2. Právní otázka.** Má incident významný dopad podle § 14 odst. 2 a vzniká povinnost hlásit jej Národnímu CERT podle § 15 odst. 2 zákona?

**3. Použitelné právo.**
- *Komentované ustanovení:* § 14 odst. 1 písm. a), b) body 1, 2 a 6, odst. 2.
- *Související ustanovení vyhlášky:* § 10 písm. b), d) a e).
- *Zákon:* § 15 odst. 2 a 3, § 16 odst. 1, 3 a 4 zákona.
- *Související předpisy:* čl. 23 odst. 3 směrnice NIS 2.

**4. Subsumpce.** Délkou výpadku (3 hodiny) únosná míra překročena není, podílem zasažených uživatelů (30 % > 10 %) ano; podle znění metodiky („nebo“) to k překročení stačí. Oblast podle bodu 2 je podle metodiky významná. Obě podmínky § 14 odst. 2 jsou splněny. Útok je úmyslným jednáním (bod 6), úmyslné zavinění tedy vyloučit nelze; incident se projevil ve stanoveném rozsahu a má původ v kybernetickém prostoru.

**5. Řešení.** Jde o incident s významným dopadem, který N musí ohlásit Národnímu CERT do 24 hodin od zjištění, tj. do středy 9:00 (§ 16 odst. 1 zákona). Do 72 hodin od zjištění předloží oznámení s prvotním posouzením, dopadem a případnými indikátory kompromitace (§ 16 odst. 3 písm. a) zákona) a do 30 dnů od oznámení závěrečnou zprávu (písm. c)). Hlásí se přes Portál Úřadu (§ 16 odst. 4 zákona).

**6. Varianty.** (a) Zasaženo je jen 5 % uživatelů po dobu 2 hodin — únosná míra není překročena, ohlašovací povinnost nevzniká; dobrovolné hlášení je možné (§ 15 odst. 5 zákona). Nevylučuje-li však zákonná definice závažné provozní narušení, je třeba ověřit, zda není metodika kalibrována příliš vysoko. (b) Výpadek je způsoben chybnou aktualizací dodavatele (technická závada) a úmyslné zavinění je do 24 hodin vyloučeno — i při významném dopadu podmínka § 15 odst. 2 zákona naplněna není.

#### G. Protiargumenty a rizika

- *„Incident trval jen 3 hodiny, to je pod naším limitem.“* Neutralizace: metodika stanovila alternativní kritéria; rozhoduje kterékoli z nich.
- *„Významnost jsme posoudili až po skončení incidentu.“* Neutralizace: lhůta běží od zjištění incidentu; posouzení musí zohlednit i potenciální dopad.
- *„Únosnou míru si stanovujeme sami, Úřad do ní nemůže zasahovat.“* Neutralizace: stanovení je vázáno horní hranicí podle odst. 1 písm. a) a zákonnou definicí v § 15 odst. 3 zákona.
- *Slabé místo:* nejistota, zda postačí jedna významná oblast, a vztah aktuálního a potenciálního dopadu; jde o výkladové otázky. V pochybnostech je bezpečnější incident ohlásit.

#### H. Praktický závěr

§ 14 vyžaduje, aby povinná osoba předem stanovila únosnou míru újmy a kritéria významnosti alespoň v šesti oblastech; dopad je významný při kumulativním splnění obou podmínek odst. 2. Metodika slouží k aplikaci zákonné definice a nesmí ji obcházet.

**Checklist (advokát / soud / správní orgán / adresát normy):**
- [ ] Je únosná míra újmy stanovena a nepřesahuje hranici ohrožení života, zdraví nebo schopnosti plnit závazky?
- [ ] Pokrývá metodika všech šest oblastí a určuje, kdy je každá oblast významná?
- [ ] Posuzuje metodika i potenciální dopad?
- [ ] Je posouzení provedeno a zdokumentováno do 24 hodin od zjištění?
- [ ] Jsou ověřeny i ostatní podmínky § 15 odst. 2 zákona (stanovený rozsah, kybernetický původ, úmysl)?

**Typicky rozhodné důkazy / podklady:** metodika posuzování, záznam o posouzení incidentu s časem, data o dostupnosti služby a počtu zasažených uživatelů, analýza příčiny incidentu.

**ČÁST ČTVRTÁ**

**ÚČINNOST**

### § 15 — Účinnost

> **§ 15 — Účinnost**
>
> Tato vyhláška nabývá účinnosti dnem 1. listopadu 2025.

**Výklad:**

#### Účinnost a časová působnost

Vyhláška nabyla účinnosti dnem 1. listopadu 2025, tedy ke stejnému dni, od kterého je účinná místní konsolidace zákona č. 264/2025 Sb. Místní znění neuvádí konec účinnosti a novelu vyhlášky se v místní sbírce nepodařilo dohledat; pozdější změny, které v místní sbírce nejsou, nelze vyloučit.

Účinnost vyhlášky neznamená, že od 1. 11. 2025 musí povinné osoby plnit všechny její požadavky. Povinnost zavádět a provádět bezpečnostní opatření a hlásit incidenty vzniká pro každou regulovanou službu nejpozději do 1 roku ode dne doručení rozhodnutí o registraci (§ 13 odst. 4 a § 15 odst. 4 zákona).

#### Přechodný režim

Vyhláška vlastní přechodné ustanovení nemá. Vyhláška č. 409/2025 Sb. naproti tomu v § 28 stanoví, že dosavadní povinné osoby podle zákona č. 181/2014 Sb. do uplynutí lhůt podle nového zákona zavádějí a provádějí opatření podle vyhlášky č. 82/2018 Sb. ve znění účinném před 1. 11. 2025. Pro režim nižších povinností je přechodný režim upraven přímo v § 71 odst. 1 písm. b) zákona: dosavadní povinné osoby, jejichž služby splňují podmínky registrace podle § 4 odst. 1 zákona, plní do uplynutí lhůt podle nového zákona povinnosti podle zákona č. 181/2014 Sb. v rozsahu povinností uložených poskytovatelům v režimu nižších povinností; způsob hlášení incidentů se však řídí novým zákonem již ode dne doručení rozhodnutí o registraci. Zákon č. 181/2014 Sb. byl zrušen § 72 bodem 1 zákona č. 264/2025 Sb. a vyhláška č. 82/2018 Sb. byla zrušena § 72 bodem 9 zákona č. 264/2025 Sb.

#### Změna režimu

Poskytovatel musí hlásit Úřadu změny regulované služby, které mohou vést ke změně režimu, nejpozději do 60 dnů ode dne změny (§ 9 odst. 1 zákona). Při změně z režimu nižších na režim vyšších povinností plynou nové lhůty pro zahájení plnění povinností podle § 11 odst. 1, § 13 odst. 4 a § 15 odst. 4 zákona (§ 9 odst. 2 zákona). Co platí v mezidobí, zákon výslovně neříká. S ohledem na účel úpravy lze dovodit, že povinná osoba do uplynutí nových lhůt pokračuje alespoň v plnění vyhlášky č. 410/2025 Sb.; jde o výkladovou otázku.

#### F. Kazuistika

**1. Modelová situace.** Hypotetická povinná osoba O plní od roku 2026 vyhlášku č. 410/2025 Sb. V roce 2027 se výrazně rozšíří počet uživatelů její regulované služby a O zvažuje, zda tím může dojít ke změně režimu. Úřad na základě hlášení rozhodne, že O je v režimu vyšších povinností.

**2. Právní otázka.** Jaké povinnosti má O při změně režimu a podle které vyhlášky postupuje v mezidobí?

**3. Použitelné právo.**
- *Komentované ustanovení:* § 15 (účinnost) ve spojení s § 1 (vymezení povinné osoby).
- *Zákon:* § 8 odst. 1 a 2, § 9 odst. 1 a 2, § 13 odst. 4, § 15 odst. 1, 2 a 4, § 59 odst. 2 písm. a) zákona.
- *Související předpisy:* vyhláška č. 408/2025 Sb.; vyhláška č. 409/2025 Sb.

**4. Subsumpce.** Změna služby, která může vést ke změně režimu, musí být hlášena do 60 dnů (§ 9 odst. 1 zákona); její neohlášení je přestupkem podle § 59 odst. 2 písm. a) zákona. Po zařazení do režimu vyšších povinností plynou nové lhůty pro bezpečnostní opatření a hlášení incidentů.

**5. Řešení.** O změnu včas ohlásí, po rozhodnutí připraví zavedení vyhlášky č. 409/2025 Sb. (systém řízení bezpečnosti informací, řízení rizik, bezpečnostní role aj.) a do uplynutí nových lhůt pokračuje v opatřeních podle vyhlášky č. 410/2025 Sb. včetně hlášení významných incidentů Národnímu CERT. Přehled bezpečnostních opatření podle přílohy č. 1 může posloužit jako výchozí analýza mezer.

**6. Varianty.** (a) Služba se naopak zúží a O přejde do režimu nižších povinností — zákon nové lhůty pro tento směr v § 9 odst. 2 nestanoví; lze dovodit, že vyhláška č. 410/2025 Sb. se uplatní od změny režimu, a mírnější požadavky tedy nastupují bez odkladu. Přesné časové hranice jsou výkladovou otázkou. (b) Služba přestane splňovat podmínky registrace — Úřad rozhodne o zrušení registrace (§ 10 zákona) a povinnosti podle vyhlášky zaniknou.

#### G. Protiargumenty a rizika

- *„Vyhláška je účinná od 1. 11. 2025, musíme ji plnit hned.“* Neutralizace: povinnosti se váží na registraci a roční lhůtu; účinnost vyhlášky je jen předpokladem.
- *„Po změně režimu nemusíme do uplynutí nových lhůt plnit nic.“* Neutralizace: takový výklad by vytvořil mezeru v ochraně, kterou účel zákona nepodporuje.
- *Slabé místo:* chybějící výslovná úprava mezidobí při změně režimu; výkladová otázka.

#### H. Praktický závěr

Vyhláška je účinná od 1. 11. 2025 bez vlastních přechodných ustanovení. Časovou působnost povinností určují zákonné lhůty od doručení rozhodnutí o registraci, přechodné ustanovení § 71 odst. 1 písm. b) zákona a pravidla o změně režimu v § 9 zákona.

**Checklist (advokát / soud / správní orgán / adresát normy):**
- [ ] Od kdy běží roční lhůta pro danou regulovanou službu?
- [ ] Neuplatní se přechodné ustanovení § 71 odst. 1 zákona?
- [ ] Byla včas hlášena změna služby, která může vést ke změně režimu?
- [ ] Je zajištěna kontinuita opatření při změně režimu?

**Typicky rozhodné důkazy / podklady:** rozhodnutí o registraci a doklad o doručení, hlášení změn služby, rozhodnutí o změně režimu, přehled bezpečnostních opatření.
