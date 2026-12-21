# Label-batch batch_0335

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
Schrijf het resultaat naar `batch_0335.labels.json` in dezelfde map, als JSON-lijst:
`[{"post_id": "...", "label": {...ThreadLabel...}}, ...]`, één item per thread
(4 threads: 1xjmz9l, 1s9tg8w, 1id21uq, 1xx399h).
Importeer daarna met: `python -m vocscraper import-labels`

=== THREAD 1xjmz9l ===
SUBREDDIT: r/Hypermobility
DATUM: 2026-10-30  SCORE: 16  REACTIES: 37
TITEL: Hypermobile feet and transitioning to barefoot shoes
POST (source_id=post):
I have Hypermobile feet and have been suffering a lot from pain in all parts of my foot whenever I stand or walk (obviously). My podiatrist explained that because of the hypermobility, I don’t have as much cushioning in my feet as an average person, which is why I developed metatarsalgia (crippling pain in the balls of my foot) after I started wearing my beloved vivo barefoot sandals. I still call them beloved, and my podiatrist still recommends I stick with barefoot shoes (with some added shock absorption), because despite worse metatarsal pain, they relieve my godawful arch pain and some of the heel pain.   
I’m looking for a pair of relief shoes though for days I can’t wear my barefoot shoes because my foot has cramped up from pain or Birkenstocks because they’re too hard. It needs to be a shoe with a wide toe box like a barefoot shoe, and no supports inside (they make it much worse) but have enough padding and shock absorption. I currently make do with platform crocs which are foamy of course but they’re too spacious and I feel like my feet are slipping about and it feels too insecure for a long day’s wear. Any suggestions?

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[19rw5n8577wn9] (score 17, diepte 0) Some Altras are less cushiony than others, but still giving some shock absorption... I grabbed these for $75 at REI's discount rack ... I always check the men's and women's racks for deals 😊 


https://www.rei.com/product/241741/altra-superior-7-trail-running-shoes-mens?redirect-pup=false
[19rw9ve70r7r7] (score 7, diepte 1) Hoka Bondi's have arch support and they lack a wide toe box.
[19rwfhkr7pon4] (score 6, diepte 0) Try Lems. They are zero drop and wide like most "barefoot" brands, but have a thicker sole like "normal" shoes. I really like their boots.
[19rwuohu0mrcx] (score 6, diepte 0) I really like Lem’s for my days where I need a little cushion. Idk if you’re familiar with Anya’s reviews, but she reviews different shoes and has some lists for beginner/transition shoes as well as recommendations. I think her site is a great resource because she is actually hypermobile too
[19rw69j37ggsi] (score 5, diepte 1) I really like Altra as well. If you check out their website, they make it very easy to see how much padding and drop each shoe type has. ALSO they've got a 30 day "trial run" if you buy through their website directly so if you end up not liking them, you can return them even if you've worn them.

...this makes me sound like a paid sponsor or something but I honestly just really like them, despite the fact that the first pair of running shoes from them gave me blisters in the heel - that kind of thing is so person-dependent though that I still recommend them. I like their walking shoes (Voyager, I think?) a lot and I'm trying another pair of the dedicated running shoes to see if a different model suits me better because the fit is otherwise perfect for me.
[19rwou0wnjoxv] (score 4, diepte 0) Do you have the traditional Birkenstocks or the Comfort Sole versions on their shoes?

I’m really confused about the recommendation for barefoot shoes as they tend to have less cushioning than even regular shoes, and the solution to less cushioning doesn’t seem like it should be even less cushioning. 

Fat pads thin out on our feet with age, and a heel cup can often become necessary to prevent severe heel cracking as the fat pad thins.
[19rw4s5etclc0] (score 3, diepte 0) I really like Topo sneakers, they have a few with minimal padding
[19rwh16lc9mv7] (score 3, diepte 0) I also went for barefoot shoes and experience less heel pain. I recently also bought barefoot walking shoes. They have a slightly thicker sole than my other barefoot shoes. Maybe that is an option? I know there are different stages (if thats the right word for it?) of barefoot shoes, where some have more padding than others. My barefoot walking shoes are from Xero.
[19rxcuyjtvj7k] (score 3, diepte 0) Hobibear do great barefoot and wide toe shoes that are cheap, hard wearing, and weatherproof (most barefoot options are summer shoes or canvas at best). You can buy via Amazon but it’s sometimes cheaper from their website.

I also find their insoles are much more padded than most barefoot shoes, and their boots give a certain amount of ankle support which can help a lot.

