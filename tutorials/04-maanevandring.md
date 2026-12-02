# Månevandring

## Månevandring 👩‍🚀 @showdialog

Du er landet på **Månen**! 🌕 Nu skal en **astronaut** ud og samle **5 månesten**.

Månens tyngdekraft er **6 gange** svagere end Jordens. Det betyder, at astronauten kan lave **kæmpe hop**!

* **← →** = gå
* **A** = hop

**fase = 3** betyder, at du går på Månen.

💡 Prøv selv først. Sidder du fast? Så tryk på **pæren**.

## Trin 1: Ny mission

Find **Blød landing!**-blokken i ``||game:on game update||``. Læg disse blokke ind **nederst**, under ``||variables:set fase to 3||``:

**1.** ``||game:splash||``: **Mission: Saml 5 månesten!**

**2.** ``||sprites:set mySprite ghost on||``: Vælg **rumskib**. Klik på **auto destroy**, og vælg **ghost**.
👻 Så kan rumskibet ikke komme til at samle sten.

```blocks
game.onUpdate(function () {
    if (fase == 2) {
        if (rumskib.bottom >= 100) {
            if (rumskib.vy < 20) {
                rumskib.ay = 0
                rumskib.vy = 0
                game.splash("Blød landing!")
                controller.moveSprite(rumskib, 0, 0)
                fase = 3
                // @highlight
                game.splash("Mission: Saml 5 månesten!")
                // @highlight
                rumskib.setFlag(SpriteFlag.Ghost, true)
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
})
let rumskib: Sprite = null
let fase = 0
```

## Trin 2: Astronauten 👩‍🚀

Læg disse blokke ind under ghost-blokken:

**1.** ``||sprites:set mySprite to sprite of kind Player||``: Lav en ny variabel: **astronaut**. Tegn en astronaut.

**2.** ``||sprites:set mySprite position to||``: **astronaut**. Som x: træk ``||sprites:mySprite x||`` ind, og vælg **rumskib**. y = **80**.
Så kommer astronauten ud ved rumskibet.

**3.** ``||sprites:set mySprite x to||``: **astronaut**, **ay (acceleration y)**, **20**. (Månens tyngdekraft.)

**4.** ``||sprites:set mySprite stay in screen||``: **astronaut**.

**5.** ``||controller:move mySprite with buttons||``: **astronaut**. Klik på **+**. Skriv **vx = 60** og **vy = 0**.

```blocks
game.onUpdate(function () {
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
                // @highlight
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
                // @highlight
                astronaut.setPosition(rumskib.x, 80)
                // @highlight
                astronaut.ay = 20
                // @highlight
                astronaut.setStayInScreen(true)
                controller.moveSprite(astronaut, 60, 0)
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
})
let rumskib: Sprite = null
let fase = 0
let astronaut: Sprite = null
```

## Trin 3: Månesten 🪨

Læg disse blokke ind under astronaut-blokkene:

**1.** Ny variabel: **sten**. ``||variables:set sten to||`` **0**. Den tæller dine sten.

**2.** ``||loops:repeat 4 times||``. Skriv **5**. Inden i:
* ``||sprites:set mySprite to sprite of kind Player||``: Ny variabel: **maanesten**. Tegn en grå sten. Vælg **Projectile**.
* ``||sprites:set mySprite position to||``: **maanesten**. x: ``||math:pick random||`` **10** til **150**. y: ``||math:pick random||`` **30** til **75**.

```blocks
game.onUpdate(function () {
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
                // @highlight
                sten = 0
                // @highlight
                for (let index = 0; index < 5; index++) {
                    // @highlight
                    maanesten = sprites.create(img`
                        . . b b b . .
                        . b d d b b .
                        b d d b b c b
                        b b b b c c b
                        . b c c c b .
                        . . b b b . .
                        `, SpriteKind.Projectile)
                    // @highlight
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
})
let rumskib: Sprite = null
let fase = 0
let astronaut: Sprite = null
let maanesten: Sprite = null
let sten = 0
```

## Trin 4: Månens jord

Astronauten falder lige gennem Månen! Vi skal lave en **jord**, hun kan stå på.

