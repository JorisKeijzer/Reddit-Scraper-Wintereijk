# Label-batch batch_0199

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
Schrijf het resultaat naar `batch_0199.labels.json` in dezelfde map, als JSON-lijst:
`[{"post_id": "...", "label": {...ThreadLabel...}}, ...]`, één item per thread
(4 threads: 1m7ej0w, 1x3isd7, 1ueuvjy, 1tbvklb).
Importeer daarna met: `python -m vocscraper import-labels`

=== THREAD 1m7ej0w ===
SUBREDDIT: r/FragtMaenner
DATUM: 2025-07-23  SCORE: 0  REACTIES: 117
TITEL: Große Füße = Großer Penis?
POST (source_id=post):
Eine Frage an die Männer mit großen Füßen/großem Penis.

Ich habe öfter mal gelesen das Männer mit großen Füßen auch einen ziemlich dicken Eumel in der Hose haben sollen. Kann man das so bestätigen oder ist das alles nur Quacksalberei?

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[n4qt0nk] (score 19, diepte 2) 41,5 ist zwar nicht die gängige Schuhgröße, aber meistens geht auch ke 42 problemlos, wenn man keine 41,5 findet.
[n4qrlpx] (score 9, diepte 0) Stimmt leider nicht grundsätzlich. Sonst wären die Kollegen leichter zu erkennen. 😉
[n4qx1cq] (score 9, diepte 4) Könntest mich vorher wenigstens zum essen einladen
[n4qvp15] (score 8, diepte 3) Dein steifer Fuß fasst nur 16,1 cm?
[n4qsjp8] (score 7, diepte 2) Ja aber sind alles nur dumme Sprüche ohne Hintergrund
[n4qt989] (score 5, diepte 0) Habe Schuhgröße 45/46 und im Normalzustand ist da nichts erwähnenswert.
[n4qtiiq] (score 5, diepte 2) Achso, dann 16,1cm
[n4qzm3p] (score 5, diepte 6) Auf gehts!
[n4qw3xa] (score 4, diepte 5) Der Fuß zählt biologisch auch als Glied ;)
[n4qybtm] (score 4, diepte 7) Wo, wenn nicht hier auf Reddit?
[n4qvxuf] (score 4, diepte 3) Foto für Beweis…
[n4r3tm2] (score 4, diepte 7) Kommt daraufan wv Gewicht bei ihm vorne dran hängt xD 

Gott ist der flach 😆
[n4qt1bw] (score 3, diepte 3 OP) Wäre eigentlich mal nicht schlecht eine Vergleichsstatistik zu machen wo Schuh- und Penisgröße beinander gestellt werden zum Vergleich
[n4qt6qf] (score 3, diepte 3 OP) Ich meinte eher die Penisgröße und nicht wo man am besten die Schuhe kauft🤣
[n4qtnyx] (score 3, diepte 2) Ohne Lube und Zähne zusammenbeißen xD
[n4qw8uz] (score 3, diepte 5) Also der große Zeh oder was?
[n4qt9ki] (score 3, diepte 0) Stimmt nicht, ich hab nur Schuhgrösse 42... was klein ist. :)
[n4quniu] (score 3, diepte 2) Nie gemessen - ich schwöre! Aber er wurde bereits als "Riesen Schwanz", "Monsterpenis" , etc. bezeichnet...
[n4qzb2v] (score 3, diepte 5) Nächsten Freitag 18:00? Ich hol dich ab
[n4qzpg7] (score 3, diepte 7) Geil
[n4qwste] (score 3, diepte 0) Ich hab Schuhgröße 47. 

Stimmt leider nicht 😭😭😭😭
[n4qx2e4] (score 3, diepte 0) Muss ich mit Schuhgröße 45 leider verneinen.
[n4r451f] (score 3, diepte 8 OP) Naja wenn es 2KG pure Kampfmasse sind🤓
[n4rl9tw] (score 3, diepte 0) 48,5 Schuhgröße   ich sag einfach mal ja
[n4qz6d5] (score 2, diepte 4) Ein Korrelationsverfahren musst du dafür anwenden.
[n4qsg24] (score 2, diepte 1 OP) Oh Gott wie gehst du damit um?
[n4qtw51] (score 2, diepte 3 OP) Also bist du Männlich? So oder so, ist das ohne Gleitgel nicht ziemlich schmerzhaft?
[n4qvx98] (score 2, diepte 4) Sie schrieb Steifes GLIED, wie kommst Du auf Fuß?
[n4qxm48] (score 2, diepte 6 OP) Naja so lange alles andere steif wird 🤓
[n4qy31r] (score 2, diepte 7) Hatte mal ne steife Hand, wünsche ich keinem 😉😅
[n4qykh1] (score 2, diepte 8 OP) Ja klingt nicht so schön😬
[n4r05cl] (score 2, diepte 9) Mein Fuß wird Steif beim lesen. Muss mir gleich die Fußnägel bearbeiten 🤤🤤🤤
[n4r0zke] (score 2, diepte 11) Sondern doller!!!
[n4qwwgn] (score 2, diepte 5 OP) Naja wenn du Glück hast, dann ist deine beule wenn er schlaff ist schon groß und du musst nicht mehr viel erklären
[n4qxcuu] (score 2, diepte 6) Ich trag leider eher weite Hosen... aber würdest du echt auf nen Typen eher anspringen wenn er eine Beule in der Hose hat?
[n4r3foq] (score 2, diepte 7) Du merkst jetzt erst das dein großer dödel ein Freifahrtschein sein kann? Naja hast ja noch ein paar Jahre zu profitieren^^
[n5frdsd] (score 2, diepte 8) ![gif](giphy|1lhU8KAVwmVVu)
[n4qtjzw] (score 2, diepte 0) Ach Füße... Wir wissen doch alle: Am der Nase eines Mannes... Erkennt man Hannes kann es. Oder so ähnlich 😂
[n4s8o6r] (score 2, diepte 4) Ein sehr flacher animierter Comedy Film...
[n4qxi5g] (score 2, diepte 1 OP) Dann auch nur Durchschnitt?
[n4ra5up] (score 2, diepte 7) Wie groß?! 😅
[n4r3ymc] (score 2, diepte 7) Das ist richtig, dafür hat man aber andere Probleme
[n4r8hus] (score 2, diepte 1 OP) Joa 18cm ist aber auch schon nicht ohne
[n4rcg2l] (score 2, diepte 1) Der weltweit durchschnittliche Penis ist 13,58 cm lang. In Deutschland sind es 14,52 cm. Hier findest du eine [Übersicht](https://www.laenderdaten.info/durchschnittliche-penisgroessen.php)

18 cm sind nicht normal, sonder 3,5 cm mehr als der Durchschnitt ……
[n4rhzhd] (score 2, diepte 0) Hab Schuhgröße 48 aber ein kleinen Penis. Hoffentlich konnte ich helfen 👍
[n4ruhv3] (score 2, diepte 0) Habe eher kleine Füße 43 aber ein würde sagen großen penis also stimmt nicht die Redewendung 😅
[n4qrx61] (score 1, diepte 1 OP) Ausnahmen bestätigen aber bestimmt die Regel🤓 gabs nicht sowas auch mit der Nase?
[n4qxs1g] (score 1, diepte 4) Kommt dasselbe bei raus, wie bei Körpergrösse und Nase…
[n4qsnc0] (score 1, diepte 2) Das stimmt. Aber daher ist es nicht grundsätzlich so. Ja, die Nasentheorie… 😂
[n4r8902] (score 1, diepte 2) Ja, und für den Zeigefinger. Alles Quatsch.
[n4qrxyl] (score 1, diepte 0) Schuhgröße 45. der eumel ist ziemlich genau durchschnitt
[n4vhtgh] (score 1, diepte 4) Gibt auch Frauen die Anal mögen, dann geht das 😅
[n4qxjvm] (score 1, diepte 1) ![gif](giphy|GJVpbMjfT2Ftm)

RIP
[n4qte2e] (score 1, diepte 1 OP) Naja es geht ja schon um das steife Glied
[n4qwnzg] (score 1, diepte 6) Trollt Euch doch woanders.
[n4qzl1y] (score 1, diepte 9) Uuuuuh. Da magst du Recht haben… gibt nur einen Weg das herauszufinden
[n4qzwab] (score 1, diepte 10) Nein Danke, ich bin nicht homosexuell.
[n4qw9vg] (score 1, diepte 4 OP) Wie viel fasst denn dein steifer Fuß?
[n4qxhrt] (score 1, diepte 5) Hatte noch nie n steifen Fuß, im normalzustand bringt er es auf 29,3cm ( Schuhgröße 46)
[n4r0dus] (score 1, diepte 10 OP) Mach nicht zu doll🫣
[n4r0std] (score 1, diepte 11) Ich mach es mir immer ganz kurz.
[n4r5swp] (score 1, diepte 4) Also ein Zwerg :)
[n4qtggp] (score 1, diepte 1 OP) Und wie groß ist dein Eumel wenn ich fragen darf?
[n4qvx50] (score 1, diepte 3 OP) Ok🫣 klingt ja vielversprechend
[n4qwooa] (score 1, diepte 4) Ja - leider gibts keine Möglichkeit, ohne Ärger zu bekommen, das jemanden beim Flirten/Kennenlernen/Ansprechen einfach zu zeigen... mein Leben wäre so viel leichter 🤣
[n4qyvb9] (score 1, diepte 7 OP) Attraktiv finde ich es schon ja
[n4qza5t] (score 1, diepte 8) Ok, darüber denk ich jetzt nach...
[n4qyyj0] (score 1, diepte 7 OP) Obwohl weite Unterhosen aber auch ziemlich sexy sein können
[n4ri1bp] (score 1, diepte 3) >Nie gemessen - ich schwöre!

