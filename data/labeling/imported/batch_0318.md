# Label-batch batch_0318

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
Schrijf het resultaat naar `batch_0318.labels.json` in dezelfde map, als JSON-lijst:
`[{"post_id": "...", "label": {...ThreadLabel...}}, ...]`, één item per thread
(3 threads: q1vgwl, 1q98tv8, 1nre7fg).
Importeer daarna met: `python -m vocscraper import-labels`

=== THREAD q1vgwl ===
SUBREDDIT: r/ehlersdanlos
DATUM: 2021-10-05  SCORE: 71  REACTIES: 39
TITEL: PSA: problems with your hips? you might need orthotic insoles
POST (source_id=post):
I had really bad hip pain this summer and was able to make my hip "click" and move a little, I think I might've been subluxing. anyway, as soon as I switched to my shoes with orthotic insoles, my pain went away, like 100%! can't make it click and move anymore, either.

so whoever hasn't tried them yet, get orthotic insoles! they might help your hip issues :) 

I have no idea how I'll deal with this next summer lol so if anyone got any ideas how to work your orthotics into your sandals, let me know!

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[hfh8hil] (score 13, diepte 0) Agreed. These make a huge difference. You might consider Birkenstocks in the summer. They have a breaking in period, but they mold to your feet and are very supportive. I find them even more comfortable than orthotic inserts.
[hfheoca] (score 10, diepte 1) Real orthotics are prescribed by a doctor.

With that said, I've been using the green SuperFeet for years. They're about $50 a pair and each pair last me about 12-18 months before I feel the need to replace them.
[hfhidpc] (score 9, diepte 0) Be actively involved in the process of making the orthotics, too. The techs, like so many other medical professionals, probably haven't seen many people with EDS yet. 

I've had a whole bunch of discussions because they want to make me the usual insoles for flat feet: Tall arch support and a dip for the big toe bale so there's less pressure on it. Fatal combination. Arch support makes my middle foot bones go in very painful directions, and the big toe dipping even lower in correlation to the rest of the foot makes the sacroiliac joint pain WORSE. 

All I need is a cushion below the big toe bale, so exactly the opposite direction of the suggested insole. It supinates the foot just a bit, enough to get the large tendons lined up right, and tadaaah, I have an arch all on my own, no passive "support" needed. The sole gets even pressure on the points it should, and the hips are happy.   
One tech tried to achieve that effect by lifting the inside of the heel, because he was adamant that the cushion would be useless at best and possibly damaging. It was a disaster. I tried, I always try because hey, they know their trade, worth a shot. I've never been in so much pain from walking a few hundred meters.
[hfhs026] (score 8, diepte 1) How did you know that's what you needed though?
[hfhat8w] (score 7, diepte 0) See, my shins and feet are in horrible pain whenever I wear insoles. I wish they worked for me.
[hfhhor3] (score 6, diepte 1 OP) I actually wore birkenstocks the whole summer, though I had flip flop styles, maybe that's the issue. might try again with "normal" styles again
[hfikik6] (score 6, diepte 3 OP) you're advised to only wear them for an hour or so the first day and slowly work your way up :) I refused to get them for years because no one told me the first time around I had to break them in. when I did this time, I noticed the huge difference they make!
[hfhkti1] (score 3, diepte 2) I think I just need to find a time I basically don't need to walk much for a few weeks, to adjust. I've never gotten past the first week, I'm just too sore. Probably a sign I really need them, actually...
[hfhrt43] (score 3, diepte 1) Probably the wrong ones.
[hfhhrxv] (score 2, diepte 1 OP) for how long did you try them? it usually takes a few days to weeks for them to feel comfortable, and I think they might need some adjusting if you can't break them in. but I'm sure they're not for everybody
[hfil25v] (score 2, diepte 4) Genius! I'll give this a shot next time.
[hfhcjoo] (score 2, diepte 0) Yeah these changed my life! My hips were always messed up without them.
[hfhcu1f] (score 2, diepte 0) Wait is this a thing? How do I get them? I don't even know what those are but I want them!
[hfkqo4e] (score 2, diepte 2) My feet hurt, long before I got a diagnosis. There was also an odd misalignment going on. Horseback riding I could not keep my knees loose and my toes turned in at the same time. Or at Tai Chi the teacher told us to move the knee along the big toe. Please what??? They never point in the same direction.

I randomly read something about Morten's toe. My toes don't look obviously mis-proportioned, but I was curious. Shoved a pad under the bale of the big toe, just to stand on, and my sacrum gave a siiiiiiigh of relief. It felt SO GOOD. And yep, like that knee and toe align. I now have such cushions either beneath the insole, or with some shoes beneath the actual sole (because it needs extra room and not all my shoes are tall enough in the box for it). When the pads wear down the sacroiliac joints start giving me hell again, then I know to replace them.

