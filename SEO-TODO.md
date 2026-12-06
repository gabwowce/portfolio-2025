# SEO darbų sąrašas – codeart.lt

Sudaryta 2026-12-06 pagal SEO auditą. Viršuje – tai, ko kode padaryti neįmanoma, suskirstyta pagal prioritetą. Apačioje – „Klausimai man“ ir „Atlikta kode“.

## 🔴 Aukštas prioritetas (šią savaitę)

- [ ] **Search Console: iš naujo pateikti `https://codeart.lt/sitemap.xml`** (Indexing → Sitemaps), kai šie pakeitimai bus paskelbti.
  Kodėl: Google iš karto pamatys naujas lastmod datas ir naujas vidines nuorodas, o ne lauks kito savo apsilankymo.
- [ ] **Search Console: URL Inspection → „Request indexing“ kiekvienam nesuindeksuotam puslapiui.** Pirmiausia `/lt/paslaugos/web-programavimas.html`, tada 7 nesuindeksuoti straipsniai (žr. sąrašą žemiau).
  Kodėl: rankinė užklausa paprastai pagreitina nuskaitymą nuo kelių savaičių iki kelių dienų. Per dieną leidžiama apie 10 užklausų.
- [ ] **Search Console: kiekvienam nesuindeksuotam URL užsirašyti būseną** („Discovered – currently not indexed“, „Crawled – currently not indexed“, „Duplicate…“).
  Kodėl: nuo būsenos priklauso vaistas. „Discovered“ reiškia, kad trūksta nuorodų ar autoriteto, „Crawled“ reiškia, kad turinys atrodo per plonas, o „Duplicate“ reiškia, kad Google laiko puslapį kito kopija.
- [ ] **Po 2 savaičių patikrinti Pages / Coverage ataskaitą** ir šiame faile pažymėti, kurie puslapiai suindeksuoti.
  Kodėl: tik taip sužinosime, ar padėjo vidinės nuorodos ir meta pakeitimai, ar reikia ilgesnio turinio.
- [ ] **Google Business Profile (Vilnius): užpildyti iki galo** – kategorija (pvz., „Programinės įrangos kūrėjas“ / „Software company“), paslaugos su kainomis „nuo“, darbo laikas, aprašymas, nuotraukos ir **nuoroda į `https://codeart.lt/`**.
  Kodėl: paieškoms su „Vilnius“ Google labai remiasi vietiniu profiliu ir jo nuoroda į svetainę, o šiuo metu svetainės nėra tarp pirmų rezultatų pagal „verslo sistemų kūrimas Vilnius“.
- [ ] **Paprašyti esamų klientų atsiliepimų Google profilyje.** Siųskite trumpą nuorodą `https://codeart.lt/atsiliepimas`, ji jau veda į Google atsiliepimų formą.
  Kodėl: atsiliepimų skaičius ir naujumas yra vienas stipriausių vietinės paieškos (Maps / „local pack“) signalų.

## 🟠 Vidutinis prioritetas (šį mėnesį)

### Atgalinės nuorodos

- [ ] **paslaugos.lt:** susikurti profilį su aprašymu, paslaugomis ir nuoroda į `https://codeart.lt/`.
  Kodėl: tai lietuviškas paslaugų katalogas, kurį Google matuoja ir kuriuo naudojasi smulkūs verslai, ieškodami būtent tokių paslaugų.
- [ ] **rekvizitai.lt** (ir panašūs įmonių katalogai): įrašyti svetainę, el. paštą ir telefoną prie MB „Code art“ (kodas 307111383).
  Kodėl: vienodi įmonės duomenys keliuose kataloguose (NAP) patvirtina Google, kad svetainė ir įmonė yra tas pats subjektas.
- [ ] **LinkedIn:** prie asmeninio profilio „Contact info“ / „Website“ pridėti `https://codeart.lt/`. Jei kursite, sukurkite ir Codeart įmonės puslapį su nuoroda.
  Kodėl: LinkedIn jau yra `sameAs` sąraše, todėl atgalinė nuoroda uždaro ratą tarp profilio ir svetainės.
- [ ] **GitHub (`gabwowce`):** įrašyti `https://codeart.lt` profilio „Website“ lauke ir viešų repozitorijų „About“ skiltyje.
  Kodėl: tai nemokama ir patikima nuoroda, ir ji patvirtina, kad svetainė priklauso tam pačiam autoriui.
- [ ] **TikTok @gabiebuilds:** bio nuoroda į `https://codeart.lt/`, o prie vaizdo įrašų, kai tinka, – nuorodos į konkrečius straipsnius.
  Kodėl: tai atneša tikrų lankytojų iš auditorijos, kuri jau domisi tema, o lankomumas padeda Google greičiau atrasti puslapius.
