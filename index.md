---
layout: default
---

# Zásady ochrany osobních údajů — Italiano

**Účinné od:** 16. 12. 2026, oddíl 11: aplikace je určena všem od 13 let (předchozí verze 1. 12. 2026)
**Provozovatel (správce údajů):** Marcel Kulišťák
**Kontakt:** italiano.vibe.app@gmail.com
**English:** <https://kulistakmarcel.github.io/italiano-privacy/en/>

---

## 1. Úvod

Tyto zásady popisují, jaké údaje aplikace **Italiano** (dále „aplikace") zpracovává,
proč, jak dlouho a jaká máš práva. Zpracování probíhá v souladu s Nařízením (EU)
2016/679 (GDPR).

Aplikace slouží k výuce italštiny. **Nezobrazuje reklamu, nesleduje tvoje chování
napříč aplikacemi a nepoužívá reklamní identifikátor.** Anonymní statistiku
používání posílá jen tehdy, když ji sám povolíš (sekce 2).

## 2. Jaké údaje zpracováváme

- **Jméno profilu** — text, který sám zadáš při vytvoření profilu. Může, ale nemusí
  být tvým skutečným jménem; volba je na tobě.
- **Studijní data** — postup v lekcích, skóre, body za odpovědi, kategorie naučených
  slovíček, stav dokončení lekcí a zkoušek.
- **Nastavení aplikace** — automatické čtení, tempo čtení, režim rozpoznávání řeči
  (online / jen z telefonu), jazyk rozhraní a rod, ve kterém tě aplikace oslovuje
  (mužský, ženský, nebo neutrální — volba je na tobě).
- **Anonymní identifikátor** — aplikace se k cloudu přihlašuje anonymně (Firebase
  Anonymous Auth). Tento identifikátor je náhodný a dokud se nepřihlásíš účtem
  (další bod), **není** navázán na e-mail, telefonní číslo ani jméno.
- **Účet Google nebo Apple (jen když se přihlásíš)** — přihlášení je dobrovolné
  (Nastavení → Účet) a slouží k tomu, abys měl postup i v jiném telefonu. Tvůj
  anonymní identifikátor se tím propojí s účtem a uloží se k němu **e-mail**
  a **identifikátor účtu** u Googlu nebo Applu. Google k tomu předává i **jméno
  a odkaz na profilový obrázek** účtu; uloží se u účtu, ale aplikace je nepoužívá
  ani nezobrazuje. U přihlášení přes Apple si můžeš zvolit **skrytí e-mailu** —
  pak dostaneme jen náhradní adresu od Applu. Pokud se přihlásíš v telefonu, který
  už má vlastní postup, a účet má postup jiný, uloží se ten, který nevybereš, jako
  **záloha** u tvého účtu, abys o něj nepřišel.
- **Přístup od školy nebo kurzu** — pokud ti přístup (například licenci zdarma)
  zařizuje tvoje škola, kurz nebo jiná organizace, předá nám **e-mail**, který jsi
  jí sám nahlásil. Uložíme k němu název organizace, druh přístupu (licence nebo
  sleva, student nebo lektor) a dobu platnosti. Jména ani jiné údaje od organizací
  nechceme. Aplikace si přečte jen záznam ke svému přihlášenému e-mailu a uloží si
  ho v telefonu, aby přístup ukázala i bez internetu.
- **Technické údaje nezbytné pro zabezpečení** — při komunikaci se serverem se
  zpracovává **IP adresa** tvého zařízení a **ověřovací tokeny** (Firebase App
  Check, na Androidu přes Play Integrity, na iPhonu přes App Attest). Slouží
  výhradně k tomu, aby se k datům nedostal někdo, kdo nepoužívá naši aplikaci.
- **Anonymní statistika používání (jen se souhlasem)** — když ji povolíš (okno při
  spuštění nebo Nastavení → Soukromí a data), aplikace posílá do **Google Analytics
  for Firebase** počty událostí: dokončená lekce Slovní zásoby, Gramatiky a školy,
  dokončený den denního plánu, dokončené místo v Montelingua (úroveň a počet hvězd),
  výsledek opakování slovíček (kolik slov, kolik bez chyby) a stav zásobníku.
  Neposílá se jméno profilu, odpovědi ani text, nepoužívá se reklamní identifikátor
  a údaje se nespojují s tvým profilem. Firebase k událostem přidává technické údaje
  zařízení (model, verze systému a aplikace, země odvozená z IP) a náhodný
  identifikátor instalace. Souhlas můžeš kdykoli odvolat v Nastavení.

- **Věty, kterým obsluha nerozuměla (jen se souhlasem)** — když to povolíš (okno na
  začátku prvního rozhovoru na úrovni Místní, nebo Nastavení → Soukromí a data),
  aplikace po rozhovoru v Situacích pošle větu, které postava nerozuměla: text
  tak, jak ho rozpoznal telefon nebo jak jsi ho napsal, místo, misi, otázku
  postavy a verzi aplikace. **Neposílá se zvuk, jméno profilu ani identifikátor**
  — záznam se s tebou nedá spojit. Z rozhovoru, ve kterém říkáš své jméno a odkud
  jsi, se neposílá nic. Slouží jen k tomu, abychom postavy naučili rozumět víc
  větám. Souhlas můžeš kdykoli odvolat v Nastavení.

**E-mail zpracováváme jen u přihlášených účtů a u přístupů od organizací.**
**Nezpracováváme** telefonní číslo, polohu, kontakty ani platební údaje.

*(Až aplikace zavede placené předplatné, zásady se rozšíří o údaje související
s platbou, které zpracovává obchod Google Play / App Store.)*

## 3. Mikrofon a rozpoznávání řeči

Aplikace obsahuje trenažér výslovnosti a možnost odpovědět v testu hlasem.

- **Mikrofon se zapíná jen tehdy, když sám podržíš tlačítko** („Vyslov" u slovíčka,
  „Řekni to" v testu). Nikdy neposlouchá na pozadí.
- Nahrávka se předá **systémové službě rozpoznávání řeči** tvého telefonu — na
  Androidu Google, na iPhonu Apple. Ta ji převede na text a aplikace pracuje už jen
  s tím textem.
- **Aplikace nahrávku neukládá, neodesílá na naše servery ani ji nikam nekopíruje.**
  Žádné servery pro zvuk neprovozujeme.
- V nastavení **Nastavení → Mluvení → Rozpoznávání → „Jen z telefonu"** zpracování
  probíhá výhradně v zařízení a zvuk ho neopouští. Vyžaduje to stažený jazykový
  balík italštiny, který se stahuje v nastavení telefonu.

**Odvolání souhlasu.** Použití mikrofonu stojí na tvém souhlasu a ten můžeš
**kdykoli odvolat** — odebráním oprávnění k mikrofonu v nastavení telefonu
(Android: Nastavení → Aplikace → Italiano → Oprávnění; iPhone: Nastavení →
Italiano → Mikrofon). Odvolání nemá vliv na zákonnost zpracování před odvoláním
a zbytek aplikace funguje dál beze změny.

Zpracování nahrávky se řídí podmínkami provozovatele systémové služby:
Google — <https://policies.google.com/privacy>, Apple — <https://www.apple.com/legal/privacy/>.

## 4. Účel a právní základ

| Co | Proč | Právní základ (GDPR) |
|---|---|---|
| Ukládání postupu na zařízení a jeho záloha do cloudu | aby aplikace fungovala, pamatovala si, kde jsi skončil, a abys o postup nepřišel při výměně nebo obnově telefonu | **čl. 6 odst. 1 písm. b)** — plnění smlouvy (poskytnutí služby, o kterou jsi požádal instalací a používáním aplikace) |
| Zpracování hlasu | abychom mohli vyhodnotit tvou výslovnost | **čl. 6 odst. 1 písm. a)** — souhlas, který dáváš podržením tlačítka a systémovým povolením mikrofonu |
| Ověřovací tokeny a IP adresa | aby se k datům nedostal někdo, kdo nepoužívá naši aplikaci | **čl. 6 odst. 1 písm. f)** — oprávněný zájem na zabezpečení služby proti zneužití a neoprávněnému přístupu |
| Anonymní statistika používání | abychom věděli, které části aplikace lidi používají a dokončují, a mohli ji zlepšovat | **čl. 6 odst. 1 písm. a)** — souhlas (okno při spuštění, odvolání v Nastavení) |
| Věty, kterým obsluha nerozuměla | abychom postavy v Situacích naučili rozumět víc větám | **čl. 6 odst. 1 písm. a)** — souhlas (okno před prvním rozhovorem na úrovni Místní, odvolání v Nastavení) |
| Přihlášení účtem Google nebo Apple | abys měl postup i v jiném telefonu a po výměně telefonu si ho načetl | **čl. 6 odst. 1 písm. b)** — plnění smlouvy (služba, o kterou žádáš tím, že se přihlásíš) |
| Záznam přístupu od organizace | abychom ti mohli přidělit přístup, o který jsi požádal přes svou školu nebo kurz | **čl. 6 odst. 1 písm. b)** — plnění smlouvy (přístup, o který žádáš nahlášením e-mailu své organizaci) |