ETA: my PT agrees that the previous insoles were a stupid idea and those pads are just what my body needs. Luckily they're relatively easy to make.
[hfjoh7n] (score 2, diepte 1) Came here kind of to say this. My custom insoles from my podiatrist only worked for a month. My PT saw them and was very disappointed. I literally flatten the arch out when I stand on them. They do no good. She told me to buy the wool arches from Hapad and the thin inserts from vasyli so she could make me some. Standing on the vasyli inerts- they had more arch support than my $500 orthotics!
[hfhj3va] (score 2, diepte 0) So true. My physio and rhuematologist initially discussed surgery even to try fix my ankles as my feet were so flat my ankles had colapsed, my knees had twisted inwards and my hips were consequently being pulled out of joint and causing tendon tears / laxity etc. Even physio was unrealistic how I was. Then they sent me to a foot specialist to ask their advice...they had me do alsorts and then had specially made insoles made for me. It took a bit over a year and my legs etc hurt, it wasn't so fun, sure; the pain some days travelled all the way from my feet to my head. But as I slowly adjusted, my ankle tendons and muscles began to hold my ankles in the correct position, my knees turned outwards and my hips stopped popping out when I stood / walked etc. I also regained nearly two inches in height and pain I'd been left with after previously breaking my back suddenly began to melt away too. No surgery, just two lumps of plastic. So grateful and great advice to share, 555nosey!
[hfhodnq] (score 2, diepte 0) I gotta try these! My hip has always been a jerk but it’s been really bad lately, even had my other, non-bad, hip randomly decide to dislocate which was stupidly painful. And now my hips, glutes, pelvic floor, lower back always hurt.

How are they for knock knees? I’ve been dying for 12years to get insoles that help me with my knock knees and I just have no clue about this stuff.
[hfikyk9] (score 2, diepte 1 OP) they look cute, but this "rough soles" style isn't really my thing, but maybe I should try it out.

I had sketchers slippers for a while and liked them but they kinda got out of form quickly
[hfila0h] (score 2, diepte 1 OP) ah I'll have a lookout for them, thanks! I've said it in another reply, these "health shoe" styles aren't really compatible with my personal style lol but I guess limping in pain isn't exactly stylish, either
[hfj0iuf] (score 2, diepte 2) Yeah, not really haha. I've been wearing orthotics since I was four so choice has been severely limited in what they fit in. It's only recently that fashion even became an option. It's pretty exciting lol
[hfhoquk] (score 1, diepte 1) Yes! I got some knockoffs a few months ago and they're my go-to shoes they're so comfy.
[hqw3ax1] (score 1, diepte 2) >g. anyway, as soon as I switched to my shoes with orthotic insoles, my pain went away, like 100%! can't make it click and move anymore, either.  
>  
>so whoever hasn't tried them yet, get orthotic insoles! they might help your hip issues :)  
>  
>I have no idea how I'll deal with this n

