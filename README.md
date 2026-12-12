# Så för hand

Så för hand is a learning app for children on [Skolappar](https://www.skolappar.org).

## Play it

**https://spel.skolappar.org/saforhand/** – free, no account, works on a tablet, a phone and a computer.
In the catalogue: https://www.skolappar.org/app/spel

> Mancala med bär: barnet tar en skål och sår ett bär i varje nästa skål medan rösten räknar. Kotten spelar mot, men ingen kan förlora – i slutet räknas allt ihop.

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

## Lgr22

- Matematik årskurs 1–3, Taluppfattning och tals användning: ”Naturliga tal och deras egenskaper samt hur talen delas upp och används för att ange antal och ordning.” (MA.1-3.1.1)
- Matematik årskurs 1–3, Taluppfattning och tals användning: ”Symboler för tal och symbolernas utveckling i några olika kulturer genom historien.” (MA.1-3.1.3)

## About this app

Startsidan: alla tretton lek-apparna på en skärm, med stora tryckytor och en ikon
per spel. Ingen meny, inget att ställa in — tryck på en bild så startar spelet.

Sidan är ren HTML och CSS (några rader JavaScript för offline-cachen). Ikonerna
hämtas från varje spels egen adress, så de byts automatiskt när ett spel får ny ikon.

## Live

https://spel.shipholm.dev — byggs från `enzotown/spel` och deployas vid push.

## Provkör lokalt

```bash
python3 -m http.server 8170
# öppna http://127.0.0.1:8170/
```

Ikonerna på de andra spelens adresser kräver nät; startsidan själv fungerar offline.

## Bara några spel (till läraren)

`?spel=klockan,kasinot` visar bara de spelen — skicka länken till gruppen i stället för att
peka på tretton ikoner. Okänt namn ger hela listan, och "Visa alla" tar bort filtret.

Startsidan minns också senast spelade spel (`localStorage` `marre-senast`) och visar det
överst under "Fortsätt", med texten "Senast spelad".

## Lägga till ett spel

Kopiera ett `<a class="kort">`-block i rätt grupp och byt adress, ikon, namn och
den korta raden. `--kant` är kortets ramfärg.

## License

MIT – free to use, share and change. See [LICENSE](LICENSE).
