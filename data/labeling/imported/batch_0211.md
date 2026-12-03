# Label-batch batch_0211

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
Schrijf het resultaat naar `batch_0211.labels.json` in dezelfde map, als JSON-lijst:
`[{"post_id": "...", "label": {...ThreadLabel...}}, ...]`, één item per thread
(4 threads: c93ntp, 30ig6q, 4abdv5, 4ufvjc).
Importeer daarna met: `python -m vocscraper import-labels`

=== THREAD c93ntp ===
SUBREDDIT: r/Fitness
DATUM: 2019-07-04  SCORE: 34  REACTIES: 50
TITEL: Deadlifts with flat feet
POST (source_id=post):
A bit of a long post, sorry, but I’m pretty confused about what to do about my flat feet.

I’ve had knee, ankle and foot pain for the past several months. When I went to a physiotherapist he told me that a combination of my flat feet and “bad hips” caused me to develop planters fasciitis, and that my hips and feet were basically causing my stride be misaligned and putting pressure on my it band and calves every time I step, causing the knee and ankle pain. He gave me some recommendations for exercises, told me to get a good pair of stabilizing running shoes, and told me to make sure I’m always walking/ exercising (and eventually running, when I’m able to get back into it) in a way that my hips, knees, and feet are in a line. From this advice, I have two questions.

1) I went through the search history of this sub and everything about flat was saying that walking bare foot/ not going heel-toe walking/ not wearing running shoes improved  people’s flat feet, but walking bare foot was something my physio recommended I don’t do, and heel-toe in a running shoe he recommended I do. Was this incorrect on his part? Should I look for a new physio/ a pediatrist?

2) when I deadlift, due to my hips being very tight, I have to open my legs a bit wide. When I do this, my hip-knee-foot alignment is not straight. Should I avoid deadlifting until my hip mobility improves and perform other hip-hinge exercises, or is the misalignment while deadlifting okay?

Thanks if anyone is able to help with either. I am intending to try and continue figuring out how to improve my issues so I can get back to running again, but I’m out of the country for the next few months with no access to a physio/ podiatrist and so I am just looking at getting a head start on wrapping my head around what’s going on!

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[essklyt] (score 38, diepte 0) If you have to have your legs wide when you DL, then you could probably just do Sumo DL. It's effectively the same, slight differences
[essm6t3] (score 22, diepte 0) Do what your PT tells you to do.

What are your goals with deadlifting? If you aren't competing anytime soon I would just switch to RDL's since that allows you to only go as far as your mobility allows. 

Once your condition improves and you want to deadlift normally again then go for it.
[esslvd1] (score 19, diepte 1) OP would need even more hip mobility to sumo DL, which sounds like they don't have a lot of.
[esswlg6] (score 12, diepte 0) I have the flattest feet known to man.  Multiple podiatrists have been like “damn, dude” - and then prescribed me custom orthotics that helped, or so I thought, but didn’t cure, my foot /ankle / knee / hip / low back pain. 

About a year ago (I’m 39), I started phasing out the orthotics, first just while walking around and keeping them in for running, then slowly transitioning to taking them out for running as well.  I also started doing all the standing lifts in socks / barefoot. 

Your mileage may vary. I am not a doctor. Do what works for you. BUT:

I feel a lot better, I have much less, I would say basically no pain, in all scenarios.  When I run longer distances, my calves don’t feel torn up like they used to - the soreness is distributed much more evenly through my legs and is much more bearable.  

I strongly recommend trying to train your body to function as it is built, without artificial aids such as orthotic inserts, etc.  (again: do what works for you!)

PS.  MAKE SURE YOU HAVE SHOES THAT FIT PROPERLY! My wide flat flipper feet are basically a size bigger in all formats than I previously thought.
[essxlli] (score 10, diepte 2) I have flat feet and sumo, sumo also made my hip mobility better. Sumo is life.
[est30g2] (score 8, diepte 0) I have flat feet, limited hip mobility, and horrible knees that I pop at least 25 times a day. My walking stride was so messed up a couple years ago and I didn't even know it. My feet went straight out and my arched collapsed causing alot of stress on my knees. The root cause was my arches, so I got arch support at "The Good Feet Store" that shit helped me so much. But after doing months of research and just trying to find out what up with my legs. I realized that I needed to strengthen my arches, walk how I'm supposed to and over all just stretch everything out. And its helped alot.

Modern running shoes with the big thick heal on it isn't really good for you. It causes you to heal strink which puts all of the pressure on your joints instead of allowing the arch of your foot to properly absorb that force. I recently got 0 drop barefoot shoes and I love them. They have already helped me so much with my foot positioning. And I have no more knee pain. 

I'm pretty sure i just went exactly against what your doc said but I'm not saying to drop everything and do this bc it helped me. You need to heal/ get rid of your plantar fasciitis first then trying this and see if it helps (this is long term btw) as well as doing your own research over it. 

I suspected that having proper arch support insoles will help but mainly stretching the crap out of your arch. Something that I do is having your toes on the ground while your heel is as high as you can get it and then lean forward. Also having a town or some cloth on the ground and just scrunching it in with your toes works all of the ligaments and muscles in the foot. Lacrosse balls help to. 

I'm not a doctor and I have not had plantar before so do your own research before hand.
[estft9i] (score 7, diepte 1) Honestly, after switching from running shoes and what not to minimalist shoes my feet don't hurt any more/cramp up. Actually when I was using some flip flops with quite a bit of padding my feet starting cramping up so I switched to my minimalist shoes and they immediately stopped. 


I just think of it like this: your feet are like any other muscle, you work it, it gets stronger. So, why would you expect your feet to get stronger walking on a foam cast all day? I wouldn't expect to get stronger sitting on the couch all day so why do we think that way for feet?
[essyg90] (score 6, diepte 3) OP said they can't keep their knees tracking over foot just with a little wider stance. Going even wider isn't going to somehow change that, it's going to make it worse.
[essusnm] (score 5, diepte 1 OP) Just basic health/ strength. I don’t have a lot of time to dedicate to strength training (school/ a lot of cardio) and so I like that deadlifts target a lot of areas at once. I don’t see myself ever competing so it isn’t essential that I deadlift or anything. I’ll look into RDL’s, thanks!
[esvezgg] (score 5, diepte 2) I’ve been going through a bit of a “back to basics” phase overall - eating fewer carbs, intermittent fasting... ended up reading on r/barefootrunning and it got me thinking “wait, why would I want to train my body to be dependent on something (an orthotic insert) rather than train it not to be?”

My podiatrists (obv) and PTs all have emphatically insisted I continue to wear orthotics, and I am very much a “trust the professionals” type of guy but in this case I just decided I would rather fail with my body that succeed with a crutch. 

