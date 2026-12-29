# Label-batch batch_0387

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
Schrijf het resultaat naar `batch_0387.labels.json` in dezelfde map, als JSON-lijst:
`[{"post_id": "...", "label": {...ThreadLabel...}}, ...]`, één item per thread
(5 threads: 376uaq, 7wt01t, kvpd78, 11getx6, wl7xzo).
Importeer daarna met: `python -m vocscraper import-labels`

=== THREAD 376uaq ===
SUBREDDIT: r/xxfitness
DATUM: 2015-05-25  SCORE: 14  REACTIES: 32
TITEL: I spent nearly $200 on a pair of running shoes and I'm pretty sure I need to return them - it's too much money. Can I get advice on running shoes for feet that overpronate? Will be for gym and road primarily.
POST (source_id=post):
...and maybe trail, if the mood hits and it's dry out. Is that okay? I know different shoes are meant for different running paths, but... anyway!

I went to Nordstrom today and bought these: http://www.adidas.com/us/ultra-boost-shoes/B27172.html I got these because they were recommended as having good support, and I like the way they look. (I REALLY dislike the tacky design most running shoes have, including Asics.) But I am really willing to bet this is overkill, and I could get something adequate for much less money, maybe with an insole added using plain or "neutral" running shoes. Any recommendations?

Relevant information:

I have never had a running test done to analyze how my feet work, but a look at any of my well-worn shoes shows the inner heel wearing away. I am not certain if that is relevant for jogging, as none of those shoes are for running. I do need new running shoes simply because I haven't replaced mine in years.  I am trying to get into running again, so I won't be running a ton right off the bat.

Additionally, I notice that when I am pushing my feet down, like when using the leg press machine at the gym, it looks like my feet are trying to burst out the exterior sides of my shoes. Basically the area right by your little toe on the side of your foot? It likes to push out. From what I've read, does this mean my arches are collapsing?

[Obviously I'm a total noob at this, so feel free to throw any relevant reading not just for outfitting but running in general my way as well if you like!]

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[crk8geb] (score 19, diepte 0) Do you have a running store by you?  I'm assuming you do if you're in a big enough area for a Nordstrom. Mine analyzed my  feet and put me on a video treadmill for free, and because they want more business all their shoes are 10% off always.  Most of their shoes were around $110, but they had a range in case you couldn't pay that much.  It was definitely worth it to go there and have someone that was trained analyze my gait. I thought I was an overpronator but they took video and showed me I was really an underpronator.
[crk8p1p] (score 7, diepte 1) They can also fit you for a pair of SuperFeet inserts, which I use because of my overpronation. They are a useful way to make less than perfect shoes work for you.
[crk9rj6] (score 7, diepte 0) I used to work in a running shoe store and I can tell be looking at the Adidas Ultra Boost that they do not have over-pronation support. Your foot might feel *supported* in the shoe, but when I say support I mean they put something hard in the shoe to keep your arch from collapsing as you run.

&nbsp;

Now are they the right shoe for you? As long as your foot's not hurting (no tingling, foot falling asleep, sharp shooting pain or shin splits), you should be fine.  I would say that those shoes are specifically designed to return the energy you put into them (it's called responsiveness) so using them on gym machines seems like a waste to me personally.  Feet get bigger when you put weight on them, like from standing up, so your feet are probably just stretching out when you're using the leg press (which will happen in any shoe but Adidas tends to be narrow so that's probably why you notice it).  Are they overkill? Well, typically the more money a shoe costs, the most cushioned/soft it feels, but they also tend to last longer. I used to tell people that if the shoe helps to motivate you to work out (if the shoe is comfortable and "pretty" enough to get you to work out even when you don't want to), then it's a good investment.

&nbsp;

Edit: Formatting
[crk8b9r] (score 4, diepte 0) I really like my brooks adrenaline. They have a lot of support and are good for over pronation. I went to a store yo figure out what size I needed, then ordered last year's model online to save money. I think I ended up paying $80 or so and I have been incredibly happy with them. You might not love the designs and color, but I'd recommend trying them.
[crka7tf] (score 3, diepte 0) You should cross post this to /r/running too! They have a ton of valuable info about running shoes. I have also seen some Nikes with a similar look to those adidas that cost a bit (anywhere from $100-40 depending on the shoe) less.
[crkew0t] (score 3, diepte 0) Running shoes have no place in the gym, first of all.

Second, if your feet are rolling outward on the leg press, that means you aren't pushing through your heels, which is what you should be doing.

Third, pronation control shoes are overrated, and there's no evidence that they reduce the rate of injury among runners, or rather, there's not evidence that pronation itself is a cause of injury.
[crksogd] (score 3, diepte 1 OP) What are good gym shoes?
[crk61r1] (score 2, diepte 0) Not exactly what you want to hear, but I think i have the same problem with my feet rolling out and I have the Adidas boosts like you and they're the best runners I've ever had. I've had them for well over a year and Wear them at least 4 times a week, inside outside, gym, and work and they are still going strong. Any decent shoe will probably be around 150, and I reckon for the sake of saving $50 it's not worth it. If you dip below $100 they likely won't last half as long as the Adidas boosts so you'd be spending more in the long run. 

Sorry I know you weren't asking for this advice specifically but thought I'd make you feel a little less guilty about your purchase! They really are the best runners I've ever had
[crk6ogn] (score 2, diepte 0) I have those shoes. If it helps at all, I really like them and have had zero problems with them. My friend who works at the store said that they were the best shoes in the store (at that time) for running. And hey maybe the 200 dollar price tag will be more of an incentive to go running! :)
[crk6tvf] (score 2, diepte 1 OP) I just came back from a little jog/run to test them out and *man* they are comfortable. I think mine are half a size too small, but if not for that they are REALLY nice to wear.
[crka4th] (score 2, diepte 2) If you think they are half a size too small and you can still return them I would definitely try on half a size larger and see if that works. The reason for this is that your feet tend to expand when running, so if they are already feeling small-ish now it will most likely be worse when running longer distances.

