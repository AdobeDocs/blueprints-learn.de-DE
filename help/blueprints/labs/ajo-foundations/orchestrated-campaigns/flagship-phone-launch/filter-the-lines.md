---
title: Zeilen filtern
description: Erfahren Sie, wie Sie abgemeldete Kundenzeilen mit einer Aufspaltungsaktivität herausfiltern und Dimensionsänderung verwenden können, um die Zieldimension eines Workflows an die SMS-Kanalkonfiguration anzupassen.
doc-type: article
solution: Experience Platform
exl-id: fb556a27-5c73-4457-ae98-dba43d445c7f
product_v2:
  - id: edbd1a0e-46c8-49da-8c10-dba9ec80bba9
    internal-label: Experience Platform
source-git-commit: 8d5a87f094e2fba7abd7f5a9acf8e9e775d9b534
workflow-type: tm+mt
source-wordcount: '748'
ht-degree: 0%
---

# Zeilen filtern

## Ziel

In den nächsten Schritten werden Sie alle Zeilen herausfiltern, die aufgrund ihrer Abmeldung auf Zeilenebene tatsächlich nicht mit einer SMS-Nachricht angesprochen werden dürfen.  Sie können sich hier nicht auf die Profilzustimmung verlassen, da dies ein Ziel auf Zeilenebene ist.



## Aufspaltungsaktivität einrichten

1. Klicken Sie auf das Symbol **+** in der unteren Transition der Aktivität Verzweigung und wählen Sie im Popup die Aktivität **Aufspaltung** aus.

   ![Fügen Sie eine Aufspaltungsaktivität zum unteren Verzweigungszweig hinzu](assets/filter-the-lines-add-split-activity.png)



2. Aktualisieren Sie in der rechten Leiste die Bezeichnung , sodass sie Folgendes angibt: `Filter out opt'd out lines`

   ![Der Titel der Aufspaltungsaktivität wurde zum Filtern von Opt-out-Zeilen festgelegt](assets/filter-the-lines-set-split-label.png)



3. Erweitern Sie in der rechten Leiste den Abschnitt **Standardsegment** und klicken Sie auf die Schaltfläche **Filter erstellen**

   ![Schaltfläche „Filter erstellen“ im Abschnitt „Teilmenge“](assets/filter-the-lines-create-filter-button.png)



4. Fügen Sie eine Bedingung hinzu, um sicherzustellen, dass Sie alle Kundenzeilen entfernen, die vom SMS-Messaging abgemeldet wurden, und klicken Sie dann auf **Bestätigen**.

   ![Bedingung zum Entfernen von Kundenzeilen, die von SMS abgemeldet wurden](assets/filter-the-lines-sms-optin-condition.png)

   >[!NOTE]
   >
   >Sie müssen herausfinden, wie Sie die Bedingung erstellen, aber das Endergebnis stimmt mit dem obigen Screenshot überein.  Du hast das!



5. Klicken Sie auf die Schaltfläche Speichern oben rechts, um Ihre Arbeit zu speichern.  Ihre Arbeitsfläche sieht nun wie folgt aus\…

![Workflow-Arbeitsfläche nach dem Speichern der Aufspaltungsaktivität](assets/filter-the-lines-canvas-after-split-save.png)



## Dimensionsänderung hinzufügen

1. Klicken Sie auf der Workflow-Arbeitsfläche nach der hinzugefügten Aufspaltungsbedingung auf das Symbol **+** und wählen Sie die Aktivität **Dimensionsänderung** aus

   ![Fügen Sie die Aktivität Dimensionsänderung nach der Bedingung der Aufspaltung hinzu](assets/filter-the-lines-add-change-dimension-activity.png)

2. Aktualisieren Sie die Eigenschaften der Dimensionsänderung wie unten beschrieben und klicken Sie auf **Bestätigen**:
Bezeichnung: `Convert Line to Account`
Neue Zielgruppendimension: `dep-rel: Customer Account`

   ![Zieldimension bearbeiten](assets/filter-the-lines-add-edit-target-dimension.png)

   ![Zieldimension bearbeiten](assets/filter-the-lines-add-select-target-dimension.png)



## Hinzufügen der SMS-Aktivität

1. Klicken Sie auf das Symbol **+**, nachdem Sie die Dimension „Ändern“ hinzugefügt haben, und wählen Sie die **Aktivität für mobile Nachrichten**

   ![Fügen Sie die Aktivität Nachricht für Mobilgeräte nach der Aufspaltungsbedingung hinzu](assets/filter-the-lines-add-sms-activity.png)

   ![SMS-Aktivität zur Workflow-Arbeitsfläche hinzugefügt](assets/filter-the-lines-sms-activity-on-canvas.png)



