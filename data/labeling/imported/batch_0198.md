# Label-batch batch_0198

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
Schrijf het resultaat naar `batch_0198.labels.json` in dezelfde map, als JSON-lijst:
`[{"post_id": "...", "label": {...ThreadLabel...}}, ...]`, één item per thread
(5 threads: 3ukb2n, 1tdzq7b, 1o1sokh, 1oyhyjp, 1nrwx0o).
Importeer daarna met: `python -m vocscraper import-labels`

=== THREAD 3ukb2n ===
SUBREDDIT: r/skeptic
DATUM: 2015-11-28  SCORE: 156  REACTIES: 16
TITEL: I saw a Tommie Copper commercial that is now claiming that the copper in their compression wear is only to help with odor. A search showed this change was because of a class action lawsuit.
POST (source_id=post):
(geen tekst)

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[cxfkms0] (score 15, diepte 0) [The headline made no sense at all, the first few times I read it](http://images.npg.org.uk/800_800/4/3/mw115543.jpg)
[cxfny8c] (score 7, diepte 1) Copper, clothes … clothes, copper.
[cxfr52o] (score 5, diepte 1) I got about three paragraphs into the article before realising "Hey... this doesn't have anything to do with Tommy Cooper".

So disappointed.
[cxfsf0e] (score 3, diepte 0) I don't recall Tommie Copper ever explicating claiming that copper was in the clothing specifically for it's imaginary effect on arthritis and joint pain. It's all carefully implied assuming that people have been exposed to the scam that copper bracelets cure arthritis. 

I thought only silver was effective on odor due to it's anti-bacterial effect.
[cxfu55d] (score 2, diepte 1) Thought it was /r/subredditsimulator at first.
[cxfsm66] (score 2, diepte 1 OP) https://www.truthinadvertising.org/tommie-copper/
[cxg0k62] (score 2, diepte 1) I remember seeing a couple of commercials and they were careful to imply it was the compression causing the positive benefits not the copper.
[cxg0tsg] (score 2, diepte 1 OP) A way to charge multiple times the cost of regular compression gear.
[cxfx9b9] (score 2, diepte 0) 1st reading I thought this was referring to Tommy Cooper, the British comedian who, literally, died on stage in 1984

2nd reading I thought it was talking about the copper compression fittings that plumbers use to join pipes together.

I should probably get an early night.
[cxfslvq] (score 1, diepte 1) I believe copper has similar effecys as well.
[cxftg3p] (score 1, diepte 2) Cool. Thanks for the post. Naturally it's Montel promoting them. I haven't followed TC that long ago so I've missed the false advertising there.
[cxg958z] (score 1, diepte 1) I've never heard that about silver but I'm positive copper does.
[cxik59x] (score 1, diepte 2) Silver is more common I think. But like copper it's in the type of metal and how it's used.

It's going to do nothing healthful touching the skin (other than perhaps reduce stink producing bacteria). Well, expect for Silver sulfadiazine which is a well known anti-bacterial topical cream used in burns.
[cxfw33u] (score 1, diepte 0) Their compression gear is great for people with bad posture, I've seen it turn a guy with severe pain around.

I never even heard of the copper claims until now.  I guess they really needed a way to set themselves apart from brands like Under Armour.
[cxgb9bp] (score 1, diepte 2) Compared to who? Most of the premium brands charge in the same range.  I'm sure Carrhart has a similar price for their compression wear.

Or just go to Walmart I suppose
[cxg94cu] (score 1, diepte 0) It will provide zero added benefits other than preventing bacterial build up and the associated odors.... So there is an added benefit then, really deceptive phrasing.

=== THREAD 1tdzq7b ===
SUBREDDIT: r/WorkBoots
DATUM: 2026-05-15  SCORE: 11  REACTIES: 15
TITEL: Insoles For 12 Hour Shifts
POST (source_id=post):
Hello,

This may be a little random but I do work 3x12 graveyards and I frequently swap insoles to try and get one that fits me. My previous ones were Copper Compression brand, I got the perfect ones for my foot shape but they flattened out in 2 months which got ridiculously painful. I think those were almost $60, utterly ridiculous.

Back to Dr. Scholl's. These are the specific ones I use, the Work series with the extended gel. These are one-type-fits-most, I'm almost annoyed that they're the ones that work best for me.

I'm on my feet for 11 hours, mostly standing at CNC machines, lifting and transporting big heavy parts, getting in weird positions, etc. I weigh 195lbs but I frequently lift 80+ lbs.

Feet are incredibly subjective but in case any of you have something that could fit me better, I have a low arch on both feet (borderline flat, but low arch on inner sides), cup support is very important because my right ankle is less stable, and I have a lot of ball area.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[olzkkpd] (score 5, diepte 0) I use super feet in all my boots and shoes. They’ve been great. They have a bunch of different ones for different feet and uses.
[olyw0tl] (score 3, diepte 0) I swear by Powerstep insoles. Several options to choose from and very durable and wont break down. Been using them for years. Horrible arthritis and two foot surgeries and several cortisone shots and Powerstep keeps me mostly pain free and havent had a cortisone shot in years
[om04g6d] (score 2, diepte 0) Before I went to a PNW boot, I used superfeet in all my boots, I have since started using them in my sneakers as well
[om0qmgh] (score 2, diepte 0) Maybe it’s the boots.. an insole is only gonna do so much for you
[om1edf8] (score 2, diepte 0) Superfeet are hands down the best I've used.
[olyzqe6] (score 1, diepte 1 OP) It looks like I'll try Powerstep once these flatten out in 3 months. I like that they have low arch options which has the highest chance of working.
[om1737x] (score 1, diepte 1) I need to try the powerstep insoles. Ive had fair luck with aetrex,  not as good as i would like. Ive even went to a podiatrist where they made a plaster cast of my feet and made " custom insoles ".  What a waste of money.
[olyxk16] (score 1, diepte 0) I just bought a pair from Spenco heavy duty and am very impressed.
[olyxtyj] (score 1, diepte 0) Valsole insoles from amazon(specifically i buy the red ones) i have them in every pair of shoes/boots i own
[om40sh0] (score 1, diepte 0) Those are pretty much junk. They wear out in 30-60 days if you’re walking a lot. You are going to have to spend a little extra money and buy the red wing insoles that are going to be I think around 75-95 but don’t hold me to that. I went through everything you are going through and found that although red wing is having issues making boots the insoles are working. Stand on the machine at the store and buy the correct pair they will work. Usually I don’t listen to the salesperson as they don’t know a lot unless it’s an established shoe sales store not a pop up mall one. Yes my locker top was partially full of insoles that wouldn’t work until I did the red wing insoles thing. They last me about 7-9 months. Pain and comfort start at the bottom and work its way up just remember that
[om4ffvn] (score 1, diepte 1 OP) Yeah anything gel or soft foam isn't lasting, as expected. I'm also considering begging my boss for another boot voucher. My current boots are about a size too big. I'll get ones that the boot shop recommend because I made the mistake of getting boots that fit "just right", instead of ones that were a little tight so they could wear-in correctly.
[om57sj6] (score 1, diepte 0) Birkenstock, Superfeet, Treadlabs, and Graf, in no particular order, are what works for me. 

Graf is a hockey skate company. Their insoles: https://vaughnhockey.com/product/graf-insole-foot-beds/

Treadlabs was started by the dude who started Chacos: https://treadlabs.com/?utm_source=google&utm_medium=cpc&gad_source=1&gad_campaignid=11865887909&gbraid=0AAAAADiVvCbogIra15GVRCN3qSnp4c55k&gclid=CjwKCAjwq6DQBhBVEiwA4ZD5XGHjzqQs-zAJZtr925Cm6mZV-1xD8FA3CHLEc-x7pszlZjLkc5MxohoC_yUQAvD_BwE
[om75dl7] (score 1, diepte 0) These are pretty good
[om7bb4s] (score 1, diepte 0) Tried multiple insoles in my new redwing traction-tred lites. 2 redwing custom, supperfeet and timberland anti fatigue. All felt good but I thought they could be better. Wound up trying Keen K-20 insoles and with those and darn tough socks my feet have never felt better in a pair of work boots.
[om8bsbn] (score 1, diepte 0) I looked up Copper Compression.  Looks like you overpaid and it's also not a serious insole.  Neither is Dr. Scholls.  Try Superfeet or something else with stiff plastic support around the heel and arch.  It's going to cost $60+.  If that doesn't work, go to a podiatrist and get orthotics.
[oma5z25] (score 1, diepte 0) Go to an orthopedic dr and get custom inserts made.  It is life changing.  Some insurance covers them, some don’t.  It is an investment.  I’ve had mine for about 4 years now.  They last 3-5 years, and you can switch them to other shoes/boots as well
[omajjf4] (score 1, diepte 0) Seems a lot of people like the superfeet. I’ve had good luck with them. They have different arches hi mid low. There’s no cushion to speak of. I don’t think you want a lot of cushion anyway. Helps support the whole foot so less fatigue. I also use the brand Sole. I run these in my ski boots. No more foot cramps. What kind of boots do you run?  Try a full grain leather wedge sole boot. Might help be more comfortable and supportive.
[omaxv3r] (score 1, diepte 1 OP) I currently wear Wolverines, they're the ones with the bright orange plastic reinforced under-arch. I think they're not the right ones for me. The labeling is rubbed away so I can't easily tell the specific model.

I talked with my coworkers and they all say to try wedge style. I'm not sure if those will hold up with slippery surfaces as I have to step inside CNC machines frequently.
[omcfmpq] (score 1, diepte 0) Well, usually high quality OTC insoles like superfeet or powerstep ($56) might just work great for you, so try them first. But if it is not the case due to their soft arch support or too generic arch shape, then go for some custom insoles with stronger and personalized arch support (if your knees, back, hips hurt, it probably means you need personalized arch support for correcting posture). Apparently, for the custom insoles from doctors, $200 would be too much for me, so I would recommend ease in from some AFFORDABLE online custom insoles solutions with stronger supporting, around $70?: sprinsole, fitmyfoot, etc. which allow you to scan your feet via phones for customization. I have tried several of them, working great for my long-standing warehouse job so far.
[ome0cbv] (score 1, diepte 0) Red Wing insoles are super nice and they even scan your feet in-store to get you the perfect fit and size. The boots to go with them can be pricey but I recommend the King Toes.
[omjw9o2] (score 1, diepte 0) In my little experience I find there is little difference between good insoles. Just a great difference between a cheap crappy insole and a good one.
[omuh2ug] (score 1, diepte 0) Keen is great for boots and insoles especially if your foot/ toes feel pinched. 

Oboz also makes some nice insoles.
[p34gtm5] (score 1, diepte 0) I think you’re on the right track replacing the boots as well as the insoles. If they’re already loose and the midsole has compressed after six months of heavy shifts, another insert can only do so much.

For the next insole, look for polyurethane foam rather than cheap open-cell foam. PU behaves a bit like a million little basketballs under your feet—it compresses and springs back instead of quickly staying flattened.

Check the arch from the inside and the front to make sure it actually extends underneath your low arch, and use one properly fitted insole rather than stacking two. The heel cup should hold you securely without pushing pressure into the ball of the foot.

=== THREAD 1o1sokh ===
SUBREDDIT: r/Mortons_neuroma
DATUM: 2025-10-09  SCORE: 1  REACTIES: 0
TITEL: Insoles
POST (source_id=post):
Has anyone tried the neuropathy insoles with the magnetic pressure points. 
Any issues or warnings ⚠️

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):

