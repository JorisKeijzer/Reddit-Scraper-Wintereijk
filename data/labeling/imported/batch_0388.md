# Label-batch batch_0388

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
Schrijf het resultaat naar `batch_0388.labels.json` in dezelfde map, als JSON-lijst:
`[{"post_id": "...", "label": {...ThreadLabel...}}, ...]`, één item per thread
(1 threads: 837c1o).
Importeer daarna met: `python -m vocscraper import-labels`

=== THREAD 837c1o ===
SUBREDDIT: r/ehlersdanlos
DATUM: 2018-03-09  SCORE: 16  REACTIES: 32
TITEL: Do your ankles roll out easy? What have you done to help with it? Good shoes or insoles? Braces?
POST (source_id=post):
I notice when walking, my ankles roll out. I twist my ankle fairly easy, and I can only buy hiking shoes or Birkenstocks for the high arches. Exercise has helped, but it's not 100% the cure. I also believe it creates a lot of my knee pain. 

Just so tired of living with pain.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[dvfmtzw] (score 12, diepte 0) This will sound weird but try running shoes. I went to the local new balance outlet looking for new shoes. One of the sales people came over. he said take off one of my shoes. he looked at where it wore out and suggested i try running shoes. Even though I don't run. When I wear them i get so much less pain. The problem is that running shoes arent good in the rain and snow.
[dvfnjvo] (score 7, diepte 0) Go to a podiatrist for sure. Get some firm inserts that are properly made just for you (preferably not out of a random box) running shoes are great ,ones that have firm sides because you need the support. It absolutely killed my knees for about a month till my body got used to the adjustment but it does help a bit and I know some people who swear by it. It’s not 100% for me and I still roll my ankle a lot compared to perhaps what’s normal.
[dvgjmi9] (score 6, diepte 0) Boots.  After boot camp (US Navy) I found that anytime I tried running in sneakers or running shoes I would twist my ankle.  Started wearing boots everywhere and don't have a problem with it as much.
[dvfo7u0] (score 5, diepte 0) Yeah, mine roll very easily. I do lots of balance and strengthening exercises, and I use barefoot / minimal toes with toe spreaders. In situations with uneven ground, I wear boots that support the ankle.
[dvfq81x] (score 3, diepte 1 OP) I never even thought to look at running. Like you, I don't run. But they probably add additional support for the pounding on the pavement. I can't buy 99% of shoes in an average shoe store. I am in the process of getting a podiatrist referral. Do they give extra ankle support.
[dvftez2] (score 3, diepte 2) They do not but i have noticed less ankle problems. My problem is that i tend to walk on my toes and running shoes give more support for that. I tried new balances walking shoes which help your ankles but they hurt my feet.
[dvfx1yf] (score 3, diepte 2) New balance or Asics for runners but I highly recommend you look at a light hiking boot. I wear the merrell siren sport q 2 mid. It's wonderful! Arch support, ankle support, and they last forever. 

Also, if you can do them, ballet foot exercises made a huge difference in my ankles
[dvfs1fh] (score 3, diepte 1 OP) I know the struggle. I hate shoe shopping with a passion. The workers hate it, since I need to try 10+ shoes and sizes. And then I can't buy anything since nothing works. It's frustrating.
[dvgn8f6] (score 3, diepte 1) Same. I wear work boots exclusively now, and I rarely roll my ankles.
[dvfp05r] (score 2, diepte 1) I second this, they are the only shoes I don't skim the edge of the heel off with in a few months (or as little as a month if worn regularly). When I try to wear other sneakers my feet hurt so bad, I can't walk or stand half as much.

High top sneakers or lace up boots will help stabilize your ankle and diversify your sneaker collection, but stick with running shoes if you'll be on your feet for long or consider adding an insole with arch support.
[dvg0ced] (score 2, diepte 3 OP) The Merrells Moab are what I wear daily. I love them, but they won't allow them at my job since they aren't "office appropriate". Still not perfect, but closest thing to living without the least pain. 

I will look into ballet foot exercises, too. THANK YOU!!!
[dvg0iim] (score 2, diepte 4) I wonder if something like the north face Ballard would qualify. They look a little dressier but they come above the ankle.
[dvg1sl1] (score 2, diepte 3) All of this. I have North Face running shoes and have gone from semi-stiff braces almost every day to only having to use them if I'm doing something pretty serious. Also love the ballet exercises. A simple barre routine will isolate feet, ankles and hips and it's designed to be done while you're holding onto something for support. They're meant to be done slowly so you concentrate on specific movements. Very good recommendations all the way around.
[dvg1w0q] (score 2, diepte 4) Honestly Barre classes made almost as much improvement as physio.
[dvhxw23] (score 2, diepte 2) Some of them do have ankle support, but you have to look for them. Look for ones that have a higher that normal ankle area. They will have a dip on each side where your ankle bone goes. It's not perfect support, but it's definitely better than your average tennis shoe.

I also suggest going to an actual running store if you can find one. The one near me did a walking assessment, noticed that I roll to the outside of my foot (due to weak ankles), and suggested a pair where the insole is slightly higher towards the outside of my foot. It counteracts that urge to roll my gait outwards. It took me a while to get used to it, but it really helped with the knee pain I was having any time I walked or ran too much.
[dvgni1y] (score 2, diepte 2) I have knee pain and both knees have been injured multiple times, but the barefoot shoes help all my pain!
[dvfq785] (score 2, diepte 0) I’ve been struggling with ankles that roll in (extremely flat feet) my whole life. I went to a podiatrist and the bones in my ankle joint had rearranged because of it. 

