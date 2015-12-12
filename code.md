# Implementierung der Logikschicht
>von Nathanael Sandy

## Anforderungen
- Stundenplandaten der Schulwebseite werden abgefragt, analysiert und wiedergegeben
- Benutzer kann Kurse auswählen, die er belegt
- Die Daten können durchsucht werden, um einen Lehrer zu einem bestimmten Zeitpunkt zu finden
- Die belegten Kurse können ausgewählt werden und auch geändert.

## Erklärung der Implementierung
Nachdem sich herausgestellt hat, dass die Schulsoftware im nächsten Semester geändert wird, wurden die Anforderungen heruntergeschraubt: es wird nur ein Stundenplan, der der Klasse OG3, abgefragt und analysiert. Die Abfrage passiert mittels einem HTTP POST Request, der durch jQuery umgesetzt wird. Die Analyse erfolgt über jQuery-Selektoren und anschließende Zuweisung von Objekten, die jeweils einen Unterrichtsblock beschreiben. Um den Stundenplan zu füllen, wird auf die IDs der einzelnen Blöcke zugegriffen und dessen Inhalt geändert. ~~Hier muss noch die Kursauswahl eingebunden werden.~~ Außerdem werden die Farben eines Blockes geändert, wenn dieser ein Vertretungsblock ist oder der Block ausfällt. Freiblöcke sind unsichtbar. 
Die Lehrersuche fehlt auch noch, ist aber über den erstellten localStorage relativ einfach.

## Protokoll
**9.12.15**
- Stundenplan ist implementiert, bis auf die Darstellung (charset, umlaute) funktioniert es
- fehlt noch implementierung der kursauswahl/settings und der abgespeckten lehrersuche


---
**6.12.15**
- kann jetzt beliebigen block der og3 auf der seite anzeigen... ABER
- **wird aufm handy nicht angezeigt** => ich brauch anscheinend jquery mobile https://demos.jquerymobile.com/1.1.0/docs/pages/phonegap.html
- und hier wird gesagt, bootstrap und jquery mobile seien nicht kompatibel https://stackoverflow.com/questions/18636919/can-i-use-bootstrap-3-together-with-jquery-mobile
- schoen, dass man die wichtigen dinge erst am ende erfaehrt. bzw sie davor ignoriert. ffs.
- erstmal egal. localstorage laeuft. jetzt ist das design-team dran. wenn das nochmal ne anstaendige app werden soll, sollte man ueberlegen auf ionic umzusteigen

---
**3.12.15**
- cleanup done, $.ajax wird benutzt. laeuft. code is kuerzer denn je.
- komische errors: http://imgur.com/anskWdO
  naja, es liegt an der schulwebsite und is nur ne warnung. aber vllt werden die requests kleiner wenn man die png irgendwie nicht anfragt...? kp. vielleicht auch nicht so wichtig

