<p align="center"><img src="bilder/porter-symbol.png" width="128" alt="Porter-Symbol"></p>

# Porter

Porter ist ein Dateimanager mit zwei Spalten für macOS 27. Links ein Ordner, rechts ein Ordner, und eine Datei wandert mit einem Tastendruck hinüber. Wer früher mit dem Norton Commander oder Total Commander gearbeitet hat, kennt das Prinzip. Gelöscht wird nie endgültig: Alles, was weg soll, landet im Papierkorb.

![Porter im hellen Modus](bilder/porter-hell.png)

## Was Porter kann

### Zwei Spalten
- Tab wechselt die Spalte, ein Klick irgendwo hinein auch. F5 kopiert, F6 verschiebt, F2 benennt um, F7 legt einen Ordner an, F8 wirft in den Papierkorb. Liegt am Ziel schon eine Datei mit dem Namen, fragt Porter vorher. command-Z nimmt den letzten Schritt zurück, also Umbenennen, Verschieben, Kopieren oder Papierkorb.
- Porter liest eine Kopie nach dem Kopieren noch einmal und vergleicht sie mit dem Original. Stimmt etwas nicht, kommt die Kopie in den Papierkorb, das Original bleibt, wie es war. Das kostet bei großen Ordnern Zeit. Wer auf ein anderes Laufwerk oder in einen Cloud-Ordner verschiebt, bekommt erst die geprüfte Kopie, dann wandert das Original in den Papierkorb.
- Die Ablage sammelt Dateien aus verschiedenen Ordnern in einer Leiste: command-option-A, Rechtsklick oder einfach auf die Leiste ziehen. Von dort geht alles auf einmal in den Ordner der aktiven Spalte, kopiert oder verschoben. Porter merkt sich nur die Adressen, und die nur bis zum Beenden.
- Ziehst du Dateien in die andere Spalte, auf einen Ordner oder einen Tab, verschiebt Porter sie. Hältst du dabei die option-Taste, wird kopiert. Auch aus anderen Apps nimmt Porter Dateien an. Mit command-C und command-V kopierst du, mit command-X und command-V verschiebst du.
- Jede Spalte hat Tabs. Die ziehst du mit der Maus in die Reihenfolge, die du willst, und Porter merkt sie sich. Dazu Zurück und Vor und eine Pfadleiste, deren Glieder du anklicken kannst. Die Leertaste öffnet Quick Look.
- In der Seitenleiste stehen deine Favoriten (hineinziehen, umsortieren), die Laufwerke mit Auswerfen-Knopf und iCloud sowie andere Cloud-Ordner. Auch einzelne Dateien kannst du dort ablegen oder per Rechtsklick hinzufügen. Sie stehen dann im Block „Dateien“ und gehen mit einem Klick auf. Wie breit die Leiste ist, stellst du am rechten Rand ein.
- Sortieren per Klick auf den Spaltenkopf, gruppieren nach Art, Datum oder Größe. Jede Spalte merkt sich ihre eigene Ansicht.

### Suchen und entpacken
- command-F öffnet die Suche. Beim Tippen bleiben nur die Dateien stehen, deren Name passt. Im Menü daneben stellst du ein, wie weit Porter sucht: nur im Ordner, im ganzen Ordnerbaum oder auf allen Laufwerken. Die beiden weiten Suchen laufen über Spotlight, die Treffer stehen nach Ordner sortiert untereinander. Laufwerke ohne Spotlight-Index tauchen dabei nicht auf, und frisch angelegte Dateien findet Spotlight erst nach einer Weile.
- Der Schalter neben dem Suchfeld nimmt den Inhalt dazu. Dann findet Porter auch „Scan_0412.pdf“, wenn darin „Mietvertrag“ steht. Das klappt bei PDFs, Office- und Textdateien, die Spotlight kennt. Text in Bildern, etwa in Screenshots, findet Spotlight nicht. Treffer, die nur über den Inhalt kommen, tragen ein kleines Zeichen hinter dem Namen.
- Doppelklick auf ein ZIP-, 7z- oder RAR-Archiv, und Porter packt es selbst aus. Ein Finder-Fenster geht dabei nicht auf. Der Inhalt liegt danach neben dem Archiv und ist markiert, auch Archive mit Passwort klappen. Das nötige 7-Zip bringt Porter mit, installieren musst du nichts.
- Ein halb heruntergeladenes oder beschädigtes ZIP siehst du schon in der Liste: Es bekommt ein Warndreieck. Dateien, die der Browser noch lädt, tragen ein Download-Zeichen. Porter schaut dafür nur ins Inhaltsverzeichnis und lädt nichts aus der Cloud nach.

