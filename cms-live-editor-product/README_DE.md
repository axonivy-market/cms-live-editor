# CMS Live Editor
In Axon Ivy werden Sprachen für Benutzeroberflächen, Benachrichtigungen und
E-Mails im CMS (Content Management System) verwaltet. Wir freuen uns, den neuen
CMS Live Editor vorzustellen, der die Sprachbearbeitung erheblich vereinfacht.

**Highlights:**

- Prozessbasiert, d. h. der CMS Live Editor kann direkt vom Portal gestartet
  werden
- Live-Bearbeitung möglich (d. h. kein Deployment erforderlich)
- Benutzerfreundlicher Editor für die Übersetzung in neue Sprachen
- Unterstützung einer unbegrenzten Anzahl von Sprachen
- Einfache Formatierungsoptionen

## Demo
### 1. CMS Live Editor installieren
Der CMS Live Editor muss in demselben Security Context installiert werden wie
die Projektinhalte, die bearbeitet werden sollen.

### 2. Prozessstart des CMS Live Editors:
Der CMS Live Editor steht nun als Prozessstart im Portal zur Verfügung. Benutzer
benötigen die Rolle `CMS_ADMIN`, um den Prozess zu sehen und zu starten.

![](./images/1-cms-live-editor-process.png)

### 3. Hauptseite des CMS Live Editors:
![](./images/2-cms-live-editor-main-page.png)

1. Projektauswahl: Jeder Security Context kann mehrere Projekte enthalten. Die
   Option "All" ist standardmäßig ausgewählt. Wählen Sie ein Projekt aus, wenn
   Sie nur die Inhalte dieses Projekts anzeigen möchten.
2. Suchfeld: Sie können Text eingeben, um nach URI oder Inhalt zu suchen. Die
   Suche ist **nicht case-sensitiv** (Groß-/Kleinschreibung wird ignoriert).
3. Ausgewähltes CMS: Zeigt den URI-Pfad des ausgewählten Contents an.
4. Bearbeiten-Button: Klicken Sie hier, um dieses CMS zu bearbeiten. Es wird
   eine weitere Spalte angezeigt, in der der Benutzer den Wert für eine
   bestimmte Sprache bearbeiten kann.
5. Speichern macht diese Änderungen sofort in der Anwendung sichtbar.

![](./images/13-cms-live-editor-howto.png)

### 4. Validierung
- Beim Klicken auf **Speichern** validiert der Editor **nummerierte
  Platzhalter** im Format `{0}`, `{1}`.
  - Wenn **alle Sprachen** des aktuellen CMS-Eintrags bearbeitet wurden, müssen
    sie dieselbe Menge an Platzhaltern enthalten (die Reihenfolge spielt keine
    Rolle).
  - Wenn **nur bestimmte Sprachen** bearbeitet wurden, muss jede bearbeitete
    Sprache genau dieselben Platzhalter enthalten wie ihr ursprünglicher Wert.
- Wenn die Platzhalter-Validierung fehlschlägt:
   - Das Speichern wird blockiert, die betroffenen Editoren werden hervorgehoben
     und eine Fehlermeldung wird angezeigt: **Invalid placeholder syntax.**
   - Sie können nicht zu einem anderen CMS-Eintrag wechseln, den Suchfilter
     verwenden oder das Projekt ändern. Ein Popup erscheint: **Some fields have
     not been saved yet**. Sie müssen **Cancel** wählen oder Ihre aktuellen
     Änderungen korrigieren, um fortzufahren.
- Beispiel: Für den CMS-Eintrag *UploadFileExists* müssen die aktuellen
  Änderungen weiterhin `{0}` enthalten. Entfernen Sie ihn nicht, benennen Sie
  ihn nicht um (z. B. in
  `(./images/11-cms-live-editor-placeholder-validation.png)`), entfernen Sie
  nicht die geschweiften Klammern und fügen Sie keine zusätzlichen Platzhalter
  hinzu, nur in einigen Sprachen.
  ![](./images/11-cms-live-editor-placeholder-validation.png)

### 5. Dateiunterstützung

Der CMS Live Editor unterstützt auch die Verarbeitung von Dateien, die im CMS
gespeichert sind. Dateien können hochgeladen und in der Vorschau angezeigt
werden:

1. Die Inhalte von CMS-Dateien können in der Vorschau angezeigt werden. Derzeit
   unterstützte Dateitypen sind Word, Excel, PDF und Bilder.
   ![](./images/15-cms-live-editor-preview-content.png)
   ![](./images/16-cms-live-editor-preview-dialog.png)

2. Sie können eine Datei desselben Typs wie die bestehende CMS-Datei hochladen,
   indem Sie auf den Link „Attach/Change Document“ klicken.
   ![](./images/17-cms-live-editor-upload-document.png)
   ![](./images/18-cms-live-editor-upload-cms-file-success.png)

