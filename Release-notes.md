### 0.8.30 (10.12.2026)
- Desktop: Die Etikette rechts bleibt beim Runterscrollen sichtbar, nur der Eingabebereich links scrollt
- Platzhalter im Feld «E-Mail» zeigt eine neutrale Beispieladresse
- Aufräumarbeiten im Code (ohne sichtbare Auswirkungen)

### 0.8.29 (26.11.2026)
- FAQ ergänzt

### 0.8.28 (13.11.2026)
- Knospe: Milch und Milchprodukte zeigen ihre Herkunft auf der Etikette jetzt immer, auch wenn die Nährwertdatenbank sie einer anderen Kategorie zuordnet (z. B. Butter unter «Fette», Greyerzer unter «Hartkäse») (gängige Milchprodukte werden in eingebauter Datenbank vermerkt)
- Bekannte Allergene werden auch in früher gespeicherten Links fett ausgegeben, wenn sie dort nicht als Allergen markiert waren (z. B. Greyerzer)

### 0.8.27 (12.11.2026)
- «Greyerzer, vollfett» und andere Zutaten mit Komma im Namen werden wieder als Allergen erkannt und fett ausgegeben
- «Namensgebend» wirkt sich nur noch auf die Mengenangabe (%) aus, nicht mehr auf die Herkunftsangabe
- «Rezeptur prüfen» verlangt ein Herkunftsland nur noch, wenn es auch auf der Etikette erscheinen muss. Beispiel: Importierter Zucker unter 50 % braucht kein Land mehr; ein freiwillig erfasstes Land bleibt in der Rezeptur, erscheint aber nicht auf der Etikette
- Vereinfachte Meldung: «Zutat: Herkunftsland ist erforderlich.»
- Fleisch, Fisch, Meeresfrüchte, Eier und Käsesorten in den eigenen Zutatenvorschlägen sind neu kategorisiert, damit die Herkunftsregeln zuverlässig greifen
- Zusätzliche automatisierte Tests (ohne sichtbare Auswirkungen)

### 0.8.26 (11.11.2026)
- Fehlt die Herkunft bei einer zusammengesetzten Zutat, erklärt die Meldung neu, dass sie entweder bei der Zutat selbst (z. B. gekaufte Mischung) oder bei den Unterzutaten erfasst werden kann, aber nur auf einer Ebene
- Zusammengesetzte Unterzutaten geben die Herkunft ihrer landwirtschaftlichen Zutaten jetzt zuverlässig nach oben weiter (bisher nur die Qualität, wenn die Unterzutat selbst als nicht-landwirtschaftlich markiert war)

### 0.8.25 (11.11.2026)
- Logos werden konservativer vergeben: Zutaten ohne Gewichtsangabe, die nicht sicher aus der Schweiz stammen, verhindern das Schweizerkreuz (bisher fielen sie aus der Anteilsrechnung und konnten ein unberechtigtes Kreuz ermöglichen). Eine Zutat zählt nur als Schweiz, wenn alle ihre Herkünfte CH sind
- Erlaubte nicht-biologische Zutaten ohne Gewichtsangabe gelten im 5-%-Budget als überschritten (ihr Anteil ist nicht prüfbar)
- Eingabefenster und Zutatenübersicht zeigen für zusammengesetzte Zutaten jetzt immer dieselbe Knospe-Einstufung; ohne Herkunftsangaben steht neu «Herkunft unbekannt» statt fälschlich «Herkunft Import»
- Neue Warnung, wenn die Mengen der Unterzutaten die Menge der zusammengesetzten Zutat nicht decken (bisher wurde still mit der kleineren Summe gerechnet, inkl. falscher Prozentangaben)
- Die Herkunft einer zusammengesetzten Zutat erscheint nicht mehr doppelt (bei der Unterzutat und zusätzlich an der Klammer)

