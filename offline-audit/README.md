# Offline-Prüfung für Node-RED

Separater Entwicklungsstand für die Arbeitskopie. Keine Freigabe zur Installation oder zum Steuern von Geräten. Die Testausgaben sind keine Betriebsdaten. Der geschützte Orion-Tab bleibt getrennt und deaktiviert.

## Nachbau

Basis 4c074b8676950eccdd0ff4ff0c160e0b8841cc0e. In einem frischen, getrennten Checkout an dieser Basis die beiden Diffs jeweils mit git apply --check --unidiff-zero prüfen und direkt danach mit git apply --unidiff-zero anwenden. Die zweite Änderung lässt den generierten Flow bewusst aus. Reihenfolge und Prüfungen im Verzeichnis des Test-Checkouts sind wie folgt.

    git apply --unidiff-zero PFAD/01-base.patch
    npm test
    cp dist/CamperControl_NodeRED.json ../before-uplink.json
    git apply --unidiff-zero PFAD/02-audit.patch
    npm test
    node orion/build.mjs
    python3 -B tests/flow-audit.py ../index.csv
    node tests/semantic-feedback.cjs
    python3 -B tests/starlink-wrapper.py
    node tests/late-runtime.cjs ../before-uplink.json

Node-RED, Core-Nodes und node-red-node-test-helper in einer isolierten Umgebung bereitstellen. tests/late-wan.py benötigt zusätzlich das separat beschaffte, entpackte offizielle beta22-Abbild rootfs.ext4 im Arbeitsverzeichnis und dissect.extfs 3.15. Erwarteter SHA-256 des erzeugten Hauptflows ist 4e4cdbbf76cef91058a16dc7a3a5c2a31c354f5f4fd1f92ad7d2ac5bdb5ef349. Der erste Patch entspricht dem Entwicklungsstand 7c2e00e, der zweite umfasst 6de015c und 493fd4d mit lokalem Neuaufbau. Zur Rücknahme eine frische Kopie der Basis oder der ersten Stufe verwenden.

## Ergebnisse und Grenzen

* 372 Einträge im Hauptflow einschließlich UI, Kommentaren und Konfiguration. Fünf im abgeschalteten Orion-Zusatz. 61 Function-Nodes im Hauptflow, 395 plus zwei Leitungen, ein Link, drei Catch-Kanten, keine direkten MQTT-Nodes. 24 potentielle D-Bus-Rückwege sowie ein serieller Rückweg. Pro geprüftem Dienst und Pfad nur ein Ausgangsknoten. Gemeinsame Aufrufer bleiben möglich. 1.931 Assertions im bestehenden Test. Keine Vollsimulation der Gerätetreiber.
* Vier strukturelle Zyklusgruppen, davon eine im Orion-Dialog. Nach Herausnehmen nicht durchleitender UI-Ausgänge drei direkte Gruppen. Die Heizungs-/Lüftergruppe enthält echte Sitzungs-, Timer- und Gerätegrenzen. Rückmeldetests mit serieller Senke und 400 veralteten Nachrichten. Bei der Gerätesuche keine sofortige neue Suche nach Abschluss und 500 veraltete Abschlüsse ohne Wirkung. Der Warntakt benötigt Kanalbestätigung und den 500-ms-Trigger. Ohne Bestätigung kein fortlaufender Takt.
* Mit simulierten Bus- und seriellen Rückwegen entstehen fünf getrennte Gruppen. Keine Wetterkonfigurations-Schreibschleife in 100 Rückmeldungen. Bei versetzter Bestätigung des ersten Lüftungsrelais erhielt das zweite ursprünglich ein doppeltes Signal. Nach der Änderung null zusätzliche Anforderungen an die Gegenseite. Eigene Abweichung, geänderte Temperaturanforderung und regulärer CPU-Takt bleiben wirksam. 500 übereinstimmende Rückmeldungen erzeugen keine neuen Anforderungen. Temperaturhysterese geprüft.
* Elf periodische Auslöser ergeben 2.640 Takte je Stunde. Ein Takt bedeutet nicht zwingend einen Netzwerkzugriff. Den bestehenden 5-s-Heizungsstatus und die Sicherheitsintervalle beibehalten. Der interne WLAN-Healthcheck erhält 5 s statt eines potentiell über dem Takt liegenden Standardlimits. Keine Änderung an Profilen oder Verbindungsaufbau. Keine WLAN-Überwachung zur automatischen Umschaltung.
* Auf 4.1.11 und 5.0.12 bei drei Takten nach 181 s unverändertem Kanal 5 vorher null Diagnoseanfragen, nachher drei Anforderungen an den lokalen Lesehelfer. Dieser prüft direkt vor dem gRPC-Aufruf die tatsächliche Schalterrückmeldung. Bei Aus, unklarer Rückmeldung und mehreren Diensten kein Aufruf, bei eindeutigem Ein genau eine Diagnose. Der Helfer und Flow sind eine gemeinsame Änderung. Lokale Antwort ist kein Nachweis für WAN. Veraltete Offline-Statussperre vorher null von 1.000 Anfragen, jetzt eine. Prozesslimit 25 s und Sperrfrist 29 s. Keine alten Steuerbefehle werden abgearbeitet.
* Testuhr mit fehlender Route, späterer Route und zunächst gestörtem DNS. DWD im Test nach 90 s, BSH nach 210 s ohne zweiten Wetterdownload. Der alte Plan wartete bei vollständigem Abruffehler anfangs 900 s, bei BSH-Problemen bis zu sechs Stunden. Nur erkennbare Transportprobleme verkürzen die Wiederholungszeit. Route nur als Hinweis, keine Netzkonfiguration. Bei Ausfall den Cache als veraltet markieren und den echten Abrufzeitpunkt erhalten. Hersteller-Telemetrie im extrahierten Worker mit simuliertem Transport durch zwei Ausfälle geprüft. Die separate Remote-Console-Sitzung ist nicht durch Logger-Erfolg bestätigt.
* Die CSV ordnet jedem Quellindex Typ, Kanten, zyklische Gruppen, Timer und mögliche Wachstumsstellen zu. Die auffälligen Listen in Sitzung, Warntakt und Klimaautomatik sind lokale Telegramm- und Ausgabepuffer. Der Nachweis schließt Speicherlecks in produktiven Drittanbieter-Treibern nicht aus. Ausstehend sind ein längerer Lastlauf mit realer Gerätetelemetrie, Wiederanlauf von ConnMan und Remote Console sowie Dashboard-Neuverbindung am isolierten Gerät. Keine Blindlöschung persistenter Kontexte.
