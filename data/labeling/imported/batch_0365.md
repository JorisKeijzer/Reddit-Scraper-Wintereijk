# Label-batch batch_0365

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
Schrijf het resultaat naar `batch_0365.labels.json` in dezelfde map, als JSON-lijst:
`[{"post_id": "...", "label": {...ThreadLabel...}}, ...]`, één item per thread
(6 threads: 1iqanlb, 1l4nqh1, 93swlo, 1nnyte9, 1ql6v5t, 10p0m6u).
Importeer daarna met: `python -m vocscraper import-labels`

=== THREAD 1iqanlb ===
SUBREDDIT: r/ehlersdanlos
DATUM: 2025-02-15  SCORE: 11  REACTIES: 34
TITEL: *INTENSE* foot and leg pain from standing all day, shoe suggestions for EDS?!
POST (source_id=post):
I can't function at all like this, I've been in tears due to the pain.    
  
I got a job standing on my feet all day and the foot and leg pain I'm experiencing due to EDS near the end of the day is intense, and absolutely ***crippling*** when I get home, even on my days off the pain lingers.

I've tried a couple shoe brands, new balance and brooks, both leave me crippled and unable to function.  I've seen a few people at my work wearing crocs, I'm considering them.

I have wide feet due to the lifelong EDS and my feet are slightly flat, but I've noticed arch support actually just hurts, historically.  I'm not sure what to do, and I'm taking all suggestions.

I can't live like this, please help!  I have no energy from all the pain and my life is falling apart due to this.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[mcza41c] (score 16, diepte 0) i'd recommend finding a new job...if i were in your shoes i'd be in a corner crying. 

fwiw, the \*perfect\* orthotics makes a difference. and i mean, perfect, with an EDS specialist podiatrist.

sending lots of healing vibes your way.
[mcywzcf] (score 12, diepte 0) Merrell trail running shoes, and proper insoles from a podiatrist.  
Cannot stress the insoles enough.
[mcykhoy] (score 11, diepte 0) Does your job require you to be on your feet to do it, or is the fact that you're standing just a power move on the part of management?  If you're working a cash register all day, for instance, the only reason you're standing is because your management thinks you don't deserve to sit.

You can get a seat as a reasonable medical accommodation for a lot of roles.
[mczismt] (score 9, diepte 0) I would also recommend trying compression stockings. I wear those and knee braces on both my knees for my job where I am on my feet all day and they have helped a lot. The proper insoles can make a huge difference. I use Columbia Montrail insoles because that is what my physical therapist recommended and they have been great.
[md0h5bu] (score 5, diepte 1) There are often some great creative solutions too. My very first job as a teen was washing dishes in a summer camp cafeteria, and that was when I was first starting to get hit hard with POTS and EDS symptoms. What I did, was find a stool that was in the corner, and put it at my station and sit most of the time. Obviously there were times I had to stand, but it helped a lot to be able to take breaks and do what I needed to sitting. It was a simple change and it didn't affect my work or anyone around me, but my legs thanked me.
[mcz154w] (score 5, diepte 0) Have you tried Hoka? Some of their shoes did not me help a ton, but currently I’m wearing the Gaviota 5 and it’s been one of the only shoes I can wear for hours. It uses an H-frame support which is supposed to help keep your knees properly aligned (their other stability shoes use a J-frame, this one feels very different to me.)

Only downside is they are very expensive, and after 3-4 months, I already feel the support fading and feel like I will need to replace them soon. But I’m hard on all my shoes, so it’s probably more to do with how I walk.
[md0gf1c] (score 3, diepte 0) I like Crocs. But I have some different struggles. I need footwear that doesn't have a higher heel as it causes knee pain, and I have wide feet, so Crocs allows my feet to breathe and not feel squished. 

I've found other than Crocs, a lot more "minimalist" footwear helps. I'm one of those weird ones with the shoes with separate toes, but other brands that look more normal but don't have arch support (or only minimal support) and are flat work well for me. A few brands that may be worth checking out are Altra, Xero, and Lems. I know REI in the USA carries Altra and Xero. Xero is not very cushioned, so I sometimes wear mine with extra insoles.

I also want to give an extra shout out to compression socks. I usually wear open to ones, but just to have the arch and ankle support of something tight has gone a long way in allowing me to do things that I really struggled with before I found them. I have a pair of black closed toe ones that I wear for concerts or if I have to do something with music on stage, some I wear to the gym, and a number of other pairs that have various levels of compression or different fits. Some are too thick to wear properly in socks, but they work great in Crocs. Although so far, Doc Miller is my favourite brand for ones that keep me cooler and still fit in socks. I will note that the arch support of a compression sock is not at all the same as arch support in a shoe or insole, so maybe you're like me and that's the type of support you need as well. I find it much more comfortable.

Another thing that has helped me was foot strengthening exercises. I've done a variety of them, but there are some resources online that are easy to find. I think I watched Barefoot Strength on YouTube, as well as Knees Over Toes.
[mcysmvw] (score 2, diepte 0) I have had two rounds of radiation treatment (the cancer treatment but at very low dose) and it has helped. Like you, mine has been debilitating for years. I also had some luck with shock wave therapy. Am I cured, no but I’m not in excruciating pain. Good luck. 🍀
[md3x90p] (score 2, diepte 1) I have these too, the Merrell trail shoes, they are fantastic
[mdurq4u] (score 2, diepte 1 OP) Sorry for the late reply, but I listened to the advice here and got an appointment with a podiatrist, thanks so much for the suggestion!
[md2zq2k] (score 2, diepte 1) They def do lose their support after a few months of wear.  I put about 5 miles a day on my shoes for work and Hokas lose their support and the heel fabric wears away.
[mcz5qyv] (score 2, diepte 0) I use Kizik sneakers. My eds specialist recommended pedag inserts so I've ordered some for my work shoes
[md3j7rs] (score 2, diepte 1) I agree with you! I’ve spent $$$ and I’ve spent less on shoes and ultimately orthotics made the difference. I’ve yet to find a brand I’d swear by, some I avoid and some I like, but orthotics are the game changer.
[md0vbv8] (score 2, diepte 0) Hey OP! I’m a barista and work destroyed me for the longest time … I wear Flux barefoot shoes now and my feet, legs, and hips are significantly better after an 8 hour shift on my feet. Seriously, these shoes are amazing. FLUX.
[md2cava] (score 2, diepte 0) I also can't do arch support! Seriously, I worked on my feet as a professional server/bartender for years. I try work shoes and Danskos and all that, and my feet never felt better than when i wore classic vans (which are non-slip). I just want to sock people in the face every time they're like "omg your shoes need support." Support has only ever royally fucked my news and my ankles.
[md2gnir] (score 2, diepte 0) I've got EDS and I work 12 hour shifts. I found I had no luck with many brands.. The one brand I actually feel gives me the best support and does not kill my legs/feet (still does every now and again. I also had bunion surgery at the ripe age of 16 so I do still have limits) are ON. I also have wider feet, and these actually have lots of room! 

If you'd like a suggestion, I bought the Cloudmonster 2. Best shoe for me personally. Granted, they are quite pricey... 230$ CAD for me... but I used to rotate through shoes almost every 3 months. I've been able to make these last just about a year and I might have to buy a second pair soon.
[md2zh9r] (score 2, diepte 0) I’m on my feet all day too.  I’m ok if I keep going but as soon as I stop - everything cramps up & hurts.
Insoles are key for whatever shoe you choose.  I prefer trail runners vs road running shoes.  Runners have a bit of a bounce to them that makes me more prone to hyperextend my ankles.