YESSSS love birkenstocks - in the winter I wear this brand of insoles called [Fulton](https://walkfulton.com) \- they're made from cork so mold to your arch in the same way - soo good
[hri5qai] (score 1, diepte 4) We have been getting a large volume of spam from throwaway accounts and so posts from brand new accounts will no longer be allowed.

Your post has been removed because your account is too new. Please wait a full 24 hours and then try again. Thanks!

*I am a bot, and this action was performed automatically. Please [contact the moderators of this subreddit](/message/compose/?to=/r/ehlersdanlos) if you have any questions or concerns.*
[hfhk3jo] (score 1, diepte 2) I love my SuperFeet! Started wearing them in early July and it made a big difference for me. Although, I do have to say that it took about 2-3 weeks for my body to adjust to the change.
[hfhlvvb] (score 1, diepte 3) Agreed, the first pair I wore had me wondering if they were a bad idea. It was a tradeoff between existing joint pains and the new muscle pains for the first couple weeks.
[hfhhlhl] (score 1, diepte 1 OP) might be different in your country, but here you get a prescription for them and either go to the doctor so they can take your "foot prints" or go to a medical supply store that does them. here they cost around 80€ I think, so worth it!
[hfnwuzn] (score 1, diepte 3) Awesome thanks for the explanation
[i431vm1] (score 1, diepte 3) Hi, I just stumbled upon this post and I was wondering if you could give me some advice on this pad? I'm finding it hard to visualize. Do you have a picture you could show please? Or perhaps you could tell me how big this pad is?
I would love to try.
[iglk6l6] (score 1, diepte 1) Omg I know this is forever later, but thank you for this comment! I had no idea I had Morton’s toe, so now I’m gonna try the metatarsal pads to see if it helps with my SI joint and other minor aches in my knees and feet.
[hfhoxac] (score 1, diepte 0) Ooh I'm gonna look into this! Seeing my dr for a cardiology referral today but I'm probably gonna start going more often so I'll bring it up. Thank you!!
[hfhsabv] (score 1, diepte 0) Given your success, I might look into essentially gluing your orthotic to the top of the sandal sole making adjustments to height of entire sole if needed.  Your bones will be held in place much better than say your classic flip flop foam sole.
[hfikrao] (score 1, diepte 1 OP) nice idea, but this could look and feel quite awkward, no? because the straps aren't built for such big soles. but please keep us posted if you try it :)
[hfj0yjb] (score 1, diepte 2) This is why I don’t wear them!
[hfhtha5] (score 1, diepte 0) A "SI Belt" can also help with the hips. I wear one when sitting down at my computer desk. It can be difficult to keep in place but that can be worked around.
[hfhvojb] (score 1, diepte 0) As for sandals I wear the Sketchers Outdoor Lifestyle sandals! They're not as supportive as full on shoes, but they're so much better than flipflops.
[hfhwkka] (score 1, diepte 0) I’ve been wearing custom orthotics for over 12 years now and when I’m lazy and don’t wear them inside my slippers for more than couple of days then I really feel it. I straight up cannot walk on hard surfaces for any length of time without them.
[hfhwzwc] (score 1, diepte 0) You can buy orthotic friendly sandals! I've worn them before. They have a removable insert in the base of the sandal and you can just cut it to size to fit under your orthotic. This is Australian but just as an example: https://footgear.com.au/collections/speciality-orthotic-friendly/products/como-black-black-lizard
[hfhyac0] (score 1, diepte 0) Not just insoles. I wear New Balance sneakers. When the bottoms of the sneakers wear away after a certain amount of time everything gets thrown off and my hips, knees and ankles hurt.

=== THREAD 1q98tv8 ===
SUBREDDIT: r/ehlersdanlos
DATUM: 2026-01-10  SCORE: 19  REACTIES: 39
TITEL: Are custom insoles worth it?
POST (source_id=post):
I don’t have foot pain but I’ve noticed that all the shoes I buy don’t have good arch support. Wondering if getting custom insoles would help support the overall body- mainly concerned about hips, back, neck.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[nytrlxc] (score 14, diepte 0) Yes, they’re definitely worth it to me.
[nyuk2e6] (score 9, diepte 0) For me, it's worth it! But only if it's done by a professional who really understands EDS.

Personally, I've had it for a few months now and it's really great. It helps with my ankles, even if it's not a miracle cure.

So I recommend it, but you need a trained professional!
[nyvjf2z] (score 7, diepte 1) I wish this worked for me. The more time I spend barefoot, the worse my feet hurt.
[nytb5xn] (score 6, diepte 0) i definitely get a lot of benefit. mine were covered by insurance.
[nythr4v] (score 3, diepte 0) I didn't.  Its counter intuitive to how feet work. I switched to complete barefoot shoes over the course of 2 years. Been 10 years now and I still haven't rolled an ankle despite severe hypermobility.
[nyug3hz] (score 3, diepte 1) I’ve been wearing barefoot shoes for well over a decade. Now that I’m getting older, I’m having big toe pain which my foot orthopedist said is because my feet are so hyper mobile, and now I’m creating arthritis because my bones are just sort of “floating” around in my shoes. I’d love to find an insole that I can put into barefoot shoes that would just stiffen the forefoot area a bit, but still allow my to go up into my toes. Carbon fiber helps the stability, but I have no mobility as far as doing something like calf raises.
[nytvft8] (score 2, diepte 0) I have custom-made insoles from my podiatrist and these off-the-shelf insoles work better for me: [https://powerstep.com/collections/ball-of-foot-pain-mortons-neuroma/products/pinnacle-plus-met-insoles](https://powerstep.com/collections/ball-of-foot-pain-mortons-neuroma/products/pinnacle-plus-met-insoles)

That brand makes a bunch of different types of insoles though depending on what your biomechanics are
[nywc9hd] (score 2, diepte 3) Thank you
[nyu5t1w] (score 2, diepte 0) I buy over-the-counter upgraded insoles for all my shoes, rather than going full custom. Start there if you’re not having medical issues. 

There are a LOT of brands out there. A good shoe store will stock many options and help you choose.
[nyu8cta] (score 2, diepte 0) I have super flat feet that are extremely painful, I’ve used custom inserts pretty much my whole life, they are worth it for me
[nyvszz6] (score 1, diepte 2) Hey friend, just a thought, but would something like [these](https://a.co/d/7KuopZ6) help you?

I have my own little collection of variety foot pads, mostly for my heels and arches, but I'd assume some kind of flexi toe separator/metatarsal pad might be a good place to start to stabilize a big toe.
[nzgen8u] (score 1, diepte 3) I thought the gel wasn’t really stabilizing, though? It just gives some padding, right? I cant wrap my head around squishy gel stabilizing my squishy foot 😂
I do use toe separators, but they don’t help with stabilizing.
[nyuhir9] (score 1, diepte 1) This is the way.
[nz04ksb] (score 1, diepte 2) I'm so sorry to hear that. I could absolutely see how it wouldn't work for some people. In general if I csnt get 3mm thickness I choose zero drop shoes at very least so I am walking on a flat surface even with cushion.
[nywb2dx] (score 1, diepte 1) Do you have flat feet? Curious if you found this helpful with that.
[nywbghw] (score 1, diepte 2) No I don't have flat feet
[nyu4diz] (score 1, diepte 0) 100%%%
[nyu64n2] (score 1, diepte 0) they’ve definitely helped me. but if you can’t afford them, birkenstocks are honestly an amazing alternative IMO.
[nyua58l] (score 1, diepte 0) It helps my knees, hips, and back.
[nyuanpb] (score 1, diepte 0) I read this years ago so I don’t have the source, but I once read a study that showed they work for around 30% of people (not hypermobile people, just people). Have you tried inserts from a reputable local running shop? Usually you do that first for cost. 

But honestly, I’d spend the money on a better pair of shoes. Again a local running shop can be wonderful to find a pair with arch support you like.

Altras are my favorite.
[nyueshh] (score 1, diepte 0) It really depends on your issues. If you need them, they’ll help; if you don’t, it could make things worse. They’re a game changer for a lot of people, but others benefit more from over-the-counter insoles or no insoles at all.

Personally, I got custom insoles, and they made some issues worse. I needed much more support, so just supporting my feet didn’t help at all; it just made my ankles more prone to rolling the other way. I ended up getting KAFOs (custom orthotics for my feet to my knees).

I would talk to your doctor or a physical therapist.
[nyufqcz] (score 1, diepte 0) The structure of my custom insoles help me not only feel more stable on my feet, but the support really does seem to make a positive impact on my feet, ankles, and knees during walking and standing! Some people can strengthen their feet and ankles to a point where they don’t need as much external support, but since that’s not a option in my particular case I am very thankful that my insurance covers these supports to make up for it.
[nyugb17] (score 1, diepte 0) Yes. Sometimes I can't get my SI joint back in and I'll walk a little with my insoles and it will go right back
[nyuhjq3] (score 1, diepte 0) Depends imo. However, if you have never seen a podiatrist, please do so, especially if you have pain anywhere from spine down. Here’s our cautionary tale.

I have a bone deformity that, like everything in our zebra lives, varies greatly. Most just suffer. The nurse at the podiatrist with my 11 yo has it, had surgery for it, and didn’t know it was a syndrome. During our chats (we got along, my son asked why I didn’t ask to be friends! Lmao) she has POTS, probably eds too and doesn’t know. Anyway lol
Navicular accessory syndrome, it affects instep and up inside the leg because that’s the bone the tendon connects to.

But wait that’s not all! My son has the pain, at the exact age it starts. I get him seen and yes he has it. But he has ^another problem! I don’t know the name still but his heel bone falls over another bone moving it out of place. Gee sounds like a eds thing to me. His foot cannot lock, therefore it can’t push or spring forward the step. For now, inserts are the solution. Let me tell you the difference when he got them, 3 weeks ago. I’m surprised I didn’t cry I could physically see his entire body straighten out. The doc said it screws every thing up. The pain could be the back or the knee and not necessarily the heel. Plus you don’t know the difference. He didn’t have a walk that made you think it was anything other than a painful feet or shoe type. If that makes sense. 

First day, he came home from school and looked awake, not exhausted. He said he felt like he was bouncing up the steps, his class is on the third floor. Then about two weeks later he flew in the door so excited! I can run! I can finally actually run!! I’m still processing the guilt. 11 years he was held back from life. Stupid Covid happened right when I may have started to notice. It really ruin everything! Haha
[nyum6yu] (score 1, diepte 0) Ive had them 2 separate times, both em em it made my pain worse.
[nyuplm0] (score 1, diepte 0) I wouldn’t be able to walk much if I didn’t have them! Because everything in our bodies is so “loosey-goosey” every bone/joint moves and shifts. We have a ton a bones in our feet, and trust me, they shift all over and I have fractures/bone spurs/floating bone pieces because of it. They are worth every penny because they keep your feet bones 😄 in place. Find a great podiatrist and get those custom insoles!!
[nyuqv4v] (score 1, diepte 0) Hoka shoes work great for me
[nyuyqu3] (score 1, diepte 0) Yes!  I have worn custom orthotics for 30 years now.. good pair will last you years
[nyv26nn] (score 1, diepte 0) yes extremely, I had them for years
[nyv4izm] (score 1, diepte 0) I'm happy with mine! 


Just throwing this out there ... I'm not sure if it's eds related but it's pretty common. My second metatarsal is too long, which causes that joint to hit the ground instead of my big toe. That joint is not designed for that, so it breaks down. My orthotics reorient my foot so it doesn't happen when I walk. It's so much better.
[nyv60o7] (score 1, diepte 0) didnt help my feet that much but solved a lot of my low back / SI issues
[nyv6xnk] (score 1, diepte 0) Custom might not be, but good arch support is.

I love the brand Vionics for arch support, and I'll use inserts for planar fasciitis in shoes that don't come with arch support.

I don't wear shoes without anything because they end up hurting
[nyvgllh] (score 1, diepte 0) They helped me. With my custom orthotics I can stand and walk for longer before pain sets in. And the frequency of sciatica flare ups has decreased. Most of these flare ups now occur on the days I can't be bothered to put my orthotics in whatever shoes I'm wearing.
[nyvx65q] (score 1, diepte 0) Mine absolutely are.  To the point that I can physically tell when it's time to get a new pair, because my feet start hurting worse again.
[nyw0u5l] (score 1, diepte 0) I’ve had prescription insoles since I was about 15 (42 now). You’re not taking them away from me. Honestly it’s more for my knees (crooked kneecaps plus they bend in) than my feet. But they do help cushion my walking too.
[nyw0vw2] (score 1, diepte 0) You don't need to get custom orthotics/insoles, but having good insoles helps. I have had custom orthotics and I have had off-the-shelf ones, and the off the shelf ones tended to be more comfortable, as long as you know what you're looking for. A comfort footwear store like The Walking Company (most major cities have something similar -- they will sell brands like Vionics, Dansko, Mephisto, Hoka) should be able to help fit you for off the shelf orthotics, but there are even good options in the Dr Scholl's line in the $10-20 range. All of that is US-based advice but there are similar options elsewhere.
[nywr4d5] (score 1, diepte 0) My two cents is if you do not have foot pain, just keep the way it is. Suddenly changing to a custom insoles would make it unconfortable for nothing. 

But let us say if you have foot fatigue and you want better arch support. Well, usually high quality OTC insoles like superfeet or powerstep ($56) might just work great for you, so try them first. But if it is not the case due to their soft arch support or too generic arch shape, then go for some custom insoles with stronger and personalized arch support (if your knees, back, hips hurt, it probably means you need personalized arch support for correcting posture). Apparently, for the custom insoles from doctors, $200 would be too much for me, so I would recommend ease in from some AFFORDABLE online custom insoles solutions with stronger supporting, around $70?: sprinsole, fitmyfoot, sooley, etc. which allow you to scan your feet via phones for customization. I have tried several of them, working great for my long-standing warehouse job so far.
[nyy5dp1] (score 1, diepte 0) Recently, the podiatrist didnt have the right size on hand and proceeded to make some out of hard foam. If you need to unflatten your feet, consider that! If you’re covered by insurance, sure get the fancy ones. A few decades ago when I was undiagnosed and just thought I didn’t exercise enough so that is why I was in such pain, I paid $450 for custom insoles. They didn’t help significantly.
[nyzmqff] (score 1, diepte 0) Never had luck with insoles, I just seek narrow sized shoes when possible.  Skechers is good about having narrow sizes.  I have really high arches
[nz0ze3f] (score 1, diepte 0) I have super high arches and unstable ankles, custom insoles with semi custom shoes (I have the privilege of living in Europe with insurance) are absolutely necessary for me to not sprain my ankles every week. And to make my feet that much less painful too.
[nz45rdw] (score 1, diepte 0) They took me from needing a cane a few days a month to a few days a year.

But then I got some boots with good support, and the insoles didn't fit, but the effect stayed because the shoes were good.
[nzhbc4w] (score 1, diepte 0) no waste of money/ I've tried every brand of insoles on the market. Ultimately, I switched from my custom insoles to this brand called [Fulton](https://walkfulton.com/) and nearly immediately my foot pain went away (and knee pain). These are made from cork so they mold to your arch and absorb shock/impact. a bit pricey but obviously way more affordable than custom, and really comfortable.
[ofz3wq0] (score 1, diepte 0) I don’t use custom orthotics but I found that switching to a good supportive insole made a difference for overall alignment and comfort. I’ve been using the kingfoam elite from fp australia and it gives decent arch support and cushioning without feeling too rigid so it might be worth trying before going fully custom.

=== THREAD 1nre7fg ===
SUBREDDIT: r/PlantarFasciitis
DATUM: 2025-09-26  SCORE: 10  REACTIES: 39
TITEL: Seeking advice – chronic plantar fasciitis not improving
POST (source_id=post):
I’ve been struggling with plantar fasciitis for 2 years now and it just won’t clear up. I feel like I’ve tried everything: physical therapy, cortisone injections, massage, chiro, dry needling, custom orthotics, heat/ice, tons of stretching, night splints, and I’ve gone through so many shoes (OOFOS, Hokas, Asics, etc.). My doctor’s next suggestion is calf lengthening surgery.

I’m a teacher, and I was off work for 2 months this summer. During that time, my feet noticeably improved when I wasn’t on them constantly. Now that I’m back at school, walking 8–10k steps a day, the pain is back and I’m starting to believe that being on my feet all day is the main reason I’m not healing.

Has anyone else experienced this? Did cutting back on standing/walking time finally make the difference? I’m feeling stuck between surgery and making a major change in my work. Any advice or experiences would be appreciated.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[ngdxstz] (score 11, diepte 1 OP) I don’t have a weight problem and never have. I’ve always been a very fit, healthy and active individual. I am the same weight now that I was before I ever had PF.
[nge2tta] (score 8, diepte 2) This isn't an attack on your weight, activity levels, or your health. 

Your foot is chronically injured.

Your foot CANNOT tolerate the same load now as it could before. 

So what do you do? You can either increase your foot's tolerance i.e. Progressive overload (downside is this can cause flareups and setbacks) and/or you reduce the load i.e lose weight / reduce your weekly step count. 

It's literally maths..do you want your foot to do 30 tons of force each day or 25/20/15 tons of force? Which do you think is going to give your foot the best environment and chance to heal?

Or just bite back and feel like I'm attacking you for some reason. Which im not at all.
[ngdrwfv] (score 6, diepte 0) I'm in the same boat - tried everything (except surgery and PRP), almost 4 years of PF. Resting didn't seem to help me, but it helps some, maybe try if you can. Maybe going into a coma for a year would cure me, but I would need PT to learn to walk again so...

You're not alone! Don't give up
[ngf42lh] (score 4, diepte 3) I see you were downvoted but this is a super interesting idea to me. I don’t have a weight “problem” but losing a few pounds wouldn’t hurt and I bet it would help my feet.
[ngfyr4c] (score 4, diepte 4) Exactly 100%! 

According to the literature - losing weight is actually a hugely successful prescription for healing PF, PTTD and a multittude of other injuries 😁


I think I know why I was downvoted - I think the user is a woman and anything weight related with women seems to be a very sensitive issue (it shouldn't be??). OP bit back like I was attacking her when I was just trying to help?

I'm married, have so many women in my life, work closely with literally dozens of incredible women everyday. I love them and am even a bit of a feminist for them these days. But the way my male friends and colleagues talk about weight loss is usually devoid of emotion. We can literally discuss our weights in a group setting as if we were talking about a videogame character stats. 

I thought this was a subreddit was about anecdotal methods or methods backed by the literature help...
[ngge4ga] (score 4, diepte 2) Losing weight is the first thing suggested, just like it is for prediabetes, which I also have. The problem is I have no weight to lose at 115 lbs and 5’5” tall. I’m trying all kinds of foot exercises now and see a little improvement. Squatting to pull weeds set me back greatly. That was stupidity on my part. My podiatrist gave me a walking boot to wear for 6 weeks. It’s not helping at all.
[ngdxynz] (score 4, diepte 0) I had the same issues for 5 years before I realized it was PF, I thought it was just sore feet and legs from standing all day. It has taken 2 years to heal back to baseline. The only shoes I wear are Birkenstocks and Oofos, I never go barefoot now. I have finally gotten a pair of Altras (wide toe bed) with high arches Superfeet inserts so I can start walking again. I use a compression sock that pulls my arches up. I have a foot/calf massager that I use on very tender days. I do calf stretches and sleep with my foot flexed up. I have 2 mattresses pushed together, so I place my foot between them to keep my foot in a neutral position. I had gotten cortisone shots and they lasted about 2 months, but my feet had not healed. It has just taken a long time and lots of effort. It is so frustrating and painful and hard to express how debilitating PF can be.
[ngdznzh] (score 4, diepte 0) I was diagnosed with it last month after two months of severe pain and thinking it was just a bruised heel. I suspected fracture but they said PF. Nothing was helping, the exercises made it worse. Went in for a second opinion today. The doctor looked at the same xray and immediately said.... fracture.
[nge3nls] (score 4, diepte 0) Tried everything. Shock Wave treatment was the only thing that worked for me.
[ngez3n0] (score 4, diepte 0) I also suffered from PF for almost 2 years. For me personally, I don't think I would have ever healed if I wasn't able to take time off work so I could get off my feet and let them heal. Time off was crucial imho. I didn't think I'd ever be free from that pain but I am. It's possible! And I was able to return to work where I stand 8 hours a day 5 days a week with no pain.

Other than time, what really seemed to help me was a combination of wearing a brand new pair of shoes with inserts about every 4-6 months and wearing compression socks at work. I don't see compression socks listed as something you've tried and I really felt like they made a big difference for me and I only use 15-20mmHg ones. You might need the more heavy duty ones. But yeah, I wear athletic shoes to work and I can always tell when they've "died" because my feet hurt the next morning, so that's when I switch to a new pair.
[ngi0fs9] (score 3, diepte 5) Women feel a lot of pressure from society to look a certain way so we are understandably annoyed by weight loss suggestions. But, I’m really motivated by this idea - thanks for sharing it.
[nggtuk4] (score 3, diepte 3) Same here. I also weigh 115 lbs at 5’4”. So no weight to lose. There has to be an answer!
[ngfj36i] (score 3, diepte 2) I agree with you, and I feel for you because I believe you love your job, but unfortunately, PF is a nightmare. I am almost recovered, but for example, I went to a Flowers festival yesterday and walked 12 thousand steps, and I was feeling it this morning, so I had to do my stretching exercises. It would be great if you could find a job and teach kids online. Kids that can not attend classrooms in person. This world needs teachers, but you need your time to recover before it becomes chronic, and you know already that living with pain is plain misery. The PF takes ages to heal because there is not much blood flow in the area. Plus , we use our feet all the time. I am 😞 so sorry, and I say it genuinely. This condition robbed me of my joy, made me feel depressed, I can only wear one pair of shoes (runners) and I love fancy shoes, put lots of weight but I am almost out of it with a lot of effort, it is exhausting.
[ngf7vhx] (score 3, diepte 1 OP) That makes so much sense. I really feel like time off might be the key too. Towards the end of my 2 months off this summer, I finally started noticing some improvements, but then as soon as I went back to work full force, my feet flared right back up.

Can I ask how long you were off work before you felt like you could return without pain? I also feel like all the treatments I’ve been doing (PT, orthotics, injections, etc.) are basically wasted when the real aggravation is being on my feet all day long. 

I’ve worn compression socks here and there but not consistently. Reading your comment makes me think that might be something I really need to look into more seriously.
[ngi3ips] (score 2, diepte 6) Your welcome. Best of luck with it.
[nggu5hb] (score 2, diepte 3) I was told to wear a boot and I did for like 2 months. It only helped when I had it but as soon as I stopped using it it came back. The worst part is that it made my other foot work harder and caused other problems. Not to mentioned the boot made me loose muscle in my calf and ultimately weakened my foot. I would advise against it but that was my experience.
[nggvl78] (score 2, diepte 4) Everything you say makes sense to me. I think I had a doctor who didn’t listen at all. He darted in and out so fast I didn’t know what hit me. Terrible experience. I’m 74 and he prescribed oral steroids. I don’t think so. And my husband watching me with that boot said maybe the goal is as to break my hip or even my neck when I fall. So a big NO to the boot. And the steroids.
[ngf4wad] (score 2, diepte 1) Yes 120 lbs and PF still horrible have tried literally everything besides prp surgery and the other shots insurance won’t cover bc they said they are experimental daily pt 15k steps a day numerous shows boots that massage red light massages much more
[nge36hv] (score 2, diepte 1) Wow. That is awful but at least you got the right DX.
[nge3dpl] (score 2, diepte 0) I am really sorry to hear about your story. PF is so debilitating. You need to give it more than two months to heal it, and walking that amount of every day is not allowing your plantar facsia to heal. My podiatrists explain that you have to add load to the body gradually, but going from not walking to walk too much hinders the healing process. I am lucky cuz I work behind a desk, but I also must take breaks and walk because the plantar shortens and the pain is back. I think you should try to see how to reduce the number of steps you are walking daily. Howwever, dont stop working out! Do push ups on your knees, work your core...etc be creative but stop walking too much (at least for now).
[ngf9e1b] (score 2, diepte 1 OP) I am starting to believe that my job is the reason for my delayed healing. During the summer months, I kept up with my all my treatments (stretching, PT, massages, orthotics) and started getting back into light exercise. By the end of my two months off, I was feeling significantly better, then, one week back at work, and everything went right back to how it was before. I average 9-10k steps a day at work, 5 days a week. And unfortunately I cannot sit, and I cannot find a way to accommodate sitting more into my day. I teach kindergarten and have 26 students all to myself. I never had PF before taking this new position. Seriously considering taking the rest of the year off and then looking into a career option with more sitting time.
[nge4xqf] (score 2, diepte 1) Same! It helped me enough I could actually make progress with PT and getting more steps.
[nglgedq] (score 2, diepte 1) Has helped mine a lot, too. About 65% better after ten sessions. Expensive, though. My rheumatologist also had PF and said that three sessions of Shock Wave completely cleared his PF.
[ngeax6n] (score 2, diepte 0) Next month will be year 3 for me, you aren’t alone :(
[ngesd4n] (score 2, diepte 0) You have to rest intentionally. Find a way to sit at your desk and put your feet up and take breaks at work.  Do ice after activity. Heat before activity. You need the perfect amount of activity to heal - not too much or too little.  And stay heavy on all lower body stretches and strengthening, especially squats. Also look up the Rathliff protocol for calf strengthening.
[ngfaqq3] (score 2, diepte 2) I wish I could tell you but I only worked 1 day a week for over a year for a number of reasons so I'm not entirely sure when I would've been good to go back. I don't think THAT much time is necessary though and I'm sure every PF case is different. But I totally understand feeling like treatments are wasted effort when imho the real culprit is just giving your feet a break from being on them. At home treatments and the expensive orthotics I tried never got me very far personally.


I do want to mention that I think my calves played a huge part in contributing to my PF, so that's why I think compression socks really helped me. Calf stretches and walking for 30 minutes a few times a week also seemed to make a slight difference. Stretching the bottom of my foot never seem to do anything.


I really do think compression socks are worth it. I had to try a few brands before I found one that I liked (Doc Miller). They can kind of suck if you get the wrong fit/fabric.
[ngmzg7m] (score 2, diepte 0) Yes, I have too had this issue. I'm a nanny to 2 young boys and on my feet M-F, 9-4/5. Checkout other Reddit posts on PF. This community has helped me so much. I'm so grateful for the support. Now I'm giving back. 

Im finally feeling relief after 6 months. Proper shoes with a wide toe box & arch support helped tremendously. As did this DAILY self care routine (see below):

Rest your feet (sit with legs up), use warm foot soaks &/or showers,do self massage on your feet & calves (& upper thighs, hips, gluts/butt, lower back), take aspirin (Vit C & magnesium), then once pain has subsided (tissue tears have healed) do these exercises: (but keep massaging & stretching)

https://www.healthline.com/health/fitness-exercise/plantar-fasciitis-stretches

You can do it!!!
[ngmztma] (score 2, diepte 1) Sit as often as possible. Sometimes we stand when we can actually sit.
[nu51aij] (score 2, diepte 0) This really resonated with me the fact that your symptoms improved during summer break is a huge clue, and it lines up with what a lot of chronic PF cases run into: it’s not that rehab doesn’t work, it’s that the daily step load never drops low enough for the tissue to actually calm down. I was in a similar loop where I’d done PT, injections, custom orthotics, all of it, but as soon as I was back on my feet all day the pain returned. What finally helped wasn’t more aggressive treatment, but reducing daily impact for me that meant using FP insoles because they don’t try to jack your arch up or overcorrect, they just absorb a ton of shock so each step is less irritating. Once my baseline walking stopped constantly re-flaring things, stretching and calf work actually started helping instead of feeling pointless. Before surgery, I’d seriously look at impact management during the school day, because your experience already shows your foot can improve when the load is controlled.
[ngduy85] (score 1, diepte 0) Would using a wheelchair for half the day be an option? Trying to stimulate the number of steps you did in the summer while doing some foot strengthening after they calm down?
[ngf8it3] (score 1, diepte 1 OP) Replying to Bekind123456789...do you find WFH has been beneficial towards healing? I’m on my feet 5 days a week with my kindergarten students. All 26 to myself. I am taking anywhere between 9-10k steps a day at work. I’m considering that my teaching role right now is playing a huge part in delaying my healing. As soon as I started teaching this age group is when my PF began. Really considering taking the rest of the school year off and then possibly finding another career all together.
[ngfp0qn] (score 1, diepte 2) It's hard to say, honestly. I didn't know I had PF so I wasn't doing anything at the time to heal it. I also was standing in a retail position for 10 to 12 hours a day, though I didn't do many steps. It wasn't until after being WFH for a year I realized I still had severe pain and trouble walking, even after being basically sedentary. Getting proper footwear was definitely a necessity. As soon as I got a pair of Birkenstocks I could feel a little relief, though it would take months to really help. It was very frustrating to never feel pain free, even while lying in bed or sitting. I have to have large toe boxes to allow toe splay and arch support in my shoes now. I try to keep my feet flat on the floor while sitting on a chair because I had a habit of lifting my heels and it would cause stress on my calf, which would cause stress on the PF. It is agonizing how long it takes to get relief. Rest helps, but I think having good tools (proper footwear, arch support, stretches, massages, habits, etc) can help immensely. I totally understand your frustration. I can't imagine running around with 26 kids 6 yo and younger, getting up and down from the floor, bending over to help with any questions or tasks they have all while hobbling in pain. I hope it resolves quickly for you.
[ngeasm4] (score 1, diepte 0) strength training!! my favorite exercises are angled leg press, calf raises (w/ smith machine), sled, split squat, and trap bar squat. After stretching and mobility training, add strength training to make ur muscles strong to handle your weight. 

for recovery i also enjoy scraping
[ngeat9k] (score 1, diepte 0) strength training!! my favorite exercises are angled leg press, calf raises (w/ smith machine), sled, split squat, and trap bar squat. After stretching and mobility training, add strength training to make ur muscles strong to handle your weight. 

for recovery i also enjoy scraping
[ngeclpy] (score 1, diepte 0) Have you tried prolotherapy? That along with night splints and orthotics cured my 4 year battle in 5 months.
[ngffvjn] (score 1, diepte 0) PF is a stubborn condition that seems different for everyone. I struggled with it for two years before I finally found what worked for me. I tried physical therapy, compression socks, 8 different special shoes, two sets of custom insoles, acupuncture, ice rolling, regular rolling, and even cortisone shots and shockwave therapy. None of them did it for me until I found these three things: the Rathleff Protocol, a massage gun, and Kuru shoes.

The Rathleff Protocol is a single exercise backed by studies in medical journals of PF patients. Look it up on YouTube, and you'll find good instructional videos. You slowly strengthen and stretch the calf, adding weight to a backpack until you get stronger. I wasn't able to do it single leg at first, but built up to it. 

After I did the exercise, I would use my massage gun on my calves and feet to loosen everything up. I bought a cheaper one (not a Theragun) from a company called Bob & Brad that was founded by physical therapists. It's compact and reliable, and I even took it on a trip to Portugal as I was still recovering. It helped a lot with foot pain after long days of walking. 

The last thing is the Kuru brand of shoes. They are built specifically for plantar fasciitis, and after trying Hokas, Oofos, Danskos, and Brooks, they were the shoes that finally provided some relief. I wore them on that same Portugal trip and it was a lifesaver. 

I'm now PF free, and if I notice any twinges or tightness, I'll start the Rathleff exercises again for a few days to make sure I'm keeping my feet strong and my calves stretched. 

This Reddit post put me on the right track where podiatrists failed. [https://www.reddit.com/r/PlantarFasciitis/comments/zi96rx/knowledge\_is\_power/](https://www.reddit.com/r/PlantarFasciitis/comments/zi96rx/knowledge_is_power/)

Hope this is helpful and you find some relief!
[nggtgxz] (score 1, diepte 0) I’m a teacher, too. My PF flared up in May. Over the summer I went to the podiatrist, and he put me on a round of steroids that helped immensely. I also started wearing oofos slides around the house.

School stared in August, and I started having lots of pain again. I would stretch and ice, but it wasn’t helping. I started changing shoes in the middle of the day, and that helped some. This week I started alternating ice and heat for 45 minutes after I get home, and it has helped a lot! That combined with my oofos makes the next morning not as painful.
(9 reacties met lagere score weggelaten)

