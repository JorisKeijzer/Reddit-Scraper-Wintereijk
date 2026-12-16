# Label-batch batch_0304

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
Schrijf het resultaat naar `batch_0304.labels.json` in dezelfde map, als JSON-lijst:
`[{"post_id": "...", "label": {...ThreadLabel...}}, ...]`, één item per thread
(5 threads: 1e6qenx, vfzcdf, 1s094b0, wrqhm6, 1xl2vc8).
Importeer daarna met: `python -m vocscraper import-labels`

=== THREAD 1e6qenx ===
SUBREDDIT: r/Biohackers
DATUM: 2024-07-19  SCORE: 3  REACTIES: 40
TITEL: Plantar fasciitis hacks?
POST (source_id=post):
I’m working with a physical therapist and it is verrrrry slowly helping, just curious if anyone has found any info out there on additional things to try to help resolve it.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[ldvyryg] (score 3, diepte 0) I had this so bad in my 20s I got plantar fascia release surgery. It was mostly unsuccesful, and I suffered from it for another 14 years or so off and on. I would have to wear very agressive rigid orthotics, and tried just about every type of corrective footware there is. Still hurt, and couldn't walk at all without my orthotics. 

What I didn't know was how my intrinsic musculature was atrophied due to the constant artificial support, and the narrow footbeds of these shoes did not help. 

It wasn't until I experimented with walking barefoot that I finally found relief. I recommend going slow, and easing in to it. I think Hokas are the absolute worse thing you can wear, its like a sensory deprivation chamber for your foot. 

For me at least, I know so many people love them.

But you lack proprioception in them. If possible, go barefoot in your house as much as you can tolerate and look up foot strengthening exercises. See if you like minimalist shoes, Lems are my fav. 

I went several years without my orthotics during this process. The minimalist shoes helped my back and feet, but were not good for my hips. However I believe thats because I have other issues there, not from the shoes. I can walk now without my orthotics without foot pain, which seemed inconceivable years ago. However I choose to wear my favorite brand, the Birkenstock arch supports, beacuse they seem to just overall align my body better. I think its because the surgery forever changed my foot structure, and you may not need supports forever.

Also, every day before I get out of bed, I have to roll my foot on a lacross ball to smash out the tissues. Look up the book "Becoming a Supple Leopard" or "Born to Run". If I found those in my 20s it would have saved me years of agony.

This isn't something you hack your way out of will random pills. Its like rehabing any other "itis" problem, which is inflammatory in nature. Strengthen and mobilize. 

Free your toes from being crammed into modern footware. We evolved 100,000 years with our natural feet, they are designed beautifully, but modern lifestyles can make them hurt. Good luck.
[ldw39gz] (score 3, diepte 0) I got plantar fasciitis playing pickleball last year. The video below helped the most. 

**How to Fix Plantar Fasciitis & What are the Symptoms, Causes & Treatment Options**

[**https://www.youtube.com/watch?v=1J2s7ucbrC4**](https://www.youtube.com/watch?v=1J2s7ucbrC4)
[lk041op] (score 2, diepte 2) Of course!
[lk77ba2] (score 2, diepte 1) Please send them to me as well
[ldvb5wo] (score 2, diepte 1 OP) Oh this is good. I just bought my first pair of hokas sneakers and they definitely help so much. I have started wearing them around the house which helps so much but feels sort of silly to wear since I also wear them outside. But I never thought to checkout the slides as an indoor shoe. Sounds perfect!
[ldxvmfn] (score 2, diepte 1 OP) Just got some hokas which is helping I think!
[lduwlnq] (score 1, diepte 0) My best success was using a set of exercises using yoga tune up balls- I'll dm you then if you'd like!  I'm an OT and also did a ton of PT through coworkers, these exercises are the only thing that helped
[ldv6v4i] (score 1, diepte 1 OP) Sure go for it!
[ldvlmu9] (score 1, diepte 1) Please send these to me, too.
[ldx3qb5] (score 1, diepte 2) Sure!
[ldxykli] (score 1, diepte 3) Thank you
[ldwza5a] (score 1, diepte 1) Me too please
[ldx3i5j] (score 1, diepte 2) Of course!
[ljychon] (score 1, diepte 1) Can I have them too please?
[lk0l9en] (score 1, diepte 1) Me too please!
[lk329c7] (score 1, diepte 2) Of course!
[lka3sys] (score 1, diepte 2) Sent!
[llnw0te] (score 1, diepte 1) Can you send them to me also. I’ve been dealing with for 2 years!!!
[llqp24l] (score 1, diepte 2) Of course!  Happy to help
[llxmqe3] (score 1, diepte 1) please send it to me
[lly9v7b] (score 1, diepte 2) Sent!
[llz9mb5] (score 1, diepte 1) Please send it to me! Been suffering for the last year.
[lm0d12r] (score 1, diepte 2) Sure!
[lmwm9gf] (score 1, diepte 1) Could you send these to me too, please?
[lmwy143] (score 1, diepte 2) Of course I can!
[lo4e2ik] (score 1, diepte 1) Ooh me as well! Thank you!
[lo4gl4a] (score 1, diepte 2) Sure!
[lortugl] (score 1, diepte 1) Can you send them to me as well thanks.
[loslmdv] (score 1, diepte 2) Sure!
[lpiwon1] (score 1, diepte 1) Same please
[lpube6s] (score 1, diepte 2) Of course
[lpj28zw] (score 1, diepte 1) Just a reminder to please send when you can! Thanks! 😊
[lprqlel] (score 1, diepte 1) I would so appreciate them as well!
[lpubkvl] (score 1, diepte 2) Sure!
[ldv45fq] (score 1, diepte 0) Weighted calf raise fixes this for a lot of people. I've found a slow motion protocol with pretty high resistance to be both safe and effective but YMMV.
[ldv6sl9] (score 1, diepte 1 OP) Cool doing these already but glad to know they have a good track record!
[ldvajco] (score 1, diepte 0) A pair of Hoka recovery slides that I wear around the house and Aertrex shoe inserts in my other shoes. Never go barefoot. Completely relieved PF within weeks.
[ldvnx43] (score 1, diepte 0) Fill a plastic bottle with water then freeze it. When frozen massage the sole of your foot rolling it backwards and forwards.
[ldxwa5v] (score 1, diepte 1 OP) Interesting thanks!
[ldvuqlc] (score 1, diepte 0) I took Life Extension Arthromax with Theaflavin and it basically "cured" my plantar fasciitis. I believe there was a synerg between the ingredients because Bowellia by itself did something but very little. But when I switched to the combo..*boom*. 6 months later basically cured.  


But it is discontinued. The following are rhe ingredients and possible replacement:   


- Boswellia: LE 5-Lox Inhibitor (this is their standalone Boswellia).  
- MSM: LE MSM 1 cap (100mg)   
- Theaflavin: LE Theaflavin 1 cap.  
- GS: LE Glucosamine Sulfate 1 or 2 caps.   


You could try incorporating them 2 by 1 to see which does it. I'm betting the 1st 2 are the heavy hitters.


Consider adding a high EPA formula Fish Oil Omega 3 and curcumin to the above.


- O3: Nordic Naturals Pro EPA Xtra.  
- Curcumin: Thorne Meriva if you can afford it. Or Life Extension Curcumin Elite is pretty good too.
[ldwqrik] (score 1, diepte 1 OP) Ty!! I Will research these!
[ldxq9f0] (score 1, diepte 2) You're welcome. To be clear, although thr Arhromax fixed it, it did take time. Like maybe a month before I noticed it was doing something. Thenn6 months before my symptoms were minimal. And I still had to do other self care like stretching and definitely staying off my feet as needed.
[ldwqjso] (score 1, diepte 1 OP) Ahh sorry for your experience! Glad you found something that works for you! 

Hmm yeah I’ve read Born To Run and previously walked barefoot around my house basically 100% of the time. But it feels like agony at this point and the hokas brought relief so I recently switched. But I agree it feels like I need to strengthen the tissue, which I’m trying to do with PT. I’m also trying to lose weight/eat better/do general resistance training which I’m hoping will bring down the inflammation. 

Maybe I’ll use the hokas as a temporary crutch but try to push myself to do a little bit of barefoot time. Gunna check out Becoming a Supple Leopard sounds great! Ty
[le0itof] (score 1, diepte 2) Try working out the tissues with a lacrosse ball. Wipe your foot back and forth over it like a windshield wiper while applying pressure. 

Supple leopard is same author as born to run. 
Might be worth a trial of peptides. If the hokas feel good then stick with them, everyone responds differently. 

Another good resource I’ve found (thanks to Reddit) is “I’m hurt now what”. It’s a substack with progressive PT folks. Lots of the Pt community in clinics are too conservative or outdated. 

This condition sucks! I feel your pain!
[ldwtlk8] (score 1, diepte 1 OP) That was great thank you! I was already doing some of those, but not all of them so I’m going to try them!
[ldw98qo] (score 1, diepte 0) I started drinking protein powder with bovine collagen in it and my achilles tendonitis and plantar fasciitis pain decreased a lot. I feel like the collagen helped a lot with my joints also. The pain really held me back from walking but since it has subsided, I have gotten strong enough to start running.
[ldwsc80] (score 1, diepte 1 OP) Nice! I was gunna get some collagen next time I’m in the store, but wasn’t sure if it would help.  Really glad to hear it worked for you, gives me hope.
[ldwd8n5] (score 1, diepte 0) I think there are three categories of advice. 
1) How do I deal with pain and flareups now? 
2) How do I build muscle over the next 6+ weeks? 
3) How do I build connective tissue over the next 6+ months?

