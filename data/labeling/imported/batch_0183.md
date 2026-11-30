# Label-batch batch_0183

## Instructies
Je bent een marktonderzoeker voor een Nederlands e-commercemerk dat koperen inlegzolen gaat verkopen. Je codeert Reddit-threads over voeten, voetklachten, schoenen en inlegzolen volgens een vast codeboek.

Regels:
- Citaten (quotes.text) zijn ALTIJD letterlijk en exact uit de bron overgenomen, inclusief spelfouten. Nooit samenvatten, vertalen of verbeteren in dat veld. nl_meaning is een getrouwe vertaling, geen reclametekst.
- Codeer alleen wat er staat. Verzin geen beroep, diagnose of situatie die niet genoemd wordt; gebruik dan null of een lege lijst.
- Scheid eigen ervaring (first_hand=true) van advies uit de tweede hand, diagnoses door vreemden en reclame van fabrikanten.
- Neem ook tegengeluiden en negatieve ervaringen mee: wat NIET werkt is net zo waardevol als wat wel werkt.
- Noteer elke vermelding van koper, magneten, acupressuur of reflexologie, ook sceptische, in 'copper'.
- Een Reddit-reactie bewijst geen klinische werking. Zet claims_risk op 'medical' bij aandoeningen of behandelclaims, 'material' bij materiaalclaims (koper, antibacterieel, geur), anders 'comfort_only'.
- medical_red_flag bij diabetes, neuropathie, gevoelloosheid, branden/tintelen, infectie, (stress)fracturen of ernstige zwelling.
- marketing_insight_nl is een hypothese voor ons merk, geen feit; beloof daarin nooit genezing of pijnvermindering.
- Is de thread niet over voeten/schoeisel/zolen (bijv. een toevallige zoekmatch), zet relevant=false en houd de rest minimaal.

## Opdracht
Label elke thread hieronder volgens het schema `ThreadLabel` in `vocscraper/schema.py`.
Schrijf het resultaat naar `batch_0183.labels.json` in dezelfde map, als JSON-lijst:
`[{"post_id": "...", "label": {...ThreadLabel...}}, ...]`, één item per thread
(4 threads: 132i2uj, x73xr9, 1ubs0rt, c1tm40).
Importeer daarna met: `python -m vocscraper import-labels`

=== THREAD 132i2uj ===
SUBREDDIT: r/Austria
DATUM: 2023-04-29  SCORE: 128  REACTIES: 123
TITEL: Macheten-Mord in Wien: Opfer Hände und Füße abgehackt
POST (source_id=post):
[removed]

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[ji5mozn] (score 196, diepte 0) Also das ist schon eine massive Eskalation der Gewalt. Da hilft IMHO Rehabilitation auch nicht mehr weil derartige Menschen so unfassbar weit weg sind von allen gesellschaftlichen Normen, dass man nur mehr die Gesellschaft vor ihnen schützen kann.
[ji5n8o2] (score 66, diepte 0) Ich glaub da hilft nichtmal mehr ein Wertekurs….
[ji5o2bj] (score 63, diepte 0) Alle die dabei wahren Lebenslang.
[ji5nz03] (score 48, diepte 0) Das ist völlig normal, denn

1. Hat's das früher auch gegeben
2. Irgendwas mit Bierzelten und Dorffesten
3. diE sIcHeRsTe sTadT deR wElT


/s obviously

Ich wundere mich ehrlich gesagt ein wenig, dass dieser Gewaltausbruch im öffentlichen Raum nicht präsenter in den Medien ist.
[ji5k9kj] (score 41, diepte 2) Es ist nicht einfach organisierte Kriminalität, weil vor 15 Jahren hat in Österreich noch niemand Leute auf offener Straße mit Macheten zerstückelt. Das ist schon ein etwas neueres Phänomen.
[ji5rws6] (score 41, diepte 0) > Der Tatort in der Jägerstraße ist eher Terretorium tschetschenischer Gangs, an der Fluchtroute des 24-Jährigen – nämlich beim Donaukanal – verchecken (Nord-)Afrikaner und Afghanen allerlei illegale Substanzen.



Also wer sich imma noch über den Rechtsruck in ganz Europa wundert, is eh fernab jeglicher Realität.
[ji5pto6] (score 40, diepte 1) Bin mir nicht sicher ob es da um eine potentielle Schusswaffe geht. Das abhacken von händen und Füßen hat schon eine gewisse Symbolik so mein Eindruck, auch dass da 10 Leute involviert waren, wird wohl kein Mord aus dem Affekt gewesen sein.
[ji5r87j] (score 39, diepte 0) Ich bin mir sicher, alle Parteien werden konstruktiv darauf reagieren und Vorschläge bringen die tatsächlich Verbesserungen bringen könnten
[ji5ktz2] (score 37, diepte 1) Bericht lesen hilft: "Zeugen. Als das Rollkommando bemerkte, dass geschockte Augenzeugen den Notruf alarmierten, rannte die Bande davon. Trotz Rettungseinsatz in Minutenschnelle verstarb das Opfer noch im Krankenhaus. Bisher wurde nur einer der mutmaßlichen Täter, ein 24-jähriger Algerier, der bei der Flucht in den Donaukanal ins Wasser sprang und von den Beamten aus dem Wasser gefischt wurde, verhaftet. Er ist laut Polizei „nicht geständig“."
[ji5nqiv] (score 36, diepte 0) Klingt nach organisiertem Verbrechen. Kannst wenig dagegen machen außer permanent Personenkontrolle, aber dann schreien immer alle "Racial Profiling"...

Weniger Spezialisten aufnehmen = weniger Spezialfälle haben
[ji5kgh0] (score 32, diepte 3) This. Wir haben auch „Hauseigenes“ Gsindel in den Bundesländern und Wien, aber das zerhackt höchstens des Nachbarn Habe, aber nicht dessen Extremitäten…
[ji5nngv] (score 25, diepte 0) Bin schon gespannt, wann der erste hier "Ja, aber früher wars doch genauso schlimm" schreibt.
[ji5ku1b] (score 22, diepte 1) *”Als das Rollkommando bemerkte, dass geschockte Augenzeugen den Notruf alarmierten, rannte die Bande davon.”*

Wer lesen kann, ist klar im Vorteil.
[ji5oiq9] (score 22, diepte 0) Garnicht auszumalen was passieren würde wenn solch ein Individuum an eine Schusswaffe ( zb. durch Einbruch ) gelangen würde. Bei den ganzen Psychosen und Konsum von diversen Drogen, nur eine Frage der Zeit bis sich die Nacht vom 02.Nov 2020 so oder so ähnlich wiederholt.

Die meisten der Intensivtäter sind eigentlich Erkennungsdienstlich erfasst und den einzelnen Sektoren amtsbekannt, doch die Gesetzeslage und Justiz machen ein aktives und „nachhaltiges“ Lösen des „Problems“ zum bürokratischen Hütchenlauf.
[ji5sr92] (score 20, diepte 2) Nein. Solchen Leuten, dann auch noch durch Steuergelder finanzierte Hilfe zukommen lassen sehe ich nicht als akzeptable Konsequenz an.

Zurück ins Heimatland ist eine viel größere Strafe als lebenslanger Knast bei weichem Bett und drei Mahlzeiten am Tag. 

So jemand ist in unserer Gesellschaft nicht integrierbar. Einfach abschieben. So jemand sollte nie mehr eine europäische Grenze übertreten dürfen. DNA Proben, Fingerabdrücke etc nehmen und beim nächsten Grenzübertritt sofort ins nächste Flugzeug zurück ins Heimatland.
[ji5r9ca] (score 15, diepte 2) Es kommt immer drauf an, in welcher Bubble man sich bewegt.

In meiner Blase wurde NIE gerauft, kein einziger (enger) Freund von mir war von 1990 - 2020 in ir gendeiner Art und Weise in irgendeine körperliche Auseinandersetzung involviert.

Genauso weiss ich, dass in der gleichen Zeit in der näheren Umgebung gespritzt, und zugestochen wurde. Und brutal zugetreten.
[ji5r82t] (score 15, diepte 1) > nahen Osten

Schau mal, wo Algerien liegt...
[ji5l399] (score 14, diepte 1) Laut Artikel wurde die Polizei gerufen. Die sind halt nicht sofort da und BIS sie da waren wars vermutlich schon vorbei.
[ji5u2dw] (score 14, diepte 2) Ja, ich erfinde auch gern Strafen und reg mich dann drüber auf.
[ji5p6y2] (score 14, diepte 2) Bro… https://www.vienna.at/wilde-schieerei-in-wien-xvi/2510436/amp
[ji5ptv6] (score 14, diepte 1 OP) Also:

Das hier hat NICHTS mehr mit Links/Rechts zum tun.
Das geht uns ALLEN Wiener an egal welches Alter, Geschlecht und Background.

Das war leider kein Mord mehr sondern eine Hinrichtung auf offener Straße.

