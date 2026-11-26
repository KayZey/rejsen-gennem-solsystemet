# Flyvning til Månen

## Flyvning til Månen ✈️ @showdialog

Du er i rummet! Nu skal du flyve til **Månen**. 🌕

Undervejs kommer der **asteroider** ☄️ og **brændstofdunke** ⛽.
Flyvningen bruger brændstof. Hvis det slipper op, mister du et liv.

Over dit rumskib kan du se, hvor langt der er tilbage.

💡 Prøv selv først. Sidder du fast? Så tryk på **pæren**.

## Trin 1: Hvor skal du hen?

To nye variabler skal huske rejsen:
* **maal** er stedet, du flyver hen til. **1** betyder Månen.
* **afstand** er, hvor langt der er tilbage.

**1.** Lav de to variabler i ``||variables:Variables||``: **maal** og **afstand**.

**2.** Find **rumskib top ≤ 0**-blokken (der hvor du kommer ud i rummet).
Læg ``||variables:set maal to||`` (**1**) og ``||variables:set afstand to||`` (**20**) ind nederst.

```blocks
game.onUpdate(function () {
    if (fase == 1) {
        if (rumskib.top <= 0) {
            rumskib.ay = 0
            rumskib.vy = 0
            scene.setBackgroundColor(15)
            effects.starField.startScreenEffect()
            controller.moveSprite(rumskib, 100, 100)
            game.splash("Du er i rummet!")
            fase = 0
            // @highlight
            maal = 1
            // @highlight
            afstand = 20
        }
    }
})
let rumskib: Sprite = null
let fase = 0
let maal = 0
let afstand = 0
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

## Trin 6: Flyvningen 🧭

Hvert sekund kommer du tættere på. Og hvert sekund bruger du brændstof.

**1.** En ny ``||game:on game update every 500 ms||``: **1000** (1 sekund). Med en **if**-blok: **fase = 0**.

**2.** Læg disse blokke ind i **if**:
* ``||variables:change afstand by 1||``: **-1**
* ``||info:change score by -1||`` (brændstof bruges)
* ``||sprites:mySprite say :) for 500 ms||``: **rumskib**. Sæt den runde ``||variables:afstand||`` ind på **:)**. Skriv **1000** ms.

Flyv rundt. Tæller afstanden ned?

```blocks
// @highlight
game.onUpdateInterval(1000, function () {
    if (fase == 0) {
        afstand += -1
        info.changeScoreBy(-1)
        rumskib.sayText(afstand, 1000, false)
    }
})
let rumskib: Sprite = null
let fase = 0
let afstand = 0
```

## Trin 7: Tom for brændstof

Læg en **if**-blok ind i flyvnings-blokken: **score ≤ 0**. Læg disse blokke ind:
* ``||game:splash||``: **Tom for brændstof!**
* ``||info:change life by -1||``
* ``||info:set score to||``: **10** (nødbrændstof)

```blocks
game.onUpdateInterval(1000, function () {
    if (fase == 0) {
        afstand += -1
        info.changeScoreBy(-1)
        rumskib.sayText(afstand, 1000, false)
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
```

## Ankomst-blokken @showdialog

Nu skal spillet vide, hvad der sker, når **afstand** når **0**.

Det bygger vi i en **ankomst-blok**. 🛬
Den bliver vigtig, for hver gang du når en ny planet, lægger du en ny **hvis maal = …**-blok ind i den.

## Trin 8: Fremme ved Månen 🌕

**1.** Læg en **if**-blok ind i flyvnings-blokken: **afstand ≤ 0**. Det er **ankomst-blokken**.

**2.** Ryd skærmen: To ``||sprites:destroy all sprites of kind||``: **Enemy** og **Food**.

**3.** Læg en **if**-blok ind under: **maal = 1** (Månen). Læg disse blokke ind:
* ``||game:splash||``: **Du er fremme ved Månen!**
* ``||variables:set fase to||``: **2**

Flyv hele vejen. Kommer du frem?

```blocks
game.onUpdateInterval(1000, function () {
    if (fase == 0) {
        afstand += -1
        info.changeScoreBy(-1)
        rumskib.sayText(afstand, 1000, false)
        if (info.score() <= 0) {
            game.splash("Tom for brændstof!")
            info.changeLifeBy(-1)
            info.setScore(10)
        }
        // @highlight
        if (afstand <= 0) {
            sprites.destroyAllSpritesOfKind(SpriteKind.Enemy)
            sprites.destroyAllSpritesOfKind(SpriteKind.Food)
            if (maal == 1) {
                game.splash("Du er fremme ved Månen!")
                fase = 2
            }
        }
    }
})
let rumskib: Sprite = null
let fase = 0
let afstand = 0
let maal = 0
```

## 🔬 Tænk dybere @showdialog

**Snak med din makker:**
* Hvorfor bruger rumskibet brændstof hele tiden i jeres spil? Bruger et rigtigt rumskib brændstof hele vejen til Månen? Hvorfor eller hvorfor ikke?
* Månen er ca. **380.000 km** væk. Apollo-astronauterne var ca. **3 dage** om turen. Hvor mange km fløj de i timen? (Brug lommeregner.)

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
rumskib.setStayInScreen(true)
info.setLife(3)
info.setScore(30)
let fase = 1
rumskib.ay = 120
controller.A.onEvent(ControllerButtonEvent.Pressed, function () {
    if (fase == 1) {
        if (info.score() > 0) {
            rumskib.vy += -30
            info.changeScoreBy(-1)
        }
    }
})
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
        if (info.score() <= 0) {
            if (rumskib.bottom >= 119) {
                game.splash("Ikke nok fart! Prøv igen.")
                info.changeLifeBy(-1)
                info.setScore(30)
            }
        }
    }
})
```
