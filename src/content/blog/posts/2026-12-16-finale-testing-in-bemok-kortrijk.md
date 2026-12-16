---
title: Finale testing in Bemok Kortrijk
author: Tjorven
soort:
  - playtest
pijler:
  - UX
  - DESIGN
  - DEV
samenvatting: >-
  Onze laatste test deden we in Bemok in Kortrijk, met drie groepen kinderen van
  10 tot 12 jaar. De kinderen vonden het spel tof en vroegen meermaals of het in
  de App Store komt. We noteerden nog een reeks kleine fixes, die we vandaag
  voor het indienen afwerken.
inhoud:
  - titel: De testing
    _template: tussentitel
  - tekst: >-
      Onze laatste test deden we in Bemok in Kortrijk. We testten met drie
      groepen: twee groepen van 8 kinderen en een groep van 6, samen 22
      kinderen. Ze waren tussen 10 en 12 jaar, dus ouder dan bij onze vorige
      tests.


      Het spel werkt, maar er zijn nog heel wat dingen die we willen oplossen.
      Gelukkig zijn het allemaal kleine dingen. Vanavond dienen we in, dus Ibe
      en ik werken alles vandaag af. Om merge conflicts in GitHub te vermijden,
      verdelen we het werk: Ibe doet alles wat technisch is, ik alles van stijl
      en UI.
    _template: tekst
  - titel: Wat ons opviel
    _template: tussentitel
  - tekst: >-
      * Niemand ging op de ledstrip staan, ook al lag die in de weg.

      * Niemand tekende iets ongepasts. Een klein ding, maar goed om te weten:
      bij kinderen gebeurt dat minder snel dan bij volwassenen.

      * Kinderen die meekijken, roepen snel wat een ander kind moet doen als het
      vastzit. Dat is eigenlijk goed, zolang ze zich er niet mee moeien.

      * Tekenen duurt langer dan we verwachtten. Kinderen vinden het tekenen dus
      leuker en belangrijker dan we dachten.

      * De kinderen gaven veel meer om de tijd die ze haalden en om het
      competitieve dan om het verhaal.
    _template: tekst
  - titel: Wat de kinderen zeiden
    _template: tussentitel
  - tekst: >-
      * "Wel een tof spel, he."

      * "Da was leuk, komt dat spel in de App Store?" Die vraag kregen we
      meermaals.

      * Zou je het spelen? "Ja, als er meer levels zouden zijn."

      * "Voor kinderen die nie veel buitenspelen is da goed, want dan krijgen
      die toch beweging."

      * "Das wel tof met die lichtjes."

      * "Tof geluidje", terwijl ze naar de Krabbel luisterde.

      * "Kan je ook geen benen hebben?"

      * "Kan je ook een mannetje zonder ogen?"

      * "Misschien die stift een beetje dikker zetten, zodat ik makkelijker kan
      inkleuren."

      * "De skelet-armen zijn raar", toen het silhouet even raar deed.
    _template: tekst
  - titel: "Wat we nog aanpassen: techniek"
    _template: tussentitel
  - tekst: >-
      * Een heel eenvoudige kalibratiecheck, zodat we zeker zijn dat de camera
      niet op het verkeerde kind zit.

      * De brug met twee personen moet beter. Die werkte nog maar bij de helft
      van de duo's.

      * De silhouetten op de achtergrond stonden omgewisseld. Dat fixen we.

      * Een oplossing voor de hotspot: als de verbinding met de gsm wegvalt,
      moeten we nu alles opnieuw opstarten.

      * De iPad moet geblokkeerd zijn tijdens het spel, zodat een kind niet
      opnieuw kan beginnen tekenen. Eventueel komt daar op het einde de score of
      tijd op.
    _template: tekst
  - titel: "Wat we nog aanpassen: stijl en UI"
    _template: tussentitel
  - tekst: >-
      Enkele elementen passen niet bij de rest van de stijl (gescheurde randen
      enzovoort) en tekenen we opnieuw:

      * Het icoon en de animatie op het grote scherm voor "Tik op de iPad" en
      "Aan het tekenen op de iPad".

      * Het icoon voor een speler die klaar is met tekenen en op de andere moet
      wachten. Dat is nu niet duidelijk.


      De tekstballon met de instructies:

      * Komt nu van de Krabbel, maar moet van Puntje komen.

      * Een animatie is beter dan een stilstaand beeld, maar ze gaat te snel. De
      animatie van "armen wijd" duurt maar enkele seconden en loopt in een lus,
      waardoor de armen op en neer gaan. Kinderen denken dan dat ze moeten
      flapperen.

      * Komt iets te laat tijdens het spel.


      Verder:

      * Als een kind op de iPad tikt, vliegt het lichtje naar de iPad, en pas
      iets later verschijnt Puntje. De iPad blijft zwart, of de kinderen kunnen
      er niets doen, tot Puntje er is.

      * In de voice-over zeggen we "Krabbelland" en "Kladland" door elkaar.
      Alles wordt Krabbelland.

      * Muziek speelt de hele tijd, niet enkel tijdens het spel. Liefst met een
      ander muziekje tijdens het tekenen en nog een ander op het einde.

      * Op het einde komt er een duidelijk winmoment. Nu is het spel ineens
      gedaan.
    _template: tekst
  - titel: Een nieuw eindscherm
    _template: tussentitel
  - tekst: >-
      Het scherm met Krabbelland krijgt een vaste rol in het hele verloop:

      * Tijdens het wachten: Krabbelland met een leaderboard op de voorgrond,
      met de beste tijden van andere spelers. We bewaren geen namen, enkel de
      Krabbel en de tijd.

      * Als het spel begint: het scherm wordt zwart.

      * Als Puntje over Krabbelland begint: het scherm toont Krabbelland weer.
      De preview in de tekstballon van Puntje mag dan weg.

      * Als de Krabbel(s) het einde halen: de kinderen zien hun plaats op het
      scorebord en hun Krabbel(s) die rondlopen in hun nieuwe wereld.
    _template: tekst
  - beelden:
      - src: /BAP-BLOG/beelden/IMG_0159.png
      - src: /BAP-BLOG/beelden/IMG_0164.png
    _template: galerij
pubDatetime: 2026-12-16T09:30:00Z
draft: false
---