You need to do all three to solve the problem.
[ldxw8o8] (score 1, diepte 1 OP) True! I will accept any and all advice on this haha. Tho I got a lot already
[ldwsgkk] (score 1, diepte 0) I had it bad several years ago, tried everything until I bought the boot that you sleep in that stretches your calf while you sleep, finally got rid of it after wearing that for several weeks.
[ldxw5zr] (score 1, diepte 1 OP) Woah! Glad it helped! If you find the name of the boot (or something similar) let me know!
[ldxy657] (score 1, diepte 2) Just search up plantar fasciitis boot on Amazon, the hard plastic one.
[ldx4fn1] (score 1, diepte 0) Active shockwave therapy helps a lot, using heat to calm the area, and foot strengthening exercises. If you can find someone who is good at Functional Integrated Needling they will be able to use acupuncture effectively in the foot.
[ldxvzl4] (score 1, diepte 1 OP) Oh I forgot about acupuncture but I bet that would be great. Been meaning to try it. Haven’t heard of the others but will research a bit thanks!
[ldxxixr] (score 1, diepte 2) Active shockwave is just someone who uses active release style motion while applying shockwave therapy to better target connective tissue adhesions with the shockwave machine.
[ldx8gh0] (score 1, diepte 0) If you haven't already, invest in some high-quality runner's shoes. Either Hokas or Brooks. Once I made the swap, a lot of my foot issues began to dissipate.
[ldxss7x] (score 1, diepte 0) Barefoot shoes

Specifically Xero Prio Neo’s. I have been wearing the same pair for over 2 years now, and I will never wear another type of shoe besides barefoot style. I am 40 years old. It took a few months of easing into them to let my feet adjust, but now I wear them all day at work, at home, church, errands, running, gym. I used to suffer from Achilles tendinitis and plantar fasciitis, but they are completely gone now. When I put on sandals or something with arch support it literally feels stupid now.
[ldxvtk2] (score 1, diepte 1 OP) Nice!! I will bookmark these and revisit for once I’m not in constant pain lol. I do think I need to retrain my feet to eventually get strong enough for more minimalist shoes.
[ldxwzrs] (score 1, diepte 2) I literally started with wearing them for 15min at work, and added 10-15 min per day until I started getting used to them. Recently went to NYC and was out-walking my friends :)
[ldxxlie] (score 1, diepte 3 OP) Nice I used to have a pair of minimalist Merrill vibram sneakers that I loved. But eventually fell apart and couldn’t find anything I liked. 

I ended up wearing random hiking boots and bad sneakers with random orthotics a lot of the time and loss a lot of that strength. 

But gunna make a goal to go back to that.
[ldymd1v] (score 1, diepte 0) I had this progress to the point where I had little pain but basically a frozen ankle with know inward rotation. Also some posterior tibialis tendon issues.  Severe arch and ankle pain. I spent months with a PT with little improvement. 

I saw the Peter Attia episode with Courtney Conley from Gait Happens and have been doing a number of things to improve my issues with the foot/ankle/arch complex. 

Plantar fasciitis is a symptom of weak feet in bad shoes. Wide toe box shoes, zero drop and with some support at first (Altra) progressing towards more minimalist. 

Foot strengthening exercises. Balance for a minute on the weak foot. Stand with the front 1/3 of the foot on a step with your opposite arm minimally stabilizing you against a wall for 60-90 seconds. Eccentric (slow) calf raises are all in my daily routine. Also got one of those two point arch massagers with the spread arms and aggressively massage for at least 3 minutes a day, more after a run. 

May sound weird, I’ve had a return to some plantar fascia pain, but much less arch and ankle pain.
[ldytlj7] (score 1, diepte 1 OP) Reading Attia’s book now! Didn’t think that he’d have a show to watch, will check it out thanks!
[ldyyq79] (score 1, diepte 0) I don’t know if you could call this a hack. I got plantar fasciitis after doing Camino Frances. Went to physiotherapy for 6 months but there was no improvement. My doctor offered stem cell injections but I am afraid of needles, so I declined. I couldn’t wear heels at all or walk more than 5 minutes in hiking boots before the pain would kick in. 

A year later I did a month of Muay Thai (twice a day) and couldn’t even jump rope as I was in a lot of pain. Weirdly after a month of Muay Thai it just went away. It’s been 2 years and I haven’t had any issues since then. I do now wear proper arch support in my hiking boots and have flip flops with arch support as well just to prevent it from happening again.
[lnfxfjt] (score 1, diepte 0) Has anyone tried this Alleviate Massager for their Plantar Fasciitis?  [https://alleviatetherapy.com/products/arch-massager-for-plantar-fasciitis](https://alleviatetherapy.com/products/arch-massager-for-plantar-fasciitis)

=== THREAD vfzcdf ===
SUBREDDIT: r/de
DATUM: 2022-06-19  SCORE: 13  REACTIES: 40
TITEL: An meine Brudis mit Knickfuß
POST (source_id=post):
Bei mir (m24) wurde ein Knickfuß festgestellt, seitdem bin ich auch fleißig Einlagen tragen. Trotzdem hab ich das Gefühl dass ich zB Schmerzen im Knie bekomme durch langes Laufen. Habt ihr denn spezielle Schuhe mit denen ihr gute Erfahrungen gemacht habe? Habt ihr denn irgendwelche Tricks mit denen ihr keine Schmerzen etc in euren unteren Gelenken Spürt? Trage derzeit eher etwas lockere Schuhe von Rieker, dafür aber mit breiter Sohle. Würde mich über jeden Input freuen :)

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[icysp39] (score 32, diepte 3) Dann hast du einen Kickfuss.
[icynhiz] (score 21, diepte 1) Kannst du gut Fußball spielen?
[icync46] (score 20, diepte 0) Einlagen stabilisieren deinen Fuß in der Position, die er nach Lehrbuch haben soll. Dadurch verstellt sich dien ganzer Bewegungsapparat, und wenns blöd läuft wie bie dir, dann tauchen woanders Probleme auf.

