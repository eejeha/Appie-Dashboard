# Appie-Dashboard: Albert Heijn in Home Assistant

[![Release](https://img.shields.io/github/v/release/eejeha/Appie-Dashboard)](https://github.com/eejeha/Appie-Dashboard/releases)
[![HACS Custom](https://img.shields.io/badge/HACS-Custom-41BDF5.svg)](https://hacs.xyz/docs/faq/custom_repositories)
[![License](https://img.shields.io/github/license/eejeha/Appie-Dashboard)](LICENSE)

Een 100% ge-vibe-code Home Assistant-integratie voor je Albert Heijn-account (de Appie-app):

- **Boodschappenlijst**: de lijst uit de AH-app als to-do-lijst, twee kanten op gesynchroniseerd (elke minuut). Toevoegen, afvinken, hernoemen en verwijderen werkt vanuit HA én vanuit de app. Typ een productnummer (bijv. `441199`) om een echt AH-product toe te voegen in plaats van vrije tekst.
- **Bonus voor ons**: alleen de bonus die ertoe doet: je persoonlijke bonus, bonus op producten die je eerder kocht, en bonus op wat op je lijst staat (die staat bovenaan).
- **Kassabonnen**: je laatste kassabon met artikelen en korting, en wat je deze maand bij AH hebt uitgegeven.
- **Vaak gekocht**: tien knoppen met wat je het vaakst koopt (geteld over je kassabonnen van de afgelopen 4 maanden). Eén tik zet het product op je lijst; staat het er al, dan komt er één bij.

> **Met dank aan [Willem de Groot](https://github.com/gwillem) en [appie-go](https://github.com/gwillem/appie-go).** Zonder zijn uitzoekwerk aan de AH-app had deze integratie niet bestaan. Zie [Dankjewel](#dankjewel) onderaan.

> Dit gebruikt de onofficiële, reverse-engineered API van de AH-app. Niet gelieerd aan Albert Heijn. AH kan de API of de inlogstap op elk moment veranderen.

## Entiteiten

| Entiteit | Inhoud |
|---|---|
| `todo.albert_heijn_boodschappenlijst` | De boodschappenlijst. Aantal en bonus staan in de omschrijving van een item. |
| `sensor.albert_heijn_bonus_voor_ons` | Aantal relevante aanbiedingen. Attribuut `offers`: lijst met `title`, `mechanism` ("1 + 1 GRATIS"), `price`, `price_was`, `image`, `source` (`op_lijst` / `persoonlijk` / `eerder_gekocht`), `on_list`, `activated`, `end_date`. Ook `period_start`, `period_end`, `on_list`, `personal`. |
| `sensor.albert_heijn_laatste_kassabon` | Totaal van de laatste kassabon (€). Attributen `datetime`, `items`, `discounts`, `discount_total`, `payments`, `payment_totals` (bedrag per betaalwijze), `emballage_total`, `pinnen_total`, `recent` (laatste 10 bonnen). |
| `sensor.albert_heijn_uitgaven_deze_maand` | Som van de kassabonnen deze maand (€, reset op de 1e; met langetermijnstatistiek). |
| `button.albert_heijn_vaak_gekocht_1` … `_10` | Je tien vaakst gekochte producten, op volgorde. Naam en plaatje volgen het product; attributen `title`, `times_bought`, `product_id`, `bonus`, `on_list`, `quantity_on_list`. Indrukken = op de lijst zetten. Producten die AH niet online verkoopt (losse bananen) gaan er als vrije tekst op. |

Grote attributen (`offers`, `items`, `recent`) worden niet in de database opgeslagen.

Kassabonnen zijn alleen de bonnen uit de winkel waarbij je je Bonuskaart (app) hebt gescand, net als in de app.

## Installeren

Met één klik in je eigen Home Assistant:

[![Open je Home Assistant en open deze repository in HACS.](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=eejeha&repository=Appie-Dashboard&category=integration)

Installeer **Albert Heijn**, herstart Home Assistant en voeg daarna de integratie toe:

[![Open je Home Assistant en voeg de integratie Albert Heijn toe.](https://my.home-assistant.io/badges/config_flow_start.svg)](https://my.home-assistant.io/redirect/config_flow_start/?domain=appie)

Of met de hand:

1. HACS → ⋮ → **Custom repositories** → `https://github.com/eejeha/Appie-Dashboard`, type **Integration**.
2. Installeer **Albert Heijn** en herstart Home Assistant.
3. Instellingen → Apparaten & diensten → **Integratie toevoegen** → *Albert Heijn*.

## Inloggen

AH stuurt na het inloggen door naar `appie://login-exit?code=...`, een adres dat alleen de app kan openen. Die link vang je op met de ontwikkelaarstools van je browser:

1. Open de inlogpagina uit het configuratiescherm in Chrome, maar **log nog niet in**.
2. Open de ontwikkelaarstools (Cmd+Option+I of F12), tabblad **Network**, vink **Preserve log** aan en typ `login-exit` in het filterveld.
3. Log in (inclusief de sms-code).
4. Rechtsklik op de regel `login-exit` → **Copy** → **Copy URL** en plak die in Home Assistant. De code is maar een paar minuten geldig.

Daarna ververst de integratie zelf de toegang (een token is 7 dagen geldig en wordt een dag van tevoren vernieuwd). Lukt dat niet meer, dan vraagt Home Assistant om opnieuw in te loggen.

## Ontwikkelen

```bash
python3 -m venv .venv
.venv/bin/pip install -r requirements_test.txt
.venv/bin/python -m pytest
```

## Dankjewel

Deze integratie staat op de schouders van **[appie-go](https://github.com/gwillem/appie-go)** van **[Willem de Groot](https://github.com/gwillem)** ([@gwillem](https://github.com/gwillem)). Hij heeft de API van de Appie-app uitgeplozen en alles netjes gedocumenteerd in [`doc/albertheijn_api.md`](https://github.com/gwillem/appie-go/blob/main/doc/albertheijn_api.md). Vrijwel alles wat deze integratie doet, komt daar vandaan:

| Onderdeel hier | Gebaseerd op appie-go |
|---|---|
| Inloggen via `appie://login-exit`, tokens verversen | `auth.go`, `login.go` |
| Headers en client-id van de app | `client.go` |
| Boodschappenlijst (v2) | `shoppinglist.go` + de API-documentatie |
| Persoonlijke bonus en bonusweken | `bonus.go` ([bijdrage van @ddeboer](https://github.com/gwillem/appie-go/pull/28)) |
| Kassabonnen (GraphQL) | `receipts.go` |
| Kassacodes omzetten naar producten (*Vaak gekocht*) | `productConvertId` ([bijdrage van @aaearon](https://github.com/gwillem/appie-go/pull/17)) |

Ook dank aan [@beninhos](https://github.com/gwillem/appie-go/issues/26) voor het uitzoeken van de inlogbeveiliging van AH, en aan [KixAss/home-assistant-appie](https://github.com/KixAss/home-assistant-appie), dat liet zien hoe de v2-boodschappenlijst zich gedraagt.

Vind je dit handig? Geef [appie-go een ster](https://github.com/gwillem/appie-go). Deze repo is een eigen Python-implementatie en gebruikt dezelfde licentie als appie-go: [AGPL-3.0](LICENSE).
