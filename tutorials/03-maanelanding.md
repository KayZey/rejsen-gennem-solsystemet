# Månelanding

## Månelanding 🌕 @showdialog

Du er fremme ved Månen. Nu skal du **lande**!

Månens tyngdekraft trækker dit rumskib ned. Du bremser med **raketmotoren** på **A**.
Lander du for hurtigt, styrter du! 💥

Nu får **fase** et nyt tal: **fase = 2** betyder, at du lander på Månen.

💡 Prøv selv først. Sidder du fast? Så tryk på **pæren**.

## Trin 1: Motoren skal også virke ved landingen

Lige nu virker motoren kun ved opsendelsen (**fase = 1**). Den skal også virke ved landingen (**fase = 2**).

**1.** Find ``||controller:on A button pressed||``.

**2.** Højreklik på **if fase = 1**-blokken, og vælg **Duplicate**. Læg kopien ind i A-munden under de andre.

**3.** I kopien: Skift **1** til **2**.

**4.** I kopien: Slet blokken **set rumskib ay to 120**. Ved landingen bruger vi Månens tyngdekraft.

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
let rumskib: Sprite = null
let fase = 0
let fart = 0
```

## Trin 2: Månens overflade

Find **maal = 1**-blokken i ankomst-blokken. Læg disse blokke ind **under** ``||variables:set fase to 2||``:

**1.** ``||game:splash||``: **Mission: Land blødt!**

**2.** ``||sprites:set mySprite to sprite of kind Player||``: Lav en ny variabel: **maaneflade**.
Klik på den grå firkant. Nederst i tegneværktøjet kan du ændre størrelsen. Skriv **160** og **20**.
Fyld den med **grå** med spanden 🪣. Tegn gerne kratere.

**3.** ``||sprites:set mySprite position to||``: **maaneflade**, **x = 80**, **y = 110**.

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
                if (maal == 1) {
                    game.splash("Du er fremme ved Månen!")
                    // @highlight
                    game.splash("Mission: Land blødt!")
                    fase = 2
                    // @highlight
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
                    // @highlight
                    maaneflade.setPosition(80, 110)
                }
            }
        }
    }
})
let rumskib: Sprite = null
let fase = 0
let afstand = 0
let maal = 0
let maaneflade: Sprite = null
```

## Trin 3: Klar til landing

Læg disse blokke ind under maaneflade-blokkene. 🏷️ Vælg **rumskib** i dem alle.

**1.** ``||sprites:set mySprite position to||``: **x = 80**, **y = 15**. (Højt oppe.)

**2.** ``||sprites:set mySprite x to||``: **vy (velocity y)**, **0**. (Står stille.)

**3.** ``||sprites:set mySprite x to||``: **ay (acceleration y)**, **20**.

🌕 Månens tyngdekraft er **20** i spillet. Jordens er **120**. Det er **6 gange** mindre!