Wenn du nicht weiter körperlich vorbelastet bist, wäre Muskelaufbau unter Aufsicht (Physio) der langfristig sinnvollere Weg.
[icyq0fi] (score 19, diepte 0) Ich kann nur raten mit Einlagen vorsichtig zu sein. Ich habe als Jugendlicher Einlagen vom Orthopäden wegen Senk-Spreizfuß bekommen und zwar jahrelang. Jedes Mal wenn die Einlagen durch waren, habe ich neue verschrieben bekommen. Trotzdem hatte ich ständig Fuß- und Wadenschmerzen.

Irgendwann war mein Haus- und Hofsanitätshaus geschlossen, so dass ich zu einem anderen ging. Dort fragte man mich, wieso ich Einlagen habe. Meine Fehlstellung ist gering, eine Einlage absolut unnötig. Also habe ich versuchsweise darauf verzichtet. Was soll ich sagen? Seitdem bin ich schmerzfrei.

Ich sage nicht, dass das bei dir auch der Fall ist. Aber wenn die Schmerzen nicht vergehen, hol Dir noch eine Zweit- oder Drittmeinung.

Schuhe mit herausnehmbaren Fußbett kann ich Sioux empfehlen. Auch Lloyds. Bei Sport- und Wanderschuhen ist das meinem Wissen nach eh eher die Regel als die Ausnahme.
[icyxv67] (score 16, diepte 4) Kuss digga danke
[icyui1z] (score 13, diepte 1) Das klingt nicht homöopathisch sondern nach gefährlichem Halbwissen als Resultat der Werbung für Barfußschuhe.

Barfuß zu laufen ist nur auf natürlichem, also weichem/ unebenem Untergrund empfehlenswert. Alltägliches gehen in Gebäuden, auf Asphalt und Beton ist barfuß eine zu hohe Belastung für einen "untrainierten" Durchschnittsbürger.
[icyp8an] (score 11, diepte 1) Mein Orthopäde ist recht contra Einlagen eingestellt.

Seine Meinung ist dem Fuss und seinem Gewölbe nicht die Arbeit abzunehmen.
Jedenfalls nicht, solange keine erhebliche Fehlstellung vorliegt.
[icypgab] (score 10, diepte 2) So ungefähr habe ich den Satz gemeint. Wer mehrere orthopädische Baustellen hat oder gesundheitlich angeschlagen, für den sind Einlagen (= "passive" Korrektur) besser, als nichts zu tun. Aber wer Kraft aufbauen kann, um die Fehlstellung aktiv zu korrigieren, sollte das tun.
[icyqgdk] (score 10, diepte 0) Auch wenn das jetzt etwas homöopathisch klingt... Lauf so viel es geht barfuß. Das hilft dir ein Bewusstsein für eine korrekte Fusstellung mit ordentlichem Fußgewölbe zu entwickeln und dies dann auch in Schuhen im Alltag besser umzusetzen.
[icyz6hg] (score 10, diepte 2) Wenn er so viel es geht barfuß geht, ist er aber irgendwann nicht mehr “untrainiert” ;-)

Habe die Erfahrung aber auch selber gemacht. Die Fuß- und Knieschmerzen sind bei mir irgendwann verschwunden, nachdem ich über längere Zeit immer öfter barfuß unterwegs war. 

Ob’s daran lag, oder auch irgendwann in den immer gleichen Schuhen wieder besser geworden wäre, kann ich nicht sagen. Aber ich laufe mittlerweile einfach gerne barfuß, von daher…
[icyzi4i] (score 8, diepte 4) Ich verstehe ehrlich gesagt nicht was das soll. Op fragte nach input zu diesem Thema und sage in keinster dass dies eine orthopädische Behandlung ersetzt. Es basiert auf meiner eigenen Erfahrung aus einer orthopädischen Therapie. Zudem arbeite ich im OP und bin deswegen was Laienhilfe bei medizinischen Themen anbelangt durchaus sehr skeptisch. 
Geist-Muskel-Verbindung ist einfach unpräziser weswegen ich es unübersetzt lasse. 


Und nein meine Jaw-Mind-Connection ist relativ mies deswegen trage ich nachts eine Knirschschiene.
[icyyq6x] (score 8, diepte 0) Du brauchst Stärkungsübungen für die Fußmuskulatur.
Das hilft dir langfristig
[icymuuy] (score 7, diepte 0) Wie weiss ich ob ich auch einen kickfuss habe?
[icyqu60] (score 7, diepte 2) Ja
[iczj90j] (score 7, diepte 5) Das ist nicht ganz richtig. Durch die Polsterung der Schuhe verändern wir komplett die Art wie wir gehen und nehmen die Federungsfunktion der Füße komplett raus. Es ist nicht nur, dass wir den Fuß bei der Federung unterstützen, weil der Boden härter ist. Wir ersetzen ihn und wundern uns dann warum er verkümmert.

Es gibt auch Schuhe mit geringer Polsterung, die aber dennoch ein Barfußlaufen ermöglichen. Der Standardschuh ist aber nicht so gemacht, sondern übernimmt die Polsterung und dann geht man über die Ferse
[icyx1mf] (score 5, diepte 2) Ich sag ja auch gar nicht dass man auf Beton oder in der Stadt barfuß rumrennen soll. Ich habe auch noch nie barfußschuhe oder so einen Quatsch getragen. Das gefährliche halbwissen ist meine eigene Erfahrung. Ich war als jugendlicher wegen einer Fußfehlstellung in orthopädischer Behandlung und ich habe Einlagen bekommen und sollte barfuß laufen. Ich trage keine Einlagen mehr und laufe selten barfuß aber die Muscle-Mind-Connection ist noch immer vorhanden und hilft mir bewusst eine eintretende Fehlstellung sofort zu beheben.

Edit: Nebenbei lernt man nochmal "richtig" zu laufen.
[id0x6gh] (score 4, diepte 6) Es ist aber auch nicht so, als ob aller natürlicher Boden weicher Waldboden wäre - es gibt auch natürliche Steine, trockene und sehr feste Erde, usw.
[icz79vy] (score 4, diepte 0) Ich hab ein günstiges Balance Pad von Decathlon und balanciere darauf auf einem Fuß oder hebe einbeinig etwas auf, halte es kurz über den Kopf und lege es wieder runter. Dadurch soll die Fußmuskulatur gestärkt werden. Seitdem ich das regelmäßig mache, hab ich keine Probleme mehr.
Am besten einfach mal Physiotherapie aufschreiben lassen. Da kriegst du alles gezeigt.
[iczetzr] (score 4, diepte 0) Es gut viele Youtube-Videos mit Übungen, die die Fußmuskulatur mobilisieren und aufbauen. Da findest du sicher etwas, dass sich für dich gut anfühlt. Und schon ist der Anfang gemacht. Selbst kleine Sachen wie die Angewohnheit Kleidungsstücke, die auf dem Boden liegen mit dem Fuß statt der Hand aufzuheben sind ein guter Ausgangspunkt.
[icyyed1] (score 3, diepte 4) Und ich höre überall, dass das Fußgewölbe dazu gebaut sei, Energie aufzunehmen, zu speichern, und beim nächsten Schritt wieder abzugeben; da gehe nichts groß auf die oberen Gelenke und der Fuß erfülle genau die Funktion, die von der Natur vorgesehen sei. Gedämpfte Sohlen wie heute eigentlich ausschließlich verbaut sorgten hingegen für falsches Auftreten (Ferse), da dies durch die Dämpfung überhaupt erst möglich werde.

Was stimmt denn nun?
[icz2oev] (score 3, diepte 3) Barfuß gehen ist gut und sollte man häufig machen.

