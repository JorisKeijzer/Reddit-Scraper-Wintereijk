# Label-batch batch_0200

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
Schrijf het resultaat naar `batch_0200.labels.json` in dezelfde map, als JSON-lijst:
`[{"post_id": "...", "label": {...ThreadLabel...}}, ...]`, één item per thread
(4 threads: 1v1sxey, 1xl7ll5, 1np262e, jumdlk).
Importeer daarna met: `python -m vocscraper import-labels`

=== THREAD 1v1sxey ===
SUBREDDIT: r/FragtMaenner
DATUM: 2026-07-20  SCORE: 0  REACTIES: 78
TITEL: Wie viele von euch kleinen Kerlen haben Einlagen für die Schuhe um größer zu sein?
POST (source_id=post):
Habe einen kleineren Bekannten der so Einlagesohlen hat um ein paar Zentimeter größer zu sein. Habe davor noch nie davon gehört, wie üblich ist das? Bringen die etwas?

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[oypu1sd] (score 31, diepte 0) Wenn er sich damit wohlfühlt, dann soll er das machen. Ich wäre zwar auch gerne größer aber stehe dazu, dass ich klein bin.
[oypv4he] (score 26, diepte 1) >aber stehe dazu

Jo klar. Wenn du sitzen würdest, wärst du ja noch kleiner!
[oypy50n] (score 24, diepte 0) Ich will eine finden die mich so mag wie ich bin. Wenn's an denn 2-3cm Körpergröße scheitert war's eh die Falsche.
[oypumrj] (score 12, diepte 1) Einfach High Heels tragen.
[oypu1bp] (score 11, diepte 0) 2-3 cm bringen die vllt. aber irgendwann sehen deine Schuhe halt komisch hoch aus. Einfach Schuhe mit dicker Sohle tragen, hat doch den selben Effekt.
[oypuj3c] (score 9, diepte 1) Mit Schuhen und früh am Morgen sind es doch auch so schon 2-3cm extra.
[oypucbh] (score 8, diepte 0) Komischer Gedanke:

Ich weiß, das Makeup nicht lügen ist. Sich 2 CM auf Tinder größer machen ist lügen. 

Wenn man dann aber Einlagen trägt und das angibt auf Tinder (die größe mit Einlagen)...ist das dann auch noch lügen? Oder ists dann OK?

Das macht alles gar kein Sinn mehr...
[oyq1qe1] (score 8, diepte 1) That's the spirit!
[oypu2uj] (score 7, diepte 0) So leude ...
[oypywuo] (score 7, diepte 1 OP) Nicht jeder hat dein paar Schuhe
[oypuzg1] (score 6, diepte 1) Immerhin so groß, dass stehen einen Unterschied macht.
[oypv8sy] (score 6, diepte 1) woll mer mal ne runde?
[oyq0z30] (score 6, diepte 2) Hab nen Blutpenis, das sind morgens locker 8cm mehr.
[oypupg1] (score 6, diepte 0) Ich bin 183 und habe einlagen mit denen ich 186 bin plus 1-2cm von der Schuhsohle… die einlagen sind aber orthopädisch.. dennoch großer unterschied 😂
[oypvc80] (score 5, diepte 2) Na ernsthaft, ein paar ordentliche Boots sehen gut aus und bringen genau so viel, nur ohne extra Einlagen.
[oyq2zrz] (score 5, diepte 4) Nee, aber kennst du diese Stapelbecher für Kinder?
[oyptr4q] (score 4, diepte 1 OP) Gute Nacht
[oypttyh] (score 3, diepte 1) Sind wir schon ueber deiner Bettchen Zeit ?

( ͡⌐■ ͜ʖ ͡■)
[oypuh5z] (score 2, diepte 1) Oh wie unfair!
[oypwjb0] (score 2, diepte 3) Allein wie oft man sich den Kopf irgendwo random anstößt, oder dass man im Hotel nicht ins Bett passt, auf keinen Sitz im Zug, oder Flugzeug passt.. im Auto geht’s bei mir meistens, wobei ich nicht wissen will, was bei einem Unfall mit meinem Kopf passiert. Usw. Usf.
[oyq39n8] (score 2, diepte 3) Es geht nicht um die Vorteile meiner. Es geht um die Dosen die du abschleppst ohne was tun zu müssen.
[oyq2ilf] (score 2, diepte 3) 8cm mehr? Rollst du den auf wie eine Jalousie?
[oyq3ivs] (score 2, diepte 5) Hahaha sehr geil!
[oyq12gg] (score 2, diepte 1) Ist ok. Fotos mit Make-up und push up sind ja auch ok.
[oyq297o] (score 2, diepte 1) Ganz ehrlich.. Makeup und die üblichen Fotofilter machen meiner Meinung nach viel mehr aus. Nicht zwingend zum Besseren. Die meisten Menschen können nicht Mal einschätzen was 180cm ist. Aber Makeup und Filter auf Fotos (oder inszenierte Fotos) beeinflussen andere sehr stark.
[oyu748s] (score 2, diepte 1) Ich kenne einen Fall, wo es eine Familie so nicht geben würde, wenn er nicht 5cm im Tinder-Profil geschummelt hätte.
[oyxa4jf] (score 2, diepte 1) amen :D
[oyu7c0y] (score 2, diepte 1) Zum küssen?
[oyv16hg] (score 2, diepte 2) Da gingen sogar ganz andere Sachen im Stehen...
[oytprkc] (score 2, diepte 0) Ich hab Einlagen damit ich keine Schmerzen beim Laufen habe.
[oyutwj4] (score 2, diepte 0) Ich bin ja zum Glück nicht nur klein, sondern auch fett und hässlich. Sehe keinen Grund, Geld für einlagen auszugeben.
[oypx5af] (score 1, diepte 3) Selbst mit Sneakern sind es doch schon locker 1,5cm. Irgendwas an Sohle muss ja da sein.

Mich hat vor 25 Jahren auf dem Kuhkaff jemand vermessen, als ich meinen ersten echten Perso beantragt habe, Abends, und mit Socken. Demnach bin ich offiziell 169cm groß. Gerade nachgemessen, eigentlich sind es 172cm.
[oyvwixm] (score 1, diepte 4) Ich habe meinen ersten Perso mit ~13 bekommen. Die Größe wurde seitdem beim Erneuern jedes mal übernommen. Auch auf expliziten Hinweis hat es die Damen beim Beantragen nicht interessiert, hauptsache das Foto ist aktuell.
[oyvxle1] (score 1, diepte 5) Ich denke, man kann das auch nachtragen bzw. abändern lassen. Im Perso ist es ja tatsächlich wichtig wie ich finde - nicht dass am Ende jemand meine Leiche findet, und die Polizei dann sagt, "das kann unmöglich diese Person sein, laut Perso müsste er viel größer sein".

Worauf ich hinaus wollte, ist, dass ich im Alltag eben 3cm größer bin, als was man damals sehr exakt versucht hat, nachzumessen.
[oyr9ods] (score 1, diepte 2) Das ist mit allem Mitteln zu vermeiden. Ein echter Alpha steht immer (im doppelten Sinne) /s

Sorry, der musste sein, bei den ganzen Alpha Typen, die es anscheinend leider in meiner Größenordnung gibt.
[oypurze] (score 1, diepte 2) Wieso denken viele, dass groß sein nur Vorteile hat?  
Das ist Quatsch.
[oypvtcc] (score 1, diepte 3) Denke ich nicht. Es gibt einen Sweetspot zwischen 1,80 und 1,95 - drunter und drüber ist scheiße, aus verschiedenen Gründen
[oyq3xe5] (score 1, diepte 4) Ich bin über 1,95 und kann dir versichern, dass es einige Nachteile gibt
[oyq3qnr] (score 1, diepte 4) Fair point... vorausgesetzt du bist darauf aus, ist aber nicht jeder große Mensch
[oyq4zq1] (score 1, diepte 5) Ich weigere mich alle über einen Kamm zu scheren aber so scheint es die Mehrheit zu sein. 

