# Label-batch batch_0196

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
Schrijf het resultaat naar `batch_0196.labels.json` in dezelfde map, als JSON-lijst:
`[{"post_id": "...", "label": {...ThreadLabel...}}, ...]`, één item per thread
(3 threads: 66boc3, 1g0at9b, 177s2vv).
Importeer daarna met: `python -m vocscraper import-labels`

=== THREAD 66boc3 ===
SUBREDDIT: r/running
DATUM: 2017-04-19  SCORE: 129  REACTIES: 53
TITEL: Just Put On Your Shoes
POST (source_id=post):
Hi all,


I've been somewhat of a lurker on this sub, I haven't posted very much, and that is just because it makes me nervous. But, I thought I would share with you all a mini breakthrough that I've had, sorry if it's been said before, I'm sure I'm not the first to think of it.


First off, I have been struggling with depression for a few years, and sometimes it's really difficult to just do average things. I'm a college student, so that means sometimes I just felt that there was no strength in me to even go to class. I picked up running about a year ago, but I was not able to keep consistent with it, and became discouraged once I developed plantar fasciitis. 


I have since then been struggling to get back into running consistently, because I know I love and need it, but the motivation just wasn't there. I realized a few days ago, that I don't have to fight the lack of desire to go for a run, I'm just looking at it through the wrong lens.


I can just put on my shoes. I can put on some shorts, maybe a long sleeve shirt depending on the weather. 
I'm not going for a run, I'm putting on my shoes.
I'm not going for a run, I'm just changing clothes real quick. 
I'm not going for a run, I'm just going outside with my phone and headphones. 


I realized that what was so hard to get past was nothing physical, but just being afraid of the concept of running, because running is difficult sometimes, and what if my leg hurts, or what if I look stupid and run really slowly because it's been so long, and maybe I'll never be good enough so why even bother trying again? I'll just feel like an idiot and run really slowly. I don't want to deal with that, I already feel awful about myself, why put myself through that? 


This mentality is really what I was fighting, not a lack of desire or means of running. 


I ran two consecutive days in a row, and I don't even feel like it was difficult, because I didn't really go for a run, I just put on my shoes. I know, two days in a row, that's basically nothing to a lot of you guys, and I'm sure I'll never be half as good as most of the people on this subreddit, but it's really meaningful to me because running helps with my depressive attitude and issues.


So to anyone who is struggling with consistency or motivation, or who is scared at the idea of running, don't worry about going for a run. Just put on your shoes.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[dgh6nuo] (score 43, diepte 0) Welcome!  
>I know, two days in a row, that's basically nothing to a lot of you guys, and I'm sure I'll never be half as good as most of the people on this subreddit.  

Part of your motivation should be to remove that thought process. Two days is more than zero. Also don't compare yourself to others here, that's a good way of demotivating yourself.
[dgh8pu9] (score 28, diepte 1) Don't compare your *mileage* to others here. Do compare your attitude and outlook, and realise that everyone in this sub wants you to succeed.
[dgh77tf] (score 21, diepte 0) Thanks for making this post! It's important that lurkers speak up and there's no need to be shy about it.

With that said, *this* has been my go-to procedure/suggestion for years when I respond to people who seem to be lacking the motivation or I'm struggling myself.

I've always found it so profoundly motivating to just put on my running clothes and shoes if I am struggling to get out the door. And you're right, it's the notion of perceived effort that holds us back. Putting on your gear/shoes is pretty much like opening the door. You can't get from A to B when there's something blocking the path and you can't get out for a good run when you're not suited up properly. It's amazing what these little discoveries can do for us when we need help.
[dghcyui] (score 13, diepte 0) Running has helped me so much with my anxiety and depression, though I've also been so deep in the muck that it didn't help at all. I signed up for a step aerobics class once, because I knew my depression was bad and that "exercise helps," (this was before I really started running) and when I think about what I must have looked like, at the back of the class, going through the motions with all the verve of a floppy marionette, leaving as soon as it was over and not talking to anybody, I feel bad for Old Me. Old Me needed more than just exercise to get herself out of the muck.

That said, running has helped/is helping Current Me SO MUCH. I think it of more as a bulwark against the muck creeping up on me, not a treatment in and of itself. It gets me outside, it gets me hanging out with my dog, I'm proud of myself and how far I've come. It's increased my confidence in myself and my ability to learn and do new things. I'll never be a person whose times will impress people, but the fact that I have times at all, that is impressive to me. The fact that I've been running long enough that I can compare 2015 race times to 2016 and 2017 is amazing. 

Here's to lots more days of putting on our shoes. :)
[dgh9eav] (score 10, diepte 2) That is what I meant, mileage, speed, etc. 99% of the users here have a good attitude.
[dgh7n0g] (score 8, diepte 1 OP) Thanks for being such a welcoming community! 

I figured I wasn't the first to come across the issue of perceived effort, as you put it, but I'm incredibly happy I did, as I'll be putting on my shoes again tomorrow after class, and for the next several days afterward!
[dghbfs9] (score 8, diepte 0) Thanks for the post, it's something I need to remember many times as well!

Finding the ways to trick your own mind is such a good way to make meaningful change in our lives, and I wish I would do it more often.

Like others have said, don't compare yourself to others, run for you.  Running helps me immensely to manage my depression.  It helps me work out problems and for whatever reason, is time I take for myself that I don't feel guilty about.

There's also some great resources over at r/eood (not nearly as big as here, but some great, great stuff).  I can't wait to read your continued contributions here!
[dghf1s8] (score 7, diepte 1) I can understand that sentiment very well when so much of this subreddit is "Look at me achieving shit". For most of us this brings out something competitive, "hey cool, she ran a BQ, that's so cool, I want to do that too" but I can imagine someone reading the same race report and thinking "jeez you said that running 55 miles a week wasn't enough and you needed to up that to 70 and you ate plant based for a year and you foam rolled your whatever every two hours? I can hardly motivate myself to go to class!".
[dgh6qrv] (score 6, diepte 1 OP) Valid point. Thanks! I'll try to keep those thoughts in check
[dgi3z9s] (score 6, diepte 2) > everyone in this sub wants you to succeed