Anecdotal evidence (the evidence being myself) says that if you overpronate when walking you don't *necessarily* overpronate when running, so it could be worth checking out. You say these are for the gym, do you mean for running or working out? Running would be fine obviously, generic working out would be a bit of a waste in my opinion since the shoe will wear down from it. Running shoes like these tend to be less suitable for lifting, something with all the cushioning making you a bit less balanced.

For the $200 there are also many *many* good running shoes you can get - to name a few brands Asics, Saucony, Mizuno, New Balance, Nike should all have very good and cheaper models available. Keep in mind that models from last year tend to get hugely discounted even though they are still fine, price doesn't always correlate to quality. If you go to a dedicated running store, they will have so many more shoes than a general sport store and can analyze your gait then recommend specific shoes. But if you can run for miles in these shoes without pain they're probably fine.

edit: I have Adidas Reponse Boost which are cheaper but use the same 'technology' and I agree they are SO comfortable.
[crkaese] (score 2, diepte 2) The good news is, Nordstrom has an insanely good customer service policy. I bet if you took them back and said you'd like to try the half size larger and walk around a bit in them, they'd let you exchange them if needed.
[crkagz8] (score 2, diepte 1) I have these too and they're amazing! I paid $120 for mine, though. You did the right thing getting the prior year model. I will definitely do that next time!
[crkba33] (score 2, diepte 0) If you have an REI near you, you can go get some shoes for around $100 and try them out. They have a great return policy so if you find they aren't working then you can just bring them back for a full refund or exchange.
[crlmvsg] (score 2, diepte 1) I see the study, but my own personal experience as well as multiple runner friends' disagrees.  I've always been a moderate pronator but knew nothing about shoes when I started running in HS.  After several rounds of injury wearing neutral shoes my freshman and sophomore years, I switched to stability shoes for track season my sophomore year.  I've been running in them for the last 15 years and been injury free ever since.  Multiple runner friends of mine have had similar experiences.
[crkrapg] (score 2, diepte 0) Those shoes are not supporting though the arch, Go get some Asics Kayanos and be done with it.
[crk63jb] (score 1, diepte 1 OP) I will feel no guilt over these shoes if they are truly the best fit for me. I WILL feel guilt if they're not and I spent way too much money for no reason!

I can't sleep, so I'm gonna go on a little test jog and see how they feel. Do you wear any kind of insoles or anything else for your feet along with the shoes?
[crk8gnw] (score 1, diepte 2) I dont wear any innersoles, but I dont usually in any other shoes anyway. Guilt is the best way to make yourself exercise  - its why I have a procey gym membership. 