**4.** ``||controller:move mySprite with buttons||``: Klik på **+**. Skriv **vx = 50** og **vy = 0**. Nu kan du kun styre til siden.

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
                    // @highlight
                    rumskib.setPosition(80, 15)
                    // @highlight
                    rumskib.vy = 0
                    // @highlight
                    rumskib.ay = 20
                    // @highlight
                    controller.moveSprite(rumskib, 50, 0)
                }
            }
        }
    }
})
let rumskib: Sprite = null
let fase = 0
let afstand = 0
let maal = 0
let maaneflade: Sprite = null
```

## Trin 4: Er du landet?

Find ``||game:on game update||`` (den fra opsendelsen).

**1.** Læg en ny **if**-blok ind **under** **fase = 1**-blokken: **fase = 2**.

**2.** Læg en **if**-blok inden i: **rumskib bottom ≥ 100**. (Bunden af rumskibet rammer Månen.)

**3.** Læg en ``||logic:if true then else||`` inden i: **rumskib vy < 20**. (Er farten lav nok?)

**4.** Læg en ``||game:splash||`` i hver del: **Blød landing!** og under **else**: **Styrt! Prøv igen.**

```blocks
game.onUpdate(function () {
    // @highlight
    if (fase == 2) {
        if (rumskib.bottom >= 100) {
            if (rumskib.vy < 20) {
                game.splash("Blød landing!")
            } else {
                game.splash("Styrt! Prøv igen.")
            }
        }
    }
})
let rumskib: Sprite = null
let fase = 0
```

## Trin 5: Styrt! 💥

Læg disse blokke ind under ``||game:splash||`` **Styrt!**:
* ``||info:change life by -1||``
* ``||scene:camera shake||``
* ``||sprites:set mySprite position to||``: **rumskib**, **x = 80**, **y = 15**
* ``||sprites:set mySprite x to||``: **rumskib**, **vy (velocity y)**, **0**
* En **if**-blok: **score < 10**. Inden i: ``||info:set score to||`` **10** (nødbrændstof)

```blocks
game.onUpdate(function () {
    if (fase == 2) {
        if (rumskib.bottom >= 100) {
            if (rumskib.vy < 20) {
                game.splash("Blød landing!")
            } else {
                game.splash("Styrt! Prøv igen.")
                // @highlight
                info.changeLifeBy(-1)
                // @highlight
                scene.cameraShake(4, 500)
                // @highlight
                rumskib.setPosition(80, 15)
                // @highlight
                rumskib.vy = 0
                // @highlight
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

## Trin 6: Blød landing! Videre mod Mars 🔴

Når du lander blødt, er missionen klaret. Så starter flyvningen mod **Mars**.

Læg disse blokke ind under ``||game:splash||`` **Blød landing!**:
* ``||sprites:set mySprite x to||``: **rumskib**, **ay (acceleration y)**, **0**
* ``||sprites:set mySprite x to||``: **rumskib**, **vy (velocity y)**, **0**
* ``||sprites:destroy mySprite||``: **maaneflade**
* ``||controller:move mySprite with buttons||``: **rumskib**, **vx = 100**, **vy = 100**
* ``||variables:set maal to||``: **2** (Mars)
* ``||variables:set afstand to||``: **40**
* ``||variables:set fase to||``: **0** (flyvning)

```blocks
game.onUpdate(function () {
    if (fase == 2) {
        if (rumskib.bottom >= 100) {
            if (rumskib.vy < 20) {
                // @highlight
                rumskib.ay = 0
                rumskib.vy = 0
                game.splash("Blød landing!")
                // @highlight
                sprites.destroy(maaneflade)
                // @highlight
                controller.moveSprite(rumskib, 100, 100)
                // @highlight
                maal = 2
                // @highlight
                afstand = 40
                // @highlight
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
let rumskib: Sprite = null
let fase = 0
let maal = 0
let afstand = 0
let maaneflade: Sprite = null
```

## 🔬 Forsøg: Jorden mod Månen @showdialog

Lav forsøget sammen med din makker.

**1.** Hvor mange puf brugte I til **opsendelsen** fra Jorden?

**2.** Hvor mange puf bruger I til en blød **landing** på Månen?

**3.** Tryk **ikke** på A. Hvor lang tid tager det at falde ned til Månen? Mål med stopur.

Hvad fortæller jeres tal om tyngdekraften på Jorden og på Månen?

## 🔬 Tænk dybere @showdialog

**Snak med din makker:**
* På Jorden kan man lande med **faldskærm**. Hvorfor kan man ikke bruge faldskærm på Månen? 🪂
* Apollo 11 landede på Månen i 1969 med meget lidt brændstof tilbage. Hvorfor er brændstof så vigtigt ved en landing?

## Mission fuldført! @showdialog

Godt landet, pilot! 🌕 Nu går rejsen videre mod **Mars**.

Næste mission: **Flyvning til Mars**. Dit spil følger med. 🧳

```template
let asteroide: Sprite = null
let dunk: Sprite = null
let maal = 0
let afstand = 0
let fart = 0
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
                    fase = 2
                }
            }
        }
    }
})
```
