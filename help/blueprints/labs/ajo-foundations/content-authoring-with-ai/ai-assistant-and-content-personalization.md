---
title: KI-gestützte Personalisierung von Inhalten
description: Verwenden Sie die KI von Adobe Journey Optimizer, um markeninterne Betreffzeilen zu generieren, E-Mail-Kopien und -Töne zu verfeinern und in E-Mail-Designer von Firefly generierte Bilder zu erstellen.
doc-type: article
solution: Experience Platform
exl-id: 1f30c920-7b2b-4343-b663-ebbed1ae4709
product_v2:
  - id: edbd1a0e-46c8-49da-8c10-dba9ec80bba9
    internal-label: Experience Platform
source-git-commit: ea468b0eddaacdb7beaa1227c9c335371d089f34
workflow-type: tm+mt
source-wordcount: '1311'
ht-degree: 5%
---

# KI-gestützte Personalisierung von Inhalten

**Zweck:** Erfahren Sie, wie Sie mit der KI von Adobe Journey Optimizer Betreffzeilen generieren, E-Mail-Text verfeinern, den Ton anpassen und markeninterne Firefly-Bilder direkt im E-Mail-Designer erstellen können.

## Lernziele

Am Ende dieses Moduls haben Sie folgende Möglichkeiten:

1. Verwenden Sie KI, um Betreffzeilen und Pre-Header zu generieren.
1. Hero-Text, Beschreibungen, Ton und Messaging verfeinern.
1. Wenden Sie KI-gesteuerte Neuformulierung, Zusammenfassung und Tonanpassungen an.
1. Erzeugen von Bildern mit Adobe Firefly mit Referenz- und Markeneinstellungen.
1. Ersetzen Sie Platzhalter durch generierte Bilder in Ihrem E-Mail-Design.

## Einführung

Die KI-Unterstützung in AJO hilft Ihnen beim Erstellen intelligenterer, markeninterner Inhalte.
Er kann:

- Betreffzeilen generieren
- Vorhandenen Text verbessern
- Anpassen von Ton und Klarheit
- Erstellen von Markenbildern mit Firefly
- Sicherstellen, dass alles mit den Richtlinien für die 5G-Verbindung übereinstimmt

In dieser Übung verbessern Sie die mit KI erstellte E-Mail.

>[!NOTE]
>
>KI ist **nicht deterministisch** was bedeutet, dass sie bei jeder Verwendung etwas anderen Inhalt generieren kann. Was Sie während des Trainings sehen, stimmt möglicherweise nicht genau mit den Screenshots oder Beispielen in diesem Handbuch überein. Das ist okay - konzentrieren Sie sich darauf, den Prozess und die Konzepte zu erlernen, anstatt identische Ergebnisse zu erwarten.

## Erstellen einer E-Mail-Betreffzeile mit KI

1. Kehren Sie zur Kampagne zurück, indem Sie auf die Schaltfläche Zurück klicken, oder bearbeiten Sie die E-Mail, die Sie im vorherigen Modul erstellt haben. Im vorherigen Schritt können Sie auf die Registerkarte **Einstellungen** auf der rechten Seite klicken.
2. Klicken Sie auf E-Mail-Container > Klicken Sie auf die Schaltfläche E-Mail bearbeiten .
3. Klicken Sie auf die Registerkarte Inhalt und dann auf E-Mail-Text .
4. Wählen Sie das Feld **Betreffzeile** aus.
5. Klicken Sie auf **KI-Symbol**. (siehe unten)

   ![KI-Symbol in der Symbolleiste des Betreffzeilenfelds](assets/ai-assistant-and-content-personalization-ai-assistant-icon.png)

6. Sie werden feststellen, dass die Markenrichtlinie standardmäßig ausgewählt ist.
7. Eingabeaufforderung eingeben:

   >Wir starten iPhone 17 und möchten, dass eine Betreffzeile eingängig ist

