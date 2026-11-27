# Saturn

## Saturn 🪐 @showdialog

Du er fremme ved **Saturn**. Saturn er kendt for sine **ringe** af **is og sten**.

Din mission: **Flyv gennem 6 isringe.** Hver ring har ét hul. Find det! 🧊

**fase = 6** betyder, at du er ved Saturn.

💡 Prøv selv først. Sidder du fast? Så tryk på **pæren**.

## Trin 1: Ankomst til Saturn

Find **ankomst-blokken**. Læg en ny **if**-blok ind nederst: **maal = 5**. Læg disse blokke ind:

* ``||game:splash||``: **Du er fremme ved Saturn!**
* ``||game:splash||``: **Mission: Flyv gennem 6 isringe!**
* ``||variables:set fase to||``: **6**
* ``||sprites:set mySprite position to||``: **rumskib**, **x = 80**, **y = 100**
* Ny variabel **ringe**: ``||variables:set ringe to||`` **0**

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
                if (maal == 5) {
                    game.splash("Du er fremme ved Saturn!")
                    game.splash("Mission: Flyv gennem 6 isringe!")
                    fase = 6
                    rumskib.setPosition(80, 100)
                    ringe = 0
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
let ringe = 0
```

## Trin 2: Tæl ringene

**1.** En ny ``||game:on game update every 500 ms||``: **1500**. Med en **if**-blok: **fase = 6**.

**2.** Inden i: ``||variables:change ringe by 1||``.

**3.** En **if**-blok: **ringe = 9**. (6 ringe + lidt tid til at flyve igennem den sidste.) Inden i:
* ``||game:splash||``: **Du er igennem Saturns ringe!**
* ``||info:change life by 1||`` (bonus-liv ❤️)
* ``||variables:set maal to||`` **6**, ``||variables:set afstand to||`` **60**, ``||variables:set fase to||`` **0**

```blocks
// @highlight
game.onUpdateInterval(1500, function () {
    if (fase == 6) {
        ringe += 1
        if (ringe == 9) {
            game.splash("Du er igennem Saturns ringe!")
            info.changeLifeBy(1)
            maal = 6
            afstand = 60
            fase = 0
        }
    }
})
let fase = 0
let ringe = 0
let maal = 0
let afstand = 0
```

## En ring med et hul @showdialog

En ring er en række af **11 isklumper** fra venstre til højre. Men én af dem mangler, så der er et **hul**. 🕳️

Vi bruger en ny slags løkke: ``||loops:for index from 0 to 4||``.
Den gentager ting og **tæller** samtidig: 0, 1, 2, 3 … **index** er tallet, den er nået til.

Isklump nummer **index** skal stå på **x = index × 15 + 7**. Så kommer de på række.

## Trin 3: Lav en ring

Læg en **if**-blok ind i ring-blokken, **før** **ringe = 9**: **ringe ≤ 6**. Inden i:

**1.** Ny variabel **hul**. ``||variables:set hul to||``: pick random **0** til **10**. (Hvilken klump der mangler.)

**2.** ``||loops:for index from 0 to 4||``: Skift **4** til **10**.

**3.** Inden i løkken: En **if**-blok: **index ≠ hul**. (Lav kun en klump, hvis det ikke er hullet.) Inden i:
* ``||sprites:set projectile to projectile from side||``: ny variabel **isklump**. Tegn is. **vx = 0**, **vy = 40**.
* ``||sprites:set mySprite x to||``: **isklump**, **x**. Byg: ``||math:0 + 0||`` med ``||math:0 × 0||`` inden i: **index × 15 + 7**.
* ``||sprites:set mySprite kind to||``: **isklump**, **Enemy**.

```blocks
game.onUpdateInterval(1500, function () {
    if (fase == 6) {
        ringe += 1
        // @highlight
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
let fase = 0
let ringe = 0
let hul = 0
let isklump: Sprite = null
let maal = 0
let afstand = 0
```

## 🔬 Tænk dybere: Saturn @showdialog

**Snak med din makker:**
* Saturns ringe er ca. **280.000 km** brede, men de fleste steder kun ca. **10 m til 1 km** tykke. Hvordan ville ringene se ud, hvis spillet var i målestok?
* I jeres lærebog står der, at Saturn har **49 måner**. I dag kender man **over 270**. Hvorfor ændrer tallet sig? Kan man stole på en lærebog?
* Saturn er så let i forhold til sin størrelse, at den ville kunne **flyde** på vand. Hvad siger det om, hvad Saturn er lavet af?

## Mission fuldført! @showdialog

Godt flyvet gennem ringene! 🪐 Nu går rejsen mod den mærkelige planet, der ligger ned.

Næste mission: **Uranus**. Dit spil følger med. 🧳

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
})
```
