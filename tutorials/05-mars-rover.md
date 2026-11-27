# Mars-roveren

## Mars-roveren 🔴 @showdialog

Du er fremme ved **Mars**. Nu skal du køre rundt i en **rover** og samle **5 stenprøver**.

Roveren kører på **solceller**. 🔋☀️
* Batteriet er næsten tomt, når du lander.
* I solskin lader batteriet op.
* Under en **støvstorm** 🌪️ lader det ikke op. Og ingen ved, hvornår stormen kommer!
* Kørsel bruger meget strøm.
* Pas på **klipperne**! 🪨 Kører du ind i en, mister du et liv.

**fase = 3** betyder, at du er på Mars.

💡 Prøv selv først. Sidder du fast? Så tryk på **pæren**.

## Trin 1: Landing på Mars

Find **maal = 2**-blokken i ankomst-blokken. Læg disse blokke ind **under** ``||variables:set fase to 3||``:

**1.** ``||game:splash||``: **Mission: Saml 5 stenprøver!** (læg den lige under den første splash)

**2.** ``||scene:set background color to||``: **orange**, ligesom Mars' røde støv

**3.** To nye variabler: **batteri** og **storm**. ``||variables:set batteri to||`` **20** og ``||variables:set storm to||`` **0**.

**4.** ``||sprites:set mySprite position to||``: **rumskib**, **x = 10**, **y = 60**. Så lander du i venstre side.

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
                if (maal == 2) {
                    game.splash("Du er fremme ved Mars!")
                    // @highlight
                    game.splash("Mission: Saml 5 stenprøver!")
                    fase = 3
                    // @highlight
                    scene.setBackgroundColor(4)
                    // @highlight
                    batteri = 20
                    // @highlight
                    storm = 0
                    // @highlight
                    rumskib.setPosition(10, 60)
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
let batteri = 0
let storm = 0
```

## Trin 2: Klipper og stenprøve 🪨

**1.** Ny variabel: **proever**. ``||variables:set proever to||`` **0**.

**2.** ``||loops:repeat 4 times||`` med **6**. Inden i:
* ``||sprites:set mySprite to sprite of kind Player||``: ny variabel **klippe**. Tegn en klippe. Vælg **Enemy**.
* ``||sprites:set mySprite position to||``: **klippe**. x: pick random **40**–**150**. y: pick random **10**–**110**.

💡 Klipperne er **Enemy**, ligesom asteroiderne. Så mister du et liv, hvis du kører ind i dem. Den kode har du allerede!

**3.** **Under** repeat-munden (ikke inden i!): Lav **én** stenprøve. Ny variabel **proeve**. Tegn en sten. Vælg **Projectile**.
Giv den en tilfældig position, ligesom klipperne.

💡 **Projectile** bruger vi til **mission-ting**: ting, du skal samle på en mission.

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
                if (maal == 2) {
                    game.splash("Du er fremme ved Mars!")
                    game.splash("Mission: Saml 5 stenprøver!")
                    fase = 3
                    scene.setBackgroundColor(4)
                    batteri = 20
                    storm = 0
                    rumskib.setPosition(10, 60)
                    // @highlight
                    proever = 0
                    // @highlight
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
                    // @highlight
                    proeve = sprites.create(img`
                        . . 9 9 . .
                        . 9 1 9 9 .
                        9 9 9 6 9 9
                        9 6 9 9 1 9
                        . 9 9 9 9 .
                        . . 9 9 . .
                        `, SpriteKind.Projectile)
                    // @highlight
                    proeve.setPosition(randint(40, 150), randint(10, 110))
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
let batteri = 0
let storm = 0
let proever = 0
let proeve: Sprite = null
let klippe: Sprite = null
```

## Mission-ting-blokken @showdialog

Nu laver vi en blok, der bestemmer, hvad der sker, når du samler en **mission-ting** (**Projectile**).

Den bliver vigtig. På hver planet lægger du en ny **hvis fase = …**-blok ind i den, ligesom med ankomst-blokken.

## Trin 3: Saml en stenprøve

**1.** Træk ``||sprites:on sprite of kind Player overlaps otherSprite of kind Player||`` ud. Skift det sidste **Player** til **Projectile**.

**2.** ``||sprites:destroy mySprite||`` med **otherSprite**.

**3.** Læg en **if**-blok ind: **fase = 3**. Inden i: ``||variables:change proever by 1||``.

**4.** Læg en ``||logic:if true then else||`` ind under: **proever = 5**.
* Øverst (alle 5 er samlet): ``||game:splash||`` **Mission fuldført!**, ``||info:change life by 1||`` (bonus-liv ❤️), ``||sprites:destroy all sprites of kind||`` **Enemy**, ``||scene:set background color to||`` **sort**, ``||variables:set maal to||`` **3**, ``||variables:set afstand to||`` **30**, ``||variables:set fase to||`` **0**.
* Under **else**: Lav en **ny** stenprøve et tilfældigt sted. 💡 Brug **Duplicate** på stenprøve-blokkene.

```blocks
// @highlight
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
let fase = 0
let proever = 0
let proeve: Sprite = null
let maal = 0
let afstand = 0
```

## Trin 4: Batteriet 🔋

**1.** En ny ``||game:on game update every 500 ms||``. Med en **if**-blok: **fase = 3**.

**2.** Inden i:
* ``||variables:change batteri by 1||``: **-1**. Roveren bruger altid lidt strøm.
* En **if**-blok: **storm = 0**. Inden i: ``||variables:change batteri by 1||`` **3**. ☀️ Solen lader op.
* ``||sprites:mySprite say :) for 500 ms||``: **rumskib**. Sæt den runde ``||variables:batteri||`` ind på **:)**

