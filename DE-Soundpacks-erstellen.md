# Soundpacks erstellen
Ein Soundpack zu erstellen ist relativ simpel.
Als erstes erstellen wir, an einem ort eurer Wahl, einen neuen Ordner und benennen diesen nach unsrem Soundpack.
In diesem Beispiel nennen wir den Ordner 'default'.
In diesen Ordner gehören insgesamt 4 Dateien:
- connected.mp3 - Der Sound wenn jemand den Server betritt
- disconnected.mp3 - Der Sound wenn jemand den Server verlässt
- logo.png - Das Bild welches euer Soundpack darstellt. Idealerweise mit dem Titel des packs und dessen Autor.
- pack.json - Enthält alle benötigten Infos über das Pack.

## Die Soundfiles
Die einzige Beschränkung für Soundfiles ist, das diese im MP3 Format vorliegen müssen.

Lautstärke und Dauer der Soundfiles sollten aber nicht übermäßig laut/ lang sein.

## Das Logo
Die Auflösung des Logos sollte 1920x1080 Pixel betragen. Dabei ist allerdings zu beachten das die Dateigröße nicht mehr als 1,5 MB, idealerweise weniger als 1MB beträgt.

Um die Dateigröße von Bildern zu verringern, empfehle ich https://tinypng.com/

Das Logo sollte idealerweise auch den Titel des Soundpacks, sowie den Autor tragen. Dazu siehe das Default Pack, welches jeder Installation beiliegt.

## pack.json
Die pack.json enthält Informationen zum Soundpack selbst und dem Autor dessen. Aufgebaut ist die Datei wie folgt:
```javascript
{
    "title": "Default Soundpack",
    "author": "TSV Admin",
    "author-url": "https://github.com/Schrotty",
    "email": "rubenmaurer@live.de"
}
```

Wirklich relevant ist dabei bisher nur der 'title'. Die restlichen Informationen sind rei freiwillig und können auch ausgelassen werden.
die pack.json könnt ihr mit jedem beliebigen Editor erstellen.

## Pack abspeichern
Wenn Ihr euer Soundpack fertig habt, ladet den am Anfang erstellen ordner in den `sounds/` Ordner hoch.
Der Pfad des Packs sollte dann ähnlich diesem sein: `sounds/default/`

Bei Fragen und Anregungen stehe ich gerne zur Verfügung.