Wenn nicht irgendwas seitens der Gesellschaft oder der Politik gemacht wird werden wir uns auf sowas gewöhnen müssen.
[ji5s0dy] (score 14, diepte 1) Nein, was unsere gesellschaft fehlt san gscheide immigrationsgesetze.
[ji5qwc4] (score 14, diepte 0) Weit haben wir’s gebracht …
[ji5t4qh] (score 14, diepte 1) Hier, hast du fallen gelassen.../s
[ji5nomi] (score 13, diepte 0) wunderts wen dass das algerier waren?
[ji5odia] (score 13, diepte 1) Bissi hört selten was von denen, dachte die Franzosen haben da mehr Probleme.  Ändert jetzt nix an der Tat, das ist echt furchtbar und ein Level das ich so nicht kenne, bin 43 und das ist ..... ich habe keine Worte dafür was für ein Clusterfuck das ist. Sowas in Wien macht sehr betroffen und schockiert.
[ji5ui3s] (score 13, diepte 2) Ja kannst du dich denn nicht erinnern als schwarz-blau sämtliche Migrationsprobleme gelöst hat? Sogar die Balkanroute haben sie geschlossen. /s
[ji5k3x4] (score 11, diepte 1) Kulturelle Komponenten? Es ist einfach organisiertes Verbrechen. Was schwafelst du von Kultur? Danke für das Sprechen gegen die diskriminierende Verwendung von Worten und die Verallgemeinerung auf „Gsindl“.
[ji5tzxh] (score 11, diepte 3) Lässt sich halt schön sagen, da es aber kein Rückübernahmeabkommen mit Algerien gibt, ist die Causa damit aber auch schon wieder abgehakt.
[ji5r4bx] (score 11, diepte 1) Ich muss bei sowas immer an den Täter vom Brunnenmarkt denken, mehrfach vorbestraft, zigfach Tatverdächtiger, quasi täglicher Polizeikontakt aber einfach mangels Brutalität bis zum Mord nie von der Justiz ernst genommen...
[ji5p08f] (score 10, diepte 3) Na waren andere Mafias aus anderrn Gebieten, nach den Yugokriegen die serbische Mafia und flüchtige Kriegsverbrecher. Da waren es nicht Macheten sondern zu Tode prügeln und ganze Familien mit reinziehen. 
Klar sind das neue Entwicklungen und es pisst mich auch an. Aber dass es Kriminalität gibt und dass es die immer geben wird, das kann man nicht verhindern.
Was grenzdebil ist, dass ist unsere unfähige Regierung, die Immigration und Asyl für Stimmenfang missbraucht anstatt präventiv und organisiert mit den Problematiken umzugehen - egal ob im Kontext zu globaler Mobilität oder wenn es um die übliche Kriminalität geht wie das klassische i bring mei Frau um etc.
[ji5rqmo] (score 10, diepte 3) gibt ja genug länder die das praktizieren. wenn du denkst dass sowas einer gesellschaft gut tut kannst du ja in einem dieser länder leben
[ji5r7h9] (score 9, diepte 1) Seit wann ist Afrika der Nahe Osten?
[ji5ttw6] (score 9, diepte 1) Ja? Warum eigentlich?

Lösen rechte Parteien diese Probleme leicht? Glaubst du das wirklich? Ist das wirklich deine Realität?

Kannst du mir noch mehr Geschichten aus deiner Realität erzählen? Vielleicht was für Dinge rechte Parteien jemals gut gemacht haben?
[ji5lcju] (score 8, diepte 1) Versteh schon, du würdest vermutlich die machete schnappen und alle angreifer niederstrecken, dann gibts nen orden und dann bist aufgewacht….
[ji5oin4] (score 8, diepte 2) Mit nasser Hose aufgewacht oder im Spital mit Bauchschmerzen, von der Machete die er abbekommen hat?  ;) Alles Helden, gleichen Kasperl die was von "Polizei kann dich das Messer aus der Hand schießen" faseln.
[ji5mcxn] (score 8, diepte 1) Haben’s eh, aber die können sich ja auch nicht teleportieren
[ji5v021] (score 8, diepte 1) Ganz genau so is es. Der point of no return ist da schon lange erreicht
[ji5vl7h] (score 8, diepte 0) Wow, Erinnerungen aus Detroit, meiner Heimatstadt. Es macht mich traurig, dass das hier passiert. Meiner persönlichen Erfahrung nach müssen solche Situationen schnell und energisch angegangen werden und sich nicht jahrelang vor Gericht hinziehen. Schlimmer noch, sie können sich schnell zu einer Lawine auswachsen. Dann werden Bürger und Polizei frustriert und gehen sehr aggressiv und nicht immer gerecht vor. Ein nicht rechtzeitiger Umgang mit diesen Dingen führt auch zu perfekter Kritik von Parteien wie der FPÖ und sie kommen an die Macht, tun aber auch nichts, um die Probleme wirklich zu lösen, denn das ist nicht ihr Ziel, sondern sie wollen nur kritisieren und an der Macht bleiben wie alle Politiker bis auf ein SNAFU Situation kommt (Situation Normal, All Fucked Up!)

Wie schaut ein SNAFU Situation aus? 
Bald fühlen sich die Menschen nicht mehr sicher und beginnen, sich zu bewaffnen, und populistische politische Parteien beginnen, Gesetze zu ändern, die es "guten Menschen" erlauben, Waffen zu besitzen, und schließlich kommt es zu verrückten Waffengesetzen! Genau so haben sich die Dinge in den USA entwickelt, nicht über Nacht, sondern über Jahrzehnte, und das war auch nicht immer so. Es war ein giftiges Rezept aus unkontrollierter Kriminalität durch Banden, Fremdenfeindlichkeit, unterdrückten, ungebildeten Menschen ohne echte Chancen, einer gespaltenen Gesellschaft, die sich auf beiden Seiten nicht integrieren will, profitorientierten Nachrichtenmedien, opportunistischer populistischer Politik mit einem Profitmotiv der Waffenhersteller, die gerne Waffen verkaufen. Es ist ein kranker, verrückter Kreislauf. Während also die Leute hier die USA als einen verrückten, extremen Ort sehen (was sie jetzt sind, und die Polizei ist in einigen Fällen genauso schlimm wie die Kriminellen), ist der Roadmap, wie es dazu kam, ziemlich klar und eigentlich ziemlich einfach. 

Be better Austria!
[ji5rfv1] (score 7, diepte 2) Solche Personengruppen agieren erschreckenderweise teils ziemlich spontan und situationsbedingt. Bei dem Bericht ist natürlich davon auszugehen dass hier eine Vorgeschichte mit dem späteren Opfer bestand. Nichtsdestotrotz darf nicht außer acht gelassen werden dass solche Gruppen regelmäßig aufgegriffen werden und bei sich tödliche Hieb und Stichwaffen tragen.

Hinzukommt eine für unsere Breitengrade schier nie dagewesene niedrige Hemmschwelle der extremen Gewalt bis hin zu barbarischen Morddelikten.

Festzuhalten ist dass sich diese Personen in der Regel garnicht so frei innerhalb des Landes und teils innerhalb von größeren Städten bewegen können wie das Narrativ vermuten lassen würde.
Eine Person of Interest bewegt sich selten über einen längeren Zeitraum von Salzburg nach Wien ohne dass die DSN oder Behörden davon Wind bekommen. 

Dieser Umstand ist natürlich auch den dementsprechenden Personen bekannt, jucken tuts halt offensichtlich Niemanden oder es ist zumindest ein beiderseitiges „Gentlemans Agreement“ und man ist eben froh dass nichts gröberes passiert und nicht einer von denen einen auf Todesengel in der Innenstadt macht.
[ji5tu14] (score 7, diepte 1) Ob es jetzt die irische mafia, die tschetschen, biker, russen, afghanen oder sonst wer sind ist in dieser hinsicht halt egal - jeder einzelne solcher krimineller misstäter muss unverzögert dingfest und der eu verwiesen werden.
[ji5u5f4] (score 6, diepte 3) überleg dirs mal so: 
Der/Die Täter werden vermutlich nicht abgeschoben.(is halt so in Ö)
Was sollte man dann tun, um die Gesellschaft bestmöglich zu schützen? Richtig. Die Täter längstmöglich wegsperren und therapieren, um die Wahrscheinlichkeit, dass soetwas in Zukunft nocheinmal passiert, maximal zu vermindern.

Es geht nicht darum den Tätern gutes zu tun, oder Steuergeld zu "verschwenden", sondern die Gesellschaft zu schützen.
[ji5smpp] (score 6, diepte 4) Genau da hat man sich noch ganz gesittet umgebracht so wie es sich gehört
[ji5rnhh] (score 6, diepte 1) Das hier ist bandenkriminalität da wird auch unten den rechten nichts gemacht. Kannst ja mal fragen wie es in linz ist.
[ji5um36] (score 6, diepte 3) Ja ich erinnere mich. Verbrechen ist auf 0 gesunken!!
[ji5rxj4] (score 5, diepte 3) Was für eine dumme Meinung!
[ji5v1gq] (score 5, diepte 3) blöd, dass das nicht so einfach funktioniert, wie du es dir wünscht.
Weil ich zu faul bin nochmal zu schreiben kopier ichs:


überleg dirs mal so: 
Der/Die Täter werden vermutlich nicht abgeschoben.(is halt so in Ö)
Was sollte man dann tun, um die Gesellschaft bestmöglich zu schützen? Richtig. Die Täter längstmöglich wegsperren und therapieren, um die Wahrscheinlichkeit, dass soetwas in Zukunft nocheinmal passiert, maximal zu vermindern.

Es geht nicht darum den Tätern Gutes zu tun, oder Steuergeld zu "verschwenden", sondern die Gesellschaft zu schützen.
[ji5o7u6] (score 5, diepte 1) Ich war früher (vor ~20 Jahren) viel unterwegs. Und kein einziges Mal war irgendwo ein Messer im Spiel oder wurde auf am Boden liegende eingetreten. Grauft ja - aber mehr auch net. Ekelhaft die Entwicklung inkl. derer die das ganze mit so bullshit Sätzen relativieren
[ji5v0yi] (score 5, diepte 1) 1. Franz Jospeh I.
2. Weil die Todesstrafe nichts daran ändern wird dass so etwas nochmal passiert. Wenn es eine gäbe würden die Täter das erst recht machen.
Außerdem
[ji5n4ai] (score 4, diepte 2) Er redet von Polizei rufen, und nicht über das er die Täter Angreifen würde
[ji5sbj4] (score 4, diepte 4) Mein Onkel hat vor rund 30 Jahren in na Schlägerei ein Messer gezückt (und leider auch verwendet)
[ji5tjr1] (score 4, diepte 1) ja weil man normal meist von tschetschenen, afghanen oder marokkaner hört
[ji5t8zx] (score 4, diepte 2 OP) Eigentlich viel mehr..


Erstmal gescheite Immigrationsgesetze.

Eine Justiz die das auch durchzieht.

Und ein Umdenken unserer Gesellschaft.


Gesellschaftstechnisch schaut es nicht so aus als ob wir Herr unseren eigenen Landes sind.

Deswegen machen die auch das was die wollen.

Vegiss nicht:
Diese Menschen kommen aus einem Kulturkreis wo die Gesellschaftlichen Hierarchien nicht der “Staat” durch Regeln und Gesetze steuert.

Sondern die Gesellschaft selbst mit ihrer Verteilung von Macht und die Kraft des Stärkeren.
[ji5sy60] (score 4, diepte 2) Autochthone Gewalt ist ok, weil war schon immer so. got it.
[ji5toyc] (score 3, diepte 1) Wer kennt’s nicht, die rituelle Schlachtung von Menschen damals auf den dorffesten. Is nur nirgends gestanden weils halt kein Internet hab. Wer noch nie wen die Hand abgehackt hat werfe den ersten Stein.
[ji5vrp0] (score 3, diepte 1) Bei solchen Kommentaren wundern mich die FPÖ Zahlen wirklich nicht mehr...
[ji5tp4k] (score 3, diepte 0) Jo ich wohn dort mit direkten Blick drauf… war semi geil die Schreie.. haben aber erst hingeschaut als das Blaulicht so lange da war, war ja auch mitten in der Nacht.. dort zum wohnen ist… interessant.. ich ruf regelmäßig den Notruf weil sie sich unten gegenseitig halb umbringen
[ji5ui4z] (score 3, diepte 0) Abschieben.  Es braucht endlich neue Asylpolitik
[ji5yukr] (score 3, diepte 1) Danke dir für diesen Kommentar.

Gerade mit Detroit im Hintergrund glaube ich dir sofort, dass du hier Nuancen erkennst, die dringend besprochen gehören.

Ich würde mir so wünschen, dass wir einmal aus den Fehlern anderer lernen, anstatt sie allen nachzumachen...
[ji5nsxu] (score 2, diepte 3) Wurde ja gemacht….
[ji5tby6] (score 2, diepte 3) > Der Maßnahmenvollzug (offiziell Mit Freiheitsentziehung verbundene vorbeugende Maßnahmen) bezeichnet in Österreich und Liechtenstein mehrere vorbeugende, freiheitsentziehende Maßnahmen zur Unterbringung von gefährlichen Verbrechern sowie Tätern, die aufgrund mangelnder Schuldfähigkeit nicht verurteilt werden können.

Bin ich froh, dass unsere Justiz sich damit beschäftigt und nicht irgendwelche Hobbyinternetpsychologen und - jusler
[ji5u12f] (score 2, diepte 3) Was ist dann dein großartiger Vorschlag?
[ji5yv5u] (score 2, diepte 5) Österreich hat kein Rückübernahmeabkommen mit Algerien, also scheidet die Option schon mal aus? Gibts eine Alternativlösung?
[ji5va6y] (score 2, diepte 5) Bin deiner Meinung. Das "Ist halt in ö so" sollte basically deine Aussage machen. 
War schlecht formuliert, weil ich den Text kurz halten wollte.
[jibgnf7] (score 2, diepte 6) Sry, das hab ich falsch verstanden
[ji5vioy] (score 2, diepte 2) Bitte erleuchte uns. Ins Heimatland abschieben mit dem wir in dem einen Fall, wo einer der Tatverdächtigen schon gefasst wurde, nicht mal ein Auslieferungsabkommen haben?
[ji5tt7o] (score 2, diepte 1) Und die Rechten, die in Österreich momentan regieren, seit 1986 durchgehend zumindest in der Regierung sitzen, und seit 2000 das Innenministerium ohne Unterbrechung besetzen tun was?  
Die meisten linken Politiker verurteilen solche Taten genauso wie die Rechten und der Rest von ihnen weiß genauso wie du/Sie das Mitleidsbekundungen nur wenig bringen
Denkst du ein paar Zeilen eines linken Politikers in der Kronen Zeitung würden wundersamerweise alle Kriminellen zu Guten Menschen bekehren?
[ji5uz61] (score 2, diepte 1) Dann musst du dein Verständnis von "verteidigen" überdenken. Nur weil die Rechten sich gern zu jedem einzelnen Kriminalfall äußern und Zeter Mordio schreien ist das noch keine gute Politik. Und wie die anderen Kommentare bereits sagen, was haben die Rechten denn bisher großartiges gemacht, was solche Taten verhindern würde? Groß das Maul aufgerissen aber das ist dann auch schon das Ende ihrer Leistung.
[ji644mg] (score 2, diepte 1) Nenn ma mal bitte die Innenminister der letzten Jahre. Und deren Parteien. Schauma uns mal die bösen linken an, die daran Schuld san
[ji5s1yv] (score 2, diepte 2) Hä? Genau das hab ich doch geschrieben…
[ji5sxda] (score 2, diepte 2) Und was sind deiner Meinung nach gscheide Immigrationsgesetze?
[ji63wlw] (score 2, diepte 1) Aye, stimm dir zu. Is genauso wie bei den Femizidmeldungen. Um die Opfer scheren sich die dann kaum, nur um ihren politischen Müll abzuladen sans da.
[ji5sxih] (score 2, diepte 0) Des klingt fast wie die Bestrafungen von entkommen sklaven ausm 18. Jh.
:/
Sehr unlustig
[ji5ir8y] (score 1, diepte 2) darüber entscheide ich selbst, danke für den Tipp
[ji5u15m] (score 1, diepte 1) Danke SPÖ ÖVP von damals….
[ji5vm7f] (score 1, diepte 5) Nein, der ist nicht auf freiem Fuß? Das einzige was mit ihm passiert ist, ist, dass man ihn vom Maßnahmenvollzug in den normalen Vollzug gelassen hat wo er nun die Möglichkeit (aber nur die Möglichkeit) einer bedingten Entlassung hat. Meines Wissens ist derartiges aber bisher nicht passiert, er sitzt also nach wie vor.
[ji5xsse] (score 1, diepte 5) das ist doch mein punkt, solche länder sind alle scheisse. nur scheiss länder praktizieren hinrichtungen, weils barbarisch und scheisse ist. 

ich stimme dir zu, man muss drüber reden wie man gewalttaten reduzieren kann, aber es ist doch bewiesen dass hinrichtungen nicht abschrecken, sonst hätten solche länder ja eine geringere rate an gewalttaten - so ists aber nicht
[ji5ypv6] (score 1, diepte 4) Abschieben. Einzige Lösung.
[ji6hh9v] (score 1, diepte 6) Als EU Algerien zu einem Abkommen zwingen. 

Alternativ wie gesagt, Gefängnisse die möglichst wenig kosten wo die Leute wie bei den amis halt einfach nur schlafen können und essen bekommen, nicht wie im Hotel.
(38 reacties met lagere score weggelaten)