Barfuß laufen/joggen ist schwierig. Besonders wenn man das nicht gewohnt ist. Macht man das zu häufig, kann man sich den Mittelfußknochen brechen. Die Fußknochen werden beim modernen Menschen ständig gepolstert und geschont, dadurch sind sie Belastung nicht gewohnt und ihr nicht gewappnet. Und das dauert lange bis die sich aufgebaut haben. 

Ich bin das alles schon durch. Am Anfang übertreibt man es etwas und hat Wadenmuskelkater des Todes. Dann gewöhnen sich die Muskeln an die Belastung und man macht weiter. Dann irgendwann schmerzen die Sehnen. Dann gewöhnen die sich dran und man macht weiter. Und dann schmerzen die Knochen und wenn man dann weiter macht gibt’s den Bruch.

Ein Mensch der ständig Schuhe trägt muss sich monatelang langsam an Barfußbewegung herantasten oder es kann schlimm enden.
[id1drbc] (score 3, diepte 3) Warum sind Barfußschuhe jetzt Quatsch? Die sind super!
[id0tkcu] (score 3, diepte 2) Oha Frau Lehrerin. 

Naja. Menschen sind nicht fürs Barfußgehen gemacht und Wölfe gehören vermutlich nicht nach Brandenburg.
[id19pus] (score 3, diepte 3) So ein ausgemachter Unsinn
[icz9twq] (score 3, diepte 0) Einlagen können unterstützen 
Ich persönlich trage seit zwei Jahren Sommer wie Winters Barfuß Schuhe ,allerdings nicht die mit denen die Zehen einzeln eingearbeitet sind.
Das mag dem gängigen Einlagen widersprechen aber jeder soll selbst herausfinden was ihm gut tut.
Ich arbeite in der Orthopädie Technik
[iczc5iq] (score 3, diepte 0) Mach Übungen zum muskel Aufbau und zur Schmerzlinderung erstmal Einlagen. Passiv oder aktiv ist Wurst, die Übungen sind der Trick. 
Barfuß Schuhe helfen nicht im urbanen Umfeld.
[icyvsi9] (score 2, diepte 2) Wieso soll das eine zu hohe Belastung sein?
[icz0kk6] (score 2, diepte 5) Das Fußgewölbe ist bestimmt nicht gebaut um auf Asphalt zu springen.
Eher guter Waldboden. Der gibt wesentlich mehr nach.
[id10rnc] (score 2, diepte 4) Du sagar also, dass unser Körper sogar ziemlich gut „designed“ ist für Wald- und Feldwege und es eher unsere von Menschenhand veränderte Umwelt ist, die wir scheiße designed haben?
[iczi8bz] (score 2, diepte 4) >Die Fußknochen werden beim modernen Menschen ständig gepolstert und geschont dadurch sind sie Belastung nicht gewohnt und ihr nicht gewappnet.

Du verdrehst hier die Kausalität. 

Das dauerhafte Laufen auf modernen Untergründen wie z.B. Beton ist eine Belastung der unser Bewegungsapparat nicht gewappnet ist. Deswegen tragen wir Schuhe. 

Dieses Zitat vermittelt meines Erachtens den Eindruck, dass ein Leben auf Beton kein Problem darstellt, wenn man nur nie anfangen würde Schuhe zu tragen.
[id19a68] (score 2, diepte 4) Da war jemand wohl noch bitte trainieren lol...mind muscle connection gibt es sehr wohl und das zu leugnen ist einfach Schwachsinn...

Zb kennst du die Menschen die nicht ihren Bizeps aktiv anspannen können? Das sind Leute die keine gute mind muscle connection zu ihrem Bizeps haben
[id19q38] (score 2, diepte 3) So ein ausgemachter Unsinn
[icz01o7] (score 2, diepte 0) Gibt Brooks Laufschuhe die sind innen stabilisiert und echt geil! (Zumindest helfen sie mir)
[icyzt7q] (score 1, diepte 5) >Was stimmt denn nun?

Beides. 

>dass das Fußgewölbe dazu gebaut sei, Energie aufzunehmen, zu speichern, und beim nächsten Schritt wieder abzugeben

Ja, dazu ist es gebaut. 
Genauso wie ein Auto zum fahren gebaut wird aber auch irgendwann kaputtgeht. 

Der Durchschnittsmenschen in der westlichen Zivilisation neigt dazu seinen Bewegungsapparat gleichzeitig zu überfordern und unzureichend zu trainieren. Das sorgt für Probleme. In unserer Umwelt ist es nahezu unmöglich den Bewegungsapparat "angemessen" zu nutzen da z.B. nur die wenigsten in ihren Wohnungen/ Häusern nachgiebigen und unebenen Waldboden haben der gut für unsere Füße wäre.
[krb59zk] (score 1, diepte 6) Wenn man die Diskussion hier völlig ernst nimmt:
Darf man denn in seiner mit Laminat ausgelegten Wohnung barfuß auf Socken gehen, wenn man möglichst barfuß gehend seine Füße stärken will oder sollte man auch hier Hausschuhe tragen?
Hausschuhe schon nur noch auf Fliesen?

Wenn die Antwort auf die obere Frage "ja, barfuß im Laminatteil der Wohnung ist erlaubt" lautet:
Wenn man man die Fuß Muskulatur aufbauen will, soll man das, sehe ich ein, langsam machen. Was sind richtige Safetychecks, dass man auf dem richtigen Weg ist, gestärkte Füße aufzubauen?
Waden gestärkt? Wie überprüfen? Sehnen gestärkt? Wie überprüfen? Fussmuskel gestärkt? Wie überprüfen?

Anekdotische, "Hab keine Schmerzen mehr" -Aussagen sind nur subjektiv. 
Dieses Thema kommt mir sehr verunsichernd vor.

Was ist mit Schuhen? Dürfen sie Absatz haben? Primär denke ich da an Anzugsschuhe. Sollten sie doch eher flach sein?
[krm3r7h] (score 1, diepte 7) folge ich, interessiert mich auch!
[icz6jlb] (score 1, diepte 1 OP) welches modell hast du denn?
[iczrkeh] (score 1, diepte 2) Adrenaline
[id1cjec] (score 1, diepte 0) Hab zusätzlich zu den Einlagen angefangen mich viel mehr zu bewegen, und nach ein paar Monaten waren sämtliche Probleme weg. Ich denke, es ist immer eine kombi aus mehreren Faktoren.
[icywlf8] (score 0, diepte 3) Der Mensch ist katastrophal designed. Weder Hüft- noch Knie- oder Fußgelenke sind dafür gewappnet uns 90 Jahre lag aufrecht durch die Gegend zutragen. 

Ein Fußboden, der nicht nachgibt, weil er z.B. aus Stein oder Beton ist, sorgt dafür, dass die Gelenke ohne Hilfe den Stoß, den jeder einzelne Schritt oder gar Sprung verursacht, absorbieren müssen. Gute Schuhsohlen absorbieren einen Anteil der der übertragen Energie. Beim Barfußlaufen sind Fuß, Knie und Hüfte auf sich allein gestellt.
[id0xpi4] (score 0, diepte 2) Endlich sagts mal einer. Barfuß rumrennen im Alltag bringt ganz schnell zusätzlich zum Knickfuß noch nen geilen Plattfuß.
[icyy6vd] (score -9, diepte 3) Oha, so einer bist du, ja? 
Widersprichtst du auch zahnärztlichen Behandlungsanweisungen auf der Basis, dass du ja schon seit vielen Jahren Zähne hast und so eine gute "Jaw-Mind-Connection" ausbilden konntest? XD 

Sorry, aber Menschen die Verallgemeinerungen von persönlichen Anekdoten ableiten und völlig ziellos mit Anglizismen um sich werfen, kann ich nur sehr schwer ernstnehmen. ;)