8. Drücken Sie **Generieren**.
9. Überprüfen Sie die vier generierten Varianten.
10. Wählen Sie die Variante mit der besten Alignment-Punktzahl aus und klicken Sie auf **Auswählen**.

![Auswahl der am besten ausgerichteten Betreffzeilenvariante aus der KI](assets/ai-assistant-and-content-personalization-select-subject-line-variant.png)

>[!NOTE]
>
>Ihre Ergebnisse können völlig anders sein als im Laborhandbuch, sodass Sie sich keine Sorgen machen müssen. Wählen Sie den Ihrer Meinung nach richtigen Titel aus und fahren Sie mit dem Labor fort.




## Heldentitel und -beschreibung verbessern

1. Öffnen Sie die E-Mail, indem Sie auf die Schaltfläche „E-Mail-Textkörper bearbeiten“ klicken.

   ![Schaltfläche „E-Mail-Textkörper bearbeiten“ im Campaign-Editor](assets/ai-assistant-and-content-personalization-edit-email-body-button.png)

2. Klicken Sie auf die **Produkteinprägsame Zeile**.
3. Starten Sie die KI-Unterstützung, indem Sie auf **Erstellen und einen Text auswählen** klicken

   ![Textoption zum Öffnen von KI generieren und auswählen](assets/ai-assistant-and-content-personalization-generate-and-select-text.png)

4. Wählen Sie **Dropdown-Liste „Richtlinien für die 5G** Markenbezeichnung Verbindung“.

   ![Option „Verbindungs-5G-Markenrichtlinien“ im Dropdown-Menü „KI“ ausgewählt](assets/ai-assistant-and-content-personalization-brand-guidelines-dropdown.png)

5. Eingabeaufforderung:

   >*Schreiben Sie eine fette, aufmerksamkeitsstarke Überschrift für den Launch von iPhone 17. Halte es unter 10 Wörtern*

6. Klicken Sie auf Texteinstellungen, um den Ton und die Kommunikationsstrategie zu ändern. Ändern Sie die Kommunikationsstrategie in **FOMO (Fear of Missing Out)** Sprache in **Englisch** und Ton in **Spannend**.

   ![Bedienfeld Texteinstellungen mit FOMO Kommunikationsstrategie und Aufregendem Ton ausgewählt](assets/ai-assistant-and-content-personalization-text-settings-fomo-tone.png)

7. Klicken Sie auf die **Generieren**-Schaltfläche
8. Überprüfen und **Auswählen** der besten Version

![Auswählen des generierten Hero-Überschriftstextes](assets/ai-assistant-and-content-personalization-select-generated-hero-text.png)

## Eingabeaufforderung für Beschreibung

Dieses Mal testen Sie, wie KI dabei helfen kann, Probleme zu finden.

1. Wählen Sie den Text aus, unter dem der Vorlagentext liegt und der keine Bedeutung hat.

   ![Platzhaltertext für Vorlage zur Auswertung ausgewählt](assets/ai-assistant-and-content-personalization-select-templated-text.png)

2. Klicken Sie auf die Schaltfläche „Bewerten“, wie unten dargestellt.

   ![Schaltfläche „Auswerten“ im KI-Textbedienfeld](assets/ai-assistant-and-content-personalization-click-evaluate-button.png)

3. Ihr Originalinhalt wird automatisch mit Ihrer Marke ausgewählt, wie in den Schritten 1 und 2 unten dargestellt. Klicken Sie auf **Auswerten**, um fortzufahren.

   ![Originalinhalte werden vor der Auswertung automatisch anhand von Markenrichtlinien ausgewählt](assets/ai-assistant-and-content-personalization-evaluate-brand-alignment.png)

