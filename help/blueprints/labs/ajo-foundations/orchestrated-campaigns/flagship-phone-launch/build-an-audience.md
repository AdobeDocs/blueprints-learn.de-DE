---
title: Erstellen einer Zielgruppe
description: Erfahren Sie, wie Sie die Aktivität Zielgruppe aufbauen in einer orchestrierten Kampagne verwenden können, um aktive Kundenzeilen mit einem bestimmten Telefon anzusprechen, indem Sie relationale Schemabedingungen verwenden.
doc-type: article
solution: Experience Platform
exl-id: 697d3edb-2b63-4038-a934-3587495e17f7
source-git-commit: 44d25df10492b3df80fe3887f75ab71e1ebf4743
workflow-type: tm+mt
source-wordcount: '855'
ht-degree: 0%
---

# Erstellen einer Zielgruppe

## Ziel

In den nächsten Schritten erstellen Sie die Audience, die Sie für die Kampagne ansprechen möchten. Dabei handelt es sich um alle aktiven Line-Inhaber, die über eine Marke verfügen, die dem Flaggschiff-Telefon entspricht, das gerade gestartet wird.  Ziel ist es, die Gruppe, die Sie ansprechen möchten, mit einer SMS anzusprechen, die sie dazu anhält, ihre Telefone zu aktualisieren.



## Hinzufügen der Aktivität „Zielgruppe aufbauen“

1. Klicken Sie auf der Arbeitsfläche auf das Symbol **+** und wählen Sie dann die Aktivität **Zielgruppe aufbauen** aus, um sie zum Workflow hinzuzufügen

   ![Hinzufügen der Aktivität „Zielgruppe aufbauen“ zur Workflow-Arbeitsfläche](assets/build-an-audience-add-activity.png)



2. In der rechten Leiste sehen Sie die Eigenschaften Zielgruppe erstellen . Aktualisieren Sie die Bezeichnung so, dass sie Folgendes angibt: `Active Lines with Apple`

![Zielgruppen-Kennzeichnung mit Apple auf „Aktive Zeilen“ setzen](assets/build-an-audience-set-label.png)


## Select-Zielgruppendimension

Der nächste Schritt besteht darin, die **Zielgruppendimension** auszuwählen (d. h. welche Tabelle Sie abfragen möchten). Führen Sie die folgenden Schritte aus:

1. Klicken Sie auf das **Suchsymbol** im Feld Zielgruppendimension .

   ![Suchsymbol im Feld „Zielgruppendimension“](assets/build-an-audience-search-targeting-dimension.png)

2. Suchen Sie im Popup nach der Tabelle **dep-rel: customer line** und wählen Sie sie aus. Klicken Sie dann auf die Schaltfläche **Bestätigen**.

![Select die Tabelle dep-rel: customer line und klicken Sie auf Confirm](assets/build-an-audience-select-customer-line-table.png)

>[!NOTE]
>
>Denken Sie immer an die **Zielgruppendimension** jeder Zielgruppe, die Sie erstellen. In den nächsten Schritten erfahren Sie mehr über die Bedeutung.

>[!NOTE]
>
>Wenn Sie ein in Adobe erstelltes Schema auswählen, beachten Sie, dass das Schema mit -> *(caas)* beginnt. Dies ist lediglich ein Namespace, der auf die Tabellen im relationalen Speicher angewendet wird und für Campaign as a Service steht:)



## Zielgruppe erstellen

Nachdem Sie nun Ihre Zielgruppendimension ausgewählt haben (welches relationale Schema Sie abfragen möchten), können Sie mit der Erstellung Ihrer Definition beginnen.

1. Klicken Sie in der rechten Leiste auf die Schaltfläche **Zielgruppe erstellen**

   ![Schaltfläche „Zielgruppe erstellen“ in der rechten Leiste](assets/build-an-audience-click-create-audience.png)

2. Nächster Klick auf die Schaltfläche **Bedingung hinzufügen**

![Schaltfläche „Bedingung hinzufügen“ für die Zielgruppendefinition](assets/build-an-audience-click-add-condition.png)



## Bedingung(en) erstellen

Jetzt ist es an der Zeit, die Logik der Zielgruppe mithilfe der im Schema gefundenen Attribute zu schreiben. Ziel ist es, alle aktiven Kundenzeilen zu finden, die ein Make-of-Apple verwenden.

### Erstellen von #1

1. Legen Sie die Bedingung anhand der folgenden Informationen fest:
   - **Attribut**: `Active Line`
   - **Wert**: `true`

   ![Bedingung 1 auf „Aktive Zeile gleich wahr“ gesetzt](assets/build-an-audience-condition-active-line-true.png)

2. Klicken Sie auf das Symbol **Aktualisieren**, um die für die Bedingung geltenden Zahlen anzuzeigen.