So there’s no science behind it at all, besides trial and error... and it still may fail miserably at some point ... but so far it’s been many months with no major issues.
[estop4t] (score 4, diepte 2) I recommend front squats too. It's almost impossible to do them with bad form and it might even help with the mobility issues.
[essn4k3] (score 4, diepte 0) I have similar issues. I eventually got orthotics. I use them whenever I do deads or squats and it's been much better, barely any crunching or pain. It just aligns things in the right way, especially when under loads. I don't tend to use them other than when I do those exercises, not in normal shoes, not when walking etc. 

I would think about it. I've tried so many things to strengthen my feet and hips/glutes and sometimes you just need that extra support. Better than spending money on physios all the time. I also found it helped with some niggling back issues which were obviously symptoms of the same thing.
[estfybf] (score 3, diepte 2) Because of BIG PODIATRY, maaan
[ests5cq] (score 3, diepte 2) The key for me was realizing all that cushioning was encouraging me to overstride.  I take much quicker, shorter steps now.
[estg2kt] (score 3, diepte 0) I have flat feet.  I have no problems with pretty much anything and I was very surprised to find that a lot of lifters with flat feet mention these problems.

I deadlift in socks.  But probably more importantly, I virtually never wear shoes.  I work freelance which means I'm at home most of the time and essentially spend 80% of my time bare foot.  I suspect this might actually contribute to my lack of plantar fasciitis which I did have problems with years ago when I basically did wear shoes all the time.

Keep in mind this is purely anecdotal.  I just find this weird because you hear that the solution for flat feet is that you need better shoes with more arch support to supposedly "fix" them I guess.  I don't actually know what the mechanism is there.  But I guess my feet have just gotten very adapted to being barefoot.  I still wear running shoes with arch support when I do need shoes or want to go for a jog, but I dunno... conversations I've had lead me to think that there may be some merit to the barefoot thing because it seems to have worked for me by pure accident.

For what it's worth my deadlifts are honestly pretty rock solid 3 plates for 12, 4 plates for 5, and a 5 plate 1RM.  But I also don't have hip mobility issues.  I'm just saying my flat feet don't seem to be hurting me as a guy who started lifting in his late 30s and has made pretty solid progress.
[esvv8f1] (score 3, diepte 0) Let me tell you one thing: physiotherapists don’t know everything.

I had back problems last year, stemming from an injury, and my physiotherapist was recommending me to stop running because the shocks are bad for the spine. I told her I run barefoot and there are minimum shocks that reach through the legs all the way to the spine and she said that’s not true and that I should stop anyway. But you could tell she was dumbfounded and knew nothing about running barefoot.

What I took away from that story was that doctors may have expert knowledge but their areas of expertise are limited but they often won’t admit this.

Heel to toe is bad for running and shoes that support this are bad for proper running form, they only alleviate the consequences caused by bad form. They’re also bad for gym because they tend to go upwards at the heel, putting you in a leaned forward position.

I’m not suggesting you pick up running and do it it barefoot but I totally encourage you to read about it, about leg mechanics and how proper running and walking looks like. You may start at /r/BarefootRunning. After you do this, I also encourage you to start walking barefoot as much as possible. But proper basics are key.

I have a colleague who wears barefoot shoes but is still a heavy heel striker and that is just dumb. It puts more strain on the joints and has little benefits. Learn how to walk barefoot before you do it because shoes has made you unlearn this. As a quick start, find some nasty gravelly road, take off your shoes and walk across it. The more it hurts, the better - you will be forced to put your legs to work.

To close up, I have terrible flat feet too. The first thing that actually helped was picking up barefoot running and a few years ago, when I was heavily into it, it made me develop a feet arches. Not full ones, but my flat feet got better and my stance and walking got better too. Recently I’ve been trying to get back to that form because I had put gym before running and it shows: my new arches have collapsed again and my default stance is bad, with feet sunken in. The point is that the first thing to help me fix my stance naturally (not just imitate it by using orthodontics) was to start walking and running naturally.
[esw34yp] (score 2, diepte 2) Depends on which way. My hip mobility is the worse out of anyone I ever known with my DPT saying it’s very tight and rope like. Sumo is the only thing I can do because my legs flare out instead of in.
[esu5uzh] (score 2, diepte 2) Orthotic inserts from a podiatrist. I have very flat feet, bunions etc. And every physio has said it's a result of weak glutes and hips. For me it runs in the family. So I always struggled with pain and crunching when doing deadlifts and squats. There are certainly hip strengthening you could do. I just always found I wasn't able to control it enough to avoid injury. 

I am able to keep knees out when squatting and things like that but with a wonky base it's always problematic. The orthotic aligns your feet which then basically impacts how you are aligned right up the chain; knees, hips, back etc. 

If you wanted to try and address it without this you could work on glute strength which will help with hip stability and control. Things like glute bridges and stuff like that. Focus on keeping knees apart in squat and thrusting forward with your hips on the ascent. Deadlifting also had mobility as an issue for myself. So focus on flexibility and mobility, train lighter until you're in a better space to start increasing weight.
[f7xizzs] (score 2, diepte 2) I just use some flat soled shoes that are fairly rigid rather than runners. I found DC high tops pretty good. It depends what'll fit your orthotics in. 

Just avoid shoes with bounce. You could try chick Taylor's if your feet are ok with them.
[essru6j] (score 2, diepte 0) Can you use a trap/hex bar to DL?
[essynf9] (score 2, diepte 2) Yeah as long as you aren't planning on competing I always recommend the hex bar it's much more ergonomic and I find it makes targeting the right muscles easier.
[estrv9t] (score 2, diepte 1) You’re so right. I’ve very flat feet also- not to mention a knee that’s seen better days.

The bad knee made me learn to run properly with minimalist running shoes.

Plantar faciitis hasn’t been much of an issue.
[esy8386] (score 2, diepte 3) First off, I re-read your post so I'll try to address them with what helped me.

Going to address deadlifting 1st. I'm not sure what type of footwear your using when you deadlift, but if you're using running shoes while deadlifting, stop. The cushioning of the shoes causes instability & you may not be consciously aware that your body is trying to stabilize itself. Think of those cushions as pillows.

&#x200B;

Wear socks instead if you don't have training shoes.

&#x200B;

Additionally, there's nothing wrong with doing sumo DL as others have pointed out. One of the cues I pay attention to before pushing off on a DL is making sure my knees are behind my toes & they both point in the same direction.

&#x200B;

