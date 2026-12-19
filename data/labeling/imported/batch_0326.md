# Label-batch batch_0326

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
Schrijf het resultaat naar `batch_0326.labels.json` in dezelfde map, als JSON-lijst:
`[{"post_id": "...", "label": {...ThreadLabel...}}, ...]`, één item per thread
(4 threads: 1nx5oux, 1o39yw8, 1xbrh3c, 1xihrrs).
Importeer daarna met: `python -m vocscraper import-labels`

=== THREAD 1nx5oux ===
SUBREDDIT: r/PlantarFasciitis
DATUM: 2025-10-03  SCORE: 6  REACTIES: 38
TITEL: Hi, is plantar fasciitis curable?
POST (source_id=post):
For me i believe it's not curable, we just must know how to live with, and stopping it to go more worse.

What do you think?

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[nhkz7my] (score 22, diepte 0) It's usually treatable and often goes away with the right care, but in chronic cases it can become a long-term condition that’s managed rather than fully cured. I have it since 3 years old, I really believe I won't have it in 10 years, but who knows, time will tell. 

Don't lose hope ♥️
[nhkzv57] (score 7, diepte 1 OP) I have it in 11 years now, the success i can count is stopping it to get more worse and learn med how to manage my days. I saw some talk about getting fully cured, but with more digging it was just marketing fluff
[nhl3giv] (score 6, diepte 0) Everyone’s body heals differently. Everyone’s source isn’t the same. There at a million different factors that go into why a person would or would not recover. Weight, activity level, rehab etc etc. 

Some people have PF from their calves, toes, hamstrings, hips, spurs and other factors. 

Mine is from overtraining for a marathon and started as trauma and has slowly gotten better to just be inflammation. Hope you get some relief sooner rather than later. Good luck!
[nhlk250] (score 5, diepte 1 OP) That's true, mine i got it from overworking, and being all day on feet now rest with one bad shoes for months, thanks bro i wich you the same
[nhljda1] (score 5, diepte 0) Since I have it, I have many people tell me they have had it and are cured. Some of them also decided to give up things that made it worse; a job that was too much standing on hard floors, or long-distance running, etc. it does seem temporary for some. I’m at 5 years but it’s much better and I was “cured” in one foot.
[nhlonok] (score 5, diepte 0) My plantar fasciitis was cured. But it is not a given that it will be cured
[nhl341m] (score 4, diepte 2) What treatments have you tried?
[nhl7sme] (score 4, diepte 0) I believe that it is treatable with the right approach, but healing is never linear, but so long as the efforts outweigh the setbacks you’ll heal. There is a lot of trial and error and learning what works for you is part of the process. As frustrating as that is, if there were only a one size fit a solution
[nhlkibo] (score 4, diepte 1 OP) Yeap there is no standard solution
[nhln1jy] (score 4, diepte 2) I am three months post surgery and it feel better than before. Going take 6 months- 1 year to fully heal.

Thanks!!
[nhlqleu] (score 3, diepte 4) Oh okay! I know these stretches and exercises. I know insoles, shockwave and PRP injection can help too. 

It would be worth checking out one of these options for sure or just seeing a PT or podiatrist. You deserve to be pain-free. We only got one life.
[nhlh7n4] (score 3, diepte 0) I needed surgery, but due to flat feet and a large bone spur rubbing on the facia that then tore the facia. 

Have to get an MRI. 

Stretching prp going in boot nothing helped it.
[nhlke8f] (score 3, diepte 1 OP) Hope you get relief sonner
[nhlheil] (score 3, diepte 0) I think that it's a pretty complicated injury that can be caused by so many things and has few universal answers.  But I do think it is treatable most of the time.  Mine went back and forth from painful to debilitating for years and I can now walk barefoot without pain, but others may have a different experience.  I did not find the two podiatrists I saw for it to be very much help, unfortunately.
[nhnebj7] (score 3, diepte 1) Surgery? PRP? Shockwave? I’m going on 6 years and considering these things. It’s so frustrating
[nhn30w6] (score 3, diepte 0) I had a bout of PF 10 years ago. 
Caused by running in barefoot shoes.  
After a few months I was cured. 
The only thing I did was stop running and buy insoles. 
10 years later I got another episode, but it’s slowly healing 
It’s definitely curable for most. 
It takes a long time to heal though.
[nhp2b2n] (score 3, diepte 1) Won’t ask what you’re using your feet for😂
[nhljijb] (score 2, diepte 3 OP) To be honest, i didn't take shots, or medics, i focused on my routine more to gain new healthy habits
[nhlkuue] (score 2, diepte 1 OP) Yepa it depends on the original cause
[nhownwe] (score 2, diepte 2) Actually there is only one cause: overuse or trauma as in giving your feet more to do than they can cope with, usually over time for the latter. And one conservative cure - heal and strengthen. 

Ppl confuse the risk factors (e.g. unsupportive shoes, flat feet, overpronation which is really weak intrinsics) that can contribute to getting it as cause which often leads to hyper focus on the wrong things. 

Same with the myriad of ways available to heal and strengthen which makes it seem as if different things work for different ppl when in fact the way you heal and strengthen will differ from person to person but all the conservative strategies are either about healing, strengthening or both. Add to the mix pain relief which is nothing but temporary - this causes further confusion as many adopting these measures incorrectly believe it will be the eventual cure.

We don’t know everything there is not know about PF and help everyone without resorting to invasive techniques but enough is known to ensure 90% of cases can be resolved conservatively.
[nhme32k] (score 2, diepte 0) I’ve had my PF for over 12 years, so I doubt mine is curable (yes, I’ve tried everything).
[nhoc8t5] (score 2, diepte 2) I’ve done all the things, except surgery 😵‍💫

I have a suspicion that it may be Enthesitis since I have Ulcerative Colitis.
[nhov469] (score 2, diepte 3) Don’t mean to diminish or be insensitive, but have you really done everything? Most times I hear ppl say this, a little probing usually reveals they’ve done everything they know which isn’t always everything. 

