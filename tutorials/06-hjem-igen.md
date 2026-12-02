# Hjem igen

## Hjem igen 🌍 @showdialog

Missionen på Månen er klaret. Nu skal du **hjem til Jorden**!

Den sværeste del er turen **ned gennem atmosfæren**:
* Jordens **tyngdekraft** trækker dig hurtigere og hurtigere ned.
* Flyver du for hurtigt gennem luften, bliver **varmeskjoldet** meget varmt. 🔥
* Tæt på Jorden skal du folde **faldskærmen** ud. 🪂

**A** = brems 🛑 **B** = faldskærm 🪂

**fase = 5** betyder, at du flyver hjem.

💡 Prøv selv først. Sidder du fast? Så tryk på **pæren**.

## Trin 1: Farvel til Månen

Find **maalinger = 5**-blokken i saml-blokken. Læg disse blokke ind **under** ``||variables:set fase to 5||``:

**1.** ``||game:splash||``: **Mission: Flyv hjem til Jorden!**

**2.** ``||sprites:destroy mySprite||``: **astronaut** (hun er inde i rumskibet). Og en til: **maaneflade**.

**3.** ``||scene:end screen effect||`` (stjernerne forsvinder).

**4.** ``||scene:set background color to||``: **lyseblå**. Du er i Jordens atmosfære.

**5.** ``||sprites:set mySprite position to||``: **rumskib**, **x = 80**, **y = 50**.

```blocks
sprites.onOverlap(SpriteKind.Player, SpriteKind.Projectile, function (sprite, otherSprite) {
    sprites.destroy(otherSprite)
    if (fase == 4) {
        maalinger += 1
        if (maalinger == 5) {
            game.splash("Alle 5 målinger er taget!")
            info.changeLifeBy(1)
            sprites.destroy(skygge)
            fase = 5
            // @highlight
            game.splash("Mission: Flyv hjem til Jorden!")
            // @highlight
            sprites.destroy(astronaut)
            // @highlight
            sprites.destroy(maaneflade)
            // @highlight
            effects.starField.endScreenEffect()
            // @highlight
            scene.setBackgroundColor(9)
            // @highlight
            rumskib.setPosition(80, 50)
        }
    }
    if (fase == 3) {
        sten += 1
        if (sten == 5) {
            game.splash("Du har samlet 5 månesten!")
            info.changeLifeBy(1)
            fase = 4
            // @highlight
            game.splash("Mission: Mål temperaturen 5 steder!")
            temp = 20
            maalinger = 0
            skygge = sprites.create(img`
                c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c
                c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c
                c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c
                c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c
                c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c
                c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c
                c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c
                c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c
                c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c
                c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c
                c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c
                c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c
                c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c
                c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c
                c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c
                c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c
                c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c
                c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c
                c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c
                c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c
                c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c
                c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c
                c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c
                c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c
                c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c
                c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c
                c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c
                c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c
                c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c
                c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c
                c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c
                c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c
                c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c
                c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c
                c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c
                c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c
                c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c
                c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c
                c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c
                c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c
                `, SpriteKind.Player)
            skygge.setPosition(110, 80)
            skygge.setFlag(SpriteFlag.Ghost, true)
            skygge.z = -1
            for (let index = 0; index < 5; index++) {
                maaling = sprites.create(img`
                    . . 1 1 . .
                    . 1 2 2 1 .
                    . 1 2 2 1 .
                    . 1 2 2 1 .
                    1 2 2 2 2 1
                    1 2 2 2 2 1
                    . 1 1 1 1 .
                    `, SpriteKind.Projectile)
                maaling.setPosition(randint(10, 150), randint(30, 75))
            }
        }
    }
})
let fase = 0
let sten = 0
let temp = 0
let maalinger = 0
let skygge: Sprite = null
let maaling: Sprite = null
let astronaut: Sprite = null
let maaneflade: Sprite = null
let rumskib: Sprite = null
```

## Trin 2: Klar til landing

Læg disse blokke ind under positions-blokken:
* ``||info:set score to||`` **15** (brændstof til at bremse)
* Ny variabel: **hoejde**. ``||variables:set hoejde to||`` **60** (km over havet)
* ``||variables:set fart to||`` **3**
* Ny variabel: **varme**. ``||variables:set varme to||`` **0**
* Ny variabel: **faldskaerm**. ``||variables:set faldskaerm to||`` **0** (0 = ikke ude endnu)