=== THREAD 1oyhyjp ===
SUBREDDIT: r/FragtMaenner
DATUM: 2025-11-16  SCORE: 53  REACTIES: 182
TITEL: Wieso steht Mann auf Füße?
POST (source_id=post):
Versteht mich nicht falsch. Ich finde das völlig in Ordnung. Fand es immer faszinierend wie manche Männer auf Füße abgehen. Und ich mochte es auch, wenn sie meine gut finden. Ich will eher mehrere Meinungen wissen warum man drauf steht. So richtig komme ich da nicht hinter. Und so richtig offen wollten die Männer nicht mit der Antwort rausrücken warum sie genau drauf stehen, wenn ich sie mal gefragt hab. Bzw konnten sie es nicht richtig erklären außer "sie sehen einfach schön aus"

Gibt es da wirklich keinen tieferen Grund?
Was fasziniert euch daran? Auf was genau achtet ihr und was sind eure Gedanken, wenn ihr schöne Füße seht? Bei Themen wie SM ist das ziemlich eindeutig warum man darauf stehen könnte aber Füße, hmm. Welche Art von Füßen findet Mann eher am interessantesten?

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[np4hfqk] (score 235, diepte 0) Warum stehen manche Frauen auf diese V-förmigen Linien am männlichen Unterbauch? Warum mögen manche Menschen keine Schokolade?   
Ich glaube, da gibt es keine konkrete Antwort. Geschmäcker sind einfach verschieden.
[np53n8g] (score 78, diepte 1) Ein akkurater Vergleich wäre: Warum stehen manche Frauen auf männliche Handwerkerhände oder adrige Unterarme?

Viele Frauen kriegen in den falschen Hals, dass Männer mit Fußfetisch auf JEDE Art von Frauenfuß steht.   
Ungepflegte, knochige oder so speckige Fettfüße sind z.B. der komplette Abturn für mich.
[np4hmnz] (score 67, diepte 0) (Achtung: ungeprüftes Halbwissen)

Es ist wohl so, dass der Teil des Gehirns, der sekundäre geschlechtsmerkmale erkennt neben dem Teil liegt, der Füße erkennt. Normalerweise ist da zwischen eine „Wand“. Bei Menschen mit Fußfetisch ist diese Wand aber durchlässig.

Das führt dazu, dass diese Leute -dumm gesagt- Füße sehen, ihr Gehirn ihnen aber „Juhu, TITTEN!“ signalisiert.
[np4iflp] (score 53, diepte 1) > Wieso mögen manche Blond, Braun, Schwarz?

ich glaub mein schwein pfeift, warum fehlt Rot als option?!?!?! absolut unkultiviertes folk hier!!!
[np4hiv5] (score 48, diepte 0) Wieso stehen hetero Männer auf Frauen & hetero Frauen auf Männer?

Wieso mögen manche Blond, Braun, Schwarz? (Edit: Natürlich auch Rot und alle sonstig erdenklichen Farben ;-) )

Wieso lieben homosexuelle Gleichgeschlechtliche?

Und was ist überhaupt Liebe bzw. Anziehung?

Ich denke auf diese Fragen hat die Menschheit bis heute keine (vollumfängliche) Antwort gefunden, da wird dir Reddit auch nicht wirklich weiterhelfen.