=== THREAD x73xr9 ===
SUBREDDIT: r/Austria
DATUM: 2022-09-06  SCORE: 0  REACTIES: 84
TITEL: 90€ Reinigungsgebühr angedroht für das ⬇️ aber Hauptsache keine Maske und nackte Füße überall dranreiben ist ok. ÖBB Logik 🙄
POST (source_id=post):
(geen tekst)

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[inabsrz] (score 58, diepte 0) Finde ich gut! Ich will weder Schuhe noch nackte Füße auf den Sitzen. Ich finde sie sollen die Strafen konsequenter eintreiben. Auch fürs laut sein im Ruheabteil ist eine Strafe vorgesehen, habe aber noch nie mitgekriegt, dass diese verlangt wird.
[inacge8] (score 39, diepte 0) Whataboutism. Alle genannten vergehen gehören sich nicht, aber du wurdest erwischt.
[inac39c] (score 27, diepte 0) 😱Wiederholungstäter auch noch!
[inad0up] (score 24, diepte 2) Wer fett ist, der sitzt a auf dem silbernen ding. Ich weiß das, weil i bin fett.
[inamsi6] (score 22, diepte 0) Und deine Logik is besser? Die anderen sind deppat deswegen darf i a?
[inacyao] (score 18, diepte 0) Gib de schleidan owe!
[inafhm9] (score 17, diepte 0) 1. Des is koa Fuasablage
2. Nockat oder ned, Straßenschmutz is jo trotzdem drauf oder bist zum Zug gschwebt?
3. Mit draufsitzen hod des nix zum toa, des is a Bereich, wo's ned unwahrscheinlich is, dass jemand higreift.
4. Froh sei das'd ned zoin host miassn, stott selbstgerecht ummadummosern.

\*smh\*
[inaxhag] (score 13, diepte 2) Konsistent deppat, stimmt.
[inak9oi] (score 9, diepte 2) du versuchst dein Fehlverhalten mit dem von andern zu rechtfertigen und fühlst dich sogar noch ungerecht behandelt ...

ich verrate dir was, die ÖBB hat mehr als 1 Schaffner, mindestens 2 ;)
[inae0vo] (score 8, diepte 0) Leute, die ihre Füße in den Öffis und im Flugzeug nicht am Boden lassen können, haben die Kontrolle über ihr Leben verloren.
[inaxw9d] (score 8, diepte 0) Du opfer lol
[inalluy] (score 7, diepte 2) Und danach setzt sich jemand im Rock oder kurzer Hose hin und darf sich über alles freuen, was deine Füße dort hinterlassen. Danke!
[inajzgp] (score 7, diepte 0) nimm die scheiss Füße von der Sitzbank!

absolut verdient OP! ich hoffe du musstest zahlen!

wieder die typische "aber die andern!" Mentalität, wenn andere 50 zu schnell fahren sollt es erlaubt sein dass man selbst 20 zu schnell fährt ...
[inayx4c] (score 7, diepte 0) Haxn owa du grippepsü sunst hau i da a watschn owe dasd speibst wia da maikäfa wauns blitzt :P
[inc6fnz] (score 7, diepte 0) Das hab ich das letzte mal als jugendlicher gemacht...Keine sorge da wächst man raus
[inbjrt6] (score 6, diepte 4) Bin dabei du depade sau
[inac192] (score 6, diepte 0) Giesswein und alle anderen Schuhe gehören da ja auch nicht hin.
[inbdytz] (score 5, diepte 1) Nackte Füße san ma vollkommen egal, mit denen rennt mal hoffentlich nicht jeder in der Kacke rum. Schuhe stören mich weit mehr.
[inaf7u3] (score 5, diepte 0) die logik dahinter:

mit schuhen schmierst den straßendreck in den polster.

barfuß/mit socken eben ned.

&#x200B;

Verhindert somit die vermutzung der kleidung.

&#x200B;

find ich ok.
[inambhw] (score 4, diepte 0) Na endlich ein Schaffner der das abmahnt! Ich wünsch mir, er hätt dich blechen lassen. 
Die anderen Verhalten sind auch nicht ok - aber warum macht das deinen Blödsinn besser?
[ind3enk] (score 4, diepte 0) Völlig zu Recht. Deine Schuhe haben da nichts verloren, egal wieviel Du jammerst über andere.
[inbkgxe] (score 3, diepte 6) Guad und jetzt hoids maul
[inbe8oh] (score 3, diepte 4) > Damit rechtfertige ich nicht mein Verhalten, ich mag nur die Inkonsistenz nicht.

Machst im gesamten Thread. Ich beschwer mich nicht, ich hab Popcorn.
[inalx7y] (score 3, diepte 1) ohne schuhe schmierst deinen zechenranz und deinen fußpilz in den polster. und wennst so wie am foto dasitzt schmierst den "straßendreck" maximal auf das metallteil zwischen die polster was deine kleidung ungefähr so sehr verschmutzt wie der straßendreck am boden zwischen den sitzen.
[incm54a] (score 3, diepte 2) Kolt da dein fuaspülz, oder besser geh zum Arzt deswegen. I tua meine frisch gwoschanen Socken weiter auf n Sitz. Sig do nit so vül untaschied zur frischn Hosn.
[inc4crw] (score 3, diepte 2) oida du bist afoch eine blunzn... gib deine scheiss haxn ned dorthin wo andere sitzn - ganz einfach. egal was andere machen oder was ungestraft durchgeht....
[inapyw3] (score 3, diepte 0) angedroht, so what?

wenn mir da wer a Rechnung stellen will dann will ich den Schaden gut dokumentiert haben (vorher/nachher) damit ich zahl und dann is die Geschichte schon gegessen ausser du hast wirklich Dreck am Schuh.
[inb64sk] (score 3, diepte 0) Wenn deine Mutter das wüsste, würde sie dich sicher nochmal richtig erziehen.
[inbjulx] (score 2, diepte 4) Scheißegal, dreck is dreck
[inah4cp] (score 2, diepte 1) Oida wonn i a zweng so ana Schießerei wo's zoin muss dann feids schon weit
[inaeb68] (score 2, diepte 1) Und halt jetzt des Beweisfoto auf reddit.
[inamf5p] (score 2, diepte 1) Kein Problem 🙂 Wennst kein Ticket hast, wird dir ja auch der Ausweis abverlangt - bzw. wenn du ihn nicht zeigst die Polizei zur Identitätsfeststellung herbeigezogen
[inagg1c] (score 2, diepte 1 OP) Würde mich lieber auf die Straße setzen als auf fremde nackte Füße 😂
[inax6tj] (score 2, diepte 1 OP) Ja verstehs echt nicht. Außerdem sitzt da eh niemand? Und wenn die Leute der Fußschweiß anderer am SITZ nicht stört, warum dann ein bisschen Staub neben dem Sitz? Macht Null Sinn für mich.
[inawfef] (score 2, diepte 1 OP) Kein Dreck am Schuhe, nur Machtausübung mMn. Wenns Leute, die sich die Schuhe ausziehen und ihre Füße überall dranreiben gleich behandeln würden, fänd ichs ja auch nicht so lächerlich...
[inawzhw] (score 2, diepte 0) und die gschroppn die was ihre dreckadn beck voigas aufn sitz ham san a ok😬
[inf2z46] (score 2, diepte 2) es war nicht von deiner Mama die Rede.
[inbey1n] (score 2, diepte 0) Naja, auf die nackerten Füß wird wird sich kaum Hundekot udgl. finden.
[inf57vk] (score 2, diepte 0) Auf einen Zug/Ubahn/Bussitz gehört gar nix ausser vielleicht dein (bekleideter) oasch. Sich darüber auch noch aufzuregen, zeigt was für ein asoziales Wesen du bist.
[inf9lne] (score 2, diepte 0) Wonn i ma de Kommentare durchlese glaube daß es alle retarded satz 😅
[inh66af] (score 2, diepte 2) Komplett
[inh6f0j] (score 2, diepte 3 OP) Naja, die feinen Herrschaft können nicht riskieren, dass potentiell ein bisschen Straßenstaub auf die Seite ihrer Hose gelangt. Verständlich 🙃.
[inalkys] (score 1, diepte 3) die reinigung vom silbernen ding besteht aus einmal drüberwischen. die reinigung vom stoff besteht aus a bissl mehr.  
  
