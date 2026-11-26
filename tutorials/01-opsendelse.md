# Opsendelse fra Jorden

## Rejsen gennem solsystemet 🚀 @showdialog

Velkommen, pilot! Nu bygger du **dit eget rumspil**.
Spillet vokser hele vejen gennem rejsen: fra Jorden, forbi Månen og Mars, helt ud til Neptun.

Det, du laver nu, følger **med** til næste mission. 🧳

I dag skal din raket **lette** fra Jorden. Tyngdekraften trækker den ned.
Du skal bruge **raketmotoren** til at komme op i rummet.

💡 Prøv selv først. Sidder du fast? Så tryk på **pæren**.

## Trin 1: Himlen

Raketten står på Jorden. Himlen er blå.

Åbn ``||scene:Scene||``. Læg ``||scene:set background color to||`` ind i ``||loops:on start||``.
Vælg **lyseblå**.

```blocks
// @highlight
scene.setBackgroundColor(9)
```

## Trin 2: Din raket

**1.** Åbn ``||sprites:Sprites||``. Læg ``||sprites:set mySprite to sprite of kind Player||`` ind under.

**2.** Klik på pilen ved **mySprite**. Vælg **Rename variable...** Skriv **rumskib**.

**3.** Klik på den grå firkant. Tegn din raket. 🚀
⚠️ Tegn den, så den peger **opad**.

**4.** Læg ``||sprites:set mySprite position to x 0 y 0||`` ind under. Vælg **rumskib**. Skriv **x = 80** og **y = 105**.
Nu står raketten nederst på skærmen.

**5.** Læg ``||sprites:set mySprite stay in screen||`` ind. Vælg **rumskib** og **ON**.

```blocks
scene.setBackgroundColor(9)
// @highlight
let rumskib = sprites.create(img`
    . . . . . 2 2 . . . . .
    . . . . 2 2 2 2 . . . .
    . . . . 1 1 1 1 . . . .
    . . . 1 1 9 9 1 1 . . .
    . . . 1 1 9 9 1 1 . . .
    . . . 1 1 1 1 1 1 . . .
    . . . 1 1 1 1 1 1 . . .
    . . . 1 1 2 2 1 1 . . .
    . . 2 1 1 1 1 1 1 2 . .
    . 2 2 1 1 1 1 1 1 2 2 .
    . 2 2 . 1 1 1 1 . 2 2 .
    . . . . 4 5 5 4 . . . .
    . . . . . 4 4 . . . . .
    `, SpriteKind.Player)
// @highlight
rumskib.setPosition(80, 105)
// @highlight
rumskib.setStayInScreen(true)
```

## Trin 3: Liv og brændstof

**1.** Åbn ``||info:Info||``. Læg ``||info:set life to||`` ind. Skriv **3**.

**2.** Læg ``||info:set score to||`` ind. Skriv **30**.

⛽ I dette spil er tallet øverst til højre dit **brændstof**. Du starter med 30.

```blocks
scene.setBackgroundColor(9)
let rumskib = sprites.create(img`
    . . . . . 2 2 . . . . .
    . . . . 2 2 2 2 . . . .
    . . . . 1 1 1 1 . . . .
    . . . 1 1 9 9 1 1 . . .
    . . . 1 1 9 9 1 1 . . .
    . . . 1 1 1 1 1 1 . . .
    . . . 1 1 1 1 1 1 . . .
    . . . 1 1 2 2 1 1 . . .
    . . 2 1 1 1 1 1 1 2 . .
    . 2 2 1 1 1 1 1 1 2 2 .
    . 2 2 . 1 1 1 1 . 2 2 .
    . . . . 4 5 5 4 . . . .
    . . . . . 4 4 . . . . .
    `, SpriteKind.Player)
rumskib.setPosition(80, 105)
rumskib.setStayInScreen(true)
// @highlight
info.setLife(3)
// @highlight
info.setScore(30)
```

## Hvad er fase? @showdialog

Spillet skal hele tiden vide, **hvad der sker**. Det husker vi med variablen **fase**. 🏷️

* **fase = 1**: Raketten letter fra Jorden.
* **fase = 0**: Raketten flyver gennem rummet.

