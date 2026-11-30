# Label-batch batch_0189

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
Schrijf het resultaat naar `batch_0189.labels.json` in dezelfde map, als JSON-lijst:
`[{"post_id": "...", "label": {...ThreadLabel...}}, ...]`, één item per thread
(3 threads: 1tpj6et, 1hsq85x, 1nzz23g).
Importeer daarna met: `python -m vocscraper import-labels`

=== THREAD 1tpj6et ===
SUBREDDIT: r/Hypermobility
DATUM: 2026-05-27  SCORE: 76  REACTIES: 55
TITEL: Super Niche Ask - Foot wear for Alt Baddies with Hypermobility, wide feets and high arches.
POST (source_id=post):
I currently usually wear high top converse or doc martens as my go to shoes. I love a high top because I feel it gives me the ankle stability I need. But my PT pointed out I need a more supportive shoe. I have high arches so without support, my feet like buckle inwards. My feet are on the wider side as well. Any shoe brands, or inserts that people have had success with? 

Qualities:

High Top

Arch Support

Wide Foot Friendly

Style:

Black, pretty much anything a witch or emo would wear

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[oo9wunt] (score 78, diepte 0) Good luck with finding supportive AND stylish shoes lol. Adding insoles to your favorite styles or switching to better supporting shoes and giving up on the "look" is about the only ways I've found.
[oo96kn0] (score 37, diepte 0) I either wear vans high tops or dr martens with an insole in it, I found that adding the insole in my boots has made a world of difference!
[oo9ncvt] (score 19, diepte 0) If you had high arches, your feet wouldnt buckle inwards, that means your arch is collapsing upon pressure. Best thing long term is walking barefeet sometimes, doing toe strengthening and calf raises.
[oobfy2y] (score 17, diepte 2) What sucks about Hypermobility is that because it’s a spectrum it varies so much from person to person. I’m not saying people shouldn’t do this but I would say to do to podiatrist first. I was about to go this route myself because my feet do cause a lot of problems. When I started looking into these (and zero drop shoes in general) a lot of what I read said to be really careful with Hypermobility because it absolutely helps some people but because feet are so complex and have so many moving parts, it can also cause more problems in certain people. 

It’s just hard to find a podiatrist that has a lot of experience with Hypermobility and that is willing to listen. The only negative doctor experience I’ve had since being diagnosed was a podiatrist who was the highest rated one in my area and that I waited months to see. She definitely didn’t believe me even after I showed her my diagnosis from my orthopedic doctor and she essentially just said “well, you’re in your 30s so there’s not much we can do.” She used the analogy of a dog that runs in the same circles in a backyard and wears down the grass. It was very annoying because she might have seen me for like 15 minutes total.
[oo9bult] (score 12, diepte 0) I’m a bit more tech wear than goth but I live in my Dr Martens combs tech utility boots or my adidas terrex hiking boots. Both I think would be good for wide feet and supportive enough.
[ooa5m0i] (score 12, diepte 1) This. As someone with hypermobility, I wear barefoot shoes whenever I can. 

Any type of sustained support for any body part is actually the enemy when you're hyper mobile.
[oobin9r] (score 10, diepte 2) I used to have this frame of mind but then I thought of I'd be willing to wear a wrist brace why am I so agaisnt foot support?
[oo9bvwp] (score 7, diepte 2) They fit them, they’re a bit more snug, but honestly it helps with the feeling like my foot/ankle is more stable
[ooe9dvg] (score 7, diepte 1 OP) This is just completely untrue that my feet wouldn't buckle inwards with high arches, hypermobility can effect any and all ligaments in your body including the multiple ligaments in the arch of your foot. I think I trust my PT with a decade of specializing in Hypermobility to make that assessment. My feet are probably the strongest part of my body, I'm a skater and work and stretch them constantly and I still struggle with hypermobility in my ankle and feet.
[oo9poot] (score 7, diepte 0) I have had the best luck with Orthofeet, the shoes hold up, I just have a basic black lace up but they've been great
[ooaarkd] (score 7, diepte 0) Custom orthotics os the way to go. My insurance covers some of the cost so I get a new pair after I hit my insurance out
of pocket limit for the year, and they’re “free.” Dromedaris boots might work for
you as well.
[oob8qkh] (score 6, diepte 0) I have witchy style, hypermobility, and wide feet and I have to wear very supportive shoes due to having Morton's toes and a penchant for walking for hours on end. I'm not 100% sure about the arches but I am obsessed with the Sorel Revel Ave Mary Janes in black. They are genuinely as comfortable as sneakers inside and pass as "real" shoes. I'm not 100% sure about the arches but I imagine you could put in insoles if needed. I know they're no longer available on the Sorel site but you can still buy them elsewhere, which I did to get backup pairs for when I eventually wear out my current pair. I also have their Ona Ave boots in black for better ankle support / wet weather but they aren't quite as comfortable.
[ooevqzy] (score 5, diepte 2) I buy wide vans to give my toes extra room and make the insole fit in there a bit better. Ive done it with standard width as well and it worked ok but made my toes feel a little crowded
[ooevi2z] (score 4, diepte 1) this is the way.
[oo97m5n] (score 3, diepte 1) Do the insoles fit in the vans?
[oo9c31v] (score 3, diepte 3) I'll have to give this a try! Thanks!
[ooe9pb8] (score 3, diepte 2) I want to add a small caveat to this because I agree — SUSTAINED support is the enemy because it will cause that part of your body to weaken even further.

However, the only time it’s appropriate is when you’re in a flare/that area of the body is significantly “irritated”/fatigued/angry. At that point you switch to more support in order to not continue to over stress your stabilizers and nervous system. 