4. Wie erwartet, bemerken Sie viele Fehler, die gegen die Markenrichtlinien verstoßen. Diese können zwar mithilfe von KI korrigiert werden, in diesem Fall müssen Sie diesen Platzhaltertext jedoch nicht überarbeiten. Stattdessen können Sie alle neuen Inhalte für die Beschreibung eingeben.

   ![Ergebnisse der KI-Bewertung zeigen Verstöße gegen Markenrichtlinien](assets/ai-assistant-and-content-personalization-brand-guideline-errors.png)

5. Sie können entweder dieselben Schritte wie beim Hero-Titel ausführen, indem Sie die unten stehende Eingabeaufforderung verwenden, oder… Um Zeit zu sparen, können Sie auch den Platzhaltertext durch einen fertigen Absatz ersetzen, der unten bereitgestellt wird.

Eingabeaufforderung:

>*Schreiben Sie eine überzeugende Produktbeschreibung für das neue iPhone 17. Heben Sie die beeindruckendsten Funktionen hervor, wie erweiterte Kamera, Akkulaufzeit und Leistung. Der Ton sollte Premium, aufregend und für ein breites Publikum leicht verständlich sein. Halte es unter 3 Sätzen.*

Fertiger Absatz:

>Entdecken Sie die iPhone 17™ - mit einer fortschrittlichen Kamera für atemberaubende Fotos, einer ganztägigen Akkulaufzeit, die Sie am Laufen hält, und einer blitzschnellen Leistung, die Ihnen einen Vorsprung verschafft. Lassen Sie sich diese innovative Erfahrung nicht entgehen.



Ihre E-Mail sieht wie im folgenden Beispiel aus.

![E-Mail-Vorschau nach dem Hinzufügen des neuen KI-generierten Beschreibungstextes](assets/ai-assistant-and-content-personalization-email-with-description-text.png)


## Hinzufügen eines von Firefly generierten Bildes

Bisher haben wir die KI in Betreffzeile und Text getestet. Was ist mit Bildern?

Bevor Sie sich mit der Generierung von KI-Bildern befassen, sollten Sie sich ansehen, welche Erlebnisse Sie erstellen können.

Wir verstehen, dass wir das Geburtsjahr des Profils haben. Eine der Erfahrungen, die wir machen können, ist, einen Block mit verschiedenen Varianten zu erstellen. Mit Adobe Journey Optimizer ist dies möglich und einer der größten Vorteile von Adobe Experience Platform als Basis. Wir werden in unserem nächsten Modul über Experimente sprechen, aber zuerst bereiten wir den Block unten vor.

1. Ziehen Sie eine **Bild**-Komponente in die linke Spalte unter dem Block iPhone 17-Familie .

   ![Ziehen einer Bildkomponente unter den Block der iPhone 17-Familie](assets/ai-assistant-and-content-personalization-drag-image-component.png)

2. Klicken Sie nach außen und wählen Sie dann den Bildplatzhalter aus. (Klicken Sie unbedingt auf das Bild, da sonst die Option Firefly nicht angezeigt wird.)

   ![Auswählen des Bildplatzhalters für den Zugriff auf Firefly-Optionen](assets/ai-assistant-and-content-personalization-select-image-placeholder.png)

3. Klicken Sie unter **Firefly** auf **Generieren und wählen Sie ein Bild aus**.

![Option „Bild generieren und auswählen“ unter Firefly](assets/ai-assistant-and-content-personalization-firefly-generate-select-image.png)

## Referenzbild hochladen

1. &quot;**&quot;**.
2. Wählen Sie **Verbindung 5G Markenrichtlinie** zur Markenauswahl

   ![Anschluss 5G-Markenrichtlinie für Bildreferenzstil ausgewählt](assets/ai-assistant-and-content-personalization-select-brand-guideline-reference.png)

3. Klicken Sie auf **Bild hochladen**

   ![Schaltfläche „Bild hochladen“ im Bereich &quot;Firefly-Referenzstil“](assets/ai-assistant-and-content-personalization-click-upload-image.png)