Senere får **fase** flere tal, for eksempel når du lander på Månen.

## Trin 4: Fase og tyngdekraft

**1.** Åbn ``||variables:Variables||``. Klik på **Make a Variable...** Skriv **fase**.
Læg ``||variables:set fase to 0||`` nederst i ``||loops:on start||``. Skriv **1**.

**2.** Åbn ``||sprites:Sprites||``. Læg ``||sprites:set mySprite x to 0||`` ind under. Vælg **rumskib**.
Klik på **x**, og vælg **ay**. Skriv **120**.

🌍 **ay** er **tyngdekraften**. 120 er Jordens tyngdekraft i spillet. Den trækker raketten ned.

```blocks
scene.setBackgroundColor(9)
let rumskib = sprites.create(img`
    . . . . . 2 2 . . . . .
    . . . . 2 2 2 2 . . . .
    . . . . 1 1 1 1 . . . .
    . . . 1 1 9 9 1 1 . . .
    . . . 1 1 9 9 1 1 . . .
    . . . 1 1 1 1 1 1 . . .
    . . . 1 1 1 1 1 1 . . .
    . . . 1 1 2 2 1 1 . . .
    . . 2 1 1 1 1 1 1 2 . .
    . 2 2 1 1 1 1 1 1 2 2 .
    . 2 2 . 1 1 1 1 . 2 2 .
    . . . . 4 5 5 4 . . . .
    . . . . . 4 4 . . . . .
    `, SpriteKind.Player)
rumskib.setPosition(80, 105)
rumskib.setStayInScreen(true)
info.setLife(3)
info.setScore(30)
// @highlight
let fase = 1
// @highlight
rumskib.ay = 120
```

## Trin 5: Jorden holder raketten

Tyngdekraften trækker hele tiden raketten nedad, også når den står på jorden.
Jorden skal **holde raketten oppe**, ellers bliver farten nedad bare større og større.

**1.** Åbn ``||game:Game||``. Træk ``||game:on game update||`` ud. Den tjekker igen og igen. 👄

**2.** Læg en **if**-blok ind: **fase = 1**.

**3.** Læg en **if**-blok inden i: **rumskib bottom ≥ 119** (raketten står på jorden).
Sæt den runde ``||sprites:mySprite x||`` ind, og vælg **rumskib** og **bottom**. Vælg **≥**.

**4.** Læg en **if**-blok inden i: **rumskib vy > 0** (raketten vil nedad).

**5.** Læg ``||sprites:set mySprite x to||`` ind: **rumskib**, **vy**, **0**. (Den står stille.)

```blocks
// @highlight
game.onUpdate(function () {
    if (fase == 1) {
        if (rumskib.bottom >= 119) {
            if (rumskib.vy > 0) {
                rumskib.vy = 0
            }
        }
    }
})
let rumskib: Sprite = null
let fase = 0
```

## Trin 6: Raketmotoren 🔥

Hvert tryk på **A** giver raketten et **puf** opad. Det koster 1 brændstof.

**1.** Åbn ``||controller:Controller||``. Træk ``||controller:on A button pressed||`` ud. Det er en **mund**. 👄

**2.** Læg en **if**-blok ind: **fase = 1**.

**3.** Læg en ny **if**-blok **inden i**: **score > 0** (der er brændstof tilbage).
Byg den med ``||logic:0 = 0||``. Klik på **=**, og vælg **>**. Sæt den runde ``||info:score||`` ind i det første hul.

**4.** Læg disse blokke ind i den inderste **if**:
* ``||sprites:change mySprite x by 0||``: Vælg **rumskib** og **vy**. Skriv **-30**. (Minus betyder opad.)
* ``||info:change score by -1||`` (1 brændstof er brugt)

Tryk hurtigt på **A** mange gange. Kan du få raketten op?

```blocks
// @highlight
controller.A.onEvent(ControllerButtonEvent.Pressed, function () {
    if (fase == 1) {
        if (info.score() > 0) {
            rumskib.vy += -30
            info.changeScoreBy(-1)
        }
    }
})
let rumskib: Sprite = null
let fase = 0
```