```blocks
// @highlight
game.onUpdateInterval(500, function () {
    if (fase == 3) {
        batteri += -1
        if (storm == 0) {
            batteri += 3
        }
        rumskib.sayText(batteri, 500, false)
    }
})
let rumskib: Sprite = null
let fase = 0
let batteri = 0
let storm = 0
```

## Trin 5: Kørsel og tomt batteri

Læg disse **if**-blokke ind i batteri-blokken, **før** ``||sprites:say||``:

**1.** **rumskib vx ≠ 0** (kører til siden): ``||variables:change batteri by 1||`` **-3**
**2.** **rumskib vy ≠ 0** (kører op eller ned): ``||variables:change batteri by 1||`` **-3**
**3.** **batteri > 100**: ``||variables:set batteri to||`` **100**
**4.** **batteri ≤ 0**: ``||game:splash||`` **Batteriet er tomt!**, ``||info:change life by -1||``, ``||variables:set batteri to||`` **20**

💡 Vælg **≠** (er ikke lig med) i rullemenuen. Vælg **vx (velocity x)** og **vy (velocity y)**.

```blocks
game.onUpdateInterval(500, function () {
    if (fase == 3) {
        batteri += -1
        if (storm == 0) {
            batteri += 3
        }
        // @highlight
        if (rumskib.vx != 0) {
            batteri += -3
        }
        // @highlight
        if (rumskib.vy != 0) {
            batteri += -3
        }
        // @highlight
        if (batteri > 100) {
            batteri = 100
        }
        // @highlight
        if (batteri <= 0) {
            game.splash("Batteriet er tomt!")
            info.changeLifeBy(-1)
            batteri = 20
        }
        rumskib.sayText(batteri, 500, false)
    }
})
let rumskib: Sprite = null
let fase = 0
let batteri = 0
let storm = 0
```

## Trin 6: Støvstorm! 🌪️

Hvert 3. sekund er der **40 % chance** for støvstorm.

**1.** En ny ``||game:on game update every 500 ms||``: **3000**. Med en **if**-blok: **fase = 3**.

**2.** ``||logic:if true then else||``. Træk ``||math:chance 10 %||`` hen over **true**. Skriv **40**.

**3.** Øverst: ``||variables:set storm to||`` **1** og ``||scene:set background color to||`` **mørkebrun**.

**4.** Under **else**: ``||variables:set storm to||`` **0** og ``||scene:set background color to||`` **orange**.

Kan du samle alle 5 stenprøver uden at løbe tør for strøm?

```blocks
// @highlight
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
let fase = 0
let storm = 0
```

## 🔬 Tænk dybere: Mars @showdialog

**Snak med din makker:**
* Hvad er den bedste strategi, når der kommer en støvstorm? Hvorfor?
* Roveren bruger strøm, selv når den holder stille. Gennemsnitstemperaturen på Mars er **−63 °C**. Hvad tror I, strømmen bruges til?
* I 2018 holdt roveren **Opportunity** op med at virke efter en kæmpe støvstorm. Hvad tror I, der skete?
* Den nyeste Mars-rover, **Perseverance**, har ingen solceller. Hvorfor tror I, man har valgt det?

## Mission fuldført! @showdialog

Godt kørt! 🔴 Nu går rejsen mod **asteroidebæltet**.

Næste mission: **Asteroidebæltet**. Dit spil følger med. 🧳

```template
let asteroide: Sprite = null
let dunk: Sprite = null
let maal = 0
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
                    fase = 3
                }
            }
        }
    }
})
```