## 5. Kde jsou údaje uložené

- **Na tvém zařízení** — primární úložiště.
- **V cloudu** přes službu **Google Firebase (Cloud Firestore)**, v regionu
  **`eur3` (Evropská unie)** — záloha postupu pod identifikátorem (anonymním,
  nebo propojeným s účtem) a záznamy přístupů od organizací.
- **Firebase Authentication** (anonymní přihlášení a u přihlášených e-mail
  a údaje účtu Google nebo Apple) běží na infrastruktuře Google ve **Spojených
  státech** — viz sekce 7.
- **Seznamy od organizací** (soubory s e-maily, ze kterých se zakládají záznamy
  přístupů) jsou uložené jen u provozovatele, mimo aplikaci a mimo cloud.

## 6. Příjemci / zpracovatelé (třetí strany)

- **Google (Firebase)** — Cloud Firestore (databáze), Firebase Authentication
  (anonymní přihlášení a přihlášení účtem), Firebase App Check (ochrana proti
  zneužití aplikace), Google Analytics for Firebase (anonymní statistika, jen se
  souhlasem); věty, kterým obsluha nerozuměla, jsou v Cloud Firestore (jen se
  souhlasem). <https://policies.google.com/privacy>
- **Google, resp. Apple (přihlášení účtem)** — když se přihlásíš, ověří tvůj účet
  a předají aplikaci údaje uvedené v sekci 2. Apple: <https://www.apple.com/legal/privacy/>
