# rejsen

* name: Mission Månen
* description: Byg dit eget rumspil: Flyv til Månen, land, udforsk den, og kom sikkert hjem. Dit spil følger med fra mission til mission.
* primarycolor: #1B2A4A
* secondarycolor: #E8772E
* tertiarycolor: #0B1020
* highlightcolor: #FFD23F

## solsystemet

* name: Mission Månen
* description: Fra opsendelse til landing i havet.

### opsendelse

* name: Opsendelse fra Jorden
* description: Få din raket op gennem atmosfæren. Pas på brændstoffet!
* type: tutorial
* tags: tyngdekraft, brændstof
* next: flyvning-maanen
* url: https://github.com/KayZey/rejsen-gennem-solsystemet/tutorials/01-opsendelse

### flyvning-maanen

* name: Flyvning til Månen
* description: Styr farten, undvig asteroider, og saml brændstof på vej til Månen.
* type: tutorial
* tags: afstand, fart
* next: maanelanding
* url: https://github.com/KayZey/rejsen-gennem-solsystemet/tutorials/02-flyvning-maanen

### maanelanding

* name: Månelanding
* description: Brems med raketmotoren, og land blødt i Månens svage tyngdekraft.
* type: tutorial
* tags: tyngdekraft, landing
* next: maanevandring
* url: https://github.com/KayZey/rejsen-gennem-solsystemet/tutorials/03-maanelanding

### maanevandring

* name: Månevandring
* description: Hop rundt på Månen, og saml 5 månesten.
* type: tutorial
* tags: tyngdekraft, masse
* next: dag-og-nat
* url: https://github.com/KayZey/rejsen-gennem-solsystemet/tutorials/04-maanevandring

### dag-og-nat

* name: Dag og nat på Månen
* description: Mål temperaturen i sol og skygge. Der er ingen atmosfære!
* type: tutorial
* tags: temperatur, atmosfære
* next: hjem-igen
* url: https://github.com/KayZey/rejsen-gennem-solsystemet/tutorials/05-dag-og-nat

### hjem-igen

* name: Hjem igen
* description: Flyv ned gennem atmosfæren. Pas på varmen, og brug faldskærmen!
* type: tutorial
* tags: atmosfære, varme
* url: https://github.com/KayZey/rejsen-gennem-solsystemet/tutorials/06-hjem-igen
