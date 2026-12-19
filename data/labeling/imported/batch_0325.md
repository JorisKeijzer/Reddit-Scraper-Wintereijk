# Label-batch batch_0325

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
Schrijf het resultaat naar `batch_0325.labels.json` in dezelfde map, als JSON-lijst:
`[{"post_id": "...", "label": {...ThreadLabel...}}, ...]`, één item per thread
(3 threads: cjng2r, 1n89dhz, x2iw6p).
Importeer daarna met: `python -m vocscraper import-labels`

=== THREAD cjng2r ===
SUBREDDIT: r/gout
DATUM: 2019-07-30  SCORE: 12  REACTIES: 38
TITEL: New gout sufferer, I want to amputate my foot
POST (source_id=post):
I am 26 years old, overweight and in a very physical job. Since December 2018 I thought my left foot had plantar fasciitis (I get tight tendon type pain on my inner foot/arch and pain in my heel that feels like a bruise).

The past 4-5 days all of a sudden my left ankle is swollen like a balloon and I can't weight bare or move my foot in any range of movement without excruitiating pain. I don't recall twisting the ankle or injuring it.
I did RICE, I have an ankle strap on and tubigrip.

Pain would settle a little with strap on but now it's day 5 and I've had a miserable nights sleep in agony and can't weight bare at all.
Doctor tested for uric acid and CRP in my blood, and he thinks its gout. My dad also has gout. He said my uric acid is low but that could be because in a flare up all the uric acid will be in my foot. 
I had a stress fracture in 2015 in the same foot so we did an x-ray looking for osteoarthritis. 

At first I was on celecoxib now I'm on 50mg prednisone for 3 days, and I've take  some Panadeine forte too but it's not helping. I'm laying in bed with my ankle on a bag of frozen peas and crying.

Any advice on what to do during this acute flare up? Is there any way my ankle is broken?

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[evke844] (score 6, diepte 0) Those corticosteroids should knock that pain down pretty quickly. The ankle is bad because any slight movement causes extreme pain AND, there is no way that you can put any weight on it. The toe is a different sensation altogether and will make a grown man cry. But, you can maneuver your position to hobble around a little

I thought about amputating both feet from just above the ankle, but with my luck, I'd still get extreme pseudo-pain in the non-existing joints.

You're doing the right things, but it just takes time. But as said earlier, those steroids should ease that down quickly.

It sucks. I'm in the middle of an ankle attack right now. 

Good luck
[evfiu2k] (score 4, diepte 0) Just wait until its in your big toe. Then youll really wanna cut somethin off.
[evelph7] (score 3, diepte 0) One of the first things people are going to tell you is this: "Drink tons of water"

But also try to keep off of it and keep it elevated to help blood flow. Also acute attack use cold for the pain, and for chronic heat is advised to promote blood flow.

If you're ankle is broken, it would show up in an x-ray.

If your doctor really thought it was gout, I would think you would be looking at maybe having to go on Alluprinol at first. If you are like me and have adverse reaction to that they will most likely then move you onto Uloric.

&#x200B;

Lastly, Colchicine might be an option if they do find it's gout when you have the onset of an acute attack. If there is tons of fluid, the way I ended up finding out I had gout and not plantar fasciitis(I had a very similar start to my gout as it sounds like you are experiencing) they may also be able to drain the fluid off before it crystallizes and test it for uric acid to confirm if you do indeed have gout or not.

edit: i found out it wasn't plantar like every doctor thought it was when I had my first flare up in my knee and it was like a small kids basketball like you get in those little toy hoop things you put on a door. That is when they drained it and they could pretty much tell by the color, but still did the tests to confirm 100%.
[evf4804] (score 3, diepte 5) Dude, I want to emphasize: please take the walking stick with you. Hide it in the closet or something. **Thus you will at least have a choice** during your workday. And trust me, a lot of "I'm a man", "I'm strong", "I'm young" and "I'm embarrassed" will quickly evaporate as soon as the real pain comes. You need to have a choice when that time comes.

Secondly, any kind of pain is exhausting mentally. At the end of your shift you will be tired anyway, but mental exhaustion will add another dimension to that. Think of your patients - an exhausted nurse is more prone to mistakes, has worse reaction and more irritable. So, you can easily get your colleagues, patients and you into trouble just because you underestimate the effect of pain on the brain. 

Your colleagues seem like reasonable people. I don't think they will laugh at you for having either a fracture or a temporary arthritic flare up and dealing with it responsibly.
[evemq07] (score 2, diepte 0) I had to look up RICE. The second I saw 'Ice' I about shit. Now, this is contentious and other people might have other opinions but if I ice a gout attack I get very short term relief and the attack itself lasts much much longer. Like a week longer, plus a little more painful. However, if I do a hot hot water soak, hot as I can keep my foot in I'll get momentary relief then a dire surge of pain for a couple hours before it fades and the attack itself seems to be over sooner. Generally about 5 days total if I keep up the soaks. I've heard wonderings as to whether this helps the uric acid crystals melt but who knows, I'm no doctor.

>Is there any way my ankle is broken?

I know where you're coming from and used to have attacks like that. Good news though, if you work on your diet and hydrate like water is going out of style you'll still PROBABLY have attacks but as you improve they will get much shorter and less painful. In my experience anyway. You'll see that a lot, everyone's gout is ever so slightly different. Some people can eat shrimp, some can drink beer. Some doctors prescribe Allopurinol and then the sufferer can eat whatever they want, some people on allopurinol still can't have red meat. 