Bliv i ``||game:on game update||``. Læg en ny **if**-blok ind **nederst**: **fase ≥ 3**. Inden i:
* En **if**-blok: **astronaut bottom > 100**. (Er hun under jorden?)
* Inden i: ``||sprites:set mySprite x to||``: **astronaut**, **bottom**, **100**. (Sæt hende op på jorden.)
* ``||sprites:set mySprite x to||``: **astronaut**, **vy (velocity y)**, **0**. (Stop faldet.)

💡 **fase ≥ 3** betyder: fase 3 **eller mere**. Så virker jorden også i de næste missioner.

```blocks
game.onUpdate(function () {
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
    // @highlight
    if (fase >= 3) {
        if (astronaut.bottom > 100) {
            astronaut.bottom = 100
            astronaut.vy = 0
        }
    }
})
let rumskib: Sprite = null
let fase = 0
let astronaut: Sprite = null
let maanesten: Sprite = null
let sten = 0
```

## Trin 5: Hop! 🦘

Find ``||controller:on A button pressed||``. Læg en ny **if**-blok ind nederst: **fase ≥ 3**. Inden i:
* En **if**-blok: **astronaut bottom ≥ 100**. (Står hun på jorden? Man kan ikke hoppe i luften!)
* Inden i: ``||sprites:set mySprite x to||``: **astronaut**, **vy (velocity y)**, **-50**.

Test spillet! Prøv at hoppe. 🌕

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
    // @highlight
    if (fase >= 3) {
        if (astronaut.bottom >= 100) {
            astronaut.vy = -50
        }
    }
})
let rumskib: Sprite = null
let fase = 0
let fart = 0
let astronaut: Sprite = null
```

## Trin 6: Saml en månesten

**1.** Åbn ``||sprites:Sprites||``. Træk ``||sprites:on sprite of kind Player overlaps otherSprite of kind Player||`` ud. Skift det sidste **Player** til **Projectile**.

**2.** ``||sprites:destroy mySprite||``: Træk **otherSprite** ind.

**3.** En **if**-blok: **fase = 3**. Inden i:
* ``||variables:change sten by 1||``
* En **if**-blok: **sten = 5**. Inden i: ``||game:splash||`` **Du har samlet 5 månesten!**, ``||info:change life by 1||`` (bonus-liv ❤️) og ``||variables:set fase to||`` **4**.

```blocks
// @highlight
sprites.onOverlap(SpriteKind.Player, SpriteKind.Projectile, function (sprite, otherSprite) {
    sprites.destroy(otherSprite)
    if (fase == 3) {
        sten += 1
        if (sten == 5) {
            game.splash("Du har samlet 5 månesten!")
            info.changeLifeBy(1)
            fase = 4
        }
    }
})
let fase = 0
let sten = 0
```

## 🔬 Forsøg: Hop på Månen og Jorden @showdialog

Lav forsøget sammen med din makker. Brug et **stopur**. ⏱️

**1.** Hop på Månen. Hvor mange **sekunder** er astronauten i luften?

**2.** Skift **astronaut ay** fra **20** til **120** (Jordens tyngdekraft). Hop igen. Hvor lang tid nu?

**3.** Hvor mange gange længere er hoppet på Månen?

Husk at skifte tilbage til **20** bagefter!

## 🔬 Tænk dybere @showdialog

**Masse** er, hvor meget stof du består af. Den er **den samme** overalt.
**Tyngdekraften** på dig er **6 gange mindre** på Månen.

**Snak med din makker:**
* En astronaut har en masse på 60 kg. Hvad er hendes masse på Månen? Hvorfor?
* Hvorfor kan hun så hoppe meget højere på Månen? Brug jeres tal fra forsøget.
* Astronauternes rumdragter vejede over 80 kg. Hvorfor var de ikke for tunge at gå med på Månen?

## Mission fuldført! @showdialog

Flot, astronaut! 🪨 Du har samlet 5 månesten.

Næste mission: **Dag og nat på Månen**. Dit spil følger med. 🧳

```template
let asteroide: Sprite = null
let dunk: Sprite = null
let afstand = 0
let fart = 0
let maaneflade: Sprite = null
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
```