=== THREAD 1s094b0 ===
SUBREDDIT: r/FragtMaenner
DATUM: 2026-03-22  SCORE: 0  REACTIES: 40
TITEL: Warum Füße attraktiv finden?
POST (source_id=post):
auf einer Skala von 1-10 wie attraktiv findet ihr weibliche Füße? 

(und was macht sie attraktiv eurer Meinung nach?)

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[obrphec] (score 20, diepte 0) 0/10
[obrqto5] (score 16, diepte 0) Also ich habe eine Menge Kinks. Aber Füße geben mir nichts. Ist für mich unbegreiflich was Leute darin sehen.
[obro763] (score 9, diepte 0) 5, finde Füße weder sonderlich attraktiv, noch ekelhaft. Deswegen eine neutrale 5.
[obrosx2] (score 8, diepte 0) 10/10 :D
Jeder Teil der Frau die man liebt ist attraktiv aber Füße haben bei mir irgendwie was graziles, Katzenartiges, elegantes..ka wie man das beschreiben kann. Hat womöglich auch was mit einer gewissen Unterwerfung zutun, oder Worship. Müssen aber natürlich gepflegt und sauber sein.
[obrp7fd] (score 5, diepte 0) diese frage könntest du so exakt auf [gutefrage.net](http://gutefrage.net) stellen, fehlt nurnoch ein "mit alter und geschlecht"

erzähl erstmal was über dich, bevor wir hier unsere fetische vor dir breittreten sollen.

hast du n freund der auf füsse steht? hast du n problem damit? willst du ein onlyfans kanal aufmachen, und du brauchst feedback für guten kontent?
[obrqglv] (score 4, diepte 4) Such einfach nach feet hahah
[obruadr] (score 4, diepte 0) Ich finde Füße nicht per se attraktiv, aber es gibt einige Frauen Füße die ich definitiv sehr ansprechend finde (dann im Gesamtpaket mit der Frau). 

Dabei habe ich nicht ganz genaue Kriterien, was den Fuß hübsch machen, aber sollte natürlich gepflegt sein.
[obromb8] (score 3, diepte 0) 6
Finde es einfach gut, wenn sie gepflegt sind.
[obt1k0k] (score 3, diepte 1) Bei dir so von 1-10 - Tarantino 😅
[obstifz] (score 3, diepte 0) Ich finde schöne Frauenfüße schon attraktiv. 
Eine Frau die barfuß läuft wirkt auf mich sehr feminin, grazil und elegant; auch freigeistig, was ich sehr sympathisch und anziehend finde.


Es gibt natürlich auch Füße, die optisch nicht ganz so optimal sind (ungepflegt etc.), aber im Idealfall ist es schon 10/10.
[obrpwvz] (score 2, diepte 2) Gibt echt viele subreddits, die du als Inspiration nutzen könntest
[obssjpe] (score 2, diepte 2) Die Sache ist dass es da hundert verschiedene Ansichten gibt 😆 was Form und Pose betrifft. Das Thema ist interessentechnisch komplizierter als man denkt
[obxihue] (score 2, diepte 3 OP) hab ich
[obrsycd] (score 2, diepte 0) Ich finde Füße auch gar nicht attraktiv. Für mich sind sie nur Körperteile, um mich fortzubewegen.
[obt1kxb] (score 2, diepte 0) Es gibt Theorien, nach denen die die Areale für Füße und Genitalien im Gehirn sehr nah beieinander liegen und diese deshalb bei so vielen anziehend wirken. Wie viel da dran ist sei mal dahingestellt.
[obtfjaf] (score 2, diepte 0) Nein, wir kaufen deine Fußbilder nicht. Nerv woanders.
[obut8io] (score 2, diepte 0) 12/10
[obrnldx] (score 1, diepte 0) ![gif](giphy|w4rZ2SFiYTnaM)
[obrogj7] (score 1, diepte 1) Dein Kommentar wurde entfernt, weil du **kein Benutzerflair** gesetzt hast.  
Bitte setze erst ein Flair und kommentiere dann erneut.

So richtest du deinen Nutzerflair ein:  
- Mobile (App): Im Subreddit oben auf das Menü (drei Punkte) klicken → „Nutzerflair ändern“.  
- Desktop: Rechts im Seitenmenü findest du die Option „Nutzerflair ändern“.  

Offizielle Hilfe: https://support.reddithelp.com/hc/de/articles/205242695-Wie-erhalte-ich-Nutzerflair

*I am a bot, and this action was performed automatically. Please [contact the moderators of this subreddit](/message/compose/?to=/r/FragtMaenner) if you have any questions or concerns.*
[obv808c] (score 1, diepte 2) Dafür brauchst du aber auch schöne Füße 😅
[obyunot] (score 1, diepte 4) Gut 😃
[obrq4z7] (score 1, diepte 0) 5 (neutral) wenn gepflegt sonst alles dadrunter. Füße sehen aus wie fehlgeschlagene Hände da ist nix attraktiv, ist wahrscheinlich einfach nur ein Fetisch von Menschen
[obsfaq7] (score 1, diepte 0) 5. Definitiv weil sie so wie Brüste, immer verhüllt sind, und es dann was besonderes ist nackt zu sehen.

Wenn alle immer nackt wären, würds wohl niemanden mehr interessieren
[obslcgw] (score 1, diepte 1) Dein Kommentar wurde entfernt, weil du **kein Benutzerflair** gesetzt hast.  
Bitte setze erst ein Flair und kommentiere dann erneut.

So richtest du deinen Nutzerflair ein:  
- Mobile (App): Im Subreddit oben auf das Menü (drei Punkte) klicken → „Nutzerflair ändern“.  
- Desktop: Rechts im Seitenmenü findest du die Option „Nutzerflair ändern“.  

Offizielle Hilfe: https://support.reddithelp.com/hc/de/articles/205242695-Wie-erhalte-ich-Nutzerflair

*I am a bot, and this action was performed automatically. Please [contact the moderators of this subreddit](/message/compose/?to=/r/FragtMaenner) if you have any questions or concerns.*
[obssv45] (score 1, diepte 0) Ich kenne schöne Füße und unschöne Füße. Gut riechende und schlecht riechende. Glatte und raue Füße. Füße von Menschen, die ich mag und die von den anderen Menschen. 
Manche Füße verwöhne ich, viele nicht.
[obsu2d3] (score 1, diepte 0) 7/10. Habe keinen Fetisch, erkenne aber an, dass sie schöner aussehen als meine Hobbit-Füße. Was sie Attraktiv macht? Keine Haare, weichere Haut, besser gepflegt. Ja ich weiß, auch Frauen können da Haare haben, aber viele rasieren die ab (vermute ich)
[obsugro] (score 1, diepte 0) manche 0, manche 10. manche -500.
[obsuk6r] (score 1, diepte 0) 0/10
[obt1gwu] (score 1, diepte 0) 0
[obt3ogu] (score 1, diepte 0) Gegenfrage: Warum nicht? 

Es kommt immer auf das Gesamtbild an. Und die Füße nun mal dazu. Wenn die Frau es mag, kann, nach meiner Erfahrung, eine gekonnte Fußmassage für sie wirklich antörnend sein. Das hat, zumindest aus meiner Sicht, nicht unbedingt etwas mit einem Fetish zu tun. Gepflegte Füße in das erotische Spiel einzubringen, kann sehr bereichernd sein. Mehr nicht.
[obtok46] (score 1, diepte 1) Thema verfehlt, setzen Sechs!
[obt5jvn] (score 1, diepte 0) Ok, da OP sich jetzt geoutet hat und es darum geht Fußbilder zu verkaufen, kann man jetzt auch besser bzw. differenzierter antworten.

Also, zum Warum:

Hier kommt immer meine standard Antwort. Es ist ein Kink und bei manchen sogar ein Fetisch. Also ist es mMn wie bei wahrscheinlich allen dieser Sorte, man weiß es nicht. Irgendwas geht da im Kopf ab, dass einen geil drauf macht. 
Vielleicht könnte ich es jetzt krass tiefenpsychologisch analysieren und sagen, dass ich nach meiner Geburt keine Bindungsperson hatte, dass die Liebe, die ich als Kind erfahren habe, immer inkonsistent war und ich deshalb immer extrem aufmerksam war, nur nicht anzuecken und alle Glücklich zu machen, Stichwort _Peoplepleasing_. Dann habe ich früh gemerkt, dass man Mensch durch, z.B. das Kitzeln der Füße, zum lachen bringen kann und Lachen bedeutet, alles ist gut, die Person lacht, also besteht keine (emotionale) Gefahr. 

Ob das jetzt der wahre Grund ist, kp.

Jetzt zum für dich wahrscheinlich viel wichtigeren Teil, das Was:

Natürlich erstmal so Standards wie, sie sollten gepflegt sein, sprich ordentliche Nägel und keine Hornhaut.
Auch sollten sie geschmeidig sein, dafür braucht es die richtige Fußpflege und Cremes. 

Und ich glaube, das ist auch schon der beste Ausgangspunkt. Ab hier kommen dann noch die ganzen wilden Sachen, die bei jedem Fuß-Liebhaber unterschiedlich sind. Da kann man sich jetzt aber genug Infos aus dem Netz selbst besorgen.
[obt5mrz] (score 1, diepte 0) 8
[obt5xot] (score 1, diepte 0) Ganz OK, kommen aber nicht gegen Titten und Ärsche an.
[obt9763] (score 1, diepte 0) 0.
[obth8w9] (score 1, diepte 0) Kommt drauf an wie die Skala kalibriert ist. Aber ich würde sagen 5. Im Sinne von gar nicht attraktiv, aber auch nicht unattraktiv/abstoßend
[obtmx7d] (score 1, diepte 0) Warum sollte jemand Ärsche, Vulvas, Brüste oder Ellenbogen attraktiv finden?
[obuk879] (score 1, diepte 0) 4 es gibt mehr und weniger hässliche füße,

Aber hände tho

![gif](giphy|9zMrydRBc7VqTbbZWo)
[oc2j0v6] (score 1, diepte 0) 6 oder 7/10. Finde sie sexy in Verbindung mit der Frau. Füße alleine z.b. Fußbilder interessieren mich 0.

Auch Hände finde ich sexy, aber auch nur in Verbindung mit der Frau.
[oc374hy] (score 1, diepte 0) Es ist für mich irgendwie die unwichtigste Stelle am weiblichen Körper. Hab nix dagegen, wenn sie die Stiefel anlässt 😉 finde sie nicht hässlich aber an mir auch wohl das unattraktivste.
[oc79gve] (score 1, diepte 0) Kommt auf die Füße an.
[obrq33j] (score 0, diepte 3 OP) zum beispiel?
[obsqflc] (score 0, diepte 0) Füße, einfach nur nackte Füße, sind bei mir 1/10.
Füße verpackt in Strumpfhosen oder Sneakersocken 10/10
[obrph1y] (score -13, diepte 1 OP) hahah war hauptsächlich neugierig und möchte anfangen Fußbilder zu verkaufen (nicht auf OF) aber hab kein plan wie ich "posieren" sollte, was gut ankommt etc :)

