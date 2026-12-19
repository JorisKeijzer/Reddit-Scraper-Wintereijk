# Label-batch batch_0322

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
Schrijf het resultaat naar `batch_0322.labels.json` in dezelfde map, als JSON-lijst:
`[{"post_id": "...", "label": {...ThreadLabel...}}, ...]`, één item per thread
(4 threads: 15v1f03, 11qqb09, 1r6f9f8, pn1lgp).
Importeer daarna met: `python -m vocscraper import-labels`

=== THREAD 15v1f03 ===
SUBREDDIT: r/BarefootRunning
DATUM: 2023-08-19  SCORE: 20  REACTIES: 38
TITEL: Why do I keep reading that plantar fasciitis is caused by a lack of arch support?
POST (source_id=post):
I recently started training my feet because I developed a toe deformity around my small (pinky?) toe and started to question school medicine a bit. Now, the plantar fascia spans at the bottom on the foot. So, if I have a shoe with arch support, would it push the fascia up and therefore stressing it even more and further worsening the inflammation? I think of it as a rubber band, if I pull on it (arch support) it gets longer and pulls more at its anchors. Do you agree? Also, might not be true but I read somewhere that crocs are bad because they don’t have heel support and can lead to hammer toes and so on. Why is heel support important? I don’t think I agree with that either.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[jwu3aoh] (score 34, diepte 0) arch support for PF is like a cast for a broken bone. it gives it rest allowing it to heal in theory. where it goes off the rails is most people then rely on arch support in perpetuity and pay no attention to rehabilitating the foot by strengthening the intrinsic foot muscles or improving gait mechanics, etc, so that you no longer need the support.
[jwu4ujp] (score 12, diepte 0) I read this and it made me very hesitant to try barefoot shoes. When I finally did, the pain went away. Years of pain. Sorted.
[mmiq16s] (score 11, diepte 0) Arch support, when done right, reduces plantar fascia strain—not increases it. Crocs lack structure, which can lead to toe issues. I use Stride Soles—custom support without overcorrecting. Total game-changer.
[jwte5gp] (score 7, diepte 0) I think the idea is that solid arch support keeps the fascia stretched so they can’t lock up. What it fails to account for is that you also need to be exercising the muscles in your feet, not just suspending them in a permanently arched position.
[jwuk8wh] (score 7, diepte 1) This is the right answer. It’s a cast, it should be taken off when symptoms subside and then exercises should come into play to truly strengthen the feet
[jwtmoes] (score 6, diepte 0) An arch brings the two ends of the fascia together, thus taking tension off the Plantar Fascia.

An elastic arch support does this in a way that allows the intrinsic foot muscles to be active.  Strengthening the foot and Tib Ant, and ‘stiffening’ the ankle are a good help in transition to barefoot.

A tight calf pulls on the back of the calcaneus bone which acts to flatten the arch. -So stretch.

Heel support is important in a typical heel strike in a shoe-wearing gait.  With bare feet, a shorter stride means the forefoot plays a role in stabilising the heel. 

Crocks are the worst of all worlds if the foot is week and needs support IMHO.
[jwv6zq3] (score 3, diepte 1) I have a similar story. I was getting plantar fasciitis from skipping and boxing, lots of time on the toes. So, after interneting, I added arch support to my already pointy toes boxing shoes. Gets better for a bit, then comes back with a vengeance. 

So I got some wider shoes but kept the superfeet insoles in them, still believing conventional wisdom. It helped but the pain was still there. 

One day I was skipping and the pain was so frustrating that in the 60 second break between skipping sessions I took out the insoles just to see. And just like that, pain was gone. From terrible to gone, one minute later. 

That realization hit me like a ton of bricks and I've been fully on the barefoot train since then.
[lgnubou] (score 1, diepte 1) And is ironically what a foot dr recommended I wear. So thats concerning.
[lgp7h83] (score 1, diepte 2) The crocs?  They can be an interim measure to manage pain, just because they are so cushioned, if the fascia is tender at the point of insertion onto the bone.  Unloading the tissue in distress can be an important first step.  Beyond that though crocs just entrench weekness.

But longer term, the foot needs to be able to deal with more real world forces, so mobility, strength, proprioception, gait and whole of lower limb, may all need attention.  At a rate of change that all the tissues can manage.
[njm5v99] (score 1, diepte 3) Lol I just realized I was the person you replied to.


Ya On vacation and its all hurting again sigh. I dont use crocs now but birkenstocks arent any more helpful!


That dr never indicated it was temporary footwear. I see so many ppl wearing them too.


I cant tell at this point if its peroneal tendonitis, PF or both.


Calves are sore too.


Sigh!
[lnonmqy] (score 1, diepte 1) what excercises would you recommend
[losejij] (score 1, diepte 1) I'd like to know what exercises as well
[lotn38n] (score 1, diepte 2) look up short foot (or doming), as well as toe yoga, and walking on all 4 sides of the feet. (heel, toe, supinated, pronated)

but on top of that I'd be doing glute medius exercises like clam shells or crab walk, and working on single leg balance with bent knee

may also need Copenhagen planks for adductor strength
[lpnlmzs] (score 1, diepte 3) Thank you
[nkgvj6q] (score 1, diepte 3) This is what I love most about barefoot shoes. There are four sides of the foot, not two. My body feels more equally engaged wearing them.
[nm13ktv] (score 1, diepte 3) Yes gonna look up
[lvku0aj] (score 1, diepte 1) The reality is most people are not going to do daily exercises and stretches to see improvement in foot function/health and will continue to wear overly cushioned shoes. Knowing that, orthotics become the best alternative. Stride Soles is what I got for my PF pain, and it's really helped offload the pressure. The PF pain has gone away, but i'm just used to wearing them now in my shoes.
[lvnel52] (score 1, diepte 2) it depends on what you'd rather do, wear orthotics for the rest of your life or put some effort into rehabilitating your feet.

it doesn't have to be hard, wearing minimal shoes or going barefoot actually has similar effects to following a foot strengthening program.

depends on your own priorities and goals in the end.
[njm62mb] (score 1, diepte 1) No. The problem in my experience is drs tell patients they always need to be in shoes. Thats what I was told anyway.


Drs, and ive seen 3 now, just send you to PT. They dont discuss strengthening at all or gait or anything.
[njp7snu] (score 1, diepte 2) sure, they generally just don't know any better.
[njpbkey] (score 1, diepte 3) Sadly thats what it looks like.
[nm13zym] (score 1, diepte 2) I hate shoes
[nm18klr] (score 1, diepte 3) Im to a point where I do too tbh.

I think Im going to look at foot strengthening exercises and barefoot shoes. I think the birkenstock arizonas I wear are semi close to barefoot in terms of the drop or whatever.

