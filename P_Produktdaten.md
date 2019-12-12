# 5. Produktdaten
Was speichert das Produkt (langfristig) aus Benutzersicht?
Jeder Punkt /D???/ stellt im Prinzip einen Datensatz dar.

/D100/ Benutzerdaten: Alle Informationen zu einem Benutzer:

-	BenutzerID (eindeutig)
-	Benutzername (eindeutig)
-	Passwort (verschlüsselt)
-	E-Mail-Adresse (eindutig, gültig)
-	Registrierungsdatum (Datum)
-	letzte Anmeldung (Datum)
-	Bewertung durch andere Nutzer <br>
o	…
-	Rolle (Administrator, Besitzer, Routensetzer, Boulderer)


/D110/ Persönliche Daten - alle persönlichen Daten (optional) eines Benutzers:
-	Titel
-	Vorname
-	Nachname
-	Adresse
-	Alter
-	Geschlecht (männlich, weiblich, divers)
-	Bild / Avatar
-	Telefon

/D120/ Persönliches Profil - das persönliche Profil eines Benutzers:
-	Körpergröße
-	Affenindex
-	Klettergrad<br>
-	_Trainingsplan//optional<br>_
_o	Trainingsinhalt / Kraftform / Technik<br>_
_o	Was<br>_
_o	Wo<br>_
_o	Woche<br>_
_o	Tag<br>_

/D130/ Persönliche Konfiguration - die persönliche Konfiguration eines Benutzers:
-	Darstellungsschema
-	Darstellungsfarben

/D200/ Routendaten - alle Informationen über eine Route:
-	Name
-	Ort
-	Art
-	Bilder
-	Routensetzer
-	Verwendete Skala
-	Schwierigkeitsgrad (festgelegt durch den Routensetzer)
-	Schwierigkeitsgrad (festgelegt durch die Benutzer)





/D300/ Schwierigkeitsskalen - verschiedene Skalen zum Umrechnen der persönlich genutzten Skala in die benutzte Skala
-	SkalaID(eindeutig)
-	Skalaname
