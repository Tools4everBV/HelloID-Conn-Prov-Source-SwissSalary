# HelloID-Conn-Prov-Source-SwissSalary

| :information_source: Information |
|:---------------------------|
| This repository contains the connector and configuration code only. The implementer is responsible to acquire the connection details such as username, password, certificate, etc. You might even need to sign a contract or agreement with the supplier before implementing this connector. Please contact the client's application manager to coordinate the connector requirements.       |
<br />
<p align="center">
  <img src="https://www.tools4ever.nl/connector-logos/swisssalary-logo.png">
</p> 
<br />

Salary and HR System swisssalary.ch

Benutzerverwaltung muss nicht immer aufwändig oder kompliziert sein!

Die Daten in SwissSalary bieten eine perfekte Grundlage für eine automatisierte, regelbasierte und fehlerfreie Benutzerverwaltung. Mittels eines Connectors zwischen SwissSalary und Ihrem Netzwerk, bekommt jeder Mitarbeiter, anhand der Daten in Personio wie z. B. Name, Abteilung, Position, Manager, Eintritts-/Austrtittsdatum, usw., automatisch und regelbasiert einen angemessenen Zugang zu Systemen und Daten.

Heben Sie Ihre Benutzerverwaltung auf ein neues Level und befreien Sie Ihre IT von Routinearbeit mit Ihrem HR-System als Basis für ein automatisiertes, regelbasiertes und fehlerfreies User Life Cycle Management.
User Provisioning aus SwissSalary
Durch die Integration werden alle Änderungen in SwissSalary automatisch von unserem IAM-System erkannt und entsprechend der konfigurierten Prozesse (Eintritt, Änderung, Austritt) und der hinterlegten Business Rules in allen angebundenen Systemen synchronisiert.


Provisioning-Prozess: SwissSalary-Stammsatz bis AD-Account

User Lifecycle Management automatisiert

Eintritt / Onboarding
Mit den in SwissSalary hinterlegten Daten (z. B. Name, Eintrittsdatum, Abteilung) erstellt HelloID automatisiert Benutzerkonten im (Microsoft Entra ID) AD inklusive Berechtigungen, Mailbox und Homeverzeichnis. Zusätzlich können weitere Accounts für weitere Systeme (z. B. ERP, CRM, Telefon) regelbasiert angelegt werden. Tools4ever bietet dafür über 150 Schnittstellen zu verschiedenen Zielsystemen.


Änderungen / Change
Ändern sich Mitarbeiterdaten in SwissSalary, z. B. im Falle eines Abteilungswechsels oder einer Namensänderung, passt HelloID, die Berechtigungen automatisch an. Neue Berechtigungen werden regelbasiert vergeben, die alten widerrufen.


Austritt / Offboarding
Beim Verlassen des Unternehmens sperrt HelloID alle Accounts automatisch, systemübergreifend und zeitnah. Optional werden weitere Offboarding-Prozesse gestartet.

Ihre Vorteile eines automatisierten SwissSalary-Konnektors
Mit der Integration von SwissSalary und HelloID optimieren Sie Ihre Prozesse und gewährleisten eine fehlerfreie, regelbasierte und sichere Verwaltung aller Konten und Berechtigungen.

Durchgehende Prozesse zwischen HR und IT: Eine sichere und effiziente Benutzerverwaltung startet in der Personalabteilung.
Entlastung der IT: Dank automatisierter und fehlerfreie Benutzerverwaltung. So schaffen Sie wieder Freiraum für Innovationen.
Verbesserte IT-Sicherheit und Compliance: Jeder User bekommt automatisiert und regelbasiert die richtigen Berechtigungen.

## Introduction

This connector retrieves HR data from the SwissSalary API. You need to allow some field the API is allowed to access in SwissSalary

# SwissSalary API Documentation

## Getting started
To Start with the sync you need to get your API Credentials (client_id and client secret)
You have to request an OAUTH2 token to get access to the data (companies, departments and employees)

### Configuration Settings
Use the configuration.json in the Source Connector on "Custom connector configuration". You can use the created credentials on the Configuration Tab to set the ClientID and ClienSecret.

### Mappings
Use the personMapping_employment.json and contractMapping_employment.json Mappings as example and remove the Fields which you don't need

# HelloID Docs
The official HelloID documentation can be found at: https://docs.helloid.com/