Other thing is how confident is your PF diagnosis and is it supported by imaging, ideally an MRI. If everything has truly been tried you have to go back to the drawing board and question the diagnosis as PF is usually the default diagnosis for foot pain yet there are several other conditions that could look like PF!
[nhowos3] (score 2, diepte 4) So I had a MRI and it came back fine…! But, I hadn’t done any running for ages and I was only at a 1 out of 10 in pain if I over did it. I had a Baxter nerve study and that came back fine also. Any other ideas what I could have? My right calf is tight also (for reference I have never had tigjt calves but my right calf has been tight every since my foot pain began in 2019 - I was on my feet a lot at a new job in shitty shoes so I figured it’s PF).

Also my pain is in my arch not my heel. Any advice on what other tests would be much appreciated
[nhoyg2w] (score 2, diepte 5) Hmm. Interesting. If I were a betting man I would say it could be a tear in the fascia that the MRI didn’t pick up. Imaging isn’t perfect. Other possibilities are tendinopathy - FHL, abductor hallucis and even post tib. Any podiatrist worth their salt should be done physical tests to rule these out.

Couple of questions, how did it all start, was there a suspected activity or event that triggered? 

And now you have it, what are the general symptoms, what does the pain feel like, how strong is it, what brings it on and what does it stop you from doing on a day to day basis?

Got a couple of simple tests for the listed possibilities that I can share but just want some background details first to see if it’s worth doing so.
[nhrmadx] (score 2, diepte 5) X-rays are insufficient for assessing soft tissue. And your MRI didn’t reveal any issues with soft tissue.

Auto immune diseases can wreak havoc with tendons and plantar fascia which render any conservative strategies ineffective. 

That’s what I would be looking at next.
[nhmejst] (score 2, diepte 0) Incorrect. Yes there is an element of learning to live with it as you recover but this isn’t forever. It can be cured for most people. I’ve  had it 3 times over a period of around 14 yrs and beaten 3 times.

Notice I said for most people. 

There will always be a percentage of people who for one reason or another do not respond to known treatments even surgery and unfortunately must live with it. That percentage I expect is very small and for that reason you should not give up just because you think you’ve tried everything. Most ppl I’ve seen on here who say they have, really haven’t and tend to gravitate towards unproven or pain-relief-focused strategies or passive strategies such as splints, rolling the foot, ice, shoes…etc. Within that small percentage you may also have ppl who do not have PF but some other condition that presents like PF. So ensuring correct diagnosis before moving to rehab or invasive treatment is the first thing I always recommend for those who can’t seem to shake it conservatively.
[nho1du7] (score 2, diepte 0) 12 years in and I’m currently in a 10 month persistent flair. Managing it is my goal. I dare not even think of curing it at this point.
[nhoo82u] (score 2, diepte 0) I never thought i'd get over mine, I left it go too long. I have a high pain tolerance and ignored mine for about 10 years until I could hardly stand anymore. I'd always been fairly active playing multiple sports growing up. Started dropping sports in my late 20's because of my pf. Started gaining weight and it just got worse from there. When I was 35 I decided to put my daughter into BJJ. It seemed like wrestling off the ground and I thought maybe I should try this.. I'd be mostly off my feet and knew any kind of grappling is great cardio. Ended falling in love with it and going from 210 lbs to 170 in about 8 months. I started to notice that me feet were not hurting anymore at that time. I got a lot more limber everywhere in my body, lower back, hips, hamstrings, and calfs. I was around 160lbs when my pf started, so the weight wasn't the cause, but it sure made it worse as I gained weight.  Unfortunately I hurt my shoulder, and while I was off from that my old pf friend returned. Then as I was getting over that and about to start training again I snapped my achillies subbing at a soccer game. Not having the best of luck as of late. I'm currently 8 weeks post op from that. One day I'll make it back on the mats, my goal is still to one day get to a level I can teach it, hopefully with my daughter. When I hurt my shoulder and couldn't train anymore I got depressed and fell off with my fitness. My legs were just fine.. if id kept moving I don't think id be in this situation I'm in. my pf may have also stayed away. 

But the long and short of my point is I think most people give up on the stretches before they actually begin to make progress from them(I know I did at least in the beginning of my treatment). I think if you truly want to heal your pf you wont do it at most foot docs, most just gave me band aids for the issues (15 years with pf). You need to target the root causes to get better, which you will have a way better shot at a physio in my opinion. I think it was the natural weighted stretching that I got from doing bjj was what helped mine go away. Not just stretching but also strengthening in the stretch. Finding something you love to do made it a lot easier to keep up with for me. Learn to love stretching and strengthening knowing it is helping you get back to a level on no pain.
[nhowehj] (score 2, diepte 0) Herpes of the feet, can flare up anytime
[nhp4z8a] (score 2, diepte 0) As an osteopath specializing in foot problems, I tell you that it is treatable, you need to adopt the right approach!
[nhsorgw] (score 1, diepte 1) How’d you “cure” it?
[nhqv82c] (score 1, diepte 4) I’ve done everything I know of except surgery. I did get multiple diagnosis’ with x-rays. I am suspicious that it may be Enthesitis since I have an auto immune disease.
[nhozeop] (score 1, diepte 0) Cure is a strong word, but you can absolutely get back to 0 pain. The key is consistency with the PT exercises and getting those calves loose. Ask your PT about deep incline stretches—that's the real game-changer for long-term relief.
[nhpgwjg] (score 1, diepte 1) Agree. Do you mind expanding upon the osteopath approach and how that differs from standard recommendations. In summary. 