4. Wählen Sie reference.jpg im Toolkit-Ordner aus.

   ![Auswählen von reference.jpg im Toolkit-Ordner](assets/ai-assistant-and-content-personalization-select-reference-jpg.png)

5. Eingabeaufforderung für Bild hinzufügen
   `Portrait-oriented image of a confident man in his early to mid-40s, standing alone at night in a neon-lit urban street, focused on his smartphone. Cinematic cyberpunk-inspired city atmosphere with colorful LED signs, cool blue and warm orange lighting, shallow depth of field, soft bokeh lights in the background. Modern lifestyle, tech-savvy mood, realistic skin tones, high contrast, photorealistic, professional lighting, ultra-detailed`.

![Firefly-Bildaufforderungsfeld mit eingegebener Hochformat-Beschreibung](assets/ai-assistant-and-content-personalization-firefly-image-prompt.png)

## Auswählen der Bildeinstellungen

Scrollen Sie in der linken Spalte nach unten und klicken Sie auf **Weitere Einstellungen**

![Weitere Einstellungen auswählen](assets/ai-assistant-and-content-personalization-select-more-settings.png)

1. Wählen Sie die folgenden Einstellungen aus:
   - **Verhältnis:** Querformat (4:3)
   - **Content-Typ:** Foto
   - **Farbe und Ton:** Kühler Ton
   - **Beleuchtung:** dramatische Beleuchtung

2. Drücken Sie **Generate**-Taste

![Firefly-Bildeinstellungen einschließlich Verhältnis, Inhaltstyp und Beleuchtung vor der Generierung](assets/ai-assistant-and-content-personalization-firefly-image-settings.png)

&#x200B;3. Wählen Sie die Varianten auf der rechten Seite aus, um sie anzuzeigen, und **Sie einige Ihrer** in Ihrem Assets-Ordner, um sie später zu verwenden. Sie können auch einige weitere Male auf Generieren klicken, um mehr Varianten zu erhalten.

![Durchsuchen Sie Varianten und speichern Sie einige](assets/ai-assistant-and-content-personalization-browse-image-variations.png)

![Im Assets-Ordner speichern](assets/ai-assistant-and-content-personalization-save-image-variations-into-assets.png)

&#x200B;4. Dann einfach **Abbrechen** aus der Bildgenerierungsschnittstelle für den Moment.



## Blockentwurf fertigstellen

1. Klicken Sie in der Benutzeroberfläche von Email Designer auf **Durchsuchen** des Bildblocks.

![Klicken Sie im Bildblock auf Durchsuchen](assets/ai-assistant-and-content-personalization-click-browse-in-image-block.png)

&#x200B;2. Wählen Sie eine Ihrer Varianten aus und klicken Sie auf **Auswählen**

![Wählen Sie eine Ihrer Varianten aus](assets/ai-assistant-and-content-personalization-select-one-of-your-variations.png)

&#x200B;3. Wählen Sie die **Stile** in der rechten Spalte aus und wenden Sie einen gerundeten Rahmenradius von 10 auf das Bild an

![Endgültiges E-Mail-Blockdesign mit abgerundeten Bildecken](assets/ai-assistant-and-content-personalization-final-block-design.png)

Nach einigen Iterationen und Variationen haben Sie das endgültige Design. Ihr endgültiges Layout ähnelt dem obigen Beispiel.

An dieser Stelle sollten Sie sich darauf verlassen, dass Sie die Inhaltserstellung mit KI beschleunigen und verbessern können.

## Zusammenfassung

Sie haben die KI erfolgreich verwendet, um:

- Betreffzeilen generieren
- Hero-Text verfeinern
- Absätze umformulieren
- Meldeton ändern
- Erstellen von Firefly-Bildern mit Branding mithilfe des Referenzstils
- Einfügen von generierten Bildern in Ihre E-Mail

Sie sind jetzt bereit für das nächste Modul - **Personalization und Inhaltsexperiment**, in dem Sie profilgesteuerte Varianten und Tests erstellen.
