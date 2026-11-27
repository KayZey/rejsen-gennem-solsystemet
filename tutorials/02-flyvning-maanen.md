# Flyvning til Månen

## Flyvning til Månen ✈️ @showdialog

Du er i rummet! Nu skal du flyve til **Månen**. 🌕

Du styrer selv **farten**:
* **B** = speed op 🔥
* **A** = brems 🛑

Begge dele koster **brændstof**. Undervejs kommer der **asteroider** ☄️ og **brændstofdunke** ⛽.
Og husk: Når du når Månen, skal du have **bremset**, ellers flyver du forbi!

💡 Prøv selv først. Sidder du fast? Så tryk på **pæren**.

## Trin 1: Hvor skal du hen?

Tre nye variabler skal huske rejsen:
* **maal** er stedet, du flyver hen til. **1** betyder Månen.
* **afstand** er, hvor langt der er tilbage.
* **fart** er, hvor hurtigt du flyver.

**1.** Lav de tre variabler i ``||variables:Variables||``: **maal**, **afstand** og **fart**.

**2.** Find **rumskib top ≤ 0**-blokken (der hvor du kommer ud i rummet). Læg disse blokke ind nederst:
* ``||variables:set maal to||``: **1**
* ``||variables:set afstand to||``: **20**
* ``||variables:set fart to||``: **1**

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
            // @highlight
            maal = 1
            // @highlight
            afstand = 20
            // @highlight
            fart = 1
        }
    }
})
let rumskib: Sprite = null
let fase = 0
let afstand = 0
let fart = 0
let maal = 0
```

## Trin 2: Asteroider ☄️

Asteroiderne kommer oppefra. De må kun komme under flyvningen (**fase = 0**).

**1.** Åbn ``||game:Game||``. Træk ``||game:on game update every 500 ms||`` ud. Skriv **1500**.

**2.** Læg en **if**-blok ind: **fase = 0**.

**3.** Åbn ``||sprites:Sprites||``. Læg ``||sprites:set projectile to projectile from side||`` ind i **if**.
Omdøb **projectile** til **asteroide**. Tegn en asteroide.
Skriv **vx = 0** og **vy = 50**. (Den falder nedad.)

**4.** ``||sprites:set mySprite x to||``: **asteroide**, **x**, ``||math:pick random 0 to 10||`` fra **10** til **150**.

**5.** ``||sprites:set mySprite kind to||``: **asteroide**, **Enemy**.

```blocks
// @highlight
game.onUpdateInterval(1500, function () {
    if (fase == 0) {
        asteroide = sprites.createProjectileFromSide(img`
        . . . e e e e . . .
        . . e d d d e e . .
        . e d d c d d d e .
        e d d d d d c d d e
        e d c d d d d d d e
        e d d d d c d d d e
        e d d c d d d d e .
        . e d d d d d e e .
        . . e e d d e e . .
        . . . . e e e . . .
        `, 0, 50)
        asteroide.x = randint(10, 150)
        asteroide.setKind(SpriteKind.Enemy)
    }
})
let asteroide: Sprite = null
let fase = 0
```

## Trin 3: Bang! 💥

**1.** Træk ``||sprites:on sprite of kind Player overlaps otherSprite of kind Player||`` ud. Skift det sidste **Player** til **Enemy**.

**2.** Læg ``||sprites:destroy mySprite||`` ind. Træk **otherSprite** ned, og slip den oven på navnet.

**3.** Læg ``||info:change life by -1||`` og ``||scene:camera shake||`` ind under.

```blocks
// @highlight
sprites.onOverlap(SpriteKind.Player, SpriteKind.Enemy, function (sprite, otherSprite) {
    sprites.destroy(otherSprite)
    info.changeLifeBy(-1)
    scene.cameraShake(4, 500)
})
```

## Trin 4: Brændstofdunke ⛽

Lav brændstofdunke på samme måde som asteroiderne:

**1.** En ny ``||game:on game update every 500 ms||``: **2500**. Med en **if**-blok: **fase = 0**.

**2.** ``||sprites:set projectile to projectile from side||``: Lav en **ny variabel**: **dunk**. Tegn en dunk. **vx = 0**, **vy = 40**.

**3.** Tilfældig **x** fra **10** til **150**, og kind **Food**.

```blocks
// @highlight
game.onUpdateInterval(2500, function () {
    if (fase == 0) {
        dunk = sprites.createProjectileFromSide(img`
        . . 2 2 2 2 . .
        . 2 2 2 2 2 2 .
        . 2 5 5 5 5 2 .
        . 2 5 2 2 5 2 .
        . 2 5 5 5 5 2 .
        . 2 5 2 2 2 2 .
        . 2 5 2 2 2 2 .
        . 2 2 2 2 2 2 .
        `, 0, 40)
        dunk.x = randint(10, 150)
        dunk.setKind(SpriteKind.Food)
    }
})
let dunk: Sprite = null
let fase = 0
```

## Trin 5: Tank op

**1.** En ny ``||sprites:on sprite of kind Player overlaps otherSprite of kind Player||``. Skift det sidste **Player** til **Food**.

**2.** ``||sprites:destroy mySprite||`` med **otherSprite**.

**3.** ``||info:change score by 1||``: Skriv **5**. Så får du 5 brændstof.

```blocks
// @highlight
sprites.onOverlap(SpriteKind.Player, SpriteKind.Food, function (sprite, otherSprite) {
    sprites.destroy(otherSprite)
    info.changeScoreBy(5)
})
```

## Sådan flyver et rumskib @showdialog

Husker du opsendelsen? Uden tyngdekraft fløj raketten bare **videre af sig selv**. 🚀

Sådan er det også i rummet:
* Når rumskibet flyver, **bliver det ved** med samme fart. Det koster **intet** brændstof.
* Motoren bruges kun til at **speede op** og **bremse**. Det koster brændstof.

Hvert sekund kommer du **fart** tættere på Månen. Med fart 3 kommer du altså 3 tættere hvert sekund.

## Trin 6: Flyvningen 🧭

**1.** En ny ``||game:on game update every 500 ms||``: **1000** (1 sekund). Med en **if**-blok: **fase = 0**.

**2.** Læg ``||variables:set afstand to||`` ind i **if**. Byg **afstand − fart**:
Åbn ``||math:Math||``. Træk ``||math:0 - 0||`` ind. Sæt den runde ``||variables:afstand||`` i det første hul og ``||variables:fart||`` i det andet.

**3.** Læg ``||sprites:mySprite say :) for 500 ms||`` ind: **rumskib**, **1000** ms.
Rumskibet skal vise både afstand og fart. Åbn ``||text:Text||`` (under **Advanced**), og træk ``||text:join||`` ind på **:)**.
Klik på **+**, så der er 3 huller: ``||variables:afstand||``, teksten **" fart:"** og ``||variables:fart||``.

Flyv rundt. Tæller afstanden ned?

```blocks
// @highlight
game.onUpdateInterval(1000, function () {
    if (fase == 0) {
        afstand = afstand - fart
        rumskib.sayText("" + afstand + " fart:" + fart, 1000, false)
    }
})
let rumskib: Sprite = null
let fase = 0
let afstand = 0
let fart = 0
```

## Trin 7: Speed op 🔥

**1.** Åbn ``||controller:Controller||``. Træk ``||controller:on A button pressed||`` ud. Skift **A** til **B**.

**2.** Læg en **if**-blok ind: **fase = 0**. Inden i: en **if**-blok: **score > 0** (der er brændstof).

**3.** Læg disse blokke ind i den inderste **if**:
* ``||variables:change fart by 1||``
* ``||info:change score by -1||``

Tryk på **B** et par gange. Stiger farten? Hvad sker der med asteroiderne?

```blocks
// @highlight
controller.B.onEvent(ControllerButtonEvent.Pressed, function () {
    if (fase == 0) {
        if (info.score() > 0) {
            fart += 1
            info.changeScoreBy(-1)
        }
    }
})
let fase = 0
let fart = 0
```

## Trin 8: Brems 🛑

Bremsen er raketmotoren på **A**, men nu i rummet (**fase = 0**).

**1.** Find ``||controller:on A button pressed||`` fra opsendelsen.

**2.** Højreklik på **if fase = 1**-blokken, og vælg **Duplicate**. Læg kopien ind i A-munden under den første. Skift **1** til **0**.

**3.** I kopien: Slet blokkene **set rumskib ay** og **change rumskib vy**. Læg i stedet en **if**-blok ind: **fart > 0** (man kan ikke bremse mere end til 0).

**4.** Inden i **fart > 0**: ``||variables:change fart by 1||`` med **-1**. Flyt ``||info:change score by -1||`` herind.

```blocks
controller.A.onEvent(ControllerButtonEvent.Pressed, function () {
    if (fase == 1) {
        if (info.score() > 0) {
            rumskib.ay = 120
            rumskib.vy += -30
            info.changeScoreBy(-1)
        }
    }
    // @highlight
    if (fase == 0) {
        if (info.score() > 0) {
            if (fart > 0) {
                fart += -1
                info.changeScoreBy(-1)
            }
        }
    }
})
let rumskib: Sprite = null
let fase = 0
let fart = 0
```

## Trin 9: Tom for brændstof

Hvis brændstoffet slipper op, kan du hverken speede op eller bremse. Så får du nødbrændstof, men det koster et liv.

Læg en **if**-blok ind i flyvnings-blokken (**on game update every 1000 ms**): **score ≤ 0**. Inden i:
* ``||game:splash||``: **Tom for brændstof!**
* ``||info:change life by -1||``
* ``||info:set score to||``: **10**

```blocks
game.onUpdateInterval(1000, function () {
    if (fase == 0) {
        afstand = afstand - fart
        rumskib.sayText("" + afstand + " fart:" + fart, 1000, false)
        // @highlight
        if (info.score() <= 0) {
            game.splash("Tom for brændstof!")
            info.changeLifeBy(-1)
            info.setScore(10)
        }
    }
})
let rumskib: Sprite = null
let fase = 0
let afstand = 0
let fart = 0
```

## Ankomst-blokken @showdialog

Når **afstand** når **0**, er du ved Månen. Men kun hvis du har **bremset**! 🛑

* Er **fart større end 2**, flyver du **forbi**. Så må du vende om, og der kommer **10** ekstra afstand på.
* Er farten **2 eller mindre**, er du **fremme**. 🌕

Det bygger vi i en **ankomst-blok**. Den bliver vigtig: Hver gang du når en ny planet, lægger du en ny **hvis maal = …**-blok ind i den.

## Trin 10: Fremme ved Månen 🌕

**1.** Læg en **if**-blok ind nederst i flyvnings-blokken: **afstand ≤ 0**. Det er **ankomst-blokken**.

**2.** Læg en ``||logic:if true then else||`` ind i den: **fart > 2**.

**3.** Øverst (for hurtigt):
* ``||game:splash||``: **For hurtigt! Du fløj forbi.**
* ``||variables:set afstand to||``: **10**

**4.** Under **else** (fremme):
* To ``||sprites:destroy all sprites of kind||``: **Enemy** og **Food** (ryd skærmen)
* En **if**-blok: **maal = 1**. Inden i: ``||game:splash||`` **Du er fremme ved Månen!** og ``||variables:set fase to||`` **2**

Flyv hele vejen. Kan du bremse i tide?

```blocks
game.onUpdateInterval(1000, function () {
    if (fase == 0) {
        afstand = afstand - fart
        rumskib.sayText("" + afstand + " fart:" + fart, 1000, false)
        if (info.score() <= 0) {
            game.splash("Tom for brændstof!")
            info.changeLifeBy(-1)
            info.setScore(10)
        }
        // @highlight
        if (afstand <= 0) {
            if (fart > 2) {
                game.splash("For hurtigt! Du fløj forbi.")
                afstand = 10
            } else {
                sprites.destroyAllSpritesOfKind(SpriteKind.Enemy)
                sprites.destroyAllSpritesOfKind(SpriteKind.Food)
                if (maal == 1) {
                    game.splash("Du er fremme ved Månen!")
                    fase = 2
                }
            }
        }
    }
})
let rumskib: Sprite = null
let fase = 0
let afstand = 0
let fart = 0
let maal = 0
```

## Regn efter 🧮 @showdialog

Månen er **20** væk. **tid = strækning ÷ fart**

* Hvor lang tid tager turen med **fart 1**? Og med **fart 4**?
* Du starter med fart 1. Hvor meget brændstof koster det at speede op til **fart 4** og bremse ned til **fart 2** igen?
* Hvad er bedst: hurtigt og dyrt, eller langsomt og billigt? Hvad betyder asteroiderne for jeres valg?

## 🔬 Tænk dybere @showdialog

**Snak med din makker:**
* Hvorfor bruger rumskibet **ikke** brændstof, når det bare flyver ligeud?
* Hvorfor skal man bruge lige så meget brændstof på at **bremse** som på at speede op?
* Apollo-astronauterne var ca. **3 dage** om at flyve de ca. **380.000 km** til Månen. Hvor mange km fløj de i timen? (Brug lommeregner.)

## Flyvning fuldført! @showdialog

Godt flyvet! 🌕 Du er fremme ved Månen.

Næste mission: **Månelanding**. Dit spil følger med. 🧳

```template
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
let fase = 1
controller.A.onEvent(ControllerButtonEvent.Pressed, function () {
    if (fase == 1) {
        if (info.score() > 0) {
            rumskib.ay = 120
            rumskib.vy += -30
            info.changeScoreBy(-1)
        }
    }
})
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
```