und hier gehts schließlich um angedrohte "reinigungskosten" und nicht um "strafe für fehlverhalten"
[inbr9pk] (score 1, diepte 5) jo, trotzdem sind "reinigungskosten" nicht der preis für die dreckmenge sondern für den aufwand der reinigung.
[ind7bza] (score 1, diepte 1) Die Ruheabteile sind meist ruhiger, aber meine Erfahrung ist, dass z.B. Mutter mit Baby da drinnen ist. Kann ich irgendwo nachvollziehen, dass das Kind auch schlafen kann, aber wenn es nicht schläft und vor dir schreit, dann kann ich mich gar nicht mehr konzentrieren und bin auch noch gepisst für das Geld von der Reservierung...
Aus irgrndeinen Grund kann ich mich mit Ohropax neben saufensen Jugendlichen besser konzentrieren als mit schreiendem Baby, liegt wohl an der Evolution, weil babys hilfsbedürftig sind :-(
[inalqo0] (score 1, diepte 2) kein datum, keine uhrzeit, kein hinweis auf die verbindung, kein hinweis auf die person außer "dunkle hose und graue sportschuhe"... also ja, klassisches "beweisfoto"
[inaknjh] (score 1, diepte 1) vermutlich auf die gleiche Weiße wie sie fürs Schwarzfahren abkassieren, absolut legitim
[inakygv] (score 1, diepte 2) Nur weils ein Vergleich ist...hinket der hier nicht mal ansatzweise, da ein Ticketkauf durch besagtes Ticket bewiesen werden kann.
[inadciw] (score 1, diepte 2) Kein giesswein? Sind es Joseph Seibel?
[inerk05] (score 1, diepte 2) Tja du kannst nicht dein ganzes Leben ohne Konsequenzen haben. Wahrscheinlich siehst du gut aus und hast nie Becken müssen. Und dann regst du dich noch auf. Entitlement much
[incsx9d] (score 1, diepte 3) wennst davon ausgehst, dass der durchschnittsfahrgast durchn dreck gewatschelt is um bis zum zug zu kommen, dann kannst auch davon ausgehen, dass er auf die zechn gschwitzt hat solang er ned mit jesuspatscherl unterwegs war.
[inf5bwx] (score 1, diepte 1) Wenns nicht dreckig is, störts dich sicher nicht auf der Stelle ein Butterbrot zu schmieren, oder? 🙂
[inf9ch6] (score 1, diepte 2) Wöcha Mensch würd  se dot a Butterbrot schmieren?
[infa9wk] (score 1, diepte 3) Naja, du sagst es is nicht dreckig?
[infafxt] (score 1, diepte 4) Jo oba du schmiast da jo a koa Butterbrot am Fußboden?
[infcc6d] (score 1, diepte 5) Also setzt du den fussboden mit dem gleich? Ergo is es dreckig.
[infcopa] (score 1, diepte 6) Mei Boden dahoam ist ned dreckig, oba i bin ned so bled das I ma do a Brot herricht
[ind3rd0] (score 1, diepte 1) Chantal hat grade einen Kunden ... ka Zeit ! :)
[infu9ya] (score 1, diepte 2) Stets zu diensten
[inetiod] (score 1, diepte 0) Deine sch*** Schuhe gehören einfach nicht auf die Sitze. Haben dir das deine Eltern nicht beigebracht?
[inf45jw] (score 1, diepte 0) "Mochst des daham a?"
[inh5eqb] (score 1, diepte 1 OP) Schon überraschend aggressiv die Reaktionen hier, oder? 😂
[inhobbu] (score 1, diepte 4) Als nächstes woins a Nu essen und trinken in Zug und do kanntens jo a Nu patzen 😬
[ouwgct1] (score 1, diepte 0) sexy Bein, und der Schuh.
[inabucm] (score 0, diepte 0) Wie will er die verhängen und auch dazu zwingen? Ich mein vor Gericht wird Wort gegen Wort sein.
[inf03r9] (score 0, diepte 3 OP) ✌️
[inah0ud] (score 0, diepte 0) Boa jo i dua do a gern meine Füße hi (mit Schuhe). Es wird weder wo's dreckig oder stört wenn oba de Schaffner glauben anscheinend das i durchn Misthaufen gelaufen bin.
[inakevj] (score 0, diepte 2) >Und im Titel steht ja ganz klar, dass ich nicht zahlen musste

