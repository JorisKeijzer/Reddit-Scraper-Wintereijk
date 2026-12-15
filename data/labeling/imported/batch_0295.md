# Label-batch batch_0295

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
Schrijf het resultaat naar `batch_0295.labels.json` in dezelfde map, als JSON-lijst:
`[{"post_id": "...", "label": {...ThreadLabel...}}, ...]`, één item per thread
(4 threads: 1cwaw5f, 1yc7wac, 1je0ahu, 1c44ghs).
Importeer daarna met: `python -m vocscraper import-labels`

=== THREAD 1cwaw5f ===
SUBREDDIT: r/de
DATUM: 2024-05-20  SCORE: 3  REACTIES: 41
TITEL: Orthopädische Einlagen gegen Knick-Senkfuß online bestellen? 
POST (source_id=post):
Guten Morgen zusammen!

Kurz zur Vorgeschichte (wer kein Bock aufs Lesen hat, springt zum TL:DR): Ich habe seit Monaten beidseitig Schmerzen im Bereich der Achillessehne. Insbesondere morgens nach dem Aufstehen und Abends sind die Schmerzen am stärksten, tagsüber werden sie in der Regel besser. So wirklich schlimm oder einschränkend waren die Schmerzen nicht und ich hab's auf mangelnde Bewegung, falsche Belastung, Gewichtszunahme und einfach meine Lebensumstände geschoben.

Seit zwei Wochen haben die Schmerzen allerdings deutlich zugenommen und gerade nach dem Aufstehen laufe ich, als wäre ich 80+ Jahre alt. Auch nach kleineren Strecken zu Fuß (Einkaufen, zur Arbeit usw.) habe ich inzwischen starke Beschwerden. Nachdem Plan A "einfach aussitzen" nicht geklappt hat, habe ich mich gestern zu Plan B "ärztliche Hilfe in Anspruch nehmen" entschieden und werde morgen beim Orthopäden meines Vertrauens um einen Termin bitte.

Als vorbildlicher Internetnutzer habe ich meine Beschwerden natürlich gegoogelt und zu meiner Verwunderung festgestellt, dass ich offenbar kein Ebola-Aids habe. Dafür spricht aber alles für eine Fußfehlstellung bzw. einen Knick-Senkfuß. Die Symptome passen fast perfekt: Ferse knickt nach innen, Innenknöchel steht hervor, die vermeintlichen Schmerzen in der Achillessehne habe ihren Ursprung in der Tibialis-posterior-Sehne usw.

(TL:DR) Langer Rede kurzer Sinn: Ich mache morgen einen Termin beim Arzt aus, gehe davon aus, dass ein Knick-Senkfuß diagnostiziert wird und mir Einlagen verschrieben werden. Problem: Ich bin in zwei Wochen für ca. 5 Tage auf einer Veranstaltung, auf der ich relativ viel stehen und laufen muss. Bis dahin werde ich wahrscheinlich nicht mal einen Termin beim Orthopäden wahrgenommen haben, geschweige denn Einlagen bekommen haben.