- [ ] **Klientų svetainės:** paprašyti nuorodos „Svetainę / sistemą sukūrė Codeart“ poraštėje arba „Partneriai“ puslapyje.
  Kodėl: teminės nuorodos iš realių projektų yra vertingiausios ir sunkiausiai nukopijuojamos.

### Atsiliepimai svetainėje

- [ ] **Surinkti 2–3 tikrus klientų atsiliepimus** (vardas, įmonė, ką sukūrėte, rezultatas, sutikimas skelbti) ir atsiųsti man, kad įdėčiau juos į pagrindinį ir paslaugų puslapius.
  Kodėl: atsiliepimai didina pasitikėjimą ir konversiją, o be tikrų atsiliepimų nieko neskelbsime.
- [ ] **Kai atsiliepimai bus svetainėje, pridėti `Review` / `aggregateRating` schemą.**
  Kodėl: Google leidžia šią schemą tik tada, kai atsiliepimai matomi pačiame puslapyje. Be jų schema būtų laikoma klaidinančia ir galėtų užtraukti sankcijas.

### Nauji paslaugų puslapiai (su kaina „nuo“)

Kiekvienam puslapiui reikia jūsų kainos „nuo“, termino ir bent vieno tikro pavyzdžio. Tekstus galiu paruošti `tools/services_content.py` kaip juodraščius (`"status": "draft"`).

- [ ] **Rezervacijų sistema** (grožio salonai, kineziterapeutai, nuoma ir pan.).
  Kodėl: smulkus verslas šią paslaugą realiai ieško tokiu pavadinimu, o straipsnis „Rezervacijų sistema: standartinė ar savo?“ jau yra ir galėtų vesti į paslaugos puslapį.
- [ ] **Užklausų ir sąskaitų automatizavimas** (formos → CRM, automatinės sąskaitos faktūros, priminimai).
  Kodėl: tai dažna smulkaus verslo problema, kurią sprendžia nedidelis ir pigesnis projektas, todėl ji pritrauks klientų, kuriems visa sistema per didelė.
- [ ] **AI chatbot el. parduotuvei** (užsakymo būsena, pristatymas, grąžinimai, prekių paieška).
  Kodėl: tai siauresnė ir komerciškesnė užklausa nei bendras „AI chatbot“, todėl konkurencija mažesnė, o pirkimo ketinimas didesnis.
- [ ] **WordPress svetainės perkėlimas ir atnaujinimas** (lėta ar pasenusi WP, perkėlimas į modernų sprendimą).
  Kodėl: daug smulkių verslų turi seną WordPress svetainę ir ieško būtent „WordPress atnaujinimas“ ar „perkėlimas“. Tai paprastas įėjimo taškas į didesnius projektus.

### Straipsnių prailginimas iki 1000+ žodžių

Pradėkite nuo tų, kurių Search Console rodo kaip nesuindeksuotus. Žodžių skaičius (be HTML) šiuo metu:

| Straipsnis | Žodžių | Suindeksuotas? |
|---|---|---|
| `ai-chatbot-svetainei` | ~370 | ? |
| `no-code-ar-programuotojas` | ~545 | ? |
| `crm-pagal-uzsakyma-ar-gatavas` | ~590 | ? |
| `rezervaciju-sistema` | ~595 | ? |
| `kiek-kainuoja-programele` | ~620 | ? |
| `parduotuve-ir-apskaita` | ~645 | ? |
| `kiek-kainuoja-verslo-sistema` | ~680 | ? |
| `web-ar-mobilioji-programele` | ~830 | ? |
| `uzduotis-programuotojui` | ~900 | ? |
| `excel-nebepakanka` | ~930 | ? |
| `siuntu-automatizavimas` | ~965 | ? |
| `ai-verslui` | ~1450 | ? |

- [ ] **Pažymėti lentelėje, kurie straipsniai suindeksuoti** (pagal Search Console).
  Kodėl: be šito nežinome, kurį straipsnį tvarkyti pirmą.
- [ ] **Prailginti nesuindeksuotus straipsnius iki 1000+ žodžių, trumpiausius pirmiausia:** tikri pavyzdžiai iš jūsų darbų, kainų rėžiai, DUK skiltis, palyginimo lentelė.
  Kodėl: „Crawled – currently not indexed“ dažniausiai reiškia, kad Google turinį laiko per plonu, palyginti su konkurentais.
- [ ] **Prailginus straipsnį, jo antraštėje įrašyti `"updated": "YYYY-MM-DD"`** ir paleisti build.
  Kodėl: puslapyje atsiras „Atnaujinta …“, o Article duomenys ir sitemap gaus tikrą datą. Tai ženklas Google nuskaityti puslapį iš naujo.