It’s a delicate and very annoying balance to maintain.
[oo9yhjn] (score 3, diepte 0) Look into getting custom orthotic insoles or other aids. High arches often need specialized support.
[oobfd01] (score 3, diepte 0) I get jungle boots. They are also like security guard shoes. Supports and stabilizes my ankles and then I get Dr shols inserts and put them on top of the inserts that are in there.
[oofozd0] (score 2, diepte 2) My insoles fit in my high top DCs.
[oonvxmk] (score 2, diepte 1) Second this! My orthotist actually prescribed docs for my wide feet, high arches, pronation, and hypermobility. They’re the most supportive shoes I’ve ever worn and keep my ankles pretty straight :)

It probably helps that I wear them with custom orthotics, though!
[ool46n6] (score 2, diepte 3) Thats the thing tho, I'm talking about sustained support. Its one thing to use a wrist brace here and there for certain activities or when you've tired it out doing something, but I imagine you're not wearing it every waking moment. That is what ruins us
[ool54oj] (score 2, diepte 5) Yes, but if they're not wearing shoes, they probably aren't moving much either, so it doesn't count for much at all.
[ooej8fc] (score 2, diepte 1) I went down this route and yeah sadly i now require surgery womp womp. I have regrets lol. the toe strengthening and calf raises are real tho and good advice
[ooe83ia] (score 2, diepte 1 OP) Thank you!
[ooh3qpu] (score 2, diepte 1) Came here to say Taos. Looks like they only make one hightop sneaker, but their boots might fit the bill. They're not cheap but the arch support is great and they come in wide.
[ooarmdm] (score 2, diepte 0) Are you me? I have the same trouble with my feet and I recently bought [these sneakers](https://a.co/d/0b0TOky2) (I don’t think they are cute, but they work), and added the highest [arch supports](https://a.co/d/01TPJLBp) I could find. I also prefer high tops, but I’ve started using kinesiology tape to help with arch/ankle/knee stability and that combination has been really helpful for minimizing the daily pain.
[ooatqg3] (score 2, diepte 0) FitFlop
[oobk42u] (score 2, diepte 0) Honestly, the only thing I can wear are barefoot shoes. My Paper Krane high tops have honestly changed my life and my pain is gone and my joints are so much more stable for it.
[ooe7z3j] (score 2, diepte 1 OP) I did get a pair of barefoot shoes, Rutsus. But they do not have any arch support and I got an immediate no from my PT when she saw me walking in them and noticed by foot collapsing inward.
[oobslg8] (score 2, diepte 0) I live in 3 pairs of shoes. Fitflop Neo-D-Hyker chelsea boots. Hoka bondi8 trainers. One specific pair of bouncy sliders i bought from primark years ago and cannot find again.
Anything else causes pain in my arches, my knees, my hips, and my back. 
Good luck finding something that works 🩷
[oodz2cy] (score 2, diepte 0) Birkenstocks forever and always and only those. I also WFH and the only non Birkenstock shoes I own are trail/outdoor shoes sooo. My PT (who specializes in hypermobile patients) told me that she noticed that like 80% of her hsd/hEDS patients all wear birks and we all report that it just happened. It was never a recommendation. No other hypermobile peeps put us on it. But we all independently flocked to birks. 


I also am a chronically barefoot, no socks autistic woman so like ...birks are the closest I can get to being barefoot while still being socially acceptable. I do have a pair of boots from Birkenstock too and they're like Frankenstein stompers and I love them. They're nice when it's cold or rainy
[oo9g1qc] (score 1, diepte 0) Been having to use On cloudrunners lately, but I have wide feet and low arches.
[ool4fbg] (score 1, diepte 4) Fair but most people don't wear their shoes 24/7
[op21avt] (score 1, diepte 4) So, wearing supportive shoes does not ruin anything. Yes having extra support that is unnecessary can cause some weakening and wearing them long term is not going to solve any issues of foot weakness.

But please do not say it “ruins us” it makes it sound like people who genuinely need orthotics are making bad decisions.  It should be part of the plan not the whole plan, but demonizing a genuine medical device is not the way.
[oovbz46] (score 1, diepte 3) Very well said!
[ooivcso] (score 1, diepte 2) Which route sorry?
[op202e8] (score 1, diepte 1) There are so many reasons why someone’s feet would buckle inwards, from the angle of tibia or which part of the foot is hyper mobile.  You have to see someone actual foot and how they move.
[oofg65j] (score 1, diepte 1) I’ve also loved my orthofeet! I have literally won my sneakers every day since purchasing. Decent range of styles too!
[ooa2q0p] (score 1, diepte 0) I’ve had good luck with Fulton inserts for my docs.
[ooaadsc] (score 1, diepte 0) they're not high top but look into skechers jammers. they've got that chunky sole look and they're even safe to wear for work (slip resistant, electrical hazard resistant) they do make a boot/hightop version but i like the look of the low top ones more personally
[ooabk4t] (score 1, diepte 0) Duckfeet are really good wide shoes and boots that have a removable insole so you can add your own orthotics. 


It looks like their US distribution is currently down, but they should be back to shipping soon, and the shoes are good enough that you can often find them used.
[ooaei4l] (score 1, diepte 0) I’ve had a couple pairs of Taos canvas sneakers and the insoles are top notch. The Taos look is probably not the vibe you’re going after but they do sell the insoles as standalone.
[oommtw2] (score 1, diepte 2) I’ve got their Crave boots and I don’t think the arch is nearly the same as the canvas sneakers I’ve had. They’re a beautiful boot and well-constructed, but the heel is a bit too high for me so I rarely wear them. They’re comfortable on my feet but not actually walking if that makes sense. (Take with a grain of salt bc I’ve had foot surgeries to add to my complications in choosing footwear.)
[ooak8wd] (score 1, diepte 0) They're expensive but I've bought 4 different styles from Vivaia and they're the only brand that doesn't make my whole body hurt.
[ooaz78w] (score 1, diepte 0) I mostly wear Docs, following 👀
[oob1lai] (score 1, diepte 0) Skechers sandals, arch fit, black glittery colour, the most comfortable things my feet have stepped on 🙂‍↕️
[oobjxti] (score 1, diepte 0) Taos shoes & Allegria!
[oobkzss] (score 1, diepte 0) Maybe look into Birkenstock boots. But you gotta admit nothing is gonna look as cool as Doc Martins.
[oobu15d] (score 1, diepte 0) Sketchers have some new canvas shoes that have converse sort of vibes, and they also have really comfy boots in their work footwear section. I got a nice ultra cushioned wide width chelsea boot to go with my dressier stuff. 
They had some combat looking boots too that I can attest are great because I used to wear them when I was a bartender and they were the only reason I could still walk at the end of shifts.  

They aren’t super alt looking, but they are comfortable and decent quality basics that you can diy to your taste!
[oobuyjk] (score 1, diepte 0) I would suggest American Duchess footwear, but inquire with them first. It's not medical, but they make historical footwear and it's constructed for people who are on foot a lot, ie. the heel is sturdy and better placed. They have collection for wide feet, and for the archer I'd suggest supportive inserts
[oobyhtc] (score 1, diepte 0) Brooks for sneakers, and Vionic for cute sandals and boots. All pricey but keep me stable and that's priceless.
[op21oqr] (score 1, diepte 1) The way to get brooks cheaper is to go to a store figure out your size and order them online for cheaper.  Though the cheaper price is still high.
[oocerr0] (score 1, diepte 0) I just got sneakers from orthofeet and they’re very comfortable and supportive. Also SO MANY OPTIONS for wide sizes which made me very happy!
[oocr7bq] (score 1, diepte 0) Docs with insoles.
[oocx66u] (score 1, diepte 0) SKETCHERS… genuinely. they have some cute mary jane/trainer styles. i know it sounds crazy but i promise there’s some bangers.
[oodcawi] (score 1, diepte 0) These lists are shoes with wide toe boxes, so I can’t speak to the other features you need.

[Punk and goth shoes](https://beyondbarefoot.substack.com/p/a-massive-list-of-wide-toe-box-shoes)

[Shoes with attitude in various styles](https://beyondbarefoot.substack.com/p/a-list-of-wide-toe-box-shoes-with)
[oodznpp] (score 1, diepte 0) Hey I’m a fellow hobbit and I got the same advice since I was diagnosed recently  
My new rocks are a godsend for arch support but they’re also kinda heavy so if your ankles are a big issue, they might not be the best  
They were expensive at £200 but they’re real leather and last like no other 

The ankle boot style usually don’t need wearing in but the boots are a bitch for it so be aware
[oofbtfp] (score 1, diepte 0) My doc martens are big enough for me to wear my lift and strap on arch support. The copper fit arch support things have been a major improvement especially since my lift kinda lifts my foot away from arch support. My feet are semi wide and I usually need wide fits so maybe it'll work for you. I can't remember if docs had a specific wide option or if their default were just wide enough for me. Maybe it'll say in the shoe
[oofcrrf] (score 1, diepte 1) Checking their website they have some extra wide options
[oog9zaq] (score 1, diepte 0) Barefoot all the way for wife feet and dodgy feet. I started with rocket dogs as an intro as they are pretty thin on the ground whilst still being flexible and wide. Now I wear barefoot all the time, I dont own anything else. My legs and feet feel better for it
[oogtffz] (score 1, diepte 0) I need lots of high arch support! I just buy the shoes I like and get insoles these days. I've had one pair of AF1s that just fit perfectly and had the support I needed right out of the box. But I don't expect that usually.
[ooh0390] (score 1, diepte 0) I love MBT shoes - they have a roller ball thing that supports my arches so my plantar fasciitis doesn’t flare up. You may prefer the men’s shoes as they can be wider.
[ooh1nls] (score 1, diepte 0) Vionic and earth shoes.

I have medium-narrow feet but need the arch support and like a lot of vionics. My mom has wide feet and needs arch support. She buys vionics and earth shoes.
[ooniu3l] (score 1, diepte 0) I relate to this so much. My life became significantly less painful when I sucked it up and stopped wearing vans and converse and started wearing these instead:

Altra - running and hiking shoes. Most styles come in black on black! My torrins are my most comfortable shoes for long days on my feet and I love my lone peaks for hiking. 

Lems - boots to replace my docs. I live in my chelseas in the winter and the Boulder boots are a great wide lace up.

I do have one pair of docs that I can survive in for a few hours, which are the crazy horse leather Combs. The combs are their widest model and the softer the leather, the more it can stretch to fit a wide foot. They still give me hella blisters if I walk a lot in them.

=== THREAD 1hsq85x ===
SUBREDDIT: r/BarefootRunning
DATUM: 2025-01-03  SCORE: 9  REACTIES: 54
TITEL: The arch support in generic minimal shoes insoles and how to get rid of it (?)
POST (source_id=post):
(geen tekst)

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[m57bjzv] (score 110, diepte 0) I think you solved the problem but removing the insole.
[m57cbcy] (score 45, diepte 0) If that’s foam, your body weight will most likely supersede any restriction from the arch support.
[m57dhq3] (score 45, diepte 0) That cheap, thin insole isn't providing any meaningful arch support. Leave it out, use it, replace it with generic cut-to-fit shoe liner, doesn't matter.
[m57m7xx] (score 25, diepte 2) Protip: remove insole, buy splay insole (can cut it to reshape if needed). Splay sells flat padded insoles directly, and they're cheap.
[m57fa8v] (score 20, diepte 0) That is not really support, that is just avoiding a gap between the sole and the side, it wont change anything.

Freet insoles are good and come in multiple materials and thickness, I always use those for my work shoes.
[m57cm3g] (score 17, diepte 1) Yeah was going to say. I mainly use whitin and don’t bother removing the insoles. the foam is so cheap it feels like nothing is there.
[m57jx8r] (score 13, diepte 1) Agree with this. The thin foam insole is shaped like an arch support, but doesn't actually provide any arch support. It's cosmetic, imo.
[m57hedr] (score 7, diepte 1 OP) I mean that's right, just want to try to give it a second chance as I appreciate the extra padding when I play football in the hard and not forgivable concrete as my feet are not that strong yet to be like those Brazilian kids who play barefoot in concrete like everyday!
Hope to get there some day
[m57edrn] (score 6, diepte 0) As someone who loathes cushioning of any sort, I always toss the insoles in the garbage. And I try the shoes without insoles too. Even more pinky room!
[m57fhfu] (score 4, diepte 0) I replace all my shoe insoles with wool or shearling inserts depending on if its a winter shoe or regular- they are soft, flat and give just a bump of cushion without forcing your foot into weird positions- and the wool dries fast and helps avoid mold/mildew
[m592n6g] (score 3, diepte 2) I don’t even think it’s cosmetic, I think it just helps the insole stay in place inside the shoe.
[m59ed08] (score 3, diepte 1) Doesn't the bottom of shoe feel distracting and irregular if you take out the insole? I've never seen a shoe have a midsole that was not a rough/gluey mess, requiring some sort of insole to act as a clean barrier between the nuts and bolts of the shoe and the wearer's foot.
[m57q5mo] (score 2, diepte 3) Niiice. I'm literally on my last set of insoles, and it's tough to find good flat ones.
[m57vosy] (score 2, diepte 5) Sweet, I will thanks

I just got to thinking, it would be cool if a company started selling insole material by the sheet, I'd totally snap that up.
[m5b2av4] (score 2, diepte 6) i believe cheap, like really the lowest grade of insoles are all cut out of large sheets and dont go through the molding process. 

its always the branded kinds, the ones that will "support" your feet that have the curve in the arch.
[m57dx5d] (score 2, diepte 0) I just take mine out lol. Even from most of my Xeros and Vivos can't stand the jnsoles. So far haven't bothered looking into my options for replacements
[m59gp0w] (score 2, diepte 3) Huh, you're not wrong with the Whitins. Just checked my pair and the midsole is actually pretty clean aside from the edge stitching which definitely has a texture you would feel. I would imagine you'd start wearing down through the midsole pretty quickly through normal wear and tear without the insole to act as a barrier. 

Interesting! Thanks for responding :)
[m57ve4x] (score 2, diepte 0) Fp insoles have a flat version 

Northsole has some nice ones cut for barefoot shapes. 

Here’s a few reviewd by Anya’s Reviews. 
https://anyasreviews.com/barefoot-insoles-review/
[m581cnu] (score 2, diepte 0) I’ve wondered about them, too, and if they interrupt the barefoot experience even more. But I’m with the others saying that’s probably not arch support in any significant sense. If someone were using it for arch support, I they’d probably be bitterly disappointed. It might be there to hold the insole in place so it doesn’t slide or bunch up in the shoe, or create hot spots. I’m also guessing.
[m58m58m] (score 2, diepte 0) The insoles that come with the Splay 101 and Rev are similar to this.  While it doesn't really serve as arch-support, it still irks me to feel it.  It make my heel lift within the shoe, which I hate.  After replacing them with flat insoles, the problem vanishes.
[m5apgyx] (score 2, diepte 0) I bought some alpaca wool inserts. They are flat but provide good cushion. American made alpaca.com
[m5cz9rf] (score 2, diepte 0) The arch support should just flatten out but it’s so minimal honestly it’s probably just there so you don’t spill out the footbed like a xero shoe I wouldn’t worry about it
[m5fhxnj] (score 2, diepte 1 OP) do you have a professional diagnosis? (I ask 'cause as far as the casual fitness enjoyed I'm know, orthotics should only be used for people who have deformations in their feet since birth)  
Whether you do or not I got the feeling that trying to contact Mr Graham Tuttle (aka the Barefoot Sprinter) could help, or any foot expert tbh
[m5fjggd] (score 2, diepte 2) No professional diagnosis.

Just been dealing with it for years now.  I used to run in toe shoes and could run for miles and miles.  The last few years I had jobs that required that I sit alot, and wear restrictive boots.  I think during that time my feet grew much weaker, I stopped running, and I was sitting or standing still most of the time.  My ankles pronate inward and my feet are nearly flat when I stand still.  My feet are also splayed out like a barefoot runner from my years of running barefoot, but I suspect the inner tendons (where the pain is) on the inside of my ankle are inflamed from the dropped arch.   (shrugs)  I probably need to go get a professional evaluation.  All I know is over time I could barely walk barefoot anymore, but with over-the-counter arch support I had better range of motion again.  I don't believe the arch support is the end-all solution.  I just know if I take the support out and try walking a few miles, I end up nearly crippled.  My feet are so stiff and sore without the support.

I think the solution here is to strengthen my feet again.  Possibly start walking barefoot, work back up to running short distances barefoot.  But, feet are so, so weak (It takes great effort for me to stand on my toes sometimes.  I'm basically heel walking) I need to start small and work my way back up.  I'm using arch supports to try to relieve some of the stress as I build back up.
[m5flngr] (score 2, diepte 3 OP) Sounds though body, at least you know what you gotta do  
Good luck!
[m57prvt] (score 1, diepte 3 OP) Cool, thanks!
[m57qk2v] (score 1, diepte 4) Splays dope! 
Second pro tip: you may potentially want to order oversized, check the measurements for the shoe you're putting these insoles into vs the splay insole measurements
[m57w8v6] (score 1, diepte 6) Agreed
[mqd798u] (score 1, diepte 6) I know this is really late but I do something like this with my own insoles. I have a yoga mat that I cut to fit and replace all my insoles. It’s flat, well cushioned and to me, feels great. You can get more than 10 pairs out of a single yoga mat.
[m580lt2] (score 1, diepte 3) Splay sells insoles? I’ve searched their website and can’t find any. I wanted to buy some extra for their high volume shoes and never was able to find them.
[m588i1v] (score 1, diepte 4) They definitely used to, when I bought mine they had them on their website
[m588td8] (score 1, diepte 5) When did you buy them? My first splays were the 101 model when they were on preorder and that’s when I went looking for insoles to no avail.
[m58r2cu] (score 1, diepte 3) I like Oboz insoles too.
[m57xn2j] (score 1, diepte 2) Replace the Whitin sole with a generic (flat) insole available at such outlets as Walmart.
[m58q0t6] (score 1, diepte 1) Exactly.
[m58zc1q] (score 1, diepte 1) Exactly. How does this thin insole support anything other than used for little cousing
[m59g06u] (score 1, diepte 2) It’s not that bad on some whitins models. they adverstise the removability of the insole. The stroble board has a secondary fabric liner and the stiching is pretty clean on the pairs that I’ve used.
[m59lxei] (score 1, diepte 4) These shoes all have such thin soles that I can bet you'll wear the outside much faster than the inside.
[m59llsz] (score 1, diepte 2) No issues with shoes that have removable insoles. There is some stitching, but I don't feel it with socks on.

I haven't found any glued insoles in any of the shoes I've ever worn, but I can imagine it would be a bummer to feel that glue residue on your feet.
[m57fond] (score 1, diepte 0) just remove it and buy a very thin insole
[m57fr8z] (score 1, diepte 0) I just don't wear insoles
[m57tatw] (score 1, diepte 1) There's value in letting something easily replaced take the wear, though. At least for me, the insides of my shoes wear at the forefoot pretty quickly.
[m58cu8u] (score 1, diepte 2) Ya that's fair. Maybe like a cork insole then
[m57ijzu] (score 1, diepte 0) Throw them away. If you feel you need insoles, get flat ones (big size and cut to size)
[m57rhay] (score 1, diepte 0) Within isn’t just a generic brand! They make some great barefoot shoes for a great price!
[m585pfc] (score 1, diepte 0) Sole brand insoles is what podiatrist recommended
[m58pm3f] (score 1, diepte 0) Trace onto a piece of leather and make your own
[m58ukdk] (score 1, diepte 0) Flip them upside down?lol
[m5acyug] (score 1, diepte 0) This isn’t providing any arch support at all
This is protecting the bottom of the inside of the shoe, stops sliding and feels better than stitching
[m5c6ul8] (score 1, diepte 1) Actually they make my feet slide more in my Whitins 😄 The material is super smooth
[m5agqld] (score 1, diepte 0) Hike footwear are the biggest scam
[m5cdaw5] (score 1, diepte 0) You just replace the insoles with flat ones or use the shoes without them. Not all shoes are comfortable without insoles but some are
[m5datxu] (score 1, diepte 1 OP) Got u, thanks!
[m5f96yv] (score 1, diepte 0) Do any of you suffer from "fallen arches" pain issues?   I have pretty flat feet, and I've used arch support in my shoes to let the tendons in my feet have some relief and stop being so swollen and stiff.  My flat feet are also weak though.  Like I think the muscles in my feet had atrophied to the point I was super flat footed and in pain when walking for more than an hour or two.  Especially when I get up in the morning...  
  
Arch support seems to be a relief to the tension on the tendons that go from the leg that wrap around the ankle.  The posterior tibial tendon I believe.  Does anyone else have this issue?  I know I want to strengthen my feet but sometimes it feels like arch support is necessary to even be able to walk.
[m5lrdq8] (score 1, diepte 0) Cut it out. Or just leave them out. I think you could just cut the arch out.
[m5zsl19] (score 1, diepte 0) The sock liner doesn't do anything in terms of "support" ... no worries
[nbthsw1] (score 1, diepte 0) If you want to ditch the arch support but still keep some protection, check out FP Kingfoam Elite insoles. They don’t have any built-in arch at all, just straight impact absorption (they’re lab tested to cut around 90% of shock). I’ve used them in minimalist shoes and they keep the ground feel while saving my knees on longer runs.
[m57bh7q] (score -3, diepte 0) I don’t think the generic minimalist shoe makers understand what most of us in this sub are looking for. They are just basically making cheap shoes and hoping that’s close enough.

=== THREAD 1nzz23g ===
SUBREDDIT: r/BuyItForLife
DATUM: 2025-10-06  SCORE: 25  REACTIES: 54
TITEL: BIFL *women's* winter boots, waterproof, arch support, please
POST (source_id=post):
*Criteria:*

I need winter boot that is waterproof, has good arch support and overpronation support, and please no faux fur. New Endland winter approved, I'm not from a wintery state, so warm and tall is ideal.

*Why I specify women's:*

If you have not bought women's winter boots, or do not have a woman in your life who has worn the women's boots of the brand and agrees with your rec, I need you to not comment please. 

I just had a cry in my car because the women's oboz bridgers are substantially worse than the men's (suede on the uppers and a faux fur lining that I'm sure will be gross and worn out in a season or less) and they don't make the men's in my size. 

If you want to rec a men's boot, please make sure they come in at least a men's 6.5

*Tried and failed:*

Tried Keene revel today and it was too wide, which makes me wobbly. Liked the fit of the oboz bridgers but I'd rather wear my zero arch support pain-in-every-step lands end duck boots for another season than spend $200 on something with faux fur. 

Any more recs would be appreciated. I've got like a month before the cold rain hits and I'm desperate to have new boots by then.

Please, and thank you, women and people who know women of bifl

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[ni64s5m] (score 20, diepte 0) Uh, so I accidentally bought a pair of [Baffin](https://www.baffin.com/en-us/collections/women-winter-boots?gad_source=1&gad_campaignid=21347650687&gbraid=0AAAAABrD1HJMBTZ3sE0neSudB96GcmQRg&gclid=Cj0KCQjw0Y3HBhCxARIsAN7931X9_rPynlFn8O8Nb8k1tqgc7IhA255nPs7NCf1FkO7DVWAIw_pIZHQaAlFgEALw_wcB) boots on clearance at REI almost a decade back… they are way overbuilt in the best possible way. I have bunions on both feet, narrow ankles, and high arches, and they are sooo supportive and look like the day I bought them. 

They are pricey (I got mine half off at $125), but like, I see where every dollar went with the quality; they still look brand new. 

They have less substantial options as well, if you’re not looking to attain arctic-exploration levels of boot-ness, such as I unintentionally did with these Baffin boots, though I couldn’t be happier about it.

And they’re from Canada. I like Canada. And they know their shit. Might be worth a look.

Good luck!
[ni5q6pa] (score 7, diepte 0) My gf bought insulated Xtratufs and she loves them and wears them all the time in fall/winter. Specifically these ones. https://xtratuf.com/products/aiwr300
[ni76r0z] (score 7, diepte 0) I totally feel your frustration with the women's vs mens boot quality difference, it's maddening how often this happens.

For New England winters with your specific needs, I'd suggest looking at Danner women's Mountain Light or Mountain 600 boots - they're built with the same quality standards as their men's versions and have excellent arch support without any faux fur nonsense. The full grain leather holds up incredibly well to winter conditions and they're resoleable which makes them truly BIFL. Another option worth considering is Vasque women's St. Elias or Snowburban boots, both have solid arch support and come in narrow widths if that helps with the wobble issue you had with Keene. Since you mentioned overpronation support specifically, you might also want to look into custom orthotics regardless of which boot you choose - I actually went through IAMBIC (they do custom fitted shoes and boots) for my foot issues and the difference in support was incredible, though they might be outside your timeline since custom work takes longer. For immediate options that should work well, I'd also check out Merrell Thermo boots or Salomon women's winter hiking boots, both brands tend to have consistent quality between mens and womens versions and good arch support built in.
[ni71wez] (score 6, diepte 2) Not in winter, unless you get the insulated ones or live in Southeast. 

My Baffins got me through years of playground duty at as low as -20. The job is long gone, but I still have the boots. Discounters like 6 pm sometimes have them super cheap.
[ni67hg9] (score 6, diepte 0) Sorel boots are the way to go. I've had my Sorel Joan of Arctic boots for well over a decade and they are still going strong (and I live in Minnesota). My mom had a pair of Sorels she got back in the 80s and they only just bit the dust a couple years ago. 
can't beat the warmth and durability.
[ni5thkv] (score 5, diepte 0) I just bought the bogs snow boots a couple weeks ago [bogs winter boots](https://www.rei.com/product/254267/bogs-neo-classic-tall-snow-boots-womens) and they’re the warmest boots I’ve ever owned (they’re rated for -50F or something). I get cold super easily and I’ve worn them biking for an hour without so much as a chill. I haven’t had them for very long but I hear they’re as close as bifl as boots can get.
[ni6l6ym] (score 4, diepte 1) Making a mental note of these. I had a pair of bearpaw that were similar to these, they lasted me 7 years before my cat chewed em up and ruined em. I replaced them with the taller versions and the quality isn’t there anymore.
[ni8l6ms] (score 4, diepte 2) There are BIFL women's boots, that's not what I'm saying.  The pool for them is much smaller.  And when you add waterproof and possible insulation to the mix that makes the pool even smaller.

You don't have to see a doctor, many larger cities have a foot store that can make custom orthotics just by walking in.  A doctor, with insurance, could make these free, but you can DIY it at a foot store.
[ni72ity] (score 3, diepte 3) Sorry, yeah I mostly know SE, dad's family is from Angoon and Wrangell
[ni7355d] (score 3, diepte 4) I’m farther north and my toes got cold just thinking about wearing them in winter! They’re my Alaska sandals :)
[ni6231o] (score 3, diepte 0) Fellow New England lady here. I’ve had a pair of tall bogs for at least 10 years now. They’re fantastic.
[ni6731s] (score 3, diepte 1 OP) I'm pretty sure docs don't have the arch support I need. I know because I love the style but have written them off as not gonna happen a long time ago. I've got flexible flat foot so if I don't have adequate arch support I'm in a lot of pain

I also absolutely need waterproof. It snows enough here that I have to wade in banks taller than most boots to clean off my car before work. And I don't handle the cold well, since I'm not originally from here, so getting wet and cold is a bad idea for me.
[ni6occ4] (score 3, diepte 1) Ive had my Caribous for like 13 years now. They look exactly the same. Might buy new liners in a season or two
[ni5uuya] (score 2, diepte 1) This is the answer. They are the unofficial go to boots in Alaska for both genders.
[ni8q1nt] (score 2, diepte 3) You can get Baffins through sierra right now for $80
[ni5re2n] (score 2, diepte 0) Following
[ni63ea4] (score 2, diepte 1) I love my Bogs and put Superfeet insoles in the bottom.
[ni66rzs] (score 2, diepte 1) My bogs were really good. I have heard they can peel sometimes and sadly aren't BIFL as much anymore, but mine lasted well during my trip.
[ni6nauw] (score 2, diepte 1) Seconding the Boggs!!!! 

I live in the southern US and have a circulation disorder, even our mild winters will make my feet so numb I can't walk. 

Boggs short boots got me through a Colorado mountain trip with zero issues. I also bought their duck boot style for everyday wear, not as warm though.
[ni77ogr] (score 2, diepte 1) Damn. Couldn't ask for a more glowing endorsement. I'll have to take a look for my partner. Thanks!
[ni7n1ho] (score 2, diepte 1) Vermonter here. Baffin boots are terrific. You will not be sorry.
[ni6n6a7] (score 2, diepte 1 OP) I have chronic health issues, am tired of seeing doctors, and have a month to buy boots. A podiatrist just isn't happening right now. I bought my Dansko sneakers and clogs based off arch support and they have done me well so far. I just need something with enough shape to support my flexible flat feet enough to prevent pain and last me a few seasons until I get my health in order enough that the thought of adding another doctor to my roster doesn't make me want to tear my hair out. 

We'll see if I have enough energy to take half day roadtrip to that store. Odds aren't in my favor given the aforementioned chronic health issues.

I understand that no boots I buy are going to last "for life" given the women's market right now. I just want something decent quality that will last longer than one season
[ni71sy3] (score 2, diepte 2) Getting orthotics might be the option you're looking for. I put my custom orthotics inside rain boots (just got a pair of Hunter boots) to keep my feet comfortable and dry in the cold. 


I'm sure my situation is different from yours, and I know adding another doctor can be a pain (pun intended), but having a podiatrist on my team really helped me with the pain I was in. Just my 2¢.
[ni6mbgl] (score 2, diepte 0) Meindl are my go tos
[ni6qg4a] (score 2, diepte 0) I really like my salomon winter boots I've had for 4 years. I wear them daily for snow and ice, and pretty much anytime it is below 40f.
[ni7bva0] (score 2, diepte 0) Keene were perfect for me, I was about to comment about those and then read the description :(
[nmsdmdq] (score 2, diepte 0) Just want to say that I totally get it. I have plantar fasciitis, a host of chronic illnesses, and way too many doctor’s appointments. Why is it too much to ask for a boot with arch support? It shouldn’t be. Shouldn’t have to run around all over the place to get boots that fit especially given how expensive they are. 

People don’t understand that you have to be deliberate about where you spend your energy because it’s finite when you live with chronic illnesses. 

Dansko also usually works for me. Wish they made a snow boot. 

Please let us know if you find a good one. Good luck.
[nukuhxg] (score 2, diepte 0) All the people saying just add your own arch insert: that doesn't always work. I tried adding Superfeet insoles to my Bean duck boots and they're still useless with support, a recipe for pain either way. There needs to be SOME arch support, and some boots have them and some don't. As someone prone to plantar fasciitis, I appreciate this thread.
[nt77rle] (score 1, diepte 2) Which style did you all buy? I’ve been reading about them and am seeing that they run either 1-2 sizes small but no stores near me carry them to try them on. Would love to know about your experience!
[nt8argi] (score 1, diepte 3) I bought the women's Nunavut boot in a half size larger than my street shoe size. I usually wear them with lightweight ski socks. Pro tip: buy an extra set of liners at the same time so you can hot swap them and let each set dry out completely between wears.
[ni8qe0h] (score 1, diepte 1) Came to recommend baffin. The snow monsters are no joke
[nt77qac] (score 1, diepte 2) Which style did you all buy? I’ve been reading about them and am seeing that they run either 1-2 sizes small but no stores near me carry them to try them on. Would love to know about your experience!
[nt844kz] (score 1, diepte 3) I am a 10.5 womens and can fit a 9 in mens. I got the size 9 in mens and they fit. I have wide feet and the mens are snug but comfortable. The baffins have removable insulation layers and I was a bit worried because of that on what size it was going to fit like, but I'd say from my experience it is true to size.
[noaz4ii] (score 1, diepte 1) Which model did you buy? Thanks!
[ni78cf7] (score 1, diepte 3) Doc soles are unfortunately horrendous, especially if you need arch support. OP, stay far away from Docs.
[nie6oj2] (score 1, diepte 2) Harlow Lace Cozy Boots here, bought in 2021 on clearance. Super warm, like too hot to wear if it's above freezing! I take em hiking as well as everyday wear. Still going strong.
[ni6a9ao] (score 1, diepte 0) Arctic sport muck boot tall
[ni6avdt] (score 1, diepte 0) I love my Mucks. They have good ankle and arch support. I’m prone to sprained ankles and I don’t worry while shoveling snow. Shop for them with your thickest socks—they don’t relax or break in much. And consider a boot puller if you don’t want to fight taking them off.
[ni7679x] (score 1, diepte 3 OP) Well aware that orthotics is what i need long term. Just not feasible to achieve before I need winter boots that arent painful. So for right now I need a stopgap solution that buys me enough time before I can tackle that problem
[nj8dezk] (score 1, diepte 2) why aren't you considering putting inserts in a winter boot that fits your other criteria?
[nj9x06o] (score 1, diepte 3 OP) Non-orthotic inserts? They wear down very quickly for me, becaude of how I walk, and aren't really worth the money.

Even if I did use them I still need to find any other boot that meets my criteria and fits the inserts, which I haven't yet. My current boots don't have enough height to fit them. The keenes were too wide in general and my ankle would shift in uncomfortable ways regardless of the inserts. The oboz had the suede and faux fur that won't last in snow.
[nmseel3] (score 1, diepte 4) I have plantar fasciitis. I’ve tried many non custom inserts and they never work for me.
[ni6d9r0] (score 1, diepte 0) I rotate through my various Muck Boots in winter (some for barn chores, some for everyday) after my sorrels kept bursting at the rubber.
[nnx0d1j] (score 1, diepte 1) What Salomon boots do you have? I like that brand a lot. Their sneakers are the only ones I can wear.
[ni76ju7] (score 1, diepte 0) I would recommend leaving the arch support off your list of criteria, not saying you don’t need it, but that’s easy to add in yourself. I do that to a lot of my own shoes by changing the inserts. Just factor an extra 20 or 30 on top of the price of the boots for good inserts. This will give you a lot more good boot options. 

I recently got a pair of Jim greens that I’m really happy with. I’m normally a women’s 8 so in most brands a 6 or 6.5 for men but their 7 got me well according to their suggested measurements. They also do custom orders.
[ni781bb] (score 1, diepte 1 OP) I also have to factor in room for inserts, which is still tricky. My current boots are fine except they have no arch support and not enough height to allow inserts.
[ni79qr5] (score 1, diepte 2) I totally understand, like I said I do this with a lot of my shoes. Half size up or going wider than needed works
[ni776x0] (score 1, diepte 0) The opinion of another as to comfort is gender neutral, as everyone's feet aren't the same. That said, Baffin is a great boot. If their boots fit your feet properly.  There's only one way to know, and that's to try them on.

https://www.baffin.com/en-us/collections/women-winter-boots
[nt77wep] (score 1, diepte 1) Which style did you all buy? I’ve been reading about them and am seeing that they run either 1-2 sizes small but no stores near me carry them to try them on. Would love to know about your experience!
[ni7wept] (score 1, diepte 0) My girlfriend loves the Columbia bugaboot. She needs high arch support and for her to not find something to complain about says a lot for the boot.
[ni83co1] (score 1, diepte 0) Another thing to consider is vibram arctic grip soles or a generic equivalent. The soles have blue, red, or orange speckles mixed into the rubber and it really improves traction on ice. It really sucks wiping out and tweaking your knee or ankle on a slippery sidewalk. The Merrell boots I have with those soles have definitely saved me.
[ni8f5eo] (score 1, diepte 0) Look into saddleries like Dover or local saddleries. The quality of the leather and the arch support is generally fantastic in riding boots. Especially if you get multipurpose ones that are good for farm work.
[ni8iyer] (score 1, diepte 0) Danner is the way to go!! Mine are waterproof and have lasted 7 winters with proper care
[ni8pse4] (score 1, diepte 0) I ordered some ice bugs since they have studded soles and I’m tired of slipping on the ice in MN. I found they ran a little big and are a wider toe box so I can swap in an orthotic if I need it. Baffin and Santana run real small, I can’t even squeeze into an 11 and I wear a women’s 10.5. Keens are ok. I have Royal Canadian for subzero days and danner boots that are warm with some arch support. Sorels seem so cheaply made now. I’ve been looking for wool insulated boots as they breathe better and I dislike the faux shearling inner.
[ni8u2ut] (score 1, diepte 0) My old Sorels were tanks, but the newer models are hit or miss. Be selective!!
[ni959fl] (score 1, diepte 0) If you can't find adequate boots with arch support, consider adding an orthotic insole. This will expand your options.  I'm thinking of going this way myself as I need new hiking boots and have plantar fasciitis.
[ni9tgpc] (score 1, diepte 0) I have only had these [Lem’s waterproof leather boots](https://www.lemsshoes.com/products/womens-boulder-summit-waterproof?variant=40017820745786&country=US) for 2 years, but they still look brand new after I clean and wax them, no leaks or anything. I live in WNY, so our winters aren’t exactly mild, and I’ve worn them for many excursions that involved a lot of tromping through soupy, fine clay mud. My husband was jealous and got the same pair (before they were offered in multiple colors, and he kept trying to put mine on by mistake until we bought replacement laces in different colors lol).

They don’t have built-in arch support, but the ankle is nice and sturdy, so I think you could easily swap the insole for something with an arch support. I’m an over-pronator, but I find arch supports to be irritating, and I feel stable and secure in these. They are “barefoot style” shoes with a wide toebox, which you may not like if you’re not used to it. I have narrow feet, particularly at the heel end, with a low-volume midfoot, and I needed to put some felt padding under the tongue of the boot, which is a modification I make to almost any non-custom shoes. With that modification though, my feet feel stable but not restricted in these boots.

They’re not specifically winter boots, so I wear them in the warm months as well if I’m doing yard work or something. But they’re plenty warm with wool socks.
[niaaxwn] (score 1, diepte 0) Kennetrek Mountain Extreme. They have 400g of thinsulate and 1000g available. Get some waterproofing boot wax and they'll last a long time. 




 Just get your own inserts for arch support. Never rely on the stock inserts.
[niadkhf] (score 1, diepte 0) I worked in brewery at one time and 45 years later still have the steel-toed boots I wore.  Still usable.  I have gotten Redwing boots in woman's size. There were fine too. I'm in Phoenix now. Grew up in Minnesota. Had -35°for ice fishing. Just don't skimp on footwear. ❤️
[nid455a] (score 1, diepte 0) Buy the UGG women’s Adirondack boots

They are amazing at keeping your feet warm and dry. Super comfortable for walking and I love how you can fold the flaps down around the ankles for ~style~ or have them up for more warmth

Source: I went to college and grad school in Boston and walked over a mile to class every day. Once the snowy season started, these were my everyday shoes until the thaw. Also, I’m an avid skier and these are my go-to mountain shoes in freezing temps. I graduated almost a decade ago and these boots are still going strong!

You won’t be disappointed!!!
(13 reacties met lagere score weggelaten)