Right now I would stay off it as best you can, drink as much water as you can stomach, avoid all forms of aspirin like the fucking plague and do some reading on it.
[evlyiqw] (score 2, diepte 1) >However, if I do a hot hot water soak, hot as I can keep my foot in I'll get momentary relief then a dire surge of pain for a couple hours before it fades and the attack itself seems to be over sooner.

that worked like a charm, I've been using cold water for a week now and yesterday I  let extremely warm water run on my feet for a few minutes, after that  I laid down and passed out in pain, I woke up much better than the other days
[eveodex] (score 2, diepte 0) >Any advice on what to do during this acute flare up?

Colchicine, no physical activity AT ALL (only stand up to go to the toilet), anti-inflammatory drugs, lots of water. Seems like you're doing everything already. Except Colchicine - you should really try it not only as a pain relief but as a kind of diagnostic too - if it helps, then you really have a gout flare up.

>Is there any way my ankle is broken?

Well, the doctor should be the judge of that. If you don't trust your current doc, find another one - I'm not kidding because if this doc missed a fracture you'll be in all kinds of hell in the long run.

Don't go on Allo during the flare up - it is a long-term medicine and can actually make things worse at first. Allo is for managing tht kidney problem, Colchicine and anti-inflammatories are for the gout flare up itselt.

Good luck.
[evf05hz] (score 2, diepte 1 OP) Very useful info thanks. I am a floor nurse so other than today and tomorrow that I've taken off sick I need to be on my feet, no sick leave left.
I did ask about allo cause I know so many of my patients take it but didn't really know the difference between it and colchicine, thanks. Even if my x-ray is clear I will be dubious because of my past history of walking on a fracture for 2 weeks! Yeah that stuffed me up.
[evlypvm] (score 2, diepte 1) >Colchicine, no physical activity AT ALL (only stand up to go to the toilet), anti-inflammatory drugs, lots of water. Seems like you're doing everything already. Except Colchicine - you should really try it not only as a pain relief but as a kind of diagnostic too - if it helps, then you really have a gout flare up.

how long does it generally takecolchicine to work
[evfnc7m] (score 2, diepte 2) I do do stretching which helps, but not during a flare up.

You may wish to try some herbal remedies too, such as bladder and kidney herbal tea mix, and sour cherry juice.
[evfewsu] (score 2, diepte 3 OP) Jesus I can't imagine how bad a mild flare up is for you then. This was agony 😖 which makes me think it could be something other than gout for me. Time will tell.
[evfjon6] (score 2, diepte 1) I've renamed my right big toe "bye-bye" since one day I'm cutting that fucker off and just saying to it "bye-bye".
[evft5lh] (score 2, diepte 3) Friend of mine had his at least one big toe surgically immobilized because of gout.  Surgical procedure to remove the topi from what they didn't remove of the join, and then from the golf ball sized nodules on the side of his foot near the ankle.
[evfm42a] (score 2, diepte 1) Ive had it in my ankle and in my big toe. they are all bad, but my worst flareups have definitely been ankle. You can at least find a way to avoid weight on your big toe, but when its in your ankle, you have no way to escape. Absolute agony.
[evfmy7w] (score 2, diepte 2) When ive had it in my ankle. Ive found that a great deal of the pain can be avoided by staying off it. But with the toe, i can barely put on a sock or have the blanket on me without causing excruciating pain. I suppose the only reason i consider the toe worse is because its so much easier to irritate it that way. But the very first flare up i had was in the ankle. I thought it was just a sprain or something but it definitely was unbearable.
[evg2692] (score 2, diepte 1) Worst I've experience is in the arch of the foot. You cannot even limp around.
[evfjftv] (score 2, diepte 0) I've been  there.....thinking to myself "sure, I can live with one leg".  You need to get the right medicine.  I use Indocrincen (sp?) for my flair ups and it works like a champ.  Go to GNC and get Black Cherry supplements and take those all day.   Lots of water....no beer/alcohol.  No pork...eat breads and stuff like that.   

Definitely get your doctor more involved if you have to.  I know how painful it can be.  Good luck.
[evfrr1y] (score 2, diepte 0) The heel and tendon pain might actually be plantar fasciitis. There's no reason you can't have both that and gout. I'm pretty sure I have.

Plantar fasciitis tends to run in my family. I have it, and so do my mom and aunt. Gout also tends to run in my family, as my dad has it. (Lucky me, I guess.)