dann war dass ja wohl eine Ermahnung ....
[infnlim] (score 0, diepte 3) Gähn.
[inbxjqn] (score 0, diepte 0) O neim keine Maske :(
[incay4g] (score 0, diepte 1 OP) Danke für diesen herablassenden Beitrag.
[inbench] (score -1, diepte 5 OP) Freut mich dass ich dich bespaßen kann 😂
[inac3ab] (score -1, diepte 1 OP) Nackte Füße auch nicht, hab noch nie erlebt dass da jemand ermahnt wurde. Und es sind keine Giesswein^^.
[inalvxg] (score -1, diepte 3) Und danach setzt sich noch jemand im Rock oder kurzer Hose hin. Dann hast das gleiche Problem, nur kommt der Schweiß vom "Vorsitzer" nicht von den Füßen sondern von den Beinen. Auch nicht besser oder? Wennst mit sowas ein Problem hast, darfst halt nicht mit Rock oder kurzer Hose Zug fahren.
[inak6qi] (score -2, diepte 1 OP) Wenn ich einmal eine Ermahnung mitbekommen hätte gegen die nackte Füße überall dranreiber, dann würde ich mich nicht beschweren. Zahle auch gerne Strafzettel wenn ich zu schnell fahre. Bissi aggressiv unterwegs heute, gel?

Und im Titel steht ja ganz klar, dass ich nicht zahlen musste...sinnerfassend lesen ist ein Skill, den man sich aneignen sollte.
[inbjuyh] (score -3, diepte 5) Leiwand du orschgeign
[inazhaz] (score -8, diepte 3 OP) Hab nie behauptet dass etwas anderes mein Ziel wäre.
[inawzwn] (score -10, diepte 3 OP) Ich pendle fast jeden Tag mit dem Zug und hab viele Schaffner gesehen, also deine Logik erschließt sich mir nicht ganz...ich hoffe ich erlebs zumindest einmal, dass jemand vom Schaffner gebeten wird seine nackten Füße aus dem Gang zu geben oder nicht über den Tisch hängen zu lassen, mal sehen.

Und ja, finds mies wenn ein Verhalten ermahnt wird und ein anderes, ähnliches Verhalten (mMn viel widerlicher, weil ich lieber auf der Straße als auf fremden Fußschweiß sitzen würde) nicht. Damit rechtfertige ich nicht mein Verhalten, ich mag nur die Inkonsistenz nicht. Eine Rechtfertigung wäre sowas wie "Da sitzt ja eh niemand".
[inagizz] (score -10, diepte 1) Ok ...

Also wenn i am Abend gemütlich mitm zug heim fahre und sonst fast keiner im Zug ist, dann zieh ich halt meine Schuhe aus und machs mir gemütlich, des juckt keinen.

Hat nichts mit Kontrolle über das Leben zu tun. Der Kontext machts aus.
[inav375] (score -11, diepte 3) Daun nimm endlich ab du blade sau
(3 reacties met lagere score weggelaten)

=== THREAD 1ubs0rt ===
SUBREDDIT: r/Austria
DATUM: 2026-06-21  SCORE: 52  REACTIES: 74
TITEL: Nackte Füße am Nebensitz??
POST (source_id=post):
Oida warum müssen Leute im Zug immer ihre verschwitzten Füße auf dem Neben oder gegenüberliegenden Sitz ablegen. Vor allem bei 34 grad Außentemperatur wo dann die ganze Umgebung schön nach Schweiß Füßen stinkt. Ist das normal???

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[osyc0y9] (score 46, diepte 0) Weil keiner die Eier hat, etwas zu sagen. Glaubst alle folgen der Vernunft, wenn sich keiner dafür einsetzt, dass sie eingehalten wird.
[osyfztt] (score 42, diepte 0) Anschauen und mit leicht wirrem Blick bedanken. Dann detailreich Fußfetischismus vortäuschen(„Ich mag Füße… sogar sehr… ihre sind sehr anregend…“), bis betroffene Person irritiert den Platz wechselt.
[osybwli] (score 37, diepte 0) Zu viele Leute sind einfach asoziale Arschlöcher. Gerade komplett vollen Zug genommen, obwohl überall die Leute am Gang stehen müssen fast alle mühsamst gebeten werden doch den Nebensitz frei zu machen. Fast alle stellen extra die Tasche hin, wer keine hat setzt sich auf den sitz am Gang. Manche weigern sich sogar auf Nachfrage...

Wird wirklich Zeit da mal saftige Strafen einzuführen langsam.
[osz43gc] (score 17, diepte 1) Ich weiß nicht ob sexuelle Belästigung jetzt der way to go ist
[oszdzuj] (score 17, diepte 0) Asoziales Verhalten hat leider viel zu selten Konsequenzen.
[osyyu7s] (score 16, diepte 0) Mir würds ja grausen, meine nackten Füße auf einem Sitz zu geben, wo schon hunderte hineingepforzt haben.
[osygz5p] (score 14, diepte 1) Ich würde dich dann einfach meine Füße massieren lassen.
[osypys4] (score 13, diepte 2) ![gif](giphy|3bfkeDXJSC5bIQiaUU)
[osypx37] (score 12, diepte 1) Bitte lass deine Füße ob mit oder ohne Schuh weg vom Sitz. Glaubst irgendwer hat Lust auf deine Kasler?
[ot029dy] (score 11, diepte 1) Naja, ich habs schon oft genug erlebt, dass man was gesagt hat, und dann kam nur eine patzige Antwort, als ob man selbst der Trottel wäre.
[osyur9u] (score 10, diepte 3 OP) Nie im leben sind deine Füße sauber und geruchsfrei bei über 30 grad Außentemperatur wenn du sie nicht direkt vorm zugefahren wäscht. Man riecht sich selbst halt leider nicht.
[osz6nw9] (score 10, diepte 0) Es ist einfach widerlich. Und jeder der hier kommentiert das er oder sie das macht: Lass deine ekelhaften Füße am Boden. Niemand will deine Füße sehen und riechen.
[ot031e9] (score 9, diepte 2) Du!
[oszqq9b] (score 8, diepte 1) mach ich mit meinem Arsch auch so, sonst sammelt sich zu viel Arschwasser in den Haaren. daher lass ich ihn zum Trocknen immer an die frische luft, gespreizt selbstverständlich.
[ot08ymf] (score 7, diepte 1) Einfach wieder das Recht des stärkeren einführen, dann ist das ganz einfach.

*Herst Deppata, nimm die Taschn weg,* dann brackst ihm ein zwei und gut is - wenn er sich wehrt, müssts es halt austragen.

/s
[osywk80] (score 7, diepte 1) Hatte mal nen Kollegen, der das gemacht hat.  
Glücklicherweise hat der nicht lange gehalten. Unter anderem, allerdings nicht nur, wegen sowas.

Der war allgemein nicht sonderlich nett zu anderen. 😞
[osz5esh] (score 6, diepte 5) Wenn du den ganzen Tag von Erdbeerduft umgeben bist, bemerkst du den Duft nach einer gewissen Zeit nicht mehr auch wenn du dir die Erdbeeren direkt in die Nase stopfst.

Ein bisschen übertrieben gesagt aber ich glaube man versteht den Punkt.
[oszqw12] (score 5, diepte 5) > Wenn du meinst.

das hat wenig mit einer Meinung zu tun
[ot06rso] (score 5, diepte 3) Tiefer gehts nimmer, oder?
Ich tu das keinem anderen an, durfte aber erst letzte Woche 45 Minuten den Mief fremder Füße einatmen.
[osyswhq] (score 5, diepte 1) ![gif](giphy|LPOZYZ1YnjAxMeXhyN)
[ot2ffo4] (score 5, diepte 1) ![gif](giphy|26xByFvrI1MQvtlDO)
[ot07mx3] (score 3, diepte 1) Oida, hawara...

Geh horstl, do host an zehna.hoi ma 4 bia bitte
[ot091xa] (score 3, diepte 9) Soll ich auf die Straße gehen und mich vom auto nieder fahren lassen weil der gesamte Gehsteig nass is über 30 meter? Oder soll ich drüber fliegen?
[ot0ieti] (score 3, diepte 7) Provozier wen anderen. Ab auf die Block-Liste.
[osz5ubv] (score 3, diepte 0) und sind leider auch nie hübsche mädls die das machen wo ichs noch akzeptieren würde ;)
[ot0otss] (score 3, diepte 0) mir grad auch passiert, sitz in der westbahn first class (!) dachte da sitzen sicher nur gstopfte. aber die haben anscheinend genauso keinen anstand wenn nicht weniger, komplett barfuß auf den gegenüberliegenden sitz ausgebreitet. ekelhaft
[osybeq1] (score 2, diepte 0) Ranzig. Finde das mit socken allerdings sogar noch mehr fåult
[ot4ny33] (score 2, diepte 2) Siehe weiter oben. Wennst was sagst, dann werden die Leute ungut.
[ot086wm] (score 2, diepte 5) Mmmh lecker dann vllt Spritzwasser oder spritzurin weil irgendwo n hund hingepisst hat und man durch watschelt nur um dann alles am sitz zu verteilen. GEIL
[ot08psb] (score 2, diepte 7) Klar sieht man auch durchaus wenn die Gertrud wieder Wasser aufn Gehsteig kippt um die hundepisse weg zu schwämmen, danach is natürlich das Wasser dort destilliert
[ot097e2] (score 2, diepte 10) Ja aber wieso nimmst du an, dass der gehsteig bei mir nass ist irgendwo ?
[ot09i6p] (score 2, diepte 11) Weil die Gertrud unter anderem Wasser auskippt oder jemand sich ne glas Scherbe eingetreten hat und jemand das blut weg waschen wollte, weil hunde hingepisst haben. Suchs dir aus und gehs mal realistisch durch
[ot09oy7] (score 2, diepte 12) All das ist mir vollkommen fremd und ich bin mir ehrlich gesagt nicht mehr sicher, ob du mich hier nicht einfach nur trollst
[ot0ah27] (score 2, diepte 14) Kommt in den 300-400m die ich zum bahnhof brauch nie vor.. ob du es glaubst oder nicht.. und ja in hundepisse steige ich nicht rein.. auch nicht wenn ich schuhe an hab.. eklig einfach
[osyspdf] (score 2, diepte 1) Doch. Tun sie.
[ot7h28v] (score 2, diepte 1) Vor allem wenn die einzige Reaktion ein Reddit Post ist, anstatt die Person anzusprechen.
[otbelk8] (score 2, diepte 1) Das wird durch die Gesetze gefördert. Gesetze dienen den Herrschenden, um dem Pöbel die "Gewalt" abzunehmen, so sind sie jederzeit geschützt. Asoziale haben dadurch natürlich Vorteile, die können machen was sie wollen, solange sie nicht physischen Schaden hinterlassen.
[ot0rlud] (score 2, diepte 0) Immer noch besser als mit Schuhen
[ot4o54n] (score 2, diepte 1) Beides beschissen.
[ot36nei] (score 2, diepte 0) Zugfahren ist sowieso immer ekelhaft. Einfach nicht drüber nachdenken und zuhause sofort umziehen oder in ein fass mit bleiche steigen
[ot08tw0] (score 1, diepte 8) Nochmal wieso steigst du da rein?
[ot0a6qc] (score 1, diepte 13) Na das muss ja echt ne geile gegend sein wenn niemals n hund irgendwo hin pisst oder n Mensch, nie jemand auch nur nen tropfen Wasser vergiest um den Gehsteig zu reinigen so dass der nie nass sein kann
[ot0bub5] (score 1, diepte 15) Also dass noch nicht mal die 48er mit Wasser durch fährt glaub ich dir halt wirklich nicht. Du steigst wesentlich öfter in hundepisse als du glaubst. Dementsprechend seien haxxn auf den Sitz legen is halt day wahre eklige. Niemand steigt mit Absicht in hundepisse, ka warum du davon ausgehst. Selbst kinder verstehen dass es einfach unhygienisch und ekelhaft is wenn man die Füße auf den Sitz packt. Aber ist deine Sache ob du dich weiterhin mit dem Verständnis und Aufnahmefähigkeit eines Säuglings präsentieren willst
[ot0c8cw] (score 1, diepte 16) Als ich noch im 9ten gewohnt hab habens jeden abend die Straße gewaschen.. ich hab die 48er im 12. das seit 3 Jahren nicht mehr machen sehn.. ich wünschte sie täten es machen.. und wieso sagst du weiterhin, dass ich meine füße auf den sitz gebe wenn ich dir schon geschrieben habe das nicht zu machen..
[ot4ovpi] (score 1, diepte 16) Vergiss es. Der provoziert einfach nur gerne mit persönlichen Angriffen.
[ot4nawz] (score 1, diepte 6) Es ging aber um meine Hände, der Wichtikus kommt ja mit persönlichen Angriffen. Und die sind nicht mit Stoff bedeckt, sondern maximal mit Desinfekti.
[ot5ymj9] (score 1, diepte 8) Und weiter? Glaubst ich reinige meine Hände nach den Haltestangen, weil ich die Drecksgriffel anderer so hygienisch finde? Was ist jetzt der Sinn deiner Aussage?
[ot27zy7] (score 1, diepte 1) Damn New social anxiety unlocked....  XD
[ot4ofrl] (score 1, diepte 1) Ich finde alle Füße eklig.
[ot5k4gl] (score 1, diepte 2) Gut, so ist das eben bei jedem unterschiedlich. Zwar ist es recht gut erforscht, dass Podophilie bei Männern irgendwo 3-4x so häufig vorkommt als bei Frauen, aber weshalb das so ist, ist wohl noch offen. (Wobei um die Wirkung schön präsentierter Füße doch jeder weiß… Riemchensandalen natürlich nicht rein zufällig so viel zeigen, wie sie es nun einmal tun.)
[ot4pzno] (score 1, diepte 2) Da sowieso aber so egoistisch wie alles mit dem Turbokapitalismus wird muss man nehmen was man kriegt
[ot2dmbm] (score 1, diepte 0) Frag wie die Erfahrungen mit fußpilz so sind
[ot4nyh2] (score 1, diepte 0) Weil Leit grindig san und si einen Dreck scheren.
[ot08fsf] (score 0, diepte 6) Macht man um hunde urin nicht einen bogen als normaler mensch? Du steigst da rein? Was bitte geht mit dir ab?
[ot0aywx] (score 0, diepte 5) Meine Hände schwitzen nicht btw desinfiziere ich diese, wenn ich in Öffis unterwegs bin.
Und am Fußbett fängt es wohl zum Müffeln an. Wie gesagt, hab es erst wieder erleben müssen.

