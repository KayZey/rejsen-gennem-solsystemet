# Dag og nat på Månen

## Dag og nat på Månen ☀️🌑 @showdialog

Månen har **ingen atmosfære**. Der er ingen luft, der kan holde på varmen.

* I **solen** bliver det **meget varmt**. ☀️
* I **skyggen** bliver det **meget koldt**. 🥶

Din astronaut skal tage **5 målinger** af temperaturen. Men pas på!
Bliver det **for varmt** eller **for koldt**, kan rumdragten ikke klare det.

**fase = 4** betyder, at du måler temperatur.

💡 Prøv selv først. Sidder du fast? Så tryk på **pæren**.

## Trin 1: Ny mission

Find **sten = 5**-blokken i saml-blokken (**on sprite overlaps Projectile**). Læg disse blokke ind **under** ``||variables:set fase to 4||``:

**1.** ``||game:splash||``: **Mission: Mål temperaturen 5 steder!**

**2.** Ny variabel: **temp**. ``||variables:set temp to||`` **20**. (Temperaturen i °C.)

**3.** Ny variabel: **maalinger**. ``||variables:set maalinger to||`` **0**. Den tæller dine målinger.

```blocks
sprites.onOverlap(SpriteKind.Player, SpriteKind.Projectile, function (sprite, otherSprite) {
    sprites.destroy(otherSprite)
    if (fase == 3) {
        sten += 1
        if (sten == 5) {
            game.splash("Du har samlet 5 månesten!")
            info.changeLifeBy(1)
            fase = 4
            // @highlight
            game.splash("Mission: Mål temperaturen 5 steder!")
            // @highlight
            temp = 20
            // @highlight
            maalinger = 0
        }
    }
})
let fase = 0
let sten = 0
let temp = 0
let maalinger = 0
```

## Trin 2: Skyggen 🌑

En stor klippe kaster **skygge**. Læg disse blokke ind under **maalinger**:

**1.** ``||sprites:set mySprite to sprite of kind Player||``: Ny variabel: **skygge**. Gør billedet **40 x 40**, og fyld det med **mørkegrå**.

**2.** ``||sprites:set mySprite position to||``: **skygge**, **x = 110**, **y = 80**.

**3.** ``||sprites:set mySprite ghost on||``: **skygge**, **ghost**. (Skyggen skal ikke kunne samle noget.)

**4.** ``||sprites:set mySprite x to||``: **skygge**, **z**, **-1**. (Skyggen ligger **bag** astronauten.)

```blocks
sprites.onOverlap(SpriteKind.Player, SpriteKind.Projectile, function (sprite, otherSprite) {
    sprites.destroy(otherSprite)
    if (fase == 3) {
        sten += 1
        if (sten == 5) {
            game.splash("Du har samlet 5 månesten!")
            info.changeLifeBy(1)
            fase = 4
            game.splash("Mission: Mål temperaturen 5 steder!")
            temp = 20
            maalinger = 0
            // @highlight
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
            // @highlight
            skygge.setPosition(110, 80)
            // @highlight
            skygge.setFlag(SpriteFlag.Ghost, true)
            // @highlight
            skygge.z = -1
        }
    }
})
let fase = 0
let sten = 0
let temp = 0
let maalinger = 0
let skygge: Sprite = null
```

## Trin 3: Målepunkter 🌡️

Læg en ``||loops:repeat 4 times||`` ind under skygge-blokkene. Skriv **5**. Inden i:
* ``||sprites:set mySprite to sprite of kind Player||``: Ny variabel: **maaling**. Tegn et lille termometer. Vælg **Projectile**.
* ``||sprites:set mySprite position to||``: **maaling**. x: ``||math:pick random||`` **10** til **150**. y: ``||math:pick random||`` **30** til **75**.

💡 Du kan bruge **Duplicate** på månesten-løkken og ændre den.

```blocks
sprites.onOverlap(SpriteKind.Player, SpriteKind.Projectile, function (sprite, otherSprite) {
    sprites.destroy(otherSprite)
    if (fase == 3) {
        sten += 1
        if (sten == 5) {
            game.splash("Du har samlet 5 månesten!")
            info.changeLifeBy(1)
            fase = 4
            game.splash("Mission: Mål temperaturen 5 steder!")
            temp = 20
            // @highlight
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
            // @highlight
            for (let index = 0; index < 5; index++) {
                // @highlight
                maaling = sprites.create(img`
                    . . 1 1 . .
                    . 1 2 2 1 .
                    . 1 2 2 1 .
                    . 1 2 2 1 .
                    1 2 2 2 2 1
                    1 2 2 2 2 1
                    . 1 1 1 1 .
                    `, SpriteKind.Projectile)
                // @highlight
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
```

## Trin 4: Termometeret 🌡️

**1.** Åbn ``||game:Game||``. Træk ``||game:on game update every 500 ms||`` ud. Læg en **if**-blok ind: **fase = 4**.

**2.** Inden i: En ``||logic:if true then else||``. Byg betingelsen med ``||logic:and||``:
**astronaut x > skygge left** og **astronaut x < skygge right**. (Står hun i skyggen?)

**3.** Øverst (i skyggen): ``||variables:change temp by||`` **-15**. 🥶

**4.** Under **else** (i solen): ``||variables:change temp by||`` **8**. ☀️