=== THREAD wrqhm6 ===
SUBREDDIT: r/TalesFromYourServer
DATUM: 2022-08-18  SCORE: 17  REACTIES: 40
TITEL: Newly promoted GM powertripping about shoes
POST (source_id=post):
He was formerly assistant GM and has officially been in the role for about five days.  When I first started here, I was told the uniform is 90% black, but tasteful. I wore my docs for the first few months. I then noticed some really debilitating hip and feet pain that I knew for sure was related to the boots.

All of my other nonslips are really beat up, so I put on the only other option - some blue Nike tennis shoes. No, they’re not nonslip but they’re very grippy and I never slip. Only down side is that they’re not waterproof, but I deal.

My hip and foot pain disappeared and tbh, I should have done this a decade ago. New GM walked in today, clearly grumpy. “Are those shoes blue or black?” “Blue.” “You have a uniform requirement”.

And I wasn’t having it, clearly grumpy myself for picking up today. “I really don’t care, GM. You said 90% black when I was hired and my shoes are my 10%” as I am currently wearing black on black. 

He walked back on the dock to smoke in a huff.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[ikupvjr] (score 13, diepte 0) Non slip shoes are pretty non negotiable regardless of color.
[iku1y8h] (score 6, diepte 1) How is he a douche?  He’s not wrong.
[ikv1etk] (score 6, diepte 0) The lack of water proof is a deal breaker . You fall, I laugh. You get splashed with boiling soup or whatever and you're useless for the rest of the shift/s.
[iku309t] (score 4, diepte 2 OP) Then should revise his previous uniform stipulations to me. 90% black wasn’t asterisked by excluding shoes.
[iku3atd] (score 3, diepte 3) I wasn’t clear, I’m sorry. I don’t think you were being a douche, I think your manager was. I agree with you.
[ikxbhsz] (score 3, diepte 2) Oh, I'm sure OSHA will see it your way. /s
[ikut47l] (score 2, diepte 3) It needs to specifically state black shoes. Most places I’ve worked required black shoes.
[ikwjrs0] (score 2, diepte 3) I blame the person who came up with "90% black" uniform requirement. Either it is or it isn't. Giving the 90% rule leaves too much grey area. Especially with a uniform. How exactly do you measure 10% of a uniform?
[ikx8ps3] (score 2, diepte 2) Managers are ALWAYS douches. It's right there in the job description.
[ikxj19j] (score 2, diepte 3) The manager was mad about the color, not the fact that they weren’t non-slip.
[ikyq7ue] (score 2, diepte 13) JFC, we know about OSHA regulations!  That’s not what this is about, and you’re just too dense to get it. Now you’re gonna go all Karen because he wouldn’t pass a drug test?  Get a life, cheers!
[il3cpjg] (score 2, diepte 2) I don't get the hate you are receiving. I wore old climbing approach shoes as my shoes on the line, after sliding all over the place in cheap "non slip" certified shoes. It's almost like people who care about their own personal safety have a natural inclination to do what's best to protect themselves.
[ikvu111] (score 2, diepte 2) Sounds like you really need them tbh.
[ikxf4bt] (score 2, diepte 4) And this comment in a public form will assure you a workers comp denial if you ever fall and hurt yourself while at work.  It's not the fact that it's blue, it's the fact that you work in a restaurant where OSHA requires a wet value of .6 or higher.  If your shoes don't meet that requirement, you're out of uniform.  If cost is an issue, you can always check if your company offers relief for PPE, most do if it means to keep them in OSHA compliance.  My company pays up to 50% of the cost.
[iky7x9b] (score 2, diepte 6) ...do you hear yourself?
[ikxov73] (score 2, diepte 1 OP) He really should have taken a good hard look at his bald assed dress shoes he was wearing then. He didn’t care a lick that they were not non slip, he cared about the color.
[iku3n3z] (score 1, diepte 3 OP) I don’t disagree. This is definitely an establishment where the lines between management and subordinates are blurred. We all speak more like friends. GM will come off the high horse in time.
[ikxkg9y] (score 1, diepte 5) If he was concerned about them not being non-slip, he would’ve said that instead of mentioning the color. Are you that manager, or are you just a huge kiss ass who’ll defend managers at all cost?
[ikxpeye] (score 1, diepte 7) Most tennis shoes are slip resistant, and fall within OSHA guidelines. Again, if the manager was concerned about safety, they would’ve said so.
[ikyhfyj] (score 1, diepte 9) Why are you speaking for the manager?  You weren’t involved in the situation either. This is Reddit, dude. People comment on posts. 

