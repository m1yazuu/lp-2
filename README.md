# lp-2 

# SmartBudget einfacher Budget-Manager

## 16.10.26 

- [x] ich habe mich für den M319 Test vorbereitet weil wir nächste woche Mittwoch den Test haben und ich noch nicht ganz mit Arays und Funktionen 

- [x] ich überlege was für ein Projekt ich starten möchte und und fange schoneinmal mit einer kleinen Planung an (Hausaufgabe)
## 23.10.26

Heute habe ich meine Planung aufgegeben weil ich erfuhr das mein Projekt so wie ich es machen wollte wahrscheinlich zu schwer gewesen wäre somit habe ich es angepasst so das ich es ohne Klassen machen kann nur mit den Sachen die wir bis jetzt gelernt haben.

- [x] Ich habe das Projekt SmartBudget aufgesetzt, Arrays für Texte und Beträge angelegt sowie die Zählervariable für die Einträge definiert.
- [x] Ich erweitere den Code so, dass in der for-Schleife (bei Option 2) die Gesamtsumme aller eingegebenen Beträge zusammengerechnet und am Ende der Liste ausgegeben wird.

## 30.10.26

Heute habe ich an meinem SmartBudget-Projekt weitergebaut und den Code ganz einfach und prozedural gehalten:

Sichere Eingabe: Mit decimal.TryParse fange ich jetzt ab, wenn aus Versehen Buchstaben statt einer Zahl eintippt werden, damit das Programm nicht abstürzt.

Liste leeren: Ich habe eine Funktion eingebaut, um alle Einträge auf einmal zurückzusetzen (anzahl = 0).

Filter: Man kann sich jetzt gezielt nur die Einträge anzeigen lassen, die über 10 CHF liegen.

- [x] Ich erweitere den Code so, dass Benutzereingaben mit try-catch oder decimal.TryParse abgefangen werden, falls man aus Versehen Buchstaben statt Zahlen eingibt.

- [x] Ich füge eine Funktion hinzu, mit der man alle bisherigen Einträge über ein Untermenü wieder komplett löschen oder zurücksetzen kann.

- [x] Ich baue eine Filterfunktion ein, damit man nur Ausgaben über einem bestimmten Betrag oder in einer bestimmten Kategorie anzeigen lassen kann.

- [x] Ich teste mein gesamtes Programm mit verschiedenen Testdaten, korrigiere eventuelle Fehler.
      
## 6.11.26

ch habe mein Budget-Programm erweitert. Man kann jetzt nach einem Text suchen (Option 5) und das Programm zeigt an, ob ein Eintrag eine Einnahme oder eine Ausgabe ist. Negative Beträge zähle ich als Ausgaben.
Ich habe eine Warnung eingebaut. Wenn man mehr als 100 CHF ausgegeben hat, kommt eine Meldung.
Man kann sich auch den höchsten und den niedrigsten Betrag anzeigen lassen (Option 6). Dafür habe ich eine Schleife gemacht, die alle Beträge vergleicht.
Das Menü habe ich angepasst, “Beenden” ist jetzt die 7.
Ich habe zwei kleine Fehler behoben: Die Beschreibung wurde schon gespeichert, auch wenn der Betrag falsch war. Und bei Option 6 ist das Programm bei einer leeren Liste abgestürzt, deshalb prüfe ich jetzt vorher, ob überhaupt etwas drin ist.

- [x] Ich baue eine einfache Suchfunktion ein, mit der man nach einem bestimmten Namen/Text im Array suchen kann.

- [x] Ich füge eine Unterscheidung zwischen Einnahmen und Ausgaben hinzu (z. B. negative Beträge als Ausgaben kennzeichnen).

- [x] Ich erstelle eine Budget-Warnung, die dem Benutzer eine Meldung anzeigt, wenn die Gesamtsumme eine bestimmte Grenze (z. B. 100 CHF) überschreitet.

- [x] Ich baue eine Funktion ein, die den höchsten und den niedrigsten Betrag in der Liste findet und ausgibt.
- [x] Ich teste den gesamten Code mit verschiedenen Testfällen, behebe kleine Fehler und aktualisiere meine Dokumentation.

## 13.11.26

