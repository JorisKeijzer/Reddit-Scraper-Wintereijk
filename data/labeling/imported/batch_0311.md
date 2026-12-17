# Label-batch batch_0311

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
Schrijf het resultaat naar `batch_0311.labels.json` in dezelfde map, als JSON-lijst:
`[{"post_id": "...", "label": {...ThreadLabel...}}, ...]`, één item per thread
(4 threads: 8okgl1, 3brz54, ckqg13, xqygb7).
Importeer daarna met: `python -m vocscraper import-labels`

=== THREAD 8okgl1 ===
SUBREDDIT: r/army
DATUM: 2018-06-04  SCORE: 5  REACTIES: 39
TITEL: Unit was supposed to release soldier on November last year, they keep dragging their feet and now they are forcing him to go to AT
POST (source_id=post):
Friend (who is not a redditor) is in the reserves. Our unit was supposed to ETS him in November last year; but our S1 and AGR (incompetent bunch) have been dragging their feet with him (and all the people they were supposed to ets a while ago), his retention counseling expired a while ago and our S1 is never at the unit (same thing with AGR).

He will start an IG complaint against the S1 and AGR. However, AT starts in a couple of weeks and he is basically been forced to attend. What worked for me (since they tried to do the same to me), was to stop showing up to drill and when they tried to make me go, I  threaten my unit with an IG complaint (plus I had dates and times for every time she was on vacation or on her 3-4 hours long lunches), she (and everybody else that was supposed to be there but didn't show up to work) freaked out, and it took them a couple days for them to submit all the paperwork. But it worked.

What would be the actual ramifications for him if he doesn't go to AT?

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[e0416fe] (score 22, diepte 0) My leadership always said to not show up after your ETS date; because once they have you on the books again you're screwed. If he was my soldier, I'd tell him go forward with the IG complaints. Shitty AGR is all too common in the USAR. Hopefully, a good AGR will show up and help them out. Wish you guys the best.
[e041xev] (score 20, diepte 0) Contracts mean things. ETS means ETS.

Fuck, people, do we not understand English anymore?
[e0470s8] (score 17, diepte 2) He's held up his end of the bargain.  Time to make the Army hold up their end.  

If his contract is over, what are they going to do?  He's not supposed to be there.  If they threaten UCMJ request Court Martial.
[e041krw] (score 8, diepte 1 OP) Should he show up to AT? What real problem could he get in for not showing up?
[e048mk8] (score 7, diepte 0) Having done both, ETS in the reserve is handled much differently than active duty. Unfortunately, you can get fucked around a lot in the reserve, and as shown here, get fucked around for a long time. If I were him, I'd have made an IG complaint/called my congressman/etc last December if it were truly apparent they were gonna drag their feet.

And going to AT over 6 months later??? They can fuck right off.
[e041wbu] (score 6, diepte 0) If his ETS date has come already, why is this even an issue? Does the unit actually have to release you at the end of the contract and you're supposed to wait until they do, even if they go beyond that date? Am i understanding this correctly? Also, if he's within the 8 year IRR commitment, can they make him stay beyond ETS?
[e046rsn] (score 5, diepte 1) yes they cut orders. When I got out ,the were issued a month after my ETS date. It had a note that said "soldier held beyond ETS date due to no fault of the soldier". I was also beyond my 8 year commitment date
[e04axtj] (score 5, diepte 2) Fuck those orders, and anything is a dildo if you're brave enough.
[e049rll] (score 4, diepte 2) If they want to mess with a guy trying to enlist in another branch or rotc commission or similar... they could try to put in a bar to reenlist over not showing up, but that takes effort.. that is why the line must always be that you're not re-enlisting which can be tricky if you've already asked for recommendation letters.  Also if you're at 19 years and trying for retirement in the IRR via .... somehow, they could try to sabotage that.
[e043fpj] (score 4, diepte 1) But what should he do? Complete SSD1?
[e04btmv] (score 4, diepte 3) Perhaps a Rubik’s cube?
[e04d45k] (score 4, diepte 3) > RA lives by our contracts

I hear ya.  Back in the Guard, this never would have happened either
[e0474ja] (score 3, diepte 1) >Someone should correct me if I'm wrong

You're wrong. ETS is ETS, unless the Army stop-losses you. If they fuck around with your paperwork, stop showing up to the unit after your ETS date.
[e043md6] (score 3, diepte 0) When you say dragging their feet on ETS, do you actuality mean dragging their feet transferring to IRR? I am not a barracks lawyer, but what possible ramifications could there be for disregarding your reserve unit after ETS?
[e045od9] (score 3, diepte 0) Paging /u/Barracks_Lawyer_ESQ .
[e047ogt] (score 3, diepte 1) Thank you.  Does said Soldier have a copy of his original contract with his ETS date on it?
[e040jvn] (score 2, diepte 0) What does 'supposed to release' mean?  This Joe ETS yet?
[e040nm7] (score 2, diepte 1 OP) Sorry, yes. ETS.
[e04bv7c] (score 2, diepte 3) I dunno if they've been in the reserve or not, but they're actually wrong, especially if this person OP is talking about is still within their 8 year commitment.
[e05n45l] (score 2, diepte 4) Machinegun, so he can beat his colon while he beats his meat.
[e044lwc] (score 2, diepte 1) Yeah, but what happens if the guy isn’t automatically transferred into the IRR?  I mean, he has an ETS date, but don’t orders have to be cut?
[e044hvc] (score 2, diepte 0) If your friend doesn't show up for AT after they cut him AT orders, then he could be a "one-day no show", and subject to an unsatisfactory participant separation, i.e. same shit as if he had accumulated 9 Us.
[e05duqj] (score 2, diepte 2) I honestly doubt it, and any command worth anything would realize that it'd be a waste of time to try to even initiate it. I'm just assuming the worst in this case, especially if they're trying to put a soldier on AT orders past their ETS date, then I wouldn't be surprised if they tried to fuck him over by starting a separation packet if he didn't show up.
[e04s13x] (score 2, diepte 1 OP) 1st Sgt recommended my friend to not start the complaint, also, the CPT is “friends” with the S1.
[e04s4q3] (score 2, diepte 2) Such bullshit, you only see this amount of toxicity and incompetence in the reserves. It may be worth seeing how the BC or CSM feel about soldiers being told to attend training past ETS
[e058h48] (score 2, diepte 2) http://www.usar.army.mil/Featured/Resources/USAR-IG/Locate-IG/

If he doesn't feel like gambling on showing up despite having ETS'ed, this seems like a layup for IG
[e04hjgw] (score 1, diepte 1) There is a packet that is suppose to be submitted to get the orders cut. This is supposed to happen 90 days out if the SM chooses to get out.
[e047cs2] (score 1, diepte 2) Thank you for the correction!
[e06fy2y] (score 1, diepte 4) How exactly am I wrong? Your ETS date is the end of your 8-year contract, not the end of your 6-year TPU period. You can even go on the [HRC](https://www.hrcapps.army.mil/portal/) website to view your ETS date.


Anyone who is using "ETS" to refer to someone's IRR portion of their contract is wrong.
[e06fy7r] (score 1, diepte 5) You're not wrong, Walter, you're just an asshole.
[e04awfq] (score 1, diepte 2) He should jam an object up his ass while masturbating.
[e04hmdg] (score 1, diepte 1) Not if they have a good hierarchy that will see the SM is past their ETS date.
[e0574lp] (score 1, diepte 1) Can they separate someone who's already done with their commitment?
[e04bk0r] (score 1, diepte 2) Shit, beats me.  Not my chicken to fuck and I don't know a head from a horses ass in this case.  I'd have told the guy to tell the unit to go fuck themselves if he's past his ETS, but then again the RA lives by our contracts and this never would have happened.  See the OP to offer your sage advice...
[e04ra6s] (score 1, diepte 0) Holy shit how far up the chain is this fuckery coming from. Who is "they"? If it's SGT Spineless or SFC Shitineedmorebodies, open door with 1SG or even the CO is warranted in this situation. Now if it's coming down from the command level, the correct answer is that your unit should be deactivated permanently
[e04untf] (score 1, diepte 0) It's a complicated situation.  If the Soldier has orders for 30+ days prior to the start they can be processed as a "no show" similar to unsatisfactory participation.

More realistically that packet would get shot down by the SJA on routine review.  A Soldier that far past ETS is a really big deal.  You mean they are completely past their contracted time?

If your friend needs help getting IG contact info or other help feel free to PM me.
[e065yo5] (score 1, diepte 0) I don't understand.  Your friend isn't a slave.  They didn't reup.  They cannot be forced to remain in the army.

They don't need to threaten an ig complaint you baboon, they need to actually process one.  You NOT actually submitting an IG complaint enabled those jackasses to continue doing what they're doing.
[e041wj7] (score 0, diepte 0) If he has electronic or printed orders for the AT then I'd show up. If there are no orders in his hand by the start date I wouldn't go. Someone should correct me if I'm wrong but I believe that the ETS date doesn't mean anything if the paperwork isn't complete. I don't want to give a hypothetical punishment because I'm not sure what could happen. I'm sorry to not be more helpful.
[e04hr3k] (score 0, diepte 4) If they are within the 8 year commitment then they are not ETS..

=== THREAD 3brz54 ===
SUBREDDIT: r/running
DATUM: 2015-07-01  SCORE: 8  REACTIES: 39
TITEL: Help dealing with plantar fasciitis?
POST (source_id=post):
I saw a doctor about a week or so ago and he listened to my symptoms. Foot pain in the heel and all that. He diagnosed it as textbook plantar fasciitis and gave me a steroid injection and a night splint. It was sore for a few days but felt better than it has before. But now it just feels achey when I walk. Its like it got better then just started aching. Could this be something else?

I use custom Dr Scholls inserts and my shoes still have padding in them so idk if its the shoes. Any help?

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[csoxoj5] (score 5, diepte 2) Uhhhhh don't think so. Another strategy is to roll a frozen water bottle under your foot.

In my opinion (but not a doctor), there are several reasons why a person gets injured - doing too much too soon, and not keeping things loose as some reasons.

I foam roll every other day & at work just use a baseball to work out any kinks I have with my foot/calves
[csox9p2] (score 3, diepte 0) Roll a tennis ball/baseball under your foot. 

Also: https://www.reddit.com/r/running/search?q=Plantar+Fasciitis&restrict_sr=on

A lot of prior posts regarding PF
[csp8jpy] (score 2, diepte 2) After two rounds of shots with only temporary relief each time, I saw a new doc and he said the shots are only a temporary fix, it's better to work through it with a good amount of stretching.
So before you even get out of bed stretch. Put a belt around your forefoot and pull it toward you. He recommended non weight bearing stretching, but I do it too. Lastly he said stretch any time that you are off your feet for more than 15 mins. 
Took 2 weeks to fix. And I had had it for 8 months before that.
[csqnkxi] (score 2, diepte 5) Hey thanks for your reply. I think you *might* have pasted the wrong link though ;)
[csozmc4] (score 2, diepte 0) You are stretching your achilles/calf right? That's pretty up there with foam rolling.
[csp4nel] (score 2, diepte 0) Mine went away after upgrading my shoes to Asics. Before that I was using old adidas and nike shoes.
[csp9g10] (score 2, diepte 0) Went through this a few years ago. Doc didn't give me any injections. He just taped my foot up to give it maximum support and I had to keep it that way for a few weeks. Had to wear a plastic boot for the shower to keep it from getting wet.

I support the rolling of a frozen bottle underneath your foot. I froze a small Gatorade and used that for 15 minutes each time, once or twice a day.

Once I was feeling better, it was all about buying better running shoes as it was the shoes I was running in that compromised my foot. Doc gave me a list of shoes and I opted for an Asics GT model. I also pulled out the insoles and added Super Feet insoles. Been running in these for a few years now without any furthet injury. Buying new shoes every few hundred miles, of course. Great thing now is that I know exactly what shoe I need, so I can just get them online at Zappos.
[csoxaq0] (score 1, diepte 1 OP) Wouldnt that inflame it?
[csp3d32] (score 1, diepte 3) I got it after starting to play Tennis very heavily last Summer. I assumed the constant sprints and quick pivots of Tennis led to it.

The frozen water bottle was a god damn life saver. I did it 2-3 times a day for about 10-15 minutes. It hurt so good every time I did it, and within a few days I was back to being able to walk on it normal and probably in about two weeks I was able to run on it normal.
[csp8r8s] (score 1, diepte 3 OP) Examples of stretches you did?
[csqmaiv] (score 1, diepte 4) I just replied above. But here https://lockerdome.com/happygilmore/9-messed-up-scenes-from-80s-kids-movies-you-d-never-see-today
[csqmcb5] (score 1, diepte 5 OP) This is the wrong link I think?
[csp9kn9] (score 1, diepte 3) I'm dealing with PF myself. Would you care to list the specific stretches you did, as well as how often and for how long? Thanks!
[csqma6r] (score 1, diepte 4) The biggest was before getting out of bed. 
https://lockerdome.com/happygilmore/9-messed-up-scenes-from-80s-kids-movies-you-d-never-see-today

This link has them, I didn't do 4 and 5 as I felt it made things worse, you're mileage may vary. #1 is the primary one.
[csqovv2] (score 1, diepte 6) http://www.athletico.com/2012/05/09/plantar-fasciitis-solutions/
And lol
[csqovj4] (score 1, diepte 4) http://www.athletico.com/2012/05/09/plantar-fasciitis-solutions/
And lol
[csoytz6] (score 1, diepte 0) I use a golf ball...it is not a pleasant feeling but not painful really. Had bad pf last fall, took the winter off and it went away, but it came back as soon as I started running again. Have been taking IBUs and rolling my foot as often as able and I can still run.
[csp0khz] (score 1, diepte 1 OP) How does the golf ball help? To me it seems like it would inflame the PF
[csp2mw8] (score 1, diepte 2) What I've read is it breaks up the scar tissue, which helps healing.
[csp0ks6] (score 1, diepte 1 OP) Stretching yes. I have not done foam rolling yet
[cxa6ibx] (score 1, diepte 1) Foam roll your foot?
[csp0bup] (score 1, diepte 0) Yup - been there done that. Dr. Scholls kinda a joke - try Tread Labs, awesome arch support. Here's a blog post they wrote about PF : http://treadlabs.com/blogs/insoles/27046404-plantar-fasciitis-from-a-to-z
[csp1v41] (score 1, diepte 0) Experiment with different shoes and not just running shoes. Since my fasciitis got really bad I've had to completely stop wearing sandals. By doing that the problem has almost completely gone away.
[csp366p] (score 1, diepte 0) I'm 2 weeks out from my own cortisone injection in the exact same spot. Mine is still sore but much less. I have my follow up a week from today, and, other than a slow week the week OF the injection I didn't really scale back my running too much. It's sore every now and then during my runs but it's getting less and less sore as time goes on.
[csp8ydl] (score 1, diepte 0) Not sure what kind of splint they gave you but I suffered through this for awhile. I'm one of those, it'll get better type of people while continuing to run on it.  Well obviously it doesn't get better.  I started looking for relief and read about the [Strassburg sock](http://thesock.com/suffer-heel-pain).  Now being the chea...err frugal person I am I didn't want to pay for something that wasn't going to work, so I made my own.  I sewed two tube socks together at the toe, and used a piece of velcro.  Put one sock on, stretch other sock up towards your knee, rap velcro around calf and spare sock.  The first morning i did this i stood up out of bed with ZERO heel pain.  I don't remember now how long I wore it (it didn't see like long maybe a week or two) and haven't had any problem since.  Sleeping with your foot stretched out really help with the healing.(no pun intended)
[csp959u] (score 1, diepte 1 OP) It's like a boot that prevents my foot from bending while I sleep. It's actually pretty nice but bulky
[cspav4k] (score 1, diepte 0) I had it really bad for about five months, I couldn't walk barefoot at all during the worst of it.  I had lots of time to experiment with different techniques and the combo that finally helped was religious hamstring stretches - mine are super tight, which is a PF risk factor - and a daily self-massage.  Specifically the one shown in this video: https://m.youtube.com/watch?v=hauyuX-uCq8

I'm sorry for the crappy link formatting, I'm on mobile and don't know how to make it pretty!  If I screwed it up, just look up Alamo plantar fasciitis on YouTube, it should be the first link.  The guy talks slow, but goes into pretty good detail about what's going on down there.
[cspg919] (score 1, diepte 1 OP) Oh god. Hamstrings can cause this. Fml. That's probably it. Although my hamstring hasn't been tight recently. Right now my calf is brutally tight.
[cspb4px] (score 1, diepte 0) (1) Don't walk barefoot.
(2) Stretch your calves for 5 minutes, 3 times per day (non weight bearing stretches - stand on a phone book with your heels on the ground).
(3) The Dr. Scholls will break down, but should help for the time being.
[cspg7vg] (score 1, diepte 1 OP) How long do the Scholls usually last?
[cspz3n1] (score 1, diepte 2) It depends on use. I would say anywhere from 6-8 months before they break down.
[csphdhs] (score 1, diepte 0) Take this seriously. I was sidelined from running for 15 months by this.

Daily stretching, splints at night, icing and golf ball massage are critical.
[cspqsg0] (score 1, diepte 1 OP) I am icing and stretching daily. I just did the golf ball stretch last night. That felt good!
[csphhfm] (score 1, diepte 0) I had plantar fasciitis for about a year before I found HTP "heel that pain" heel seats. They are bright blue heel cups that I wore every day and they worked much better than any other insert or method I tried. I got them on Amazon.
[cspqtk7] (score 1, diepte 1 OP) So they are like Dr Scholls but better you are saying?
[cspr3bw] (score 1, diepte 1 OP) I just ordered these. So basically they aren't cushions like the Scholls, they are firm inserts in the shoe that should fill in my arch?
[csq09a2] (score 1, diepte 2) They are not cushions. They are pretty stiff and have almost a bridge that goes right in front of the heel. Imagine wearing a Popsicle stick in front of your heel before your arch. It forces the plantar fascia to stay stretched out during the day which does not allow them the opportunity to stiffen which is when most people feel pain. The HTP website has some pretty informative videos explaining more precisely how they work.
[csq0ct8] (score 1, diepte 3) http://www.heel-that-pain.com/heel_seats.php
[csq02qf] (score 1, diepte 0) Its probably still Plantar Fasciitis or your cortisone shot has most likely worn off



http://podpost.us/issue/february-2013/article/top-ten-treatments-for-plantar-fascitis-or-heel-pain
[cumkkcs] (score 1, diepte 0) I hope that your PF is doing better - I came on here tonight to see if I could find any other methods to help treat my plantar fasciitis. I enjoyed reading all of the input - but I had one thing to add, which is, that if you ice it, then it helps reduce the inflammation, and for me that's what really got rid of the pain. Anytime after exercising or walking, or anything really where I felt pain. The best ice pack I found comes in a little bootie so it doesn't slide off my foot while I'm relaxing: [foot wrap](http://www.kingbrand.com/Plantar_Fasciitis_Treatment.php?REF=75PV1.56) 
I hope this helps you!
[cvlvle3] (score 1, diepte 0) This is the worst!!  I had PF for 8 months solid in both feet and tried literally everything.  It started 2 months before my Ironman and the pain was so excruciating it made me want to cry during every training run.  I won't go into everything I tried but the things that didn't work for me: custom orthotics, ibuprofen, injections, and inserts.

What did work for me?  1) Reducing inflammation - you have to get obsessive about this: 2-3 times a day, completely submerged in ice water for 10-15 minutes.  2) Night splints - every night without exception  3) Stretches - tons of videos on youtube about this 4) Strengthening - AFTER the inflammation is down and pain has subsided, DO NOT LET UP or it will come back - look for videos like the toe crunch and towel pickup for ideas.