In meiner jugend hatte ich einen Kumpel den ich über drei Ecken kennen gelernt hab. Der junge konnte gerade so Schuhe binden ohne Hilfe. Das war's aber auch. Massenhaft Mädels hat der abgeschleppt. Ohne Witz! 
Ich habe mich echt verarscht gefühlt...
[oyq5q6b] (score 1, diepte 6) Ich hatte auch ne wilde Jugend, da ist die Größe wirklich ein Vorteil...  
Aber das gibt sich mit der Zeit
[oyq5ywx] (score 1, diepte 1) Schuhe, die sich in den Boden bohren, vielleicht?
[oyq6peu] (score 1, diepte 2) Da ich mit dem Alter immer fetter werde passiert das vmtl bald von allein
[oyq93so] (score 1, diepte 1) Äss dass was wirsch, nix bisch scho lang
[oyq2f5b] (score 1, diepte 3) Im Winter wenn das Bad nicht vorgeheizt ist, kein Problem.
[oyq83m0] (score 1, diepte 4) Ich dafür sind die Schuhe da. Dann ist der Boden nicht so kalt.
[oytflc7] (score 1, diepte 1) Wer sich ne Tonne Make Up ins Gesicht klatschen muss um klarzukommen, der ist genau so ein trauriger Fake wie der Schuhkomplexler.
Das gibt sich nix.
[oypuo5o] (score 1, diepte 0) Quatsch (bin 1,58)
[oypv3f5] (score 1, diepte 0) Bringt nicht so viel, nur ein paar Zentimeter. 

Ist eher weniger verbreitet, meiner Wahrnehmung nach. Aber wem es gefällt?
[oypx03l] (score 1, diepte 0) Auch kleine Töpfe finden irgendwann ihren Deckel.
[oypxs1c] (score 1, diepte 0) "Kerle" sagen irgendwie nur Mandys aus dem Block
[oywyl37] (score 1, diepte 2) Kann ich schon glauben. Aber sollte viell. eher den Leuten zu denken geben, die da eine strikte Grenze ziehen.
[oyq09cq] (score 1, diepte 0) Hab ich nie...werde ich auch nie. Ich hab damit aber auch kein Problem, klein zu sein
[oyq0b79] (score 1, diepte 0) Ich trag aus orthopädischen Gründen welche, aber ja, man sieht dadurch tatsächlich größer aus, obwohl die Körpergröße die gleiche bleibt
[oyq1h63] (score 1, diepte 0) Überhaupt nicht üblich. Völliger Schwachsinn sowas.
[oyq2pyl] (score 1, diepte 0) Ich bin 170cm groß, aber so ists halt. Mit so Einlagen wird das mit dem Selbstvertrauen safe nicht besser, würde mich wie nen Imposter fühlen
[oyqm976] (score 1, diepte 0) Ein zweiter Ragebait Post von einem 1 Monat altem Account.
[oys84gv] (score 1, diepte 0) Mir hat ein kleiner Typ mal gesagt, dass alle Männer gleich groß sind und die Differenz in der Hose geklärt wird.
[oyti7r8] (score 1, diepte 1) "Jeder Mann hat zwei Meter. Wie er sie verteilt ist seine Sache "
[oytu852] (score 1, diepte 0) Socke in der Hose bring imho deutlich mehr
[oyv4wc4] (score 1, diepte 1) Dein Kommentar wurde entfernt, weil du **kein Benutzerflair** gesetzt hast.  
Bitte setze erst ein Flair und kommentiere dann erneut.

So richtest du deinen Nutzerflair ein:  
- Mobile (App): Im Subreddit oben auf das Menü (drei Punkte) klicken → „Nutzerflair ändern“.  
- Desktop: Rechts im Seitenmenü findest du die Option „Nutzerflair ändern“.  

Offizielle Hilfe: https://support.reddithelp.com/hc/de/articles/205242695-Wie-erhalte-ich-Nutzerflair

*I am a bot, and this action was performed automatically. Please [contact the moderators of this subreddit](/message/compose/?to=/r/FragtMaenner) if you have any questions or concerns.*
[oyvx72z] (score 1, diepte 0) Also ich habe Einlagen weil ich Knick-Senk-Spreiz-Füße habe, also ein Fall für Orthopäden und entsprechende orthopädische Einlagen, mit denen kann ich auch ohne Probleme lange Strecken laufen (wofür ich sie halt vor allem brauche).  
Ich würde mich niemals hinstellen und solche Einlagen kaufen um größer zu wirken, das fände ich persönlich nicht ehrlich oder mit mir vereinbar, denn wer mich wegen meiner Größe (1,65m) ablehnt, die Person passt weder im Freundeskreis noch als Partnerin zu mir.
[oywzxf9] (score 1, diepte 0) Ja natürlich bringen die was, nennt sich Haltungsschäden.
[oypu0ki] (score 0, diepte 0) Schwöre niemand hahahha als ob
[oyxaaag] (score 0, diepte 1) komische welt in der du lebst, natürlich ist makeup lügen in gewisser hinsicht. nur eben eine lüge die man offen im gesicht trägt.
[oypul0h] (score 0, diepte 0) Ich hab Einlagen gegen Plattfuß und es hilft sehr gut gegen Schmerzen in den Füßen. Keine Ahnung, ob ich dadurch größer aussehe.
[oypygl8] (score 0, diepte 0) Völliger Blödsinn. In meinen Schuhen wäre gar kein Platz für "ein paar Zentimeter" dicke Einlagen. Vermutlich ni
chtmal für einen.
[oyq0axm] (score 0, diepte 0) Da gabs mal so einen Manosphere Typ (glaub Ami) der immer irgendwie halb rum geschrien hat beim erzählen. Bin da über ein Video von dem gestolpert in dem er kleineren Männern Tips gegeben hat. Da kam unter anderem so dicke New Rock Boots oder wie die heißen, dazu noch Einlagen. Das war schon komisch, aber dann kam er noch mit Frisurentipps an, dass man sich die Haare so hin föhnen soll dass sie halt aufm Kopp auch nochmal 4-5 cm hoch sind. Das sah viel zu komisch aus, als daß man das hätte ernst nehmen können 🤭 glaub ohne Einlagen ist echt besser, dazu zu stehen macht attraktiver.
[oysj80s] (score 0, diepte 0) Wünschte ich bräuchte welche, manchmal. 1,98m ist auch nicht immer ganz so toll.
[oytfbwl] (score 0, diepte 0) Hört sich ziemlich peinlich an.
Also nein.
[oythuyb] (score 0, diepte 0) Ich bin ein 50-jähriger Mann mit 1,65m. 
Meine größte Ex-Freundin war 1,89.
Wozu sollte ich solche Einlagen brauchen?
[oytqb2i] (score 0, diepte 0) hahaha was? Vielleicht hilft da mehr, selbstbewusster durchs Leben zu gehen als 2 cm mit Einlagne rauszuholen.
[oyucls8] (score 0, diepte 0) Ich wäre gerne noch kleiner. Unter 170. Naja.
[oypuk6k] (score -1, diepte 0) Ich bin 170 cm groß und wäre lieber 160 cm groß als mit solchen einlagen rum zu laufen
[oypu7t2] (score -2, diepte 0) Ich finde es unfair, dass es andersrum keine Möglichkeiten gibt... Etwas kleiner zu sein wäre nicht schlecht
[oyptmu8] (score -3, diepte 0) Gute Nacht
[oypu8xl] (score -4, diepte 0) Mal als Bub mehr Spätzle mit Soße gegessen.   
Dann wären die 1,80 nicht in ferne Zukunft gerückt.

=== THREAD 1xl7ll5 ===
SUBREDDIT: r/FragtMaenner
DATUM: 2026-11-01  SCORE: 0  REACTIES: 71
TITEL: Wieso haben Männer des Öfteren einen Kink oder gar einen Fetisch auf weibliche Füße?
POST (source_id=post):
Allgemein frage ich mich immer sehr wie Fetische entstehen. Wie würde die Breite Community hier das einordnen?

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[19rzksjzuni0y] (score 18, diepte 0) Warum haben Leute kinks? Erwartest du jetzt wirklich irgendwie ne professionelle Antwort?
[19rzktl2beo79] (score 10, diepte 1) \*der das zugibt
[19rzl6eqc2ade] (score 8, diepte 0) hab mal gelesen das da irgendwelche hirnareale nah beisammen liegen und deshalb fußfetisch vergleichsweise oft vorkommt. 

ich finds auch ästhetisch
[19rzknizaapdx] (score 6, diepte 0) Kenne kaum wen der das hat
[19rzkrjiksbgi] (score 5, diepte 0) Ist ein normaler Teil des Körpers und genauso attraktiv wie der Rest.
[19rzkuj2vdon8] (score 5, diepte 1 OP) Erstmal: Geiler Username!