### 0.8.24 (11.11.2026)
- «Mehl (Durchschnitt)» aus der Nährwertdatenbank wird als «Weizenmehl» deklariert und fett als Allergen ausgegeben. Knöpflimehl ist neu ebenfalls als Allergen hinterlegt
- Vanille und Vanillezucker neu in den Zutatenvorschlägen
- Zutatennamen mit Kommas (z. B. «Kakaopulver, entölt, ohne Zucker») erscheinen auf der Etikette ohne Kommas, damit sie nicht wie mehrere Zutaten aussehen
- Teilen: Vorgabe ist wieder der vollständige Link, beim Öffnen wird nichts gespeichert. Der Kurz-Link wird erst auf Wunsch erzeugt und speichert die Rezeptur auf declarino.ch
- Neue Knöpfe «QR-Code kopieren» und «QR-Code herunterladen» im Teilen-Fenster
- «Etikette kopieren» behält beim Einfügen in Word oder ein Mailprogramm den Fettdruck der Allergene
- Aufbewahrungshinweise lassen sich per Knopf übernehmen statt abschreiben
- «Menge / Preis» heisst neu «Verpackungseinheit (Inhalt / Preis)», mit Hinweis, dass es um eine einzelne Packung geht
- Überarbeiteter Hilfetext zu «Mengen als Prozent erfassen»
- FAQ: Wie deklariere ich eine Mischung (z. B. Guetzlimischung)?

### 0.8.23 (11.11.2026)
- Eingebettete Links (iFrame) mit «weight»/«volume» öffnen das Formular wieder ausgefüllt
- «Jodsalz», «Salz jodiert» und «Meersalz» gelten als Salz (nicht landwirtschaftlich)
- Knospe: Die Meldung «Herkunft erforderlich» nennt die Regel, die tatsächlich greift
- Zusätzliche automatisierte Tests, Aktualisierung der Abhängigkeiten (ohne sichtbare Auswirkungen)

### 0.8.22 (08.10.2026)
- Knospe: Auf der Etikette stehen die Herkunftsländer wieder nur dort, wo sie vorgeschrieben sind (unter 90 % CH-Anteil: Zutaten ab 50 %, Eier und Honig ab 10 %, Fisch ab 10 %, Milch, Fleisch und Insekten immer, Schweizer Zutaten ab 10 %). Eier und Honig werden neu auch am Namen erkannt.
- Neuer Hinweis unter der Etikette: Freiwillige Herkunftsangaben können nach dem Kopieren der Etikette von Hand ergänzt werden.

### 0.8.21 (07.10.2026)
- Zutatenvorschläge aus der Nährwertdatenbank fielen zeitweise aus, weil die Schnittstelle des BLV sporadisch Fehler meldet. Die App fragt jetzt automatisch nochmals nach; bleibt die Datenbank stumm, erscheinen trotzdem die eigenen Vorschläge (z. B. «Mehl → Weizenmehl»)
- «Bio» in der Sachbezeichnung wird nicht mehr automatisch hinten angehängt. Erfüllt die Rezeptur die Bio- bzw. Knospe-Anforderungen, erscheint unter der Sachbezeichnung der Knopf «Bio» ergänzen, der «Bio» ins Feld schreibt (Deutsch vorne, Französisch/Italienisch hinten). Steht «Bio» schon im Namen, gibt es keine Doppelung; steht es dort, obwohl die Rezeptur es nicht erlaubt, erscheint eine Warnung
- Knospe-Etikette zeigt alle erfassten Herkunftsländer der landwirtschaftlichen Zutaten, wie bei der Bio-Verordnung. Bisher verschwanden die Länder, sobald eine Nicht-CH-Zutat den Schweizer Anteil unter 90 % drückte. Der Schweizer Anteil bestimmt weiterhin, ob das Logo das Schweizerkreuz trägt
- Bugfix: Wer zuerst das Herkunftsland (z. B. IT) und danach «Bio (Knospe)» wählte, verlor das Land. Es bleibt jetzt erhalten und die Zutat wird zur Import-Knospe
- «Rezeptur prüfen» nennt neu die Zutat, die Bio bzw. Knospe verhindert (z. B. «Rotwein: nicht Knospe-zertifiziert»). «Keine Fehler gefunden» erscheint nur noch, wenn auch die Bio-/Knospe-Prüfung bestanden ist, und widerspricht damit nicht mehr dem Hinweis unter der Etikette
- Zusammengesetzte Zutaten: Wasser, Salz und andere nicht-landwirtschaftliche Unterzutaten machen die Qualität nicht mehr «Nicht-biologisch» (ein Sauerteig aus Knospe-Mehl und Wasser gilt jetzt auch im Eingabefenster als Knospe). Das Eingabefenster nennt zusätzlich die Variante («Herkunft Schweiz» / «Herkunft Import»)
- Zusammengesetzte Zutaten in der Zutatenübersicht: das Knospe-Logo mit Schweizerkreuz erscheint erst ab 90 % Schweizer Anteil der Unterzutaten (vorher schon bei einer einzigen CH-Unterzutat). Ist die Qualität nur aus den Unterzutaten abgeleitet, wird das Logo blass dargestellt
- Knospe: Wildsammlung neu «aus biologisch zertifizierter Wildsammlung», gleich wie bei der Bio-Verordnung
- Im Kopfbereich steht neu das vollständige Bio-Suisse-Logo, wie auf der Einstiegsseite
- Hinweis am deaktivierten «Speichern»-Knopf wird nicht mehr am Fensterrand abgeschnitten
- Überarbeitete Hilfetexte (Sachbezeichnung mit Link zur VLpH, Haltbarkeit, Zusatzinformationen, zusammengesetzte Zutaten, namensgebende Zutat, Bio Knospe) in allen drei Sprachen
- Zusätzliche automatisierte Tests und Aufräumarbeiten im Code (ohne sichtbare Auswirkungen)