If you want more info take a look at this: http://runandtrirb.com/blogs/news/45848451-how-we-cured-my-plantar-fasciitis

=== THREAD ckqg13 ===
SUBREDDIT: r/running
DATUM: 2019-08-01  SCORE: 0  REACTIES: 39
TITEL: Affordable shoes with good arch support?
POST (source_id=post):
[deleted]

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[evpqp5b] (score 11, diepte 0) Running shoes have no arch support. I repeat: NO BRAND OF RUNNING SHOE HAS ARCH SUPPORT. Run from any brand who claims to. Want proof? Take out the foam insole and look at the inside of the shoe - it's flat. That foam insole that you can crinkle up with your hands doesn't provide support. Yes it rubs against your arch and people thing that's arch support but if you can crush it with your hand your bodyweight will \*definitely\* crush it.

Get fit for a good pair of running shoes at a specialty running store and then get inserts for your shoes. Most popular brand of over-the-counter insert is Superfeet. They run about $40-60 per pair. Yes, this will make your shoes more expensive, BUT the inserts usually last through two pairs of shoes and they are a fraction of the price of custom orthotics (usually over $200).

Source: I worked at a specialty running store for years and fit hundreds of people with shoes + Superfeet. I myself still wear Superfeet in my shoes as it helped immensely with foot/shin pain by keeping my arch from collapsing and thus helping with alignment. Also, podiatrists regularly sent their patients to our store to get Superfeet instead of getting custom orthotics.

