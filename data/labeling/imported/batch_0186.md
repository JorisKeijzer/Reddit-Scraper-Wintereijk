# Label-batch batch_0186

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
Schrijf het resultaat naar `batch_0186.labels.json` in dezelfde map, als JSON-lijst:
`[{"post_id": "...", "label": {...ThreadLabel...}}, ...]`, één item per thread
(4 threads: 1343ul0, 1e73cwe, 1ipidhw, 11lscj9).
Importeer daarna met: `python -m vocscraper import-labels`

=== THREAD 1343ul0 ===
SUBREDDIT: r/Austria
DATUM: 2023-04-30  SCORE: 6  REACTIES: 56
TITEL: Macheten-Mord in Wien: Opfer Hände und Füße abgehackt
POST (source_id=post):
(geen tekst)

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[jicurte] (score 28, diepte 0) Warum oe24? 

Weil sonst niemand darüber schreibt. 

Warum oe24 glauben?

Warum nicht? Der Boulevard hat seit jeher gute Verbindungen zu Polizeiinterna. Außerdem dürfte die Tat ziemlich lückenlos dokumentiert sein aufgrund der Überwachungskameras und der Zeugenaussagen die die Rettung gerufen haben. 

Was machen mit der Information?

müssts ihr wissen.
[jicuqw8] (score 25, diepte 0) wie in den Kartellvideos, nette Entwicklung ;)
[jiczstu] (score 21, diepte 0) Wenn das die oft erwähnten benötigten qualifizierten Facharbeiter / -Ärzte sind möcht ich nichtmal mit Halsweh zu denen. Oder eine Waschmaschine anschließen lassen.

Was geht mit den Leuten? Unvorstellbar wem sowas anzutun. Ich kann mir schon ein Messer in den Bauch nicht vorstellen. Aber wie wenig Mensch kann man sein und....

Die Täter sind Tiere. Ich weigere mich mich innerhalb der gleichen Spezies wie die zu sehen.
[jie6r7m] (score 19, diepte 0) Das Thema hatten wir schon vor ein paar Tagen.
Mein Post ist nach ein paar Stunden danach auf “Prüfung” gegangen und nie wieder aufgewacht