Ich, männlich, stehe nicht darauf und kann dir auch nicht erklären wieso ich das nicht tue. Vielleicht liegs daran, dass ich mit Gesicht/Mund, Brust, Vagina & Po mehr anfangen kann, aber frag bitte nicht nach einer Erklärung warum ich auf diese Dinge stehe \^\^
[np4i175] (score 45, diepte 0) Frauenfüße sind für Männer was Männerhände für Frauen sind
[np4z7jk] (score 42, diepte 1) Ob dieses Halbwissen nun stimmt oder nicht - für mich wird das für immer einzige richtige Antwort sein. Und immer, wenn ich Füße sehe, werde ich ab heute „JUHU, TITTEN!“ rufen. :D
[np4lg8k] (score 40, diepte 2) tja, und männer haben dann kopfkino, was die frau alles mit ihren füßen anstellen können.
[np59loo] (score 30, diepte 2) So ist es. Gerade auch als Fussfetischist ist mir besonders wichtig, dass diese gepflegt sind.
[np4kzxt] (score 28, diepte 1) Ich stehe auch auf Hände... Aber eher, weil ich bei schönen Händen Kopfkino habe, was der Mann alles damit anstellen könnte 😅
[np63fbx] (score 24, diepte 2) Füße die "Titten" am Boden 🤣
[np4mc7a] (score 23, diepte 2) ROT omg! JAAA, klar! Die find ich z.B. mega heiß! xD

Künftig rede ich von allen RGB Farben, ok?! xD
[np4joz7] (score 17, diepte 2) Und ich kenne nur wenige Männer, die tatsächlich einen Fußfetisch haben 🤷
[np4k5ut] (score 16, diepte 0) Männer haben die Fähigkeit alles Visuelle an der Frau zu fetischieren, solange der Akt mit dem Körperteil nicht abgrundtief unmenschlich ist. Alles, was feminim und unnahbar wirkt, sind Reizsignale. Im Falle von Füßen kann ich es mir vorstellen, dass es folgende Eigenschaften sind, die einige Männer anmachen: 

* Die Füße der Frau sind in der Regel kleiner. 
* Sie sind in der Regel weich. 
* Füße haben wie Hände auch, mehr Drüsen, die Geruch absondern. 
* Da die Bereiche für Sexuelles und Besitz im Hirn des Mannes eng zusammen arbeiten, gleicht eine "Eroberung" ihrer Füße einer Immobilisierung der Frau. Sie kann nicht entkommen – nicht in böser Absicht. 
* Füße sind Körperteile, die der Mann gelegentlich im Alltag sieht, aber nicht berührt. Offene Schuhe wirken kokettierend. 

Aber es gibt für jedes Körperteil irgendwelche Gründe, warum der Mann darauf abfährt. Im Endeffekt mag der (normale) Mann einfach den Körper der Frau und wird erregt, wenn der Rest auch noch stimmt. Auch gibt es den Effekt, wenn sich der Mann ausgiebig mit Aktfilmen, -bildern oder mit einer einzelnen Frau beschäftigt, die Primärreize mit der Zeit ihren Effekt "verlieren". Dann wird sich anderen Bereichen zugewandt und das Dopamin kann wieder funktionieren.
[np7johx] (score 13, diepte 3) wie in einem guten Tarantino-Film
[np4m1n3] (score 13, diepte 2) What? Wieso fast alle? Auch nur wenige, ich würde nicht sagen, dass Fussfetisch irgendwie weiter verbreitet ist unter Schwulen. Und nein, ich finde Titte nicht "eklig". Ich werde von Titten nicht sexuell gereizt, ja, aber schön können die Titten (und Frsuen) trotzdem sein.
[np4l9fu] (score 12, diepte 3) Woher willst du das wissen 😄
[np4ig3d] (score 12, diepte 0) Ich stehe selber auf Füße aber kann dir nicht sagen warum.
[np6au48] (score 10, diepte 3) Hier ist die Antwort OP
[np4t76j] (score 10, diepte 1) Das ist nicht korrekt. Männerhände sind für Frauen dramatisch wichtiger als Frauenfüße für Männer.
[np4it2e] (score 10, diepte 0) Neurologisch gibt es die Vermutung, dass das dieselben Reize auslöst wie bei 'normalen' Männern, die Brüste sehen. 

Dazu kommt dann noch der Fakt, dass viele Frauen recht viel tun, um die schön wirken zu lassen, man denke einfach mal an lackierte Nägel in hohen Schuhen.

Es ist schlichtweg noch nicht weit genug erforscht, warum es Fetische generell gibt. 

Guck dir BDSM an: prinzipiell machen da Leute Dinge, die gegen natürliches Verhalten sind, das aktive herbeiführen von 'Schmerzen'. 

Manche Damen lassen sich gerne ins Kissen drücken und geben dabei komplett ihre Kontrolle ab und bekommen dadurch Lust. 

Das ganze ist halt extrem vielfältig und durch Internet und stellenweise Memes etc wird ein gewisser fetisch auch irgendwann 'normal'.

Der Effekt war zuletzt bei 50ShadesOfGrey zu sehen, obwohl BDSM maximal falsch dargestellt wurde.
[np4kgty] (score 9, diepte 0) Jeder Jeck ist anders. Hatte auch mal eine Frau, die auf Füße stand.
[np7vy9z] (score 8, diepte 2) Ich gestehe hier und jetzt, ganz offen und zu 100 % ehrlich und euch ALLEN, dass ich auch ohne Fußfetisch "...so kindliche Fettfüße" nicht mag! Nun ist es raus, puh!1

/s
[np4j0zc] (score 8, diepte 2) Dem kann ich nur beipflichten 👍
[np4r4y3] (score 8, diepte 3) > Künftig rede ich von allen RGB Farben, ok?! xD

Rot, Grün, Blond? ;-)
[np4j6z4] (score 8, diepte 1) Tatsächlich ist meine Frau die einzige die ich kenne, mit einem Handfetisch.
[np4jju0] (score 8, diepte 1) Es hat auch etwas 'verbotenes', da viele Füße als dreckig ansehen. Das kann es noch interessanter machen, zumindest unbrwusst
[np629tw] (score 7, diepte 2) >  dass Männer mit Fußfetisch auf JEDE Art von Frauenfuß stehen.

Ballerinafüße ...
[np8i3cs] (score 7, diepte 2) > kindliche Fettfüße

🤣
[np62j89] (score 7, diepte 1) > diese V-förmigen Linien am männlichen Unterbauch?

Nennt sich Appolos Gürtel.
[np4jhpk] (score 7, diepte 2) Bin wie gesagt nicht vom Fach - Muss also raten.

Würd den Bereich des Gehirns jetzt mal ganz unwissenschaftlich als die „Find ich geil“-Zone bezeichnen. Auch Männer, die auf Männer stehen, finden ja gewisse Dinge attraktiv. Wahrscheinlich liegen diese Dinge im selben Bereich des Gehirns, der bei Heteromännern auf „Titten und Ärsche“ reagiert. Bei homosexuellen, die auf Füße stehen sagt das Gehirn dann halt nicht „Titten!“ sondern „Mukkis!“ oder was auch immer.

Ob und warum das bei Homosexuellen häufiger ist, kann ich nicht sagen.
[np4qg3h] (score 7, diepte 4) Aber echt wenn ich so darüber nachdenken könnte ich nach allem was ich weiß der einzige mensch auf der ganzen welt sein, der nicht ein Fuß fetisch hatt.
[np73lac] (score 7, diepte 2) Ich fand mich mit Absätze einfach selber geil 😂
[np4jqr8] (score 7, diepte 0) Warum stehen Frauen auf große Männer? Warum stehen Frauen auf gepflegte Hände? Das kannst du doch zu allem fragen
[np4jnyo] (score 6, diepte 2) Männer haben auch sekundäre Geschlechtsmerkmale? Da wird dann eben nicht mit der weiblichen Brust verwechselt sondern der männlichen? Außerdem gibt es ja auch noch Bart und Körperbehaarung, Po, kräftige waden usw.
[np4mss0] (score 6, diepte 4) Naja, dem widerspreche ich nicht. Deine These war aber, dass fast alle schwulen Männer Fussfetisch haben. Nicht, dass Fussfetisch der häufigste Fetisch ist. 

