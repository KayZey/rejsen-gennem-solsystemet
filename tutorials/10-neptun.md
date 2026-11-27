# Neptun

## Neptun 🔷 @showdialog

Du er fremme ved **Neptun**, den yderste planet i solsystemet!

Neptun har **solsystemets kraftigste vinde**. 🌬️ Vinden skubber dit rumskib, og den skifter hele tiden.
Din mission: **Saml 5 målinger i stormen.** 📡 Så er rejsen fuldført!

**fase = 8** betyder, at du er ved Neptun.

💡 Prøv selv først. Sidder du fast? Så tryk på **pæren**.

## Trin 1: Ankomst til Neptun

Find **ankomst-blokken**. Læg en ny **if**-blok ind nederst: **maal = 7**. Læg disse blokke ind:

* ``||game:splash||``: **Du er fremme ved Neptun!**
* ``||game:splash||``: **Mission: Saml 5 målinger i stormen!**
* ``||variables:set fase to||``: **8**
* ``||scene:set background color to||``: **mørkeblå**
* To nye variabler: ``||variables:set maalinger to||`` **0** og ``||variables:set vind to||`` **0**

```blocks
game.onUpdateInterval(1000, function () {
    if (fase == 0) {
        afstand = afstand - fart
        rumskib.sayText("" + afstand + " fart:" + fart, 1000, false)
        if (info.score() <= 0) {
            // @highlight
            game.splash("Tom for brændstof!")
            info.changeLifeBy(-1)
            info.setScore(10)
        }
        if (afstand <= 0) {
            if (fart > 2) {
                // @highlight
                game.splash("For hurtigt! Du fløj forbi.")
                afstand = 10
            } else {
                sprites.destroyAllSpritesOfKind(SpriteKind.Enemy)
                sprites.destroyAllSpritesOfKind(SpriteKind.Food)
                if (maal == 7) {
                    // @highlight
                    game.splash("Du er fremme ved Neptun!")
                    // @highlight
                    game.splash("Mission: Saml 5 målinger i stormen!")
                    // @highlight
                    fase = 8
                    // @highlight
                    scene.setBackgroundColor(8)
                    // @highlight
                    maalinger = 0
                    // @highlight
                    vind = 0
                }
            }
        }
    }
})
let rumskib: Sprite = null
let fase = 0
let afstand = 0
let maal = 0
let fart = 0
let maalinger = 0
let vind = 0
```

## Trin 2: Målinger 📡