```blocks
sprites.onOverlap(SpriteKind.Player, SpriteKind.Projectile, function (sprite, otherSprite) {
    sprites.destroy(otherSprite)
    if (fase == 4) {
        maalinger += 1
        if (maalinger == 5) {
            game.splash("Alle 5 målinger er taget!")
            info.changeLifeBy(1)
            sprites.destroy(skygge)
            fase = 5
            game.splash("Mission: Flyv hjem til Jorden!")
            sprites.destroy(astronaut)
            sprites.destroy(maaneflade)
            effects.starField.endScreenEffect()
            scene.setBackgroundColor(9)
            rumskib.setPosition(80, 50)
            // @highlight
            info.setScore(15)
            // @highlight
            hoejde = 60
            // @highlight
            fart = 3
            // @highlight
            varme = 0
            // @highlight
            faldskaerm = 0
        }
    }
    if (fase == 3) {
        sten += 1
        if (sten == 5) {
            game.splash("Du har samlet 5 månesten!")
            info.changeLifeBy(1)
            fase = 4
            game.splash("Mission: Mål temperaturen 5 steder!")
            temp = 20
            maalinger = 0
            skygge = sprites.create(img`
                c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c
                c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c
                c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c
                c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c
                c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c
                c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c
                c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c
                c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c
                c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c
                c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c
                c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c
                c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c
                c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c
                c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c
                c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c
                c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c
                c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c
                c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c
                c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c
                c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c
                c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c
                c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c
                c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c
                c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c
                c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c
                c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c
                c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c
                c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c
                c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c
                c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c
                c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c
                c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c
                c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c
                c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c
                c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c
                c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c
                c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c
                c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c
                c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c
                c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c
                `, SpriteKind.Player)
            skygge.setPosition(110, 80)
            skygge.setFlag(SpriteFlag.Ghost, true)
            skygge.z = -1
            for (let index = 0; index < 5; index++) {
                maaling = sprites.create(img`
                    . . 1 1 . .
                    . 1 2 2 1 .
                    . 1 2 2 1 .
                    . 1 2 2 1 .
                    1 2 2 2 2 1
                    1 2 2 2 2 1
                    . 1 1 1 1 .
                    `, SpriteKind.Projectile)
                maaling.setPosition(randint(10, 150), randint(30, 75))
            }
        }
    }
})
let fase = 0
let sten = 0
let temp = 0
let maalinger = 0
let skygge: Sprite = null
let maaling: Sprite = null
let astronaut: Sprite = null
let maaneflade: Sprite = null
let rumskib: Sprite = null
let hoejde = 0
let fart = 0
let varme = 0
let faldskaerm = 0
```

## Trin 3: Ned mod Jorden ⬇️

Det ligner flyvningen til Månen. Men nu tæller **hoejde** ned, og tyngdekraften giver mere **fart**.

**1.** En ny ``||game:on game update every 500 ms||``. Skriv **1000**. Læg en **if**-blok ind: **fase = 5**.

**2.** Inden i:
* ``||variables:set hoejde to||``: **hoejde − fart**. Brug ``||math:0 - 0||``.
* En **if**-blok: **faldskaerm = 0**. Inden i: ``||variables:change fart by 1||``. (Tyngdekraften trækker.)
* En ``||logic:if true then else||``: **fart > 5**. Øverst: ``||variables:change varme by||`` **25** 🔥. Under **else**: ``||variables:change varme by||`` **-10**.
* En **if**-blok: **varme < 0**. Inden i: ``||variables:set varme to||`` **0**.

```blocks
// @highlight
game.onUpdateInterval(1000, function () {
    if (fase == 5) {
        hoejde = hoejde - fart
        if (faldskaerm == 0) {
            fart += 1
        }
        if (fart > 5) {
            varme += 25
        } else {
            varme += -10
        }
        if (varme < 0) {
            varme = 0
        }
    }
})
let fase = 0
let hoejde = 0
let fart = 0
let varme = 0
let faldskaerm = 0
```

## Trin 4: Se, hvor du er

