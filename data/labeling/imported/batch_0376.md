# Label-batch batch_0376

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
Schrijf het resultaat naar `batch_0376.labels.json` in dezelfde map, als JSON-lijst:
`[{"post_id": "...", "label": {...ThreadLabel...}}, ...]`, één item per thread
(2 threads: 9jclxc, 1fzpsfw).
Importeer daarna met: `python -m vocscraper import-labels`

=== THREAD 9jclxc ===
SUBREDDIT: r/Fibromyalgia
DATUM: 2018-09-27  SCORE: 13  REACTIES: 33
TITEL: I think I might have injured my foot but also in the middle of a flare
POST (source_id=post):
At what point should I visit a doctor for a pain that may not be fibro related. I've had issue with my right foot for a week and a half, full flare about a week. Today I can barely walk on it. I'm just worried to be laughed out of the doctors office.

*edited for spelling

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[e6qo4du] (score 6, diepte 0) I always say that if it's a different pain than usual, go see someone if you can. We often disregard pain because we're so used to it but that can lead to complications and worsening injuries.
[e6qh37c] (score 5, diepte 0) I would just go, and explain that this pain is different and is to the point that you cannot step down on it. Keep pushing until they look at it.
[e6r6vg9] (score 5, diepte 1) I'm glad I'm not the only one who can tell the "different" pains. No one ever believes me when I tell them that it isn't "fibro pain", that it is different.
[e6r7ew1] (score 5, diepte 2) Right? I always get strange looks when I talk about "oh it's just my normal pain" or "this isn't my normal pain, this is something different." Oh to live a life where "normal pain" isn't a thing.
[e6rgky5] (score 2, diepte 5 OP) OMG this may actually be just the ticket as I'm going to assume it doesn't make you as hot as wearing an ace bandage. Thank you for this information!
[e6rol25] (score 2, diepte 7 OP) I grabbed a roll of it at the store currently wrapped the toe area and put a plantar relieveing sock over that. I'll try anything at this point because I can't just not walk lol thank you for the advice! At least a little compression on that area seems to be helping at rest.
[e6qj5q7] (score 2, diepte 0) Go get it checked out.  I am currently wearing an ankle brace and off work after tendonitis set into my foot from an injury 25 years ago. I walked on it 8-10 hours a day at work for the past 2 weeks. I just assumed it was another fibro pain. It wasn’t.  I went to patient first, they referred me out to a foot specialist. (Podiatrist)
[e6qm164] (score 2, diepte 0) I've had pain with my left foot while walking.  There's a cyst in there! There's a visible bump on top of my foot.  It could be that. A cortisone shot was used last time. Four years later it's back. I go to the doctor next week
[e6qp52q] (score 2, diepte 1) I agree with this. Never assume fibro until proven otherwise by clear results (if you can afford that of course). Fibro has a lot of co-morbid conditions that come along as well that are treatable/more manageable, so even if it is fibro-related, it might not be just business as usual.
[e6qxqpg] (score 2, diepte 1 OP) Oh I've done the ignorance. 9 cm with of ovarian area cysts I presumed to be gas from eating too much Brussels sprouts (three ER visits and a surgery fixed that). I did go to the doc they say plantar fasciitis. Will be doing recommended after care and getting some insoles and hoping to avoid the steroid injection.
[e6qyv17] (score 2, diepte 3 OP) Thank you! Yes I'm hoping so, also hoping this flare calms down soon so all the swelling in general goes down!
[e6r7k31] (score 2, diepte 3) Right? It's like, I know when my body is experiencing something not right there's a difference between fibro pain, and this new weird pain that doesn't feel right
[e6r7lvj] (score 2, diepte 4) Exactly! When you've lived with a feeling for so long you can still tell when something isn't right.
[e6qyaex] (score 2, diepte 1 OP) Thank you, I went. It's plantar fasciitis. I will be getting insoles tonight and elevating/icing. Hopefully when the flare calms down so will the swelling!
[e6qxen0] (score 1, diepte 1 OP) I did decide to go earlier. They are saying it's plantar fasciitis, X-rays were fine. I guess the swelling from the flare made the already swelling foot swell more? I will be getting insoles tonight, as the steroid injection doesn't sound too appealing lol
[e6qxw30] (score 1, diepte 2) My boyfriend wraps his feet with coban in the morning and got shoes to help. The wrapping made the biggest difference.
[e6qz32m] (score 1, diepte 3 OP) What is coban? With all my pains I find compression helps. I do have compression socks but they are toe less and the tip of them hits exactly where it hurts the worst. These sneakers I am wearing are definitely some of the better ones I've used and are broken in but not old. I'm going to see if insoles will help before I get new ones
[e6rf3kh] (score 1, diepte 4) [coban on amazon](https://www.amazon.com/3M-Coban-Self-Adherent-Wrap-Yards/dp/B000QHCO56)
[e6ril51] (score 1, diepte 6) It’s much better than ace interns of weight, thickness and coolness, but it’s not reusable.
[e6rd0c3] (score 1, diepte 2) If you have a compounding pharmacy they may carry Prostep insoles. They are amazing. Blue with jelly heel is for heel spurs and burgundy for regular.
[e6qxhqq] (score 1, diepte 1 OP) I did go, plantar fasciitis. I'm going to get myself some insoles and hope the swelling goes down as my flare ends to be more manageable. Podiatrist was recommended in a week if the issue continues, for steroid injections.
[e6qyxp1] (score 1, diepte 2) Glad you went. Mine is tendonitis  in a tendon I tore 20+ years ago. I work on my feet, and then ignored the twinges of pain for 2 weeks of overtime thinking it's just my fibromyalgia.  In an ankle brace for a minimum of  2 weeks.
[e6r19ih] (score 1, diepte 3 OP) I hope the ankle brace helps!!
[e6s51wo] (score 1, diepte 2) Make sure there's arch support!  I have that too! And a cyst in my brain as well.  Supposedly a benign pineal cyst.

Hope you feel better!
[e6sfon3] (score 1, diepte 3 OP) I wear shoes with high arches to begin with, it helps with me walking tip toe. No clue what kind of cyst I have in my noggin. And thank you!
[e6qxum9] (score 1, diepte 2) Glad you decided to go! At least with the recommended care and insoles it should be one less thing to add to pain.
[e6qyxs2] (score 1, diepte 4) Fingers crossed! I'm just getting over Strep Throat while in the middle of a flare and my whole body feels like it's short circuiting haha.
[e6qxtli] (score 1, diepte 1 OP) Thank you, I did. Plantar fasciitis, gonna be elevating and icing, and getting some insoles.
[e6qq82n] (score 1, diepte 0) I know what you mean. Sometimes flares can be so intense and long that it feels like something is broken or otherwise not normal, but I get tired of hearing “it’s in your head” and “take a motrin.”

I hope you feel better. I’ll advise what everyone harps on me about when I’m debating the same issue with myself: go.
[e6r3d64] (score 1, diepte 0) It’s the stuff that when you give blood they put on the site afterwards.
[e6s9mh5] (score 1, diepte 0) I've had times where I just KNEW that I somehow broke the bones on the top of my foot, and a few times I was convinced my collar bone was broken. Turns out it was "just" a really bad fibro flare. That doesn't me to not go and get it checked out. You know your body better than anyone. But for myself, I kind of wait and see now. Oh... and I was pissed at my doctor (primary care, not Fibro) for not believing me when I told her that I had a hernia. She checked me out and said nope. I was very indigent and said, "I think I know what a hernia feels like because I've had one before and had to get surgery." Nope, another Fibro Flare. This was just a few weeks ago. You would think I would know by now, but this is a frustrating disease. (Wait -- IS Fibro a disease?)
[e6smf4n] (score 1, diepte 1 OP) I don't know what it is technically categorized as either lol one time I could have sworn I had a kidney stone (I've had them twice before), nope a UTI that didn't even make it close to my kidneys. Just so weird, and then I feel dumb. But my signals are always so crossed and off apparently. Who even knows.
[e6qxl6d] (score 0, diepte 1 OP) Ugh I have cysts in my hand and one in my brain they are pesky buggers! I went to have the foot looked at, plantar fasciitis. I'll be doing the advised aftercare as well as getting some insoles. Good luck with the cyst!