Zweitens: Ja erwarte ich, oder zumindest eine persönliche Sicht!
[19rzkqx8y4ema] (score 4, diepte 1 OP) Ich hatte tatsächlich eine junge Dame kennengelernt, bei der das der Fall war.
[19rzm3vmzbthg] (score 4, diepte 1) Unser Äquivalent ist der Unterarmfetisch: 

https://i.redd.it/y92izzrha1zh1.jpeg
[19rzl3qx50rnl] (score 4, diepte 0) Digga, das ist so wie zu Fragen warum Männer auf Männer stehen.

Es ist ein Fetisch bzw. sexulle Vorliebe die man nicht aktiv beeinflussen kann.
[19rzl7xx6srno] (score 4, diepte 0) Füße sind halt ein Teil des Körpers, der normalerweise verdeckt ist, und dadurch löst das einen gewissen Reiz aus. Dann noch das Geruchspotenzial und das Image, dass Füße irgendwie ein "niederer" Teil des Körpers sind. Perfekte Zutaten für einen Kink.
[19rzpmwq4x24j] (score 4, diepte 0) Wilder call: Männer finden Frauenfüße sexy, weil diese kurvig sind. Da sind überall Rundungen. 

Ich persönlich finde sie schon weitaus anziehend aber nur von der Ästhetik mit weißen Nagellack, Fußkettchen. Hat etwas sehr feminine, gepflegtes, modisches für mich


Am Schlimmsten empfinde ich aber die Männer, welche daraus eine eigene Lore gestalten indem sie daran schnüffeln, lecken, lutschen oder wie besessen auf ungewaschen bestehen. Da schauderst mir.
[19rznba50aps3] (score 3, diepte 1) Erstmal danke für die KI-generierte Antwort.

>Die populäre Theorie, dass die räumliche Nähe von Fuß- und Genitalregion im Gehirn dafür verantwortlich sei, ist interessant, aber wissenschaftlich nicht ausreichend belegt.
 
Hab ich schon oft gehört, finde ich null plausibel. Damit könnte man von mir aus erklären, warum Menschen erregt werden wenn man mit ihren _eigenen_ Füßen spielt.
 
Bitte erhelle mich jemand.
[19rzkuq1u6fb8] (score 3, diepte 0) Ich vermute, das hat 'was mit *Ästhetikpräferenz* oder so zu tun.

Die einen mögen Gotik, die anderen Rokoko, ganz andere Barock.

Ist bei Körperteilen auch so: Die einen mögen Brüste und ihre Formen, andere Ärsche, ganz andere eben Füße.

Ich kann mit nackten Füßen nichts anfangen und finde sie eher eklig, aber wenn sie besockt sind und der Rest des Körpers ist nackt... weiß nicht, hat irgendwie 'was.
[19rzl592bsd8l] (score 3, diepte 0) Keine Ahnung, ich find's einfach geil.

Nicht Füße generell, aber schöne, wohlgeformte Frauenfüße.
[19rzla89b251e] (score 3, diepte 0) Weil hübsche Frauenfüße sexy sind? Ist gar nicht mal sowas krasses, lieber als jemand der angeschissen werden möchte, oder?
[19rzqw77ydwqs] (score 3, diepte 0) Fußfeti hier.

Ich habe keinen blassen Schimmer wo ich den her hab.

Freut mich dass ich helfen konnte.
[19rzl37pgdypv] (score 2, diepte 1) Mr. President... Das ist so nicht ganz korrekt. Ich mag schlanke Frauenbeine. Füsse weniger, müssen halt gepflegt sein.
[19rzlc9bvmm81] (score 2, diepte 2) Glaub das ist aber safe in der top10. Lange Beine zb ist ja ein eher gewöhnliches Ding
[19rzksk21bawz] (score 2, diepte 0) Spannendes Thema tatsächlich. Warum entwickeln manche Männer einen Fußfetisch? Aus wissenschaftlicher Sicht gibt es dafür nicht die eine eindeutige Ursache. Vielmehr geht man davon aus, dass mehrere neurologische, psychologische und lerntheoretische Faktoren zusammenspielen können.  
Eine bekannte Erklärung stammt aus der Neurologie und geht auf den Neurologen V. S. Ramachandran zurück. Sie beschäftigt sich mit dem somatosensorischen Kortex, also dem Bereich des Gehirns, der für die Verarbeitung körperlicher Empfindungen zuständig ist. Dort liegen die neuronalen Repräsentationen der Füße und der Genitalien relativ nahe beieinander. Daraus entstand die Hypothese, dass es bei manchen Menschen zu einer Art Überschneidung oder gegenseitigen Aktivierung dieser Bereiche kommen könnte. Das könnte möglicherweise erklären, weshalb Fußreize bei bestimmten Personen sexuelle Erregung auslösen. Allerdings ist diese Theorie wissenschaftlich nicht eindeutig bestätigt und gilt nicht als abschließende Erklärung für den Fußfetisch.

Ein weiterer möglicher Faktor ist die klassische Konditionierung. Unser Gehirn ist in der Lage, bestimmte Reize mit sexueller Erregung zu verknüpfen. Wenn beispielsweise während der Pubertät bestimmte visuelle Eindrücke, Körpermerkmale oder Situationen wiederholt mit sexueller Erregung verbunden sind, können sich entsprechende Assoziationen entwickeln und mit der Zeit verstärken. Das muss nicht unbedingt durch ein einzelnes prägendes Erlebnis geschehen. Sexuelle Vorlieben können sich auch schrittweise durch Erfahrungen, Wiederholungen und individuelle Lernprozesse entwickeln.

Daneben spielen möglicherweise ästhetische und psychologische Faktoren eine Rolle. Manche Männer empfinden Füße aufgrund ihrer Form, Proportionen, Hautbeschaffenheit, Zehen oder Fußsohlen als besonders attraktiv. Andere verbinden Füße mit Intimität, Nähe, Vertrauen oder bestimmten erotischen Vorstellungen. Bei manchen spielen auch Dominanz und Unterwerfung eine Rolle, während diese Aspekte bei anderen überhaupt keine Bedeutung haben. Ein Fußfetisch ist also keineswegs automatisch mit BDSM oder bestimmten Machtfantasien verbunden.  
Interessant ist außerdem, dass der Fußfetisch innerhalb der wissenschaftlich untersuchten Fetischinteressen besonders häufig vorkommt. Eine Studie von Scorolli und Kollegen aus dem Jahr 2007 untersuchte die Häufigkeit verschiedener Fetischinteressen. Dabei gehörten Füße und fußbezogene Gegenstände, beispielsweise Schuhe, zu den häufigsten Kategorien. Das bedeutet allerdings nicht, dass ein großer Anteil aller Männer einen Fußfetisch hat, sondern lediglich, dass Füße innerhalb der untersuchten Fetischinteressen besonders häufig vertreten waren.  
Wichtig ist auch die Unterscheidung zwischen einer sexuellen Vorliebe und einer psychischen Störung. Einen Fußfetisch zu haben, bedeutet keineswegs, psychisch krank oder abnormal zu sein. Solange die Vorliebe einvernehmlich ausgelebt wird, niemandem schadet und keinen erheblichen persönlichen Leidensdruck verursacht, handelt es sich zunächst um eine individuelle sexuelle Präferenz.

Mein Fazit dazu ist: Der Fußfetisch lässt sich wahrscheinlich nicht auf eine einzige Ursache reduzieren. Neurologische Besonderheiten, sexuelle Konditionierung, individuelle Erfahrungen und persönliche ästhetische oder emotionale Assoziationen können gemeinsam zur Entwicklung beitragen. Die populäre Theorie, dass die räumliche Nähe von Fuß- und Genitalregion im Gehirn dafür verantwortlich sei, ist interessant, aber wissenschaftlich nicht ausreichend belegt. Warum genau ein bestimmter Mann diese Vorliebe entwickelt, kann man deshalb nicht pauschal beantworten.

Finde Füße schon immer schrecklich, egal von wem. Da kam auch bei mir schon mal die Interesse auf woher das kommt.
[19rzkx3qnj668] (score 2, diepte 0) Ist etwas, was ich null nachvollziehen kann. Füße sind so ziemlich mich der langweiligste Körperteil, aber es ist auch ein total harmloser Kink, also warum nicht?
[19rzkyl68u876] (score 2, diepte 0) Schöne Füsse sind ein Zeichen aus der Urzeit, dass dieses Wesen weit laufen kann und damit selbst bei grösster Trächtigkeit noch mithalten kann bei der Wanderung von einer Höhle zur nächsten, während wir der Nahrungsgrundlage, den Herden folgen 

