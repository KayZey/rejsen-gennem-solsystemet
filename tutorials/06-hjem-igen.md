# Hjem igen

## Hjem igen 🌍 @showdialog

Missionen på Månen er klaret. Nu skal du **hjem til Jorden**!

Turen ned gennem **atmosfæren** har tre dele:

**1. Højt oppe** (mørkeblå himmel): Du kommer **meget hurtigt** fra rummet. Luften gnider mod rumskibet, så det bliver **varmt**. 🔥 Brems med **A**!

**2. Tæt på havet** (lyseblå himmel): Luften er **tykkere**. Nu kan du folde **faldskærmen** ud med **B**. 🪂

**3. Plask!** Med faldskærm lander du blødt i havet. 🌊

💡 Prøv selv først. Sidder du fast? Så tryk på **pæren**.

## Trin 1: Farvel til Månen

Find **maalinger = 5**-blokken i saml-blokken. Læg disse blokke ind **under** ``||variables:set fase to 5||``:

**1.** ``||game:splash||``: **Mission: Flyv hjem til Jorden!**

**2.** ``||sprites:destroy mySprite||``: **astronaut** (hun er inde i rumskibet). Og en til: **maaneflade**.

**3.** ``||scene:end screen effect||`` (stjernerne forsvinder).

**4.** ``||scene:set background color to||``: **mørkeblå**. Du er højt oppe i atmosfæren.

**5.** ``||sprites:set mySprite position to||``: **rumskib**, **x = 80**, **y = 10**.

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
            scene.setBackgroundColor(8)
            // @highlight
            rumskib.setPosition(80, 10)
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
```

## Trin 2: Fart på fra rummet

Læg disse blokke ind under positions-blokken:
* ``||sprites:set mySprite x to||``: **rumskib**, **vy (velocity y)**, **50**. Du kommer med høj fart!
* ``||sprites:set mySprite x to||``: **rumskib**, **ay (acceleration y)**, **20**. Tyngdekraften trækker.
* ``||info:set score to||`` **10** (brændstof til at bremse)
* Ny variabel: **varme**. ``||variables:set varme to||`` **0**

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
            scene.setBackgroundColor(8)
            rumskib.setPosition(80, 10)
            // @highlight
            rumskib.vy = 50
            // @highlight
            rumskib.ay = 20
            // @highlight
            info.setScore(10)
            // @highlight
            varme = 0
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
let varme = 0
```

## Trin 3: Brems 🛑

Bremsen virker ligesom ved månelandingen.

**1.** Find ``||controller:on A button pressed||``. Find **fase = 2**-blokken (landingen på Månen).

**2.** Højreklik på den, og vælg **Duplicate**. Læg kopien nederst i A-munden.

