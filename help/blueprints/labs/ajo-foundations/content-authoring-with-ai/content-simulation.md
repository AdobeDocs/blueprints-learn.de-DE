---
title: Inhaltsimulation
description: Erfahren Sie, wie Sie das Simulationstool von Adobe Journey Optimizer mit Beispielprofildaten verwenden, um personalisierte Felder, Inhaltsvarianten und Fallback-Verhalten zu validieren.
doc-type: article
solution: Experience Platform
exl-id: 3e2b064f-5680-461c-a49e-2a61514e146f
product_v2:
  - id: edbd1a0e-46c8-49da-8c10-dba9ec80bba9
    internal-label: Experience Platform
source-git-commit: c0adb1eab9b0a1315e2041c1f2cb89a4bfdae4b2
workflow-type: tm+mt
source-wordcount: '509'
ht-degree: 0%
---

# Inhaltsimulation

**Zweck:** Validieren von Personalisierung, Bedingungslogik und Inhaltsvarianten mithilfe der Simulations- und Testversand-Tools von Adobe Journey Optimizer.

## Lernziele

Am Ende dieses Moduls haben Sie folgende Möglichkeiten:

1. Hochladen und Verwenden von Testprofildaten für die Simulation.
1. Validieren von personalisierten Feldern und Variantenlogik.
1. Testen Sie das Fallback-Verhalten auf fehlende oder nicht übereinstimmende Daten.

## Einführung

In diesem Modul testen Sie Ihre E-Mail mit **zwei bedingten Varianten** mithilfe des Simulationstools in Adobe Journey Optimizer.
Auf diese Weise können Sie sich eine Vorschau davon ansehen, wie Ihre personalisierte Nachricht verschiedenen Kundinnen und Kunden angezeigt wird, und so die Genauigkeit gewährleisten, bevor Sie die Kampagne starten.

Sie verwenden die Beispieltestprofildatei **sample.csv** aus Ihrem Toolkit.

![Beispiel-Testprofildatei sample.csv aus dem Toolkit](assets/content-simulation-sample-csv-toolkit-file.png)

## Öffnen des Simulationstools

1. Öffnen Sie die abgeschlossene E-Mail.
2. Klicken Sie in der E-Mail **Inhalt simulieren**.

![Klicken auf Inhalt simulieren und wählen Sie Inhaltsvariante simulieren aus](assets/content-simulation-click-simulate-content-variation.png)

Nach einigen Sekunden wird ein Simulationsfenster geöffnet.

## Hochladen der Testprofildaten

1. Klicken Sie **unten** Hochladen“, um die Eingabedaten hochzuladen.

   ![Upload-Schaltfläche für Eingabedaten im Simulationsbereich](assets/content-simulation-click-upload-input-data.png)

&#x200B;3. Wählen Sie **sample.csv** aus und klicken Sie auf **Weiter**.

   ![Auswählen von sample.csv und Klicken auf „Öffnen“](assets/content-simulation-choose-sample-csv-continue.png)

AJO verarbeitet die Datei und bereitet die Vorschau rechtzeitig vor.
![Variantenvorschau](assets/content-simulation-variation-previews.png)


## Varianten-Rendering überprüfen

Wenn Sie in Ihrer E-Mail auf Inhalt simulieren klicken, zeigt AJO basierend auf den hochgeladenen Profilen Varianten nebeneinander an.

**Erwartete Ergebnisse:**

- **Alex** → sieht **Variante 1** (Alter über 40)
Klicken Sie auf das Stiftsymbol über der ersten Variante, um **Variantendetails anzeigen**

![Klicken Sie auf das Stiftsymbol, um Variantendetails anzuzeigen](assets/content-simulation-click-pencil-icon.png)

Die Karte wechselt, um die Details anzuzeigen, auf denen die Personalisierung basiert
![Alex-Profil-Rendering-Variante 1 für Kinder über 40 &#x200B;](assets/content-simulation-variant-1-age-above-40.png)

- **Jason** → sieht **Variante 2** (Alter unter 40)
Klicken Sie auf das Stiftsymbol über der zweiten Variante, um **Variantendetails anzeigen**

![Klicken Sie auf das Stiftsymbol, um Variantendetails anzuzeigen](assets/content-simulation-click-pencil-icon-for-second-variant.png)

Vertauschen Sie die Ansicht von nebeneinander in **Vertikal gestapelt**, um Jasons Details und Personalisierung nebeneinander zu betrachten

![Jason-Profil-Rendering-Variante 2 für Kinder unter 40 &#x200B;](assets/content-simulation-swap-view-to-vertically-stacked.png)

Beim Scrollen in den E-Mail-Inhalt können wir den vollständigen Namen von Jason sowie das Bild des bedingten Inhalts sehen, das wir ausgewählt haben. Wie cool ist das denn!

![Personalisiertes Feld mit vollem Namen wird für Jason in Variante 2 angezeigt](assets/content-simulation-personalized-name-field-variant-2.png)



## Fallback-Verhalten überprüfen

**Fallbacks und Standardeinstellungen:** Sie, dass Ihre E-Mail fehlende Daten oder Szenarien, in denen keine Übereinstimmung erzielt werden kann, ordnungsgemäß verarbeitet. Simulieren Sie beispielsweise ein Profil mit einem leeren Feld „Geburtsjahr“ oder eines, das für kein Zielangebot qualifiziert ist. Die Vorschau sollte entweder einen standardmäßigen Inhaltsbaustein oder einen sinnvollen Platzhalter anstelle von beschädigtem oder leerem Inhalt anzeigen. Wenn Ihre Simulation einen leeren Abschnitt anzeigt, in dem die Inhalte sein sollten, bedeutet dies, dass Sie möglicherweise ein Fallback-Angebot oder Standardtext in Ihrem Design konfigurieren müssen.


## Zusammenfassung

In diesem Modul haben Sie erfolgreich:

- Simulierte personalisierte Inhalte mithilfe von Beispielprofilen
- Validierte Variantenwechsellogik
- Bestätigte personalisierte Felder werden korrekt ausgefüllt

Sie sind nun bereit für das nächste Modul: **Markenausrichtung**,
wo Sie Ihre E-Mail anhand der Richtlinien für die 5G-Marke von Connection mithilfe von KI bewerten werden.