ist wie beim in die dusche pinkeln, es gibt männer die es zugeben und männer die lügen... irgendwann packt doch jeden die neugier :D
[n4qteot] (score 1, diepte 0) Ohne Lube und Zähne zusammen beissen >~<
[n4rkz18] (score 1, diepte 1) "An der Nase eines Mannes erkennt man sein Johannes"

Du blöde kuh
[n4rrar7] (score 1, diepte 2) Das ist mir klar 😅 Mein Zitat stammt aus Lissi und der Wilde Kaiser 😂
[n4s7i4j] (score 1, diepte 3) Noch nie von dem Shit gehört, ist das eine Serie oder ein Buch? Du lümmel
[n4sikal] (score 1, diepte 5) Achso Oke danke für die Info hey!
[n4qxgd9] (score 1, diepte 1 OP) Ist dann nur durchschnittlich oder wie?
[n4yl3s9] (score 1, diepte 2) Ich glaub das ist bei mir genetisch bedingt. Durch eine XXY 47 Mutation kann mein Körper kein Testosteron selbst herstellen, und weil mein ex Arzt immer gesagt hat ist noch zu früh für Hormone, hab ich erst mit 16 Hormonspritzen bekommen. Das und die Tatsache dass die XXY Mutation mein körperliches Wachsung komplett auf den Kopf gestellt hat bin ich jetzt ... unterbestückt. Fast 2 Meter groß und below average size. -.- 

Glücklicherweise bin ich bi und daher nicht auf ein Geschlecht für einen Partner festgelegt. Ich hab zwar keine Ahnung von Frauen aber ich glaube schon dass die Länge etwas ausmacht. Aber mit zwei Männern hat man immer noch die Möglichkeit der bottom zu sein.

Ist mir schon fast unangenehm so offen darüber zu reden.
[n4qyvof] (score 1, diepte 2) Leicht über Durchschnitt. Aber ich mache es mit Leidenschaft und Ausdauer wieder wett.
[n4qz4q5] (score 1, diepte 3 OP) Das will ich doch wohl meinen… auf Rammler steht niemand
[n4r0hyw] (score 1, diepte 0) Schuhgröße 51 und deutlich über dem Durchschnitt
[n4r17kg] (score 1, diepte 1 OP) 51???? Das ist doch nicht normal oder?
(46 reacties met lagere score weggelaten)

=== THREAD 1x3isd7 ===
SUBREDDIT: r/FragtMaenner
DATUM: 2026-10-11  SCORE: 12  REACTIES: 96
TITEL: Findet ihr gepflegte Füße attraktiv?
POST (source_id=post):
Mich würde interessieren, ob euch gepflegte Füße bei einer Frau auffallen oder ob euch das eher egal ist. 😊

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[pfbghzn] (score 28, diepte 0) Es ist ein Mindestmaß für mich. Attraktiv sind sie nicht, aber ungepflegte Füße sind unattraktiv.
[pfbg5ar] (score 21, diepte 0) Ja. Sehr.
[pfbja8v] (score 21, diepte 0) Gepflegt = attraktiv.   
Egal ob Füße, Hände, Haare, Kleidung oder sonst was.
[pfgpugz] (score 13, diepte 0) Ne garnicht, lieber zentimeterdicke hornhaut, hühneraugen, warzen und gelbe ungeschnittene fußnägel, und vllt sogar noch ein bissen fußpilz für die passende geruchserfahrung, werde beim schreiben schon ganz hart.
[pfeejf0] (score 12, diepte 0) Versteh Fuß Fetische auch nicht wirklich, aber hab mal einer attraktiven Freundin geholfen High Heels anzuziehen. Da hats ein bisschen Klick gemacht
[pfbhe2c] (score 11, diepte 0) Ich hasse Füsse. Sehen grundsätzlich scheiße aus, haben den Hang zu müffeln und sind bei vielen Frauen dauernd kalt.

Aber umso wichtiger sind mir gepflegte Füsse. Die sind immernoch scheiße, aber ungepflegte Füsse sind dramatisch schlimm. Andersrum gesagt...

 ...gepflegte Füsse machen nicht so sehr attraktiv wie ungepflegte Füsse unattraktiv machen.
[pfeujrt] (score 10, diepte 0) Wie kann man so vehement Körperteile einer Frau ablehnen?

Ich bin jetzt kein expliziter Fußfetischist, aber schöne Frauenfüße turnen mich schon an.

Vielleicht haben ja viele weibliche Hobbits gedatet und häßliche, ungepflegte Füße sind schon irgendwie eklig, aber sie können deutlich mehr sein als nur die Dinge, auf denen man steht.
[pfe4ix8] (score 8, diepte 1) Also ich nuckel gerne an Zehen
[pfbh15n] (score 7, diepte 0) Als nicht Fetischist kann ich sagen das mir gepflegte Füße auffallen und ich sie auch als „schön“ werten kann.  

Wobei mir Ungepflegtheit im Negativen Sinne noch deutlicher auffallen würde
[pfbi365] (score 6, diepte 2) Viel eher die glatte Haut, dass man sieht, welche Muskeln angespannt oder entspannt sind, jenachdem, wie man den Fuß oder die Zehen bewegt, die Kurve unter dem Fuß auf der Innenseite, und der Umstand, dass die Zehen manchmal niedlich sein können.
[pfc3cbz] (score 6, diepte 1) Einfach im Sommer in den Mund nehmen. Ist wie ein Kalorienloses Eis am Stiel für die extra Abkühlung
[pfd7zlf] (score 6, diepte 0) Ich finde Füsse häßlich, weibliche, männliche, egal. Ich bin die Antithese zu Quentin Tarantino. Ich finde nichts daran sexy. Ich lutsche nicht an Zehen, vermutlich würde ich eher einen Rim-Job geben als an Zehen zu nuckeln. Ich weiß, dass das nicht Usus ist, aber Füsse sind Aliens 🤷🏼‍♀️
[pfbgsph] (score 5, diepte 2) Zehen und lackierte Nägel.
[pfeyv7c] (score 5, diepte 0) Ja nen schönen Frauenfuß Größe 35-37 geht mir voll ab.
[pfe3fbd] (score 4, diepte 0) Ja natürlich. Genau wie schöne Hände.