Ich habe eine Funktion zum Löschen einzelner Einträge und eine Durchschnittsberechnung eingebaut und das Programm mit verschiedenen Testfällen getestet. Dabei habe ich kleine Fehler behoben und ein Problem mit einer doppelten Datei in Visual Studio gelöst

- [x] Ich baue eine Funktion ein, mit der man einen einzelnen Eintrag löschen kann. Man gibt die Nummer ein und die Einträge danach rutschen im Array nach vorne.
  
- [x] Ich berechne den Durchschnitt von allen Beträgen und zeige ihn mit der Anzahl der Einträge an.
  
- [x] Ich lasse den Benutzer die Budget-Grenze selbst eingeben und schreibe sie nicht mehr fest auf 100 CHF in den Code.
  
- [x] Ich prüfe auch, ob die Eingabe eine gültige Zahl ist.
  
- [x] Ich teste die neuen Sachen mit verschiedenen Testfällen (z. B. eine Nummer, die es nicht gibt, oder den Durchschnitt bei einer leeren Liste) und behebe kleine Fehler.

## 20.11.26

Heute habe ich die Budget-Grenze dynamisch gemacht, die Zählung von Einnahmen und Ausgaben eingebaut, den Filter auf einen eigenen Mindestbetrag erweitert, die Suche nach der grössten einzelnen Ausgabe.

- [x] Ich zähle, wie viele Einnahmen und wie viele Ausgaben in der Liste sind, und zeige beide Anzahlen an.
  
- [x] Ich ändere den Filter so, dass der Benutzer den Mindestbetrag selbst eingibt und er nicht mehr fest auf 10 CHF steht. Ich prüfe auch, ob die Eingabe eine gültige Zahl ist.
  
- [x] Ich suche die grösste einzelne Ausgabe in der Liste und zeige sie mit ihrer Beschreibung an. Wenn es keine Ausgaben gibt, kommt eine Meldung.
  
- [x] Ich teste die neuen Funktionen mit verschiedenen Testfällen (z. B. nur Einnahmen in der Liste, ungültiger Mindestbetrag, leere Liste) und behebe kleine Fehler.

## 27.11.26 

Ich habe den Durchschnitt in Option 8 getrennt für Einnahmen und Ausgaben ergänzt, 0 als Betrag gesperrt, bei der Textsuche Trefferzahl und Zwischensumme eingebaut und Grenzfälle wie exaktes Budget, negative Mindestbeträge und gleich grosse Ausgaben getestet sowie kleine Fehler behoben.

- [x] Ich zeige den Durchschnitt nicht nur für alle Einträge, sondern zusätzlich getrennt für Einnahmen und Ausgaben an.

- [x] Ich prüfe beim Hinzufügen von Einträgen, ob der Betrag nicht 0 ist (da 0 weder Einnahme noch Ausgabe ist), und gebe eine passende Meldung aus.

- [x] Ich zeige bei der Suche nach Text (Option 5) zusätzlich an, wie viele Treffer gefunden wurden, und berechne deren Zwischensumme.
      
- [x] Ich teste alle Funktionen mit verschiedenen Grenzfällen (z. B. Budget-Grenze exakt erreicht, negative Beträge beim Mindestbetrag, mehrere gleich grosse Ausgaben) und behebe kleine Fehler. 

## 4.12.26

Ich habe heute noch ein paar Fehler abgefangen, damit Kommas und Punkte bei Zahlen sowie leere und volle Listen sauber funktionieren, und neu Option 11 eingebaut, die mir die Budget-Auslastung in Prozent anzeigt.

- [x] Grenzfälle testen: Ich teste fiese Eingaben, 0, Komma/Punkt sowie leere und volle Listen.

- [x] Code aufräumen: Ich glätte Ausgaben und schreibe kurze Kommentare für unklare Stellen.

- [x] Mini-Feature einbauen: Ich ergänze z. B. Sortieren oder die Budget-Auslastung in Prozent.

- [x] Menü & Ausgabe verbessern: Ich mache die Benutzerführung im Terminal noch übersichtlicher und fehlerresistenter.

## 11.12.26

