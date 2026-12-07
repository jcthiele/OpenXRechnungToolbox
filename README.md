# ACHTUNG: Weiterentwicklung der OpenXRechnungToolbox ist derzeit pausiert!


# OpenXRechnungToolbox 

Graphical User Interface for visualization and validation of XRechnung (and other EN16931 compliant e-invoices) as well as tool for Leitweg-ID calculation and validation.

Die OpenXRechnungToolbox (OXT) bietet eine graphische Benutzeroberfläche (und seit Version 3.0.0 auch einen Kommandozeilenzugriff) zu den mit dem Standard XRechnung herausgegebenen Tools (Prüftool, Visualisierung) und fügt ergänzend noch ein paar weitere Funktionalitäten hinzu (Codelistenauflösung für die Visualisierung, Leitweg-ID-Rechner/-Prüfer, Nutzung für Peppol-Rechnungen). Damit macht sie die XRechnungs-Tools für Nicht-Programmierer nutzbar.

## Im Detail bietet die OpenXRechnungToolbox derzeit folgende Funktionalitäten:

- Erzeugung einer menschenlesbaren Visualisierung von XRechnungs-Dateien, inkl. optionaler Codelisten-Auflösung, inkl. Speicherfunktion als HTML-Datei sowie Erzeugung einer PDF-Visualiserung; auch für andere Rechnungsinstanzen nutzbar, die konform zur Europäischen Norm EN16931 sind (z.B. Peppol BIS 3.0)
- Technische Validierung von XRechnungs-Dateien sowie Peppol BIS 3.0 Rechnungen, verfügbar für verschiedene XRechnungs-Versionen, inkl. Speicherfunktion des Prüfberichts als HTML-Datei
- Berechnung und Prüfung von Leitweg-ID-Prüfziffern
- Konvertierung von UN/CEFACT CII nach UBL 2.1
- Nutzung der Funktionalitäten per graphischer Benutzeroberfläche oder per Kommandozeile (CLI)

## Die Vorteile der OpenXRechnungToolbox gegenüber vielen anderen Angeboten sind:

- *Sie geben Ihre Daten nicht aus der Hand*: kein Hochladen von Rechnungsdateien auf einen Server; rein lokale Desktop-Anwendung (Datenschutz)
- *Sie bleiben jederzeit anonym*: keine Registrierung oder sonstige Nutzer*inneninformationen erforderlich (Datenschutz)
- *Ihnen rückt kein Vertrieb auf den Leib*: kein kommerzielles Interesse
- *Sie besitzen vollständige digitale Souveränität*: offener Quellcode (Open Source), somit vollständige Nachvollziehbarkeit und Weiterentwicklungsmöglichkeit


## Installation

Das Ausführen einer Installationsroutine ist für die OpenXRechnungToolbox nicht zwingend erforderlich.
Für Windows Betriebssysteme steht der Komfortabilität wegen dennoch optional eine automatische Installationsroutine zur Verfügung, um u.a. das Programm in das Startmenü einzutragen. In dieser Variante kommt auch ein passendes Java direkt mit.
Es steht, wie für andere Betriebssysteme (Linux, Apple Mac) aber auch für Windows ein einfaches zip-Archiv zur Verfügung, für das keine Installationsroutine durchlaufen werden muss. So kann die Software auch genutzt werden, wenn keine Administrationsrechte auf dem Rechner zur Verfügung stehen.
In diesem Fall laden Sie einfach das zip-Archiv für Ihr Betriebssystem (Windows, Linux oder Apple Mac) herunter und entpacken es an einem beliebigen Ort. Von dort können Sie dann die Anwendung, wie im Benutzer*innenhandbuch beschrieben, starten. Falls Sie unter Windows eine Software zum Entpacken benötigen, können Sie z.B. 7-zip nutzen.

Die OpenXRechnungToolbox Version 3.0.0 benötigt eine Java-Installation Version 9 oder höher. Wenn Sie die Installationsroutine für Windows 64-bit nutzen, wird Java direkt mitgeliefert (daher ist die Dateigröße auch entsprechend umfangreich). Hier entfällt die Voraussetzung, dass eine Java-Installation vorhanden sein muss.

Unter Linux (64-bit) wird Java Version 21 oder höher benötigt, da dort eine aktuelle SWT-Version verwendet wird, die mit den heute verfügbaren WebKitGTK-Versionen (webkit2gtk-4.1 bzw. -4.0) zusammenarbeitet.


## Benutzung

Das Benutzer*innenhandbuch finden Sie unter https://jcthiele.github.io/OpenXRechnungToolbox/resources/help/manual.html sowie über das Hilfe-Menü der OpenXRechnungToolbox.