Ich liebe auch Footjobs total und massiere Füße gerne. Aber ich habe nie und werde nie an Zehen nuckeln oder Spaß an getragenen Socken haben.

Meiner letzten Partnerin habe ich oft 2 Stunden am Stück die Füße massiert, während wir Filme geschaut haben, ich fand das selbst entspannend 😂
[pfe5zsa] (score 4, diepte 0) total egal.   

ich versteh die Faszination / fetisch anderer für Füsse exakt garnicht
[pffiltl] (score 4, diepte 0) Ja schon. Liegt aber mehr an der Gepflegtheit als an den Füßen selbst.
[pfbghrd] (score 3, diepte 0) Safe
[pfbgikc] (score 3, diepte 0) Füße sind cool aber sind jetzt nicht so wichtig, wenn die Füße gepflegt sind dann ist meistens alles auch gepflegt
[pfbj0wb] (score 3, diepte 0) Füsse sind für mich nicht attraktiv oder anziehend oder sexy oder so, ABER Füsse können sehr abstoßend sein, wenn sue ungepflegt sind oder sehr merkwürdig geformt.
[pfbpd8u] (score 3, diepte 0) Super erotisch, wenn sie schön und gepflegt sind.
[pfc4dzc] (score 3, diepte 0) Fällt auf und ergänzt ein gepflegtes Äußeres.
[pfe8sjj] (score 3, diepte 2) Es sei Dir gegönnt 👍
[pfe3r2b] (score 3, diepte 0) Ja 😍
[pfh7qi7] (score 3, diepte 1) Deinen zweiten Abschnitt würde ich nochmal überdenken. Füße sind halt da.. weder sexy noch abstoßend für die meisten.
[pffaaad] (score 3, diepte 0) Besser als ungepflegt.
[pfc989m] (score 2, diepte 1) Wtf😦
[pfclagh] (score 2, diepte 3) Schlimm😖
[pfbhvav] (score 2, diepte 0) Ja, wichtig! Geht meistens einher mit einer generellen Einstellung zum gepflegten Äußeren.
[pfcidx2] (score 2, diepte 1) fühl mich wie bei 9gag
[pfbjanh] (score 2, diepte 0) Frauenfüße - ja sehr.
[pfc9vkt] (score 2, diepte 0) Bestimmt
[pfcb7ms] (score 2, diepte 0) Ich glaube ich würd nichtmal ein Holzbein bemerken. 

Augen, Gesicht, Brüste, Haare. Da ist meine Aufmerksamkeit idR.
[pfcd6ad] (score 2, diepte 0) Keine Ahnung. Sind halt Füsse. Also das untere Ende von Frauen. Juckt mich nicht so...
[pfe73zz] (score 2, diepte 1) Sieht im Freibad und in der Sauna komisch aus.
[pfeh4dl] (score 2, diepte 0) Habe es auch nicht verstanden aber irgendwann sehr genossen.
[pfhgvj9] (score 2, diepte 2) Ja, von mir aus. Hat halt im Sommer Vorteile, ich bin da praktisch veranlagt.
[pfit9yh] (score 2, diepte 3) I dont judge bro
[pffnku5] (score 2, diepte 0) Natürlich fällt das auf - liegt aber meist daran, dass die Frau sich dann insgesamt pflegt und richtet und daher als Ganzes attraktiv erscheint.
[pfhqxpi] (score 2, diepte 1) Und Nagelpilz - also Fickfungus.
[pgef2zm] (score 2, diepte 0) Oh ja, mittlerweile echt in den Fokus gerückt.
[pgk57en] (score 2, diepte 0) Füße sind halt da. Sollten im besten Fall gepflegt sein, wenn nicht ist ekelhaft. Aber attraktiv sind Füße für mich in keinem Zustand
[pfbg6ld] (score 1, diepte 0) https://preview.redd.it/smiqvgerfwuh1.jpeg?width=240&format=pjpg&auto=webp&s=1cb8cb1848772b4542ebeccca105afd6fdb0dbd2
[pfbgd79] (score 1, diepte 1) Dein Kommentar wurde entfernt, weil du **kein Benutzerflair** gesetzt hast.  
Bitte setze erst ein Flair und kommentiere dann erneut.

So richtest du deinen Nutzerflair ein:  
- Mobile (App): Im Subreddit oben auf das Menü (drei Punkte) klicken → „Nutzerflair ändern“.  
- Desktop: Rechts im Seitenmenü findest du die Option „Nutzerflair ändern“.  

Offizielle Hilfe: https://support.reddithelp.com/hc/de/articles/205242695-Wie-erhalte-ich-Nutzerflair

*I am a bot, and this action was performed automatically. Please [contact the moderators of this subreddit](/message/compose/?to=/r/FragtMaenner) if you have any questions or concerns.*
[pfbgdmh] (score 1, diepte 0) https://preview.redd.it/hy1xaeswfwuh1.jpeg?width=1179&format=pjpg&auto=webp&s=0c21894726d9693725216e5904b6519beffc5848
[pfbgk7z] (score 1, diepte 0) Füße sind generell sehr seltsam und überhaupt nicht erotisch für mich
[pfbgozz] (score 1, diepte 1 OP) Ich weiß, manche empfinden Füße als sehr unattraktiv
[pfc95e0] (score 1, diepte 1) Du brauchst die aber 😦
[pfebstq] (score 1, diepte 2) Ja zum laufen.
[pfh13ck] (score 1, diepte 3) Genau 😦
[pfbgl4n] (score 1, diepte 0) Nein, Füße sind da, damit man sich bewegen kann. Ich finde, Füße sind das Einzige am Körper einer Frau, das ich nicht schön finde.
[pfbix0r] (score 1, diepte 0) ![gif](giphy|zHG0Gm3xfwkO4)
[pfbn4b8] (score 1, diepte 0) Nein. Aber ungepflegte Füße total abtörnend.
[pfe47iw] (score 1, diepte 1) French tips 🤤
[pfbszlv] (score 1, diepte 0) Ja
[pfc9aoo] (score 1, diepte 1) Die Füße?😦
[pfbx35k] (score 1, diepte 0) Gepflegte Füße sind durchaus attraktiv, ob die Zehennägel lackiert sind ist mir dabei zweitrangig, habe aber auch nichts dagegen wenn sie es sind. Dann sollte es aber auch schon eine auffällige Farbe sein, vorzugsweise ein Rot-Ton (alles von hell- bis Wein-Rot).
[pfbyl3w] (score 1, diepte 0) Ne
[pfc92lx] (score 1, diepte 0) Brüsten sind besser 😦
[pfcbdfm] (score 1, diepte 0) Gepflegten Füßen stehe ich neutral gegenüber. Ungepflegten feindselig.
[pfez7e0] (score 1, diepte 1) Wie lange warst du ein Mann?
[pfe8ibc] (score 1, diepte 2) Nicht so komisch wie Füße.
[pfe7407] (score 1, diepte 0) Mir ist egal, ich bin im Dorf in Ukraine geboren.   
Aber wenn jemand seine Pilzbeine auf dem Sitz stellt im Zug, dann das für mich ist hesslich
[pfe7e9z] (score 1, diepte 0) ![gif](giphy|POe3JMqS3iu4M)
[pfe8rrv] (score 1, diepte 0) Füße sind für mich unattraktiv, immer :)
[pfeekp7] (score 1, diepte 0) Ich finde Füße grundsätzlich nicht attraktiv/ anziehend, kann aber zwischen sehr gepflegten/ „schönen“ Füßen und jenen die es nicht sind unterscheiden. 

Komplett egal ist es am Ende natürlich auch nicht - wenn die Füße stinken, dreckig sind und aussehen wie Krähenfüße ist das schon ein Abturner.

