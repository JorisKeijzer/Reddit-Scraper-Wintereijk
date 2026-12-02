# Label-batch batch_0203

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
Schrijf het resultaat naar `batch_0203.labels.json` in dezelfde map, als JSON-lijst:
`[{"post_id": "...", "label": {...ThreadLabel...}}, ...]`, één item per thread
(4 threads: 1qjjbpn, mq2qdx, 1giod6d, 18l8ybd).
Importeer daarna met: `python -m vocscraper import-labels`

=== THREAD 1qjjbpn ===
SUBREDDIT: r/WorkBoots
DATUM: 2026-01-22  SCORE: 8  REACTIES: 51
TITEL: Wanted: Unlined, safety toe, wide toe box
POST (source_id=post):
As the title says, I’m looking for an

Unlined leather boot with safety toe and a wide toe box. Preferably wedge sole as I walk on concrete 99% of the time.  Beverage industry with a wide variety of work: delivery, equipment installation, moving vending machines and coolers, etc. 

My feet sweat A LOT and i can’t take it any longer. I get a $100 allowance through SR Max, but every single boot on there is waterproof. I’ll just use that for some summer work shoes when needed. 

Size 12 and I have worn regular width safety toe shoes/boot for the past 15 years. Either my foot has gotten wider, or I’ve been wearing too narrow of footwear. The insole pictured is from my old New Balance 412 shoes I’ve had for about 2 years. No wonder my feet hurt and cramp in the evenings. 

For reference, I’m sending back a pair of Wolverine Trader Wedge Leather/Canvas hybrid boots in extra wide. Still too narrow in the toe box and the inside ball of my foot rests on top of the welt. My foot must be wider than I think. 

Budget is preferably under $200.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[o0zso6n] (score 7, diepte 1 OP) I’ve heard mixed reviews on them. Either people love them or hate them. Mainly due to the soles. But I only weigh 185lbs and my job is medium duty. Worth checking out if they offer an unlined or at minimum non-waterproof. 

Thanks!
[o0zsv7s] (score 4, diepte 0) Jim Green
[o0zty1i] (score 3, diepte 1) Perry’s don’t come in safety toe
[o0zrz3k] (score 3, diepte 0) As much as I personally don’t care for them, keen Cincinnatis might be something worth trying on
[o109q0c] (score 2, diepte 2) My Keens are super comfortable but I had issues with sole delamination. They held up well otherwise and Keen was good about replacement. 

After my third replacement I bought a pair of wide Carolia Amp's. They are like slippers and have held up very well. They were just over 2 bills with their discount code.
[o14mrzj] (score 2, diepte 9 OP) Budget has went up a lot after today. I did try on a Cincinnati EE at Rural King. It’s still a little snug but it’s been the best by far. My toes move naturally while walking. It’s just HOT inside. 
If the Irish Setters Ashby was available on 3E they would probably work. Side of my toes rub in the 2E. Size 13 was too big. 

The Marin was the 2nd best comfortable option. They only had a 13 to try on, but there was plenty of toe room. Ugh
[o0zwyrl] (score 2, diepte 0) 14EEE+ here: 

I've had 2 pair of Duradero's, 1 for over a year and the other almost 3. I really like them. They marketed them as wide fit. Buckhannon comp toe, and their original that would then become buckhannon in soft toe. Both wedge sole but they have heeled versions as well. They are the best fit out of the box I've ever put on besides my redwing 953's.

They also include the first resole free. That was what sold me besides the width. They use meramac brand wedge soles, which is a reputable brand.(im a poor, so I go in depth if I gotta spend money)

I do Campground maintenance on a 765 acre lake and the only time im on concrete is when I walk into/out of the shop in the morning/end of day. Haven't even thought about a resole yet. Before that, was kitchen manager for high volume kitchen and on concrete all day. Both jobs they have held up excellent. 

Only reason I won't get another pair of safety toes is work provides redwings every 2 years.
[o106anl] (score 2, diepte 0) Duradero is what you want
[o11tzqw] (score 2, diepte 0) carolina AMP USA  or sarge usa
[o12fkmx] (score 2, diepte 0) Redwing 2476
[o1cs2j1] (score 2, diepte 1 OP) I’ve come to the conclusion that Keen wide or Red Wings King Toe H wide are what I need. Those have been the only ones I’ve tried on that keep my toes from touching the toe box.
[o0zj7vi] (score 1, diepte 0) I’m gonna second the Nicks/Franks/Whites. Specifically I’d say a pair of Whites Perry’s.
Also I’d recommend some good merino wool socks. Sounds counterproductive for sweaty feet but fine wool socks are temperature regulating and moisture wicking. My feet never get as sweaty or smell as bad at the end of the day when I wear good wool socks. In fact my socks mostly smell like the leather of my boots at the end of a workday.
[o1175h3] (score 1, diepte 2) Hmm I did not know that. Seems like a missed opportunity on their part. Point still stands about the socks though.
[o11gt0a] (score 1, diepte 3) It’s honestly a pain in the ass to certify safety toes. You can get the millwright and foreman is a safety toe. As well was packer and smokejumper and farmer rancher.
[o0zphvt] (score 1, diepte 0) under $200 is going to be the issue... if you can stretch it you feet will thank you.  if not, try eBay or shop sales but it is imperative that you know your size first, I can not emphasize this enough - go to a physical store and have your feet measured on a Brannok device, every boot will fit different but Brannok sizing will give a good baseline

I was looking for a unlined wedge sole safety toe boot and ultimately bought a pair of Thorogoods in EEE, I usually wear a EE but Thorogoods are notoriously narrow. 