- **Google, resp. Apple (rozpoznávání řeči)** — podle platformy a tvého nastavení;
  viz sekce 3.

Tyto subjekty vystupují jako **zpracovatelé** a údaje zpracovávají na základě svých
smluvních podmínek.

Písma použitá v aplikaci jsou její součástí a **nestahují se odnikud** — aplikace
kvůli vzhledu nikam nevolá.

## 7. Předávání údajů mimo EU

**Studijní data** (jméno profilu, postup, nastavení) jsou uložena v databázi
Cloud Firestore v **Evropské unii** a při běžném provozu EU neopouštějí.

K předání do **Spojených států** ale dochází u těchto částí služby:

- **Firebase Authentication** — služba, která vydává tvůj anonymní identifikátor
  a u přihlášených uchovává e-mail a údaje účtu, **neumožňuje volbu regionu** (na
  rozdíl od databáze). Nemůžeme proto zaručit, že se údaje spojené s přihlášením
  (identifikátor, IP adresa, u přihlášených i e-mail a údaje účtu) zpracovávají
  v EU, a je nutné počítat s jejich předáním do USA. Týká se to každého
  spuštění aplikace, ne jen výjimečných situací.
- **Firebase App Check** — ověřovací tokeny.
- **Google Analytics for Firebase** — anonymní statistika používání, jen pokud jsi
  ji povolil.
- **Rozpoznávání řeči v online režimu** — nahrávku zpracovává Google nebo Apple
  podle jejich vlastní infrastruktury. Přepnutím na „Jen z telefonu"
  (Nastavení → Mluvení) tomuto předání zcela zabráníš.

**Záruky pro předání (čl. 46 GDPR).** Příjemcem je společnost Google LLC, která je
certifikována v rámci **EU-U.S. Data Privacy Framework** (rámec, pro který Evropská
komise vydala v roce 2023 rozhodnutí o odpovídající ochraně). Google zároveň
uplatňuje **standardní smluvní doložky** schválené Evropskou komisí. Podrobnosti:
<https://business.safety.google/privacy/> a <https://www.dataprivacyframework.gov/>.

## 8. Doba uchování a mazání

Údaje uchováváme, **dokud je sám nesmažeš**. Nemáme nastavené automatické mazání
neaktivních účtů — aplikace tedy tvůj postup nedrží po nějakou pevnou lhůtu, ale
ani ho sama od sebe nezahodí.

**Výjimka — věty, kterým obsluha nerozuměla:** po zpracování je mažeme, nejpozději
po **12 měsících**. Nejsou spojené s tvým profilem, proto je nedokážeme dohledat ani
smazat jednotlivě; odvoláním souhlasu se další věty přestanou posílat.

**Výjimka — anonymní statistika:** události v Google Analytics se mažou
automaticky, nejpozději po **14 měsících**. Protože nejsou spojené s tvým profilem,
nedokážeme je dohledat ani smazat jednotlivě. Odvoláním souhlasu nebo smazáním
účtu se v telefonu smaže identifikátor statistiky a další události se už
neposílají.