Wie auch beim Aussehen allgemein gibt es eben einen Rahmen, der angemessen und „attraktiv ist“ - vom normalen Fuß, mit dürftig geschnittenen Nägeln, die im Zweifelsfall noch ne ungünstige Form haben (meist genetisch bedingt) bis hin zu „High end Füßen“, die täglich gepflegt werden, millimetergenau geschnittene Nägel und Nagellack drauf haben.
[pfeeplk] (score 1, diepte 0) Natürlich ist ein gepflegter Körper  attraktiv. Egal  ob Füße, Hände, Gesicht, der ganze Körper oder die gepflegt Persönlichkeit. ❤️
[pfef11w] (score 1, diepte 0) Ja fällt auf und ja trägt zur gesamten Attraktivität bei.
[pfepa6q] (score 1, diepte 1 OP) Okay
[pff394q] (score 1, diepte 0) sollten gepflegt sein, sind mir aber egal im sexuellen sinne
[pfg0xp8] (score 1, diepte 0) Habe keinen Fetisch, finde Füße aber aus anatomischer Sicht super spannend. Kleine Knöchelchen, verhältnismäßig dünne Bänder und Sehnen. Trotzdem kann ich hochspringen und auf einem Bein auf dem Ballen landen, ohne Probleme. Man überlege mal, welche Kräfte dabei auf der Plantarsehne und dem Sprunggelenk wirken. Als Gebirgsjäger war ich den ganzen Tag auf den Beinen im Gebirge, von allen Körperteilen haben die Füße am wenigsten darüber gemeckert. Und trotzdem sehen die (zumindest bei mir) ordentlich und gepflegt aus. Die stecken das einfach weg, Tag für Tag. 

Hände sind dagegen richtige Sensibelchen. 

Um auf die Frage zurückzukommen: ja schon. Aber eher aus der Perspektive, dass ungepflegte Füße äußerst unattraktiv sind. Da kann der Rest noch so toll sein.
[pfg21p5] (score 1, diepte 0) Ja super geil
[pfg8mq5] (score 1, diepte 0) Ich würde sagen gepflegte Frauen Füße können attraktiv sein. Ich habe jetzt keinen spezifischen Fußfetisch, dass ich voll darauf abfahre aber ich finde sie auch nicht eklig.
[pfggx8f] (score 1, diepte 0) Ne, aber ungepflegte sind vollkommen daneben…. Der gepflegte Zustand sollte die Normalität sein.
[pfghivk] (score 1, diepte 0) Ist mir egal. Ekelhafte Füße würden mir sicher auffallen. Alles andere ist mir egal.
[pfgn07o] (score 1, diepte 0) Mehr als neutral. Füsse sind mir schlicht egal. Es geht nur in die andere Richtung - Hygienemangel (egal an was) ist abstossend.
[pfgnbmb] (score 1, diepte 0) Nein, ich finde Füße generell grindig unabhängig vom Pflegezustand (auch meine eigenen).
[pfi00xn] (score 1, diepte 1) ![gif](giphy|dcJinHQTGlcabfzTbV)
[pfgug2c] (score 1, diepte 0) ... was genau bringt die Frage und deren Beantwortung jetzt irgendjemandem?
[pfh3cqd] (score 1, diepte 0) Ich mag Frauenfüße die gepflegt sind. Wenn die Füße gekonnt eingesetzt werden ist das schon geil.
(18 reacties met lagere score weggelaten)

=== THREAD 1ueuvjy ===
SUBREDDIT: r/FragtMaenner
DATUM: 2026-06-25  SCORE: 0  REACTIES: 84
TITEL: Lieben deutsche Männer Füße oder habe ich einfach Pech?
POST (source_id=post):
(geen tekst)

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[otmuo92] (score 57, diepte 0) Wenn du keine Füße hast, hast du wirklich Pech. Dann, sorry.
[otmxmsw] (score 48, diepte 0) https://preview.redd.it/wzkbg536tb9h1.jpeg?width=931&format=pjpg&auto=webp&s=d959151d06b598a43900d3f4602c29631d204bd7
[otmxced] (score 13, diepte 0) Ja das tun sie.. diese ekeligen… zeig mal deine damit ich dir bestätigen kann dass das total ekelig ist 😠
[otmu8z7] (score 11, diepte 0) Was genau ist hier die Frage?
[otmuhzl] (score 11, diepte 0) Liebe OP,

ist es möglich, dass dein Mann Füße liebt aber du es wiederlich findest und deshalb fragst ob alle Männer diesen Fetisch haben?
[otnushi] (score 8, diepte 1) Wir sollten hier unbedingt das 4-Augen Prinzip einhalten. Ich erkläre mich zusätzlich bereit.
[otmv2bd] (score 7, diepte 1) Fussfetisch?
[otn3ihk] (score 7, diepte 1) Widerlich*
[otmvr1x] (score 7, diepte 0) Lieber arm dran als arm ab.
[otnrgbq] (score 7, diepte 0) Arme haben Arme  
Arme haben Beine  
Beine haben keine Arme  
Arme Beine!
[oto25ba] (score 6, diepte 0) https://preview.redd.it/zrh3cldz0d9h1.jpeg?width=1125&format=pjpg&auto=webp&s=c3a93eda1dbf784264167acd84794f7ec53a91a9
[otnfbr1] (score 5, diepte 2) Ne ne, ich bin eine deutsche Kartoffel und finde Füße absolut widerlich.
[otnuz7d] (score 5, diepte 9 OP) Ich komme nicht Brasil😅 und Brasilianer lachen “kkkk”
[otn3p5u] (score 5, diepte 2) Seltsam ist doof ausgedrückt.. sag lieber was wie "Es ist nicht deins" Jemanden zu verurteilen weil er legale vorlieben hat ist arschig
[otnzeh8] (score 5, diepte 0) Urgs, Füße sind sowas von unsexy und langweilig.
[otnmcx4] (score 4, diepte 3) Warum widerlich? Das ist ja genauso krank wie sie geil zu finden. Füße sind füße und fertig. Ein natürlicher teil des körpers. Nichts besonderes, nicht groß anders wenn von Männern als von Frauen (vor allem die Größe unterscheidet sich hier, aber sonst nicht viel). Ich sehe da nichts geiles dran aber widerlich ist das auch nicht. Wie eine Hand (wobei weibliche Hände schon sehr schön sein können.. aber geil ist auch hier was anderes. Füsse sind nicht schön aber auch nicht hässlich).
[otmzupn] (score 4, diepte 1 OP) Jajajaj
[otmwvhk] (score 4, diepte 0) Kink shaming ? Meine Freundin versteht es auch überhaupt nicht. Sie aber liebt meine Hände. Ich ihre Füße.
[otn26vb] (score 4, diepte 1 OP) Not shaming exactly. I just find it odd in general, but I ask because it has only happened to me with German men. Perhaps it happens because they are generally  more open about sexuality and what they like.
[otn6yqh] (score 4, diepte 0) Die meisten Menschen haben keinen Fußfetisch aber gibt natürlich immer einige Männer die darauf stehen
[otmya9g] (score 3, diepte 2) Eher Fußfetisch.
[otntaew] (score 3, diepte 7 OP) Nein. Ich komme aus Südamerika.
[otmutyu] (score 3, diepte 0) Hast du keine Füße, oder warum fragst du?
[otn10oi] (score 3, diepte 1 OP) Ich habe Füße deshalb frage
[otmv0jf] (score 3, diepte 0) also den fetish hat so etwa 1/5 Tendenz steigend. Ist etwa so wie wenn Frauen auf hände und unterarme stehen. Warum hast du denn jetzt Pech?
[otn5550] (score 3, diepte 4) kann ich so nicht sagen. Ich selber steh nicht drauf, aber ein Freund von mir wusste es z.B. nicht bis er seine erste Freundin hatte.  
Bei Frauen kann es noch andere Gründe haben - starke hände -> starker Mann = ugah bugah "kann mich verteidigen"  
nicht jeder Fetisch ist angeboren und viele können "antrainiert" werden oder entstehen durch kondizionierung. eigentlich ein interessantes Thema wenn man sich damit beschäftig.  
Fuß und hand fetisch hat aber wirklich eine besonders Stellung wegen der neuronalen vernetzung.
[otnlqk6] (score 3, diepte 2) Bin n deutscher Mann, ja.
[otnz6uh] (score 3, diepte 0) Bah. Füße sind mit ABSTAND das unerotischste am menschlicheb Körper
[otobb2v] (score 2, diepte 3) Ist ein Bot-Account.
[otnxtpw] (score 2, diepte 2) Kann es sein, dass du in einem Fußfetisch Club gelandet bist und es nicht gemerkt hast? xD