### Schnellsprung
- Ein Tastenkürzel deiner Wahl öffnet von überall ein Suchfeld, auch wenn gerade eine andere App vorn ist. Ein paar Buchstaben eines Ordnernamens tippen, return öffnet ihn in Porter, command-return in einem neuen Tab, option-return im Finder.
- Oben stehen deine Favoriten und die Ordner, in denen du zuletzt warst. Danach Laufwerke und Cloud-Ordner, und zuletzt, was Spotlight in deinem Benutzerordner und auf den Laufwerken findet. Systemordner und die Arbeitsordner von Entwicklerwerkzeugen lässt Porter weg.
- Das Kürzel nimmst du in den Einstellungen auf. Überdeckt es ein Kürzel anderer Apps, etwa command-Komma, steht dort eine Warnung.
- Lieber klicken als tippen? Dann leg dir den schwebenden Knopf mit dem Porter-Symbol hin. Er liegt über allen Fenstern, auch auf anderen Schreibtischen, und bleibt dort, wohin du ihn ziehst. Ein Klick öffnet die Suche oder, wenn du das einstellst, das Porter-Fenster.
- Ab Werk ist das alles aus.

### Zuletzt gespeichert
- Eine schmale Schublade gleitet am rechten Bildschirmrand herein und zeigt die neuesten Dateien aus Downloads, vom Schreibtisch und aus dem Ordner für Bildschirmfotos. Jede Datei hat ein Vorschaubild, ihren Ordner und ihr Alter, etwa „vor 5 Min.“. Was gerade dazukommt, steht sofort oben.
- Eine Datei in eine andere App ziehen, zum Beispiel in eine Mail, kopiert sie, das Original bleibt liegen. Doppelklick öffnet, die Leertaste zeigt die Vorschau, mit Rechtsklick springst du in Porter oder im Finder hin.
- Oben gibt es ein Suchfeld, auf Wunsch auch mit „Auch im Inhalt“.
- Statt der Liste gehen auch Kacheln mit großer Vorschau: Bilder und PDFs als Bild, Textdateien mit ihren ersten Zeilen, gespeicherte Links mit Seite und Adresse, Farblisten als Farbfelder. Ein Filter zeigt nur Bilder, Dokumente, Links oder Videos. Links werden nur angezeigt, nicht aus dem Netz geladen.
- Öffnen per Kürzel deiner Wahl, über einen Griff am Bildschirmrand, „Gehe zu“ oder das Menüleisten-Symbol. Welche Ordner die Schublade zeigt, stellst du in den Einstellungen ein. Porter merkt sich nur diese Ordner, keine Liste deiner Dateien.
- Kürzel und Griff sind ab Werk aus.

### Aufräumen

![Duplikate finden](bilder/porter-aufraeumen.png)

- Porter findet Duplikate über die Prüfsumme, die älteste Datei bleibt stehen. Außerdem große Dateien, die du lange nicht geöffnet hast, und leere Ordner.
- Auf Wunsch sortiert Porter einen Ordner in Unterordner, nach Art oder nach Monat.
- Der KI-Vorschlag nutzt Apples Sprachmodell auf deinem Mac. Es sieht nur die Dateinamen, und nichts verlässt den Rechner. Perfekt ist es nicht (im Test landete ein Passwort-Notfallblatt bei den Rechnungen), deshalb siehst du jede Zuordnung vorher und kannst sie ändern.
- Vor jedem Schritt zeigt Porter, was passieren wird. Verschieben lässt sich rückgängig machen, und Gelöschtes holst du aus dem Papierkorb zurück.

### Umwandeln, komprimieren, packen, umbenennen
- Bilder werden zu JPG, PNG, WebP, HEIC oder AVIF, auf Wunsch kleiner gerechnet. Aus Bildern wird SVG oder ein PDF, aus PDF-Seiten werden Bilder.
- Bilder und Videos bringst du auf eine Größe, die in Discord (unter 10 MB) oder in eine E-Mail (unter 18 MB) passt, oder auf die halbe Größe. Das Ergebnis liegt neben dem Original. Bei Videos probiert Porter bis zu vier Auflösungen durch. MKV und WebM kann macOS nicht öffnen, die bietet Porter deshalb gar nicht erst an.
- Videos werden zu MP4, Ton wird zu M4A, auch aus einem Video herausgezogen. MP3 kann macOS nicht schreiben, darum fehlt es.
- Ein Rechtsklick auf ein Bild liest QR- und Strichcodes. Porter zeigt den Inhalt und kopiert ihn auf Wunsch. Einen Link öffnet es nie von selbst.
- Packen geht als ZIP, als ZIP mit Passwort (AES-256) oder als verschlüsseltes DMG. Das Passwort speichert Porter nirgends.
- Viele Dateien auf einmal umbenennen: neuer Name, Suchen und Ersetzen, laufende Nummern, Datum, Kleinschreibung, Unterstriche statt Leerzeichen. Mit Vorschau, und der letzte Durchgang lässt sich zurücknehmen.

### Notizen und Aufgaben
- F4 hängt eine Notiz an die markierte Datei oder den Ordner. Das kann eine Beschreibung sein („Endfassung vom Verleih“) oder eine Aufgabe („Plakat fehlt, Verleih fragen“), die du später abhakst. Ein kleines Symbol hinter dem Namen zeigt, dass es eine Notiz gibt.
- Aus dem Notizfeld heraus legst du auf Wunsch eine Erinnerung in Apples Erinnerungen an: mit Termin, dem Notiztext und einem Link, der die Datei öffnet.
- command-control-N listet alle offenen Aufgaben. Ein Doppelklick bringt dich zur Datei.
- Die Notizen liegen in einer Datei in deinem iCloud Drive, deshalb siehst du sie auf jedem deiner Macs. Benennst du eine Datei in Porter um oder verschiebst sie, kommt die Notiz mit.

