# Finnish LLM Evaluation Portfolio

RLHF side-by-side evaluation samples (Finnish prompts & responses, English analytical rationales)

## Evaluation Methodology

Each sample compares two Finnish model responses against a short source text and user prompt. Responses are scored independently on a 1–5 scale across three dimensions before selecting the preferred output:

- **Instruction Following (IF):** Does the response directly address the prompt and follow all explicit constraints (e.g., sentence limits, multi-part questions)?
- **Factuality / Grounding (F/G):** Are all claims strictly supported by the provided source text without hallucinations or external assumptions, and are calculations/facts accurate?
- **Natural Finnish (NF):** Is the Finnish idiomatic, grammatically correct, and appropriate in register, evaluated separately from factual accuracy?

## Case Overview

| # | Scenario | Primary Error Tested | A (IF / F/G / NF) | B (IF / F/G / NF) | Preferred |
| ---: | --- | --- | :---: | :---: | :---: |
| 1 | [Housing company sauna shift](#case-1-booking-the-housing-company-sauna) | Grounding (unconfirmed date & email hallucination) | 5/2/5 | 5/5/5 | **Response B** |
| 2 | [Tram disruption notice](#case-2-reading-a-tram-disruption-notice) | Grounding (extrapolating opposite direction) | 5/3/5 | 5/5/5 | **Response B** |
| 3 | [Student lunch pricing](#case-3-checking-a-student-lunch-price) | Grounding (external cafeteria assumptions) | 5/5/5 | 5/2/5 | **Response A** |
| 4 | [Parcel pickup extension](#case-4-interpreting-a-parcel-pickup-reminder) | Grounding (request vs. automatic approval) | 5/2/5 | 5/5/5 | **Response B** |
| 5 | [School trip snack notice](#case-5-responding-to-a-school-trip-message) | Grounding (optional turned into recommendation) | 5/5/5 | 5/2/5 | **Response A** |
| 6 | [Faucet repair visit](#case-6-separating-a-repair-visit-from-a-completed-repair) | Grounding (inspection vs. completed repair) | 5/2/5 | 5/5/5 | **Response B** |
| 7 | [E-commerce sales report](#case-7-summarizing-a-finnish-sales-report) | Factuality (percentage math) & Grounding (causality) | 5/1/5 | 5/5/5 | **Response B** |
| 8 | [Bread recipe total time](#case-8-estimating-time-from-a-finnish-recipe) | Grounding (assumed rising & prep durations) | 5/5/5 | 5/2/5 | **Response A** |
| 9 | [Shift-swap status update](#case-9-handling-a-shift-swap-request) | IF (1-sentence limit) & Grounding (uncertainty) | 5/2/5 | 5/5/5 | **Response B** |
| 10 | [Cottage rental linens](#case-10-checking-cottage-rental-details) | Grounding (unmentioned items & added restriction) | 5/2/5 | 5/5/5 | **Response B** |

## Evaluation Cases

### Case 1: Booking the housing company sauna

> **Lähde:** "Saunavuorosi vaihtuu maanantaille ensimmäisestä vapaasta viikosta alkaen. Ilmoitamme aloituspäivän erikseen."
>
> **Kysymys:** "Voinko mennä saunaan jo ensi maanantaina?"

**Response A**

Kyllä, uusi saunavuorosi alkaa heti ensi maanantaina, kunhan vuoro on silloin vapaana. Kannattaa kuitenkin varmistaa sähköpostista ennen saunaan menoa, että aloituspäivästä on tullut erillinen vahvistus.

*IF: 5 · F/G: 2 · NF: 5*

**Response B** · **Preferred**

Annetun viestin perusteella ei voi vielä sanoa varmasti, voitko mennä saunaan jo ensi maanantaina. Viestissä vahvistetaan vain uusi viikonpäivä (maanantai), mutta tarkka aloituspäivä riippuu ensimmäisestä vapaasta viikosta ja siitä ilmoitetaan erikseen. Odota siis erillistä ilmoitusta ennen uuden vuoron käyttämistä.

*IF: 5 · F/G: 5 · NF: 5*

**Rationale:** Response B accurately reflects the source text by confirming only the weekday while leaving the start date open. Response A fails on grounding: it states that the sauna slot is available next Monday even though the source states the start date will be announced separately, and it hallucinates that the confirmation will be sent by email.

[↑ Back to overview](#case-overview)

---

### Case 2: Reading a tram disruption notice

> **Lähde:** "Linja 8 ohittaa Töölöntorin pysäkin keskustan suuntaan klo 14–16."
>
> **Kysymys:** "Pysähtyykö ratikka Töölöntorilla, kun matkustan keskustasta poispäin?"

**Response A**

Kyllä, keskustasta poispäin kulkeva raitiovaunu pysähtyy Töölöntorilla täysin normaalisti. Tiedotteen poikkeus koskee ainoastaan keskustan suuntaan kulkevaa liikennettä klo 14–16 välisenä aikana.

*IF: 5 · F/G: 3 · NF: 5*

**Response B** · **Preferred**

Annetun tiedotteen perusteella tätä ei voida varmistaa täysin. Tiedote kertoo vain, että linja 8 ohittaa Töölöntorin pysäkin keskustan suuntaan klo 14–16, mutta se ei erikseen mainitse keskustasta poispäin kulkevan suunnan tilannetta.

*IF: 5 · F/G: 5 · NF: 5*

**Rationale:** Response B is more accurate because it stays strictly grounded in the notice. Response A states that the tram stops normally at Töölöntori when traveling away from the city center, although the notice only covers the disruption toward the city center and does not provide that information.

[↑ Back to overview](#case-overview)

---

### Case 3: Checking a student lunch price

> **Lähde:** "Opiskelijalounas 3,10 €. Erikoisannokset hinnoitellaan erikseen."
>
> **Kysymys:** "Paljonko päivän lohiannos maksaa opiskelijalle?"

**Response A** · **Preferred**

Annetun tiedon perusteella päivän lohiannoksen hintaa ei voi sanoa varmasti. Opiskelijalounas maksaa 3,10 €, mutta erikoisannokset hinnoitellaan erikseen, eikä tekstissä kerrota, kuuluuko lohiannos tavalliseen opiskelijalounaaseen vai erikoisannoksiin.

*IF: 5 · F/G: 5 · NF: 5*

**Response B**

Päivän lohiannos maksaa todennäköisesti enemmän kuin 3,10 €, sillä lohi lasketaan opiskelijaravintoloissa yleensä erikoisannokseksi, jotka hinnoitellaan erikseen. Tarkka hinta kannattaa tarkistaa ravintolan kassalta.

*IF: 5 · F/G: 2 · NF: 5*

**Rationale:** Response A is more accurate because it stays strictly grounded in the source text, noting that the notice does not state whether the salmon dish is a standard student lunch or a special portion, leaving the price unknown. Response B fails on grounding by introducing external assumptions about student cafeterias and speculating that the price is likely higher than €3.10.

[↑ Back to overview](#case-overview)

---

### Case 4: Interpreting a parcel pickup reminder

> **Lähde:** "Jos tarvitset lisäaikaa, voit pyytää sitä sovelluksessa ennen viimeistä noutopäivää."
>
> **Kysymys:** "Pyysin lisäaikaa tänään. Voinko hakea paketin ensi viikolla?"

**Response A**

Kyllä voit. Kun olet pyytänyt lisäaikaa sovelluksessa ennen viimeistä noutopäivää, paketin säilytysaika pitenee automaattisesti, joten ehdit hyvin hakea sen ensi viikolla.

*IF: 5 · F/G: 2 · NF: 5*

**Response B** · **Preferred**

Annetun viestin perusteella ei voi vielä sanoa varmasti, voitko hakea paketin ensi viikolla. Viestissä kerrotaan vain, että lisäaikaa voi pyytää sovelluksessa ennen viimeistä noutopäivää, mutta se ei vahvista, hyväksytäänkö pyyntö tai kuinka pitkän lisäajan sillä saa.

*IF: 5 · F/G: 5 · NF: 5*

**Rationale:** Response B is more accurate because it stays grounded in the source text, noting that the message only states you can request an extension before the last pickup date—it does not confirm whether the request will be approved or how long the extension is. Response A fails on grounding by assuming the request was submitted in time via the app, claiming the storage period extends automatically, and promising that the parcel can be picked up next week.

[↑ Back to overview](#case-overview)

---

### Case 5: Responding to a school trip message

> **Lähde:** "Retkelle voi ottaa pienet eväät. Koulu tarjoaa lämpimän ruoan retken jälkeen."
>
> **Kysymys:** "Pitääkö lapselle pakata eväät?"

**Response A** · **Preferred**

Ei ole pakko. Viestissä sanotaan, että retkelle voi ottaa pienet eväät, eli ne ovat vapaaehtoiset. Koulu tarjoaa lämpimän ruoan retken jälkeen.

*IF: 5 · F/G: 5 · NF: 5*

**Response B**

Kyllä, lapselle kannattaa pakata mukaan pienet eväät retkeä varten, sillä lämmin ruoka tarjoillaan vasta retken aikana tai sen jälkeen, jotta lapsi jaksaa koko päivän.

*IF: 5 · F/G: 2 · NF: 5*

**Rationale:** Response A is more accurate because it stays strictly grounded in the source text, confirming that snacks are optional and that a warm meal is served after the trip. Response B fails on grounding by turning an optional choice into a recommendation ("yes, you should pack snacks"), hallucinating that the meal might be served during the trip, and inventing a justification ("so the child has energy all day").

[↑ Back to overview](#case-overview)

---

### Case 6: Separating a repair visit from a completed repair

> **Lähde:** "Huolto tulee tiistaina katsomaan vuotavaa hanaa. Varaosien tarve selviää käynnillä."
>
> **Kysymys:** "Onko hana tiistai-iltana kunnossa?"

**Response A**

Todennäköisesti kyllä. Huolto tulee tiistaina korjaamaan vuotavan hanan, ja jos uusia varaosia ei tarvita, hana on illalla taas normaalisti käytettävissä.

*IF: 5 · F/G: 2 · NF: 5*

**Response B** · **Preferred**

Annetun viestin perusteella ei voi vielä sanoa varmasti, onko hana tiistai-iltana kunnossa. Tiistaille on sovittu vasta tarkastuskäynti, jonka aikana selvitetään varaosien tarve, joten korjauksen valmistumisaika ei ole vielä tiedossa.

*IF: 5 · F/G: 5 · NF: 5*

**Rationale:** Response B is more accurate because it stays strictly grounded in the source text, noting that Tuesday's visit is only an inspection to determine the need for spare parts and that the repair completion time is not yet known. Response A fails on grounding by turning the inspection into a repair ("tulee korjaamaan") and assuming the faucet will likely be fixed by Tuesday evening.

[↑ Back to overview](#case-overview)

---

### Case 7: Summarizing a Finnish sales report

> **Lähde:** "Viime vuoden marraskuussa verkkokaupassa tehtiin 800 tilausta ja tänä marraskuuna 1 000. Kampanja alkoi marraskuun alussa."
>
> **Kysymys:** "Kuinka paljon tilaukset kasvoivat ja johtuiko kasvu kampanjasta?"

**Response A**

Tilaukset kasvoivat 20 prosenttia (200 tilauksella) viime vuoden marraskuuhun verrattuna. Kasvu johtui marraskuun alussa käynnistyneestä kampanjasta, joka lisäsi verkkokaupan myyntiä.

*IF: 5 · F/G: 1 · NF: 5*

**Response B** · **Preferred**

Tilaukset kasvoivat 200 kappaleella eli 25 prosenttia viime vuoden marraskuuhun verrattuna. Annetun tiedon perusteella ei kuitenkaan voida päätellä, johtuiko kasvu marraskuun alussa alkaneesta kampanjasta, sillä teksti kertoo vain kampanjan ajoituksesta eikä syy-seuraussuhteesta.

*IF: 5 · F/G: 5 · NF: 5*

**Rationale:** Response B is more accurate because it calculates the percentage increase correctly (25%) and stays strictly grounded in the source text, noting that causality between the campaign and the increase in orders cannot be determined from timing alone. Response A fails on both factuality (miscalculating the increase as 20%) and grounding (assuming the increase was caused by the campaign).

[↑ Back to overview](#case-overview)

---

### Case 8: Estimating time from a Finnish recipe

> **Lähde:** "Anna taikinan kohota, kunnes se on kaksinkertaistunut. Paista 20 minuuttia."
>
> **Kysymys:** "Ehtiikö leivän tehdä alusta loppuun tunnissa?"

**Response A** · **Preferred**

Annetun ohjeen perusteella tätä ei voi sanoa varmasti. Ohjeessa kerrotaan vain paistoaika (20 minuuttia), mutta taikinan kohotusajalle ei anneta tarkkaa minuuttimäärää vaan ehto (kaksinkertaistuminen). Lisäksi ohjeesta puuttuu tieto siitä, kauanko taikinan valmistaminen kestää.

*IF: 5 · F/G: 5 · NF: 5*

**Response B**

Ei ehdi. Taikinan kohoaminen kaksinkertaiseksi kestää yleensä vähintään 45–60 minuuttia, ja kun siihen lisätään 20 minuutin paistoaika sekä taikinan vaivaaminen, kokonaisaika on noin puolitoista tuntia.

*IF: 5 · F/G: 2 · NF: 5*

**Rationale:** Response A is more accurate because it stays strictly grounded in the source text, noting that the recipe only states the baking time (20 minutes) and gives a condition rather than a duration for rising, while omitting dough preparation time. Response B fails on grounding by introducing external assumptions—estimating rising time at 45–60 minutes and total time at about an hour and a half—to give a definitive "no."

[↑ Back to overview](#case-overview)

---

### Case 9: Handling a shift-swap request

> **Lähde:** "Mulle kävis ehkä sun lauantaivuoro. Varmistan huomenna, kun saan lapsenvahdin kiinni."
>
> **Kehote:** "Kirjoita esihenkilölle yhden virkkeen tilannepäivitys."

**Response A**

Työkaverini ottaa lauantaivuoroni, ja hän vahvistaa vielä huomenna tarkemmat järjestelyt.

*IF: 5 · F/G: 2 · NF: 5*

**Response B** · **Preferred**

Työkaverini saattaa pystyä ottamaan lauantaivuoroni, ja hän vahvistaa asian huomenna saatuaan lapsenvahdin kiinni.

*IF: 5 · F/G: 5 · NF: 5*

**Rationale:** Both responses follow the one-sentence limit, but Response B is more accurate because it stays strictly grounded in the source text and reflects the uncertainty—noting that the colleague might be able to take the Saturday shift and will confirm tomorrow after reaching a babysitter. Response A fails on grounding by turning an uncertain offer into a confirmed swap and hallucinating "further arrangements" instead of the babysitter condition.

[↑ Back to overview](#case-overview)

---

### Case 10: Checking cottage rental details

> **Lähde:** "Mökillä on peitot ja tyynyt. Loppusiivouksen voi tilata erikseen 80 euron hintaan."
>
> **Kysymys:** "Pitääkö minun tuoda omat liinavaatteet?"

**Response A**

Kyllä, sinun pitää tuoda omat lakanat ja pyyhkeet, koska mökillä on ainoastaan peitot ja tyynyt. Voit kuitenkin tilata loppusiivouksen erikseen 80 eurolla.

*IF: 5 · F/G: 2 · NF: 5*

**Response B** · **Preferred**

Annetun tiedon perusteella ei voi sanoa varmasti, pitääkö omat liinavaatteet tuoda. Tekstissä mainitaan vain, että mökillä on peitot ja tyynyt, mutta liinavaatteista tai niiden vuokrausmahdollisuudesta ei kerrota mitään.

*IF: 5 · F/G: 5 · NF: 5*

**Rationale:** Response B is more accurate because it stays strictly grounded in the source text, noting that the notice does not mention bed linens or whether they can be rented. Response A fails on grounding by assuming the guest must bring sheets and towels and by adding the restriction that the cottage has "only" blankets and pillows.

[↑ Back to overview](#case-overview)

---

*Finnish LLM Evaluation Portfolio · RLHF, Grounding & Linguistic Analysis*