=== THREAD 1fzpsfw ===
SUBREDDIT: r/Hypermobility
DATUM: 2024-10-09  SCORE: 14  REACTIES: 33
TITEL: Has anyone cured their flat feet with exercises? Is it possible for hypermobile people?
POST (source_id=post):
My flat feet has causes me a lot of pain and discomfort and sometimes even gives me crazy neuropathy related symptoms like tingling and nerve pain in my feet. 

I know that flat feet can be cured generally, but is it the same case with flat feet caused by hypermobility? Has anyone had any luck?

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[lr38c3c] (score 30, diepte 0) You know, I once went to a physical therapist for a foot issue and he told me that a lot of people think their feet get larger as they age, but it’s not true. What happens is the intrinsic foot muscles (deep in the foot, as well as in the plantar fascia/arch) become weaker over time if they are not strengthened, and this leads to the muscles spreading out and contributing to flat feet and collapsed arches. He said the key is consistent strengthening and activation of those feet muscles. So to answer your question, yes I do think it’s possible to cure your flat feet but it’s not a one and done sort of thing. It takes consistent strengthening
[lr3jx7g] (score 17, diepte 0) What has really helped me is exercising barefoot. Especially yoga classes that require balancing on one foot barefoot. It has dramatically strengthened my foot and calf muscles. I also wear barefoot style shoes if I don’t have to walk far distances. I still use my orthotics if I know I am walking more than like 2 miles, or I’m at work (healthcare, lots of standing) I wouldn’t say I am “cured” but my foot pain is way less than when I constantly wore super supportive shoes and orthotics every time I left the house
[lr3aaet] (score 11, diepte 1) Oh. This is so interesting! Thanks for sharing. It makes total sense. I’ve seen my dad’s feet (he’s 81) and definitely has some issues of flat feet now and has “grown” two sizes on shoes.
[lr375cn] (score 10, diepte 0) I certainly haven't fixed my flat feet but exercise does make them stronger which does help with some of the flat feet problems. I don't think exercise is going to magically make your feet stop collapsing with weight tho, but insoles can help a lot.
[lr7jzqz] (score 7, diepte 1) When I was dancing (ballet) regularly, all of my shoes were too big all of a sudden. I was so confused, then a dance teacher explained that’s what happens when you strengthen your feet. It was a pretty dramatic difference. I need to get that strength back.
[lr58x2v] (score 7, diepte 0) Isnt one of the excersizes collecting a towel with your toes? 
I dont have experience to share
[lr4lcok] (score 6, diepte 1) I alternate between wearing barefoot shoes and birkenstocks. I also live near the beach and walk a lot in the sand, barefoot in summer and with barefoot shoes all other seasons. It helps a lot.
[lr4j97n] (score 6, diepte 0) I've been dealing with extreme flat feet for my entire life, starting with my first pair of corrective shoes somewhere around age 9.  Your main objective should be: find a source for custom orthotics that ISN'T a traditional podiatrist.  

