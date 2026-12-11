---
title: "Final Development Consult: feedback 11 december"
author: Tjorven
pijler:
  - DEV
samenvatting: >-
  Laatste dev-consult. Het advies is om met een masker alleen de zone op de
  grond te laten meten, zodat overlappende mensen geen probleem meer zijn, en om
  de app als Electron-app te bouwen. De camera moeten we meteen uitzoeken. Voor
  de jury volstaat een kort dev-gedeelte: de tech stack, onze bewuste keuzes en
  één moeilijk probleem dat we opgelost hebben.
soort: feedback
bron: expert desk DEV
opdracht: >-
  Tracking met de Femto-camera, opbouw van de installatie en voorbereiding
  eindjury 
actiepunten: >-
  Masker voor de zone op de grond (sticker) bouwen en thuis testen

  Kijken hoe het FTI-project met pointcloud en TouchDesigner de trackingzone
  afbakende

  Het spel inpakken als Electron-app

  Camera meteen uitzoeken en vastleggen

  Dev-gedeelte jury voorbereiden: twee slides met tech stack en keuzes (o.a.
  waarom Phaser)

  Eén moeilijk probleem en de oplossing kiezen om te tonen
blokken:
  wat: >-
    Tracking

    * Werk met een masker dat alleen de zone met de sticker op de grond meet.
    Test dat eerst thuis. Dat lukt zeker.

    * Het voordeel: mensen die achter of naast de speler staan, zitten niet meer
    in de weg.

    * Bij haar FTI-project deed ze iets gelijkaardigs. Ze vertrok van een
    pointcloud met coördinaten en stelde in TouchDesigner in waar wel en waar
    niet getrackt werd.


    Opbouw van de app

    * Maak de app met Electron: een website, maar zonder browser errond.


    Camera

    * Zoek de camera echt meteen uit.


    Dev-gedeelte op de eindjury

    * De klant vindt het dev-gedeelte het minst interessant. Hou het dus kort.

    * Toon kort de tech stack en waarom we bepaalde keuzes maakten, bijvoorbeeld
    waarom we voor Phaser kozen.

    * Twee slides zijn zeker genoeg. De jury test het spel daarna zelf en ziet
    dan hoe het werkt.

    * Toon dat het bewuste keuzes waren.

    * Toon één ding dat moeilijk was en waar we uiteindelijk een oplossing voor
    vonden.
  reactie: >-
    Het masker op de grond is een eenvoudige oplossing voor een probleem waar we
    al een tijd mee zitten: in een drukke ruimte loopt er altijd wel iemand door
    het beeld. Door alleen de zone rond de sticker te meten, hoeven we niet te
    raden wie de speler is. We testen het eerst thuis.


    Electron past goed bij ons project. Het spel draait nu al in de browser, dus
    we kunnen bijna alles houden, maar zonder adresbalk en zonder kans dat
    iemand per ongeluk de pagina sluit.


    Voor de jury houden we het dev-gedeelte kort. Als moeilijk probleem tonen we
    waarschijnlijk de tracking met de Femto-camera: hoe we van ruwe lichaamsdata
    naar betrouwbare poses kwamen.
beelden:
  - src: /BAP-BLOG/beelden/FINALDEV.png
pubDatetime: 2026-12-11T20:35:00Z
draft: false
---