Es gibt jedenfalls keine besondere Ausprägung dieses Fetisches in Deutschland.
[otn3jim] (score 2, diepte 2) die Region im Gehirn dir für das erkennen von primären und sekundären Geschlechtsmerkmalen zuständig, ist liegt genau neben dem Bereich zum erkennen von Händen und Füßen. Manchmal kommt es da zu "fehlern" und es "vermischt" sich und so kommen dann solche angeborenen Fetische zu stande.
[otn4c18] (score 2, diepte 3) Das ist sehr interessant, das wusste ich noch nicht

Ich hab übrigens sehr große und starke Hände und ich würde behaupten die quote an Frauen die auf hände steht ist größer als fie quote an männern die auf füße stehen
[otnbl9j] (score 2, diepte 3 OP) Das ist interessant. Und nein, ich mag das nicht. Ich mag meine Füße nicht und möchte nicht, dass sie berührt werden, ich bin sehr kitzelig. Das ist nichts für mich.
[otn61o6] (score 2, diepte 0) Das hat mit der Nationalität vermutlich eher wenig zu tun.
[otnaneo] (score 2, diepte 1 OP) Ich mag meine Füße nicht und möchte nicht, das sie berührt werden, ich bin sehr kitzelig. Das ist nichts für mich.
[otnb5gx] (score 2, diepte 2) Fair enough. Also wir halten fest: du hast ein paar Männer kennengelernt, die Füße toll finden und kannst damit nichts anfangen. Gleichzeitig stehen aber defenitiv nicht alle Männer auf Füße. Also kannst du ja einfach das nächste Mal, wenn du nen Mann kennenlernst, fragen, ob ihm das wichtig ist und wenn ja, bist du halt raus. So kannst du dir die spätere Enttäuschung sparen.
[otnlhge] (score 2, diepte 0) Ich steh voll nicht drauf.
[otnti47] (score 2, diepte 0) ne. mich jucken die zwar nicht, aber erotisch finde ich Quanten nicht :D
[otnyaj7] (score 2, diepte 0) keine ahnung, ich bin kein fußfetischist, aber manchmal trifft man welche die ausschließlich darauf abfahren, und ich glaub mein kerl und ich werden keinen solchen mehr daten. ist für uns nicht interessant. ich hab nix davon.
[otogs73] (score 2, diepte 1) Bei 90% aller Menschen schon. Mich eingeschlossen.  
Aber wenn du dann mal eine mit hübschen, gepflegten Füßen erwischt, wird sich deine Meinung um 180° drehen. Ist mir zumindest so passiert.  
Habe dadurch keinen Fußfetisch entwickelt, aber es gab eine Zeit in meinem Leben, da war der schönste Gedanke während der Arbeit, am Abend wieder Füße massieren zu "dürfen". Klingt weird, aber Betroffene werden mir zustimmen.
[oto02l7] (score 2, diepte 0) Definitiv kein deutsches Phänomen.    
Ich selbst finde Füße auch pfui, genauso die meisten anderen Männer welche ich kenne.    
    
Füße sind aber durchaus ein weit verbreiteter Fetisch.
[otnsqbg] (score 1, diepte 2) Ja und die Frage dabei? Völlig unklar.
[otnuls1] (score 1, diepte 5) Dein Kommentar wurde entfernt, weil du **kein Benutzerflair** gesetzt hast.  
Bitte setze erst ein Flair und kommentiere dann erneut.

So richtest du deinen Nutzerflair ein:  
- Mobile (App): Im Subreddit oben auf das Menü (drei Punkte) klicken → „Nutzerflair ändern“.  
- Desktop: Rechts im Seitenmenü findest du die Option „Nutzerflair ändern“.  

Offizielle Hilfe: https://support.reddithelp.com/hc/de/articles/205242695-Wie-erhalte-ich-Nutzerflair

*I am a bot, and this action was performed automatically. Please [contact the moderators of this subreddit](/message/compose/?to=/r/FragtMaenner) if you have any questions or concerns.*
[otns15u] (score 1, diepte 3 OP) Nein
[otnsn90] (score 1, diepte 4) Okay, verstehe bist du Europäerin?
[otnsspc] (score 1, diepte 5 OP) Nein
[otnt0kw] (score 1, diepte 6) Wieso vermute ich, dass meine erste Annahme vermutlich die richtige gewesen ist?  
Asiatin?
[otobgo8] (score 1, diepte 9) Jajaja heißt einfach hahaha auf Spanisch.
[otntxar] (score 1, diepte 5 OP) Ich komme aus Südamerika
[otpp14v] (score 1, diepte 2) vergib mir oh mein großer Herr! Ich schwöre dir stets zu dienen und dir all mein Geld zu geben wenn du mir nur meinen Fehler verzeihen mögest!!!
[otmum2a] (score 1, diepte 0) Is glaub ich irgendwie aus der Meme Kultur entstanden allerdings fand ich Fußtfetischisten bisher immer okay soweit ich Erfahrung sammeln durfte. 🤷‍♂️
[otob9du] (score 1, diepte 2) Ah, tu hablas español también?
[otowpwy] (score 1, diepte 3 OP) Ja, es ist mein Muttersprache
[otmuqxs] (score 1, diepte 1) Dein Kommentar wurde entfernt, weil du **kein Benutzerflair** gesetzt hast.  
Bitte setze erst ein Flair und kommentiere dann erneut.

So richtest du deinen Nutzerflair ein:  
- Mobile (App): Im Subreddit oben auf das Menü (drei Punkte) klicken → „Nutzerflair ändern“.  
- Desktop: Rechts im Seitenmenü findest du die Option „Nutzerflair ändern“.  

Offizielle Hilfe: https://support.reddithelp.com/hc/de/articles/205242695-Wie-erhalte-ich-Nutzerflair

*I am a bot, and this action was performed automatically. Please [contact the moderators of this subreddit](/message/compose/?to=/r/FragtMaenner) if you have any questions or concerns.*
[otmuz15] (score 1, diepte 0) Was genau ist die Frage?

Mehr oder weniger ausgeprägter Fußfetisch ist der mit Abstand häufigste Fetisch schlechthin. Das grenzt auch fast schon daran, zu sagen, manche Männer hätten einen Gesichtsfetisch.
[otmwmgx] (score 1, diepte 0) Also ich stehe überhaupt nicht auf Füße
[otmx0rx] (score 1, diepte 0) fussfetisch hat nicht mit der nationalität zu tun sondern nh verknüpfung im gehirn die als kind gemacht wird wenn du mit füsse in kontakt bist wärend dessen du geil bist
[otmzdxv] (score 1, diepte 0) Manchmal denke ich mir aber dann mache ich und so passiert das dann halt.
[otn1e6f] (score 1, diepte 1) Dein Kommentar wurde entfernt, weil du **kein Benutzerflair** gesetzt hast.  
Bitte setze erst ein Flair und kommentiere dann erneut.

So richtest du deinen Nutzerflair ein:  
- Mobile (App): Im Subreddit oben auf das Menü (drei Punkte) klicken → „Nutzerflair ändern“.  
- Desktop: Rechts im Seitenmenü findest du die Option „Nutzerflair ändern“.  

Offizielle Hilfe: https://support.reddithelp.com/hc/de/articles/205242695-Wie-erhalte-ich-Nutzerflair