Idk but I think Im going to try something else here soon.
[jwu3s0p] (score 1, diepte 0) It's precisely the opposite,  arch support causes this in many cases.
[nm148vk] (score 1, diepte 1) Wow
[jwwki6f] (score 1, diepte 2) Im starting to wonder if we would see a lot of records in running be shattered if athletes were more aware of how bad the average gyme shoe is for your foot.
[jwwtrbl] (score 1, diepte 3) I think about that, A LOT! And I'm not sure..

On the one hand, I'm certain most athlete are underutilizong their foot musculature. For some sports, like sprinting, boxing, sports on the toes, I'd agree with you, there are probably gains to be had. 

But for events like the marathon, I'm pretty conflicted. I think the heel-toe big foam method of walking and running may be more efficient, otherwise records would be set by forefoot strikers, and they are not. Now, if the shoe makers put their carbon plates and special foams into shoes with wide toe boxes and zero drop, who knows?
[n4oonoh] (score 1, diepte 4) Is heel toe method walking and running bad? I was always taught thats how you have to run or walk
[n4pcxyi] (score 1, diepte 5) I think everyone heel strikes to a certain degree,  but it's a bad way to think about and teach walking/running. When you think heel toe, you overemphasize the heel strike. Most people, even barefoot, will heel strike first (while walking - running is another thing). But barefoot the landing is very soft and subtle, with a short step. With modern foam shoes, and the heel toe instruction, people kick their legs out far forward, landing heavily on the heel. I would argue that that is only possible with those big shoes, and while it may be more efficient (perhaps by loading the skeleton more than the musculature), it certainly isn't the natural way to walk. 

Anyone who spends a significant amount of time barefoot, or even in minimal shoes, will develop a much softer foot strike.
[n4pd7fg] (score 1, diepte 6) By softer you mean more of the arch area would be on the ground? So it would be flatter?
[n4plofn] (score 1, diepte 7) Yes, your toes wouldn't be pointed up to the sky as much
[n5rsdvw] (score 1, diepte 3) If you ever get to hold a track sprinting shoe, you'll notice it is basically a reinforced barefoot shoe with spikes in the forefoot area. No cushioning whatsoever, and no heel touch either. I'm pretty sure their mechanics are already very similar to a barefoot runner in that regard, but the reinforcement makes the sole stiffer and more spring-like. They are not using average gym shoes.
[koh3tq6] (score 1, diepte 2) you didnt have plantar F then is all i can an say
[nm12927] (score 1, diepte 3) I got a question my foot has done it a few times and this past week my toes where burning on one. Foot then woke up with my heel burning I mean hurting burning bad i got on here to read ab the plantar f it not having sharp pains yet but burning and on the other foot toes are burning it hurts is this planter f?
[nm1ryf8] (score 1, diepte 4) I never experienced the burn personally.. not to say that couldn't be a symptom but if it is true PF you will experience pain like no other when you get out of bed in the morning and take that first step.  Feels like a 1000 needles in the bottom of your foot(or worse).  I wonder if the burn is more due to circulation? (or lack of in the foot area)
[nm2cexm] (score 1, diepte 5) Could be my leg getd cold some timed  this burning just got worse lately
[mfjscnj] (score 1, diepte 2) What shoes
[mo6yaj4] (score 1, diepte 1) What do you mean bear foot shoes? I had surgery on my feet several years ago, I was pain free for a long time. But I gained weight back after having my daughter, and the pain is back with a vengeance
[nm10adb] (score 1, diepte 1) What are barefoot shoes
[nou1oxh] (score 1, diepte 2) Flat flexible shoes. Basically get the mechanics of barefoot walking/ running with the protection and grip of shoes.
[jwvexrj] (score 1, diepte 0) the way i look at it is that doctors 100 years ago thought they knew everything, turns out they didn't, doctors 50 years ago thought they knew everything (electroshock, lobotomies..), turns out they didn't, and now doctors these days think they know everything... what are the odds that they are wrong? 

i have a profound mistrust of modern medicine, too many egos, too much utter BS. it can be beneficial, but it can be harmful just as often.
[jwvzkmh] (score 1, diepte 0) Barefoot shoes increase forces to the tissues of the foot, most notably the intrinsic foot musculature and musculature attached to the achilles. Plantar fasciitis is a piece of connective tissue absorbing too much force and becoming inflamed. Supportive shoes takes some force away from this connective tissue. Barefoot shoes place more force on all of the structures, forcing the muscles to adapt and become capable of absorbing more force. The more we can spread force across all these structures, the less likely one piece of tissue, eg the plantar fascia, will be irritated by over use. Barefoot shoes are a great way to start the process of spreading force across all the foot structures but arch support gives an immediate effect of less force being absorbed by these structures because the support is performing this role instead. Both barefoot shoes, foot strengthening exercises and arch support have their place in treatment of this type of condition.
[jwx82xd] (score 1, diepte 0) this is a great question to pose in r/FootFunction, also lots of info pinned at the top of the post.
[jwz84zx] (score 1, diepte 0) My plantar fasciitis was treated with both exercises and a specialty insole. This combination really helped with my immediate pain, and extended my walking range from 2-3 km to 4-5 km. However, plantar fasciitis started to go away only after I started walking in barefoot shoes, and took on running again. Took around 5 years in total to completely get rid of it, and I feel like I will never use the post-1970 style running shoe again!
[jye6uka] (score 1, diepte 0) Anatomically, I think you are incorrect. When the foot is in the arched position, the fascia are tightened and when your arch collapses, they stretch. However, I think you are correct that arch support is not the answer. I'm not even a barefoot runner but anecdotally, I think arch support made my fascia tighter so that anytime I didn't have it, it was be super painful.

The first time I had plantar fasciitis was after a doctor suggested using arch support in my daily casual shoes because I was having issues with Morton's neuroma. Anytime I wore a shoe without arch support or walked barefoot (even to use the bathroom at night), my arches/heels would be excruciatingly painful. My mom also has plantar fasciitis and told me what her doctor told her: always use arch support, even when getting out of bed in the morning. I did this and it only made things worse. It only went away when I got a pair of nike frees (as close to a barefoot shoe as Nike makes I think...) and wore them all the time.

The second time was this last year when I bought a pair of Taos shoes because I wanted something that looked like converse but was a bit wider. They have built in arch support and I wore them most days. Just like that, the plantar fasciitis came back. This time I realized it earlier and started wearing flatter shoes and within a few weeks it went away.

I think podiatrists have a strong financial incentive to recommend custom orthotics and medicine in general sometimes fails to look at the root cause for things like this and instead focuses on quick fixes. I'm not fully committed to barefoot running but I think there's a lot to it. All of the sports I do outside of running involve cramming my feet into narrow and or rigid shoes (soccer, skiing, climbing) and my feet are definitely worse for it.
[njm6mkn] (score 1, diepte 1) I think you are largely right.