Und du fühlst dich offenbar doch betroffen, sonst würdest nicht krampfhaft versuchen mich zu beleidigen.

Abgesehen davon klebt der ganze aufgewirbelte Straßendreck dann eben an den Füßen selbst statt an den Schuhen. Machts nicht besser.

Wieso kann man seine Flossen nicht einfach dort lassen, wo sie hingehören? Nämlich auf dem Boden.
[ot2q6pe] (score 0, diepte 7) Nicht alle sind gleich. Manche Leute schwitzen mehr oder gar nicht. Manche Leute Schaffens auch nicht bei der Hitze in der Früh zu duschen und haben demnach noch den ganzen Schweiß von der Nacht. Manche Leute sind einfach ungepflegt/grindig..
Schön dass es bei dir klappt aber von der Allgemeinheit sollte man nicht davon ausgehen.
[ot2g1lo] (score 0, diepte 5) Hände stinken sehr wohl, wenn mit Stoff bedeckt und ständig am Schwitze. Weiß jeder, der mal einen Gips hatte oder eine Handschiene, die bis zur Handfläche reicht.
[ot5qn3v] (score 0, diepte 7) Der kleinliche Hick-Hack ist mir sowas von egal. 
War rein faktische Aussage: Schwitzende Hände, genauso wie Füße, den ganzen Tag von Stoff umhüllt etc. beginnen genauso zu stinken.
[oszxr95] (score 0, diepte 2) Das ist grauslich. Hatte einmal einen Mitspieler, wenn der sich in der Garderobe ausgezogen hat, dann mussten wir uns alle mit Axe einsprühen, sonst haben wir es nicht ausgehalten. Er hat uns dann alle mti Fußpilz angesteckt. Aber zum Glück spielt er jetzt bei der Konkurrenz.
[ot0bsvw] (score 0, diepte 0) Gut, kommt wie immer drauf an. Wenn's schöne Füße sind...  
(Zeigt auch: des einen Freud, des anderen Leid.)
[ot042y0] (score -1, diepte 4) Wenn ich flip flops an hab wie sollen die Füße da schwitzen und/oder geruch entwickeln? Da schwitzen meine hände ja mehr
[ot07rzq] (score -1, diepte 4) Stinken deine hände auch weil die schwitzen ja… Wenn ich flip flops an hab schwitzen meine Füße genau gar nicht.. was soll da stinken?
[ot0b9fg] (score -1, diepte 6) Ich gebe sie ja nicht auf den sitz sie stinken bloß nicht.. das war alles.. und wenn deine stinken dann liegt es halt an deinen füßen.. und kannst du bitte zeigen wo ich dich beleidigt haben soll?
[ot2qki8] (score -1, diepte 8) Ja und man kann nicht einfach pauschal sagen Füße stinken grundsätzlich.. das sind einfach Menschen die immer die gleichen vollgeschwitzten schuhe tragen statt mehrere zu haben und die vollgeschwitzten zu waschen.. dann gehens davon aus, dass jeder stinkende füße hat.. und ich stell meine Füße nichtmal auf den Sitzplatz wie das manche hier annehmen.. ich sag nur Füße müssen nicht stinken
[osyfi1j] (score -2, diepte 0) Also bei r/whitetoedgodesses könnt ma no drüber reden. 

Ok I bin schon still..
[oszq5bf] (score -2, diepte 1) FBI hier ist er
[oszi9js] (score -2, diepte 0) Beschwere sich bei denen die für den Klimawandel verantwortlich sind.
[osy9svs] (score -3, diepte 0) Suche einen Mann aus Österreich
[osyn0pk] (score -3, diepte 0) > und dann auch noch OHNE SOCKEN. Vor allem bei 34 grad Außentemperatur 

Wieso zieht man bei 34° Socken an?

Wenn die Leute Klapperl anhaben stinken doch die Füße nicht. Hab das auch schon öfter gesehen, wär mir noch nie eingefallen mich darüber aufzuregen
[ot03fes] (score -3, diepte 2) Deine vielleicht
[osziijl] (score -7, diepte 1) Wer soll das durchsetzen?
[osyz0sv] (score -7, diepte 4) Wenn du meinst. Ich bin grundsätzlich sehr sauber und rieche es sofort, wenn ich oder irgendwas stinkt. Dann mache ich es aber auch nicht.
[osyrlb9] (score -7, diepte 0) Ja, mache ich immer so. Ansonsten stinkt es, wenn ich nachhause komme. Ziehe meine Schuhe immer aus, wenn ich kann. Im Kino, im Büro, im Zug, in der Straßenbahn, im Bus, überall halt.
[osytu4d] (score -10, diepte 2) Meine Füße sind gewaschen und ich sehe auf längeren Zugfahrten darin kein Problem, wenn der Platz es erlaubt. Mit Schuhen ist es natürlich nicht in Ordnung. Und nein, ich halte sie auch nicht anderen Leuten ins Gesicht.
Für mich war das bis jetzt auch ganz normal das so zu machen und ob jetzt ein Gesäß oder ein Fuß jeweils mehr oder weniger bedeckt den Sitz berühren, ist meiner Meinung nach auch schon egal.
[osyig0n] (score -12, diepte 0) Ich ziehe meine Schuhe aus, damit ich meine Füße ablegen kann. Ich wurde bisher deswegen auch noch nie angeredet. Hingegen habe ich schon oft erlebt, dass Leute, die mit Schuhen ihre Füße am Sitz ablegen, zu Recht zurechtgewiesen wurden.

=== THREAD c1tm40 ===
SUBREDDIT: r/Costco
DATUM: 2019-06-17  SCORE: 214  REACTIES: 56
TITEL: Costco Etiquette “DON’T:” It’s bad enough putting your feet up on the furniture, but taking your shoes off too? Nobody wants to see or smell that.
POST (source_id=post):
(geen tekst)

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[erfnuve] (score 77, diepte 0) Some people have absolutely no class.
[erfy1tu] (score 64, diepte 0) They must be Sam’s Club members.
[erg0hal] (score 40, diepte 0) Why do people take their shoes off in public? I see this on public transportation all the time.
[ergbe8o] (score 31, diepte 1) Was at a Pottery Barn outlet in Alameda CA about a month ago.  A whole lot of mom’s use it as a roughhouse daycare for all the rowdy uncontrolled kids.  Even though they have a beautiful bathroom in the warehouse with a baby pullout I saw a mom change her 3 or 4 year old’s diaper on a $2k (markdown price) chaise lounge.  

It’s more than a lack of class, it’s an entire uneducated culture.  People have to have some money on that island but in general it’s more kid friendly with an unusually awesome school system for residents only.

I’ve never seen behavior like that at Costco.
[erfz9fz] (score 30, diepte 1) Clearly not executive level members
[erg6hd9] (score 28, diepte 1) At work I have my own cubicle. No-one shares it with me. When I sit for a prolonged period, I will take my shoes off. I always wear clean socks and my feet don't smell (because I take my shoes off). When I walk away from my cubicle, my shoes go back on. 