Læg disse blokke ind under **varme < 0**-blokken:

**1.** ``||sprites:set mySprite x to||``: **rumskib**, **y**. Som tal: ``||math:0 - 0||`` med **110 − hoejde**. Så falder rumskibet ned ad skærmen.

**2.** ``||sprites:mySprite say :) for 500 ms||``: **rumskib**, **1000 ms**. Byg teksten med ``||text:join||``:
**hoejde**, ** km fart:**, **fart**, ** varme:**, **varme**, **%**. Klik på **+** for at få flere felter.

```blocks
game.onUpdateInterval(1000, function () {
    if (fase == 5) {
        hoejde = hoejde - fart
        if (faldskaerm == 0) {
            fart += 1
        }
        if (fart > 5) {
            varme += 25
        } else {
            varme += -10
        }
        if (varme < 0) {
            varme = 0
        }
        // @highlight
        rumskib.y = 110 - hoejde
        // @highlight
        rumskib.sayText("" + hoejde + " km fart:" + fart + " varme:" + varme + "%", 1000, false)
    }
})
let rumskib: Sprite = null
let fase = 0
let hoejde = 0
let fart = 0
let varme = 0
let faldskaerm = 0
```

## Trin 5: Varmeskjold og landing

Læg to **if**-blokke ind under ``||sprites:say||``:

**1.** **varme ≥ 100**: ``||game:splash||`` **Varmeskjoldet blev for varmt!**, ``||info:change life by -1||``, ``||variables:set varme to||`` **0**, ``||variables:set fart to||`` **3**.

**2.** **hoejde ≤ 0** (du rammer havet). Inden i en ``||logic:if true then else||``: **fart ≤ 2**.
* Øverst: ``||game:splash||`` **Plask! Du landede i havet.** og ``||game:game over||`` (vælg **WIN** 🏆).
* Under **else**: ``||game:splash||`` **For hårdt nedslag!**, ``||info:change life by -1||``, **hoejde** til **20**, **fart** til **3**, **faldskaerm** til **0**.

```blocks
game.onUpdateInterval(1000, function () {
    if (fase == 5) {
        hoejde = hoejde - fart
        if (faldskaerm == 0) {
            fart += 1
        }
        if (fart > 5) {
            varme += 25
        } else {
            varme += -10
        }
        if (varme < 0) {
            varme = 0
        }
        rumskib.y = 110 - hoejde
        rumskib.sayText("" + hoejde + " km fart:" + fart + " varme:" + varme + "%", 1000, false)
        // @highlight
        if (varme >= 100) {
            game.splash("Varmeskjoldet blev for varmt!")
            info.changeLifeBy(-1)
            varme = 0
            fart = 3
        }
        // @highlight
        if (hoejde <= 0) {
            if (fart <= 2) {
                game.splash("Plask! Du landede i havet.")
                game.gameOver(true)
            } else {
                game.splash("For hårdt nedslag!")
                info.changeLifeBy(-1)
                hoejde = 20
                fart = 3
                faldskaerm = 0
            }
        }
    }
})
let rumskib: Sprite = null
let fase = 0
let hoejde = 0
let fart = 0
let varme = 0
let faldskaerm = 0
```

## Trin 6: Brems 🛑

Find ``||controller:on A button pressed||``. Find **fase = 0**-blokken (bremsen fra flyvningen).

**1.** Højreklik på den, og vælg **Duplicate**. Læg kopien nederst i A-munden.

**2.** I kopien: Skift **0** til **5**.

```blocks
controller.A.onEvent(ControllerButtonEvent.Pressed, function () {
    if (fase == 1) {
        if (info.score() > 0) {
            rumskib.ay = 120
            rumskib.vy += -30
            info.changeScoreBy(-1)
        }
    }
    if (fase == 2) {
        if (info.score() > 0) {
            rumskib.vy += -30
            info.changeScoreBy(-1)
        }
    }
    if (fase == 0) {
        if (info.score() > 0) {
            if (fart > 0) {
                fart += -1
                info.changeScoreBy(-1)
            }
        }
    }
    if (fase >= 3) {
        if (astronaut.bottom >= 100) {
            astronaut.vy = -50
        }
    }
    // @highlight
    if (fase == 5) {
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
let astronaut: Sprite = null
```