Also, in response to one of your comments below: the cost/benefit ratio for shoes is going to be buy the most comfortable shoe FOR YOU that you can afford. What one person may consider comfortable you may hate. I do agree that if cost is a huge barrier, getting fit for a shoe and then finding an older model online is a potential way to save money. Though sometimes shoe companies change the fit in models so unless you know for sure the fit is the same it can be risky.
[evpy3kh] (score 8, diepte 2) Overpronation and arch issues are two related, but different, things. Your post subject asked for arch support, so I responded specifically to that.

If you are looking for shoes that have different density foam to facilitate even wearing of the shoes (overpronation often causes more intense wear on the inside of the shoe, which can exacerbate complications from overpronation) look for stability/structure shoes from various shoe companies. Again, a fit professional from a specialty running store can help guide you here. 

You mention in a comment that you wore the Brooks Ghost previously - that is what is considered a "neutral" shoe, which won't provide any support to someone with overpronation issues. Since you do overpronate, I'm not surprised you had bad shin splints while using them! The Adrenaline is a Brooks shoe designed for overpronators and may work better for you. From my experience, Brooks and Mizuno tend to have a similar fit. Asics 1000 may also work, although I find the toebox to be much wider than Mizuno.

Unfortunately, most technical running shoes run in about the $100-120 range nowadays, so if you want cheaper, shopping online for older models may be your best bet. 