Und ich kenne nur einen schwulen Mann mit einem echten Fussfetisch und ein paar, die was mit Füßen machen würden. Also ganz weit entfernt von "wir alle".  Unsere anekdotischen Evidenzen sind also widersprüchlich.
[np4hmpk] (score 6, diepte 0) KA ob das stimmt, aber angeblich soll sich die Hirnregion welche für die Empfindungen der Füße zuständig ist neben der welche für die des Penis zuständig ist befinden.  

Ich persönlich stehe ja eher auf schöne Beine ...
[np6dqu0] (score 6, diepte 1) Die meisten Frauen stehen auf Füßen

Scnr
[np501yd] (score 5, diepte 3) Mir fallen spontan locker 6 ein. 🤣
[np5oij7] (score 5, diepte 2) Ich habe zum Beispiel sehr schöne Hände (und die sind teilweise auch der Grund warum ich jetzt verlobt bin :D)
[np5r00a] (score 5, diepte 3) Bestimmt ist das genau so ❤️ wünsch euch alles Gute!
[np60b9p] (score 5, diepte 3) Ja, klar. Ich habe mir auch eine Erklärung zusammengereimt, warum ich besonders auf lackierte Nägeln stehe. Und es gibt bestimmt physiologische Erklärungen für fussfetischismus. Aber ich kann nur sagen, bei mir hat es zB nicht das geringste mit Unterwerfung zu tun. Mich machen hübsche Füße halt einfach geil. Aber warum? Keine Ahnung. Es ist mir auch egal, ich leide ja nicht darunter und suche nach wegen das loszuwerden.
[np5ogae] (score 5, diepte 1) Ich denke mal, viele Frauen lackieren ihre Nägel und tragen hohe Schuhe, weil sie ganz genau wissen, dass (sehr) viele Männer darauf stehen.
[np6ybqa] (score 4, diepte 2) Danke fürs Kopfkino, ich hab lange nicht mehr an schöne Hände gedacht
[np85uj0] (score 4, diepte 3) [https://www.shutterstock.com/image-photo/swelling-legs-females-feet-standing-260nw-2450503377.jpg](https://www.shutterstock.com/image-photo/swelling-legs-females-feet-standing-260nw-2450503377.jpg)
[npamwd2] (score 4, diepte 3) Jede zu diesem Thema einschlägige Statistik und Studie, allerdings existieren in der Wissenschaft hier erstaunliche Lücken

Grundsätzlich gilt in etwa ca. 50 % der Frauen legen zT sehr großen Wert auf schöne, gepflegte Männerhände, wobei offenbar insbesondere die Anforderungen an deren Textur variieren

20 % der Männer weisen einen unterschiedlich ausgeprägten Fußfetisch oder eine entsprechende Präferenz auf
[np5wpg4] (score 4, diepte 1) Fetische in der Antike sind schwer zu identifizieren. Rollenbilder und Umgang mit Sexualität waren ganz anders als heute. Und so detailliert ist die Überlieferung nur selten. Der römische Konsul Lucus Vitellius zumindest verehrte bspw. die Füße der Kaiserin Valeria Messalina und zeigte diese Begierde auch öffentlich, indem er sie bat, ihr die Schuhe ausziehen zu dürfen. Zu Hause verehrte er dann ihren Pantoffel. 

Der altgriechische Schritftsteller Philostratus (irgendwas um 200 n.Chr.) schwärmte von den nackten Füßen von beiden Geschlechtern.

Waren das Fetische? Ich weiß nicht, ob der Begriff passt.

Eine Überblicksdarstellung zum Thema Körper und Sexualität aus historischer Sicht findest Du hier:
https://www.hsozkult.de/literaturereview/id/fdl-136870

Und dann gibt es da noch das alte China,  das besessen war von weiblichen Füßen - insbesondere den gebundenen, bei denen die Zehen gebrochen und nach unten festgebunden wurden (auch Lotusblüte genannt). Eine widerliche und extrem schmerzhafte Praxis.

1900 wurde das erstmals von der Kaiserinwitwe Cixi verboten - mit zweifelhaftem Erfolg. Ausgerechnet der Schlächter Mao setzte dann ab den 40er Jahren dieser Unsitte mit drakonischen Strafe ein Ende. 

Also irgendeinen zeit- und raumübergreifenden Zusammenhang scheint es da schon zu geben.
[np4tbuy] (score 4, diepte 1) Das ist auch genau der Weg. Nicht hinterfragen, warum welche sexuellen Präferenzen existieren. Der einzige Bereich im Leben, bei dem Selbsterkenntnis bei "Was genau macht mich glücklich?" aufhören sollte.
[np5o11w] (score 4, diepte 2) Naja, komplett falsch ist das nicht. Aber ganz so einfach würde ich es auch nicht machen. Klar, man muss nicht alles zerdenken, was einem gefällt. Trotzdem kann es spannend (und manchmal auch wichtig gerade im BDSM Kontext) sein, sich zu fragen, woher bestimmte Vorlieben kommen - gerade, wenn sie sehr stark sind oder vielleicht was mit Scham, Zwang oder alten Erfahrungen zu tun haben.  

Sexuelle Präferenzen entstehen ja nicht im luftleeren Raum. Bei manchen Menschen haben sie biografische Wurzeln, bei anderen eher zufällige Verknüpfungen oder einfach ästhetische Reize. Das heißt nicht automatisch, dass etwas „falsch“ ist. Aber ein bisschen Selbstreflexion schadet nie, solange sie nicht ins Grübeln kippt.
[np7kng2] (score 4, diepte 3) Klar, sich mit Absätzen selbst geil zu finden ist völlig legitim. Aber so ganz unabhängig von äußeren Einflüssen passiert das eben nicht. 

Schönheit ist kein inneres Naturgesetz, sondern entsteht immer im Spiegel der Gesellschaft. Wir alle wissen ziemlich genau, welche Blicke uns treffen sollen und wie wir gesehen werden wollen - ob von Männern, Frauen oder einfach dem allgemeinen Publikum, dem wir uns Tag für Tag präsentieren.

Dazu kommt: Es gibt tatsächlich Muster, die fast überall auf der Welt wirken: Symmetrie, ausgewogene Proportionen, das berühmte Verhältnis von Taille zu Hüfte, Dinge, die an den Goldenen Schnitt erinnern.

Aber was jeweils betont wird oder modisch als „schön“ gilt, das legt die jeweilige Zeit und Kultur fest. Mal ist’s die Sanduhrfigur, mal androgyne Schlichtheit, mal schwarz angemalte Zähne, mal Nägel in Pastellrosa.

Am Ende ist also sogar der individuelle Geschmack neben evolutionären Konstanten zu großen Teilen sozial programmiert. Nur fühlen wir uns halt besser, wenn wir glauben, es sei unsere ganz eigene Entscheidung.
[np4j7xr] (score 4, diepte 0) Sie sind weich, sie sind warm, sie gehören im Idealfall meiner Traumfrau. Die Form ist schön, ein Footjob ist geil wenn es von einer Frau kommt die dich liebt. Mehr gibts da nicht zu sagen.

Bei mir hat es angefangen als meine erste Freundin ihre füsse in meinen Schritt gelegt hat als wir zusammen auf den Sofa lagen. Das war warm,weich, ich habe ihr lächeln damit verbunden, sie massiert dann hat sie mich massiert. Und das kam automatisch von ihr. Meine letzte ex hat sich extra Klamotten gekauft weil sie das geil fand weil ich danach scharf war.
[np4kg4w] (score 4, diepte 0) Ich kann dir nicht sagen, warum mir schöne Frauenfüße gefallen. Sie gefallen mir halt.

Ist schwierig zu sagen. Warum mag ich Lakritze, obwohl viele Menschen Lakritze nicht mögen?

Auf der anderen Seite ist die weibliche Schuhmode ja auch darauf ausgelegt. High Heels haben ja nur deshalb eine Daseinsberechtigung. 

Eine bessere Antwort hab ich dir leider nicht.
[np4ku6x] (score 4, diepte 0) Also ich steh schon sehr auf Frauen Füße, da ich sehr devot bin und mich das geil erniedrigt aber gleichzeitig anturn da ich auf Erniedrigung stehe und finde Füße aber auch schön und sexy, tatsächlich aber nur wenn die Nägel lackiert sind. Mich fasziniert der Geruch und die dominante Art der Frau so was sie machen will an mir mit ihren Füßen und was so der nächste Schritt ist…
Ich bin da schon für alles mögliche offen was sie mit ihren Füßen machen darf an mir, ich weiß gar nicht ob ich das hier erwähnen darf.
[np59rt9] (score 4, diepte 2) Ne, nur das Poloch.😸 Aber hast irgendwo recht. Brüste beste.
[np5vaz7] (score 4, diepte 0) So seltsam ich's auch finde, es ist im Endeffekt auch nicht seltsamer als die Besessenheit mancher Frauen mit Händen
[np4i5xg] (score 3, diepte 1) Nicht alle die auf Füße stehen sind subs. 
Gibt große Überschneidungen (mich eingeschlossen) aber grundsätzlich ist das nicht das gleiche
[np4i8yl] (score 3, diepte 1) Was zur Hölle haben irgendwelche Sexuelle Präferenzen auf Körperteile mit "unterordnung vom Göttlichen Wesen Frau" zu tun?

Und heisst das im Umkehrschluss dass Typen mit Fußfetisch keine Sexistischen Arschlöcher sein können?
[np4le9u] (score 3, diepte 1) Interessante Theorie
[np5qj3e] (score 3, diepte 1) Aber warum tun Männer das? Welchen Vorteil haben die davon? Und warum sollten Frauen kein Interesse daran haben, ihre "Sexualität noch breiter aufzustellen"?
[npavszz] (score 3, diepte 5) Achtung, Klugscheißermodus an: Wir sprechen hier von 30 %-Punkten, 250 % so viel oder 150 % mehr, wenn von % gesprochen wird
[np4xcfd] (score 3, diepte 1) Hast du dazu ne studie/quelle?:) lg
[np4i52i] (score 3, diepte 0) Philosoph / wissenschaftlich habe ich noch das auch schon gefragt. Vielleicht weil es ein Körperteil ist, der heute mehr versteckt ist als Brüste oder so? Dann wäre interessant zu wissen, ob es das früher in der Antike schon gab, oder ob es ein modernes Phänomen ist.
[np4l4pm] (score 3, diepte 2) Klingt plausibel
[np69dv3] (score 3, diepte 4) Dann ist doch auch alles gut. Ich meinte nur,  dass es durchaus sinnvoll kann, dem mal nachzugehen. Gerade im BDSM Kontext - sonst geht's da irgendwann nur noch um höher, schneller, weiter und man wundert sich, warum eine bestimmte Praktik nicht mehr so kickt. Bei lackierten Fußnägeln ist das nicht weiter dramatisch. Bei Atemkontrolle kann das auch schon mal im Leichensack enden.
[np4koi2] (score 3, diepte 1) Dann müsste es aber auch ebensoviele Frauen mit Fußfetisch geben.
[np4j3ld] (score 3, diepte 0) Du willst auf emotionale Dinge rationale Antworten? Warum findest du z.B. Blau schöner als Rot?
[np4lb9j] (score 3, diepte 1) Aber rational besser erklärbar ;)
[np5q326] (score 3, diepte 4) Die gleichen evolutionären Gründe: Eine Frau mit schönen Füßen weckt den Beschützerinstinkt im Mann. Er empfindet sich als genau den  "großen Mann", von dem er glaubt, dass die Frau ihn "mit mehr Sicherheit" imaginiert und sich von ihm "beschützt" fühlt. 