With running shoes, your PT is correct. A good pair of stability shoes are helpful. Before I injured my knee, I didn't know I was dealing with plantar faciitis until I saw a podiatrist. He also recommended I go with stability running shoes. It was after I injured my knee & had some cartilage removed (it was torn), that I decided to do some research & transition to [minimalist running shoes](https://www.runnersworld.com/gear/a20850550/what-is-a-minimalist-shoe/) so I can learn proper running form to save my knees.

&#x200B;

I got a pair of shoes that had NO cushioning just the sole, so you can feel EVERYTHING, especially when you land on your heel. This taught me to land midfoot (ball of feet) to negate the impact caused by landing on my heel.

&#x200B;

Here are some good videos:

[Proper running foot strike](https://youtu.be/--YU8YcWeUU)

[How to run safer without pain](https://youtu.be/entUXhcgt3c)

[Running analysis of footstrike](https://www.youtube.com/watch?v=XrOgDCZ4GUo&t=57s)
[esyw4cf] (score 2, diepte 5) No worries- I know how much PF sucks, so if I can help in any way...

&#x200B;

I didn’t wear minimalist running shoes until after I had knee surgery- years after I was diagnosed with PF.

&#x200B;

I’ve always worn shoes. However, I look for shoes that are flat, flexible, no cushioning & with a wide toebox so my toes  can spread out.

&#x200B;

I did try Vibram's Five Fingers to give barefooting a try- it's not for me (takes a lot of getting used to).

&#x200B;

I find minimalist footwear to be helpful. It really does help strengthen your feet & legs.
[esvdydl] (score 2, diepte 1 OP) Thanks for all of the tips, I’ll be sure to look into it. It’s so odd to me how my PT and others say one thing, but so many people have the opposite experience. I guess I’ll just have to be patient and figure out what’s best for me in time without pushing myself and making things worst
[est3cxy] (score 2, diepte 0) Do what your PT tells you.  Sounds like your inflexibility and PF are related.

In my experience, you can work back into walking barefoot after at least mild PF, but it takes a long time.  What I've noticed is things are fine until your arch gives out, then the injured tissue gets stretched and damaged again.  You want to avoid this at all costs.  If you ever hit a point where you're not sure, stop.  If you're going to walk a ton the following day, don't wear yourself out.

You have to take it really slowly and work on gentle natural flexibility.  If you can walk without PF pain, then walk for 5 minutes.  If you have sand, smooth small gravel, or soft soil and/or grass to walk on, that's what I've found to be ideal.  You may want to wait on this until you've been running for a while with running shoes.

On the deadlifts, you may want to do them with a physical therapist first.  I'm sure there are motions that are similar that you can do, or even bar-only deadlifts where you just focus on doing the motion as fully as possible and treat it as an active stretch.

If you have different size feet, New Balance stores will sell you mismatched sized.  I'm assuming your feet are wide if they're flat, so New Balance is a good bet.  You're probably looking at in the neighborhood of $150-250, but it's worth it.
[estip56] (score 2, diepte 0) My natural position is a 45 degree angle but I saw a YouTuber recommend pointing feet straight forward.
[esugufi] (score 2, diepte 0) Do you walk sort of penguiny with your feet? I believe i am in the same boat sir. My inner thigh muscles tend to be my weakest unless i train them individually they almost get no work.
[esuyxug] (score 2, diepte 0) Most distortions below the hip is mostly attributed to a muscle imbalance in the hips, (LPHPD) . For flat feet start doing some self myofascial release not only on the ball of your feet with a small ball but also roll and stretch the peroneals and the gastrocnemius group.

Source: NASM
[esydm2k] (score 2, diepte 1 OP) Okay great, thanks for the reply. It is a little daunting to begin walking/ running barefoot when it seems like all PTs are against it, but it’s also hard to ignore all of the anecdotal evidence. I do know from personal experience that physiotherapists don’t know anything (in the past, for me, they have more often been wrong than right) so I think I’m going to just continue looking into it. Definitely going to check out that sub and proper running/ walking mechanics, thanks a lot
[et1nhw2] (score 2, diepte 0) Look up Eddy Coan for deadlift form. He was very strong. Also, maybe look into Kabuki Strength Labs for information on your feet or hips. Reach out via Instagram or email?
[esti6gb] (score 1, diepte 3) Hey random question - which direction do your feet face when you pull sumo?
[estii7h] (score 1, diepte 4) Point your toes outward
[estu2xe] (score 1, diepte 4) They're each about 45 outward
[eswjwwl] (score 1, diepte 4) Mine are externally rotated about 30 degrees
(14 reacties met lagere score weggelaten)

=== THREAD 30ig6q ===
SUBREDDIT: r/weddingplanning
DATUM: 2015-03-27  SCORE: 24  REACTIES: 50
TITEL: Found the dress, but having Cold Feet--Maggie Sottero, "Phyllis"
POST (source_id=post):
I found my dress for my September 2016 wedding this week while my parents were visiting me. I didn't necessarily want to get my dress so far in advance, but I am going to China for field research for 6-9 months right in the middle of wedding planning and wasn't sure I would have time to get a dress if I waited until after China! 

But now, I am having cold feet! I can't stop thinking "what ifs..." -- What if there was a better dress out there for me? What if I made a decisions too rashly? What if there was a better dress out there for me? What if I should have gone with something entirely unexpected? 

I wanted a dress that looks like a warrior queen--like something Dany would wear on GoT. This dress was actually only half of my dress budget (who needs flowers, when you can have a dress?), but it was by far the most comfortable and the dress that felt the most like 'me'. Some other dresses I tried on felt like costumes, or like something that would be incredibly dated in a few years. 

Can anyone give a sister a little boost? Am I being crazy? Does anyone look back on their wedding day and wish they had spent MORE on their dress? 

[I think I have added the photos correctly-let me know!] 

http://i.imgur.com/XvKLlO5.jpg?2

http://i.imgur.com/1kYt9RQ.jpg?2

http://i.imgur.com/EE3wTZX.jpg?1

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[cpspoa9] (score 23, diepte 0) That back is stunning, I think it looks great on you.
[cpspwgc] (score 20, diepte 0) The dress is AMAZING on you!!! I love the details, the back is really stunning and the flowy bottom. I definitely think this would be something that Dany would wear in GoT. Plus it's under your budget that's always a bonus :D you should get it if you really like it!
[cpspwil] (score 15, diepte 0) Are you kidding... this is GORGEOUS!! Take it from someone who spent WAY too long picking a dress, searching for longer than you need to is not productive. I can't get over how beautiful this looks on you.
[cpspvy0] (score 7, diepte 0) As someone who bought her dress over a year in advance for less than $400, I see where you're coming from. My advice to you is to remind yourself of the things you love about your dress, the reasons that you chose it (for example, it totally DOES look like something Daenerys Targaryen would wear) and stop looking at dresses. 

Whenever I feel a little bit of doubt about my dress, I just put it on, and that reminds me of the moment I saw it on me for the first time and knew it was the one. And then I feel all better! Maybe that will work for you as well. 

Edit: If you haven't seen it already, you may enjoy this [Game of Thrones themed wedding](http://offbeatbride.com/2015/03/wisconsin-medieval-wedding) featured on Offbeat Bride.
[cpsrjt7] (score 6, diepte 0) I'm biased because this is one of the dresses I've bookmarked as "Most Amazing Dress Ever", but I think you look fantastic in it and my heart is yelling at you to buy now. 

But: are you comfortable in it? Do you feel like you could wear it for hours? Do the pictures make you happy? If the answers are yes I think you should get it, if they're not maybe think about it for a bit.
[cpsptfx] (score 3, diepte 0) Wow! That is awesome, and exactly what you described. I think you look like a warrior queen!
[cpspwwo] (score 3, diepte 1 OP) I want to show my SO to get his opinion, but we're trying to keep the dress a secret until the wedding--which is so hard for me. Thanks for the weigh-in. I think I just need to calm the fuck down and accept that the dress is exactly what I was looking for and there is not another "more perfect" dress out there...
[cpsqhms] (score 3, diepte 1 OP) Under my budget = we can have some flowers! 

Thanks--it is good to hear others think I look good in it. I think most women have a tendency to focus on our faults rather than how beautiful we are!
[cpspyze] (score 3, diepte 0) I am guilty of looking at pictures and reading the post after and I have to tell you I thought GoT before I even read that is what you were going for.  I think you look so beautiful in it and made the perfect choice!
[cpt6r8y] (score 3, diepte 1 OP) That's one of the reasons I love it! It is SO comfortable! Of all the dresses I tried on, this was the most comfortable!
[cpsxzf4] (score 3, diepte 0) Are you kidding me? You look freakin' GORGEOUS! The beadwork is amazing, definitely a warrior queen! Your boobies will *ahem* command some respect for sure xD
[cpspv6p] (score 2, diepte 1 OP) Thanks! I was planning to wear my hair down, but I think it is going to have to be up now!
[cpt8m2g] (score 2, diepte 2) I second the back! I was planning on wearing my hair down on my wedding day too, but mine is a statement back as well so I have to wear it up! I love your dress. You should stick with it.
[cpt9t5u] (score 2, diepte 2) The back details are breathtaking. And your tits look amazing. And classy.
[cpt6a6q] (score 2, diepte 1 OP) My SO will be super excited about that :P
[cpt11w4] (score 2, diepte 0) Holy shit, that back! This is amazing. Here's the thing. There's always going to be another dress you're  going to like. There might even be one you like better, but you're going to make yourself crazy with those thoughts.  Now if you decided you didn't  like it and were going to get rid of it, that's one thing. But you Ike it, and it's  sooo  stunning on you. Congrats girl!
[cpt2hd8] (score 2, diepte 0) I ***LOVE*** this dress.  I stare at it on the internet all the time.  

It looks gorgeous on you.  It really accentuates your waist, and the back is beautiful.  I am a BIG fan of sleeves or straps on dresses because (a) I think they make eveyone look better in photos, and (b) because they offer a little "structural safety" for when you decide to get down on the dance floor.  

I say you go for it!!
[cpt9xce] (score 2, diepte 0) Ahhh I tried this one on too and we were calling it "the mother of dragons dress". It's gorgeous, and you look gorgeous in it. Go for it!
[cptdsyl] (score 2, diepte 0) This of your dress like you think of your fiance! Yes, out of the 7 billion people on the planet, there might be another good match for you, but you are making the choice to be with THIS person. Yes other dresses might look good on you out of the millions of dresses that exist but you chose this one for a reason!

you look gorgeous in it and it is so unique. I hope you keep it!
[cpsrrwk] (score 1, diepte 2) I totally understand about wanting his opinion! Every time we see dresses on TV or anywhere I ask FH if he likes it so I can gauge what he will think of my dress- I don't want his first reaction to be "Why would she pick that"... he refuses to answer anymore and insists he will love anything I'm wearing.
[cpta0n4] (score 1, diepte 2) Also, once you buy a dress, stop looking at other dresses. If you love this dress, you can't un-love it if you don't know what else is out there!
[cpsqc4o] (score 1, diepte 1 OP) I love that wedding! 

We're trying to bring the GoT / fantasy theme in subtlely since my parents are from SC and pretty conservative--I don't think I am going to get my father into a doublet anytime soon. But we want it there for our friends that will appreciate it!
[cpsqes3] (score 1, diepte 1 OP) Thanks! It really helps to hear that--I just moved to a new place with my SO (who is a prof at a university) so am still working on making female friends here that can provide good feedback. It's good to hear that it does look good on me and I should just be confident in my decision!
[cpsqfuy] (score 1, diepte 1 OP) Excellent! I'm glad it came through! :D
[cpspz8a] (score 1, diepte 0) I love that dress. You look STUNNING. I say go for it.
[cpsqg5o] (score 1, diepte 1 OP) Thanks!
[cpsqm2c] (score 1, diepte 0) WOWWWW that is an amazing dress and it looks awesome on you!
[cpt6ied] (score 1, diepte 1 OP) Thank you!
[cpssbcl] (score 1, diepte 0) that is so incredibly beautiful, I love how soft and floaty it looks. ahh!
[cpt6i6v] (score 1, diepte 1 OP) I know! That's one of the reasons I love it--I wanted something with movement to it!
[cpsurn0] (score 1, diepte 0) This looks absolutely WONDERFUL on you. Seriously. Perfection.
[cpt6hz7] (score 1, diepte 1 OP) That makes me feel a lot more confident about the choice!
[cpswgce] (score 1, diepte 0) This is absolutely stunning!  You are so rocking this dress!
[cpt6hh6] (score 1, diepte 1 OP) Good! I am so glad to get some outside opinions!
[cpswrah] (score 1, diepte 0) Sooooooooo, so pretty! Great job!
[cpt6h5x] (score 1, diepte 1 OP) Thanks!
[cpsz39s] (score 1, diepte 0) the dress is stunning!

also came to say...I went to school in Cville! Wish I could have my wedding there but can't due to family. I'm jelly!
[cpt6gay] (score 1, diepte 1 OP) I am still in school in Cville (finishing up the dissertation), and it is where my SO and I met, so it made sense we would get married there--all of our friends can come back, so it will be easier for them! Worked out pretty well!
[cpt07jz] (score 1, diepte 0) This dress is in my Top 5! Haven't had a chance to see it on a real bride, and now that I do, it's stunning! I think you made a great choice.
[cpt6goh] (score 1, diepte 1 OP) Thanks! The support helps quiet the "what ifs"
[cpt6xx6] (score 1, diepte 1 OP) Thanks so much--this is so helpful to hear!
[cpt6yf5] (score 1, diepte 1 OP) Good thoughts--yeah. I just need to go with it!
[cpt340v] (score 1, diepte 0) My future husband spent a YEAR looking for the perfect pair of glasses and eventually settled on a pair he had tried in his very first visit to the optometrist. Learn from the error of his ways! It looks great, you look great, done!
[cpt6h06] (score 1, diepte 1 OP) That's why I have five pairs of glasses.... :P
[cpt6tzn] (score 1, diepte 0) That is a stunning dress! But for real I think having cold feet on the dress is pretty common. Maybe don't look at pictures for a while and if the thought pops into your head, remember all the wedditors thought you looked like a warrior queen!
[cptha1g] (score 1, diepte 0) Sometimes when people get cold feet, it's a really generic dress that they fell in love with because they loved the look of a wedding dress, and in those cases I'd advise them to get it altered or maybe sell and find another. 

But lady, that dress is a-freaking-MAZING. It's totally unique and gorgeous and makes you look like a million bucks with those curves. This dress is a showstopper!
[cpu3cll] (score 1, diepte 0) I think that looks really, really amazing on you. The bling on it is stunning.
[cpuc4gy] (score 1, diepte 0) I'm a second guesser too, so I know how you feel, I've already chosen what I want I had a gasp moment when I saw it but I kept second guessing myself and finally realized I was over thinking the whole thing my dress is great I know I'll look awesome and that's what matters. Your dress looks so good on you! Very GoT!
[cpui9u7] (score 1, diepte 0) It's VERY Danaerys Targarean.  Perfect choice!

I think a lot of us get cold feet towards our dress.  It's a normal feeling!
[ct2wb7t] (score 1, diepte 0) I know this is a few months old BUT!!!

I just discovered this dress today, wedding is Nov of 2016 with a goddess theme, and completely fell in love! The price is a little steep for me and I live overseas so trying it on will be difficult. I am SO happy you posted pictures!!

1. You look amazing. It is beautiful!
2. You a busty, as am I, and it looks sexy but classy at the same time. Hard to do with bigger boobs.
3. Speaking of boobs, what kind of bra were you wearing? Please don't say braless!!
4. Goddess dress with a statement back is VERY hard to come by (I've been online dress shopping for a couple years and haven't seen more than a few) so I don't think you will have an remorse!

=== THREAD 4abdv5 ===
SUBREDDIT: r/weddingplanning
DATUM: 2016-03-14  SCORE: 17  REACTIES: 50
TITEL: Brides that wore flats or sandals - show me your shoes!
POST (source_id=post):
I'm a flip flop girl as soon as the weather gets warm! Not to mention I'll be getting married in the grass. I recently bought [these](http://www.sierratradingpost.com/indosole-sambal-sandals-for-women~p~9370m/) and they are pretty comfy, but I'm not in love with them. What did you wear and how did your feet feel at the end of the day? :)

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[d0yzdio] (score 7, diepte 0) I just ordered [these](http://www.amazon.com/gp/aw/d/B00RLXUEXC/ref=cts_sh_1_fbt?pi=SL110&dpPl=1&dpID=413A08s3CyL) and they should be arriving Monday!
[d0z9pc4] (score 5, diepte 0) I ordered [these in Biscuit from Modcloth](http://www.modcloth.com/shop/shoes-flats/worth-an-amble-flat-in-biscuit). They're super cheap, and I was worried they'd look so in person, but the quality is really good. I haven't worn them more than trying on yet, but they seem quite comfy. And they're absolutely adorable to boot!
[d0yz7ke] (score 4, diepte 0) I'm wearing [these](http://us.asos.com/ASOS/ASOS-LILY-PAD-Ballet-Flats/Prod/pgeproduct.aspx?iid=5680672&cid=4172&Rf-200=3&sh=0&pge=1&pgesize=36&sort=-1&clr=Blue&totalstyles=60&gridsize=3) They're super simple, but they'll match my earrings.  I'll also be on the grass all day.
[d0z843o] (score 3, diepte 1 OP) Those are cute! I wish all of these cute shoes weren't $90...
[d0z0h3r] (score 3, diepte 0) [These](http://www.theiconic.com.au/taura-jewel-t-bar-sandals-226646.html) are mine, not sure if I'll wear them or my 4" peep toe heels that are beautiful, but may kill my feet. I have a week to decide, as that's when the dress is altered. I can't decide!! :(
[d0z85un] (score 3, diepte 1) Ohhh I'm leaning towards these!  There is a pair on the BHLND website that are very similar and I love but are a little too pricey.  My MOH sent me the link to these from a different site at a much cheaper price so I think I'm going to pull the trigger soon!
[d0zbp1y] (score 3, diepte 0) I am 99% decided on these - https://www.katespade.com/products/keds-for-kate-spade-new-york-glitter-sneakers/S287693GF.html
[d0zd29y] (score 3, diepte 0) I helped the bride bedazzle her own flats. [Here's a pic of them on top of her faux fur stole](http://imgur.com/04CAvm8) 


She got the plain lace flats from payless I think. Then we bought the white gems from Michaels or Hobby Lobby in 3 different sizes and the glue (we googled what glue to use, but I can't remember now). 


We started gluing the largest sized gems at random, just trying to space them nicely, then we went in with the medium, followed by the smallest. The bride tossed her shoes after pictures were done and spent the rest of the wedding barefoot, but the gems did stay on.


Edit: it was a super simple DIY that we had fun doing together. She had originally bought some fancy lace flats with jewels on them and discovered that they didn't fit, so she returned them, bought much cheaper and comfier flats, and then we tried to re-create the jeweled look she liked from the original flats.
[d0zhnek] (score 3, diepte 0) I'm wearing these! They are so comfortable and add a little sparkle. Gianni Bini $60 from Dillard's. http://www.dillards.com/p/gianni-bini-calla-jeweled-ballet-flats/505528055?categoryId=PDPZ2
[d0yy8tj] (score 2, diepte 0) I'm planning on wearing these in nude: http://www.amazon.com/UGG-Womens-Antora-Patent-Ballet/dp/B00X875HQE

I already own them in black and wear them to work daily, so I know that they are super comfortable.
[d0z9v5f] (score 2, diepte 1) Oh, these are wonderful! I might have to get some too!
[d10r9i1] (score 2, diepte 2) If you order them size down a half size because they run large
[d0yzsv4] (score 2, diepte 0) I just bought [these](http://www.zappos.com/product/8654150/color/606578) and I loooove them! They're very comfortable and are pretty flattering for the style considering I wear size 11. The patio we're having our reception on is paved brick and so incredibly uneven! I'm telling guests to not wear heels at all.
[d0z0sk7] (score 2, diepte 1) Those are so pretty!  I'm looking for something similar myself. :)
[d0z83kh] (score 2, diepte 1 OP) Those are cute and affordable. Do they have any cushion? Personally I'm all about comfort. Nobody will really see your shoes and what is the longest you have ever worn 4" heels in one go? Be honest with yourself!
[d0z1q5p] (score 2, diepte 0) I just bought [these](http://www.zappos.com/product/8660249/color/548137) in the Satin Gold color. They're not road tested yet but I am SO excited to wear them!
[d0z2dc8] (score 2, diepte 0) Those are my flats. They are a LOT sparklier in person :D

http://m.zappos.com/cole-haan-tartine-skimmer
[d0z2ire] (score 2, diepte 0) I got [these](http://www.promsugar.com/index.php/nina-pauline-gold-ballet-flats.html) - I have worn the same pair in other colors and they are super comfortable. I bought them from Nordstrom at the time for only $40.
[d0z82bz] (score 2, diepte 1 OP) Those are so cute! I would def buy them if they were only $40.
[d0z87qn] (score 2, diepte 2 OP) Would you mind sharing? :)

Also, I love your username because my email address has been easily_amused since high school. We dubbed my friends easily_confused and easily_paranoid.
[d0zaq08] (score 2, diepte 3) http://www.6pm.com/nina-pauline-black

Three different colors all different prices, but still cheaper :)
[d0zccp5] (score 2, diepte 4 OP) Thanks!
[d0zcbzy] (score 2, diepte 1 OP) Nice! I am putting those on my list. :)
[d0zbdxb] (score 2, diepte 0) I am wearing [these](https://s-media-cache-ak0.pinimg.com/564x/55/16/43/5516432a1f75a7ad93bdd4229d228726.jpg). I bought them on sale from American Eagle for $10 a couple of months ago and they are incredibly comfortable and cute. They are metallic gold which makes them a bit more dressy. I actually had to put them away because I want to wear them all the time.
[d0zgg03] (score 2, diepte 1 OP) Nice job! They look really good.
[d10i5rh] (score 2, diepte 2) If you want more detail about how we did it, just let me know! I can also ask the bride for more information, like what glue we used and where exactly she got the shoes. 


I know we used a toothpick to apply the glue to the backs of the gems before sticking them on. We wanted to use tweezers to place them but neither of us had any and we just had to carefully use our fingertips.
[d10tlth] (score 2, diepte 5) I wear a 9.5, thank you so much for looking. I'm gonna find a pair, I swear!
[d10yugy] (score 2, diepte 7) Awesome!! Thank you so much anyway! I'm off to dsw this weekend to hunt!
[d0zdu99] (score 2, diepte 0) [I bought these](http://i.imgur.com/o6eQ55Z.jpg), and loved them because they will match the rose gold sequins in my dress perfectly!

However, my mom said that "they are not bridal enough" and she wants to buy my more "bridal looking shoes". So I was looking at [these ones](http://i.imgur.com/icAkPhm.jpg)

I like my original ones though, they were only $10, so I feel like I got to stick it to the wedding industry by getting something to wear for my wedding for so cheap.
[d0zkupy] (score 1, diepte 1) I have them in a burgundy color - I didn't know they had them in black or nude!!!  I might be adding to my shoe collection now :)
[d0yyfjj] (score 1, diepte 0) I bought [these](http://2.bp.blogspot.com/-EivgMvYkn48/VWZRjToIFZI/AAAAAAAAJIY/rlq-R7rQjhc/s1600/double-take%2Bsandals.JPG) last summer from Target, and I'm not 100% sure on them yet, but since I have them already and they're broken in, I'm considering them. I don't have a dress yet, so it's hard to be sure!
[d0yyiip] (score 1, diepte 1 OP) I have been looking at similar styles, but the thin leather sole looks like it would be uncomfortable after a while. It's not?
[d0yz47j] (score 1, diepte 2) Oh, I'm sure it probably will be. I did wear them as a guest to a few weddings last summer and did OK, but then again your own wedding day is a lot more involved than simply attending someone else's. I guess I sort of accepted that I'll be beat at the end of the night regardless of what's on my feet, but you very well might want to look for something with more support.
[d0z8691] (score 1, diepte 3 OP) Thanks. I'm obviously planning on keeping and wearing my shoes after the wedding so I'm trying to avoid those thin leather soles. It makes me feel like I'm pounding my whole body into the pavement.
[d0z84pl] (score 1, diepte 1 OP) Can't go wrong with ballet flats.
[d10uxs8] (score 1, diepte 3) Very good to know. thanks!
[d0z060x] (score 1, diepte 1) Oh I like those! Just dressy enough for a wedding, but also very wearable for another time!
[d0zgyr6] (score 1, diepte 5) You're welcome! Also so funny about the username!
[d0z7rwe] (score 1, diepte 0) Not married yet, (eight weeks and five days!!!) but I bought [these].(http://www.shoes.com/womens-walking-cradles-sleek-white-p2_id429350) Pretty and white, and super comfortable!
[d0zcezd] (score 1, diepte 2) Just an FYI, they do run a little large! I had to exchange for a 1/2 size smaller than I usually wear.
[d0ze5e7] (score 1, diepte 1) Those are amazing.

I have nothing else to say about them, they are just amazing and I love them, haha.
[d0zhfcg] (score 1, diepte 1) THEY EXIST.

I linked to plain white keds, but the white version of this is literally exactly what I was planning to do to them myself. I thought they just had the silver sparkle version. :D
[d10bjxn] (score 1, diepte 1) Omg. These are basically my dream shoes. I'm so excited about this!!!
[d10jg5z] (score 1, diepte 3) If you could ask her for the brand of shoes that would be AMAZING. I'm pretty sure I even have some of those little crystals and the glue in my horde of crafting supplies in my basement, too. I seriously, seriously love those shoes!
[d10kys2] (score 1, diepte 4) They are American Eagle Outfitters brand and she got them from Payless. I looked on the payless website and they don't seem to have them anymore.. What size are you? ;)


I also found a behind the scenes picture [here](http://imgur.com/XIdT1dD) you can see the glue we used, the toothpicks everywhere, and the brand logo on the shoebox.
[d10x8dj] (score 1, diepte 6) Oh shoot, this bride was a 10.5! So close. ;)


There are some great lace flats available at DSW ([these](http://www.dsw.com/shoe/jellypop+happy+ballet+flat?prodId=350222), [these are the ones we were trying to recreate actually](http://www.dsw.com/shoe/zigi+soho+hypnotize+ballet+flat?prodId=322951), and [these](http://www.dsw.com/shoe/cl+by+laundry+samantha+flat?prodId=350368))
[d0ze7gy] (score 1, diepte 0) [I like Keds.](http://www.keds.com/en/champion-originals-leather/14090W.html?dwvar_14090W_color=WH45750&from=QuickView) I haven't decided if I'm going to leave them plain or cover them with white glitter sparkles yet, but that's the shoe. Comfy. Practical. Won't increase my chances of falling on my face as I walk down the aisle.
[d0zgj7d] (score 1, diepte 1 OP) Haha. Keds definitely look like the best middle-of-the-road option when it comes to price, comfort, and design. If I go close-toed it will definitely be Keds.
[d109tqc] (score 1, diepte 0) I'm just bought these! http://www.dessy.com/accessories/lace-bridal-ballet-flat/#

=== THREAD 4ufvjc ===
SUBREDDIT: r/weddingplanning
DATUM: 2016-07-25  SCORE: 15  REACTIES: 50
TITEL: Can I see everyone's shoes?
POST (source_id=post):
I'm about 6 months out and I still haven't found my shoes. I need something that's low or a wedge because I have flat feet, and I also don't have a lot to spend. Where did you get your shoes?

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[d5pdhou] (score 9, diepte 0) [These](http://www.modcloth.com/shop/shoes-flats/study-buddies-flat) adorable bastards.
[d5pdhkf] (score 6, diepte 0) Because of the length of my dress, I have to wear flats, so I'm going with[ these pretty sparkly flats from Modcloth](http://www.modcloth.com/shop/shoes-flats/above-and-beau-monde-flat-in-silver).
[d5pe6iv] (score 6, diepte 2) Hey! Yes! I have [my dress](http://www.allurebridals.com/products/2701)! We have the venue booked, and the caterer selected. I'm making my own flowers and I'm gradually working on that. I've DIYing a lot, so I'm quietly working on a lot of it. FH and I went for him to go to Joseph A. Banks today to get fitted for a tux and the guy there was like "you're getting married October of *next year*?!" I just wanted to see him in a penguin suit. 😆 I've been obsessing over invitations and Save the Dates even though invites won't go out for another year. What about you? What are you planning currently?
[d5pehgx] (score 6, diepte 0) I'm thinking of getting [these](http://ts.townshoes.ca/store/townShoes/en/Categories/Women%27s/Flats-Casuals-%26-Comfort-Brands/Sporty-Flats/Encore-Love-Smoking-Loafer/p/131501642)! What does everyone think?
[d5pcjxj] (score 5, diepte 0) http://imgur.com/qK7QsFo

Zulilly and they were about $20
[d5pgs32] (score 5, diepte 1) I'll be perfectly honest, they're too cheesy for me with the words.  But if you like them go for it!
[d5pleuu] (score 5, diepte 0) [These lovely things!](http://www.modcloth.com/shop/shoes-heels/the-zest-is-history-heel-in-glittery-gold)

I may have to find something to wear later but I'm so stoked on these. Such glitter!
[d5pyjzd] (score 5, diepte 0) I just bought [these](http://www.davidsbridal.com/Product_dyeable-wedge-peep-toe-with-rhinestone-ornaments-kelseywhite_bridal-wedding-shoes) two days ago! Super comfy, and a bit more wedding-y than the sandals I was originally planning to wear.
[d5pd3s1] (score 4, diepte 0) [Ceremony shoes] (http://shop.nordstrom.com/s/jimmy-choo-abel-pointy-toe-pump-women/3426524?origin=category-personalizedsort&fashioncolor=LIGHT%20BRONZE) and [Reception shoes] (http://www.aldoshoes.com/ca/en/women/new-arrivals/c/101/STATES/p/47695874-42)
[d5pdgpn] (score 3, diepte 0) [Comfy white wedges](http://www.bocshoes.com/Product/BOC/Womens/Schirra/White/Color)
[d5pe86o] (score 3, diepte 0) [These babes](http://m.dsw.com/shop/product/dsw12prod7700017?colorCode=710&widthCode=M&frame=01)
[d5pjk4k] (score 3, diepte 1 OP) That link isn't working for me for some reason
[d5pllpj] (score 3, diepte 0) I'm not one for rhinestones, but [these] (http://www1.macys.com/shop/product/inc-international-concepts-katyah-lace-pumps-only-at-macys?ID=2485249&CategoryID=13614&LinkType=#fn=PAGEINDEX=2&sp=2&spc=306&ruleId=&slotId=106) won me over.
[d5pefp3] (score 2, diepte 3) Oh my goodness your dress is stunning! I haven't done much of anything :( our venue is booked. I'm planning on going dress shopping soon, I may have found my shoes but I can't decide whether I want to wear heals (I never do, but I'm only 5'0"). FH has his suit already and I'm working on finding my bridesmaid dresses. 😅 I too am obsessing over save the dates and I think I'm going to use vistaprint for them. Our venue is having a bridal expo in September so I want to wait to book anything (photographer, DJ, caterer) until I go to that.
[d5pei4j] (score 2, diepte 4) Thank you so much! I'm very excited about the dress. We are using Vistaprint for our Save the Dates, also. What city/state are you in, if you don't mind me asking?
[d5pi1u3] (score 2, diepte 1) I love them! If you have a long dress they will be covered by the dress most of the day so the words are a cool surprise you can show off!
[d5pf7af] (score 2, diepte 0) I have two pairs of shoes, one for the ceremony until however long i can handle them and one for the reception. My ceremony shoes are [this ones by Steve Madden](https://goo.gl/images/DLHznP) and my other shoes are Keds from [the Kate Spade collab](https://goo.gl/images/hnJG4q). I am in love with both shoes and I know for sure I will wear them a lot after the wedding. Now I just need to wait 3 weeks to wear them!
[d5pfnq3] (score 2, diepte 0) [These!](http://www.zappos.com/nina-vinnie-ivory)  With the ankle strap they're surprisingly wearable
[d5pvy2j] (score 2, diepte 2) Oops! how about this: [http://etsy.me/1VaUqpA](http://etsy.me/1VaUqpA)
[d5pp4sj] (score 2, diepte 1) I love these!! Have you purchased yet? How do they fit?
[d5pwt1q] (score 2, diepte 2) Yes! I find them fairly comfortable although I'll need to get a little insert to make up the size difference. They're half a size too big on me 😁

They are super tall but have a dramatic incline/arch and there isn't much padding at the balls of the feet. I actually need to start wearing them around so they're broken in!
[d5pzet3] (score 2, diepte 1) My wedding is in four days and I bought my shoes yesterday lol! 

Macy's had a BOGO sale on clearance shoes and I got two pairs that I have to decide between: [Silver](http://m.6pm.com/report-roth-silver?gclid=CjwKEAjw8da8BRDssvyH8uPEgnoSJABJmwYoZ_ETwF1uWUsN2OZdY9nigOgFXv51azNXK6528EqRQhoCbM_w_wcB&zhlfid=139&kpid=37741083&ef_id=Vg4ffgAAAUqEKKCr:20160725141415:s) or [Red](http://m.macys.com/shop/product/karen-scott-estevee-sandals-only-at-macys?ID=2941085&CategoryID=55753) (dress is red/rust).
[d5q0vbg] (score 2, diepte 2) Oh I love those how beautiful and congrats!!
[d5q3mp4] (score 2, diepte 0) Just won the auction for [these Pradas](http://i.imgur.com/gkR48Oq.jpg) Saturday night!!! Prolly gonna need something comfier for reception since I'm kinda a wuss when it comes to heels, but also my skirt is really long  (and I'm even tall, so wtf?) so I'm walking a fine line between being able to stand up and tripping myself.
[d5q68oy] (score 2, diepte 0) I have [these](http://www.betseyjohnson.com/product/BETSEY-BLUE/All-Betsey-Blue/SB-STELA/pc/3905/sc/3985/236714.uts?selectedColor=CHAMPAGNE) for the ceremony. And [these](http://www.keds.com/en/keds-x-kate-spade-new-york-champion-glitter/14126W.html) for the reception. The only issue is the height is so different between the two I may need to change the first ones to something a bit lower. They are so cute but I can't last in heels that high.
[d5pec75] (score 1, diepte 1 OP) Those are super cute! Thanks for sharing
[d5pd5wz] (score 1, diepte 0) [Super comfy] (http://www.dsw.com/shoe/unisa+luci+flat+sandal?prodId=348396&productRef=CROSS:)
[d5pdm2u] (score 1, diepte 1) Hi almost date buddy! I feel crazy for planning so early- can you tell me how much planning you've done if that doesn't seem weird? Have you gone dress shopping yet?
[d5pepmk] (score 1, diepte 5) I'm in Atlanta, GA!
[d5pes7e] (score 1, diepte 6) Not *too* far from us in Orlando! ATL is a **gorgeous** city, and I'm sure your wedding will be amazing!
[d5pfd97] (score 1, diepte 7) Thank you so much! Orlando is beautiful also! Happy planning!!
[d5pj72q] (score 1, diepte 1) I'm getting the blush Steve Madden ones as well, so beautiful!
[d5pk1av] (score 1, diepte 2) I would say get them ASAP if you have small feet. I am a size six and it took me forever to find a pair in the blush in my size!
[d5pliq7] (score 1, diepte 3) Oh no! Thanks for the tip I'll get on em :)
[d5q63f9] (score 1, diepte 1) I have the same Kate Spade ones. Those are my dancing shoes. I can't wait to wear them even after the wedding.
[d5phjbq] (score 1, diepte 0) Just got my [shoes](http://www.modcloth.com/shop/shoes-heels/take-a-stride-with-me-wedge-in-flamingo) the other day and they are so cute and comfy!!
[d5pi4h6] (score 1, diepte 0) [Greek leather sandals from etsy](https://www.etsy.com/transaction/1167607427?campaign_label=transaction_buyer_notification&utm_source=transactional&utm_campaign=transaction_buyer_notification_010170_10529880387_0_0&utm_medium=email&utm_content=&email_sent=1468930594&euid=0HsigehhfpC2xzUz9S9MLwPqwyM4&eaid=79357161&x_eaid=f6ea0f1f46) Hope they're comfy! I'll find out soon....
[d5pk7yf] (score 1, diepte 0) [These](http://imgur.com/5Fyr01v) are my shoes! The flat ones are Bobs by Sketchers, and suuuuper comfortable because they're memory foam! I think they were under $50.
[d5plbpt] (score 1, diepte 0) I also have really flat feet, and am getting married on a gravel surface to boot. I found [exactly what I wanted](https://www.freepeople.com/shop/cyndi-block-heel/) at Free People (in lavender).
[d5pm4gs] (score 1, diepte 0) Lol still? I just got mine and the wedding is only 3.5 months away!!
[d5prnte] (score 1, diepte 0) I have these coming in the next few days! 

https://www.amazon.com/gp/aw/d/B00JA5KLNC/ref=ya_aw_od_pi?ie=UTF8&psc=1
[d5pv2zh] (score 1, diepte 0) When I went to DB I fell in love [with these](http://www.davidsbridal.com/Product_glitter-peep-toe-wedge-wendie_wedges), and so long as they go with whatever dress I pick I'll probably get them! :)
[d5pxxnh] (score 1, diepte 0) I bought blue heels at DSW and dressed [them](http://imgur.com/a/R0Pvo) up with shoe clips.
[d5pzjwn] (score 1, diepte 0) I went to DSW. I am also having a winter wedding and was considering booties but opted for these [sandal/heels](http://www.dsw.com/shoe/kelly+.and.+katie+debby+sandal?prodId=362432)
[d5pzy55] (score 1, diepte 0) I wore [these](http://www.dsw.com/shoe/kelly+.and.+katie+isabel+pump?prodId=dsw12prod5960075) in cobalt blue and I've worn them many times since. They look great with a little black dress and a cobalt blue scarf.

They were comfortable heels and I wore them all night. I had a short dress, so my legs needed a heel to really make them pop.
[d5q01qd] (score 1, diepte 0) Not the style you're looking for, but I wore a pair of [Anne Klein Obelie](https://s-media-cache-ak0.pinimg.com/736x/01/b9/0a/01b90a7f68f4c6f164a903f931436bdd.jpg)s.  I think they were $60 or 80.
[d5qktj3] (score 1, diepte 1) I love your shoes! To be honest, I don't think they will be too uncomfortable because they have a clunky heel. :)
[d5qkxgs] (score 1, diepte 2) Well, that's the hope!  :)  I just don't wear heels hardly at all. I may just have to practice with them a lot.
[d5pvtww] (score 0, diepte 0) I haven't bought them yet but I'm planning on [these](http://www.keds.com/en/keds-x-kate-spade-new-york-champion-glitter/14126W.html) in silver!