Always interested in learning about different treatment methods.
[nhptqj6] (score 1, diepte 0) Had it for 3 years, and if I’m being honest….I’ve accepted that I will likely have it most of my life. Of all the treatments offered…shots, stretching, meds, pt…..nothing has offered any amount of relief.
[nhsykue] (score 1, diepte 0) If you’re flat footed too like me then please please please get proper medical insoles to put into your shoes. If you’re in the UK try and get referred to a podiatrist if you haven’t already and ask for them and if your podiatrist is kind then they will. They are absolutely life changing. Trips that would usually put me in immense pain are painless for my feet with the insoles. At first they’re uncomfy since they push into the side of your foot, but if you wear them all the time you won’t even feel it after a couple of months. Now, i’m more uncomfortable without them.
[nhtbxdz] (score 1, diepte 0) It is treatable but probably not curable. For example, if you practice foot arching everyday, it will get better. But it is long term tasks. Therefore, most of people would simply leverage insoles for that. Speaking of insoles, usually high quality OTC insoles like superfeet or powerstep ($56) might just work great for you, so try them first. But if it is not the case due to their soft arch support or too generic arch shape, then go for some custom insoles with stronger and personalized arch support (if your knees, back, hips hurt, it probably means you need personalized arch support for correcting posture). Apparently, for the custom insoles from doctors, $200 would be too much for me, so I would recommend ease in from some AFFORDABLE online custom insoles solutions with stronger supporting, around $70?: sprinsole, fitmyfoot, sooley, etc. which allow you to scan your feet via phones for customization. I have tried several of them, working great for my long-standing warehouse job so far.
[ni3ua64] (score 1, diepte 0) I had it for 4 years following a foot injury and having to stay working with the injury. I noticed this fall it has fully went away (knocking on wood, though). I used to do a lot of stretches, but for me, i was significantly overweight and the only thing that really helped was losing the weight. Currently 150 and used to be 250ish
[ni68h4k] (score 1, diepte 0) It was for me 🤷‍♀️
[nicfrbd] (score 1, diepte 0) Mine is currently not bothersome but I swear it just randomly went away one day and I was like WAIT WHAT DID I DO?!? Cause I’ll eventually need to know again right
[njszvv4] (score 1, diepte 0) I was lucky. I went to the good feet store and got rigid orthotics which had an overlay insert that was a cushiony pad they sell to go over their very rigid orthotics that you must break in or you bruise your foot. Don’t ask how I know this. Just follow their directions for use if you get them. I think within 2 months my plantar fasciitis was cured. I should also mention that at that point I only wore SAS shoes (San Antonio Shoe Store brand) available usually via online or wherever they sell good supportive shoes. Their soles are not mushy but they are cushy and had helped my feet tremendously.

=== THREAD 1o39yw8 ===
SUBREDDIT: r/bunions
DATUM: 2025-10-10  SCORE: 21  REACTIES: 38
TITEL: Im scared to get bunion surgery
POST (source_id=post):
Some background: I have a pretty severe bunion on my left foot. Its genetic and I've had it since I was a child. I am now 27 and its not that painful unless im walking or doing a lot of running (it burns) or lunges that strain the joint. Though I am now noticing pain in my left knee and my shoes feel cramped. 

This year I tried getting wider shoes because the brand I usually go with (Ecco) is a bit narrow on my bunion foot but perfect for my low arches and overall pain. When I switched to wider shoes I was happy because they were spacious, however, they caused plantar facsitis in my other foot which was 10 times more painful. So I switched back.

Due to thia I went back for a consultation with the surgeon (its my 3rd over 6 years.) When I was under 25 he refused to do the surgery cauee I was "too young" so I waited. The second time he noticed I have hypermobility in my arches and joints so said the surgery will be more complicated, needing to remove the bunion and also fuse a part of my foot to prevent relapse, but the outcome can be unpredictable so I was unsure. I went back again this time dead set on going forward with it but then he said there is a 1 in 4 chance the outcome will be worse than my current situation.

To me that doesnt sound promising, I dont experience a lot of bunion pain but it is causing issues in other parts of my body and finding shoes that dont hurt my baby toe and bunion, while also not being too wide for my other foot, is really difficult. Like, I want boots but they are all so narrow and it sucks and when its too wide it hurts my good foot. . .

I am in scotland so its all nhs and I dont even know how to get a second opinion because im in the highlands so its pretty isolated here. I am scared but I think its soemthing I may need ot get done.....

Is there anyone else that has any advice...

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[nitrb7c] (score 23, diepte 0) ur doctor sounds idiotic. with a bunion like that ur clearly not too young. not correcting it means having an incorrect gait which caused all sorts of problems down the line
[niu6rf8] (score 11, diepte 0) Your pics are so interesting to me. It’s neat your right foot is perfect. I wish I had one perfect foot lol
[niu2eg8] (score 8, diepte 2) This is insane thinking from a doctor - mine would recommend the surgery ASAP and young because the recovery is easier. I’m sorry for you! I finally got the surgery (I’m 30) and am 9 weeks in and don’t regret it for a bit. I only wish I’d done it sooner.

Good luck on your journey with whatever you do.
[niv7nbz] (score 7, diepte 0) I’d be scared NOT to.  Find a different surgeon. Bilateral lapiplasty literally changed my life at 40,  I curse not doing it 30 years prior.
[niuok2y] (score 6, diepte 4) Hypermobile (EDS) and flat feet here. I had the traditional bunion surgery when I was about 10 years older than you are now (lapidus was not available then) and I failed miserably. Bunion returned to worse than before (luckily very little pain) and the shorter big toe (from the surgery) made my second toe hit the insides of my shoes and deformed my toenail. Please go see a surgeon who operates regularly on hypermobile feet and can use the extra hardware needed to keep things in place. Lapidus may be a better option. Best of luck.
[niv3jg5] (score 6, diepte 0) You need to get that fixed y’all. It’s worse because your gait is way out of balance. If both feet were like this it would be better but no, please have it taken care of STAT.
[niv0tys] (score 5, diepte 0) I would really try to get a second opinion, even if you need to travel or pay for it. Also, try and get some more details on that doom scenario. What procedure is he suggesting? And how specifically would things get worse? 

I was in a similar situation (although my “good” foot looks a lot worse than yours), decided to get the surgery because the bunion was impacting my life and restricting activities. Had surgery a week ago, MTP fusion - so far so good, no pain. There are always risks with surgery, but the outcomes are actually pretty good for this one.
[niu08ij] (score 4, diepte 1 OP) Yeah, my mum used to work with him and said he was weird about doing the surgery on people in their early 20s because they dont tend to follow recovery, causing long-term damage. It's annoying, tho cause I've had it since either was I was a child like 2/3 so my foot has adapted to being that way pretty well without pain but as I get older I think im beginning to feel how my body is compensating.
[niwp421] (score 4, diepte 1 OP) Thank you. It is neat but also means shoes are more difficult to get. Cause going too wide causes pains on my good foot. Its more difficult to have balance.
[niu3353] (score 3, diepte 3 OP) Thanks for your insight. I think it's just the 1 in 4 chance of it being worse, which has scared me. Due to hypermobility in my toes, arches, and ankles, I think it makes the recovery a little more unpredictable? Cause im at risk of being flat footed as well.