## Trin 7: Er du i rummet? 🌌

Når raketten når toppen af skærmen, er den ude af atmosfæren og i rummet.

**1.** Find ``||game:on game update||`` fra trin 5. Læg en ny **if**-blok ind i **fase = 1**-blokken, under den første: **rumskib top ≤ 0** (toppen af raketten rammer kanten).
Sæt den runde ``||sprites:mySprite x||`` ind, og vælg **rumskib** og **top**. Vælg **≤**.

**2.** Læg disse blokke ind:
* ``||sprites:set mySprite x to||``: **rumskib**, **ay**, **0** (ingen tyngdekraft i rummet)
* ``||sprites:set mySprite x to||``: **rumskib**, **vy**, **0**
* ``||scene:set background color to||``: **sort**
* ``||scene:start screen star field effect||`` ⭐
* ``||controller:move mySprite with buttons||``: **rumskib**
* ``||game:splash||``: **Du er i rummet!**
* ``||variables:set fase to||``: **0**

```blocks
game.onUpdate(function () {
    if (fase == 1) {
        if (rumskib.bottom >= 119) {
            if (rumskib.vy > 0) {
                rumskib.vy = 0
            }
        }
        // @highlight
        if (rumskib.top <= 0) {
            rumskib.ay = 0
            rumskib.vy = 0
            scene.setBackgroundColor(15)
            effects.starField.startScreenEffect()
            controller.moveSprite(rumskib, 100, 100)
            game.splash("Du er i rummet!")
            fase = 0
        }
    }
})
let rumskib: Sprite = null
let fase = 0
```

## Trin 8: Prøv igen

Hvad sker der, hvis brændstoffet slipper op, før du er i rummet?
Så falder raketten tilbage. Du mister et liv og får nyt brændstof.

Læg en ny **if**-blok nederst i **fase = 1**-blokken: **score ≤ 0**.
Læg en **if**-blok inden i: **rumskib bottom ≥ 119** (raketten står på jorden). Læg disse blokke ind:
* ``||game:splash||``: **Ikke nok fart! Prøv igen.**
* ``||info:change life by -1||``
* ``||info:set score to||``: **30**

```blocks
game.onUpdate(function () {
    if (fase == 1) {
        if (rumskib.bottom >= 119) {
            if (rumskib.vy > 0) {
                rumskib.vy = 0
            }
        }
        if (rumskib.top <= 0) {
            rumskib.ay = 0
            rumskib.vy = 0
            scene.setBackgroundColor(15)
            effects.starField.startScreenEffect()
            controller.moveSprite(rumskib, 100, 100)
            game.splash("Du er i rummet!")
            fase = 0
        }
        // @highlight
        if (info.score() <= 0) {
            if (rumskib.bottom >= 119) {
                game.splash("Ikke nok fart! Prøv igen.")
                info.changeLifeBy(-1)
                info.setScore(30)
            }
        }
    }
})
let rumskib: Sprite = null
let fase = 0
```

## 🔬 Forsøg: Hvor meget brændstof? @showdialog

Lav forsøget sammen med din makker.

**1.** Hvor mange puf skal I bruge for at komme op i rummet? Prøv 3 gange. Skriv det ned.

**2.** Tryk langsomt på A. Hvad sker der? Hvorfor?

**3.** Skift **ay** fra **120** til **20** (Månens tyngdekraft). Hvor mange puf skal I bruge nu?
Husk at sætte den tilbage til **120**.

## 🔬 Tænk dybere @showdialog

**Snak med din makker:**
* Hvorfor bruger en rigtig raket det meste af sit brændstof lige i starten?
* I trin 5 skulle jorden "holde raketten oppe". Hvad er det, der holder dig oppe, når du står på gulvet?
* Atmosfæren er ca. **100 km** tyk. Månen er ca. **380.000 km** væk. Hvorfor er det sværeste alligevel at komme op gennem de første 100 km?

## Opsendelse fuldført! @showdialog

Godt gået, pilot! 🚀 Du er i rummet.

Næste mission: **Flyvning til Månen**.
Dit spil følger med. 🧳