/s 

Es ist zB in 80% der Pornos nicht zu sehen und eine kleine Fetischnische geworden. Es gibt Frauen, die nur mit ihren Füssen eine 4 köpfige Familie ernähren... das Lied von der deutschen Rapperin sollte heissen:   
Wir sind pretty im Bikini, das ist Gesicht, Füsse, Beine, Po ohne aufspritzen yo
[19rzlatam0wzk] (score 2, diepte 1 OP) Zugegebenermaßen mag ich roten Nagellack bei Frauen sehr gerne und finde das auch bei Händen und Füßen ästhetisch. Ich versuche hier rauszufinden, ob das gegebenenfalls auch sexuelle Motive haben könnte.
[19rzmz86m375u] (score 2, diepte 2) Erkunde es...? Gott weiß es gibt mehr als genug Fußbilder im Netz sofern du keine Frau hast mit der du das testen kannst. 

Ist jetzt auch kein Shit/Piss/Vomit Fetisch, muss man sich mMn nicht für schämen.
[19rzlme9uts01] (score 2, diepte 0) Ich wusste nichts davon, dass es das gibt. Ich war 30, die neue Nachbarin etwas jünger.Dann geschah es!  Ich sah ihre baren Füße auf dem Spielplatz, während unsere Kinder sich auf dem Spielplatz vergnügten. Seitdem (nicht deswegen!) sind wir befreundet als 2 Ehepaare. 37 Jahre später machen mich ihre Füße mit diesen langen Zehen immer noch etwas rappelig, wenn ich die sehen darf. Ich darf.🥰
[19rzqpbsc84jk] (score 2, diepte 1) Grrrr, heiß, kann ich ein Video vom Kopfschütteln haben, lechz...
[19rzqz0ct4yki] (score 2, diepte 1 OP) Da, nimm meine Auszeichnung!
[19rzkvy5rmolf] (score 1, diepte 2) Auch gut möglich, aber ist glaube kaum verbreiteter als andere fetische. Zumindest nicht wie OP das darstellt
[19rzkooamu5fp] (score 1, diepte 0) Ich hasse Füße. Da ist Nix mit Kink.
[19rzkoxcdlgqp] (score 1, diepte 1) Dein Kommentar wurde entfernt, weil du **kein Benutzerflair** gesetzt hast.  
Bitte setze erst ein Flair und kommentiere dann erneut.

So richtest du deinen Nutzerflair ein:  
- Mobile (App): Im Subreddit oben auf das Menü (drei Punkte) klicken → „Nutzerflair ändern“.  
- Desktop: Rechts im Seitenmenü findest du die Option „Nutzerflair ändern“.  

Offizielle Hilfe: https://support.reddithelp.com/hc/de/articles/205242695-Wie-erhalte-ich-Nutzerflair

*I am a bot, and this action was performed automatically. Please [contact the moderators of this subreddit](/message/compose/?to=/r/FragtMaenner) if you have any questions or concerns.*
[19rzkp6s3jbpc] (score 1, diepte 0) Gibt’s Frauen mit Fußfetisch? 🤔
[19rzswbqtor9e] (score 1, diepte 2) OP nur mal am Rande. Wenn der Flair stimmt, dann bist du zwischen 18 und 25. Sprich nicht von deinen Altersgenossinnen als "jungen Damen", wenn dir ihre Sympathien was wert sind.
[19rzt09353mdc] (score 1, diepte 3 OP) Ich bin 18 Jahre…. Die „Dame“ ist 23 Jahre alt, also fünf Jahre älter als ich. 

Sie mochte das, auch „Fräulein“ genannt zu werden und ich mochte das auch. Jaja…. Es ist nicht zeitgemäß aber es war unser Ding.
[19rzsu7umqznl] (score 1, diepte 3) Also meiner Meinung nach auch. Aber es ist ein eigentlich unsexueller Körperteil, der erstmal kontextualisiert werden muss... gibt schon Ähnlichkeiten.
[19rzkpt1l7fuq] (score 1, diepte 0) Keine Ahnung... Füße sind zum laufen da. Aber warum es Männer gibt die drauf abfahren ist mir auch ein Rätsel.
[19rzr615pow05] (score 1, diepte 3) In dem Falle hab ich dir wohl unrecht getan. Hubs, sorry
[19rzo96p5en0l] (score 1, diepte 2) Und zu dem zweiten Punkt. Du hast gar nicht so unrecht. Da smenacjen erregt werden wenn sie mit ihren eigenen Füßen spielen ist mir neu. Aber bestätigt ja auch die Aussage dass das ganze noch nicht so gut wissenschaftlich nachweisbar ist. 

Glaube das kommt eher durch die generelle Stimulation des Kitzelns, nicht speziell an den Füßen.
[19rzl34rufif8] (score 1, diepte 1) Kann so sein, aber vielleicht einfach ein Fetisch
[19rzqdxxh035s] (score 1, diepte 1) Nur mit Socken bekleidet Sex zu haben, finde ich ehrlich gesagt fast genauso wild wie einen ausgeprägten Fußfetisch. Das ist schon eine ziemlich spezielle Ästhetikpräferenz.
[19rzteeuodddx] (score 1, diepte 2) Ich rede von Nacktheitsästhetik und du denkst nur stumpf "Höhö, Sex".
[19s0fg4178b2b] (score 1, diepte 3) Verzeihung, mein Fehler.
[19rzttb5a2hvm] (score 1, diepte 2 OP) Ohhh, soll ich dir nen Cappuccino machen?
[19rzl5s9z6800] (score 1, diepte 1 OP) Ich wüste jetzt nicht, wann ich jemals einer Frau außerhalb eines sexuellen Kontextes auf die Brüste geguckt habe.
[19rzm043wnr44] (score 1, diepte 1) Kinks sind nicht wie die sexuelle Orientierung. Sie sind viel fluider. Sie werden im Erwachsenenalter noch ständig neu gebildet, einige verändern sich, einige fallen weg... 

Ist doch ne valide Frage, wie Leute zu ihren Kinks kommen. Ich kann dir ganz genau sagen, woher mein Surfboard Kink kommt.
[19rznj269i0ox] (score 1, diepte 3 OP) Ich hätte mal eine gehabt, die sehr Kinky ist, aber leider ist diese Bindung zu Ende. 