Eine Frau, die den ganzen Tag auf den Beinen, mit den Männern auf der Jagd ist, barfuß oder in Graßschlappen über Stock und Stein rennt, für Nahrung und Wohlergehen der Gruppe und Nachwuchs sorgt, braucht keinen Mann als Beschützer.
[np4jwqt] (score 3, diepte 0) Ich hab jemanden im Bekanntenkreis der ist mega hart auf Füße aus. Er kann es selbst nicht erklären, ist aber schon fast exzessiv dabei. Ich finde Füße mal so absolut unerotisch. Da bin ich mehr der Arsch Typ 😅
[np4kh3c] (score 3, diepte 1) Wtf
[np4lhew] (score 3, diepte 3) Auch nicht besser als der Geruch :D aber jedem wie er mag.
[np4t1ry] (score 3, diepte 0) Es handelt sich dabei nicht um eine ausschließlich männliche Neigung; auch Frauen haben diese Kinks, und in WLW-Kreisen ist sie sogar recht verbreitet. Vermutlich würde diese Frage in einem Subreddit zum Thema Sexualität besser beantwortet werden.
[np52tpp] (score 3, diepte 1) Also wenn es danach geht... Ärsche kacken und stinken auch, wenn man sie nicht sauber hält.
[np6rn22] (score 3, diepte 0) Mein erster Gedanke: worauf soll er denn sonst stehen? Auf Händen? Jeder Mensch steht doch auf seinen Füßen! Dann las ich den Text und Danke! Ich find alleine raus.
[np7qct4] (score 2, diepte 2) Was sind denn kindliche Fettfüße?
(117 reacties met lagere score weggelaten)

=== THREAD 1nrwx0o ===
SUBREDDIT: r/FragtMaenner
DATUM: 2025-09-27  SCORE: 0  REACTIES: 164
TITEL: Was halten Männer davon, wenn Frauen Slip-Einlagen verwenden?
POST (source_id=post):
Hallo miteinander,

ich habe das schon in einem anderen Subreddit gepostet, aber mich interessiert speziell die Sichtweise von Männern, deshalb poste ich es auch hier. Sorry, falls das TMI oder unpassend ist, aber ich muss das einfach mal fragen.

Ich muss täglich Slip-Einlagen verwenden, weil ich da unten relativ viel Feuchtigkeitsproduktion habe. Medizinisch ist alles normal. Ich habe mich auf alles mögliche testen lassen und bin völlig gesund. Ich war auch  bei mehreren Ärzten und jedes Mal hieß es, da gebe es halt einfach ein Spektrum, „wieviel man hat“, das sei in einem normalen Bereich und da könne man nichts machen, das sei halt so. 

Grundsätzlich habe ich kein Problem damit, Slip-Einlagen zu verwenden. Aber was mich echt stört, sind die Auswirkungen auf mein Sexleben: Slip-Einlagen killen jegliche Spontaneität beim Sex. Ich mag das Thema nicht ansprechen, weil es halt echt mega unsexy ist. Und mich vor meinem Partner ausziehen mit Slip-Einlage im Höschen? Auf keinen Fall, da würde ich mich zu Tode schämen. Also muss ich jedes Mal unter einem Vorwand schnell ins Bad huschen, um das Ding unauffällig loszuwerden und das unterbricht die Situation halt immer genau zum unpassendsten Zeitpunkt. Es ist einfach nur unangenehm, frustrierend und ich bin schon mehr als genervt von der ganzen Sache. Und außerdem ist es anstrengend und ungut, das Ganze vor meinem Partner „geheim zu halten“.