To be honest its finding shoes that fit and exercising that its affecting the most and I am really scared that following the surgery I will be worse off than now and won't be able to active at all. In addition, its on the nhs, so I will be put on a waiting list for god knows however many years. He did say he wouldn't remove me from the list cause I said I would like to think on it. Last time I went in qas 2021.
[niu5obb] (score 3, diepte 4) I’m also hyper mobile - I’ve never had my surgeon say not to do it because of this. There is a percent chance the joint doesn’t fuse I think if they recommend a lapidus because of the hyper mobility but he seemed very confident that wouldn’t happen. But it’s your body! Obviously do what makes you feel most confident. I agree choosing the right shoes is MAJOR. So hard to find anything some days - I love new balance. If you get the men’s extra extra wide they fit me great. Just stumbled upon them and wish I’d had them forever
[niu5sos] (score 3, diepte 5) I’m major active and getting back to it now that I’m 9 weeks! But I’m also in NYC with the best doctors around.
[niv7om0] (score 3, diepte 1) I do too
[niwtqzg] (score 3, diepte 0) I hear you, and I think most of us here can relate to the anxiety to go through with this surgery. I also put it off for years, but got to a point where it was time in life to take recovery time. Kids in their teens and a flexible job. I think I was not totally prepared that it does take the time it does to heal. My surgery was four weeks ago and I am still on crutches, sitting a lot with my foot elevated in our couch. So I think it is wise to mentaly prepare, have some good books, tv series, knitting etc. lined up. It has been rough, but manageble, and I am glad to have pulled the trigger. Foot look better and better for each week but I understand now that it takes time! I support that you research to find a good foot surgeon. I am also in a country with nhs, waited around 6 months. Then I was mentally ready.
[nizyq39] (score 3, diepte 0) For crying out loud! You are not too young for surgery. That’s just ridiculous! My feet, both of them were worse than your left. My right foot was the worst. My big toe was laying across my other toes. No shoe or wide toe box sneakers not even Hokas felt comfortable. I’m in my late 50’s. I waited to do the surgery because it never felt like the right time. Finally my husband said ‘let’s just do this.’ I’m so glad I preceded. I had 5 surgeries total. Two years of walkers and a knee scooter. I’m spasticity on crutches. I am so happy with the outcome. Yes! The two years of not working out or wearing shoes that felt and looked good but I didn’t care! I was on the way to perfect feet! I could go in to detail but I won’t want to scare you out of surgery. It is the best thing I’ve ever done. I truly urge you to do the surgery. Rothman did mine…. We are in the USA. I wish you luck! Please don’t wait too long, your foot will only get worse. Stay strong and remember the pain and inconvenience is temporary. 😊✨🙏
[niutao4] (score 2, diepte 0) An xray will be very interesting for comparison between the two feet
[niuxe1c] (score 2, diepte 0) Don't be scared I hold off the surgery I had done last month about 17 years on my left foot/ankle but It was outpatient subtalar joint fusion of my left ankle,my surgeon is my foot doctor,im limited weight barring intill the 30th , I use a recliner,and a knee scooter to mobile
[niv5aj9] (score 2, diepte 0) Don’t be scared. Go see an orthopedist and get 2 to 3 different opinions. Ask to see before and after pics of the patients’ feet. An Xray will give you the angle of your left bunion and determine the severity. From there, your orthopedist should be able to discuss the different procedures that will be best for your foot. I had surgery 3 weeks ago and am very happy with that decision
[nix1jc7] (score 2, diepte 1) How so? Can you explain how it changed your life please?
[niv8at0] (score 2, diepte 0) I’m 20 years old and had my bunion surgery back in April. I had my left foot corrected. I’m going back in February to get the right food fixed.
[nivcync] (score 2, diepte 0) A second opinion is fine but what the doctor is saying sounds reasonable. If you have surgery, there is a chance that you’ll be worse off for it. 
You have a big decision to make.
[nive0li] (score 2, diepte 0) I got lapiplasty done on my right foot 18 months ago and on my left foot 6 months ago.   
The right foot was overcorrected.   
The left foot under corrected.   
  
I'm learning to ignore the imperfection and walking is getting less annoying. The over correction took MUCH  longer to heal than the under correction and still has troubling stiffness that may lead to arthritis surgery in the future (which fortunately has a very high success rate).

Your doctor sounds honest. Maybe he's had bad recovery from HIS surgeries. So yes try to find a doctor that is great at it.

My doctor (Utah in the USA) says he is getting a machine by the end of this year that will guarantee a straight correction every time. With mine he used a low tech tool to figure the size of the bone wedge he took out....haha or maybe he just eyeballed it... but the new machine means better tech is on the horizon for you!

Google says, "the VIRTUGUIDE™ System was recently launched to improve the accuracy and reproducibility of Lapiplasty and other Lapidus bunion procedures. By automating surgical planning with AI, the system helps surgeons more precisely correct the bunion's 3D deformity..."
[niwqcnv] (score 2, diepte 0) Hi! I had a bunionectomy at 26 yo. I am now nearly 36 and the bunion is certainly back. I believe the success rate is ~30%. I recommend the surgery if you are in daily severe pain; which I was. Currently I have loss of mobility in the foot I had surgery on, however the pain is subdued. The surgery itself was extremely painful to recover from once the nerve block wore off. Open to questions! Wish you luck.
[niz9f6h] (score 2, diepte 0) I had bunion surgery, and it transferred the pain to the bottom of my foot instead.  It's intermittent and better than the excruciating bunion pain, but just know there are risks and the recovery took a year.
[nizzwdj] (score 2, diepte 1 OP) Thanks for this. I think it's just cause my bunion has always been like this and unchanging, but the pain in my knee is the main issue, and I think it is because im compensating. I dont get much bunion pain unless im active. The UK is really hard for shopping around for surgeons. The surgeon I have seen does specialise in foot and ankle and has been doing it for a long time. I just dont want to get it done and be worse off...
[nj00jbb] (score 2, diepte 2) Please don’t worry. Find a reputable surgeon. they are out there. Even if it takes a few weeks or longer, find the best surgeon you can. Do the research. You’ve got this!!! 🥰
[nj2babr] (score 2, diepte 0) I may be able to help with the shoe part if you want. I’d start by investing in a spot stretcher (maybe go to a cobbler/ shoe repair place first to make sure you like the results before investing in one) and learning how to tie the runner’s lock lace on your right foot so the size bothers you less. Adding a spacer and/or a tongue pad to the shoe would also help, whatever feels best to you. 