Um ich habe sexuell so ein paar Macken was onlinebilder ziemlich schwer macht…. Ist ein zu großes Fass um das alles zu erklären, aber danke für den Ratschlag! Werde mal bei Joyclub ein bisschen umstellen.
[19rzlfqdwvfnp] (score 1, diepte 0) Ich meine bei leuten mit fußfetish gelesen zu haben dass die nervenleitbahn vom Sehnerv sehr nah an dem Zentrum für die Steuerung von Lust und Sexualtrieb liegen.
[19rzlq4ndonb8] (score 1, diepte 0) Manche mögen es und manche nicht. Es soll sogar Menschen geben, die auf Sex stehen und auch welche die es nicht tun. Und woran machst du jetzt fest, dass allgemein Männer einen Fetisch auf weibliche Füße haben ? Geh doch in ein Fetischforum und frage da, wirst du wahrscheinlich durchaus Antworten von Betroffenen kriegen, die dich befriedigen.
[19rzlqazqehab] (score 1, diepte 0) Hat viele verschiedene gründe bei mir, unsicherheit ist einer gewesen.
Heutzutage ist es sehr kompliziert da ich den Kink verloren hab obwohls damals das wichtigste in meinem Leben war
Mehr per DM
[19rzm6kmxvrb5] (score 1, diepte 0) Ist mir auch schon passiert, da wollte ein Typ von mir Bilder von meinen Füßen haben, da habe ich auch nur mit dem Kopf geschüttelt.
[19rzm9lg45g5e] (score 1, diepte 1 OP) Das ist ja merkwürdig! Also Sexualität ist ja eine Sache aber out of context sowas…. Eigentlich ist das schon sexuell anstößig!
[19rzmh0xrgmis] (score 1, diepte 2) Das habe ich mir auch gedacht, der hat wirklich keine Ruhe gegeben und immer wieder von mir Bilder von meinen Turnschuhen und Füßen haben wollte. Ich habe am Ende den Kontakt komplett abgebrochen.
[19rzqrhiwyqyr] (score 1, diepte 2) Grins, nein darfst du nicht.... 😊
[19rzmd9z47nya] (score 1, diepte 0) Aber da gib’s doch auch noch mal Unterschiede. Manche stehen auf die Ästhetik, manche auf Muffel-Fuß, manche auf die Erniedrigung bzw. das Machtgefälle, das vom ausgeht. Glaube der Fuß ist auch nur so ein Vehikel für zusätzliche Kinks und Fetische.
[19rzoecwb6dj9] (score 1, diepte 1 OP) ![gif](giphy|26xByFvrI1MQvtlDO)
[19rzrdhqewwzp] (score 1, diepte 1) Find den Call nicht soo wild. Könnte definitiv was dran sein.
[19rzrmxzj8t8l] (score 1, diepte 0) Es gibt gelernte Fetische die auf Konditionierung basieren und es gibt Leute, die haben das seit Geburt an.  
Im somatosensorischen Kortex gibt es eine Art Landkarte, die alle Körperteile quasi darstellt. Der Clou an der Sache, der Bereich, der für die Füße zuständig ist, liegt anatomisch exakt neben dem Areal für die Genitalien. Bei einigen Männern gibt es in dieser Region von Geburt an eine Überlappung der Synapsen. Üben jetzt Füße einen Reiz aus, überspringt das direkt die Grenze und das Belohnungssystem wird getriggert. Bingo.   
Statistisch gesehen hat jeder 10. Mann ein Fetisch für Füße.
[19rzshht3afph] (score 1, diepte 0) Würde mich selbst nicht nicht als Fußfetischist bezeichnen, aber seit diesem Jahr schenke ich Füßen aufjedenfall mehr Beachtung. Der Wendepunkt war eine Frau, die von sich aus angefangen hat mir mit ihren Füßen einen Footjob zu geben, das fand ich ziemlich geil. Davor haben Füße bei mir eigentlich im Sexleben keine Rolle gespielt, jetzt kommen sie gerne mal beim Vorspiel zum Einsatz, aber auf vollgeschwitzte Socken oder dreckige Fußsohlen ablecken habe ich immer noch kein Bock.
[19rzsmp6glekl] (score 1, diepte 0) jeder mann hat halt andere fetische/kinks/vorlieben/whatever. einige mögen füße und andere mögen bizeps und sixpack.
[19rztrivod69u] (score 1, diepte 0) Ich glaube niemand weiß selbst, warum Er oder Sie diesen Kink hat.
[19s009q7d55oj] (score 1, diepte 0) Ich steh auf Füße und auf Hände, bin eine Frau und beziehe das auf Männer :)
Der Grund ist ganz einfach dass ich das mit Männlichkeit verbinde und sie im Verlgeich zu meinen zierlichen Händen und Füßen halt "anders" sind.
Vielleicht sehen Männer das andersrum genauso? 🤷🏼‍♀️
[19s0dlvaqr20x] (score 1, diepte 0) Ich glaube nicht, dass der so viel häufiger vertreten ist als andere Fetische nur ist der Fussfetisch wohl einer der harmlosesten Fetische und deswegen wird der öfter zugegeben als andere.
[19s0jhpama1ol] (score 1, diepte 1) Habe gerade gegoogelt. Laut Women's Health haben 17-21% Fantasien oder sexuelles Interesse an Füßen. Ausgeprägter, zentraler Fußfetisch ist wohl deutlich seltener. Finde es trotzdem krass viel. Das ist schließlich jeder Fünfte.

Kein Kink Shaming. Jeder wie er mag. Kann mir nur schwer vorstellen, was daran wirklich sexuell reizvoll ist. Es sind halt Füße 😅.
[19s0w3f4kfzet] (score 1, diepte 2) Ich bin mir sicher, dass auch mindestens 20% in irgendeiner Form Interesse and bdsm haben.
[19s128qfx8qh0] (score 1, diepte 3) Je nachdem in welcher Bubble man sich bewegt, kriegt man den Eindruck. Wobei ich als jemand, der BDSM mag stärker differenzieren würde, da ich niemanden dazu zählen würde, der mal Handschellen oder Popo-Haue ausprobieren will 😂

Ich meine mal gelesen zu haben, dass entsprechende Fantasien recht viele haben aber nur sehr wenige sie umsetzen oder gar einen BDSM Lifestyle haben. Habe aber keine Zahlen mehr dazu im Kopf.
[19s157kle454w] (score 1, diepte 4) Wenn der Anblick an Handschellen einem dazu bringt, dass die Fantasie los geht und es einen erregt dann zähl ich das schon dazu. Körperliche oder psychische positive Reaktion ist ja da.
[19s17sop07zt0] (score 1, diepte 5) Ist dann halt Definitionssache und kann jeder halten wie er will. Dann ist aber BDSM kein Kink, sondern Mainstream ;). Zumindest meiner Erfahrung nach stehen sehr viele Frauen auf Restriktion auf die eine oder andere Weise und auch (spielerisches) Spanking. Werten es halt aber nicht als BDSM.

Kann man machen. Ist ja auch egal. Letzten Endes ist es individuell.
[19s1estn5yfph] (score 1, diepte 6) Ja wo hört Vanilla auf und wo fängt kinky an? Ich geh da schlicht nach physischer/psychischer positiver Reaktion. Gibt aber auch viele Dinge die nur im Kopf geil sind wie bei Leuten die sich KV porn rein ziehen aber in Echt nix damit zu tun haben wollen. Würd ich trotzdem als kink werten auch wenn er nicht aktiv ausgelebt wird. 

Aber ja, wie du schon sagst, ist es lediglich meine Definition davon :D
[19s0ov3bsoqo5] (score 1, diepte 0) Der Fußfetisch ist mit weitem Abstand auch bei schwulen Männern der häufigste (kommunizierte).
[19rzktk2k4003] (score 0, diepte 0) Hab einen Freund, der auf Füße richtig steil geht.  Ich kanns selbst nicht nachvollziehen. Ich glaube, was hat was mit Dominanz und Devotismus zu tun.
[19rzkyt6y3qx1] (score 0, diepte 0) Och mein Göttchen jemand steht verschiedene auf Körperteile.
Fragst du dich das, während du auf anderer Frauen Brüste glotzst?
[19rzo9dfet4ar] (score 0, diepte 0) Ich glaube damit hat ein gewisser quentin tarantino was zutun 🤣 jokes aside keine Ahnung
[19rznp4s3ch6o] (score -1, diepte 2) Nah, also meiner Meinung nach ist der Unterarmfetisch irgendwie nachvollziehbarer als der Fußfetisch 😂
[19rzo4bi7j30g] (score -1, diepte 2) Wurde zwar nicht mit KI geschrieben aber auch wenn es so wäre würde es nicht ändern.
[19rzlc4lwad4w] (score -1, diepte 1 OP) Das Profilbild dazu 😂

=== THREAD 1np262e ===
SUBREDDIT: r/PlantarFasciitis
DATUM: 2025-09-24  SCORE: 10  REACTIES: 59
TITEL: Don’t walk bare foot? Best house slippers?
POST (source_id=post):
So I’ve seen many people give them advice don’t walk barefoot as much as you can. After my long days of work I can’t wait to take off my shoes. What do u recommend is most comfortable to wear that’s better than bare feet plantar fasciitis wise? I really wish there was a simple fix to get a persona feet like new again when dealing with PF. Any all suggestions related to house shoe wise and any other relief.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[nfw3wf9] (score 27, diepte 0) I wear oofos slides and they have helped with my plantar fasciitis.  They are a bit pricey but for me we’re worth the money.  To me they are like walking on swishy supportive clouds.  Hope this helps.
[nfw4ity] (score 11, diepte 0) I live in my Birkenstocks now. It's sad as hell that I can't be barefoot at home. But they do the trick
[nfwc08m] (score 7, diepte 0) I got some crocs a couple months ago for indoor only and they are some comfy.