I see everyone is recommending running shoes but I’m going to get a little more specific. Go to an orthotic shoe specialty store if you can find one (they usually have some shoe wizards), and try on Brooks. They look like running shoes but they’re built like orthotics. Mine have a flare on the inside that makes it harder to roll over and it’s been a game changer. They probably have some shoes built for your issue. 

In terms of inserts, I use blue superfeet. You can buy at REI, I was fitted for them by a shoe wizard at my local store. They’re the best arch supports I can find commercially. The arch is a hard plastic piece and you cut the foam toe to fit your shoe. 

I still have quite a bit of pain because of it, and I can’t walk more than a mile or two without worrying about my knees hyperextending/locking and causing a fall. I’ve taken to staring at the ground while I’m walking to minimize fall risk from my ankles.
[dvgcnql] (score 2, diepte 2) I wear the Ariel. Also FYI for brooks newbies a reminder that they come out with new models every year like cars so make sure you try before you buy
[dvft815] (score 2, diepte 0) Mine roll easily if I'm not paying attention, and I've recently started to realize that it explains something in how I walk.  Ever since I was a child I tried to walk very lightly, making as little sound as possible.  Doing this requires walking very deliberately, with care for how each foot is placed.  I tend to set my weight on the balls of my feet first instead of my heels.  When I walk around the house barefoot I don't even put my heels down while walking.  This probably only helps within a certain range of instability.  If I were less stable then the added strain of keeping my weight off of my heels would probably be more of an issue.
[dvg5cit] (score 2, diepte 0) I got orthotics because my feet are really flat and make my ankles suuuper floppy. I had to get custom ones though since my feet have asymetrical arches. They have helped quite a bit. I tried some ones from CVS before getting the custom ones and they even helped a little. I would try some off-the-shelf ones first if you’re thinking about orthotics/inserts.
[dvghvd3] (score 2, diepte 0) I got prolotherapy for my rolling ankles. It works. It’s difficult to find a good doctor. You need someone who will inject all the stabilizing ligaments around your ankle.
[dvghy2f] (score 2, diepte 0) me too. I found my orthotics from my podiatrist help somewhat but still my ankles randomly twist. 

I always wear shoes I can lace.It gives me a feeling of support. A comfy ankle boot with good grips help me.
The only mention from my previous podiatrist was a brand called Ecco. I found them online but did not like the style of them. So trainers,converse and boots are all the options I have as a woman.

For the pain podiatrist recommended me to do some achillies heel stretches as my calfs get stiff. If you have a physiotherapist they can give you regular foot exercises that can help.

also just got told to try rolling a tennis ball under the parts of my feet that hurt. For a more sturdy feel a rubber laundry ball with the spikes on help. Its cheap and oddly works like a massage.
[dvgk0lo] (score 2, diepte 0) Ha. My ankles sometimes buckle out from under me without warning. That's fun. I have really high arches and plantars fasciitis so so store bought insoles don't really do it for me and I don't have the money for professional ones. I do best with flat shoes (converse) for every day wear because it doesn't bother my heels. When I'm going long distances I like hiking boots that go up around your ankles to provide extra support.
[dvkq6qj] (score 2, diepte 0) Both my ankles roll and sprain constantly, and I ended up needing surgery on one of them, and even wearing braces I've sprained it several times since. I ended up investing in a couple pairs of Doc Martin's- a plain one for work and one "fun" one. They are a little on the heavy side, but they can accommodate a soft brace or even hold my ankles pretty stable without it, as long as I'm not doing anything too crazy. My work pair probably saved me from another bad sprain yesterday when I tripped on a floor mat. Would recommend.
[dvfqfi4] (score 1, diepte 1 OP) I will have to wait to see a podiatrist. I did go and get personal insole made, cost $130. Though now I am thinking they aren't helping the ankles. They do help the arches. I will look into running shoes, too. Other than hiking shoes and Birkenstocks, I can't wear anything.
[dvfqins] (score 1, diepte 1 OP) Do you have knee pain, and do the barefoot shoes help ease that if you have knee pain due to weak ankles?
[dvgcl6q] (score 1, diepte 1) I second Brooks. Brooks adrenaline are great for stability.
[dvfqywc] (score 1, diepte 0) Ugh they're SO bad but I haven't found a way to deal with it. Also ANY shoes I wear don't fit properly and also take off my skin SUPER easily.
[dvgblji] (score 1, diepte 0) I'd suggest going to a podiatrist and getting [AFOs](https://en.m.wikipedia.org/wiki/Ankle-foot_orthosis) if you need them.
[dvgblpo] (score 1, diepte 1) Non-Mobile link: https://en.wikipedia.org/wiki/Ankle-foot_orthosis
***
^HelperBot ^v1.1 ^/r/HelperBot_ ^I ^am ^a ^bot. ^Please ^message ^/u/swim1929 ^with ^any ^feedback ^and/or ^hate. ^Counter: ^157901
[dvh5wyx] (score 1, diepte 2) Same here. Got some Boots from the USAF that support my ankles very nicely. I wear them instead of shoes any time I'm going to be walking a lot.
[dvglrg4] (score 1, diepte 0) I actually use Crocs (kinds that don't look stupid like [these](https://www.amazon.com/gp/product/B072LPTBBC/)) since I work on my feet all day, and they are *amazing*. I was told I have high arches in 7th grade after constantly rolling my ankles during basketball. I tried everything from expensive running shoes to boots with insoles, and nothing has worked as well as the official brand-name crocs. (the cheap walmart knockoffs are total shit, not worth paying a dollar for)

They're just so squishy that they mold into my arches and make it feel like I'm walking like a "normal" person again. Plus if they ever get dirty, you can literally just wash them out and dry with a paper towel in 30 seconds. :)