Oh great, peer pressure, as if my stress level wasn't high enough already @_@
[dghbles] (score 6, diepte 0) 2 days in a row is still plenty! I would warn that running multiple days in a row can be a little taxing on your legs so try to space them out where possible! I'm exactly the same, I suck at waking up and getting out there, but once i'm out there I rarely regret it.   >"I'll never be good enough", Remember that the only person you're running against is yourself, so long as you're out there putting your effort in you're doing better than the voice in your head that said you couldn't do it or that you wouldn't go.
[dgi0pcp] (score 6, diepte 1) I've also been so deep in the hole that running consistently didn't help. I was just forcing myself to do it because I thought I should. It's nice to hear someone say that running can't fix everything. It definitely helps for a lot of people and might have helped me more than I knew but exercise is not the sole solution to mental illness. 

I will also say that as someone who ran while extremely depressed and who has continued as I got out of that hole, I have grown to love running again. Every once in a while I head out and think "this feeling is why I do this crazy thing to my body 6 days a week".
[dghycgz] (score 6, diepte 0) The last year has easily been the worst of my life. Running has helped me a lot. Sometimes all that matters is getting out the door. One thing that has held me back lately is when I don't wake up as early as I want to. 
"Oh, it's already 6:30? Now I don't have time to do the ten miles I wanted to today."
But I can still get out there and do four. Running is a beautiful thing when you do it for yourself. It doesn't matter what anyone else is doing as long as running helps you.
I like your post. Thanks.
[dgi6266] (score 5, diepte 2) Also, there are indeed people of varying levels here; I usually find a couple posts in the stickied threads from people around the same training level as me to share a commiseration upvote with.
[dghabpa] (score 5, diepte 0) Shoot, 2 days in a row from basically no base is way more impressive to me than a sub-elite/ultra guy doing 50 days in a row. Way more difficult hurdle to clear, keep it up!  My whole athletic career is one of mind games much like the one you describe here. Whatever gets you out the door and on your way!
[dgheou8] (score 5, diepte 0) > maybe I'll never be good enough so why even bother trying again? I'll just feel like an idiot and run really slowly. I don't want to deal with that, I already feel awful about myself, why put myself through that?
> This mentality is really what I was fighting, not a lack of desire or means of running.

Have been through depression, I totally get that. Here's to being able to think the thoughts you want to be thinking :) Glad you've found running as a way to help.
[dgiky5f] (score 5, diepte 0) If I'm feeling unmotivated but know that I NEED to go for a run, I just go up to my dog and mumble, "wanna go for a run?"

He will then absolutely hold me 100% accountable because he will not stop dancing and barking until we have gone for said run.
[dgi6yqh] (score 4, diepte 2) Life rule #1: Don't believe everything you think
[dgh8dk9] (score 4, diepte 0) Congrats on the 2 day streak :-) I sometimes put on running socks and wear them all day before getting out for a run in the evening. But it never fails to get me out the door. Thanks for posting!
[dghan2v] (score 4, diepte 1) Lol, I sometimes wear my running bra all day. It makes my chest look like a loaf of bread but it helps to go running after work.
[dghd6wt] (score 4, diepte 1 OP) I'm hoping that me from before I realized my mental block is Old Me and that from now on I can be constantly improving as Current Me! 

I remember I was dying to run a half marathon when I was running before the mental block, I'm hoping I can eventually have times to compare for those types of races. It'll likely be a long time before I can do that, but if I keep putting on my shoes I'm sure I'll get there!
[dgiieyv] (score 3, diepte 2) "You do you"
[dghkljx] (score 3, diepte 1) > Also don't compare yourself to others here

One of the reasons I like this sub is viewing the training of people who are much better than me, if anything I find it inspiring! I realize this isn't for everyone though :)
[dgisoqt] (score 3, diepte 1) Indeed, it's best to compare oneself to one's past self. Not being better than person X doesn't mean anything. Being a faster, healthier, happier person than you were a month ago, a year ago etc. means a whole lot.
[dghjj9b] (score 3, diepte 1) oh wow I had never heard of this sub either! thanks for the tip
[dghbv19] (score 3, diepte 0) Also, r/barefootrunning welcomes you.
[dghe4zq] (score 3, diepte 2) You can totally do a half marathon race. My first half marathon time was 2:33, and I think the race's time limit was 4 hours before they started closing the course. As you get more in the habit of running, the miles start accumulating, and you'll surprise yourself with how far you can go.
[dghjhl5] (score 3, diepte 0) Welcome to the community and thanks for posting, I think a lot of us around here have those days where we really just need to put on our shoes and not worry about what comes next.