I never said ‘all’ tennis shoes are slip resistant, but nice try. Don’t you have a manager’s non-slip boots to lick? GTFOH.
[ikyi181] (score 1, diepte 10) I wasn't speaking for the manager, I'm speaking for OSHA regulations in a restaurant workspace and workspace safety.
[ikyin18] (score 1, diepte 11) ‘How its written it, he didn't say "Your shoes have to be black", he said "You have a uniform requirement"  He asked about the color, but the fact he said "You have a uniform requirement" was him telling them they are not in compliance, which covers his ass in case they hurt themselves.’

Okay, buddy.
[ilpdg7q] (score 1, diepte 9 OP) Her* if you don’t know the gender the poster, use OP or they/them. Don’t default to male, it’s gross.
[ilpxu08] (score 1, diepte 10) I hate how reddit screws up your entire post if you copy and paste into your comment.  Let me clean it up a tad.

  
Well, sorry for the misidentification, That’s my bad for  
making the assumption under the lack of information in the posts, but besides  
that fact, “I will fail a drug test" wouldn't fly to insurance if you ever  
did hurt yourself because of improper shoes. OSHA wouldn't stand for it either,  
as they would still fine that business thousands of dollars if they came in and  
saw the violations.  
Multiple people in this post are saying the same thing,  
you're just choosing to ignore these facts. You can down vote me all you want,  
doens't change the fact that around half this thread is saying the same thing.  
If you feel your Nike's are proper PPE, check the tag, make  
sure they meet f1677 standards. If they do, show your boss.  
[https://www.vionicshoes.com/blog/how-to-tell-if-shoes-are-non-slip/](https://www.vionicshoes.com/blog/how-to-tell-if-shoes-are-non-slip/)
[ilqeyyz] (score 1, diepte 11 OP) I haven’t been downvoting you. 

I’m not going to file an osha complaint. That just doesn’t happen on the FOH side no matter how much you claim it does. 

I *literally*do not care about what you are saying. I was correcting a presumption rereading this thread.
[ikvlpl6] (score 1, diepte 0) HOKA BONDI SR. most comfortable slip resistant shoes on the market. It's not even close. They come in widths too and take orthotics.
[ikvqsu7] (score 1, diepte 1 OP) I’ll look into them, but I’m not in the financial position to be buying the $150+ shoes I need to support my foot and hip health
[ikwku4y] (score 1, diepte 3 OP) I do! But what I’ve learned via this tennis shoe experiment is that I thrive in those kinds of shoes and that basic nonslips do me no favors, I’m in fact accelerating my hip and foot pain. 

As I can’t pay for expensive shoes right now, I will continue to wear these tennis shoes, as they are the best thing as has happened to my body in ~20 years of restaurants. 

If after my huge move this month, I can find $150 in the budget for a good pair of nonslips that hopefully stay together after one year of wear, I will buy them. But my expectations are small. You get one year out your shoes, right? I always have. 

These tennis shoes are showing me that there is grip and comfort without a lot of dollars. And I’m sticking with it.
[ikxp09p] (score 1, diepte 5 OP) I’m not getting workman’s anyway because I will fail a drug test. You hear yourself, right?
[ikxdij7] (score 1, diepte 0) People defending op clearly don't see the real issue. It's not so much the color, but the fact that they are not wearing slip resistant shoes in an environment where slip resistant shoes seem to be a requirement.  This isn't really a GM Powertrip, but protecting everyone while being OSHA compliant. OSHA requires employees to wear non-slip shoes (slip-resistant shoes) if they work in an environment where there may be oil, water, grease, or other liquids on the  
floor.  Just because you say the shoe is ‘grippy’ doesn’t mean it’s rated for slip resistance and is in compliance.  You DO have a uniform requirement, and you’re not fulfilling it.  
 If you ever slipped and cracked your head, first thing they’re going to do is see if it could have been prevented.  If they see you weren’t wearing the proper resistance rating shoes while working in an environment that required it, the company could have been fined and sued. There’s a big difference in worker compensation claims when the employer knows you’re violating vs when you go off and do what you want.  If he tells you to be in compliance and you come in with street shoes and slip, chances are your workers compensation claim will be denied.
[iku27vu] (score 0, diepte 1 OP) It’s not a sole problem, it’s a style of shoe problem. Wasn’t looking for advice. 

Surely you’ve seen two grumpy coworkers be snippy at each other? That makes us douches? His approach was bad and so was my response. He’s a nice guy and I enjoy working for him. I don’t like when the benchmarks suddenly change.
[iku3t23] (score 0, diepte 4) Conversations like this remind me of why I left the industry, and why I had such a hard time adjusting to an office job.
[ikxdze5] (score 0, diepte 2) Benchmark only changed cause you put the company in a spot it could be sued or fined.  Don't blame the dude for protecting everyone because you decided to not be in compliance.
[ikxk1fy] (score 0, diepte 4) How its written it, he didn't say "Your shoes have to be black", he said "You have a uniform requirement"  He asked about the color, but the fact he said "You have a uniform requirement" was him telling them they are not in compliance, which covers his ass in case they hurt themselves.
[ikxn1ht] (score 0, diepte 6) I'm just someone that deals with workplace safety, and when I see a post where someone is bringing up multiple issues as written involving their job being a restaurant and not wanting to wear slip resistance shoes and blaming itbon the color, I have to step back and look at common sense.  OSHA is huge.  Violation of OSHA requirements have huge fines behind it.  One of OSHAs big requirements for restaurants is proper PPE. Also there's worker comp claims.  If someone sees a violation and doesn't bring it up in some capacity, the company is liable.

You can bring up color all you want, but if you step back and look at the rest while seeing the comment about not meeting the uniform requirement,  you can see there's way more going on. 

It's common sense in these types of work environments.
[iky7u37] (score 0, diepte 8) Wait, you're not op here.  Why are you speaking for him about a situation you weren't in?  Also, depends on the tread of the tennis shoe.  Not all tennis shoes are oil/slip resistant.
[ikyko8j] (score 0, diepte 12) Hey, believe what you want, but considering the replies I see in the thread, and the fact the op basically said he doesn't care about workman comp cause he'd fail a drug test, nothing is much support for him.  


All I can do is speak for what OSHA looks for and what will kill a workmans compensation claim.

&#x200B;

Cheers.
[iku04aw] (score -2, diepte 0) Take the inner soles out of your trainers and put them in your Docs.

He sounds like a douche but if I'm honest so do you.
[iku2ezk] (score -2, diepte 2) Doesn't matter how grumpy you are, the way (you have told us) he spoke to you is unprofessional
[ikvqi34] (score -4, diepte 1 OP) I usually completely agree but these Nikes are more slip resistant than anything I’ve ever used that’s “certified” that way.

=== THREAD 1xl2vc8 ===
SUBREDDIT: r/AmazonFC
DATUM: 2026-11-01  SCORE: 10  REACTIES: 40
TITEL: how to make feet not hurt as bad after 10 hour shifts? grocery warehouse associate
POST (source_id=post):
I just completed my first week and going to start my second week later today, I work 10 hour shifts and it’s my first warehouse job and man my feet start to really hurt about after lunch. any insole recommendations and any general tips to help with this? The shoes I got w my zappos gift card are the reebok work fusion flexweave and fortunately they’re comfortable and don’t really have complaints about the actual shoe but man I at the very least need to get some decent insoles. any way to get amazon to buy them? I heard from some that they could give you credit to buy insoles and socks. also im a seasonal worker so idk if that makes a difference if I am able to get Zappos credit or sum

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[19rzc27qvv42o] (score 5, diepte 0) Unfortunately this will most likely just get better with time. I know people say compression socks and insoles help so hopefully someone can give helpful advice for those. It took me like a month to slowly get better, but even like 2-3 months in my feet were wrecked (mostly bc I didn’t have good shoes).
[19rzecydh04te] (score 2, diepte 1 OP) ordered, thanks. heard they gave free insoles but could not find them at all when I ordered my work shoes. luckily was able to get the insoles free
[19rzjwin2771c] (score 2, diepte 2) Contact zappos they can help you add them, they did for me
[19rzfutoj2928] (score 2, diepte 2) On that front I just cold wash in the washer. I’ve seen people say if you do it right away when you take them off it just takes water but not sure you’d have to find out and it might be different for different brands. BTW if you use merino wool your feet won’t stink, or not as much. I use merino wool socks + gold bond foot powder. I bike to work 10 miles in one pair of socks after powdering my feet and my boot insoles. Every day I use the foot powder and my boots have no stink after 6 months.

**If you’ll only read one thing read this: take your insoles out of your shoes each day when you get home and leave your shoes in a well ventilated area. It will make them not harbor odor if you do it from day one.**
[19rzbnntc2pgk] (score 1, diepte 0) Welcome to AmazonFC, please be sure to read our submission guidelines and remain respectful of your fellow users. If this post isn't up to par with our submission guidelines, please make use of the report feature. Once it crosses a certain threshold the post will automatically be removed for moderator review. See [Amazon Resources Mega thread](https://www.reddit.com/r/AmazonFC/comments/umjgzv/amazon_resources_megathread/) here. We have a [Discord](https://discord.com/invite/t7jARCs) for those wanting to socialize on a different level with the community. Please enjoy your stay!


*I am a bot, and this action was performed automatically. Please [contact the moderators of this subreddit](/message/compose/?to=/r/AmazonFC) if you have any questions or concerns.*
[19rzbvhuz3337] (score 1, diepte 0) on your third week it will be better but it will be your knees probably from then on
[19rzbyxlxzrz5] (score 1, diepte 0) The Protalus insoles are free from Zappos and are very comfortable.
[19rzfh82bk2n4] (score 1, diepte 2) Get another pair in y months free also.
[19rzd3y7rnqlg] (score 1, diepte 0) First 2 weeks are brutal, week 3 starts to get better…
[19rzdqccupw83] (score 1, diepte 0) It takes a while to get used to it, unfortunately. I would suggest doing some foot soaks when you get home.


You can go on the zappos page and add the insoles in. It should give them to you free at checkout.
[19rzee19ml6cl] (score 1, diepte 1 OP) it did, got them ordered for free just hoping they come tomorrow
[19rzekwn4l205] (score 1, diepte 1) I just got hired seasonally and I didn't see anything about adding insoles. When I did a search of insoles, just got shoes.
[19rzexf9un2at] (score 1, diepte 2) It's possible they might be out, or you are searching in the wrong spot. You can ask safety at your site to help you get the credit, if not.
[19rzw57ufw603] (score 1, diepte 3) Thank you, will keep looking around.
[19rzfjrfmlkkl] (score 1, diepte 2) Protalus
[19rzw66wnu25d] (score 1, diepte 3) I know. When I did a search of that, nothing came up.
[19rzw753y184l] (score 1, diepte 3) Ok, will try that. Thank you.
[19rzodydwwvvk] (score 1, diepte 2 OP) It was the same case for me as well
[19rzep2nu1rvn] (score 1, diepte 0) Your feet will eventually toughen up
[19rzfdjua1tgl] (score 1, diepte 0) Personally I recommend merino wool socks. Darn Tough, Farm to Feet, Smartwool (personal fave), Creepers (support smaller brand). Wash cold or hand wash low heat or air dry and they will last a very long time.
[19rzfmxrbsqqt] (score 1, diepte 1 OP) What do you use to hand wash them? Like what kind of detergent
[19rzgt8jjmzq8] (score 1, diepte 0) keen insoles have treated me well, not the stock ones that come in their shoes. keen shoes have been great too.

I would suggest swapping shoes and socks half way through the day if possible. if not possible, even just taking your shoes off for the duration of your breaks helps a lot.
[19rzh03s6tz6t] (score 1, diepte 1 OP) would like to swap shoes but these are my only pair I can wear to work tbh. is there a way to get another free pair of shoes from Zappos before the year ends? I heard some were able to get two free pairs a year
[19rzhgw7yk6sg] (score 1, diepte 2) sometimes you can just try and the discount will still work but not usually. I've heard the same. never worked for me tho.
[19rzh1cy0zrdu] (score 1, diepte 0) I have the same shoes and those are good shoes... I've been wearing them for a couple years.  It does take your feet getting used to standing all day 10 hours when you first get hired because you are doing movements and using feet muscles and actually all body muscles that you haven't used..  Hopefully you got your shoes half size up and wide because being on your feet that long your feet will swell and if you have your regular size shoe you're swollen foot will rub in the toe and sides and so getting bigger and wider gives more room and also more room for it the compression socks.  You also get free insoles protalus from Zappos.  I had got my free shoe credit this year but wasn't wearing them because my feet were fine in my old shoes and didn't want to break in new shoes but then the back of my old shoes ripped so I had to wear the new shoes and it took a month to break them in so keep that in mind.  I wear the iramy ankle compression socks that someone on here recommended and I really like those.  If you have a certain tender spot like say the only big toe or outer edge of your foot you can put something called moleskin which is just like a fabric Band-Aid  that you cut to fit but it's super soft.  Dollar tree sells it.  For me every once in awhile I get pain on the outer middle edge of my foot.  They sell a band but I would say looks like an armband but you just put it on top of your sock and you can't feel it in your shoe but it just protects the side of your foot from rubbing.  There's a cuboid bone there but sometimes gets irritated so I might wear that for a week till it settles down.  Make sure your feet are not dry.  I keep a jar of coconut oil in the bathroom just for my feet.  Ibuprofen is a must.
[19rzh3iofhmxu] (score 1, diepte 0) You may have to try a different pair of shoes. 

The most comfortable pairs I have found over the last 3 years are pumas or airwalk.   But that’s my personal preference.
[19rzilbfzrn8g] (score 1, diepte 0) Personally I wear compression socks and elevate my feet after work
[19rzjhtubs5eq] (score 1, diepte 0) I wear compression socks and I just recently got stepprs insoles and they work great but they take awhile to get delivered, so if you’re looking for something more affordable and will come fast these ones are sworn by too [https://a.co/d/0fwNyJGl](https://a.co/d/0fwNyJGl)
[19rznbsluiuld] (score 1, diepte 0) Safety has insoles for free, just ask them.
[19rzz5h53f811] (score 1, diepte 0) I work for a fc, so this might be different at your location, but do y'all have safety or a wellness center on site?
[19s10caa4htuq] (score 1, diepte 1 OP) We don’t even have hr on site lol
[19s1r40rtt2zk] (score 1, diepte 2) Welp, nvm lol. We have safety at our and they tend to stock us on free insoles. Too bad yalls got the AI treatment.
[19s1rqwujdg0x] (score 1, diepte 3 OP) Yeah it sucks. Tbh we don’t really have hr or a medical team or anything like that cause I think our warehouse is grocery and small (compared to other Amazon warehouses I imagine). We just have workers and higher ranking workers lol
[19rzc6q0nndy8] (score 0, diepte 0) Keen shoes
[19rzdcn3tj5uo] (score 0, diepte 0) my feet hurt in any shoe pete. Just nothing fits my feet,
[19rzej9rthen5] (score 0, diepte 1) Make sure you get a half size bigger than your street shoes. Your feet will swell throughout the day.
[19rzf2vfj35gk] (score 0, diepte 2) Even 14 wides cramp my toes joe
[19rzfmp4gonkz] (score 0, diepte 0) Foot transplant
[19rzjnh8omrmo] (score 0, diepte 0) Quit