**Výjimka — záznam přístupu od organizace:** platí do data, které určila
organizace. Smažeme ho, když tě organizace ze svého seznamu vyřadí, nejpozději
**12 měsíců po skončení platnosti**, nebo dřív na tvou žádost. Smazáním účtu
v aplikaci se tenhle záznam nesmaže (patří k seznamu organizace); napiš nám
a smažeme ho.

**Smazání v aplikaci:** záložka **Profil → „Smazat účet a data"**, u přihlášených
také **Profil → Nastavení → Účet → „Smazat účet a data"**. Nevratně se odstraní
lokální data, dokument s tvým postupem v cloudové databázi, záloha postupu
z přihlášení i účet (anonymní nebo účet Google či Apple). U přihlášeného účtu tě
aplikace před smazáním požádá o nové přihlášení, aby účet nesmazal nikdo jiný,
a u účtu Apple zruší i propojení aplikace s tvým Apple ID. Data se mažou jako
první — kdyby se to nepodařilo, aplikace to oznámí a nic nesmaže ani lokálně, aby
nevznikl stav „lokálně smazáno, v cloudu zůstalo".

**Odhlášení** (Nastavení → Účet → „Odhlásit se") účet ani postup nemaže; postup
zůstane uložený u účtu a po novém přihlášení se načte.

**Pozor:** samotné odinstalování aplikace cloudová data nesmaže. Pokud chceš mít
jistotu, použij nejdřív „Smazat účet a data".

**Smazání na žádost:** pokud už aplikaci nemáš nainstalovanou nebo se ti mazání
nepodařilo, napiš na **italiano.vibe.app@gmail.com** a data smažeme. Vyřídíme to
nejpozději do 30 dnů. Pokud ses přihlásil účtem, stačí uvést jeho e-mail. Bez
přihlášení nedokážeme tvá data v databázi dohledat, proto do žádosti prosím uveď,
kdy a na jakém zařízení jsi aplikaci používal.

## 9. Tvoje práva (GDPR)

Máš právo na:

- **přístup** ke svým údajům,
- **opravu** nepřesných údajů,
- **výmaz** („právo být zapomenut") — přímo v aplikaci přes „Smazat účet a data",
- **omezení** zpracování a **námitku** proti němu,
- **přenositelnost** údajů,
- **odvolání souhlasu** u zpracování hlasu (viz sekce 3) a u anonymní statistiky
  (Nastavení → Soukromí a data).

Pro uplatnění práv nebo dotazy nás kontaktuj na e-mailu uvedeném v sekci 14. Máš
také právo podat stížnost u **Úřadu pro ochranu osobních údajů** (<https://uoou.gov.cz>).

## 10. Automatizované rozhodování

Aplikace **neprovádí automatizované rozhodování ani profilování** ve smyslu
čl. 22 GDPR. Vyhodnocení odpovědí a doporučení, co procvičovat, slouží výhradně
k výuce a nemá pro tebe žádné právní ani obdobně významné účinky.

## 11. Děti a mladiství

Aplikace je určena **všem od 13 let**. Podle českého adaptačního zákona ke GDPR
(zákon č. 110/2019 Sb.) může dítě samo udělit souhlas se zpracováním svých údajů
**až od 15 let**. U mladších dává souhlas rodič nebo jiný zákonný zástupce.

Týká se to mikrofonu (sekce 3), anonymní statistiky a posílání vět, kterým obsluha
nerozuměla (sekce 2). Statistiku a posílání vět nech vypnuté, dokud s nimi zákonný
zástupce nesouhlasí; obojí jde kdykoli vypnout v **Nastavení → Soukromí a data**.

## 12. Zabezpečení

- **Firebase App Check** — ověřuje, že požadavky posílá pravá aplikace.
- **Pravidla Firestore vázaná na vlastníka dat** — nikdo se nedostane k datům
  někoho jiného. Záznam přístupu si přečte jen přihlášený účet se stejným
  ověřeným e-mailem a seznam přístupů z aplikace vypsat nejde.
- **Šifrování přenosu (HTTPS) i úložiště** — zajišťuje Google.

## 13. Změny zásad

Zásady můžeme aktualizovat. O podstatných změnách budeme informovat v aplikaci nebo
v popisu v obchodě. Aktuální verze je vždy dostupná na adrese:

<https://kulistakmarcel.github.io/italiano-privacy/>

## 14. Kontakt

Marcel Kulišťák, e-mail: **italiano.vibe.app@gmail.com**