## Trin 7: Faldskærm 🪂

Find ``||controller:on B button pressed||``. Læg en ny **if**-blok ind nederst: **fase = 5**. Inden i:

**1.** En ``||logic:if true then else||``: **hoejde ≤ 20**.

**2.** Under **else** (højt oppe): ``||game:splash||`` **Luften er for tynd til faldskærmen!**

**3.** Øverst (tæt på Jorden): En ``||logic:if true then else||``: **fart ≤ 4**.
* Øverst: ``||variables:set faldskaerm to||`` **1**, ``||variables:set fart to||`` **2**, ``||game:splash||`` **Faldskærmen er ude!**
* Under **else**: ``||game:splash||`` **For hurtigt! Faldskærmen rev i stykker.** og ``||info:change life by -1||``.

```blocks
controller.B.onEvent(ControllerButtonEvent.Pressed, function () {
    if (fase == 0) {
        if (info.score() > 0) {
            fart += 1
            info.changeScoreBy(-1)
        }
    }
    // @highlight
    if (fase == 5) {
        if (hoejde <= 20) {
            if (fart <= 4) {
                faldskaerm = 1
                fart = 2
                game.splash("Faldskærmen er ude!")
            } else {
                game.splash("For hurtigt! Faldskærmen rev i stykker.")
                info.changeLifeBy(-1)
            }
        } else {
            game.splash("Luften er for tynd til faldskærmen!")
        }
    }
})
let fase = 0
let fart = 0
let hoejde = 0
let faldskaerm = 0
```

## 🔬 Forsøg: Den bedste landing @showdialog

Spil turen hjem flere gange med din makker. Skriv ned hver gang:
* Hvor meget **brændstof** havde I tilbage ved landingen?
* Hvor mange **liv** mistede I?

Hvad er jeres bedste plan? Hvornår skal man bremse, og hvornår skal faldskærmen ud?

## 🔬 Tænk dybere @showdialog

Jordens atmosfære er ca. **100 km** tyk. Ude i rummet er der næsten ingen luft.

**Snak med din makker:**
* Hvorfor bliver varmeskjoldet varmt? Gnid hænderne hurtigt mod hinanden. Hvad mærker I? 🔥
* Hvorfor virker faldskærmen ikke højt oppe? Og hvorfor kunne man ikke bruge den på Månen?
* Apollo-kapslerne landede i **havet**. Hvorfor tror I, at man valgte havet frem for land?

## Rejsen er fuldført! 🏆 @showdialog

Velkommen hjem, astronaut! 🌍

Du har lettet fra Jorden, fløjet til Månen, landet, gået på Månen, målt temperaturen og er kommet sikkert hjem.
Det er præcis det, astronauterne på **Apollo**-missionerne gjorde. 🚀

Vis dit spil til en klassekammerat. Kan de klare hele rejsen?