## 🟢 Žemas prioritetas

- [ ] **Sutvarkyti `/404.html`.** Senas skriptas puslapiui, pvz., `/kazkas`, bando peradresuoti į `/kazkas/`, o šis vėl grąžina 404, todėl gaunasi nesibaigiantis perkrovimas. Būtų gerai paprastas 404 puslapis su nuorodomis į pagrindinį ir paslaugas.
  Kodėl: Google tai nekenkia (statusas vis tiek 404), bet lankytojas, paspaudęs neteisingą nuorodą, „užstringa“. Nekeičiau, nes tai būtų naujas dizaino elementas.
- [ ] **Sukurti logotipo failą (bent 112×112 px, PNG/SVG) ir pridėti jį kaip `logo` į Organization / ProfessionalService duomenis.**
  Kodėl: Google jį gali rodyti žinių skydelyje (knowledge panel). Dabar yra tik favicon ir 180 px apple-touch-icon.
- [ ] **Straipsnių anglišką versiją (EN) apsvarstyti tik tada, kai LT bus suindeksuoti.**
  Kodėl: EN paslaugų puslapiai jau yra, bet EN straipsnių nėra. Pirmiausia verta sustiprinti LT rinką.

## ❓ Klausimai man

- [ ] **Web programavimo puslapis beveik dubliuoja programėlių puslapį.** Abiejuose tas pats projekto pavyzdys (kalbų platforma, beveik identiškas tekstas), labai panašus „Ką gaunate“ sąrašas ir panašios kortelės („Platforma su paskyromis“ / „Web platforma“). Google tai gali laikyti dublikatu ir nesuindeksuoti. Ką darome: (a) parašote kitą pavyzdį ir išskirtinesnį turinį (pvz., kliento portalas, API, funkcija esamai svetainei), (b) prie web programavimo puslapio rodome kitą projektą (pvz., TikMaker ar lojalumo sistemą – kuris tinka?), ar (c) sujungiame abu puslapius į vieną ir senąjį adresą nukreipiame?
- [ ] **Ar web programavimą rodyti ir pagrindiniame puslapyje?** Dabar jis paslaugų sąraše neturi kortelės (`"listed": False`), kad 4 kortelių tinklelis liktų tvarkingas. Pridėjau tik tekstinę nuorodą `services.html` puslapyje. Nuoroda iš pagrindinio puslapio duotų daugiausia svorio, bet tai pakeistų išdėstymą.
- [ ] **Straipsnių skaičius:** repozitorijoje yra 12 straipsnių (+ sąrašo puslapis `/lt/straipsniai/` = 13 URL). Ar audite minėti „13 straipsnių“ apima sąrašo puslapį, ar yra dar vienas straipsnis, kurio čia nėra?
- [ ] **`date` reikšmė straipsniuose:** kai kurių straipsnių `date` sutampa su paskutinio redagavimo diena, o ne su pirmu publikavimu (pvz., `kiek-kainuoja-verslo-sistema` – `2026-10-28`, nors failas sukurtas `10-16`). Ar `date` yra tikroji publikavimo data? Jei ne, įrašykite tikrąją, o redagavimo datą perkelkite į `updated`.
- [ ] **`updated` datos:** pagal git istoriją `uzduotis-programuotojui` (šablonas pakeistas į PDF) ir `web-ar-mobilioji-programele` (antraštė, kaina) buvo pakeisti po publikavimo, todėl jiems įrašiau `"updated": "2026-10-28"`. Smulkius redagavimus (pvz., `ai-verslui` „kuriu“ → „kuriame“) laikiau neesminiais. Ar sutinkate?
- [ ] **Tikslus adresas:** ar turite viešą adresą (gatvė, pašto kodas), kurį galima rodyti? Jei taip ir jis sutampa su Google Business Profile, pridėsiu `streetAddress`, `postalCode` ir `geo` į ProfessionalService duomenis. Dabar ten tik „Vilnius, LT“, nes nieko neišsigalvojau.
- [ ] **Google Business Profile nuoroda:** atsiųskite profilio (Maps) URL, ne atsiliepimo formos. Įtrauksiu ją į `sameAs`, kad Google susietų profilį su svetaine.
- [ ] **`priceRange: "$$"`** ProfessionalService duomenyse yra apytikslis. Ar pakeisti į tikrą, pvz., „nuo 500 €“ (pigiausia paslauga – integracijos)?
- [ ] **Paslaugų puslapių paveikslėlių aprašai:** seni `hero_alt` tekstai neatitiko dabartinių paveikslėlių (pvz., integracijų schemoje rodomi SAP, Stripe, Omniva, Slack, Vinted ir Google Drive, o aprašas minėjo „apskaitą, klientus, el. laiškus“). Perrašiau juos pagal tai, kas iš tikrųjų matyti. Peržiūrėkite, ar tinka.

