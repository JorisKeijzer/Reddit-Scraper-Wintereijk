# Label-batch batch_0382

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
Schrijf het resultaat naar `batch_0382.labels.json` in dezelfde map, als JSON-lijst:
`[{"post_id": "...", "label": {...ThreadLabel...}}, ...]`, één item per thread
(1 threads: 18a2i37).
Importeer daarna met: `python -m vocscraper import-labels`

=== THREAD 18a2i37 ===
SUBREDDIT: r/KitchenConfidential
DATUM: 2023-12-03  SCORE: 19  REACTIES: 32
TITEL: Keep Non Slip Shoes Clean?
POST (source_id=post):
I recently ordered a pair of non slips from Shoes For Crews, they are great for non slip but hurt my feet so I have to return them (shout out to their customer service, they take returns even after wearing if you aren’t satisfied).

Anyway in the few days I wore them the soles got so dirty and filled with grease / food…they come with a little tool to clean out the soles but it’s so much work keeping them clean every day. How does everyone keep their non slip soles clean? Or are there any non slips out there that don’t have that type of sole?

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[kbv37hl] (score 42, diepte 0) I honestly just use a sprayer or hose connected to some hot water.  It seems to do the trick
[kbvnrcx] (score 15, diepte 1) DO NOT
[kbvg4w8] (score 13, diepte 0) Keep the floor cleaner
[kbvx7vr] (score 13, diepte 0) If they are really caked up with grease, let them dry overnight and then slap them together like you would for muddy shoes. The debris is gross and you have to slap them pretty hard but I have found this to be easier than scrubbing/hosing
[kbv60sa] (score 10, diepte 0) Hot soapy water from the mop sink hose.
[kbv97sc] (score 6, diepte 0) Run them through the dish machine with the silverware.
[kbwzoob] (score 5, diepte 1) Throw the broccoli in too so you can wash everything at once to save water
[kbw333k] (score 4, diepte 1) That's what I do. Works like a charm!
[kbvk4yv] (score 3, diepte 0) I gotta say, I saw SNIBBS on IG and made an impulse buy... best shoes I've ever owned. Bought them for 3 of my guys. We all love them.

Highly recommend
[kbz4ubu] (score 2, diepte 2) It is a great feeling.  I do it multiple times a day. I HATE the feeling of squished food under my foot
[kbvdp3d] (score 2, diepte 0) my go too was a flathead screwdriver cause i didn’t like getting the insides wet with the sprayer.
[kbvfmjg] (score 2, diepte 0) Spray at work and have an outdoor brush shoe cleaner at home that i run my shoes through before i step in.
[kbvowpc] (score 2, diepte 1 OP) I like the look of the leather ones, thanks! I wear orthotics and can’t do clogs so have a hard time finding good work shoes.
[kbvmp2y] (score 2, diepte 0) https://www.misefootwear.com
[kbyzv7q] (score 2, diepte 2) That's actually smart af, my dogs love to lick my work shoes so I have to hide them anyways.
[kbwa8l6] (score 2, diepte 0) The pressure sprayer from the dish pit works wonders.

 FWIW, shoes for crews' sole design will still be nonslip even if you don't clean them out
[kbwb465] (score 2, diepte 0) SFC are terrible shoes. I’ve had several and they’ve always wrekt my feet and legs.
[kby5nsp] (score 2, diepte 1 OP) I’m scared to say this but am I the only person here that’s too lazy to pick gunk out of / scrub my shoes every day. In my defence I have adhd and it’s just a task I cannot see myself keeping up with lol.
[kbxelc9] (score 1, diepte 1) This is the way.
[kbylev3] (score 1, diepte 1) It’s so satisfying to wash them this way. I do it at the end of every shift.
[kby5f7r] (score 1, diepte 1 OP) Brilliant
[kbyhigk] (score 1, diepte 1) Seriously.  Just sweep.
[kbx1a6v] (score 1, diepte 1) Do those have a steel toecap?

They look great but law in France is a bit tedious about what you're allowed to wear in a kitchen
[kbw9dax] (score 1, diepte 1) This. I usually leave them in the garage.
[kby5dbc] (score 1, diepte 1 OP) Yeah I put my orthotics in them so figured they’d be comfortable enough but damn…I was so sore by the end of the day. Partly my fault because I ordered a pair more for looks than comfort.
[kbwql3x] (score 1, diepte 0) I would take my shoes into the shower with me after work along with a toothpick to scrape put the gunk
[kbyhpeg] (score 1, diepte 2) It depends on the day, i have a general dislike of vermins, so the idea of rats or cockroaches being attracted to the shoes keeps me doing it fairly regularly
[kbwuqst] (score 1, diepte 0) I usually spray mine in the mop closet
[kbxg6g2] (score 1, diepte 0) Kabob Skewer
[kbxll1z] (score 1, diepte 0) I hose my crocs in my backyard. But if you don't have a hose at home, the hose in your mop sink will do.
[kbzzs6o] (score 1, diepte 0) Spray with hose/ hot water and run through the dish washer 🤣 lmao