Other than that it you want a more supportive shoe with wide toes and good cushioning my go-to brands are Merrell and Keen, though I find I have to size up a bit in Keen.
[19rw5f551khs2] (score 2, diepte 0) I have On Clouds for my main tennis shoe, and wear my vibram furoshiki barefoot shoes a lot.
[19rwu3lgldzwl] (score 2, diepte 1) Altra Lone Peak may be worth considering. Basically barefoot, but a thicker sole. Comfy. Ive only purchased the wide width version, but I love it!
[19rxy6sjdfaio] (score 2, diepte 4) All Nike shoes? Every single different model? And you have no idea why and no evidence to back it up beyond "my PT said so and gave me no further details what so ever"?
[19rw9gvtcg1kz] (score 2, diepte 0) Take a look at [these Whitin sneakers.](https://www.amazon.com/WHITIN-Barefoot-Sneakers-Minimalist-Comfortable/dp/B0BMFBWDXB/ref=sxin_11_pa_sp_search_thematic_sspa) They look like Vans but have a wide toe-box, flexibility, and a bit more cushioning than other barefoot shoes. (they're also $36 which is nice)
[19rwei36y0su8] (score 2, diepte 0) I have New Balance runner shoes for my wide feet, they have a size 4e width. Excellent transfer of weight to pavement. Best purchase ever. 

I’m not a fan of barefoot shoes, there is no shock absorption.
[19rwncxf2j1fp] (score 2, diepte 0) Is it your transverse arch that's fallen, the one that runs across your foot beneath the toes. Mine has fallen,I love bare feet but it just hurts too much for even one day. I was told to find non twisting soles and uppers, and found Salomon's to be the best for me. 
I miss bare feet so much.
[19ryowmg3clqd] (score 2, diepte 1) I basically live in flip flops. I had pain in the ball and heels of my feet. I read that I needed arch support and heel cups in my shoes. Also, wearing flip flops meant I was gripping with my toes when I walk. I went on Amazon and bought a $30 pair of flip flops with the support I need. It was like magic. My feet felt so much better after a very short period of time.
[19s12ypmp7vgl] (score 2, diepte 1 OP) I did not know her, thank for the recommendation!
[19ryfzx1ceq69] (score 2, diepte 1) i was gonna rec them myself - i wore hightops all though highschool and college, they're just the right combo of toe space plus ankle support, and you can put insoles in them if you want, too
[19rwopep3iwht] (score 1, diepte 1) Love altras!
[19s12y5bpxkoz] (score 1, diepte 2 OP) Thanks!
[19rzjn3g5tpmo] (score 1, diepte 1) Yeah the toe clutching thing is common with cheap flip flops
[19s12xv51u5fn] (score 1, diepte 1 OP) Thanks!
[19rw6ednbrf2b] (score 1, diepte 0) In addition to Altra, which someone else recommended, you might like Nike Metcons - they're more in line with "regular" shoes but generally have a pretty generous toebox. They have minimal padding and support (or at least they used to - I wear Metcon 5s which I buy second hand like a lunatic). The more current version may have changed a bit, but are worth trying I think.
[19rxdwji48s1x] (score 1, diepte 2) And why do you say that?
[19rw9p8loa3gi] (score 1, diepte 0) Maybe Lems? Or BeLenka recovery shoes?
[19rwlkrbsbfnk] (score 1, diepte 0) Altras are excellent. I put orthotics in mine. Hokas aren’t bad if your feet aren’t too wide but I have wide flat feet so Altras work better.
[19rx2ixjpnx1h] (score 1, diepte 0) Rocketdog. Particularly the "jazzy" shoes. 2nd most comfortable shoes ive ever worn. 1st most comfy are my barefoot shoes he
[19ry9ikoibait] (score 1, diepte 1) Also available at AliExpress. Mine cost only about the equivalent of $35 US, but I'm in NZ so low tariffs
[19rxghiezxw5e] (score 1, diepte 0) You may want to give Converse/Chucks a try-on depending on how much cushion you are looking for.
[19rxsdaye48w2] (score 1, diepte 0) My podiatrist is old and swears we all need arch support but I promise my feet feel worlds better when I’m in barefoot shoes.
[19rz6f2a88o3o] (score 1, diepte 0) I wear silas insoles for low arch with cheap decathlon shoes 👍👍
[19rziowkcto91] (score 1, diepte 0) Be careful. I went up FOUR widths in shoes after a few years barefoot 24/7.
[19s12xh325lvn] (score 1, diepte 1 OP) Whoa!!
[19rwr1nh4660z] (score 0, diepte 1) No Nikes!!! They are awful for your back!!
[19rxj6gj4twxt] (score 0, diepte 3) My PT said they are horrible for your back, look it up before downvoting. He is an orthopedic PT and the one who tested me for hypermobility.
[19ry5awxqhjpc] (score -1, diepte 5) Ok? Then wear them, but I have never found a comfortable pair and they are a shit company so I don’t care to look it up.
[19rw77vwxrg8z] (score -4, diepte 0) My main shoes are hoka bondis, definitely reccomend trying on a pair if you can and see how they feel

=== THREAD 1s9tg8w ===
SUBREDDIT: r/Pflege
DATUM: 2026-04-01  SCORE: 12  REACTIES: 37
TITEL: Einlagen/Vorlagen
POST (source_id=post):
Hallo liebe Kollegen in der stationären Langzeitpflege,

Gibt es in euren Einrichtungen auch das Problem, dass das Budget von der Krankenkasse für Einlagen/Vorlagen für inkontinente Bewohner nicht ausreichend ist? Mittlerweile kaufen einige meiner Kollegen sogar privat Einlagen für die Bewohner, da die Angehörigen, wenn es überhaupt welche gibt, oft finanziell nicht dazu in der Lage sind selbst noch welche dazu zu kaufen, was bei der Höhe der Heimkosten verständlich ist.

Ist das ein Problem, welches es in euren Einrichtungen auch gibt oder ist vielleicht der Versorger, mit welchem die Einrichtung, in welcher ich arbeite, vielleicht einfach zu teuer?

Ich würde mich sehr über Einblicke in eure Erfahrungen freuen.

Edit: Bei uns bekommt jeder Bewohner, einmal pro Woche die für ihn die ganze Woche vorgesehenen Einlagen.

Natürlich haben wir versucht immer mehr und mehr Toilettengänge durchzuführen, was leider kur dazu führt, das die Einlagen dann halb/viertel voll sind, während des Toilettengangs kalt werden und dann wahrscheinlich sehr unangenehm für den Bewohner werden und nur noch häufiger gewechselt werden müssen.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[odr0g8a] (score 16, diepte 0) Achtung möglicherweise veraltete Infos:

- Teilweise haben Pflegeketten ihre eigenen Tochterfirmen, die die Pauschale der Kasse einsacken und dann sehr wenig ausliefern.

- Mitunter fehlt die Diagnose "Inkontinenz" und manche Bewohner bekommen nix durch die Pauschale geliefert und werden dann durch andere mit subventioniert, wenn das Inkomaterial zentral verteilt wird.

- Manche Heime versuchen "Komfort-Produkte" wie Pants ans Klientel zu verkaufen um mitzuverdienen. Dann geht's teilweise nicht nach Bedarf, sondern nach Gewinn.

Und laut Gesetz haben Versicherte Anspruch auf eine Versorgung, die im Einzelfall auch den medizinischen Bedarf deckt. Wenn ein Bewohner aufgrund einer Hauterkrankung oder starker Inkontinenz mehr oder saugfähigeres Material benötigt, muss die Kasse dies auch ohne private Aufzahlung leisten. Muss halt ein Arzt bestätigen.

Viele Heime scheuen jedoch den bürokratischen Aufwand für diese Einzelfallanträge oder bekommen es einfach nicht gebacken. 

Wenn ihr einen Medizinproduktebeauftragen habt, der keine Pflaume ist, würde ich mich mal bei dem informieren oder wer auch immer bei Euch für die Inko zuständig ist.
[odrodft] (score 12, diepte 0) Bei uns ist es auch schwierig. wir kriegen einmal im Monat ne Lieferung. Da müssen wir bis zum 10. des Monats gemeldet haben, welcher Bewohner welchen Verbrauch hat. Ändert der sich dann danach doer wir kriegen einen Neueinzug, der dann auch Material braucht sind wir gelinde gesagt angeschissen. 

Auch haben wir eine Patientin, die so viel (gerechtfertigten) Verbrauch hat, dass sie lt. unserer Zuliefererfirma Hegro total am Limit ist. Auch die Krankenkasse hat schonmal 250 Euro vom Sohn zurück gefordert.

  
Für mich, bin ich ganz ehrllich, ist das ne absolute Körperverletzung. Der Verbrauch ann sich jeder Zeit ändern und es ist nen gottverdammtes Grundbedürfnis. Ja. das zeug ist nicht günstig, aber es ist nen beschissenes Grundbedürfnis.
[odrzdnm] (score 7, diepte 3) Wtf? Wieso soll ich das gerne so haben wollen? Das ist halt die Tatsache und du beharrst hier darauf, deine Oma nicht zu versorgen und meinst dann noch so "ätsch, und was wollt ihr machen?"

Ja, ist besser, dass du deine Oma nicht versorgst, du gehst wohl lieber erst mal weiter in den Kindergarten.
[odsrz0n] (score 6, diepte 7) Ja genau, was hast du überhaupt mit deiner Oma zu tun? Die arme Frau, dass sie dich als Enkel hat
[odqui7a] (score 5, diepte 0) Und genau aus dem Grund werden Pfleger erbarmungslos ausgeleiert. xD
[odroayo] (score 5, diepte 3) Äh, ja. Was ist deine Alternative? Bei anderen klauen? Ich arbeite mit jüngerem Klientel und bei uns liegt das Problem auch in der Periodenversorgung.    

Natürlich lasse ich keinen in irgendwelchen Ausscheidungen liegen. Dafür hat mal irgendwer irgendwas wo abgezwackt damit das eben nicht passiert. Aber in letzter Konsequenz ist doch jedem klar, dass eben genau das geschehen müsste, damit sich das ändert.
[odru1ra] (score 5, diepte 7) Nun ja. Man kann das Problem der Inkontinenzmaterial-Versorgung durch ein Gespräch mit der Einrichtung und/oder dem Personal lösen oder man kann wütend mit dem Bein aufstampfen, bockig sein und hoffen das sich das Problem von allein löst.

Deshalb doch ja. Ich glaube ich habe deine Situation verstanden.
[odrneam] (score 5, diepte 0) Wahr ein riesen Problem in meinem letzen Job vor dem Studium. Das hat dazu geführt, dass wir viel viel mehr Wäsche hatten, da bei einigen Bewohnern jeden Morgen alles neu bezogen werden musste, teilweise sogar fast täglich neue Decke/Kissen und einige Bewohner tagsüber umgezogen werden mussten, weil die Klamotten nass waren. Aber das war egal, weil das Geld für die Wäsche aus einem anderen Topf kommt. 

Mal davon abgesehen, dass das menschenverachtend ist. Natürlich haben wir die Bewohner öfter zur Toilette begleitet, aber das hat einfach nicht gereicht bei den billo Inkos.
[odry31x] (score 4, diepte 1) Ist ja toll, dass du dich geweigert hast, jedoch sehen die Verträge der Krankenkassen mit den Heimen bezüglich Kurzzeitpflege keine Versorgung mit Inkontinenzmaterial vor, d.h., es ist Job von dir und deiner Familie, Omas Inkomaterial zu organisieren (selbst kaufen oder zum Arzt, Rezept holen).
[odtb1v9] (score 4, diepte 3) Ich fasse mal zusammen: Die KZP ist per Vertrag mit den Krankenkassen nicht in der Pflicht für die Bewohner der kzp für entsprechendes Inkomaterial zu sorgen. Du als Angehörige wirst entweder selbst zugang zu ihrer Wohnung/Haus haben oder Verwandte kennen die eben jenes haben. Ergo seid ihr als Angehörige in der Verantwortung wenn euch was am Wohl eurer erkrankten Verwandten liegt das Inkomaterial zu besorgen.

Sorry aber in dem Fall wie du ihn beschreibst ist nicht die kzp der böse sondern du. Du willst dich aus der Verantwortung ziehen mal eben einen Anruf zu tätigen.
[odr1bzl] (score 4, diepte 0) Bei uns werden Einlagen in fünf verschiedenen Größen angeboten, und für die größte Größe reicht das Budget nicht. Die ganz großen Einlagen dürfen deshalb nur vom Nachtdienst aus einem speziellen Schrank entnommen und angelegt werden.   
Noch krasser ist es bei Mobilpants, die kosten bei unserem Anbieter mehr als einen Euro das Stück. Da bitten wir tatsächlich die Angehörigen, die selbst zu besorgen.   
Dass Pfleger Einlagen für die Bewohner kaufen, habe ich noch nicht erlebt.
[odrusjn] (score 2, diepte 7) Als Pflegerin nehme ich wahr - es sind keine Einlagen mehr da - übers Haus kriegen wir keine gestellt - von anderen Bewohnern kann ich nicht nehmen, weil knapp bemessen und sie müssen sonst selbst zahlen. Also informiere ich die Angehörigen darüber, wenn ich einen erwische. Irgendwer wird ja auch zuhause für genügend Einlagen/Pants sorgen, falls sie sie da auch braucht. Vlt warst du einfach nur zur falschen Zeit am falschen Ort, Pflegerin gestresst, hat sich im Ton vergriffen. Würde mir an Deiner Stelle nichts dabei denken, nur familienintern weiter kommunizieren. Wenn ich als Pflegerin aber weiß - die Frau kam früher ohne inkoversorgung aus, braucht aber aus welchen Gründen auch immer im Heim plötzlich welche, kann ich mir auch vorstellen, dass sich da von den Angehörigen noch keiner mit auseinander gesetzt hat und würde eher sensibler darauf eingehen.
[ods1b77] (score 2, diepte 7) Mit dir ist das hypothetisch. Mit vielen anderen nicht. Pflegefehler, wo, bitte?!
[odtsjuz] (score 2, diepte 8) Denk es ist gemeint inkontinente Person nicht adäquat zu versorgen.
[oef54jd] (score 2, diepte 5) Sage ehrlich du wirkst wie so nen troll
[oduflh4] (score 2, diepte 3) Du arbeitest doch selbst in der Pflege... und es ist deine Oma. Blöd anpflaumen ist nicht ok, aber sich um ne Kleinigkeit kümmern sollte doch drin sein.

Erlebs aber im Krankenhaus auch: Vollkaskomentalität, und alles ist für viele Angehörige zuviel...
[odrg28k] (score 2, diepte 0) Ich sage der Träger fängt mit A an 🙃
[odrtvwm] (score 2, diepte 0) Kurzantwort : ja
[odt6715] (score 2, diepte 0) Nein das Problem haben wir seit Jahren nicht mehr.

1. Die Bestellung vernünftig machen. 

2. Kunden ordentlich aufn pot setzen. 

Und die Lagerräume sind mitlerweile überwältigend voll.
[oduf355] (score 2, diepte 0) Nie erlebt... Pauschale ist aber in jedem Bundesland anders.

Was geholfen hat: nur offene Systeme... Inkontinenzberatung und leider auch: Kontrolle der Kollegen. Am schlimmste die alten Kollegen (bin ja selbst alt, aber nicht so ignorant) mit ihrem doppelt "packen"...

Wir hatten sogar immer noch Geld übrig. Die Übergangsphasen waren aber immer anstrengend.
[odrdwnq] (score 1, diepte 1) Ja verlangen wir bei kp aber auch weil wir die nicht gestellt bekommen sondern Angehörige bringen müssen bis die Unterlagen und vorgeschriebenen da sind .
[odvzh4k] (score 1, diepte 6) Kurzzeit- und Langzeitpflege werden nicht gleich bezahlt. Bei Kurzzeitpflege wird muss das Heim kein Inkomaterial stellen, das müssen Angehörige besorgen bzw. der Pflegeempfänger muss sich selbst kümmern.
[oef4eec] (score 1, diepte 7) Genau so ist es
[odrw5gp] (score 1, diepte 5) Die Alternative für das Problem. Angehörige wollen nicht überbrücken, mache haben gar keine, was mache ich also mit dem sich einnässenden Menschen? Manche haben auch bereits finanziertes Inkomaterial, aber eben nicht dabei.  Das sind halt alles so kleine Fallstricke, die sich unendlich summieren.
[odvztw1] (score 1, diepte 7) Pflegefehler, weil du dich nicht kümmern willst und denkst, du wärst im Recht? Pflegefehler, weil Pflegekräfte deine Versäumnisse ausbügeln müssen?
[oef3xks] (score 1, diepte 3) Sind wir jetzt dafür zuständig das du dein Zeig auf die Reihe bekommst ?Nein genau das is deine Verantwortung und nicht unsere
[odvywau] (score 1, diepte 5) Ja, was DU hier verbreitest, isr Unfug, gut erkannt.
[oef4w5o] (score 1, diepte 3) Sag mir das du keine ahnung hast ohne mir zu sagen das du keine ahnung hast ! Und deine Oma kann einem wirklich nur Leid tun bei so einem schrecklichen Enkelkind.
[odufboo] (score 1, diepte 1) Die Pants sind wirklich ein Problem... waren damals bei uns 80 Cent (vor 7 Jahren)... haben auch die Angehörigen übernommen... zum Glück konnten die es sich leisten.
[odugbjt] (score 1, diepte 0) .§33 SGB V regelt die Inkoversorgung. Falls die Anzahl nicht ausreicht[Richtwert ca. 5 Vorlagen/24 h lt. MDK], Rezept beim Hausarzt anfordern über tatsächliche Menge[Miktionsprotokoll als Beweismittel, leider] und neu bei der Kasse einreichen. So war das vor knapp 4 Jahren, arbeite nicht mehr in der Pflege.
[odruij3] (score 0, diepte 8) Nee, irgendwie glaube ich nicht.
[odudvys] (score 0, diepte 9) Ich kann nur mit den Mitteln arbeiten, die ich habe. Wenn jemand kein Inkomaterial hat, aber braucht, nimmt die Kasse / das Heim / der Betreuer eine nicht angemessene Versorgung in Kauf. Ich kann nur X Toilettengänge anbieten, aber keine Einzelbetreuung leisten.
[odts1w3] (score 0, diepte 1) Habe selbst mal für die letzten 2-3 nachtdienste in nem Haus ne Packung zugekauft ( Der umgang mit inko-versorgung war Hauptgrund dass ich gegangen bin)brauchte halt Material um zu arbeiten und wollte die letzten Tage nicht krank feiern. 
Aber regelmäßig zukaufen würd ich nicht. Meines wissen ist in Ö auch ein Heim verpflichtet selbst nachzukaufen wenn das von der Kasse gestellte Material nicht reicht. (Ob der Grund falsches Einkauf oder Verschwendung durch Mitarbeitern ist oder sonst etwas ist dabei egal)
[odqzqwc] (score -1, diepte 0) Ich arbeite im Krankenhaus, da habe ich dieses Problem zum Glück noch nie erlebt.

Aber letztes Jahr war meine Oma in der Kurzzeitpflege. Da wurde ich von der einen Pflegerin blöd angemacht, dass ich "Vorlagen" besorgen soll. Ich dachte, ich bin im falschen Film und hab mich geweigert. Ganz davon ab, dass ich mit "Vorlagen" nichts anfangen konnte, die waren nämlich vor Ort. Sie wollte "Schutzhosen" oder "Panties".
[odrrohh] (score -1, diepte 5) Kommt drauf an, was in den Leistungsvereinbarungen des Heimvertrags steht. Würde tippen, dass die Inkoversorgung durch das Heim mit drin steht, da das die Regel ist.
[odrsb55] (score -1, diepte 6) Und was hab ich mit dem Heimvertrag meiner Oma zu tun? Hast du die beschriebene Situation verstanden?
[odrxpxm] (score -1, diepte 6) Die Alternative: Ich mache nichts, weil nicht zuständig. Du machst nichts, weil kein Material. Oder du "zauberst", weil du das nicht mit dir ausmachen kannst. Ich mache irgendwann Terz wegen Versorgung und Pflegefehler und dann mal gucken, was so weiter passiert.

Aber keine Sorge, alles hypothetisch. Die Oma ist schon tot.
[odryo85] (score -1, diepte 2) Hättest du wohl gerne, aber wie willst du es erzwingen? Ich habe damit schlicht nichts zu tun. Ich habe sie nicht in die Kurzzeitpflege geschickt, keine Verträge unterzeichnet oder irgendwas. Also, erkläre den Zwang, den ich da unterliege und wer ihn durchsetzt, wenn ich kurz meine Oma besuche? Zeitnah.
[odrzuxg] (score -2, diepte 4) Was ein Unfug.
[odrp7um] (score -4, diepte 4) Welche Alternative? Ich wäre mir nicht bewusst, dass ich zur Versorgung verpflichtet bin. Ich war Besuch bei meiner Oma, zufällig anwesend. Könnt ja eine Rechnung schicken und dann gucken wir mal.

Mir ist schon klar, dass die meisten anders reagieren.
[odreczd] (score -7, diepte 2) Und wenn ich es nicht mache? Lasst ihr sie im Nassen sitzen? Interessant.

=== THREAD 1id21uq ===
SUBREDDIT: r/BuyItForLife
DATUM: 2025-01-29  SCORE: 6  REACTIES: 37
TITEL: Mary Jane shoes that are super comfortable?
POST (source_id=post):
I’m looking for a Mary Jane styled shoe (or something similar) that is comfortable for work. I purchased the Dansko Fawna but they aren’t really THAT comfortable :( I may try the wide version and see how that fits. 

I’ve also been looking into inserts and compression socks for foot pain. Pantyhose makes my skin sore so I’m concerned that i compression socks will do the same.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[m9vpzym] (score 7, diepte 0) I love the Rothy's Mary Jane so much
[m9vkr2j] (score 6, diepte 0) Doc Martens makes a Mary Jane style, and they are very comfortable and last a very long time. I believe they make a one strap and a two strap version. Zappos and Amazon carry them, but a few other online stores do as well.
[m9vq2kf] (score 4, diepte 0) I bought a pair of Naot Arataki Mary Jane type shoes last year that are very comfortable. Here is a Zappos link: https://www.zappos.com/product/8471041/color/538558
[m9vrh93] (score 3, diepte 0) I have a pair of these vintage-looking ones from Memery (https://memery.co.uk/collections/mary-jane-shoes-women/products/1920s-mary-jane-everyday-shoe-cream-ruby)  
and I love them

super comfy, really sturdy and supportive, vv cute, and I can tell that they're gonna last really well

Memery also do some other really nice Mary Jane styles [https://memery.co.uk/collections/mary-jane-shoes-women](https://memery.co.uk/collections/mary-jane-shoes-women)
[m9w0ck1] (score 2, diepte 1 OP) Which ones? I have one of the styles and they’re sooo uncomfortable
[m9vlilg] (score 2, diepte 0) These have been my go to for work/casual. They are a staple item, and I’ve had several pairs over the years.
[Xero brand, Cassie](https://barefootshoes.store/products/cassie-hemp)
[m9vmepr] (score 2, diepte 0) Keen
[m9w0zyp] (score 2, diepte 1 OP) can you provide a link? I’ve looked for this brand for Mary Jane’s and all I see are worn ones, none in my size
[m9z3pm5] (score 2, diepte 1) Love them sm that I also bought another color 😩
[mcqwzas] (score 2, diepte 1) I have Rothy's flats and wear them all the time, but NO arch support. Do you use inserts?
[mq9bayg] (score 2, diepte 1) Do they make your feet smelly? Worried from [https://www.reddit.com/r/workingmoms/comments/173xw7b/comment/k45zutf/?utm\_source=share&utm\_medium=web3x&utm\_name=web3xcss&utm\_term=1&utm\_content=share\_button](https://www.reddit.com/r/workingmoms/comments/173xw7b/comment/k45zutf/?utm_source=share&utm_medium=web3x&utm_name=web3xcss&utm_term=1&utm_content=share_button)
[m9w59u0] (score 2, diepte 1 OP) I have cold feet so I think my feet would be too cold in these lol.
[m9xjzui] (score 2, diepte 1) Really like all of Naot's shoes.  Comfortable like Birkenstocks but not as ugly.  I have several pairs I've owned for years that show hardly any wear.  They are also compatible with orthotics.
[m9wb4fn] (score 2, diepte 2) I actually find a short heel like this to be comfier than a fully flat shoe, I think it's something to do with the shape of my feet maybe?   
But defo the most important thing for BIFL shoes is that they're comfy, cos otherwise you just won't wear them
[ndmcezl] (score 2, diepte 3) I've been wanting some memery shoes for a while. Would you say you have narrow feet? I have slightly wide feet and I'm scared I'll have the same issue with memery, of them being too tight and blistering my toes, as nearly every other shoe I seem to buy!
[m9vvjwf] (score 2, diepte 0) Vionic! I just purchased a pair because I’ve been wanting some Mary Jane’s for work for a while, but I have bunions and need a wide toe box. They have both regular and wide widths plus arch support. I tried them on and was blown away by how comfortable they were, the arch support is a dream!
[m9wb4f9] (score 2, diepte 2) The Alameda! I got them in black leather, but will likely get the red ones eventually too because they’re so cute and comfy.
[m9w3cmh] (score 2, diepte 1 OP) which Mary Jane pair did you get? I see a lot of really cute ones!
[ma8n24r] (score 2, diepte 0) Mephisto- but the sizing and styles vary so much it's best to try on in a store. Their leather isn't as hard or as heavy as Dansko's. They're expensive- I only buy them on super sales. They always put comfort over style, but when they work they work beautifully.
[m9vu3id] (score 1, diepte 1) My leather Doc MJ’s are going on 10 years and still look and feel amazing. I shine them up with a little bit of beeswax at the beginning and end of the season and they never let me down.
[ngfiz4d] (score 1, diepte 1) Which one if you don't mind me asking?
[ma15tck] (score 1, diepte 2) Me too 🙈 then they came out w buckles & double buckles
[mcs1jk0] (score 1, diepte 2) I ordered the Rothy's flat before the Mary Jane came out and they did not do anything for me. I have to size up a half, and I just use the insoles that come with them. I have walked several miles in them and even biked.
[mqdtfa4] (score 1, diepte 2) I have learned that they are washable for a reason. Your feet will sweat constantly in them bc of the material. I haven't noticed my feet smelling but I do have to clean the shoes (namely, the insoles) pretty often or they will get really dirty.
[p0alczk] (score 1, diepte 1) Rothy's are cute, but they offer no support and can be bad for your feet.  When I wear them, I get back pain, and it's hard to walk distances in them because they are like walking on a piece of thin cardboard.  That doesn't stop me from buying or wearing them, though.
[m9w5hts] (score 1, diepte 1 OP) I don’t wear any type of heel so I’m afraid that they make be uncomfortable. They’re sooooo pretty though
[ndmol8p] (score 1, diepte 4) I'm afraid my feet are fairly medium-width, so not much useful info I can give you there

I think there's an option to have a converstion with the lady tho, so she might be able to tell you about the width

Good luck! I hope you get something lovely and comfy
[ook9lii] (score 1, diepte 1) Hi! I just found this thread. I am looking for some shoes exactly like the vintage-y MJs. Are they still comfortable? They are a little spendy and I’m sure shipping will be high since I’m in the US. Thanks for the suggestion!
[oozufes] (score 1, diepte 2) They are super comfy. I wear them to work (in an office, I commute by public transport) during spring and autumn, and they are totally fine. They're lasting really well

I also have summer sandals and winter boots from this place, and they are also great. Really sturdy, comfortable, supportive, and super cute.

I also reckon that since they're vintage-style, they're not going to go "out of fashion" as readily as something more in the current trends would
[m9vueqw] (score 1, diepte 0) I’m sure They’re not bifl but I recently got a three pairs (mjs, loafers, sneakers) from Vivaia   So comfortable!
[m9w62hy] (score 1, diepte 1 OP) Which ones? They’re all pretty cute!
[om5rqrf] (score 1, diepte 3) I know it’s been a year but I just wanted to hear your experience on the Almeda Mary Jane’s. I am looking to buy one that I can wear with most of my outfits while walking around city and to brunches. However, I’m reading some reviews on that say that Almeda leather scuffs easily and the soles are separating after just few wears since they are only glued and not stitched. Has your experience been similar?
[pcup1rk] (score 1, diepte 4) Gah I’m so sorry I’m just now seeing and responding to this! I hadn’t worn them a ton last year, but have been wearing them more recently and I’m still really happy with the purchase! There is a break in period, but I wore a bandaid on my heels to avoid getting blisters and then it was fine. I haven’t experienced the soles or glue coming apart and I’m on my feet moving a lot. I like the arch support too. I’m typically in more comfy shoes (Birkenstocks), but have been liking these as something to dress up my work wardrobe a bit!
[mq9b5m7] (score 1, diepte 1) Do they make your feet smelly?
[pcupb4k] (score 1, diepte 2) They don’t, but I do wear no show socks made for ballet flats to avoid them developing any smells. After a pair from my preteen age stank, I started wearing no show socks and never looked back—no more stank!
[n4pfzgm] (score 1, diepte 1) I really wanted to like these shoes but actually wore them to work for the first time yesterday and I don't think I've hated a shoe more. I got blisters on both feet (my right foot fit better than my left and when I first started to blister on my left I was hoping it was just a sizing issue, but nope). And they made a weird squish sound after the first couple hours of the day. Unfortunately I'm gonna be returning.
[oku51yg] (score 1, diepte 2) They do say on the website specifically that you should wear them for a couple hours a day for a week or so to fully break them in
[m9vvp29] (score 1, diepte 0) http://www.yoreunlimited.com/styles-and-prices.html This company hand makes shoes to your foot shape, they are super comfy!
[m9vzf3z] (score 1, diepte 0) While they look similar, and Danskos were created by former Sanita employees (IIRC), the two brands don’t fit the exact same. I can’t comfortably wear Danskos, but live in my Sanitas. I love my Sanita Mary Janes. 

I wear Sockwell compression socks all the time. My doctor recommended the firm level.
[m9w5j15] (score 1, diepte 2) Mine are several years old, but look more like these than the Clare version. https://www.sanita.com/collections/womens-clogs/products/everly-women-s?variant=39474384633969
[m9w7a1i] (score 1, diepte 3 OP) I love those but I wish they weren’t partially red, but seriously so cute. I like the Clare version too :)
[m9wkzkj] (score 1, diepte 4) Mine are black. I had a different pair of Sanitas in that black/red color and hated it so I dyed them black.
[m9vzp4c] (score 1, diepte 0) I have these in brown and black and love them. They're daily wearers: https://www.birkenstock.com/us/mary-natural-leather/maryringbuckle-pureleather-naturalleather-0-tpu-w_1.html?dwvar_maryringbuckle-pureleather-naturalleather-0-tpu-w__1_width=S&dwvar_maryringbuckle-pureleather-naturalleather-0-tpu-w__1_size=240&gad_source=1&gclid=Cj0KCQiAwOe8BhCCARIsAGKeD54SfOmxlbN8UXcWX3E1TBBBLIU9q5fjCJLKAQUgdiqOOlBSFjlLBBQaAqtJEALw_wcB
[m9w4pt7] (score 1, diepte 2) Believe it or not they seem high but they're really not at all. Good luck on your search Mary Janes are my favorite look of shoe.
[m9w4icg] (score 1, diepte 0) Believe it or not they seem like heels but they're really not high at all.
[m9w5ubb] (score 1, diepte 0) https://dansko.com/products/lilah-black-oiled-pull-up?variant=41219062857770&country=US&currency=USD&utm_medium=product_sync&utm_source=google&utm_content=sag_organic&utm_campaign=sag_organic&utm_campaign=Performance_Max&gad_source=1&gclid=Cj0KCQiAwOe8BhCCARIsAGKeD57RGN1VRG_saDygB8No3xHYEpzMpr2jk98QqktsAMi-TMYtG6qOgZYaAg4pEALw_wcB
[m9x3bvv] (score 1, diepte 0) I cannot make any recommendations for lack of personal experience but these may be worth considering: https://conkershoes.com/product/grace/

https://conkershoes.com/product/wide-bar-sandal/
[m9x4l21] (score 1, diepte 0) I hear Clark's are pretty comfortable
[m9xlj7c] (score 1, diepte 0) My Gucci ones are not comfy.
[m9xqq7f] (score 1, diepte 0) Dansko Fawna Mary Jane Flats Womens Style
https://a.co/d/2IE6Msk
These are 44 dollars off RT now. I love mine and have 2 pairs. I can walk for about 3 miles in these and I have plantar fasciitis. I don't need insoles for Danskos either. 
https://a.co/d/a5JzecW
Also have these in the red ♥️
[m9yrimh] (score 1, diepte 0) I had a pair from Clarks that were epic.
[mq4o66o] (score 1, diepte 0) Clark's and vionic, no high heels and soo comfy!!
[mugxo5r] (score 1, diepte 1) Which Clarks one?
[mwf0vnc] (score 1, diepte 0) Clarks. CLARK'S CLARKS!   I found to be the best Mary Jane style all day comfortable walking shoe. I can wear them all day in summer and barefoot and no smell. Comfertably with socks or barefoot. Excellent quality, Cute, and comphy.
[nacfwss] (score 1, diepte 1) What is the name of the style? Or a link to these specific ones? Thanks :)
[n5k10pl] (score 1, diepte 0) I really like the Birkenstock Tracy Mary Janes. They’re comfortable right away, and they have great support. I have knee and ankle Osteoarthritis, and I really love these shoes. The Nubuck ones I have are more comfortable than my Leather ones.
[n6v95dh] (score 1, diepte 0) Crocs now has a Mary Jane
[nsg5ipi] (score 1, diepte 0) We have mary jane replicas in the online market spaces today. I can recommend you some casual shoes like loafers that does not have so much heights and heel to it. I would also recommend the juzuo compressed socks for your comfort since you requested for one, check out juzuo
[nsq38t8] (score 1, diepte 0) I did not really like the mary jane shoes for any reason, i had the mindset that these are casual shoes and are not worth the hype around them really but then a friend of mine got me the mesh ballerina design of the mary jane shoe, had to immediately perish that idea, maybe i had the perfect feet to wear them.
[nvkpwqj] (score 1, diepte 0) You can try the classic flat type of the mary jane casual shoes. They can be found easily on Ebay, different colours and different designs with very reliable quality too, i recently got one for my little cousin who loves to be on the mary jane kinds of shoes , you should try
[nvofwx3] (score 1, diepte 0) The mary jane shoes are my go to casual shoes. They are so comfortable and very seamless for an everyday work life. I wear mine on days where i feel like giving up, i do not have to wear them with a socks or a panty hose, that can be quite itchy and uncomfortable for me, so i go for juzuo compressed socks, they offer the right kind of comfort.
[nvvn8h8] (score 1, diepte 0) I love mary jane shoes and i love the fact that they look very simple but they are chic and very class, they are also my go to casual shoes. particularly i speak of the Alaia mesh ballerina flats, very comfortable for the feets and they can also pass for casual shoes
[p2tgr0j] (score 1, diepte 1) Hello /u/Spirited-Hornet-5287! Your post or comment was removed for using an Amazon Affiliate link link Shortener. (see Rule 8). You can change the URL and re-post it.

*I am a bot, and this action was performed automatically. Please [contact the moderators of this subreddit](/message/compose/?to=/r/BuyItForLife) if you have any questions or concerns.*
[p8kf2iq] (score 1, diepte 0) Clark’s
[p8ya0y4] (score 1, diepte 0) bio
[m9vhc3s] (score 0, diepte 0) Hello /u/b00kittie! Thank you for your submission! just to inform you, you may also want to try posting in /r/boots which is a smaller subreddit but might be or specialized for your request

*I am a bot, and this action was performed automatically. Please [contact the moderators of this subreddit](/message/compose/?to=/r/BuyItForLife) if you have any questions or concerns.*
[m9wa00e] (score 0, diepte 2) The soles are supportive enough and comfortable in these so maybe the Naot brand has another style that you would like? (I tend to have warm feet and I liked ventilation in these Mary Jane’s)
[m9w40r9] (score 0, diepte 1 OP) I think too elevated for me, but they’re really cute!
[ma0hne7] (score 0, diepte 0) You cannot ask about comfort online ever.  Anchovie is the best pizza topping and Water World is the best movie.  And those are metrics/advice that will either suit you very well or make you very angry.....same with comfort.  Do you want BIFL shoes or no?

=== THREAD 1xx399h ===
SUBREDDIT: r/AmazonFC
DATUM: 2026-11-15  SCORE: 64  REACTIES: 37
TITEL: Take Care of Your Feet
POST (source_id=post):
Hello All, 

I just wanted to share some information and personal experience regarding working on your feet for long hours in hopes that maybe it can help others out: specifically dealing with foot pain. 

Short backstory, I'm 40 years old, male, big dude at 6' tall and 260 lbs (overweight, not muscular), and no stranger to working hard. I have worked 45-60 hour weeks for the last 15 years. I have been working at Amazon now for about 2 months. Prior to Amazon I worked as a mechanic, service manager, and briefly as a lineman. 

In all of these prior trades I typically wore heavy leather boots, though not always with safety toe. And when I transitioned to Amazon I was pleased at the prospect of being able to wear lighter sneakers and other footwear so long as they had the safety toe. I ordered a nice free pair from zappos along with the premium arch support inserts. 

My first couple weeks I dealt with horrible pain in my feet. Being on them literally for 10-12 hours was horrible and damn near crippling. Sometimes after driving home I was not sure I could make it out of the car because my feet hurt so bad. I began to question if it was age since I had worked all the other trades with little issue regarding pain in my feet. 

Residing myself to the belief that this wasn't just age as it seemed to be to sudden, I began analyzing, testing and experimenting with different foot wear. Here is what I have come up with, that I believe is the best thing you can do for dealing with foot pain as a bigger person:

Firstly use heavy, well constructed leather boots, with wedge soles. The wedge soles are better for support on hard flat surfaces. Make sure fit is proper. For me that is 1 size larger than I would just wear with 1 pair of normal socks. The larger sizes allows more room for your toes under the safety toe, as well as being able to put a second pair of socks on if my feet are hurting bad. I also have lace up style boots which means I can sinch them down despite them being a little big. Avoid sneakers that have large thicknesses of memory foam or soft thick soles. The contribute to pain over time despite them feeling comfy when you initially put them on. 

Secondly, get the good inserts. Not the cheapo Dr Scholls from Walmart. Look for ones that have a rigid plastic arch support, not just memory foam or gel. 

Lastly, be flexible and move. Don't be afraid to add a second pair of socks. I typically add a 2nd pair as I move into my 3rd and 4th shift for the week. This gives you a small amount of relief when they begin to hurt as well as protect you toes from subbing the safety toe as bad.   If you notice your feet are hurting, move. Mine hurt so much more standing in a static position at the desk. A brisk walk of the floor generally reset them, and it will be another hour or so before I have to move again. 

Lastly, take care of your feet. Keep them clean and dry, use a foot powder if need be or carry extra socks with you to work.  (The extra sock also help with foot pain midshfit, sometimes I'll add them when I'm on break)

This is what works for me, and I have gotten about 80% of what I'd like to be at, which is 0 foot pain. I suppose the last 20% for me will have to come from weight loss. Your feet are structures that support the entirety of you body. If you can reduce the amount of weight needing support, you feet will thank you. 

Hope this helps someone.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[19sopvj5vq203] (score 16, diepte 0) Your feet make your money. Invest in them.
[19soq6zv2ad9f] (score 13, diepte 0) I've been telling people for ages that the shoes suck and they'd be better off with boots (I wear boots and have next to no foot pain while being a 230 pound 5'6" female with Plantar Fasciitis and hypermobility issues) and all I hear in return is that boots are too heavy! Too hot! Blah blah blah. But they're the ones limping in those light weight shoes while I'm not with my 'heavy & hot' boots.
[19soy8oxpunj8] (score 7, diepte 0) Good overall advice.  I was around your same size when I started.  I had horrible foot and ankle pain for the first few months.

Finding the right shoes, the right insoles, compression sleeves etc. was a big part of the solution.

The other part was losing around 50 lbs.
[19sowlh9ljixt] (score 6, diepte 2) I have a couple pair - a pair of men's Carolina's in 2E width that I purchased with my own money, and a pair of Bates military knock offs that came in 4E width from zappos before it switched to Mind Your Step.

The Carolinas offer more support, and have a shock absorbing bed. The Bates are lighter and more flexible, but don't have any arch support (which is fine with me). The Bates feel almost like wearing almost nothing.
[19sovz2yjq3kz] (score 5, diepte 1) If I may, what boots do you wear?
[19sp008s8m2sj] (score 4, diepte 0) I use extra steps on purpose at the sacrifice of the most optimized cycle count, for the reason you mentioned about moving. And I squat and lunge etc in between picks. I perform fine and never hurt. My preferred shoes are flat low top timberland tennis shoe looking shoes with the original insole, though. Another thing I’ve noticed: a lot of AAs intentionally walk with gait and foot positioning that causes pain. For example, you should be putting weight on your big toe. I see so many heel walkers and people with their legs out and barely making contact and never activating their core or hinging their hips, etc.
[19sowo02w5b50] (score 3, diepte 2) https://i.redd.it/k16g3xwogu1i1.png

Bates
[19sowobnvy36o] (score 3, diepte 2) https://i.redd.it/nivlvvfrgu1i1.png

Carolinas.
[19spgtgv0wexs] (score 3, diepte 1 OP) The sneakers I tried were Skechers Tilidos and also Airwalk Safety Shoes(don't remember the model) I also had the Protalus inserts. The Tilido were gushy starting out, the airwalks slightly better, but the wedge sole boots with the Protalus inserts are what has worked best for me.
[19sp046ak15sy] (score 3, diepte 1) I had slightly less weight but it came right off. Now I have a hard time even maintaining close to 200lbs because it’s difficult to eat enough
[19sowavt6r8v8] (score 2, diepte 1) Boots are kind of heavy for picking. Maybe ok for others jobs that involve less walking. The main thing is to have a wider toe box and wider footbed in general. And a balance of some cushioning but with some support/firmness. If you go too far to either side, you'll have some issues. I wouldn't wear Hokas or any other max cushion type sneaker, but neither would I wear a standard steel toe boot either.
[19sowpx65ji5e] (score 2, diepte 2) I pick... And the boots are fine. The shoes are heavier. Pick is the one department where I see the most people wearing boots instead of shoes.
[19sp325zb8h41] (score 2, diepte 3) But you still haven't shared which sneakers you were wearing? Kind of matters. They'e all different. They have different shapes, weight, different kinds and amounts of foam and rubber, etc, etc. 

  And no matter which footwear you use, it's almost a necessity to size up .5 from your true size and either get wide or extra wide. My feet for example, are kind of wide'ish, so I went with a half size larger in wide and got shoes with somewhat larger than typical footboxes.  
  
 I tried a couple sneakers initially that didn't work at all, like the New Balance Cremornes and the Reebok FloatZig Work Oxfords, because the composite toe area was way too cramped even when sized up (and too much foam in the Floatzigs). But I found that the New Balance Quickshifts and the Reebox Flexweaves in slightly larger and wider sizes fit well and had the right balance between some cushion but also structure and support.   
  
  The nice thing about boots is that they do tend to be roomier than sneakers in their standard size. That can be a big factor in and of itself, especially for people with wider feet.

   But if I can have about equal comfort between a sneaker and a boot, while saving weight on the sneaker, I'll always save the weight (especially as a picker) even if it is less durable over time. Though, if I was paying for the shoes, I might go with more durable over lightweight.
[19spo0lc3k337] (score 2, diepte 4 OP) Agreed, if I could have equal comfort with sneakers and boots, I'd opt for the sneakers and weight savings as well. Just doesn't work for me currently. Perhaps after I drop some weight Ill be able to re-assess.
[19sq5in6mx3tt] (score 2, diepte 5) Yeah, things are probably different for me as I'm 5' 7" and weigh 170lbs as a guy with a medium build bone and muscle wise. I could stand to lose about 20lbs of fat to be at a more ideal weight, but I'm not heavy.

My main challenge is that I'm new again after a handful of years, and have only worked two weeks recently, and so my feet have not yet fully adjusted and my peak schedule of 6 10.5 hr days for the next 1.5 months starts tomorrow... which kind of sucks.

Cheers
[19sq4a2julswz] (score 2, diepte 2) Appreciate the feedback. Glad you found something that worked well for you.
[19spdsvgdce5f] (score 2, diepte 2) Seeds, nuts, and dried fruits are a good way to get extra calories in a more healthy, whole food, and less voluminous form. For example, when I'm expending a lot of calories, I'll take some organic valencia peanut butter (can't do regular because of the mold/aflatoxin sensitivity--plus I keep it refrigerated) and dip some dried dates in it. Besides tasting delicious, also fairly nutrition and calorically dense. 

  You would think that dried dates might unduly spike blood sugar, but even as someone like me who is sensitive to a lot of carb foods, it doesn't seem to do this to me, especially not when mixed with things like valencia peanut butter, cashews, almonds, etc.
[19sp0hwkcq3du] (score 2, diepte 1 OP) I'll bet. I hope to report back when I have lost another 30-40 pounds.
[19spgr87wwrkz] (score 2, diepte 1 OP) I agree mostly. I think it has to do with the amount cushion, much like the sneakers that have a lot of cushion , they are great initially, but standing on them for long periods causes causes the muscles in your feet to work harder for balance, as opposed to having structure like inserts or physical support inside the shoe without your muscles having to do so much work.
[19sopdgbt54ma] (score 1, diepte 0) Welcome to AmazonFC, please be sure to read our submission guidelines and remain respectful of your fellow users. If this post isn't up to par with our submission guidelines, please make use of the report feature. Once it crosses a certain threshold the post will automatically be removed for moderator review. See [Amazon Resources Mega thread](https://www.reddit.com/r/AmazonFC/comments/umjgzv/amazon_resources_megathread/) here. We have a [Discord](https://discord.com/invite/t7jARCs) for those wanting to socialize on a different level with the community. Please enjoy your stay!


*I am a bot, and this action was performed automatically. Please [contact the moderators of this subreddit](/message/compose/?to=/r/AmazonFC) if you have any questions or concerns.*
[19sp0215wegmc] (score 1, diepte 3) The Carolinas meet the required codes and are composite toes?
[19sp15byy049u] (score 1, diepte 4) The ones I have meet the requirements and are composite. They do have a couple different versions, however, so I would absolutely check the specs closely yourself before purchasing. The pic I posted is a generic one from a quick search. I got mine at a close out sale at a physical store.
[19sp05zl3hfhh] (score 1, diepte 2 OP) I where Irish Setter Wingshooter XDs.  The important part for standing on hard flat surfaces is the is the wedge sole, and was the single biggest factor in reducing pain for me. When I started reverting back to my boots from the lighter sneakers I used 90 degree soles which are intended more for outdoor type work because it's what I had. There was improvement, but little in comparison to when I switched to the wedges.

https://www.redwingshoes.com/mens/work/soft-toe/wingshooter-xd-83667.html?currency=USD
[19spe0futytnm] (score 1, diepte 7) https://i.redd.it/ygolq8d3ew1i1.jpeg

  
Here, I'll help you out .
[19sphto0pvwki] (score 1, diepte 8) https://i.redd.it/kotsmfutsw1i1.jpeg

  
And for anyone wondering, I learned to pick in *these.* Logger boots. Once you can pick in these, almost no other boot will slow you down. I retired these from work boots to daily non work boots.
[19sp1mi7nj4bo] (score 1, diepte 2 OP) I'm currently doing about 15k steps a day.  The sneakers are definitely more comfy initially but for me it was a choice between initial shift comfort and pain about 6 hours in. That's just my take though, your mileage may vary. Whatever you got that's works, stick with it.
[19sowd4f1sq04] (score 1, diepte 0) What sneakers did you use?
[19sp47hqclb4z] (score 1, diepte 0) Solid advice. I also go up 1 size & it’s helped immensely. 

The only thing I can’t get over are the ergo mats. Prior to installation, at my site, I was fine. Now? My feet and back tend to ache non stop having to stand or move on those mats.
[19sstly3aew0y] (score 1, diepte 1) Argo mats help me a lot. I have them in my kitchen as well and its night and day difference.
[19spcxg7ns2ox] (score 1, diepte 0) I  have post-traumatic arthritis in one of my feet so these shifts are brutal (primarily the reason I only work part-time), But i use air walks with custom orthotics inserts. These are what made me last the year or so I’ve been here but I can’t even imagine switching to full time and working over 40 hours here
[19sp2ba82ohb7] (score 0, diepte 3) My Reebok Flexweave shoes weigh around 13.5 oz each. Tell me which safety boots from Mind Your Step/Zappos weigh less than these?

There is an old adage in hiking circles that for every pound on your feet is equivalent to 5 lbs on your back. When you're walking that many steps a day, it definitely makes a difference.
[19spbfafuaaw5] (score 0, diepte 4) My Bates weigh barely more than your crummy Reeboks. Horrible shoes. Had a pair. Worst back, leg, and foot pain I ever dealt with in my life.
[19spddf6fvwys] (score 0, diepte 5) Why are you consistently downvoting my replies--just because I have a different opinion than you?  I haven't downvoted you once.

I looked up the Bates boots. The lightest model with composite toe seem to be the Tactical Sport 2 Mid Side Zip Composite Toe boots.

They don't even have a wedge sole. Because of that cut out between the heel and the forefoot, you're missing some definite surface area, which means more force/pressure on those areas (i.e. the heel and forefoot) that do directly contact the hard ground.

This is basic physics-greater surface area equals greater force-impact absorption-dissipation, all other things being equal. The less surface area, the more concentration of force/impact.

Your recommendation doesn't even make sense from the basics. At least the OP is recommending wedge soled boots, which actually make sense.

Also, earlier you specifically stated that "I pick..."  I've learned that psychologically when people use the "..." in their statements, they are often stretching, biasing, and/or exaggerating the truth. It's a very common tell. Meaning, I get the sense that yes, you *have* technically and probably do *sometimes* pick, but I bet it's ***not*** *your main job and role.*

If that is the case, then we're not on the same page.
[19spdwbnlua3o] (score 0, diepte 6) >Meaning, I get the sense that yes, you *have* technically and probably do *sometimes* pick, but I bet it's ***not*** *your main job and role.*

LMFAO. *PICK*  is my *home* *path*. I am also trained in AFE Pack and Sort, but Pick is my home. So Psych 101 failed you there, buddy. Care to try again? Want to try and tell me how long I've been with Amazon?
[19speaau0i1eo] (score 0, diepte 7) Like I said earlier, "if that is the case."  I did not claim it was an absolute/certainty, unlike your statement earlier that boots are lighter than shoes even though that was provably a false and way over generalized statement.  
  
  Cheers "buddy."
[19spebkbzo23n] (score 0, diepte 8) Uh huh. Sure. Keep back pedaling there, buddy.

  
Enjoy those shitty shoes. Don't whine and cry when they leave you broken.

