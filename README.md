Willkommen bei der automatisierten Open-Source-Infrastruktur für das deutsche Gesundheitswesen. Hier wird eine Sicherheitslücke zwischen moderner Software und strenger Regulatorik (GDPR / BSI-IT-Grundschutz) GESCHLOSSEN. 

Über standardisierte **Infrastructure as Code (Azure Bicep)**-Blaupausen installieren Kliniken marktführende Open-Source-Medizinanwendungen und KI-Agenten **direkt im eigenen, isolierten Cloud-Tenant**.

---

## Das Souveränitäts- & Sicherheitsversprechen

* **Absolute Datenhoheit (Zero-Data-Leak):** Die Software wird in *Ihrem* Tenant ausgeführt. Patientendaten verlassen zu keinem Zeitpunkt Ihren administrativen Hoheitsbereich.
* **BYOK (Bring Your Own Key):** Volle Krypto-Agilität. Alle sensiblen Daten werden über Ihren hauseigenen Azure Key Vault verschlüsselt. Nur Sie haben Zugriff auf die Schlüssel.
* **BSI-konforme Netzwerkarchitektur:** Automatische Kapselung in geschützten Virtual Networks (VNets), private Endpunkte und strikte Firewall-Leitplanken nach deutschen KRITIS-Vorgaben.

---

## Der optimierte Medizin-Katalog (1-Klick-Deployment via Bicep)

| Applikation | Einsatzzweck & Mehrwert | Sicherheitsstufe | Deployment |
| :--- | :--- | :--- | :--- |
| **icd1011agent** | KI-gestützter Codierungs-Assistent für medizinische Dokumentation (ICD-10-GM & ICD-11). VNet-isoliert, RBAC-only, BYOK optional. | **Zero External Cloud Traffic** | [![Deploy to Azure](https://aka.ms/deploytoazurebutton)](https://portal.azure.com/#create/Microsoft.Template/uri/https%3A%2F%2Fraw.githubusercontent.com%2Fhelloworld-germany%2Ficd10agent%2Fmain%2Finfra%2Fmain.json/uiFormDefinitionUri/https%3A%2F%2Fraw.githubusercontent.com%2Fhelloworld-germany%2Ficd10agent%2Fmain%2Finfra%2FuiFormDefinition.json) |
| **kdlagent** | KI-Klassifikator für klinische Dokumente (Text, PDFs, Bilder, Audio) gegen die **DVMD KDL CodeSystem** (Klinische Dokumentenklassen-Liste). Dual-Call GPT-Verifikation, VNet-isoliert, RBAC-only. | **Zero External Cloud Traffic** | [![Deploy to Azure](https://aka.ms/deploytoazurebutton)](https://portal.azure.com/#create/Microsoft.Template/uri/https%3A%2F%2Fraw.githubusercontent.com%2Fhelloworld-germany%2Fkdlagent%2Fmain%2Finfra%2Fmain.json/uiFormDefinitionUri/https%3A%2F%2Fraw.githubusercontent.com%2Fhelloworld-germany%2Fkdlagent%2Fmain%2Finfra%2FuiFormDefinition.json) |

---

## Erste Schritte für Klinik-IT

1. **Voraussetzung:** Ein aktives Azure-Abonnement (Tenant) der Klinik - ideal: Enterprise-Agreement statt individueller Accounts.
2. **Key Vault bereitstellen:** Hinterlegen Sie Ihre Verschlüsselungsschlüssel (BYOK). (Optional)
3. **App wählen:** Klicken Sie oben im Katalog bei der gewünschten Anwendung auf den blauen **"In Tenant deployen"**-Button.
4. **Parameter eingeben:** Das Azure-Portal öffnet sich automatisch. Geben Sie Ihre Ressourcen-Gruppe und Key-Vault-Referenz an – das Bicep-Skript übernimmt das restliche, sichere Setup vollautomatisch.

---

## 👥 Enterprise Support & Auditierung
Sie benötigen Anpassungen an Ihre bestehende On-Premises/Hybrid-Infrastruktur, Unterstützung bei der Datenschutz-Folgenabschätzung (DSFA) oder feste SLAs für die Wartung der Open-Source-Komponenten?

📧 **Kontaktieren Sie Ihren Microsoft IT-Partner
