# Opsendelse fra Jorden

## Rejsen gennem solsystemet 🚀 @showdialog

Velkommen, pilot! Nu bygger du **dit eget rumspil**.
Spillet vokser hele vejen gennem rejsen: fra Jorden, forbi Månen og Mars, helt ud til Neptun.

Det, du laver nu, følger **med** til næste mission. 🧳

I dag skal din raket **lette** fra Jorden og komme op i rummet.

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
```

## Trin 3: På affyringsrampen

Raketten skal stå nederst på skærmen, på sin **affyringsrampe**.

Læg ``||sprites:set mySprite position to x 0 y 0||`` ind under. Vælg **rumskib**.
Skriv **x = 80** og **y = 105**.

💡 **x** er hvor langt til højre. **y** er hvor langt nede. Skærmen er 120 høj, så 105 er helt nede.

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
// @highlight
rumskib.setPosition(80, 105)
```

## Trin 4: Liv og brændstof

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

## Trin 5: Variablen fase

Åbn ``||variables:Variables||``. Klik på **Make a Variable...** Skriv **fase**. Klik **OK**.

Læg ``||variables:set fase to 0||`` nederst i ``||loops:on start||``. Skriv **1**.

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
info.setLife(3)
info.setScore(30)
// @highlight
let fase = 1
```

## Fart og tyngdekraft @showdialog

Raketten har en **fart** op og ned. Den hedder **vy**. 🏃

* **vy = 0**: Raketten står stille.
* **vy er minus**, fx **-30**: Raketten bevæger sig **op**. ⬆️
* **vy er plus**, fx **30**: Raketten bevæger sig **ned**. ⬇️

**Tyngdekraften** hedder **ay**. 🌍
Den trækker hele tiden lidt i farten, så raketten bliver trukket **nedad**.
Jo større **ay** er, jo stærkere trækker den.

⚠️ I rullemenuerne hedder de **vy (velocity y)** og **ay (acceleration y)**. Pas på ikke at vælge **vx** eller **ax**!

## Trin 6: Raketmotoren 🔥

Hvert tryk på **A** skal give raketten et **puf** opad.

**1.** Åbn ``||controller:Controller||``. Træk ``||controller:on A button pressed||`` ud. Det er en **mund**. 👄

**2.** Åbn ``||sprites:Sprites||``. Læg ``||sprites:change mySprite x by 0||`` ind i munden.
Vælg **rumskib**. Klik på **x**, og vælg **vy (velocity y)**. ⚠️ Ikke vx eller ax! Skriv **-30**.

Tryk på **A**. Hvad sker der med raketten? Hvorfor stopper den ikke?

```blocks
// @highlight
controller.A.onEvent(ControllerButtonEvent.Pressed, function () {
    rumskib.vy += -30
})
let rumskib: Sprite = null
```

## Trin 7: Tyngdekraften 🌍

Lige nu flyver raketten bare videre. Det er, fordi der ingen tyngdekraft er.
Når raketten letter fra rampen, skal tyngdekraften begynde at trække i den.

Læg ``||sprites:set mySprite x to 0||`` ind i A-munden, **over** **change vy**.
Vælg **rumskib** og **ay (acceleration y)**. Skriv **120**.

🌍 120 er Jordens tyngdekraft i spillet.

Tryk på **A** en gang. Hvad sker der nu? Tryk mange gange hurtigt. Kan du komme op?

```blocks
controller.A.onEvent(ControllerButtonEvent.Pressed, function () {
    // @highlight
    rumskib.ay = 120
    rumskib.vy += -30
})
let rumskib: Sprite = null
```

## Trin 8: Motoren bruger brændstof ⛽

Hvert puf skal koste 1 brændstof. Og når brændstoffet er brugt, virker motoren ikke.

**1.** Læg en **if**-blok ind i A-munden: **score > 0** (der er brændstof tilbage).
Byg den med ``||logic:0 = 0||``. Klik på **=**, og vælg **>** (større end). Spidsen peger mod det mindste tal. Sæt den runde ``||info:score||`` ind i det første hul.

**2.** Flyt de to blokke fra før ind i **if**.

**3.** Læg ``||info:change score by -1||`` ind under dem.

```blocks
controller.A.onEvent(ControllerButtonEvent.Pressed, function () {
    // @highlight
    if (info.score() > 0) {
        rumskib.ay = 120
        rumskib.vy += -30
        // @highlight
        info.changeScoreBy(-1)
    }
})
let rumskib: Sprite = null
```

## Trin 9: Kun ved opsendelsen

Motoren skal kun virke, mens raketten letter (**fase = 1**).

Læg en ny **if**-blok **uden om** den, du har: **fase = 1**.

💡 Træk den nye **if**-blok ud. Træk så den gamle **if**-blok ind i munden på den nye. Læg den nye ind i A-munden.

```blocks
controller.A.onEvent(ControllerButtonEvent.Pressed, function () {
    // @highlight
    if (fase == 1) {
        if (info.score() > 0) {
            rumskib.ay = 120
            rumskib.vy += -30
            info.changeScoreBy(-1)
        }
    }
})
let rumskib: Sprite = null
let fase = 0
```

## Trin 10: Er du i rummet? 🌌

Når raketten når toppen af skærmen, er den ude af atmosfæren.

**1.** Åbn ``||game:Game||``. Træk ``||game:on game update||`` ud. Den tjekker igen og igen. 👄

**2.** Læg en **if**-blok ind: **fase = 1**.

**3.** Læg en **if**-blok inden i: **rumskib top ≤ 0** (toppen af raketten rammer kanten).
Sæt den runde ``||sprites:mySprite x||`` ind. Vælg **rumskib** og **top**. Vælg **≤** (mindre end eller lig med).

**4.** Læg ``||game:splash||`` ind: **Du er i rummet!**

```blocks
// @highlight
game.onUpdate(function () {
    if (fase == 1) {
        if (rumskib.top <= 0) {
            game.splash("Du er i rummet!")
        }
    }
})
let rumskib: Sprite = null
let fase = 0
```

## Trin 11: Klar til rummet

I rummet er der ingen tyngdekraft, og du skal kunne styre med pilene.
Læg disse blokke ind under **splash**. 🏷️ Vælg **rumskib**, hvor du kan.

* ``||sprites:set mySprite x to||``: **ay (acceleration y)**, **0** (ingen tyngdekraft)
* ``||sprites:set mySprite x to||``: **vy (velocity y)**, **0** (stå stille)
* ``||sprites:set mySprite stay in screen||``: **ON**
* ``||controller:move mySprite with buttons||``
* ``||scene:set background color to||``: **sort**
* ``||scene:start screen star field effect||`` ⭐
* ``||variables:set fase to||``: **0** (nu flyver du)

```blocks
game.onUpdate(function () {
    if (fase == 1) {
        if (rumskib.top <= 0) {
            game.splash("Du er i rummet!")
            // @highlight
            rumskib.ay = 0
            // @highlight
            rumskib.vy = 0
            // @highlight
            rumskib.setStayInScreen(true)
            // @highlight
            controller.moveSprite(rumskib, 100, 100)
            // @highlight
            scene.setBackgroundColor(15)
            // @highlight
            effects.starField.startScreenEffect()
            // @highlight
            fase = 0
        }
    }
})
let rumskib: Sprite = null
let fase = 0
```

## Trin 12: Styrt! Prøv igen 💥

Hvis brændstoffet slipper op for tidligt, falder raketten ned under skærmen.
Så skal du prøve igen.

**1.** Læg en ny **if**-blok nederst i **fase = 1**-blokken: **rumskib top > 120** (raketten er faldet ud af skærmen).

**2.** Læg disse blokke ind:
* ``||game:splash||``: **Raketten faldt ned! Prøv igen.**
* ``||info:change life by -1||``
* ``||info:set score to||``: **30** (nyt brændstof)
* ``||sprites:set mySprite position to||``: **rumskib**, **x = 80**, **y = 105** (tilbage på rampen)
* ``||sprites:set mySprite x to||``: **rumskib**, **vy (velocity y)**, **0**
* ``||sprites:set mySprite x to||``: **rumskib**, **ay (acceleration y)**, **0**

```blocks
game.onUpdate(function () {
    if (fase == 1) {
        if (rumskib.top <= 0) {
            game.splash("Du er i rummet!")
            rumskib.ay = 0
            rumskib.vy = 0
            rumskib.setStayInScreen(true)
            controller.moveSprite(rumskib, 100, 100)
            scene.setBackgroundColor(15)
            effects.starField.startScreenEffect()
            fase = 0
        }
        // @highlight
        if (rumskib.top > 120) {
            game.splash("Raketten faldt ned! Prøv igen.")
            info.changeLifeBy(-1)
            info.setScore(30)
            rumskib.setPosition(80, 105)
            rumskib.vy = 0
            rumskib.ay = 0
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
* I trin 6 fløj raketten bare videre, når der ikke var tyngdekraft. Hvorfor stoppede den ikke af sig selv?
* Hvorfor bruger en rigtig raket det meste af sit brændstof lige i starten?
* Atmosfæren er ca. **100 km** tyk. Månen er ca. **380.000 km** væk. Hvorfor er det sværeste alligevel at komme op gennem de første 100 km?

## Opsendelse fuldført! @showdialog

Godt gået, pilot! 🚀 Du er i rummet.

Næste mission: **Flyvning til Månen**.
Dit spil følger med. 🧳