![Aktualisierungssymbol mit einer qualifizierten Anzahl von 241 für die Bedingung 1](assets/build-an-audience-condition-1-refresh-count.png)

>[!TIP]
>
>Sie sehen das Ergebnis 241, wenn Sie die Bedingung korrekt erstellt haben



### Erstellen von #2

1. Klicken Sie auf die Schaltfläche **Bedingung hinzufügen** und wählen Sie das Schema **dep-rel:** **Product \[Lookup]** aus, indem Sie auf das Symbol **>** klicken

   ![Select the dep-rel: Product [Lookup] schema by click the > icon](assets/build-an-audience-select-product-lookup-schema.png)


2. Suchen Sie nach dem Feld mit dem Namen **Make**, klicken Sie auf die drei Punkte und wählen Sie **Werteverteilung** aus

   ![Option zur Werteverteilung für das Feld „Make“](assets/build-an-audience-make-distribution-of-values.png)



3. Beachten Sie die verschiedenen Werte. Du möchtest nur `Apple` und zum Glück hat es keine 100 verschiedenen Schreibweisen. Klicken Sie auf das Apple-Feld **1&rbrace;, um es auszuwählen, und klicken Sie dann oben rechts auf das Select-Attribut und die Wertschaltfläche**.**&#x200B;**

   ![Apple-Wert mit Select-Attribut und Werteschaltfläche ausgewählt](assets/build-an-audience-select-apple-attribute-value.png)

   >[!NOTE]
   >
   >Dies ist ein Paradebeispiel dafür, wo der Datenarchitekt das Schema mit Auflistungen hätte entwerfen sollen.  Auf diese Weise muss ein Marketer den Wert nicht manuell auswählen/eingeben.  Schande über den Datenarchitekten!



4. Das Feld `Make` wird automatisch zusammen mit den unten aufgeführten Bedingungen hinzugefügt.
   - **Benutzer:** `Equal to`
   - **Wert:** `Apple`
   - **Groß-/Kleinschreibung beachten:** `Enabled`

5. Klicken Sie auf das Symbol **Berechnen**, und Sie sehen 85 als Ergebnis.

![Bedingung 2 berechnete Anzahl von 85](assets/build-an-audience-condition-2-final-count.png)

>[!NOTE]
>
>Beachten Sie die Verwendung des AND-Operators in der Gruppe. Ob Sie dies in einer einzelnen Gruppe wie der gezeigten oder in mehreren Gruppen erstellen, das UND ist wichtig, da es koordinierten Kampagnen mitteilt, dass beide Bedingungen erfüllt sein müssen.



## Anzahl überprüfen

1. Klicken Sie auf das Symbol **Berechnen** in der rechten Leiste unter der Überschrift Zielgruppenprofile , um eine genaue Schätzung der Zielgruppengröße zu erhalten. **65** wird als **endgültige Zählung** angezeigt.

   ![Symbol „Berechnen“ mit einer endgültigen Zielgruppengröße von 65](assets/build-an-audience-calculate-final-audience-size.png)

   >[!NOTE]
   >
   >Beachten Sie, dass jede einzelne Bedingung eine andere Zahl zurückgab (Bedingung #1 —> 241 und Bedingung #2 —> 85), aber die endgültige Zielgruppengröße die kleinere der beiden Bedingungen war.  Dies liegt an diesem AND-Operator.



2. Falls die endgültige Zählung von **65** angezeigt wird, klicken Sie oben rechts im Bildschirm auf die Schaltfläche **Bestätigen** und dann oben rechts auf die Schaltfläche **Speichern**, um Ihre Arbeit zu speichern.



## Challenge

Angenommen, Sie haben für einen Moment die letzte Bedingung eingegeben, sodass `Make` gleich `apple` (in Kleinbuchstaben) war, und Sie haben die Konfigurationsoption für `Case sensitive` umgeschaltet `on`.  Dadurch würde die Anzahl der Bedingungen für den Datensatz gleich 0 sein.  Man hätte also 241 aktive Linien und 0, wobei die Marke Apfel ist.



**Wie hoch wäre in diesem Fall die endgültige Zielgruppengröße?**

![Letzte Bedingung, die eine Datensatzanzahl von 0 anzeigt „Letzte Bedingung ist 0“](assets/build-an-audience-challenge-zero-count-condition.png "Letzte Bedingung ist 0")

## Antwort

Es ist null. Weißt du, warum?

![Erklärung, warum die endgültige Zählung null ist](assets/build-an-audience-answer-zero-count-explanation.png)



## Zusammenfassung

Sie haben eine Zielgruppe erfolgreich erstellt und sollten jetzt sehen, wie einfach es ist, Ihre Zahlen innerhalb der Aktivität Zielgruppe aufbauen zu entwickeln und zu validieren.

![Die Aktivität „Zielgruppe aufbauen“ wurde nach der Zusammenfassung abgeschlossen](assets/build-an-audience-recap-completed-audience.png)
