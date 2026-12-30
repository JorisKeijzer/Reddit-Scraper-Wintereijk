# Label-batch batch_0392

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
Schrijf het resultaat naar `batch_0392.labels.json` in dezelfde map, als JSON-lijst:
`[{"post_id": "...", "label": {...ThreadLabel...}}, ...]`, één item per thread
(4 threads: 2uobfo, 17o1xx3, 6y4wh2, uvrhjo).
Importeer daarna met: `python -m vocscraper import-labels`

=== THREAD 2uobfo ===
SUBREDDIT: r/BarefootRunning
DATUM: 2015-02-03  SCORE: 1  REACTIES: 31
TITEL: Foot pain
POST (source_id=post):
I've been trying to ease into barefoot running and worked up to 2 miles but recently I've had some pain in my foot. Pain is on the middle toe bone half way up my foot. Or directly in the center of my foot. It hurts when I run on the bottom of my foot but only hurts to squeeze on top of my foot. No pain walking. Any idea what it is?

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[coae6x7] (score 3, diepte 4) Although 7:30 may be "easy" for you in regular running shoes, you feet are not used to this pace barefoot. From what I've read (as I will be transitioning in the spring), the pace needs to be slower until you feet muscles / bones are adapted and that takes time.
[coa8a6z] (score 2, diepte 0) How often are you running? How long did it take you to bet worked up to that distance/frequency. Does it still hurt after you rested for awhile (2 days, or if it hurts after that after a week of rest?)
[coa8am3] (score 2, diepte 0) Sounds like either a strain or a metatarsal fracture. Need more info for posts like this....  
1. How long have you been running?  
2. How long have you been bare footing?  
3. Do you mix it up shoes/ no shoes?  
4. Do you mean skin or vibrams/lunas/etc?  
5. How fast have you been running/pace?  
6. How many times a week have you been running?  
7. On what surfaces have you been running/duration/speed?
[coa9xr4] (score 2, diepte 2) You should also note if 7:30 is "hard running" for you, i.e. can you carry on a conversation? People pretty commonly get injured if they build mileage up to much while spending too much time running anaerobically.
[coaaze0] (score 2, diepte 4) Even though you know the theory, I highly recommend this book:
http://www.amazon.com/80-20-Running-Stronger-Training-ebook/dp/B00IIVFAEY/ref=sr_1_1?ie=UTF8&qid=1423004093&sr=8-1&keywords=80%2F20+Running&pebp=1423004095650&peasin=B00IIVFAEY
Perhaps if you listened to an audiobook or podcast that would help you go on longer slower runs? 