I’m in the US but I’ve been doing comfort and orthopedic shoes for about 15 years now, so if you want help finding shoes feel free to message me.
[orxl6m6] (score 2, diepte 1 OP) Im getting the surgery today. Wish me luck ✌️
[nj482wc] (score 1, diepte 4) I had a Chevron that didn't work and bunion was back before 3 months. Went to another surgeon, said I was hyper mobile  and got a lapidus. I think lapidus is what they recommend for hyper mobility. I think at the same time it's supposed to correct the arch a bit (although not sure) While recovery has not been easy,  my foot is now unbelievably straight and I'm mostly fine now. Physio after is super important.
In any case, I would check out another surgeon.
[njeiuko] (score 1, diepte 2) Do you know why only one foot has a bunion ? And not even a “soft one”
[njevz8v] (score 1, diepte 3 OP) Nope
[njhdqmc] (score 1, diepte 2) Your feet look like mine.  Shoes are a challenge!
[o9teez9] (score 1, diepte 1 OP) So my left foot has the genetic drformaty and my right foot doesn't.
[nivfjy2] (score 1, diepte 0) I saw a doctor in NY, dr neal blitz. I am in California but i had so much faith in him, i flew to NYC for the surgery. Apparently a lot of patients fly in from all over the world to see him. My recovery is going well. I dont know if he could have a tele-health appointment w you using ur xrays but perhaps it’s worth a shot. Mine was really big and now it’s gone. You definitely need to get another doctor’s opinion. Again I’m recovering really well and i put this surgery off for over 20 years bc i was scared. Wishing u the best of luck!
[nivpn6y] (score 1, diepte 0) Highly recommend surgery.  My advice is to get a foot surgeon.  DPM.  Based on your history with this doctor, I would stop dealing with him/her immediately.  Please make sure you do your research & good luck!!🍀
[nivr4gy] (score 1, diepte 0) Do you know what type of surgery you’d be having?
[niwq6zb] (score 1, diepte 1 OP) I've had the x-ray and surgeon suggested a Its lapidus with soft tissue osteotomy ( spelling or words might be wrong)
[njhonok] (score 1, diepte 1) Did you have it with pins or just a splint please? thank you
[niy93cd] (score 1, diepte 0) Had a regular bunion repair in left foot in 2002. Bunion returned only slightly over the years. Had lapiplasty on right foot in 2020 and I now cannot balance on just that foot. It left what feels like bone on the bottom of my foot and a hump on the top of the foot where the appliance is. It hurts to walk barefoot on the right foot. Recovery time for both was 6 weeks although some surgeons will try to sell you on lapiplasty. Look up problems with that procedure. Good luck. I hope you can find another surgeon too who specializes in your particular issues. :)
[niyweau] (score 1, diepte 1 OP) The surgeon I've seen suggested lapidus procedure with soft tissue osteotomy (spelling?)
[nizcfus] (score 1, diepte 0) Echoing others to get a second opinion and see an orthopedic doctor who specializes in feet and ankles. I’m unfamiliar with NHS but if you can find such a doc, please do so. I had hyper mobility and had lapidus two years ago. So mad I put it off.
[nj00b0a] (score 1, diepte 1 OP) I have looked online to see if I can find private surgeons for a second opinion, but none of them really specialise in foot and ankle, whereas the surgeon I have seen does specialise in it. He has a very good track record, I wonder if he is jsut cynical. He is happy to do a lapidus procedure with a soft tissue osteotomy, but 1 in 4 chance of being worse doesn't sound promising to me.
[nj27gii] (score 1, diepte 0) Have you seen a competent physio who can make orthotics?
If your foot is not painful, but you are struggling with gait compensation and footwear, this is the obvious conservative first step.
For sure, pursue a second opinion on surgery, but in the meantime you have absolutely nothing to lose by getting physio, as they literally specialise in fixing gait and function.
People really focus on ‘fixing the joint’ and forget that half the joint is muscle and tendon!
[nj2me07] (score 1, diepte 1 OP) I have seen podiatrists and physio, and they have given me exercises for my fallen arches. I have insoles too. My gait is not too bad tho but I do have a postural imbalance because im hypermobile anyway. The main issue is just walking at the moment hurts my knee, and my baby toe gets squished, and if I size up to wider shoes, my other foot is in pain.
[nj2mr5g] (score 1, diepte 1 OP) I tend to go for shies with a softer outside so my foot can push it. It's less the bunion that's sore and more my baby toe getting crushed. My bunion gets sore, but it's minimal. If I run 5k or something 3 times a week, it burns, and that's annoying.

I will look into spacers because with my right foot, when I size up it was hurting the bottom of my foot, the arch, and also my heal would click too. I went 2 weeks not being able to weight bare on it without shoes because It felt like the tendon would snap. I even felt it in bed. So I do worry.
[nj4fpue] (score 1, diepte 2) If you meant your heel would *slip*, definitely try the runner’s heel lock lace, it’s a miracle fix I swear. And you can use the spot stretcher for your baby toe instead of the bunion, though I would actually recommend doing both as giving the bunion some more room will squish the baby toe less.

You can also skip the first eyelet next to the bunion or the baby toe (try both ways and see which feels better) to give them some more wiggle room.

https://youtu.be/NCw7SmFZqs4?si=qRl5YrswSpKqA1v2

