---
title: B2B-Journey, die Marketo Data Blueprint verwenden
description: Blueprint für die schnelle Bereitstellung von Journey Optimizer B2B Edition mithilfe von Marketo Engage-Daten.
solution: Journey Optimizer B2B Edition
product_v2:
  - id: aacce07f-424e-489e-8d02-a4fb2f4211bd
    internal-label: Journey Optimizer B2B Edition
source-git-commit: 1d6ba1444c119437eb8a86d5c4a1050d56d16023
workflow-type: tm+mt
source-wordcount: '2069'
ht-degree: 2%
---
# B2B-Journey, die Marketo Data Blueprint verwenden

In diesem umfassenden Handbuch wird der Prozess der Integration von Marketo Engage in Adobe Journey Optimizer B2B Edition beschrieben. Es behandelt die Konfiguration benutzerdefinierter Schemata, die Aufnahme von Profilen und Konten sowie die Orchestrierung personalisierter Journey für Einkaufsgruppen. Durch die Verwendung von Marketo Engage-Daten stellt dieser Blueprint eine präzise Zielgruppenbestimmung und Interaktion über mehrere Kanäle hinweg sicher, was zu einer höheren Nachfrage und verbesserten Kundenerlebnissen führt.

## Anwendungsfälle

* **Einkaufsgruppen erstellen und verwalten**: Verwenden Sie generative KI, um Einkaufsgruppen innerhalb von Zielkonten zusammenzustellen und zu verwalten und so eine umfassende Abdeckung der wichtigsten Stakeholder sicherzustellen
* **Zuweisung von Mitgliedern automatisieren**: Weisen Sie den Einkaufsgruppenrollen automatisch Mitglieder zu, basierend auf definierten Kriterien, wie z. B. Inhaltsnutzung und CRM-Daten
* **Personalisierte Journey**: Gestalten und visualisieren Sie mehrstufige Journey, die auf die jeweilige Einkaufsgruppe und deren Mitglieder zugeschnitten sind und auf deren Rolle, Account, Produktinteresse und Lebenszyklusphase basieren.
* **Echtzeit-Automatisierung**: Automatisieren Sie den Verlauf von Accounts und Einkaufsgruppen durch Journeys mit Echtzeit-Interaktions-Triggern und Qualifizierungs-Scoring
* **Cross-Channel Engagement**: Interagieren Sie mit Einkaufsgruppen über mehrere Kanäle hinweg, einschließlich E-Mail, SMS, Anzeigen, Chat, Veranstaltungen und Webinare, um die Nachfragegenerierung und -qualifizierung zu optimieren
* **KI-gesteuerte Insights**: Verwenden Sie KI-gesteuerte Insights, um die Inhaltsbereitstellung und Interaktionsstrategien für einzelne Käufer und ganze Einkaufsgruppen zu optimieren
* **Aktivierung einheitlicher Daten**: Aktivieren Sie einheitliche Kontolisten von Adobe Real-Time Customer Data Platform, um die neuesten und vollständigen Daten für die Erstellung und Verwaltung von Einkaufsgruppen bereitzustellen
* **Erweiterter Collaboration**: Koordinieren Sie Marketing- und Vertriebsmaßnahmen, um präzisere Verkaufsmöglichkeiten zu schaffen und die Pipeline-Erstellung zu beschleunigen

## Programme

* Journey Optimizer B2B Edition
* Real-time Customer Data Platform B2B Edition
* Marketo Engage

## Integrationsmuster