As far as the foot thing goes, I've heard that you don't lose that much fitness for about the first week of taking off an activity, so resting 4-7 days could cure whatever is wrong and has little downside. If it still hurts, I'd highly recommend seeing a doctor to get professional advice.
[coaersr] (score 2, diepte 5 OP) Makes sense. Thanks for the help!
[coan1ee] (score 2, diepte 6) What /u/reddy2runfaster said!! One of my biggest issues when I did the transition was my eagerness to press my training. I was running in shoes before hand, and was never "unfit". The shoes gave me other problems, but the point of the story is my muscles - overall - were ready to go farther and faster than my feet were.  
You have to take it slow in the beginning.
[cobzt8w] (score 2, diepte 8) I'm right there with you :) Patience is not my strong suit but I think with transitioning to VFFs, I will have to learn to be.
[coa8z6g] (score 2, diepte 0) Ice it and stay off it completely for 4 days. I'm mobile now, I'll fill in more later.
[coacj7y] (score 2, diepte 0) Ah, interesting that we got started in barefoot running at the same time and developed metatarsal pain at the same time.  Mine is in my 4th metatarsal but only hurts when squeezed, not when running or walking.  I am on day 5 of rest now and pain has diminished almost entirely.  If you are on day two I would encourage taking a week of like I am.  As I have discovered so far, it isnt really a big deal to take a week off, your wont lose your running gainz and it will be good for the metatarsal.  Focus on crossfit and be weary of doing high impact stuff like box jumps and jerking for the next week and I think the pain will go down a lot.
[coa8rrb] (score 1, diepte 1 OP) I run on the street in xero shoes. Been running for about a year. Barefoot for about a month. I progressed about .5 mile a week. I run mon-wed and Friday. I run at about a 7:30 pace. I took two days completely off and the pain is still there. Only hurts running and squeezing though. I also crossfit and that doesn't hurt
[coaacuf] (score 1, diepte 3 OP) 730 is a pretty moderate pace for me I can carry a convo at it. I try to go slower but it's hard because my brain thinks faster is always better even though I know the key to getting better times is running farther slower
[cohjt8e] (score 1, diepte 5 OP) Thanks! Definitely going to check out that book!
[coar0xm] (score 1, diepte 7 OP) Ya I think that's where I messed up. I thought I could push the same pace I usually run but my feet just weren't there yet. Now I have to play the waiting game until I can run again/:
[cocskzx] (score 1, diepte 9 OP) Ya I hate not running as far as I want to but id rather not tear or break or pull anything
[coa9ibl] (score 1, diepte 1 OP) Thank you I appreciate it
[coaetfc] (score 1, diepte 1 OP) When you told me about your pain I got scared and then the next day it happened lol
[coaf4v0] (score 1, diepte 1) As an FYI, I have a 4th met fracture - speed work through an unseen pot hole / sunken ground and my foot landed at a weird angle while wearing NB1400s. Needless to say, it hurt initially a lot, but within a very short time, it was just slightly sore so I rested it and kept resting it but still felt a bit of pain...I didn't see a dr until 2 months later as it wasn't healing, had an xray - showed nothing, saw a podiatrist who taped it and said to run...pain better but never gone, another month passes, had an MRI and yup fractured near the base (probably re-injured it when I kept running as there was fluid in the area and other bruised bones....i'm now in a boot for 6 weeks min. 

Long story short, if you are unsure whether or not you broke a bone in your foot (or anywhere), go to a dr (a specialist), get an MRI as xrays may not show it. If you don't it may not heal and you it can get worse.
[coafmuo] (score 1, diepte 2) Thanks for the precaution. I am deathly afraid of stress fractures as i have had one before and know how much it sucks. Therefore im being very weary of any pains i have in bone. Im not too worried about this pain because it has never hurt when running, not even soreness. Its just when pressing on the bone that i could feel pain. So im thinking i have some stress in there that hasnt built up to be a full stress fracture yet and a week or two off and building back into it easy will he okay. At least i hope so. I wont run until it doesnt hurt to the touch one bit!
[coagnfq] (score 1, diepte 3) Ok..just know that when I ran on my foot, it didn't hurt where the fracture was and I did speed work on my broken met and it felt ok but it was still broken.
[coai7tr] (score 1, diepte 4) This frightens me.
[coaihhe] (score 1, diepte 5) Now I just feel like an idiot.
[coaloy5] (score 1, diepte 6) Eh, if it didnt hurt very much you cant really blame yourself.  We completely rely on pain to tell us when things are not okay. Stress fractures can just be sneaky about it i guess.
[cob602t] (score 1, diepte 7) Well, now that I want to start running in VFFs when my foot heals, I think I will be very apprehensive about too fast or TMTS...lol..my plan build easy miles in 2015 then 2016...add some speed work / tempos but not this year...just build tolerance and a good aerobic base.
[cobd89u] (score 1, diepte 8) Yeah i have been running completely barefoot for shorter distances and in altra one squareds or saucony kinvaras for my "far" runs (5 miles). Ive only taken up running since november but i was in really good shape beforehand from olympic lifting/ crossfit so when i realized that running especially barefoot and with really good form, was super enjoyable i ramped up milage too fast as my legs and cardio could keep going and going... Maybe 15-20 miles per week with 3-4 being completely barefoot only a month into running. Then I signed up for a half marathon in april and started a hal higdon 12 week novice 2 plan which i had to back my milage down for in the beginning. Going to cautiously resume the long slow base building training for that but may only do the 10k part of the same race since im a few weeks behind on training from having this awful flu on and off and my metatarsal.
[cobezed] (score 1, diepte 9) Since I can't run right now, i'm doing lots of strength training (core, arms, legs and some feet) so when I get back out there, my body hopefully can handle things better.
[condgjg] (score 1, diepte 9) How is your foot? And what are your thoughts on the Altra one2. Some people have complained about toes hitting / rubbing on the roof / material.
[copkbwe] (score 1, diepte 10) My foot is 100 percent. After i took that week off i have been able to do all of my runs. No pain when pressing or running. Ive been running mostly in the altras and sometimes in kinvaras with a few barefoot or huarache runs on trails mixed in. 

The altras are really great. I havent had a problem with toe box height and i think i have thick toes. I know that altra is coming out with a new one squared (one 2.5?) that has a taller toe box.  Hasnt bothered me at all though. I bought mine a half size larger than my normal size, same as my kinvaras.
[copklac] (score 1, diepte 11) Thanks. Do you know when the new one squared is coming out. I want to do most runs in VFFs but will need something during the cold winter months as my feet can't take the cold in VFFs. I need something wide and have been struggling to find shoes that work.
[copmr67] (score 1, diepte 12) http://running.competitor.com/2015/01/photos/sneak-peek-new-summerfall-2015-running-shoes_121708

This link says june/july and has a picture of them. They are kind of thin but you could wear thick socks with them for warmth
[copmzff] (score 1, diepte 13) Thanks for the link. Oh, I have thick warm alpaca socks that keep my toes toasty warm in winter boots.  Too bad Topo's doesn't have a Canadian distributor yet as their stack height is less.

=== THREAD 17o1xx3 ===
SUBREDDIT: r/BarefootRunning
DATUM: 2023-11-05  SCORE: 16  REACTIES: 31
TITEL: Barefoot Shoes Foot Pain?
POST (source_id=post):
Okay, I absolutely don't know who to ask cuz I went to the doctors 3 times already and done an x-ray on it once and they've just been giving a pain medication for this. Before reading any further, I'm not here to bash on barefoot shoes, the doctors or anything. I wanted to get a perspective if anyone has experienced something similar to me or has any information in regards to this. 

Background story, I bought Within Barefoot Shoes off Amazon months ago. It fits well and very flexible. A decent quality for entry level barefoot shoes. During summer, I started experiencing pain on top of my left foot (like the image), and I initially thought it's cuz I played too much tennis and badminton, so I stopped playing so frequently. Then I took a trip to Toronto where I also walked a lot and it caused so much pain that I went to a walk-in clinic, and they gave me a medication. 

Weeks after the trip, I left for another trip to Japan, and knowing that I'll be walking a lot, I decided to take my old sneakers. It turns out, the pain didn't come back during the trip at all and I was walking 20-25k steps a day! Now, coming back home again, I switched back to my barefoot and after a few days while shopping around, I felt this foot pain again. 

I absolutely don't know why it keeps happening and I can't imagine my barefoot shoes to be putting a lot of pressure on top of my foot cuz they are so soft and flexible. 

If anyone has any input on this, I would greatly appreciate it 🙏

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[k7vmxfy] (score 18, diepte 0) I've this exact pain and it comes with a hard swelling. I had it childhood too, since way before I started wearing bearfoot shoes. Over the years I realized I could avoid getting it by wearing looser straps / laces - whatever wrapped around my feet on that part had to give lots of room. But some shoes seemed to always cause it regardless. I avoided those shoes in particular and tight fitting shoes in general, and I haven't had it for many years now. I do know exactly what you mean though, and I hope the solution is as simple for you.
[k7voece] (score 12, diepte 0) Try r/footfunction but "top of foot pain" is a common malady for those switching to minimalist footwear because of if the way your feet (bones, connecting tissue) are stretching. This doesn't manifest in conventional shoes because of the much greater support built in.
[k7vsztw] (score 12, diepte 0) This is probably the most common pain when switching to barefoot shoes. Your feet are weak, and you are doing too much to soon in barefoot shoes. You need to work your way up. Even just walking and standing stresses your feet in ways they arent used to.

I had this pain for a while at the beginning, but I'm 15years barefoot shoes now and all good.
[k7vu4jr] (score 11, diepte 0) Extensor tendonitis - I had this when switching to minimalist shoes. The additional flexibility loads those extensors up significantly more than standard shoes. Just keep using the shoes and eventually your extensors will adapt and the pain will go away. Light massage and ibuprofen will help a bit.
[k7wefp5] (score 9, diepte 0) Physical Therapist here. Extensor hallucis longus tenosynovitis. Inflammation of the tendon will re-occur if you continue to wear shoes that press on it.  It can be caused by shoes that are too tight or restricting where that tendon crosses the bone below. Do your best to wear looser footwear and even try different lacing patterns to take the pressure off. It might be a factory defect on the shoe or just not the right shoe for you. Many barefoot style shoes are fairly low volume and you might benefit from a shoe with a little more space in the midfoot.
[k7vos5g] (score 6, diepte 0) I had this for a long while after running, typically it goes mostly away after a few days. I would love to find a more permanent solution to it than just taking some time off running.
[k7vutkz] (score 5, diepte 0) This means your shoes are too tight
[k7xjcpc] (score 3, diepte 1) I had this exact pain too! In fact after a while of having it i started putting my shoes looser on my foot and when i started running again they found stress fracture on my leg. I think that it could be start of a stress fracture in this case too. For me i had to not use my leg at all for two weeks for it to heal. Doctor said that i had earlier very small/healed stress fracture too. Small stress fractures can heal even if you walk sometimes.

After rehab i have sloooowly been getting stronger on my legs and started running with goal: I want to run 5k next summer. Now i run for 1 km/week and will go from there. I used to run 5-10km/week.

I really had to lookup for correct running form too and i already feel different.

My comment is kinda mess i quess but my point is that you should listen to your body and go transition very slowly. It will probably take years to unfuck your feet.

Also! I had small swelling too when i had that fracture.
[k7vv5lt] (score 3, diepte 1) Or just go totally barefoot 🦶
[lqwdvui] (score 2, diepte 2) Barefoot shoes can be a problem because they provide minimal support and cushioning, which can put extra stress on your feet, especially if you’re not used to them. Without adequate arch support or padding, the bones and tendons in your foot must work harder, leading to issues like inflammation, stress fractures, or tendonitis. In your case, the pain may be due to the lack of support and impact absorption, which your old sneakers might provide. It’s essential to transition slowly into barefoot shoes, gradually increasing wear time to let your feet adapt and strengthen.
[k7ymj75] (score 2, diepte 3) When barefoot you watch every step so it doesn’t matter where you live, if I told you where I run you’d tell me to put shoes on
[k7yrpp9] (score 2, diepte 2) I still get the pain when I got fully barefoot, wear minimalist shoes, and wear my zero sandals too. I don't think it's due to tight laces.
[k7xpr80] (score 2, diepte 0) I think I've experienced something similar to what you are describing. I started using minimalist shoes (Vivo) in September 2022. From that point on, up until today, I've ditched all my "traditional" shoes and I've been running and walking exclusively with minimalist shoes. In May 2023 I developed an acute pain on top of my left foot. At that point, walking was barely ok, albeit slightly uncomfortable, and running was out of question - too painful. I took an X-Ray, which showed nothing was broken (but I didn't take an MRI).

