# Label-batch batch_0246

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
Schrijf het resultaat naar `batch_0246.labels.json` in dezelfde map, als JSON-lijst:
`[{"post_id": "...", "label": {...ThreadLabel...}}, ...]`, één item per thread
(1 threads: 1rsz1ms).
Importeer daarna met: `python -m vocscraper import-labels`

=== THREAD 1rsz1ms ===
SUBREDDIT: r/Teachers
DATUM: 2026-03-13  SCORE: 6  REACTIES: 46
TITEL: How many pairs of work shoes do you have?
POST (source_id=post):
I'm asking as a woman. I'm trying to prepare for my first teaching job that has business causal as the dress code. I found something that I like, and I'm not sure if I brought enough pairs. I asked my doctor, and she has a pair for every day of the workweek. How quickly do you guys go through shoes? Thank you!

PS: Please do not recommend shoe brands. I wear orthotics and will have  trouble shoving them into a lot of shoe brands.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[oaahsc2] (score 13, diepte 0) I probably have 20 pairs but just end up cycling through 3 over and over.
[oab8sw7] (score 11, diepte 0) I buy two every year. We have a color-coded alternating block schedule, and I match shoes. 

"Is it a blue or a purple day?"

"Uuuuh, \[looks down\], blue."
[oaah4fz] (score 10, diepte 0) I get new sneakers every year
[oaah7hg] (score 5, diepte 0) Two. One brown, one black.
[oabfa17] (score 5, diepte 0) I don’t differentiate work shoes from regular shoes. I have a LOT of shoes, but probably wear about 12 pairs regularly. Mostly sneakers and boots.
[oaajc8c] (score 3, diepte 0) 2 sneakers, 2 flats, 1 heels, 3 boots
[oaajkw5] (score 3, diepte 0) Three.  One pair is black, one is tan, and other is navy
[oaajsog] (score 3, diepte 0) I cycle through 3 and replace the most used ones each year, the replaced ones become my mowing and gardening shoes
[oab1qnz] (score 3, diepte 0) 1, but they are expensive and I have knee issues. I replace them  every year.
[oab2adz] (score 3, diepte 0) Two pairs of sneakers. One black, one white. If I need boots for snow or rain, I change out of them once I get to work. I also need orthotics and hate swapping them from shoe to shoe, so minimizing the options is my best option.
[oabqer6] (score 3, diepte 0) three — hey dudes, knockoff hey dudes (i call them hi guys lol), and crocs.
[oabzb0j] (score 3, diepte 0) I have “work sneakers” and have another pair for home. The work pair stays fairly clean since I mostly wear them inside.
[oachrio] (score 3, diepte 0) I have flat feet so I have to be really particular with shoes myself. I wear a white pair of sneakers everyday. Usually I replace them once a year but they’re absolutely trashed by the end of the year. This year i was pregnant so I wore my original white sneakers from summer-Christmas, then at Christmas I upgraded to better sneakers that I’ve worn everyday since. I’ve noticed they’re starting to wear but they’re still comfortable/supportive enough. I will probably wear them through the summer and replace when I find a deal on them. 

I’ll occasionally wear boots when it’s cold and I need to dress up, or sandals if it’s warm and I need to dress up. So I have 3 pairs total that I’ll wear to work but only 1 gets a lot of wear and tear.
[oacklbl] (score 3, diepte 0) I have a lot but since yours are more of a commitment, 2-3 is plenty. You can add more in the future.
[oaagocd] (score 2, diepte 0) I have like 8
[oaahxse] (score 2, diepte 0) i have three pairs I wear regularly
[oaakc2a] (score 2, diepte 0) Black sneakers. The puffy ones.
[oaanbr2] (score 2, diepte 0) I have like 11, but teaching isn’t my only job. Most often, because I only teach part time (and the other time is spent as an engineer) I’m in a nice-ish pair of doc martens
[oabitdg] (score 2, diepte 0) I wear whatever is comfortable,  probably 15 pairs
[oablb5s] (score 2, diepte 0) I have about 10 probably wear about 4 most regularly
[oabrykz] (score 2, diepte 0) I have 2 pairs of tennis shoes I rotate for normal day to day wear. I also have 3 pairs of the same ankle boots on different colors for when I have to get dressed up. Our dress code is verbatim from the handbook “dress for your day” I get new shoes when I feel like or my feet start hurting I’d say about once a year.
[oabs3rm] (score 2, diepte 0) 1 sneaker, 1 dress shoe loafers, 1 strappy sandal, 1 pair of heels for Graduation.
[oabuc4k] (score 2, diepte 0) I have absurdly wide feet for a woman to the point where even my Crocs are a size or two larger than I should wear just to fit my paddles into. They also get hot easily. I have one pair of crocs that I’ve been wearing for months now. I’d happily have more but I can’t get my feet into anything.
[oabymlt] (score 2, diepte 0) Literally 2 😂 it occurred to me the other day that maybe people notice I wear the same Chelsea boots or sneakers everyday lol. Might throw a pair of hey dudes back in the mix once it’s spring though.
[oacokjf] (score 2, diepte 0) When I was younger - one black pair of (low) heels, one brown low heel boot, one black flat loafer, and one brown pair of flats - so 4.

Now - one pair of black tennis shoes, one pair of tall flat boots, 2-4 pairs of cute flats, I sometimes wear my rain boots for certain activities, I have a pair of sandals that aren't work shoes but are cute that I wear a lot - so 4-6 work specific shoes plus two general shoes that I wear to work a lot.  Although I guess the work specific shoes are also just my regular shoes if I'm not doing anything dirty.