[Originalpost](https://www.reddit.com/r/Austria/comments/132i2uj/machetenmord_in_wien_opfer_h%C3%A4nde_und_f%C3%BC%C3%9Fe/?utm_source=share&utm_medium=ios_app&utm_name=ioscss&utm_content=2&utm_term=1)
[jid23y9] (score 15, diepte 2) Frag Katzen. Die killen auch ohne Hunger und legen dir die Leiche vor die Füße...

Ich pack diese blinde Brutalität im Bericht ur nicht.
[jidoc9t] (score 14, diepte 0) Alter Schwede. Bin dort um 6 Uhr morgens vorbei, ist mein Arbeitsweg - hab da nur noch gesehen, wie grad jemand mit am Wasserschlauch den Boden vor der Station gereinigt hat und dann die Polizeiabsperrung entfernt wurde, hat schon wild genug ausgeschaut dass ich mich ur gschreckt hab
[jidl008] (score 13, diepte 4) >Kannst mir bitte dann auch erklären was - bis auf die schon erwähnten Splatterdetails - der Nachrichtenmehrwert gegenüber etwa dem  
>  
>Artikel  
>  
>ist?

Diese von dir genannten "Splatterdetails" sind enorm wichtig um das Geschehene einordnen zu können.

Ich bin wirklich keiner der sensationsgeil auf jeden weiteren Mord oder Todschlag ist, der hier passiert. Aber die meisten Tötungsdelikte sind trotzdem Affekthandlungen. Was hier passiert ist - und ich finde das wird in der Berichterstattung verschwiegen - ist glasklar.

Hier wurde ein Mensch gefoltert, verstümmelt und gezielt hingerichtet. Ich sage gezielt hingerichtet, weil man mit dem Wort "Mord" so leicht umwirft obwohls ja eigentlich eh schon das Vorsatzdelikt und somit die schlimmste Form der Tötung ist. Hier haben 10 Leute jemanden geplant umzubringen. Das ist kein Todschlag, das ist keine Affekthandlung. Hier haben 10 Menschen \_geplant\_ jemanden zu töten.

Wie gesagt, ich verfolge nicht jeden einzelnen Mord, aber diese Qualität des Delikts erinnert mich an den tschetschenischen Flüchtling der vom Land Österreich eigentlich echten Schutz bekommen sollte und dann in Gerasdorf hingerichtet wurde. Und unser versiffter russophiler Hurenstaat hat ihn trotz Warnung nicht beschützt. Aber gut, anderes Thema.

&#x200B;

Ich finde diese Informationen sollten der Öffentlichkeit zur Meinungsbildung zur Verfügung stehen. Sie MÜSSEN sogar der Öffentlichkeit zur Verfügung stehen. Sonst kann sich die Bevölkerung kein umfängliches Urteil über die Situation bilden.

&#x200B;

Was die Typen betrifft, so sehe ich das anders als vielleicht viele denken würden: Die 10 dürfen niemals mehr als freie Menschen wo rumlaufen. Das "müssen" wir uns leisten. Lebenslange Sicherheitsverwahrung  in Österreich.

Und das ist übrigens wieder so ein Thema, warum es wichtig ist, dass die Bevölkerung umfassend aufgeklärt ist: Ja, die Wissenschaft sagt, dass höhere Strafausmaße nicht abschreckend wirken für gewisse Taten. Aber das hindert niemanden daran politisch, nämlich aus gesellschaftlichen Druck heraus, für so schlimme Taten höhere Haftstrafen dennoch zu fordern. Und damit so eine Meinungsbildung in der bevölkerung passiert, muss die Bevölkerung erstmals über solche Delikte aufgeklärt sein.
[jicwt92] (score 11, diepte 2) das wichtigste steht bei solchen oe24 Artikeln eh im Titel. Der Rest ist nur Rechtfertigung für das unterbezahlte Redakteurgehalt.
[jie7hbs] (score 10, diepte 1) Weil es offiziell keine Pressemeldung gibt oder eine Meldung der Polizei.

Dafür wird aber schon im Ausland darüber berichtet.

Ich glaube ehrlich das ist eine bewusste Nachrichtensperre.


Eigene Meinung:
Wir wissen, dass wir Österreicher oder Wiener viel sudern aber nichts tun. Wir regen sich über Gott und die Welt auf und gehen am nächsten Tag arbeiten.

Aber es gab davor die letzten paar Tage täglich solch ähnlichen Horrormeldungen. Wäre diese Geschichte mit den Macheten auch so groß rausgekommen würde im Lande und auch im Ausland VIEL mehr darüber geredet worden und würde einen Aufschrei provozieren.

Ich habe das Gefühl, dass diese Tat wenn sie im Mainstream angekommen wäre mehr Menschen dazu gebracht hätte nicht nur mehr zu sudern.

Und das hätte der roten Stadtregierung EXTREMST geschadet.
[jid21vc] (score 10, diepte 0) Schweden....
[jid8cdo] (score 8, diepte 1) Kann nicht Schweden sein. [Dazu haben die Handgranaten gefehlt.](https://en.wikipedia.org/wiki/List_of_grenade_attacks_in_Sweden)
[jid7wdh] (score 7, diepte 0) >nur einer der mutmaßlichen Täter \[...\] wurde verhaftet

Ist ja sowieso wurscht. Innerhalb kürzester Zeit ist der eh wieder draussen. Wäre ja unmenschlich Straftäter bis ans Lebensende wegzusperren.
[jicvxx7] (score 6, diepte 1) Wennst schon oe24 sharest, dann schreib wenigstens die wichtigen Infos aus dem Artikel in die Kommentare, damit die Trotteln kane Extraklicks von uns bekommen.
[jid871h] (score 6, diepte 1) >Weil sonst niemand darüber schreibt.

Würde einmal behaupten die anderen Medien vermeiden Berichte, weil sie genau wissen welcher Partei so etwas bei der nächsten Wahl bringen wird, weil alle anderen Parteien bei dem Thema beide Augen zudrücken.
[jieiin4] (score 6, diepte 2) Schon mal nachgeschaut was Delfine oder Fischotter so treiben? Weiß nicht, ob du dann noch so zu der Aussage stehen würdest.
[jiekzi2] (score 5, diepte 3) Ja aber es gibt nichtmal eine Pressemeldung/mitteilung der APA bzw. der LPD Wien.

Und das ist das eigenartige.

Ich vermute, dass es eine Nachrichtensperre ist da von den 10 Tätern ja 9 noch frei herumlaufen.


EDIT: Es ist Unverifiziert aber ich habe auf mehreren Quellen gelesen, dass es scheinbar ein Sharia Mord untereinander war.
Weil eben der Verstorbene gedealt haben sollte und das halt bei denen “Haram” ist.

Das würde (wenns wirklich stimmen würde) dem ganzen noch eine Härte dazugeben.

(Natürlich alle Angaben ohne Gewähr)
[jiem1rk] (score 5, diepte 3) u/[iamdisasta](https://www.reddit.com/user/iamdisasta/) meinte, in seine Spezies kommen solche Grausamkeiten nicht vor.
[jiee6tv] (score 4, diepte 2) Wo hetzt er? Gegen wen? 

Der Hetzer bist eher du.
[jienj7l] (score 4, diepte 3) Die mods sind einfach spinner.
[jien4c3] (score 4, diepte 1) Bei mir ist er immer noch auf "**Sorry, this post has been removed by the moderators of** r/Austria**"**
[jie3rhs] (score 3, diepte 2) Das wäre bei Standard Links auch angebracht
[jiddwt1] (score 3, diepte 2) habens halt ned in der Form.
[jiejxrr] (score 3, diepte 2) Morde werden in Österreich einfach nicht derartig in den Nachrichten gezeigt
[jien2zb] (score 3, diepte 3) Einerseits ja, die Zeitungen die seriöser wirken wollen scheuen sich bei uns davor gewisse Details zum Mordhergang preis zu geben.

Andrerseits passiert bei uns so wenig, dass jeder Mord der es in vielen Ländern wohl noch grad so ins Bezirksblattl schafft bei uns wochenlang durch die Medien getrieben wird.
[jiel1d8] (score 3, diepte 2) >Dafür wird aber schon im Ausland darüber berichtet

Hast du auch eine Quelle dazu?
[jid3yfg] (score 3, diepte 4) Wir? Ich muss mich da mit gar nix auseinandsetzen. Ich entschuldig mich sogar wenn ich im Bus wem auf den Fuß steig.

Und such jetzt,  mal wieder, das Gespräch mit meinen Katzen...
[jiem4aa] (score 3, diepte 1) Ah tatsächlich! Danke für den Hinweis!
[jieo5b7] (score 3, diepte 0) Milieubedingte Unmutsäußerung.
[jicx1kl] (score 2, diepte 3) OK, alles klar, und sorry fürs sudern :)
[jidgvs1] (score 2, diepte 3) Kannst mir bitte dann auch erklären was - bis auf die schon erwähnten Splatterdetails - der Nachrichtenmehrwert gegenüber etwa dem [Artikel](https://www.heute.at/s/neue-details-darum-ging-es-bei-macheten-attacke-in-wien-100267794) ist?
Und nichts gegen dich, ich denk auch, dass da drüber berichtet gehört und auch etwas getan werden muss. Die These, dass das die anderen Medien nicht berichten halt ich halt für falsch. Und wenn voneinander losgelöst ausgewählte Medien wie OE24, Drexxpress und RTL Nachrichten die selben Fakten wie vor einer Woche als Exklusivnews bringen, wäre natürlich interessant, ob da außer Klickbait noch was dahintersteckt.
[jid1ai3] (score 2, diepte 1) >Die Täter sind Tiere. Ich weigere mich mich innerhalb der gleichen Spezies wie die zu sehen.

Waaas? Na!

Seit wann töten Tiere einander einfach so? Seit wann sind Tiere zueinander grausam aus Spaß an der Sache?

Genau sowas wie hier beschrieben kommt nur bei der Spezies vor die wir als Menschen bezeichnen, ist also ganz und gar menschlich! Und ja, ich vermute mal du bist auch ein Mensch...
[jid374a] (score 2, diepte 3) Du versorgst die Katze mit Essen, die Katze revanchiert sich.

Sie hat einen Jagdtrieb ist aber nicht hungrig, da du sie ja regelmäßig fütterst. Ist nur logisch, dass sie dann ihren "Überschuss" mit dir teilen will.  Kann die oarme Gatze ja nix für, dass du ihre leckere Beute grausig findest 😉

Ist nicht wirklich vergleichbar.

&#x200B;

Ich versteh schon worauf deine Aussage abzielt!

Wir titulieren leider so vieles als "unmenschlich" was in Wahrheit Verhalten ist, dass einzig und allein Menschen an den Tag legen. Somit verharmlosen wir unsere eigenen unerwünschten Charakterzüge anstatt uns mit ihnen auseinanderzusetzen.

/rant over 🤣
[jiekjdl] (score 2, diepte 1) Naja, nachdem sehr viele Österreicher Großeltern oder Großonkel haben, die fleißig andere Österreicher bespuckt, durch die Straßen gehetzt, geschlagen, zu Tode gearbeitet, vergast und verheizt haben, sind wir vielleicht doch die gleiche Spezies.
[jienct0] (score 2, diepte 3) Woran erkennt man das? Einen von mir haben's ja voellig ohne Kommentar geloescht. Das "Mod-Mail" kann man sich auch wo hinstecken, anscheinend.
[jienj8h] (score 2, diepte 4) Genau diesen Beitrag ist es auch passiert.
Hier steht eben das es in Prüfung ist.

Bis irgendein Mod ihm einfach so ohne Begründung ihm löscht.
[jifa50g] (score 1, diepte 2) Standard und Express haben auch berichtet. Verschwörungstheorien sind selten wahr
[jieno9g] (score 1, diepte 5) Gibts denn gute Bilder von den Verdächtigen? Was glaubst du denn wie sachdienlich die Hinweise der Bevölkerung sein werden wenns nur um eine vage Personenbeschreibung geht?
[jienwjh] (score 1, diepte 6) Möglicherweise keine, können wir ja nicht wissen. Möglicherweise dienen auch die Hinweise nicht, können wir auch nicht wissen. Welchen Zweck es aber hat das praktisch tot zu schweigen entgeht mir immer noch 🤔
[jif1ljm] (score 1, diepte 4) Die Morde, die es bei uns in die Nachrichten schaffen, schaffen das öfter aus politischen Gründen anstatt ihrer Relevanz
[jieptzj] (score 1, diepte 3) Ja genau das is das Wesen von hetze. Is immer zielsicher, trifft immer die richtigen. Immerhin streitest es nicht ab. 

Im übrigen brauchst über oe24 kein schlechtes Wort mehr verlieren, das is Heuchelei noch dazu. "Hier der link aber bitte klickts nicht drauf" lächerlich
[jielo1y] (score 1, diepte 2) Was hat des mit dem jetztigen Fall zu tun das du da die Nazikeule auspacken musst?
[jieoq9p] (score 1, diepte 2) Zu diesem Fall selber: Ich traue mich wetten, dass ein Großteil der Täter einschlägig vorbestraft ist und nur wegen der zahnlosen Gesetze hier überhaupt frei auf der Strasse herumgelaufen ist. Weil es ist ja wichtiger Rehabilitation und die persönliche Prognose von Straftätern zu prioritisieren, als den Schutz der Gesellschaft vor diesen.

Zu der Frage spezifisch: Ob das als Mord durchgeht ist fraglich bzw. wird schwer zu beweisen sein. Dem wollte man vermutlich "eine Lektion" verpassen und hat dann ein bisschen "überreagiert". Also nach österreichischem Strafrecht klassischer Totschlag der mit gerade einmal 5-10 Jahren Gefängnis bestraft ist. Haltest du diesen Strafrahmen für angemessen, oder sollte man solche Menschen ohne Aussicht auf irgendeine spätere Entlassung für immer wegsperren?
[jiepawb] (score 1, diepte 3) Ich mein, wenn du keine Ahnung hast solltest du Kommentare dazu lieber lassen. Weißt du was ein Totschlag ist? Nach österreichischem Strafrecht sicher kein klassischer Totschlag - der ist eine Privilegierung von Mord und kommt nur zur Anwendung wenn eine Handlung im Affekt vorliegt. Jemanden in der Gruppe mit Macheten zu zerhacken ist sicher nicht im Affekt und niemand der sich mit der Materie auskennt wird das so sehen. Aber bitte, empör dich ruhig über strafrechtliche Bestimmungen von deren Anwendung du keine Ahnung hast.

Und ja, du hast offensichtlich recht. Sobald jemand vorbestraft ist, sollte die Person lebenslang ins Gefängnis, weil kann ja nicht sein dass so eine Person jemals wieder auf die Straße kann. Eigentlich müsste man für jede Strafe einfach lebenslang vorsehen, dann hätten wir das Problem nicht mehr. Ganz ehrlich, wenn du ein Gesetz als zahnlos bezeichnest bedeutet das rein gar nichts, da die ja sehr enthusiastisch immer und immer wieder zeigst, dass du von unseren Gesetzen keine Ahnung hast.
[jifr20b] (score 1, diepte 4) Was siehst du denn als gerechte Strafe hier? Nach welcher Zeit sollten die Täter frühestens entlassen werden können. Also bei vorbildlichem Verhalten während der Haft, bei dem die Täter eine Ausbildung nachholen und sich einsichtig zeigen?

Nur bedingte Haft? Ein Jahr? 5 Jahre? 10 Jahre? 20 Jahre? Tatsächlich lebenslang (leister in Österreich nicht möglich)?
[jifsiw2] (score 1, diepte 5) Oida, kein Geschworener wird jemals bezweifeln, dass das Mord war. Also 10-20 Jahre oder lebenslang. Bei der Grausamkeit bzw. Brutalität wirds entweder knapp unter 20 bis 20 oder direkt lebenslang. Würde ich in dem Fall auch beides dementsprechend als Gerecht empfinden. Und natürlich ist lebenslang in Österreich möglich. Im Maßnahmenvollzug sowieso aber auch im gewöhnlichen Strafvollzug. Nur weils in der Praxis nicht sehr oft passiert und man nach 15 Jahren verbüßter Strafe die Chance auf bedingte Entlassung bekommt, heißt das nicht, dass es nicht möglich ist. Ich seh jetzt nicht was an irgendwas davon problematisch sein sollte.
[jienfdl] (score 1, diepte 2) Jetzt ist dein Post auch in Prüfung so wie meines gestern 😅
[jiena43] (score 1, diepte 2) Ah gestern war er noch in Prüfung.
Frage mich was der Grund dafür war 🤔
[jieox4n] (score 1, diepte 0) Der Getötete ist Algerier und der eine Täter, den sie aus dem Donaukanal gefischt haben, ebenfalls. Hört sich für mich eher nach Familiengeraufe afrikanischer Art an als nach was anderem.

BTW: Mods, Ihr macht Euch gerade maximal lächerlich. Hier handelt es sich um ein relevantes Thema, denn eine derartige, bisher unbekannte, Gewalteskalation in Wien muss ohne Wenn und Aber diskutiert werden können. Zwei Postings, eines davon gelöscht, das andere "Awaiting Approval", das läßt Euch echt schlecht aussehen.
[jien7ac] (score 0, diepte 4) Ja, nicht das Leute mögliche verdächtige vielleicht melden könnten, das wollen wir ja nicht, wir wollen das das Volk ahnungslos bleibt 👌
[jiemb3l] (score 0, diepte 2) Gegen Abschaum hetze ich liebend gerne. Und gegen Wohlstandsverwahrloste rosa Brillenträger übrigens auch.
[jl3edhi] (score 0, diepte 2) Löwen töten die Jungen ihrer Vorgänger. Affen führen regelrechte Kriege gegeneinander. Aus Spaß an der Sache haben es diese Typen ja auch nicht getan, da wird jemand gegen interne Regeln verstoßen haben, oder es geht ums Territorium. Also ziemlich gleich wie bei Tieren.
[jidbk3o] (score -1, diepte 1) Vielleicht haben die anderen Medien ja am 29. nichts darüber geschrieben, da sie bis auf Splatter-Details schon vor einer Woche den selben Stand (Drogenmilieu, grausame Mißhandlungen, unkooperativer Verhafteter, ...) berichtet hatten?
[jid5ar0] (score -1, diepte 5) Warst auch net persönlich gemeint, war eine allgemeine Aussage und kein Angriff auf dich, also kein Grund in die Defensive zu gehen 😉
[jiejetv] (score -1, diepte 3) Jaja, ich wei ist ein Klischee im Internet gleich mit Nazis zu kontern 🤣

Aaaaaber: willst du etwas wie den Holocaust mit dem Verhalten von Delfinen vergleichen oder sind derartige Grausamkeiten ganz und gar menschlich?
[jieic1k] (score -1, diepte 1) Okay, hast du ein Beispiel dafür wo jemand wegen eines derart brutalen Mordes "innerhalb kürzester Zeit" wieder draußen war? Das einzige unmenschliche hier ist der ausgemachte Blödsinn, der hier wieder verbreitet wird.
[jiedmre] (score -10, diepte 1) >Warum oe24? 

Weilsd gern hetzen willst und ein Hetzer bist.

=== THREAD 1e73cwe ===
SUBREDDIT: r/cna
DATUM: 2024-07-19  SCORE: 37  REACTIES: 55
TITEL: I got hired at the hospital as a float I need the best shoes for working 12 hour shifts.
POST (source_id=post):
I’m so excited I got hired as a float working night shift. I will be working 12 hour shifts, I need the best comfortable shoes for being on my feet for long period of times. 

Thanks

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[ldxgnoa] (score 25, diepte 0) ASICS and New Balance are worth a look
[ldyamiv] (score 14, diepte 0) Don't forget compression socks! They make an amazing difference. I didn't see a noticeable difference between the expensive kind I got at a pharmacy versus the cheaper kind I got from a scrubs depot. But there's a big difference between either of these and regular socks!
[ldxiusp] (score 10, diepte 1) I work in the ED and can attest to this is the best way! Even though I’m a sucker and wear crocs Anyway! 

Don’t fall for the Clove shoes. They suck. If you don’t know what they are yet. You will soon enough
[ldxhbha] (score 10, diepte 0) I recommend going to a running shoe store like Fleet Feet to get fitted. I was wearing hoka bondi 8s because everyone said they were amazing, but they made my arches hurt. the pair that I was recommended at the store are much more comfortable!
[ldxidpx] (score 9, diepte 1) That exactly what I used when I was working the O.R. those were the only thing I could wear. Working in the o.r. is not for the faint at heart. I walked alot
[ldxq6a4] (score 8, diepte 1) omg same , got a pair of hokas and they were terrible. i tried brooks and they weren’t too bad but the new balance fresh foam are the real deal
[ldxlybc] (score 6, diepte 0) Try them all. 

I had one friend tell me Danskos were the best. They made *me* miserable. (Other clog-type shoes also.)

Tried Nike; most are too narrow for my Flintstone feet. The wides are not that much more comfortable either (though I'm sure it depends on the type chosen).

New Balance are okay. I've rocked those for many a shift. 

Cloves were below-average for me; the plus was the leather allowing all the stains of the day to just be wiped off. 

For clinicals in nursing school I wear the Hoka Bondis, and while they are ugly as *shit*, they are so freakin' comfortable. 

What I'm trying to say is, and started with - try everything. Everyone's foot is different. Walking styles are different. You need to try these babies out to see what makes you be able to finish a shift without limping.
[ldxuw41] (score 6, diepte 0) Tbh anything other than Nike. Don’t NOT buy Nike if you’re up n mobile for more than 8 hours or work in any type of hospital. I’ve had to purchase a new pair nearly every year. 
Looking into New Balance as well. Can’t seem to find Hokas fashionable.. yes they’re probably the most ergonomic shoes but the $200 price tag isn’t selling me either.
[ldxnwys] (score 5, diepte 3) The figs are cute and all but honestly they’re not any better than other NB! 

Also scrub wise ! Check out Mandala ! I used to die by figs and swore i loved them but mandala has some nice stretch to them!
[ldyhiah] (score 5, diepte 4) Mandala fits my big butt so much better and looks more flattering than my figs. And they’re cheaper!
[ldz9qzc] (score 4, diepte 1) I second my Altras! Not to mention the toe box is so roomy, so they’re perfect for my wide feet! Paired with compression socks, my legs and feet never hurt.
[ldzda16] (score 4, diepte 0) I’m telling you. Clove is amazing. They are made for healthcare workers. They’re waterproof (I didn’t believe them so I stuck my foot in the sink to try and it works) and they’re comfortable. I’m a nurse and I endorse them
[ldxmkyg] (score 3, diepte 2 OP) Omg lol I just seen them clove shoes. What about the figs new balance?
[ldy9wpd] (score 3, diepte 1) The important thing is to find what fits you well. Danskos are really comfortable for me, but each person is different.
[ldxn0w5] (score 3, diepte 0) Brooks are the brand I use. I am flat footed and they have a motion control sole that evenly balances my feet. When I was in the Air Force I wore Brooks running shoes for PT. They are a bit more expensive but worth every penny. A pair usually lasts for 3 years.
[le0ocxh] (score 3, diepte 1) Just curious what type of specialty you work in? A lot of my ED co workers and I hated them , waterproof was def a plus but felt after maybe a month they were worn down ( we average well over 20k steps a shift most days ) 
But when I was outpatient they loved them ! So I’m wondering if they’re more fir for a OP role ?
[ldzkspl] (score 3, diepte 0) Just don’t go cheap on shoes. I swap between Danskos, Asics, and Brooks. You’ll find what works best for you. Get support. Those concrete floors are killers.
[ldzomqn] (score 3, diepte 0) Crocs are my absolute favorite and go-to shoes
[ldzr31n] (score 3, diepte 0) It took me a few years to submit, but I finally broke down & got hokas...now any other work shoes are intolerable
[ldzt7dl] (score 3, diepte 0) Birkenstock Tokio or Bostons with compression socks! 

I’ve tried Hokas, cloves, Altras and others… and none of them will keep me as comfortable as the Birkenstocks after 3-5 12hr shifts in a row. 

They work especially well if you have wider feet with high arches.
[ldxp1lf] (score 2, diepte 4 OP) I think I’m going with New Balance Women’s FuelCore Nergize V1 Sneaker I used these when I worked as a caregiver and I had no problems. This is my first CNA job and I’m excited I got into a hospital setting :) the CNA’s have to wear royal blue. I’ve been looking at the sketches brand. They seem affordable. I don’t like the jogger styles I really like bootcut or tapered fit.
[le0nyz0] (score 2, diepte 5) Yes! Figs def aren’t worth the price IMO.
[le1t5q1] (score 2, diepte 5) mandala are too tight on my calves. I go for Cherokee infinity.
[ldxra99] (score 2, diepte 3) Please don’t waste your money on those. You can find the exact same model online different reseller sites. You’ll pay double on FIGs website. And this is coming from a fan of their scrubs.
[ldxry44] (score 2, diepte 4 OP) Yeah, I’ve decided not to go with those. I’m gonna get a good pair of basic new balances.
[ldxxunr] (score 2, diepte 2) i like my cloves lmaooo
[ldytswo] (score 2, diepte 1) asics and compression socks are a game changer
[ldygd2h] (score 2, diepte 0) Love love love my Altras. I work in a hospital and have days where I hardly sit and when I get home my feet don’t hurt at all. Amazon has some good deals on them sometimes too
[ldzlpyy] (score 2, diepte 0) Everyone I work with wears and swears by Hokas. They look comfortable AF, but I'm more of a clog girl but I'd look into it. You can get them off amazon easily.
[ldzs1ce] (score 2, diepte 0) Hit up a good sneaker store & try on all different brands. I went to fleet feet a while ago & found that sauconys fit me the best. Everyone has different feet & needs so you have to find the best pair for you.
[ldzt0ti] (score 2, diepte 0) Under Armor Charged Assert, everything else is too narrow. Lots of people wear hokas, but I don't care for the drop step.
[ldzww94] (score 2, diepte 0) I did a lot of asking other RNs and CNAs and medical folx when I was going for shoes. I also did a lot of just observing of what people where wearing in the field. Most folx were in OC (On Clouds) and Hoka. I chose Hoka. Very light, very comfortable and with my on my feet and moving lifestyle they are ideal.
[ldzx4b0] (score 2, diepte 0) I bought both non slip restaurant shoes and wide toe sketchers arch fit shoes. Then, took the restaurant shoe insoles out and put in the arch fit insoles. They are the perfect shoe now for me anyway. The shoes are super grippy, makes stepping on the occasional thickened juice much safer (thickened liquids are like stepping on a cartoon banana peel wirthout certified nonslip shoes) and the archfit insoles really help my messed up feet.
[le25gv0] (score 1, diepte 2) I actually love my cloves lol
[ldxo9nv] (score 1, diepte 0) Brookstone and Hoka maybe?
[ldxxra1] (score 1, diepte 0) i like my Cloves that way i can wipe them down w bleach wipes when i get pee/poop on them. their compression socks are also great.
[ldz4qj9] (score 1, diepte 0) I love my Brooks and my On Clouds. I rotate their wear during the week.
[lihs3ba] (score 1, diepte 2) Which types of shoes do you and coworkers like?
[ldzsije] (score 1, diepte 0) If your hospital’s float pool is anything like mine, you won’t need comfy shoes as much as you think because you’ll be sitting 85% of the time!
[le0dowe] (score 1, diepte 0) Brooks are my favorite

I get the big bulky "walking shoes" but the other styles are comfortable too
[le0dxnr] (score 1, diepte 0) My aunt has been a CNA for 20+ years, Ted hose socks and K-Swisses is what she swears by
[le0tiq7] (score 1, diepte 0) Hoka Bondi sr are my lifesavers
[le1454i] (score 1, diepte 0) I love Asics. Scheels has a crazy warranty if there's one near you I'd recommend purchasing there.
[le15qvt] (score 1, diepte 0) Love my HOKAS. Compression socks above all else
[le1efxq] (score 1, diepte 0) On3
[le1fe3s] (score 1, diepte 0) Danskos hands down!
[le1qna5] (score 1, diepte 0) Croc echos
[le1t99z] (score 1, diepte 0) I was a new balance and Crocs proponent for years until I got a donated pair of hokas. they're ugly, like really ugly, but damn if they aren't the comfiest, most supportive shoe I've ever worn.
[le26a12] (score 1, diepte 0) Hokas and compression socks
[le3q6rl] (score 1, diepte 0) On Cloud for sure
[le4lo6d] (score 1, diepte 0) I wear Hoka Bondi 8s, but Brooks Ghosts and OnClouds are great too
[le5k19k] (score 1, diepte 0) Wear a GOOD FITTING pair of compression socks for 12 hour shifts to save yourself varicose veins later on in life from the strain. Make sure they fit properly and they’re not too tight/loose. 
For shoes if your budget allows, go in to your local running store and talk to them about the kind of work we do, that your on your feet 12 hours a day lifting walking etc. and it needs to be non-slip. They can fit your foot perfectly and make sure the arch is correct for you to save you back/hip/posture problems later on in life. If you can’t afford that, I love my white Reebok classics, New Balance, HOKA shoes, ASICS, Nike are all great shoes as long as they fit well and you buy multiple, and accept that buying/wearing out shoes every few months is usually how it goes so I try to not wear the same pair every day to elongate its life. 
Also I always recommend stretching before your shift to prevent injury. Having good fitting high quality shoes prevents injury too.
[lehaiva] (score 1, diepte 0) Hoka
[ldxjsh7] (score 0, diepte 0) Nike air max
[ldztbjk] (score 0, diepte 1 OP) I was told it’s extremely busy because I’ll be covering in all areas med surge ,PACU ,tele  and we even have pediatrics.  The RN supervisor had said that between the hours of six and midnight, we get extremely busy because we have a lot of people being admitted from the ER. Also, I’ll be going back-and-forth between two different hospitals. I hope it’s busy especially because I’m going to be night shift. I can’t imagine sitting 85% of the time. 😬
[le03gfn] (score 0, diepte 0) Sneaker will do

=== THREAD 1ipidhw ===
SUBREDDIT: r/KitchenConfidential
DATUM: 2025-02-14  SCORE: 12  REACTIES: 55
TITEL: Chef's with super sweaty feet
POST (source_id=post):
The title says it all. I've been working in restaurants for sixteen+ years and I've never had an issue with sweaty feet. I've always worn clogs, usually Birkis, and I've generally really enjoyed them, especially with the low arch insoles. 

I recently got a pair of Bistro Crocs because I needed new shoes and didn't want to break the bank, they're super comfy and my knees feel way better after a long day wearing them. Here's where things get weird - my feet have never sweat this much in my entire life. I've noticed my entire body changing as I get a bit older, BO is way stronger too, but my feet are becoming a huge problem. 

When I get home after a 13+ hour day it looks like my feet have been soaking in a tub all day. It's gross, it smells bad and I'm having huge eczema breakouts which are painful and irritating.  

Has anyone else has this problem with Crocs? Is it an issue with the shoe or is it an issue with my feet? I'm definitely open to getting new shoes but I wanted to see if anyone else here has used Bistro Crocs and if their experience is similar to mine.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[mcs3aht] (score 38, diepte 0) Many years ago I worked with a guy who would change his socks halfway through the day (we all ran doubles every day). I asked why, and he said it felt like starting fresh. Like just walking in the door.
[mcs4qaq] (score 27, diepte 1) Changing socks in the middle of a long shift is incredibly refreshing.
[mcs2whl] (score 20, diepte 0) Good wool socks. They wick the sweat away from your feet. Changed my life
[mcs3lzs] (score 7, diepte 1 OP) I've tried it, hasn't worked for me.
[mcsbcse] (score 7, diepte 2) Have you tried a fresh pair halfway through service?
[mcsl68x] (score 4, diepte 2) Just to jump on this train… a quick splash of cold water on the face mid shift does wonders. It feels like starting fresh again, similar to the sock thing. 

It’s so easy to fall into the “lull” of service, these small little tricks help tons.
[mcs3l84] (score 4, diepte 0) Do the crocs breath the same as your clogs?  Maybe you've always been like this but the other footwear let your feet breath better so you didn't have the same issue.
[mcs3twf] (score 3, diepte 1 OP) That's what I'm thinking too, the general construction of the shoe is the same so I don't see why it's so different. I might try a sneaker style shoe that can breathe better.
[mcs2ga7] (score 2, diepte 0) Have you seen a podiatrist? 

What kind of socks are you wearing?
[mcs3gnx] (score 2, diepte 1 OP) I haven't spoken to a doctor yet, here in Canada I would need to make an appointment with my GP to get a referral which would take over a month, and then wait at least a couple more months for the actual podiatrist appointment. I'll definitely look into it but I was hoping to find something that can help in the interim.

Currently wearing [these Columbia socks](https://www.columbiasportswear.ca/en/p/mens-6pk-crew-with-pique-sock-DGU0244.html?dwvar_DGU0244_color=010) , I've also tried marino wool with no luck.
[mcsfnb2] (score 2, diepte 1) Why would I want my feet to be *even hotter*?
[mcugwbb] (score 2, diepte 5) Wools always itchy to me tbh. Like any wool even coats. I couldn't imagine a shift of that on bare skin
[mcs414w] (score 2, diepte 0) I think you need to switch back to an old pair of shoes for a week to do a comparison. Then you'll know if it's only the shoes
[mcs9or8] (score 2, diepte 3) I wish I was the type of person who could do this but I wear my work shoes into the absolute ground lmao
[mcs9khn] (score 2, diepte 0) I started having this problem with bistro Crocs about 3 years ago. The constant sweat causes my eczema to flair up on my feet, and then my feet become an itchy, peely mess. Now I keep my Crocs as slippers for when I need to run out to grab my mail or something, but don't want to lace up shoes.
[mcsa300] (score 2, diepte 0) I see you tried wool socks. Try some other materials. There are more than a couple of options for moisture wicking socks. I like ankle socks despite wearing Chelsea boots in the kitchen. I feel like it helps me keep cool. 

Look at some of the options regarding foot powder or lotions. 

Exfoliate your feet when you bathe. Get that dead skin outta here. It ain't serving you at all.
[mcschmd] (score 2, diepte 0) Changing your socks partway through your shift can help. Powdering your feet with body powder also helps. Tea tree/athletes foot spray at home. You want to have dry feet, damp feet are unhappy feet. Helps too if possible to have two pairs of work shoes that you wear on alternating days, so the other pair has time to dry out completely!
[mcseddb] (score 2, diepte 0) Get this and follow the instructions EXACTLY (start with new shoes).  It's the only thing that works:

[https://www.amazon.com/Your-Toes-Foot-Bactericide-Powder/dp/B005ML8J8C?th=1](https://www.amazon.com/Your-Toes-Foot-Bactericide-Powder/dp/B005ML8J8C?th=1)

After you give it a go, get this stuff.  It's the same thing but cheaper and no instructions come with it.  You NEED THOSE INSTRUCTIONS, so don't skip straight to this stuff because you'll fail:

[https://www.amazon.com/dp/B00DZ3YTGK?ref=ppx\_yo2ov\_dt\_b\_fed\_asin\_title](https://www.amazon.com/dp/B00DZ3YTGK?ref=ppx_yo2ov_dt_b_fed_asin_title)

Also, change your socks half way through your shift.
[mcshspp] (score 2, diepte 0) Dude cross are the worst for your feet. I wore them for 3 years and had the worst contact dermatitis for so long.

Switched to leather and no issues in 12 years.
[mcsoo4l] (score 2, diepte 1) meet me outside in 15. you won't.
[mcxkj0a] (score 2, diepte 1 OP) I don't know why I've never even thought of this, I just looked up some pictures and it looks exactly like what I have. I also have eczema on my hands so I just assumed it was the same thing.

Turns out my skin just sucks.
[mcs7f33] (score 1, diepte 2) Don’t take it for granted that you actually have a GP, can get a specialist appointment at all, and none of it will bankrupt you. 3/4 months? That’s so much better than the 15 years it’s been since I’ve seen a GP, for anything. Guess where I live.

Also, Crocs don’t breathe, they just trap all the moisture and heat your feet are generating. I wear Dansko clogs, and Doc Martin boots, and switch every day.
[mcsq61k] (score 1, diepte 2) Baby powder
[mct54mv] (score 1, diepte 2) Try 100% cotton socks. These linked are polyester and not great for sweaty feet. Also plastic /synthetic shoes don't breathe...invest in leather.
[mctv3js] (score 1, diepte 2) Wool is more breathable and moisture wicking than cotton.
[md9ppgd] (score 1, diepte 6) Merino wool is less itchy, and what the quality socks are made of, though some people are still sensitive to it.
[mdbvkan] (score 1, diepte 9) The fact that you can't fathom that someone else has different experiences than you tells me everything I need to know about you. I never claimed any of the straw man arguments you've offered. I get that you cantnhandle being wrong, but sometimes you are. This is one of those times.
[meh6hnd] (score 1, diepte 11) The actual physical properties of my foot after work are such that I prefer cotton. Why are you so worried about my feet anyway? It's weird, bro. Wool is sweaty. Cotton is not. It's not about wicking. It's about making them hot. I don't like it. Enjoy your wool all you want. Nobody cares. I'll continue to enjoy my cotton, as I think they're better, and my anecdotal experiences back that up with evidence. 

Ignoring the logical fallacies in your argument is your whole gimmick lmfao. The physical properties are that will is too hot. That's it. That's all there is to it. There's no gotcha. Just experience and evidence. 

Also, i never said wool is thicker. I said it's hotter. Please, look up how to read before trying to respond next time. I get this (my feet) are personal to you, but we're talking about real-world use, not hyoothetical situations in lab conditions. 

Again, I'm sorry you can't comprehend that other people may have other experiences. There is only one thing that is universally true for all people, and that's death. Everything else is subjective.
[mcsrp9h] (score 1, diepte 2) I see the clogs are leather are the crocs plastic?
[mcsu8kj] (score 1, diepte 3 OP) The birkis that I used to wear and the Crocs that I'm currently wearing are both some sort of rubber. That's why I'm confused, I had zero with the birkis, and even the crocs for the first few months. Now my socks are literally soaked through by the end of every night.
[mct0hhz] (score 1, diepte 4) If a change of foot wear doesn't do anything for you I'd be going to talk to a doc if you can afford it.

Have you still got the old clogs?
[mcs4kgb] (score 1, diepte 1 OP) I wish I still had them 😅
[mcs4yg0] (score 1, diepte 2) D'oh! Well I guess I'm the one that hoards the old pair in case something bad happens to the new pair  lol
[mcs9zjm] (score 1, diepte 4) Buy two and rotate next time, your back will thank you :)
[mcs4xso] (score 1, diepte 0) Don't suppose you could hose the dogs and towel off in the middle of the shift
[mcs5qn6] (score 1, diepte 0) Wool Socks & Carpe Antiperspirant Foot Lotion
[mcs6al6] (score 1, diepte 0) Mine always sweat, I maintain hygiene by changing socks frequently and when you get home and they're all soaked, it's the best opportunity when you shower to use a foot scrubber to get the extra skin off and that really helps with smell, pain, sweat etc
[mcsa4dk] (score 1, diepte 0) Antiperspirant on the bottom of your feet in the morning then change your socks every 4-6 hours and throw a pinch cornstarch in when you put them on.
[mcsxx39] (score 1, diepte 1) Can you throw armpit deodorant on your feet? I never thought about that
[mcxf0of] (score 1, diepte 2) Nobody’s came to stop me in the last 20 years
[mcy3sb1] (score 1, diepte 3) I actually tried it this morning tyvm
[mcxaiji] (score 1, diepte 1) Yeah, odor eaters (or just corn starch) is great between the toes. 


Mitchums or dry-sol can also be used around the body, but I'd recommend that only as a last resort
[mcsaeg7] (score 1, diepte 0) I also have very sweaty feet, but the bistro crocs were the only chef shoes I bought for about 10 years!

many have mentioned wool socks, which were life-changing for me. Lotrimin spray helps keep the skin a little more dry, and for odor you can use any product with salicylic acid - which kills the bacteria that produces BO
[mcshux8] (score 1, diepte 0) Smell wise lume or Mando works really well
[mcsjjc5] (score 1, diepte 0) Try washing with anti bacterial soap and using anti perspirant on your feet and toes.
[mcsln53] (score 1, diepte 0) My feet don't smell bad if I lay off the drinking for awhile. If you're a heavy drinker, consider that might be an impact as well.
[mcszdwe] (score 1, diepte 1 OP) Been sober for eighteen months!
[mcsmfds] (score 1, diepte 0) Crocks are fucking horrible and I will fight you.
[mcsysyo] (score 1, diepte 0) Microfiber socks? If microfiber can save me from swamp ass it should save you from wet feet
[mctafjb] (score 1, diepte 0) I broke down and started using Gold Bond powder. It helps.
[mctgv1a] (score 1, diepte 0) You might have athlete's foot, I had a similar issue, and my feet would peel when it got bad.

I started using a tolnaftate powder spray. The key with this isn't to murder it with the spray because the spray will gum up your socks that way. 

I zoot each shoe every time I switch to kill whatever might want to grow in my absence and apply the stuff directly onto my feet when I step in. Eliminates foot odor in your shoes too.
[mcxchgf] (score 1, diepte 0) Darn tough merino hunting socks
[md4chz0] (score 1, diepte 0) Well now that you mention it, my feet have been sweatier and stinkier since I’ve been using bistro crocs I just never made the correlation…
[mcuafzb] (score 0, diepte 4) Nope. Keep on sweating and stinking, though. that's your choice.
[mcz8a5w] (score 0, diepte 6) No. You absolutely will not. You can do very basic research about this, theres a ton of information out there, theres a reason long distance hikers will tell you cotton kills, its objectively a bad material for what you are using it for. It holds moisture and smells far more than wool. that's an objective truth, so its wild how youre trying to argue it. 

 Your cotton socks are never going to be as fresh as wool socks. Stay wrong, though. It affects you more than anyone else. I just can't imagine why you would make that choice when a better alternative is available. 

I wear wool socks year round in kitchens, and i live in a hot desert. You could pour mop water in my Crocs, and my socks will dry out in minutes. Ask me how i know.
[mczyko8] (score 0, diepte 7) I mean, I know what it is when I get home from work lmfao. So, yes, I absolutely will. 

Sorry your feet sweat as much as pouring buckets of mop water in your crocs. Mine don't. Stay gross. I'll stay happy and fresh over here.
[md9p134] (score 0, diepte 8) Nah, you're peeling off your socks after a workday. I'm glad i never have to experience that again. 

You're not fooling anybody, man. Idk if you can read, but my socks aren't sweaty. Because i wear wool. Im speaking literally about the mop water. This is a kitchen workers subreddit if you forget where you are.

I get that you really, really want to be right about this. But it's an objectively dumb take.

Nothing you say will change the fact that wool is more breatable, mosture wicking, and scent resistant than cotton. Freaking google it if you dont believe me. 

Tell me honestly, though, why do you think activewear and hiking gear are always synthetics or wool, and NEVER cotton? Think long and hard about that man. Trust me, you have not discovered some secret quality of cotton that the rest of the world has been in the dark about.
[meh5rbl] (score 0, diepte 10) Its not about different experiences dawg, its about the physical properties of matter. 

You dont need to know anything about me, i get that this is personal for you, but again, its the physical properties of matter we are talking about, so try to set your ego aside and focus on that. 

Btw, I'd look up what a strawman is before trying to use it as a gotcha. I could pick apart the logical fallacies in your argument, too.

Like how you think wool socks are thicker than cotton socks. You can weave wool thin, or cotton can be woven thick. These are your ancedotal experiences and do not reflect the actual physical properties of the materials being discussed. 

Sorry, the one pair of wool socks you owned sucked. Try darn toughs, you won't regret it.
[mcu32rc] (score -1, diepte 3) And thicker and hotter
[mcum0b1] (score -1, diepte 5) Lmfao. You can come smell my feet any time. I'll stay nice and fresh in my cotton socks.

=== THREAD 11lscj9 ===
SUBREDDIT: r/TalesFromYourServer
DATUM: 2023-03-08  SCORE: 27  REACTIES: 55
TITEL: The best shoes for being on your feet all day
POST (source_id=post):
I work with people who can spend their entire shift in Doc Martens or Vans, but if I wear anything other than my Ons I’m dead on my feet. Unfortunately they’re expensive as hell and a bit clunky for me. What shoes have y’all found to be the best as far as looks, comfort, and price?

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[jbdztpx] (score 19, diepte 0) I love my Skechers with a good insole too for extra comfort! But they're not exactly non-slip... Depending where your from shoes for crews Europe has foot wear by industry and I've had a few good pairs from there when I lived in the UK
[jbf4dvr] (score 9, diepte 2) Yeah,  but the "non slip"aspect leaves much to be desired...
[jbf7yj5] (score 6, diepte 0) Crocs have a great nonslip work shoe that I absolutely love.
[jbezsgo] (score 4, diepte 1) Sketches make some non slip styles too.
[jbeb9a5] (score 4, diepte 0) Thera-fit sneakers. They should have other non-sneaker styles, but I love sneakers and that's all I wear.  They run about $150-$175 but I swear they are the best shoes I've ever worn. I have plantar fasciitis, and these do the trick.  Vionic, Aetrex, and Hotter are all good brands, but Thera Fit are better.
[jbf7ucd] (score 4, diepte 0) I need wide shoes that don’t pinch my toes and I’ve had a lot of issues finding ones that are comfortable… right now I’m wearing a pair I bought on clearance at freaking Walmart bc they’re the only shoes that aren’t pinching my toes
[jbg10w1] (score 4, diepte 1) Crocs are the answer ✨💕🙌
[jbg9hrp] (score 4, diepte 1) Seconding the Crocs Bistro clogs, most comfortable work shoes I've ever had, plus they're very affordable. Depends if you're willing to compromise on style though, they're not the sleekest look. I mean you know what Crocs look like. These are the same but without the holes.
[jbf0j0d] (score 3, diepte 0) Dansko clogs
[jbgbd1w] (score 3, diepte 1) Hoka
[jbgbb5l] (score 3, diepte 0) Hoka. Hoka. And Hoka. Specifically the Bondi. Life changing for me. I even have their slippers (flip flops) too. I'll never wear anything else.
[jbgg47j] (score 3, diepte 1) Ya, I ended up getting a pair (Clifton 8) after asking a few delivery guys/other service people about their shoes. I had been noticing tons of hoka wearers, and they all said they're super comfy. I'm pretty happy with them. They have a ton of arch support, which starts digging in after a while, but maybe I need to try a different model...

My legs/feet never feel tired now, so that's good. Would buy again.
[jbdxqpp] (score 2, diepte 0) It is all about the arc support (especially if you have flat feet). Look for something with good arc support,  cushion and balance (wide flat outsole). Also, for a server non-slip is a MUST.
[jbfe72w] (score 2, diepte 3) I love mine. Not the best to look at but comfy as hell. Got mine at the art their outlet and they have me a discount.
[jbffnhe] (score 2, diepte 4) I love them too. I prefer my keens, they are great,  but at $125+ I gotta rock the skechers
[jbfh9s0] (score 2, diepte 1) I second this. I bought a pair of black sketchers at Ross and they are fantastic!!
[jbfhbrt] (score 2, diepte 1) I second skechers! They’re really not cute but they’re the work nonslip style with memory foam and support. I can work 10h shifts walking around and not be in pain. I don’t know where you are but they go on sale often in CAN and the US.
[jbesboi] (score 2, diepte 0) I use shoes for crews! They have a ton of styles with different features to suit what works for you best. They're comfortable, durable, and obviously lots of no slip, and water-resistant options. It also feels like I'm constantly getting emails with 15 or 20 percent off codes on top of already generally affordable shoes!
[jbfz0ws] (score 2, diepte 2) I know! Unfortunately, that is the one significant downside. I've found that they tend to run half a size large (not necessarily the worst thing at the end of a 12hour shift), however they are pretty good with returns should something really not fit well.
[jbeuses] (score 2, diepte 0) Nike air zoom Pegasus, I can wear those work all day and not feel it when I take them off
[jbgbl95] (score 2, diepte 1) Try Kizik.com.  1) they are slip on shoes.  (Live this feature.  2) they have nonslip soles.  3) they have a wide tie box.  I absolutely love them.
[jbh8o1s] (score 2, diepte 1) I get the spring step Manila clogs and they’re the only shoes that haven’t squished my toes. I usually order them from DSW
[jbfeua2] (score 2, diepte 0) i waited in doc martens for years...no slip soles are key
[jbfmiu0] (score 2, diepte 0) Clarks all the way. I can't believe I used to work in Docs once upon a time, and Vans are too flat.
[jbfo7lc] (score 2, diepte 0) SAS Shoes. Expensive but they last FOREVER.
[jbhcrds] (score 2, diepte 0) Slip resistant (or work) Crocs. Ugly, but I do not care. My feet and knees weren't aching anymore
[jbeohql] (score 1, diepte 0) I wear thursday boots, specifically the explorer combat boot.  They break in really easily, are super durable, and have gotten me through a ton of doubles (8 am to midnight, roughly)
[jbfy7pt] (score 1, diepte 1) Are they true to size?  I hate buying shoes online I really have to try them on. 😒
[jbhfmhf] (score 1, diepte 3) Thanks for answering!
[jbg7tsw] (score 1, diepte 2) I’ve found SFC to be very narrow. If you don’t have wide feet and all you’re worried about is the length, you’ll probably find them to be sized accurately, but I had to return a pair that I had bought with my fingers crossed.
[jbhfnzm] (score 1, diepte 3) Thanks for the info!
[jbf1zys] (score 1, diepte 0) I love Sketchers and Wolverines. They both have extreme cushioning and are comfortable for long days
[jbf3e5t] (score 1, diepte 0) I think better than buying expensive shoes is buying a decent enough pair of shoes and replacing the insoles. Recently got back into serving after a few years out of the industry. The first week or so I was ending my shifts with some back pain and leg fatigue. Basically gone since I've replaced my insoles.
[jblx522] (score 1, diepte 1) I have to buy the wide because of that too. Those treadsafe shoes kill my feet.
[jbfb6zl] (score 1, diepte 0) I like Merrell shoes.
[jbfeqde] (score 1, diepte 0) K-swiss tubes are my go to, comfy all day and they seem to hold up well, i usually get over a year out of a pair
[jbfse98] (score 1, diepte 0) Just about any pair of shoes can be this pair of shoes once you've found the inserts that work for you.
[jbfxr44] (score 1, diepte 0) Finn Comfort. They’re expensive and weird looking but they’re the best.
[jbg14m3] (score 1, diepte 0) Like your coworkers, I wore Dr. Martens. Was a server for a decade and never wore anything else. They're durable, attractive, comfortable, and non-slip. If you haven't tried them then I would recommend doing so.
[jbg1fza] (score 1, diepte 0) I have Forst nonskids that look like crocs without the holes, but with a closed heel. Most comfortable shoe I’ve ever worn. Pay about $30 for a pair. Much better than my Sketchers.
[jbg1wzf] (score 1, diepte 0) Blundstones. Also expensive and they take like a week or two to break in and pull on/off easily, but they’re the only shoes (boots I guess) that are still in awesome condition after over a year of wearing to work and elsewhere regularly. They are really light too.
[jbg40xb] (score 1, diepte 0) They are expensive but I have a pair of Hoka one one .
[jbg4ag9] (score 1, diepte 0) Birkenstock Superbirki's have a chokehold on me. Ugly as hell, though. For BOH they are unmatched.
[jbgba3w] (score 1, diepte 0) Shoes for crews or kizik.  I have both and they’re great !  I’m on my feet all day on concrete and have no issues
[jbhh96i] (score 1, diepte 1) LOVE Hoka!!!  Do they have slip-resistant, though?
[jbhv358] (score 1, diepte 2) They do indeed make a non slip one. And I believe it's a leather upper too so no mesh. Maybe. Lol but they definitely make a non slip. They'll let you wear them for a month no questions as well.
[jbghx7w] (score 1, diepte 0) I wear non slip sketchers. They're really comfortable and breathable too.
[jbh15uy] (score 1, diepte 0) I LOVE my Pumas. I work in an assisted living home and I’m on my feet ALL day (used to be a server and under armors were what I wore for that) but my pumas for what I’m doing now have helped my back and hips and they weren’t too expensive, so that’s a plus. I think I paid around $80 for them after taxes and such too
[jbhewkn] (score 1, diepte 0) Brooks.
[jbhh3ub] (score 1, diepte 0) Skechers For Work - comfy and non-slip!!
[jbhrgwr] (score 1, diepte 0) No longer in the industry, but I always put price and comfort over looks. Crocs all the way. I only have two feet, and wearing the wrong shoes has fucked them up for the rest of my life.
[jbhywsf] (score 1, diepte 0) New Balance are always recommended by many podiatrists. I think it's standard wear for hospital staff working 12hr shifts.
[jbil9cy] (score 1, diepte 0) I recently splurged and bought a pair of Snibbs. $150 so they're a bit pricey but I'm telling you - my hips, feet, legs and back all feel sooo much better after working doubles. Before this pair, I'd come home and have to elevate my feet and was always so sore. With my Snibbs I barely even notice that I have feet and legs anymore. They were designed by a career chef and an orthopedic surgeon. Seriously awesome
[jbjb2iw] (score 1, diepte 0) SAS, but I live near an outlet where I can get them cheaper. Had a pair last me eight years with insole replacements every two years. Nurse shoes, made for comfort and support, non-slip. These days, insoles are 30, shoes are 200. $120 @ the outlet in San Antonio. I think I still came out ahead of buying cheaper shoes that I'd have to replace yearly. Boot economics in action. Also, I had a lot less knee and back pain wearing them.
[jbjb9oe] (score 1, diepte 0) Do you have flat feet or an arch?

My flat feet like Under Armor and New Balance.

I've heard that people with arches like Nike.