there may be a Carolina option out there, maybe it was Danner... I seem to remember there was another option when I was looking but I was able to try the Thorogoods locally when I was buying so that is what I went with - actually I was only able to try on the EE's and knew they were going to be too narrow so I ordered the EEEs.

  
I have 12ish pairs of Red Wings that I wear casually so I gave them first shot and was completely unimpressed with their unlined wedge sole safety toe options.
[o0zs428] (score 1, diepte 1 OP) I plan to go to my local shoe store tomorrow and just start trying on boots. I’m starting to get the idea of just splurging and keeping them for years. I’m not super hard on boots and I’m only 185lbs. They carry Thorogoods, Red Wing, Carolina, Georgia and a bunch of others. I was just looking for some recommendations before I go in blind. I’ve been tied to my employer’s shoe program after they stopped giving vouchers to said local shoe store. I can’t take the crappy options any longer. 

I was working in an another city earlier this week and my coworker needed new boots so we stopped in a local store. I tried on several wide wedge boots from Ariat, Irish Setters, etc. None of them seemed to fit right width wise. I’m not sure how I’ve been wearing regular width shoes/boots this long. But my main issue is my 4th and pinky toe rubbing the safety toe. I resorted to my old New Balance’s recently only to realize I had worn holes on the inside of them exposed the safety toe. 

Thanks for the info!
[o13oxu1] (score 1, diepte 2) another thought - I have always ordered my safety toes 1/2 size larger to give feet a little more room to move
[o13r760] (score 1, diepte 3 OP) 12.5 is hard to find. 