### 0.8.20 (24.09.2026)

- Aus «Link kopieren» wird «Teilen»: der Knopf trägt neu ein Teilen-Symbol, das Kopieren ist dort benannt, wo es geschieht – auf dem Knopf im Dialog
- QR-Code des Links direkt im Teilen-Fenster: die Rezeptur lässt sich damit ohne Abtippen aufs Handy holen oder im Verarbeitungsraum aufhängen (bei sehr langen vollständigen Links entfällt der Code, das Textfeld bleibt der Weg)
- Neuer Knopf «Etikette kopieren» unter der Vorschau: legt den Etikettentext als sauberen Klartext in die Zwischenablage, zum Einfügen in ein Druck- oder Schreibprogramm. Das Markieren aus der Vorschau heraus war unbrauchbar, weil Hinweise und Formatierungsreste mitkamen
- Die Etikette quittiert das Kopieren selbst mit einem kurzen grünen Aufleuchten – der Blick liegt in dem Moment auf der Vorschau, nicht auf dem Knopf
- Bugfix: Der geteilte Link enthielt keine Daten – Empfänger sahen ein leeres Formular. Der Kurz-Link verbarg das, weil man das Ziel erst beim Öffnen sieht
- Eigener Kurz-Link-Dienst auf declarino.ch statt Fremdanbieter: schneller, ohne Zwischenseite, und die Rezeptur bleibt im Haus. Fällt er aus, springen Fremddienste ein – der Hinweis nennt dann auch den tatsächlichen Anbieter
- Kurz-Link ist neu die Vorgabe und wird beim Öffnen des Fensters sofort erzeugt; der vollständige Link bleibt einen Klick entfernt
- Teilen-Fenster zeigt von Anfang an einen kopierbaren Link, statt bis zur Antwort des Kürzungsdienstes leer zu bleiben
- Cookiefreie Reichweitenmessung (Umami, EU-Hosting); Adresszeilen-Inhalte sind ausgenommen, damit Herstellerdaten aus geteilten Links nicht mitgesendet werden
- Datenschutzerklärung erscheint neu in der Sprache der Oberfläche (vorher immer auf Deutsch)
- Bugfix: Direktaufruf von Unterseiten führte teils ins Leere (SPA-Fallback)
- Aktualisierung aller Abhängigkeiten, umfangreiche Aufräumarbeiten im Code und zusätzliche automatisierte Tests (ohne sichtbare Auswirkungen)

### 0.8.15 (24.08.2026)
- Spezielles Anzahl-Handling für Eier (Stückzahl)
- Bugfix standard-Qualität nach "Speichern und nächste Zutat".
- Platzierung Wildsammlung-Checkbox
- Nur Zutaten aus Wildsammlung -> kein Hinweis bez. landwirtschaftlichen Zutaten
- Position "Namensgebende Zutat" bei zusammengesetzten Zutaten

### 0.8.14 (11.08.2026)
- zusätzliche Unterstützer-Logos
- FAQ Bereich
- Twint QR Code für Unterstützer

### 0.8.13 (30.07.2026)