If you want you could also look into custom orthotics with a Morton’s or a reverse Morton’s extension, that may help the burning while running.
[njewbd1] (score 1, diepte 3 OP) My heel doesn't slip, wider shoes fit fine its just I think its too wide for my good foot so was aggravating the arch and causing plantar fascitis. Narrower shoes dont cause this.
[njvifpp] (score 1, diepte 4) Ok sorry, I thought maybe you had a typo.  No idea what you mean by your heel clicking then.
[nj5hy0u] (score 1, diepte 0) My friend got this surgery at 19yo? Wth Hallux this bad makes your quality of life much worse compared to surgery
[njew5sz] (score 1, diepte 1 OP) I think cause its been with me since I was a toddler it hasn't really impacted me until recently.
[nj66sbr] (score 1, diepte 0) I have a very similar situation to you.  I  have been using bunion socks which make walking easier,  and l am buying larger wide comfortable shoes. I have tried silicone spacers, but they irritate my toes by the end of the day.
[nj71hct] (score 1, diepte 0) Don't be scared, I got one foot and cant wait for the other
[nj79m0f] (score 1, diepte 0) Can you get a second and maybe third opinion?  Now that I’m older, I don’t hesitate to ask for other ideas.  When I was younger, I was more reluctant.
[nj79yso] (score 1, diepte 1) I also want to add that you should listen to your gut. There’s some reason you have hesitation about working with this doctor.  I have had foot surgery twice and recovery is really a thing.  You want to know that you have the best chance you can get of everything working.
[njewgo2] (score 1, diepte 1 OP) Its a bit more difficult in the uk. The guy I've seen is known for specialising in foot and ankle surgery abd many private orthopaedic surgeobs near me do not.
[njeizk8] (score 1, diepte 0) Get a second opinion
(11 reacties met lagere score weggelaten)

=== THREAD 1xbrh3c ===
SUBREDDIT: r/walmart
DATUM: 2026-10-21  SCORE: 33  REACTIES: 38
TITEL: Insoles, plz!
POST (source_id=post):
I’ve been averaging 8-10 miles a day lately, just at work. My shoes are all feeling it- I got the dr Scholls inserts, and they’re good for about 2 months tops. I like my shoes and would love to find an insole that lasts a bit longer! I only thought about it, and suddenly I’m seeing ads for all sorts of things on the FB. Stepprs, Superfeet, snibbs shoes..  no real way to tell if the online ads are legit. Please share what works for you.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[19rg3vwguzqv6] (score 14, diepte 1) My couch is pretty picky when it comes to shoes.
[19rg6ut6g4clf] (score 14, diepte 0) Wearing different shoes everyday helps, for some reason. Like have 3-4 work shoes & just rotate them.
[19rfxkowraawy] (score 10, diepte 0) Hoka shoes are really good for me. Recommend them to my couch who is older and he loved them
[19rg3east1fb7] (score 10, diepte 0) Anti fatigue Red Wing Shoes Inserts. They have a woman’s and men’s insert. These are the only orthotic inserts that helped me through my workday. You can buy them online or in store. A little pricey but worth it and last for months.
[19rg4qcxng3ic] (score 9, diepte 1) Red Wing inserts are usually just branded superfeet inserts. You can save 10 maybe 15 bucks buying them right from superfeet
[19rg3wialswjn] (score 6, diepte 0) Always invest in the things that go between you and the ground. Bed, shoes and tires.

I've been wearing the Keen Kenton Composite toes work shoes with the upgraded K20 footed for years now with zero regrets. They go in sale regularly on Amazon

If you can afford to buy a $3 redbull everyday you can afford to set aside each paycheck to get to a good pair of shoes.
[19rfygolc6ria] (score 5, diepte 1 OP) Every payday? Wowzer I don’t think I could keep up with that.
[19rgl673eymkg] (score 5, diepte 0) I have two pairs of brooks. I alternate them every other day. Shoes can take time for the foam to recover. I used to have a lot of problems with my feet, legs and back. Ever since doing this I have no issues. Its expensive but its worth it.
[19rfyj9i2h5mq] (score 4, diepte 1 OP) I might have to bite the bullet and start saving up. How are their sizing? There’s not much I hate worse than ordering shoes and clothes online. It gives me anxiety, lol
[19rfyqr7a1wht] (score 4, diepte 2) Do you have a old style shoe store by you? They will measure your feet for you.

I feel like they run a tad bit tight, but it does depend on the style. Plus I have 7.5 double wide feet with a high arch so my feet are already annoying.
[19rfztxcqgszn] (score 4, diepte 2) If there are Fleet Feet stores nearby, or around your area, they will do a scan of your feet. Mainly for athletic shoes but you might be leaning into this direction anyway.
[19rfyanziextv] (score 4, diepte 0) I can't find formed insoles that work without impacting my knees and back. I just use the air pillow inserts for 2 bucks and get a new set every payday.
[19rfzgk7zamrl] (score 4, diepte 2) Air pillow insoles are 2 or 3 dollars.
[19rgespgsur43] (score 4, diepte 0) I have exclusively used Brooks shoes for like 7 years now. And many of my peers do, too.

Yes, they're kinda pricey. You spend nearly ⅓ of your time on your feet. It's worth it when you consider how much time you put into your feet.
[19rfz5sqwkeyq] (score 3, diepte 0) Look into some skating insoles. I never used any but I thought about it at one point. Can’t remember any brand names but Aaron “Jaws” Homoki (a pro skater) sponsored by one or created the brand.
[19rfzp97qrmis] (score 3, diepte 1 OP) Huh.. I just did a quick search and am intrigued! “The standard signature series built with the DGS Vulc system, offering a wider toe box and massive arch support designed specifically to handle high-impact landings”  
20k +steps a day on those floors, and often having to go catch up with pushing carts is rough on this 52yr old body!
[19rfzue54ecw0] (score 3, diepte 2) I’ve never tried any, but if it’s good for the skaters, it’s gotta be good for us.
[19rfzp0jmpd4w] (score 3, diepte 0) These are cheap but comfortable. Buy a few for the price of 1 of brand-name

https://preview.redd.it/3321eeuusuwh1.png?width=1080&format=png&auto=webp&s=77b24ff554f5004526e19bd5cbea1a8f38ee232e
[19rg2lkr3hqro] (score 3, diepte 0) PowerStep! I have a really high arch and working OGP I developed plantar fasciitis, but replacing the shitty thin insole of any shoe with a powerstep pro insole works wonders for me. They are pricier than dr scholls, but they last about a year before needing replaced!

Edit to add: They sell these at the podiatrist I went to, and they are supposed to be the best option short of $300 custom orthotics. Cheaper if you can catch a sale on the PowerStep website!
[19rg7sdxxhpkx] (score 3, diepte 2) Oh heck yeah. Gonna check that out.
[19rg4mg16n1dw] (score 3, diepte 0) I was wearing supras as a cart pusher for a month and my feet was aching ! Then i bought me some composite DC shoes
[19rg5wkd176bm] (score 3, diepte 0) I use Dr. Scholl's plantar fasciitis inserts.  I replace them around every three months. The work really good for my feet and wear Sketchers shoes. It is a necessary expense unfortunately.
[19rg7is8kmzet] (score 3, diepte 0) As a general rule of thumb, I never trust any facebook ads. Too many scams and also counterfeit items.