```blocks
// @highlight
game.onUpdateInterval(500, function () {
    if (fase == 4) {
        if (astronaut.x > skygge.left && astronaut.x < skygge.right) {
            temp += -15
        } else {
            temp += 8
        }
    }
})
let fase = 0
let temp = 0
let astronaut: Sprite = null
let skygge: Sprite = null
```

## Trin 5: Vis temperaturen

Læg ``||sprites:mySprite say :) for 500 ms||`` ind **under** if-else-blokken. Vælg **astronaut**.

Byg teksten med ``||text:join||``: ``||variables:temp||`` og **°C**. Skriv et mellemrum før °C.

💡 Tegnet **°** kan du kopiere herfra: **°**

```blocks
game.onUpdateInterval(500, function () {
    if (fase == 4) {
        if (astronaut.x > skygge.left && astronaut.x < skygge.right) {
            temp += -15
        } else {
            temp += 8
        }
        // @highlight
        astronaut.sayText("" + temp + " °C", 500, false)
    }
})
let fase = 0
let temp = 0
let astronaut: Sprite = null
let skygge: Sprite = null
```

## Trin 6: For varmt eller for koldt?

Læg to **if**-blokke ind under ``||sprites:say||``:

**1.** **temp > 120**: ``||game:splash||`` **For varmt! Rumdragten kan ikke køle mere.**, ``||info:change life by -1||``, ``||variables:set temp to||`` **20**.

**2.** **temp < -150**: ``||game:splash||`` **For koldt! Rumdragten kan ikke varme mere.**, ``||info:change life by -1||``, ``||variables:set temp to||`` **20**.

```blocks
game.onUpdateInterval(500, function () {
    if (fase == 4) {
        if (astronaut.x > skygge.left && astronaut.x < skygge.right) {
            temp += -15
        } else {
            temp += 8
        }
        astronaut.sayText("" + temp + " °C", 500, false)
        // @highlight
        if (temp > 120) {
            game.splash("For varmt! Rumdragten kan ikke køle mere.")
            info.changeLifeBy(-1)
            temp = 20
        }
        // @highlight
        if (temp < -150) {
            game.splash("For koldt! Rumdragten kan ikke varme mere.")
            info.changeLifeBy(-1)
            temp = 20
        }
    }
})
let fase = 0
let temp = 0
let astronaut: Sprite = null
let skygge: Sprite = null
```

## Trin 7: Saml en måling

Gå tilbage til saml-blokken (**on sprite overlaps Projectile**).

**1.** Læg en ny **if**-blok ind **lige under** ``||sprites:destroy otherSprite||``. ⚠️ Den skal ligge **over** **fase = 3**-blokken! **fase = 4**.

**2.** Inden i: ``||variables:change maalinger by 1||``

**3.** En **if**-blok: **maalinger = 5**. Inden i: ``||game:splash||`` **Alle 5 målinger er taget!**, ``||info:change life by 1||``, ``||sprites:destroy mySprite||`` **skygge** og ``||variables:set fase to||`` **5**.

```blocks
sprites.onOverlap(SpriteKind.Player, SpriteKind.Projectile, function (sprite, otherSprite) {
    sprites.destroy(otherSprite)
    // @highlight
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
let fase = 0
let sten = 0
let temp = 0
let maalinger = 0
let skygge: Sprite = null
let maaling: Sprite = null
```

## Hvorfor øverst? 🤔 @showdialog

Saml-blokken læser fra **toppen** og ned.

Hvis **fase = 4**-blokken lå **under** **fase = 3**-blokken, ville den 5. månesten også tælle som en måling. For når du tager den 5. sten, bliver fase sat til 4. Og så læser spillet videre ned ...

Rækkefølgen af blokke betyder noget! 🧩

## 🔬 Forsøg: Sol og skygge @showdialog

Lav forsøget sammen med din makker. Brug et **stopur**. ⏱️

**1.** Stil astronauten i **solen**. Hvor mange sekunder går der, før det er **for varmt**?

**2.** Stil astronauten i **skyggen**. Hvor mange sekunder går der, før det er **for koldt**?

**3.** Hvad sker der med temperaturen, når hun går **frem og tilbage**?

## 🔬 Tænk dybere @showdialog

På Månen kan det blive ca. **130 °C** i solen og ca. **−170 °C** i skyggen.
På Jorden er forskellen meget mindre.

**Snak med din makker:**
* Hvad gør **atmosfæren** ved temperaturen på Jorden? Hvorfor er der så stor forskel på Månen?
* En dag på Månen varer ca. **2 uger**. Og en nat varer også ca. 2 uger. Hvad betyder det for en astronaut, der skal bo der?
* I spillet ændrer temperaturen sig meget hurtigt. Er det rigtigt? Hvad har I selv oplevet en sommerdag, når solen går bag en sky?

## Mission fuldført! @showdialog

Flot målt, astronaut! 🌡️ Nu er det tid til at rejse hjem.

Næste mission: **Hjem igen**. Dit spil følger med. 🧳

```template
let asteroide: Sprite = null
let dunk: Sprite = null
let afstand = 0
let fart = 0
let maaneflade: Sprite = null
let astronaut: Sprite = null
let maanesten: Sprite = null
let sten = 0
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
    if (fase == 3) {
        sten += 1
        if (sten == 5) {
            game.splash("Du har samlet 5 månesten!")
            info.changeLifeBy(1)
            fase = 4
        }
    }
})
```
