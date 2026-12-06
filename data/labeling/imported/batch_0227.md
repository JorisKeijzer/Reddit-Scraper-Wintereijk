# Label-batch batch_0227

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
Schrijf het resultaat naar `batch_0227.labels.json` in dezelfde map, als JSON-lijst:
`[{"post_id": "...", "label": {...ThreadLabel...}}, ...]`, één item per thread
(3 threads: 8csjqd, 36fzk3, 1j53rnu).
Importeer daarna met: `python -m vocscraper import-labels`

=== THREAD 8csjqd ===
SUBREDDIT: r/army
DATUM: 2018-04-17  SCORE: 13  REACTIES: 48
TITEL: How do you keep your feet warm and dry?
POST (source_id=post):
Currently I'm stationed at Ft Drum

Now, i was born in PA, and the cold doesn't bother me too much, but here at drum I've noticed my feet get much colder, faster than I'm used to.

I'm pretty sure I've gotten an iddy bit of frostbite (most likely chillblains) on the yoes of my left foot. Just on the tip though
So now, whenever yhey get even a little cold they turn red a purple.

I can still feel out of them, thankfully, but it has me worried about future damage.

I've done all i can to keep them warm. I've worn regular foxriver socks on reebox books, and the rocky boots (which I'm currently using)
I've worn the winter fox socks
The wool ones they gave me at cif
The winter boots they gave me im basic
The BIG boots, with and without booties, and reg fox and the army wool ones

And nothing has kept my feet warm. I always end up losing some feeling, even a little bit.
But I'm worried about further damage to my feet, also my bn csm hands out arty 15s to cold weather injuries

So does anyone have any advice beyond toe warmers?

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[dxhginm] (score 20, diepte 0) Always keep the heater off so you don't sweat too much.  Cockpit heater gets too toasty and you want to ensure everyone in the back is awake to clear your tail.
[dxhh3qh] (score 15, diepte 0) The color changes remind me of [Raynaud's.](https://en.m.wikipedia.org/wiki/Raynaud_syndrome)
[dxhpukk] (score 13, diepte 3) But bot, my preferred spelling is **gubblemint**.  Can you handle it?
[dxhgr0e] (score 11, diepte 2) Hey, wolf96781, just a quick heads-up:  
**goverment** is actually spelled **government**. You can remember it by **n before the m**.  
Have a nice day!

^^^^The ^^^^parent ^^^^commenter ^^^^can ^^^^reply ^^^^with ^^^^'delete' ^^^^to ^^^^delete ^^^^this ^^^^comment.
[dxhihie] (score 11, diepte 0) I wrap my feet with feminine hygiene products

Also, how is the CSM handing out article 15s?
[dxhglgt] (score 9, diepte 0) Unless it's blantently your fault, what's the legality of article 15s for cold weather injuries? This seems like something you'd take right to IG.
[dxhkgrj] (score 8, diepte 3) S A V A G E
A
V
A
G
E
[dxhoqb4] (score 7, diepte 1) https://www.youtube.com/watch?v=unBAG1Kwjmk
[dxhgqon] (score 6, diepte 1 OP) He writes it off as "destruction of goverment property" and says we had all the tools we needed to prevent it

It's gotten greenlit a couple times, shot down some others
[dxhikab] (score 6, diepte 2) Better to get our earlier than planned for than to totally ruin yourself for the rest of your life.

And even if you're medboarded, you can still work for the Army.
[dxhksge] (score 5, diepte 0) Avoid the cold.
[dxi0duw] (score 5, diepte 1) I disagree with this, you should wear wool, double up if needed, and make sure your boots are large enough to fit two sets of wool socks comfortably. In extreme cold -30 - -40 or around there, you need extra layers OUTSIDE your boots. Adding a plastic layer just keeps the sweat in and will make the situation 100% worse. Also bring several pairs of wool socks, when they get wet, change immediately and put newspaper paper in the boots to dry them.

Such as these

http://www.miltrad.no/media/produkt/Fotposeny1.jpg (these go over boots and pants)

No idea if US has something like it, but that's what you need.

Granted, you might be someone who knows fuckofalot more than me, but these are my thoughts anyways.

Survived Winter survival training in Norway at -40, and running around in the mountains from time to time in Norway while it being very cold, still have all my fingers and toes, and no nerve damage from cold.

PS

You dont do Weapon - feet- fingers -  face - cock & balls check daily in cold weather in US after playing in the snow? interesting, thats half the fun, the most fun is obviously sharing a sleeping bag with someone on your team so you don't freeze to death, bonus points if completely nude.


Edit:

Seems US has something like it.

https://ap.mnocdn.no/images/75fc8dfb-e255-4410-b486-b4e47ea35951?fit=crop&h=810&q=80&w=1440

Marines on winter exercise in norway wearing "foot bags" as we call them, or something similar?
[dxhtsk0] (score 4, diepte 0) purple toes isn't normal in any circumstance. You should be seen by a provider.
[dxhhb0j] (score 3, diepte 1) whoa
[dxhu5vd] (score 3, diepte 1) Hey I have that!
[dxhhl3s] (score 3, diepte 1 OP) I probably shouls get it lookes at, evennin summer my feet are normally cold amd clammy.
Wouldn't be surprised if you just hit it dead on the money.
But I'm worried about medboard, i like the army and i dont want to leave just yet
[dxicf07] (score 3, diepte 1) >with feminine hygiene products

Only used ones work for me.
[dxiayf2] (score 3, diepte 1) Congratulations. He is now standing in two cold, mobile swimming pools.
[dxi6htf] (score 3, diepte 0) Try smartwool/darn tough/etc mountaineering weight socks. Not the military ones, but the actual mountaineering socks. They’re the thickest wool socks I’ve found.

Also focus on your core temp. Sometimes people think there’s a problem with just their hands or feet because that’s what goes numb, but in reality their body temp as a whole is too low and their feet are just the first place to show any symptoms.
[dxj2d74] (score 2, diepte 1) Dude. Sometimes I office so hard I change my socks at lunch.
[dxhh0a5] (score 2, diepte 2) Lol, no.
[dxi2qhc] (score 2, diepte 2 OP) Can you get medboarded for it?
[dxijdzw] (score 2, diepte 3 OP) Literally bare foot, even as i wrote this originally. Barefoot, in a moderately warm room
[dxi0jm5] (score 2, diepte 0) [Darn Tough socks](https://www.amazon.com/Darn-Tough-Merino-Socks-Cushion/dp/B000XG35JY/ref=pd_nav_hcs_rp_t_2?_encoding=UTF8&psc=1&refRID=SDQDJQ2CCAM06N67CJN6) are the best and they come with a lifetime warranty. You might think $20 a pair is a little pricey, but I swear they are worth every penny. I don't wear any other socks now so I'd recommend trying out a pair of them.

For extreme cold I wear [Heat Holders](https://www.amazon.com/dp/B005KQAZZO/?coliid=I36B84MMTF5PJ0&colid=1KI4HHXN31F8Z&ref_=lv_ov_lig_dp_it&th=1) thermal socks. I wore these things when I was dog sledding in the arctic circle in Finland and these shits kept my feet toasty. Obviously they are a bit thicker so you'll have to wear them with your big boots. I wore them over my Darn Tough socks and in a warm winter boot.
[dxhh26u] (score 1, diepte 3 OP) Regardless, i like my feet, amd i only have 2, soooooo yeah
[dxi3meu] (score 1, diepte 3) In not sure. It's purely cosmetic so I doubt it
[dxizd51] (score 1, diepte 3) I remember seeing on usawtfm a doctor's note saying 'soldier needs to keep hands in gloves or pockets at all times; he has raynaud's', not the profile we need but the one we deserve
[dxhhcmo] (score 1, diepte 0) You should ask your primary. 

If you're wearing proper cold weather gear, as I'd hope you've had your peers and supervisor look at and confirm, there may be circulation issues. I had a soldier diagnosed with some "phenomenon", Reynards or some such medical term, related to this. 

Especially if it's a new thing for you.
[dxhrfix] (score 1, diepte 2) From your text, it doesn't sound like Raynaud syndrome, but if you think you have circulation problems, it's always worth a check by the ol' doc. Can cause blood clots a few years down the road, and blood clots either A: move around your body and only stop in 3 places: heart, lungs, or brain, or B: stays in the same place and occludes the blood vessel. Both are very bad. 

Keep up that PT and eat right my dude.
[dxic4sv] (score 1, diepte 2) >evennin summer my feet are normally cold amd clammy

Maybe your feet are too insulated which causes them to sweat which causes them to chill to much.
[dxikd0a] (score 1, diepte 4) They sell special antiperspirant for feet.
[dxhr9h1] (score 1, diepte 1) Yep, that's a thing. Can be pretty severe. The named condition is *usually* not a *RESULT* of the cold, usually the result of some other process going on. Frequently looks different than cold weather injuries as only one hand or a few fingers affected. 
Science!
[dximb65] (score 1, diepte 1) He isn't.
[dxhptcc] (score 1, diepte 0) You're only gonna get an article 15 for a cold weather injury if it's somehow your fault.  If you did something stupid, sure.  If you just got a cold weather injury despite doing everything right, you aren't gonna get an article 15.

Go show the medic.
[dxibiad] (score 1, diepte 2) Nah, looks like the marine is just wearing gAiters.
[dxijlp2] (score 1, diepte 2) Worked for me, just sayin'.
[dxlfl4k] (score 1, diepte 1) Yeah sounds like circulation issues, might have a deeper issue than just cold feet
[dxibcz8] (score 1, diepte 1) Darn tough are the bomb for all seasons. I rock the lighter weight all summer. Used to swear by smart wool, but darn tough seem to last much longer. Smart wool always showed heavy wear on my heel and ball of my foot.
[dxj9g7m] (score 1, diepte 1) Unless the socks are too big for you, you should never wear two pairs. Two pairs of socks (or even one pair that’s too tight) will cut off the circulation to your foot.
[dxjahy8] (score 1, diepte 2) Of course you don't want to wear two pairs of socks if they are too tight, I figured that was common sense. In the arctic it gets cold enough to need two pairs of socks. The thermal socks are large enough to comfortably wear another pair of socks underneath and I'd recommend wearing at least a thin liner sock with these thermal socks. Something that should also be common sense, make sure your boot is large enough for the socks which is why I recommended using the bigger winter boots since they allow more space for the optional booties. If anything is feeling too tight then you need to make adjustments (bigger boot, thinner sock, etc), like you said, if it is tight it will cut off circulation and your feet will be even colder.
[dxi8goc] (score 1, diepte 0) If your toes are turning purple. See a doctor. They don't bite. 


Are you wearing your boot mittens? I love those things.
[dxi8qla] (score 1, diepte 1 OP) The booties for the BIG boots? Yes, still got cold 

And it's not that doctors bite, it's that my chain bites.
Hard.
[dxia3in] (score 1, diepte 0) Alpaca socks bro. But I've got family in the business and get em for free. And never put them in the dryer.
[dxibz2q] (score 1, diepte 0) You should get it looked at and documented in case you need to claim it later on. If your boots and sock combination are too tight that could cause circulation problems. 

As far as the Art 15 for Cold Weather injuries, someone needs to call bullshit on that. There are numerous studies done by and for the military that show African American soldiers are significantly more susceptible to Cold Weather injuries. 

If any of those Art 15's were given to African American soldiers they might have a valid complaint.
[dxiczi9] (score 1, diepte 0) I've always been fine with cold weather boots and foxriver socks.  

CSM's tardin around, if you've obviously taken measures to prevent the cold weather injury then it can't be helped.  The only other thing you can do is tell your first line.
[dxjtx6r] (score 1, diepte 0) Your CSM gives out Art 15s for cold weather injuries!!? DA FUCK HE DOIN?! Alaska policy is if your cold throw more layers on. Hands cold? Throw them in a pocket for a few minutes. Why should Drums be any different.  They're both cold as fuck  He's effectively insured that Joe Snuffy is going to  hide his frostbite and not get the attention it needs.  The only backlash from cold weather injuries that I've ever heard of is leadership not insuring soldier care in Arctic conditions.
[dxl6b0g] (score 1, diepte 1 OP) Bruh i haven't talked to anyone in my shitty chain about this because of this.
[dxhtglb] (score -2, diepte 0) Plastic grocery bags over the socks, tied above the ankle.

=== THREAD 36fzk3 ===
SUBREDDIT: r/AdvancedRunning
DATUM: 2015-05-19  SCORE: 40  REACTIES: 48
TITEL: Shoe Science Thread - Shoe Category Definitions
POST (source_id=post):
Hi everyone!

Welcome to the first installment of ShoeScience. Wanted to get this out there on ShoeDay. Next week, this will be a part of the weekly shoe review thread. /u/catzerzmcgee, /u/i_spit_hot_fire and I want to bring the best of the best to the AR world. 

This week, we will start with the definitions of neutral vs. stability vs motion control shoes. And, then step briefly into why one should choose such a shoe / how we pick it at the store.

First, I will be throwing out the word "pronation" throughout this thread. For those of you that arent familiar, here is [pronation](http://www.thebarefootrunners.org/attachments/prosupination-png.2203/). I commonly refer to this as "rolling inwards." Supination is just the opposite. Now, these words sound pretty frightening. But, they actually are just definitions of the natural gait cycle. As a shoe fitter, I tell customers that supination / pronation are actually not bad things *unless* one is having pain from them. Commonly, overpronators will suffer from medial knee pain because of the extra forces put there throughout the gait cycle. 

**How pronation / supination is determined:** I will have the customer walk barefoot towards the end of the store and back and watch the angle of the achilles tendon throughout the gait cycle. I also ask customers about their shoe preference throughout their daily life. (This actually tells a lot about what shoe might be best for you) If you love birkenstock, danskos, keens and cant walk barefoot ever, you probably need stability. If you love barefoot, sperrys, flip flops, slippers etc, you're probably a neutral shoe person. This isnt a steadfast rule. But, it does work most of the time. Questions can often tell you much more than watching someone walk.

**Stability:** Stability shoes are those that are designed to correct for some degree of pronation. They come in various degrees of "correction factor." Shoes like the Saucony Mirage have very minimal "stability." While shoes like the Brooks Beast have extreme amounts of correction factor (it is actually a motion control shoe). The stability is provided by what is called a "medial post" or a section of the inside of the shoe that does not compress as readily as the cushioning system elsewhere on the foot. It is commonly made of dual density foam, or extra plastic. When the runner goes through the gait cycle, the medial post does not compress as much as the lateral cushioning. Thus, the runner is prevented from pronating and the shoe puts the runner into neutral alignment.  

**How to recognize the shoe:** Commonly you can find a grey piece of foam on the medial arch of the shoe. [Here](https://wemakerunningcool.files.wordpress.com/2011/06/img_5913.jpg). Or, if you are in the shoe store, you can press on the inside of the shoe. One section will be significantly harder to compress with your fingers than the other. 

**Who needs the shoe:** over pronators who have significant pain hindering them from running in a neutral shoe. Or, those who have had previous injuries likely related to over pronation. No, *Stability does not mean arch support.* Stability simply means that it has dual density foam or a piece to correct for pronation. Simply because the shoe has medial post, it will have a more prominent arch. In my opinion as a shoe salesman, arch support is kinda a made up term. 

**Neutral:** Neutral shoes are those that are designed to provide runners with a shoe that does not correct for pronation. These shoes have no medial post and simply allow the runner to proceed through their natural gait cycle without changing pronation vs. supination. Neutral shoes are pretty much stability shoes without the medial post. Take the Nike vomero vs Nike Structure. They virtually look the same. But, the structure has the medial post. Virtually same cushioning system. Neutral does not mean no support. It just means no correction for pronation. 

**How to recognize the shoe:** See above. 

**Who needs the shoe:** I am rather conservative in my shoe sales. I have more returns of stability shoes given to people who dont need them than neutral shoes given to people who need stability. Therefore, I give neutral shoes to people who have very mild pronation, neutral gait, or supination. If you are a supinator, you most definitely need a neutral shoe. More stability + supination = bad news. You're being pushed further outwards. 

**Motion Control:** This is stability on steroids. The best example is the brooks beast. It has basically quad density foam + plastic to prevent pronation. I give this shoe to the super duper over pronators. This is a fantastic shoe if you give it to the right person. But, if most people put this on, its a brick and it has an extremely prominent arch. 

**Minimalist:** technically, the minimalist shoe world revolves around the heel-toe offset. We refer to a minimalist shoe as anything with a 4mm drop or less. That being said, I dont refer to the kinvara as a minimalist shoe because it does have substantial cushioning. And, the Hoka Clifton is not minimalist. So, I think this definition has to be taken with a grain of salt. 

I am sure many of you have had experiences with different categories of shoes. Let's hear your thoughts! If any of you have ideas for topics, throw em down below!

Hope you enjoyed the first episode of AR Shoe Science. (or ARSS). Stay tuned for next week's episode.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[crds1jb] (score 10, diepte 0) 1. I love this thread.
2. I have been working my way down to minimalist shoes for a while and I love a good race flat.
3. The Hoka Cliftons blew my mind and I've raced in them for a month and I've loved every step.  Maybe they get a new category next time: Maximalist?

Don't get me wrong, I mix it up a lot and still run in minimal shoes, and kinvaras, annd hokas.. but for everyone that looks at me like I have clown shoes on for those days, just try em on I swear I'm not crazy.

Finally, [eeeeeeverybody pronates man.](https://www.youtube.com/watch?v=dNZ_6rQvaq0)
[cre1rcl] (score 6, diepte 1 OP) My writings come from 3 years of expert fitting experience with extensive studies in gait and foot and ankle pathology. Yes, most of my writings are personal experience, which I understand is not a primary source

Would you like sources?
[crebrb0] (score 4, diepte 1) Heel/toe, then the week after gel/foam.
[cres0uz] (score 4, diepte 0) What do you experts think about the shelf-life of shoe type recommendations?

What I mean is..

When I started running, i was 6'2" 285lbs and doing c25k.  Went to a reputable running store and they put me in Brooks Adrenaline GTS 3.  GREAT shoes.  Used them (later versions) for a very long time, but never really loved them after version 6 which I think ws a couple years after I started running.

Fast forward several years and I am running 70mpw (its also important to note that i do strides religiously) at 180 lbs and come down with achilles tendonitis.  After much deliberation, I go to a sports med orthopedist who gait tests me and says I absolutely should not be running in stability shoes.  Since then I have transitioned into Nike Pegasus and it's amazing.

Now, is it more likely that i got a bad recommendation earlier, or do you see gait changes with increased conditioning?  I think its probably the latter.

Reason I'm asking, is that I wonder if we should advise newbies to get their gait reevaluated every year or so.  I kind of took the first recommendation i got as gospel, and didnt even consider anything. else until a figure of authority told me to (well, to be completely honest, I did have a Born To Run phase, which probably had a lot to do with my achilles tendonitis).
[cre0xoy] (score 3, diepte 1) re: Clifton's

i tried them on yesterday, and i want to love them so bad, but size 9s are a smidge too tight in the toebox and 9.5s are a smidge too long overall.  it's a big shame that most companies (outside of altras and a few others) still make toeboxes that are narrow
[crdw44n] (score 3, diepte 1) Two great options there.
Saucony Guide and Mizuno Wave Inspire and New Balance 860/870  would be the next few to try out
[crdvyve] (score 3, diepte 0) > I have more returns of stability shoes given to people who dont need them than neutral shoes given to people who need stability.

This is a bit surprising, I wonder what is the most common complaint for these two groups?
[crdx39i] (score 3, diepte 0) Excellent thread. I loved the shoe science, especially since when I first started running I was pretty stupid. I went straight to vibrams. Thankfully I didn't hurt myself too badly, and I actually think they helped my form, but running a marathon in them was pretty stupid.
[cre15x6] (score 3, diepte 0) this is an excellent series.

personally, when i think of minimalist i think of shoes like [New Balance MR00s](http://media.tumblr.com/tumblr_m5yahxoeal1r5o8c1.jpg), [Inov-8s F-Lite or Road-X <200] (http://birthdayshoes.com/media/blogs/bdayshoes/Inov8/CollageInov8.jpg?mtime=1312462889), or really any shoe that has very little cushioning anywhere, along with a small heel-to-toe drop. to wear these shoes, you better be prepared for a long transition, tight and sore calves, lots of initial foot pain as it gets used to the beating and you better be damn sure your form is nearly perfect because these can hurt you. bad.

i've bounced around on my opinion with these shoes. i'm a stern believer in natural running, but im not sure natural running on pavement for 10s or 100s of miles a week is a thing we're capable of doing without some sort of cushion to effectively replace the give that the ground should be providing us. so i guess i'm currently of the opinion that low drop, medium cushion shoes are the way to go.
[cre2q5l] (score 3, diepte 1) A6 have even less cushion than Kinvaras, so if you're looking for a little bit more to save your feet, you're going in the wrong direction

ninja edit: re-read what you wrote. reading comprehension: fail. A6 are really good for really short work, but there's about 30% less cushion on them. doing anything more than track work or short races in them is not going to feel too good.
[cre60dt] (score 3, diepte 3) I've actually put at least 600-700 miles on my A5s and they're still going strong (I would guess I could put at least 200+ more). It's basically a training shoe for me; I've done 10+ mile runs in them no problem (did ~13 in them a few days ago). I do see a slight hole in the upper mesh but it's nothing big at all. I really like them and I'm thinking about eventually getting the A6 (which seems slightly lighter?).
[cre8zye] (score 3, diepte 0 OP) Does anyone have any thoughts of topics they'd like me to write up for next week's ARSS? 

Was thinking:

1. Heel / toe offset vs. stack height 

2. Gel vs foam vs air vs boost 

3. Shoe longevity.
[creddn3] (score 3, diepte 2 OP) Your wish is our command Tweeeked.
[crf9x2v] (score 3, diepte 1) > Gel vs foam vs air vs boost
> 
> Shoe longevity. 

When discussing the latter I'd love to see ancillary discussion of the former. Some reviews I've read seem to imply that the more "advanced" gels in, say, the Asics GT 2000 series, might not be as durable as the older materials in the GT 1000 series (which are more or less the same as the former GT 21xx series).
[crhbhqj] (score 2, diepte 1) re: #3

I like "Minmax" for well cushioned shoes with low heel to toe drop that are still relatively lightweight.
[crdtg0x] (score 2, diepte 0) I have twice been diagnosed in LRSs as having mild pronation, and thus purchased Asics GT-2080 (yes, a decade ago) and, more recently, Brooks Adrenaline GTS 14. Both worked very well, with the slight exception of wanting just a little more forward toe room in one foot with the GTS 14.

I'd like to start rotating shoes. Suggestions on another, comparable model to the GTS 14? I am thinking Asics GT 2000 2 (to save money over the 3), but am otherwise brand agnostic.
[crej9qu] (score 2, diepte 1 OP) > so i guess i'm currently of the opinion that low drop, medium cushion shoes are the way to go.

I agree completely. Unless, the customer has a confounding factor.
[cre1vk0] (score 2, diepte 0) Do you recommend for people to slowly evolve from a support shoe to a neutral shoe?
[crejcms] (score 2, diepte 1 OP) So I think it is possible. I personally did it. Kayano all through highschool. Transitioned through NB890 in college. Now in the K5. 

I dont really recommend it, persay, but I have definitely seen it done multiple times. I do have a best friend though that is a 225 marathoner who runs in hurricanes / kayanos and has absolutely no desire to switch. Also, Galen Rupp trains in the structure. Hes fast. ha! Stability isnt bad by any means. 

It really comes down to your preference!
[crer2cc] (score 2, diepte 2) Dang, Kayanos in HS? I hate when high schoolers are in such stable shoes. Still growing and getting stronger, I always tell high school kids i'm putting them in a little less shoe and that they should focus on strength improvements. If they are committed to getting better they usually agree with me.

Also, as far as the transitioning question goes, I'd like to add that it only makes sense to try and evolve if you're currently unhappy with the kind of shoes you're in, or if you're getting injured a lot. I personally think anyone can make the transition, but for some people it's a lot more work than others.

This thread is bringing out great questions. Love the discussion we are getting.
[crer5s7] (score 2, diepte 3 OP) Yeah man looking back on it it is 100% opposite of what I'd do for a 120lb gangly freshman. I always tell parents that I am conservative and I don't like to put kids in a shoe that could change their gait while they're growing. If they don't get it I usually say that stability could throw them off in the future. They tend not to like that. Ha. But, if someone has a significant indication, then yes. They need stability. 

Yeah this is great! Looking forward to next week!
[cre467o] (score 2, diepte 1 OP) So I am slightly confused what you want to substitute the A6 for. Do you want A6 for shorter races or for longer races? 

Personally I think the A6 is a fantastic shoe. But, being that it is a racing flat, it lacks cushioning. It is not the wave universe but it doesn't have as much cushioning as the K5. Personally I wear the K5 for general training + longer speed work and am going to wear the A6 for fast intervals and races <8k. They really are responsive. 

One other major difference between the two: being that the kins have a "filled in" medial portion of the shoe, they do add a minuscule amount of stability. When you run in the A6 you will feel like you are 100% neutral and feeling the road. 

I personally race in the kins for races >10k because of the lightweight cushioning it gives me. I think the kins are one of the most versatile shoes out there. 

Summary: 

I think you should consider the A6 as your fast interval, quick speed work shoe and racing flat for races less than 10k until you've gotten used to the racing flat feel. Your transition shouldn't be hard. I think the Kin A6 pairing is absolutely fantastic. 

Does that help?

/u/leakfrog can comment on this as well as these are his go to shoes. He trains primarily in the A6 and uses the kins for winter training. He's also run marathons in the A series and has had great success with them.
[cre4sb6] (score 2, diepte 2) Great response, thanks so much.  Yes, you answered my question.  Sorry it was a bit confusing.  I would like to transition towards a racing flat, and the A6 seemed like the obvious answer given how much I enjoy the kinvara.  I'll pick up a pair next time I'm at my local running store.  If /u/leakfrog is around, I've love his thoughts.  I know this varies from person to person, but how many miles can you squeeze out of the A series?  Seeing as the cushioning of a traditional trainer is largely absent, what do you look for?  Tread?
[cre4vpa] (score 2, diepte 3 OP) I think you'll love the A6. 

as far as longevity, the A6 certainly lasts MUCH longer than the A5. Leakfrog uses his as a primary trainer and can get upwards of 300mi out of his. His main issue is wearing through the outsole. The A5s issue was weak upper material. The A6 has mostly fixed this issue.
[cre68hj] (score 2, diepte 4) As another data point, I've gotten over 500 miles out of both my A5s and A6s. I basically rotate them at this point. The upper on the A5 is totally fine but I don't tend to wear through the upper on any of my shoes for whatever reason.
[cre66qg] (score 2, diepte 4) Good to know.  I assume you race in them as well, or do you just use them as a trainer?  I just called my LRS from work and they don't carry the A series, so I ordered a pair online.  Should be here by Friday.
[cre6hpu] (score 2, diepte 5) I do race in them for road races (like 10k, half), but I also rotate between shoes. I've been running in road racing flats for a few years now and have naturally just progressed to lighter shoes (no huge conscious attempt on my part - I'm actually a bit surprised at how light some of the shoes I train in are now compared to a few years ago). 

It's a good shoe! It's actually the first Saucony shoe I've liked. I'll probably try out the A6 after I go wear out this one, since it seems fairly similar.
[crg01hj] (score 2, diepte 1 OP) Please elaborate. I'm curious why you think this.
[crem8t1] (score 1, diepte 1 OP) What size Clifton do you wear compared to the other shoes in your arsenal? 

Most importantly: compared to your kins
[crhend6] (score 1, diepte 2) I could get behind that.
[creqwol] (score 1, diepte 1) I agree that it is kind of surprising. At my store it's a pretty close to even split. The people who end up in too much stability almost always complain of the outside of the foot hurting, which makes perfect sense. Not enough stability people will just have the same problems they came in with, which would be normally arch pain and heel pain. Both groups would also complain about knee pain.
[cri1fao] (score 1, diepte 2) you worked in a running store... congrats, so did i. people will use anything as an excuse to lay the blame on their equipment and not their lack of fitness or preparation. science consists of studies and research, like the info i posted in response to another comment. stability shoes don't help overpronators avoid injury, likewise for neutral shoes.
[cre27cd] (score 1, diepte 0) >More stability + supination = bad news. 

I wish I knew this in HS. I had someone "fit" me in a pair of stability shoes, even though I'm a minor supinator with really high arches. That shoe was the origin of my first bout with ITBS because of how it was pushing me further out, and I continue to have flair ups 10 years later. I'm convinced (perhaps wrongly) that I wouldn't have an issue with ITBS if I had never run in those shoes for a whole season on XC.
[cre2hbw] (score 1, diepte 1 OP) Again, and I say this every single day, stability IS NOT arch support. Sad that happened to you. What're you doing for ITBS?
[cre45y9] (score 1, diepte 2) I have my ITBS generally under control these days. I do barre classes once a week that really help target some of the smaller muscles in my hips and glutes. I haven't had a flair up since I started that routine about 1.5 years go.
[cre2kg9] (score 1, diepte 0) Thanks for the write up.  I have a quick question, and I don't know where to ask it.  How much of a difference is there between the Kinvaras and the A6 in terms of cushion?  I'm a fan of the Kinvaras for tempo runs and speed work, but I couldn't race more than a 10k in them.  Could I substitute the A6 for those workouts?
(10 reacties met lagere score weggelaten)

=== THREAD 1j53rnu ===
SUBREDDIT: r/walking
DATUM: 2025-03-06  SCORE: 12  REACTIES: 48
TITEL: Plantar fasciitis?
POST (source_id=post):
I seem to have developed plantar fasciitis in one of my feet. It’s quite painful and I’m basically limping around all day. Has anyone else encountered this? I’ve been stretching and icing my foot multiple times a day plus I ordered new shoes in hopes they’ll be more supportive. I would love to hear any tips or tricks. It feels like it’s never going to go away!

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[mgemtp8] (score 9, diepte 0) Take a tennis ball and place it under your plantar, then start rolling. Also stretch your feet, toes, and calves.
[mgdz660] (score 8, diepte 0) I experience it from time to time. I do not recommend anyone else does what I do, but I just walk through it.
[mgfepdu] (score 8, diepte 0) I had that, and the doc gave me a small boot to wear to bed that keeps you foot at a 90deg angle and keeps that facia tendon stretched...it took about 2wks and it was gone....they sell cheap ones at some drug stores and medical sup stores...
[mgdwlv2] (score 5, diepte 1) Alternately, freeze a disposable water bottle. Stays frozen a long time and you can refreeze.
[mgg8136] (score 5, diepte 1) A frozen water bottle works well also. They make balls with little spikes on them to roll around. Those help also.
[mgf4tkh] (score 5, diepte 0) I use insoles that I found by accident and they’ve been amazing.  

Sof Sole Unisex-Adult Plantar Fascia Support Full-Length Gel Shoe Insert Insole.
[mgffl0q] (score 5, diepte 1) YES!!! THIS is the most important thing to do!  Our feet naturally point when we sleep, so your fascia heals in the pointed position.  Stepping out of bed in the AM tears all of that healing as your foot flexes.  Wearing a boot (or tight ankle brace is what I used) that keeps your foot flexed while you sleep will let it heal in a way that doesn't reverse your progress when you get out of bed!  I kicked PF for good by doing foot massages/ice bottle rolling before bed, then wearing the brace to bed.
[mgdt3vy] (score 3, diepte 0) Freeze some smaller limes or lemons and use them to roll  the bottom of your feet while you are sitting down. Helps to have a couple ready since they start to thaw out kind of quick. It will really help and offers some great relief.
[mgdwt16] (score 3, diepte 0) Foot stretches, especially before you get out of bed, or if you have been sitting awhile.
[mgihwep] (score 3, diepte 0) I did the opposite of what most people do.  

* I got minimalist shoes with almost no support and wore them as my "daytime shoe".  
* I did heel lifts and would stretch my toes apart to strength train my foot muscles. 
* I would use the treadmill that faced a mirror and watch my legs and feet and work on my walking form. 
* I wore compression socks when doing my outdoor walks, but wore my regular walking/running shoes. 

After a few months I saw a physical change in how my feet LOOKED.  They were stronger, and my arch was higher and walking no longer caused pain.
[mgjm2jx] (score 3, diepte 0) I have plantar fasciitis. I watch stretching videos from a yoga instructor to deal with tightness in different areas of my body. He injects a lot of science into his work - I don't know how accurate that is, but his teachings work for me in practice.

Anyway, he has a video about plantar fasciitis and he says that dealing with tightness in the calf (what he calls "going upstream") will help with problems in the foot. [Here's the video](https://www.youtube.com/watch?v=HIEU_Il_qrE).

Good luck!
[mgex7lt] (score 2, diepte 2) Great idea
[mgfbkmj] (score 2, diepte 2) That's what I was told to do, and it really helped.
[mgdu3gp] (score 2, diepte 0) I had this.  And I found that taping my foot really helped.    
I found a video on you tube and taped my foot with KT tape for about a month.  
I also bought supportive socks.

There is also a r/PlantarFasciitis subreddit.
[mgef9rq] (score 2, diepte 1) I second this. Works better than inserts.
[mgdw08l] (score 2, diepte 0) Keens hiking boots saved me when I worked on my feet on concrete flooring all day. Without them, I was in constant pain. 
I don't struggle regularly anymore, and I now love Brooks, but I don't know how helpful they are for plantars.
[mgg8ieo] (score 2, diepte 1) My doctor told me to give it a rest. I took a couple of months off unwillingly due to life events. It didn't help. I ended up doing a 44 mile walk a few months after i took a break. I haven't been bothered by it since. 😉🤣
[mgegsou] (score 2, diepte 0) [best relief video trust me](https://youtu.be/vgr3KLk5iyk?si=0QbZ18qtU4x3OxMy)
[mgelfq4] (score 2, diepte 0) My chiropractor cured mine. She uses a metal triangle to scrape/massage the length of the sole of your foot. It hurt like all get out but it cured the PF. I also iced after runs and used a golf ball. The frozen water bottle never helped me, but I know others who say it worked for them.
[mgep0rr] (score 2, diepte 0) I had it and stretching my foot helped. But what really helped was orthotics prescribed to me by an orthopaedic surgeon.

I think if you buy drugstore orthotics, they may help.
[mgf0w4q] (score 2, diepte 0) Toe separators 1/2 hour a day, stretching calves and feet/toes, new sneakers asap, tennis ball stretching, hip stretching sciatic and back stretches, no crocs or flip flops or barefoot walking for a long time. Keep your arches supported 

It takes a while but it will heal. 

Also, rest more. Walk less for a little while.
[mgf12cg] (score 2, diepte 0) I do taping following this doc’s method. Worked miracles. Cheap & easy. Read the comments & you’ll see how many agree. Try it; you can thank me later! 

https://youtu.be/1jQv_CipqyU?feature=shared
[mgf3c1r] (score 2, diepte 0) My husband had to get inserts.
[mgf4nq1] (score 2, diepte 0) In addition to stretching, find strengthening exercises that target PF. It takes time for the stretching and strengthening to really help, but after a year of doing it as long as I am consistent, the PF isn't as bad for me. If I go more than a week without doing my stretches and strengthening though, it does start to hurt more again. In addition, since you mentioned buying new shoes, you may also want to consider insoles (I use Aetrex).   
  
Also, it's not necessary, I bought OOFOS slippers to wear while I walk around my home. It cushions my feet and it brings so much relief especially on the days my feet hurt more.
[mgf5boz] (score 2, diepte 0) i started stretching my calves every morning and it went away
[mgf6q6q] (score 2, diepte 0) I had it bad and tried all the stretching, iced water bottles, etc and no relief. I decided to get a steroid shot in my foot. Instant pain relief and eventually it went away. My podiatrist did recommend a certain brand of inserts and I got them.
[mgf7pdn] (score 2, diepte 0) Get plantar fasciitis inserts.
[mgfb0c2] (score 2, diepte 0) I went to an orthopedist and he used laser therapy to fix mine. I was skeptical as it was just three 7 minute treatments but tried it out of desperation. It 100% worked and I highly recommend it
[mgfk96e] (score 2, diepte 1 OP) Woah I’ve never heard of laser therapy for PF. Thanks for the heads up!
[mgfjeqh] (score 2, diepte 0) Copper compression bands. They saved me.
[mgfkaow] (score 2, diepte 0) Shoes are key.  Even if you go to a specialist/podiatrist the first thing they're gonna look at is your shoes not your feet!
[mgfqkvt] (score 2, diepte 0) Yeah, it will never go away. It will take daily maintenance and management for pain relief, but it happened to me about 2 years ago now in my right foot. Every time I step out of bed I can’t even walk, it’s paralyzing, but it gets better after the initial first steps of the day. Have orthotics and new balance shoes.
[mgfzm8c] (score 2, diepte 0) I’m here to echo others- tennis ball or frozen water bottle.
[mgg90fx] (score 2, diepte 0) Stop going barefoot. Always wear some kind of supportive shoes even inside.  Mine was so bad for a while, i slipped shoes on even in the middle of the night if I had to go to the bathroom.  I also wear a compression band on my foot every day. I notice my foot starts to bother me when I forget to put it on.
[mgibl63] (score 2, diepte 0) I was diagnosed with it about 17 years ago.  Turns out I have flat feet.  Dr gave me cortizone shots in each foot.  No pain for about a week.  then back.  He suggested custom insoles for my shoes.  I first tried some OTC options, but none worked well.  So I went back to the Dr and had custom insoles made (2 sets).  Worked great.  Sickest part though was buying new shoes and tearing out the insoles so I could put mine in.  Now I end buying new every 4-5 years, depending on wear.  However,  I do not use them in my walking sneakers.  This is because the sneakers themselves are comfortable for my daily walks, but just for walking around house and work etc, I wear other shoes that have the custom insoles.  

The first pair were not cheap.  Maybe about $180 (in 2008).  The last pair I bought (online) were about $50.  They send you the mold, you send it back.
[mnq2l58] (score 2, diepte 0) I suffered for a year from terrible plantar fasciitis.  Sometimes the pain would wake me up at night, it was that severe.  I did the exercises, got shots etc...  The only thing that helped was having my feet massaged to break up the scar tissue.  It's actually painful getting it massaged but it provides instant relief for me.
[mgdsga6] (score 1, diepte 0) I cured mine by spending time barefoot of the grass.
[mgfk43e] (score 1, diepte 1) Or water bottles.
[mgduauh] (score 1, diepte 1 OP) Oooh I’ll check out the sub. Should have thought to look for one. Thanks so much!
[mgegsq5] (score 1, diepte 1) Hello /u/Antares86, it looks like you've listed YouTube in your post. YouTube links are not allowed in posts. Please ensure you comply with the sidebar Guidelines/Rules.

*I am a bot, and this action was performed automatically. Please [contact the moderators of this subreddit](/message/compose/?to=/r/walking) if you have any questions or concerns.*
[mgekv0l] (score 1, diepte 0) The right shoes made all the difference for me.
[mgf12d1] (score 1, diepte 1) Hello /u/Dont-Tell-Fiona, it looks like you've listed YouTube in your post. YouTube links are not allowed in posts. Please ensure you comply with the sidebar Guidelines/Rules.

*I am a bot, and this action was performed automatically. Please [contact the moderators of this subreddit](/message/compose/?to=/r/walking) if you have any questions or concerns.*
[mggv7si] (score 1, diepte 0) I had it and slept with a brace/tendon stretching thing for a few weeks and it helped tremendously.
[mgh8h66] (score 1, diepte 0) i tried all the so-called things to fix it and nothing worked. i gave up and just started taking acetaminophen for the pain and walking on the treadmill and i now have no more pain.
[mgigyrz] (score 1, diepte 1 OP) Thanks for your detailed reply! I’m going to try and get an appt with a dr asap!
[mgjm2l9] (score 1, diepte 1) Hello /u/zenmaster666, it looks like you've listed YouTube in your post. YouTube links are not allowed in posts. Please ensure you comply with the sidebar Guidelines/Rules.

*I am a bot, and this action was performed automatically. Please [contact the moderators of this subreddit](/message/compose/?to=/r/walking) if you have any questions or concerns.*
[mgjzt13] (score 1, diepte 0) Properly fitting SAS shoes cured mine, and i dont need special orthotic inserts anymore. I've also heard the Kuru shoes are great for plantar fascitis but have no personal experience.
[mgk4bgn] (score 1, diepte 0) i had it too ,on both feet, i bought insoles for shoes and massage with tennis ball,also did stretching,sit with your legs crossed on the floor, with your hand ,put your feet fingers back and forth,like stretch back and forth. I hope you will solve it soon🤗
[mgkpfdj] (score 1, diepte 0) Get a massage on your calves and heels that’s what has worked for me