Superfeet - Green insoles
Power step - Blue

Those are the 2 I’ve been professionally recommended that are over the counter.  Custom ones are too much for me.  These definitely help.  I just move them from shoe to shoe.  Powerstep is my fav from the 2.
[mcyjlgn] (score 1, diepte 0) The OP flaired their post as "Questions". Please keep any and all comments to **personal experiences only**. If any factual information or advice is provided, please cite a **reputable website or study** linked within your post. No one in this sub is a *verified* medical professional, and as such, we do not allow medical advice to be given or asked for. For more information on this rule, [please visit this link](https://www.reddit.com/r/ehlersdanlos/wiki/index/rules/#wiki_r.2Fehlersdanlos_rules).

*I am a bot, and this action was performed automatically. Please [contact the moderators of this subreddit](/message/compose/?to=/r/ehlersdanlos) if you have any questions or concerns.*
[md4hkw1] (score 1, diepte 2) For me it’s the heel fabric and the arch area. I have collapsing arches so over time the arches of the shoes just collapse with my feet.
[mdurhec] (score 1, diepte 1 OP) I've got an appointment scheduled with a podiatrist, thanks so much for your suggestion!
[mczbdvw] (score 1, diepte 0) Merrell shoes are pretty good, so are Brooks runners. Huge fan of those. Hoka is pretty good as well.




Personally, my current go-tos are a pair of New Balance 9060. I'm a fan of the chunky look, not everyone will be, but appearance aside these things have some really good cushioning and I've found that the sole shape makes walking and standing a lot less painful as it sort of propels you forwards as you move. They're the only shoes I own that I can wear for hours on end without inserts.. and also the most comfortable for support, versus every other pair with inserts in them.


Would suggest searching something along the lines of 'good shoes for standing/long shifts/ankle support/etc' and browsing shoe communities on reddit that pop up. That's how I found out about the 9060s, people have plenty of reccomendations in those places.
[mdus1b8] (score 1, diepte 1 OP) Thanks so much for the suggestion, the compression stockings help a little bit, and I'm getting custom insoles from a podiatrist soon.  I love Reddit sometimes!
[mczltn8] (score 1, diepte 0) I was gifted a pair of brooks running shoes (I usually wear sauconys) and the support in those is soooo nice. 

I also second the compression socks! I wear knee highs at work (and sometimes at home) and they make such a difference in the pain and leg cramps.
[md09mtn] (score 1, diepte 0) See a podiatrist and get custom orthotics. Life-changing.
[md1rqoz] (score 1, diepte 1) seconding foot/toe/ankle strengthening exercises!
[md33xmc] (score 1, diepte 1) Also part of the barefoot/zero drop gang. Anything with lift causes more pain. Zero drop refers to the toes and heels being level with each other—most sneakers are raised in the back so the heel is lifted higher than the toes, usually in varying degree in millimeters. 

I wear a lot of Xero Shoes (anything that’s zero drop can take some getting used to because you have to forefoot strike instead of heel strike and it will start to wake up atrophied muscles in your feet and calves. The owner of xero shoes is very passionate about education and has a lot of info on their site about making the switch) but love Altras for long days on my feet for their cushioning. 

Altras have started making a transition shoe that has a little heel lift, while still getting the benefit of their wide toe box and cushioning.
[md348qq] (score 1, diepte 1) Haven’t heard of Flux but have been a Vivobarefoot/Xero Shoes wearer for years so I’ll have to check them out!
[md19cqj] (score 1, diepte 0) when i was a barista i wore compression socks and adidas ultra boost. it was still sore but not nearly as bad
[md1cv39] (score 1, diepte 0) Poppy Barley is my go to shoe brand, love the memory foam insoles. Hoka are great for athletic type shoes.

When I had horrible foot pain after long days working as a server my stepdad got me a Dr. Scholl’s massaging foot bath. That thing was a godsend, and I couldn’t wait to use it after each shift.

Tennis and golf balls are great for self foot massage. Just put the ball on the floor, put your foot on top of it, and roll the ball around in whatever way feels good / relieving. Stretching and / or massaging gastrocnemius and soleus (the calf muscles) is often another helpful tool for foot pain (they get tight and essentially pull on the bottom of the foot).

Custom orthotics from someone specializing in EDS will probably make the biggest difference tbh.

I’m sorry your feet are giving you trouble and I wish you relief!
[md1ehcv] (score 1, diepte 0) I work in retail and am on my feet all day… I recommend Hokas and orthotics, preferably the prescription ones made by a podiatrist but the Dr Scholls ones will at least help some.
[md1pof7] (score 1, diepte 0) Rather than recommend a shoe, I'd recommend seeing a podiatrist and having some custom orthotics made. I also recommend gel insoles, I find them much better than foam ones.
[md1qacz] (score 1, diepte 0) Lems
[md2uf1q] (score 1, diepte 0) I have the same problem- 10 minutes on my feet and the blood starts pooling and causes so much pain. The only things I’ve found that move the needle (and even then not a ton) are compression. I have abdominal compression from JellyBend, which makes the biggest difference. I also use two layers of compression on my legs- regular compression socks from Pacas and calf compression sleeves from OneCompress. I’m also getting evaluated for May-Thurner syndrome, which is compression of a vein in the abdomen that contributes to blood pooling in the feet. Not medical advice, just letting you know what I’m working on.
[md3cnxl] (score 1, diepte 0) Stability control shoes and insoles that have LOTS of cushion and also heel support, not just arch support, in addition to graduated compression socks, help a tiny bit.   I had to leave my last job because of the pain, and not looking forward to going back to it.

=== THREAD 1l4nqh1 ===
SUBREDDIT: r/Biohackers
DATUM: 2025-06-06  SCORE: 3  REACTIES: 34
TITEL: Crows feet/ wrinkle reduction?
POST (source_id=post):
What’s everyone’s hacks? I live in a high UV, dry country so this has become inevitable with lack of care when younger.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[mwaayix] (score 5, diepte 2) That’s the first and most important step. 

Now introduce hyaluronic acid, high-dose collagen, glycine, astaxanthin and try to not be in UV-lightning over 2.
[mwaaqco] (score 4, diepte 1 OP) Well that’s a given, they’re here. Lol.
[mwacklo] (score 4, diepte 0) Do you have a decent skincare routine that includes topical antioxidants and sun protecting moisturizer in the morning, and topical peptides and a retinoid in the evening?

Microneedling is worth looking into as well:

Setterfield, Lance (2017). *The Concise Guide to Dermal Needling. Third Medical Edition - Revised & Expanded*. Canada: Acacia Dermacare. ISBN 978-0-9920604-1-1. OCLC 1107453289.

Read before buying: https://drive.google.com/file/d/1gVD9BkRzyE-Axh59hxQtnpeRZEEqLuZ4/view
[mwagjf4] (score 4, diepte 0) Estradiol cream has made a difference for me! Doesnt erase them but theyre not as deep and i can go longer in between botox appointments.
[mwaaov3] (score 3, diepte 0) Accept them
[mwac4zb] (score 3, diepte 0) Tretinoin and other vitamin A derivatives can reverse (for lack of a better word) UV damage. It'll take some time but you'll see results. Tretinoin at night to reverse damage and broad spectrum sunscreen during the day to prevent further damage will go a long way. 

For something more instant you can use Botox or other neuromodulators. It's not good for fine lines but for dynamic wrinkles (which crows feet are) it can't be beaten.
[mwaf5wc] (score 3, diepte 0) Make sure to apply sunscreen and moisturizer.
[mwap1ch] (score 3, diepte 0) Red light.  Penn Smith has good YouTube videos on this.
[mwbmptk] (score 3, diepte 0) Lift your brows with Botox to lesson the look of crows feet.
[mwbpocm] (score 2, diepte 1) Estradiol cream pulled up a festoon under one eye and it’s almost unnoticeable (to me). This stuff works better than any of the many expensive products I’ve tried—far and away.
[mwb1rt0] (score 2, diepte 0) Sunscreen - must. I also like to use moisturizing face mask or cream.
[mwbmkz0] (score 2, diepte 0) this is what botox is for
[mwcbqyo] (score 2, diepte 5) Thank you
[mwaaf9r] (score 1, diepte 0) Thanks for posting in /r/Biohackers! This post is automatically generated for all posts. Remember to upvote this post if you think it is relevant and suitable content for this sub and to downvote if it is not. Only report posts if they violate community guidelines - Let's democratize our moderation. If a post or comment was valuable to you then please reply with !thanks show them your support!
If you would like to get involved in project groups and upcoming opportunities, fill out our onboarding form here: https://uo5nnx2m4l0.typeform.com/to/cA1KinKJ Let's democratize our moderation. You can join our forums here: https://biohacking.forum/invites/1wQPgxwHkw, our Mastodon server here: https://science.social and our Discord server here: https://discord.gg/BHsTzUSb3S
~ Josh Universe

*I am a bot, and this action was performed automatically. Please [contact the moderators of this subreddit](/message/compose/?to=/r/Biohackers) if you have any questions or concerns.*
[mwafp1y] (score 1, diepte 1 OP) Thanks very much!
[mwafp5z] (score 1, diepte 2) You have awarded 1 point to ThreeQueensReading.

---

^(I am a bot - please contact the mods with any questions)
[mwafwee] (score 1, diepte 1 OP) Wow thanks!
[mwbrpiq] (score 1, diepte 2) Awesome!! Its crazy how much estrogen affects us!
[mwcj7vq] (score 1, diepte 2) are you using it on your face?
[mwb011a] (score 1, diepte 0) [https://superthom.com/knowledge/skincare/](https://superthom.com/knowledge/skincare/)
[mwbeb72] (score 1, diepte 0) In addition to all the sun care advice, snap 8 is worth considering
[mwbmkk8] (score 1, diepte 0) **Plump up the skin and collagen:**

\- oral hyaluronic acid

\- Apply a hydrating serum (like hyaluronic acid) right after getting out of the shower or washing your face, when your face is still wet. Then apply your moisturizer to lock in that hydration. After that dries down, finish with a light layer of vaseline.

\- Consider tretinoin or a gentler retinol alternative to increase cell turnover. Although be careful not to apply it under your eyes or if you do and you see your eyes looking even worse, stop applying it there. Tret under my eyes made it look crepey. Kind of freaked me out, but once I stopped after a couple weeks, my skin look taut again.

\- microneedling, lasers, chemical peels. All stimulate collagen. Although, I personally think tretinoin is good enough.

**Reduce mechanical movement of the muscles:**

\- Neuromodulators like botox. Even if you don't continue it, getting yourself out of the habit of using those muscles will help long term.

\- hat/sunglasses to reduce squinting and UV damage

\- make sure your glasses prescription is up to date so you don't squint to see anything
[mwbupzd] (score 1, diepte 0) Liquid biotin, twice a day.
[mwc2l6m] (score 1, diepte 0) Copper peptides work awesomely for me, adequate hydration too
[mwc48th] (score 1, diepte 0) Hgh secretagogue peptides increase collagen by a decent amount and get rid of wrinkles. They also improve quality of life, energy, sleep etc. Cjc-1295 no DAC and Ipamorelin are a go to. Had good results off of sermorelin too.
[mwc57o7] (score 1, diepte 1) What’s the name?
[mwc7ifk] (score 1, diepte 2) Cjc-1295 in combination with Ipamorelin. One is a GHRP and the other is a GHRH and they work synergistically and should increase Growth Hormone release without causing dysregulation as Growth Hormone by itself can cause. Check out some articles there's a lot. It had a massive impact on my skin and wrinkles after about a month.
[mwcb8kp] (score 1, diepte 3) Are these suppléments you can buy online ?
[mwcbmpv] (score 1, diepte 4) Yes but they require subcutaneous injection. You can order them at 10 times the cost online in North America or you can order them bulk from China or you can find a clinic that deals in peptides in your city or online through online consultation. Anyone over 30 would benefit from hgh secretagogues as natural levels of hgh decline every year after that point. Look up some articles on the benefits.
[mwcbr9p] (score 1, diepte 6) You have awarded 1 point to BlasphemousColors.

---

^(I am a bot - please contact the mods with any questions)
[mwd5jxc] (score 1, diepte 0) Hydration, sunscreen, retinol, Botox, and vitamin C in that order
[mwafwlb] (score 0, diepte 2) You have awarded 1 point to Helangaar.

---

^(I am a bot - please contact the mods with any questions)

=== THREAD 93swlo ===
SUBREDDIT: r/thenetherlands
DATUM: 2018-08-01  SCORE: 19  REACTIES: 34
TITEL: Als niet student/werknemer toch toegang tot wetenschappelijke database universiteit(en)?
POST (source_id=post):
Hey allen,

Als afgestudeerde heb ik geen toegang meer tot de universitaire databases voor (wetenschappelijke) literatuur. Een gemis die ik graag weer wil vervullen. Weet iemand van jullie of hier een oplossing voor is buiten Open Access om?

Ik lees bv. dat de UvA toegang geeft tot haar publiekpc's, maar het is mij onduidelijk of ik hier ook wetenschappelijke databases mee kan raadplegen.

Dank!

Edit: Jullie waar heerlijk behulpzaam! Dank voor alles ik heb genoeg om mee uit de voeten te kunnen!

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[e3fswi0] (score 44, diepte 0) De russisch gehoste site sci-hub doet zijn best om zonder paywall artikelen te hosten. Dit is uiteraard wel illegaal.
[e3fqdt5] (score 24, diepte 0) Ik denk dat je het beste kunt inzetten op je status als alumnus. Veel universiteiten bieden dan alsnog allerlei faciliteiten aan, al is het minder makkelijk en minder omvangrijk dan voor huidige studenten.
[e3glfim] (score 9, diepte 2) Je kan gewoon lid worden van een ub, ook als niet-alumnus. Kost een paar tientjes per jaar.
[e3fs9qg] (score 8, diepte 0) In mijn ervaring kan je altijd vanuit de bieb zelf op de pc's daar alle databasen gebruiken. Soms heb je dan een abonnement nodig, maar dat is dan vaak makkelijk en goedkoop als alumnus.

Online toegang thuis is in mijn ervaring echter alleen voor studenten en medewerkers.
[e3fuije] (score 7, diepte 1) Klopt. Heb ik onlangs aangevraagd en ik kon zo de universiteitsbieb binnen wandelen om in hun systeem allerlei papers op te vissen.
[e3fuui9] (score 6, diepte 0) Als het om niet al te veel artikelen gaat kun je altijd met de auteur contact op nemen. Die willen vaak hun artikel gratis doorsturen.
[e3gp5id] (score 5, diepte 2) Verschilt per universiteit en soms ook de tijd van het jaar. Hier in Nijmegen is het officieel ook toegankelijk voor niet-studenten en kan je gewoon een gastlogin krijgen of een lenerspas aanvragen. In Tilburg merkte ik echter dat er tijdens tentamenperiodes extra werd gecontroleerd bij de ingang of iedereen wel student was.
[e3ft7ek] (score 5, diepte 0) Je kunt Google Scholar proberen. Dat is natuurlijk niet hetzelfde als een database van een universiteit, maar je kan wel gerichter zoeken naar publicaties.

Als het je meer gaat om paywalls omzeilen mbv het abonnement van je universiteit, dan zou ik doen wat al gesuggereerd is: aanschrijven en vragen wat ze voor alumni kunnen betekenen op dat gebied.
[e3frj26] (score 3, diepte 0) Libgen.io?
[e3igivb] (score 3, diepte 1) Maar wel heel veel opties, ik kan bijna alle papers die ik wil daarop wel vinden.
[e3j0cb9] (score 3, diepte 1) Sci Hub is echt een fantastisch verschijnsel, en precies een antwoord op de vraag van OP
[e3g6v15] (score 2, diepte 1) Je komt veel universiteitsbibliotheken niet in zonder student- of werknemerspas.
[e3fvlfk] (score 2, diepte 0) [Library Genesis?](http://gen.lib.rus.ec/)
[e3gpf75] (score 2, diepte 0) Ik weet het niet 100% zeker, maar ik dacht ook als je gewoon het internet netwerk gebruikt van een uni, je ook toegang hebt tot (meer) artikelen, dus dan kan je gewoon met je eigen laptop zoeken. Misschien niet alles, omdat je dan daadwerkelijk moet zijn ingelogd met studenten- of een werknemersnummer in de library van je uni, maar ik zag soms als ik niet was aangemeld als student ik wel linkjes naar de artikelen bij bijvoorbeeld google scholar.
[e3gvwi2] (score 2, diepte 0) Je kan lid worden van een universiteitsbibliotheek en dan via hun pc's bij de databases en literatuur.
[e3hh4td] (score 1, diepte 2 OP) Kijk, dat zijn dingen die ik nu kan gebruiken! Ik ga informeren wat de mogelijkheden zijn. Thanks beiden!
[e3gyfhu] (score 1, diepte 2) De vrije universiteit kan je gewoon binnenlopen.
[e3i9yac] (score 1, diepte 1) En bovendien een schim vergeleken met waar ik met mijn uni-accountje allemaal bij kan
[e3hh82a] (score 1, diepte 1 OP) Ik probeerde idd al ResearchGate maar dat is wat lastiger zonder de e-mail van de uni. Maar een directe vorm van contact is natuurlijk ook een goede. Neem ik mee!
[e3g5r5t] (score 1, diepte 0) Dit is afhankelijk van je vakgebied en taalvoorkeur. Engelstalig - probeer Researchgate en of Mendeley, beide hebben veel ‘uploads’ van artikelen in PDF vorm, gebruik Google Scholar om specifiek werk te ontdekken.

Nieuwere artikelen zijn steeds vaker in Open Access ‘Universiteits Repositories’ te vinden, UvA heeft ongetwijfeld ook een. Je kunt Open Access doorzoeken via DOAJ bijv.

Tot slot is er Unpaywall, een (Chrome?) plugin die helpt met zoeken naar niet gepaywallde artikelen.

Hoop dat dit je redelijk op weg helpt!
[e3hhlw4] (score 1, diepte 1 OP) ResearchGate kwam ik gisteren niet in omdat ik geen instituut mail had maar ook niet verder gezocht. Toch maar eens doen, zeker met Mendely.

Open Access kijk ik vaak op maar vaak toch nét niet de artikelen van bv. Elsevier. Maar neem ik zeker mee!

> Tot slot is er Unpaywall, een (Chrome?) plugin die helpt met zoeken naar niet gepaywallde artikelen.

Dit is een mooie praktische. Maakt het zoeken ook wat efficienter. Thanks!
[e3gozf0] (score 1, diepte 0) Ik zou even een keer gaan kijken op die publiekspc's. In principe zijn ze gelimiteerd tot het doorzoeken van de UvA-catalogus, maar in mijn ervaring kun je er wel wat meer mee. Niet dat ik precies snap wat gaat en wat niet, maar als je zelf een keer een uurtje rondklikt, kijken hoe ver je komt, weet je meer.

Daarnaast kun je voor 35 euro per jaar lid worden van de alumnus-vereniging, en [dat geeft je meer mogelijkheden](http://uba.uva.nl/diensten/voor-alumni/bibliotheek-voor-alumni.html).

Verder kun je natuurlijk proberen de inlogcodes te krijgen van iemand die nog wel aan de UvA studeert. Het computersysteem van de UvA maakt het niks uit als iemand op twee computers tegelijk bezig is, dus dit werkt prima. Zit natuurlijk wel een tijdslimiet aan.
[e3hhdce] (score 1, diepte 1 OP) Ja dit zijn precies de opties waar ik goed gebruik van kan gaan maken. Dank voor de link & lidmaatschap. Denk dat ik daar al onwijs ver mee kom!
[e3hhf7o] (score 1, diepte 1 OP) Aah nice! Ga binnenkort gewoon maar weer eens binnenwandelen. Weer kort een gevoel van studeren :-).
[e3gs95v] (score 1, diepte 0) Dit is misschien wel mijn grootste gemis nadat ik van de uni af ben gegaan. Ik kan de databases best vaak nog goed gebruiken tijdens mijn werkzaamheden, maar ik kan er niet meer bij. En de kosten voor dingen als Legal Intelligence of Kluwer Navigator zijn niet gering. Mijn baas is daar niet heel happig op.
[e3hhhdw] (score 1, diepte 1 OP) Dat is exact mijn probleem ook. Kan er onwijs veel uithalen, niet alleen privé. Mischien maar lekker blijven drammen tot hij ja zegt?
[e3hhhtx] (score 1, diepte 1 OP) Nice, zoiets hoopte ik al! Thanks.
[e3hpjjf] (score 1, diepte 0) Studenten bevrienden/je studerende vrienden lastigvallen zodat ze het door kunnen sturen.
[e3i1fa2] (score 1, diepte 0) Ik heb behoorlijk goede access. Als je nog specifieke bronnen nodig hebt, stuur gerust een PM en dan mail ik ze naar je.
[e3l4u6z] (score 1, diepte 1 OP) Super man, thanks voor het aanbod. Ben nog aan het rondneuzen maar als ik er echt een wil hebben stuur ik je zeker een pm =)
[e3jdwdh] (score 1, diepte 0) Er is een website ([sci-hub.tw](https://sci-hub.tw)) waarbij je paywalls voorbij kan gaan. Gewoon de URL van het artikel in de search bar zetten en zoeken.
[e3l4tlt] (score 1, diepte 1 OP) Oe nice! Deze is goed, thanks!
[e3p6jqc] (score 1, diepte 0) Er is ook nog /r/scholar waar je kunt vragen om papers, meestal is er wel iemand met access die hem dan voor je post.

=== THREAD 1nnyte9 ===
SUBREDDIT: r/FragtMaenner
DATUM: 2025-09-22  SCORE: 0  REACTIES: 34
TITEL: Wie wichtig sind euch die Füße eurer Frau/Freundin?
POST (source_id=post):
Sind sie ein Standpunkt eurer Beziehung? Steht sie darauf?

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[nfo24pz] (score 19, diepte 0) Also wenn sie Füße hat ist das ein Vorteil. Bestenfalls funktionieren die auch. Ich will kein ableism betreiben aber ich geh gerne im Wald wandern und Wälder sind selten Rollstuhlgerecht. 
Gutefrage.net ist übrigens die Richtung da passen solche komischen Fragen besser hin↘️
[nfo2yds] (score 11, diepte 0) Würde sie nicht darauf stehen (können), wäre es offensichtlich kein Standpunkt.
[nfo4kle] (score 5, diepte 0) Schon ganz nützlich zum Bier holen  /s
[nfo3cpn] (score 3, diepte 3) Ja gut. Wenn ungepflegt, kann man jedes Körperteil als hässlich betiteln. Ich hab jetzt nichts gegen saubere gepflegte Füße oder Achseln, und würde die dann auch nicht als hässliche Körperteile bezeichnen.
[nfpwser] (score 3, diepte 0) Meine bessere Hälfte hat sehe wohlgeformte, zierliche und kleine Füße. Stets mit supersexy rotem Nagellack. Obendrein trägt sie, bei entsprechenden Außentemperaturen sehr gerne Feinstrumpfhosen. Von Fußmassagen und Streicheln wird sie durchaus geil und wenn ich ihr beim Sex and den Zehen lutsche geht sie durch die Decke.

Ich selbst habe einen Fetisch für Nylonfüße und feinbestrumpfte Beine. Insofern ergänzen wir uns dabei perfekt.
[nfo2omw] (score 2, diepte 2) Achseln.

Und damit meine ich, wenn man sich mit den Haaren Zöpfe flechten kann.
[nfo43m0] (score 2, diepte 4) Auch sauber finde ich diese Bereiche abstoßend. Ist einfach so in meinem Kopf. Ich seh' Füße oder Achseln und denke nur "Bäh".

Ist ja auch nur meine Ansicht, jeder mag und hasst irgendwas anderes. Meine erste Ex hat beim Anblick von Arschlöchern das Würgen gekriegt.

"Oh, ein Cent" beim gemeinsamen Duschen war witzig. Für mich.
[nfo5omw] (score 2, diepte 5) Ja ok spannend. Ich bin da der Ansicht, man leckt ja auch eh gegenseitig im Intimbereich rum oder tauscht anderweitig Körperflüssigkeiten aus, da ist ja alles andere dann auch egal. Aber ne Abneigung gegenüber bestimmten Körperregionen ist mir noch nicht begegnet. Aber man lernt nie aus.
[nfo5n2s] (score 2, diepte 0) Ist eigentlich ganz heiß sie kurz über die Beule zu streifen bevor man weiter auszieht oder? 😝
[nfo8bgx] (score 2, diepte 0) Mann mit Fußfetisch hier.
Mir sind die Füße schon wichtig aber nicht übermäßig.
Prinzipiell sollten sie von der Ästhetik her nicht unförmig sein müssen aber auch nicht perfekt sein. Generell gilt hier aber, wie wahrscheinlich bei allem "Schönheit liegt im Auge des Betrachters". 
Man kann viel mit Pflegeprodukten machen, also Haut weich halten, schuppige Haut entfernen, Pediküre, ....  .
[nfpf8a5] (score 2, diepte 0) Sehr wichtig!
Immerhin hab ich keine Lust, die Dame 24/7 überall hinzutragen.
[nfs04wh] (score 2, diepte 0) Füße sind dazu da das man gehen kann und nicht umfällt nicht mehr und nicht weniger. 

Ich stehe null auf Füße sie sind da und mehr auch nicht.
[nfo292z] (score 1, diepte 1) Jetzt bin ich neugierig. Was ist das hässlichste?
[nfo6exy] (score 1, diepte 6) Also leckst du auch die Ohren aus?
[nfo7qsf] (score 1, diepte 5) Ich hab kürzlich gelernt, dass das tatsächlich so eine Art fußphobie ist, genannt "Podophobie".
[nfo3o7s] (score 1, diepte 0) Da ich gerne tanze, sind mir die Füße sehr wichtig.
[nfo4b5h] (score 1, diepte 0) Hatte schon alles von 35 bis 41
[nfoiyja] (score 1, diepte 1 OP) Alter oder Schuhgröße?
[nfqmyr3] (score 1, diepte 2) Hatte schon alles von 35 bis 41. ich meinte die Schuhgröße, älter als 37 bin ich noch nie gekommen
[nfo7ixt] (score 1, diepte 1) Nicht nur das. 😏
[nfobjtm] (score 1, diepte 1) Bitte nicht nur kurz! :D unbedingt länger!
[nfo676e] (score 1, diepte 1) Dein Kommentar wurde entfernt, weil du **kein Benutzerflair** gesetzt hast.  
Bitte setze erst ein Flair und kommentiere dann erneut.

So richtest du deinen Nutzerflair ein:  
- Mobile (App): Im Subreddit oben auf das Menü (drei Punkte) klicken → „Nutzerflair ändern“.  
- Desktop: Rechts im Seitenmenü findest du die Option „Nutzerflair ändern“.  

Offizielle Hilfe: https://support.reddithelp.com/hc/de/articles/205242695-Wie-erhalte-ich-Nutzerflair

*I am a bot, and this action was performed automatically. Please [contact the moderators of this subreddit](/message/compose/?to=/r/FragtMaenner) if you have any questions or concerns.*
[nfo6b5b] (score 1, diepte 0) Maximum natürlich
[nfo9cne] (score 1, diepte 0) Null wichtig
[nfo9fbw] (score 1, diepte 0) Schon sehr wichtig. Die tragen sie ja durchs Leben.
[nfodbcd] (score 1, diepte 0) Ne meine geht immer auf den Hände.

Leute im Ernst, was sind das mittlerweile für bekloppte Fragen?
[nfos3bk] (score 1, diepte 0) Sie hat idealerweise genau zwei davon. Das ist das Ausmaß, mit dem mir ihre Füße wichtig sind.
[nfpnfir] (score 1, diepte 0) Mein bester Freund ist absoluter FF und seitdem achte ich mehr drauf und ich sehe auch mehr die Ästhetik aber das war’s auch
[nfpthqu] (score 1, diepte 0) Also mir sind sie sehr wichtig und ich würde auch meiner Frau/Freundin regelmäßig Geld für neue Pediküre geben.
[nfq430a] (score 1, diepte 0) Stehe auf gepflegte schöne Füße. Meine Freundin hat solche und genießt meine Zuneigung.
[nfq7z95] (score 1, diepte 0) Fußfetisch = Mega eklig und unverständlich.
Füße meiner Freundin sind mir egal
[nfq850y] (score 1, diepte 0) Ja sind wichtig. Ich darf sie eincremen oder massieren. Und bevor jetzt jemand was falsches denkt ich finde Füssen total unsexy.
[nfo1xz4] (score 0, diepte 0) Füße sind für mich das Zweithässlichste am menschlichen Körper.

![gif](giphy|1bYaHhGtueIqQ)

=== THREAD 1ql6v5t ===
SUBREDDIT: r/Mortons_neuroma
DATUM: 2026-01-23  SCORE: 1  REACTIES: 34
TITEL: Looking for some guidance - 15mm neuroma
POST (source_id=post):
Hi all,

I've had pins and needles in my right foot middle toe when running and finally got diagnosed with a neuroma. 

The nerve is 15mm which I gather is at the high end. 

Just got orthotics and they're not helping. 

Wondering if there's anyone out there that just went straight to surgery to remove the nerve? 

I feel like that's the end point so I don't see much point in faffing about with different orthotic set ups and steroid injections...and should probably just go straight to surgery/nerve removal. 

Any thoughts?? I think running's out for me until I fix this..

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[o1csv23] (score 4, diepte 0) Mine was also 15 mm, and after two Cortizone shots that did nothing I got the surgery. I am about two weeks post-op. 
If you can take a week off after the surgery to keep your foot up, I would say that so far the recovery has been relatively easy and pain-free. Discomfort and pain only came the first week when I would stand for too long, and I think that had a lot more to do with increased swelling.
[o1ca1ia] (score 2, diepte 1 OP) Thanks for making me feel better about it 😂
[o1fik0g] (score 2, diepte 1) I had surgery about 13 years ago and it was a nightmare. I had to take off over a month of work. I was in a cast and boot-could not get up stairs. Has surgery gotten that much better in the last 13 years? I just went to the podiatrist to get a corn cut out and he told me I have a smaller neuroma now on my left foot. I am really worried.
[o1c2alu] (score 1, diepte 0) That’s huge. My podiatrist said anything over 6 (I think) and they advise removal.
[o1c4i0s] (score 1, diepte 1 OP) I've heard it's big too! However, it's never caused real pain (except during a marathon), only ponds and needles and uncomfortableness
[o1l8onx] (score 1, diepte 2) My 15x15mm (MRI confirmed) is the same. Had the shot. Worked around 1.5 months. Now I have it starting again. And I can feel right foot is lagging a bit behind. So likely smaller now.
[o1c3ddw] (score 1, diepte 0) For real? 15? That is gigantic.
[o1ccgeo] (score 1, diepte 2) Gosh. I just had surgery for a 3 mm   in recovery now.
[o1cfv2d] (score 1, diepte 3 OP) Did you have a lot of pain at 3mm?
[o1ckzed] (score 1, diepte 4) Yes, years is pain. Managed with shoes as best I could but 5 years later it was too much.  Had decompression surgery 7 days ago.
[o1ckzxj] (score 1, diepte 4) Yes, years is pain. Managed with shoes as best I could but 5 years later it was too much.  Had decompression surgery 7 days ago.
[o1c9vkx] (score 1, diepte 0) Try a plasma shot
[o1ca7ko] (score 1, diepte 1 OP) Podiatrist hasn't brought that option up. Got any good information on it or research?? Interested
[o1cai72] (score 1, diepte 0) Got one about 4 weeks ago I had to wait to walk  but two weeks I was able to walk an extra 3/4 of a mile right now I can't walk cuz I hurt my sciatic nerve but definitely Google it it's not a bad option to try out kind of pricey though
[o1cal90] (score 1, diepte 1) Sorry I'm voice typing I didn't proofread but hope you can read all that
[o1cg118] (score 1, diepte 2 OP) Are you referencing the plasma shot or the surgery
[o1cg7vy] (score 1, diepte 3) Google the plasma shot. I'm trying to do anything but cutting that nerve. I don't want to lose feeling in my toes, but I don't have a huge one like you're saying you do. But definitely look into the plasma.
[o1cgvk6] (score 1, diepte 3) Let me start over. I got a plasma shot, and after two weeks, I was able to walk three-quarters of a mile more. I won't do the surgery because I don't want to lose feeling in my toe. So, I would definitely just look into the plasma shot online and then talk to your podiatrist or orthopedic surgeon, as I did. You may have to go that route.
[o1d81cl] (score 1, diepte 4) Hello friend.


How did you get diagnois?




Did you have an mri with contrast?




I had mri without contrast and it only showed non specific edema. Went to orthopedic doctor and surgeon no help at all. Missed diagnosed.




Then went to a Podiatrist and he just looked at report and popped my footcand said it was a nerouma.


I have pain in both feet and he could not pop the other foot.




Said it did not need to come out been in pain for over two years.


Did not have cortisone shots.




Then I went to another regenerative doctor who does plasma and shockwave therapy.


He scanned bottom of both feet and he said it was more likely nerouma.


One was 3mm by 3mm and in other foot it was 3and halt mm by 3 ans half mm.




I did read a study that a man got 6 rounds of plasma and it made a nerouma in his should decrease from very large to way smaller.




But as you know plasma injections are expensive insurance does not cover them 












Any feedback I could get would be great thanks for sharing.
[o1dr0q0] (score 1, diepte 1 OP) I hope it goes well!! Keep me updated with how it is!!
[o1ewds4] (score 1, diepte 2) I will, and thanks!
Everyday is better and better, I’m very hopeful that in about a month I’ll be able to start running again!
[o4gi7oi] (score 1, diepte 2) Coming back with an update: a month out to the day and it did not hurt when I walked barefoot this morning (I’ve been wearing cushioned clogs around the house). Still some swelling on the top of the foot around where the nerve was, but a definite improvement!
[o4hsmnk] (score 1, diepte 3 OP) Great to hear!
[o1u7qia] (score 1, diepte 2) Did they go in from the bottom?
They go in from the top now so the recovery is shorter and much easier - you are technically weight bearing from the start and it’s just about pain management
[o1ctgh7] (score 1, diepte 0) I'm glad I did surgery.
[o1dqt2u] (score 1, diepte 1 OP) Good to hear. Are you completely out of the woods, I.e. no pain?
[o1gc1zl] (score 1, diepte 2) Much better than before. I was having electric shocks and hypersensitivity before surgery. About 14 days post surgery I had a feeling like the top of my foot where the severed nerve serves had a 2nd degree burn. It is now numb. My shocks are gone and the hypersensitivity is improved. No burn feeling, that lasted 10 days maybe.

Now at 3 months I have a "full" feeling and slightly tender when I walk on a hard floor without shoes. No pain at all with shoes. That should end at about 6 months post surgery. 

A lot of people live with so much pain to avoid surgery and for sure, surgery isn't for everybody but with a 90% success rate that's a pretty good bet.

I wish I had realized 20 years ago when numbness started that this was a problem. That is when preventative actions had a better chance of working.
[o1j72x5] (score 1, diepte 3 OP) Yes me too - although my numbness / pins and needles started about 2 years ago, but i think I've been aggravating f or years given neuroma is 15mm. It's not too bad - gonna really give the orthotics a go, maybe try steroid injections and then go to surgery if pain starts. I would love to get back to running long distances...
[o1cvwd8] (score 1, diepte 0) That is kind of a monster. Mine was similarly big, and I tried cryosurgery before. Unfortunately, it did nothing lol. I just got the nerve removed 9 days ago. Waiting to get the stitches out but it really hasn't been bad so far.
[o1d93lj] (score 1, diepte 1) Hello friend where did you get the cryosurgery snd which facility?


I was wanting to learn more about this procedure?


How were you diagnosed and did you get a diagnois before you saw doctor for cryosurgery.


As you lmow this procedure us not covered by insurance.






Any info would be appreciated.


I hope you have a fast recovery.
[o1dqv4w] (score 1, diepte 1 OP) Interested to hear how you go! I hope well!!
[o1cwoi9] (score 1, diepte 0) Mine was 1cm and had it removed August 19. Don’t regret it at all!
[o1dqx1u] (score 1, diepte 1 OP) Good to hear! And how is it now? are you a runner?
[o1y1isd] (score 1, diepte 2) No, not a runner unless a bear’s chasing me. 😂 

I can walk 3 miles at a time now with zero issues whereas I was having to stop completely after just 20 minutes from my foot feeling like it was on fire.
[o1cxyqz] (score 1, diepte 0) Mine is 15mm too. Just had my second cortisone shot on Jan 9 and its already starting to fade.  Was nice to have a couple pain free days tho!  Im on the list for surgery but it’ll take some time still.  Meanwhile I do find those socks you can get from Amazon either the little ice packs in them do help take the edge off.  Plus pain relievers to a point.  But its definitely a character builder! Good luck to you!
[o1d6w2h] (score 1, diepte 0) 10mm here. Tried the cortisone shot and physical therapy for a couple of months. I don’t regret the surgery, but it was a long healing process and it didn’t get rid of all my pain.
[o1pd9j4] (score 1, diepte 1) How long did it take for you to heal and what is your pain like now? I’m almost 8 weeks post surgery (started as decompression but he said nerve was so large he took it out after cutting the ligament) but I suffered an infection complication so not sure what to expect now.
[o1pffpz] (score 1, diepte 2) I had my surgery a little over 11 months ago. I was abnormal in that I had a crazy amount of swelling throughout my whole foot for the first month and couldn’t put any weight on it. Within 4 months I could ride a bike again. Within 6 months I could walk for over a mile without being in pain. I started jogging about a month ago, but it’s been a 2 steps forward/ one step back situation. I still have some pain, but it’s pretty manageable. I still don’t have great control of the two toes where the nueroma was removed, but it’s getting a little better. 

I’m not a doctor, but Voltaran has been helpful and Prednisone helped get my swelling under control. 

I’m a 35 year old man for what it’s worth,
[o1u1yjj] (score 1, diepte 3) Thanks! I couldn’t weight bear for a month too. During and after the infection my swelling was bad too. Pred was so helpful for that. I’m in my 40s, I guess I thought I’d bounce back like I was younger, healing has been much slower than I anticipated. Glad you’ve seen progress.
[o1u2vu2] (score 1, diepte 4) To be completely transparent with you, I should have started walking on it sooner despite the pain. My doctor said that I probably slowed down the healing process by not exercising the muscles at all. I started with small trips to the bathroom in the boot, and gradually increased my usage over time. I was significant change after this.
[o1e22cb] (score 1, diepte 0) Mine is 15mm+ as well. 
Will see if I can get my doc to try

Minimally Invasive Distal Metatarsal Metaphyseal Osteotomy DMMO
[o1l93py] (score 1, diepte 1) That procedure is relative new. Some say it is size blind. While others thinks making room for the gigantic MN is impossible. 

Disadvantage is long recovery. Had a half marathon planned for May. Removal would likely make it possible. But not DMMO
[o1qxfoj] (score 1, diepte 0) Just had my neuroma removal
Surgery 11 days ago. My neuroma was 12mm. I tried laser, cortisol shots and nothing worked. I chose surgery as hairstylist my pain was bad. I asked about all the different alternatives like cyro and ablation but when your nerve is that big she said you gotta remove it

Surgery went well pain has been minimal . You literally have to be a couch potato and elvated your foot tell you get your stitches out. 

I can tell all ready it’s gonna be amazing.
[o1ug4fk] (score 1, diepte 0) I had my surgery approx 3 months ago and I am glad I did it. I am back to playing tennis and so far so good. A little numbness. A little stiffness but manageable. Also I stopped going barefoot on our hardwood floors.
[o1vbnwe] (score 1, diepte 0) You should look into ultrasound guided ablations. Either ultrasound guided cryoablation, ultrasound guided radio frequency ablation or ultrasound guided neurolytic ablation. These are great treatment options (even for neuromas that are 15mm) and avoid surgery which fails in about 30% of cases. When the surgery fails, you frequently end up with more pain than you started with.

If you've been told that your Morton's neuroma is 15mm, there ia a good chance that it has an inflammed bursa (ie  bursitis) right next to it.  You should look into a PRP (platelet rich plasma) injection, which is the treatment of choice for bursitis.

One last thing, make sure you have an ultrasound guided local anesthetic diagnostic injection before you do anything. About 30% of the population has asymptomatic Morton's neuroma. In other words, you may see a Morton's neuroma on your MRI or ultrasound but just because you see it, it may not be the cause of your pain - even large 15mm neuromas. It's the same as saying just because you have a stomach ache and you have an appendix means that your stomachache is due to appendicitis. The gold standard for making the diagnosis is a ultrasound guided local anesthetic injection.   
  
Try to find a provider that has a lot of experience in doing these.

Good luck.

=== THREAD 10p0m6u ===
SUBREDDIT: r/BuyItForLife
DATUM: 2023-01-30  SCORE: 6  REACTIES: 34
TITEL: Recommendations for a reliable hiking shoe
POST (source_id=post):
Hi all, I'm after a new hiking shoe, previously I owned a pair of Merrell Moab 2s which I wore for around two years but always ended up with pain at the back of my heels and in general wasn't impressed by them due to comfort and always getting wet (!)

I live in the UK, will mostly be hiking in places like the Peak District, Wales and occasionally Scotland, mostly will be hiking in these areas with the odd mountain climb two-three times a year.

I learnt the importance of wool socks and have purchased a few pairs but need a shoe that will last me years, I'm after a few things:

- Something which will keep the water out or atleast dry up quite fast if water does enter - this has been an issue with previous pairs I've wore, I could be walking over a stepping stone which had slightly been covered by water and once the water has splashed onto my shoes I instantly feel it on the inside and over my socks, I now get having wool socks will for the most part fix this issue but I'd rather not have any enter unless I've stepped into water which height exceed my shoes !

- I pack my bag quite light as I don't like to hike too heavy, on a mountain like Snowden the bag would be heavier but as I mostly hike around peak/lake district I like to pack light so I think the lighter the shoe the better as I won't be too heavy on foot.

I have a pair of Nike Pegasus 39s that I use for running, these may be sufficient in the warmer/hot climates we get mid year here in England but I definitely need something for every other season when it's either cold, wet, muddy and slippery.

Sorry for such a long paragraph 😄 but I know the more information I provide the easier it is to assist with what I may need

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[j6hvidn] (score 8, diepte 0) One thing I'll say about the Moab 2 is that they have various levels of waterproofing. They sell ventilated ones for dry summer hiking, standard, goretex, winter/ice ones.

This wouldn't change your comfort issues, but for you or anyone else reading this looking it's something good to be aware of.
[j6is3xr] (score 5, diepte 0) I've put a lot of miles on my Vasque St Elias boots over the last 6 years. One of my regular hiking buddies got a pair around the same time and he still loves his too. Super waterproof and they don't get too hot. Not the lightest boots, but they've saved me from many ankle sprains and they still keep ankle height water out. 

The plastic in the sole is starting to get flexible and rocks are starting to be more noticeable under foot so I'll need to replace them before my next 10+ day hike, but this is normal for hiking boots.
[j6i1j3v] (score 4, diepte 0) Lighter shoe = less stability and possibly less support. Also less longevity.

I mean it’s mostly a question what you’re comfortable with. Personally I have been using trail runners for everything but high mountaineering terrain, so take a look at Salomon/ASICS/Brooks. If you want waterproof just buy a pair with gore Tex. 

Alternatively you can go with an approach shoe, those are a bit sturdier/stiffer but are still relatively light and have a climbing notch that comes in useful on light/medium terrain. Usual brands are Scarpa/La sportiva/Hanwag
[j6jhd2z] (score 4, diepte 0) I have a pair of scarpa Kailash, and have had them for 5 years. I work in an industry where I'm hiking around a lot, and I also enjoy long backpacking trips/hikes. The first hike I ever took these on was a 70 km round trip and I got 0 blisters without breaking them in. I love these shoes, I got my boyfriend to buy himself a pair of the men's ,he loves them. They're a good shoe.
[j6i96vv] (score 3, diepte 0) I'm all aboard the Keen train.  Keens' waterproofing does not use PFAs in the process.   Their Targhee II are bomb proof and with 3-4 hikes a year will last a looong time. 

I love my MOAB 2s but Merrell's parent company has no issue poisoning the UP.
[j6ils11] (score 3, diepte 0) Whatever boot you chose, go out and buy a few pairs of Thor-lo "Light Hiker" socks. They have been my daily wear for decades and make a world of difference.
[j6j3ksl] (score 3, diepte 0) I'm also in the market for a new hiking shoe. I've also started rock climbing in the last 3 months or so - one thing that has come across my radar are approach shoes. Pretty much the large players in the game are LA Sportiva and Scarpa. 

Approach shoes are kind of a hybrid hiking shoe and climbing shoe. They tend to be sturdier than a general hiking shoe, and have some features of a climbing shoe to help scrambling over dangerous rocks on an approach. 

From what Im reading on reviews, is that as long as you know they are going to be kind of stiff and have a decent break in period, they are very sturdy long lasting shoes that can be used for general hiking and slumming around town etc.
[j6jm7sg] (score 3, diepte 0) Altra Loan Peaks are the top used/surveyed shoes of people that thru hike the Appalacian Trail for several years now.

* https://sectionhiker.com/sectionhiker-gear-guide/10-best-hiking-boots-and-trail-shoes/
* https://thetrek.co/appalachian-trail/top-footwear-appalachian-trail-2021-thru-hiker-survey/
* https://thetrek.co/appalachian-trail/top-footwear-appalachian-trail-2019-thru-hiker-survey/
[j6lby2v] (score 3, diepte 0) I used to be a Merrill Moab guy. Tried out a pair of Oboz. I regret making the change, Moab’s with a nice insole is tough to beat!
[j6n4dlg] (score 3, diepte 0) I love anything KEEN.
[j6ig5um] (score 2, diepte 1 OP) I've read about Keen before, saw nothing but good things
[j6ik2i2] (score 2, diepte 2) They're good boots.  I like the wide toe box and their rubber is equal to the vibram in Merrells, in my experience.  

Their leather is well stitched and, as I said, bomb proof.  Again, from my experience.
[j6jbkbs] (score 2, diepte 1 OP) Thanks man 👌🏽
[j6irfan] (score 2, diepte 0) Whatever you decide, look at REI. They have a 12 month return policy, no questions asked.
[j6ll0ps] (score 2, diepte 1) Love my lone peaks and the Olympus model.
[j77lyrs] (score 2, diepte 1) Just wrote above that I regret making the switch from Keen to Oboz … it’s telling that two people on this thread regret their purchase
[j77rm40] (score 2, diepte 2) Glad I’m not the only one. Initially I was very pleased, looked good and were comfortable. Around 40 miles I was noticing a compromise in the quality. I have realistic expectations but the wear they were showing wasn’t relative to the miles or conditions I was putting them thru. They were my first and they’ll be my last.
[j6hpyyj] (score 1, diepte 0) Hello /u/Cgodz88! Thank you for your submission! The AutoMod thought that your post might be a request type post and has changed the flair accordingly, but if this was wrong feel free to change it back!

*I am a bot, and this action was performed automatically. Please [contact the moderators of this subreddit](/message/compose/?to=/r/BuyItForLife) if you have any questions or concerns.*
[j6hso2j] (score 1, diepte 0) You live in one of the most target rich shoe making countries in the world.  Explore the space.  All you need do is find boots that fit your budget, are recraftable and are waterproof.  https://www.trickers.com/row/
[j6od402] (score 1, diepte 1) I have a pair of boreal droms, they're approach shoes and they're the tits. Theyre new so not sure how long they will last, but reviews did describe them as indestructible.

I got them for this reason after having la sportiva Tibetans fail after realitively little wear, 10 years old but 1 or 2 hikes a year . They became drenched inside and I could feel the water enter from where the sole meets the upper. They were the most comfortable shoe ever, even after days of hiking but I don't think I will ever be able to trust the brand after a failure like that.
[j6i8wa3] (score 1, diepte 0) Avoid Asolo. The foam they use to attach the sole degrades even without use. I have a set that was only about 10 years old but lightly used and which sat for a few years when I didn't do much hiking. When I took them out, not even 1/2 mile into a trail the sole started flapping loose. Apparently it's a very common problem. I had them resoled with a Vibram sole because the upper is so comfortable but it was tough even finding someone to work on them.
[j77lbki] (score 1, diepte 1) I agree with Keen being a good pick! Loved my Keen boots. Recently replaced a worn out pair (3 years and many many miles) with Oboz and I’m not a huge fan, and wish I would have stuck with Keen.
[j6ilbyj] (score 1, diepte 0) [Vivobarefoot Tracker Deacon FG2](https://www.vivobarefoot.com/us/tracker-decon-fg2-mens-acorn-40)
[j6iueoc] (score 1, diepte 0) If you like nike, ive hiked many miles on their wildhorse shoe. 

I would put altra shoes in the top. They have a few different models to chose from to suit your needs. 

If youre looking for a full size hiking boot id recommend asolo. They are very stable solid boots.
[j6iufm5] (score 1, diepte 0) I like lowa renegades. Pretty durable (lot of stitching tho which can degrade over a long time and a lot of use), and one of the lightest with full ankle support
[j6jc0fn] (score 1, diepte 1 OP) Read a lot about these too, lowa in general
[j6j13k2] (score 1, diepte 0) Big fan of my hoka anacapas
[j7878wk] (score 1, diepte 3) Mine are just uncomfortable! I tried them on in the store and they fit well (I had enough room in the toe box which is usually my concern) but were stiff … I thought they just needed to be broken in. I’ve put at least 20 or 30 miles into them and they are still stiff and uncomfortable. No matter how I lace them, at some point during the hike one of my feet falls asleep. They also seem a lot heavier than my Keens.
[j6lflxm] (score 1, diepte 0) Unquestionably at the top of the list is Merrell. But I was a little disappointed when I used a pair of the brand's sneakers. But overall it's okay.
[j6nf7cw] (score 1, diepte 1 OP) Any particular model ?
[j6y9r9f] (score 1, diepte 2) https://www.keenfootwear.com/p/1023621-10.html?utm_source=google&utm_medium=cpc&utm_campaign=us_xxxxxx_os_hd_xxxx_x_x_pla_l_brandallproduct&gclid=EAIaIQobChMIg_3C2sX3_AIVJMqUCR2SGgSzEAQYAiABEgKtTfD_BwE
[j6vtx13] (score 1, diepte 0) Limmer Boots
[j6hreca] (score -4, diepte 0) Vans ultrarange