For the insoles, I am cheap and I just buy the purple "airplus womens memory foam work insoles" from my walmart in the pharmacy area
[19rg8zufzs6v5] (score 3, diepte 0) What type of shoes do you normally wear? Do you have flat feet or any other foot issues? If you have one nearby, it’s worth going to a running/athletic shoe store and have them measure and test and suggest shoes. You don’t have to purchase from them.
[19rg98y14wcsg] (score 3, diepte 0) I started using Hoka Bondi 9 shoes with Superfeet insoles. After a slight adjustment period I've had pretty much zero foot pain!
[19rgs4ha7n3k2] (score 3, diepte 0) I’d suggest visiting a specialty running shoe store and getting your feet tested and getting suggested or even custom insoles made. Combine with shoes like ASICS or Hokas
[19rfx5y40smgy] (score 2, diepte 0) Ooo id love to know some good insole brands too I work cap 2 and I got a pair of sketchers steel toe work tennis shoes and they're pretty great all around except for looking good, they come with pretty thick insoles but after about a year of wearing them I wore the insoles down
[19rg23qmu5l8g] (score 2, diepte 0) Buy the gel ones. Once I tried them I never went back.
[19rg2n5a39ryd] (score 2, diepte 0) I love brooks but they cost a lot. You need arch support insoles too. Helps a good a lot.
[19rg3fydi3x6t] (score 2, diepte 1) If you have a store nearby, they will do a full 3-D image scan of your foot while standing still and walking. They are very in-depth and you do not need to buy their work boots to get the inserts!
[19rg4v8npaoqp] (score 2, diepte 0) My wife uses aetrex insoles paired with Hoka shoes. She tried dr sholls. Superfeet. And a few other brands. The aetrex works best for her, she's a teacher and gets about the same mileage a day as you. Fleet feet, tradehome shoes and some other stores have a machine to tell you what type to get. Another thing that helps tremendously is to get two pairs of shoes and insoles. Swap them daily, while it's not being worn the other shoe decompresses. They will feel better longer.
[19rg6rg6qoedc] (score 2, diepte 0) I just wear vivobarefoot no insoles lol. Hurt for a month a few years ago then never had foot issues after that.
[19rgaqoqep2v6] (score 2, diepte 0) BIg fan of superfeet. I usually buy a pair of shoes every year or so and at the 6 months mark replace the insoles with superfeet.
[19rgw0l8qx1oh] (score 2, diepte 0) REMIND insoles.
[19rgp564g5pkx] (score 1, diepte 0) Just don’t buy the best sneakers, also buy yourself a few pairs of compression socks.
[19rih8418666d] (score 1, diepte 0) Yea…. Yo my feet are absolutely destroyed …. With mind numbingly painful blisters / calluses.  by the end of my shift I’m literally limping like a 90 year old … I’m a young athletic male btw ….
[19rjyilk2n2ys] (score 1, diepte 0) Superfeet.   The price sucks but yeah no insoles in Walmart will help you.  I also had to buy Hoksa as well. I hate it. They really hurt the pocket but my feet needed it.  I use them with those insoles, the insoles with  hokas are great too but walking as much as I do,  it doesn’t take long to wear those down as well.  Next survey , ask for a shoe allowance for our crying pockets 😭😭
[19rfz1ajsx8e8] (score 0, diepte 1) This man is spitting!! Yes!!

=== THREAD 1xihrrs ===
SUBREDDIT: r/AmazonFC
DATUM: 2026-10-29  SCORE: 2  REACTIES: 38
TITEL: Do I have to wear the zappos shoes?
POST (source_id=post):
I understand I have to wear a composite toe. I ordered the timberlands but I'm worried they are going to be way too heavy. I used to being on me feet long hours but in crocs which way nothing. I just ordered a pair of heydudes with composite toe that are slip resistant. Is this something they enforce?

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[19rtx50gslbgl] (score 17, diepte 0) One day I came home before I realized I had worn my regular sneakers. Obviously people are too busy to be checking everybody's shoes everyday. But I wouldn't test it.
[19rtzsou7o403] (score 11, diepte 3) When did I say you don’t need composite you clearly don’t read I said just composite which is any kind as long it’s composite
[19rtys43bbigz] (score 11, diepte 0) You can send back the timberland and order a lighter pair.
[19rtzw8nw4405] (score 8, diepte 0) It depends on the site but they generally don't enforce it *until you are injured*.

If you have a foot injury and it is found you weren't wearing Amazon approved safety shoes, there will be problems, up and including termination. 

I heard a case where Amazon didn't pay out medical care because someone wasn't wearing official shoes, so it wasn't officially their problem.
[19rtvk8911ydg] (score 7, diepte 0) Dont have to be, just composite shoes
[19ru0j6r6z8sk] (score 4, diepte 2) WHS L5 here. You're good with the Hey Dude shoes is the label inside the shoe shows the ASTM rating.

Keep the Timbs as a back up or exchange them for another pair if you're worried they'll be too heavy even as a back up pair.
[19ru0i1ggwvuq] (score 4, diepte 1) Zappos hassome comp toe timberlands that almost look like running shoes that saved my legs/feet, the zappos sketchers boots i got first were killing me.
[19rv6ad7jj0ox] (score 4, diepte 1) Amazon does not pay for accidents if you are not following saftey guidlines during said accident. I actually had an incident where me and another coworker got lightly injured by a cherry pickers tote..

I was covered, even got paid time off. The cherry picker was fired and the co worker wasnt wearing safety shoes and *also* was terminated.

I wouldnt risk it.
[19rtzn9jyg1fl] (score 3, diepte 2) Doesnt hurt to have a back up pair.
[19ru0alytlphg] (score 3, diepte 2) These should be fine.
[19ru3tv1vqmv8] (score 3, diepte 2) Tbf you shouldn’t be working outside, but if you walk to work/take the bus the timbs are a good move
[19rtya8g6pnib] (score 2, diepte 1 OP) These are the ones I bought. So I should keep the tims in the car just incase?