I started a new position today at work, which is great, but I have to get into work an hour earlier every day than I did before. On top of that, I took almost 3 weeks off from running because of some foot pain. Over those 3 weeks of not running, I got into the habit of hitting the snooze since I didn't have to run before work. I knew I'd have to get up SUPER early today (well, earlier than I've been used to) and I was a little worried about finding the motivation to get out of bed. I slept in my running clothes. Not to save time, just to give me that little extra motivational edge.
[dgij5bv] (score 3, diepte 0) Excellent post. This is actually exactly how I got back into cycling a few weeks ago. I was thinking "Yeah it'd be nice to start riding again but I don't really have the time, and my tires don't have air, and I can't even remember where my shoes are, and I don't want to get run over by a car, etc etc etc". But then for some reason I decided to air up my tires and find my shoes and that turned into "I'll just go for a quick stroll". Fast forward to now, I'm riding more than I ever have and I couldn't be happier about it.
[dginrjl] (score 3, diepte 0) I like this attitude. Think I need to keep this in mind, as I'm facing more or less the same mental battle. Thanks, friend.
[dgi9gl9] (score 2, diepte 1) Agree with this point. From my perspective I try to focus on the positive by telling myself 'anything is better than nothing' and this probably as true for running as it is most things in life that you wish to progress in. The aim should be to just keep moving forward, even if that's in tiny increments, you'll get there eventually if you keep moving forward, you won't if you stop. One of the core motivation issues I've faced in the past is wanting to run well or improve myself every time that I run. In my head that used to equate to needing to feel 100% and trying to find the perfect time to run before going out for a run, which obviously meant running days were few and far between. Now I try to focus on why I run (to be outdoors, to feel like I'm being healthy etc.) and how I feel after running (positive, more alert, healthier, happier). This mind frame has for me reduced the 'stress' I used to feel towards running and I'm running more than ever at the moment. My caveat to all of this is that I've learned that be far my biggest motivator is paying for a race ahead of time and setting an achievable time to run it in and finding a program that will help me achieve this goal time - this helps on the cold and wet early mornings when I'm sometimes feeling very average and I don't feel at all like getting out of bed to run. Keep the 'Just Put On Your Shoes' attitude up if it's working for you, at the end of the day running is a hobby to most people, so doing it should bring you happiness and joy or else why are you doing it? Good luck with your running!
[dgiz63o] (score 2, diepte 2) Just don't overdo it! You need rest too, because you can only keep putting your shoes on if you stay healthy.

(If you meant that literally. If you were just commenting on your future general attitude, nevermind.)
[dghaelp] (score 2, diepte 1 OP) Thanks for the kind words!
[dghbi9t] (score 2, diepte 1 OP) I had never heard of that sub before, they just won themselves a new subscriber!
Thanks for the kind words and advice!
[dghbp5x] (score 2, diepte 2) I forget how I stumbled on them, but I check in a few times a week to see what's been posted.
[dgivr9i] (score 2, diepte 1) thanks for the sub recommendation, definitely subscribed
[dghc0d8] (score 2, diepte 1 OP) I've been super tempted in the past to try barefoot running, but I have rather large leg length discrepancy. ~1 inch, just a bit less than that. Would that change anything should I try barefoot running? I always figured it would put too much strain on one leg because of that
[dghd8n9] (score 2, diepte 3 OP) I'll certainly do that! Thanks for your advice
[dgi0dba] (score 2, diepte 1 OP) Thank YOU. I can do nothing but benefit from your thoughtful words.

I'm sorry you've been having such an awful year though! 

Just know that there are people (albeit strangers like myself) that look up to and respect people such as yourself. I hope things get better for you soon!
[dgi1urm] (score 2, diepte 0) I struggle with depression too. I recently had an issue where I couldn't take my medication for over a week cold turkey. 

I so, so wanted to run but I felt totally incapable of moving yesterday so I kept Netflix going and my kids woke from nap and watched with me. 

Today I still didn't have my rx but I had my group workout and despite having an emotional meltdown I got my butt working out and talking with the group and got some good venting and exercise at the same time. 

Since then I've gotten my rx and that alone has helped ease my anxiety and therefore depression a ton. Not enough to go running today but I'm hoping tomorrow I can manage to get on the treadmill and get back to training. 

So long story short... I totally know what you mean and feel like. It can be so incredibly depilitating. And just thinking of lacing up can be hard. Today I was so close to not going to workout but I'm so glad I did. I know it's hard to believe in the middle of it all but almost 90% of the time when I workout it does make me feel better. 

So keep running. Don't compare yourself to others. Just work on you. When I started running again a few years ago I ran my first 5k at 39 min. This year I ran a 27:42! If you keep it up you'd be surprised at what you can do.
[dgi6lfy] (score 2, diepte 0) > I just put on my shoes.

I just throw my gear in the car and drive to one of my regular trails. The rest happens automatically.
[dgidx1p] (score 2, diepte 0) goood for you, I´m determined to go for a run in the evening after a month of "f**kit, it´s too cold/ too late/ too hot/ I´m too tired/ too busy" state. the biggest part is to actually get in the running clothes+shoes and go down the flat :D
(11 reacties met lagere score weggelaten)

=== THREAD 1g0at9b ===
SUBREDDIT: r/AdvancedRunning
DATUM: 2024-10-10  SCORE: 66  REACTIES: 53
TITEL: Accidentally fixed my form with plated shoes
POST (source_id=post):
Just had something interesting happened that I wanted to share. For context, I’ve had tight hips for as long as I can remember. Since I started running ~8 months ago, my right hip has been a recurring problem, especially after faster runs. Stretching and strengthening wasn’t helping.

Recently, I’d been getting tantalizingly close to a sub-20 5k, running 20:03 in a parkrun two weeks ago. I figured plated shoes might give me an edge and bought a pair for a race last weekend expecting to go slightly sub-20. First run in shoes, they *really* aggravated my hip. I’d meant to do a temp, but hip hurt so much I just couldn’t. Cut the run short and slow jogged home. I was going to return the shoes but decided to try them again for a tempo run. It’s like a switch flipped in brain. I noticed my form changed to avoid the pain. I realized I was running faster for less effort than I was used to. Thought it might just be the shoes, but I noticed that not only did my hip not hurt, I could feel my glutes getting tired, which I wasn’t used to. I ended up running 19:05 in the race, a 58 second improvement in one week. No taper, negative split. Had I been expecting to run at that pace, I probably could have finished 10-20 seconds faster.

I decided to test today whether the difference was all in the shoes, or in my actual running. I went for threshold intervals in my trainers. The form changes stuck and now seem automatic. I ran at ~6:40 pace, which previously felt properly hard. It was still hard this time, but much more relaxed and my heart rate was a good 10bpm lower than previous (recent) runs at this pace.

My hip also hasn’t given any problems since that second run in the plated shoes, which has to be a record. All in all, pretty happy with this development and feeling much better about my upcoming half.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[lr7gcu6] (score 121, diepte 0) That’s awesome to hear it’s helping you get those bigger muscles firing, but be careful. There’s no such thing as free lunch with form changes. If you suddenly start using muscles/tendons in ways you’ve never used them, you’re bound to deal with issues. 

I’ve been certified through a PT clinic for gait analysis for 4 years, and one of the things that’s become clear to me is that you can’t expect to change biomechanics without addressing the reason for that motion first. You’ve found an effective way to cue more efficient movement, but your body still isn’t necessarily ready for it. To make it permanent and reduce your injury risk, you gotta make sure you’re addressing what caused you to be less efficient in the first place.

As tempting as it may be to run in plated shoes daily, you’ll be much better off rotating them out with something more flexible/less bouncy. If you do decide to wear them on a regular basis, make sure you’re strengthening that posterior chain so you’re ready to handle the super stiff, super bouncy ride.

The only easy fix I’ve ever found in running is extra sleep. Anything else is gonna have a catch. Hopefully this is a step in the right direction as you prep for that half marathon though! Always exciting to make discoveries that help the journey like that.
[lr7gdra] (score 37, diepte 0) imo the speed improvement is more likely the fall weather (maybe some combination). Running form is one of those marginal gains type of things. but a 5-10 degree weather swing can make a huuuge difference. I'm glad to hear your hip pain is gone, so keep doing what you're doing and good luck in your upcoming half!
[lr7h5aa] (score 18, diepte 1 OP) Yes these are all good points. To clarify, I only used the plated shoes to try them out before the race, and during the race. It seems like the form changes have stuck regardless I what shoes I’m wearing now.

I do think you’re right that I should tread carefully. I do think that my lack of glute activation previously was more mental than anything, as by all accounts I should have strong glutes, I’ve been training them for years to try and deal with my hip issues. However it does seem like they’re not used to the load of running this way (or even walking, which seems to have changed too as a knock on effect). Probably should give some time before pushing too hard
[lr8ub73] (score 10, diepte 1) A bit off topic, but I'm happy to hear there is even such a thing as certified gait analysis. So many people do this "analysis" at stores while their actual job is to sell the shoes they need to unload. 

My typical advice is to ignore these sales people because most of them have no idea what they are talking about. But maybe not I'll say "check if they are certified." Is this something offered to specified stores and associates or did you do it on your own? 

Sleep is always #1, but my other advice is to rotate different types of shoes and not wear the same model 100%. I have about 4 different pairs. It keeps the small leg & foot muscles from relying on one specific environment, keeping them all strong. 

I haven't seen studies on this, but anecdotally it seems to work for everyone else I've talked to that does this as well, and my PT thinks it's a sound approach.
[lr7tgdn] (score 9, diepte 1) I wouldnt call running Form a marginal gain. It obviously depends on how Bad the Form was before, but a better and more efficient running Form can have huge Impact.
Especially when the worse Form before Led to pain and Other Problems.
[lr7utal] (score 7, diepte 1) >There’s no such thing as free lunch with form changes. If you suddenly start using muscles/tendons in ways you’ve never used them, you’re bound to deal with issues.

Sounds about right here. I always think about this way even as a hobby runner. Call me cringe if you want, but I did my HM in my training shoes. I would refrain from *reevaluate* for using plated shoes until I see a tremendous level gain on myself.
[lr90hiv] (score 7, diepte 2) I feel a real difference especially half plus distances and i'm way slower than you.
[lr985jo] (score 7, diepte 1) I had a similar "woah, I'm feeling my glutes (mid) fatigue now" but the source was different...

I went to a VERY good PT for a hip issue, and he gave me a new warm up to activate my glute-mid prior to running.  It's frustrating/weird to all of a sudden have like a single muscle on one side all of a sudden be the limiting factor in speed/distance for a couple of months, but things are feeling good now.  Knees are feeling better too.
[lr90vvq] (score 6, diepte 0) > I accidentally set a 1 minute 10k PR in a training run that wasn’t all-out.

Something else is going on here besides shoes and form.
[lr8thj1] (score 5, diepte 2) That is fair, maybe I just have a pretty narrow experience with everybody I personally know having “eh good enough” form.
[lr7nmax] (score 5, diepte 0) Have you been to see a Physiotherapist? I have an Anterior Pelvic Tilt and if I don't keep up with my daily stretches or be mindful of my posture throughout the day, my ATP causes lower back and hip pain. 

At it's worse, my 'wonkiness' was causing one leg to compensate for the other when running, which meant that my glutes weren't firing and caused a lot of pain.

Sounds like the new shoes, are fixing your posture/running form. But it's worth seeing a Physio if you haven't already done so.
[lr7se7e] (score 5, diepte 0) I’m a bit confused I apologise? So using carbon plated shoes fixes your form, and this translated to when you wear non carbon plated shoes? 

Question for the advanced runners - what really helped you improve your form? I think mine is not bad, but a lot of room for improvement and I’m not sure only strides will help?
[lr91f7a] (score 5, diepte 1 OP) Glad to be of service
[lr8ufx8] (score 4, diepte 2) Your speeds are pretty good. You'd see a benefit from super shoes, I'm very very confident.
[lr9qajr] (score 4, diepte 4) I have a pair of endorphin speed 2s with 1000 miles and use my speed 4s/pro3s with >420 miles for workouts/longruns.  You don’t *need* to retire them, they just stop giving you the same level of energy return ~100 miles.  Esp Saucony the foam/cushioning continues be totally fine for 100s of miles
[lr7jwju] (score 4, diepte 1 OP) Thanks! Weather did play a part, it’s what got me close to sub-20 in the first place. However it has has been pretty stable in the last few weeks whereI live. I’d be more than happy with some more weather-related gains by next month though
[lr8k99o] (score 4, diepte 1) PT. As one of the top comments on this post said, my PT coaxed me into better form by helping me address strength and flexibility issues associated with my suboptimal form. The form improvements came along with that PT work. The only change to my running form that my PT had me address manually was my cadence.
[lr8rv13] (score 4, diepte 1) Strides, speed work generally, bit of weight lifting if you have the time/energy for that, get someone to film you running (don't look for perfection with this, you're not kipchoge, just check you're not doing something extremely obviously inefficient like massively overstriding)
[lr9285d] (score 4, diepte 1 OP) Yeah first paragraph is it. I guess it just caused things to click in my brain. I do have a history of sports injuries associated with running “incorrectly”, so I imagine my form for distance running was different.

I’m sure there are other ways my form could have improved. I’ve done PT in the past but always had trouble translating the exercises into my mechanics. I’d imagine I could have found a PT approach that worked for me though
[lr99fuh] (score 3, diepte 3) What’s the minimum level, in your opinion, would someone see significant benefits on the racing shoes?
[lrau1rj] (score 3, diepte 6) Okay, I'm surprised as I also consider myself plugged in, even though I'm not a physio/SC coach etc. Just the two that I can remember now, that are prominent would be Renaissance Periodization (Dr Mike) and Adam Meakin. Here's a critique by RP. [Youtube](https://youtu.be/4xuxFyS0Hls?si=wdm-iX484UQpyhcB)

Just one example that comes to mind is when he (Joel Seedman) talks about shoes and the foot. There were multiple times where he gravely misrepresented the science and evidence, and drew major conclusions that are not backed by science. Then guess what, he made a shoe that fixes those problems he just misrepresented! 

Also, I just went to look at Squat U on Youtube... Just by looking at the thumbnails, my god. So many red flags like "fixing posture", pelvic tilt etc. Stuff that just is, at the minimum misleading.
[lr9xtiq] (score 3, diepte 2) Research shows that conscious gait changes tend to make runners less economical as they haven't practiced the form, so they aren't used to it.


Humans like to look for associations, and chances are this was a lot of other things helping.
[lr90r7g] (score 3, diepte 1 OP) I have. I pulled my hamstring playing my college sport a few years ago, and had some lower back pain at some point. I was told in both cases it right hips and an inactive posterior chain in my movement mechanics.

I’ve been doing the same movements I was prescribed then, in addition to powerlifting as a hobby. The PT did help to some extent, but my issues never fully went away and I had a hard time translating the movements into my general movement mechanics
[lr9f9p6] (score 3, diepte 1 OP) Super shoes do make it difference but is that it’s not really quite that big. I also don’t think your form is really meant to significantly change from super shoes, I just happened to have bad form and somehow running in the shoes made it click. 

There are certainly more proper and predictable ways to improve your form
[lr91a5g] (score 3, diepte 1 OP) Saucony Endorphin Pro 3. Other than pre-race testing, plan to use them only for races and speed work
[lr9n89g] (score 3, diepte 1 OP) PEDs
[lrao7zr] (score 3, diepte 0) Funny, I just watched a video on this exact topic! 

https://www.youtube.com/watch?v=-pM4LvzQziY
[lrb2hjp] (score 3, diepte 1 OP) Yeah I agree, I have yet to see how this translates to strength training. I played rugby in college, so I’ve been strength training for far longer than I’ve been running, including strength training specifically targeted to fixing my mechanics. I was just never able to get the right mind-muscle connections. I’ll be seeing if that changed too
[lr93m03] (score 2, diepte 3) Yeah, I could tell there’s a difference as I made my 5k time a year ago on VF2 (assume we’re just talking about racing shoes), when I couldn’t imagine myself having that time, so we agree the real difference. 

However I’m trying to say I’m not sure if the time difference is worth versus the potential risk. As racing shoes have around 150 effective kms to retire, the *maximum* mileage to train with this pair is ~100km, which I’m not confident enough to tell if my form is adjusted to the shoe (well I’ve been running in Pegasus for thousands of km). So before confidently investing another pair of racing shoes, I need a well-informed decision.
[lr9h54z] (score 2, diepte 4) I'd say for shorter distance it almost doesn't matter. For the marathon you basically get one long run workout in them before a couple races of usage. But you have already experienced the difference and PR'd so it shows it also doesn't kinda matter if you need more time to get used to them.
[lr9c0lc] (score 2, diepte 2 OP) Great to hear! Maybe going to very good PR was the trick haha, I’m a broke student so I’ve only gone to maybe less than stellar university PTs
[lr9j2cp] (score 2, diepte 3) I got lucky and realized the Squat University guy on YouTube is actually in my town.  Guy is treating a bunch of Olympians who travel to him?  Yea I'll pay a little extra to know that I don't have to shop around to find someone good.
[lram352] (score 2, diepte 4) Squat U is very well known in the fitness community for spreading a tonne of misinformation. Just fyi
[lrao53s] (score 2, diepte 5) I'm decently plugged in, I have never heard that.  Do you have any examples of misinformation he has perpetuated?

I also would not/do not recommend anyone follow advice meant for someone else.  Hence my going to see him rather than just picking exercises he's demonstrated online and trying random shit.
[lraagw9] (score 2, diepte 2) What was the warmup?
[lracqlt] (score 2, diepte 3) McGill big 3 for core, side plank clamshells with a band, step downs, and off set walks ([YT Link Here](https://www.youtube.com/watch?v=34U81-LHk7k)).

Nothing super ground breaking or unique.  More focus on my core than I'd have expected, but turns out it was an issue stemming from my mid-back that was causing the hip trouble.  So that was necessary too allow my nerves to fire the glute properly too.
[lra16ys] (score 2, diepte 2) Hope the shoes are a fix for you.
[lr8ukgr] (score 2, diepte 0) That is awesome but like others said, be careful. I changed my running form in 2022 and about 3 weeks after the new form started, I gave myself a pelvic stress fracture which put me out for 6 months.
[lras5nh] (score 2, diepte 0) i think the lesson here is that you have opportunities for improvement by doing strength work
[lrawnsu] (score 2, diepte 0) Well... Are you going to tell us which shoes? I might go snag a pair.
[lr99oy4] (score 1, diepte 4) Honestly, no real minimum. But you'd notice the benefit more because with your 5k and HM speeds I assume you're pretty dialed in on your training and race paces, so a 2-3% jump in speed would stand out.
[lr9xkhl] (score 1, diepte 4) Impossible for anyone to tell you that, so any poster that claims they know is out to lunch.
[lrb3hjf] (score 1, diepte 7) Oh yea, the "fixing posture" video I completely skip over on there haha.  To me a lot of the thumbnails and stuff are just clickbaity, which isn't great admittedly, but in my mind that's an unfortunate business necessity.  Get traffic with clickbaity titles (like critiquing celebrity workouts because the celebrities drive clicks... for instance haha)

I also like RP a lot, and fully believe that buying 100% into one "internet celebrity's" advice is a terrible idea.  They tend to do really well within their narrow expertise and then get asked/pushed to go beyond that and don't want to say "I think" or even just straight up "I don't know".  That's something Mike does very well - keeps it simple and I love when he discusses the research with the people who are actually doing the research.  And he fully acknowledges that people respond differently to different training approaches.

Anyway, having gone through Horschig's evaluation process, he (in my opinion) did a very good job of being thorough with what \*I\* am dealing with.  He took his time, went in depth, didn't make assumptions and then went back to appropriate simple exercises that made sense.  I had another assessment done previously where I got a reaction from the PT when talking about my hip, but they just kind of ignored it and kept going with exercises addressing symptoms rather than looking for the root cause.  You'd think if I made a comment about something that made the PT give a confused look, they MIGHT ask some questions about it... They didn't.
[lrciipp] (score 1, diepte 7) I think you may have confused these people. I don’t think Joel Seedsman has any connection with squat university at all. I would argue Squat University preaches almost polar opposite approaches in terms of range of motion compared with Joel Seedman.
[lr7ooqj] (score 1, diepte 0) Wow super cool. This is the kind of thing I day dream about when running. I imagine things like if I could just magically change my form wouldn't it be cool if I couldn't suddenly run as fast as the elites, it hasn't happened yet for me and I already burned plenty of money on Alphaflys (which I'm definitely happy with but didn't magically change my form).

  
On the other hand a 58 second PB for you is about a 4.8% improvement. Not too far off Nike's 4% claims for some of their supershoes.
[lr7prsl] (score 1, diepte 0) Wow just be careful not to use much/rotate your shoes. What plated shoes you are using by the way?
[lr8ricq] (score 1, diepte 2) How does one find a good running-focused PT in their area?
[lrraeu5] (score 1, diepte 1) Stretching improved my form (a bit), but that was mainly down to my hamstring being so tight they were resisting me lifting my knee. Once I stretched them off, my knee drive improved dramatically.
[lrb448w] (score 1, diepte 1 OP) Huh, what would you know, this pretty much seems to be what changed. I think was previously trying too hard to pull my front leg forward instead of with my back leg
[lrc21xo] (score 1, diepte 1) That’s a great video. Such a fresh perspective.
[lrdsj34] (score 1, diepte 2) Lawrence has quite a bit of a "woo hoo guru" vibe, but his ideas are really great.

[This video](https://www.youtube.com/watch?v=X2MMqAvtcqI) really blew my mind, I once posted it on a few running subs and predictably got zero upvotes or maybe even downvotes for being a shill.
[lri9hk4] (score 1, diepte 3) Crazy coincidence, I was just watching this (again) yesterday!
[lrb2rmz] (score 1, diepte 1 OP) Saucony endorphin pro 3
[lrcieay] (score 1, diepte 0) I think you may have confused these people. I don’t think Joel Seedsman has any connection with squat university at all. I would argue Squat University preaches almost polar opposite approaches in terms of range of motion compared with Joel Seedman.
[lrfni5p] (score 1, diepte 0) From what I’ve heard running in plated shoes all the time can lead to knee issues so be careful.
[lr8njcz] (score -6, diepte 0) Thank you for a morning peace of nonsense. That made my day.

=== THREAD 177s2vv ===
SUBREDDIT: r/WaltDisneyWorld
DATUM: 2023-10-14  SCORE: 16  REACTIES: 53
TITEL: Blister relief and best shoes for plantar fasciitis
POST (source_id=post):
Welp, I’m in a bit of a pickle here. Went to Epcot yesterday and I guess my shoes or socks weren’t the best because I have about 10 blisters on my toes and the bottoms of my feet. As you can imagine it's really painful to walk. The issue is I'm doing magic kingdom, universal and islands three days in a row next week and I'm not sure how to manage. I used KT tape and blister prevention patches but they clearly didn’t work so now I’m wondering if anyone has any recommendations for me now that my feet are covered in blisters and I have 2 days to make them feel somewhat better and hopefully prevent anymore.

Also was curious if anyone had recommendations for best shoes for plantar fasciitis that wouldn’t be painful without being broken in. I have new balance fresh foams which I thought were good but apparently not as I was limping my way through the park 90% of the day and taking way more breaks than I wanted to. 

Any recommendations are so appreciated. Thank you!

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[k4usepz] (score 31, diepte 0) I’m not sure what shoes will help because a fresh pair may do more harm then good. I recommend compression socks, gold bond, and pain meds to keep you going. Maybe some insoles to soften you heels.

Thanks for this post, I was going to get some NB Fresh Soles for Disney but I guess I’ll keep looking.
[k4v0ghe] (score 16, diepte 0) I work in Orthopedics. For walking, Hoka. At home, never go barefoot. Try Oofos recovery sandals. You can also get special orthotics to put in your sneakers for PF. Roll your feet on a frozen water bottle at the end of the day. Sometimes, a cortisone injection is the only thing that will get it to go away.
[k4uuog7] (score 12, diepte 0) There should be something like Moleskine in your resort gift shop. Its a stick on padding. Cut it into an open  circle and put it around the blister and it will provide a level of padding around the blisters so you are not putting your full force on them. (Got blisters last time I was at Disney)
[k4uvlj6] (score 7, diepte 1) They also have it at the first aid stations
[k4w8e4u] (score 6, diepte 1) I've been wearing New Balance Fresh Foam shoes for about 5 years and they've been great for me, FWIW! I replace every 3-6 months.

If OPs feet had that many problems after one day of walking; I suspect there is more going on that a bad pair of shoes.
[k4uu1o1] (score 6, diepte 0) I have plantar fasciitis. 

I took two pairs of Vionic sneakers thinking they would be great. Wrong. They’re great for every day or the gym, but at WDW, they didn’t cut it. 

After day two or three, I switched to my Teva Tirras that I also brought. Game changer. Feet felt great and no pain while walking.
[k4vdsei] (score 6, diepte 0) I have PF and I ended up buying a pair of Brooks from the running store in Disney springs. Saved my vacation. Altras are good too. That’s what I’m currently wearing
[k4uxkwq] (score 5, diepte 0) Not sure what blister patches you used. I also got blisters from Epcot. I used Compeed Advanced Blister Care patches on them and it saved my feet. 
I strongly recommend Dr Fredrick metatarsal support cushions. I wore them daily and have little pain, just a bit achy from walking every day
[k4x0fyg] (score 5, diepte 1) I practically live in my oofos, the only shoes that make me forget my PF.
[k4v98ys] (score 5, diepte 0) Bodyglide. You should be able to get some at Disney springs at the fit2run store. Use Bodyglide all over your foot. Will prevent the friction that causes blisters.
[k4wfitl] (score 4, diepte 0) Oofos are the way to go for the plantar fascilitis concerns. They are amazing recovery shoes and my neighbor has PF and says they're life changing. Another neighbor told us how much they gave him relief for back pain. Definitely look into buying a pair. If not for Disney, then for just walking around at home!
[k4w3wev] (score 3, diepte 1) I bought some Hoka’s for my upcoming trip because of the rave reviews but I was not impressed.

Then I bought Brooks Ghosts and absolutely love them.

Blister bandaids, moleskin, compression socks, and Epsom salts are going with us as well.
[k4uzo38] (score 3, diepte 0) I live my sketchers, and they have built in arch supports for plantar (specific models have it). I bought them as “one and done” for Disney, but they’ve held up really well even after.
[k4uyjmj] (score 2, diepte 0) KT tape has worked for me in the past, but the key is to put it on in the morning when your feet are still clean and dry. Good socks too, can’t speak highly enough about darn tough socks, but they’re not the only option. 

What’s more important is testing out the shoes ahead of time and figuring out what shoes will or won’t give you problems, cause that’s different for everyone. I love my chacos, but at about mile 3 I start getting some really bad rubbing. I used Hoka’s for a while, but even the wide sizes were rubbing badly on my arch (I do use insoles), and the toes were so cramped I was getting blisters between my toes. Switched to Altra’s earlier this and couldn’t be happier with them. I couldn’t believe it, had my first ever trip to Disney where I didn’t get any blisters. Takes a lot of work, and helps to buy from stores that allow returns after wearing the shoes, but they don’t come cheap.
[k4ykues] (score 2, diepte 2) It’s definitely not good to go barefoot. You want some support.
[k4v2cir] (score 2, diepte 0) I have PF and just got some really solid insoles for my preferred walking shoe. In a pinch if you can find one of those Dr Scholls foot machines at Walmart and get some insoles there- I have a pair the machine recommended for me and they worked great for years. I still get pain around day 3-ish so I bring compression arch supports to wear overnight and ice my feet once I'm in my room for the night.
[k4v4et0] (score 2, diepte 0) I have been reading the “what are the best shoes” threads. We were just there. I got blisters from my trusty Nike running shoes on day 1 HD and MK. This is their fourth Disney trip in the past year, clearly they need to be retired. 

I wore Birkenstocks and bandages on my toes for Epcot, was fine. 

I have noticed Reddit people swearing by Crocs and socks. Once I started to pay attention, I saw a TON of people wearing Crocs and socks.
[k4y5bjb] (score 2, diepte 1) I was mean mom telling my kid he would be more comfortable in sneakers - kid said 'Please, mom.  Let me just wear Crocs. My feet need the air holes.'  

Mom wore her (beloved) OnClouds.  Guess which one of us got blisters?  Not the kid wearing Crocs!   Kid also started pointing out to me that they were 100% the Shoe of Choice when we were at Universal last month.
[k4vjdt7] (score 2, diepte 0) The only time I didn’t have foot pain walking around the parks is when I bit the bullet and wore Crocs with socks. It was amazing
[k4vxwfa] (score 2, diepte 0) People with higher arches are more prone to PF than those with flat feet. While New Balance makes some great shoes, they often don't have the best arch support. One person recommended going to a place like Wal-Mart and doing the Dr. Scholl's test - that is probably your cheapest option. 

There is a Nike outlet (as well as Adidas, New Balance, Puma, Asics, Reebok, etc) over at Vineland Road at exit 68. I say Nike because they typically have higher arch sneakers than other brands. I'd go with a trusty pair of Pegasus or Infinity React, as these are quality running shoes. You don't want to go for cheaper models.

Hope you figure it out - it really sucks to go on a big vacation and then not be able to walk comfortably.
[k4wnjad] (score 2, diepte 0) I have very high arches and PF and have been loving my Hokas for everyday, and hoka recovery sandals in the house. I was a big barefoot person but I turned 35 and I can’t do it anymore. I have some Oofos sandals too but wouldn’t wear those in the parks.
[k4x3zq3] (score 1, diepte 2) I just got back from our trip.  Bought a pair of Brooks Dyads.   No complaints from me
[k4utb8h] (score 1, diepte 0) I’ll always recommmend adidas ultraboost. Amazing shoes and I think they are a steal for the price.
[k4uu0mq] (score 1, diepte 0) Aetrex has great, podiatrist-recommended orthotics for a reasonable price online.
[k4uu6fo] (score 1, diepte 0) Tevas, always.
[k4w9nek] (score 1, diepte 1) Do they offer support for people w/ arch issues?  

My pair is better than being barefoot, but not by much
[k4wbhw3] (score 1, diepte 2) Are yours actual tevas? My basics pair of them off the brand store on Amazon have a strong arch to the heel. Unless you have very high arches they should be significantly better than being barefoot ime.
[k4wznat] (score 1, diepte 2) I think they have two different styles, one with no support and the other with. I love my tevas, I definitely look at the sole styling prior to purchasing
[k4xrqrh] (score 1, diepte 1) Is going barefoot that bad? I tend to barefoot around my house bc my feet get too hot.
[k4v4b0u] (score 1, diepte 0) I use a runners thick cream called goo for my toes
KT tape all over the bottoms Of my feet and look up how to tape for plantar fasciitis

Also - I once had a massive blister on the bottom Of my foot - covered the whole ball and toes.  Crocs and socks saved the day. They say don’t pop them, but I did. Then treated with antibiotic lotion and bandaids and moleskin - kept my feet dry - and then socks and crocs.   I hate crocs - but they are vacation savers
[k4vg5v0] (score 1, diepte 0) I have PF and wear On Running Cloudultra. I’m a local and the parks are where I get steps in, so they see a lot of use. They needed zero breaking in.
[k4vhzke] (score 1, diepte 0) Kizik and Kuru
[k4w9kk0] (score 1, diepte 1) Second Kuru as a shoe brand. Husband has PF and that brand has been a life saver. In addition to all types of shoes, they sell slippers which is awesome as going barefoot isn’t an option with PF.
[k4wayi2] (score 1, diepte 0) I’ve got two tips for you!
1) Foot Glide 

Body Glide Foot Glide Anti Blister Balm, 0.8oz: Hypoallergenic blister prevention for heels, shoes, cleats, boots, socks, and sandals. Use on toes, heel, ankle, arch, sole and ball of foot https://a.co/d/8d1Acue

Literally one of the best purchases I ever made

2) Toe socks (yes it sounds dorky but it WORKS!)
I did 25,000 steps every day at Disney World for 5 days last year and didn’t get one blister!

AONIJIE 3 Pairs Toe Socks for Men and Women High Performance Athletic Running Five Finger Socks, Mini-Crew https://a.co/d/cHxRBVH

I bought these, they’re a little pricey but they’re miracle workers! I’m sure anything similar to this will work just as well. Make sure they’re high quality ones (running/hiking/walking/sports specific)not like kiddy dollar store toe socks. 

I promise promise promise they will change your life!
Also, epsom salt foot baths every night after a park day (and in the morning before the park if you have time) 
I get the epsom salt delivered to the hotel with Amazon prime!
💙

Edit: 
And for plantar fasciitis, bringing a ball like this one and running your foot over it for a few minutes morning and night will break up the fascia and help the pain!!

WOVTE Silicone Massage Lacrosse Ball for Sore Muscles, Shoulders, Neck, Back, Foot, Body, Deep Tissue, Trigger Point, Muscle Knots, Yoga and Myofascial Release (Blue) https://a.co/d/aVrqR0u
[k4zw8id] (score 1, diepte 1) I second toe socks! The day I did not wear them I got painful blisters on my pinky toes due to my feet getting soaked in the rain. 

I bought more moleskin and some silicone toe covers meant for corns on a quick trip to Walmart. It helped.
[ks7wcx5] (score 1, diepte 1) Toe socks really didn’t cause friction between each toe?
[k4we70z] (score 1, diepte 0) I use superfeet in my shoes for pf. All of my flats/non athletic tennis shoes/toms, etc need them.
[k4wm5wx] (score 1, diepte 0) Altra sneakers and Abeo sandals are my go-tos for all day wear. I have bad PF and they are the only brands that keep me pain-free in Disney. 
Are you wearing the right size sneakers, OP? When I sized up I eliminated many of my toe problems/pain. I had been stuck thinking my shoe size was static for too many years.
[k4wqb0r] (score 1, diepte 0) I rotate between Hoka Mach 5s and AllBirds and fortunately don’t have any problems. I was not impressed with the first pair of HOKA’s I bought and couldn’t understand the hype. Then my podiatrist told me to get the Mach 5’s, and I never looked back. I am in my mid-40s and have arch problems… and now I have custom insoles, but last Disney trip I did not and did this alternating until my custom orthotics came.
[k4wvos3] (score 1, diepte 0) The only thing that has worked for me is taping my feet with athletic tape at all of my at-risk areas. Takes about 10 minutes in the morning and it looks like I will be ballet dancing all day and there is some pain when removing it but zero blisters and no pain during the day. Crocs and socks are good for recovery if you have already had blisters form.
[k4wyy7a] (score 1, diepte 0) Look into running socks. They let your feet breathe and wick any moisture. I love Feetures but they are costly. You can get a pack of Saucony on amazon for reasonable prices, just make sure they aren’t cotton.
[k4x4gnf] (score 1, diepte 0) Hey, I struggled with plantar fasciitis last summer.  Was playing indoor soccer and didn’t want to take a break because I was moving away from the guys I played with for a long time.

Anyway, 2 things.  First, work it out a bit in the evenings.  Toss a 1 liter regular plastic water bottle in the freezer, lay it on the ground and roll the bottom of your foot back and forth over it some to loosen it up and ice it.  Another exercise is to take 2 paper plates and use your toes to pick up marbles and move them back and forth.

Second, check out the Dr Scholls inserts in CVS.  They have expensive ones for inserts that aren’t truly custom but they are great.  Run about $50.  Some CVS have a machine you can stand on and it will run you through leaning different ways and tell you which insert to use specifically for your foot.  

I think I was a 230 or a 330 or something, I don’t have it right in front of me, but it will recommend one for you.

You probably won’t be over the fasciitis that fast though, a week, but it will help you over time for sure.  For me, my fasciitis was worst when I was stationary for a while and not as bad once I was up and moving around a bit.
[k4x76e1] (score 1, diepte 0) With PF, icing your feet will help with the inflammation. Ice in the am and pm and if you take a mid day break. Standing in line can really make add to the pain, so doing PF stretching exercises will help. 

As far as the blisters, echoing others that buying moleskin to make a barrier, using gold bond. Make Advil your friend and just take it every 4/6 hrs. Aloe may also be a good resource - all of these are typically at resort gift shops and some are also at first aid stations as well.
[k4x7l0y] (score 1, diepte 0) Hokas they are the only way to go
[k4xcdgm] (score 1, diepte 0) If you can find a roll of moleskin tape, scissors, and some good thick, crew cut socks, you’ll be in good shape. Some OTC pain meds too. For each foot I cut two 4-5 inch long strips and put one on the outer edge of my foot. I centered it and had half of it covering the top of my foot and the other on the bottom. I then placed the other strip on the inside of my foot. Then I cut a 3 inch piece for the back of my heel. A 1 inch piece for my big toe and a little piece for my pinky toe. Then I might add another small piece or two for any problem areas.
[k4xdat5] (score 1, diepte 0) I use thin nylon socks against my feet, and cover them with compression socks.  Two socks is the only way I've found to eliminate blisters.  If I have blisters or hotspots, then I'll use blister bandaids to cover them.  I generally have to take them off every night and reapply each morning, unless they are securely in place.  I also take painkillers throughout the day.  Good luck!
[k4xo3yj] (score 1, diepte 0) I use inserts to combat plantar fasciitis. You can get them at any drug store for $15-$20. 

As for blisters, make sure your shoelaces are tight and consider changing your socks halfway through the day. For treating them, I use large band-aids. You can try some pain relief gel.
[k4xs14w] (score 1, diepte 0) Moleskin for the blisters, cut in a ring to go around the blister. Roll your foot on a ball or water bottle at the end of the day, and a hot soak if you can.

Crocs with socks is a basic go to, but new balance is also a solid choice. You may want to rent a wheelchair for a day to let your feet start to recover, though.
[k4xwqvw] (score 1, diepte 0) I usually pack a lacrosse ball to roll my foot on when I get back to the hotel at the end of the day.
[k4ybnf8] (score 1, diepte 0) One year my PF was so bad I rented a scooter. If you are walking at least 8 miles a day with blisters and PF, I’m sure it’s painful. Do yourself a favor and get off your feet before you make them worse. Foot Glide, Compeed patches, icing your feet all helps temporarily.
[k4yjxvj] (score 1, diepte 0) I can’t speak to the pf or immediate blister relief, but it’s possible your shoes aren’t the right size. Too big or too small can do it. A lot of running shoes will recommend 1/2 size up from your true shoe size, but this is also dependent on the shoe/brand. And never wear 100% cotton socks. Lots of people rave about wool, a cotton poly blend works too, just something that’s a little more breathable than 100% cotton.

Personally, I swore off NB shoes in high school cross country because something in the heel cup of multiple pairs tore up the back of my ankles. I wear Asics for running now and haven’t had problems (except for the pair that was a 1/2 size bigger than I needed and gave me…blisters!).
[k4v0kej] (score 0, diepte 0) Bandaid for the blister, and the shoes you already broke in.
[k4xidan] (score 0, diepte 1) This