---
**2.12.15**
- parsen funktioniert! yay. diese [antwort](https://stackoverflow.com/questions/7428583/jquery-response-from-the-post-method) hat's gebracht. das problem ist, dass der request asynchron getätigt wird, und deswegen mit dem responseText nur in der callback-funktion des requests gearbeitet werden kann. danach ist dieser nicht mehr definiert. (mit fachjargon um mich schmeiss)
- werd dann noch n cleanup machen... bzw wahrscheinlich kann ich einfach $.post() benutzen.


---
**1.12.15**
- jquery parse versteht nun block/wochentag des stundenplans.
- hab cors anywhere in stundenplan.html eingebunden... der post funktioniert, aber irgendwie das parsen nicht mehr. versteh halt jquery noch nicht so ganz, deswegen is das eher schwierig zu aendern. (denn davor wurde das dokument selbst analysiert... kp)
- [diese](https://stackoverflow.com/questions/20196442/parse-xmlhttprequest-responsetext-with-jquery) SO-frage koennte weiterhelfen, hab zwar schon viel damit versucht aber vielleicht ja doch

---
**30.11.15**
- recherche zu datenpersistenz auf phonegap betrieben... es gibt viele lösungen, aber
[diese](https://stackoverflow.com/questions/6647474/how-to-implement-an-sqlite-database-in-phonegap) stackoverflow-frage hat mich auf **[lawnchair](http://brian.io/lawnchair/)** gebracht! Aus der beschreibung:  

    >A Lawnchair is sorta like a couch except smaller and outside. Perfect for HTML5 mobile apps that need a lightweight, adaptive, simple and elegant persistence solution. 

    Das sieht so aus als waere es perfekt fuer unsere zwecke. und open source! https://github.com/brianleroux/lawnchair Ich hoffe nur, dass das noch up to date ist :/ also noch funktioniert... mal schauen, desmnaechst testen

---
**29.11.15**
- mit Kevin über's design gesprochen
- phonegap und bootstrap getestet, erste test-builds gemacht. funktioniert einwandfrei zunächst (jquery musste noch runtergeladen werden fürs dropdown menü)
- persistenz könnte mit SQLite umgesetzt werden, vielleicht gibt es einfachere lösungen
- ich werde zunächst nur den stundenplan für die OG3 implementieren (minimale funktion und so)
- für die lehrersuche benötigen, und für den stundenplan auch, die json objekte eines blocks noch die information über zeit/block und datum.

---
**27.11.15**
- Jesus Maria Herrgott im Himmel. hab heute natuerlich zuerst postMessage ausprobiert. Das ging irgendwie in die Hose. Zwischenzeitlich 50 Tabs offen gehabt, grad sinds nur noch 40 ^_^. [Diesen](http://robertnyman.com/2010/03/18/postmessage-in-html5-to-send-messages-between-windows-and-iframes/) Code habe ich versucht anzupassen, ohne Erfolg. Entweder ich habe irgendwas am Prinzip nicht verstanden oder irgendwas war falsch... jedenfalls hat es nicht funktioniert. Von wegen **die** Lösung :watermelon:! Naja... danach habe ich es nochmal mit www.whateverorigin.org ausprobiert und einen komplizierten $.ajax POST request formuliert, der im endeffekt keine Antwort erhalten hat. Und mit 'undefined' rumgeärgert. (Der richtige Zeitpunkt, um sich über javascripts typensystem zu beschweren) den code kann ich ja noch irgendwo kommentiert darstellen oder so, damit es nicht verloren ist.... oder auch nicht. funktioniert ja nicht, also ist es eigentlich auch keinen commit wert. Naja, dann bei dessen github-repo rumgestoebert und da gab's ein [issue](https://github.com/ripper234/Whatever-Origin/issues/3), dass es keinen CORS support hat... aha. deswegen. gluecklicherweise hat jemand anderes daraufhin folgendes erstellt: https://cors-anywhere.herokuapp.com/ Heroku koennten wir vllt auch benutzen? is halt fuer brausers. naja. jedenfalls... ~~long story short: Man öffne die demo, gebe http://www.oszimt.de/stundenplan/KPlan1.php?Klasse=OG+3 als url und cbxAlleTurnusse=true&cbxAlleFaecher=true&Klasse=OG+3&Version=1447930237&Turnus[]=jede+Woche&Fach[]=ma31 als POST parameter ein und... siehe da... wow. das erste klasse=og+3 braucht man wohl nicht, und das mit den cbxAlleTurnusse funktioniert leider nicht. ergo~~ ich muss fuer jede klasse die parameter zusammenstellen, aber das ist wohl ein eher kleines uebel nach 4 tagen recherche ohne erfolg :womans_hat:. naja, die demo ist [hier](https://github.com/Anathema-e7/ZIMTOS-SPACEFIND-3000/commit/e0744d7a43136618383c901a21d59a15fb29973b) ~~hab ich auch schon lokal getestet... funktioniert.~~ holy mother of god, this is how it ends. ~~frage ist noch, was das Version tag is. hoechstwahrscheinlich irgendein datetime format. komische benennung.~~ wow, es ist tatsaechlich wie vermutet ein unix timestamp! laut http://www.onlineconversion.com/unix_time.htm fuer den Thu, 19 Nov 2015 10:50:37 GMT, kommt also hin. wunderbar. (erstaunt mich dass die schule unix benutzt)
okay schon gut, es faengt grade erst an... aber das groesste problem ist erstmal geloest (und da sagte das zukunfts-ich durchs zeitportal: wenn du wüsstest...). ich bin auf jeden fall erstmal fertig fuer heute.


---
**26.11.15**
- OKAY, komplett andere Vorgehensweise: ueber PHP. Dazu muss man die seite bei xamp reinklatschen (in den htdocs ordner als eigener ordner)
  - koennte klappen, probier ich auf jeden fall aus. wirkt einfacher als das da unten
  - https://teamtreehouse.com/community/using-bootstrap-with-php
  - http://www.tutorialspoint.com/shorttutorials/run-a-php-program-in-xampp-server
  - http://php.net/manual/en/function.file-get-contents.php
- nochmal __konkret__ mit javascript getestet. Recherche:
  - [HTTP Requests Information](http://www.w3schools.com/tags/ref_httpmethods.asp)
  - [How do I send a cross-domain POST request via JavaScript?](https://stackoverflow.com/questions/298745/how-do-i-send-a-cross-domain-post-request-via-javascript) Eines dieser Beispiele benutzt, gibt den erwarteten Error:  
_"Cross-Origin Request Blocked: The Same Origin Policy disallows reading the remote resource at http://www.oszimt.de/stundenplan/KPlan1.php?Klasse=OG+3. (Reason: CORS header 'Access-Control-Allow-Origin' missing)."_  
Schon ueberlegt das als commit zu machen, aber es funktioniert ja nicht... also lass ich es
 - [CORS](http://www.html5rocks.com/en/tutorials/cors/) würde das Problem lösen, dazu müsste man die Admins des Schulservers fragen, bestimmte header einzubinden... okay, wie schon so oft festgestellt: WIR SIND JA EINE INFORMATIKSCHULE... also mit anderen worten: das wird nix.
 - vllt bringt ja ein [non ajax request](https://stackoverflow.com/questions/2054705/non-ajax-jquery-post-request) etwas
- (much later) ERMAGERD. [IS DIS REEL LIFE... OR JUST FANTA SEA?](https://developer.mozilla.org/en-US/docs/Web/API/Window/postMessage)



---
**25.11.15**
- Es kommt mir so vor, als sei PhantomJS ein bisschen overkill. 106 MB Download, hat ne executable... da muss es doch etwas einfacheres geben. Stichworte: headless browser / webkit / page automation
- Scheint zu stimmen: http://ariya.ofilabs.com/2012/04/phantomjs-myths-busted.html
- Okay, anderthalb Stunden später und ich hab immer noch keine Ahnung. Vielleicht unterschätze ich auch die Möglichkeiten von Bootstrap und sollte es selbst installieren und zum Laufen bringen, dann ergibt sich irgendwas. Ich habe jetzt erstmal im ##bootstrap IRC-Channel (freenode) gefragt, was die zu meinem Vorhaben sagen. Jetzt heisst es abwarten und Tee trinken.
- http://www.taniarascia.com/what-is-bootstrap-and-how-do-i-use-it/ Tutorial lesen angesagt.
- Wieder eine Stunde später... 
  - [phantom-proxy](https://github.com/sheebz/phantom-proxy) scheint das zu sein, was ich will
  - bootstrap-source installiert, und grunt. einfach weil ^ node benutzt, und grunt auch... komisches reasoning, ich weiss :)
  - anyway, feels like i'm on the right track. wow, web dev is HUGE.
- So, es reicht. Ich glaube, ich gehe zu tief ins rabbit-hole. Aber ich hab' immer noch keine Ahnung, wie man das Problem löst
    - npm / node installiert. bzw phantom-proxy lokal installiert (funktioniert nicht, irgendwelche errors)
    - abgesehen davon wurd mir beim testen gesagt, 'require' sei nicht definiert. Das liegt daran, dass es client javascript ist (siehe [hier](https://stackoverflow.com/questions/19059580/client-on-node-uncaught-referenceerror-require-is-not-defined)), allerdings hab ich jetzt echt keine Lust mehr, herauszufinden, wie man das ändert. Langsam ist Schluss für heute.
    - Ach, uebrigens: im IRC hat niemand geantwortet
    - da phantom-proxy nicht geht (und 3 jahre alt ist... toll, dass es auf der offiziellen seite verlinkt wird), bin ch noch auf das [hier](https://www.npmjs.com/package/phantom#functionality-details) gestossen... scheint auch so zu gehen? [related stackoverflow](https://stackoverflow.com/questions/28571601/how-do-i-set-proxy-in-phantomjs). So, jetzt reichts aber wirklich. Tabs schliessen und bald geht's weiter.
- Typisch, ich weiss... aber:
  - https://stackoverflow.com/questions/26773767/purpose-of-installing-bootstrap-through-npm
  - https://docs.npmjs.com/misc/faq#should-i-check-my-node-modules-folder-into-git
So langsam kommt da was ins Rollen! Leider ist es schon spät und meine Finger tun weh => Pause.
Eine letzte Sache: ich wette, das was ich hier grad fabriziere, könnte man auch viel einfacher lösen. Mit nem angepassten php GET/POST request z.b. ABER dann müsste dieser für jede Klasse, die Kurse hat, angepasst werden. Und halt aus der HTML rausgelesen... Naja, es wäre auch eine Lösung. Vielleicht. Aber irgendwie nicht so cool wie mit einem headless webkit proxy(die phantomjs npm geschichte) checkboxes zu checken und den button zu clicken. x]
Ja.. schon absichtlich kompliziert. Egal. Macht Spaß.

---
**24.11.15**
- erstellen einer struktur der html-tabelle(n)
- auslesen des plans in json-objekte
- intensive Problemrecherche: wie navigiert man durch die Kursauswahl bei der Stundenplanabfrage?
  - ~~[AJAX / cross domain jsonp](https://stackoverflow.com/questions/15005500/loading-cross-domain-html-page-with-ajax/17299796#17299796)~~
  - Problem: [Same-origin policy](https://en.wikipedia.org/wiki/Same-origin_policy)
  - ~~[Window replace mit javascript](https://stackoverflow.com/questions/16959476/how-to-go-to-a-url-using-jquery)~~
  - ~~[Jquery click bzw check checkboxes](https://api.jquery.com/click/)~~
  - php fetch bzw cURL könnte gehen... aber das [hier](https://stackoverflow.com/questions/20554113/using-curl-on-a-website-with-javascript) liefert...
  - [PhantomJS](http://phantomjs.org/) sieht nach der passenden Lösung aus! ... a job for another day

---
**23.11.15**
- minimale Implementierung
- Mittels JQuery wird die Tabelle des Stundenplans ausgelesen, zunaechst nur der von der OG3
- Struktur wird nicht erkannt