Meine Fragen also: Stören euch Slip-Einlagen? Ist es für euch ein Abturner, wenn Frauen Slip-Einlagen verwenden? Sollte ich das Thema offen ansprechen oder lieber weitermachen wie bisher? Verkopfe ich mich da zu sehr?

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[nghjplp] (score 192, diepte 0) Ich habe gerade erst noch gedacht, oh die ist ja hübsch, hoffentlich trägt die keine Slipeinlage!
[nghk6hh] (score 63, diepte 0) ![gif](giphy|ZG5KTqutRAfZ6i5OVR)
[nghk49b] (score 60, diepte 0) Völlig irrelevant. Dient ja auch der Hygiene und Gesundheit und Wohlbefinden.
Jeder Mann der das eklig findet sollte sich damit mal beschäftigen 😅 ist doch völlig normal
[nghjf8v] (score 44, diepte 0) Neutral / vollkommen egal
[nghjm1j] (score 35, diepte 0) >viel Feuchtigkeitsproduktion

noice
[nghkced] (score 34, diepte 1) Bin ich doch nicht der Einzige.
[nghlct4] (score 27, diepte 0) > Und mich vor meinem Partner ausziehen mit Slip-Einlage im Höschen?

Das macht mich als Frau traurig zu lesen. Ich mein ob ein Slip in der Unterhose liegt oder ob man Periodensex hat ist jetzt auch kein großer Unterschied. Und mit letzterem haben ja die wenigsten Männer ein Problem. 

Wieso ist denn sowas vollkommen normales so schambehaftet bei dir? Hast du das echt noch nie mit einem Partner / Mann persönlich besprochen? Ich würde denken die würden dir sagen, dass das stuss ist. Und du musst es auch persönlich mal hören. 

Also, ich weiß da ist jeder anders aber normalerweise inspizieren die Männer ja nicht die Unterhose beim ausziehen? Ich finde sie meist in irgendeiner Ecke des Zimmers wieder.
[nghk6ex] (score 26, diepte 0) Nein, warum sollte das stören.
Das braucht dir auch nicht peinlich sein, das geht anderen Frauen auch so.

Die Einlage bleibt im Höschen, und die Spontanität kann ihren Lauf nehmen.

Sehe das nicht als Abtörner, ist halt so, na und.
[nghmb4w] (score 19, diepte 0) Nein, ist nicht schlimm. Ich fände es allerdings als dein Partner schlimm, wenn du das bei mir gar nicht ansprechen kannst. Für die erste Zeit verstehe ich es ja, aber das fällt mit der Zeit doch auf und ist echt unnötig kompliziert zu verheimlichen. Die meisten Männer dürften darin ein viel kleineres Thema sehen als du und wenn man damit offen umgeht, dürfte sich das auf jeden Fall positiv für spontanen Sex auswirken.
[nghkmtp] (score 18, diepte 0) ich les den titel und denk mir wtf
[nghl7s3] (score 16, diepte 0) Ist wie mit allen anderen Hygiene Produkten für die Frau, solange es funktioniert und sie sich damit wohl fühlt ist es top. Als Mann habe ich da weder etwas zu sagen, noch interessiert es mich am Ende des Tages welches Produkt für sie das beste ist. Ich will nur wissen wie die Verpackung aussieht, damit ihr auch das richtige Produkt vom Einkaufen mitbringe 😂
[nghkz2f] (score 15, diepte 1) Boah. Die Dame tut sich da schwer, ist verunsichert, holt sich Meinungen ein um sich evtl. besser zu fühlen und damit anders umzugehen und du Tastenheld hast nichts besseres zu tun als sie blöd anzumachen. Soziales Verhalten und Empathie üben wir besser nochmal vor dem nächsten Kommentar.
[ngi5evf] (score 12, diepte 1) Ich auch, danach ging es weiter mit...

"Ich hoffe ich lese gleich ganz viele Kommentare die sagen: Egal"

Ich würde nicht enttäuscht.
[nghvbcy] (score 11, diepte 1) ![gif](giphy|yJFeycRK2DB4c)
[nghmkvf] (score 11, diepte 1) Da hat jeder so seine Vorliebe, was mit dem Höschen nachm ausziehen passiert ;)

![gif](giphy|fAd17COGanvi)
[ngi814a] (score 10, diepte 1) Im Gegenteil ist erhöhte Feuchtigkeit für die Frau zwar lästig, für einen Mann aber irgendwie heiß auf lustige Weise. "Die ist so dauerrattig, die braucht Schlüpfereinlagen" 😂

Sowas muss man locker und mit Humor sehen, und die meisten Männer dürften das tun.
[nghkwni] (score 10, diepte 0) 1. Völlig egal.

2. Bitte nicht immer so wahnsinnig viel in Details reinhören, ich habe schon spontan auf einem Date ein Mädchen mit Stützstrumpf geballert und wir fanden das beide witzig.

Wir Männer sind horny und Du kannst Du die Dschungelqueen sein oder Omahöschen tragen, we do not give a flying fuck.
[ngi4o8f] (score 9, diepte 1) bwahahahahahahah 😂 herrlich!
[nghkmui] (score 9, diepte 0) Geht meiner Partnerin wie dir, täglich Slipeinlagen. Stört mich null, stört unseren Sex null. Einfach offen damit umgehen, ich glaube nicht, dass es ihn stören würde. Wozu verheimlichen? 🤔
[nghpuoi] (score 9, diepte 1 OP) Ja, ich komm mir grad auch ziemlich doof vor, dass ich mir immer so Mühe gegeben habe, das zu verbergen (zuletzt in einer immerhin 7-jährigen Beziehung), wenn das für Männer offenbar so ein non-issue ist
[nghuzsm] (score 9, diepte 2) Du hast es sieben Jahre lang geschafft das zu verheimlichen?
[nghkk4x] (score 8, diepte 1) Hahahhahahhahaha
[ngklgpd] (score 8, diepte 1) Frauen haben anscheinend auch Probleme
[nghjvxe] (score 8, diepte 0) Ist mit persönlich völlig egal. :)
[ngho2du] (score 8, diepte 2) Wie du schon sagtest…Ausfluss sieht man auch in der Unterhose. Ich denke die Männer wissen auch, dass der Ausfluss kein Produkt von Horny sein ist. 

Finde da müssen Frauen rausfinden woher die Scham kommt und das loswerden. Das geben wir nämlich an die nächste Generation weiter…und ein Leben ohne Scham über vollkommen normale Dinge ist definitiv ein angenehmeres.
[nghknck] (score 7, diepte 0) Ich glaub, wie bei so vielen Dingen, ist das ein selbstgemachtes Problem.

Rede mir ihm über das "warum außerhalb der Periode" und das Thema ist gegessen.
[nghln0v] (score 7, diepte 0) > Ich mag das Thema nicht ansprechen, weil es halt echt mega unsexy ist

  
Was ich persönlich ziemlich unsexy fände, wäre eine Partnerin, die nicht bereit ist, mit mir über sowas zu reden.

  
Zumal die Lösung sehr simpel ist: Mülleimer mit Deckel nebens Bett (oder wo auch immer ihr am ehesten spontan Sex habt), ist auch gut für etwaige Kondome, Papiertücher oder was auch immer man sonst so währenddessen an Müll produzieren könnte, den man dann ja vielleicht nicht nen Tag lang oder über Nacht offen rumliegen haben will.
[ngi3see] (score 7, diepte 1) Interessante Art, um die eigene fehlende Sexualbildung unter Beweis zu stellen. Mutig.
[nghkkrt] (score 6, diepte 2) Nee nee. 😷
[nghk3ve] (score 6, diepte 0) Stört mich gar nicht.
[nghk91p] (score 6, diepte 0) Was interessiert mich was sie da unten benutzt? Wenn ich ihr Höschen runterziehe, dann ist es halt da, aber interessiert mich in keinster Weise. Und wenn sie blutet, dann kommt ein Handtuch unterm Po und es geht zur Sache
[nghku1e] (score 6, diepte 0) Benutzt meine Frau auch täglich. Stört mich null.
Finde ich weder unsexy, noch eklig, noch sonst was.
[nghplxa] (score 6, diepte 0) Nur ohne Höschen,
kommst ans Döschen.

