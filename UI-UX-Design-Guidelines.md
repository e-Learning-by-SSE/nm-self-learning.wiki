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

### Handlungskritische Buttons
- **Anwendung**: Erstellen, Speichern, Hochladen
- **Gestaltung**: Voller grüner Hintergrund (emerald-500) mit weißer Schrift
- **Typografie**: Halbfett (font-semibold)
- **Position**: s.u.
- **Inhalt**: s.u.
- **Beschreibung**: Diese Aktionen schließen wichtige Prozesse ab, starten neue Objekte oder fügen signifikante neue Inhalte hinzu

Position
- Erstellen: Rechts neben der Überschrift, welche angibt, welches Objekt (z.B. Lerneinheit) angelegt wird.
- Speichern: In der unteren rechten Ecke des Dialogs / des Fensters.

Inhalt
- Erstellen: Objektbezeichnung + Aktionsbezeichnung (z.B. Kurs erstellen)
- Speichern, Hochladen: Nur Aktionsbezeichnung

![Bildschirmfoto am 2025-03-17 um 16 47 55](https://github.com/user-attachments/assets/4558eda4-ce06-41dc-9905-40d13196caa8)

### Ergänzungs-Buttons
- **Anwendung**: Hinzufügen (von bestehenden Objekten)
- **Gestaltung**: Weißer Hintergrund mit grüner Outline, grünem Text und Icon
- **Typografie**: Halbfett (font-semibold)
- **Inhalt**: Icon + Aktionsbezeichnung
- **Position**: Konsistent rechts neben der Überschrift, welche angibt, welches Objekt (z.B. Lerneinheit) hinzugefügt wird
- **Beschreibung**: Diese Aktionen erweitern bestehende Strukturen, sind wichtig aber weniger kritisch als primäre Handlungen

![Bildschirmfoto am 2025-03-17 um 16 48 07](https://github.com/user-attachments/assets/7a854723-5ab5-4e90-874c-47355fab5601)


### Modifikations-Buttons
- **Anwendung**: Bearbeiten
- **Gestaltung**: Transparenter Hintergrund, hellgraues oder schwarzes Icon
- **Inhalt**: Immer mit Icon (PencilIcon), je nach Kontext mit zusätzlicher Aktionsbezeichnung
- **Position**: Konsistent rechts neben der Überschrift, welche angibt, welches Objekt (z.B. Lerneinheit) bearbeitet wird
- **Beschreibung**: Diese Aktionen leiten Änderungsprozesse ein, sollen visuell präsent aber nicht dominant sein

![Bildschirmfoto am 2025-03-17 um 16 48 11](https://github.com/user-attachments/assets/9e6512bb-031f-4885-a4c5-c4337a0dcc51)

### Navigation und Darstellung
- **Anwendung**: Mehr anzeigen, Ein-/Ausklappen
- **Gestaltung**: Transparenter Hintergrund, hellgraues oder schwarzes Icon/Text
- **Inhalt**: Je nach Kontext Icon oder Text oder beides
- **Beschreibung**: Diese Aktionen verändern nur die Darstellung, nicht die Daten selbst

![Bildschirmfoto am 2025-03-17 um 16 48 16](https://github.com/user-attachments/assets/3569ba9e-1744-4522-bc13-4a9a607a6ce8)

### Rücknahme-Buttons
- **Abbrechen von Prozessen**
  - **Anwendung**: Abbrechen von Formularen, Workflows
  - **Gestaltung**: Weißer Hintergrund, schwarze/dunkelgraue Schrift
  - **Typografie**: Halbfett (font-semibold)
  - **Inhalt**: Nur Aktionsbezeichnung "Abbrechen"
  - **Position**: Konsistent in der unteren rechten Ecke des Dialogs / des Fensters
  - **Beschreibung**: Klare Kommunikation der Handlung beim Verwerfen von Änderungen

- **Entfernen von Zuordnungen**
  - **Anwendung**: Lösen von Beziehungen zwischen Objekten (z.B. Autor von Lerneinheit entfernen)
  - **Gestaltung**: Icon (XMarkIcon) in hellgrau/schwarz
  - **Inhalt**: Nur Icon
  - **Position**: Konsistent rechts neben dem zu entfernenden Element
  - **Beschreibung**: Räumliche Nähe verdeutlicht, dass nur diese spezifische Zuordnung entfernt wird

- **Schließen von Dialogen**
  - **Anwendung**: Schließen/Ausblenden von Overlay-Elementen
  - **Gestaltung**: Icon (XMarkIcon) in hellgrau/schwarz
  - **Inhalt**: Nur Icon
  - **Position**: Konsistent in der oberen rechten Ecke des Dialogs
  - **Beschreibung**: Durch die konsistente Positionierung wird die Bedeutung "Schließen" klar

![Bildschirmfoto am 2025-03-17 um 16 48 21](https://github.com/user-attachments/assets/bc024b68-f1e5-4389-a68b-f54c5a7b7841)

### Lösch-Buttons
- **Anwendung**: Löschen
- **Gestaltung**: Rotes Icon (TrashIcon)
- **Inhalt**: Nur Icon
- **Position**: Konsistent rechts neben dem zu entfernenden Element
- **Beschreibung**: Diese Aktionen entfernen Daten permanent und sollten besonders gekennzeichnet sein

![Bildschirmfoto am 2025-03-17 um 16 48 25](https://github.com/user-attachments/assets/5d24e862-42e4-4338-9506-6e771cf1f526)

## Zusammenfassung der visuellen Hierarchie

| **Buttontyp** | **Hintergrund** | **Text/Icon** | **Inhalt** | **Beispielaktionen** |
|---------------|-----------------|---------------|------------|----------------------|
| Handlungskritisch | emerald-500 | weiß | Text (+ optional Icon) | Erstellen, Speichern, Hochladen |
| Ergänzung | weiß mit grüner Outline | grün | Icon + Text | Hinzufügen |
| Modifikation | transparent | hellgrau/schwarz | Icon (+ optional Text) | Bearbeiten |
| Navigation | transparent | hellgrau/schwarz | Icon oder Text | Mehr anzeigen |
| Rücknahme (Abbrechen) | weiß | schwarz/dunkelgrau | Text | Abbrechen |
| Rücknahme (Entfernen) | transparent | hellgrau/schwarz | Icon | Entfernen von Zuordnungen |
| Löschen | transparent | rot | Icon | Löschen |

### Weitere Regeln

* Singular verwenden (z.B. Skillkarte anstatt Skillkarten)
* Keine Synonyme verwenden (z.B. Anlegen anstatt Erstellen)

## Hover Buttons

Im tabellarischen Skilleditor der Skillansicht des Kompetenzerwerbseditors werden Aktions-Buttons aus Platzgründen anders dargestellt. Buttons für die Aktionen Erstellen, Bearbeiten und Löschen erscheinen erst beim Hovern über eine Tabellenzeile. Dabei werden lediglich die Icons verwendet. Beim Hovern über diese Icons werden diese in emerald-500 umgefärbt.

**Beispiel**:

| **Bild**| **Beschreibung**|
|------|-------------|
| ![Default-Ansicht eines Skills](https://github.com/user-attachments/assets/f06e1e28-652b-4e3e-b99f-5edd45517359) | Default-Ansicht eines Skills, wenn sich der Mauszeiger außerhalb der Tabellenzeile befindet. |
| ![Hover-Ansicht eines Skills](https://github.com/user-attachments/assets/41b79267-e814-4614-93b8-8c43e7b89c33) | Ansicht eines Skills, wenn sich der Mauszeiger auf der Tabellenzeile befindet. |
| ![Hover-Ansicht eines Buttons](https://github.com/user-attachments/assets/2986e010-d49d-469c-a3ba-b1e69255f66b) | Ansicht eines Buttons, wenn sich der Mauszeiger auf diesem befindet. |


# Dialoge

Nachfolgend werden Varianten, Verwendung, Inhalte und das Layout von Dialog-Komponenten beschrieben.

## Varianten

### Hinweis

**Verwendung:**
- Beim Klicken auf einen „Löschen“-Button
- Beim Löschen von Elementen (z. B. Daten)

**Inhalte:**
- Titel
- Text
- *Optional:* Eingabefeld (z.B. um PROFILNAME als Bestätigung beim Löschen von Daten einzugeben)
- Buttons: **Abbrechen**, **Bestätigen**


### Formular

**Verwendung:**
- Beim Klicken auf „Bearbeiten“- oder „Erstellen“-Button
- Zum Erstellen oder Bearbeiten von Elementen (z. B. Kapitel erstellen)

**Inhalte:**
- Titel
- *Optional:* Beschreibung
- Label + Eingabefeld
- *Optional:* Weitere Label-Eingabefeld-Paare
- Buttons: **Abbrechen**, **Erstellen**/**Bearbeiten**

### Auswahl

**Verwendung:**
- Beim Klicken auf einen „Hinzufügen“-Button
- Zum Hinzufügen von Elementen (z. B. Autor:in hinzufügen)

**Inhalte:**
- Titel
- Suchleiste
- Tabelle
- Buttons: **Abbrechen**, **Speichern**

### Information

**Verwendung:**
- Beim Klicken auf ein Informations-Icon
- Zum Anzeigen zusätzlicher Informationen

**Inhalte:**
- Titel
- Text
- *Optional:* **Bearbeiten**-Button (rollenabhängig)

## Positionierung

- Dialog erscheint **zentriert** auf dem Bildschirm.
- Dialog hat eine definierte **Maximalgröße**. Es sollen **nicht** statische Werte wie `w-50` oder `h-50` verwendet werden.

## Layout

- Elemente werden **vertikal untereinander** dargestellt.
- Buttons sind **unten rechts** im Dialog gruppiert.

---

## Schließen

- Jeder Dialog enthält oben rechts ein **Schließen-Icon (XIcon)**.

---

## Hinweise zur Umsetzung

- Alle Texte, Labels und Buttons sollten **kontextabhängig** benannt werden (z. B. "Kapitel erstellen" statt nur "Erstellen").


****

## Regeln

* Maximal ein Dialog gleichzeitig (keine Dialog-Stacks)


