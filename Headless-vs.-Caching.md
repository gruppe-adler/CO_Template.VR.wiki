Caching und Headless Clients sind Systeme, die beide Leistungsgewinn bei vielen KI-Einheiten versprechen, sich aber derzeit leider gegenseitig ausschließen. Welches System für welche Art von Mission sinnvoll ist, soll hier kurz erläutert werden.

## Caching
*Caching* bedeutet in Arma, dass KI-Einheiten vom Server *ausgeblendet* werden. Ausgeblendete Einheiten werden nur noch unvollständig simuliert und verbrauchen daher weniger Leistung. Einheiten im Cache führen bereits erteilte Wegpunkte weiterhin aus, können aber nicht auf neue Befehle reagieren. Sobald Spieler in die Nähe kommen, werden die Einheiten wieder eingeblendet. Da die Spieler dieses Einblenden natürlich nicht sehen sollen, muss die *cachingRange* abhängig von den Sichtverhältnissen groß genug sein.

Caching bringt also nur dann merkbare Leistungseinsparungen, wenn es in unserer Mission viele KI-Einheiten gibt, die nicht in direktem Kontakt mit den Spielern stehen. Das kann entweder der Fall sein, wenn unsere Mission sehr langgezogen ist und unsere Spieler beispielsweise mehrere Dörfer klären sollen, die nicht in direkter Sichtlinie zueinander liegen, oder aber wenn die Spieler wetter- oder terrainbedingt eine sehr geringe Sichtweite haben.

Caching ist ein sehr "sicheres" Verfahren. Alle Wegpunkte und Einstellungen, die wir unseren KI-Einheiten im Missionseditor gegeben haben, werden erhalten.

## Headless Clients
Jede KI-Einheit hat in Arma einen *Besitzer*. Die Einheit wird auf dem Computer des Besitzers berechnet und die Ergebnisse an alle anderen verbundenen Computer gesendet. Standardmäßig ist der Server bei Missionsstart der Besitzer aller KI-Einheiten. Mit dem Headless Client (HC) System wird der Besitz über die KI-Einheiten automatisch an bis zu drei HCs übergeben, die dem Server dann also das Berechnen der Einheiten abnehmen.

Der Besitzerwechsel hat keinen Effekt auf das Verhalten oder die Sichtbarkeit der Einheiten. Anders als beim Caching bringen HCs also auch dann bessere Leistung, wenn die KI-Einheiten in sichtbarer Nähe oder sogar im Kampf mit den Spielern sind. Wenn unsere Mission also sehr kompakt ist und viele Situationen mit *geballter Action* zu erwarten sind, ist ein HC System effektiver als Caching.

Aber Achtung: Der Transfer auf die HCs ist weniger "sicher", als das Caching. So kann es zum Beispiel sein, dass Einheiten  sich bei der Übergabe kurz zufällig bewegen obwohl wir ihnen keinen Wegpunkt gegeben haben. Das ist dann ein Problem, wenn eine Einheit zum Beispiel auf einem Balkon, einem Dach, einem Turm steht. Auch kann es passieren, dass Wegpunkte, die durch einen Trigger ausgelöst werden sollen, einfach übersprungen werden. 

Bei Einheiten, denen wir nur simples Verhalten mitgeben, die also zum Beispiel einfach nur im Gelände patrouillieren, müssen wir uns also keine Sorgen machen. 

### Testen mit HC
Wenn wir Einheiten haben, bei denen zum Beispiel aus Story Gründen genaues Timing und genaue Position wichtig ist, oder wenn Wegpunkt Trigger zum Einsatz kommen, sollten wir ein HC System in unserer Mission ausgiebig testen bevor wir es verwenden. 

Um einen HC auf den Spielserver zu bringen, gehen wir auf [die Server Restart Seite](http://arma.gruppe-adler.de/). Hier geben wir oben unser Authentifizierungstoken ein, wählen als Server-Port die *2382* und als Server-Konfiguration die *2302_hc*. Wenn wir dann auf *Arma 3 Server neustarten* klicken, verbindet sich der 2382 automatisch als Headless Client mit dem 2302. Das gleiche können wir jetzt auch noch mit dem 2362 und 2342 machen. Achtung: Vorher prüfen, ob die Server in Benutzung sind.