I got them on poshmark, great condition $20 including shipping
[nfw8urg] (score 6, diepte 1) this is the answer
[nfw6jdp] (score 6, diepte 0) I love my Oofos slides but don’t get them wet (they get really slippery)
[nfxfw0b] (score 6, diepte 1) I read a story here about a woman who used her Oofos to take garbage out, they got wet or were wet, she slipped, fell and broke her leg. The Oofo was up around her ankle. Her son was warning our community to be cautious when Oofos are wet.
[nfw3jf4] (score 5, diepte 0) I just found a sandal on Amazon by Coface that is comfy and supports the arch, has a wide toe box and soft base. It has 2 adjustable straps on top & comes in multiple colors. They have slippers and slides as well. So far I've been super happy with these sandals and don't mind wearing them at home as well.
[nfxma9u] (score 4, diepte 2) You're very welcome! We're here to help each other 💞
[nfw9avy] (score 4, diepte 0) Another vote for oofos here.

I hate having my feet covered and spend so much time barefoot that getting plantars was a nightmare, I tolerate oofos.
[nfwxuxy] (score 4, diepte 0) Barefoot walking is beneficial for individuals with persistent plantar heel pain: A single-blind randomized controlled trial - ScienceDirect https://share.google/5w1pZ20zvkSWYSgQJ
[nfwg1ht] (score 3, diepte 1) i'm not the OP, but thank you for the recommendation. It looks like they are getting a load of good reviews so I'm going to give these a try.
[nfw55l5] (score 3, diepte 0) I wear the oofos mules.  Look more like slippers than the slides.  I had to go up a size in these.
[nfxni6v] (score 3, diepte 2) I completely believe it
[nfwbjwr] (score 3, diepte 0) Oofos slides at home and Hoka slides in public
[nfxlrjl] (score 3, diepte 0) U/Roneflect 

PF needs lots of gentle self care while in pain flare ups - not pushing through with exercises. It can cause microtears and impede healing. It needs daily routines to manage and work towards healing. 

My Daily Routine:
Sit whenever possible & rest the foot or feet at home. Sit with your feet up. Warm water foots soaks or shower to start. Massage from foot to top of leg including your calf, back of knee, upper legs and into butt. Use coconut oil or lotion. Notice any tenderness as you massage. If so use an ice pack to reduce inflammation in those areas. Aspirin/Motrin/Advil am & pm. It takes 14 days consistently to reduce inflammation. The heal pain is an aggravated S1 nerve (btw, it connects to our L5 vertebrae in the lower spine so a compressed L5 can cause this. See a Chiro, get an X-ray & MRI). Do not use an ice pack when your heel hurts. I get stinging, throbbing, jabbing pain in my heel from this nerve. Stretch your feet, legs, hips, etc. before getting out of bed each morning. It warms up the muscles & fascia and gets blood & fluids moving through joints and extremities. Hydrate! Sleep. Massage your feet, toe beds and calves during the day. I bring coconut oil in a 2oz bottle with me. I'm a nanny to 2 young boys so I'm up, out & about all day, 5 days a week. 

Checkout PT's, Bob and Brad on YouTube. They just released a video on PF showing how PF runs from the bottom of our feet to the upper thigh. They give useful ways to treat it. There are ways to exercise without using your feet like leg lifts on the floor, resistant stretch bands, etc. Usually weak ankles contribute to PF. Rotate your ankles & gently move your feet forward & back. Stretch your toes. This can be done on the floor or sitting or in bed! 

Hang in there! Take care of YOU! These are your feet that carry the weight of all you do, both physically and emotionally. It can and does get better. Mine started April & I'm now having multiple good days in a row.
[nmbxb9m] (score 2, diepte 3) my account was swiped by some idiot before i could come back and tell you this has been the most amazing month since I got those shoes.  I am walking all over the place and even able to do some cardio kickboxing after months of being a couch potato.  Best $19 I've spent all year. You are an absolute blessing.
[ngrhrid] (score 2, diepte 1) Oofos are the way to go but BE SO CAREFUL TO NOT STEP IN WATER OR GET YOUR FEET WET. They become absolutely treacherous.
[nfwblfq] (score 2, diepte 1) Which birks work best for you?
[nfwcmen] (score 2, diepte 2) Arizona.
[nfwe0zi] (score 2, diepte 3) The soft footbeds?
[ng8dgi7] (score 2, diepte 2) I'll vouch for this.  They're great around the house but very slippery when wet.
[nfw964y] (score 2, diepte 0) Everybody likes oofos but I don't like the feel of plastic on my feet. I prefer Birkenstocks sandals like gizeh. I wear them every day around the house and I have less pain when I wake out of bed
[nfwmaak] (score 2, diepte 1) I got indoor crocs. They were my old work shoes but not now. New area, new job, new shoe requirement.
[o2z1uhn] (score 2, diepte 1) I like the Croc ballet flats, easy to travel with for hotels too and easy to clean.
[nfwdvy6] (score 2, diepte 0) I like the oofos clogs much more than the slides.
[nfwgvjd] (score 2, diepte 0) Orthofeet
[nfx2e66] (score 2, diepte 1) My Doctor and I disagree. It may depend on what’s the cause. I have a nasty hook of bone on my heel. It won’t get any better without surgery so… no flat foot or pain for days.
[nfx26b7] (score 2, diepte 0) Literally don’t. I know this rule and break it any way and now I’m sad. lol I’m a teacher on break and I just want to sit around in PJs and relax. So- no shoes. Well, I spent last night waking up repeatedly because my foot was throbbing. 😞
[ng3iw7y] (score 2, diepte 2) I’m wearing them right now!  They are less slippery but essentially the same type of shoe.  They are harder and so for me they’re lasting much longer than the Oofos
[nfxfdxw] (score 2, diepte 0) I feel better barefoot for some reason . 7 months in with a 7mm tear . When I wear cushioned / high drop shoes it hurts more . 

Zero drop or bare feet feel better for me .
[nfxuplf] (score 2, diepte 0) Crocs
[nfyehsw] (score 2, diepte 0) I wear Oofos slides with socks at home.  I want to try their clogs.  My feet long for those slides when I get home!  I don’t like the feel of the plastic, though.  Thin socks take care of that.
[nfzb6cd] (score 2, diepte 0) Oofos (and superfeet insoles) saved me. 90% of my pain is gone. Also good:  Taos slippers. I have high arches and their shoes all have excellent arch support.
[ng15pyh] (score 2, diepte 0) It’s really strange to me that it’s pushed so much not to walk barefoot. Walking barefoot pain free is the ultimate litmus test that your PF has been cured.

I think it would be a good goal for people to work towards in a few years time and in the process will slowly strengthen their feet and reduce reliance on walking aides.
[ng3s72r] (score 2, diepte 1) That was my only litmus test Walking practically any where barefoot.And how long I liked