FWIW, the Brunt Marin 13 felt great width wise but my heel was slipping.
Thorogood 12 3E was still too tight. I could feel the welt under the ball of my foot slightly. Toe box was extremely narrow too.
[o116yam] (score 1, diepte 3 OP) Good to know. Thank you
[o1261by] (score 1, diepte 4 OP) I will probably stay away from the Keens then unfortunately. I squat and bend to the knee often. Sounds like they probably won’t hold up to the flexing.
[o13dlfk] (score 1, diepte 2) Had one pair that was great and used for 3 years. Had a second pair where the sole broke down in less than a year. But very comfortable and wide shoes.
[o13gt1t] (score 1, diepte 3 OP) I’m currently trying on shoes. I don’t think I can handle the waterproof.
[o13h7tg] (score 1, diepte 4) They  are very warm. Try the liberty from keen. It’s a similar boot without the liner
[o13ndbm] (score 1, diepte 5 OP) Unfortunately they are waterproof lined too.
[o14i31h] (score 1, diepte 6) [the soft toe isn’t lined](https://www.keenfootwear.com/products/mens-liberty-6-soft-toe-leather-brown-birch)
[o14i8qt] (score 1, diepte 7 OP) Need safety toe unfortunately.
[o14kd6o] (score 1, diepte 8) Damn well I know brunt has an unlined comp toe Marin boot. Which is well within your budget.
[o3p8bts] (score 1, diepte 10) I’ve had 2 pairs of the Cincinnati and have lived them other than my feet being on fire in the Summer.  I am buying the keen liberty now.  Same great fit and room for wide feet but you can get them unlined so hopefully will be much cooler
[o3pg91s] (score 1, diepte 11 OP) I went with the San Jose WP. I bought a boot dryer, switched to merino wool socks, and started using foot cream antiperspirant. It has made a world of difference. While they get warm, my feet aren’t soaked after work. My boots are dry after about 6hrs on the dryer. 

The leather on these boots is way too soft though. 3rd day in and I have a 1/2” slice down to the aluminum toe from moving some equipment around. I’m definitely staying with Keen for the toe room. It’s a great feeling. Next boot will either be the Cincinnati or the Flint II.
[o1238b8] (score 1, diepte 1) Came here to say this. I have a pair of their soft toe boots, I think I’m going to get a pair of their safety toe. 

Any recommendations?
[o19x7d2] (score 1, diepte 1 OP) If they had the Razorback brown in size 12 I would buy them. Out of stock.
[o100cn7] (score 1, diepte 0) Up your budget she get into Nick’s, White’s, or Frank’s. The Patriot by Frank’s is around the $350 mark.
[o15jqnc] (score 1, diepte 1 OP) Any experience with them? Curious on sizing
[o15mmet] (score 1, diepte 2) Yep. They run wide almost a triple e width. I had a pair of their pull ons, and got them in my size wide because that’s what I normally wear. Way too big, sent them back for my size regular width, fits perfectly. Their return process is simple I love them. As the other poster said they use the merramac outsole, same one that’s on therogoods. Good quality for cheap boot prices
[o15o8k2] (score 1, diepte 3 OP) I tried on a pair of round toe Thorogoods today in 2E. Way too tight in the toe box and around the vamp area. Felt like the ball of my foot was very close to sitting on top of the welt. 
Do you have experience with Thorogood? If so, how similar are they to Thorogoods width? 
The reason I ask is every wide boot I tried on today felt snug, but my foot measures like a regular width.
[o165o3b] (score 1, diepte 4) I do, thorogoods run narrow. What they call a 2e is barely a regular width for me. I don’t care for thorogoods for that reason. They’re made very well though!
[o10pib2] (score 1, diepte 0) Ariat big rig. Just got mine and I love them.
[o114jyf] (score 1, diepte 0) Haven't tried them myself, but found them recommended on an older sub.

Caret's boots.

Barefoot style so they're zero drop, wide toe box. Come with safety toes, anti slip soles, etc.
[o11hs48] (score 1, diepte 0) I wear a 12 wide as well with a flat foot and I really liked a pair of thorogoods I had. Danner makes a good boot too if you’re going for a lower hiker style boot. I have timberland pro loggers right now and I don’t like them. Good luck on finding the right boots!
[o11icuv] (score 1, diepte 1 OP) I have a high arch. My main issue is my long toes. They rub the sides of the toe box. I’m borderline between widths I think. 

Definitely going to check out Thorogoods. 6” boot is what I’m going for. Better to buy better if they’ll last twice as long.
[o11jb8j] (score 1, diepte 2) Take a look at danners too. I have a pair of their 6” hiker style boots and I really like them.
[o126ajg] (score 1, diepte 3 OP) Thanks for the info
[o1cyja6] (score 1, diepte 1) Definitely
[o12en48] (score 1, diepte 0) Carolina AMP USA
[o12lg9n] (score 1, diepte 1 OP) Thank you! I just watch a long term review on these boots based on your comment. 

These might be the ones if the fit is right.
[o12w124] (score 1, diepte 2) I have been wearing them for almost a year doing warehouse work and office work and they are great hopefully redwing comes out with some more boots  like it
[o19y5sf] (score 1, diepte 3 OP) How’s the toe box on them? Average width? King Toe is H width is the only Red Wing that felt comfortable to me.
[o1a6cnn] (score 1, diepte 4) I had the Kingtoe boots in the past and I think the 2476 is generous in that aspect
[o1absrd] (score 1, diepte 5 OP) Good to know. Thanks
[o13odjs] (score 1, diepte 0 OP) Unfortunately the local shoe store had very limited options for unlined boots. They don’t carry Red Wings like they used to. 

I did find out that Thorogood 3E are still too narrow for me. A 4E would possibly work, but they said they don’t make a 4E. The only other option was the Brunt Marin. They only had a 13 to try on and my heel was slipping. They felt cheap.
[o14sadp] (score 1, diepte 0) Go to a local Red Wing store. Tell them your work boot preferences and how much you can spend. They will get you what you need, in a correct size, for your budget.
[o14svhz] (score 1, diepte 1 OP) 2 hours in any direction from me unfortunately. 

I tried on a pair of Irish Setter Ashbys in 2E. If they were a 3 or 4 E, they would probably work. It’s my 4th toe screwing me. Everything rubs the side of that toe. 

I may just order a pair of Red Wings in their widest size and go from there. I’m at a loss at this point.
[o14zz2i] (score 1, diepte 2) They go all the way to F in work line. Only folks that do unless you go custom like Nick's etc. That will cost you $700 plus
[o15bc7n] (score 1, diepte 3 OP) Okay maybe not that far. But like a 3 or 4 E. Don’t realize boots went that wide. 

The most frustrating part is that my foot measures barely above regular width. But actual fit in boots requires more space.
[o16i077] (score 1, diepte 0) Red Wing 2476 in the H width
[o16ie3g] (score 1, diepte 1 OP) Big toe box? Run true to size?

My feet felt the best in Keen Cincinnati but the waterproof lining is holding me back. Unless I invest in a boot dryer. At that point, I’m in Red Wing territory anyways.
[o18kwly] (score 1, diepte 0) i got a pair of redwing traction tred lites, they’re unlined, and they offer wide sizes, specifically wanted the unlined ones and to go down half a size to combat the extra room it gave me
[o19ryh1] (score 1, diepte 1 OP) The next time I’m out of town I’m making it a point to stop in a red wings store. Stopped by another hometown shoe store and I tried on the King Toes 11 in H width and it’s the only boot I’ve found so far that allows my toes to behave normally besides Keen. The boot was too short so I’d want to try an 11.5 or 12 before I pull the trigger. 
If their H width toe box is similar in the Tred Lite, that would be the boot for me.
[o19wpl8] (score 1, diepte 0 OP) Thanks for all the input and leads on boots. I’ve come to the conclusion that most all leather, unlined boots just don’t fit my foot (my 4th toe to be exact). Keen needs to make a Cincinnati safety toe unlined version. I’d buy it today. I have to have the anatomical shaped toe box. King Toes felt good too. 

I’ve settled on Keen San Jose. I tried on the Chelsea version and it is the only boot that allows my toes to move freely when I walk. Local boot store ordered me the lace up version for a significant discount over the online price. 

Jim Green is out of stock on my size for the Razorback brown color or I’d happily try them out.
[o1alafj] (score 1, diepte 0) You won't find many options in that price range. But the Red Wing (Irish setter) Ashby 83606 will be close. It fits wider than most boots. If you want a more premium experience, the Red Wing Model 2476 will be peak.
[o1apbgx] (score 1, diepte 1 OP) I already tried on the Ashby at RK. 4th toe still rubs size 12 EE. Size 13 EE is better in the toe, but boot is too long. Heel slips quite a bit. I almost bought a pair of Thorogoods today at local boot store. Size 13 EE for $219. But still just too tight. Pinky toe bulging out the side and same toe rubbing. Comfortable boot though otherwise. 

I’ve settled on Keen San Jose wide for now. My job is medium duty, walking/standing a lot. Local boot store ordered it for me at $40 lower than directly from Keen website. I will definitely be keeping that specific RW in mind.
[o1cp6zr] (score 1, diepte 0) Carolina does up to 4ee
[o1fy0aj] (score 1, diepte 0) The majority of work boots are actually made to fit wider feet better and there's plenty of brands that will accommodate the wider foot much better than the narrow foot even without going into the e or double e territory but you need to be able to put your foot in the boat don't order blindly
[o1guhv6] (score 1, diepte 1 OP) I went to 2 separate shoe stores and tried on dozens of boots. Unfortunately my options are limited. It’s the safety toe box issue for me. Hard to find one that allows my long 4th toe to splay out naturally when walking or even fit just standing. Thorogood 2E and Irish Setter Ashby 2E felt perfect in the ball, but still rubbed in the toe box. Keen wide or king toes RW are what I need for full comfort. Keen needs to make the Cincinnati in UNLINED safety toe, not just soft toe.
[o1h6ago] (score 1, diepte 0) i have a wide forfoot long toes and the great majority of steel toe boots causing my toes to cramp sizing up don't work but I have found Red Wing  work boots to have some generous toe room 
an ariat does have a work boot with what they call the king toe which is an extra wide and tall toe box
[o1h7bn5] (score 1, diepte 1 OP) Finally someone who understands the struggle lol
I was impressed with the toe room in the King Toes, just don’t want a lined boot. I need to check out their other boots in a style I like. Closest RW store is 2 hours in either direction.
[o65ai8v] (score 1, diepte 0) I can't go into any store and buy a steel toe boot that fit properly.

I tried to have a pair of work boots made at Nicks and they didn't have a wide enough steel-toe that would fit. Not ideal, had to have something and went with an ASTM Composite-toe which they have a wider version.  If only Nicks had a boot was a little bit wider for me. But I can get them stretched out a tiny bit which works for me. When I was able to wear a size 12 in my past, I didn't have it as hard as I do now. All be it a size 12 it was still difficult to find a steel-toe.

It's too bad I have not seen a real ASTM Steel-toe box that are wider.
[o65cxyj] (score 1, diepte 1 OP) I went with the Keen San Jose Aluminum toe. By far the best toe room I’ve found so far. They aren’t perfect and my foot isn’t wide enough for their wide width, but my toes are finally *mostly* free now. No more foot cramping in the evenings so far. 

I had to go with a size 13. I had my foot measured and I’m a 12.5. I wore 12 for as long as I can remember but at my age and walking barefoot around the house everyday apparently stretched my foot out some.
[o0ze4wo] (score 0, diepte 0) you are gonna need splurge for somethin like nicks franks or whites with needs like that
[o11hgvs] (score 0, diepte 3) Same thing happened to me. Soles on the keens lasted maybe 6 weeks.

=== THREAD mq2qdx ===
SUBREDDIT: r/nursing
DATUM: 2021-04-13  SCORE: 481  REACTIES: 51
TITEL: Where was the end of that tube—her feet???
POST (source_id=post):
(geen tekst)

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[gudj425] (score 278, diepte 0) “She’s got a 7.5 ETT, 85 at the teeth....”
[gudyqhp] (score 112, diepte 1) Quick glance at the monitor shows an 02 of 273% and a PEEP of 53.
[gudlqhe] (score 51, diepte 0) Did they intubate her orally with one of those super fucking long nasal tubes that only the (ENT?)OR has and also place it into her GI tract?
[gue27dv] (score 42, diepte 3) Based on the vent settings, it sounds like she has COVID.  Start nimbex and look out for a pneumo with that PEEP
[gudoquq] (score 40, diepte 0) Twist: he was actually a magician pulling his never-ending tube
[gudxjf5] (score 37, diepte 0) It was so clean and dry coming out.
[gudzgyq] (score 36, diepte 2) Rate of 80 and a TV of 3500 mL?
[guef864] (score 36, diepte 1) “Here for upsidedown enema”
[gue4iv3] (score 30, diepte 1) For the record she is a space alien
[gueextn] (score 28, diepte 0) You've never heard of an ororectal tube? Bypasses the whole digestive tract.
[guf6xzc] (score 27, diepte 1) She's making sounds that seem to use her vocal cords while they extubate, so it has to be in the GI. The length puts it somewhere in the jejunum. The hose is full of air or some other gas.

So I think they're inserting air to force flatulance. The tube bypasses the stomach, pancreas, and duodenum to decrease discomfort from gassy buildup refusing to move through sphincters.

I posit it may be direct application of pure oxygen to significantly reduce populations of anaerobic bacteria. Possibly C.diff.

Obviously, almost all gut bacteria are strict anaerobes, so this leaves the patient lacking in important flora. I propose that in a second stage of this treatment, a fecal transplant is performed. Luckily, this tube is already well-placed, so we only need to push a liquefied healthy stool through the tube. Perhaps this is why there are two flex hoses that intersect just before the mouth? One leading to O2 and the other goes to the giant poo pump?
[guf08ee] (score 22, diepte 2) A space alien in ARDS
[gue7ptn] (score 22, diepte 0) Accidental right ~~mainstem~~ popliteal artery intubation.
[gudzqgr] (score 19, diepte 0) Well, she is an alien 🤷🏻‍♂️
[gueluq6] (score 17, diepte 0) Gotta love dumb Hollywood medical tropes! The neck injection is my favorite.
[guef2lb] (score 12, diepte 0) Also, why isn’t anybody wearing gloves?? 🤮😂
[gueozuh] (score 11, diepte 1) Mine is the "Hollywood Shoulder Shot" that so many characters just brush off. You know the shoulder/upper chest has no good organs (lungs) or vessels (SCA/SCV) or nerves (brachial plexus) that can cause any trouble if punctured. And, it certainly wouldn't hurt when moving the affected arm after that! 

I cringe everytime I see that on screen.
[guea9pt] (score 9, diepte 4) Vt of 3500?? Best I can do is 350 with a PBW of 73 when laying flat and with a dangerously high Pplat
[gudtjcc] (score 8, diepte 0) Maybe she had angioedema and her airway was super swollen so they had to use a 6.0 and bury it?  I'm trying to give them the benefit of the doubt.
[guec0v0] (score 8, diepte 0) I've dropped shorter Dobhoff tubes.
[gue0avv] (score 6, diepte 3) Nah too low.
[guey0cc] (score 5, diepte 4) I think you are correct! I mostly watched the animated version but looks like her :)
[gudxp60] (score 5, diepte 0) Starfire didn't deserve this !
[gudznh1] (score 5, diepte 0) And they never remember the FUCKING filter!
[guet1wq] (score 4, diepte 2) lol some context I suppose
[guexo99] (score 4, diepte 3) It's Starfire from the show Titans (Teen Titans). She's from space.
[gue682h] (score 4, diepte 0) u/savevideo
[guem88p] (score 4, diepte 0) Lol the bite guard she has in is the one used for upper endoscopic procedures
[guetp3e] (score 3, diepte 5) Driving pressure 100... that's okay, right?
[gueu0sj] (score 3, diepte 6) I mean with such a long tube maybe it is needed 😂
[guf8uox] (score 3, diepte 2) Now that is a thorough analysis!
[guf9hnl] (score 3, diepte 2) just wow
[gug69xr] (score 3, diepte 2) How is your theory affected by the information that she has 9 stomachs
[gught1s] (score 3, diepte 4) I think serial
[gueo6un] (score 3, diepte 1) And mine always ended up in the jejunum.
[guf2455] (score 3, diepte 0) It went through all 18 feet of her intestines. Colonoscopy from an esophageal approach
[guncj3y] (score 2, diepte 5) Oh man. I'll bet the first stomach is basically a gizzard to help with initial mechanical crushing of whole foods.