Slip aus und in die Ecke feuern, fertig.
[nghsbuy] (score 6, diepte 0) Ich spreche hier bestimmt für den großteil der männer wenn ich sage: "Ist mir völlig egal, hab ich noch nie länger als eine Sekunde drüber nachgedacht. ".
[nghux85] (score 6, diepte 0) > und das unterbricht die Situation halt immer genau zum unpassendsten Zeitpunkt.  

Einfach ohne Unterbrechung weiter machen.

Wenn der Mann nicht sein gesamtes bisheriges Leben in einem Mönchskloster verbracht hat wird er von der Existenz und dem Verwendungszweck von Slipeinlagen wissen.

Wenn es gerade alles gut läuft wird er kein Problem damit haben wenn da einmal kurz eine Slipeinlage im Bild ist.

Ich glaube es ist deutlich irritierender wenn du auf einmal verschwindest. Da stellt sich viel eher die Frage was genau gerade falsch gelaufen ist.
[ngi0tn7] (score 6, diepte 0) Dass man Slip Einlagen trägt ist so mit das absurdeste, was man vor seinem Partner geheim halten kann...
[ngigbpb] (score 6, diepte 3) Q.e.d.
[nghqly8] (score 5, diepte 2 OP) Danke fürs mich verteidigen, aber das ist schon ok :) Gerade die schockierten Kommentare zeigen, dass meine (bisherige) Ansicht zu der Sache für die meisten Männer völlig abwegig ist und ich mir da künftig also keine Gedanken mehr machen muss, was ich echt beruhigend finde
[nghl6it] (score 5, diepte 1) War klar dass wieder so eine asi boomer Kommentar kommt
[nghnnnv] (score 5, diepte 1) Wat
[ngi6h7i] (score 5, diepte 3 OP) Wohl nicht, wir haben ja das gleiche Badezimmer benutzt, wo ich die Slip-Einlagen aufbewahrt habe. Aber das Thema wurde nie angesprochen und ich habe halt darauf geachtet, dass er nie sieht, wie ich welche verwende.

Und ja, bevor du's sagst: Wir hatten diverse Kommunikationsprobleme...
[nghn9bu] (score 5, diepte 0) Braucht meine Frau auch, ist aber überhaupt kein Thema - ist eher dann später genial, natürliche Feuchtigkeit ist king 😉

Hast du einen festen Partner? Warum würdest du dich schämen, dich mit Slipeinlage vor ihm auszuziehen?
[nghvhg5] (score 5, diepte 0) Fucking hell, es ist ein Hygieneprodukt. Was soll schlimm daran sein?

Ich trage wegen meiner Inkontinenz auch aufsaugende Hilfsmittel und die sind definitiv größer als eine Slipeinlage. Die Alternative nichts zu tun wäre doch viel schlimmer, oder?

Es geht sich doch erstmal primär um dein Wohlbefinden. Und du willst mit Sicherheit keinen Partner, bei dem du dich nicht wohlfühlen kannst.

Und der Rest hat sich überhaupt nicht für deine Unterwäsche zu interessieren.
[ngigj0m] (score 5, diepte 0) Ah, es ist wieder Wochenende. Lass mich kurz nachdenken....



Häh?!
[ngis0lx] (score 5, diepte 0) Na, du schläfst hoffentlich nicht mit ungebildeten Dummköpfen.

Es ist ein Hygieneartikel. Nicht mehr, nicht weniger.

Wenn im Eifer des Gefechts seine Hand in deine Hose schlüpft, dann unterbrich kurz eure Knutscherei und sag ihm das. Wenn dir das wichtig ist. In etwa: "Hey, nicht erschrecken, ich hab eine Slipeinlage im Höschen!" 
Glaub mir, das könnte einem normalen Mann, mit gesundem Verstand, nicht egaler sein. Der nickt und will einfach nur weitermachen und fummeln.

Mein Sohn trägt sogar Tampons/Binden/Slipeinlagen in seiner Tasche mit herum, falls seine Freundin welche braucht.
Das hat er i.wann angefangen, da waren sie gerade 15. So niedlich. Jetzt sind sie beide 18. Also, wenn Jugendliche schon sehr reif damit umgehen, erwarte ich das von Erwachsenen erst recht.
[ngm7m9u] (score 4, diepte 2 OP) Wenn das so ist, ist das so. Aber nur um sicherzugehen: Du verstehst schon, dass man Slip-Einlagen nicht wegen Inkontinenz verwendet? Die Vagina ist halt ein selbstreinigendes Organ und die Sekrete gehen wegen der Schwerkraft halt ins Höschen. Ist bei allen Frauen so. Manche haben da halt etwas mehr, manche weniger
[nghneg7] (score 4, diepte 2) Rrrrrrrrrrrr
[nghnhyn] (score 4, diepte 0) Ich glaub ich steh auf der Leitung? Warum sollte etwas was du aufgrund einer speziellen biologischen Besonderheit benötigst abtörnend sein? Dein Freund ist (oder sollte zumindest einer sein) ein erwachsener Mann der hoffentlich in Biologie nicht komplett gepennt hat und um die Unterschiede zwischen Mann und Frau und um Unterschiede zwischen einzelnen Individuen Bescheid weiß. Andernfalls solltest du ernsthaft deine Partnerwahl überdenken.
[ngkmirn] (score 3, diepte 1) >Die Einlage bleibt im Höschen, und die Spontanität kann ihren Lauf nehmen.


Machst du keine genaue Höscheninspektion? 🤣
[nghxbks] (score 3, diepte 2) Mit 60 ist man aber doch schon die 1. Generation der Generation X.
[nghkvpd] (score 3, diepte 0) Hä. Das ist doch völlig normal warum bist du dir bei dem Thema so unsicher? Als Mann freut man sich doch wenn die Frau feucht wird. Das ist doch eher erregend als abschreckend.
[nghr197] (score 3, diepte 1 OP) Hm, eben, das ist auch mein Gedanke. Wenn man nicht kommuniziert, kann das noch viel merkwürdiger sein, weil der Partner sich dann was ich was für Erklärungen dafür ausdenkt.

