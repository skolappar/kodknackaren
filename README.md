# Kodknäckaren

Kodknäckaren is a learning app for children on [Skolappar](https://www.skolappar.org).

## Play it

**https://kodknackaren.skolappar.org/** – free, no account, works on a tablet, a phone and a computer.
In the catalogue: https://www.skolappar.org/app/kodknackaren

> Utmaning för dig som vill mer: knäck Caesarchiffer med frekvensanalys, räkna modulo (klockaritmetik), kryptera med Vigenère och förstå öppna nycklar och RSA.

## About Skolappar

[Skolappar](https://www.skolappar.org) (formerly skolappar.com) is a free catalogue of learning apps for
children, made by parents who build apps for their own children with their AI agents. The apps are open
source: free to play, free to share and free to build on.

## Build your own

Connect your AI agent (Claude, ChatGPT, Hermes, Cursor …) to **`https://www.skolappar.org/mcp`**. It gets the
build guide, ready-made starters, Kotten the mascot and the checks, and it submits the finished app for review.

Publish the app wherever you like:

- **[Shipholm](https://shipholm.com)** is made for it – your agent publishes in one step, a push to `main` is
  the deploy, it runs in Europe and small apps are free. It also gives the app recorded Swedish voices,
  pictures in Skolappar's style and AI of its own.
- **Vercel, Netlify** or any other web host works just as well – Skolappar only needs a public https address.

## About this app

Utmaning för dig som vill mer: knäck Caesarchiffer med frekvensanalys, räkna modulo (klockaritmetik), kryptera med Vigenère och förstå öppna nycklar och RSA.

![Kodknäckaren](https://www.skolappar.org/images/fb3f468b4c5e5232aec5d4fa5c0318ff.png)

**Spela:** https://kodknackaren.skolappar.org · **På Skolappar:** [skolappar.org/app/kodknackaren](https://www.skolappar.org/app/kodknackaren) · öppen källkod (MIT)

## Om appen

Kodknäckaren är en klurig app i matte och teknik för åk 7–9, för elever som tycker att vanliga uppgifter är för lätta. Du krypterar med ett chifferhjul och knäcker hemliga meddelanden. Med frekvensanalys och stapeldiagram hittar du nyckeln, och med klockaritmetik (moduloräkning) ser du cykler och inverser. Du krypterar med Vigenère och lär dig hur Kasiskis metod hittar nyckelordets längd. Till sist räknar du med mini-RSA och ser varför stora primtal och öppna nycklar skyddar dig på internet. Varje station börjar med en modell att utforska och en förutsägelse. Sedan klättrar uppgifterna från åk 7-nivå till Kluring (gymnasiet), med ledtrådar i tre steg och en förklaring efter varje svar. Appen tränar Lgr22 MA.7-9.1.1, MA.7-9.2.4, MA.7-9.4.3, MA.7-9.6.1 och TK.7-9.1.2. Gratis, utan konto och utan reklam. Kodknäckaren handlar om kryptering och kryptografi: hur hemliga meddelanden krypteras och knäcks.

## Läroplanen

Kodknäckaren följer Lgr22 och tränar det här centrala innehållet:

- **Matematik, åk 7–9 – Taluppfattning och tals användning:** Reella tal och deras egenskaper samt talens användning i matematiska situationer. (MA.7-9.1.1)
- **Matematik, åk 7–9 – Algebra:** Mönster i talföljder och geometriska mönster samt hur de konstrueras, beskrivs och uttrycks generellt. (MA.7-9.2.4)
- **Matematik, åk 7–9 – Sannolikhet och statistik:** Tabeller, diagram och grafer samt hur de tolkas och används för att beskriva resultat av egna och andras undersökningar, såväl med som utan digitala verktyg. (MA.7-9.4.3)
- **Matematik, åk 7–9 – Problemlösning:** Strategier för att lösa matematiska problem i olika situationer och inom olika ämnesområden samt värdering av valda strategier och metoder. (MA.7-9.6.1)
- **Teknik, åk 7–9 – Teknik, människa, samhälle och miljö:** Möjligheter, risker och säkerhet vid teknikanvändning i samhället, däribland vid lagring av data. (TK.7-9.1.2)

## Om Skolappar

Kodknäckaren är en av apparna på [Skolappar](https://www.skolappar.org) – enkla pedagogiska appar som föräldrar bygger för att göra lärande tillgängligt för alla barn. Apparna följer svensk läroplan (Lgr22), är gratis att använda och är öppen källkod. Kodknäckaren körs på [Shipholm](https://shipholm.com), som driftar appar på servrar i EU.

## Stationerna

Varje station börjar med en modell att utforska och en förutsägelse. Sedan kommer sex uppgifter som klättrar från Nivå 1 (åk 7) till **Kluring** (gymnasiet). Ledtrådar i tre steg (knuff → metod → ett löst steg), en förklaring efter varje svar, repetition av missade uppgifter, lättare uppgift efter två missar, extra stjärna utan ledtrådar och "klar" efter fyra rätt i rad.

1. **Caesarhjulet** – ett chifferhjul att vrida (med fingret eller ◀ ▶) och ett eget meddelande. Kryptera, avkryptera, hitta nyckeln, knäck ett meddelande, sammansatta nycklar, varför ROT13 inte finns med 29 bokstäver.
2. **Frekvensjakten** – stapeldiagram över chiffertexten med svensk text som prickar ovanpå; ett reglage provar nycklar. Vanligaste bokstaven, nyckel ur frekvens, mönster av två staplar, korta texter där E inte vinner, blandade alfabet.
3. **Klockräkning** – en klocka med 2–29 platser. Modulo, 24-timmarsklockan, veckodagar, sista siffran i potenser, inverser, rester av produkter och en Utmaning med flera vägar (resten 1 vid delning med 2–6, delbart med 7).
4. **Vigenère** – en tabell där nyckelordet upprepas under meddelandet. Kryptera, avkryptera, nyckelbokstav, vilken nyckelbokstav som används var, Kasiskis metod och attack med känd klartext.
5. **Öppna nycklar** – mini-RSA med n = 33, 51 och 55. Hänglåsmetoden, https, faktorisering (Utmaning, till exempel 899 = 30² − 1²), kryptera och avkryptera, hitta den hemliga nyckeln d.
6. **Blandad utmaning** – åtta uppgifter från alla stationer.

Alfabetet har 29 bokstäver (A–Ö, A = 0). Prickarna i Frekvensjakten bygger på appens egna svenska texter.

## Filerna

- `app.js` – innehållet: modellerna, uppgiftsgeneratorerna och omgången med nivåer.
- `core.js` – Skolappars motor för stationer (stjärnor, ljud, resultat). Oförändrad.
- `index.html`, `style.css`, `icon.svg`, `manifest.webmanifest`, `card.png` (kortbild).

Kodsnutten `kotten.js` rapporterar `round_start`, `level`, `hint`, `round_done` och `sound_off`. Ingen talsyntes.

## Bygg en egen app

Koppla din AI-agent (Claude, ChatGPT, Cursor med flera) till `https://www.skolappar.org/mcp`. Agenten får byggguiden, färdiga startmallar, maskoten Kotten och kontrollerna, och den skickar in den färdiga appen för granskning.

Appen kan publiceras var som helst med en publik https-adress. [Shipholm](https://shipholm.com) är gjort för det: agenten publicerar i ett steg, varje push till `main` blir en ny version och appen körs i Europa.

## Licens

Koden är öppen källkod under MIT-licensen – se [LICENSE](LICENSE).

## License

MIT – free to use, share and change. See [LICENSE](LICENSE).