*I am a bot, and this action was performed automatically. Please [contact the moderators of this subreddit](/message/compose/?to=/r/FragtMaenner) if you have any questions or concerns.*
[otn1f5t] (score 1, diepte 0) Nicht alle tun das (ich finds zum Beispiel iih), aber ich seh das so wie Ananas auf Pizza. Die Gesellschaft sagt immer iih, aber doch essen es inzwischen extrem viele leute (ich nicht, weil ich Ananas schon immer iih fand) und gefühlt wird beides immer mehr akzeptiert, was mich darauf schließen lässt, dass die Anzahl von Leuten mit solchen Kinks wächst. Also joa es ist ne mischung aus Pech und daraus, dass immer mehr Männer drauf stehen. (Basiert alles auf meinen beobachtungen... ich kenn jetzt keine Studie dazu)
[otncioc] (score 1, diepte 1 OP) I ask because all the ones that I’ve talked to/met were German
[otn7qc0] (score 1, diepte 1 OP) I ask because all the ones that I’ve talked to/met were German
[otn98o2] (score 1, diepte 0) Wieso hast du Pech? Ist es denn schlimm, wenn ein Mann deine Füße mag?

Und nein, ich mag Füße jetzt nicht mehr als Hände, aber ich bin auch nicht deutsch /s
[otnji4n] (score 1, diepte 0) Nein, ein Kumpel von mit mag die sehr
[otnko7s] (score 1, diepte 0) Was ist der Kontext?

Ich finde Füße sehr nice aber sind ja nicht alle so
[otnliah] (score 1, diepte 1 OP) Ich frage weil alle mit denen ich gesprochen habe und die Füße mögen Deutsche sind
[otnlnmp] (score 1, diepte 2) Und du magst nicht, wenn Männer Füße mögen oder wie?
[otnmai2] (score 1, diepte 3 OP) Genau
[otnnsn8] (score 1, diepte 4) Also ich denke es wird genügend deutsche Männer geben, welchen Füßen völlig egal ist.


Warum gefällt dir das eigentlich nicht?
[otnsbyd] (score 1, diepte 5 OP) Ich mag meine Füße nicht und möchte nicht, das sie berührt werden, ich bin sehr kitzelig. Das ist nichts für mich.
[otnllax] (score 1, diepte 1 OP) Bist du Deustche?
[otnpxq8] (score 1, diepte 0) Viele Frauen auf Hände, viele Männer auf Füße, ist doch nicht schwer zu verstehen
[otntjzo] (score 1, diepte 0) Pech
[otnziln] (score 1, diepte 1 OP) Agree 100%
[otoglqy] (score 1, diepte 0) Fand Füße noch nie toll, und wenn eine Frau versuchen sollte ihre Füße an meinen Lörres zu halten zeige ich ihr die Türe.
[otohzea] (score 1, diepte 0) Beweis Nummer 1231248 warum man sich Frauen nicht öffnen sollte und "Ehrlichkeit" nicht immer die beste Wahl ist. Man(n) gibt seinen Fetisch zu und wird dafür verurteilt und ekelhaft gefunden.
[otn0mh9] (score 0, diepte 1 OP) Ich habe kein Mann. Ich spreche über meine Erfahrungen mit deutschen Männern. Ich finde es merkwürdig, weil ich keine Füße mag.   
PD: Es tut mir leid, wenn es viele grammatikalische Fehler. Deutsch ist nicht meine Muttersprache.
[otnnzoc] (score 0, diepte 2) Bist du deutsche?
[otnun10] (score 0, diepte 8) Aus Brasilien, das jajaja verrät dich 😉
[otntayl] (score 0, diepte 4) Wo kommst du her?
(4 reacties met lagere score weggelaten)

=== THREAD 1tbvklb ===
SUBREDDIT: r/FragtMaenner
DATUM: 2026-05-13  SCORE: 0  REACTIES: 84
TITEL: Würdet ihr Schuhe oder Einlagen tragen, die euch größer erscheinen lassen?
POST (source_id=post):
Da hier gestern die Frage nach falschen Größenangaben auf Dating Apps aufkam...

Also bewusst einen objektiv falschen Wert angeben ist ja die eine Sache, aber würdet ihr in Betracht ziehen, Schuhe/Einlagen zu nutzen, die euch zu 5-10 zusätzlichen cm verhelfen, ohne dass man eurem Schuhwerk das ansieht (also keine offensichtlichen Plateauschuhe)? 

Sagen wir, wenn ihr auf eine Party geht oder auf irgendein Datingevent, euch das vielleicht ein bisschen mehr herausstechen lässt und ihr gerne eine Frau abschleppen würdet. Käme das für euch grundsätzlich in Frage? Und inwieweit findet ihr ist das vergleichbar mit all den üblichen Maßnahmen, mit denen Frauen sich für solche Anlässe attraktiver machen?

Sehr interessant wäre natürlich auch zu erfahren, ob jemand das vielleicht sogar schon einmal ausprobiert hat und wie die Erfahrung war.

Frauen dürfen auch gerne kommentieren, was sie davon halten.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[oljhd9d] (score 17, diepte 0) Ich bin zu sehr über 2 Meter heiß im dies zu verstehen.
[oljisq0] (score 10, diepte 0) https://preview.redd.it/8e6t8izgvv0h1.png?width=1069&format=png&auto=webp&s=930870130d611ae1d2e7665161481657a6df112d

Ich persönlich trage diese bad boys!
[olji9vm] (score 8, diepte 0) meinst du jetzt einlagen in den schuhen oder der unterhose?
[oljhzde] (score 7, diepte 0) Ne, ich bin mit meinen 1,83m zufrieden, noch grösser muss ich nicht sein bzw wirken.
[olji0ov] (score 6, diepte 0) Deswegen immer in der Sauna treffen.
[oljimff] (score 6, diepte 1 OP) Mir ging es um Schuhe in der Unterhose
[oljhnp8] (score 5, diepte 0) Never, find ich oberpeinlich. ABER ich bin auch groß.
[oljj79a] (score 5, diepte 0) Niemals. Außer du möchtest mit Schuhen mit ihr ins Bett steigen. 

Ich bin 1,70m. Meine erste Freundin (wir waren beide knapp 20)  war 1,82m und sie hat mich ausgesucht. 
Wir wurden oft angestarrt, das hat uns aber nur stärker gemacht. Die Beziehung hielt eine ganze Weile. 

Such dir eine Partnerin die dich so nimmt wie du bist. Der Rat ist so alt wie wahr.

Versuche nichts an dir zu ändern, was du nicht in 5 Minuten ändern kannst, schon gar nicht für andere. 

Glaubst Du, du kannst in einer Partnerschaft glücklich werden, wenn sie auf größere Kerle steht? Du hättest immer sie Sorge, dass sie dich für einen größeren Kerl verlässt.
Wenns dann wirklich passiert, ist aus deinem kleinen Komplex ein großer geworden. 
Tu Dir das nicht an.
[olkaiqf] (score 4, diepte 0) Fände ich seltsam und ich würde wahrscheinlich kein 2.Date machen.  

Nicht weil er ohne kleiner ist, sondern zu unsicher mit sich. Lieber ein selbstbewusster Short King als jemand der denkt ich bin so oberflächlich und sortiere nach Größe aus.
[oljhw9v] (score 3, diepte 1) Möchtest du beim Dating nicht noch mehr herausstrecken? 

Ne, ich wäre dann auch bei 2+ m. Ich bin froh gerade so durch jede Tür zu kommen.
[oljisp9] (score 3, diepte 2) Die Person ist sehr groß und hat Probleme lit so mancher Türe. Und möchte insbesondere bei dating  ob dieses sehr sehr großen Körpers nicht noch mehr auffallen
[oljmj8j] (score 3, diepte 2) Ich bin aus Österreich und auch häufig in Ungarn & Spanien in jedem davon Bin ich mit 1,83m überdurchschnittlich groß. Das es immer mal wieder jemand größeres gibt stört mich nicht. Ich fände es nicht schön, wenn ich noch größer wäre, dann müsste ich mich noch mehr zu meiner 1,67m großen frau runterbücken.
[oljiyxf] (score 3, diepte 0) Bin 1,74m und würde sowas nicht tragen.
[oljkl2m] (score 3, diepte 0) Wie alle Männer hier 1,9 oder gar über 2 groß sind.