You may have to settle for a regular podiatrist at first, and what you should expect there would be having a plaster cast taken of your foot, receiving some hard plastic orthotics with a thin layer of cushion on top, and being charged $300+.  Make sure you ask about "neuroma pads" which when correctly positioned, will prevent pinched nerves between your metatarsals.

So back to my first comment above... hard plastic orthotics suck, particularly if you have an active lifestyle, since they don't absorb shock very well.  But the options for truly custom ones are limited, and you DO need custom ones.

In the long run, find a shop like [this one](https://g.co/kgs/x7AzU5L) that can make custom orthotics from better materials.  Better = cork core, surrounded by layers of harder plastic / foam.  The shop that I linked still charges $300+ but what I get in return is VASTLY better than the hard plastic ones you'll get from a podiatrist.  It may take you a while to find someplace like this in your area, but if you find a good one, it'll be life-changing.
[lr4mqvq] (score 6, diepte 0) honestly yoga helped my arches form. now i have super strong feet!
[lr44v9r] (score 3, diepte 0) I use custom orthotics. I didn’t have feet problems before but they’ve helped a ton with my knees (mostly knees) and hips
[lr6i6ha] (score 3, diepte 1) Yes, that's one. I've also learned to write the alphabet in the air with my toes. 

I wear toe spreaders and try to remember to sleep in them, too
[lr5id66] (score 3, diepte 0) [Arch lifts](https://www.youtube.com/watch?v=B4Ti5rLEwE4)! I had a midfoot fusion about five years ago, and those were one of my physical therapy exercises that were especially helpful and I still do them. Also found heel raises on a step, maybe some toe yoga. In general, if you're hypermobile it's likely that your ankles, calves and hips would also benefit from strengthening. Worth seeing a physical therapist if you have access, and maybe even a good ortho if you haven't already.
[lr83dzx] (score 3, diepte 0) I wouldn't say fixed, but I'm feeling good about my current foot PT. My podiatrist said I had BEAUTIFUL arches...until I stood on them. She gave me custom orthotics, which were helpful for a bit, but as I learn more about my body alignment, I see they are exacerbating my bad foot posture (encouraging me to stand on the outsides of my feet). I'm not saying to not do customs, but they definitely serve a purpose and I'm now at the point where I'm vaguely avoiding them, but also still considering new ones when my feet get a bit stronger.

PT-wise, the exercise I was first given to pick up marbles with my toes is useless, I'm really good at it and don't activate my arches to do so whatsoever. My more successful path so far has been:
- PT had me work on standing on one foot for ankle control. While learning this, I was finally able to get feedback and feel what standing evenly on the triangle felt like, and oo boy does that pull at my outer ankle/calf. I basically ignored the stand on one foot exercise at home to just work on standing evenly and properly on both feet.
- Next week, the PT thought my arches looked lower and we worked on activating the arch while standing. It took many goes to figure out how to activate that.
- Repeat for a week.
- Magically I was instantly stable the subsequent week standing on one foot without practicing because I'd finally found the base.

Discovering this has drawn attention to how turned in my knees are and really just generally helped with motivating stacking everything up better. I don't know that I'll cure my flat feet, but I'm definitely getting value out of working on strengthening them.
[lr3eocx] (score 2, diepte 0) I don’t think you can cure it. I wear arch support insoles and they help with pain but other than that I don’t do anything else
[lr8zk7l] (score 2, diepte 2) I find it can be beneficial for me, as long as my focus is on controlled movements within a limited range of motion, as opposed to pushing into poses as far as possible with the aim of feeling a stretch. I think of it as yoga to build strength more so than to build flexibility.

It means I have once or twice told an instructor “thanks, but no thanks” when they’ve encouraged me to move into more advance poses if I know that I lack the strength to support myself even though I have the range of motion. And if they give a general instruction to the class that we should feel a stretch in a specific place then I don’t fret at all over not feeling said stretch!
[lraj754] (score 2, diepte 3) that’s exactly what it is for me. having good teachers that recognized my hypermobility and encouraged me to focus on strengthening the muscles around the joints rather than going into some full expression of a pose just bc i can. 

it’s made me way stronger and much more focused in class since it’s a challenge for me! i love yoga i wouldn’t trade it for anything. it’s the only thing that’s really helped my achy body.
[lrbezn0] (score 2, diepte 4) I’m glad you’ve been lucky enough to have such good teachers! That’s so valuable.

What you say about focus really resonates, I love that mindspace. I used to train martial arts seriously from a very young age, and I find some of the same sensation of “losing myself” in the focus and control in yoga now that I did during childhood through to adulthood with martial arts. Martial arts experience definitely still helps my proprioception and how I learn and practice new movements/poses in yoga, Pilates, and even strength training.

There’ve been some fascinating studies on people with a dance background vs specific sports background and how the risk of certain injuries/strains is affected. I’m certain things are a lot more nuanced than yoga being bad for people with hypermobility as a universal recommendation.
[ly58ll4] (score 2, diepte 4) I used to teach, and people who try to push people too far into flexibility stuff without the strength focus drive me nuts.

Also, there are a lot of ways to “extend” a pose that actually draw you out of the alignment you’re supposed to be in, people do it all the time. (Including me sometimes, because hey, sometimes it feels good), but I would never intentionally cue someone that way.

I always focus on what I’m supposed to be pushing, pulling and aligning, which I find makes even the more “basic” poses a lot more challenging
[lr538t1] (score 2, diepte 0) I had surgery for flat feet about 10 years ago. They were better for a few years. Now they’re in a lot of pain and flat again /:
[lr5eg36] (score 2, diepte 0) The idea that flat feet are "bad" and high arched feet are "good" is a load of rubbish. There are strong feet and weak feet, and you can still have strong feet that look flat. So yes you can fix it, but your feet might not look that different in the end.

There is a fascinating video on this here: https://youtu.be/QoLKoWrwEik?si=vQ3s6xRjOI_yW8pS
[lr73umk] (score 2, diepte 0) Yes.

I did pt for ankle instability/pain and I got them much less flat. I will never have high arches but I made significant improvements without even focusing on them.
[lr7nvol] (score 2, diepte 0) Yes, arch strengthening exercises! You just have to keep doing them otherwise it will go back to how it was. I went down a whole shoe size when i fixed my arches. Pregnancy reset that unfortunately and i’m still working on recovering my strength.
[lr7upv6] (score 2, diepte 0) Eat more food to build the muscles in your feet. A few years ago I lost a shoe size. I didn’t think anything of it, but around the same time I started with all the bone/muscle pain. Looking back it was a combination of under eating and over medicating that made me lose the muscle and tissue in the first place. Once I got the hypermobility confirmation I tried every exercise to try and fix my collapsing feet and ankles. My feet got so bad they started to web. A few months ago I decided to eat a proper macro muscle building diet. This fixed it. I’ve gained a whole show size back in muscle. I have arches again and my ankles don’t roll in. Plus all the other bone problems I was having correct themselves. You can do a many exercise as you like but if there’s no muscle there in the first place it won’t work. You just need to eat more. All of us are under eating
[lrb0fns] (score 2, diepte 2) Yes! (Sort of) I found that taking my knees out to the side while I activate the arch helps to not activate the tibialis! I had to really exaggerate that at first to get the tibialis to chill out lol.
[lrfs2bu] (score 2, diepte 0) The instruction they gave was "scrunch your foot/toes," but it's not quite that for me. I would do that on the right but nothing was really happening for the arch. On the left, I was able to scrunch naturally without bending my big toe and that was the magic. So for me, I feel like I'm visualizing the arch coming up and I'm scrunching the foot by driving down and towards my heel with my big toe without bending the final toe joint. It took a while to figure out how to do it on the right, but I found that touching the foot helped. Specifically, while standing (or sitting), I would touch just behind the ball of my foot with the foot I wasn't trying to activate, and that helped in the first days. The first few days I was barely confident I was activating the right thing, but after two days I triggered some significant (very short) foot cramps while scrunching that confirmed I was getting the muscle I wanted. (I may have overdone it practicing; it stopped in a day.) As I get better at activating the muscle (so like stronger contractions), I find that I require better body alignment. So I'm at the point where I can't activate the arch as strongly as I want or am now capable of without having my knees in good alignment with a part of my quad activated without causing discomfort higher in my leg.
[ly5ehe3] (score 1, diepte 1) It’s definitely not a one-size-fits-all situation, and a lot of people seem to get very evangelical about whatever works for **their** feet, whether it’s related to hyper mobility or just people in general, lol.

Flat feet can be rigid (always flat) or flexed (arch collapses with weight), and can collapse to different degrees if it’s the flexed kind. 

For me, barefoot balance exercises help a lot, and so does mixing in some variety with my shoes rather than wearing the top most supportive shoe all the time. But I definitely wear them a lot. I have brooks adrenaline and ghost as my everyday “round the house” and running shoes, and I don’t generally like being barefoot unless it’s for a specific reason. Ankle support is also big for me.
[lr9kt2f] (score 1, diepte 1) Barefoot exercises are soooo helpful!!!
[lr7zv59] (score 1, diepte 1 OP) That's interesting that you do yoga, my ortho advises against it because it can exacerbate my hypermobility.
[ly84rx3] (score 1, diepte 5) yesss once a teacher told me to focus on the push-pull of every pose it helped me really focus on my alignment through each movement! it does make it extremely challenging and i definitely get a sweat going pretty much 5 min into class. 

one of my lazy and inaccurate habits is having my ribs flare out so knowing to keep the core and mula banda engaged and tailbone tucked helps me remember to get aligned.
[ly598mb] (score 1, diepte 2) Every body is different, and you may have different needs and challenges than I do, but I would say yoga is entirely safe and can even be helpful, BUT!!!

**Only** if you make the modifications that your body needs.

There are a lot of positions where as a hypermobile person I need to focus extra carefully on engaging certain support muscles, avoid locking out or hyperextending joints, or accommodate with blocks or a different arm or leg angle, etc.

Some teachers are great at cueing for these things, some are not

I used to teach yoga so if I find myself in a class with a teacher who doesn’t do good cueing for alignment and support, (which drives me nuts by the way bc people can indeed hurt themselves) I rely on my own internal cueing about it instead. One thing I specifically pay attention to is hip alignment because I have SI joint issues.
[myt4eax] (score 1, diepte 2) You would need to look for a VERY specific type of yoga class that focused on a lot of standing balancing postures and be mindful not to get caught up in stretching as far as you possibly can.  Yoga could still be beneficial it's just you'd have to know what/how to focus and modify certain things or have a really good yoga teacher who knew what your issues were.

You could always start at home just doing some of the standing balancing postures in order to focus on the feet themselves without the extraneous stuff.  

Toe "yoga" can be a good starting point like this video (don't mind the toe bands their using) [https://www.youtube.com/watch?v=FimhvhAl-qE](https://www.youtube.com/watch?v=FimhvhAl-qE)
[lr5uaqw] (score 1, diepte 0) I don't believe this is possible because the problem comes from the connective tissue, which can't really be strengthened otherwise we wouldn't be where we are.

Orthotics are the only thing that ever helped me.  I don't know why this subreddit is so against them
[myt6d6d] (score 1, diepte 1) Depending on the mechanism of connective tissue disruption, sometimes it can be strengthened or intrinsically compensated for.  That's not to say orthotics don't have their place, but often people see better improvement when you combine solutions such as orthotics as needed with some foot intrinsics strength work to ensure the surrounding structures are as strong and stable as possible.

Often it's a both an approach, not an either or
[myt7s26] (score 1, diepte 2) The very nature of using the orthotics causes the muscle gain because it forces you to walk a different way.  So both happen anyway
[mytjtw4] (score 1, diepte 3) That's actually a bit of a misnomer. It's not the using of the orthotics that causes muscle gain.  Orthotics are external support devices, thereby reducing the volume of workload the structure has to support independently through structural support and corrected mechanics. However it allows the person to tolerate a general increase in activity overall which is the benefit.

The actual foot exercises and overload to the musculature itself is what causes the muscle gain.
[lr6h7yo] (score 1, diepte 0) I struggle. The muscles in feet are more ligament-like and harder make progress on as a hypermobile person. I am trying, but I've also had some success working on my glutes (arches!) and foot to hip connection.
[ly5ah9p] (score 1, diepte 1) Can you explain what you mean about the hip/glute/arch connection?
[ly6r9au] (score 1, diepte 2) My left ankle/foot have been such a struggle for the last few years. I work with a movement coach who specialize in hypermobility and neuro rehab. 

I don't think I understand it well enough to  explain it but I understand from my foot/hip rehab travels on youtube and instagram strengthening the glutes aids in activate the arches. I couldn't find any video worth linking. Do some searching. Start with hypermobility community for foot and glute stuff. 

found a page and video to launch your searching [https://www.thefibroguy.com/blog/hypermobility-foot-arch-exercise/](https://www.thefibroguy.com/blog/hypermobility-foot-arch-exercise/)
[ly9t5qu] (score 1, diepte 3) Thanks, I’ll take a look!
[myt74jx] (score 1, diepte 2) good hip stability can impact how and in what orientation your foot hits the floor or how you balance on it.  If you lack hip strength or stability this can cause you to have poor control down the chain of the lower extremity causing poor mechanics.

Things like glute med and hip rotation work (something like this exercise https://www.youtube.com/watch?v=aON8q9VoKUQ) can be helpful in bolstering this
[lr7zs08] (score 1, diepte 1 OP) Glad to hear you found relief in exercises and strengthening. I think it's about time I start exercising for flat feet daily. What specific exercises did you do to get to where you are now?
[lr85aco] (score 1, diepte 2) Walking. I didn’t need to do any exercises other than that in the end. The diet fixed everything. I tried walking when I wasn’t eating the diet. I just kept hurting my ankles and knees. No exercise will help if you aren’t eating to build muscle. Your feet are flat because of muscle weakness. You need to eat to build muscle. No exercise will work if you’re not eating to build muscle. Concentrate on that and you won’t have to do anything but walk
[lr9cnlz] (score 1, diepte 1) How do you activate the arch while standing?
(8 reacties met lagere score weggelaten)