I don't see it as having a certain quota of shoes though.  I see it as having shoes that match the outfits I wear to work.  It could just be one pair, but I'd need it to work with both skirts and pants and I'd need to hem all my pants to that length.
[oacpdw6] (score 2, diepte 0) I wear doc martens Mary Jane’s every day. I have worn the same pair for 2 years now. I do rotate sneakers a few times a month, but mostly wear the docs. I used to wear Dansko but after I had my daughter they hurt. If you spend the money on good shoes they’ll last.
[oaenzyg] (score 2, diepte 0) I walk to work and keep work shoes in my closet at school. I have 6 pair- 2 pairs of Adidas Gazelle sneakers, 2 pair of clogs (Rothy’s/Birks), a pair of black loafers, and a pair of black flats. No matter what I wear, I choose from those. When the weather is nice (only about 2 months of the year), I add in Birkenstock sandals.
[oaeyrzj] (score 2, diepte 0) Like 25? Lots of ballet flats and wedges in colors I can match to my outfits, slip on sneakers for more intense days.
[oahbj9j] (score 2, diepte 0) I have like three pairs. Primarily wear combat boots. I buy a new pair of those pretty much every year. I then have two “nicer” pairs of shoes. Those last me 4 or 5 years bc I don’t wear them anywhere near as frequently.
[oai2n6s] (score 2, diepte 0) 95% of the time, two pair.  Like you, they are specific for the foot issues I have.  The rest of the time, maybe boots if it's going to snow, or dressier shoes for parent conferences, but I'll be sitting more so it's ok
[oap0ezw] (score 2, diepte 0) One pair of danskos that I wear every day. They live in my locker at work. I replace them every 5 years…sooner if needed.
[ob1nghq] (score 2, diepte 0) I have a good pair of leather ankle boots and a handful of sneakers.  With the sneakers I tend to either wear one pair for a few weeks straight, or I match them to my outfits because I like fun ones.  So, I could easily get by with one pair of neutral sneakers.  And a pair of rain boots for when I need those.  

As you're starting out, I'd say your best bet is to get 1 set of shoes you need for the weather you'll experience, the add to that as you get settled money-wise and see what personally works for you.  I think you'd do fine with a pair of shoes that are good for warm weather, a pair for cold weather, and if either of those don't work for in between then a pair for that.  For example, I like Converse sneakers, so for warmer weather I have low tops, and I like high tops for days that aren't cold or wet enough for boots.  I also have some comfortable strappy sandals for hot weather, which isn't that long where I am.  I got them for summer break, but got something that works for school for when I need that.
[oaivywz] (score 1, diepte 1) This answer right here. Keep a new casual pair around just in case you're rostered on for Sports Day.
[oaaok27] (score 1, diepte 0) As a man, I used to have dress shoes but as I’ve gotten older I realize that no one cares. So each year (for the last couple) I go to yeswevibe.com and do their bogo deal on sneakers. Those two pairs last me through the year, light, very comfy and yet supportive. End of the school year those become my lawn/gardening/etc shoes.
[oaaseo8] (score 1, diepte 0) I have 2 pairs or Hey Dudes in different colors, 2 pairs of leather sneakers - one black, one white, and 2 pairs of boots - one black, one brown that I rotate between.
[oaavzz1] (score 1, diepte 0) Two
I have a pair of gray sneakers I wear most days and a pair of black Mocs I usually only wear on pajama day- I teach kindie
[oaazu23] (score 1, diepte 0) https://a.co/d/037fKIwt
These are the best work shoes ever. I wear them every day and replace every 2 years.
[oab04yq] (score 1, diepte 0) Like 5-6, but just because I like to treat myself to new colours of sketchers once and a while
[oab4f88] (score 1, diepte 0) 2. One high top converse and one dansko boot.
[oabd4o3] (score 1, diepte 0) Three that I rotate through over the course of the week. Comfort above all else. 

EDIT: Replying as a male. Your comfort may differ.
[oabluhm] (score 1, diepte 0) 2.

  
I keep a pair at work and wear a pair to school.

When my feet get hot/tired, I switch to the other pair.
[oabyz6q] (score 1, diepte 0) One pair of nice tennis shoes, 2 Birk sandals, and snow boats. I were the sandals daily for most of it--its years of walking on cement.
[oabzdcw] (score 1, diepte 0) Depends on the season…but thinking about how many I have, makes me think I need to do some donations!
[oac1oyt] (score 1, diepte 0) I have low cut doc martins. I bought them in 2022 and wear them every work day (but did take 2 years off since then for maternity leave). They’re burgundy
[oackw5z] (score 1, diepte 0) I buy shoes whenever they are on sale.  I wear orthotics, too.  I have a lot of shoes, and rotate them.  I always wear fun sneakers on Fridays.
[oaco09h] (score 1, diepte 0) I pretty much wear only 2 pairs and they are the same 2 pairs that I wear normally too (both sneakers). I also have one pair of docs I wear on a rare occasion.
[oaf83xz] (score 1, diepte 0) I wear the same pair everyday. I do sometimes wear Birkenstocks when the weather is nice, but I need my orthopedics on the regular!!!
[oah53xw] (score 1, diepte 0) 1 pair
[oaiem82] (score 1, diepte 0) 5-8

