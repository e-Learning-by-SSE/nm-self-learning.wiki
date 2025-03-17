Diese Seite dokumentiert grundlegende UI/UX-Designentscheidungen der SELF-le@rn Plattform.

# Farben

|**Farbbezeichnung**|**Bild**|**Einsatz**|
|-|-|-|
|emerald-500|![grafik](https://github.com/user-attachments/assets/cc56e3a0-eb35-4494-a5cb-ac1e288869f6)|Hintergrundfarbe von Aktions-Buttons (Erstellen, Speichern, Hinzufügen) und Textfarbe mancher Überschriften.|
|purple-500|![grafik](https://github.com/user-attachments/assets/89fe6ee2-7ed3-4d97-ae65-b4f6e4cfb5dd)||
|slate-500|![grafik](https://github.com/user-attachments/assets/dad719d1-db3e-4f53-8970-3cdfdad86d04)||
|slate-200|![grafik](https://github.com/user-attachments/assets/4131d936-f6bf-4cc9-94f6-d15665364a80)||

# Aktionen

Zur Manipulation von Inhalten der SELF-le@rn Plattform stehen eine Reihe von Aktionen zur Verfügung:

|**Aktion**|**Beschreibung**|
|-|-|
|**Erstellen**| Eine neue Instanz eines Objekts wird angelegt.|
|**Hinzufügen**| Eine bereits existierende Instanz eines Objekts wird einer Instanz eines anderen Objekts zugeordnet.|
|**Löschen**| Eine bereits existierende Instanz eines Objekts wird dauerhaft gelöscht.|
|**Entfernen**| Die Zuordnung einer bereits existierenden Instanz eines Objekts zu einer Instanz eines anderen Objekts wird aufgelöst. Die entfernte Instanz bleibt bestehen. Lediglich die Zuordnung wird gelöscht.|
|**Bearbeiten**| Die Eigenschaften einer bereits existierenden Instanz eines Objekts wird bearbeitet.|
|**Speichern**| Änderungen an einer Instanz eines Objekts werden gespeichert.|
|**Abbrechen**| Änderungen an einer Instanz eines Objekts werden verworfen und nicht gespeichert.|
|**Hochladen**| Eine Datei hochladen.|
|**Mehr anzeigen**| Eine minimierte Ansicht ausklappen.|

**Beispiele**:

Hinzufügen:

* Ein Skill wird den vermittelten Skills einer Lerneinheit hinzugefügt.
* Ein Modul wird einer Lerneinheit hinzugefügt um ein Verbundmodul zu bilden.

Der Skill und das Modul existierten bereits im Voraus.

Entfernen:

* Ein vermittelter Skill einer Lerneinheit wird entfernt.
* Die Lizenz einer Lerneinheit wird entfernt.

Der Skill und die Lizenz bleiben weiterhin bestehen.

Bearbeiten:

* Die Eigenschaften einer Lerneinheit werden bearbeitet.
* Die Eigenschaften eines Skills werden bearbeitet.

Die Lerneinheit und der Skill wurden bereits angelegt und werden verändert.

# Icons

Wir verwenden heroicons für Icons in der Benutzeroberfläche. Spezifisch verwenden wir die heroicons/react/24/solid Variante. 
Die Dokumentation liegt hier vor: https://github.com/tailwindlabs/heroicons.

## Aktionen

Beinaher jeder Aktion ist ein Icon zugeordnet:

| **Aktion**| **Icon**| **Bild**|
|--------------|------------|------|
| **Hinzufügen** | PlusIcon   | ![Hinzufügen](https://github.com/user-attachments/assets/519fa9fc-7706-43f0-b62b-0d222f1c8e38) |
| **Löschen**    | TrashIcon  | ![Löschen](https://github.com/user-attachments/assets/554abafb-ae58-42ee-a85e-57efa4c44f65) |
| **Entfernen**  | XMarkIcon  | ![Entfernen](https://github.com/user-attachments/assets/fe1a97bd-5b8c-49f4-902b-a4d2a4640e6b) |
| **Bearbeiten** | PencilIcon | ![Bearbeiten](https://github.com/user-attachments/assets/ff1aed8c-99c3-45fe-a8fa-50870fa54016) |
| **Hochladen** | CloudArrowUpIcon | ![Hochladen](https://github.com/user-attachments/assets/cd2b9f46-139c-4b71-a584-45e2a231dbe1) |


## Sonstige

| **Bezeichnung**| **Icon**| **Bild**|
|------------------|-----------------------------|------|
| **Spezialisierungen** | SparklesIcon               | ![Spezialisierungen](https://github.com/user-attachments/assets/aa273278-4d56-4cbe-9cf5-557a96b117a1) |
| **Kurse**         | Square3Stack3DIcon           | ![Kurse](https://github.com/user-attachments/assets/333c617e-de23-43e5-b2b2-d106e5a9c7fa) |
| **Skill**         | PuzzlePieceIcon              | ![Skill](https://github.com/user-attachments/assets/ee903c57-ee6f-4d4b-9dc5-89abc195b1f2) |
| **Profil**        | UserIcon (outline variant)   | ![Profil](https://github.com/user-attachments/assets/03d48280-dd31-4a85-a803-8bc8fd115382) |
| **Einstellungen** | AdjustmentsHorizontalIcon   | ![Einstellungen](https://github.com/user-attachments/assets/7be364e7-6197-48c0-a417-cddf5b940f48) |
| **Autorenbereich** | PencilSquareIcon            | ![Autorenbereich](https://github.com/user-attachments/assets/9aaa8da4-64fd-476a-b87e-50ce1dd382fa) |
| **Logout**        | ArrowLeftOnRectangleIcon     | ![Logout](https://github.com/user-attachments/assets/c02e4fdc-fa92-4ab8-97ce-465a932243de) |
| **Hochgeladene Dateien** | CloudArrowUpIcon |![grafik](https://github.com/user-attachments/assets/3678cf4b-b311-4f84-8aa9-58a02dd730a6)|
| **Bild einfügen** |PhotoIcon|![grafik](https://github.com/user-attachments/assets/e916a0fd-af2a-46cb-a365-e968e463e229)|
| **Link einfügen** |LinkIcon|![grafik](https://github.com/user-attachments/assets/cf67b6db-8cab-457e-b094-2c9af8b18ebb)|

# Buttons

Unterhalb wird zwischen Full Buttons und Hover Buttons differenziert:

|**Typ**|**Beschreibung**|
|-|-|
|**Full Button**|Sind dauerhaft auf der Benutzeroberfläche sichtbar.|
|**Hover Button**|Erscheinen beim hovern über einen bestimmten Bereich der Benutzeroberfläche.|

## Full Buttons

### Positionierung

Die Positionierung von Buttons folgt dem Lesefluss.

* Buttons für Erstellen-Aktionen müssen oben rechts neben der Überschrift, welche angibt welches Objekt (z.B. Lerneinheit) angelegt wird, positioniert werden.
* Buttons für Abbrechen und Speichern-Aktionen müssen in der unteren rechten Ecke des Dialogs / des Fensters positioniert werden.
    * Der Speichern Button sollte links neben dem Abbrechen Button sein
* Buttons zum Bearbeiten und Löschen von angelegten Objekten müssen rechts neben dem Namen des Objekts positioniert werden. Der Name und das Löschen-Icon müssen sichtbar räumlich gruppiert sein um den Zusammenhang zu etablieren. 

**Beispiele:**

| **Bild**| **Beschreibung**|
|------|-------------|
| ![Hinzufügen-Button](https://github.com/user-attachments/assets/9bd2cc23-b082-49e2-affd-033b456533c6) | Ein Hinzufügen-Button. Der Button ist neben der Überschrift "Autoren" platziert. |
| ![Abbrechen & Speichern Buttons](https://github.com/user-attachments/assets/113f4d38-074d-4356-9d1c-acada0f70549) | Ein Abbrechen- und Speichern-Button. Die Buttons sind unten rechts in einem Dialog platziert. |


### Benennung und Layout

Die aufgelistenten Aktionen werden unterschiedlich auf Buttons dargestellt. Die variierenden Bestandteile sind:

* Farbe des Buttons
* Einbindung eines Icons
* Einbindung der Aktions-Bezeichnung

Folgende Gruppen existieren:

* Buttons für Erstellen- und Hinzufügen-Aktionen beinhalten Icon und Namen der Aktion.
* Buttons für Bearbeiten- und Löschen-Aktionen beinhalten lediglich das Icon ohne Namen der Aktion.
* Buttons für Speichern-Aktionen beinhalten lediglich den Namen der Aktion ohne ein Icon.

| **Aktion** | **Objektbezeichnung** | **Aktionsbezeichnung** | **Icon** | **Hintergrund** | **Schrift und Icon** | **Font** |
|---|---|---|---|---|---|---|
| Erstellen | ja | ja | nein| emerald-500 | white | font-semibold |
| Hinzufügen | nein | ja | ja | emerald-500 | white | font-semibold |
| Löschen | nein | nein | ja | red | white | / |
| Entfernen | nein | nein | ja | white | black | / |
| Bearbeiten | nein | nein | ja | white | black | / |
| Speichern | nein | ja | nein | emerald-500 | white | font-semibold |
| Abbrechen | nein | ja | nein | white | black | font-semibold |

**Beispiele**:

| **Aktion**| **Bild**|
|------------|------|
| **Speichern**  | ![Speichern](https://github.com/user-attachments/assets/78a876ea-f75a-474c-ac27-c938284b6840) |
| **Abbrechen**  | ![Abbrechen](https://github.com/user-attachments/assets/ef44535e-9751-4080-9cdf-2590d864dd14) |
| **Hinzufügen** | ![Hinzufügen](https://github.com/user-attachments/assets/4d719b49-22e5-4c6d-b75c-3c22a0f44dad) |
| **Entfernen**  | ![Entfernen](https://github.com/user-attachments/assets/77db5b13-c880-4701-95ae-c9ddb47a39d2) |
| **Bearbeiten** | ![Bearbeiten](https://github.com/user-attachments/assets/6ac1cbc1-80ce-4064-962c-428328b8e45e) |
| **Löschen** | ![Löschen](https://github.com/user-attachments/assets/1f5c6f08-ac13-4295-977a-844902edd13d) |
| **Erstellen** | ![Erstellen](https://github.com/user-attachments/assets/784d5058-e506-478f-937c-c0be7956dc44) |

## Button Styles

- Primär: Farbiger Hintergrund, Weiße Schrift, Weißes Icon, Kein Rahmen
- Sekundär: Weißer Hintergrund, Farbige Schrift, Farbiges Icon, Farbiger Rahmen
- Tertiär: Weiter Hintergrund, Schwarze Schrift, Schwarzes Icon, Hellgrauer Rahmen

- Primär: Speichern, Erstellen, Hochladen
- Sekundär: Hinzufügen
- Tertiär: Entfernen, Bearbeiten, Löschen

### Weitere Regeln

* Singular verwenden (z.B. Skillkarte anstatt Skillkarten)
* Keine Synonyme verwenden (z.B. Anlegen anstatt Erstellen)

### Gestalt-Prinzipien

Die Positionierung und das Layout der Buttons können mit Hilfe der Gestalt Prinzipien erklärt werden. Untenstehenden wird beschrieben wie die drei Prinzipien Proximity, Common Region und Closure dafür sorgen, dass das XMarkIcon der Entfernen-Aktion korrekt interpretiert wird:

![grafik](https://github.com/user-attachments/assets/d6cda5ae-ad4b-4245-879a-cc172429d47f)


* **Proximity**: The "X" icon is placed very close to the text, making it seem like it belongs to the same group. This suggests that clicking on the "X" will affect the text element.
* **Common Region**: The entire element is enclosed within a border, reinforcing that all parts (text and "X") are related.
* **Closure**: The border around the text and icon forms a complete unit, further strengthening the perception that they belong together.

Quelle: https://www.interaction-design.org/literature/topics/gestalt-principles

## Hover Buttons

Im tabellarischen Skilleditor der Skillansicht des Kompetenzerwerbseditors werden Aktions-Buttons aus Platzgründen anders dargestellt. Buttons für die Aktionen Erstellen, Bearbeiten und Löschen erscheinen erst beim Hovern über eine Tabellenzeile. Dabei werden lediglich die Icons verwendet. Beim Hovern über diese Icons werden diese in emerald-500 umgefärbt.

**Beispiel**:

| **Bild**| **Beschreibung**|
|------|-------------|
| ![Default-Ansicht eines Skills](https://github.com/user-attachments/assets/f06e1e28-652b-4e3e-b99f-5edd45517359) | Default-Ansicht eines Skills, wenn sich der Mauszeiger außerhalb der Tabellenzeile befindet. |
| ![Hover-Ansicht eines Skills](https://github.com/user-attachments/assets/41b79267-e814-4614-93b8-8c43e7b89c33) | Ansicht eines Skills, wenn sich der Mauszeiger auf der Tabellenzeile befindet. |
| ![Hover-Ansicht eines Buttons](https://github.com/user-attachments/assets/2986e010-d49d-469c-a3ba-b1e69255f66b) | Ansicht eines Buttons, wenn sich der Mauszeiger auf diesem befindet. |


# Dialoge

## Markdown-Editor

****

## Regeln

* Maximal ein Dialog gleichzeitig (keine Dialog-Stacks)