### Kleinkram, der im Alltag zählt
- Der Rechtsklick kann, was man vom Finder kennt: Öffnen mit, Teilen, Dienste, Pfad kopieren, Terminal hier öffnen, Informationen.
- „Neue Datei“ (option-command-N) legt eine leere Datei im Ordner an und überschreibt nie eine vorhandene. „Zwischenablage als Datei sichern“ macht aus kopiertem Text eine .txt und aus einem kopierten Bild ein PNG.
- „Neu aus Vorlage“ kopiert eine eigene Vorlage in den Ordner, etwa ein leeres Word- oder Pages-Dokument. Vorlagen sind einfach Dateien im Ordner „Porter/Vorlagen“ in iCloud Drive, so stehen sie auf beiden Macs bereit. Neue Vorlagen tauchen sofort im Menü auf.
- Ein Symbol in der Menüleiste führt zu Favoriten und Laufwerken. Wer es nicht mag, schaltet es ab.
- Auf Wunsch spielt Porter einen kurzen Ton, wenn ein Kopieren oder Verschieben fertig ist. Bei einem Fehler bleibt es still.
- Auf Wunsch übernimmt Porter „Im Finder zeigen“: Klickst du in Safari, Mail oder einer anderen App darauf, öffnet sich Porter mit der markierten Datei. Ganz ersetzen lässt sich der Finder nicht. Schreibtisch, Dock und Ordner, die andere Apps öffnen, bleiben bei ihm, das gibt macOS so vor. Ausschalten im Porter-Menü holt den Finder zurück.
- command-Plus und command-Minus machen die Schrift größer oder kleiner. Porter merkt sich die Größe.
- Ist ein Dateiname zu lang für die Spalte, zeigt Porter ihn beim Darüberfahren ganz.
- Läuft auch auf kleinen Bildschirmen. Getestet an einem Monitor mit 1344 × 504 Punkten: Das Fenster passt drauf, und im Vollbild bleiben die Knöpfe oben erreichbar. Wird das Fenster schmal, wandern Neuer Tab, Orte und Aufräumen in ein „…“-Menü, und wird eine Spalte zu eng für die Namen, rollt sie seitlich. Spalten ziehst du im Spaltenkopf breiter, Porter merkt sich die Breite. Auch die Aufteilung zwischen linker und rechter Spalte lässt sich in der Lücke dazwischen verschieben. Die Leiste mit den F-Tasten unten lässt sich ausblenden (command-control-B), die Tasten wirken dann trotzdem.
- Hell und dunkel, passend zum System.

![Porter im dunklen Modus](bilder/porter-dunkel.png)

## Installieren

1. Unter [Releases](https://github.com/miwixyz/Porter-Updates/releases) die neueste `Porter-vX.Y.Z-macOS.zip` laden.
2. Entpacken und `Porter.app` in den Ordner *Programme* ziehen.
3. Damit Porter in alle Ordner schauen darf: *Systemeinstellungen → Datenschutz & Sicherheit → Festplattenvollzugriff*, dort Porter einschalten.

Porter braucht macOS 27. Die App ist mit einer Apple Developer ID signiert und von Apple notarisiert. Auf Mac-Tastaturen drückst du die F-Tasten zusammen mit fn, außer du hast sie in den Systemeinstellungen als Standardtasten eingestellt.

## Updates

In der App unter **Porter → Nach Updates suchen …**. Beim zweiten Start fragt Porter einmal, ob es selbst nach Updates suchen darf. Jedes Update trägt zwei Signaturen (EdDSA und Apple Developer ID). Porter installiert nur, was beide Prüfungen besteht, und eine veränderte Update-Liste lehnt es ab.

## Datenschutz

Porter schickt nichts über dich oder deine Dateien irgendwohin. Es gibt kein Konto und keine Nutzungsstatistik. Die einzige Verbindung ins Netz ist die Update-Suche hier bei GitHub. Notizen schreibt Porter in eine Datei in deinem iCloud Drive, die iCloud wie jede andere Datei dort zwischen deinen Macs abgleicht. Passwörter und Kontodaten gehören deshalb nicht in eine Notiz. Für den Schnellsprung merkt sich Porter die letzten 50 Ordner, in denen du warst, nur als Pfad und nur auf diesem Mac. In den Einstellungen leerst du die Liste. Für Erinnerungen fragt macOS beim ersten Mal nach dem Zugriff. Apple vergibt dafür nur Lese- und Schreibrecht zusammen, Porter legt aber nur an und liest deine Erinnerungen nicht.

## Was in diesem Repo liegt

Nur die fertigen, notarisierten Versionen (unter *Releases*) und die signierte Update-Liste `appcast.xml`. Der Quellcode von Porter ist nicht öffentlich. Die Bilder oben zeigen einen Demo-Ordner.

Alle Rechte vorbehalten © 2026 Michael Wildenauer.