| Integration | Beschreibung |
| :-- | :--- |
| [Marketo Engage-Connector](https://experienceleague.adobe.com/de/docs/experience-platform/sources/connectors/adobe-applications/marketo/marketo) | Adobe Experience Platform erleichtert die Aufnahme von Daten aus Marketo und bietet Funktionen zum Strukturieren, Kennzeichnen und Erweitern der Daten mithilfe der Services von. |
| [Journey Optimizer B2B Edition - Marketo Engage-Aktionen](https://experienceleague.adobe.com/de/docs/journey-optimizer-b2b/user/account-journeys/journey-nodes/action-nodes#marketo-engage-actions) | Synchronisieren Sie Account-Based Marketing in Journey Optimizer B2B Edition mit Lead-basierten Aktivitäten in Marketo Engage mithilfe von personenbasierten Aktionen, um Listenmitgliedschaften zu verwalten und Kampagnen anzufordern. |

## Implementierungsschritte

1. Installieren Sie B2B-Schemas und -Namespaces mit einer der folgenden Optionen:
   * [Postman-Sammlung verwenden](https://github.com/adobe/experience-platform-postman-samples/tree/master/Postman%20Collections/CDP%20Namespaces%20and%20Schemas%20Utility){target="_blank"}
   * [Vorlagen](https://experienceleague.adobe.com/de/docs/experience-platform/sources/ui-tutorials/templates) in der Platform-Benutzeroberfläche verwenden
1. Erstellen Sie nach Bedarf relationale Schemata zur Darstellung von Geschäftsentitäten wie Käufen, Lizenzen oder Ereignisregistrierungen für Journey-Entscheidungen und E-Mail-Personalisierung.
1. Schließen Sie die [XDM-Konfiguration](https://experienceleague.adobe.com/de/docs/journey-optimizer-b2b/user/admin/xdm-field-management/xdm-field-management){target="_blank"} ab.
   * Überprüfen Sie den Satz von XDM-Standardfeldern, die in Journey Optimizer B2B Edition standardmäßig ausgewählt sind und auch als _verwaltete Felder_ bezeichnet werden. Überprüfen Sie den Satz der verwalteten Felder, indem Sie in **[!UICONTROL Administration]** > **[!UICONTROL Konfigurationen]** zur XDM-Konfiguration wechseln.
     * Select die Registerkarte **[!UICONTROL Standard]** und klicken Sie dann auf **[!UICONTROL Verwaltete Felder bearbeiten]** sowohl für XDM Individual Profile als auch für XDM Business Account.
     * Mit der Option **[!UICONTROL Nur ausgewählte Felder anzeigen]** zeigt Select die aktuelle Liste der ausgewählten Felder an.
     * Fügen Sie Felder nach Bedarf hinzu oder entfernen Sie sie.
       * `workEmail.address` ist für den Personendatensatz erforderlich.
       * `accountName` ist für den Kontodatensatz erforderlich.
   * Konfigurieren Sie den Satz von XDM-Feldern, die Sie für die Aktionen _Personenprofil aktualisieren_ und _Kontoprofil aktualisieren_ in Journey verwenden möchten. Diese Felder werden auch als _aktualisierbare Felder_ bezeichnet.
     * Klicken Sie auf der Registerkarte _[!UICONTROL Standard]_ auf **[!UICONTROL Aktualisierbare Felder bearbeiten]** für XDM Individual Profile und XDM Business Account.
     * Select : Das Schema, der Datensatz und die Felder, die Sie aktualisieren möchten.
   * Konfigurieren Sie die relationalen Schemata und die Felder, die Sie in Journey verwenden möchten.
     * Select Klicken Sie auf der Registerkarte **[!UICONTROL relational]** auf das **[!UICONTROL relationale Select-XDM-Schema]**.
     * Select : Das Schema, der Namespace und die Felder, die Sie verwenden möchten.
   * Konfigurieren Sie die Erlebnisereignisse, die Sie in Journey verwenden möchten.
     * Select auf der Registerkarte **[!UICONTROL Ereignisse]** und klicken dann auf **[!UICONTROL Select-Erlebnisereignis]**.
     * Select-Erlebnisereignis und -felder, die Sie verwenden möchten.
1. Konfigurieren Sie den [Marketo Engage-Quell-Connector](https://experienceleague.adobe.com/de/docs/experience-platform/sources/connectors/adobe-applications/marketo/marketo).
   * Verwenden Sie das Datenwörterbuch, um die [Importzuordnung](https://experienceleague.adobe.com/de/docs/experience-platform/data-prep/ui/mapping#import-mapping) für den Quell-Connector zu definieren.
   * Es wird empfohlen, das Profil nicht zu aktivieren, bevor die [Überlegungen zur Implementierung](#implementation-considerations) berücksichtigt wurden.
   * Es wird außerdem empfohlen, mindestens Personen, Unternehmen, Chancen und Aktivitäten aufzunehmen, da diese Objekte bei der Erstellung Ihrer Konto-Zielgruppen am nützlichsten sind.
1. [Verknüpfungsregeln für Identitätsdiagramme](https://experienceleague.adobe.com/de/docs/experience-platform/identity/features/identity-graph-linking-rules/overview) für Personen implementieren:
   * Definieren, wie Personendatensätze mithilfe von Identity-Namespaces verknüpft werden.
   * Konfigurieren von Identitäts-Namespaces und Identitätszuordnungsregeln in Experience Platform.
   * Validieren der Verknüpfung mit Beispieldaten für Personen und Vorschau-Tools.
1. Aktivieren der Datensätze „Person“, „Unternehmen“, „Vertriebschancen“ und „Aktivitäten“ für [Profile](https://experienceleague.adobe.com/de/docs/experience-platform/catalog/datasets/user-guide#enable-profile)
1. Definieren der ersten [Konto-Zielgruppe](https://experienceleague.adobe.com/de/docs/journey-optimizer-b2b/user/audiences/account-audience-overview)
1. Verwenden Sie die Konto-Zielgruppe, um eine [Einkaufsgruppe](https://experienceleague.adobe.com/de/docs/journey-optimizer-b2b/user/accounts/buying-groups/buying-groups-overview) oder eine [Konto-Journey](https://experienceleague.adobe.com/de/docs/journey-optimizer-b2b/user/account-journeys/journey-overview) zu definieren.
   * Wenn ein Konto für die Konto-Zielgruppe qualifiziert ist, wird der Kauf-Gruppenvorgang täglich ausgeführt, um Kaufgruppen zu erstellen und den zugehörigen Personen Rollen zuzuweisen, sobald die Zielgruppe aktualisiert wird.
   * Darüber hinaus wird die Gruppenwartung jeden Freitag um Mitternacht CT durchgeführt. Dieser wöchentliche Prozess behandelt Aktualisierungen, wie das Entfernen von Mitgliedern, die sich nicht mehr qualifizieren, oder das Hinzufügen neu qualifizierter Mitglieder, die während der ursprünglichen Zielgruppenaktualisierung nicht erfasst wurden.

## Empfohlene Einrichtung

Um die Implementierung zu optimieren und die Kompatibilität mit Adobe Journey Optimizer B2B Edition sicherzustellen, wird die folgende Einrichtung empfohlen:

* **Standard-Identitätsfelder verwenden:**
  * _E-Mail_ und _b2b_ person_ sollten als Identitätsfelder im Personen-Schema beibehalten werden, um Identitätszuordnung und Zielgruppenaktivierung zu unterstützen.
* **Standardzuordnungen für den Marketo Source-Connector verwenden:**
  * Nutzen Sie die von Adobe bereitgestellten vordefinierten Feldzuordnungen, um die Datenaufnahme zu vereinfachen und den Konfigurationsaufwand zu reduzieren.
* **Standardzuordnungen für AJO B2B verwenden:**
  * Verwenden Sie die [Standardfeldzuordnungen](https://experienceleague.adobe.com/de/docs/journey-optimizer-b2b/user/admin/xdm-field-management/field-mapping) für Journey Optimizer B2B Edition, um die Kompatibilität mit der Einkaufsgruppenlogik und der Journey-Orchestrierung sicherzustellen.
* **Feldaktualisierungen für alle Felder außer E-Mail blockieren:**
  * Konfigurieren Sie in Marketo Engage die Feldverwaltung, um [Aktualisierungen](https://experienceleague.adobe.com/de/docs/marketo/using/product-docs/administration/field-management/block-updates-to-a-field) aus Adobe Experience Platform für alle Felder außer _E-Mail_ zu blockieren. Dies hilft, die Datenintegrität aufrechtzuerhalten und gleichzeitig die Identitätsauflösung zu ermöglichen.
* **Identitätsverknüpfungsregeln mithilfe von E-Mail als eindeutigen Identity-Namespace implementieren**
  * Konfigurieren Sie [Regeln zur Verknüpfung von Identitätsdiagrammen](https://experienceleague.adobe.com/de/docs/experience-platform/identity/features/identity-graph-linking-rules/overview) in Adobe Experience Platform so, dass _E-Mail_ explizit als eindeutiger Identity-Namespace verwendet wird. Diese Regeln stellen sicher, dass Profile korrekt über Datenquellen hinweg zugeordnet werden, in denen _E-Mail_ vorhanden ist, was eine zuverlässige Identitätsauflösung ermöglicht. Gemäß den Best Practices von Adobe definieren Sie Verknüpfungsregeln, die E-Mail als stabile und global eindeutige Kennung priorisieren, um ein konsistentes und datenschutzkonformes Identitätsdiagramm zu erhalten.
    Diese Einrichtung bietet ein Gleichgewicht zwischen einfacher Bereitstellung und Data Governance und stellt eine zuverlässige Grundlage für die Orchestrierung von B2B-Journey sicher.

## Überlegungen bei der Implementierung

Bei der Implementierung von Adobe Journey Optimizer B2B Edition ist es wichtig, die Funktionen zur Identitätszuordnung zu verstehen, die von der Real-time Customer Data Platform bereitgestellt werden. Diese Plattform führt Identitätszusammenfügungen sowohl auf Personen- als auch auf Kontoebene durch, wodurch eine einheitliche Sicht auf Kundendaten sichergestellt wird.

### Wichtigste Punkte

* **Identitätszuordnung**: Die Plattform verknüpft Identitäten mit Standardkennungen wie Marketo-ID, CRM-ID und E-Mail. Dies hilft bei der Erstellung eines umfassenden Profils, indem Daten aus verschiedenen Quellen zusammengeführt werden.
* **Potenzielle Risiken**: Die Verwendung von E-Mail als Kennung für das Zusammenfügen kann zu einem unbeabsichtigten Zusammenbruch der Identität führen. Dies bedeutet, dass verschiedene Personen, die dieselbe E-Mail-Adresse verwenden, fälschlicherweise zu einem einzigen Profil zusammengeführt werden können. Dieser Identitätszusammenbruch kann sich negativ auf die Genauigkeit der CRM-Daten auswirken und deren Integrität beeinträchtigen.
* **Zusammenführungsstrategie**: Die B2B-CDP verwendet eine zeitbasierte Zusammenführungsstrategie, bei der das letzte lastUpdatedDate für ein bestimmtes Profilattribut verwendet wird. Dadurch wird sichergestellt, dass die neuesten Daten im Profil angezeigt werden.
* **Überlegungen zur E-Mail-Adresse**: Es ist wichtig, die Verwendung von E-Mail als Kennung für das Zusammenführen von Profilfragmenten sorgfältig zu prüfen. Auch wenn dies von Vorteil sein kann, muss das Risiko eines Identitätszusammenbruchs sorgfältig gegen die Vorteile abgewogen werden. Ein Nachteil ist, dass ohne E-Mail als Kennung die von AJO B2B erstellte externe Zielgruppenzugehörigkeit nicht in das bestehende Profil integriert wird.
* **Marketo-Personenintegration**: AJO B2B verwendet die Marketo-Person mit der niedrigsten Lead-ID, wenn mehrere Marketo-Datensätze zu einem einzigen Profil zusammengeführt werden.

Durch die Berücksichtigung dieser Punkte können Sie fundierte Entscheidungen darüber treffen, wie Sie die Identitätszuordnung in Adobe Journey Optimizer B2B Edition konfigurieren und so genaue und zuverlässige Kundenprofile sicherstellen.

### Bewerten der Ergebnisse der Identitätszuordnung

Der Abfrage-Service kann verwendet werden, um die Auswirkungen der Identitätszuordnung in einem nicht profilaktivierten Datensatz zu sehen. Die folgende Abfrage kann für die Auswertung verwendet werden

#### Anzahl der aufgenommenen Datensätze

Diese Abfrage gibt die Gesamtzahl der Datensätze zurück, die in den Datensatz des Personenprofils aufgenommen wurden

```sql
select
    count(distinct b2b.personKey.sourceKey)
from
    marketo_person_ajo_b2b
```

#### E-Mails duplizieren

Diese Abfrage gibt die Anzahl der Personendatensätze zurück, die im Rahmen der Identitätszuordnung der Plattform zusammengeführt werden sollen.

>[!NOTE]
>
>Die Datensatztabelle marketo_person_ajo_b2b wird verwendet, um ein vollständiges Beispiel für die Arbeit mit dem Marketo-Personendatensatz bereitzustellen.
>Den Datensatz Ihrer Sandbox finden Sie im Arbeitsbereich [Datensätze](https://experienceleague.adobe.com/de/docs/experience-platform/catalog/datasets/user-guide).

```sql
select
    SUM(personCount)
from
    (
        select
            emailAddress,
            count(*) as personCount
        from
            (
                select
                    MAX(workemail.address) as emailAddress
                from
                    marketo_person_ajo_b2b
                where
                    workemail.address IS NOT NULL
                group by
                    b2b.personKey.sourceKey
            )
        group by
            emailAddress
        having
            count(*) > 1
    )
```

#### E-Mail-Adressen mit doppelten Einträgen

Diese Abfrage gibt die E-Mails mit den meisten doppelten Datensätzen im Datensatz zurück.  Diese Liste kann verwendet werden, um einige dieser Datensätze zu überprüfen, um besser zu verstehen, wie sich die Verknüpfung der Identitäten auf Marketo und CRM auswirken kann.  Weitere Informationen zur Funktionsweise der Identitätsverknüpfung finden Sie unter [Identity Service - Übersicht](https://experienceleague.adobe.com/de/docs/experience-platform/identity/home).

```sql
select
    *
from
    (
        select
            emailAddress,
            MAX(personId) as personId,
            count(*) as personCount
        from
            (
                select
                    b2b.personKey.sourceKey,
                    MAX(workemail.address) as emailAddress,
                    MAX(b2b.personKey.sourceId) as personId
                from
                    marketo_person_ajo_b2b
                where
                    workemail.address IS NOT NULL
                group by
                    b2b.personKey.sourceKey
            )
        group by
            emailAddress
        having
            count(*) > 1
    )
order by
    personCount desc
```

### Optionen

#### E-Mail als Identität entfernen

Wenn Sie nach der Analyse feststellen, dass E-Mail kein gültiges Feld ist, das als Identitätsfeld verwendet werden soll, kann das Personenschema geändert werden, um E-Mail als Identitätsfeld zu entfernen [1&rbrace;](https://experienceleague.adobe.com/de/docs/experience-platform/xdm/ui/fields/identity)

#### Updates von Adobe Experience Platform blockieren

Wenn die Beibehaltung von E-Mail als Identitätsfeld für Ihre Anwendungsfälle am besten geeignet ist, gibt es die Option, [Feldaktualisierungen](https://experienceleague.adobe.com/de/docs/marketo/using/product-docs/administration/field-management/block-updates-to-a-field) von AJO B2B zu blockieren, sodass AJO B2B hauptsächlich auf Marketo-Daten ausgeführt werden kann.

## Leitlinien

Die Leitplanken für B2B-Journey mit Marketo Engage finden Sie in der folgenden offiziellen Dokumentation:

* [Adobe Journey Optimizer B2B Edition - Produktbeschreibung](https://helpx.adobe.com/de/legal/product-descriptions/adobe-journey-optimizer-b2b.html)
Enthält spezifische Leitplanken und Nutzungsparameter für Journey Optimizer B2B Edition.
* Leitplanken für die Bereitstellung von [Adobe Experience Platform](https://experienceleague.adobe.com/en/docs/blueprints-learn/architecture/architecture-overview/guardrails?lang=en)
Behandelt allgemeine Leitplanken für die Architektur und Bereitstellung in allen Adobe Experience Platform-Lösungen.
* [Adobe Marketo Engage - Produktbeschreibung](https://helpx.adobe.com/de/legal/product-descriptions/adobe-marketo-engage---product-description.html#performance-guardrails)
Details zu Leistungs- und Nutzungsschutzmechanismen für Marketo Engage, einschließlich Überlegungen zur Aktivierung und CRM-Synchronisierung.
* [Leitplanken für Real-Time CDP](https://experienceleague.adobe.com/de/docs/experience-platform/rtcdp/guardrails/overview?lang=en)
Enthält Anleitungen zu Datenaufnahme, Segmentierung und Aktivierungsbeschränkungen in Real-Time Customer Data Platform.

## Verwandte Dokumentation

* [B2B edition von Real-time Customer Data Platform](https://experienceleague.adobe.com/de/docs/experience-platform/rtcdp/intro/rtcdpb2b-intro/b2b-overview)
* [Erste Schritte mit Real-time Customer Data Platform B2B edition](https://experienceleague.adobe.com/de/docs/experience-platform/rtcdp/intro/rtcdpb2b-intro/b2b-tutorial)
* [Leitplanken für Real-time Customer Data Platform B2B edition](https://experienceleague.adobe.com/de/docs/experience-platform/rtcdp/intro/rtcdpb2b-intro/b2b-guardrails)
* [Adobe Experience Platform](https://experienceleague.adobe.com/de/docs/experience-platform)
* [Adobe Experience Platform Identity Service](https://experienceleague.adobe.com/de/docs/experience-platform/identity/home)
* [Marketo Engage](https://experienceleague.adobe.com/de/docs/marketo/using/home)
* [Adobe Experience Platform - Marketo Source Connector](https://experienceleague.adobe.com/de/docs/experience-platform/sources/connectors/adobe-applications/marketo/marketo)
* [Dokumentation zu Adobe Journey Optimizer B2B Edition](https://experienceleague.adobe.com/de/docs/journey-optimizer-b2b/user/guide-overview)
* [XDM-Feldverwaltung (Journey Optimizer B2B Edition)](https://experienceleague.adobe.com/de/docs/journey-optimizer-b2b/user/admin/xdm-field-management/xdm-field-management)