Anything else I considered sub standard
[ng1onac] (score 2, diepte 0) Oofos recovery slides
[ngjr0tw] (score 2, diepte 7) I don't want to engage with you anymore.
[ngdepuf] (score 2, diepte 0) 10000% recommend fulton's cork [slippers](https://www.walkfulton.com/products/the-house-shoe) \- this company has the best insoles that are made for arch support etc. I used to put their insoles in my home uggs, but now that they launched these slippers they are all i wear when I'm home.
[nmcsebr] (score 1, diepte 4) I'm SO very happy for you!!! Pain relief is a near miracle. Enjoy but don't overdue! Still use self care each day. Massaging (ie feet, calves, knees & thighs) as you relax each evening helps. Good luck my friend 🤗
[pa8w9dx] (score 1, diepte 4) Which one please help me
[ng17112] (score 1, diepte 1) I've used this brand and like them. It's easier to find sandals with arch support than slippers
[nmcslxk] (score 1, diepte 2) Yeah, I returned their slippers bc they weren't comfy. I just use the sandals at home too!
[ngoxpfd] (score 1, diepte 1) Ok
[oo7t42o] (score 1, diepte 1) Did you get the flip flop style or the slides? I'm wearing Hokas, and while they work, they are SO wide and flop around on my feet. I have the Oofos tennies, but feel like their slides would be too wide as well.
[pa8w8nm] (score 1, diepte 1) Which oneeee
[19reyh8wo3tnn] (score 1, diepte 1) Hi is it the sandals or the fuzzy ones?!?
[ng2mu17] (score 1, diepte 1) My husband has a pair of oofos slides for house shoes and another pair of the same slides but in a different color for outside shoes. He is flat footed and they’ve been amazing for him. I can’t wear them though, they’re too squishy for my plantar fasciitis.
[pgllteg] (score 1, diepte 1) Which model do u get?
[nfyqrsa] (score 1, diepte 4) No, just the standard ones. They may the GRIP, but I don’t think they are. They’re definitely not the soft bed, these were nice and rigid when I got them.
[nfwdv9s] (score 1, diepte 0) I would recommend finding an every day shoe with a wider toe box if you can’t wait to take them off. You’re likely inflaming the PF all day, every day.
[nfwp4m9] (score 1, diepte 0) Getting a pair of birks just for inside saved my feet! I’m a no shoes house and never realized that it makes sense to invest in good house shoes since I actually wear them more than any other shoe!
[nfx5sig] (score 1, diepte 0) My Oofos wore down super quickly, I used to wear Birks in the house and crocs but they didn’t do the trick for me.  Then I got a pair of Archie’s slides, similar to Oofos but they’re harder and they’ve held up much longer so far!
[ng3f55s] (score 1, diepte 1) Ooo I’ve looked at getting the Archies flip flops, any chance you’ve tried those?? Oofos flip flops are so huge and slippery for me
[nfxe28o] (score 1, diepte 0) Birkenstock soft footbed at all times at home
[nfz59ws] (score 1, diepte 1) I feel being bare has helped mine as well. I use a lacrosse ball once or twice a day but once I’m home I’m bare foot.
[ngccnwo] (score 1, diepte 1) Bob and brad have been debunk watch mehab videos on YouTube
[nge6nda] (score 1, diepte 2) Huh? Please explain yourself.
[ngfxisw] (score 1, diepte 3) Go to mehab videos on YouTube then scroll down to a video where he watches  their videos
[ngi74we] (score 1, diepte 4) Thanks for explaining. I use common sense. If it works do it & discard what doesn't. Checking more than one source is always a good idea. Their advice has been accurate for me more than once.
[nfxp5v7] (score 1, diepte 0) My foot doctor told me yesterday to wear Vionics at home. They’re pricey.
[nfym53b] (score 1, diepte 0) Love my Hoka slides at home :)
[nfywcvo] (score 1, diepte 0) I love my hoka recovery slides.
[nfz4u90] (score 1, diepte 0) I think what you wear should depend on how you're feeling and where you are at in your journey. 

For a while I was wearing a stiffer orthotic shoe, but then I started to get PF in my other foot, and my physio said it's like always wearing a foot brace - I was starting to get weaker. But I still shouldn't go barefoot. 

My daily home shoes are crocs. They give a bit of cushioning against hard floor but they don't give too much support so they give my feet the chance to still work. If it is a flareup situation I might throw on my stiffer orthotic shoe. 

Oofos did not work well for me, the arch was too cushy. They felt good for 15 minutes then started to be a bit painful. 

Whatever you buy just keep the tags on at first and see how it feels.
[nfzrzrz] (score 1, diepte 0) Birkenstock milano
[ng0gmy5] (score 1, diepte 0) Best house shoe for me is Adidas Addissage. Moved from Birkenstock.
[ng1wuow] (score 1, diepte 0) i wear archies slides as my indoor shoes and these are my holy grail
[ng218g2] (score 1, diepte 0) Hoka Recovery Slides
[ng2diih] (score 1, diepte 0) I would say think long-term about what you want to be able to do…it may help short term to be in shoes but long-term I experienced loss of functionality in my feet when I cut out barefoot and it’s not fun having to stress every time friends want to go to the pool or the beach, etc.
[ng2hfah] (score 1, diepte 0) I have some Dansko sandals that, through trial and error, just have the exact right amount of arch support.  But they cause blisters on the sides of my feet so I have to wear them with socks.  Due to the overwhelming style impact, I only wear them around the house.
[ng2isin] (score 1, diepte 0) Snap! As a 12-hour rotating shift worker on my feet all day in steel caps, having \*nothing\* on my feet after work was important.

In one of my posts I shared how I got around this situation — it was a mix of creativity and a bit of luck. I wanted the feeling of “freedom” but still needed support. As it turned out, I managed to get both, with a little bonus exercise thrown in.

I bought a pair of "Correct Toes" (quality toe separators that are genuinely worth it) and started wearing them at home for just a few minutes at a time. Slowly, over a long while, I built up to wearing them almost full-time around the house.

What most people don’t realise is that they’re actually an orthotic. They support your feet as you walk because the toes splay out, creating a wider, more stable base — like widening the legs of a tripod. With the silicone between the toes, it also firms up the base even more. \*\*And when sitting, having the separators on actually reminded me to flex my feet and toes regularly — another subtle way of keeping things moving.\*\*

I noticed the difference straight away, and  honestly believe this technique helped start me addressing PF seriously.
[ng9c6hn] (score 1, diepte 1) So what size shoe you in now for work now your healed
[ng9j5n7] (score 1, diepte 2) If this helps?I have to wear a safety boots. So there are no options. I buys shoes that are oversize a bit so my toe just fits under the cap.
[ng9mvfm] (score 1, diepte 3) Well  the shoes are the problem  .  I don't you are fully healed. Cause a foot with good tissue tolerance doesn't have to wear shoes that are to big . How much of your toe is under the cap
[ngg5buk] (score 1, diepte 4) I don't care what you think. I already know you don't know what you are talking about ,yet have a lot to say,along with assumptions.   
Wrong person to come on with that attitude.  
Keep guessing,big mouth thats a know it all Lol.
[ngiqheg] (score 1, diepte 5) You said the shoes are not the problem it the foot .I never said it.yet you were toe caps that way to big. I not guessing any thing. I just going on what you said.
[ngjhiai] (score 1, diepte 6) Carefully read all the comments you said to me recently.

" I not guessing any thing" You also said I must not be healed.  
This is what I say to you now .I don't want to engage with you.  
Had you come at me another way ,I would have.  
Not very smart .

Move on
[ngjo8gh] (score 1, diepte 7) You be proven wrong take it on chin. Tissue torlernce . you said the shoes not the problem. It what you put in them and you wear size big nail size in toe cap that leaves loads of room loads .yet millions of people wear toe caps with there toes fully in no problems. Good tissue torlernce will work with any shoe. You been debunked . As you  say 🤣 lol
[ngkpox8] (score 1, diepte 8) Lolololol
[ng9st03] (score 1, diepte 3) You said in your previous comments just your nail under the toes cap . Is that the case still case that some cap  what we talking about 2 cm  . If you was healed you would not need to do this. All the millions of people are wearing toes cap with toes push in more than one that with no problem. I probably guess you did before your pf. Go and wear toe caps with your toes in and tell me you are healed.
[ng9klzj] (score 1, diepte 1) So what work size shoe you in now  your healed
(21 reacties met lagere score weggelaten)

