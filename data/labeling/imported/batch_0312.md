# Label-batch batch_0312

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
Schrijf het resultaat naar `batch_0312.labels.json` in dezelfde map, als JSON-lijst:
`[{"post_id": "...", "label": {...ThreadLabel...}}, ...]`, één item per thread
(1 threads: 17tl36f).
Importeer daarna met: `python -m vocscraper import-labels`

=== THREAD 17tl36f ===
SUBREDDIT: r/CampingandHiking
DATUM: 2023-11-12  SCORE: 7  REACTIES: 39
TITEL: Boot recommendations for wide midfoot, flat feet
POST (source_id=post):
I've had flat feet my whole life and typically just wore Sketchers which pleased my feet well enough.  Still pretty new to backpacking and I am on the struggle bus with finding a pair of boots that don't hurt my feet.  I've tried on almost every pair of boots at 2 REI locations.

Right now I am in size 11.5 WIDE Altra lonepeaks.  The feel the best, but they are mesh shoes and I need something to hike in the snow.

I have 2 issues:

*   I have flat feet. Any shoe with support hurts where my arch is supposed to be. I need flat footbeds.  I'm finding all the more expensive shoes have support in them which just really murder my feet and make them so sore and tender.
* My foot widens out pretty rapidly after the heel and my midfoot is the widest part of my foot.  Most shoes cause me severe pain on the outside edges of my feet because they are not wide enough.  Toe box room is never an issue.

Does such a boot exist with no/minimal support and wide midfoot?  I have been researching the barefoot brands (Xero, Vivobarefoot) but they seem to run narrow and don't offer wide options.  I also can't try them on locally.  I've though about Lems too they seem to be pretty wide.

Any other brands to consider?  Do I need to get a custom boot?  How would I even start that?

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[k8xi1cl] (score 6, diepte 0) Look into Keen. I have the same problem and have been wearing keens for two decades.
[k8xqlpw] (score 6, diepte 2) Just replace the keen insole with one of your choosing
[k8xnb05] (score 6, diepte 0) Altra makes waterprood hiking boots, have you tried those? Topo is another zero drop shoe that could be an option. My bf has the same problem and managed to find some Keens that suited him for a sturdier shoe, but Altras and Topos were much more comfortable for him.
[k8xr611] (score 6, diepte 0) Find a boot that fits dimensionally and then get one of those insoles that you heat up and form to your foot. That's what helped me with my flat feet.
[k8yejcc] (score 5, diepte 0) I work a REI, and for the larger part of my time I specialized in footwear. That being said nothing I say is the gospel truth but here are a few models of shoes I think can help you. If you want more information from me about the options and I'm happy to tell you more.

Keen Durand II - I had these and they were great, better in width than the Targhee models in the midfoot areas

Salomon Quest - as far as I know it, it's Salomons widest shoe, they are not known for anything wide lol

Salomon XUltra 4 - in low or mid, there are some surprisingly wide options just under the Quest and are lighter

Merrell Moab 3 (but get it a half size up, between the Moab 2 and 3 there are some differences in length even for the same size)

As for Altras and the like, they are great for being light but they can be precarious in their own way. Trail runners are not for everyone on the trail. It can come down to how nimble you are on your feet and where stability comes from for you when you need it.

Hope this helps at all

Cheers and happy hikes.
[k8yhekv] (score 4, diepte 0) My suggestions will be abruptly down voted because these styles of boots are so despised by people with typical feet, but having flat and wide feet puts you in a situation that most people can never understand. 

My personal favorite is the Palladium Pallabrouse. They are not listed as wide, but they seem to be a 2E, and being that they are natural canvas and soft rubber sole, they stretch and conform well. They have a flat insole and are very comfortable to a person who is crippled by the pain caused by arch support.

My second suggestion is any older 90's era style army boot such as the Vietnam war style jungle boots. Old style Army boots are always available in wide sizes, the XW military size translates to about a 4E and they always have a flat, no arch insole.

These two options are my primary two choices, solely based on the two factors you mentioned, flat insoles and wide size. To me they are the perfect solution considering the imperfect situation of having flat and wide feet. New Balance used to make some good trail running type shoes in this regard, but they were never quite wide enough and the insoles never quite flat enough.

This is my suggestion, coming from a person who also experiences absolutely crippling leg pain from arches and unbearable foot pain from too narrow of a shoe. Both options are very inexpensive compared to the typical hiking boot, so it would not hurt to try it and then move on to something else if you don't like it.