- Zutat «Mehl» wird in der Zutatenliste als «Weizenmehl» ausgegeben, wenn der hinterlegte Vorschlag «Mehl (Weizenmehl)» gewählt wird (glutenhaltiges Getreide muss mit der Sorte benannt werden)
- Einzelzutat/Monoprodukt («Keine Zutatenliste»): neu mit Qualitätsauswahl (Bio / Nicht-biologisch / Nicht-landwirtschaftlich, in der Knospe-Umgebung zusätzlich Knospe Schweiz/Import und Umstellungsknospe Schweiz/Import) – dadurch erscheint die Knospe bzw. das «Bio» auch beim Monoprodukt
- Bio-Verordnung: Zutaten-Qualitäten neu als zusammenhängende Auswahlknöpfe in fixer Reihenfolge; abhängige Felder (Umstellbetrieb, erlaubte Ausnahme) erscheinen darunter – keine springenden Optionen mehr
- Grünes «Bio»-Zeichen erscheint neu automatisch, sobald die Rezeptur die Bio-Anforderungen erfüllt, ohne Klick auf «Rezeptur prüfen» (die Hinweistexte bleiben am Prüf-Button)
- Bio-V: eine nicht-biologische Zutat ohne Häkchen «Erlaubte nicht-biologische Zutat» blockiert «Bio» korrekt, mit konkretem Hinweis auf den Grund (vorher fälschlich akzeptiert)
- Knospe: erlaubte nicht-biologische Zutaten (z. B. Pektin) dürfen höchstens 5 % der landwirtschaftlichen Zutaten ausmachen – darüber kein Knospe-Logo, mit konkretem Hinweis (bisher nur bei der Bio-Verordnung geprüft)
- Knospe: «Bio» wird an die Sachbezeichnung angehängt, wenn das Produkt Knospe-fähig ist (analog Bio-Verordnung); bei zusammengesetzten Umstellungsprodukten entfällt der Zusatz
- Bio-Verordnung: neue Option «Aus biologisch zertifizierter Wildsammlung» (Kennzeichnung ab 10 % Anteil mit °, darunter als Text bei der Zutat); der Knospe-Wortlaut bleibt vorerst unverändert
- Nicht-landwirtschaftliche Zutaten aus der Datenbank (z. B. Dicarbonat, Salz, Wasser) werden automatisch als «Nicht-landwirtschaftlich» vorausgewählt und ausgegraut – wie bei der Allergen-Kennzeichnung
- Einheitliche Eingabefelder auf der ganzen Oberfläche (durchgehend umrandet); Kopfzeile mit feiner Trennlinie

### 0.8.12 (13.07.2026)
- Umstellungsknospe auf der Etikette: Hinweis «Hergestellt im Rahmen der Umstellung …» neu rechts vom Logo (vorher links)
- Bio-Verordnung: Zutaten-Qualität neu als Auswahlknöpfe (Bio / Nicht-biologisch / Nicht-landwirtschaftlich) – gleiche Bedienung wie bei Knospe
- Grünes «Bio»-Zeichen oben rechts auf der Etikette, sobald das Produkt als Bio gilt
- «Rezeptur prüfen» neu auch für die Bio-Verordnung, mit drei Zuständen (bitte prüfen / erfüllt die Anforderungen / unvollständig oder nicht erfüllt); das «Bio»-Zeichen erscheint erst nach erfolgreicher Prüfung
- Erlaubte nicht-biologische Zutaten (Anhang 3 WBF, z. B. Pektin) dürfen höchstens 5 % der landwirtschaftlichen Zutaten ausmachen – darüber ist «Bio» nicht mehr zulässig
- «Alle landwirtschaftlichen Zutaten stammen aus biologischer Landwirtschaft» nur noch bei 100 %; zwischen 95–99,99 % Kennzeichnung pro Zutat mit *
Monoprodukt aus Umstellbetrieb behält «Bio» in der Sachbezeichnung samt Pflichthinweis (vorher fälschlich blockiert)
- Herkunft wird nach dem berechneten Gewicht bestimmt – auch bei zusammengesetzten Zutaten korrekt (vorher wurde die Menge der Oberzutat ignoriert)
- Nicht-landwirtschaftliche Zutaten (z. B. Dicarbonat) verlangen nie eine Herkunft; «Dicarbonat» neu in der Datenbank
- Wildsammlung-Kennzeichnung neu ab genau 10 % Anteil (vorher erst über 10 %)