``||loops:repeat 4 times||``: **5**. Inden i:
* ``||sprites:set mySprite to sprite of kind Player||``: ny variabel **maaling**. Tegn en måler. Vælg **Projectile**.
* Tilfældig position: x **10**–**150**, y **10**–**110**.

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
        if (afstand <= 0) {
            if (fart > 2) {
                game.splash("For hurtigt! Du fløj forbi.")
                afstand = 10
            } else {
                sprites.destroyAllSpritesOfKind(SpriteKind.Enemy)
                sprites.destroyAllSpritesOfKind(SpriteKind.Food)
                if (maal == 7) {
                    game.splash("Du er fremme ved Neptun!")
                    game.splash("Mission: Saml 5 målinger i stormen!")
                    fase = 8
                    scene.setBackgroundColor(8)
                    maalinger = 0
                    vind = 0
                    // @highlight
                    for (let index = 0; index < 5; index++) {
                        maaling = sprites.create(img`
                            . . . 5 5 . . .
                            . . 5 1 1 5 . .
                            b b 5 1 1 5 b b
                            b c 5 5 5 5 c b
                            b c b 5 5 b c b
                            b b . 5 5 . b b
                            . . . 5 5 . . .
                            . . . 5 5 . . .
                            `, SpriteKind.Projectile)
                        maaling.setPosition(randint(10, 150), randint(10, 110))
                    }
                }
            }
        }
    }
})
let rumskib: Sprite = null
let fase = 0
let afstand = 0
let maal = 0
let fart = 0
let maalinger = 0
let vind = 0
let maaling: Sprite = null
```

## Trin 3: Vinden skifter 🌬️

**1.** En ny ``||game:on game update every 500 ms||``: **2000**. Med en **if**-blok: **fase = 8**.

**2.** Inden i: ``||variables:set vind to||``: pick random **-2** til **2**.

💡 Minus betyder, at vinden blæser mod **venstre**. Plus betyder mod **højre**.

```blocks
// @highlight
game.onUpdateInterval(2000, function () {
    if (fase == 8) {
        vind = randint(-2, 2)
    }
})
let fase = 0
let vind = 0
```

## Trin 4: Vinden skubber

Find ``||game:on game update||``. Læg en ny **if**-blok ind nederst: **fase = 8**.

Inden i: ``||sprites:change mySprite x by 0||``: **rumskib**, **x**. Sæt den runde ``||variables:vind||`` ind.

```blocks
game.onUpdate(function () {
    // @highlight
    if (fase == 8) {
        rumskib.x += vind
    }
})
let rumskib: Sprite = null
let fase = 0
let vind = 0
```

## Trin 5: Rejsen er fuldført! 🏆

Find **mission-ting-blokken**. Læg en ny **if**-blok ind nederst: **fase = 8**. Inden i:

**1.** ``||variables:change maalinger by 1||``

**2.** En **if**-blok: **maalinger = 5**. Inden i:
* ``||game:splash||``: **Mission fuldført!**
* ``||game:splash||``: **Du har besøgt alle planeter!**
* ``||game:game over WIN||`` 🏆

Spil hele spillet fra opsendelsen til Neptun. Kan du klare hele rejsen?

```blocks
sprites.onOverlap(SpriteKind.Player, SpriteKind.Projectile, function (sprite, otherSprite) {
    sprites.destroy(otherSprite)
    // @highlight
    if (fase == 8) {
        maalinger += 1
        if (maalinger == 5) {
            game.splash("Mission fuldført!")
            game.splash("Du har besøgt alle planeter!")
            game.gameOver(true)
        }
    }
})
let fase = 0
let maalinger = 0
```

## 🔬 Tænk dybere: Neptun @showdialog

**Snak med din makker:**
* Vindene på Neptun kan nå ca. **2.000 km/t**. Den kraftigste storm på Jorden når ca. 300 km/t. Hvor mange gange hurtigere er Neptuns vind?
* Kun én rumsonde har besøgt Neptun: **Voyager 2** i **1989**. Rejsen tog **12 år**. Hvorfor tager det så lang tid?
* I jeres spil tog hele rejsen nogle minutter. Hvad er det største, spillet har gjort anderledes end virkeligheden?

## Rejsen er fuldført! 🏆 @showdialog

Tillykke, pilot! 🚀 Du har bygget et rumspil, der rejser gennem **hele solsystemet**.

Overfør dit spil til din **ARCADE**, og lad en klassekammerat prøve det.
Kan de klare hele rejsen?

```template
let asteroide: Sprite = null
let dunk: Sprite = null
let maal = 0
let afstand = 0
let fart = 0
let maaneflade: Sprite = null
let batteri = 0
let storm = 0
let proever = 0
let proeve: Sprite = null
let klippe: Sprite = null
let maaner = 0
let maane: Sprite = null
let plet: Sprite = null
let ringe = 0
let hul = 0
let isklump: Sprite = null
let krystaller = 0
let krystal: Sprite = null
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
            maal = 1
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
                sprites.destroy(maaneflade)
                controller.moveSprite(rumskib, 100, 100)
                maal = 2
                afstand = 40
                fase = 0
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
    if (fase == 5) {
        rumskib.y += 1
        if (rumskib.bottom >= 119) {
            game.splash("Jupiter trak dig ned!")
            info.changeLifeBy(-1)
            rumskib.setPosition(80, 20)
        }
    }
    if (fase == 7) {
        rumskib.x += controller.dy()
        rumskib.y += controller.dx()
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
                game.splash("For hurtigt! Du fløj forbi.")
                afstand = 10
            } else {
                sprites.destroyAllSpritesOfKind(SpriteKind.Enemy)
                sprites.destroyAllSpritesOfKind(SpriteKind.Food)
                if (maal == 1) {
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
                if (maal == 2) {
                    game.splash("Du er fremme ved Mars!")
                    game.splash("Mission: Saml 5 stenprøver!")
                    fase = 3
                    scene.setBackgroundColor(4)
                    batteri = 20
                    storm = 0
                    rumskib.setPosition(10, 60)
                    proever = 0
                    for (let index = 0; index < 6; index++) {
                        klippe = sprites.create(img`
                            . . f f f f . .
                            . f e e e e f .
                            f e e d e e e f
                            f e e e e d e f
                            f e d e e e e f
                            f e e e e e e f
                            . f e e e e f .
                            . . f f f f . .
                            `, SpriteKind.Enemy)
                        klippe.setPosition(randint(40, 150), randint(10, 110))
                    }
                    proeve = sprites.create(img`
                        . . 9 9 . .
                        . 9 1 9 9 .
                        9 9 9 6 9 9
                        9 6 9 9 1 9
                        . 9 9 9 9 .
                        . . 9 9 . .
                        `, SpriteKind.Projectile)
                    proeve.setPosition(randint(40, 150), randint(10, 110))
                }
                if (maal == 3) {
                    game.splash("Du er ved asteroidebæltet!")
                    game.splash("Mission: Hold ud i 20 sekunder!")
                    fase = 4
                    info.startCountdown(20)
                }
                if (maal == 4) {
                    game.splash("Du er fremme ved Jupiter!")
                    game.splash("Mission: Besøg de 4 store måner!")
                    fase = 5
                    scene.setBackgroundColor(13)
                    rumskib.setPosition(80, 20)
                    maaner = 0
                    for (let index = 0; index < 4; index++) {
                        maane = sprites.create(img`
                            . . d d d d . .
                            . d 1 d d d d .
                            d d d d c d d d
                            d c d d d d 1 d
                            d d d 1 d d d d
                            d d c d d c d d
                            . d d d d d d .
                            . . d d d d . .
                            `, SpriteKind.Projectile)
                        maane.setPosition(randint(10, 150), randint(10, 90))
                    }
                    plet = sprites.create(img`
                        . . . . 2 2 2 2 2 2 2 2 2 2 2 2 . . . .
                        . . 2 2 2 4 4 4 4 4 4 4 4 4 4 2 2 2 . .
                        . 2 2 4 4 4 2 2 2 2 2 2 2 2 4 4 4 2 2 .
                        2 2 4 4 2 2 2 4 4 4 4 4 4 2 2 2 4 4 2 2
                        2 4 4 2 2 4 4 4 2 2 2 2 4 4 4 2 2 4 4 2
                        2 4 4 2 2 4 4 4 2 2 2 2 4 4 4 2 2 4 4 2
                        2 2 4 4 2 2 2 4 4 4 4 4 4 2 2 2 4 4 2 2
                        . 2 2 4 4 4 2 2 2 2 2 2 2 2 4 4 4 2 2 .
                        . . 2 2 2 4 4 4 4 4 4 4 4 4 4 2 2 2 . .
                        . . . . 2 2 2 2 2 2 2 2 2 2 2 2 . . . .
                        `, SpriteKind.Enemy)
                    plet.setPosition(80, 80)
                    plet.setVelocity(40, 0)
                    plet.setBounceOnWall(true)
                }
                if (maal == 5) {
                    game.splash("Du er fremme ved Saturn!")
                    game.splash("Mission: Flyv gennem 6 isringe!")
                    fase = 6
                    rumskib.setPosition(80, 100)
                    ringe = 0
                }
                if (maal == 6) {
                    game.splash("Du er fremme ved Uranus!")
                    game.splash("Uranus ligger ned. Styringen er drejet!")
                    game.splash("Mission: Saml 5 iskrystaller!")
                    fase = 7
                    scene.setBackgroundColor(6)
                    controller.moveSprite(rumskib, 0, 0)
                    rumskib.setVelocity(0, 0)
                    krystaller = 0
                    for (let index = 0; index < 5; index++) {
                        krystal = sprites.create(img`
                            . . . 9 . . .
                            . . 9 1 9 . .
                            . 9 1 9 9 9 .
                            9 1 9 9 9 6 9
                            . 9 9 9 6 9 .
                            . . 9 6 9 . .
                            . . . 9 . . .
                            `, SpriteKind.Projectile)
                        krystal.setPosition(randint(10, 150), randint(10, 110))
                    }
                }
            }
        }
    }
})
game.onUpdateInterval(500, function () {
    if (fase == 3) {
        batteri += -1
        if (storm == 0) {
            batteri += 3
        }
        if (rumskib.vx != 0) {
            batteri += -3
        }
        if (rumskib.vy != 0) {
            batteri += -3
        }
        if (batteri > 100) {
            batteri = 100
        }
        if (batteri <= 0) {
            game.splash("Batteriet er tomt!")
            info.changeLifeBy(-1)
            batteri = 20
        }
        rumskib.sayText(batteri, 500, false)
    }
})
game.onUpdateInterval(3000, function () {
    if (fase == 3) {
        if (Math.percentChance(40)) {
            storm = 1
            scene.setBackgroundColor(14)
        } else {
            storm = 0
            scene.setBackgroundColor(4)
        }
    }
})
game.onUpdateInterval(500, function () {
    if (fase == 4) {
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
        `, randint(-20, 20), 70)
        asteroide.x = randint(10, 150)
        asteroide.setKind(SpriteKind.Enemy)
    }
})
info.onCountdownEnd(function () {
    if (fase == 4) {
        game.splash("Du er igennem asteroidebæltet!")
        info.changeLifeBy(1)
        sprites.destroyAllSpritesOfKind(SpriteKind.Enemy)
        maal = 4
        afstand = 50
        fase = 0
    }
})
game.onUpdateInterval(1500, function () {
    if (fase == 6) {
        ringe += 1
        if (ringe <= 6) {
            hul = randint(0, 10)
            for (let index = 0; index <= 10; index++) {
                if (index != hul) {
                    isklump = sprites.createProjectileFromSide(img`
                    . . 1 1 1 1 1 1 . .
                    . 1 1 9 9 9 1 1 1 .
                    1 1 9 9 1 9 9 9 1 1
                    1 9 9 1 1 1 9 9 9 1
                    1 9 9 9 1 9 9 1 9 1
                    1 1 9 9 9 9 1 1 1 1
                    . 1 1 1 9 9 1 1 1 .
                    . . 1 1 1 1 1 1 . .
                    `, 0, 40)
                    isklump.x = index * 15 + 7
                    isklump.setKind(SpriteKind.Enemy)
                }
            }
        }
        if (ringe == 9) {
            game.splash("Du er igennem Saturns ringe!")
            info.changeLifeBy(1)
            maal = 6
            afstand = 60
            fase = 0
        }
    }
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Projectile, function (sprite, otherSprite) {
    sprites.destroy(otherSprite)
    if (fase == 3) {
        proever += 1
        if (proever == 5) {
            game.splash("Mission fuldført!")
            info.changeLifeBy(1)
            sprites.destroyAllSpritesOfKind(SpriteKind.Enemy)
            scene.setBackgroundColor(15)
            maal = 3
            afstand = 30
            fase = 0
        } else {
            proeve = sprites.create(img`
            . . 9 9 . .
            . 9 1 9 9 .
            9 9 9 6 9 9
            9 6 9 9 1 9
            . 9 9 9 9 .
            . . 9 9 . .
            `, SpriteKind.Projectile)
            proeve.setPosition(randint(40, 150), randint(10, 110))
        }
    }
    if (fase == 5) {
        maaner += 1
        if (maaner == 4) {
            game.splash("Mission fuldført!")
            info.changeLifeBy(1)
            sprites.destroyAllSpritesOfKind(SpriteKind.Enemy)
            scene.setBackgroundColor(15)
            maal = 5
            afstand = 50
            fase = 0
        }
    }
    if (fase == 7) {
        krystaller += 1
        if (krystaller == 5) {
            game.splash("Mission fuldført!")
            info.changeLifeBy(1)
            controller.moveSprite(rumskib, 100, 100)
            scene.setBackgroundColor(15)
            maal = 7
            afstand = 60
            fase = 0
        }
    }
})
```