About drs and all of that. I still need to sort it all out myself.
[koh5ptl] (score 1, diepte 0) I suffered from the worst Plantar F ever.  Finally, I am getting through it.  If you suffering like I was you have to do the following religiously, 

1) stretch and strengthen all muscles from your toes up to your lower back 

2) wear shoes like Brooks or Hokas

3) sleep with Plantar brace Every night whether you like it or not

4) wear the plantar supports inserts and the wraps... 

Finally, I watched a million vids on you tube with no real solution to my problems.. It was depressing and Finally ive made it back to the light-  Trust me on this and take it from me it solved my horrific PF nightmare
[lkiwgez] (score 1, diepte 1) It's been awhile but maybe you are still around to answer this question: what is it about Brooks and Hokas that helped you? I've had Hokas, but the laces were too impinging on the top of my foot and at the prices they are, I didn't want to waste another $150 for different Hoka. I have PF really bad, like you. And mine is very difficult to treat because I have triple  fusion in my heel bones, so I can't flex my foot more than an inch up or down. This makes a night brace pretty worthless; no amount of strength will bend my foot upward. Also have 100% flat foot, from a birth defect. No padding in there at all. Been a lifetime of foot issues.
[lkkxvoz] (score 1, diepte 2) I’m so sorry to hear your struggles.  I’ve switched over to on cloud shoes since my post with good success… but look I don’t know your situation totally but the more you can try to stretch and strengthen the better.. lastly I’m more of the high arch foot type and the arch supports were pinacle  to my recovery
[nluwi5n] (score 1, diepte 1) I don’t think Hokas are the answer. I work 12s at the hospital but when my employer started demanding 60+ hrs a week (yeah, five 12s) I got PF.  Yeah I always wear “good, expensive super cushioned” shoes. Gonna try barefoot shoes.
[nlvad0m] (score 1, diepte 2) i had the worse case ever of PF.. i questioned whether I would ever be normal again.  The big break through for me personally was the plantar arch support.  I never go anywhere without them.  I bought the thickest I could find off of Amazon
[nm16fxy] (score 1, diepte 1) I am new to this but think I have it my heal I woken up burning on fire and my toes what is planter brace where do you get how do you do the strength for toe to lower back I saw one on here to strength your like back of your calves just need to know please thank you
[noezweq] (score 1, diepte 2) Seriously try B1. I was diagnosed with low B1 levels (vitamin) and I felt like I was walking on glass for a month and I had remembered seeing a medical report that low B1 will directly have something to do with horrible heel pain. I bought it and immediately I found relief. I was so so grateful so now I work on the actual inflammation but the horrible sharp broken glass pain is gone!
[lfq0emp] (score 1, diepte 0) Lose weight. That's the answer no one is saying.
[lmb15oe] (score 1, diepte 1) No offense, but ive lost 56 pounds in the last half year and i've still had the same issues with PF....... extra weight on your legs does stress it and worsen PF, but I really can't imagine so many people on r/barefootrunning are so overweight that's the cause of it.
[mnpnkvo] (score 1, diepte 1) I am  female , 5’2 who weighs 125-130 lbs my entire adult life, I honestly don’t think I am obese by any means whatsoever . I have diagnosis of plantar fasciitis which is painful and related to my 35 year career as E.R Trauma Nurse , on my feet 12-16 hour shifts is what my orthopedic doctor suspects it’s caused from, NOT my weight
[nm17ihm] (score 1, diepte 2) Thank you I don't weight but 79lbs pes yes I believe I have it my heal and toee are burning and hurt I don't know but I think I do I wake up my heal is burning so bad it's hurts I have just got on this today trying to find out something
[nm1856q] (score 1, diepte 3) Sorry texted to fast I only weight 79lbs bc of health problems I got down to that I used to weight 110 to 112 lbs  5  4 my height yes I am malnutrition I hate it
[mpgxlrb] (score 1, diepte 1) I weigh 115 pounds and have an eating disorder. Losing weight will not cure me.
[omfuu5a] (score 1, diepte 1) AGE is the other thing no one talks about - get over 40 and things start breaking down. I lost 70 lbs and still had foot pain. Age. 


Strengthening exercises are #1. So many doctors want to to rush to blame weight for everything - it’s why so many people are on ozempic and other drugs like that. I think it’s going to create some serious issues down the road. But I guess we’ll see.
[m5h47uh] (score 1, diepte 0) Tight calf muscles are often considered a major contributing factor to plantar fasciitis, as the tension from tight calves puts strain on the plantar fascia, a band of tissue along the bottom of the foot, leading to inflammation and heel pain when walking. I got rid of plantar fascia by using a Calf Stretcher and Foot Rocker.
[nluwz8j] (score 1, diepte 1) Have always stretched my heels, as I used to ride (Horses) as it’s heels down in stirrups. Still got PF.
[nlvgx5u] (score 1, diepte 2) Nice. Don’t forget hamstrings and hips as well, it’s all interconnected.

=== THREAD 11qqb09 ===
SUBREDDIT: r/BuyItForLife
DATUM: 2023-03-13  SCORE: 17  REACTIES: 38
TITEL: Best non slip working shoes for standing all day?
POST (source_id=post):
So I work at McDonald’s and stand for 8 hours a day, I wear crocs but they have 0 support and my feet hurt within an hour or so. I have icy hot and I put it on but it helps for like 20 minutes then it hurts again. What are your recommendations for non slip working shoes for standing all day? I also have wide feet and I’m flat footed.


Oh and do insoles help?

Thanks for the help have a blessed day!