Maybe these shoes can shame you into fitness!
[crkixo9] (score 1, diepte 3) Yes, Nordstrom has an amazing return policy. I think they'll do returns that are very old or even without a receipt. I never abuse the policy but it's nice to have available. I love Nordstrom.
[crksmad] (score 1, diepte 3 OP) That's why I love shopping there! I can return anything, though they generally do a good job with matching me with what I need.
[crkko4q] (score 1, diepte 2) Green superfeet changed my fitness life.
[crka5mc] (score 1, diepte 0) I overpronate also. I use the [Brooks Cascadia](http://m.rei.com/product/865324/brooks-cascadia-9-trail-running-shoes-womens) for road and trail running. I like them a lot. I got them on sale at REI for $65 and they normally cost $120. They have a couple different color options too. I ended up with the blue ones.
[crkae1a] (score 1, diepte 0) Good news: you're absolutely right that you can return them and get a cheaper neutral pair. Studies show that you can give runners literally any kind of shoe (ones for underpronators to overpronators and vice versa) and it has no effect on their risk of injury. The thing that WILL lower your risk of injury? Comfort. Find some that feel good to run in and go from there. 

I wrote this article about it last year, with links to the relevant studies (it starts out about Vibrams, but read on): http://skepchick.org/2014/05/guest-post-vibrams-arent-the-only-shoes-lacking-in-the-science-department/
[crkdjgc] (score 1, diepte 0) I know the design for most Asics are overkill, but I work at a sporting goods store and most people that come in and purchase Asics are the ones that use orthotics, have flat fleet, bad knees and just a bunch of other foot problems and they have nothing but good things to say about it.
[crku35o] (score 1, diepte 2) Something flat, relatively thin, and NON-squishy.  Chuck Taylors are popular with powerlifters.  I used New Balance MT10s for *years,* and now I use Vibram FiveFingers.  You could always use weightlifting shoes, but they are a serious investment.
[crm9krt] (score 1, diepte 3 OP) Wouldn't you need insoles or something? Probably the solid ones rather than squishy, given how much your feet get squished down...
[crmj8nu] (score 1, diepte 4) I honestly don't know.  I have flat feet and I do just fine without orthotics.  Your mileage may vary.
[crkf1hr] (score 1, diepte 0) I wear New Balance 1260s because I over-pronate and have weird, wide feet that need additional arch support. When I did my (free) running analysis at the NB store the 860s and 1260s were what I tried on, but I'd been wearing 860s and they weren't supportive enough. However, my boyfriend also over pronates and he got the 860s and they work great for him.

The 1260s were around $140, and the 860s around $120, but many New Balance stores have a program where you get 10% off if you donate an old pair of shoes (that can still be worn...they clean them up and then donate them to charities in the US and Africa). If it's something you're into you can call and ask them about it. 

A lot of other people have suggested this, but going to a running store is a great idea because they'll be able to do a gait analysis and recommend different brands and styles to help! I'll be heading to one soon because I need a second pair of shoes but I want something different since it's recommended that you don't always run in the same shoes.
[crkrqzp] (score 1, diepte 0) I love my brooks pureflows.  I tend to run on the outside of my feet and I just need to replace my shoes when they get too worn out or there is no way to fix my stride without feeling like I'm running knock knee-d.  My shoes run 120ish.  I wore out my first pair in 4 months wearing them anytime I was active.  I'm much picker now, wearing them only when I run and wearing my old shoes when I walk the dog or do aerobics.
[crkuus2] (score 1, diepte 0) Nothing to add on the specific shoe that you chose, but if you find a shoe that you really like running in and it is too expensive, try asking for last year's model. It often has most of the same features, but for a fraction of the cost. 

Good luck out there!
[crl9wn5] (score 1, diepte 0) While there are shoes that are created specifically for people that over pronate.  have you considered ASICs shoes as they have a bunch of running shoes for people that over pronate
Best Running Shoes for Over Pronate:
http://podpost.us/issue/august-2013/article/best-running-shoes-for-over-pronators
[crm9l3y] (score 1, diepte 1 OP) I have, and they are so, so ugly. Goddamnit why are running shoes so ugly. :( THAT IS WHY I SPENT SO MUCH MONEY ON NOT-UGLY SHOES

=== THREAD 7wt01t ===
SUBREDDIT: r/weddingplanning
DATUM: 2018-02-11  SCORE: 154  REACTIES: 32
TITEL: No sore feet for the ladies at our wedding!
POST (source_id=post):
(geen tekst)

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[du2zsmz] (score 67, diepte 0) I've been to 2 weddings with these and no one used them :( I thought it was such a good idea though!
[du2zpwb] (score 55, diepte 0) I've never been to a wedding where they have these.  I confess that I don't really understand it.  I can't wear these if I've got tights on, and with bare feet these plastic flip flops (particularly brand new, and probably fairly cheap) are just a different type of uncomfortable than whatever footwear I've chosen to wear.  I guess that just means I wouldn't use them, which is fine.  OP, carry on.
[du31wo0] (score 33, diepte 1) Really?  I've been to 4 or 5 with them and they were such a huge hit!  3 of those weddings did slipper socks (which were super comfy) but even the flip flop ones - everyone was wearing them on the dance floor and it looked pretty funny in the pics I saw too. I wonder if it's a regional or know your crowd thing.
[du32d6b] (score 25, diepte 1) If you're wearing heels though, moving to flat shoes with no pressure on the balls of your feet is soooo amazing. I usually take my most horrible pair of sliders to dance in at fancy parties so I can have a good time.
[du33niu] (score 24, diepte 2) Wouldn’t bare feet be even better than flat shoes, though? Every wedding I’ve been to has always ended with women dancing barefooted and carrying their heels out in their hands. Unless your wedding is at a broken glass factory, then I can understand the need for footwear.

I agree with the parent comment that these are just a different type of uncomfortable. These kind of flip flops give me blisters between my toes. 

Someone else said something about slipper socks, though....now *that,* I would go for.
[du34006] (score 21, diepte 3) > Wouldn’t bare feet be even better than flat shoes, though?

On a dirty (from lots of people's shoes), very probably sticky with drink and possibly cold floor? No thanks. 

If they give you blisters in between your toes then fair enough, but I get the impression that that is not the norm. Whereas sore balls of the feet from heels are far more common.
[du31z44] (score 19, diepte 2) Slipper socks sound amazing. I've considered wearing comfy socks under my dress haha
[du35scm] (score 16, diepte 0) We did this for our wedding! Huge hit. Bought 70 pairs (a few for the guys too) and went home with 4 pairs!! We had 100 people at our wedding. 
We got ours from Old Navy during their dollar sale. I live in Old Navy flip flops during the summer!
[du35bqt] (score 12, diepte 0) Great idea!! Here's a photo of our lovely [toastmaster being swamped with guests trying to grab a pair of flipflops](https://imgur.com/WWcvi5a) - we were left with only 2 pairs of large at the end of the night (out of 30 pairs total) and a pic of my [bridesmaids getting me into a pair](https://imgur.com/oiLvDSN) too! 

Photo credit to our awesome photographer, Ami at [Rubie Love Photography](http://www.rubielovephotography.co.uk/).
[du34idg] (score 9, diepte 2) I'm definitely more on board with slipper socks!
[du34mu7] (score 8, diepte 4) I guess it depends on the wedding. I’ve never been to one with a floor that was sticky or cold (cold would actually be welcome to hot feet that are sore from dancing 😊)

I may have left with feet that were slightly darker on the soles than they were when I arrived, but I’ve always been partial to going barefoot so a little grime doesn’t scare me.
[du3bqiz] (score 8, diepte 1) Yep! They’re actually uncomfortable to dance in.
[du31wwg] (score 8, diepte 0) Went to a wedding with these last summer, absolute godsend! I had tights on but they came off with the heels haha!
[du307of] (score 6, diepte 0) These are such a good idea! I know I would use them! I often leave my cheap uncomfortable shoes on to avoid walking on the sometimes sticky and in my opinion always dirty (other people's shoes touched it!) floor! These would be perfect!
[du3o5jj] (score 6, diepte 1 OP) To each their own for sure! Flip flops certainly don’t have much support!
[du34kdd] (score 5, diepte 4) I get blisters between my toes and on the sides of my feet where the rigid, sharp plastic rubs.  I am a flip flop fan,  but they need to be fabric or well worn in.
[du33kse] (score 4, diepte 0) Oh man.. I went to a December wedding and ended up barefoot. This is a great idea!!!
[du3fs15] (score 4, diepte 0) Uhh.... Certainly better than heels, but flip flops are the worst! I'd rather go barefoot as I always seem to get rubbed raw and sore from lack of support unless I get those super ugly $60 plastic ones.
[du3c6e2] (score 3, diepte 0) One of my favorite wedding had these. Love it so much I am having it at my own.
[du3iymn] (score 2, diepte 5) One wedding we went to had them and the sides were a little  narrow and dug into the sides of my foot the whole time. I'm the go-barefoot-the-whole-time type.
[du34hf6] (score 2, diepte 2) Ah, you see I wear heels every day at work so have no problem staying in them all night.  I save that sweet release for when I get home as I'd rather keep my outfit intact while I'm out.  I can literally run in 4 inch heels, so a night's dancing is no biggie.  Practise, ladies!
[du34uij] (score 2, diepte 3) I work in fashion where anything goes and so most people spend their lives in trainers or DMs! I can walk and dance in heels no probs but I am too heavy to have that pressure through the ball of my foot for 12hrs. I have had heels that I've been able to dance around in all night but sadly they're usually my "interview pair" which are boring and black :(
[du343sh] (score 2, diepte 0) What a great idea!!
[du3gvx4] (score 2, diepte 1) The toastmaster looks so fancy!!
[du4ogwa] (score 2, diepte 1) I apologize for being ignorant but what is a toast master?
[du39xwa] (score 2, diepte 0) I'm thinking of doing this too! Our wedding is going to be on a beach.
Where did you get yours?
[du3cscj] (score 2, diepte 1 OP) I got them here: https://receptionflipflops.com

I was thinking of doing Old Navy but that site made it really simple and the prices were comparable (unless you’re able to get them during Old Navy’s annual sale).
[du3cy8l] (score 2, diepte 1 OP) Me too! I love to be on the dance floor but heels kill me after a while and barefoot is a no go for me with the broken glass and spilled drinks!
[du4dbpc] (score 1, diepte 5) I've had to wash my feet before getting into bed at weddings before haha!
[du4db2r] (score 1, diepte 3) I've kicked my shoes off and danced barefoot at weddings before but you've got to be careful about the floor in case of dropped glass or jagged bits if it's a slate floor or something.
[du3bsts] (score 1, diepte 2) Definitely regional.  I haven’t even seen flip flops in the wild (I live on the west coast) in ages!
[du5je3u] (score 1, diepte 2) He's a professional announcer. He helps herd the guests, keeping them informed & making announcements about food/plans/first dance etc etc. He announces the bride & groom into the room after they're married, plus he was a general dogsbody for my husband & I on the day, running errands for us and assisting with venue set up, and ensuring our day ran to time too (which it pretty much did!) 

Some venues have a day of manager to do most of that, but with 150 guests we wanted someone with more gravitas to help out with more front facing stuff. We loved having him, he thought of everything & nothing was too much work. He was great.

=== THREAD kvpd78 ===
SUBREDDIT: r/rheumatoid
DATUM: 2021-01-12  SCORE: 25  REACTIES: 32
TITEL: My bloodwork is normal, but my feet hurt so bad and seem to be getting worse
POST (source_id=post):
(geen tekst)

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[giznyj0] (score 14, diepte 3) I see. In addition to RA you can also try getting an evaluation for neuropathy in your feet. Your arches seems pretty high in the picture.
[gizlf6l] (score 6, diepte 0 OP) My bloodwork is all completely normal. I’m feeling frustrated because I work 12 hour shifts and I can barely walk a couple of hours into my shift. And yet I have nothing in my bloodwork to indicate that I need treatment.
[gizo6dy] (score 5, diepte 5) Reg neuropathy, generally a neurologist will evaluate. About the high arches - do you have a family history of charcot Marie tooth?
[gizon4d] (score 5, diepte 0) As someone who also has issues with her feet due to the fact that I have almost no arches at all (thanks, Mom, for the genetic defect. I hate it.), I feel ya.
[giznl8i] (score 3, diepte 1) Do you also have any numbness or tingling in your feet?
[gizobb9] (score 3, diepte 6 OP) No I have never heard of that. I will look it up. Btw I have a small brain tumour and a chiari and my neurologist has been no help to me whatsoever ☹️.
[gj02f8k] (score 3, diepte 8) Wow, her feet do look like that!
[gizz9gm] (score 3, diepte 1) Me too! With my crooked toes and my nonexistent arches, it causes so many other problems. Sorry you experience that!
[gj20a8l] (score 3, diepte 2) I’ve had RA for 30 years. My x-rays show deformity in my hands, but apparently my knees, ankles, hips, spine, etc. are all fine despite pain.
[giznnk8] (score 2, diepte 2 OP) Yes sometimes the numbness and tingling is the worst symptom of them all. Especially if I’m standing for any period of time.
[gizo1p1] (score 2, diepte 4 OP) Yes I have very high arches. I will look into that. Would xrays help with this? My xray results are still pending.
[gizojbi] (score 2, diepte 7) If no family history then very unlikely its Charcot Marie Tooth. Your high arches made me think of that. Hope your issues get resolved. Also RA can these days also be seronegative. So probably worth pursuing with the rheumatologist as well.
[gizz54t] (score 2, diepte 1) My feet don't look like yours (I'm so sorry, they look very painful,) but I was diagnosed with neuropathy and RA around the same time.  I never had any blood work changes, but medication for both neuropathy and RA has helped.   I still have pain, but it's not nearly as bad as it was.  Good luck, I hope you get a diagnosis (and treatment!) soon!
[gj03pz5] (score 2, diepte 0) I've only ever had barely elevated blood levels, even when my symptoms are severe. Go talk to your specialist anyway.
[gj03svq] (score 2, diepte 1 OP) Thank you
[gj06i5b] (score 2, diepte 0) Do you have custom arch supports? I am also a member of the high arch club and I have to wear custom arch supports. All of the store premade ones don't touch my arch at all.
[gj15pqn] (score 2, diepte 0) Lupus and JRA here. 
I don’t know if this will help or not, but when my feet were that bad my podiatrist put me on a ten day prednisone taper and wrote a specific referral to her own rheumatologist. At that point I had tried cortisone injections, ice, insoles, night brace, stretches, physical therapy, Voltarin and so much ibuprofen I developed stomach bleeding. 

I see you are already seeing a podiatrist. I was lucky bc my podiatrist also has lupus so she recognized my symptoms and knew that treating the feet only wouldn’t solve the problem. I also had swollen knees that I thought were from walking funny on my bad feet, a “sunburn” that was rough and wouldnt go away despite being militant about sun protection, uveitis, and colitis which all seemed unrelated according to my GP. 


It’s not an actual solution, of course, but it helped get me in to a rheumatologist diagnose the issue. When “plantar fasciitis” and “overuse injuries” suddenly resolve with prednisone and also my eye pressure, diarrhea, skin rash and joint pain do you it’s hard to ignore. I am almost always seronegative. I’ve had a borderline ANA on only a few occasions, they never seem to test until the worst of a flare is over! Thank god I got in bc I had protein in my urine and my liver looked like it belonged to someone with a severe drinking problem. 

Anyways, long winded story but if you haven’t tried prednisone yet see if that helps...? 

And I know that meds for RA are limited and that sucks but if you haven’t pursue biological or something more aggressive then maybe push for that? 

I hate to see someone suffering from foot pain! I know how bad it is.
[gj1ize7] (score 2, diepte 2) I work on my feet too, I know that pain. They still hurt but I’m able to get through my days now. Ice on my lunch break helps. (I mean, it makes it hurt worse at first but seems to help get me through the end of the day better)
[gj1vqnm] (score 2, diepte 0) This shit drives me insane. I have chronic pain, but according to my doctors that doesn’t matter because my blood work is normal. In vet med, one motto is “treat the patient, not the numbers.” I wish human med was the same.
[gizolvf] (score 1, diepte 8 OP) Okay thank you
[gizzcet] (score 1, diepte 2 OP) Thank you. Can I ask you how you were diagnosed with neuropathy?
[gj1caqs] (score 1, diepte 1) I’ve had seropositive RA for six years.   My Inflammation markers are slowly climbing, but my symptoms sometimes are horrible.  It’s as if the pain and the blood work aren’t connected.  My physician goes strictly by the bloodwork.
[gj1dd60] (score 1, diepte 2 OP) If my physician goes strictly by the bloodwork. I won’t get any treatment.
[gowq2e3] (score 1, diepte 3) I found a new rheumatologist and I got a Vectra RA test.  We will see where this all goes.  Good luck to you.
[gj06q70] (score 1, diepte 1 OP) Yes I have a podiatrist who does them with all kinds of measurements and scans etc. I can barely walk without my orthotics.
[gj0o8f8] (score 1, diepte 0) I hope you get some relief, that is awful. You're nails sure do look pretty! I see kitty back there.
[gj0rznp] (score 1, diepte 1 OP) Thank you!
[gj0w9er] (score 1, diepte 0) RA and other types of autoimmune arthritis are commonly seronegative. This means that normal blood work does not rule out the possibility of RA. Normal X rays also do not rule out RA: they check for permanent joint damage. If you haven’t been referred to rheumatologist yet, insist on that referral. The only way to definitively know whether you have RA is to have ultrasound or MRI of the affected joints. If your X rays and bloodwork continue to be normal, request joint ultrasounds or MRI. Make sure to have the imaging reviewed by 1 or 2 rheumatologists. I hope this will help you get some answers.
[gj16d57] (score 1, diepte 1 OP) Thank you so much for this! My NP was planning on putting me on prednisone is the meantime but she wants to do some research first because I only have one kidney. I can’t take voltaren or ibuprofen either so I can’t wait to get to the bottom of this. I work 12 hour shifts and I really can’t take time off of work until I have a valid reason. But lately I’m limping by about the  2nd-3rd hour.
[gj1dsq8] (score 1, diepte 1 OP) Thank you for the suggestions.
[gj1w1dt] (score 1, diepte 1 OP) I know what you mean. Have you had any xrays done? Mine are still pending. Maybe my doctor will treat on them.
[gpt2trn] (score 1, diepte 0) I had a nerve test done on my feet cause I have the tingling and numbness, also feels like I am walking on rocks.  The nerve test hurts awfully bad.  All I got was an answer of it must be Diabetic Nerapopathy.  I get lyrica 200 mg twice a day but only thing that seems to help is Morphine for my back.

=== THREAD 11getx6 ===
SUBREDDIT: r/Fibromyalgia
DATUM: 2023-03-02  SCORE: 16  REACTIES: 32
TITEL: foot pain
POST (source_id=post):
Does anyone deal with foot pain at night? One of my feet especially just kills me to the point it wakes me up.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[jaocxjz] (score 6, diepte 0) Yes, it's usually fluid retention that does it to me. Foot gets puffy/swollen and painful - elevating it on cushions can sometimes help with the pain, so I can get back to sleep for a bit.
[jaod9of] (score 4, diepte 1 OP) I don't get swelling at all so idk what's causing it. I generally put Diclofenac gel on it and take a pain reliever but goodness I wish I didn't have to deal with it.
[jaoepuu] (score 3, diepte 0) Yes  but no solution! I would still talk to Dr about it. Also no swelling . I hope you find cause and a great solution.
[jaogv3s] (score 3, diepte 0) Yes but it’s pretty constant, worse if I’m on my feet more. Mine is plantar fasciitis from this summer and it just never heals. Could you have someone injured it like this and it affects more at night?
[jaopgbo] (score 2, diepte 1 OP) I did have plantar fasciitis a year or so ago. Injections and a compression foot sleeve as well as arch support shoes helped that.
[jaopkrw] (score 2, diepte 1 OP) I'm definitely going back to the foot doctor. Already dealt with plantar fasciitis with tendonitis
[jaov1ko] (score 2, diepte 0) I have occasionally had my feet hurt it’s so annoying. I had some castor oil and rubbed a little on the bottom of my foot and put a sock on . Did this in the morning/evening and within the week the full pain was gone. I went a year without any foot pain and when it comes back I do the same thing again. I use Home Health Original Castor Oil . I know it sounds crazy and wild but there are times when I ache so bad I will try anything.

My cousin was having plantar fasciitis issues and I suggested the castor oil and it helped them. Try this and see if it helps. Good luck
[jap6rsd] (score 2, diepte 1 OP) Thanks for the suggestion 🙂
[jap8gj3] (score 2, diepte 2) You’re welcome. The elders in my family say castor oil is a healing oil and cures everything.
[jap7se6] (score 2, diepte 0) Covid gave me sharp pains in my fingers and toes like I’ve never had before. Craziness. 
Either long-covid or extra fibro-fun keep it coming back.
[jaq1wo9] (score 2, diepte 1) That’s exactly what I’m feeling right now two months after covid. I’m investigating with a rheumatologist if it’s long covid or fibro but he said it’s too early to be sure. The pain in the fingers and toes makes me unable to do chores and sometimes work, I’m going crazy over it.
[jaya4io] (score 2, diepte 4 OP) That should help but he might end up prescribing gabapentin or Lyrica what ch is effective
[jaz579k] (score 2, diepte 5) Yeah, I was so hoping for a prescription of gabapentin, but he wants to be sure and wait a couple months :(
[jatok7s] (score 2, diepte 3 OP) I hear ya!
[japbd9s] (score 2, diepte 0) My feet hurt all the time. I saw a podiatrist for something else and mentioned this and he told me it’s nerve pain and that my physical therapist should focus on my lower half.
[japqp3t] (score 2, diepte 0) I use a massager before bed on my calves and feet. Helps with restless legs too.
[jatijo0] (score 2, diepte 1 OP) Good idea!
[japrq3c] (score 2, diepte 0) The muscle connected to my big toe, through the arch of my foot, will spasm periodically and pulls so tight it bends my big toe down. It’s extremely painful. It happens in both feet but more often in the right. Idk why it happens.
[japtthi] (score 2, diepte 0) I’ve been using CBD lotion on my feet the last couple weeks and it’s been a miracle for me.
[jaq198j] (score 2, diepte 0) yesss. but especially my toes, and sometimes one or two particular toe will feel on fire, broken, or some other feeling. the worst.
[jaq1als] (score 2, diepte 1) and like another commenter, if I'm on my feet more it'll hurt the worst at night.
[jatides] (score 2, diepte 1 OP) Yea my toes will hurt too
[jaq5vcr] (score 2, diepte 0) I do yoga before bed and stretch very regularly. That usually helps
[jb8mle0] (score 2, diepte 0) I'm sorry to hear that you're experiencing foot pain that wakes you up at night. There are several possible causes for this type of pain, such as plantar fasciitis, arthritis, poor circulation, nerve damage, or restless leg syndrome.  It's important to talk to a healthcare provider to determine the underlying cause of your foot pain and get the right treatment. In the meantime, there are some things you can try to relieve your symptoms, such as wearing comfortable shoes, doing stretching exercises, using ice or heat packs, elevating your feet, and taking over-the-counter pain medication (if it's safe for you).  Remember to be patient with yourself and take good care of your feet. With the right care and treatment, your foot pain can improve, and you can get back to a good night's sleep.
[jaom1jo] (score 1, diepte 0) Have you seen a podiatrist?  There are a couple of foot problems associated with Fibromyalgia.
[jatiqfw] (score 1, diepte 2 OP) Have you tried a nerve pain medication?
[jaxofak] (score 1, diepte 3) Not yet, he just gave me Prednisone lol
[jatiocl] (score 1, diepte 1 OP) Oh no! Like it damaged the nerves?
[jatoggp] (score 1, diepte 2) Yeah, that makes sense - but I don’t know for sure. 
I’m still hoping it goes away some day (like all the other fibro stuff, lol)
[jatiiaz] (score 1, diepte 1 OP) Do you have plantar fasciitis?
[jatikxs] (score 1, diepte 2) No
[jatif55] (score 1, diepte 1 OP) I'll have to try that!

=== THREAD wl7xzo ===
SUBREDDIT: r/Hypermobility
DATUM: 2022-08-10  SCORE: 10  REACTIES: 32
TITEL: Extreme foot pain
POST (source_id=post):
I’m having some of the worst pain of my life right now and I absolutely don’t know what to do.

On august 8th I woke up with foot pain in my right foot. It is on the outside part of my foot and I’ve had similar but less painful foot pain like this before. It fluctuates from a 5-8 out of 10 and seems to exacerbate my dysautonomia. I have a pretty high pain tolerance and this has me near tears. 

The foot pain doesn’t improve with resting my foot or not using it, in fact the less I use it, the more it hurts next time I need to get up. Right now I can’t really stand or walk because it’s so incredibly painful, but it also hurts when not in use. 

The only thing that makes it feel better is pressing the bottom side of my foot up, but it only helps while pressing and immediately goes back to the pain when I stop. 

In 2018 I had similar foot pain and saw a podiatrist who sent me for a foot MRI and physical therapy. This feels significantly more painful and I’m wondering if it’s related to hypermobility. Taking Tylenol barely helps. 

Has anyone had anything similar and did anything help? I’m requesting my partner pick me up a cane because I can barely get to the bathroom. 

I know not to ask for medical advice but I’m just stuck here in my room in so much pain and I don’t even know where to start. I did message my primary care doctor who diagnosed me with hypermobility though.


ETA: It’s the next day, went to an urgent care orthotic place. Diagnosis for now is peroneal tendonitis. They gave me a boot and crutches. I see the foot doctor Tuesday to make sure.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[ijrt15f] (score 7, diepte 0) Plantar fasciitis perhaps? Do you have good shoes with arch support? This is likely one for a physiotherapist my friend

In the shorter term it might help to wrap some kt tape around your foot to help lift the arch to where its comfortable
[ijrx2co] (score 3, diepte 2) Ahh I know where you mean now, I've also had some issues with that spot! I mostly kept off it and it wasn't as severe for me though.

Shoe inserts are generally the way to go in my opinion. As for shoes with good arch support, harder to say. I wear doc martens with gel arch support inserts and that does the trick, though I know others who visited running/hiking shops for a foot assessment and some advice on which shoe to get.
[ijseqpr] (score 3, diepte 0) I had a nerve crushed by wiggly tendons in my left foot. Took 8 months to recover and I still get low-grade pain in the spot. Because it was entirely caused by hypermobility it took them months to properly diagnose it.

If it's intense and shows little to no injury I'd suspect nerves.
[ijshhqv] (score 3, diepte 0) Some bones in my feet (sorry, idk which ones or their names) dislocate quite easily if I walk on hard surfaces too much, or step weirdly etc.

It feels ‘wrong’ (and sickeningly painful) walking when it’s like that, but I’ve found that sometimes it’s the only thing that shifts it back into place… 

I usually feel the worst pain along the outside of my foot, as well as under the arch, and kinda on the top surface?? Sorry, I’m bad at articulating body stuff 😅

Apparently orthotics can help with this issue— not sure if it’s what you’re dealing with, but it sounds like seeing a different/new podiatrist might be a good idea, if that’s an option.
[ijtdupt] (score 3, diepte 0) Please look up cuboid syndrome. I have it in both feet.
[ijruen7] (score 2, diepte 1 OP) It’s not by my heel, it definitely could be an arch problem. It’s just the outside side of my foot though. I’ll ask my partner to pick of kt tape.
I used to have inserts from the podiatrist but I’m not sure where they went. Where would I get good arch support shoes?
[ijrwdiw] (score 2, diepte 0) is it a sharp shooting pain? or like a burning pain? or how would you describe it? 

I've had both before, if I were to guess it was from a pinched nerve. I used to have really tight muscles and at one point my entire left tibia area felt like it was on fire for a day, I freaked out and got a CT scan that didn't show anything. A few years later I started exercising regularly and using the massage gun on myself once every few months and I haven't had any issues since.
[ijrwmwe] (score 2, diepte 1 OP) It’s like sharp and shooting and sometimes throbbing. I was walking around an aquarium yesterday and it hurt but not as bad as today, but I just can’t walk on it for long or else I start to feel sick.
[ijsa33k] (score 2, diepte 2) I highly recommend getting it evaluated by your doctor and a physical therapist to rule other things out.
[ijsigge] (score 2, diepte 1 OP) I’ll definitely ask about that! It feels better if I push it in the right way and doesn’t exactly feel like other nerve pain I’ve had but I will make sure to keep it in mind!
[ijshrtj] (score 2, diepte 1 OP) No worries! Yes I’ve had similar foot pain, but never quite this bad. After looking up some cuboid bone sublexation and dislocation I’m pretty sure that’s my problem and I’m going to call my doctor tomorrow about it. I already left him a message but he’s a busy guy treating like 70+ MCAS and hypermobility patients lol.

ETA: definitely going to look into orthotics and a physiotherapist.
[ijsj5vc] (score 2, diepte 2) Omg big mood about your doctor 😅

I hope you get some relief asap— such an awful pain having something subluxated/dislocated, but *especially* feet! Good luck 💖
[ijsk5t4] (score 2, diepte 3 OP) Thank you! <3 I actually just looked and I might try an urgent care orthotic place tomorrow 15 minutes away.
[ijslpxp] (score 2, diepte 4) Great idea! Got my fingers crossed (very gently so I don’t dislocate them 😂) for you!! 🤞🏼💕
[ijt05b1] (score 2, diepte 1 OP) No Morton’s toe, doesn’t feel like a pebble or anything in shoe, no piezogenic panpipes. I think I sublexed my cuboid bone, there isn’t any visual thing going on with my foot except for maybe a little swelling on the outer side.
[ijt0qso] (score 2, diepte 2) I'm sorry to hear it pain.   I feel ya.  They wanna shave the metatarsal bone down or something in my foot.   However, while I lay or while I sleep it either the top of the foot where it bends.  Just throb at night.  Or it's the Morton's crap.   I have the Piezogenic things bbit mine don't hurt.   Guess more just wondered if u see em on ur feet. I know diabetic nerve stuff can cause feet pain.   Good luck on your journey!
[ijwfwur] (score 2, diepte 0) That definitely sounds like Plantar Fasciitis! IS it worse in the morning? I'm sorry to hear - eventually when you're walking definitely  invest in good shoes/insoles. I've tried every brand of insoles on the market. Ultimately, I switched from my custom insoles to this brand called [Fulton](https://walkfulton.com) and immediately all my PF pain went away (and foot pain). These are made from cork so they mold to your arch and absorb shock/impact. a bit pricey but obviously way more affordable than custom, and really comfortable.
[ine38tk] (score 2, diepte 0) Sounds like peroneal tendonitis to me. Thats what the doctors tell me I have too. I've had an MRI - no tears but definitely not totally normal. 

The pain can vary. Some days it just feels kind of off, like I can tell I'm injured but the pain is lower. Sometimes its more flared up and makes me feel nausea.

The pain has moved around a bit. Was mostly just below the ankle bone on the outside. Had a steroid shot and a few weeks later the pain is mostly near and under the fifth metatarsal bone.

I also have a swollen feeling on the top of the foot down to the side.

So far I haven't been able to find relief and am close to signing myself up for debridement surgery. 

Voltaren Gel and icing it helps to get through the days.. but never actually fixes it.

You can for sure expect the foot to feel stiff and weak after being in a boot for a while. I wore one for a couple weeks and it felt like I was getting worse so I took it off.

Best of luck to you. This injury sucks.
[inel1rc] (score 2, diepte 2) That's good you're improving. Keep it up.

If it gets worse or you find yourself going backwards get the MRI.

And yeah for the most part doctors aren't of much help with this tendon stuff. They're more about pain management and making a diagnosis. 

Your best bet going that route is getting an MRI, figuring out exactly why you have the pain you're experiencing - and begin physical therapy with a PT who can help. Stretching, strengthening, and finding and fixing imbalances will certainly help.
[ijs94yo] (score 1, diepte 3 OP) I hope I can try that. It’s never been as bad as it is today. I literally had to scoot down my stairs and lean on a cane and my partner to get to the couch. I cried while getting to the stairs it’s some of the absolute worst pain I’ve ever had, and I’ve had a kidney/liver transplant and other multiple surgeries.
[ijsnheh] (score 1, diepte 2) does it feel like the nerve? tendon? muscle?
[ijs9w3j] (score 1, diepte 1 OP) Wow! I wonder if that’s my problem! The cuboid is right about the most painful area!
[ijsauzy] (score 1, diepte 3 OP) I messaged my doctor and will call tomorrow. My physical therapist can only see me if my doctor prescribes physical therapy again because they deemed my back issues “fixed” after teaching me some exercises to help my core. It gives me some hope that it can be fixed though if it’s a subluxation.
[ijszdz4] (score 1, diepte 0) Is it Morton s toe.  Or a morton neuroma?  Do u have hammer toes? Also,  the Piezogenic papules  can hurt too. Do u have them?
[ijt0zxq] (score 1, diepte 3 OP) Thank you! I’m sorry you have all of that.
[ijtv7cy] (score 1, diepte 1 OP) I think this is exactly what it is. I’m hoping someone can move my cuboid bone back into place.
[ijulw7k] (score 1, diepte 2) There are videos on how to do it yourself. It's tricky but it can be done. I've found that compressive ankle/foot supports with Velcro really help.
[ijwgr1m] (score 1, diepte 1 OP) That’s cool. I can do that probably. The doctor today said I have peroneal tendonitis so I’m in a big boot and crutches right now. I thought it was worse in the morning at first but now it’s awful constantly so I don’t know anymore. I also have swelling on my ankle and side of foot. I can’t take nsaids orally so I’m using a topical gel nsaid called Voltaren (diclofenac sodium, 1%)

I’m kinda hoping to get more answers but my next appointment with the foot doctor and not just the urgent orthopedic person is on Tuesday. Seems like a lot of us hypermobile people have foot problems though.
[ilfsclc] (score 1, diepte 0) I have posterior tibial tendonitis after foot surgery and a fire academy.  It’s insane how painful every step is and never having any relief now that I’m in the field. Have you tried Voltaren?
[ili8et3] (score 1, diepte 1 OP) No, unfortunately I can’t take NSAIDs. :/ Right now I’m using special gummies for pain.
[ir4uzgp] (score 1, diepte 2) Wear Hoka Recovery slides they’ve saved me a lot of pain
[inegiky] (score 1, diepte 1 OP) Thank you. It’s been almost a month now and my pain is better. I got really desperate and got some gummies from a dispensary to help. Honestly I don’t think I would have been able to go to school at all if I hadn’t. 

I wear the boot when walking somewhere far, but without the boot I feel pretty weak and unstable on it. It pops a lot, and the uncomfortableness is primarily under the bone that sticks out on the outside face of the ankle. I should probably make another appointment to get it MRI’d or something, but the doctor was so useless last time I’m hesitant.

I’m sorry you’re still hurting too. I wish there was an easy fix.
[inemx2b] (score 1, diepte 3 OP) I think I will call to make an appointment to get prescribed PT. They really didn’t help me with pain much at all. I can’t take NSAIDs and that’s basically all they recommended. :c
[lr9ulb4] (score 1, diepte 1) u/BytesInFlight did it ever get better?
[lr9uzmy] (score 1, diepte 2) Yep. Tried a million things but the only thing that worked was carrying on with my life and letting it heal when it wanted to. Just took a really long time to fully go away to a point where I stopped thinking about it.
[iv1o1v6] (score 1, diepte 0) Got this and likely tarsal tunnel. 1dy doctor did stuff and confirmed it then we talked about surgery then she relocated next guy I went to when I got tarsal tunnel didn't do anything all really and tried to claim everything was fine without doing any testing so I got Dr Scholl's for my standing job and limped around with my bad leg too.
[ocfd5k8] (score 1, diepte 0) Same EXACT issue, I don’t think it’s peroneal tendinitis though because everthing I see about that involves ankle pain. I have zero ankle pain, only extreme pain below the bone that stick out and along the outside edge of my foot, any advice?
[ocfm6se] (score 1, diepte 1 OP) Oh! It turned out that for me it was gout! I have had a kidney transplant so it’s probably related to that. 

However, this also lead me to also getting custom insoles because my feet, ankles, and knees are hypermobile, and that helped a lot too.
[ocfms4q] (score 1, diepte 2) Really, gout? That’s arthritis right? I wonder how went from that first diagnoses in the OP and then arthritis
[ocfnd8f] (score 1, diepte 3 OP) Yes, it’s when uric acid crystalizes in your joints! It’s extremely painful. I don’t think the first place I went was qualified I guess? They were an orthopedic place. I went to a podiatrist after it didn’t get better and he said it was absolutely gout. They put me on a preventative and I haven’t had it much since, but when I do have it since I can’t take NSAIDS I take like, half a delta 9 koi gummy for a couple days.
[ocfnxuq] (score 1, diepte 4) What side of your foot was it in? Like big toe or small toe? Cuz mine is small toe
[ocfoagt] (score 1, diepte 5 OP) I’ve had it several places, ankle, toes, top of foot. It seems to be able to be anywhere there’s a joint there.
[ocfogcb] (score 1, diepte 6) Oh I see, taking NSAIDs is risky for me as well, so it’s tough out here
[ocfque9] (score 1, diepte 6) Also if you don’t mind, what kind of CKD did you have?
[ocggjgg] (score 1, diepte 7 OP) I have ARPKD/CHF. Autosomal recessive polycystic kidney disease with congenital hepatic fibrosis. lol A mouthful! Was diagnosed at birth and had a kidney and liver transplant age 19.

