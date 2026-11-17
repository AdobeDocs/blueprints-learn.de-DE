---
title: Test-Journey
description: Verwenden Sie den Journey-Testmodussimulator, um ein im Lieferumfang enthaltenes Auftragsereignis in einen Trigger zu versetzen und vor der Veröffentlichung zu bestätigen, dass der Trigger und die Aktionslogik korrekt ausgeführt werden.
doc-type: article
solution: Experience Platform
exl-id: fc3dbfb9-b44b-4866-acc9-398a8b52f2b9
product_v2:
  - id: edbd1a0e-46c8-49da-8c10-dba9ec80bba9
    internal-label: Experience Platform
source-git-commit: cdd5113ade5b2e4b75a5572a3a83aecd2918e297
workflow-type: tm+mt
source-wordcount: '429'
ht-degree: 0%
---

# Test-Journey

## Lernziel

Verwenden Sie die Journey-Test-Tools, um zu überprüfen, ob der Ereignis-Trigger und die Journey-Logik korrekt konfiguriert sind.

## Testen der Journey

1. Wenn Sie sich noch nicht auf der Journey befinden, klicken Sie auf **Journey** in der linken Leiste und auf der **Durchsuchen** wenn keine Liste der Journey angezeigt wird
2. Klicken Sie auf Ihre **Journey**, um sie zu öffnen
3. Erster Klick auf **Validieren**-Schaltfläche oben rechts

   ![Klicken Sie, um die Journey zu validieren](assets/test-journey-click-validate.png)

&#x200B;5. Klicken Sie auf **Warnhinweise** und stellen Sie sicher, dass keine Fehler auftreten (Warnhinweise sind in Ordnung).

   ![Bedienfeld „Warnhinweise“ zeigt nach dem Öffnen der Journey keine Fehler an](assets/test-journey-alerts-no-errors.png)

   >[!NOTE]
   >
   >**Was ist CJMMAS - 2001-200**
   >
   >Zeigt, dass der Ausschluss-Link in einer E-Mail-Variante fehlt

&#x200B;6. Klicken Sie auf **Simulieren** und wählen Sie dann **Testmodus**

   ![Klicken Sie auf Simulieren &#x200B;](assets/test-journey-select-test-mode.png)

   ![Testmodus im Popup-Fenster ausgewählt](assets/test-journey-select-test-mode-in-popup.png)



   >[!NOTE]
   >
   >Es könnte eine Minute dauern, bis wir uns fertig machen. Während dieser Zeit steht die Schaltfläche Trigger und Ereignis nicht zur Verfügung.



&#x200B;7. Klicken Sie auf der linken Seite auf **Trigger für** Ereignis“ und füllen Sie die folgenden Eigenschaften aus:
   - **Ereignistyp**: `orders.shipped`
   - **Persönliche E-Mail**: `henry.creel@emailsim.io`
   - **Auftrags-ID**: `123`
&#x200B;8. Klicken Sie **Senden** (beachten Sie, dass es einige Sekunden dauert, bis nach dem Klicken auf „Senden“ geantwortet wird)

   ![Trigger eines ausgefüllten Ereignisformulars und angeklickter Versand](assets/test-journey-trigger-event-send.png)

   >[!WARNING]
   >
   >Manche Schüler bekommen Fehler und müssen diese ein paar Mal senden. Möglicherweise müssen Sie dies **mehrere** tun.
   >
   >**Manchmal** der erste Versand den Fehler:
   >
   >**Eingang existiert nicht (Referenz-ID: 3216a850-c40d-11f0-8fa5-73d1522cc9a2)**
   >
   >Wenn Sie einen Fehler erhalten, klicken Sie auf **Trigger für ein Ereignis** und dann erneut **Senden**.  Dies muss möglicherweise (**Mal)** werden.



&#x200B;9. Klicken Sie **Ergebnisse** -> auf **Protokoll anzeigen** links

![Option „Protokoll anzeigen“ unter „Ergebnisse“ nach Auslösen des Testereignisses](assets/test-journey-show-log-results.png)

>[!NOTE]
>
>Manche Lernenden, die Fehler erhalten haben, erhalten manchmal unterschiedliche Protokolle, in denen ein leeres Instanzen-Array-`{"instances": []}` angezeigt wird. Dies ist kein Hindernis. Fahren Sie nun mit dem nächsten Schritt fort.

Im Protokoll sollte ein ähnliches Element angezeigt werden:

>[!NOTE]
>
>Wir suchen nach den verwendeten Schlüsselfeldern: **actionsHistory**, **transitionsHistory**, **eta**, **tracking_number**, **eventType**, **personalEmail** und **orderID**.

```json
{
  "actionsHistory": {
    "8919055f-1b00-4a43-8bd6-c8af894474b2": {
      "eta": "11/27/2025",
      "tracking_number": "091204404",
      "jo_status_code": "http_200"
    }
  },
  "transitionsHistory": {
    "orderShipped (1158856989)": {
      "eventType": "orders.shipped",
      "_id": "joTestModeEvent_5abbfdcd-561d-45a7-ba42-d0640539831a",
      "_dep": {
        "personalEmail": "henry.creel@emailsim.io"
      },
      "order": {
        "orderID": "123"
      },
      "timestamp": "2025-11-17T23:30:49.576289372Z"
    }
  }
}
```



1. **Schließen** die Browser-**Registerkarte** für das Protokoll
1. **Testmodus schließen** oben rechts

   ![Test-Modus schließen oben rechts](assets/test-journey-close-test-mode.png)

1. Klicken Sie erneut **Validieren** und dann oben **auf** Journey veröffentlichen

   ![Schaltfläche „Veröffentlichen“ für die Journey oben rechts](assets/test-journey-publish-journey.png)

1. **Schließen** Sie die **Journey**, indem Sie auf den Pfeil \&lt;- oben links klicken

![Pfeil nach hinten oben links zum Schließen der Journey](assets/test-journey-close-journey-back-arrow.png)

Als Nächstes senden wir eine echte Order Shipped-Veranstaltung nach AEP

## Zusammenfassung

Die Journey hat die Konfigurationsvalidierung bestanden und ist bereit, Ereignisse zu empfangen