Edit: I got some new work shoes and I wanna thank you all for the help! God bless you all and thanks for the help so much it helped a lot!

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[kpnvw7q] (score 22, diepte 0) I also work long shifts and always had trouble with my feet until I tried [Hokas](https://www.amazon.com/s?k=hoka&crid=3N0F6F0EDMGD9&sprefix=hoka%2Caps%2C311&ref=nb_sb_noss_1). Seriously, what a game changer! Despite having wide feet and flat arches, they provide me with great support and comfort all day long. They are worth every penny, especially if you're on your feet all the time like me. I highly recommend them! Plus, with good insoles, the comfort is even better. Have a blessed day, everyone!
[kre96uk] (score 15, diepte 0) Yo, I know you already have a new working shoes but ditch them Crocs and cop some Skechers Work Sure Track for the future. They're non-slip, got the cushion for days, and they're chill with wide, flat feet. Insoles? Might help, but these bad boys should sort ya out. Your feet gonna thank you, for real. Stay blessed!
[njl91l1] (score 15, diepte 0) The main things you’ll want are good arch support, cushioning, and a slip-resistant sole that can handle greasy floors. Crocs are fine for quick wear, but they obviously don’t offer the structure you need.
 
 I would suggest trying orthotic shoes or non-slip work shoes. They tend to look plain, but the grip and support are designed for exactly your situation. Since you mentioned wide feet, make sure that for whatever pair you go for you look at the sizing chart. Otherwise even a cushioned shoe will feel rough after a couple hours. Some non-slip shoes are also orthotic so look in that too. [Orthotic shoes](https://vorolab.github.io/grab/?q=LUV60862) are basically designed to actually support the shape of your foot. That means they help with issues like flat feet, overpronation, or joint pain from standing on hard floors all day. You can also add in orthotic inserts. Off-the-shelf inserts made for flat feet can work as a starting point I’d say.
 
 Another thing, whichever shoes you get look for removable insoles so that you can swap them when they start to feel too thin.
[jc4mm06] (score 10, diepte 0) To start with, yes, good insoles can help a lot. I am not sure if Crocs can fit them (I've never worn Crocs, don't know much about them other than how they look). 

You're asking in /r/BuyItForLife, but I suspect that most of the BIFL options I know of would be hard to afford on McDonald's wage. So I'm going to give my best /r/GoodValue answer. I also don't know much about what you need if you're flat footed. I have high arches, so I tend to know shoes for that. 

That said, I recommend trying some Merrells. I wore Merrell Jungle Mocs when I worked in restaurants. They were pretty comfortable and supportive. They usually lasted me about a year. Another decent option is Redback Chelsea boots. I haven't tried them, but they are said to be very comfortable and long lasting. 

For a more BIFL option that's fairly cheap, look at Jim Green boots The Outback is probably a good option for working in a restaurant. They're about $160 and can be resoled, which means a pair can last you a good, long time if you take care of them.

For insoles, I've had Superfeet and Pedag. I liked them both. If you have an REI or a good shoe store near you, ask there about which ones would be best suited to your feet and your job.
[kucv3ok] (score 10, diepte 1) Few days ago, my boss hooked me up with a pair of really effective non-slip shoes. Picking out a good pair of shoes can really enhance my job! I'm on my feet all day, and the difference is night and day—zero soreness, and it's like walking on air.
[ktvq3ab] (score 9, diepte 1) A few days ago, my boss hooked me up with a pair of really effective non-slip shoes.  
I'm on my feet all day, and the difference is night and day—zero soreness, and it's like walking on air. Plus, my feet stay cool and odor-free. picking out a good pair of shoes can really enhance my job!
[jc4l6tr] (score 6, diepte 0) Literally anything but crocs would be an amazing help. I really can’t give any recommendations beyond that… you should look for things designed for flat feet since it’s definitely putting more strain on your body.
[jc5z4bt] (score 3, diepte 1) Super stiff pieces of chinese child labor? They are okay... Not great.
[jc4og73] (score 3, diepte 2) 1. Steel toes are for jobs where you need toe protection. They're pretty common in construction and some types of factory work. Plain toe is more comfortable. 
2. I don't really know how to answer that for you. I'm no expert and my feet are basically the opposite of yours. For me, arch support helps my feet feel good after a long day on my feet. It might also work that way for you, but I don't know. 
3. I'm not sure one is better than the other. The boots I recommended are pretty short ones that are easy to get on and off. They offer a little more protection against things spilled or dropped on your feet just because they cover more than shoes, but really I think it's a small enough difference that it's really up to you. Read about the shoes and boots I mentioned, see if any of them appeals to you more or sounds better to you. 

I hope you find yourself the right shoes! I know they have made a big difference for me.
[jc4osmg] (score 3, diepte 3 OP) Thanks man I’m looking into these soft toe boots they look really good. I will also look into the brands you mentioned and it is awesome you have stories of chefs which is kinda similar to my job!

I hope all goes well with your current job and God bless you man! Thanks for all the help seriously because man crocs suck to wear for 8 hours lol!
[jc4ngbd] (score 3, diepte 0) Back in my restaurant days, a lot of cooks wore Birkenstock profi- birki it’s a rubber shoe but with a birk insole. 

I don’t remember the brand I wore not birks. I bought some slip resistant Lester work shoes from sears. You want something designed to be on your feet all day and slip resistant
[jc4v40r] (score 3, diepte 0) I got these that were recommended for post office plant work.

[https://www.amazon.com/gp/product/B00B8ITEFK/ref=ppx\_yo\_dt\_b\_search\_asin\_title?ie=UTF8&amp;th=1](https://www.amazon.com/gp/product/B00B8ITEFK/ref=ppx_yo_dt_b_search_asin_title?ie=UTF8&amp;th=1)
[jc5lxa4] (score 3, diepte 0) Most work shoes will sacrifice themselves to save your feet. So not buy it for life. I stock shelves at a big box store and work in the backroom, lots of spills and I'm on my feet all day. I personally like Clarks Cloudsteppers. I'm flat footed, have wide feet, plus my feet tend to swell throughout a shift. The shoes have some stretch to them so I can double up socks if I'm going in the freezer/fridges, or it's cold in the truck receiving area. The soles have non-slip, but that will wash/wear off over time, like all non-slip, it is a coating, but the sneaker style ones have some good grip built in anyway, and some are machine washable, which is great in the summer and working around food and spills! They're lightweight so that actually helped my knee and leg pain. I spray the tops only with suede protectant, as it'll make the bottoms slip, but it resists spills even on fabric. The insoles that come with them are like memory foam, so much cushion, but don't last as long as the shoes do, so I replace them with Dr Scholls for plantar fasciitis, which are the insoles that seem to have the most padding. And yes, they do work, new insoles will make them feel like new shoes again. I get about 6 months wear from a pair, 35 hour weeks, easily 15-17k steps per shift. So that is good mileage and within my budget with my wage working at Target. 

I have been wearing these as work shoes for about 10 years now, different styles for different crappy wage labor jobs, but they are all very comfortable. I used to say, that my feet were the only thing that didn't hurt at the end of the day!

Edit: Another piece of advice: If I was working in food service instead of retail, I'd have 2 pairs of work shoes, so I can alternate them every other day. This allows them to dry out fully. Having your feet in dry shoes is a must for their overall health. Also, the Clarks that are not their Cloudstepper line, good quality shoes, but not good for standing and walking all day.
[jc6csfc] (score 3, diepte 0) [Doc Martens work shoes](https://www.drmartens.com/us/en/work/work-shoes/c/05850000) are the best kitchen shoes I have ever owned, and I have been in food service for almost 20 years. I was replacing shoes every 6-12 months but my docs are still going strong almost three years in. Super comfy and my feet don’t hurt at the end of my 12-16 hour days. I do take the time to condition the leather once a month, but that 15 minutes of time pays off as they still look very new.
[jc6pjor] (score 3, diepte 0) Have you tried Dansko? They have arch support in their clogs. That would give you the Crocs wider fit but with more support. Their Pro and XP styles have non-slip soles. They are designed for kitchen and hospital use so they’re easy to clean, too.
[jc4rid4] (score 2, diepte 1) I work as a bartender (so also on my feet all the time) and Crocs have been a lifesaver for my feet and back. Might have to just keep trying until you find something that works for you.
[jc4qt84] (score 2, diepte 2) I don’t think so… but they’re worth it.
[jc5en0c] (score 2, diepte 0) I saw in one of your comments you are wide and flat footed. I am, too, and my shoe of choice is New Balance. They also have non-skid options.
[jc620au] (score 2, diepte 0) Birkenstock has a line specifically for kitchen crews. They offer a lot of support for your feet.
[jc6fpn4] (score 2, diepte 0) For that kind of support in a restaurant, I'd say Birkenstock! They're famous for these sort of shoes. 

Crocks are easy to clean, but if you actually stand on them all day long you definitely want something more solid...

Alternatively, the Super-Birki Birkenstocks are also easy to clean and offer good support (but not very breathable...).


I think all Birkenstocks, including the Birki, have a cork "midsole" which offers lots of support and over time moulds to your feet.
[jc7uk6p] (score 2, diepte 1 OP) Yeah I looked into them, imo probably not the best for me. I think I need orthopedic shoes because I have wide feet that are flat footed that hook. They are shaped like a hook kinda so most normal shoes don’t fit me either.
[jc80i3r] (score 2, diepte 2) Iwould still recommend birkenstock kitchen shoes. Or danskos wide. Iworked in kitchens for years, long hours,  and all the guys i worked with all wore birkenstock clogs or danskos. They're worn by hospitals workers, hospitality etc. Good reviews. I have flat feet too man. They have alot room in the toe box for wide feet. Bunch of different insoles. They're worth the money imo. Spend the extra dough for pain relief
[jc7zuop] (score 2, diepte 0) Blundstone
[jcawfrr] (score 2, diepte 0) Crocs work shoes are great. Make sure to get the one without holes to comply with food safety. I wear them all the time 10-12 hours 6 days a week. Have no problems with traction and they've lasted well over a year so far. If your worried about flat and wide feet don't be. Most people have week feet from too much support from shoes and a small toe box in the shoes. When you have a wide toe box shoe you have room to spread you toes and restore the arch in your foot. There might be discomfort at first but in the long run it's good for your feet. I'd recommend trying barefoot shoes off Amazon to help on your days off to restore the arch as well and look up videos on how to walk in them. ( It's a palm strike instead of the heel of the foot)
[jcrlleh] (score 2, diepte 0) Lots of doctors around me standing a lot are wearing Hokas.
[ku0bkwo] (score 2, diepte 1) Cant beat them!!
[jc4lecp] (score 1, diepte 1 OP) Yeah I’ve been a bit unlucky, last year at my summer job my sketchers were dirt cheap and too tight. The crocs I got cuz someone told me to (I’m dumb Ik) and they are comfy for like 10 minutes then pain starts lol. 

Would maybe orthopedic shoes help?
[jc4sjx6] (score 1, diepte 2 OP) Yeah I have wide feet and I’m flat footed so maybe that’s why for me, I love crocs normally but not when I’m standing all day it’s the worst for me personally.
[jc4loby] (score 1, diepte 0) Check out shoes for crews.  Best fast food footwear around.
[jc4ltn9] (score 1, diepte 1 OP) Do they have free shipping? Ik Ik I’m cheap.
[jc5byug] (score 1, diepte 1) +1 for Shoes for Crews, I worked in restaurants/kitchens for years and they were all I wore…
[jc5um62] (score 1, diepte 1) +1 as well. Super good for anything a casual shoe needs to be good for. Love them.
[k40ywnc] (score 1, diepte 2) Agreed, tried a pair or two of their brand shoes and they were uncomfortable garbage. Got a pair of the original mozo finn through them that have been my favorite shoe, but was discontinued. Can't find anything like em. Saw them still on a foreign site or two that doesn't ship to the US. 😤
[ka0pl9y] (score 1, diepte 1) I Do Not recommend shoes for crews for long term. I have purchased a pair of "shoes for crews" every year for 12 years in the restaurant business. Have tried several models, they all only last 8 months to a year. I have now tried Sketchers and they are sooo uncomfortable. My feet hurt so bad,  I'm also looking for new options.
[maf1pmd] (score 1, diepte 2) try Hoka Bondi they last around a year to yr and half they are expensive but your feet and legs will never hurt from standing and walking all day even have non slip version as well
[jc4n2ng] (score 1, diepte 1 OP) I’d like to ask 3 small questions and thanks for the help btw!


1. What’s the difference between steel toe and normal boots and what is more comfortable?

2. Pros and cons of heel support shoes? (ones with an arch basically)

3. What’s better for McDonald’s, boots or shoes?
[kcka31f] (score 1, diepte 2) You probably don’t need this anymore, but other people might, I find that having good heel support really helps my ankles, I was flat footed/corrected, with skinny feet
[kr3ks7g] (score 1, diepte 1) Do you think the merrells would help with plantar fascitis? I have beginning stages of it and would like to prevent it as much as possible
[kr3levr] (score 1, diepte 2) No, I don't think Merrells would do much for Plantar Fascitis.

I don't have PF, but I do have high arches that need support and my girlfriend thinks she has early stage PF. We've both been trying out the Pace insoles from Tread Labs recently and they have been giving us good results so far (a month or so in). Maybe take a look at those.  I hope they work for you as well as they have for us, or that you find a good solution for your PF.
[kr3lput] (score 1, diepte 3) Thank you
[m7jlds6] (score 1, diepte 1) I think buying restaurant work shoes as a buy it for life item, or any real work boots for jobs that get heavy wear, is not really a tenable prospect if you're really using them. They aren't likely to last more than a couple-few years of good hard use in a hard environment, and even ones you can have worked on are not going to last like a pair of regular use shoes you buy for life.

Is that in line with what you have observed given your obvious expertise on the topic?
[k8vatr5] (score 1, diepte 1) I have these. They are very comfortable, and my feet have never hurt while wearing them. But they are kinda cheap built, and have holes and cracks with only a few months of wear.
[jc5bkeg] (score 1, diepte 0) I have 2 pairs of snibbs. I rotate them and have been for about 2 years they look brand new. I have bartended on concrete, wood flooring, and uneven terrain. They are awesome.
[kwyqflh] (score 1, diepte 1) My favorite by far. I've tried Sketchers. Shoes for Crews.  I can get a good 3 years out of mine. I'm usually non stop at work in the kitchen. They take a beating and keep coming back. Rarely do my feet hurt and in years past, before Snibbs, they'd hurt every day. Highly recommend Snibbs.
[lvytzva] (score 1, diepte 1) Just got my Snibbs thanks to y’all and a 40hr week down I am really impressed! I went with the ROVRs because of the better non-slip sole and the breathability they offered compared to the other models Snibbs has. However, I am glad I took some other review‘s advice and ordered a half size up from my normal size. The ROVRs are also on the thinner side so people with wider feet may not like these. I cannot speak as to if the other models are thinner as well but it may be something to keep in mind for anyone else looking for shoes! Lastly, and this is being nitpicky, I ordered the blue pair and the color is a little darker than it looked online and the sole has a bit of a purple hue, but again ordering online can make it hard to tell and the color doesn’t matter much. I imagine most people will either want to or have to get all black anyways.
[jc5o6dp] (score 1, diepte 0) Ecco
[jc5x6ea] (score 1, diepte 0) Hoka. Be done with it.
[mvp40i0] (score 1, diepte 1) Overpriced
[njbgrgl] (score 1, diepte 2) They said they last 3 times as long as others. They’re allowed to be priced 3x as much. Expensive ≠ Overpriced. People forget quality is a factor these days
[nk0m5u4] (score 1, diepte 3) Cheap people who wants $20 shoes, go to walmart if you want barely wear anything and feel the pain every day
[n3radrf] (score 1, diepte 1) Which specific ones did you get?
[n3tigwt] (score 1, diepte 2) The ones I bought were a Mary Jane style. Very similar to the Oxfords from the link.
[n3ughe8] (score 1, diepte 3) Thank you so much!!
[jc6fkj3] (score 1, diepte 0) Anything made by keen.
[jc6iaku] (score 1, diepte 0) Sketchers
[jcu0jrd] (score 1, diepte 2) I 2nd the Dansko recommendation. They take a while to get used to but I Worked in kithchens for 30 years and started with tennis shoe style shoes, the lasted about 3 months. I upgraded to a better style (I think Merrill) and they lasted about 6 months. I finally gave the Dansko clogs a shot and a pair would last 1.5-2 years and that is because I would wear a hole in the toe area. Your legs and back will thank you.
[lmktq1h] (score 1, diepte 2) I bought a pair of Danskos that had slip resistant engraved into the bottom and I almost died by slipping with a $546 of wine so I took the fall instead of breaking the bottle . Needless to say I’m not happy with the shoes. They were not slip resistant and u could not return them to Amazon even though they are a try befor you buy . Made no sense . So that’s why I’m here to
[jc7pu7e] (score 1, diepte 0) Birkinstocks kitchen clogs. They mold to your feet and last forever.  - sous chef that used them for years
[jc7ucwf] (score 1, diepte 1 OP) If you don’t mind me asking brother, is there any good orthopedic shoes for someone like me? I have wide and flat feet so it’s hard because most normal shoes don’t fit me let alone work shoes ya know?
[kj0k1xo] (score 1, diepte 1) I need a half size which they don't make.
[kun9bwo] (score 1, diepte 2) Tbf Crocs are weird certain colors and styles fit different. And it's wildly different I have an 11 that fits fine but the size 12 in a different color is snug. You really just have to try them on and it's annoying.
[jd1pnfq] (score 1, diepte 0) Hoka worth the money ! I put balanciaga wannabe laces in mine.
[m4gc1tb] (score 1, diepte 1) Do you still feel this way about Hoka?
(58 reacties met lagere score weggelaten)

=== THREAD 1r6f9f8 ===
SUBREDDIT: r/Frugal
DATUM: 2026-02-16  SCORE: 63  REACTIES: 38
TITEL: I thought sandals were sandals, turns out my feet disagreed.
POST (source_id=post):
[removed]

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[o5pzbnn] (score 160, diepte 0) > purchasing a better pair turned out to be more economical as compared to the cheap ones that had to be changed every summer


Who'd have guessed boots theory applied to sandals
[o5pz4jy] (score 96, diepte 0) Never ever go frugal on anything between you and the ground or you and the elements. Beds, shoes, jackets and the like all should be the best you can afford or thrift. Oh and to break in leather sandals without a single blister, wear them inside with your thickest socks. Walk around like that a couple days. They will be perfect fit afterwards
[o5q65ri] (score 55, diepte 1) [The Vime's Boots theory of Socio-Economic Unfairness](https://terrypratchett.com/explore-discworld/sam-vimes-boots-theory-of-socio-economic-unfairness/) but strappy and with a cute buckle.
[o5q4cjp] (score 24, diepte 0) Teva sells a pair of all terrain sandals with cushioned pads on the soul. They aren’t available in stores, super nice, I’ve worn out five pairs.
[o5qdzyq] (score 13, diepte 0) Rainbow Sandals. Yeah, they're more upfront, but they're comfy and last 5-10 years and I wear them a LOT.
[o5qtq4l] (score 10, diepte 0) A decent pair of birkenstocks will last with heavy wear for 5-10 years, supportive yet molding to your feet over time. The vegan/plastic ones won’t last as long, and the ones with thinner straps like Mayari will break first, but a pair of Arizonas will keep going and going. 

“Cheap” shoes aren’t, over time.
[o5q0dmf] (score 7, diepte 0) My summer shoes are a $12 pair of water shoes that are basically just a floppy sole and stretchy fabric. I've had them for years because I only wear them maybe three days a week, and only in the summer. It's important to understand, though, that going "no-sole" is only safe if you already have healthy arches. If not, use supportive shoes, and (just as a health thing) do arch training exercises
[o5qese9] (score 6, diepte 1 OP) Had to learn that the hard way unfortunately.
[o5ra4i9] (score 5, diepte 1) I still have a pair of Tevas that I bought 20 years ago for a trip to Italy. They're still in good shape. 

Same with Taos. Good quality and you get what you pay for.
[o5qez4o] (score 3, diepte 1 OP) I'll check them out, thanks
[o5qfody] (score 3, diepte 2) They are comfortable for long days walking, like on vacations. Once in San Juan I walked 15 miles in one day. I was so mad but my feet didn’t hurt lol
[o5qwwai] (score 3, diepte 1) What are they called? Are they available on their website?
[o5r6gxu] (score 3, diepte 2) Sorry, I guess I broke a rule with a link. They are Teva Fi 5 Universal Hiking Sandals.
[o5rgrw9] (score 3, diepte 2) Super comfortable and I won’t lose my footing
[o5qlite] (score 3, diepte 1) My last pair of rainbows i had for 8 years and were ruined by a dog not by time
[o5qx1p1] (score 3, diepte 0) Yeah. I was hard-core vegetarian in my 20s and refused to buy leather goods. It took me years to realize that due to lifespan and comfort, one great pair of leather shoes kept at least 8-10 sub-par pairs from the landfill. And the plastics wouldn't break down either.  

Additionally, my frugality has refined to the point where I just want simple quality and comfort.
[o5rsdpu] (score 2, diepte 2) I figured out Vime's Boots theory as a kid and spent effectively nothing until I had half a year's income in my bank account. Ironically, my first BIFL purchase was a new pair of Sears work boots. Sears had good products back then. Oil-tanned leather uppers and Goodyear Welt soles. They're literally BIFL, still in good shape 53 years later. The only work boots I've owned, other than 24-year-old Muck garden boots.

I do have a good BIFL pair of 39-year-old Vibram Lug REI hiking/scrambling boots.

That's it, 3 pairs of boots in half a century. I could've done it with 2 pairs except my Sears boot treads are worn smooth from swiveling in place as a blacksmith & lumber mill worker. Need good traction in mountains.
[o5qaoo0] (score 2, diepte 1) I love water shoes! It's hard to find shoes with a flexible sole if that's what you are into, and water shoes are perfect for that. They are so comfy and great for short walks around my neighborhood.
[o5s27pm] (score 2, diepte 3) Thank you!
[o5qmpcv] (score 2, diepte 2) Nice!  
Usually somewhere between the 8-10 year mark, mine wear out, but sometimes I wear them every day, and they get lots of beach time, too.
[o5sjkk4] (score 2, diepte 4) Totally get it!
[o5qverf] (score 2, diepte 0) My partner bought cheap synthetic slippers once, I warned him and I was right, they were unwearable after only 3 weeks. I told him he would never find slippers that price that will last. But fast-forward this year and he bought a pair of loafers at the thrift store for even less and he uses them as slippers. I didn't think of that because I never bought shoes at the thrift store. I have trouble finding shoes that fit me at the shoe store!
[o5r6nga] (score 2, diepte 0) Bad bot
[o5q622i] (score 1, diepte 0) I get rip curl brand. I like the stiff core and the nice straps. I got them on vacation in 2023 and wear them when ever the weather is decent.
[o5qxccp] (score 1, diepte 1) I like KENO better, they are more stylish imo.
[o5rx22d] (score 1, diepte 2) Hmmm. Not my style, but I’m glad they work for you! I’m from where Rainbows are located and they’re an institution here. Part of the beach lifestyle.
[o5rzpm4] (score 1, diepte 3) Ha! Same thing, other coast :)
[o5rt89s] (score 1, diepte 1) Came to say the same thing. I've had 2-3 pairs of Rainbows, they last so long
[o5qnv6i] (score 1, diepte 0) I only wear Okabashi rubber sandals, their Eurosport slides. $12 to $30 depending on the seller.  If it is 40° or warmer and dry, those are my footwear. These last me over a year of daily wear.
[o5qosm1] (score 1, diepte 0) Shoes and boots need to be quality. Not fancy or expensive, but comfortable and durable. They good brands cost more up front, but are way comfier and last for years, even with daily wear all season.
[o5qq2ws] (score 1, diepte 0) Chaco sandals are a bit utilitarian looking but they're designed to be resolable/repairable and you can fine tune the fit of the webbing.
[o5qx9lm] (score 1, diepte 1) Nice to hear. I never knew that about them. The issue with mine is the lip in front coming apart. Hope they can be repaired at a reasonable price.
[o5qylbg] (score 1, diepte 0) My Kuru brand sandals are *divine*, definitely worth the cost. Night and day experience going from the budget sandals to these.

I was recommending them so hard, my parents bought their pairs, and now they are on the bandwagon.
[o5rbqbc] (score 1, diepte 0) I always buy leather comfort sandals, the Earth line has been my go-to for 40 years, Earth Spirit at Walmart, Earth Origins, etc.  the I use Shoe Stretch the first wearing to conform them to my feet.  No break-in period needed with the shoe stretch.  They wear extremely well.  They are not expensive.  Alternatives are Clarks, etc.  be careful to get genuine leather, not “vegan leather” (plastic).
[o5rf6xi] (score 1, diepte 0) they say to always spend good money on things between you and the floor. Mattresses, shoes, chairs, car tires, etc.
[o5rfk73] (score 1, diepte 0) I used to feel that way about winter coats. Not going the cheapest, but something that "would do" for a couple of years. Besides, I figured after a couple of years, I would want a new style anyway. 

Then about 2 years ago, we had an epic winter storm. Everything shut down for about 10 days. No electricity, water pipes breaking inside the walls, and such. 

Right before it hit, a friend brought me his extra camping coat. One of those things that protects down to 000 degrees. 

My God. That thing was the warmest coat ever. Never had anything like it. 

The price tag was insane, but I bought one. Best purchase ever. I'll be wearing it for the next 20 years.
[o5rudsw] (score 1, diepte 0) I just love Crocs. They're super comfortable and last a long time.

https://preview.redd.it/n1opxzhqxxjg1.jpeg?width=569&format=pjpg&auto=webp&s=56f087ff778b91504db1346c014f96d7c11d335d

=== THREAD pn1lgp ===
SUBREDDIT: r/Frugal
DATUM: 2021-09-12  SCORE: 7  REACTIES: 38
TITEL: Replacement time on shoes?
POST (source_id=post):
So, I got a really good pair of joggers, that work really well in managing my pain (rheumatoid arthritis), and have worn them every day for a year, including to work.

They’ve still got their grip, nothing ripped or coming apart, but they’ve been feeling less comfortable & supportive; the foam of the shoe’s structure has compacted, the fabric has stretched and lost some of its structure, and the heel cup is definitely not the same either. 

(I tried on a new pair of my shoes the other day and it’s a glaring difference)

I’m kind of torn about if it’s wasteful replacing them yet; how long do you feel / find a pair of shoes typically last?

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[hcm7qqi] (score 40, diepte 0) I'm tempted to get into a lecture on what the spirit of frugal is but I'll just say this instead ...my grandma would say spend money on your shoes and bed, you live your life in them
[hcm5m5r] (score 20, diepte 0) Good shoes are a must- buy two pairs so you can rotate between them.
[hcndaku] (score 16, diepte 2) If you need those shoes, buy those shoes. This isn't dropping $1200 on bottle service at a club. You need something, it's more expensive than you'd like, so you cut back a bit somewhere else. Good shoes are important - bad shoes can mess you up if your body has certain issues. There is only one you, and you only have one body. Take care of it. Buy shoes that support your health. 

I have flat feet and paid $175 for running shoes that support me so that my knees don't hurt. I don't even run, I use them for day hikes, long dog walks, and bartending. 

You can pay $200 to avoid pain? Do it.
[hcm6jqf] (score 9, diepte 0) If you are questioning it and the structure is falling apart, the answer is replace them.

I need to replace my current shoes.  As soon as TJ Maxx or Marshall's get in the style I need (which they do on a regular basis), I am.

Edit-- I go through about 3-4 pairs of slip on walking shoes (ie Skechers) a year.  I am a devout member of the Church of Fitbit and walk at least 10K steps a day so the shoes get a lot of wear and tear.
[hcn8d26] (score 7, diepte 1) Shoes are supposed to be replaced regularly for heavy walkers. Don't apologize for that. People on thru hikes or regular walkers/joggers should replace shoes every 300-500 miles. 

For op if your body can feel you need new shoes and you can afford them get new shoes. Skimping on health (when you have money) is cheap not frugal. You get one body and one life. Living in pain is not worth it.
[hcmo4av] (score 6, diepte 0) Definitely always buy a new pair when needed.   Once you know which pair you really want wait until they go on sale which is usually 25%-35% less.  I wear Hoka One One running shoes and every year when they release a new model the last season model goes on sale which is when I snatch them up.  Not worth paying full price for a shoes that will get worn out.
[hcoaqug] (score 4, diepte 4) Buy one pair now and another a few months later perhaps? It lets you get the benefit of longer lasting without the instant blow to your bank account maybeyou can even wait for a sale to get the backup a lil cheaper.
[hcn855f] (score 4, diepte 0) It is not wasteful. It is critical for your health to replace your shoes at least every 6 - 12 months, depending on how much you wear them.

I have chronic back problems. Typically when my lower back starts hurting, it's because I've worn my shoes too long; replacing them is almost always the answer.
[hcnaq64] (score 3, diepte 1 OP) I wish; unfortunately they’re $200 a pop from a podiatrist 😅
[hcocq87] (score 3, diepte 6) Oof, well at least waiting a bit will be better than getting two at once
[hcmgyjp] (score 3, diepte 1) That is great advice!
[hcmgejm] (score 3, diepte 0) You shouldn’t wear the same pair of shoes everyday if you work on your feet per my podiatrist. I do have to do it at times due to funding, but I rarely get more than 6 months out of a pair of Algeria’s and 3 months tops on skid proof sneakers. For reference I am on my feet 8-10 hours a day
[hcnl5ro] (score 3, diepte 0) Never skimp on good shoes! (Future you will be happy.)
[hcnruc2] (score 3, diepte 0) From someone that was "too frugal" (ie cheap) to buy decent shoes, that now has been dealing with crippling pain, please buy new shoes! The bones and ligaments in your feet and ankles are delicate, and they support your whole body. I neglected my feet, and now every step is painful. Buy the shoes! You're worth it!
[hcoq94x] (score 2, diepte 4) Is it possible to purchase them wirh tax advantaged money?  I buy my orthotic inserts with my FSA.
[hcqqxkz] (score 2, diepte 5 OP) I’m in Australia; I’m not sure FSA’s are a thing here
[hcoq2hw] (score 2, diepte 1) Your grandms was wise.
[hcm9m3g] (score 2, diepte 0) You could wait until your pair is on sale if you think it has some life left.
[hcna8td] (score 2, diepte 1 OP) I got my shoes from a podiatrist (where I used to work); they were the work shoe of choice for most of the staff.
[hcoicq0] (score 2, diepte 3 OP) Yeah, I have rheumatoid arthritis so my feet are pretty much these $200 joggers or bust 😅
[hcoivr9] (score 2, diepte 4) Fun isn’t it
[hcml9vd] (score 2, diepte 0) When it comes to shoes you always want them to be in their best shape since you use them everyday (especially so when you have arthritis). If you think they still have some time left before needing to be replaced then buy a new pair of insoles—preferably dr.scholls (the one you have to step on a machine to figure out which is best for you). They usually retail for $50 but if you have a CVS 40% off coupon then they’ll be $35 I believe, which is honestly a steal. Just use that insole until you can buy a new pair of shoes.
[hco2lhl] (score 2, diepte 1 OP) All day, every day pretty much, so probably closer to the 6mth end of the scale 😅
[hcnbr4q] (score 2, diepte 0) My pediatrist said to replace every six months.
[hcnk9q6] (score 2, diepte 0) If you wear them daily, a year is plenty long enough. But I think the surest sign is how different they feel compared to a new pair. Sorry it sounds like these pricey shoes are what works for you; it sucks that they never go on sale. That said, physical therapy is very expensive, too. One thing that can help: be sure to air them out if they get wet. Moisture can break shoes down quickly. In any case, you may be able to keep the old pairs for gardening or mowing the lawn or whatnot, and then keep your best pair for work. It’s probably not worth trying to keep wearing the old ones; you’ll develop little aches and pains that will wind up costing your more in the long run.
[hco2jfm] (score 1, diepte 3 OP) At the very least, I’ll be buying one pair, it’s just two pairs in one fell swoop is a bit of a punch to the bank balance 😅
[hcobo12] (score 1, diepte 5 OP) Nah, no sales unfortunately 😭
[hcoi62t] (score 1, diepte 7 OP) Also, happy cake day
[hcowfcc] (score 1, diepte 8) Thanks!
[hcqrfsr] (score 1, diepte 6) Gotcha.  Me either.
[hcm6iqf] (score 1, diepte 0) I go through about a pair a year. My outliers are my ultra boost parleys which I've had for 3 and counting with no signs of slowing down. I have made the switch to Italian leather sneakers. Theyre resoleable (margom cupsole) and they're a different aesthetic to runners and basketball shoes that I typically wear
[hcnahli] (score 1, diepte 1 OP) They don’t really have sales on them
[hcoe4vt] (score 1, diepte 2) That’s so cool. I have some issues due to back problems I was born with, so my feet get royal treatment. The doctor said a pair a day for optimal support, but my shoes are upwards of $149 typically so that’s not always doable
[hcnb693] (score 1, diepte 1 OP) I’ve got custom orthotics I have to fit in my shoes that doesn’t leave room for an inner sole
[hcnanp5] (score 1, diepte 1 OP) Unfortunately these don’t really go on sale
[hcolsbq] (score 1, diepte 0) I had a pair of designer shoes from when I was younger, they lasted 10 years.  They got more comfy over time as they molded perfectly to my feet and I liked they had no laces.  The price averaged out over 10 years was pretty good.  But the soles got holes so they would let in water when it was wet. 

I found another pair at a charity shop for 10% of the price so I got them and they lasted another 10.  I still kept the original pair to wear out when doing gardening.  

That said, if your shoes are destroyed it is time to get a new pair.

I've gotten other shoes and they never last as long, they typically last 1-2 years and need replacing and work out more expensive.
[hcopzlc] (score 1, diepte 0) Everyday walking?  Once a year.  For running, at least every 6 months.
[hd825y3] (score 1, diepte 0) I have a bad back from years of wearing shoes too long.  My pediatrist said that a pair of shoes, when worn daily, need to be replaced every 6 months because they loose their support.