```template
let asteroide: Sprite = null
let dunk: Sprite = null
let afstand = 0
let fart = 0
let maaneflade: Sprite = null
let astronaut: Sprite = null
let maanesten: Sprite = null
let sten = 0
let skygge: Sprite = null
let maaling: Sprite = null
let temp = 0
let maalinger = 0
let varme = 0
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
    if (fase == 2) {
        if (info.score() > 0) {
            rumskib.vy += -30
            info.changeScoreBy(-1)
        }
    }
    if (fase == 0) {
        if (info.score() > 0) {
            if (fart > 0) {
                fart += -1
                info.changeScoreBy(-1)
            }
        }
    }
    if (fase >= 3) {
        if (astronaut.bottom >= 100) {
            astronaut.vy = -50
        }
    }
})
controller.B.onEvent(ControllerButtonEvent.Pressed, function () {
    if (fase == 0) {
        if (info.score() > 0) {
            fart += 1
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
            afstand = 20
            fart = 1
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
    if (fase == 2) {
        if (rumskib.bottom >= 100) {
            if (rumskib.vy < 20) {
                rumskib.ay = 0
                rumskib.vy = 0
                game.splash("Blød landing!")
                controller.moveSprite(rumskib, 0, 0)
                fase = 3
                game.splash("Mission: Saml 5 månesten!")
                rumskib.setFlag(SpriteFlag.Ghost, true)
                astronaut = sprites.create(img`
                    . . 1 1 1 1 . .
                    . 1 1 1 1 1 1 .
                    . 1 9 9 9 9 1 .
                    . 1 9 9 9 9 1 .
                    . 1 1 1 1 1 1 .
                    b 1 1 1 1 1 1 b
                    b 1 2 1 1 1 1 b
                    b 1 1 1 1 1 1 b
                    . 1 1 1 1 1 1 .
                    . 1 1 . . 1 1 .
                    . 1 1 . . 1 1 .
                    . c c . . c c .
                    `, SpriteKind.Player)
                astronaut.setPosition(rumskib.x, 80)
                astronaut.ay = 20
                astronaut.setStayInScreen(true)
                controller.moveSprite(astronaut, 60, 0)
                sten = 0
                for (let index = 0; index < 5; index++) {
                    maanesten = sprites.create(img`
                        . . b b b . .
                        . b d d b b .
                        b d d b b c b
                        b b b b c c b
                        . b c c c b .
                        . . b b b . .
                        `, SpriteKind.Projectile)
                    maanesten.setPosition(randint(10, 150), randint(30, 75))
                }
            } else {
                game.splash("Styrt! Prøv igen.")
                info.changeLifeBy(-1)
                scene.cameraShake(4, 500)
                rumskib.setPosition(80, 15)
                rumskib.vy = 0
                if (info.score() < 10) {
                    info.setScore(10)
                }
            }
        }
    }
    if (fase >= 3) {
        if (astronaut.bottom > 100) {
            astronaut.bottom = 100
            astronaut.vy = 0
        }
    }
})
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
sprites.onOverlap(SpriteKind.Player, SpriteKind.Enemy, function (sprite, otherSprite) {
    sprites.destroy(otherSprite)
    info.changeLifeBy(-1)
    scene.cameraShake(4, 500)
})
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
sprites.onOverlap(SpriteKind.Player, SpriteKind.Food, function (sprite, otherSprite) {
    sprites.destroy(otherSprite)
    info.changeScoreBy(5)
})
game.onUpdateInterval(1000, function () {
    if (fase == 0) {
        afstand = afstand - fart
        rumskib.sayText("" + afstand + " fart:" + fart, 1000, false)
        if (info.score() <= 0) {
            game.splash("Tom for brændstof!")
            info.changeLifeBy(-1)
            info.setScore(10)
        }
        if (afstand <= 0) {
            if (fart > 2) {
                game.splash("For hurtigt! Nødbremsen kostede et liv.")
                info.changeLifeBy(-1)
            }
            sprites.destroyAllSpritesOfKind(SpriteKind.Enemy)
            sprites.destroyAllSpritesOfKind(SpriteKind.Food)
            game.splash("Du er fremme ved Månen!")
            game.splash("Mission: Land blødt!")
            fase = 2
            maaneflade = sprites.create(img`
            . . . . . . . b b b b b b b b b b b b b b . . . . . . . b b b b b b b b b b b b b b . . . . . . . b b b b b b b b b b b b b b . . . . . . . b b b b b b b b b b b b b b . . . . . . . b b b b b b b b b b b b b b . . . . . . . b b b b b b b b b b b b b b . . . . . . . b b b b b b b b b b b b b b . . . . . . . b b b b b b
            . . . . . . . b b b b b b b b b b b b b b . . . . . . . b b b b b b b b b b b b b b . . . . . . . b b b b b b b b b b b b b b . . . . . . . b b b b b b b b b b b b b b . . . . . . . b b b b b b b b b b b b b b . . . . . . . b b b b b b b b b b b b b b . . . . . . . b b b b b b b b b b b b b b . . . . . . . b b b b b b
            b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b
            b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b
            b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b c b b b b b b b b b b b b b b b b b b b b c b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b
            b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b c c c c c b b b b b b b b b b b b b b b b c c c c c b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b c b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b
            b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b c b c c c c c c c b b b b b b b b b b b b b b c c c c c c c b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b c c c c c b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b
            b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b c c c c c c c c c c c b b b b b b b b b b b b b b c c c c c c c b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b c c c c c c c b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b
            b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b c c c c c c c c c c c c c b b b b b b b b b b b b c c c c c c c c c b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b c c c c c c c b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b
            b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b c c c c c c c c c c c c b b b b b b b b b b b b b b c c c c c c c b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b c c c c c c c c c b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b
            b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b c c c c c c c c c c c c c b b b b b b b b b b b b b b c c c c c c c b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b c c c c c c c c b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b
            b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b c c c c c c c c c c c b b b b b b b b b b b b b b b b c c c c c c b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b c c c c c c c c c b b b b b b b b b b b b b b b b b b b b b b b b b b b b b
            b b b b b b b b b b b b b b b b b b b b b c b b b b b b b b b b b b b c c c c c c c b c b b b b b b b b b b b b b b b b b b c c c c c c c b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b c c c c c c c c b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b
            b b b b b b b b b b b b b b b b b b b b c c c b b b b b b b b b b b b b c c c c c b b b b b b b b b b b b b b b b b b b b b c c c c c c c b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b c c c c c c c c c b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b
            b b b b b b b b b b b b b b b b b b b c c c c c b b b b b b b b b b b b b b c b b b b b b b b b b b b b b b b b b b b b b c c c c c c c c c b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b c c c c c c c c b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b
            b b b b b b b b b b b b b b b b b b b b c c c b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b c c c c c c c b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b c c c c c c c c c b b b b b b b b b b b b b b b b b b b b b b b b b b b b b
            b b b b b b b b b b b b b b b b b b b b b c b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b c c c c c c c b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b c c c c c c c b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b
            b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b c c c c c b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b c c c c c c c b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b
            b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b c b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b c c c c c b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b
            b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b c b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b b
            `, SpriteKind.Player)
            maaneflade.setPosition(80, 110)
            rumskib.setPosition(80, 15)
            rumskib.vy = 0
            rumskib.ay = 20
            controller.moveSprite(rumskib, 50, 0)
        }
    }
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Projectile, function (sprite, otherSprite) {
    sprites.destroy(otherSprite)
    if (fase == 4) {
        maalinger += 1
        if (maalinger == 5) {
            game.splash("Alle 5 målinger er taget!")
            info.changeLifeBy(1)
            sprites.destroy(skygge)
            fase = 5
        }
    }
    if (fase == 3) {
        sten += 1
        if (sten == 5) {
            game.splash("Du har samlet 5 månesten!")
            info.changeLifeBy(1)
            fase = 4
            game.splash("Mission: Mål temperaturen 5 steder!")
            temp = 20
            maalinger = 0
            skygge = sprites.create(img`
                c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c
                c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c
                c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c
                c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c
                c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c
                c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c
                c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c
                c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c
                c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c
                c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c
                c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c
                c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c
                c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c
                c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c
                c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c
                c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c
                c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c
                c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c
                c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c
                c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c
                c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c
                c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c
                c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c
                c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c
                c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c
                c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c
                c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c
                c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c
                c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c
                c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c
                c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c
                c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c
                c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c
                c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c
                c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c
                c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c
                c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c
                c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c
                c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c
                c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c c
                `, SpriteKind.Player)
            skygge.setPosition(110, 80)
            skygge.setFlag(SpriteFlag.Ghost, true)
            skygge.z = -1
            for (let index = 0; index < 5; index++) {
                maaling = sprites.create(img`
                    . . 1 1 . .
                    . 1 2 2 1 .
                    . 1 2 2 1 .
                    . 1 2 2 1 .
                    1 2 2 2 2 1
                    1 2 2 2 2 1
                    . 1 1 1 1 .
                    `, SpriteKind.Projectile)
                maaling.setPosition(randint(10, 150), randint(30, 75))
            }
        }
    }
})
game.onUpdateInterval(500, function () {
    if (fase == 4) {
        if (astronaut.x > skygge.left && astronaut.x < skygge.right) {
            temp += -15
        } else {
            temp += 8
        }
        astronaut.sayText("" + temp + " °C", 500, false)
        if (temp > 120) {
            game.splash("For varmt! Rumdragten kan ikke køle mere.")
            info.changeLifeBy(-1)
            temp = 20
        }
        if (temp < -150) {
            game.splash("For koldt! Rumdragten kan ikke varme mere.")
            info.changeLifeBy(-1)
            temp = 20
        }
    }
})
```