**3.** I kopien: Skift **2** til **5**.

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
            rumskib.vy += -30
            info.changeScoreBy(-1)
        }
    }
})
let rumskib: Sprite = null
let fase = 0
let fart = 0
let astronaut: Sprite = null
```

## Trin 4: Varmeskjoldet 🔥

Når du flyver for hurtigt gennem luften, bliver det varmt.

**1.** En ny ``||game:on game update every 500 ms||``. Skriv **250**. Læg en **if**-blok ind: **fase ≥ 5**.

**2.** Inden i: En ``||logic:if true then else||``: **rumskib vy > 40**. (For hurtigt?)
* Øverst: ``||variables:change varme by||`` **20** og ``||sprites:start effect||``: **rumskib**, **fire**. Klik på **+**, og skriv **250** ms. 🔥
* Under **else**: ``||variables:change varme by||`` **-5**. (Skjoldet køler af.)

**3.** En **if**-blok: **varme < 0**. Inden i: ``||variables:set varme to||`` **0**.

```blocks
// @highlight
game.onUpdateInterval(250, function () {
    if (fase >= 5) {
        if (rumskib.vy > 40) {
            varme += 20
            rumskib.startEffect(effects.fire, 250)
        } else {
            varme += -5
        }
        if (varme < 0) {
            varme = 0
        }
    }
})
let rumskib: Sprite = null
let fase = 0
let varme = 0
```

## Trin 5: Brændt op?

Læg disse blokke ind under **varme < 0**-blokken:

**1.** ``||sprites:mySprite say :) for 500 ms||``: **rumskib**, **250** ms. Byg teksten med ``||text:join||``: **varme** (med mellemrum), den runde ``||variables:varme||`` og **%**.

**2.** En **if**-blok: **varme ≥ 100**. Inden i:
* ``||game:splash||``: **Varmeskjoldet brændte op!**
* ``||info:change life by -1||``
* ``||variables:set varme to||`` **0**
* ``||sprites:set mySprite x to||``: **rumskib**, **y**, **15**. Og **rumskib**, **vy (velocity y)**, **30**.

Test spillet! Hvad sker der, hvis du **ikke** bremser? 🔥

```blocks
game.onUpdateInterval(250, function () {
    if (fase >= 5) {
        if (rumskib.vy > 40) {
            varme += 20
            rumskib.startEffect(effects.fire, 250)
        } else {
            varme += -5
        }
        if (varme < 0) {
            varme = 0
        }
        // @highlight
        rumskib.sayText("varme " + varme + "%", 250, false)
        // @highlight
        if (varme >= 100) {
            game.splash("Varmeskjoldet brændte op!")
            info.changeLifeBy(-1)
            varme = 0
            rumskib.y = 15
            rumskib.vy = 30
        }
    }
})
let rumskib: Sprite = null
let fase = 0
let varme = 0
```

## Trin 6: Tæt på havet 🌊

Når rumskibet når **bunden** af den mørkeblå himmel, er du tæt på havet.

Find ``||game:on game update||``. Læg en ny **if**-blok ind **nederst**: **fase = 5**. Inden i:
* En **if**-blok: **rumskib bottom ≥ 115**. Inden i:
* ``||game:splash||``: **Nu er du tæt på havet.** Klik på **+**, og skriv: **Luften er tyk nok til faldskærmen!**
* ``||variables:set fase to||`` **6**
* ``||scene:set background color to||``: **lyseblå**
* Ny sprite: **hav**. Gør billedet **160 x 20**, og fyld det med **mørkeblå**. Position: **x = 80**, **y = 110**.
* ``||sprites:set mySprite x to||``: **rumskib**, **y**, **15**. (Rumskibet starter forfra øverst.)

```blocks
game.onUpdate(function () {
    // @highlight
    if (fase == 5) {
        if (rumskib.bottom >= 115) {
            game.splash("Nu er du tæt på havet.", "Luften er tyk nok til faldskærmen!")
            fase = 6
            scene.setBackgroundColor(9)
            hav = sprites.create(img`
                8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8
                8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8
                8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8
                8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8
                8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8
                8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8
                8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8
                8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8
                8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8
                8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8
                8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8
                8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8
                8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8
                8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8
                8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8
                8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8
                8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8
                8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8
                8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8
                8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8
                `, SpriteKind.Player)
            hav.setPosition(80, 110)
            rumskib.y = 15
        }
    }
})
let rumskib: Sprite = null
let fase = 0
let hav: Sprite = null
```

## Trin 7: Brems også tæt på havet

**1.** Find **fase = 5**-blokken i ``||controller:on A button pressed||``.

**2.** Lav en **Duplicate** af den. Læg kopien nederst.

**3.** I kopien: Skift **5** til **6**.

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
    if (fase == 5) {
        if (info.score() > 0) {
            rumskib.vy += -30
            info.changeScoreBy(-1)
        }
    }
    // @highlight
    if (fase == 6) {
        if (info.score() > 0) {
            rumskib.vy += -30
            info.changeScoreBy(-1)
        }
    }
})
let rumskib: Sprite = null
let fase = 0
let fart = 0
let astronaut: Sprite = null
```

## Trin 8: Faldskærm 🪂

Find ``||controller:on B button pressed||``. Læg to nye **if**-blokke ind nederst:

**1.** **fase = 5** (højt oppe): ``||sprites:mySprite say :) for 500 ms||``: **rumskib**, **Luften er for tynd!**, **1000** ms.

**2.** **fase = 6** (tæt på havet): En ``||logic:if true then else||``: **rumskib vy ≤ 40**.
* Øverst: ``||variables:set fase to||`` **7**. ``||sprites:set mySprite image to||``: **rumskib**. Tegn en faldskærm over rumskibet. 🪂 Sæt **ay** til **0** og **vy** til **10**.
* Under **else**: ``||game:splash||`` **For hurtigt! Faldskærmen rev i stykker.** og ``||info:change life by -1||``.