You will look somewhat eccentric on the trail and get weird looks from people, but you will be happy and comfortable.
[k8xrkts] (score 3, diepte 0) > I need something to hike in the snow.

Have you considered just rocking the lone peaks with some waterproof socks? I haven’t used them much, but I’ve heard good things about [sealskinz](https://www.sealskinzusa.com/products/waterproof-extreme-cold-weather-mid-length-sock?variant=36556985303206).
[k8y2qki] (score 3, diepte 3 OP) I was born with flat feet, it’s genetic in my family. I don’t know if it’s possible to “rebuild.”  Wearing any type of arch support feels very unnatural and if I force it, will cause me severe pain and  tenderness under my foot.
[k8xnj0n] (score 2, diepte 1 OP) The Altra all weather boot does not come in wide. I tried the regular width and it pinched my mid foot :(

Keens had too much support.  Maybe I can remove the insole and replace it.

Topo is a new one. I’ll look into it, thanks.
[k8xq160] (score 2, diepte 0) Redwing King Toe. Obviously it’s a work boot, but I wear Lone peaks wide, and will wear those for work. That’s all I have since I don’t see any other suggestions
[k8xx74s] (score 2, diepte 2) I know you said altra all weather don't work for you but that's what I wear in the winter. In the summer I wear xero shoes. I also know it's not what you asked but have you tried going to PT for foot exercises? You should be able to rebuild your arch by working on your foot muscles (and your ankles which will increase stability too). I had debilitating arch pain for two years
[k9077qk] (score 2, diepte 0) Lems might be an option for you. Their Outlander is zero-drop, waterproof and has a wider, “natural” toe box. Chat with their sales team to see if you can get the right fit. I wear a 2E in running shoes and these fit nicely. Reasonably lightweight, not over-built and handles muddy or snowy trails well, but not really my jam for deeper snow.
[kaxv7li] (score 2, diepte 0) I have wide and flat feet, too.  I tried on many extra wide hiking boots.  The only ones that fit were Rocky Rampage's (in wide of course).  They have a super wide sole, and stitchdown welt construction, so my feet are not resting on top of a welt that curls under the footbed (i.e. Goodyear welt).  I was so excited when I found a pair that fit that I bought a backup pair.  I also bought their Rocky Rampage winter boot with 800g insulation.  They run a tad smaller than the Rampage hiking boot, but they're definitely the winter boot that fits me best.

https://www.rockyboots.com/rocky/by-collection/outdoor/rampage/rocky-rampage-lace-up-waterproof-800g-insulated-hiking-boot/RKS0598.html?source=googleps&country=US&currency=USD&color=48&width=W&size=095
[kaywrrv] (score 2, diepte 1 OP) I did not know about this difference between stitchdown and goodyear welts.  I've been doing some light reading so far and can see how this could be a problem.  It is always the outside of my foot that hurts and maybe this is contributing to it.  I'll try to find a pair of those Rocky boots to try on, thanks for the recommendation.
[k8xkx55] (score 1, diepte 1 OP) I tried they have too much arch support 😔
[k8xra6n] (score 1, diepte 0) Anyone who has flat feet should go to a chiropodist. They'll be happy they did. And if you're a hiker you should go to one on a regular basis. As an avid hiker I was starting to experience a lot of hip knee and ankle pain, to the point I finally had to see my doctor about it. He sent me to a chiropodist, and after having custom orthontics made the only pain I have is some mild knee pain due to arthritis. Before the orthontics my knee pain was bad enough that I could hardly walk anymore. Never mind the ankle and hip pain I was having too. My chiropodist told me that the best boots for flat feet are boots that have a well turned up toe. So, boots that when flat on the floor have toers that are an inch or more off the floor. The best boots I've found so far, are Keens or Zamberlans.
[k8y3jmu] (score 1, diepte 1 OP) Thanks. I went to one and he said I NEED to wear arch support insoles and also said I MUST stop walking barefoot inside the house. He wanted me to wear “house shoes” when inside. I told him arch support causes me severe pain and he said I will get used to it.

I think I need a second opinion , I do not “get used to it” lol.  

I actually bought a pair of zamberlans and had high hopes, but I had to return them because they were not wide enough. The footbed was very comfortable though.
[k8y5yzp] (score 1, diepte 2) Well, I just gave you an opinion, albeit, not a educated opinion, but an opinion from someone with the same problem, and what alleviated my problems. Incidentally I work away from home for 4 months of the summer, got my new orthotics just before I went to work this summer. I spend a lot of time on my feet at work, like, 16 to 32kms a day of walking. I’m not a young person, with that much time on my feet, at the end of the day, I’d sit down to relax, and when I’d get up I’d be so stiffened up that my first few steps would be difficult, even that has gone away for the most part. When I got home, I started to experience more pain, and had to start wearing a pair of slippers with orthotics in the house. It has definitely been a game changer. You maybe aren’t giving them enough time. I would imagine it’s just like doing new to you repetitive actions. Using muscles you’re not used to using will cause discomfort, and I would think the same with your feet, orthotics are moving them into a position they aren’t used to.
[k8ya8z8] (score 1, diepte 3 OP) Thanks for the reply.  I’ve heard exactly what you are saying from many others, including the podiatrist.  Maybe I need to force myself to wear the support insoles…it just feels like I am seriously injuring myself when I force it, not general muscle soreness.  And they are immediately uncomfortable…shouldn’t shoes be comfortable?
[lwes9y8] (score 1, diepte 2) i know this is old but his advice was not wrong, but his arch supports probably were. It all come down to having the right insole for you that works in the boot/shoe you are wearing. I can't stand Superfeet, for instance, though most love them. I use Power Steps insoles or Aetrex, because while they have arch support, it's cushioned and has a better heal to set the foot better so the arch actually feels good to me. And I have run the gamut of foot issues over the years. But a good insole and the right shoe with it is essential. Don't discount the arch support - make it work for you. Find the fit.
[k8ybydq] (score 1, diepte 1) I was thinking that too. And some gaiters over the shoes, socks, and waterproof or snow pants - you should be good to go.
[k8xtma3] (score 1, diepte 0) Might be worth looking into the classic ll bean boots for snow.  They offer wide sizes and I don't think they really have much in the way of arch support.
[k8xu8lh] (score 1, diepte 0) For starters, you need to get yourself to a sports podiatrist. Most people with foot issues benefit far more from custom orthotics than shoe choice. Sure, it'll cost you, but as with tires and mattresses, the most important thing to spend money on are the things that separate us from the ground.

Beyond that, you may want to get away from the idea of hiking boots. Most serious backpackers have shifted to trail runners. Not only are they lighter, but you'll be more nimble and thus less likely to stumble and take falls. The cushioning and orthotics are generally better too. I'm a big fan of Hokas myself, but it'll take you time to find your brand and style.
[k8xuido] (score 1, diepte 1 OP) What do you do in fall/winter? I want to hike through snow and mud .
[k8xv2fs] (score 1, diepte 2) Accept cold, wet feet - no shoes that facilitate long-term travel are fully waterproof. For backpacking, carry well-protected camp footwear that always stays dry.
[k8y2sgg] (score 1, diepte 3 OP) This may be the way
[k8zdn8c] (score 1, diepte 4) Most people with flat feet have it due to ankle issues. Stretching any muscle that’s not used to being stretched is always going to result in soreness and tenderness. A licensed podiatrist should be able to help better than a flat shoe.
[k8xxbp8] (score 1, diepte 0) Hanwag makes some of their boots in wide sizes. Their lacing system allows differential lace tension between the foot and the heel. That way, you can keep the foot looser.

To that, you can add neoprene ankle booties. Ezeefit makes them in 2mm and 3mm thicknesses. These effectively make your ankle chonkier, so that you can wear bigger boots, while still being able to get the heel appropriately snug. (They also help prevent heel blisters.)

As for support, you should be able to remove the stock footbeds and put in whatever works for you.
[k8y7m3l] (score 1, diepte 0) My feet are slightly wider than average have been squished into the standard medium width shoes for decades. I recently tried out wide width Salomon trail runners and the default width Xero Ridgeway hiking boots. You can opt for extra wide with Salomon but wide gave me a little bit of extra room. Xero Ridgeway have taken some getting used to because there’s so much extra room, but are now my favourite hiking shoe option..especially where downhill trekking is concerned!
[k8y8it0] (score 1, diepte 0) Snow and mud? Maybe rubber boots. It sounds weird but folks here in Finland and the rest of the Nordics hike in them. Could also look at Jalas Phantom, FDF combat boots
[k8yalc7] (score 1, diepte 0) I have wide feet with low arches and Merrel Moabs fit well. Also LL Bean Crestas if you need something heavier.
[k907g80] (score 1, diepte 1 OP) Thank you for the specific recommendations.  I will try them out!
[k92ju3j] (score 1, diepte 2) I've been wearing Moabs since they were released mid 2000s, before that I was using the Mesas. They've been awesome for my wide flat feet. Over the years I've tried many different shoes but haven't found a better fitting shoe, unfortunate since I've felt they just don't last long anymore. I'm currently using Moab 2s and getting close to needing a new pair, but there was this thread a few days ago with comments saying how bad the Moab 3s were. 

https://www.reddit.com/r/CampingandHiking/comments/17ru6rv/hiking_boot_to_replace_merrell_moab/

So I'm going to buy a few pairs of 2s to last me while I look for a new shoe. 

I've never had luck with Keens or Salomons, but everyone's feet are different. Good luck!
[k9mvjug] (score 1, diepte 2) I tried the quest for a year, and it damaged my mid foot being too narrow.  See my other post.
[n1ja5ww] (score 1, diepte 1) spot on about Altra. I have flat feet - wore Altra Olympus 6 Mid GTX on my Banff hike (10-20+km per day) and they’re extremely painful on my arch. My feet were painful at end of day from just standing
[oqhqtua] (score 1, diepte 2) so what did you find was best for your flat feet and pain in the arch? i have the same thing and am looking for something low arch support and wide insole
[k8yny2u] (score 1, diepte 1 OP) Thank you, I will look into these!
[k8ykk09] (score 1, diepte 0) I love my Lowa Renegades for my wide feet. But I have high arches, so I wouldn’t notice if they had too much support.
[k8ymv84] (score 1, diepte 0) New Balance/ Dunham sell lots of 4E and some 6E widths; the build quality is not great but the sizing is.
[k8zjw24] (score 1, diepte 0) I bought Salomon Quest 4s for similar problems before a 7 day backpacking trip and they worked out well. But that was 100% not the shoe I was planning to buy based on my online research. I discovered them when I went to MEC and hated the pair I tried on, then tried a bunch of others, which is what I recommend you do too. :)
[k8zu92k] (score 1, diepte 0) I think my feet are similar to what you describe. I have done well with La Sportiva. New Balance also makes hikers in wide sizes that friends of mine have found very supportive and comfortable on heavy trail hikes.
[k90d57v] (score 1, diepte 0) Check out Ecco. They make some nice hiking boots and they're so freaking comfortable. I'm a 12.5 wide with very flat feet. They tend to run a bit large so you could get away with 12.
[k92xa95] (score 1, diepte 0) Look into Nick's boots. A little pricey, but the best boot I've ever worn.
[k95f35w] (score 1, diepte 0) If price isn't an issue, go with Zamberlan. Excellent and long lasting
[k977lxg] (score 1, diepte 1 OP) I had a pair of Zamberlan Vioz and I was really hopeful, but they were too narrow and really hurt the outside edge of my foot just in front of the heel.  I really hate my feet, it widens out aggressively right after the heel and no shoes are wide enough back there.
[k9a95w2] (score 1, diepte 0) My feet are the same.  Same experience trying just about everything (Oboz, Merrell, Keene, Salomon etc etc).   The only boots I could find that were wide enough mid foot:

\- 3 season: Lowa Renegade WIDES (not the regulars).  Then a boot stretcher on the toes, but mid foot is roomy

\- winter: this was a PITA.  ONLY boot that fits me wide enough mid foot without being PAC boots is Columbia Liftop III.  Not a high end boot, but it fits.  Early days with it but it seems OK

Too bad New Balance doesn't make a good winter hiker.
[kaz9d6q] (score 1, diepte 2) This year, I made a point to find footwear to fit my feet.  I went down the rabbit hole of learning about how boots/shoes are made.  The 'Rose Anvil' channel on youtube is a fun way to learn, as he cuts boots in half and describes their construction.  Stichdown welts are not as commonly manufactured due to the added expense in manufacturing.  However, most of them are resoleable, and ideal for people like us with wide feet.  

Another option, albeit somewhat pricier, are handmade boots.  I recently purchased a pair of 300X boots, from JK Boots, for less than $400.  This is more than I've ever spent on any pair of footwear, but the 5E width fits me like a glove.
[kazjb94] (score 1, diepte 3) Side note : The 300X boots are heavy and designed for a work environment (not for hiking).
[kyzu94l] (score 1, diepte 0) My 13 year old son has fallen arches what are the best shoes for him
[m0rmk1r] (score 1, diepte 0) What did you go with in the end?
[k8xl9se] (score -4, diepte 0) can someone help me find out where disney is?