I stopped running for several weeks, and waited until I had no discomfort while walking. Then I gradually got back to running, which has been almost pain-free since then.

Looking back at the beginning of my minimalist/barefoot shoe journey, I realise now that my feet were very weak. I probably should have eased into minimalist shoes more gradually, rather than going all the way in. For me, I think a game changer was getting a quality pair of toe spacers, which I got in June 2023. I have allux valgus on both feet, and I believe regularly using toe spacers has improved my foot posture and helped me strengthen my arches. I now use toe spacers whenever I am out of the house, whether I'm running or simply walking to the shops. Furthermore, practicing yoga regularly might have also helped me gain more strength in my feet and improve my balance.

However, whatever I've had on top of my left foot has not gone away completely. Sometimes, when I'm at rest, I do some foot exercises and I can feel a faint "click"-like feeling on top of my left foot (not sure if it's a tendon or something else). When I'm out running, like someone else said, I've also found that loosening my shoe laces helps.
[k7zf6g4] (score 2, diepte 0) I had this pain when running or walking longer distances.  My physio instantly recognized what I was doing.  I was curling my toes away from the ground frequently as a part of my stride. This strained the muscle on top of my foot and it would stay constantly aggravated by walking barefoot or in minimalist shoes.  It would go away when wearing conventional shoes because the lock my feet up and don allow me to do this.

I solved the problem with exercises to strengthen and increase the flexibility on my foot. Key was barefoot calf raises and toe yoga. Also I had to modify how I grip the ground and stride. This is an ongoing process.

She knew what caused it because I got premature wear on the inside of my shoe over the big toe.
[k7vm9oi] (score 1, diepte 0) I got something that sounds just like this after running in my vivos a month or so ago. Still hurts a bit today and not sure what I did.
[lqwgvsl] (score 1, diepte 3) Yep, i just run my first 10km and keep slowly progressing. Have had no pain since!
[k7yrhh1] (score 1, diepte 1) Same. It's been a close to a year for me and I have to keep switching to my Alras Superiors every other day even though I run with better form and faster with minimal shoes. I really want a better solution than just not running with minimalist shoes.
[k8aghz6] (score 1, diepte 1 OP) What timeframe would be the recommended? Cuz I did a slow transition in the beginning before fully switched to barefoot then wore it all summer up till my trip in Oct.
[k7yr13b] (score 1, diepte 1) I've had this pain since the beginning. It's been almost a year and it's still there. How long is too long for having that pain?
[k7z72o3] (score 1, diepte 2) It’s going to be different for everyone but tendon issues last a lot longer since there’s no blood flow to expedite healing. Mine took about 2-3 months to clear up while running 6 miles a day. Also check stupid stuff like tight laces or poorly fitting shoes. 

Keep walking barefoot and try loading up that area every now and then while watching out for any bruising or swelling. If it’s just a little pain keep pushing through it gently.
[k7xrkk5] (score 1, diepte 2) Impossible to go totally bare feet for me, and I have contemplated, I'm also a flip-flop wearing around everywhere kid of person too but to go barefoot running around my local area is asking for a trip to the hospital 🤣🤣🤣
[k7yv0k5] (score 1, diepte 3) Clearly that’s not the issue for you, but it was for me many times.
[k7wjckv] (score 1, diepte 0) I’m a GP with an interest in sports medicine. Many possibly diagnoses, but if your doctor has not suggested an MRI or a bone scan then please consider discussing this with them. 
It could be a stress fracture. These often do not show up on x-ray and require immobilisation of the foot (often in the form of a “moon boot” or “darco shoe”) for 6-8 weeks, otherwise they may not heal.

https://pubmed.ncbi.nlm.nih.gov/22735197/
[k7xo8a0] (score 1, diepte 1) Yeah this happened to me about 10 years ago (before I switched to minimal zero drop shoes).
[k7yslyv] (score 1, diepte 1) Wait so it's possible it won't heal if I don't go see a doctor about it? Damn. I thought it would go away eventually. At what point would I know I have to go see a doctor about it? It normally goes away after running/walking with regular Altras for a day or 2.
[k8b6n5w] (score 1, diepte 1) Like almost everything in medicine - it depends. Changing shoes (particularly changing to barefoot shoes), or changing activity levels (e.g. a runner suddenly increasing their miles) are classical ways of causing bone stress reactions. You could think of these as sort of “bone inflammation” that are weakening the bone. If this continues over a period of weeks or months it can lead to a stress fracture.

If you catch the process early in the stress reaction phase then changing footwear or reducing activity for a few weeks is probably enough for it to settle down, followed by a more gradual staged return to activity afterwards to prevent a recurrence.

Once a stress fracture has occurred these take a lot longer to heal - 6-8 weeks but sometimes up to 12. Rarely there may be “non-union” and they won’t heal without surgery.

People can end up with missed stress fractures for months and a very delayed diagnosis because they often feel better after a few days, then hurt again after the next run. 

The absolute definitive diagnosis and treatment would involve an MRI to confirm the diagnosis, immobilisation in a Darco shoe or similar and then a repeat MRI at 6-8 weeks to check it has healed, followed by a VERY gradual return to activity - perhaps starting at 10-25% of the previous training volume and increasing by about 10% (of the original volume) each week until the patient is back at their previous training load by 8 weeks.

However MRI is expensive and may not be easy to access. Another option might be getting a physio or doctor to guide you the through the process.

A DIY approach of wearing your very thickest soled shoes (e.g. stiff soles hiking boots) for 6-8 weeks and then doing the graduated return to activity might be effective but I wouldn’t recommend it because (1) it might not be the right diagnosis and (2) if it is the right diagnosis this level of immobilisation might not be effective. 

The longer a stress fracture remains present the less likely it is to heal and the more likely it is to have “non-union”.
[k7xf7t0] (score 1, diepte 0) Oh shit!!!! This has been happening to my left foot, and I've been trying barefoot for the last 3 months, no matter how careful or concious I am of foot placement the top of my left foot starts hurting so my running times and intensity have gone waaaaay down...

I tried running in my usual moonboot trainers and boom I was at sprint speed and thumping the pavement without a second thought...

And Ive been wondering if it was only my foot that was experiencing this!!!! 

Now I'm going to save thread

As I haven't read the post 😂 was just happy it's not some weird thing exclusive to me
[k7z0mrs] (score 1, diepte 0) I've started rotating in some more robust, but still zero drop shoes - especially for any really rocky trails. My feet start to fall apart once weekly mileage gets near 40 mi.

Usually wear Xero shoes HFS or Mesa.
[k7zh2qq] (score 1, diepte 0) It sound like an overuse injury like a stress fracture.
[k85mdtz] (score 1, diepte 1) It's definitely an overuse injury, but not necessarily a stress-fracture.  I've had this pain too but it gradually stopped happening.
[k81onsg] (score 1, diepte 0) Who’s gonna carry the boats
[k81u1h6] (score 1, diepte 0) I had some annoying foot pain for a while, although it recently subsided. It felt like a pinched nerve on the top of my left foot. I'm not sure what caused it, and why it's gone away. I don't think it was related to footwear, but I'm not sure. Probably just a stress fracture or something similar.
[k85nnqg] (score 1, diepte 0) Too Much, Too Soon.  The sure way to prevent it is to switch to fully barefoot.
[lbel11z] (score 1, diepte 0) I just started using the Vivobarefoot Motus Strength shoes for my boxing training and I really like them but my feet are definitely sore. Not pain but sore on the balls and heels

=== THREAD 6y4wh2 ===
SUBREDDIT: r/BarefootRunning
DATUM: 2017-09-05  SCORE: 9  REACTIES: 31
TITEL: Need shoe recommendations for someone who's only ever run in VFFs
POST (source_id=post):
Hello! I've been running for about four years now and have done all of my running in Vibram Five-Finger KSO shoes. As a result, running on the balls of my feet is the only thing I know and it feels extremely natural/comfortable for me. It's to the point now that if I try to run in "normal" running shoes with a bunch of cushioning and a raised heel, it feels incredibly awkward and uncomfortable.

The problem is that the KSOs do not provide quite enough protection for my feet when I run outside. I don't do trail runs, but even when road running, small rocks can cause some real pain (sometimes to the point of needing to take time off running for bruised foot bones to heal). The coarse gravel path at the park near me is excruciating to run on. My feet have definitely toughened up over the years (I have some very gnarly callouses on them), but they aren't quite tough enough. So I've taken to running inside on a treadmill and working on my speed. But I'd really like to get back to running outdoors.

So I'm looking for a minimalist, zero-drop shoe with a flexible sole and minimal cushioning, but with a sturdy enough sole that small rocks/gravel won't be a problem. I want to still be able to feel the ground beneath me, but I want a bit more protection from it. I thought about just trying a thicker-soled variety of VFFs, but honestly it'd be nice to have a slightly more "normal" looking shoe. 

Any recommendations?

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[dmkprgp] (score 9, diepte 0) I'd suggest the Merrell trail glove or tough glove.
[dml7hy2] (score 8, diepte 0) Something to think about: you may still be landing your feet way too hard if stray rocks are bruising your feet enough to keep you from running for a while.

Even VFFs provide a certain level of protection and even *comfort* from the ground and make it possible to step too hard and, yes, *over stride*. You can't do these things nearly as much/badly as if you were in padded shoes but it's still possible. Looking for shoes to provide even more protection from that is all well-and-good but you should really focus on making sure you're lighter on your feet.

You should make sure you're focusing completely on *lifting* your feet off the ground. To teach myself this I've started doing 1/2 my runs completely unshod because there's really no substitute for that instant feedback. The better you get at running lighter on your feet the less you'll feel the need to rely on footwear for protection and you won't have to take time off from running just because of stray rocks.
[dmkqgdy] (score 6, diepte 0) If you like VFF, they offer several newer models now with thicker soles than the KSO.
[dmks11t] (score 6, diepte 0) Altra... wide toe box.. zero drop shoe...
[dmlpeji] (score 3, diepte 1) I used to like them, but after being barefoot/minimalist for a few years, they feel way too narrow for me.
[dmkq0sd] (score 3, diepte 0) Five Finger V-Trail might be an ok step up for you. If the treadmill is yours, try running barefoot on that if you are not already.
[dmlnf8x] (score 3, diepte 1) Pretty much the whole lineup is thicker than the KSO.  Only the KSO, KSO Evo, and EL-X are comparable.
[dmly5s1] (score 3, diepte 1) Agreed. Try these. I broke a toe and don't do too well without cushioning these days. I was very happy to find Altra. They have varying levels of thickness that you can try. Just to warn you, sizing can be weird. I wear a 9.5 in the Escalante and a 10.5 in the Lone Peak 3.5.
[dmmw6ep] (score 3, diepte 1) But they've changed the design of their most minimalist One's and reviews are really bad.
[dmktswa] (score 3, diepte 0) Try vff bilika, other than that vff had several trail options with a protective plates and everything you need or want
[dmkyeft] (score 3, diepte 0) Start to run barefoot. Then stones and gravel running in KSO will not be problem.
[dml3100] (score 3, diepte 0) I've tried Merrells and you are going to find they aren't wide enough after running in VFFs. I tore my toes up good. That's going to be your challenge. I recall KSOs having a pretty thick sole. You might check out the V-trails. I have a pair of those I use for winter. They have a pretty thick sole (thicker I would say).
[dmmty3e] (score 3, diepte 2) The only thing that worked for me was working up to doing 1/2 my runs unshod. There's no better way to get that instant feedback. Focus on lifting your feet the very instant they touch the ground. I resisted that very same advice thinking it sounded like running slow but it's made me faster and more efficient.
[dmlwpmo] (score 2, diepte 2) They seem to be the best mono-toed shoes I've found.  Being 90% of the time in VFFs I do tend to find even the Merrell's narrow though these days.
[dmmle49] (score 2, diepte 1 OP) I do like Merrell in general, so I'll give those a try.
[dmnzllr] (score 2, diepte 3) Someone else posted here about a month or 2 ago that their spring line has some more minimal options which is a good thing (pre One's I think). I didn't like the Topo St-2s - not very flexible at all with a very firm ride.
[dmo3w4y] (score 2, diepte 1) I tried the Lone Peak a couple years ago and was pretty disappointed. The zero drop was nice. I found the width of the toe box to be decent relative to other regular running shoes but still too narrow when compared to better actaul minimal shoes. They were impressively light given the amount of sole and upper padding, I'll give them that. The stack height made me feel unstable and the cushioning was way too soft. 

Overall they are probably better than other mainstream shoes but compared to legitimately minimal options their line is disappointing. Even the Golden Spike has a 15mm stack height. Their IQ line shoes are $200+ with sensors and accelerometers. Seems silly.
[dml6gvt] (score 2, diepte 0) New balance minimus
[dmm5ew9] (score 2, diepte 1) Listen to this post. You shouldn't get bruised foot bones with proper form.
[dmmlh9x] (score 2, diepte 1 OP) Yes, I suppose this is possible, but I'm not really sure how to test it...
[dmlz269] (score 2, diepte 0) The more rock-resistant someone is going to be is going to directly translate into less road feel. I love my Merrell Trail Gloves for their durability, but if I'm not on trails, I'd rather be wearing something by VivoBarefoot. Their road feel is much closer to that of VFFs, and while the soles are puncture resistant, you can feel a lot through them, like non-trail VFFs.
[dmnpoqq] (score 2, diepte 0) Their not durable shoes.. their light Barefoot zero drop shoes.. no washing machine.. hand wash.... 

I've had 3 pair and the first went fast... user error... their not like tennis shoes you can wear for everything .... I wouldn't worry about those reviews...

Best shoe to keep a barefoot form... widest toe box ...
[dmo3z5f] (score 2, diepte 0) The Soft Star Runamoc Dash is a fantastic option. The Xero Prio is also quite good.
[dmpdy08] (score 2, diepte 1 OP) THanks! After looking online at all of the options people suggested here, I think the Xero Prio is what I'm after. I am going to try those first.
[dmmleus] (score 1, diepte 1 OP) Will check these out, thanks!
[dmntgt7] (score 1, diepte 2) Yeah Altra needs to bring back the Samson or Adam. Maybe you could try the Golden Spike? You can run in it without the spikes.

I tried the One V3 and it's really not that bad. The previous One 2.5 was nice but too squishy. The V3 is much firmer, which I like, but there still is exposed EVA where I land (outside forefoot) and it seems to just wear down way too fast. It is still decent but there is unnecessary thickness and weight, therefore compromising some flexibility too. If I were you, I'd try the Topo ST-2 or wait until Skora comes back.
[dmnzzdq] (score 1, diepte 4) Yeah do you mean the Vanish and the Solstice?

The Solstice looks decent, very light but a full EVA outsole. Hopefully it's not marshmallow-y like the One 2.5. However, I can guarantee I will be trying out the Vanish-R. 3.9 oz is crazy.
[dmo09f0] (score 1, diepte 5) [yes](http://www.roadtrailrun.com/2017/07/outdoor-retailer-altra-running-spring.html) I just wished they used a dark color sole for their casual shoes / boot.
[dmmnxwe] (score 1, diepte 0) Upgrade the laces to performance lace by sof sole.. 10 bucks and their super easy to adjust after several miles when your feet get a little swollen... for 10 bucks I put those on my distance shoes..
[dmmnyqu] (score 1, diepte 0) Buy from zappos and they have free exchange if you get the wrong sizes no matter what...
[dmo5mui] (score 1, diepte 0) True... they have no heal.... so going from a normal high heel cushion running shoe was a difficult transition for me as well

=== THREAD uvrhjo ===
SUBREDDIT: r/BarefootRunning
DATUM: 2022-05-23  SCORE: 6  REACTIES: 31
TITEL: My mother doesn't understand the Barefoot lifestyle
POST (source_id=post):
I'm 20m and live with a very overbearing mother. A lot of times she is receptive to my knowledge about health and exercise. She has been somewhat supportive, but I have been trying to get her to understand barefoot/natural footwear. A year ago my shoes were really hurting my feet and I switched my shoes to barefoot style ones. I bought them myself. She always chimes that I need to get shoes with more support. 😩 I had her listen to a podcast with Dr. Ray McClanahan and she seemed receptive to what he was saying until after when we discussed things went sideways. Maybe she has just been to ingrained with conventional ideas about footwear or the fact that she has plantar fasciitis and has been convinced that being barefoot is really bad. I don't know what to do, but I don't want her to try and buy me non barefoot shoes I won't wear.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[i9njd9w] (score 34, diepte 0) This may be one of those situations where you just say "okay" and carry on about your business. You're old enough to make your own footwear decisions, and she is old enough to make hers.
[i9nezhc] (score 30, diepte 0) You're 20. Buy your own shoes.
[i9njabg] (score 21, diepte 1) Irrelevant. This is not a shoes, but a boundaries issues. On both sides of the equation. OP's mom needs to stop worrying what her adult son puts on his feet, OP needs to stop feeling responsible for what his adult mom does or doesn't do, especially when she goes against his clearly expressed wishes. No good argument for going barefoot is going to help the slightest bit with the real and quite obvious issue here.
[i9nbdn2] (score 6, diepte 0) What part of the post-discussion made her change her mind?
[i9ndpy8] (score 6, diepte 1) I had plantar fasciitis pretty bad as an avid mountain biker and play basketball two days a week… I switched to barefoot shoes about 10 years ago and my plantar fasciitis went away almost immediately. I still wear MTB shoes when I mountain bike and basketball shoes when I play… as long as I wear barefoot shoes, boots, sandals in between my regular shoe wearing my planter fasciitis has completely disappeared.
[i9ofwv2] (score 5, diepte 0) Ok, here’s a tip from a fringe community veteran: if you find something that has the potential to work, explore it on your own. If it works, “live your truth” but don’t involve others in it. Try to be as flexible as possible in social circumstances (shoes gifted can be returned for a multitude of reasons that don’t cause arguments). Other peoples’ belief systems are none of your business. 

If they see you thriving, be generous with your information (within reasonable limits; don’t over share or talk someone down), but under no circumstances will you hound people with “evidence”, enter into arguments, use weird cultish phrases like “foot prisons”, “the sugar mafia” or “libtards”. This will do nothing to convince anyone and will mark you as an idiot to people who might otherwise have been good acquaintances. 

Also, never lie to yourself. If you notice a propensity to try to convince others, turn it back to yourself and ponder why you feel the need. Sometimes it may be because you’re running on belief and not facts. 

I understand the frustration as my parents have chronic health conditions that could be alleviated by a couple of tweaks, but I can’t make decisions for them and they’re ultimately responsible for their own lives.
[i9oouzw] (score 4, diepte 2) If only there was some sort of activity where one could provide one's time in exchange for money.
[i9nbske] (score 3, diepte 0) Has she been to a doctor about her plantar? Most self treatments include lengthening and strengthening techniques/ stretches, including toe separators and night splits to lengthen the Achilles and plantar fascia, things that you intrinsically get from barefoot shoes.
[i9oj4qb] (score 3, diepte 1) This is the comment I came here to read.
[i9ntdxl] (score 3, diepte 0) Sounds like she's not really interested in the health benefits but more interested in trying to control you and your descions about your own life. There's a lot of literature and psychology out there on how to deal with an overbearing mother. Maybe look into it, understand the patterns and how it affects you also. You don't have to make her understand about barefoot stuff but you do have to gain some freedom for yourself.
[i9on3ci] (score 3, diepte 0) You're a grown man. Stop arguing with your mother about what SHE should buy YOU
[i9pxhrl] (score 3, diepte 2) "I wouldn’t let someone kick me out of the house even when I’m 18-21". It's not your house. You right now, sure, would have some way to stay most likely, as your parents are still responsible for you at 17 in some form or fashion. After 18, they might be required to give you 30 days notice, but other than that, they can put your stuff on the curb at will and change the locks and you can't do anything about it. If you have this attitude to believe that you hold any power over staying in your parent's house after 18, you for sure don't have the type of mother this guy is living with.
[i9nrftq] (score 2, diepte 0) My mom would probably assume it's a fetish thing, but I suspect she has a raging foot fetish, so...
[i9ob50d] (score 2, diepte 0) You're both adults, you can both hold whatever views you want, there's really nothing to be gained by trying to make her agree with you
[i9obr6g] (score 2, diepte 0) Boy...imagine her reaction if you decided to do what a lot of us do...just go barefooted most of the time.
[i9pw9af] (score 2, diepte 1) Exactly just don’t even think about shoes. I didn’t even consider wearing shoes for a good week in spring break, and obviously there was no conscious effort about it.
[i9p772c] (score 2, diepte 0) I get it, I'm in a similar situation and the fact that she is providing housing (and maybe food) puts you at a big disadvantage. I saw some comment that basically suggested you just go get a job and move out, but this is 2022, most jobs you could get now wouldn't allow you to move out anyway (unless you are in some far flung rural area maybe?), plus you are trying to go to school at the same time. For now maybe keep your good shoes in your car and wear "normal" shoes out to leave, then put on the ones you like? Sucks that it has to be this way, but I realize when the implied threat of rebellion against her beliefs is being kicked out of the house, you just have to tread lightly.
[i9pvfmh] (score 2, diepte 0) Bruh that happens with me except yours is worse. Also, some of my friends are kind of like that. You should go barefoot though. Right now I’m about to do another hot ground challenge (I stop when it’s too much, but I usually last for a minute in the 20s C on this certain stone and only 15-20 seconds on hands)
[i9pwkoq] (score 1, diepte 2) I bike barefoot & play basketball barefoot, but maybe I would wear Xeroes and Freets or Vibrams for going into an actual mountain or balling a lot.

And stop calling shoes barefoot.
[i9q2bb6] (score 1, diepte 3) I primarily wear xero sandals and some of their other shoes throughout the year depending on weather, but my feet would get absolutely destroyed doing the type of riding i do (dirt jumping and downhill parks and trails rides in really rocky terrain) or playing 5v5 full court basketball. 

maybe OPs mom can benefit from a “barefoot-inspired or style or minimal whatever people want to call it” shoe or sandal to help with her plantar fasciitis. it has done wonders for me.
[i9q8wrc] (score 1, diepte 4) Oh yeah true that’s why I said about wearing something like Xeroes or Freets instead of being barefoot for a hilly biking sport that requires pads pretty much anywhere or if you’re playing basketball a lot and the lateral movements are too much. Even kneesovertoes guy wears Xero 360s for basketball.
[iabcn3o] (score 1, diepte 2) There's a way to do it without money, believe it or not
[iabdsab] (score 1, diepte 3) Hm let me guess.
[iabi11p] (score 1, diepte 4) Most of my runner friends go through at least 3 pairs of shoes a year for ~$300. They say you're supposed to replace them every 300 miles or so. Not only are minimalist shoes more expensive, they have also worn out faster in my experience.
[iabo4qa] (score 1, diepte 5) Yeah shit
[i9q7fkl] (score 1, diepte 1) Love this comment.
[i9p8cz7] (score 1, diepte 0) Maybe it's time to move out or just not engage in these types of convo's with her. Walk away or hang up the phone.
[i9omj12] (score 0, diepte 1) Im studying and got no money bro 🤣
[i9pvvkv] (score 0, diepte 1) I’m 17, I CAN’T wear horrible foam blocks, and I wouldn’t let someone kick me out of the house even when I’m 18-21, etc. If I was OP, I would just go barefoot or wear the normal (stop calling them barefoot because they’re shoes) shoes, but only wear them if I’m being forced to by some dress code in a store, and I wouldn’t destroy my body over a family member, plus I would still live in the house. Ig just don’t talk about it with her anymore if need be unfortunately.
[i9qjfoh] (score 0, diepte 3) Oh then R.I.P. because yeah Ig I kind of do realize that maybe if his mom was hypothetically that bad and he just hypothetically stayed in the house anyways and was even calm about it, she could potentially just call 911 and have him dragged out by police.

But hopefully he can just at least stay there and just wear normal (they’re not barefoot) or no shoes and not be forced into the cushion heel raise narrow toe box messed up foot braces as long as he doesn’t talk about the topic with her. Because that’s going way too far on 2 levels even if you’re forced to just wear a brace on a body part or not live there. The 1 level would be forced to wear shoes.
[i9pwfe4] (score -1, diepte 3) Jobs are really hard to do when you’re in school

