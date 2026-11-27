# Asteroidebæltet

## Asteroidebæltet ☄️ @showdialog

Mellem Mars og Jupiter ligger **asteroidebæltet**. Her kredser millioner af asteroider om Solen.

Din mission: **Hold ud i 20 sekunder** i bæltet. Asteroiderne kommer tæt og fra alle sider!

**fase = 4** betyder, at du er i asteroidebæltet.

💡 Prøv selv først. Sidder du fast? Så tryk på **pæren**.

## Trin 1: Ankomst til bæltet

Find **ankomst-blokken**. Læg en ny **if**-blok ind nederst: **maal = 3**. Læg disse blokke ind:

* ``||game:splash||``: **Du er ved asteroidebæltet!**
* ``||game:splash||``: **Mission: Hold ud i 20 sekunder!**
* ``||variables:set fase to||``: **4**
* ``||info:start countdown 10 (s)||``: **20** ⏱️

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
                // @highlight
                if (maal == 3) {
                    game.splash("Du er ved asteroidebæltet!")
                    game.splash("Mission: Hold ud i 20 sekunder!")
                    fase = 4
                    info.startCountdown(20)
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
```

## Trin 2: Asteroider overalt ☄️☄️☄️

**1.** En ny ``||game:on game update every 500 ms||`` (**500**). Med en **if**-blok: **fase = 4**.

**2.** Lav asteroider, ligesom i Flyvning til Månen. 💡 Brug **Duplicate** på dine gamle asteroide-blokke.

**3.** Skift **vy** til **70**. Sæt ``||math:pick random 0 to 10||`` ind på **vx**: fra **-20** til **20**. Så kommer de lidt skråt.

```blocks
// @highlight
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
let fase = 0
let asteroide: Sprite = null
```

## Trin 3: Igennem bæltet!

Når uret når 0, er du igennem.

**1.** Åbn ``||info:Info||``. Træk ``||info:on countdown end||`` ud. Det er en **mund**. 👄

**2.** Læg en **if**-blok ind: **fase = 4**. Inden i:
* ``||game:splash||``: **Du er igennem asteroidebæltet!**
* ``||info:change life by 1||`` (bonus-liv ❤️)
* ``||sprites:destroy all sprites of kind||``: **Enemy**
* ``||variables:set maal to||``: **4** (Jupiter)
* ``||variables:set afstand to||``: **50**
* ``||variables:set fase to||``: **0**

```blocks
// @highlight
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
let fase = 0
let maal = 0
let afstand = 0
```

## 🔬 Spillet og virkeligheden @showdialog

I film og spil er asteroidebæltet fyldt med sten tæt på hinanden. Men i virkeligheden er der **ofte omkring 1 million km** mellem to asteroider!

Rumsonder, der flyver gennem bæltet, behøver slet ikke at undvige.

## 🔬 Tænk dybere @showdialog

**Snak med din makker:**
* Hvorfor tror I, at spil og film viser asteroidebæltet så tæt?
* Hvad er bedst i et spil: at det er sjovt, eller at det er rigtigt? Kan det være begge dele?
* Asteroider er store sten, der kredser om Solen. Hvad er forskellen på en asteroide og en planet?

## Mission fuldført! @showdialog

Du er igennem asteroidebæltet! ☄️ Næste stop er solsystemets største planet.

Næste mission: **Jupiter**. Dit spil følger med. 🧳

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
})
```