💡 Du kan kopiere rumskibet: Åbn rumskibets billede, og vælg **My Assets**.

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
        rumskib.sayText("Luften er for tynd!", 1000, false)
    }
    // @highlight
    if (fase == 6) {
        if (rumskib.vy <= 40) {
            fase = 7
            rumskib.setImage(img`
            . . . . 4 4 4 4 4 4 4 4 . . . .
            . . 4 4 1 1 4 4 4 4 1 1 4 4 . .
            . 4 1 1 1 1 4 4 4 4 1 1 1 1 4 .
            4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4
            f . . . . . . . . . . . . . . f
            . f . . . . . . . . . . . . f .
            . . f . . . . . . . . . . f . .
            . . . f . . . . . . . . f . . .
            . . . . . . . 2 2 . . . . . . .
            . . . . . . 2 2 2 2 . . . . . .
            . . . . . . 1 1 1 1 . . . . . .
            . . . . . 1 1 9 9 1 1 . . . . .
            . . . . . 1 1 9 9 1 1 . . . . .
            . . . . . 1 1 1 1 1 1 . . . . .
            . . . . . 1 1 1 1 1 1 . . . . .
            . . . . . 1 1 2 2 1 1 . . . . .
            . . . . 2 1 1 1 1 1 1 2 . . . .
            . . . 2 2 1 1 1 1 1 1 2 2 . . .
            . . . 2 2 . 1 1 1 1 . 2 2 . . .
            `)
            rumskib.ay = 0
            rumskib.vy = 10
        } else {
            game.splash("For hurtigt! Faldskærmen rev i stykker.")
            info.changeLifeBy(-1)
        }
    }
})
let rumskib: Sprite = null
let fase = 0
let fart = 0
```

## Trin 9: Plask! 🌊

Bliv i ``||game:on game update||``. Læg to nye **if**-blokke ind nederst:

**1.** **fase = 6** (uden faldskærm). Inden i en **if**: **rumskib bottom ≥ 100**:
``||game:splash||`` **Plask! For hurtigt. Brug faldskærmen!**, ``||info:change life by -1||``, **rumskib y** til **15** og **rumskib vy** til **30**.

**2.** **fase = 7** (med faldskærm). Inden i en **if**: **rumskib bottom ≥ 100**:
``||game:splash||`` **Plask! Velkommen hjem!** og ``||game:game over||`` (vælg **WIN** 🏆).

```blocks
game.onUpdate(function () {
    if (fase == 5) {
        if (rumskib.bottom >= 115) {
            game.splash("Nu er du tæt på havet.", "Luften er tyk nok til faldskærmen!")
            fase = 6
            scene.setBackgroundColor(9)
            hav = sprites.create(img`
                8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8
                8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8
                8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8
                8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8
                8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8
                8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8
                8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8
                8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8
                8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8
                8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8
                8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8
                8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8
                8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8
                8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8
                8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8
                8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8
                8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8
                8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8
                8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8
                8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8 8
                `, SpriteKind.Player)
            hav.setPosition(80, 110)
            rumskib.y = 15
        }
    }
    // @highlight
    if (fase == 6) {
        if (rumskib.bottom >= 100) {
            game.splash("Plask! For hurtigt. Brug faldskærmen!")
            info.changeLifeBy(-1)
            rumskib.y = 15
            rumskib.vy = 30
        }
    }
    // @highlight
    if (fase == 7) {
        if (rumskib.bottom >= 100) {
            game.splash("Plask! Velkommen hjem!")
            game.gameOver(true)
        }
    }
})
let rumskib: Sprite = null
let fase = 0
let hav: Sprite = null
```

## 🔬 Forsøg: Den bedste landing @showdialog

Spil turen hjem flere gange med din makker. Skriv ned hver gang:
* Hvor meget **brændstof** havde I tilbage ved landingen?
* Hvor mange **liv** mistede I?

Hvad er jeres bedste plan? Hvornår skal man bremse? Hvornår skal faldskærmen ud?

## 🔬 Tænk dybere @showdialog

Jordens atmosfære er ca. **100 km** tyk. Højt oppe er luften meget **tynd**. Tæt på jorden er den **tyk**.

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