https://i.redd.it/yghov9o7neyh1.png
[19rtynief1f0l] (score 2, diepte 2) I have these and I never had anyone say anything to me, even the OMR at my site has them.
[19rwja2443mma] (score 2, diepte 4 OP) I got the wide as well I had to switch to the other laces so I can tie them bc they are big lol. I ordered a half size up.
[19rtz0wc4s7k2] (score 2, diepte 0) Composite toe that meets the ASTM standard (they presumably all would unless you went off brand - any should have that in description and stamped on shoe if they meet it)
[19rtzhh2iacsl] (score 2, diepte 0) Yes
[19rtziljatikg] (score 2, diepte 0) timberlands suck now.   i heard good things about the heydudes.  just be composite and slip resistant.   i like keen shoes and i go wide
[19ru0qvppfltt] (score 2, diepte 0) Go to red wing shoes
[19ru10q5j9550] (score 2, diepte 0) Do not work without safety shoes; the amount of time those shoes save my feet is uncountable.
[19ru3awnbctvm] (score 2, diepte 0) I swear by the Timberland pros but I get the lighter lower cost ones that look like sneakers. I literally kick tires out in the yard all day and climbing up and down the switcher steps. They are very lightweight.
[19rv954fpeon4] (score 2, diepte 0) https://i.redd.it/6xsvygnosjyh1.png

I've heard there are random checks by Safety. They say "knock" and you knock your toes.

I bought my shoes outside of that recommended section in  Zappos at Work. 

So maybe you find a CT shoe that is over the credit, it still works. I wear these because I need the wider outer sole for stabilization of my ankles and knees despite them being slightly more heavier. $110 plus 10% off Amazon discount makes for a nice pair of shoes for the year.
[19rtuyfhqgaww] (score 1, diepte 0) Welcome to AmazonFC, please be sure to read our submission guidelines and remain respectful of your fellow users. If this post isn't up to par with our submission guidelines, please make use of the report feature. Once it crosses a certain threshold the post will automatically be removed for moderator review. See [Amazon Resources Mega thread](https://www.reddit.com/r/AmazonFC/comments/umjgzv/amazon_resources_megathread/) here. We have a [Discord](https://discord.com/invite/t7jARCs) for those wanting to socialize on a different level with the community. Please enjoy your stay!


*I am a bot, and this action was performed automatically. Please [contact the moderators of this subreddit](/message/compose/?to=/r/AmazonFC) if you have any questions or concerns.*
[19rv9f5wyocw2] (score 1, diepte 3) This\^\^ I ordered another pair of my shoes, but in Wide, so I can change out at lunchtime if my feet need a break from swelling.
[19rtzjxu4vxvn] (score 1, diepte 1 OP) I got those bc I'm in Cleveland and the winters are rough. But I probably will end up sending them back
[19ru4z9qrske9] (score 1, diepte 3 OP) I'm from South Carolina so like the winters here are really cold to me 😂. This is going to be my third winter. I just know in previous jobs I liked wearing my boots all day when it was super cold so that's what I was thinking. Wasn't sure how heated the warehouse will be.
[19rwuknqpyddv] (score 1, diepte 4) I try to dress for summer inside the 2 FCs I've worked in.
[19ru5pgpc4vnp] (score 1, diepte 0) All the sites I’ve worked at just care if they are composite toe and safety never really checks anything besides that.
[19ru7sww32o1w] (score 1, diepte 0) The short answer is no, the safety certification is all that matters and whether your site uses metal detectors. The Hey Dude Wally Work Composite safety shoes meet ASTM 2413-24, which is the safety standard set by the federal government not Amazon. A lot of people don't understand that. 
Lol, just because shoes are aren't sold by amazon doesn't mean they don't meet the guidelines.
[19rty7zsozk8y] (score 0, diepte 1 OP) Thanks 🙏
[19rw5jhyxb5fm] (score 0, diepte 4) I see your comment is edited.
[19ru5j0izwapu] (score 0, diepte 0) Talk to satety: I wore steel toes before I started cause I liked them and comp toes weigh like nothing compared I am wearing an old pair of Amazon shoes right now (3rd job with them lol) 

At the time I talked to safety they didn't care more then "barrier on toes" one was wearing "indestructible" branded shoes (the very brand that on my feet at a pizza place only lasted me 3 months!) but site safety are the final word here
[19ru7mkybdtfo] (score 0, diepte 1) Wrong
[19ruc6k1n681v] (score 0, diepte 2) Then correct me? 

If it's not on the approved list, its banned. Heydude had a specific shoe banned 3 years ago, because they were Cut proof, not crushproof.  Someone at my building left their toes under a pallet.
[19ru5zi9dahqd] (score 0, diepte 0) Yalls site still uses zappos? Where i work we can order from amazon with our credits.
[19rtx059uprgl] (score -1, diepte 0) ![gif](giphy|10Jpr9KSaXLchW)
[19rtxgwq8vqrn] (score -1, diepte 0) They do enforce it and will send one if don’t have the safety shoes that are approved.
[19rv9jrzcnpkz] (score -1, diepte 0) The New Balance Work & Safety Elite Lites are pretty light and available from Zappos
[19ru5j4sjelvo] (score -2, diepte 0) The heydude composites are the wrong kind of safety shoe, and are actually on an Amazon banned list. 

The reason to get the ones from zappos is they're approved, and guaranteed to keep your foot from getting crushed.  If the shoes you got don't work for you, talk to safety. They can help you by either setting up the return, or just resetting your zappos credit.  

Personally, I hate the timberlands. Theyre hiking boots that Timberland threw a composite toe into.  If you're going to wear a composite boot, get them from a workboot manufacturer like Caterpillar. Otherwise, get Rebok Work, or Newbalance from zappos. They're shoes, not boots and weigh much less, but have the proper composite toes in them.  

Edit: Ive had my foot run over by a forklift, and my toes survived, so I'm a proponent of wearing the right shoes to work...
[19rtzpts8h7ph] (score -15, diepte 2) That guy is wrong. You do need composite because 1. You'll go off in the metal detector when you leave the building and 2. They originally banned steel toes after someone had shitty steel toes on and a pallet to the foot severed their toes.