Meine Frage: Macht es Sinn, mir auf eigene Faust online Einlagen zu bestellen und diese für die nächsten Wochen als Übergang zu nutzen, um zumindest mal die Schmerzen zu lindern? Oder ist das Schund und ggf. sogar kontraproduktiv? Als Beispiel für Einlagen sei folgender Link genannt: [klick](https://www.einlagen-shop.com/Fussprobleme/Der-Knick-Senkfuss/).

Besten  Dank und noch einen schönen Feiertag!

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[l4uwaga] (score 21, diepte 0) Ich hab auch einen knick senk fuß und bekomme seit nun mehr als 15 Jahren Einlagen.
Zunächst kannst du dir die auch beim Hausarzt verschreiben lassen, musst also nicht extra zum Facharzt. 
Die Einlagen werden nach Maß angefertigt. Mein Sanitärshaus/Sportorthophäde (keinen Ahnung wie hier die offizielle Bezeichnung ist) hat einen Scanner auf den man sich drauf stellt und nach meist 2 Wochen kann ich die Einlagen dann abholen. 

Was dort wo ich die Einlagen bekomme auch möglich ist: man geht erst den Scan machen und die schreiben eine Empfehlung für den Arzt. Dann können die mit den Einlagen schonmal anfangen und du bringst das Rezept dann bei der Abholung.

Die Einlagen kosten als gesetzlich versicherte einen eigenanteil. Ich hab in den Jahren auch mal 'günstigere' ausprobiert, die zb keine Scanner hatten sondern nur abdrücken gemacht haben aber dort waren die Einlagen schlechter und das bezahlt man dann mit Schmerzen.


Ich glaube nicht dass normale Einlagen auf Dauer das richtige sind aber als Notlösung kann es bestimmt helfen einen Puffer im Schuh zu haben.
[l4uwdc9] (score 9, diepte 0) Erfahrungsgemäß müssen die schon an den eigenen Fuß angepasst sein, um Wirkung zu zeigen. 

Du darfst außerdem nicht unterschätzen, dass sich der Körper, also Gelenke, Sehnen, Bänder und auch Muskeln an die neue Fußstellung gewöhnen müssen. Das heißt du trägst sie eigentlich nicht direkt von Anfang an dauerhaft, da du sonst ebenfalls Schmerzen, Muskelkater usw. verursachen kannst. Die Muskeln werden teilweise ganz anders belastet, was schnell zu Krämpfen führen kann. Gerade wenn du viel stehst, wird es sehr schnell unangenehm. 

Kurzfristig bringt es also wenig und wenn du dich dann zwei mal umgewöhnen musst in kurzer Zeit, ist es auch kein Spaß. 

Schau mal nach einem Betrieb für Orthopädie Technik, der selbst den Fuß ausmisst, da bekommst du ggf. eher einen Termin und die können im Zweifel auch schon anfangen die Einlagen herzustellen, bevor du ein Rezept hast oder dir eine Rezeptempfehlung mitgeben. 

In meinem Fall hatte der auch mehr Erfahrung als der Orthopäde, einfach weil er es jeden Tag macht.
[l4uy68q] (score 5, diepte 1) Das kann man auch bei den gängigsten Sneakern und Sportschuhen.
Ich hab früher mit 18 selbst Vans getragen und kann allen mit fußproblemen nur raten auf eine gute Sohle bei den Schuhen zu achten. Kommt natürlich drauf an wie viel man geht.
[l4v01wk] (score 5, diepte 0) Wenn du ganz dringend was brauchst vor deinem Arzttermin: Schau mal, ob du in der Nähe ein Geschäft für Berufsbekleidung oder Sicherheitsschuhe findest. Die Hersteller haben oft nicht verschreibungspflichtige Einlagen in verschiedenen Ausprägungen in Verbindung mit ergonomischen Schuhen und können dich noch dazu ganz gut beraten.

Vielleicht gibt es auch einen Steitz-Secura, Elten oder Uvex-Partner in der Nähe.

Wenn du beruflich irgendwas machst, das nicht 9to5-Schreibtischarbeit ist, könntest du noch über deinen Arbeitgeber Schuhe mit Einlegesohlen gestellt bekommen. Hier gilt nach [https://publikationen.dguv.de/regelwerk/dguv-regeln/961/benutzung-von-fuss-und-knieschutz:](https://publikationen.dguv.de/regelwerk/dguv-regeln/961/benutzung-von-fuss-und-knieschutz:)

>Die Kosten werden von den Trägern der beruflichen Rehabilitation und Teilhabe behinderter Menschen am Arbeitsleben, nämlich den Trägern der gesetzlichen Unfallversicherung, den Trägern der gesetzlichen Rentenversicherung, der Bundesagentur für Arbeit, den Trägern der Kriegsopferversorgung und Kriegsopferfürsorge, den Integrationsämtern – in ihrer Eigenschaft als Träger der begleitenden Hilfe im Arbeitsleben nach dem Schwerbehindertenrecht – sowie von den Trägern der Sozialhilfe übernommen.
[l4v32cm] (score 4, diepte 1) "spielt es keine Rolle, woher die Einlagen kommen. 


[...] 


Die Einlagen aus dem Sanitätshaus, die ich auf Rezept bekommen hatte, waren absoluter Müll"


Also spielt es doch eine Rolle? 


Meine - wahrscheinlich höchst subjektive Erfahrung: Große Sanitätshauskette Müll, kleine Klitsche mit Orthopädie-Schuhtechnik Meisterin top.
[l4v5xup] (score 4, diepte 2) Ich arbeite in einem sanitätshaus mit schuhtechnik und man braucht keinen Termin um die Füße auszumessen. 
Das ist Alltag und dauert nicht lange. 
An deiner Stelle würde ich mir einfach einen schuhtechniker in der nähe raussuchen und einfach hingehen. Einlagen anzufertigen dauert in der Regel eine Woche.
[l4vlmlp] (score 4, diepte 1) Physio und Muskelaufbau schön und gut, aber wenn man ne angeborene sehr ausgeprägte Fußfehlstellung hat kommt man um Einlagen nicht drum rum. Bin jahrelang mit Schmerzen rum gerannt und seit ich Einlagen aus dem Sanitätshaus trage bin ich komplett schmerzfrei. Kommt natürlich auf das persönliche Problem an.
[l4vq9e9] (score 4, diepte 2) Probleme durch angeborene Fußdeformitäten entwickeln sich schon in der Jugend. Entweder muss also schon eine Vorgeschichte bestehen oder man bekommt sie durch verschiedene Ursachen. Solange dahinter keine kindliche Fußdeformität oder Unfall besteht, ist es bei Menschen im Arbeitsalter reversibel.
Einlage würde ich nur für die Übergangszeit empfehlen bis die Muskulatur stark genug ist die Aufgabe komplett zu übernehmen.
[l4uw2yn] (score 3, diepte 0) Wenn wirklich ein Knick-Senkfuss diagnostiziert wird, spielt es keine Rolle, woher die Einlagen kommen. Ich selbst benutze die Greenfeet Thin. Der Kram mit dem Abdruck des Fußes ist nur Show. Die Einlagen aus dem Sanitätshaus, die ich auf Rezept  bekommen hatte, waren absoluter Müll.

Kleiner Tipp für alle, die Probleme haben, Schuhe für Einlagen zu finden: man kann aus den normalen Vans (ich trage Old Skool) die Einlage rausreissen, die ist nur lose geklebt. Dann hat man viel Raum für orthopädische Einlagen und sieht von außen nix.
[l4uyy7p] (score 3, diepte 3) Ich trag meistens Adidas, Nike, New Balance oder OnCloud. Hatte da noch nie Probleme meine orthopädischen Einlagen rein zu tun. Man nimmt die dünne Einlage vorher raus. Ich trag dann mit Einlagen aber auch eine halbe Schuhgröße größer und dann passt alles
[l4v2idz] (score 3, diepte 1 OP) Das mit dem Hausarzt ist ne wichtige Info, danke dir!
[l4vu398] (score 3, diepte 3) Is cool, dass man im Internet immer liest, man kann sich mit Übungen die Einlagen sparen, man von Seiten der Ärzten aber immer nur Rezept für Einlagen bekommt. Zu Physio und Übungen hat er gemeint bringt bei mir nichts (obs so ist wer weiß!). Aber ich sags wies is solange ich mit Einlagen gut fahre und 1x im Jahr eine Zuzahlung leiste seh ich auch ehrlich gesagt keinen Grund privat Physio zu bezahlen.
[l4v06d3] (score 2, diepte 5) Die Schuhe sind nicht zu groß, sondern brauchen den extra Raum wegen der Einlage. Aber ich spreche hier von alltäglichen Schuhen. Spezielle Anforderungen ausgenommen.
[l4v8n63] (score 2, diepte 2) Meine Recherche zu dem Thema ist schon ziemlich lange her. Damals bin ich drauf gestoßen, dass der Trittschaum häufig nur zum bestimmen der Größe genutzt wird und dann ein Rohling von der Stange zugeschnitten wird, fertig. Das wird nicht immer so sein, bei den billigen denk ich aber schon.

Das hat sich dann mit meinen Erfahrungen gedeckt, dass die Greenfeet Thin sehr gut für mich funktionieren. Ich musste irgendwann auf das hohe Fussgewölbe umstellen aber hab seit dem keine Beschwerden mehr. Ich hatte Knieprobleme.
[l4wa2w7] (score 2, diepte 3) Kannst du einen Richtwert geben, was normale vermessene Einlagen als Selbstzahler kosten? 

Ich habe hier echt viel Vergnügen einen Orthopäden zu finden, aber meine aktuellen Einlagen sind einfach... gar.
[l4v2dgx] (score 2, diepte 1 OP) Danke dir und keine Sorge, du desillusionierst mich nicht. Mir ist gestern noch mal deutlich geworden, wie stark die Beschwerden teilweise sind und dass ne professionelle Abklärung unbedingt nötig ist. Wenn's dann tatsächlich Monate dauert, dann ist das eben so. Mir wäre es nur lieb, ne kurzfristige Lösung zu finden, die nicht aus 2x täglich Ibus besteht :D
[l4wb1pq] (score 2, diepte 4) > Is cool, dass man im Internet immer liest, man kann sich mit Übungen die Einlagen sparen, man von Seiten der Ärzten aber immer nur Rezept für Einlagen bekommt. 

Laut Internet kann ich mir auch meine Fehlsichtigkeit abtrainieren wenn ich nur stark genug von Big Brillenglas wegkommen will.

Ganz im Ernst, wenn das so ginge würde niemand mehr eine Brille tragen. Und da gebe ich lieber alle drei Jahre 700 Euro (ouch) für eine perfekte Brille aus als ein Jahr ohne Brille zu trainieren aber nicht auf die Straße zu können. Ü
[l4uylu4] (score 1, diepte 2) In den meisten Sportschuhen sind entweder keine Einlagen drin, oder die sind total dünn, dass trotzdem nicht genug Raum für eine dicke orthopädische Einlage entsteht. Seit Jahren probier ich immer wieder rum.
[l4v0b6s] (score 1, diepte 6) Zu groß im Sinne von zu lang.
[l4v0l6t] (score 1, diepte 7) Nein. Aber keine Ahnung wie es dir verständlich machen soll.
[l4wai6o] (score 1, diepte 5) > Ich klettere seit 15 Jahren und dadurch entwickelt man schnell eine Aversion gegen zuviel Luft vorm Fuß, die dort nicht hingehört.

Warum kletterst du dann mit Straßenschuhen??

Wenn du das nicht tust - dann gehört "die Luft vorm Fuß" da hin. Wenn sie nicht da ist sind die Schuhe zu klein (anders als Kletterschuhe).
[l4wdi2v] (score 1, diepte 6) Ich klettere natürlich nicht mehr Straßenschuhen. Da ich es aber durch die Kletterschuhe gewöhnt bin, dass die Schuhe spack sitzen, stört mich inzwischen der "Daumen Luft" vor dem großen Zeh. Ähnliches hab ich schon von vielen Kletterern gehört.
[l4v358c] (score 1, diepte 1 OP) Woher weißt du, dass das nur Show ist und keine Maßanfertigung nötig ist? Deckt sich zumindest nicht mit dem, was ich hier ansonsten lesen. 

Mit deinem Edit bestätigst du allerdings genau meine Sorge. Ergibt zwar alles Sinn, was ich mir so angelesen und anhand meiner Beschwerden zusammengereimt habe, aber ist halt trotzdem nur ne Vermutung. Danke dir!
[l4v2kza] (score 1, diepte 1 OP) Klingt nachvollziehbar und sinnvoll, was du sagst. Danke dir!
[l4x3l1q] (score 1, diepte 4) Kommt natürlich auf die Einlagen an, aber zwischen 100 und 140 € dürften die im Schnitt liegen. 

Hängt natürlich auch vom schuhtechniker ab. 

Allerdings bezahlen die meisten Krankenkassen ja 2 paar im Kalenderjahr.
[l4uy0fs] (score 1, diepte 0) diese Art Schmerz hatte ich auch. 

Orthopäde ist ein MUSS, es kann nämlich auch eine Entzündung sein ... so war es bei mir.

erstmal Entzündung weg, dann Physio

der ganz "Spaß" dauert übrigens Monate - sorry für die Desillusionierung.

Wenn es jetzt sehr akkut ist, dann würde ich eher ein Tape nehmen oder einen Stützstrumpf, dann ist der Fuß zumindest stabil

und bei vielem Stehen sind Massage oder Stützstrümpfe sowieso empfehlenswert. Gibts im Kaufhaus und kostet nicht die Welt
[l4vpkp5] (score 1, diepte 2) Kann ich als Physio nur bestätigen. Je nach Ursprung der Fuß-Fehlstellung kann man das alles auch weg trainieren und dir soweit beibringen, dass du bei erneuter Problematik nicht Mal eine erneute Therapie brauchst.
Würde auch nochmal plädieren Einlagen im Sanihaus zu machen und diese dir dann mithilfe von der Physio abzutrainieren. Je nach dem wie alt du bist, ist das komplett heilbar
[l4uy4wo] (score 1, diepte 0) Bestell dir welche bei sooley.de - alles ohne Termin und sowas.
[l4v3huc] (score 1, diepte 1 OP) Schaue ich mir mal an. Vielen Dank!
[l4v2r4j] (score 1, diepte 1 OP) Leider ein klassischer 9to5-Schreibtischjob, aber dennoch vielen Dank! Ich werde mir zumindest demnächst einen höhenverstellbaren Schreibtisch anschaffen, damit ich nicht nur sitze. Aber das nur am Rande :D
[l4wkqpp] (score 1, diepte 4) Dann würde ich beim Arzt Mal anfragen. 1 mal im Jahr Einlagen verschreiben schont das Kontingent mehr als 2-3 Rezepte Physiotherapie
[l4wlv8y] (score 1, diepte 4) Ein guter Orthopäde verschreibt dir keine Einlagen oder ist auf Nachfrage ehrlich. Wenn die Symptombehebung für dich funktioniert ist ja super, ist nur wie gesagt keine Ursachenbehebung und mehr oder weniger ohne Wirksamkeitsnachweis. Aber es gehen auch nicht wenige Menschen zum Osteopathen.
[l4wemln] (score 1, diepte 0) Mein Tipp: Spiraldynamik. Sehr effektive Form der Physio, gerade für Fußprobleme. Aufwendiger als Einlagen, aber nachhaltiger. Check mal die Bücher aus dem Trias-Verlag von Christian Larsen, es gibt auch Videos. Da kannst du mal reinspüren, ob das was für dich sein könnte.
[l4wfwbg] (score 1, diepte 0) Ich habe da auch gerade Probleme, was mega hilft, ist einen Eiswürfel für jeden Fuß auf der Stelle der Sehne an Knöchel innen und dem Schienbein wo der Muskel lang geht zum schmelzen zu bringen, das lindert die Schmerzen und erhöht die Durchblutung (Haut wird rot). Ist keine langfristige Lösung aber hilft mit den Beschwerden.
[l4xv2oh] (score 1, diepte 2) Das liest man immer wieder, aber schnelles, starkes kühlen erhöht auch die Durchblutung, mach mal ein paar Schneebälle mit der Hand, danach wird sie rot und warm. Deshalb Eiswürfel.
[l4wuwsb] (score 1, diepte 0) such auch mal nach Fußtraining bei youtube. Eine gute Muskulatur in den Füßen kann gegen Schmerzen helfen. Und da du die Schmerzen ja noch nicht lange hast und noch dazu ein Schreibtischtäter bist, könnte das gut sein.
[l4v4ajo] (score 0, diepte 0) Lass die Sehne mal checken. Aus Erfahrung kann ich sagen, dass die evtl schon verschlissen ist. Kann unschön ausgehen, wenn man dann nicht rechtzeitig behandelt wird.
[l4x5j2s] (score 0, diepte 1) Wärme erhöht die Durchblutung, kühlen schwillt ab und reduziert die Durchblutung!
[l4uzg63] (score -2, diepte 4) Zu große Schuhe sind nicht mein Ding. Ich klettere seit 15 Jahren und dadurch entwickelt man schnell eine Aversion gegen zuviel Luft vorm Fuß, die dort nicht hingehört.
[l4v7wu9] (score -2, diepte 2) Keine Rolle im Sinne von die "angepassten" vom Orthopädietechniker sind nicht besser als welche aus dem Netz von der Stange.
[l4v8ubr] (score -3, diepte 0) Einlagen sind in der Regel ein scam. Es gibt kaum Evidenz für deren Wirksamkeit. Du brauchst vermutlich Physiotherapie und bissl Fleiß bei der eigenständigen Umsetzung der Übungen

=== THREAD 1yc7wac ===
SUBREDDIT: r/Teachers
DATUM: 2026-12-03  SCORE: 4  REACTIES: 41
TITEL: Teachers who worked though pregancy, what week did you start to feel being on your feet all day was harder?
POST (source_id=post):
I’m approaching third trimester in a week and I feel like my feet are already hurting way more than normal. My back also starts hurting towards the end of the school day.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[19tl4wr65htqd] (score 13, diepte 0) What kind of shoes to you have ? I sat as much as I could in the end I’m sure. But I also had to keep moving because of GD
[19tl4xn67wwxv] (score 13, diepte 0) Mine sucked the whole time. Near the middle of the pregnancy was OK, but at the beginning, I just wanted to vomit the whole time and at the end I was so uncomfortable.
[19tl5eaykp48w] (score 6, diepte 0) First trimester was roughest for me due to fatigue and nausea
[19tl57qemv5xd] (score 5, diepte 0) Tbh I don’t really remember they’re being a specific time it got harder. I just did less and less patrolling around my classroom during independent work time as the weeks went on, and I put a stool or chair up at the front so I could sit down even when I was teaching up at the front of the class. Whenever I did standing stuff like recess duty, I would just have a kid bring a chair for me. It was fine!
[19tl5o0vlmw90] (score 5, diepte 0) I was DONE by week 33 or so. Worked the day before I was induced at 39 weeks! It sucked. I dragged a chair with me everywhere I went.
[19tl69zeus81u] (score 4, diepte 1 OP) It probably is my shoes, I’m a penny pincher and have been putting off getting better ones
[19tl9ozp1j0e8] (score 4, diepte 2) When I told the kids I was pregnant a kid blurted “is that why you’ve been a bitch for two months” and honestly I wasn’t even mad. I was like “yes”.
[19tl5c4svkmgz] (score 4, diepte 0) 30 is when I noticed I really needed to sit for as much of the lessons as possible. 32 is when it became clear that this shit sucks and I am in sheer misery Everyday. In 36 weeks now. It just gets worse
[19tldn24of7wg] (score 3, diepte 2) Spend the money on good comfortable shoes or you’ll cause some damage in the next couple of months
[19tl933nihdq8] (score 3, diepte 1) Yeah I lost weight because I was constantly disgusted. I could hardly eat until I was 20 weeks. That was absolutely miserable. I yelled at my kids for spraying perfume in my room like they killed someone. Thankfully I wasn’t miserable in the third trimester until like 35 weeks.
[19tl54n6fvtfo] (score 3, diepte 0) \-1 because my feet already hurt all the time when I’m not even pregnant so I’m sure if I was I’d be fucked 😭
[19tl57yuo091h] (score 3, diepte 0) My legs were swollen at 37/38 weeks but I wasn’t sore and still moved around all day. I worked until 40+4
[19tl701nejc1v] (score 3, diepte 0) I took leave at week 37 and my coworker had the audacity to claim that was too early to take leave.
[19tl5m2c1d8ld] (score 2, diepte 1) Literally this exactly
[19tl770rtjs1v] (score 2, diepte 1 OP) No like it’s getting worst by the week, I am now having students just bring me their work to check at my desk, migrating the room all day has slowly become less and less
[19tl7acbklrd0] (score 2, diepte 1 OP) I had my last baby at 37 weeks naturally so it’s definitely not too early! I could tell she was coming early because I literally was completely usually for the previous week or so.
[19tleaqosk0xt] (score 2, diepte 0) In a PE teacher! Around week 25 I noticed my back and feet were broken by the end of the day. I bought a belly band and that has helped TREMENDOUSLY.
[19tlh29squx8i] (score 2, diepte 0) Currently 36+5 and tomorrow is my last day. Lots and lots of fighting with my principal and payroll secretory but figured it out. I am commuting almost 2 hours each way, going up 7 diff staircases, 3 trains per direction. 

I will say all those stairs put me in better shape than my last pregnancy
[19tmvxnf13fes] (score 2, diepte 1 OP) I’m the same I swear every pound I’ve gained has gone straight to my belly. I look like I could be 40 weeks tbh. I’m only 26. The round ligament pain has been brutal.
[19tmubkgr77pc] (score 2, diepte 0) I’m week 32. Need to keep going til week 38 at least. Good shoes 150% worth it. Will save you money in medical bills in the future. Hokas and shoes like that saved me. And I am SOOO cheap. It’s hard for me but I will say very worth it.
[19tl5owy4pdqc] (score 1, diepte 1) This, pretty much. Both times I was in first tri in the spring and third tri in the fall, and they both sucked. By 30 weeks with my first, my feet were so swollen I only had one pair of stretchy yoga sandals that fit. Good times /s
[19tl6592tjpoi] (score 1, diepte 2) Plan period laying on the ground with my legs fully straight up against the wall… good times
[19tl5h9mncmv6] (score 1, diepte 0) Currently pregnant with the second! I was on my feet often with my first. That was a smooth pregnancy. I wore compression socks starting like week 30 bc I work 12 hour days some days. 

With my second, I’ve been getting beaten up far too easily and frankly I’m doing a lot of teaching sitting down around the room lmao. 

I use Rothy’s and sneakers a lot.
[19tl5lzv7q7yb] (score 1, diepte 0) For my 1st and 4th kids, my feet hurt so much and were really swollen. I had to buy shoes in a bigger size for my first kid. 

Make sure you have on good shoes. Don't wear flip-flops. Buy compression socks that come up to your knees and wear them at night. Try to find some that are 20-30mmHg.  It helps a lot. There are YouTube videos that show you how to put them on. It's very hard to pull them on like normal socks.
[19tlanlu873k2] (score 1, diepte 1) I brought in a foot stool so my legs could be propped any time I sat down.
[19tl612hm5znm] (score 1, diepte 0) The last week and it wasn’t to bad worked till the day I was Induced which was 39 weeks and 4 days. I wore reef sandals and dresses it’s the best shoes to wear could take them off when I wanted to!
[19tl6otet3ao4] (score 1, diepte 0) I left at 30.5 weeks for summer break and was alright and came back after summer at 37 & wanted to die
[19tl6pi87iwua] (score 1, diepte 1) Every trimester was a diff kind of pain
[19tl7scqwgmh1] (score 1, diepte 0) My feet were always fine but that’s because I used compression socks every single day.
[19tl8n4vuc4w2] (score 1, diepte 0) I worked all the way until I delivered at 37W2D. I basically taught from my chair for the last two weeks and that helped a lot. Only possible because I taught 5th grade and they were very independent. Now that I teach 1st, I can’t imagine…
[19tlc1tzbp8ed] (score 1, diepte 0) It was variable, but third trimester was always miserable.  One time sucked because I was really tired earlier in the pregnancy and the other because I had horrible morning sickness.  And once I almost passed out, so sat on the floor and reviewed emergency procedures while I couldn't see properly and my class didn't notice. I'm convinced that I'm not built to work during pregnancy, but my back account does not agree.

If you can adjust your routines as much as possible (like sitting and having kids come to you, getting someone to walk your kids places, etc.) and try different shoes.
[19tlcpcuaf936] (score 1, diepte 0) Around 30 weeks once I started getting really bad sciatica pain. Pregnancy band help, but make sure its the right one and fully supportive.
[19tldc1en88ub] (score 1, diepte 0) I bought a pair of crocs one size up during my third trimester and never looked back until I had my son. I also wore wacky compression socks with them every day because my feet would swell so bad
[19tlegg9zga11] (score 1, diepte 0) I’m currently 35 weeks pregnant and teach elementary. I brought in a yoga ball to sit on, I wear a belly band, and I have a pair of really good back supporting sneakers. Still going strong…..(sort of!). I’ll be working until Christmas break which will be week 38 for me.
[19tmvutgssd6r] (score 1, diepte 1 OP) I would love to know the sneaker brand!
[19tmw9eizxadh] (score 1, diepte 2) Oncloud!!! I LOVE them. A little expensive but teachers get 10% off on their website!

Also I wear Birkenstocks too. Those are worth the money and teachers get 10% off their website!
[19tlj1n7gl96s] (score 1, diepte 0) I unapologetically got a stool to sit on. I worked up until week 38, and it was rough near the end!
[19tlo3vwtjkxx] (score 1, diepte 0) I don’t remember, it was that challenging lol. I think it somewhere towards the end of my second trimester. I carried almost all of the baby weight on my tummy, so I and everyone else felt sorry for me. The day after I went on leave was when my feet swelled up every day until a few weeks after I gave birth.
[19tlss76q1134] (score 1, diepte 0) It started getting hard for me around that time too, but only if I didn’t wear sneakers. I got a note from my OB and was able to wear Nikes and NB sneakers, which helped a ton and allowed me to work up to 36 weeks.
[19tmvzoxri950] (score 1, diepte 1 OP) Been looking at Hoka, glad to hear they’re worth it I guess it’s time to bite  the bullet
[19tn3d176xfb8] (score 1, diepte 0) Hokas. I’m 32 weeks and doing fine as long as I don’t sit too long. I’d say it really gets tough around the last few weeks like 38 weeks. I worked up until I induced at 39 weeks and 4 days
[19toe5vpoe56p] (score 1, diepte 0) I tried to keep moving with all 3 we much as I could and get in lots of steps every day. My back hurt with my first, but it hurt sitting too. Made sure to take the stairs every day (3rd floor classroom). I think keeping after it helped me in the long run. Worked until going in to labor after school with all 3.

=== THREAD 1je0ahu ===
SUBREDDIT: r/hiking
DATUM: 2025-03-18  SCORE: 9  REACTIES: 41
TITEL: Well it finally happened 😱 : I lost a toenail! 😬
POST (source_id=post):
Apologies if TMI in advance! (but I feel the title made the topic clear 😅)

Ever since our long hike a month ago I have had a pressure (not pain) on my second from right toenail on my right foot. No indications of infection, no discharge so I was like 🤷‍♀️ "what can I do?" and in time honoured fashion I basically ignored it!

Well today I'm showering and it's just...gone? 😱 when did this happen?? Doesn't hurt, and I had to do a double take. Skin underneath has a  mildly firm feeling (like callus sort of) but defs no nail, it left wholesale.

Any other hikers had this delight? And what do I do now? Should I plaster it up for ongoing hikes or will that make it worse? Apparently it's going to take a year to come back? 🙈 No sandals this Summer then!

Again apologies for the tmi but any advice appreciated from knowledgable folks!

Jen x

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[mieuczy] (score 20, diepte 0) #ONE OF US!!
[miemp6f] (score 10, diepte 0) I lost your exact same toenail last year, I didn't put any plaster after and just left it alone because I felt no pain at all  
It took a few months to grow back, but definitely not a year... I lost it at the beginning of August and I think it was fully grown and normal again around November? It's a small toenail so it doesn't take that much time
[miemtd9] (score 4, diepte 0) Better that it came off itself, rather than having to release the pressure with a hot needle... Lol I've had that happen after skiing. It'll heal up normally within a few weeks/months. Get shoes/boots which fit properly to avoid it happening again 👍
[mifk61k] (score 4, diepte 2) That's if it has a blood blister under the nail. And the pure relief when the pressure releases is akin to an orgasm! Unless you hate needles and pass out like my boyfriend 😭
[miepp5w] (score 4, diepte 0) I lose at least one a year 🤣

Don't worry, it will grow back!
I just keep the dead part cut as short as possible so it doesnt snag on socks. 

It will take a few months for the new toenail to grow back. It will look a bit gross but no harm done.
[mieqj38] (score 4, diepte 0) This happens to me fairly frequently. I just paint the skin with a brightly colored polish and no one has ever noticed. 😂
[mif8nkm] (score 4, diepte 0) I've lost toenails on several occations. In the army it was almost par for the course during long humps with the big pack, but also on the Camino after long treks. Maybe I just lose them easily.

Keep it clean, do not soak in soapy water, but wash thoroughly with mild soap and let it dry. If you can avoid plaster it's best, but otherwise change regularly.

3-5 months, it should be mostly back. Maybe with a slightly different shape or thickness.
[mieu75m] (score 3, diepte 3) I used to have this issue. For me it was shoes that allowed the nails to contact the front of the shoe when the foot was angled down low enough. I wear shoes with very large toe boxes now but but I still get an occasional bruise. Probably depends on your foot anatomy
[mieteir] (score 3, diepte 0) I have lost a few toenails. It's usually the big toe. It's very tender for a while but will eventually grow back. No big deal.
[mif4b6f] (score 3, diepte 0) Haha welcome to the club! Idk about anyone else's toenails, but mine never grew back properly. They're still a little meh
[mif8qf9] (score 3, diepte 0) This happened to me after hiking Rainer the first time! It does take a long time to grow back, but just embrace it lol I always got a kick out of when  I would get a pedi and I’d have a stump of color as it grew. 😂

I’m 99% sure my boots were 1/2 a size too small. It hasn’t happened again since I replaced the boots with a bigger size.
[miflq7m] (score 3, diepte 0) You beat Level 2!
[mifsgwx] (score 3, diepte 0) Congrats, you’re official now! It’s a rite of passage.
[mif7cgx] (score 2, diepte 1 OP) A hot needle 😱😱 howwww
[minj3uu] (score 2, diepte 1) I do the same thing!!!
[mierrno] (score 2, diepte 0) How are you all people losing toenails? What are you wearing, iron boots or something?
[miez3gj] (score 2, diepte 0) I lost the same toenail in a similar fashion. Got it "crushed" during a long winter hike, and the nail turned purple and black within a few days. I think the problem was that my second toe is much longer than the other ones, and there wasn't enough space in my boot's toebox. Anyways, eventually my toe healed, but the nail just popped off after a few months. I had another nail growing underneath it already, and there was no pain. The nail is a bit different than the original one, it just grows a bit weird though. No pain or other problems, at least.
[mif3lpl] (score 2, diepte 0) I damaged mine in July 2023. Very badly bruised but the nail was not broken. Then in December 2023 my pedicure lady told me the new nail was growing under the bad nail. She removed the bad nail easily because it had lifted almost completely off the nail bed. She said I didn’t need to cover it or wrap it. Last month she commented that it had finally grown all the way back.
[mifc0f7] (score 2, diepte 2) I lost them back in 2023. They grew back with a slight bump to them, and they're a little foggy looking? 

I just started getting them painted when I get pedicures. Trying to break the stereotype of guys getting their nails painted lol
[mikwmwd] (score 2, diepte 3) I've been told that toe nail health reflects liver health. Don't know if it is true. Just something I heard from a random source.
[mihviyz] (score 2, diepte 0) The same happened to me last night. I walked the west Highland way in the 2nd week of February and even though my nail wasn't bothering me it was black and fell off with a new growth underneath
[mikvylo] (score 2, diepte 0) Took about a year to grow for me. Took another few months to grow attached all the way. Not sure if that was normal, but about the first 1/4 or less of the nail wasn't attached as it grew out. Took another few months for the bumps to grow out where the newer nail met the unattached growth. Agian I don't know if that was normal.
[mip4z9c] (score 2, diepte 0) I once lost five toenails from one hike
[mip7ifg] (score 2, diepte 2) They were pretty shot as it was, so yes
[mif7erc] (score 1, diepte 1 OP) Oh thank god it won't be too long
[mifp0sv] (score 1, diepte 2) I lost a fingernail when I missed with a hammer on a car repair. Internet at the time seemed to say 6months. Was just about right, April until November for a full sized fingernail to regrow.
[mif70gk] (score 1, diepte 1 OP) Amazing yes it looks like 😬
[mif77yi] (score 1, diepte 1 OP) The downvotes here make me think this is wrong (can anyone confirm?), also I felt the pressure in the toenail beforehand
[mil6dw0] (score 1, diepte 2) Unless the toenail was physically damaged, I’d get it checked out…https://www.footankleinstitute.com/blog/what-to-do-when-your-toenail-is-falling-off/
[mies68l] (score 1, diepte 1) For me, it happened when I did 1700m elevation gain and 2900m elevation loss in one day  
I had goretex hiking boots because it was the last day of a mountaineering multi-day hike
[miesyag] (score 1, diepte 2) Boots were too tight? Because that elevation change shouldn't cause it.
[miex1bx] (score 1, diepte 4) Yeah, it is all about the fit. I have wide toes and high arch, so Ned to be very mindful of hiking shoes I wear!
[mifa1c5] (score 1, diepte 3) Definitely not too tight, but it was more than 30°C, with goretex boots it was boiling hot and it was the seventh day in a row I hiked with elevation changes like that

Also, I'm very very blister prone with whatever shoe/boot I wear (even casual shoes), so I had terrible blisters and wasn't walking the correct way at the end
[migll61] (score 1, diepte 1) I wonder the same thing. I’ve feel like I’ve done some pretty gnarly trails and also forced to do some dumb shit thanks to the army. 

I think I just have good hiking feet or something. I rarely get blisters (I’ve changed shoes since) and I’ve never even came close to losing a nail. 

I have pretty square feet with stubby toes and small toenails. I call them my witch feet because I’ve been told witches have square shaped feet. As long as I’ve got a wide toe box on a shoe I’m golden.
[mijfz62] (score 1, diepte 1) My husband and I have each lost toenails once and it was because we didn’t clip them short enough beforehand. Normally we don’t lose toenails but it happens lol
[mif79qd] (score 1, diepte 1 OP) Ouchhh , have you seen Wild where she take her toenails off?
[mif6z7e] (score 1, diepte 1 OP) Hahha
[mimxfyg] (score 1, diepte 2) I've lost and regrew 3 toenails and 3 fingernails. Only one grew back weird 😆
[mif72gl] (score 1, diepte 1 OP) Huh 🤔 what's the timeline on yours?
[mijfiu8] (score 1, diepte 3) My new toenails have a curve in them!
[mijf8af] (score 1, diepte 0) Both of my pinky toenails fell off from hiking. I just left it and never did anything about it. It was quite weird because my new toenails were growing in before the old ones fell off so I had two toenails on each pinky toe lol
[minrbjc] (score 1, diepte 0) I would lose one every year, until last year when I switched shoes/socks.  It takes a while for them to grow back, but they do, and it's not weird.  Paint your other toes, paint your skin there.  Nobody's gonna know. 🤫
[mip55xv] (score 1, diepte 1 OP) Wooooah I hope you lost your boots at the end of it
[mieqbor] (score -6, diepte 0) I don’t know how you wouldn’t feel pain from a toe that’s so damaged that you lost your nail. 

Maybe have a doctor give you a checkup, there may be more to this than a hiking issue. 

Good luck—

=== THREAD 1c44ghs ===
SUBREDDIT: r/WaltDisneyWorld
DATUM: 2024-04-14  SCORE: 3  REACTIES: 41
TITEL: How do you treat foot pain?
POST (source_id=post):
(geen tekst)

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[kzl8kfc] (score 20, diepte 0) Physical therapist and Disney enthusiast here. The answer here is it depends! Are your feet just sore/achy after lots of walking or do you have some sort of orthopedic issue with your feet? 

Getting fit for proper walking sneakers and or inserts would be a great start, and then possibly some specific stretches, exercises or other modalities to help manage your pain. Feel free to DM me, I would be happy to see if I can help give you some more specific guidance
[kzld4wu] (score 19, diepte 0) Get fitted for shoes in a running store and train before your trip.
[kzlahp8] (score 16, diepte 0) Plantar fasciitis balls from amazon are amazing to bring along in your luggage and roll your feet on them in the hotel room. I swear by them. And don’t wear flip flops to the parks.
[kzld386] (score 11, diepte 0) It's a Small World.
[kzllpcv] (score 8, diepte 0) Aside from having proper footwear and pre-trip walking habits?  Ice footbath—I like to use the plastic shopping bags from the Disney shops.  Fill the bottom with ice from the machine, set it in the tub, fill with enough water to cover my foot to the ankle, put one foot in for 30 seconds, then switch.  Repeat as many times as needed.  I do runDisney trips and it’s a lifesaver.
[mdzxjqh] (score 8, diepte 0) This is a wide ranging question, so I'll give a wide ranging answer. As a Podiatrist, I would first try to understand where is the pain? Top of the foot? Heel? etc etc. 

Once we know where the pain is, I'll try to understand how long you've had the pain, is it worse at certain times, what's your lifestyle like? All these questions can help narrow things down. 

If it's a confusing case, I could also send out for xrays, although the majority of the time it's going to be plantar fasciitis, flat feet, bunions, etc etc. Each has their own protocol, so I'll just give a couple of best practices. 

1: get good walking shoes. I'm not talking Hoka's as those are really bad in the long term. You want something with zero drop and a wide toe box. Think of high heels, and do the opposite! Brooks has some good pairs, but do your own research.

2: Arch supports. Not everyone needs them, but if you are having pain, there is a good shot that your foot isn't properly acting as a 'shock absorber' for the rest of the body. I recommend Stride Soles to my patients, but Superfeet is also a good OTC option. 
3: Stretch & Strengthen. If you are always sedentary, that surely is not helping the situation. Doing things like toe yoga and calf stretches can go a long way!
[kzlkrnn] (score 5, diepte 0) Regular walking habit
The right foot ware (broken in, comfortable, worn for distances previously)
Blister bandaids
Sit with my legs up the wall for 15-20 mins every night (started this more recently and find it makes a big difference)
[kzlr3bh] (score 5, diepte 0) Rest, good shoes and knowing your limits are important. One thing too, recognizing that Disney isa very active type of vacation is important. Lots of people prep by buying cute clothes and stuff. But make plans to buy good shoes early and break them in, also start walking more as soon as you book your trip. Add on distance/time to your intentional walking as time progresses but prepping your body will go a long way!
[kzlt24q] (score 5, diepte 0) If they offered a poolside foot and calf massage service on off-days, they could name their price and I’d pay it.
[kzls1z9] (score 4, diepte 0) I pre treat by taking Tylenol before the day starts. Coat my feet in “Foot Glide” and make sure to be wearing sneakers that are broken in, but not too broken. I can’t wear sandals at all. Never mind flip flops. Even crocs will have me lamer than a three legged horse. So it’s my Sketcher walking / cardio trainers.
[kzlp5u2] (score 3, diepte 1) A frozen water bottle has worked wonders for me.  It literally removes the pain, albeit temporarily.  But I'll take it.
[kzlljh5] (score 3, diepte 0) Cava and Wine Bar George.

Kidding, if your hotel has a tub, Epson salt soaks and then keeping your feet elevated helps. And lightweight shoes with good arch support helps.
[kzlcq9d] (score 2, diepte 0) Definitely wear good sneakers with wicking socks. Put Blister Block on in the morning in areas where you are blister prone to prevent them from happening. You could also try arch support soles in your sneakers as well. Dr. Scholl's sells them.
[kzozdsn] (score 2, diepte 1) This is the way. First time going and got fitted for shoes beforehand and did a walking regiment for 8 weeks before the trip. Helped immensely.
[kzljfus] (score 2, diepte 0) Dr. Scholl's inserts
[kzlnjbj] (score 2, diepte 0) Bring two different pairs of sneakers and rotate. Before bed rub on CBD cream on the entire foot, ankle, and legs, as needed. Next day you'll feel refreshed. Make sure before your trip you're walking 10k steps per day minimum to get ready.
[kzlozb4] (score 2, diepte 0) Hoka. Brooks. Moleskin. Break them in before hand. 👍🏼 if you’re not an active walker be sure to do at least 10,000 steps a day the week before, then at Disney be prepared to do double 😂 

We go hard and try to get the most steps as possible. Highest was 33,000, my new goal is 37,000 then 42,000. 

I prefer Hoka’s, my hubs likes Brooks.
[kzqefh7] (score 2, diepte 0) Prevention. Start walking regularly every day at home - not just before a trip, but all the time. Its good for you and helps make walking on any vacation, even a WDW trip, a breeze.
[kzl999i] (score 1, diepte 0) See a doctor

From small issues and better comfort, invest in a better pair of walking shoes, switch socks halfway through the day
[kzl9u2o] (score 1, diepte 0) 1. Bring 2-3 pairs of proper footwear. Width and length. Personally I like triple adjustable sandals for the parks. 

2. Stretch. [Toes pose](https://www.ekhartyoga.com/resources/yin-poses/toe-stretch) hurts but you will instantly feel the difference. Also, roll a soda can under your arch. It’s a very beneficial massage. 

3. I get tubes of epsom salt aloe gel at Dollar Tree. It’s refreshing and helps a little as well.
[kzlb04f] (score 1, diepte 0) Flux footwear is the best Disney shoe I’ve ever used. I tried ASICS, AllBirds, Hoka, and others and Flux has been a total game changer. My legs get sore/tired before my feet which is crazy
[kzldkvz] (score 1, diepte 0) I love my Oofos and always bring them with me as my walk around the hotel at the end of the day slipper. I even wore them all day at the parks after the running the marathon in January earlier this year. It feels like walking around with those foot rollers/massage balls, which feel heavenly on sore feet.
[kzlf2y9] (score 1, diepte 0) Sit
[kzljr8o] (score 1, diepte 0) Make sure that this isn't the only time you walk so much, practice by walking as much as possible at home, switch shoes so take at least two pairs. Honestly, it's a long day on unforgiving concrete so it's never going to be as easy as a hike across varying terrain and elevation in my opinion!
[kzm032e] (score 1, diepte 1) Haven’t tried the CBD cream but on our last trip I rotated between three sets of shoes and it worked great.
[kzlskwd] (score 1, diepte 0) I wear properly fitted running shoes on big walk days. Go to a reputable running store and they will hook you up with the right shoes for your feet. ASICS and Brooks work well for my feet (high arches and pronation). I also have some Naot sandals that I wore when we walked 12 miles in one day. No blisters or foot problems. My legs were tired and a little sore, but that was all.
[kzlsv7o] (score 1, diepte 0) Epson salt soak
[kzlwo6g] (score 1, diepte 0) Rotate 2 different brands of sneakers. 800mg ibuprofen at night and 800mg in the morning.
[kzlwrwp] (score 1, diepte 0) When I get back to the hotel, I take the trash can, fill it with ice, and put in the bathtub... Then a nice cold soak.
[kzm33g8] (score 1, diepte 0) We pack some [reusable silicone bags](https://www.amazon.com/s?k=reusable+silicone+bags) and fill them with ice at the hotel. Not just good for sore feet, but also good for vasculitis.

If it's really bad, diclofenac sodium is useful.
[kzm6p2a] (score 1, diepte 0) Be kind to your feet before you get there. I always wear compression socks on the plane. You do a lot of walking and put a lot of stress on your body before you get to the parks.
[kzmatgf] (score 1, diepte 0) The best blister is the one you don’t get…so bring moleskin with you to the parks and at the first hint of pain or rubbing, pull over and put on the moleskin. We like to take an afternoon break and we apply refreshing peppermint lotion or gel to legs and feet. At night, For achy legs, soak in a hot tub with epsom salt. Then apply tiger balm before bed. It is available on Amazon. Tiger balm smells like eucalyptus and it stains fabric but it is very soothing to sore muscles.
[kzmi1w5] (score 1, diepte 0) Sit
[kzmjlkv] (score 1, diepte 0) prep your feet.


I use toe separators and wrap my pinky toes to prevent rubbing. Make sure you stay hydrated. When you dehydrate you can swell and that doesnt help anyone. Even if its a bottle of poweraid here or there or adding electrolyte tablets to your water bottle, this will help as well.


Compression socks. Keeps the blood moving through your feet, and helps keep pressure down


As others have said wearing the right shoes for you helps loads. Always break shoes in before wearing in the parks, and go to a good running store to be fitted. One thats good understands your price points and wont push you into anything you cant afford. Also look into additional insoles and swap those out between shoes too. 


Train your body  for about 8 weeks before (based on low level of movement in your day to day) by starting at 5-10 minutes of walking at a time and increasing. 


At the park, take breaks through the day, go to the pool and soak your feet for a bit. Raise your feet while reading a book. All will help with keeping the pain down.


If its truly bad, reach out to your insurance for a virtual appointment and they may prescribe you something to help. Theres a walgreens not too far from the park if you need an RX
[kzmk3zy] (score 1, diepte 0) I found what works for me is…
1. Shoes made by Altra. Mine were $170 but they are so worth it for me at how they make my feet feel (but different shoes work for different people, I know others love Brooks, Hokas, etc.  My mom found a pair from New Balance that work for her) 
2. Epsom salt foot soak at night. I pack a collapsable bucket in my suit case and small individual packs of epsom salt. I will do both a hot and cold soak at night. 
3. A tennis ball to roll my foot on
4. Compression socks or nice cushiony socks (I get Puma brand from Amazon) 
5. Foot and leg stretches throughout the day
6. Rotate which shoes you wear each day

I have had severe foot pain in the parks and it is not fun.  Once I had to wrap my toes in bandaids and medical tape because I got blisters and that made a world of a difference.
[kzmv6u5] (score 1, diepte 0) A premium pair of sneakers. Go to a real running store with the diagnostic stuff for them to fit your foot shape properly. Tell them you will be walking 13-ish miles a day on concrete. Wear them for minimum of several weeks before your trip on walks, around the house, etc. You want to know they feel good and aren’t rubbing or whatever before you go.

Pre-trip Ibuprofen. Start at least the day before your trip and start taking it in regular intervals. Take it with you to the parks and keep up the routine. This helps with swelling too, which adds to the pain.

Compression socks or sleeves, especially if you deal with planter fasciitis. You don’t need to wear the full on compression socks up to your knees (they’re so hot in FL) if you can’t stand them. But a running store has short ankle type ones that are very helpful and look like regular socks. 

Rest. Prop your feet up as much as you can when taking a break. Even if it’s just alternating crossing one foot over your knee at a time in a show. See the shows. Sit on the curb while watching the parade. Any chance you can sit for a bit or sit instead of stand, take it. 

Epson salt foot rub! We never seem to stay at a hotel with a tub. I give myself a big foot rub with this and then prop my feet up above my heart for awhile before bed. I got mine off Amazon.
[kzmycvw] (score 1, diepte 0) GOOD ORTHOPEDIC SHOES. I don’t know how people don’t die wearing Skechers and whatnot into the parks. 

I wear Toas, Vionic and Dansko when I go to the parks. I also wear knee high compression socks as soon as I get to the hotel and until I go to bed.  I can’t sleep with socks on but if you can, highly recommend. I also do lots of stretches for my feet.
[kzn5jf9] (score 1, diepte 0) Epsom salt and lidocaine spray ☺️
[kzn5r65] (score 1, diepte 0) Nap in the middle of the day. Change of socks, walking shoes.
[kznamgd] (score 1, diepte 0) A podiatrist can give you a shot in the foot and the difference is day and night. You can massage your foot with voltaren gel. I also recommend a heating pad like the kind you can microwave and place on the foot. Hot baths with Epsom salt are good too
[kzorhqd] (score 1, diepte 0) 1 - Get fitted at a proper shoes store for a pair of sneakers that are appropriate for your feet and gait. Also ask for recommendations about socks. If you want to be really prepared, also get fitted for a pair of walking or hiking sandals. However, if it is less than a month or so from your trip, forget about that and wear the shoes you normally wear.

2 - Walk at least 10,000 steps per day. In the weeks leading up to trip, increase it to 12,000 a few times a week. About half of them in the shoes you plan to wear. 

3 - Wear the shoes you plan to wear as much as you can before your trip.

4 - Avoid soggy socks and shoes. This is why it's nice to have two pairs and/or a waterproof pair like the hiking sandals. I usually alternate sneakers/sandals/sneakers/sandals. At the very least, if it's the rainy season(s), bring extra socks. 

5 - DO NOT get sunburned on your feet/ankles. Anywhere really but people forget about feet a lot. If you wear socks, make sure you move your socks aside when you apply sunscreen and reapply often. If you wear sandals, make sure you are putting sunscreen on the tops of your feet.

6 - Bring moleskin (I even bring a few pre-cut pieces in my park bag), bandaids, and blister bandaids. Moleskin is good for "hot spots" on your feet and the colloidal blister bandaids work really well IME. These will both stay on better than regular bandaids in hot or wet weather. You can visit the First Aid stations at the parks if you find yourself without bandaids. 

7 - Keep moving unless you are sitting. It's not even the walking that gets you - as long as you are fairly used to walking/are active or in decent shape - it's the standing. We try to keep moving as much as possible, even when I'm in lines I'm constantly moving. Thinking about it, people probably think I'm insane...

8 - Put your feet up at the end of the day. I usually pile three or four pillows at the foot of the bed and lay like that for a while, but you can also lie flat and put your legs up the wall for about 15 min. Some people also do compression socks. 

9 - Some people will do ice or things like that, the Voltaren someone mentioned below, lidocaine, etc. I've never felt the need for those myself but YMMV obv

10 - Ibuprofen
[kzpzunc] (score 1, diepte 0) Day 1 and the whole trip I used to pad my feet in that mole skin tape, areas that were blister susceptible.  Going preventive made a big difference.
[kzx6w7i] (score 1, diepte 1) Your post has been removed for breaking Rule #5.  We do not allow individuals or businesses to use this platform to directly sell to, or buy anything from, other users, including Travel Agent (TA) services provided by you or a friend/family member.  Please use the monthly self-promotion thread to advertise/solicit goods or services already available for purchase on another platform.

Please note: if your website, social media channel, and/or business (including TAs) is mentioned in your username and/or profile, your comments should not in any way mention them. Using DMs to other users to circumvent this policy will result in a ban.

Please [message us](https://www.reddit.com/message/compose?to=%2Fr%2FWaltDisneyWorld) if you have any questions.
[lrx4su0] (score 1, diepte 0) This is a wide ranging question, so i'll give a wide ranging answer. 

1: Make sure you have good shoes, this is most important. Something with excellent cushion, and ideally no drop and a nice wide foot box. Something like Vivo Shoes work best, but some On shoes are even low drop. 

2: Make sure you have good insoles. You'll need some extra support in your arches for a full day/weekend of walking. I recommend StrideSoles as they are custom to your feet and shoe, but there other options. 

3: Stretch. I can't emphasize this enough. You're probably going to put strain on muscles/tendons that are normally unused. To prevent injury, treat yourself like a athlete during this time. 

4: Take breaks. If you are starting to hurt, just sit down. I know it's not ideal, but getting hurt is not the right approach!

Good luck OP!! Enjoy the experience and have fun!
[m0j4ica] (score 1, diepte 0) Good, trusted (NOT NEW), comfortable shoes & akusoli insoles. Helped me and my sister TONS
[m3uxzhu] (score 1, diepte 0) Treating foot pain depends on the cause, but here are common approaches for general relief:

# 1️⃣ Rest and Elevation

* Avoid activities that worsen pain.
* Elevate your feet to reduce swelling.

# 2️⃣ Apply Ice or Heat

* Use ice packs for acute injuries or swelling (15–20 minutes every few hours).
* Apply heat for chronic pain or stiffness.

# 3️⃣ Over-the-Counter Medications

* Use NSAIDs (e.g., ibuprofen) for pain and inflammation.

# 4️⃣ Stretching and Exercises

* Gentle stretches can relieve tension, especially for plantar fasciitis or Achilles tendonitis.

# 5️⃣ Supportive Footwear

* Wear cushioned, supportive shoes or use orthotic inserts to reduce stress on your feet.

# 6️⃣ Foot Massage

* Massaging sore areas or using a foot roller can improve circulation and ease tension.

# 7️⃣ Hydration and Diet

* Dehydration or nutritional deficiencies (like low magnesium or potassium) can cause cramping or discomfort.

# 8️⃣ Consult a Specialist

* See a podiatrist for persistent pain or conditions like bunions, plantar fasciitis, or arthritis.

Proper diagnosis is key, so if pain persists or worsens, seek medical advice!
[m3yrxbe] (score 1, diepte 0) Plantar fasciitis sufferer and lover of theme parks, bring pain meds, drink plenty of water(yes I do know it’s an old post but people might find this later because they are wondering the same thing), and most importantly STRETCHING!
[mdgv66n] (score 1, diepte 1) Your post was removed as it is not directly (and exclusively) related to Walt Disney World, and is therefore a violation of Rule #2.

All posts on /r/WaltDisneyWorld should be solely focused on Walt Disney World and its resorts located near Orlando, FL — **not** other Disney resorts, cruises, films, the Disney corporation, other Florida theme parks or tourist attractions, etc.

Please note: this rule also applies to **medical or legal questions** (which should be answered by qualified professionals), **“meta” posts** (about this subreddit and/or its users), and **overly political** or other **highly contentious posts**, especially those with little direct relevance to WDW.

Please [message us](https://www.reddit.com/message/compose?to=%2Fr%2FWaltDisneyWorld) if you have any questions.
(2 reacties met lagere score weggelaten)