I feel that is reasonable.
[ergd4cm] (score 22, diepte 1) Thats like skipping the line and ordering a water at the end of the bar at starbucks. Baristas will want to kill you.
[erg6w6a] (score 19, diepte 2) That's not public though, right? I mean, slipping your shoes off at a desk is completely different from popping them off and putting your feet on the train seat next to you, or walking around the office barefoot.
[erg19eo] (score 16, diepte 2) Probably snuck in through the food court.
[ergb2t0] (score 16, diepte 2) That's not true at all....there is no re-entering of anything. Once it is rung up at the front register it is accounted for in the food court. But no, you can't just butt in line because you paid up front..the cashier still need to verify the receipt. The only exception to this are pizzas that are already paid for and are just being picked up.
[erfne3n] (score 14, diepte 0) Gross.
[erg6xll] (score 12, diepte 3) Probably had a $10 gift card.
[ergqfpu] (score 9, diepte 2) Exactly what I was thinking. Sam's/Walmart customers discovering Costco.
[erg9gl2] (score 8, diepte 1) I think the problem is that, while your idea is efficient, the food court is not set up to operate like that. The chicken bake needs to be given an order number, which the front end register won’t do. So even though you paid for the bake, they’d have to actually enter it at one of their registers, which is why you had to get in line.
[ergcgyw] (score 8, diepte 3) Hmm, one of my Costco's has an order pick-up line for this exact reason.
[ergvz4b] (score 8, diepte 1) Yes you are an asshole.  wait in line.
[ergagk5] (score 8, diepte 0) r/trashy
[ergs1km] (score 6, diepte 2) I've been executive since my first year.  I find myself returning carts to prevent them from damaging vehicles and picking up trash in the parking lot -- but! -- I also find myself grousing about disliking humanity and it being a generally bad idea.
[ergkfso] (score 5, diepte 0) That's the kind of behavior that gets you sent to the bad place.
[erfz1r9] (score 4, diepte 1) Well, they are also Costco members then too.
[erg76bx] (score 3, diepte 2) I agree.
[ergbd19] (score 3, diepte 3) I don't work for Costco, but my guess is this is a lingering issue from when the food courts only allowed cash.  Purchasing at the checkout allowed card purchases for food, but still had to be rung up in the food court to account for inventory/etc.
[ergfegq] (score 3, diepte 5) Ah, at the SF location when I order at the cash register, you just walk right up to the order pick-up window, they look at the receipt and give you your order. Avoids the long line entirely. I haven't been back in a few months and used the pickup computers yet though, so not sure if it changed.
[eriarbm] (score 3, diepte 0) This is not limited to Costco etiquette. This is a life etiquette don’t.
[erhcok2] (score 2, diepte 3) The outlet had kids walking on the fabric covered furniture and jumping on the furniture.  Shoe marks on all the fabric.  The one diaper changing I saw in the couple times I visited was on a very expensive fabric covered piece of furniture.  All items they were trying to sell.  While I only visited a couple times I saw the same levels of out of control children.   There is a difference between the possibility of waste fluid leaking directly onto stainable items up for sale than merely on counters that are part of the stores architecture not for sale in a store that doesn’t supply a changing table.

I was not drumming out public diaper changing.  I was drumming out the tasteless destruction of merchandise by people who didn’t look like they were there to buy the items being soiled.

Please have a wonderful day.
[erp569h] (score 2, diepte 3) Need a job?
[erh75vb] (score 2, diepte 2) At least you wear socks. People walk around my office from their desk to the copy room in their bare feet.
[erg9v9o] (score 2, diepte 2) This makes a ton of sense but why then do they allow me to purchase a bake at the register? I will only use the register to buy when the line is super short but sometimes it's short when I finish checking out but long thereafter. It's hard to time it out.
[ergewbq] (score 2, diepte 4) The order pickup computers send the order right into the food Court. In most warehouses, the front end registers and the printer in the food court (if there is one at all) don't interact. I used to work in the food court and we had an order printer, but it was never utilized or connected to anything and was later removed.
[ergs6fu] (score 2, diepte 3) Weird.  I can buy something from my cashier at my Costco, and when I present it at the food court counter, they just grab it and hand it to me if they have it ready.  No line, no waiting.
[ergv5um] (score 2, diepte 2) Never seen that done before...
[erge1qo] (score 2, diepte 1) At my warehouse, that cashier ringing you up for the chicken bake would get a write-up, they don't like people selling food court items anywhere but the food court (exception for whole pizzas). As far as waiting in line, id say just use the pizza pick up window not the main lines. The issue might be getting other people upset if they see you getting your food before them.
[ergee5d] (score 2, diepte 0) JFC 🤦🏻‍♂️
[erh0e6z] (score 2, diepte 0) I would’ve loved to see the reaction if someone just straight up told them to get their bare feet off the table, call them trashy to their face.
[erh7jg7] (score 2, diepte 0) Last time I was at Costco this family was sitting at a dining table(in the furniture section) eating one of the takeaway pizzas. There were many wtf faces looking at them.
[erhbxct] (score 2, diepte 0) Tell me about it. Some chick put her shoes up on the seat on the train today just now. Bleh.
[ergxp4k] (score 1, diepte 1) Check out the "trending" photo's on Twitter / Instagram of those on a flight where those exposed toes and heels appear beside your seat while the owner naps.
[erpd1mr] (score 1, diepte 4) I have a job.  I guess it's just a (former) Boy Scout thing.

Also, someone screwed up my car and left the scene, and I don't want it to happen to others.
[erg6zh1] (score 1, diepte 3) I feel like I don't. I just think taking your shoes off isn't always bad even when people are around.
[erh221r] (score 1, diepte 4) At least you put your shoes back on when you leave your cube. We’ve had a few in my office that would just wander around the department with a blanket wrapped around them and no shoes. Thankfully there were clothes under the blanket (it gets cold in here often).... but a blanket and bare feet... ugh!! Thankfully I left that department five years ago and never have to venture back that way or I’d probably throat punch someone.
[erhrkf7] (score 1, diepte 3) K
[erhrmir] (score 1, diepte 3) I was refferring to the skipping line thing. Not the foot on chair thing.
[erhao1f] (score 1, diepte 1) Surprised they would allow that at the front end register for you to just place an order for a completely separate department. I can't imagine if people just start placing long food court order while trying to check out their loaded Costco cart full of items I would actually get annoyed it's bad enough only buying an item or two and waiting behind someone with loads of items then they place a food order lol.
[erhd47f] (score 1, diepte 2) I don't think they would let someone order a large order. I usually get a hot dog, or a chicken bake, or a berry smoothie for the kid or something. One item. They keep a sheet with all the food court item numbers next to their printer and pull it out and ring up the item. I bring the receipt up to the food court and then they cross the item off the receipt and give me the food item.

I've never had a problem with it until the other day.
[ern5vts] (score 1, diepte 1) I don't think you are wrong. If they allow you to order food at a register, why would they make you wait in 2 lines? 

&#x200B;

My store allows us to purchase items at the register and pick them up at the "pizza pickup" area. This is the exact reason I order at the register so I can skip people fumbling around with their purses and wallets and only puts 1 transaction on my card instead of 2.

&#x200B;

If your costco truly cared about customer experience they would figure this out. Not hard.
[ergsikn] (score 1, diepte 0) In contrast to this, I was a new customer near the front of a very long line in the holiday season, and another cashier told my cashier that she had a nose hanger (big chunk of snot coming out of her nose).  My cashier blew her nose into her hands, vigourously rubbed them together, and rang up my items.

I sanitized them one-by-one when I got home, and have zealously avoided her ever since.  Last week when I was at the food coop near where I live, the cashier needed to sneeze, and excused himself, stepped off the line with a tissue, sneezed into it, disposed of the tissue, came back, sanitized his hands, and rang me up.  Why wouldn't Costco have people like this?
[erh1u5d] (score 1, diepte 0) Some people do.  They shouldn't but they do.
[erh8g1a] (score 1, diepte 0) are those purple crocs on the person to the left of the bare feet?
[erkgihw] (score 1, diepte 0) I take my shoes off while sitting on the furniture in Costco. I do it to try on shoes that I want to buy. I wear socks and I don't put my feet on the furniture. I try to be shoeless for as little time as possible. I have weird feet and I try many more shoes than I buy because of this.
[erg6qxk] (score 0, diepte 2) I feel like you look for assurance.
[erg2kbv] (score 0, diepte 0) Pigs
[erg81ng] (score 0, diepte 0) Costco etiquette question. I ask my cashier to ring me up a chicken bake. The line at the food court is maybe 10 people deep but they are short staffed so things are moving slow. I walk up, wait for someone to catch my gaze, and proffer my receipt while requesting a chicken bake. I'm told to move to the back of the line. The window is full of chicken bakes. All that needs to be done is to grab my bake, and slide it to me across the counter. I'm told no go, get to the back of the line.

Am I the asshole? Should I not ask my cashier to ring items for me? I get ordering something like an acai bowl that requires several steps. But a chicken bake? That is already done? 

I've been in restaurants for decades. I've only been out of restaurants for a year. If customers could prepay for an item I can deliver in 2 seconds it makes my life easier. But I was given the impression I was wrong. I was somehow cheating the system. What say you, Costco food court employees?
[ergp93o] (score -2, diepte 0) I see no problem with it all all, none.  I would rather have bare feet on tables, cushions etc than filthy shoes.
[ergv4h8] (score -3, diepte 2) Not the same thing...
[erhat69] (score -5, diepte 2) Our Pottery Barn doesn’t have a changing table in the bathroom but they have a HUGE counter section, we specifically avoid the mall bathrooms with changing tables to change our 15 month old in the pottery barn bathroom instead. It’s always cleaner, and easier to lay him out on. 

We are guilty of changing him either on a fast food table bench (no one else around), on a bench in Marshall’s or the fitting room benches but we ALWAYS check for changing stations first and do that when they have no suitable location. And when he was younger we were able to change him in the cart at locations without changing stations.
[erg7yfd] (score -9, diepte 0) Pot calling the non-cart-returning-prick kettle black, no?