Good luck!
[evqoe4p] (score 4, diepte 0) Geez how did this question get through the insane automod in place on this subreddit? I asked a question about narrow toe boxes and they removed it like 3 times, twice for flair, once because "It belongs in a daily Q&A." Remember when you could discuss things in subreddits?
[evpm8ft] (score 3, diepte 0) Have you tried going to a local running shop to get fit and try on different pairs? What works for one person may not for you.
[evpn37n] (score 3, diepte 2) Have you looking at the previous years version of the recommended shoe? Generally there's little major differences year to year and the previous years will be cheaper.
[evpoo8q] (score 3, diepte 0) Just curious who 'diagnosed' you with high arches and over- pronation? 

My suggestion is get a pair of running shoes that are comfortable. What you really need to do is to strengthen your feet, ankle and legs. Try doing yoga or get a wobble board. You can also do eccentric heel drops.

[Inexpensive good shoe](https://m.dickssportinggoods.com/p/saucony-womens-triumph-iso-4-running-shoes-18sauwtrmphs4blprftw/18sauwtrmphs4blprftw)
[evrcnbn] (score 3, diepte 3) I hear great things about these shoes
[evpm6km] (score 2, diepte 0) Hoka one ones. Best affordable running shoes I've ever owned.
[evpxeg0] (score 2, diepte 2) I think I have paid around 100-120.
[evqnrrp] (score 2, diepte 2) Not only is it technically correct, it's completely correct!

Just get some Hokas and run.
[evq4oag] (score 1, diepte 2) I just tried on the Hoka Arahi 3's yesterday and they're a stability shoe. I overpronate and have sesamoiditis. I have to put custom orthotics in them and they were just a tiny bit narrow for my comfort level. They were really stable and felt like they'd be amazing. I'd recommend using their website to see if there is someone near you that has your size in stock. They also come in a wide. They were $130, not exactly inexpensive. I would be careful in getting an older model if you try on a new one because the Hokas do seem to change a lot from model to model. 

I also ordered some Altra Torin 4's that came today and they are not good. I knew they weren't a stability shoe but were recommended for sesamoiditis because of the zero drop. They are not good if you overpronate, they rolled me inside worse than any shoe I've ever had. Great room in the toe box though and I did like the zero drop.
[evrsdsl] (score 1, diepte 3) Try the Altra Paradigm. I need a stability shoe and switched from Brooks Adrenaline to the Paradigm and don’t feel any rolling. Zero drop, roomy toe box, and has the guide rails like the Adrenaline’s as well. Just a suggestion if you’re looking for a different zero drop to try.
[evspoyr] (score 1, diepte 4) Thank you! I'll check them out. The zero drop was really interesting, it definitely took pressure off my forefoot.
[evponpe] (score 1, diepte 1) On the contrary I'd need hokas that have low arch support for flat and wide feet but can't really find anything. I tried Clifton 5 but the arch is way too high. Have some recommendations for me?
[evsld0o] (score 1, diepte 1) Just curious, why do you say 'affordable'? I just spent a bunch of time surveying the options for popular running shoes and sampled a large variety of brands and Hoka was consistently on the mid-high end of the cost spectrum.
[evsun6b] (score 1, diepte 2) Feel like 100~ spectrum is pretty affordable. I don't skimp on shoes though.
[evt280u] (score 1, diepte 3) That's solidly middle of the pack for reputable running shoes. Affordable is subjective of course. I commonly get my favorite shoe, the Kinvara for around $60 for last years model. Hokas typically list for $120 or more though and it would require a decent sale to get them for $100 or less.
[evtgq72] (score 1, diepte 4) What are you talking about? There is a ton of models that are at 100 range and on top of that. They aren't middle of the pack shoes. I've been in the military for the past 10ish years. I run alot. I've also had a bunch of different running shoes. Had complaints with most. Have had no complaints with these. I also do long distance runs (non competetively), I see people at events who are way more hardcore than me wearing them.
[evth9kv] (score 1, diepte 5) I'm not trying to hard ass you by any means btw. I'm just saying I quite literally run for a living and used to get injured running all the time. And I've had to buy alot of running shoes and these shoes here have given me no injuries that I can remember and have made running easier.
[evtiud3] (score 1, diepte 5) Middle of the pack in terms of cost. Sorry if that wasn't clear. They are fantastic shoes! 

Go to running warehouse. Click on Hoka One One, then scroll through and take note of this years models (not the sale items from past years). Cost is consistently in the $120-180 range for the models most people talk about (Bondi, Rincon, Clifton, Hupana, Arahi).
[evtneee] (score 1, diepte 6) Yeah I haven't looked online much other than just now. My knowledge is purely street facts and it's just what I've seen at stores is the 100-120 range. Not even sure what year or models I've seen. I've had the pair I've had now for about a year and will be in the market for a new pair sooner than later.
[evpp6h6] (score 1, diepte 1) A sports doctor who did ultrasound on my legs to diagnose the shin splints as well. + I've done a few tests in running shops and they always tell me I have some overpronation issues. I've been seeing a physiotherapist and I'm aware shoes aren't a magic cure for anything, I've also been paying a lot more attention to balancing my body with pilates/yoga and stretching better. I'm sure that plays a big part, but I do also think that having supportive shoes makes it easier to stay healthy.
[evpvhy0] (score 1, diepte 1) The Asics GT-2000 might be a good option, they make them in some godawful hideous color combos so you can often pick up an ugly pair of last year’s on the cheap.
[evpzefx] (score 1, diepte 3) Brooks Ravenna and Sketchers Forza are also both mild stability shoes and can typically found cheaper.
[evq4cta] (score 1, diepte 0) I overpronate and love the Saucony brand running shoes.
[evrlgih] (score 1, diepte 3) Of course it won’t show up, because the moderator deleted them...
[evro2ul] (score 1, diepte 5) Well I think it’s clear from the number of people who complain that the moderation needs to be a little less intense. If people don’t like a post, they can keep scrolling.
[evrmwhd] (score 1, diepte 0) I have high arches and just wear very light fitting shoes that have a bit of sink in the sold. You don't really need arch support for a running show as you will put most of the weight on the sole of your foot anyway. Here's my current shoes that are fairly cheap by running shoe standards.

https://www.amazon.com/adidas-Performance-Racer-Black-White/dp/B071P19D3X/ref=sr_1_4?keywords=adidas+running+shoes&qid=1564712523&s=gateway&sr=8-4
[evsbn2w] (score 1, diepte 0) I over pronate and find Asics supportive shoes are hard to beat for consistency and wear.
 
Top of the line is the Kayano. Next down is the GT-2000. Finally, the GT-1000 is normally cheapest. 
 
I have run in all 3 but have bought the GT-1000 the last couple of years. The Flytefoam in the toe in the most recent versions feels fantastic. The GT-1000-7 is discounted in a lot of shops now as the 1000-8 has come out.
[evpvdjq] (score 0, diepte 0) I find most Nike shoes have a high arch and some of their older model shoes can be found pretty cheap. When I first started running (just over a year ago) I picked up a pair of Nike Run Swift for $50.00. I still use them from time to time on rain days.
[evreagi] (score 0, diepte 2) In what way have your posts been restricted to the Q&A?  You have two posts to this sub in your history and neither were removed.  The latest one had 980 upvotes and 363 comments.
[evrnsm1] (score 0, diepte 4) I am a moderator so I can see removed posts from this sub.
[evrol4s] (score 0, diepte 6) The moderation has been less intense.  And we get just as many complaints that the moderation is not removing enough posts.

=== THREAD xqygb7 ===
SUBREDDIT: r/hiking
DATUM: 2022-09-29  SCORE: 2  REACTIES: 39
TITEL: Dealing with foot pain
POST (source_id=post):
I am a somewhat experienced hiker, but I have been dealing with foot pain that I just can't solve. Anytime I am on my feet for several hours at a time (hiking or other activities) the bottom of my feet begin to hurt badly. It starts as a dull ache, but as I continue standing or hiking, the pain gets sharper and sharper.

It's through the entire bottom length of both feet- toes, balls, arch, and heel. I've tried different shoes, boots, insoles, etc. to no avail. It's hard for me to find a solution since the problem is so broad- I've ruled out things like plantar fasciitis or other specific conditions.

This issue makes my maximum length of hike no more than about 10 miles before it's unbearable. This is something I'd like to fix to begin doing multi-day thru hikes. I have an appointment with a podiatrist scheduled, but thought I'd see what Reddit thought first. Any advice?

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[iqbwrok] (score 3, diepte 0) Why did you rule out plantar?
[iqbxqjv] (score 2, diepte 2) Definitely can effect more than just the heel. Had my own time spent with it during my AT thruhike. Started dull, increased into a burning / hot spot feeling with sharp needle pains. Spread across my whole arch as day goes on. I don't experience any discomfort day to day, only strenuous hikes.. but was diagnosed plantar still.
[iqc7akq] (score 2, diepte 2) Really?! I had really good luck with them for PF, I wear Keens now though. I actually loved my Merrill trail shoes because everything was really flexible, had horrible luck with other shoes that had plastic lace loops and such that would harden and kill the top of my feet. Guess it depends on terrain too. Also I am a scofflaw and keep my shoes in the car where they probably bake a little, but gotta keep them in there just in case the trails call.
[iqc9n63] (score 2, diepte 4) The Merrill's? No more than 10 miles admittedly. But again, just bought them for PF and once that was alleviated, I prefer Keens now (like 7 years ago). I prefer the wide toe box even though at first I thought they were goofy looking after the streamlined Merrill's lol
[iqfh6t8] (score 2, diepte 3 OP) For sure- I feel strong and in shape enough to do a lot more than what I have been doing, so getting this under control could do a lot for me. Appreciate you!
[irxwdk2] (score 2, diepte 1) I have the same thing! I can walk for ages without a pack on, but once i add an overnight pack my feet will start aching unbearably and feel bruised after around 8-10 miles. If i stop for a bit, take boots off and rub them i can get another 8-10 miles out of them. By morning theyre fine and the cycle repeats. No boots have ever made a difference and even after 3+ week trips my feet didn't adjust. I think in just going  to focus on keeping pack weight as low as possible because that seems like the only help.
[iqbxfv7] (score 1, diepte 1 OP) It's my understanding that plantar fasciitis is usually primarily in the heel. I also feel no pain in my day to day life, only when I do relatively "intense" activities like longer hikes, whereas p.f. is often felt throughout the day or worse in the morning.

I wouldn't be too surprised if I'm wrong though, as that's just based off of my googling.
[iqbxzup] (score 1, diepte 3 OP) Gotcha. Sounds pretty similar except for the burning feeling, mine's just an ache that gets sharper with time. Were you able to treat it effectively?
[iqbygsz] (score 1, diepte 4) I had it flair up when I was coming into Delaware water gap, I ended up taking 2 days off trail and put my feet thru a spa day. Elevated, epsom salt soak, massage, and I upgraded the insoles of my trail runners to help with support. Didn't have nearly as bad flair ups after. Sorry I don't have a cure all, just the little things you can do to help them along
[iqbz8wo] (score 1, diepte 5 OP) No, I appreciate it. I'll try some of those as well as other common fixes to see if that changes anything before my appointment. Appreciate you.
[iqbzpu7] (score 1, diepte 6) I hope you find something effective 🤞 and your feet get relief. Also! Happy trails 💚 on your next outing ☺️ 
" 2 feet and a heartbeat"
[iqc2q0u] (score 1, diepte 0) Separate "you're wrong about plantar" thread because I have never dealt with a burning sensation. It's 100% located in the line from big toe, behind the ball to the arch, then in front of heel as you describe. Like you almost get relief from deliberately stepping your arch over tree roots and rocks? The sucky thing is the "cure" is to not over exert especially if overweight (this was a blow to me because I was using hiking to get healthy!). Anyway, I know people name way fancier brands of shoes that I have no idea about, but Merrill's are the #1 brand recommended for people with PF, and it worked for me. Like..crazy well, it was all gone for good after a few weeks in them. Temporary relief after a hike: throw a water bottle in the freezer and roll it along your arch by stepping on it. Good luck, shit suuucks!
[iqc4kj7] (score 1, diepte 1) Ooooh 😅 Merrill's.... Yeah that brand will start arguments for foot health... Blister breeders ...
[iqc82zf] (score 1, diepte 3) How many miles  are you putting on them at a time?
[iqcacns] (score 1, diepte 5) Toebox is a MUST! Altra user here 💚🤙
[iqc5hia] (score 1, diepte 1 OP) Hmm, the line you describe and wanting to step on your arches I can't really relate to. The pain is pretty evenly distributed through the entire bottom of my foot. I actually have Merrells too, lol. I'll still probably assume it's pf until I'm able to see a doctor. Glad yours got fixed!
[iqc6whe] (score 1, diepte 2) Well damn! I hope you find the cause, foot pain is the worse. I can deal with sore muscles and shit but the feets are the key.
[iqc5jin] (score 1, diepte 0) Sounds like plantar, which was mainly in the arch for me. It’s also exacerbated by tight calves and what really worked for me was rolling the calf out with a tennis ball, rolling the instep out with a golf ball, and even rolling the ITB out with a foam roller. My leg muscles were dehydrated and tight and all pulling on my foot tendons and ligaments. Also instep support - the plantar started when I was wearing very flat shoes too much. Hope you find relief!
[iqfh2fj] (score 1, diepte 1 OP) Thanks for the tips, I'll try it out!
[iqcag9g] (score 1, diepte 0) Should have included this in my Original reply... Do you wear 0 drop shoes?
[iqfhbo3] (score 1, diepte 1 OP) Nope, never. Should I try them out? That's about the one combination of shoes/boots/insoles I didn't do.
[iqfq19g] (score 1, diepte 2) I have had amazing results in terms of foot health when I switched to 0 drop trail runners. Worth a shot 💚
[iqcnfcw] (score 1, diepte 0) See a physiotherapist and podiatrist. Compression socks
Calf raises exercises, hip mobility exercises and hamstrings stretching. 
Strengthening exercises for runners
[iqfhg8a] (score 1, diepte 1 OP) Yep, podiatrist appointment booked. I imagine he'll recommend different stretches and exercises and/or send me to a PT. I'll look into those, thanks.
[iqgoc0j] (score 1, diepte 2) Ask them to make u an insole for the shape of your feet.
[iqcrk7p] (score 1, diepte 0) You might check out the book "Fixing Your Feet" by John Vonhof.
[iqfhjy1] (score 1, diepte 1 OP) Cool, my library even has it. Thanks for the rec.
[iqcv4am] (score 1, diepte 0) If you lie on your back stick your leg in the air and then grab your foot at the ball (fleshy part) to create greater flexion do you feel and tingling or pain in your Achilles, heal or arch?
[iqfhq3w] (score 1, diepte 1 OP) Nope, no pain at all.
[iqfz0fl] (score 1, diepte 2) I doubt its plantar then too
[iqcxie4] (score 1, diepte 0) Grab a towel and pick it up with your toes then move it, pick it up again. 
Repeat x10
[iqfhts1] (score 1, diepte 1 OP) Interesting. What does this do?
[iqfiiz9] (score 1, diepte 2) Look up towel scrunch
[iqd6b3p] (score 1, diepte 0) I believe I have the same thing. It’s the entire bottom of my feet. There were days that I had to sleep with my feet out of the covers because If anything touched my feet it would cause so much pain. Almost like a deep deep bruise. The weird thing is, when I wake up in the morning, my feet feet completely fine.
[iqfhxon] (score 1, diepte 1 OP) Yikes, mine has never been that bad. Ever see a doctor or anything about it?
[iqfqikk] (score 1, diepte 2) I honestly think it’s because I was barefoot a lot growing up and later into my life. Plus I’m a nurse and I’m always on my feet. I’ve spent so much money on shoes, and inserts and the works. 
For work, I always have at least 2 pairs of shoes I switch from. And I buy new shoes for work at least 2x a year.
I have house shoes as well because my feet will hurt if I walk on hardwood floor too long. They are really just cushiony sleepers that I have to buy a couple times a year because they wear out. 

As far as hiking… I have tried so many different shoes. And for whatever reason trail runners work best for me, with extra padding. But trail runners can’t work with every terrain. So I am on the forever path of  finding the right boot, and trooping out the pain. 

And just fyi… I am a female, 35yo 5’6 130lbs athletic and in shape. I think my problem is some pad atrophy and who knows what else.
[iqdgt0a] (score 1, diepte 0) Had PF, your symptoms sound like mine, especially if they’re worse in the morning than at night. But rather than diagnose you over the Internet, just going to say going to see a IRL doctor is the best move you could’ve made.

If the podiatrist does say PF, let me throw in a recommendation for the Strassburg Sock. They were game changers for my recovery.
[iqfi6vn] (score 1, diepte 1 OP) Ha, yeah, figured that'd be a better option though people have been super helpful. I'm thinking it may be hard for him to diagnose anything specific though, since I'm in 0 pain in my normal day to day life.

I'll add the sock to my list, thanks.
[iqfjv7d] (score 1, diepte 2) You’d be surprised. I had the same thing where I didn’t feel the pain mid day, but my podiatrist could feel the tension in the foot and imaging showed the tearing.

Anyways, hope you heal (heel? 😉) up quickly.
[iqfqpys] (score 1, diepte 0) Sounds very much like plantar. I suggest you see an orthopedic rather than a podiatrist which is a waste of time and money. You will probably need custom orthotics but a good orthopedic can confirm.

