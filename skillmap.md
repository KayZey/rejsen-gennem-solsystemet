# rejsen

* name: Rejsen gennem solsystemet
* description: Byg dit eget rumspil, og rejs fra Jorden til Neptun. Dit spil følger med fra mission til mission.
* primarycolor: #1B2A4A
* secondarycolor: #E8772E
* tertiarycolor: #0B1020
* highlightcolor: #FFD23F

## solsystemet

* name: Rejsen gennem solsystemet
* description: Fra opsendelse til landing på planeterne.

### opsendelse

* name: Opsendelse fra Jorden
* description: Få din raket op gennem atmosfæren. Pas på brændstoffet!
* type: tutorial
* tags: tyngdekraft, brændstof
* next: flyvning-maanen
* url: https://github.com/KayZey/rejsen-gennem-solsystemet/tutorials/01-opsendelse

### flyvning-maanen

* name: Flyvning til Månen
* description: Undvig asteroider, og saml brændstof på vej til Månen.
* type: tutorial
* tags: afstand, brændstof
* next: maanelanding
* url: https://github.com/KayZey/rejsen-gennem-solsystemet/tutorials/02-flyvning-maanen

### maanelanding

* name: Månelanding
* description: Brems med raketmotoren, og land blødt i Månens svage tyngdekraft.
* type: tutorial
* tags: tyngdekraft, landing
* next: flyvning-mars
* url: https://github.com/KayZey/rejsen-gennem-solsystemet/tutorials/03-maanelanding

### flyvning-mars

* name: Flyvning til Mars
* description: Brug turbo klogt: tid = strækning ÷ fart.
* type: tutorial
* tags: fart, tid
* next: mars-rover
* url: https://github.com/KayZey/rejsen-gennem-solsystemet/tutorials/04-flyvning-mars

### mars-rover

* name: Mars-roveren
* description: Saml stenprøver med en rover på solceller, mens støvstormene raser.
* type: tutorial
* tags: energi, vejr
* next: asteroidebaeltet
* url: https://github.com/KayZey/rejsen-gennem-solsystemet/tutorials/05-mars-rover

### asteroidebaeltet

* name: Asteroidebæltet
* description: Hold ud i 20 sekunder i asteroidebæltet.
* type: tutorial
* tags: asteroider
* next: jupiter
* url: https://github.com/KayZey/rejsen-gennem-solsystemet/tutorials/06-asteroidebaeltet

### jupiter

* name: Jupiter
* description: Besøg de 4 store måner, mens Jupiters tyngdekraft trækker dig ned.
* type: tutorial
* tags: tyngdekraft, måner
* next: saturn
* url: https://github.com/KayZey/rejsen-gennem-solsystemet/tutorials/07-jupiter

### saturn

* name: Saturn
* description: Find hullerne i Saturns isringe.
* type: tutorial
* tags: ringe, is
* next: uranus
* url: https://github.com/KayZey/rejsen-gennem-solsystemet/tutorials/08-saturn

### uranus

* name: Uranus
* description: Uranus ligger ned, og din styring er drejet.
* type: tutorial
* tags: akse, årstider
* next: neptun
* url: https://github.com/KayZey/rejsen-gennem-solsystemet/tutorials/09-uranus

### neptun

* name: Neptun
* description: Saml målinger i solsystemets kraftigste vinde. Rejsen fuldført!
* type: tutorial
* tags: vind
* url: https://github.com/KayZey/rejsen-gennem-solsystemet/tutorials/10-neptun