### 0.8.11 (03.07.2026)
  - Umstellungsknospe auf der Etikette: offizielle Bio-Suisse-Logos (mit/ohne Schweizer Kreuz, dreisprachig) sobald eine Zutat aus Umstellung stammt – mit dem Hinweis «Hergestellt im Rahmen der Umstellung auf die biologische Landwirtschaft.» direkt links vom Logo
  - Knospe-Auswahl im Zutatenfenster: echte Umstellungsknospe-Logos statt abgedunkelter Knospe; Beschriftung neu nur «Herkunft Schweiz» / «Herkunft Import»; Herkunftsfeld direkt unter den Knospe-Buttons, Wildsammlung zuunterst im Fenster
 
  - Milchprodukte zeigen die Herkunft jetzt auch bei Eingabe aus der lokalen Datenbank – «Butter (CH)» erscheint korrekt (vorher nur «Milch»)
  - Zusammengesetzte Zutaten: auf der Oberzutat erfasste Herkunft erscheint neu auf der Etikette (vorher ging sie verloren, Bio-Verordnung-Bug)
  - Bio-Stern immer auf den Unterzutaten: Qualität auf Stufe Oberzutat wird auf die landwirtschaftlichen Unterzutaten vererbt (Oberzutat trägt nie */**); Warnhinweis bei Auswahl, vererbte Knospe in der Zutatenliste blass dargestellt
  - Namensgebende Unterzutaten: %-Angabe bezogen aufs Gesamtprodukt erscheint auf der Etikette; fehlende Menge wird bei der Prüfung gemeldet
  - «Rezeptur prüfen» mit drei Zuständen: «Bitte Rezeptur prüfen …» / «… erfüllt die Knospe-Anforderungen …» / «… unvollständig oder erfüllt die Anforderungen nicht» (gelb mit Warnsymbol)
  - Zertifizierungsstelle nicht mehr im roten Fehlerkasten – der gelbe Platzhalter auf der Etikette genügt
  - Blaue Info-Texte stehen neu unterhalb der Etikette, nicht mehr in der Etikette selbst
  - Bio-Verordnung: bei zusammengesetzten Zutaten nur noch «Bio» wählbar (kein Knospe); Import-Knospe-Auswahl neu auch auf Stufe Oberzutat (Knospe-Standard)
  - Zutatenfenster: Unterzutaten-Block eingerückt und optisch abgesetzt; ein Titel pro Fenster (zeigt den Zutatennamen); Speichern-Button ausgegraut mit Hinweis «Menge fehlt» statt versteckt
  - Zutatenliste: einheitliche Mengenanzeige (Prozente ohne Dezimalstellen, «–» statt «0.0 g»)
  - Gespeicherte zusammengesetzte Zutaten werden beim Abruf wieder zuverlässig mit allen Unterzutaten wiederhergestellt
  - «Mandeln» als Suchbegriff ergänzt; französische und italienische Übersetzungen vervollständigt
  - Vergleichsinstanz mit dem Januar-Stand unter …/v0.8.0/ für die fachliche Verifikation der Herkunftsregeln

### 0.8.10 (22.06.2026)
  - Mengen von Unterzutaten können als Prozentsatz der Gesamtmenge erfasst werden – die Gesamtmenge (g/ml) bleibt editierbar, Prozente müssen nicht 100 % ergeben
  - Mengenfeld zeigt neu den Zutatennamen an («Menge <Zutat>»)
  - Hinweis «Über Unterzutaten definiert» erscheint jetzt sichtbar über dem Feld (vorher am Modalrand abgeschnitten)
  - «Mehl» wird wieder automatisch zu «Weizenmehl»
  - Standard-Auswahl: «BioV» umbenannt zu «Bio-Verordnung»
  - Trägerschaft-Logoleiste mit ausgewogenem Abstand (oben/unten)
### 0.8.9 (17.06.2026)
  - Knospe-Auswahl neu mit Logo-Buttons (Knospe / Umstellungsknospe, Schweiz / Import) – inkl. «Umstellungsknospe Import»
  - Zusammengesetzte Zutaten: Menge, Allergen, Herkunft und Qualität direkt bearbeitbar; bereits auf einer Unterzutat definierte Werte werden ausgegraut (Hinweis «Über Unterzutaten definiert»)
  - Ganze zusammengesetzte Zutat kann als Knospe ausgezeichnet werden (Knospe-Auswahl auch auf oberster Ebene)
  - Bio-Stern nur noch auf einer Ebene – die Oberzutat wiederholt den Stern der Unterzutaten nicht mehr
  - Herkunft «Import» wird nicht mehr wörtlich auf der Etikette ausgegeben
  - Herkunft-Aggregation: nicht-landwirtschaftliche Zutaten (z. B. Salz) liefern keine Herkunft mehr an die Oberzutat
  - «Mehl» wird nicht mehr automatisch zu Weizenmehl; «Butter» führt sauber zu «Kochbutter»
  - Etiketten-Vorschau lässt sich mit korrekten Abständen kopieren (Datum, Gewicht, Preis)
  - Tooltips erscheinen sofort; interne Notizfelder (Begründungen) als «nicht auf der Etikette» gekennzeichnet
  - Neues declarino.ch-Favicon und Browser-Titel  

### 0.8.8 (04.06.2026)  
  - Neues declarino.ch Logo
  - Alias-Tabelle mit häufigsten Zutaten aktualisiert (Butter, Mehl, Eier, Rüebli, ...)

  ### 0.8.7 (26.05.2026)
  - Zusammengesetzte Zutaten: Gewicht top-down, Qualität & Allergene bottom-up.
  - Neu «Bio (Knospe) Import» (Knospe = CH gesperrt, Import mit Herkunftsland); Herkunft «Import».
  - Herkunft nur auf einer Ebene; Validierungen erkennen aggregierte Herkunft.
  - Speichern-Button bei zusammengesetzten Zutaten; «Ei» nicht mehr falsch kategorisiert
  - Sortieren innerhalb Unterzutaten nach Gewicht
  - Erlaubte Nicht-Knospe Produkte zulassen
  - relevantere, priorisierte Suchvorschläge — auch für kurze Begriffe

  ### 0.8.6 (06.05.26)                                                                                                                                                                                                              
  - Declarino-Logo im Header und auf der Startseite (Production-Variante)                                                                                                                                                           
  - Disclaimer wird beim Akzeptieren grün hervorgehoben und kompakter dargestellt                                                                                                                                                   
  - Disclaimer-Akzeptanz wird zuverlässig in localStorage gespeichert (auch nach Reload)                                                                                                                                            
  - Bio-/Knospe-Marketinghinweise in einheitlicher, neutraler Farbgebung                                                                                                                                                            
  - Fehlermeldung beim Link-Kürzen ist jetzt übersetzbar                                                                                                                                                                            
  - Robustere Sortierung der Zutaten (kein Crash mehr bei nicht vergleichbaren Mengen)                                                                                                                                              
  - Update aller Dependencies, automatisierte End-to-End-Testsuite                                                                                                                 
                                                                                                                                                                                                                                    
  ### 0.8.5 (23.04.26)                                                                                                                                                                                                              
  - Adresseingabe wird mehrzeilig auf der Etikette ausgegeben (Zeilenumbrüche bleiben erhalten)                                                                                                                                     
  - Mehrere Herkunftsangaben werden auf separaten Zeilen ausgegeben                                                                                                                                                                 
  - Kompakte Knospe-Symbole in der Zutatenliste (mit/ohne Schweizer Kreuz)                                                                                                                                                          
  - Disclaimer-Box neutral statt als Warnung dargestellt                                                                                                                                                                            
  - Diverse Bugfixes und Detailkorrekturen aus dem Bio-Test-Feedback                                                                                                                                                                
                                                                                                                                                                                                                                    
  ### 0.8.4 (09.04.26)                                                                                                                                                                                                              
  - Neues "Stacked Cards"-Layout für Zutaten und Unterzutaten – räumliche Bearbeitung statt verschachtelter Modale                                                                                                                  
  - Disclaimer-Text präzisiert (Declarino als Hilfsmittel, Verantwortung bleibt bei der Nutzerin / dem Nutzer)                                                                                                                                                                                                                
  - Refactoring der Datenstrukturen: Vereinheitlichung des Zutatenmodells, gemeinsame Page-Struktur für Lebensmittelrecht / Bio / Knospe                                                                                            
  - Stark erweiterte Testabdeckung (Bio, Knospe, Herkunft, Allergene, Validierung, gespeicherte Zutaten) 

### 0.8.3 (30.03.26)
- Disclaimer mit Haftungsausschluss

### 0.8.1 (03.02.26)
- Bugfixes

### 0.8.0 (15.01.26)
 - Haltbarkeit -> Link zum Merkblatt in Hilfetext
 - DB-Info Tags entfernt
 - Mengenangabe in ml möglich für Zutaten (für %-Berechnung wird aber Masse mit Dichte von Wasser verwendet)
 - Button „Speichern und übertragen“ umbenannt in „Alle Mengen anpassen“
 - Zutaten:Fokus springt ins erste Feld
 - Zutat Details: Bleistift-Symbol
 - Zutatenliste: Tabellentitel entfernt, Checkbox „keine Zutatenliste“ nur wenn Liste noch leer ist
 - Zutatenliste: Validierungen in Zutatenliste erscheinen erst wenn "Rezeptur vollständig eingegeben" markiert wurde
 - Regeln: Herkunftsland ist nicht erforderlich für namensgebende Zutaten
 - Zutatenliste: Benennung „Bio“ statt „BioCH“ für Checkbox
 - Zutatenliste: Bio / aus Umstellung sind "mutually exclusive"
 - Salz/Wasser darf nicht „Bio“ sein
 - Regeln: Entfernung falscher „in Umstellung“ - Logik
 - allg. Formatierung Pflichtfelder
 - Herkunft: Mehrere Angaben möglich
 - Teilweise Umsetzung neue Attribute für Zusammengesetzte Zutaten
 - Herkunftsangabe erscheint auf Etikett,
 - Bio-"*" mit Legende

### 0.7.2 (15.12.25)
  - Bugfix Datumsfeld (führte zu "Freeze" der Applikation)

### 0.7.1 (02.12.25)
  - Zertifizerungsstelle (BioCH & Knospe)
  - Korrekturen Bedingungen Bio-Knospe Logo Darstellung auf der Etikette
  - Umbenennung "Declarino" im Titel
  - Bugfix: Berechnetes Gewicht auf Etikette hat in bestimmten Fällen nicht funktioniert.
  - BioCH und Bio Knospe können pro Zutat nur noch "entweder oder" angewählt werden, nicht beide zusammen.

### 0.7.0 (06.11.25)
  - Herkunftsangaben implementiert (AP7): Umsetzung der Schweizer Herkunftskennzeichnungspflicht mit automatischer Validierung für verschiedene Zutatentypen (>50%, namensgebende Zutaten, Bio Knospe, Rindfleisch >20%)
  - Anzeige von Bio-Knospe und Umstellungs Logos (wenn Bedingungen bez. Herkunft erfüllt sind)
  - erweiterte Zutatenverwaltung: neue einheitliche Zutateneingabe mit BLV-API Integration, automatischer Kategorisierung und Symbol-System für Fleisch, Fisch, Milchprodukte, Eier und landwirtschaftliche Zutaten
  - div. Testfeedback
  - technische modernisierung: zentralisierter Category Service, erweiterte Testabdeckung mit über 40 neuen Tests und optimierte Code-Architektur

### 0.6.1 (11.09.25)
* Zusammengesetzte Zutaten speichern: Häufig verwendete zusammengesetzte Zutaten können jetzt gespeichert und wiederverwendet werden
* Kategorie-Anzeige: Automatische Anzeige der Zutatenkategorie aus der CH-Nährwert-Datenbank
* Manuelle Allergen-Kennzeichnung bei nicht katalogisierten Zutaten, auch bei Bestandteilen von zusammengesetzten Zutaten
* leicht überarbeitete Benutzeroberfläche mit verbesserter Übersichtlichkeit

### 0.4.7 (20.08.25)
* Warnung Datenverlust beim Wechsel des Standards
* Icon CH Bio angepasst
* Footer auch auf Startseite
* Tags für Standards (In Entwicklung / Disclaimer Milch/Fleisch)

### 0.4.6 (05.08.25)
* Verschiedene Kombinationen von Menge/Preis inkl. Berechnungen auf der Label-Vorschau korrigiert

### 0.4.5 (31.07.25)
* Addieren von gleichen Zutaten
* Bugfix auf Entwicklungsumgebung bei neuen Pfaden

### 0.4.4 (24.07.25)
* Abtropfgewicht Wert an GUI anpassen
* Kurzer Link via tinyurl
* Hilfetext Grundpreis Label dynamisch

### 0.4.3 (18.07.25)
* Übersetzungen
* Platzierung Menu

### 0.4.2 (17.07.25)
* Bugfix Link kopieren
* Logos

### 0.4.1 (17.07.25)
* aktuell ausgewählter Bereich im Menu sichtbar

### 0.4.0 (17.07.25)
* Eingangstor für verschiedene Konfigurationen (CH-Lebensmittelrecht, Bio, Bio Knospe)

### 0.3.9 (13.06.25)
* Erweiterung Auswahlvorschläge für Zutatenliste
* Korrektur Maltodextrin auf Weizenbasis (Allergen)

### 0.3.8 (04.06.25)
* Option, keine Zutatenliste auszufüllen und anzuzeigen (Einzelzutat)
* Theme Wechsel (schlichter)

### 0.3.7 (30.05.25)
* Validierung Gewicht/Volumen
* Validierungen werden rot hinterlegt statt umrahmt, und sind nur noch sichtbar, wenn ein Feld "besucht" wurde
* Zutat hinzufügen neu innerhalb des Modals

### 0.3.6 (22.05.25)
* Validierung Pflichtfelder mit Markierung von fehlenden Eingaben auch auf der Etikette

### 0.3.5 (01.05.25)
* Möglichkeit, kein Haltbarkeits-/ Verbrauchsdatum zu wählen (z.B. für reinen Essig)
* Formatierungen und Textanpassungen

### 0.3.4 (10.04.25)
* Impressum Link

### 0.3.3 (10.04.25)
Swap-Button für Ein-Ausschaltbares Abtropfgewicht, fehlende Hilfetexte ergänzt

--- **Milestone Prototyp 3**
* Eingabe von Produktname, Sachbezeichnung und Zutaten inkl. zusammengesetzte Zutaten
* Ausgabe Zutatenliste mit Berücksichtigung von Allergenen (Fettdruck), namensgebende Zutaten werden in % ausgegeben
* Ein- und Ausgabe Gewicht/Preis in verschiedenen Kombinationen, geführte minimale Eingabe
* Adresseingabe mit div. optionalen Feldern

### 0.3.2 (04.04.25)
Updates aller verwendeten Dependencies auf die neusten Versionen

### 0.3.1 (03.04.25)
Update DaisyUI auf V5 -> Sichtbare Änderungen am Theme (diese können wir jederzeit in eine andere Richtung lenken). Fokus auf Stabilität, Behebung von einigen Bugs mit Modal-Fenstern (Hilfetexte)

### 0.3.0 (25.03.25)
Menge und Preis:
* Auswahl Volumen - oder Gewichtseinheit, dynamische Felder bei Preis, die von der Einheit abhängig sind
* optionales Abtropfgewicht
* Einheitspreis bei Einheiten wie 250g, 1kg, 500ml, etc.
* Berechnung Dreisatz Total / Preis pro X / Menge

### 0.2.11 (03.03.25)
* Gruppierung Formular (Menge/Preis, Andresse ganz unten)

### 0.2.10 (27.02.25)
* Diverse Hilfetexte hinzugefügt, Beschriftungen und Platzhalter angepasst

### 0.2.9 (13.02.25)
* 3 neue Felder im Adressblock: Email, Telefon, Website

### 0.2.8 (6.02.25)
* Pflege der Bezeichnungen mit POEditor (Übersetzung möglich)

### 0.2.7 (30.01.25)
* Zutatenliste: Mehrere Nennungen der gleichen Zutat werden neu zusammenaddiert
* Zusatzinformationen, Aufbewahrungshinweis: Mehrzeilige Eingaben führen zu mehrzeiligen ausgaben auf der Etikette (Zeilenumbrüche)
* Datumsformat: DD.MM.YYYY auch auf Etikette
* Korrektur Schreibfehler Infotext

### 0.2.1 / 0.2.2 /0.2.3 / 0.2.4 (-05.01.25)
* Design & Icons leicht angepasst
* kleine technische Anpassungen und Aufräumarbeiten (ohne sichtbare Auswirkungen)

### 0.2.0 (19.12.24)
* Neues Detail-Fenster für einzelne Zutaten
* Zusammengesetzte Zutaten können manuell eingetragen werden und erscheinen in Klammern auf der Zutatenliste.
* Namensgebende Zutaten können manuell markiert werden, dann erscheinen sie mit Prozentwert in der Zutatenliste.
* Das Totalgewicht vom Rezept kann manuell überschrieben werden, dadurch werden die Prozentwerte angepasst.
* Liste der aktiven Regeln oben rechts
* Design leicht angepasst