Starfire totally sits around eating rocks to aid her digestion.
[guegedv] (score 2, diepte 0) shouldnt you extubate high HOB?  otherwise totally accurate
[guepacs] (score 2, diepte 0) LOL is this the new teen titans? That looks like the actress that plays Starfire with the 80 ft tube.
[guf8b75] (score 1, diepte 2) 🤣🤣🤣🤣
[gugfw9h] (score 1, diepte 3) Serial or parallel?
[gul5qov] (score 1, diepte 4) Okay on further consideration, there was an episode where her nine stomachs enabled her to regurgitate a psychoactive pie without becoming impaired, so I'm thinking they are serial and each one has a different purpose, like there is little to no absorptive capability in the first stomach. The Tamaranean method of gulping food very fast while barely chewing it also makes me lean toward the necessity for a long digestive process, and not parallel stomachs.
[guf1nt7] (score 1, diepte 1) Hahah!
That was my reasoning as well lol
[gugotqj] (score 1, diepte 2) Same
[gue68ik] (score 1, diepte 1) ###[View link](https://redditsave.com/info?url=/r/nursing/comments/mq2qdx/where_was_the_end_of_that_tubeher_feet/)


 --- 
 [**Info**](https://np.reddit.com/user/SaveVideo/comments/jv323v/info/)&#32;|&#32; [**Feedback**](https://np.reddit.com/message/compose/?to=Kryptonh&subject=Feedback for savevideo)&#32;|&#32;[**Donate**](https://ko-fi.com/getvideo) &#32;|&#32; [**DMCA**](https://np.reddit.com/message/compose/?to=Kryptonh&subject=Content removal request for savevideo&message=https://np.reddit.com//r/nursing/comments/mq2qdx/where_was_the_end_of_that_tubeher_feet/)
[gufrgsy] (score 1, diepte 2) Good bot.
[gug12us] (score 1, diepte 2) That means I need to advance it further, right? Don't call rad again, I got this.
[guefx4d] (score 1, diepte 0) omg i cracked up
[gufjr5i] (score 1, diepte 0) Man rgb is everywhere in the future
[guh125h] (score 1, diepte 0) She's got a huuuuuge set of lungs!
[gx9nnjr] (score 1, diepte 0) I woke up mid surgery and pulled one out once. It felt as though it was that deep.

=== THREAD 1giod6d ===
SUBREDDIT: r/pharmacy
DATUM: 2024-11-03  SCORE: 26  REACTIES: 51
TITEL: Best shoes for tired feet? 
POST (source_id=post):
Hi there!
I'm a student (23/F)  graduating this year, and I'm starting a 6 month internship in community/hospital pharmacy in June. 
Anyone have any tips to maximize comfort  during 8-9 hour shifts? I will be standing around 90% of the time (I will splurge on medical grade compression socks btw), so I wanted to know if anyone knows of comfortable shoes that will not kill my feet, and that are cute, if possible. I was thinking of getting some trainers, but I'm unsure on what I should look for, or whether or not there are better options. 
I don't know if it's relevant but I'm European, so if anyone has suggestions on European brands that would help a lot too. 
Thank you so much!

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[lv6suw6] (score 41, diepte 0) * 2 pairs of Adidas Ultraboost 24, rotate them everyday so the other can decompress

* Compression socks

* Dr. Scholl's sole inserts for every pair of shoe
[lv6u3bo] (score 32, diepte 0) Been a pharmacist 20 years, may sound crazy, but about 5 years ago I switched to barefoot shoes.  First couple of weeks was rough, now I have zero foot pain.  I buy the Xero brand, sizing works well for me and they look "normal" so to speak.
[lv6vdw6] (score 28, diepte 0) I started wearing hokas and never looked back
[lv6spgr] (score 23, diepte 0) Not European but if hoka is a thing there, it’s a great brand of shoes. Super light weight and good cushion
[lv6yrbf] (score 19, diepte 0) ASICS gel nimbus 25.
[lv75vlm] (score 11, diepte 0) Been using both Hoka and ON shoes, both are good
[lv73nzr] (score 10, diepte 1) A friend of mine switches shoes halfway through his shift.
[lv79823] (score 8, diepte 1) I started bying ASICS, 2 pairs at a time so I can alternate days. I'm due for new ones, usually I get about a year out of 2 pair. Depending on the condition,  old ones turn into street shoes or lawn mowing shoes😉
[lv74wsg] (score 8, diepte 0) Hokas
[lv7ynel] (score 7, diepte 1) Second the barefoot. Let’s your feet spread and feel the ground; develops the muscles in your foot and lets them respond to the floor.

I’ve had Vivobarefoot and Xero; both are great!
[lv754c3] (score 6, diepte 0) Brooks Ghost, spendy but best shoes ever
[lv73wji] (score 5, diepte 0) I wear Sketchers GoWalk. They have ones that look like regular shoes too. Some nurses clued me in when I was first starting rotations and they are a godsend.

That and actively running to build up my leg strength takes a lot of pain away from standing all day.
[lv76l4j] (score 5, diepte 0) I tried several brands over the last decade and Hokas have been the best for my feet. I believe the kind I have is the Hoka Challenger 7. I have two pairs I rotate between
[lv8rg26] (score 5, diepte 0) Birkenstocks! I worked in a LTC in one spot most of the day for 10 years. Cement floor with a thin layer of carpet. Feet never hurt. Now I’m in a smaller hospital setting getting about 6 miles a day and it’s the same, never hurt with the birks. I did Disney in them too.
[lv89obl] (score 4, diepte 3) What evidence do you have they make your footweaker
[lv6zl4x] (score 4, diepte 0) Honestly I buy nice moldable insoles and cheap shoes.thst and compression socks and I'm good (I am compounding so I stand in one place for my whole shift).
[lv7cwai] (score 4, diepte 0) Everyone has great suggestions. But I would recommend going to a shoe store (depending on where you are, but ex Road Runner, Lucky Feet) and getting a free foot eval done. They check how you stand/where you put pressure, how you walk, etc. then they will tell you the types of shoes you should consider for your specific needs.
[lv7z4n5] (score 3, diepte 2) I have no doubt the highly supportive shoes over time just make your foot weaker which leads to more problems long term.  There are people who need orthopedic support no doubt, but that is a very small % of the population overall.
[lv8at87] (score 3, diepte 0) I’ve been working retail for over 30 years (part-time). I love sketchers. They are lightweight. I used to wear danskos many years ago but they are heavy shoes. I think they might be lighter now. Buy a couple pair of different shoes and alternate. If the insoles come out, I put my own Smart Feet insoles in.
[lv8xpse] (score 3, diepte 0) I work outpatient hospital and OG Danskos were life changing for me. I wore my first pair literally until they fell apart. 

I'm on my 2nd pair now and the fit isn't as good so I'm alternating them with Skechers Max Cushion whatever kicks. I might actually take some of the other recommendations on here for a better alternative sneaker.
[lv929o9] (score 2, diepte 1) +1 on the ultraboost
[lv7t9hh] (score 2, diepte 1) I just recently did the same and bought a pair of xero. I don't stand every day (clinic gig) but even the days that I do I haven't noticed any worsening of for fatigue. I stopped standing on the squishy mats too.
[lvb7zf5] (score 2, diepte 1) 20 million nurses can't be wrong!
[lv77qcj] (score 2, diepte 0) I love my sketchers cloud foam! so much when my last pair died I ordered the same pair
[lv7mjha] (score 2, diepte 0) I really liked naot brand shoes- I have long thin feet and they fit my foot well
[lv7tmcc] (score 2, diepte 0) I don’t have any European brand recommendations, but I will let you know that, unfortunately, style and comfort generally not synonymous. The only shoes I can wear for my 12 hour shifts are Dansko XP Pro clogs which are not pretty. Otherwise I rotate between Cloud Ons and orthotic Hokas, both with inserts.
[lv8ocgr] (score 2, diepte 0) Hoka Bondi sr. Trust me
[lv9j7o0] (score 2, diepte 0) ON cloudmonsters + compression socks + PowerStep insoles
[lv9qklu] (score 2, diepte 1) 2nd anything rockport
[lva393s] (score 2, diepte 0) Hokas and Altras are what I use. I didn't like the ultraboosts because it had to much of a heel drop.
[lvadaqq] (score 2, diepte 0) People will say Hokas and they’re good for walking and stuff but mine do hurt my feet quite a bit 😖 right now I use some pumas + compression socks and they’re much better than hokas + compression socks imo
[lvcmyxc] (score 2, diepte 0) Best advice I can give is go to a running store and have them fit you, watch you walk, stand, etc.  I did that 20 years ago and they fit me with asics. It’s now all I wear and never would have considered them prior.
[lv95nc0] (score 1, diepte 1) I had these, but switched to asics gel nimbus cuz they’re very similar but waaaaay softer! Add in some metatarsal support insoles and ur GOLDEN
[lv7zgko] (score 1, diepte 3) Yeah I'm coming around to that finally.
[lvb1088] (score 1, diepte 1) Seconded. All the cushy sneakers in the world do not compare to my Altras
[lv8gvhp] (score 1, diepte 2) I’m a runner and I love asics for running as well. The nimbus 25s started off as running shoes but I sized up half a size in those. Put 120 miles on them as I really wanted to make them work but got a blood blister every time. Even with 120 miles on them, they feel great at work. 

And yes, my old running pairs become walking/casual wear too.
[lv7s7zv] (score 1, diepte 0) I swear by crocs and compression socks
[lv7udw4] (score 1, diepte 0) I went through 100s of shoes and inserts and the only thing thing that works for me is adidas sambas.
[lv83o4x] (score 1, diepte 0) On cloud shoes are great as well
[lv95d4m] (score 1, diepte 0) Asics gel nimbus!!!!!!!!!!!!!!
[lv9ibo8] (score 1, diepte 0) Crocs
[lv9miwi] (score 1, diepte 0) I’ve worn rockport slip dress showed for 15 years no problems. https://www.rockport.com/products/rockport-style-leader-bike-toe-slip-on-new-brown-gradient-inf84-jta63?
[lv9z2y7] (score 1, diepte 2) Black Friday coming soon time to load up for the year! 😆
[lv9nfjh] (score 1, diepte 0) Key for me was adding a small heel cup to whatever shoe. Game changer for achilles tendonitis and even back pain.
[lv9utgu] (score 1, diepte 0) I’ve been using Hokas as my primary running shoe since 2016. I have several pairs and I rotate them all based on last time I ran or worked and I just use the same shoes in rotation. I still get fatigue a good 8 hours into the 12 hour day but if I’m busy enough that if I can’t sit for a few minutes I won’t notice haha.
[lvaimga] (score 1, diepte 0) I like Dansko.
[lvcgoz1] (score 1, diepte 0) On cloud are extremely comfortable
[lvd3h9s] (score 1, diepte 0) I use on clouds and have been very happy with them. I know friends who wear hokas. My advice is to look up best shoes for nurses and that will give you the latest styles and brands that will be great for your feet.
[lvebicp] (score 1, diepte 0) I wore Ons for a few years and i feel like they messed up my feet. What felt like metatarsals popping around while walking after taking them off. Has anyone else had this happen? My feet are wide and I think this may have to do with it. But never had that happen with any other shoes. I was so easily sold on them because i thought they looked cool.
[lvelu6d] (score 1, diepte 0) Nike Pegasus work best for me so far. I haven't tried HOKA yet, but all the issues I had before switching to Pegasus are gone now and if its not broke... I also typically buy the men's because they are wider.
[lvfsacb] (score 1, diepte 0) I’ve heard good things about hokas. 
I wore allbirds for several years… rotated between three different colors
Now I have brooks which have been great even working through my pregnancy and the associated weight gain

Fair warning you will probably want to replace your shoes (or the insoles) every 6 months or so

=== THREAD 18l8ybd ===
SUBREDDIT: r/ems
DATUM: 2023-12-18  SCORE: 26  REACTIES: 51
TITEL: Looking after your feet. What boots have you found that are really bloody good?
POST (source_id=post):
Special shout out to Aussie ambos on this one for local stock advice, but not averse to ordering from overseas. I've absolutely wrecked my ankle this year and have only just recently recovered and got back on road. Interested to hear from fellow ambos who are in a similar spot who have found some really good boots or anything else that have changed the game in terms of comfort.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[kdw2djy] (score 39, diepte 0) Haix (Europe), Danner(USA), or Redback (Aus). Really the only right answers.
[kdwfta5] (score 22, diepte 2) Red backs are comfy and durable, but definitely not “sturdy”. I recommend EMS break room snacks until cankles are achieved
[kdw5gf2] (score 19, diepte 1) My partner broke her ankle in Redbacks.  I use Haix 8" with the front zipper.
[kdwt831] (score 14, diepte 0) Haix or Danner. I don’t give a fuck how long your 5.11’s lasted you if you’re 140 pounds and run IFT. Haix or Danner.
[kdwb8e7] (score 12, diepte 0) All in on Haix
[kdxdmvk] (score 7, diepte 1) My job in the US bought us Haix. I liked them a lot. 

Unfortunately, I got fired. So no more fancy work boots. 

Or having a job. That’s probably more important.
[kdywpjm] (score 6, diepte 1) I have had all three tho the Danners are my wildland boots.


Haix are heavy and get hot, but comfy. I’d probably wear them more often, especially in the winter, if I worked somewhere where it was regularly below freezing. 


I default to the Redbacks as they’re cooler and easier to walk my laps in them in between calls.
[kdw450h] (score 6, diepte 0) https://www.reddit.com/r/ems/comments/tey2xl/advice_for_anyone_who_needs_a_good_pair_of_ems/
[kdwu0bl] (score 5, diepte 0) I wear Haix now mostly because I get them issued with my uniform but before we got that as a part of our contract I was wearing Danners and loving them
[kdywbw5] (score 4, diepte 3) Too real
[kdx2d2k] (score 4, diepte 0) I really like my redbacks if I'm working on a box but I ran my danners if there was a chance I would have to actually step off the pavement for any reason.  8-in upper with ladder laces pulled tight makes it so you will lose the leg before you roll an ankle.

One of the things I learned from hiking is that the way you lace your boots can totally change the fit and the way that everything flexes.

The timberland pro insoles are so comfy that I put them into everything. Even my dress shoes have a set. I had pretty bad plantar fasciitis a few years back and they are a lifesaver if you're standing on your feet all day.

I have an Epsom salt soak about once a week and run smartwool socks.

I'd also really recommend investing 50 bucks into a good Peet boot dryer. I don't like the fancy one with the timer on it I just got the passive dryer that stays on when it's plugged in. It also has attachments for gloves that keeps them toasty and stops some stink from setting in. No moisture after a day means no bacteria and that keeps things from falling apart on an expensive set of boots where the welt delaminates and can't be resoled.

A set of boots normally will get me about 2 years and I tend to replace the insoles once a year to keep it fresh.

I have had a boot allowance for about a decade and have worn just about every type.
[kdwiq3a] (score 3, diepte 2) Always my fear rolling my shit in my Redbacks. They are some very nice boots and I have gone two years without issues.
[kdw6di3] (score 3, diepte 0) Merrell side zips for the win!
[kdwr8xs] (score 3, diepte 1) Merrell makes tactical boots? Man, i am going looking now as I'll be needing a new pair next year. TY.
[kdzbugf] (score 3, diepte 2) I couldn't get a set in my size last time I was buying a pair, but they seem light and comfortable for people in my department that had them.  

My only gripe about the danners is that they were really hot.
[kdxatbz] (score 3, diepte 0) Red wing has some good options if I recall correctly, they had good re-sole options and the guy told me replacement laces were free. After a 12 hr I could still feel all of my toes and I continue to wear them hiking even now that I’m out of ems. 

Not sure which ones I had, but the arch support in them was really good (I have high arches)
[kdw585b] (score 2, diepte 0) I love my garmonts.
[kdybidd] (score 2, diepte 2) If there's a Merrell Outlet store you get a decent discount with your first responder card!!
[kdwc06k] (score 2, diepte 1) Engelbert Strauss.
[kdwshiq] (score 2, diepte 0) UnderArmour boots not bad
[kdxcrpj] (score 2, diepte 1) Where are you working that issues Haix? Nowhere I’ve worked have those in the budget!
[kdz2a9u] (score 2, diepte 1) Whattya think about Haix in comparison to Danner and others? I haven't had the chance to try many types of boots yet other than a pair of rocky first meds (which were okayish until they werent)
[kdztcuv] (score 2, diepte 1) 2nd this. They only offer lace up though. They have a subsidiary company that makes an EMS boot but it isn't "redwing". Love the boots tho.
[kdxf7gr] (score 2, diepte 0) In about 90% of germany are Haix standard issue. To be precise the AirPower XR1. They are nice boots which can last years if maintained properly. 
They come in a version for women too!

I personally find them comfortable and easy to handle. But don‘t count on the promised grip on the ground too much. They may have slightly more grip than average but they can only do so much.
[kdzt6v1] (score 2, diepte 1) I bought a pair they lasted 3 years of private EMS and 2 of fire based. Bought my second pair and they fell apart in under a year. 5.11 has gone to shit IMO
[kdyfr0k] (score 2, diepte 0) Docs
[kdzkjng] (score 2, diepte 0) 5.11 did me right and I have a fibrous non-union in my foot, but it'll really just come down to what fits you. Try a bunch of different brands on. Find a fit.
[ke0ony7] (score 2, diepte 0) Blundstone are the most comfortable boots I’ve ever worn. No idea if they’re available overseas, but worth a look.
[kdzipvb] (score 1, diepte 1) I wore merrells for a long time and they were very comfortable from the start, I wear Haix now and they’re taking a hot minute to break in but overall very good quality
[ke2mkqp] (score 1, diepte 1) Xr 2 gang gang
[kdwble9] (score 1, diepte 0) Used ta have Haix change for Engelhardt https://www.engelbert-strauss.ch/fr/chaussures-de-securite-s3/s3-chaussures-hautes-de-securite-e-s-kastra-ii-mid-1302040-93964-1.html?refcode=CHfrpla18&gad_source=1&gclid=EAIaIQobChMI6bectJ-ZgwMV5IxoCR2FbAINEAQYBCABEgLXlvD_BwE
[kdwha2e] (score 1, diepte 0) Thorogood.
[kdwy9ik] (score 1, diepte 0) Rather than just the boots, I’d recommend looking into shoe liners. Z-liners have been a game changer for me in terms of arch support. Highly recommend trying.
[kdx4p37] (score 1, diepte 0) Redback emergency boots are 8” and super comfortable with zipper laces.
[kdztx7i] (score 1, diepte 2) Mine are side zip! I had to go to two different stores to find them, and it was a few years back but I still think they sell that style. They didn’t have anything in women’s though, just men’s. Thankfully they had my size. Would’ve preferred a taller boot but for what they were I loved them (and still do)
[kdxf1j6] (score 1, diepte 0) Solomon jungle boots. Good looking and extremely comfortable and functional along with their lace lock system you don’t have to worry about them coming in tied
[kdxhisv] (score 1, diepte 0) I’m really happy with my Salomon & Danner
[kdxmc2x] (score 1, diepte 0) Are any of these good for wide feet/high arches? Ive tried blundstone, 511, and walmart specials with now luck.
[kdy0ty6] (score 1, diepte 0) 5.11 ATACS. Been wearing them for years. Very comfortable and lasting.
[ke0ph1m] (score 1, diepte 2) The only things 5.11 does okay are pants and I haven't had to stock up in a couple of years, so those could be trash now too.
[kdyx1r6] (score 1, diepte 0) LAPG 8in
[kdyx5n3] (score 1, diepte 0) Keen hiking boots
[kdz3l72] (score 1, diepte 0) Currently using Rocky (Portland 6"). Comfort is great, zero sole separation thus far, and I can't recall the last surface I slipped on. Soft toe though
[kdzjvfz] (score 1, diepte 0) Haix all day every day
[kdzprwj] (score 1, diepte 0) I’ve used my Danners for years and loved them. recently bought some Redbacks; the laceless slip ons. They single handedly eliminated foot smell and improved comfort.
[ke045ka] (score 1, diepte 0) Haix. Lasted me many many years. 

I’m trying out new Carhart boots now. Very comfortable, 8 inchers. We’ll see how long they last, while I send my Haix in for resoles lol
[ke060zp] (score 1, diepte 0) Merrill makes some good ones - the non polishable ones. They're basically soft hiking boots painted black. 
Had mine for ~4 years and they look barely a year old.
[ke0g02c] (score 1, diepte 0) I’m a big fan of the Garmont T8. Originally came to them while in green and I’ve carried them over to wearing teal. They’re comfy as anything, weigh less than a pair of RM’s, last forever and have speed laces. 

I’m not a fan of the generic magnums/side zip boots that invariably end up falling apart and recommend the T8’s as the best I’ve ever worn. 

https://militaryshop.com.au/products/field-gear/garmont-t8-le-boot-black/
[ke0xnni] (score 1, diepte 0) rocky's are the shit
[ke13ppw] (score 1, diepte 0) Cannot believe no one has mentioned Alt-Berg
[ke15p8c] (score 1, diepte 0) Haix.  I thought my previous Danners were fine, but my Haix boots are holding up much better.  They did take  longer than most to break-in, but it's been worth it.
[ke1ms4m] (score 1, diepte 0) I wore Nicks insulated wildland fire boots during the one winter I worked EMS. They were comfortable to stand in, worked fine for driving large vehicles, provided plenty of ankle support. I was hiking in them and took a wrong step, ankle went sideways and it felt like my boot grabbed me and tightened and saved me from a broken ankle. They are heavy though, and expensive. But they last forever.
[ke1nxsb] (score 1, diepte 0) I have a pair of new-ish Danner side zips that I really like. Only complaint is that the side zip doesn’t open up enough for me to get my clown feet out of the shoe and I still have to untie them every time.  
  
I also got a solid 2.5 years out of some 5.11s but they didn’t have any toe protection and I felt like I was tempting fate.
[ke2ktw1] (score 1, diepte 0) I've owned 5.11s, Danners, and Haix. Right out the box, 5.11s were comfortable as hell, but didnt' last a year, so durability sucks. Danners, never got them to break in even after wearing it for over a year. Solid boot, but in my case with wider feet, uncomfortable. 

Haix easily has been my favorite boot and i've been rocking the same pair for over 8 years. You will sweat a bit (waterproof), but a good pair of socks will help you out. Didn't feel like it needed much of a break in period, and the comfort was pretty good. It is a heavier boot, so if you prefer something lighter Haix might not be the best bet. But they have worked for me. I bought the factory seconds to save some money and I could not tell at all where the defects were.
[ke2mia7] (score 1, diepte 0) Haix Airpower XR-2's. Outrageously comfy once you break em in. Only thing that matches the comfort is their price, they're Hella expensive but I found they're worth every penny
[ke2t81a] (score 1, diepte 0) Bates. I have the 8 inch side zip. My original pair looks almost brand new, been wearing them for 3.5 years now. Got a second pair for Christmas last year to alternate between the two.

I replaced the insoles with something a little more padded, but otherwise they rock. I have the steel toe type and they've come in handy often. Love them.
[ke2xr6l] (score 1, diepte 0) Danner Tachyon GTX boots. Lightweight and waterproof, which is a god send in Texas.
[kdwwcph] (score -3, diepte 0) Doc Martens, industrials best boots ever.