=== THREAD jumdlk ===
SUBREDDIT: r/VetTech
DATUM: 2020-11-15  SCORE: 7  REACTIES: 52
TITEL: Anyone have recommendations for shoes/sneakers etc. that don’t hurt your feet and that last long time when working 12 hour shifts????? Please leave comments below please and thank you😊
POST (source_id=post):
(geen tekst)

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[gce55vo] (score 5, diepte 0) I wear brooks and I work 12-13 hour shifts. They’re very comfortable.
[gce5jm3] (score 3, diepte 0) I wear brooks as well.
[gcg4oty] (score 3, diepte 2) Good bot.
[gce91si] (score 3, diepte 0) Brooks ghost shoes saved my fucking life
[gceploi] (score 3, diepte 0) Crocs, which they also make sneakers, are very good. I have a medical condition that after being on my feet for only 6 hrs would make it feel like my feet were on fire and having a hundred hornets stinging them. But once I finally listened to a few of my coworkers and vets, I tried crocs (both the regular and the literide bistro clogs and the literide sneakers) and my feet rarely feel like that anymore. I was so resistant at first cuz I thought the lack of a good arch support and not really having a solid heel support with the clogs (i didn't realize they made sneakers at that time) would make my feet hurt even more, but it honestly doesn't. And I actually rarely wear my crocs with the heel strap around my heel and they still stay on, even with walking backwards
[gcersdd] (score 2, diepte 1) Same. I also add the Dr.Scholls athletic inserts.
[gcg7iha] (score 2, diepte 3) I've been buying replacing them yearly for about 6-7 years.
[gcgalc2] (score 2, diepte 5) Not at all. I think the insoles take the pressure off.
[gcerxb0] (score 2, diepte 2) They usually start running a sale in a few months. I buy two pairs and keep one until my other pair gets gross.
[gce5qft] (score 2, diepte 0) Not a tech, but I delivered mail for a time and I found New Balance and Saucony shoes to be good for being on your feet for extended periods of time (I averaged about 17 miles a day walking, if that helps give perspective).
[gce5r5o] (score 2, diepte 1) 17 miles is 27.36 km
[gcg4qci] (score 2, diepte 1) I second Saucony. Particularly if you have high arches.
[gcgbu3o] (score 2, diepte 3) I liked them particularly because the soles had a lot of bounce to them so I could shift my weight on my feet back and forth to keep blood flowing when standing in place. Like kind of jog in place without actually lifting my feet up if that makes sense?  Exact models and brands that are good for you are going to depend a lot on your particular foot shape though. Compression socks may help as well.
[gceak8h] (score 2, diepte 2) Yes but also invest in some insoles and you’ll be set!
[gcg7ho3] (score 2, diepte 2) Yes, they do!
https://www.amazon.com/dp/B07TD58P3T/ref=cm_sw_r_cp_apa_fabc_twDSFbWPTVDE4?_encoding=UTF8&psc=1
https://www.amazon.com/dp/B07DL1MQXR/ref=cm_sw_r_cp_apa_fabc_BwDSFbDD5ED8Q?_encoding=UTF8&psc=1

And they also have a few different clogs where it goes all around your foot instead of a heel strap
https://www.amazon.com/dp/B0728CNXZD/ref=cm_sw_r_cp_apa_fabc_.zDSFbN5D9ZBN?_encoding=UTF8&psc=1

And here's the crocs I got. They are solid rather than having holes and the heel strap is adjustable
https://www.amazon.com/dp/B07CN8WXGH/ref=cm_sw_r_cp_apa_fabc_uyDSFb59PGANR?_encoding=UTF8&psc=1

I think they don't come off because of the insole having like bubbles and the heel part coming up a bit higher than the regular crocs. Only time they really come off is if I end up dragging my heel while on the floor restraining an animal lol everyone in my clinic is cross-trained so in any given day I can be doing reception, surgery, kennel, tech/assisting, cleaning, and a million other things and in they've only come off 2x in the last yr at least, prob longer
[gcg8omj] (score 2, diepte 2) I've had the bistro clogs for about 2 yrs and they still don't show much wear. The sneakers i just got in the last year.

But my coworkers and the vets with crocs have had a pair last for about 5 yrs
[gcf7m6c] (score 2, diepte 0) I used to swear by Dansko but a few years ago I switched to Asics. I went to a shoe store that measured your gait, weight distribution, and did brand specific fittings. It was a game changer!
[gcfjait] (score 2, diepte 0) Crocs with compression socks. They make crocs without holes in the top so they're fairly waterproof.
[gcg6dfu] (score 2, diepte 1 OP) Ahhh I was going say what about the holes! Lol I am just imagining myself dropping a needle an it goes right into my foot😂That cool there are ones without holes awesome thanks!
[gcg6h1i] (score 2, diepte 0) Brooks! I've been wearing them for a couple years now and my feet are happy.
[gcie5qd] (score 2, diepte 0) Hokas, have been wearing the same pair for several years. Not cheap but worth it.
[gcncyyc] (score 2, diepte 0) I wear toffeln eziklog clogs which are really comfortable and are easy to clean and anti static
[gceaa95] (score 1, diepte 1 OP) Awesome thanks! I got you and two others saying the same I guess I know what I am getting lol. Are they good when your standing around for hours not walking or running?
[gcg7dh8] (score 1, diepte 2 OP) How long have you had brooks shoes and inserts for? or Did you have to get a get a new pair after something years?
[gcgae8y] (score 1, diepte 4 OP) Do the shoes hurt when you are standing around for more than an hour not walking and running? Especially a really long surgery or slow day of appointments just standing around. My problem is my soles of my feet ache.
[gceadrh] (score 1, diepte 1 OP) Awesome thanks! I got you and two others saying the same I guess I know what I am getting lol. Are they good when your standing around for hours not walking or running?
[gcg61rw] (score 1, diepte 3 OP) Awesome idea thanks! I will keep an eye out on there website for sure!
[gcgcgm7] (score 1, diepte 2) They don't bother me during surgery hours.  Granted I go through them about every 7 months but my feet don't pay for it.
[gcgajn2] (score 1, diepte 1 OP) Do your brooks hurt your soles of feet when standing around for more than an hour? My problem is when there is long surgery or slow day of appointments my soles of feet start to hurt.
[gcg7sk8] (score 1, diepte 2 OP) How long has saucony last for? Did you havw to get a new pair after so many years?
[gcgavpt] (score 1, diepte 2 OP) Do your sauconys hurt your feet when standing still for hours? My problem is that my soles of feet start to hurt when I am standing for hours for a long surgery or waiting around for appointments to show up on slow days.
[gcg7vgl] (score 1, diepte 1 OP) How long has new balance and saucony last for? Did you have to buy new pair after so many years?
[gceae3p] (score 1, diepte 1 OP) Awesome thanks! I got you and two others saying the same I guess I know what I am getting lol. Are they good when your standing around for hours not walking or running?
[gcg7jw4] (score 1, diepte 3 OP) How long have your brooks lasted for? Did you have to get a new pair after so many years?
[gcgaorz] (score 1, diepte 1 OP) Do your brooks hurt your feet when standing still for hours not walking or running? My problem is that that my sole of feet start to hurt on a long surgery or slow appointment day of waiting around.
[gcg5wq4] (score 1, diepte 1 OP) Really Crocs make a sneaker?!? Got to look it up thanks! I have that same problem in my feet its awful! I was just going to ask you how do you keep the crocs on even with strap and without? I am also moving around in all positions to hold animals lmao😂
[gcg934s] (score 1, diepte 3 OP) Oh wow sweet thanks! How many years do each of these shoes last for? Are you always replacing them every something year? Oh okay yeah that makes sense about the shoes design. Yes I do all the same things as you as well. Thats not bad only 2 times.
[gcg7p0r] (score 1, diepte 1 OP) How long have all the different types of cocs last for? Did you have new pairs after so many years? Looking for a long lasting shoes forgot to mention that.
[gcga63t] (score 1, diepte 3 OP) Do anyone of these shoes hurt your feet when your standing still for long time not walking or running like for an hour just standing? Thats the problem I am having cause we have some days that are slow and I am standing around or really long surgery and standing around for hours my soles of feet start to hurt.
[gcgcaac] (score 1, diepte 4) Nope, actually just spent a month of shifts only sitting down on breaks and when restraining a dog on the floor cuz our 3 sitting computers had their hard drives take a shit at the same time so we only had our standing computers. My bad knee and back were what hurt but that was cuz of the bad knee itself and that leg being slightly longer
[gcg6hig] (score 1, diepte 1 OP) Awesome thanks! That sounds like like a great shoe store!
[gcg7y2d] (score 1, diepte 1 OP) How long has Asics last for? Do you have to buy new pairs after so many years?
[gcgazs5] (score 1, diepte 1 OP) Do your Asics hurt your feet when your standing still for hours? My problem is that the soles of feet start to hurt when I am standing still for long surgeries and slow appointment days.
[gcg8109] (score 1, diepte 1 OP) How long have your crocs last for? Do you havw to buy new pairs after so many years?
[gcgb4mr] (score 1, diepte 1 OP) Do your crocs hurt your feet when your standing around for hours? My problem is that my feet start to hurt when standing stil for long surgeries and slow appointment days
[gcg896c] (score 1, diepte 1 OP) Awesome! I like how its has last you years so your constantly replacing thats what I have been doing ugh. I need my feet to me happy too😂
[gcgc8yx] (score 1, diepte 2) The last pair I had lasted me about a year (with working 9hrs a day 6 days a week + other non work stuff) just bought my second pair last week
[gcgb9hg] (score 1, diepte 1 OP) Do your brooks hurt you feet when standing still for hours long not walking and running? My problem is that my feet start to hurt on long surgery and slow appointment days.
[gcg7gzl] (score 1, diepte 0 OP) How long have your brooks lasted for did you have to get a new pair after so many years?
[gcmbdf2] (score 1, diepte 1 OP) Awesome thanks!
[gd4zrjb] (score 1, diepte 1 OP) Thanks will check them out!