Anyway, once the gout situation has stabilized, if you want to work on the plantar fasciitis, the one thing that really helped me (that might be worth a try) is to stretch my calf muscle. I used a [foam roller for this](https://www.runnersworld.com/video/a20812626/foam-roller-calves/).

I believe the reason it works is that the tissue on the bottom of your foot and that wraps around your heel is all connected to your calf muscle through the achilles tendon. If your calf muscle is too tight, everything else is too tight, and the tissue on the bottom of your foot then tends to tear if you do a lot of physical activity.

Anyway good luck with both. I know how painful it can be. I wanted to cut off my leg, too, with the gout. Pain really messes with your mind.
[evg688h] (score 2, diepte 0) Cutting off your foot is a temporary measure at best.  The crystals will just accumulate somewhere else.
[evqwmbt] (score 2, diepte 1) Also currently suffering an ankle attack :(
[evkgm70] (score 2, diepte 0) Colchicine, prednisone and some crutches. 

After this attack passes get on allopurinol. Your dad has gout so I’m betting that’s what you have. It’s usually genetic.
[evf0gqu] (score 1, diepte 1 OP) Jeez that's crazy. 
I'm a little scared of drainage procedures, I've heard there is high risk of infection. Hoping I don't need to go that route. I've got a follow up appt in 2 days to check on the x-ray results and reassess meds after the short course of prednisone.
How are you feeling these days?
[evkle81] (score 1, diepte 1) I'd just like to add that Allopurinal and Uloric are serious drugs and hit the liver pretty hard. I have liver disease and kidney disease. Therefore, they are both out. 

But even people who don't suffer from liver and kidney disease need to be aware that these drugs have their own share of risks and may want to try other means before jumping on the pharmaceutical bandwagon.
[evf0bwr] (score 1, diepte 1 OP) Hey thanks. I will try the hot soak. And I'm gonna try go vegetarian, I used to be veggo and had no inflammatory issues, my bowels were better, and my immunity and energy levels too.
Only thing is my veg diet was high in carbs (rice, beans/lentils and potato) - will that affect uric acid?
[evf1ffd] (score 1, diepte 2) Damn, dude. Physical labour AND no way to stay off it? You've been dealt a very shitty hand. You need a walking stick or a crutch, a sort of special shoes which don't constrain your ankle (maybe slippers?) and a lot of meds. 

Surprisingly, you'll have to use your head a lot during a flare up - you need to plan each leg movement like Federal Budget. So, maybe pre-plan and prepare? Think of ways to make at least some aspects of your job easier today, so you won't have to think on your feet (pun intended).
[evf1ii4] (score 1, diepte 3 OP) Yeah it sucks hard. I had 8 weeks off last year with a back injury so I can't really take extended leave again I think I'd lose my job.
[evf1kmd] (score 1, diepte 4 OP) And yes I've found if I literally tread carefully and put my weight mostly on my other foot I can manage. My colleagues are generally pretty understanding and I will sit at the nurses station when I can.
I have a walking stick from the back injury I use around the house but I don't want to use it at work it's a little embarrassing I'm only young. /u/fuckgoutinparticular
[evlzygx] (score 1, diepte 2) In my case - about 2-3 hours. Pain went from 7-8\10 to 4-5\10 and stayed there until subsided completely in a couple of days.
[evex3vu] (score 1, diepte 0) Howdy, sorry about your foot. I've been there! Exact same symptoms as you, including that heel pain before hand. If it is like mine the swelling and gout will last a couple of weeks, maybe a month, followed by a few weeks of tendon and Achilles heel pains that move around each day.
Not much you can do except rest, water and meds. I just ate plain food like oats, veg, toast and chicken breast. No other drinks except water. Try to lose weight . It will pass.
[evezy9u] (score 1, diepte 1 OP) Thanks for the advice. Do you do any physio these days?
[evfamp4] (score 1, diepte 0) You're on a good dose of prednisone. For me, prednisone works best and fastest when in an acute attack. Though I'm surprised you're not on a 5 day script. If the Prednisone begins to work, I'd get a full 5 day regimen in at 50mg.

I use ibuprofen to (inneffectively) manage the pain. I haven't let an attack get as bad as yours in many years. For my less severe attacks I'm fully cleared up in 5 days on prednisone, and have great relief within 48hrs.

Good luck. Rest, water, and if you're not a man of faith, good time to start.
[evfauf7] (score 1, diepte 1 OP) I got enough supply to last me 2 weeks however he said take it for 3 days and reassess.
Yep I'm learning from everyone here that water is key.
Ha! I've almost prayed on it in desperation.
[evfau2w] (score 1, diepte 0) Yeah, my first flare up I totally thought I had broken a bone. In my sleep, which makes no sense at all, but at the time it felt plausible. Other symptoms, I actually had plantar fasciitis, thought it was gout; the another I thought plantar fasciitis was back, but instead it was gout, so it can absolutely be confusing! 

>He said my uric acid is low but that could be because in a flare up all the uric acid will be in my foot.  

I mean, that doesn't sound accurate to me. In my 7-8 years of having gout, all in my foot, I've never once had a doctor draw blood and get my UA levels anywhere but my arm.

Anyhow, prednisone has been the only med that has pushed me through a couple flare ups. Depending on the severity of the flare, it could take some time before you feel relief, but don't be afraid to keep in contact with your doctor if you're not feeling relief.
[evfb4d9] (score 1, diepte 1 OP) I don't remember exactly what he said as I'd just driven myself there whilst deliriously in pain. At first he said my levels (UA or CRP ? Were 4.. or was it 40? Don't know) were borderline: right at the edge of being considered 'high'. And that they probably weren't accurate but he still suspected gout.

It's 12 hours since I took the first pred and pain is much better yet still there, still stiff in the joint but ROM a lot better.
[evfeo2y] (score 1, diepte 2) So my doctor uses Epic's MyChart App, my UA test results show 3.5 mg/dL to be the low end of the safe zone, 8.5 mg/dL to be the high end. My UA was at 9.3 mg/dL when I was experiencing a really mild flare up. Otherwise yeah, I'd echo doctor + water + rest is your best bet to get over this.
[evfn60k] (score 1, diepte 2) I would be lying if i said i hadnt considered chopping the whole fucking thing off. Would i really miss it that much? Lol
[evfjpfr] (score 1, diepte 1 OP) I don't eat a lot of pork (ham sometimes, mostly chicken and beef) and rarely drink so that won't be hard. 
A lot of people saying cherry juice/supplements and celery. Am also interested in the benefits of turmeric. Very interesting
[evr7tbp] (score 1, diepte 2) Sorry, man.

=== THREAD 1n89dhz ===
SUBREDDIT: r/diabetes
DATUM: 2025-09-04  SCORE: 10  REACTIES: 38
TITEL: Are there ANY high heels?
POST (source_id=post):
My mom was just diagnosed with diabetes and she is addicted to high heels. We are currently working on getting her into a better shoe path, but in the meantime are there any companies that make actually cute high heels for people with diabetes? They don't have to be super tall but just something that won't hurt her while she gets through this adjustment period. 

We are FULLY aware about the importance of good footwear. I am not looking for information about that because we know. I'm just looking for harm reduction shoes because I am pretty certain if we don't find anything in the meantime she's going to take a big hit to her self-esteem even more than she already has, or she'll just keep wearing super bad shoes. We're working on it.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[ncd8iyk] (score 53, diepte 0) I mean it’s all about where she’s at with diabetes? If it’s new and under control she can wear any shoes she wants, there’s no reason why any high heeled shoes she likes wouldn’t be ok. On the other hand if she has nerve damage in her feet she should avoid them I assume?
[ncdowko] (score 11, diepte 2) you can literally still have all of those things. idk what doctors are telling 90% of the people in this sub but diabetes doesnt stop you from eating any kind of food. its all about moderation, and if you're type 1, properly covering eith insulin.i was doagnosed as a young kid and i remember walking past the gift shop at the hospital and there was a big bag of m&ms and i asked the nurse if id ever be able to have them again and she said "unfortunately not." i was heartbroken. she was completely wrong hahaha
[ncd9tm3] (score 11, diepte 0) If she’s well controlled, doesn’t have any problem with wound healing, and doesn’t have nerve damage in her feet I don’t see the problem with high heels. 

The issue with foot wear is that diabetes can cause nerve damage in the feet and can also cause wounds to heal more slowly. This combo can quickly lead to very bad and out of control infections, but these aren’t typically problems in well controlled individuals.
[ncdhvxa] (score 9, diepte 2) Test ice cream. It doesn’t spike me.
[ncdyafx] (score 9, diepte 2) You don't need to get rid of all the things that you love just because you have diabetes. You may just need to change your approach.

If you absolutely love white bread it is ok to have it as a treat now and again. Get yourself a nice artisan sour dough loaf. Slice it and keep it in the freezer. Pull out a couple of slices and use them to make a great sandwich like a BLT ( or whatever your favorite sandwich is) and then have a salad with your sandwiche and eat the salad first. Go for  walk afterwards.

There are a number of keto type screams available that have higher protein & lower sugar in them. There are also some NSA added options as well. Or just have an occasional 1/2 or 2/3 serving of regular ice cream as desert after dinner and then go for a 15-30 min walk.
[ncd88kg] (score 4, diepte 0) I’m interested in this too-I could care less about them myself but hubby loves me in them, and I’ve lost a lot of weight on Mounjaro (along with the intensive dietary changes and exercise ) so I don’t want to hide anymore
[ncd95w9] (score 4, diepte 1) Thank goodness!!! I am newly diagnosed at 62, it was not a surprise, my brother and my father are/were both diabetic, and neither of them were overweight... I have never been more than a pound or so overweight, and am fit so... Right now i literally want to cry at the thought of never eating white bread again. I barely did before, but it existed as a treat in my life and i think that will have to go, also ice cream omg. not every day but i ate it a few times a month in the summer. Hot chocolate, toast. UGH. If I had to give up wearing heels also i would lose my tiny mind.
[ncd9bxl] (score 4, diepte 2) it sounds petty to many people, but there is a sense of identity when you have spent your life being elegant. I like it godamit and i am good at it. I feeeeel for your mother! I have no neuropathy so i figured it was fine. Also i get shoes that fit.
[ncdvtn7] (score 3, diepte 4) Dark chocolate - 85% cacao or higher- shouldn't spike glucose, should it? There's very little sugar content.

It's definitely an acquired taste, but I routinely have a serving of Lindt 90% chocolate bar each evening as dessert.
[ncdog7o] (score 3, diepte 2) Look for "no sugar added" ice cream! We have Chapmans brand here in Canada and its amazing! Comes in many flavors too! The black cherry is amazing as is the salted caramel nut one. Problem is they charge double the price for half the amount of a normal container! They also make the coroner cones in sugar free and ice cream sandwiches too!
[ncdzfnc] (score 3, diepte 3) Personally, I think that doctors aren't giving their patients enough information or reliable places to find that information and as a result they go looking on their own and fall into the trap of wellness influencers who basically tell them that they need to give up all the joy in the their lives and if they need medication that they are a failure. Which just isn't true.
[ncdrbji] (score 3, diepte 0) Dankso makes shoes that are "platform" and may give her the lift she likes. I'd worry more about what she is eating and how well controlled her diabetes is. She can't wear high heels if half of her foot is amputated.
[ncdtkm5] (score 3, diepte 0) After I broke my ankle, I switched to Clark’s. Not *thee* cutest, but they tend to be more comfortable imo
[ncf2a1c] (score 3, diepte 0) As others have said, if she hasn’t lost feeling in her feet and is well controlled she doesn’t *have* to give up high heels. Regularly checking feet for wounds and paying attention to any numbness or pain are good ways to prevent diabetic foot issues. Diabetics tend to heal more slowly so any wounds need to be tended to and monitored to avoid infection/progression. 

A couple things that *can* cause big diabetic foot issues are wounds or burns on the feet after neuropathy has set in. If feet aren’t regularly checked, those with neuropathy don’t feel the pain and therefore don’t care for the injury which leads to infection and such. This is one of the reasons diabetics are cautioned against pedicures, hot tubs and hot baths- for diabetics who cannot feel their feet, these things can be especially dangerous. 

All that said- Born, BOC, Clark’s, and Naturalizer are a few companies that offer more comfortable heels. I have a pair of heeled oxfords from Earth Origins that I like, they don’t offer many heels but has some heeled boots/booties. They may not be the prettiest girls at the ball but there are some attractive options. Looking for things that fit properly (length and width of her foot is wide or narrow), offer some support and are a bit more comfortable will hopefully also help keep any ‘normal’ foot issues like blisters or corns from being a problem. 

I don’t know what age your mom is but there are several women’s fashion subs that cater to different ages and they may also have some suggestions for attractive, comfortable heels.
[nce38yf] (score 2, diepte 2) I would think that having an increased risk of pancreatitis would contraindicative to being prescribed Ozempic and possibly most GLP1s (although I'm not sure about the newer generation one like Mounjaro), as pancreatitis is a known sideeffect.
[nci98om] (score 2, diepte 3) I’ve been buying Ecco shoes they have beautiful sandals, but also boots etc they are really high quality but also comfortable and look great. They are expensive but last for ages.  Assume there are other brands out there that make comfortable but beautiful shoes. They are not for diabetics they are just a humane brand that cares about comfort and style:)
[ncjuc2h] (score 2, diepte 5) They are really nice, they are my favourite brand atm. So I guess there are brands like ECCO that are beautiful and comfortable but they are not diabetic specific shoes.
[ncdq5qy] (score 2, diepte 3) That could be the fat content  slowing down digestion and therefore slowing absorption of glucose a little? 

I've been eating a babybel cheese in the afternoons as I keep getting reactive hypoglycaemia then rapid rise in glucose levels, as my body isn't releasing insulin at the right time, then pumping it out as a delayed reaction. Thus happens without any glucose lowering meds, had it since my teens decades before a f it was diabetes diagnosis. So I was advised by an endocrinologist to have a little fat with each meal.

Everything in moderation. I cannot give up chocolate so I am allowing myself a tiny part of a chocolate bar on Saturday night provided my other foods are not high in sugar and low volume. Before I knew I was diabetic I was having chocolate every day.
[ncg63fv] (score 2, diepte 6) Having dark chocolate made with coconut sugar( HU brand) does not spike my blood sugar at all. It is the only chocolate that does not spike me so far. It is not bitter at all.
[ncef10l] (score 2, diepte 2) Hey, I'd like to point out two things here real quick;

just because you're diabetic, does not mean you can't ever have white bread again, or other treats. It's just a matter of handling them right to stay in your desired range. This depends on every individual and your treatment, but if you're T2, keeping course with your meds (if you have them) and perhaps going for a brisk 15-20 min walk before (or after) having your bread treat very likely won't cause you too much trouble.

The second thing - what is your A1C? 

Of course, I'm always for good control, but at your age, as long as your A1C is under 7.0, I wouldn't worry at all if you spike here and there because of a treat you desire.

Yes, diabetes complications are a bitch. However it takes a decade or two of high A1Cs before they really hit you. Don't get me wrong; I'm not advocating for it, but you could probably sit at 8.0 A1C consistently and you are likely to run into other health issues before you need to start worrying about losing limbs or going blind from diabetes.

One thing is also - many elderly people will have slightly elevated blood glucose. Unless it's consistently at 144 mg/dL and higher, I wouldn't even consider that true diabetes. Just a somewhat normal decline in bodily functions, but doctors are quick to get everyone on meds and what not these days, as soon as the number isn't quite in the reference range. Yes, it's good to improve your diet and even if your BG is just slightly elevated, but having a healthier diet is good for everyone as is!
[nchklpv] (score 2, diepte 3) oooo which ones!
[ncia7km] (score 2, diepte 4) They're called Voortman
[nce08ob] (score 2, diepte 0) I like kitten heels. The one thing I would caution is to not get shoes with a pointed toe (sad). This is because they can pinch the toes and make them not have as good circulation. Sandals are also a risk due to the face your feet are open and more likely to get hurt than in a close toe shoe. However, I have worn all sorts of crazy heels in my youth despite doctors advice.
[nceuzmy] (score 2, diepte 0) I LOVE LOVE LOVE heels made by Born. They don't give me any sort of foot issues, they're super comfy, and they don't break the bank. Oh! And they seem to last forever when well taken care of.
[ncoco89] (score 2, diepte 1 OP) Thank you!
[nchdfg5] (score 2, diepte 0) I used to be more precious about my shoes but as long as they're comfortable and I'm not getting hot spots after wearing them, I'm less picky. Check your feet carefully after wearing them and being backup shoes just in case you need to change and it should be fine.
[ncdrgb7] (score 1, diepte 1) I'm interested to know, does Mounjaro cause fatty stools? I've tried to avoid anything like that because I don't digest fats well and can end up with fatty floating stools and pancreatitis and enzyme insufficiency. And a lot of  wright loss meds work by inhibiting fat digestion so can make you unwell. If I eat more than 10g fat in a day I can end up with slippery stools. I have bowel incontinence too, so have stayed well clear of things like Ozempic or whatever it's called. If you block the absorption of fats then it has yo come put somewhere.
[ncftkm6] (score 1, diepte 2) Not for me, but your mileage may vary.
[ncjr3nb] (score 1, diepte 4) I work for Fluevogs. And I have to say, even with my heel height restrictions, our shoes are beatiful and comfotable, and often our leathers are so soft they dont require breaking in. Also after many years of being me, I am an expert with stretchers, so I can form most things i want to into my shoe shape.

I guess I am not humble am I?
[ncjr6bs] (score 1, diepte 4) but ecco shoes are really nice. soft and well made.
[ncf7cvt] (score 1, diepte 5) Dark chocolate often has more sugar to counteract it's bitterness I find. I've not noticed it having less glucose on the packets. But I haven't looked at the 90% Lindt bar.
[ncfa9tb] (score 1, diepte 6) There are some varieties that don't add sugar. Those are really bitter, and don't melt in the mouth like some others will (eventually). I don't remember the brand names, but they were humanely sourced out of Africa if that helps.

I eat them primarily for the MUFA fat content.
[ncg81ll] (score 1, diepte 7) I think I have seen those (HU). They're usually pricier for a smaller bar than the Lindt. But even those have gone to $4.99 per bar from $2.68.
[ncjrecs] (score 1, diepte 4) I have had that since i was a kid also!
[ncjpq8v] (score 1, diepte 3) This is really helpful to hear. I think my Dr. is kind of secretly convinced that i live off of chocolate bars and icecream. She said to just try eating less carbs and come back in a few months. And to be fair I had some major surgery in this time period. And the problem is I have been phasing out processed carbs excess carbs etc for decades. I am a vegetarian so i do eat a lot of beans. And I used to run marathons and do martial arts and I dont now. But health that relies on me being this active is not really practical. 

I think I will just need to go on metafromin which is what my brother has been on for ten years with perfect blood sugar control and my dad was for a long time till he went to insulin. 

I have an appointment ot go back in november. Eating less carbs has also made me lose weight, which I am not convinced is the best way to go. 

But thank you very much. It is a scary diagnosis. While I have family members who have navigated it, I also have old friends who have not. One died recently blind, with one leg, he fell and drowned in a ditch. And this is a terrifying end. ( I lived in the Carribean for many years, where Diabetes is rampant)

I was also a cook for a long time, so as much as i do not like cutting more things out of my diet, i can absolutely make anything taste good. 

It is a great relif to think I can in fact have treats in the future. Treats are how i trick my brain into doing the difficult things! I learned this from a dog trainer a long time ago!

  
But thank you I can be a very black and white thinker. and while i adjusted to not wearing four inch heels for an 8 hour day standing on concrete to never wear them would be horrible. Same with white bread and toast. There are just somethings in life that make it worth living. 

THank you!
[nceq6uy] (score 1, diepte 2) I think it's only you can't have them because you're newly diagnosed and the doctor probably wants you to be more experienced and in control before eating them =\^)

But moderation is still there
[ncjrnvy] (score 1, diepte 5) ooooo I have seen them!!!! thank you.
[ncoaiyj] (score 1, diepte 1 OP) It's a very new diagnosis and we didn't find out until she had to have half of a toe removed.
[ncpn8v5] (score 1, diepte 2) Oh wow, well I mean this really changes things, if she’s at that level of damage then high heeled shoes might indeed not be appropriate for her. I’ve been diagnosed for a few years but my hba1c is very close to normal, I had gestation diabetes and keep testing for it, but some people don’t get diagnosis until they had significant damage to their body and then it’s a very different story, you need to follow advice for special shoes, I think the important thing is they are spacious, don’t pinch, and some square heels are ok if they are stable but don’t try louboutin style stilettos.
[ncoasoc] (score 1, diepte 1 OP) We didn't know until very recently and she had to have half of a toe removed. She had a blister and then very suddenly it was very inflamed for two days and that was it. She had none of the other common symptoms so we had no idea.
[ncddcgb] (score 1, diepte 0) Only addition I'll add to what has already been said is that High blood sugar levels from diabetes increase infection risk and impair healing by weakening the immune system and damaging blood vessels. The high sugar provides fuel for bacteria, and compromised blood flow and immune function mean that cuts, wounds, and internal injuries are more prone to infection and take longer to heal.

Which is why diabetics are recommended to always wear shoes to protect their feet from injury, infection, and serious complications like ulcers and amputations, as high blood sugar can cause nerve damage ([neuropathy](https://www.google.com/search?sca_esv=7550878c098e0420&rlz=1C1CHBF_en-GBGB979GB979&cs=1&sxsrf=AE3TifN-79JWvqQISFyUp0HIUJbR-UBCNw%3A1756992688570&q=neuropathy&sa=X&ved=2ahUKEwif5Mrom7-PAxWpUkEAHbUPMC0QxccNegQIAxAC&mstk=AUtExfCa9xvQOd0bpbJOnS22FexNmWExhWCIUSqwk5JGPVzsY7xVEaWITKjTIMwC9XYajKftYX3Ag1rWFei0sfrjlTHQ1IwXX9QvMU7yuIq4aLSZzMQlTseJ8CfQiqMLiZm6x17hUZIOwbfPQL99q4L9bUZlMeLdQbpkLu2Zkpleb5p1yd9ys2hAkMvlc6UBETha9RbK-RkjNwkUuG6dQ1QadTnqt5lB4ziIPDAZi9FRQJZAJiwTPE0YMR45DkObIjxwe25mpdaZJnE4F7kYzZj8dFEE&csui=3)), loss of sensation, poor circulation, and slow wound healing, making them unaware of injuries from hot surfaces, sharp objects, or ill-fitting footwear.
[ncocvqf] (score 1, diepte 1 OP) Thank you! Do you know anyway somebody could protect their feet and heels outside of the shoe itself? Like in combination with a better shoe?
[ncptgop] (score 1, diepte 2) Recommended Footwear Features

* **Low, Stable Heel:** Limit heel height to 2.5 cm (1 inch) or less. 
* **Wide Toe Box:** Ensure there is ample space for the toes to prevent constriction and rubbing. 
* **Good Cushioning:** Look for shoes with supportive, cushioned insoles to protect the feet. 
* **Soft, Natural Materials:** Soft leather or other breathable, natural materials are best as they conform to the foot without causing rubbing. 
* **Secure Fastenings:** Choose shoes with laces or straps to keep the foot firmly in place, reducing slippage and friction. 
* **Seamless Interior:** Check inside the shoe for rough seams or edges that can cause irritation, especially with reduced foot sensation. 

When High Heels Are Unavoidable 

* If you must wear high heels for a special event, limit their wear to a few hours.
* Carry a pair of comfortable, foldable flats to change into.
* Stretch and massage your feet after wearing heels.
[ncobj72] (score 1, diepte 1 OP) Thank you!
[ncobir7] (score 1, diepte 1 OP) Thank you!
[ncochey] (score 1, diepte 1 OP) She's REALLY bummed on the pointy issue, but i think she can more easily accept that than zero heels at all. Thank you!!
[ncoccu4] (score 1, diepte 1 OP) Honestly, this is a VERY new diagnosis and half her toe was removed. She didn't have any other symptoms really. She's healing well from surgery, but we've only known for 1 week. She's a stubborn 59 y.o. woman, so I'm just trying to get ahead of the issue and have her order shoes before she heels and goes back to her really bad ones. 


Thank you!!
(2 reacties met lagere score weggelaten)

=== THREAD x2iw6p ===
SUBREDDIT: r/Austria
DATUM: 2022-08-31  SCORE: 11  REACTIES: 38
TITEL: Ich hab komische Füße und will Schuhe kaufen
POST (source_id=post):
Wer von euch hat sonst noch komische Füße? Meine sind eher ein V als ein U.

Jedes Mal nach dem Schuhe kaufen hab ich das Problem, dass sie eigentlich nicht richtig passen. Vor dem Kauf natürlich anprobiert, nach 3 Paar nicht mehr interessiert und das passendste genommen. Bei Schuhen mit weichem Stoff gehts noch halbwegs, die tret ich dann vorn einfach platt (meistens kriegens dann seitlich der Sohle nach einem halben Jahr bis Jahr oder so Löcher - meine Füße sind vorne sehr breit), bei harten muss ich mit Blasen leben.

Jetzt zur heiligen Leberkas-Schwarmintelligenz:

Kennt jemand einen Ort in Österreich, bei dem ich mir bequeme Sneakers machen lassen kann, die auf meine Füße zugeschnitten sind? Die meisten Schuster bieten meines Wissens nach nur eher schönere Schuhe (die ich eigentlich nur zu Anlässen tragen würde), ich hätt aber gern Alltagsschuhe (zum schnell rein und raus schlupfen, die auch bequem sind). Bonus Points wenn die auch noch vegan sind :D

Edit: danke für die vielen Vorschläge, da ist einiges dabei was ich probieren kann!

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[imjnmie] (score 47, diepte 0) >Wer von euch hat sonst noch komische Füße? Meine sind eher ein V als ein U

Vollkommen normal bei Enten
[imjr6dm] (score 34, diepte 0) Du hast nicht komische sondern konisch Füße.
[imjrc00] (score 20, diepte 1 OP) quak
[imjrmki] (score 14, diepte 0) Ich würde zu einem orthopädischen Schuhmacher gehen. Der kann dir da bestimmt weiterhelfen. Und wenn nicht kennt der jemanden der es kann.
[imjttza] (score 14, diepte 0) Nicht direkt die Frage, aber die [Vivobarefoot-Schuhe](https://www.vivobarefoot.at/) sind vorne um einiges breiter geschnitten als normale Schuhe.
[imjrjxo] (score 12, diepte 1 OP) eher sit-down, sonst sind die füße so belastet
[imjvd7i] (score 11, diepte 0) Ja kenn ich, ist echt zach.

Ich bin mit Waldviertler Schuhen zufrieden.
Die sind meistens vorne etwas breiter und komfortabel.

Edit: und morgen sollte dort Flohmarkt/Räumungsverkauf sein, da gibts dann manche Schuhe günstiger
[imjn65p] (score 7, diepte 0) >Wer von euch hat sonst noch komische Füße?

Vielleicht kannst mit ihnen ein Stand-up-Comedy-Programm hochziehen ;)
[imjxozc] (score 7, diepte 0) Groundies kannst dir auch anschauen. Sind halt auch Barfußschuhe. Die sind meistens vorne breiter. Groundies haben auch ein Geschäft in Wien z.b
[imk2bx5] (score 6, diepte 0) Waldviertler. Soweit ich weiß gibt es die Schuhmodelle immer je in einer schmäleren sowie einer weiter geschnittenen Passform. Ich habe mit den weit geschnittenen gute Erfahrung gemacht. Sicher keine ganz billigen Schuhe, aber sehr gute Qualität und Reparaturservice gibt es auch.
[imk018g] (score 3, diepte 2) Da gibt's noch haufenweise andere Marken. Vivos sind recht teurer.
[imjwxlq] (score 3, diepte 1) Kann ich bestätigen. Camper hat auch gute Schnitte.
[imk1z5r] (score 3, diepte 0) Orthopädie Techniker deiner Wahl, kann zB [GZ Pilz](https://www.gz-pilz.at) empfehlen.

Wennst auch ein orthopädisches Problem und dadurch eine Verordnung vom Orthopäden hast, zahlt die KK eventuell etwas dazu.
[imkx5ul] (score 3, diepte 0) Von den Waldviertlern gibt es jetzt auch eine Sneakers Reihe. Falls das auch nicht passt kann ich dir den Wegschaider in Baden empfehlen, der hat Maßschuhe quasi automatisiert (Fuß wird 3D mäßig erfasst und dann entsprechend die Schuhteile automatisiert ausgeschnitten) und kann sie daher vergleichsweise günstig anbieten. https://www.wegschaider.at/

Kostet dann immer noch eine Stange, aber halten bei ordentlicher Pflege auch gut und gern 10 Jahre. (Und Schuhwerkstätte gibt es dort natürlich auch, falls doch mal was ist. Also musst nicht gleich neu kaufen, nur weil die Sohle abgenudelt ist, oder eine Naht mechanisch aufgerissen wurde.)

Kannst auch sudern beim Arzt, dass du Schmerzen in den Füßen hast, wegen der unpassenden Schuhe von der Stange, mit einer Verordnung wird es dann natürlich günstiger.
[immq0fs] (score 3, diepte 0) Check mal barfußschuhe - sind vorne meistens breit u haben weiche sohlen
[imk6hdm] (score 2, diepte 2) Informier dich nur vorher gut, auf die muss man stufenweise umstellen, nicht von heut auf morgen komplett. Vor ein paar Monaten ging's hier mal wo um Barfuß-Wanderschuhe und da meinte wer, er/sie hätte es am Anfang übertrieben und hat sich ordentlich verletzt dadurch (glaub eine Muskelentzündung wars? don't quote me on that). Aber ja, Barfußschuhe klingen nach einer guten Lösung für dich.
[imk7m1g] (score 2, diepte 1 OP) weißt nicht so recht, schmeckt meist nach schuhsohle...
[imk85bm] (score 2, diepte 2) Unser Hund war n Fan davon - also war wohl was dran :)
[imkapwq] (score 2, diepte 1) die hufschuhe sind ja entzückend.
😆
[imk8t90] (score 2, diepte 0) vlt. brauchst einlagen?
"falsche"fußstellung geht auf dauer auf knie u. hüften.
[imny1ae] (score 2, diepte 0) Hab dasselbe problem und bei mir hilft nur: online bestellen. Kann dir nur Dogo-schuhe empfehlen, die long boots sind vorne extra breit geschnitten, ich find sie bequem. Ganz perfekte schuhe gibts für sehr breite füße leider nur sehr schwer, aber die gehen gut.
[imkw8g1] (score 1, diepte 2) Show me your feet. No homo
[imjse04] (score 1, diepte 0) Frag mal bei den Schumachern, die eben auch elegante Schuhe machen, die sollten eigentlich auch Sneakers können. Ich würd da ganz boujee mal beim Ludwig Reiter in Wien reinschneien.
[imjtn67] (score 1, diepte 0) Schau Mal auf der Seite.https://gofreeconcepts.de

Vielleicht was dabei
[imjwmdj] (score 1, diepte 1 OP) danke, schaut vielversprechend aus!
[immrxps] (score 1, diepte 1) Bester Schuh! Nur anfangs nicht gleich übertreiben und maximal ein paar Stunden tragen.
[imjyyh2] (score 1, diepte 1) Gemeint ist, dass die Schuhe nicht aus Leder sind
[imk4lvt] (score 1, diepte 0) nur Weite 4e kaufen, oder mehr.

Gibt es online kaum zur Auswahl, leider. Brooks Beast sollte gut passen können.
[imk51p4] (score 1, diepte 1) New Balance hat es im EU shop auch
[immxv4p] (score 1, diepte 1) Einlagen behandeln nur Symptome. Viel nachhaltiger ist es die Ursachen mit einer guten Physiotherapie anzugehen - Orthopäden hassen diesen Trick.
[immyktx] (score 1, diepte 2) Ich bin sehr für Physiotherapie aber in diesem Fall wird das allein wenig nutzen.
[imnginw] (score 1, diepte 3) Natürlich ist das für jeden Fall individuell zu beurteilen und es kommt auch stark darauf an zu welchen Maßnahmen man selbst bereit ist. Mir persönlich hat die Physio alleine extrem gut geholfen wo der Orthopäde schon operieren wollte und sarkastisch meinte „den Physio zeigen‘s mir, der das hinbekommt“.
[imk9axk] (score 1, diepte 0) Josef Seibel Schuhe sind gut. Für Menschen mit breiten Füßen. Hab ich selber
[iml2k61] (score 1, diepte 0) Hartjes hat da was für dich, Hobbit-Brudi.
[immg7so] (score 1, diepte 0) Schuhe kaufen ist auch bei mir ein Graus...

Hab Größe 47-48, Platt-, Senk-, Spreitzfuß... Brauche Einlagen...

Letztens beim Intersport die On Cloud probiert, neue Marke aus der Schweiz (zumindest neu für mich), super bequem, aber scheiß teuer... Hab mir ein Paar gegönnt für 150€.
[immh28n] (score 1, diepte 0) Dann brauchst du clown Schuhe
[imnt6ln] (score 1, diepte 0) könntest du diese eventuell ablichten, dann können wir das besser beurteilen
[imjy3he] (score 0, diepte 0) Vegane Schuhe? Hunger?