## ✅ Atlikta kode (2026-12-06)

- [x] **Alt tekstai.** Prasmingi LT/EN aprašai: paslaugų kortelėse (pagrindinis ir `services.html`), straipsnių viršeliuose, straipsnių sąraše, paslaugos reklamoje šalia straipsnio ir portfolio ekrano nuotraukose. `alt=""` palikau tik dekoratyviems vaizdams: mažoms straipsnių miniatiūroms nuorodų kortelėse (nuorodos antraštė jau pasako, kas tai), blob fonams ir lightbox, kuriam alt priskiria JS.
- [x] **Paslaugų paveikslėlių `hero_alt`** perrašyti pagal tai, kas iš tikrųjų matyti paveikslėliuose (LT ir EN).
- [x] **Meta description ilgesni nei 160 simbolių perrašyti iki 140–160:** AI chatbot (LT 194 → 156, EN 179 → 159), integracijos (LT 185 → 158), verslo sistemos (LT 173 → 155), web programavimas (LT 167 → 153), portfolio (LT/EN), TikMaker (LT/EN), kalbų platforma (EN), straipsniai `kiek-kainuoja-verslo-sistema` ir `siuntu-automatizavimas`.
- [x] **Title ilgesni nei 60 simbolių sutrumpinti:** integracijos (LT/EN), AI chatbot (LT/EN), portfolio (LT/EN), straipsnių sąrašas ir 5 straipsniai. Verslo sistemų puslapio title dabar: „Verslo sistemų kūrimas pagal užsakymą, Vilnius | Codeart“. „Paslaugos | Codeart“ pakeista į aprašomąjį title.
- [x] **Straipsniuose rodoma data** su `<time datetime>`: publikavimo data ir, jei yra `updated`, „Atnaujinta …“. Sąraše data taip pat `<time>`.
- [x] **Article JSON-LD:** `datePublished` / `dateModified` sutampa su rodomomis datomis ir su sitemap `lastmod`; `author` yra pilnas `Person` (Gabrielė Tamaševičiūtė); `publisher` – pilnas objektas; `image` – share paveikslėlis ir didelis viršelis.
- [x] **Service JSON-LD:** `provider` dabar pilnas objektas, o ne vien `@id` nuoroda į kitą puslapį. ProfessionalService `url` vienodas abiem kalboms (`https://codeart.lt/`).
- [x] **Web programavimo puslapis:** patikrinta, kad `noindex` nėra, canonical ir hreflang teisingi, gyvai grąžina 200. Rasta, kad puslapis publikuotas tik 2026-10-28, į jį vedė tik 2 smulkios nuorodos ir jis turinį dalinai dubliuoja programėlių puslapį (žr. klausimus). Pridėta nuoroda iš `services.html`, iš straipsnio „Web ar mobilioji programėlė“ (prie „Web aplikacijų kūrimas … nuo 1 000 €“) ir skiltis „Naudingi straipsniai“ su 3 susijusiais straipsniais. Dabar į jį veda 4 LT puslapiai vietoj 2.
- [x] **Vidinės nuorodos:** kiekvienas straipsnis turi nuorodą į savo paslaugos puslapį, o kiekvienas LT paslaugos puslapis – į 2–5 straipsnius. Paslaugoms galima nurodyti papildomus straipsnius (`"articles"` laukas `tools/services_content.py`). Patikrinta skriptu: visi 39 sitemap URL pasiekiami per vidines nuorodas nuo `/` ir `/en/`.
- [x] **Sitemap:** yra visi 39 indeksuojami puslapiai, ir visi gyvai grąžina 200 (`http` ir `www` 301 nukreipia į `https://codeart.lt`). Straipsnių `lastmod` dabar yra turinio data (publikavimo arba `updated`), o ne bet kokio perbuildinimo data. Kitų pakeistų puslapių `lastmod` atsinaujins į commit datą.
- [x] **JSON-LD validacija:** visi blokai yra galiojantis JSON, privalomi laukai yra (Article, Service, FAQPage, BreadcrumbList, ProfessionalService, Person, WebSite). Naujų neištikrintų faktų (geo, adreso, įvertinimų) nepridėta.
- [x] **Nuotraukų `width`/`height` ir `loading`:** visos `<img>` turi matmenis (išskyrus tuščią lightbox, kuris atsidaro dialoge ir CLS nesukelia). Pirmo ekrano vaizdai (paslaugų hero, straipsnio viršelis) įkeliami iš karto su `fetchpriority="high"`, kiti – `loading="lazy"`.
- [x] **README** papildytas: straipsnio antraštės laukai `updated` ir `image_alt`.