Also in Zukunft klar ansprechen statt verbergen. Und für die meisten Männer scheints eh kein großes Thema oder der große Abturner zu sein, also habe ich mich da jahrelang umsonst gestresst
[nghl5fp] (score 3, diepte 0) also nichts stört mich weniger.
im gegenteil. wenn es für sie angenehmer ist die zu tragen find ichs gut.
hygiene ist doch was gutes.
[ngi33ix] (score 3, diepte 1) Liebs
[nghlbcl] (score 3, diepte 0) Das ist mir so egal, wie die Farbe deiner Socken.
[nghnlzg] (score 3, diepte 1) Ich kann OP aber schon verstehen.. und auch wenn der Slip nicht inspiziert wird, man sieht die Einlage und den Ausfluss, der je nachdem auch etwas gelblicher aussehen kann. Ekle mich auch selbst davor. 
Ich mache es so, dass ich zB die Slipeinlage erstmal trage, wenn ich weiß wir sind unterwegs/unter Leuten und dann nehme ich sie iwann auf der Toilette raus oder eben wenn man abends duschen geht. Wenn es Dochts spontan nicht geht, renne ich auch auf Klo. Aber ansonsten akzeptiere ich dann einfach für die paar Stunden das nasse Höschen, weil man kann es eh nicht ändern und ob in der Slipeinlage oder im Höschen, sieht man beides. Beim letzteren könnte man aber auch meinen, man ist Horny geworden
[nghln9u] (score 3, diepte 0) Es ist wirklich völlig egal. Weder ist das an sich komisch noch stört es irgendwie den Ablauf, wenn es hoch hergehen soll. Mach dir da keine Sorgen, sprich ggf. an, dass es dich verunsichert und du wirst sehen, dass der Ballast schnell von dir abfällt.
[ngk2w9r] (score 3, diepte 4) Also wenn meine Freundin mir nicht davon erzählt hätte, hätte ich wahrscheinlich niemals in meinem ganzen Leben einen Gedanken daran verschwendet 😂
Ich meine die Dinger werden ja auch im Fernsehen beworben, wie alle andern Hygieneprodukte auch. Ist doch ein normaler Gebrauchsgegenstand.
Aber sie hat es mir gesagt, eben damit es nicht zu einer unangenehmen Situation kommen kann. Denn die Einlage selbst macht für mich keinen Unterschied. Aber wenn diese eben jedesmal zu einer Unterbrechung führen würde, die niemals erklärt wird... Naja weißt du ja selbst wie so kleine Heimlichkeit zu großen Problemen werden können.
[ngsk9tv] (score 3, diepte 4) Tatsächlich finde ich auch nicht, dass das ein Thema ist über das man reden muss. Benutz die Dinger und gut ist. Warum sollte mir meine Partnerin sagen, dass sie welche benutzt? Ich sehe es ja. Völlig normal, kannst aufhören dir da einen Kopf drüber zu machen. Und wenn es jemanden stört, sei froh, dass du ihn los bist.
[nghmhuw] (score 3, diepte 0) Stören mich nicht.
[nghmhy8] (score 3, diepte 0) Meine einzige frage wäre du hast aber nicht deine tage oder? Verneint  
Selbstbefeuchtend ist doch super.
Es wird sicher immer wen geben der jammert
[nghsi70] (score 3, diepte 1 OP) Ich hab das einfach immer so gehandhabt bisher, weil ich dachte, Männer finden das zumindest unsexy, im schlimmsten Fall abstoßend. Da habe ich mich wohl jahrelang umsonst gestresst, so wie's ausschaut. Eh beruhigend, da habe ich künftig ein entspannteres Leben :)
[nghslcu] (score 3, diepte 2) Dann weißt du jetzt bescheid und kannst solche Deppen direkt aussortieren!😉
[nghp4gd] (score 3, diepte 0) Ich verstehe die Frage nicht.
[nghqwk3] (score 3, diepte 0) Hab ich in meinen 43 Jahren noch keinen einzigen Gedanken daran verschwendet. Und jetzt bin ich überfordert weil ich nicht weiß was ich dazu für eine Meinung haben könnte 😂
[nghtbpk] (score 3, diepte 0) Habe ich mir noch nie gedanken darum gemacht. Ich habe  in der Pflege gearbeitet und auch schon mal körnige kacke aus dem vaginal bereich herauszupfen müssen. Also von daher ist es irgendwie egal und ich bin mir ziemlich sicher dass es vielen Männern ebenso geht. Man sucht sich einen Körper nicht aus
[ngi0azl] (score 3, diepte 0) Slipeinlagen killen Spontaneität beim Sex?

Gut, dass ich das jetzt endlich nach Jahrzehnten sexueller Aktivität gelernt habe. Habe ich bisher nämlich nie gemerkt. Werde es aber ab sofort berücksichtigen.
[ngi0mg2] (score 3, diepte 0) Mir doch scheissegal, Hauptsache sie fühlt sich wohl.
[ngiq7xn] (score 3, diepte 3) Geld machen im Zweifel.
[ngiayqz] (score 3, diepte 0) Es gibt Männer die für die Slip Einlagen sogar zahlen würden…😬 Also, ne. Seh ich grad mal gar so kein Problem….
[ngic8lr] (score 3, diepte 0) Hat meine Frau auch wüsste nicht was daran schlimm sein soll 🫡
[ngign3p] (score 3, diepte 0) Real interessiert das einfach niemanden, das spielt sich alles in deinem Kopf ab.
[ngil2we] (score 3, diepte 0) Mir wäre es wahrscheinlich egal und was soll man anderes machen. Wenn dich das Thema trotz der vielen Kommentare belastet, wäre vielleicht Periodenunterwäsche eine Möglichkeit. Da gibt es mittlerweile einige Marken und verschiedene „Modelle“. Kostet in der Anschaffung erstmal was, dafür spart man langfristig mit den Einlagen.
[ngizugv] (score 3, diepte 0) Ich bin immer wieder baff über was sich Frauen anscheinend Gedanken machen, bzw. was Ihnen eingetrichtert wird worüber sie sich Gedanken machen müssen.

Ich kann mit Fug und Recht behaupten dass ich in meinen ganzen 40 Jahren auf diesem Planeten noch nie einen Gedanken, ob negativ oder positiv, an Slipeinlagen verschwendet habe. Das hat auf die Attraktivät einer Frau für mich ungefähr die gleiche Auswirkung wie die aktuelle Konstellation der Jupitermonde.
[ngjmqm4] (score 3, diepte 0) Ich weiß ja nicht wie es meinen Mitstreitern so geht. Aber wenn es schon soweit ist, dass das Höschen fällt, hätte ich für ne Einlage weder Blick noch Kopf oder auch nur einen Gedanken. Eher würde mich die Unterbrechung stören
[ngjvgga] (score 3, diepte 0) Ich frag mich manchmal echt, warum Leute so unsicher mit ihrem Körper sind. Wir leben nicht gerade im 18ten Jahrhundert und Hygieneprodukte sollten allgemein bekannt sein. Egal ob Tampons, Binden, … ja selbst Menstruations Cups sind in der Mitte der Gesellschaft ohne Probleme angekommen. 

Den Slip ziehst im Regelfall beim Sex wohl aus … ob da jetzt ne Einlage drin klebt oder nicht dürfte den meisten wohl egal sein …. Wobei es mich nicht wundern würde wenn das den ein oder anderen hier auf Reddit noch irgendwie ganz anders heiß macht 😂😂😂
[ngk0tdb] (score 3, diepte 0) Mach Dir nich so nen Kopp. Klar gibt es Männers die sowas stört aber Du wirst ja wohl kaum vor ihm damit rum wedeln, er sieht das Ding also 2 Sekunden und ob er sie dann überhaupt erkennt is fraglich.
[ngkh1te] (score 3, diepte 0) Was soll an Slip-Einlagen jetzt so schlimm oder abturnend sein? Ich garantiere dir, dass das der überwiegenden Mehrheit der Männer völlig egal sein wird.

Es ist eher dein Problem und eine Kopfsache, dass du dich dafür beim ausziehen vor deinem Partner schämen würdest. Ihn interessiert die Slip-Einlage garantiert nicht. Erst recht, wenn du dich vor ihm ausziehst. Da wird er sich nicht auf die Slip-Einlage konzentrieren. Die Augen sind dann ganz woanders.
(80 reacties met lagere score weggelaten)