Heute habe ich die Budgetanzeige erweitert, sodass angezeigt wird, wie viel Budget in CHF noch übrig ist oder um wie viel es überschritten wurde. Ausserdem habe ich die maximale Anzahl der Einträge erhöht. Das Sortieren und nachträgliche Bearbeiten der Einträge werde ich beim nächsten Mal umsetzen.

- [x] Ich baue eine Option ein, mit der ich meine Einträge nach Betrag ordnen kann.

- [x] Ich zeige an, wie viel Budget in CHF noch übrig ist oder wie stark das Budget überzogen wurde.

- [x] Ich füge eine Möglichkeit hinzu, Beschreibung oder Betrag eines bestehenden Eintrags zu ändern.

- [x]  Ich erhöhe die maximale Anzahl Einträge (z. B. von 5 auf 10), damit die Liste nicht so schnell voll ist.

## 18.12.26

Heute habe ich mein SmartBudget fertig gemacht. Sortieren und Bearbeiten hatte ich schon eingebaut, darum habe ich mich zuerst um die Statistik gekümmert. Ich habe die Optionen für den höchsten und niedrigsten Betrag und für den Durchschnitt zu einer Option zusammengelegt. Danach habe ich die Budget-Warnung eingebaut. Sie wird jetzt oben im Menü jedes Mal neu geprüft und meldet sich ab 90 % und wenn das Budget überschritten ist. Zum Schluss habe ich das Menü in Gruppen eingeteilt und alle Ausgaben einheitlich gemacht, zum Beispiel immer zwei Nachkommastellen und die gleichen Wörter für Fehler und Hinweise.

- [x] Ich baue eine Option ein, mit der ich meine Einträge nach Betrag aufsteigend oder absteigend sortieren kann.

- [x] Ich füge eine Möglichkeit hinzu, die Beschreibung oder den Betrag eines bestehenden Eintrags nachträglich zu ändern.

- [x] Ich erweitere die Statistik, sodass mir der grösste, kleinste und durchschnittliche Betrag meiner Einträge angezeigt wird.

- [x] Ich baue eine automatische Warnung ein, die erscheint, sobald 90 % meines Budgets erreicht oder das Budget überschritten wurde.

- [x] Ich verbessere die Darstellung des Menüs und gestalte die Ausgaben übersichtlicher und einheitlicher.

- [x] Abschluss schreiben etc.

## Abschluss

Ich bin zufrieden mit meinem Projekt. Am Anfang konnte SmartBudget nur ein paar Einträge speichern und eine Summe anzeigen, jetzt ist es ein richtiger kleiner Budget-Manager. Am meisten gelernt habe ich bei den Arrays, weil Beschreibung und Betrag immer am gleichen Platz bleiben müssen, zum Beispiel beim Löschen und Sortieren. Auch das Abfangen von falschen Eingaben mit TryParse hat mir viel gebracht. Wenn ich weitermachen würde, würde ich die Einträge in einer Datei speichern, damit sie nach dem Beenden nicht verloren gehen.

## Zusammenfassung

SmartBudget ist ein einfacher Budget-Manager, den ich im Modul M319 in C# geschrieben habe. Beim Start gebe ich meine Budget-Grenze ein, danach komme ich in ein Menü, das so lange läuft, bis ich 0 drücke. Die Einträge speichere ich in zwei Arrays mit Platz für 10 Einträge: eins für die Beschreibungen und eins für die Beträge. Ausgaben sind negativ, Einnahmen positiv.

Ich kann Einträge hinzufügen, bearbeiten, löschen (mit Sicherheitsfrage) und die ganze Liste zurücksetzen. Ich kann nach Betrag sortieren, ab einem Mindestbetrag filtern und nach Text suchen. Bei den Auswertungen sehe ich Einnahmen, Ausgaben und die Gesamtsumme, eine Statistik mit dem grössten, kleinsten und durchschnittlichen Betrag, die grösste Ausgabe und die Budget-Auslastung mit Restbudget. Die Budget-Grenze kann ich jederzeit ändern, und ab 90 % werde ich gewarnt. Alle Zahleneingaben prüfe ich mit TryParse, Komma und Punkt gehen beide, deshalb stürzt das Programm bei falschen Eingaben nicht ab.