Bin auch nur 1,80 aber würde das nicht tragen.

Warum auch, die Frau die mich so nicht akzeptiert sollte sie es tun nur weil ich größer wirke, die will ich doch garnicht
[oljhirg] (score 2, diepte 1) Klar, einige Politiker tragen das, in den USA aber auch der Franzose, den sie neulich verknackrt haben
[oljigli] (score 2, diepte 3 OP) Fragst für einen Freund oder? Falls du diese Googlemaschine bedienen kannst, bin ich sicher, dass er fündig wird.
[oljhkcf] (score 2, diepte 1 OP) Doch natürlich, warum sollte es so etwas nicht geben?
[oljjmlu] (score 2, diepte 2) Das waren wohl zu viele Ebenen.
Es war eine krude deutsch Übersetzung des [peasant joke memes ](https://en.meming.world/wiki/Peasant_Joke) nur umgemünzt auf die Größe. 

Sehr holprig, gebe ich zu
[oljll4j] (score 2, diepte 1) >Als fast 2m Mensch kommt mir das absurd vor.

Naja du bist ja auch nicht gerade die Zielgruppe
[oljj5ff] (score 2, diepte 0) Frauen tragen auch High Heels also finde ich es nicht schlimm aber ist halt nicht der Norm in unserer Gesellschaft also musst du mit herablassenden Kommentaren rechnen.
[oljjn09] (score 2, diepte 0) Nein. Bin 1,69m und hab kein Problem mit meiner Größe. Hohe Schuhe/Einlagen kommen bei mir nicht in Frage, finde es eher lächerlich.
[oljjzh7] (score 2, diepte 0) Ja
[oljkbkk] (score 2, diepte 0) Nein bin 1,65 hatte noch nie eine freundin oder so aber wenn ich das machen muss um eine zubekommen kann die gerne bleibe wo der Pfeffer wächst 😂
[oljntb3] (score 2, diepte 0) Ist das nicht Quatsch, wenn man(n) nicht für den Rest seines Lebens immer und überall Schuhe tragen will? Denn spätestens wenn die Schuhe ausgezogen werden ist er ja wieder kleiner?

Ich halte aber auch als Frau nicht viel davon, sich fürs Dating zu verstellen - früher oder später kommt ja die Wahrheit sowieso ans Licht 🤣
[olk6yv1] (score 2, diepte 2) Nö. Auch keine High Heels... Also ich bin tatsächlich wie ich bin 🤷🏼‍♀️
[oljhbb0] (score 1, diepte 0) Sowas gibt es doch gar nicht oder?
[olji6uz] (score 1, diepte 2) Wo kauft man sowas?
[oljinly] (score 1, diepte 4) Ja, tatsächlich. Bin selbst 1,94 m und recht zufrieden mit der Größe.
[oljinw3] (score 1, diepte 3) Keine Ahnung, Spezialanfertigung? neurose24.de?
[oljj0r2] (score 1, diepte 3) Elevateshoes.de

Zb
[oljjfrc] (score 1, diepte 4) Nichts für Leute mit großen Füßen. Nur bis 46 ist echt schon lächerlich. :D
[olji9kl] (score 1, diepte 2) Bin seit 2009 glücklich mit der selben Frau, und sie wusste nicht mal wie groß ich bin nachdem wie und in chats kennen gelernt haben. Hihi
[oljl7q4] (score 1, diepte 4) Ok , ich wollte nur helfen.
[oljnzru] (score 1, diepte 5) Du hast das skin vor den bearbeiten richtig verstanden. Der über dir hat halt die Lesekompetenz von 3 Metern Feldweg
[oljnu5u] (score 1, diepte 4) Da war ein Wort falsch. Hat halt Autokorrektur verbockt und ich habe nicht nach gelesen.
[oljnb9k] (score 1, diepte 1) "Hey, kannst du bei der Gelegenheit das Laub aus der Dachrinne pusten? Danke!"
[oljibv6] (score 1, diepte 1 OP) Dann wäre allerdings die Frage nach der Vergleichbarkeit zu Frauen interessant, sind Frauen mit pushenden BHs auch oberpeinlich? Vielleicht sogar schon die, die Makeup tragen?
[oljilgc] (score 1, diepte 2) Ich trag weder BH noch Makeup, frag mal Frauen, die das betreffen könnte. Aber Push-Ups find ich auch recht peinlich, ja. Irgendwann fällt der BH oder die Schuhe werden ausgezogen, wie peinlich wird das denn dann?
[oljhrwo] (score 1, diepte 1) Dein Kommentar wurde entfernt, weil du **kein Benutzerflair** gesetzt hast.  
Bitte setze erst ein Flair und kommentiere dann erneut.

So richtest du deinen Nutzerflair ein:  
- Mobile (App): Im Subreddit oben auf das Menü (drei Punkte) klicken → „Nutzerflair ändern“.  
- Desktop: Rechts im Seitenmenü findest du die Option „Nutzerflair ändern“.  

Offizielle Hilfe: https://support.reddithelp.com/hc/de/articles/205242695-Wie-erhalte-ich-Nutzerflair

*I am a bot, and this action was performed automatically. Please [contact the moderators of this subreddit](/message/compose/?to=/r/FragtMaenner) if you have any questions or concerns.*
[oljhvdh] (score 1, diepte 0) Ich bin 191 daher weniger dazu geneigt, ich trage aber sowieso barfußschuhe wo ich minimal Sohle will. Also nein
[oljhwtp] (score 1, diepte 0) Als fast 2m Mensch kommt mir das absurd vor. Aber ich weiß wie oberflächlich die Welt am Ende ist und würde es vermutlich machen, wenn ich Probleme mit der Größe hätte. 

ABER: es fördert eher die Unzufriedenheit mit sich selbst und die strahlt man trotzdem aus. 

Ich kenne Männer, die kleiner als der durschnitt sind, die Selbstzufriedenheit und Charisma beherrschen und keine große dieser Welt kann das kompensieren. Ich selbst besitze weder noch und da helfen mir meine fast 2m auch nicht weiter, wenn keiner mit mir reden will.
[oljj5ge] (score 1, diepte 1) Bin ebenfalls 1,83m und empfinde mich in Deutschland als etwas zu klein. 2-3cm größer wäre perfekt
[oljwgdm] (score 1, diepte 2) Statistisch bist du größer als der Durchschnitt.
[oljoeoy] (score 1, diepte 2) da hab ich größe 46 EINHALB!
[oljihru] (score 1, diepte 1) Dein Kommentar wurde entfernt, weil du **kein Benutzerflair** gesetzt hast.  
Bitte setze erst ein Flair und kommentiere dann erneut.

So richtest du deinen Nutzerflair ein:  
- Mobile (App): Im Subreddit oben auf das Menü (drei Punkte) klicken → „Nutzerflair ändern“.  
- Desktop: Rechts im Seitenmenü findest du die Option „Nutzerflair ändern“.  

Offizielle Hilfe: https://support.reddithelp.com/hc/de/articles/205242695-Wie-erhalte-ich-Nutzerflair

*I am a bot, and this action was performed automatically. Please [contact the moderators of this subreddit](/message/compose/?to=/r/FragtMaenner) if you have any questions or concerns.*
[oljiiv8] (score 1, diepte 0) Sähe ich nichts verwerfliches dran. Beim Dating ist schließlich kaum jemand ehrlich.
[oljin2c] (score 1, diepte 1) Dein Kommentar wurde entfernt, weil du **kein Benutzerflair** gesetzt hast.  
Bitte setze erst ein Flair und kommentiere dann erneut.

So richtest du deinen Nutzerflair ein:  
- Mobile (App): Im Subreddit oben auf das Menü (drei Punkte) klicken → „Nutzerflair ändern“.  
- Desktop: Rechts im Seitenmenü findest du die Option „Nutzerflair ändern“.  

Offizielle Hilfe: https://support.reddithelp.com/hc/de/articles/205242695-Wie-erhalte-ich-Nutzerflair

*I am a bot, and this action was performed automatically. Please [contact the moderators of this subreddit](/message/compose/?to=/r/FragtMaenner) if you have any questions or concerns.*
[oljipob] (score 1, diepte 0) Würd ich eher peinlich finden als Mann
[oljiuwh] (score 1, diepte 0) Würde ich eher peinlich finden als Mann
[oljj4la] (score 1, diepte 0) Nein, aber mit 1,97 wohl auch eher nicht die Zielgruppe der Frage
[oljkhqe] (score 1, diepte 1 OP) Ich persönlich habe mit Größe eigentlich kein Problem, habe es über die 1,80 geschafft.

Als Einstieg zu einer Partnerschaft bzw zu einem Date mit ernsten Absichten fände ich es auch albern.

Aber wenn ich einfach nur eine aufreißen wollte, und mir dadurch bessere Chancen ausrechnen würde? Joa dann wärs vielleicht ne Option.
[oljjnp5] (score 1, diepte 0) Sehe kein Problem damit, wer es will soll es machen. 

Ich bin selbst aber so groß, dass ich ganz gezielt flache Schuhe kaufe, weil ich nicht noch größer sein will.
[oljjpjj] (score 1, diepte 0) Bin 1,9m und achte trotzdem drauf Schuhe mit dicker sole zu kaufen, in meinem Fall 4cm
[oljk03j] (score 1, diepte 0) Nein.
Aber auf Daring Apps Zahlen beschönigen ist ok, das ist "Die Schminke für den Herren".
[om3761f] (score 1, diepte 1) Bei dem "Make-Up für Männer" denke ich immer zuerst an einen guten Haarschnitt
[oljkinp] (score 1, diepte 0) Zu ganz speziellen Anlässen eventuell. Ansonsten seh ich kein Grund.
[oljlc8x] (score 1, diepte 0) Schätze jenseits 3-4 cm ist bei Anfängern Schicht im Schacht, mit "unauffällig".

Würde mir sowas antun, wenn größere Frau vorhanden, für besondere Anlässe.
[oljlh6y] (score 1, diepte 0) Zu mir sagte mal ein Mann von 1,64m: "Jeder Mann hat *zwei Meter* bekommen. Und jetzt kommst Du..."  
Zur Frage: Niemals. An *den* Spruch werd ich mich ewig erinnern - und bin sehr gern "nur" 1,82m hoch.😅
[oljm8s4] (score 1, diepte 0) Nein
[oljmsjk] (score 1, diepte 0) Ich trage platforms auf goth und Techno Events. Sonst, nö ist mir egal. Wenn es andere Leute stört dass ich klein bin. Ist das nicht mein Problem :P
[oljn423] (score 1, diepte 0) Mit diabetischem Fußsyndrom muss ich das sogar.
[oljoxfp] (score 1, diepte 1 OP) Für ernsthaftes Dating fände ich es auch komisch. Aber um eine Frau auf einer Party aufzureißen, wieso nicht? Sobald es ins Bett geht, ist Größe dann eh egal. Also Körpergröße zumindest lul
[oljtss5] (score 1, diepte 1) Trägst du Make Up?
[oljodmw] (score 1, diepte 0) Wenn der Hintergrund ist, größer erscheinen zu wollen finde ich es peinlich...nein. außerdem läuft es sich unbequemer.
[oljq2nl] (score 1, diepte 0) nö, wer sein Leben mit meinen ehrlichen 1.75 verbringen möchte, ist willkommen, der Rest interessiert mich nicht. Ich verstelle mich nicht für irgendwen.
[oljqkvv] (score 1, diepte 0) Bringt dir ja nichts, da es früher oder später rauskommt. Das schlimme ist aber das es Menschen gibt, die sich freiwillig die Beine brechen und eine qualvolle Prozedur durchmachen, nur für ein paar Zentimeter. Also einfach lernen damit zu leben! Es gibt definitiv schlimmeres!
[oljs05a] (score 1, diepte 0) Nein. Ich käme mir wie ein Betrüger vor.
[oljtqzq] (score 1, diepte 0) In einer fairen Welt wäre das völlig akzeptabel. Frauen "tunen" ihr Aussehen mit künstlichen Mitteln auch permanent. 

Nur von Männern wird viel mehr Ehrlichkeit verlangt.
[oljum23] (score 1, diepte 0) Nö. Wenn eine Frau mich nur deshalb mag weil sie mich für größer hält als ich bin, verstehe ich nicht warum wir eine Beziehung führen sollten

Das weibliche Äquivalent dazu wäre wohl Schminke und es stört mich nicht wenn Frauen die benutzen, aber der Unterschied dabei ist dass Schminke nicht dazu da ist um zu täuschen. Außerdem glaube ich dass ich die meisten Frauen attraktiver fände wenn sie keine tragen
[oljv1rm] (score 1, diepte 0) Nein. Ich bin1.76cm, was viele als klein betrachten, aber ich hatte immer Erfolg bei Frauen, also scheint es nicht wirklich ein Problem zu sein.
[oljwb8e] (score 1, diepte 0) Bin 182 und nein. Kenn auch genug die unter 175 und sowas weder machen, noch brauchen.
[olk0vw2] (score 1, diepte 0) ja, ist nichts verwerfliches dabei, aber mehr als 2cm sind da doch nicht drin. Kannst ja nicht zu jederzeit sone art Laufschuhe tragen und bei normalen sneakern is vermutlich schon bei 1cm schluss.
[olk743p] (score 1, diepte 0) Bin 1,72 und würde das niemals machen... Ist doch eh nur albern. Wenn ihr das so wichtig ist, dann sieht sie es ja spätestens, wenn ich mal die Schuhe ausziehe.
[olkebvd] (score 1, diepte 0) Auf jeden Fall, hatte ich auch schon, waren aber sau unbequem
[olknb7d] (score 1, diepte 0) nein ich bin schon 1,90
[olkq54n] (score 1, diepte 1) Dein Kommentar wurde entfernt, weil du **kein Benutzerflair** gesetzt hast.  
Bitte setze erst ein Flair und kommentiere dann erneut.

So richtest du deinen Nutzerflair ein:  
- Mobile (App): Im Subreddit oben auf das Menü (drei Punkte) klicken → „Nutzerflair ändern“.  
- Desktop: Rechts im Seitenmenü findest du die Option „Nutzerflair ändern“.  

Offizielle Hilfe: https://support.reddithelp.com/hc/de/articles/205242695-Wie-erhalte-ich-Nutzerflair

*I am a bot, and this action was performed automatically. Please [contact the moderators of this subreddit](/message/compose/?to=/r/FragtMaenner) if you have any questions or concerns.*
[oll8igd] (score 1, diepte 0) Ne. Wer ein Problem damit hat, dass ich klein bin, der passt nicht zu mir. Und viel Unterschied würde das bei meinen 1,68m jetzt auch nicht machen, lol
[oll9q28] (score 1, diepte 0) Ich bin regelmäßig die größte Person im Raum mit meinen knapp 1,90, und muß mich unter allen möglichen Gegenständen in dieser Zwergenwelt hinwegducken - das letzte, was ich da brauche, ist noch größer zu sein.

Wenn ich noch mehr herausstechen will, binde ich mir einfach einen Strang Blink-LEDs um den Schädel.
[ollknyl] (score 1, diepte 1) Ahmen Bruder. 😎
[olldo5i] (score 1, diepte 0) Nein. Mit 16 have ich vielleicht solche Überlegungen angestellt, aber irgendwann bin ich zu dem Schluss gekommen, das es viel zu anstrengend ist, anderen dauerhaft irgendwas vorzuspielen.
(11 reacties met lagere score weggelaten)