3. Eine Fehlermeldung wird angezeigt, wenn der hochgeladene Dateityp vom
   CMS-Dateityp des Projekts abweicht oder wenn die hochgeladene Datei das
   erlaubte Größenlimit überschreitet. Das erlaubte Dateigrößenlimit wird in der
   Variable `com.axonivy.utils.cmsliveeditor.MaxUploadedFileSize` konfiguriert.
   ![](./images/19-cms-live-editor-upload-wrong-cms-file.png)

### 6. Änderungen rückgängig machen
- „Undo Change“ macht die Änderungen rückgängig, die am aktuell ausgewählten
  CMS-Eintrag vorgenommen wurden.
- „Reset all“ setzt **alle** Änderungen zurück, die im aktuell ausgewählten
  Projekt vorgenommen wurden, d. h. alle Einträge, die in der Pfadspalte mit
  einem roten Punkt markiert sind. Da dies eine störende Aktion sein kann, wird
  ein Bestätigungsdialog angezeigt und der Benutzer muss das Wort „reset“
  eingeben, um die Aktion „Reset all“ zu aktivieren.

### 7. Download für das Deployment
- Mit dem Button **Download for deployment** können Benutzer übersetzte Inhalte
  als ZIP-Datei herunterladen.
- Beim Klick auf den Button öffnet sich ein Menü zur Auswahl des Dateiformats:
  - **Excel (.xlsx)**
  - **YAML (.yaml)**
- Die ZIP-Datei enthält alle übersetzten Inhalte im ausgewählten Format.
  ![](./images/24-cms-live-editor-download.png)

- Die heruntergeladene ZIP-Datei kann für ein dauerhaftes Engine-Deployment der
  CMS-Werte in der Anwendung verwendet werden.
  ![](./images/14-cms-live-editor-undo.png)

### 8. Automatische Übersetzung

Die Funktion für die automatische Übersetzung ermöglicht es Benutzern,
CMS-Einträge schnell mit DeepL zu übersetzen. Quell- und Zielsprachen sind
konfigurierbar, und Stapelverarbeitung wird unterstützt.
![](./images/20-cms-live-editor-setting-and-translate.png)

#### Konfiguration
Im oberen rechten Bereich des Editors ist ein neuer Button **Settings**
(Zahnrad-Symbol) verfügbar.

![](./images/21-cms-live-editor-setting-dialog.png)

Im Dialog **Settings** können Benutzer:
- Die Einstellung für die Umschaltung zwischen vollem und kurzem Pfad vornehmen.
- Die **Source Language** festlegen (führende Sprache für die Übersetzung).
- Die **Target Language** festlegen.

Diese Einstellungen werden bei der automatischen Übersetzung angewendet.

#### Einträge auswählen
Benutzer können CMS-Einträge direkt in der Übersetzungstabelle auswählen:
- Klicken Sie, um einen einzelnen Eintrag auszuwählen.
- Verwenden Sie **Shift + Klick**, um mehrere Einträge auszuwählen.
- Verwenden Sie **Strg + A**, um alle Einträge auszuwählen.
  ![](./images/22-cms-live-editor-multi-select.png)

#### Aktion „Automatisch übersetzen“
Ein neuer Button **Translate** ist verfügbar, um ausgewählte bzw. gefilterte
Einträge zu übersetzen. ![](./images/27-cms-live-editor-translation-menu.png)

Nach dem Klick auf den Translate-Button wird ein Dialog angezeigt, der die
generierten Übersetzungen für die ausgewählten bzw. gefilterten CMS-Einträge
zeigt. Benutzer können die Ergebnisse prüfen und durch Auswahl der
entsprechenden Kontrollkästchen festlegen, welche Übersetzungen übernommen
werden sollen.
- Nur die ausgewählten bzw. gefilterten CMS-Einträge werden übersetzt.
- Das System verwendet die konfigurierte **Source Language** als Eingabe und
  übersetzt in die **Target Language**.
- Bestehende Übersetzungen in der Zielsprache werden überschrieben, wenn der
  Button **Translate** geklickt wird.

![](./images/23-cms-live-editor-translation-dialog.png)

### 9. Umschalten der Pfadspalte

Standardmäßig wird der kurze Pfad angezeigt. Benutzer können zwischen der
Ansicht mit kurzem und vollem Pfad wechseln, indem sie im Dialog **Settings**
den Schalter **Show full path** aktivieren. Dies betrifft sowohl die Hauptseite
als auch den Translation-Wizard-Dialog.

![](./images/28-cms-live-editor-show-full-path-setting.png)
![](./images/25-cms-live-editor-switching-view-path.png)
![](./images/26-cms-live-editor-short-path-on-translation-dialog.png)

## Setup

Standardmäßig beträgt die maximale Dateigröße für CMS-Uploads 50 MB. Bei Bedarf
können Sie dieses Limit ändern, indem Sie die Konfigurationsvariable
`com.axonivy.utils.cmsliveeditor.MaxUploadedFileSize` anpassen.

```
@variables.yaml@
```
> **Hinweis**\
> Um die automatische Übersetzung mit DeepL zu verwenden, müssen Sie die
> erforderlichen Variablen konfigurieren.\
> Bitte beachten Sie die offizielle Setup-Anleitung:\
> https://market.axonivy.com/deepl-connector?version=14.0.0#setup