2. Klicken Sie in der rechten Leiste auf die Schaltfläche **Mobile Nachricht bearbeiten**, um mit der Konfiguration der SMS-Nachricht zu beginnen

   ![Schaltfläche Mobile-Nachricht bearbeiten in der rechten Leiste](assets/filter-the-lines-edit-sms-button-only.png)



3. Klicken Sie in der oberen Navigationsleiste auf das Menüelement Aktionen und wählen Sie dann aus der Dropdown-Liste Mobile-Nachrichtenkonfiguration den zuvor erstellten Kanal aus.

![Dropdown-Liste „SMS-Konfiguration“ mit Fehlermeldung „Keine Ergebnisse“](assets/filter-the-lines-sms-configuration-no-results.png)

>[!CAUTION]
>
>Oh nein 🫨!  Warum gibt es keine Ergebnisse?  Haben Sie Ihren SMS-Kanal nicht bereits eingerichtet?  Ist das Produkt kaputt?
>
>AUSFLIPPEN!!!!!!!!!



## Ausbruchsmoment

Die Kanalkonfiguration für SMS wurde bereits von Ihnen vorab eingerichtet und sieht derzeit so aus…

![Die Konfiguration der Ausführungsdetails wird im Labor „SMS-Kanal konfigurieren“ eingerichtet](assets/configure-sms-channel-final-execution-details.png)

**So liest du das:**

- Versand einer Nachricht pro Zieldimension (d. h. Kundenkonto) auf der Anzahl der zugehörigen Datensätze, die in der sekundären Dimension (d. h. Kundenzeile) gefunden wurden
- Jeden SMS-Versand unter Verwendung der in der sekundären Dimension (d. h. „Kundenzeile„) enthaltenen Mobiltelefonnummer ausführen

Diese einzigartige Möglichkeit, viele Nachrichten an ein Profil zu senden, ist eine der Hauptfunktionen von Orchestrierten Kampagnen, die es von Journey unterscheidet. Ihre Umstellung, die zur Aktivität „Mobile Nachricht“ führt, ist jedoch auf das Kundenkonto festgelegt. Auf diese Weise können Sie sie zum Versandzeitpunkt wieder an das Echtzeit-Kundenprofil anbinden, sodass Versand- und Tracking-Informationen aus Nachrichten einem Profil zugeordnet werden.


Wie bringt man das hier zum Laufen? Ändern Sie die Zielgruppe für die Nachrichtenausführung, sodass sie Ihrer Kanalkonfiguration 😀



## Ziel ändern und SMS-Nachrichtenkonfiguration abschließen

1. Klicken Sie auf die Schaltfläche Zurück im Bildschirm zur SMS-Bearbeitung

   ![Zurück-Schaltfläche zum Verlassen des SMS-Bearbeitungsbildschirms](assets/filter-the-lines-exit-sms-editor.png)



2. Wenn die Mobile-Nachrichtenaktivität ausgewählt ist, ändern Sie in der rechten Leiste zunächst die Option Zielauswahl von der Standardoption Eine Nachricht pro Profil zur Option **Eine Nachricht pro sekundärer Dimension** und klicken Sie dann zurück auf **Mobile-Nachricht bearbeiten**

   ![Ändern Sie die Zielgruppe und bearbeiten Sie dann die Schaltfläche Mobile-Nachricht in der rechten Leiste](assets/filter-the-lines-edit-sms-button.png)



3. Klicken Sie in der oberen Navigationsleiste auf den **Aktionen** und wählen Sie dann aus der Dropdown-Liste Mobile-Nachrichtenkonfiguration den zuvor erstellten Kanal aus.

   ![SMS-Konfiguration zeigt den ausgewählten Kanal erfolgreich an](assets/filter-the-lines-sms-configuration-selected.png)



## Zusammenfassung

Sie haben alle Zeilen herausgefiltert, die aufgrund des Opt-outs nicht zur Zielgruppenbestimmung mit einer SMS-Nachricht zugelassen werden konnten, die Dimension von Zeile zu Konto geändert und schließlich die SMS-Aktivität für diejenigen erfolgreich konfiguriert, die zur Zielgruppenbestimmung zugelassen wurden.
Hoffentlich haben Sie auch eine sehr wichtige Sache gelernt - **Ihr Ziel muss mit der Kanalkonfiguration übereinstimmen, die Sie verwenden möchten**
