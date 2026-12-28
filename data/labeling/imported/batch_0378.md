# Label-batch batch_0378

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
Schrijf het resultaat naar `batch_0378.labels.json` in dezelfde map, als JSON-lijst:
`[{"post_id": "...", "label": {...ThreadLabel...}}, ...]`, één item per thread
(6 threads: 9zhwz3, e2xwt2, yjd03x, blrhdf, 1s4jq9f, 1vqyvcr).
Importeer daarna met: `python -m vocscraper import-labels`

=== THREAD 9zhwz3 ===
SUBREDDIT: r/army
DATUM: 2018-11-22  SCORE: 2  REACTIES: 33
TITEL: Destroyed feet after 9-mile ruck. Essential oils are the cure. Who knew?
POST (source_id=post):
(geen tekst)

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[ea99eza] (score 11, diepte 0) If 9 miles did this much damage to your feet, take everything that you’re doing and stop doing it.
[ea99v44] (score 8, diepte 2) Have you tried not having bitch feet?
[ea9apz2] (score 3, diepte 3) My bad. Everyone on the Internet is male until proven otherwise.
[ea9aox4] (score 3, diepte 0) Drink water and change your socks, hooah?
[ea9am3j] (score 2, diepte 3) Nike SFBs (not sure what generation) and darn tough socks have worked wonders for my feet
[ea99wap] (score 2, diepte 3 OP) Can confirm. Have tried. Have not yet succeeded.
[ea9agxb] (score 2, diepte 1 OP) We’re lowly Officer Candidates. We’re delicate and all that.
[ea9aowb] (score 2, diepte 2 OP) *She
[ea9at0t] (score 2, diepte 4 OP) Lol. No big deal.
[ea9ah6l] (score 2, diepte 0) Are your boots the right size? If this is happening with all different boots and socks I'd say you're getting too big or too small boots.
[ea99q2g] (score 1, diepte 1 OP) I’ve tried everything. Different boots. Different socks. Different ways to lace my boots. Pantyhose, etc.
[ea9a5qu] (score 1, diepte 2) Try nike SFB gen 1 boots and wool socks
[ea9dqu9] (score 1, diepte 4) Gen 2 are the bondage boots gen 1 is the style every other company copied.

Gen 2 looks like this

https://www.bing.com/images/search?q=bondage+boot&FORM=HDRSC2&PC=U316
[ea9gasf] (score 1, diepte 5) I have the Gen 1.  They're fantastic.
[ea99g9y] (score 1, diepte 0) Might I ask what boots and socks you wore? Please don't say they were basic issue. 

My feet don't even look like that on a 12 mile on rugged terrain.  They don't even look like that on a 20 mile.
[ea99mwl] (score 1, diepte 1 OP) Rocky boots for my 6 mile and they ended up like this. Broke in some Garmonts for the 9 mile and they ended up like this. I wear Fox River socks. I’ve done literally every piece of advice given to me and nothing works.

EDIT: The basic issue boots completely destroyed my feet. I was in and out of soft shoes the entire time.
[ea9ajlg] (score 1, diepte 2) Do you sweat a lot? Like I'm talking about just having boots on a normal day and coming home to having your feet sopping wet? If you have hyperhydrosis put like half a bottle of baby powder in your socks, in your boots, etc. Moisture makes the blisters appear faster.

I recommend Belleville C320s for rucks. Never had blisters with them. Maybe you're wearing the wrong size. Find boots that don't rub against your heel so much. 

Wear black dress socks under your Fox Rivers too. Couldn't hurt. You could also use duct tape on your normal hot spot locations but I've never done it so I can't say if it works or not. I know a guy who covers his entire foot with moleskin and tape every ruck march and he swears by it. But he's also a slow rucker.
[ea9aqu1] (score 1, diepte 3 OP) Actually just told another poster my feet sweat like crazy. To the point that my cadre noticed it and said it looked like my boots had been dipped in water.
[ea9c8ax] (score 1, diepte 4) You got hyperhydrosis. I have the same problem to where I have to change my socks once or twice on a normal duty day. Baby powder and high quality moisture wicking socks is the best bet. Moisture makes you ridiculously susceptible to blisters.

Also change your socks often. If you can afford to do it on a timed ruck march then I suggest that. But generally you probably won't have time on a 3 hour twelve mile to change your socks real quick.
[ea99ool] (score 1, diepte 1 OP) It’s just for OCS. We did a 6 mile in June,  a 9 mile this past weekend, and a 12 mile is coming in February.
[ea9aca5] (score 1, diepte 2) Okay well I’m a pretty good ruck marcher. If you want to avoid this in feb, I’d start marching more on your own. At least once a week. Your feet really need the extra attention. I showed up to SFAS in Black nike socks and Belleville assault boots straight out of the box and I didn’t even get hot spots. If your feet are like this after nine miles you’ll probably experience hot spots for the first few weeks but you will be very thankful your boots are worn in and your feet are tougher
[ea99ynj] (score 1, diepte 1 OP) Is it because they no longer have feet? 🤔
[ea9a5oj] (score 1, diepte 0) You need to powder your feet before a ruck and buy some expensive (I say expensive because they’re quality) running socks.
[ea9a8as] (score 1, diepte 0) Are you breaking the boots in first?  Try pre-staging some moleskin?  There's gotta be something you can do...  [here](https://www.thebmc.co.uk/friction-blisters-prevention-and-treatment) is some info on blisters
[ea9a9ut] (score 1, diepte 0) What installation do they do 6 and 9 mile rucks? Here its 12 miles in 3 hours, 18 miles and 24 miles. Asking for a friend
[ea9ahpd] (score 1, diepte 1) He’s in OCS
[ea9aolt] (score 1, diepte 1) I've been in units where they've never rucked before but their new CO if hooah as fuck so they start off at a lesser distance (I've seen the first one as low as 3 or 4 miles, and as high as 6) and build up to 12.  That said, he's in OCS.
[ea9adr0] (score 1, diepte 0) Shit bro, maybe try larger boots. Or lacing them looser.
[ea9al7p] (score 1, diepte 1 OP) The new idea is that my socks are good socks, but too thick. My feet sweat ridiculously when I ruck and I think my socks are making it worse. One of my CPT’s said he knew I was in trouble because the whole back of my boots looked like they’d been dipped in water.
[ea9ao68] (score 1, diepte 0) Pantyhose under socks?
[ea99hgo] (score 0, diepte 0) 9 miles? They said the Army is changing I thought getting easier not way harder
[ea99wfq] (score 0, diepte 0) Try Belleville assault boots. I use those and have recommended those to people with bitch feet and they no longer have bitch feet
[ea9a1l2] (score 0, diepte 2) It is because those boots are good. Did 12 mile for air assault in 2:15 and went to advanced camp (rotc cadet land) in Fort Knox and never had any issue besides super minor things.

=== THREAD e2xwt2 ===
SUBREDDIT: r/AdvancedRunning
DATUM: 2019-11-28  SCORE: 15  REACTIES: 33
TITEL: Racing shoes for wider feet (2E)?
POST (source_id=post):
Hi folks, wondering if anyone else has the burden of needing 2E shoes and has any experience with decent racing shoes?

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[f8z35q8] (score 11, diepte 0) Altra Escalante has a wide toebox and it is a 0mm drop, lighter cushion shoe. Altra makes a racer version too, which I believe is slightly firmer.
[f8zbusi] (score 6, diepte 1) I love my Escalante racers. I have wide feet and these are great. Also super light and fast.
[f8z044e] (score 4, diepte 0) I don’t have wide feet myself, but from the people I know who have wide feet they’ve been recommending the NB FuelCell Rebel - if it’s your kind of shoes.
[f8z9j84] (score 4, diepte 0) Do some research into New Balance, Saucony or Brooks. NB and Saucony generally run wide and all 3 typically have a number of options in wide.
[f93e9vt] (score 3, diepte 2) The Altra zero drops.
[f8zmuh9] (score 2, diepte 1 OP) Cant seem to find these in 2e, I assume these aren't available in the UK?
[f8zmi0l] (score 2, diepte 1 OP) Yeah the Rebel is currently top of my list in the sales
[f901hia] (score 2, diepte 1) I recently started using New Balance because they also have a 4E model, and I need the 4E. One nice thing about wide models of New Balance is that they actually make the sole of the shoe larger. A lot of shoe companies go cheap by just adding top material to the shoe to accommodate wider feet. I like that New Balance wide models have a larger sole than the regular models.
[f8zd74i] (score 2, diepte 2) I like the racer's much more than the normal escalantes.
[f8zmft1] (score 2, diepte 1 OP) I have looked into these before as I use Altra spikes for XC but I'm not sure my calves would agree with racing longer distances in 0 drop
[f8zpuou] (score 2, diepte 2) I’ve run two marathons in Altra’s
[f907d68] (score 2, diepte 3 OP) Did you find there was a long transition phase when you first got them?
[f8z7sws] (score 2, diepte 0) Are Salming shoes available where you live? I have wider feet and those are the shoes I find the most comfortable. Depending on your skill level you could wither use enRoutes, Speeds or Races for your racing. They are all light.
[f901r3a] (score 2, diepte 1) New Balance is also one of the only shoes that has a wider sole in their wide models. A lot of companies will just add more top material to the shoe to accommodate a wide foot because it's cheaper. That can lead to some awkward foot strike issues for people with wide feet.
[f8zept4] (score 2, diepte 0) I love New Balance for wide feet but it depends on your foot. I need a wider midfoot and not a huge toebox and New Balance and some tricky lacing works well for me. I stocked up on the 2090s when they discontinued then a few years ago. I'm down to two pairs though so I might need to start looking again.
[f8zqhax] (score 2, diepte 0) New balance makes shoes that come in wide, they should be good
[f9039bg] (score 2, diepte 0) ASICS Gel Persue used to come in 2E, not sure if it does any longer but it gets my vote.  It was my favourite wide shoe of all time before they discontinued to 4E.
[f90lerz] (score 2, diepte 0) I was doing a bunch of trail running when I first got into them and I absolutely hated them on that first hill run. The feeling on my calves going uphill was awful - but downhill was great. The wide toe box also didn’t afford my piggies the opportunity to get all scrunched and beat up.
The second run I hated them a little less, and the third run I didn’t hate them. Now I love them.
I recently wore my trail runners on a 3-day 45 mile, river crossing, scree scrambling, snow crossing, talus hopping, 4K ft up and 4K ft down hike with a 40 lb ruck.  While my joints were beat to hell, my feet were basically fine.

TL;DR yes, there was a transition, but absolutely love them now.
[f92xlbi] (score 1, diepte 2) The [NB 1400](https://www.newbalance.com/pd/1400v6/M1400-V6.html?dwvar_M1400-V6_color=Black_with_Polaris#color=Black_with_Polaris) is also a solid shoe in the same weight class as the Rebel, but with Rev Lite foam.  Folks have been using that for years...it's a workhorse!
[f8zfb7f] (score 1, diepte 3) Is the upper on the racer the only difference between the or is the midsole also changed?
[f8zgjkc] (score 1, diepte 4) At least from the first version of the escalante the midsole is much firmer in the racer which I liked a lot more.
[f93e9so] (score 1, diepte 4) Not OP, but also run in Altras, and ran in New Balance minimus's prior. Yes, there will be a transition period. Give yourself multiple months to get used to the shoes. Rotate what you're currently wearing with the new Altras and you'll be in good shape.

Start with just easy / recovery runs in the Altras and then build up to longer stuff. You'll eventually build the leg strength. They're great shoes that promote a correct stride length, which reduces your chance of injury.
[f8z5hno] (score 1, diepte 0) I have bunions so maybe my needs are a little different, but I had long since given up the dream of finding a good wide racing shoe.  I’m just happy to find a training option that won’t bother me over decent mileage.

I’ve tried a few different 2E options- saucony ride and brooks ghost weren’t quite wide enough for me.  I went through a stretch of mizuno wave riders for a while and more recently settled on some Hoka Cliftons.
[f8z85hd] (score 1, diepte 0) You might try some of the models that were originally made for the Japanese market. They sometimes have a very wide last. I had two pairs of racing flats that were originally Japanese models, and they were actually too wide for me.
[f8zaasf] (score 1, diepte 0) I have very wide feet. I've done most of my races in Saucony Kinvaras. They're decent, but I had to go a size up which means I've got a little too much toe in the front. I'm probably going to keep using them for HMs, but I'm looking for a new marathon shoe. By far my favorite fit are Altras, but my calves would murder me if I tried to run a long race on a 0mm drop.
[f8zhix4] (score 1, diepte 0) I’ve got wide feet and absolutely love my brooks ghost! First time I tried them, it was like my feet were running in first class all of a sudden. No more economy seating between two large people
[f8zp356] (score 1, diepte 0) The NB Fresh Foam More has an incredibly wide toe box, even my feet fit. Other than that, The NB 1080 has much toespace.
[f8zstw1] (score 1, diepte 0) I wear the Brooks Ghost 11s in 10.5 EE. They’ve got me through my first couple years of running and a half marathon with no major injuries!
[f90173w] (score 1, diepte 0) I'm saving this thread for future reference to see other people's responses.

I have super wide feet. When I was young I used to wear size 12 shoes and thought my feet were just big. Eventually a reputable running store told me that my actual foot size was between mens 9 and 9.5 but I was almost off the chart on wideness. I ran in Brooks Adrenaline GTS for over 15 years after learning that because they have a extra wide 4E model and I was able to wear a 9.5 4E. After some injury problems I switched to New Balance 880 4E and those shoes also fit my foot shape great.

They aren't "racing shoes" but I've run plenty of road races in those models.
[f93avp1] (score 1, diepte 1) What is “them?” I’m assuming you meant to respond to a comment haha.
[f90ps3i] (score 1, diepte 0) I just picked up a pair Asics GT1000 - 7 and I'm noticing the generous space in the toes which I'm appreciating. I've had a lot of blister and toenail problems this year with other shoes.

And they are very cheap to buy now.
[f91dd0k] (score 1, diepte 0) I’m returning the sketchers go run ride 8 because there’s way too much room in the upper. Might work for you, it’s a great midsole!!
[f91wn1t] (score 1, diepte 0) I use hoka Bondi 6 for my wife feet!

=== THREAD yjd03x ===
SUBREDDIT: r/AdvancedRunning
DATUM: 2022-11-01  SCORE: 111  REACTIES: 33
TITEL: New World Record - 500k vertical feet in 31 days - Max Vert October Challenge
POST (source_id=post):
My friend Reid Woolsey just crushed an amazing goal that I wanted to share with this community - 500,000 vertical feet climbed from Oct 1 thru Oct 31st over 993 miles. That's 16k feet and 32 miles a day for 31 days... To set the world record for the Max Vert October challenge. 

[https://runsignup.com/Race/Results/98154#resultSetId-345056;perpage:100](https://runsignup.com/Race/Results/98154#resultSetId-345056;perpage:100)

A pretty incredible feat imo! I know he's got more big challenges on the books for next year, too.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[iundtai] (score 46, diepte 0) Impressive!

I'm also blown away by the guy who got second place - Crazy Bob. 462k of vert over only 449 miles!
[iuoapjf] (score 36, diepte 0) Damn, that's impressive!  But averaging 11 hours of running per day for a month would (1) drive me crazy, (2) get me fired, and (3) be grounds for a divorce.  That's what I call dedication.
[iuo3gsr] (score 28, diepte 1) He's based in Colorado Springs, so that's almost definitely laps of the Manitou Incline.
[iunn8ji] (score 26, diepte 0) Wow, disgusting effort. But come on Reid, couldn't have topped it off to be an even 1,000 miles + 500,000 ft for the most aesthetic result!?!? Seriously though, awesome stuff :)
[iuo6nf8] (score 24, diepte 2) Lol, literally 5 out of the top 10 are based in Colorado Springs/Manitou Springs. They're definitely not *not* doing it.
[iunlgzc] (score 12, diepte 0) There is always another crazy runners niche. Amazing
[iunn4vb] (score 12, diepte 0) Wow. I did a 10,000ft 17 mile hike in a day and felt beat. Nuts.
[iuoakhg] (score 11, diepte 2) To your point, I ran my first marathon (TCS Toronto) two weeks ago, and in the final minute a dude carrying a full-sized iron and ironing board passed me, setting a new Guinness Record (something like 3:35 minutes - the previous was 4 hours).
[iuo69bk] (score 10, diepte 1) I beg to differ, have you seen most of the "world records" in the Guinness world records? There are significantly more obscure ones than this.
[iunz6a4] (score 10, diepte 0) Looking at his Strava it seems he found a trail that has 1k of vert in about a mile, then just did that over and over for hours every day for a month.
[iuo5v27] (score 8, diepte 0) Funny, nobody from Florida participated in the challenge...
[iuovmg3] (score 7, diepte 1) Also 53 years old vs 34!
[iunzp2q] (score 7, diepte 1) Yeah a thousand mile month is pretty hardcore.
[iunp0k0] (score 6, diepte 1) I don't think it suggests that outside of something like the Olympics. Being willing to do something crazy is part of the reason most world records probably exist and that's worth acknowledging and celebrating sometimes.
[iupin6i] (score 6, diepte 1) Yep. He started the month on a different climb called Woody Ridge that's actually steeper, but it gets really sketchy this time of year with the leaf cover, so he switched to a more even climb in Big Ivy.
[iuq91v0] (score 6, diepte 1) I assume the people who do this stuff don't have a job or young kids.
[iuo63su] (score 5, diepte 1) Your turn :P
[iuogzez] (score 5, diepte 3) Well shit. That record is now out of reach for me.
[iunyadh] (score 5, diepte 0) Absolutely insane. Just running that mileage on flat terrain would be nothing to scoff at but when you think that it was all up hill it just makes it completely out of this world
[iuqqseu] (score 4, diepte 1) I used to live in Indianapolis. I had a 6 mile run in my neighborhood that had 6 feet total elevation change according to Strava.
[iurfs53] (score 3, diepte 2) I live in a state with tons of mountains. But my town is flat - historic river flood plain flat. My 9 mile run today had less than 200' in elevation - 50' of that is probably the road overpass I run over. I might get 2000-3000' a month! Hills kick my butt. 500,000' is insane!!!
[iupt6jd] (score 2, diepte 1) Haha I crushed 400 floors (4000 ft) at my work on Friday, and I'm still feeling it in my calves 4 days later.

Mind you that was 4000ft up and 4000 ft down. But I don't think the down counts right? 

And I'm working nightshift so I haven't had a good sleep to aid in recovery.
[iuolt4c] (score 2, diepte 2) True, though i guess I’m thinking of WR in the running sense rather than the Guinness sense.
[iuw58o4] (score 2, diepte 2) I would think that you'd want something less steep than Woody Ridge anyway, but he obviously knows what he's doing.
[iuwcjbq] (score 2, diepte 5) >Would be fun to do a mere mortals mini version of this for a couple weeks.

The [PUD Runners](https://www.strava.com/clubs/PUD-runners) Strava club does something similar in February. It was a lot of fun doing it this year.
[iupcnn9] (score 2, diepte 0) Thanks for sharing! I looked him up and found this [article](https://avltoday.6amcity.com/local-ultra-runner-reid-woolsey-shatters-world-record-in-monthlong-max-vert-competition?_amp=true) super impressive. Doing laps on the steepest trail from  530am to 9pm everyday.
[iuqn5j3] (score 2, diepte 0) Chris Fisher’s record from last year was crazy. Insane to see four people break it!

The Cirque Series Races are all about the quickest way to the top of each peak. A fun mountain running series! Alyeska is always a good time!
[iuwdvca] (score 1, diepte 2) I think I saw him when I was hiking the manitou incline in early October. We passed a guy who looked to be in his 50s and he said he was going for a record and doing the incline 8 times a day. Had to have been him!
[iuw95d3] (score 1, diepte 3) Agreed.

Also I think the evenness of the climb would probably matter at least as much as the overall grade of the segment. For instance Grassy Knob in Bent Creek works out to be about 1140 ft/mi but is very even the whole way up whereas Snooks Nose in Curtis Creek is about 800 ft/mi and is considerably less even. Having done more than a few hill repeats on both, Snooks is definitely harder on the legs.

Woody is definitely not the most even climb in the world and is fairly technical in places so it doesn't surprise me at all that he changed it up.
[iuwa6hh] (score 1, diepte 4) Haven't done Woody in a while, but I remember it having loads of high step ups, which is pretty rough, both up and down.  I'd definitely do better just doing repeats of something steady.

Even the trail up to rattlesnake in montreat might be good.  It's mad steep, but it's all dirt and no big rock steps.

Would be fun to do a mere mortals mini version of this for a couple weeks.
[iuwdp4t] (score 1, diepte 6) Love the name, thanks for the heads up.
[iut55rs] (score 1, diepte 2) Or spouses...
[iunny3v] (score -2, diepte 0) Good for him, though...and maybe this is an unpopular opinion...I'm not sure I'd call this a "world record" as it suggests that there's some significant number of other people also vying for it.

=== THREAD blrhdf ===
SUBREDDIT: r/AdvancedRunning
DATUM: 2019-05-07  SCORE: 3  REACTIES: 33
TITEL: Physcial Therapist Suggesting I Stop Running In Altra Shoes
POST (source_id=post):
I've been having IT/Knee Pain and tight glutes and calves, and after a reduction and eventually no mileage, rest and stretching the pain has not really gone away.

&#x200B;

I ran on a treadmill today on camera and she says as a heel striker, my shoes (today I ran in Escalante) aren't the best fit for me, and that I should look for something with more of a 4-8mm drop, that this would help my form.

&#x200B;

I've been running in Altra exclusively for 2 years. Has anyone been told this type of information before? 

&#x200B;

Any suggestions on an alternative? 

&#x200B;

I'm 6'2, 185lbs. WAS running 35-45 mpw.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[emrrvcl] (score 14, diepte 0) Go run barefoot on a soft surface to figure out how to run properly.

Remember how that landing feels and transfer that to the Altra's.

Your physical therapist is treating the symptom and not the cause.

In case you missed it, the cause is your shitty running form.
[emr4ue1] (score 8, diepte 0) I don't understand why, but there appears to be a lot of evangelism around Altra/zero drop/shoes that reminds me a little bit of the hype that comes with different diet choices.

If Altras don't work for you biomechanically, then try something else and see if it helps with preventing injury.
[emqxgep] (score 4, diepte 0) Are you still heel striking while wearing the Altra's? If you are that can definitely cause some damage, since there is not support in the shoe like a 4-8mm drop. I believe the whole point of switching to a zero drop shoe is to promote the switch to forefoot striking. I used to have knee and IT band pain when I heel striked but when I switched to the Escalante's I started slow and transitioned into forefoot striking. I don't have any knee or IT band pain anymore. Not sure of your exact situation but this could be part of the issue.
[emqqtve] (score 3, diepte 0) Personally i like the higher drop, but that is because I am being cautious from an Achilles surgery in 2016.  

At this point why not try a different style of shoe. If it has a chance of helping for something so easy to change. A whole lot easier than PT haha. 

Check out your favorite local or online store. Can always search the clearance section for something in your size. 

I like runningwarehouse.com  You can search/filter by just about any category.
[emqzncm] (score 3, diepte 3) .25 miles is 0.4 km
[emqymw8] (score 2, diepte 1 OP) Yes I am, I'm heel striking the worst in the Torin, the strike moves up some in the Escalante (not much) and am almost forefoot striking in Kayenta. I also have Topo Magnifly I heel striking in.
[emqzmz5] (score 2, diepte 2) I'd look into finding some information on how to switch to forefoot striking properly. In my opinion, the strike shouldn't be switching based on what shoes your in. The way it was described to me is that when you are heel striking, the impact that happens when your heel hits the ground radiates directly to your knee. Whereas the impact from a forefoot strike radiates directly to your calf which is what it was made to handle and is the natural striking position. Try running barefoot on the grass for a bit and you'll see that you'll automatically start forefoot striking. 

If you do end up wanting to switch you need to go very slow or you can cause injury in your calves until they are stronger and used to the pounding. I started by doing no more than .25 miles while forefoot striking for the first week and then slowly building up from there. .5 miles the second week and so forth. 

If you don't want change the strike I would definitely get some higher drop shoes so there is less impact on your knees from the heel cushion.
[emqzord] (score 2, diepte 4) ty
[emr69ix] (score 2, diepte 3) Strike shouldn't change too much with the shoe. Mostly a change in the drop helps to alleviate the impacts on the foot (increasing the drop has helped my calves to relax a bit on my hilly roads). I used many shoes (using the runscribe pods) and my changes into a forefoot striker are mostly due to my muscles becoming stronger and correlates with a higher cadence (from 170 to 180+ spm) .

&#x200B;

The OP, in my opinion, shouldn't try to increase his mileage until his muscles are ready for it. Which seems they aren't because of his strike—also, he is a bit borderline to overweight that may also be an indication of lack of fitness. I concur with his PT, 45 mpw is more than enough. He needs to concentrate in his strength and balance before anything else. Maybe more trail running and speed workout would help him to improve his strike.
[emr8ee6] (score 2, diepte 5) In my experience it doesn't work like that. You need to train to achieve forefoot striking. What worked for me was not my miles, but the workouts (I run no more than 28 miles per week, and my HM time is ~1:32). Specifically, speed workouts helps you to understand the mechanics of a good form and trails strengthen your muscles and proprioception.
[emr8f83] (score 2, diepte 6) 28 miles is 45.06 km
[emrai5g] (score 2, diepte 2) It may just be that your weekly mileage is too much for the time being.And if you are getting consistently injured at 35-40MPW, then it may be too much for now.

I know that when I made the jump from 25MPW to 40MPW I did it too aggressively, was always aching and injured, having to put ice somewhere everyday. I went back down in mileage despite the pride, and built up slowly to my goal MPW and don't need any ice on joints now to run an even higher weekly total.

Obviously YMMV, but it may be that you just need to pare it down and build up pain free (post getting past this most recent side-lining injury!) Good luck!

&#x200B;

(Also for reference I'm 6'2", was 185lbs at 20-25MPW, am now at 40-45MPW at 170lbs, so that may contribute to a decrease it joint pain and ligament inflamation (MCL was my personal demon) due to less loading, figured it was worth noting).
[emr1y74] (score 2, diepte 0) Is there a reason you are stuck to Altra/zero drop?
[emw9hom] (score 2, diepte 2) I was going to say something similar, just less bluntly. Years ago (during the Vibram craze) I started experimenting with my foot strike (mostly on trails), and over time successfully transitioned from heel to mid foot striking. But did it solve all my injury problems? No! Because I was still landing out in front of my body. Just on my mid foot instead of my heel. So I was getting sore and injured calves (extra strain), plus the occasional stress reaction in my foot. 

The real underlying issues--which it took going to a running performance lab to diagnose--were that 1) my hips were too tight, and 2) my glutes were inactive. Both of those things meant that my "pendulum" of my stride was shifted forward...I was reaching up and forward, instead of driving back with my butt. 

It was no easy fix--years of running wrong to unlearn--but hugely worth it. After some months of stretching and glutei activation exercises, my stride is shifted back under me (correctly), and I'm more efficient and injury-free. 

So if I had to guess, something similar may be happening with you (because if you've been running a long time, have a desk job, or spend much time in the car, you probably have those same problems I did.

So, expensive suggestion, go to a lab and get a full workup. Cheap suggestion, buy Running Rewired by Jay Dicharry and do the program. 

TL;DR: shoes are just a band-aid. ;-)
[emsw8zm] (score 2, diepte 0) There are likely some shoes out there that will help accommodate whatever your mechanics are doing, that's certainly an option and what most people choose.  It may be the quickest option.

But the last few years recovering from a serious foot injury, I'm a fan now for directly adjusting compensations in my mechanics, rather than adding something external to work around them.  It takes a bit of focus and time, but the results are long lasting improvements in capacity.

If you're up for it, consider trying to land a bit more midfoot.  I found it helpful to get that going with shorter strides by thinking about putting my foot back on the ground just about as soon as it lifted off. 

But to make that happen, its not just technique, its most easily done if your midfoot, ankle, tibia and hip rotations are working - and each doing their part.  If you don't know which one of those is your weakest link - thats a place to start. You can eval them somewhat on your own but probably better with a PT, prioritizing the key place to work is important.  

Not every PT is super familiar with this functional evaluation style.  If they're not using terms like the difference between your passive and active joint ranges, and good/bad and internal/external rotation capacities, then there may be other providers who can dial it in like that.  

On any note, maybe hips first, they are big, and as I understand it, often the most limited.  If your hips aren't doing their thing, the knee can take extra load to compensate.  

Here's the figure 4 external hip rotation that may be helpful to check out:

[https://www.youtube.com/watch?v=ippNPMSehYU](https://www.youtube.com/watch?v=ippNPMSehYU)

&#x200B;

Also check out the internal rotation version.  And then if you feel like all that is fine, consider approaching the 90 90 position.  But if that is challenging, there may be much room for improvement using easier options:

[https://www.youtube.com/watch?v=nLuvQCTPrcY](https://www.youtube.com/watch?v=nLuvQCTPrcY)
[emqrss7] (score 1, diepte 1 OP) Thank you! My local running store recommend the zero drop shoes and I had great initial success, but it is a store that pushes minimalist running and only carries Altra, Topo, Carson, Hoka, etc. Perhaps I should try a more mainstream store.
[emqzupl] (score 1, diepte 3 OP) Thank you, after running in the grass I'm assuming the behavior will carry over when I put shoes on again?
[emr3mk6] (score 1, diepte 4) probably not at first but it'll come easier as you do it more. I would be actively trying to forefoot strike with the shoes on as well.
[emr6zx0] (score 1, diepte 4) I definitely agree with your points there. I think what I was trying to get across more was I used zero drop shoes to force myself to switch to forefoot striking cause I wanted to be doing that instead of heel striking.
[emraiua] (score 1, diepte 6) I agree that speed workouts help you understand form but if you are not already forefoot striking the speed could potentially do some damage if your body isn't prepared for it. Taking it slow and easing into forefoot striking is still training and worked for me. I'm in no way an elite or even really a super advanced runner, but my HM time has dropped almost 30 mins in the past year and a half since I switched to forefoot striking. Everyone's different and its possible to come to the same place through different methods
[emrb6qi] (score 1, diepte 7) Speed workouts are part of most training cycles. Of course can be damaging, that is why you can't do those every week. They should amount to no more than 10% of the total miles per month. It is like one every two or three weeks. Then you have intermediate speeds that also help (tempo/fartleks). In any case the speeds are estimated using vDOT times and thus speeds are never crazy fast to put serious damage. In any case, he may try trail running, the impacts are decreased a lot and it will help him to strengthen his core muscles.
[emr0u23] (score 1, diepte 0) How athletics-focused is your PT? I went to a PT last year and ended up at a place that seemed to be focused on rehabilitating older people. It seemed like I was the youngest client by a few decades. When I came in talking about running a marathon I became the novelty "fit" guy that they didn't know what to do with. It was a joke to them, but really frustrating for me.

We did find some root cause problems (weak hips/glutes) but the running-specific advice that they tried to give was absolute garbage.

The guy I had told me that all of my HOKA shoes are garbage and only hurt people (say what you want about the brand, but that's overkill) and I should only run in Nikes or.. wait for it.. Vibram gloves. He told me that everyone that works in our local running shoe store (which is beloved by the community) is a scam artist that's just trying to sell people overpriced shoes.

When it came to actual physiology things, the PT was helpful. The running-specific advice he tried to give was very clearly someone just saying what they thought was right and trying to pass it off as fact because of their credentials.

I'm not saying you're having the same experience, but it's something to consider.
[emr1ibf] (score 1, diepte 1 OP) She's a runner herself and seems to know what she's talking about. I am a little concerned she thinks my weekly mileage is too much, when it's actually less than I want to be running. 

Did you end up going to a running specific PT?

After we watched the video of me running on the treadmill though, I can tell somethings up with my leg/form.
[emrczpu] (score 1, diepte 3 OP) Thanks, I am going to pare back mileage for awhile. This is my first injury in 3 years, I think it just comes from over use, I did 30 miles of a relay one weekend, a hard 10 mile race the next, then a half the weekend after that without chaning my weekly habits. I'm sort of an idiot.
[emrd0uk] (score 1, diepte 4) 30 miles is 48.28 km
[emr5f52] (score 1, diepte 1 OP) The toebox, and when I got my first Altra's (instinct 4.0) the back pain I had went away. I've had bad stress fractures in my toes and the Altras made me feel safer I guess.

&#x200B;

Also their social media and marketing got me. I'm a sucker.
[emtp2sw] (score 1, diepte 1) Truer words were never spoken. I know a few people who have had success with minimal drop or minimalist shoes. I know exponentially more who have tried and had to stop due to injury. It’s all based on a theory which is sound only in theory. The problem is that not only are humans not evolved to run on pavement (thus rendering moot the arguments in favor of using them on the road) but there’s no evidence that most adults will be able to undo the lifetime of adaptation to wearing shoes. Some unquestionably can, and it’s an easy answer for zero drop proponents to just say people need to work harder at changing their form and it will work. They might be correct, but there is no actual reliable generalized evidence to suggest that they are.
[emrghjf] (score 1, diepte 0) If you land on your heels in a zero drop shoe, you go into negative drop. If your cadence is already nice and high, then try landing midfoot for short duration and gradually increase over time. Or increase cadence.
[emrh9ul] (score 1, diepte 0) couple of things to consider that arent mentioned:

1. What is your cadence? if its below 160 i would call that your problem. 180 spm is the common suggested number, but anything about 170 would greatly reduce the impact of each step
2. Ankle mobility? this is the biggest factor in choosing how large of a heel drop you go with. There are several tests you can search online to see if you have adequate Range of Motion if your ankles online, but an easy one is sit with feet on the ground, knees over ankles, femurs parallel to the ground and see if your heels rest easy on the floor. if they do, try and lift your toes without lifting the ball of your foot.

&#x200B;

If you have poor ankle mobility AND you are running in zero drop shoes, you'll significantly increase your vertical oscillation. Speed up your cadence, work on ankle mobility to decreease vertical ocilation and you'll start feeling better
[emrky48] (score 1, diepte 1 OP) Thank you for your answer. 

My cadence according to my garmin is usually averaging in the low 160's. I know that needs to be higher.

I've never considered or thought of ankle mobility but will check it out. The test you have suggested I seem ok? I'll keep researching.
[emrl2s6] (score 1, diepte 2) Knee to a wall from at least 3.5, ideally 4 Inches, is another one
[emrz5k1] (score 1, diepte 1 OP) Noted. I’ll start working on it.
[eufslro] (score 1, diepte 1) Insulting someone with a username like that. I'm kind of impressed
[emry79u] (score 1, diepte 0) > *"I've been running in Altra exclusively for 2 years."*

> *"I've been having IT/Knee Pain and tight glutes and calves"*

yes?

a maybe more helpful answer, many runners rotate shoes/brands, daily

I very rarely wear the same pair/brand of shoes two days in a row

=== THREAD 1s4jq9f ===
SUBREDDIT: r/AgingParents
DATUM: 2026-03-26  SCORE: 19  REACTIES: 33
TITEL: Major edema in feet, refusing to see a doctor
POST (source_id=post):
Ugh, really just a rant, and I apologize for the novel.  I'd planned to visit my dad from this coming Sunday to the following Saturday, but my brother texted me in a panic Monday night that dad's feet were swollen beyond belief.  He tried to take my dad to the ER but dad refused.  (My brother is a business owner and this is his insane season, so he can only do so much.)  

My dad's caregiver made my dad call me Tuesday morning and tell me about it.  Apparently it was so bad his toenails popped off except for at the root end 1/4 inch or so. (So sorry for that image, it makes me cringe still)

So I jumped in my car Tuesday and drove across a few states to get to him early.  He not only refuses to go to the ER, he won't even let me send a message to his PCP through the VA patient portal.  He says they will keep him overnight at a minimum and he flat out refuses to spend a night in a hospital unless he has something like a broken hip.  He also refuses to let me put his compression wraps on his legs.  He has been taking prescription diuretic pills, and his feet and ankles are back to what I would consider mild (right) and moderate (left) edema.

He's got a heart condition and has lost mobility to the point where he probably spends 22 hours a day in his recliner, so not at all surprising that he is having this problem.  He's also now legally blind, is having a lot of pain from back degeneration and arthritis, and has other major health issues.  He says he has had a wonderful life, misses my mom (who died two years ago), and is simply ready to go.  I get that, and I support his decision not to do any major interventions, but this is so hard.  We've even discussed going to Vermont for medical assistance in dying, but he doesn't want to/ doesn't feel he would be able to make the trip from Florida.  I did convince him to make an appointment with a pain doctor, but he has to get an MRI first and that doesn't even happen for almost three weeks.  

Ugh.  I hate seeing him miserable and there's absolutely nothing I can do but keep him company.  This sucks so much.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[ocnmnvx] (score 34, diepte 0) If he's in bad shape, but refusing the hospital maybe it's time for hospice just to keep him comfortable.
[ocnreju] (score 16, diepte 1 OP) I think hospice would be a wonderful solution for him.  Unfortunately, hospice (completely appropriately) withheld food and drink from my mom after she stopped being able to swallow.  It's impossible to convince him they didn't kill her.  Sigh.
[ocnn5zv] (score 12, diepte 0) If he’s saying he’s ready to die, maybe he would agree to have a consult with home health palliative care or hospice care. They might come to the house to evaluate and have a conversation about what they can offer to keep him comfortable and safe. If he agrees then contact his primary care physician and they should be able to get the ball rolling. I know this is so hard, it’s a lot.
[ocnnysy] (score 10, diepte 1) Yeah, this is heart failure for sure. They’re going to want hospice care if he refuses ER.
[ocnrw0j] (score 7, diepte 2 OP) I may try to have another conversation with him about home hospice.  (see my above comment)  He may be more willing to take that route if the pain doctor doesn't pan out.
[oco456k] (score 7, diepte 0) Sounds like he’s in heart failure.  If he refuses treatment, let him.  Maybe he wants to die, and that’s OK.
[ocolfp4] (score 6, diepte 3) You could use the "Hospice has better pain meds than the pain doctor can prescribe" angle
[ocnsios] (score 6, diepte 0) You don't need his portal to contact the doctor. Call their front desk and just ask to leave a message stating your concerns. 

If you're not listed on his HIPAA permission the doctor won't contact you back without his permission but at least they will have your concerns noted.
[ocohnq8] (score 4, diepte 2) Your dad's situation sounds exactly like my father in 2023. He did end up in the hospital and was in renal failure along with CHF. He was adamant that he did not want dialysis. We honored his wishes and he passed. It was very difficult for us.  
I'm of the opinion the last gift we can give our dying loved ones is to honor their wishes. I'm sorry he feels that way about hospice. They could make him so much more comfortable.
[ocnrjfc] (score 3, diepte 1 OP) Thanks so much for the commiseration.  I think hospice would be a wonderful solution for him.  Unfortunately, hospice (completely appropriately) withheld food and drink from my mom after she stopped being able to swallow.  It's impossible to convince him they didn't kill her.  Sigh.
[ocnwves] (score 3, diepte 2) You're not getting access to his medical information at all if you do this. You are merely voicing your own concerns and observations to the doctor, who will use their professional expertise to discern if it has any merit. You don't need his permission to have opinions.
[oco6vcf] (score 3, diepte 1 OP) Yeah, totally agree with you,  It's just sad and hard to see.  I'm a southern girl and that's my daddy! (even though I'm 59 years old)
[ocnl7lc] (score 2, diepte 1 OP) Ugh, thank you.  What kind of urine test would I be looking for?  He actually pees mostly in a urinal bottle so using it would be easy.  But he had major blood work done just a few weeks ago and it was about normal for him.

 He's cognitively probably average for 86.  Basically competent but doesn't want to deal with paperwork or things like arranging repairs.  I'm honestly OK with him choosing to pass - not that I won't be heartbroken - I just hate seeing him suffering.
[ocnu38s] (score 2, diepte 2) Urine glucose test strips. They should be available as a generic from any pharmacy. You can get them with multiple things like blood, sugar, protein. It is a non invasive and pretty simple color change. You just look at the side of the bottle to see what the results are.
[ocnvfr1] (score 2, diepte 3 OP) Will check it out, thanks.
[ocro47o] (score 2, diepte 4 OP) Yes, this is the only thing that has a chance of working!  He's feeling better today, and his feet are back to normal.  Immediate crisis averted, I guess.
[oco7wx3] (score 2, diepte 0) If he will let you call his doctor, they probably would have him take a few extra fluid pills for a few days. It will make him more comfortable and keep him out of the hospital. If he doesn't, tell him at some point he will be begging to go to the hospital because he can't breathe.
[oct2aqv] (score 2, diepte 2 OP) Yeah, he's been using his oxygen more, but he's not coughing at least.  His feet seem to be back to normal today.
[ocv8cop] (score 2, diepte 4 OP) Yes.  He's been eating more salt lately for sure.
[ocp71vx] (score 2, diepte 0) My father’s feet were like that on & off the 3 months before he passed.   Is a sign his heart/kidneys/liver (any or all) aren’t working right.

Low salt diet, compression socks, elevate feet, walk walk walk and lots of diuretics was my father’s cardiologists suggestion.

Not moving really makes it worse.

If he’s refusing hospital then hospice is a good idea.  

But honestly the easiest way to get put on hospice is to go to the hospital and then refuse treatment.
[ocvlaic] (score 2, diepte 2) I was told by my father’s palliative care  doctor, this is the easiest way to get put on hospice.  And that’s what happened to both my parents. The hospital had staff that helped set it up.
[oct3gl0] (score 2, diepte 1 OP) Yeah, he can be high maintenance!  My brother is local and gets to deal with a lot of the day-to-say since I'm out of town.  So he would have to be on board with that approach, and he tends to baby my dad  more than I do!
[octrhjz] (score 2, diepte 2) I know it sounds like "tough love" but it's really not.  My Dad is easy going, pleasant, & has his mind.   I have been direct & honest that I don't want to be legally responsible for someone that looks like hell or makes themselves look neglected. 😜   It doesn't matter that he has his mind - a legal Duty of care relationships are established or may be just by participating in the care of an elder.      

So I have told him that we are doing everything right always --that his prior decisions Are the reason he is infirmed (true) he didn't want to drink his water, didn't want to get up and go pee in the middle of the night 1 billion times so he didn't drink enough while already having a large prostate & got a raging  UTI went into the hospitals. Got pneumonia in the hospital, total weakness, and then the first 30 days in Rehab. They didn't want to do anything with him.😳& he got about 3 more in the rehab because while they have a duty to provide the adequate amount of water, they don't have a duty to nag someone to drink it😳 and his mind was so super sharp UTIs his first symptom is it's like he gets delirious and nonsensical and I had no idea. Elder UTIs are like brain rot instead of urinary symptoms.

I totally baby my Dad & have created a monster🙀 in some respects, but it's really a use it or lose it situation.  Things I start doing too much for him he loses too quickly.  He has his mind except when uti. 

Since he's still 6'6 & 200lbs he is backbreaking dead weight/hoyer to be home instead of the quoted upwards of $28k per month (definitely not a long term option)  vs $15k a month to be in bed/one room etc, he knows he really has to be on board.  I found an amazing young lady to pitch in parttime 3 days per week for 6-7hrs & it still runs $2-$3k but she has a newborn & is on dialysis & varies her schedule/even last 3 months off but she has become family. 

   That your dad at least takes diuretics shows he wants to have some quality of life.  And I definitely feel for you and your brother. I absolutely would've 911. 

But if your father has his mind, it may be worth commenting for your brother's sake that he doesn't want his pinky caught in any part of the legal system because your dad wants to put off going to the hospital or a treatment.  A dnr or refusal of medical treatment looks a lot different in a facility vs not getting adequate care at home or worse any assertion that his mind was compromised when listening to him. I would rather call 911 & him refuse multiple,  licensed & trained people. 

   My exhusband is a certified estate planning attorney & generally a paranoid person so his paranoia on some legal things made an impression on my brain. 🤷‍♀️
[ocrxyft] (score 1, diepte 5) That's good! I tell ya, Old men are a pain to take care of. Worse than toddlers. (My father is definitely in that category)
[oct1xw0] (score 1, diepte 6 OP) Hahahahaha, you're not even a little bit wrong!
[ocnvclh] (score 1, diepte 1 OP) Thanks.  I'm reluctant to do something without his permission but I'll try to talk to him more about it tonight or tomorrow.
[ocrmhc2] (score 1, diepte 3 OP) Thank you for your compassion.  I agree with you completely.  As another poster says, the only thing that might get him on hospice is telling him their drugs are really good :)  

Immediate crisis seems to be averted, though,  His ankles are both back to normal and I haven't seen his feet yet, but his slippers looked a little loose.  He's feeling much better so far today overall.  I really thought I would wake up to him dead this morning.
[ocoazxp] (score 1, diepte 1 OP) I'll talk to him about that.  Thanks.
[ocp9y9s] (score 1, diepte 1) Agree.  If his feet are blowing up it’s likely he has water on his lungs.   Which makes it hard to breathe.
[ocv06a3] (score 1, diepte 3) Really keep an eye on his salt intake. Canned and boxed foods have a lot of sodium and sodium causes fluid retention.
[oct2h0s] (score 1, diepte 1 OP) Interesting.  I hadn't heard of that approach to getting hospice.  Thanks!
[ocy4ke2] (score 1, diepte 3 OP) Thank you.  He seems better today but it's not like this won't happen again, so it's good to know.
[od2e411] (score 1, diepte 4) My father was like yours late summer. 

But at least he knew  exactly where medical care would stop. He had been saying no surgery of any kind for well over a year.

But then he was the one to call 911 when he couldn’t breathe ( he was on oxygen) and his heart rate was only 30.
[od42b96] (score 1, diepte 5 OP) 30 is impressive!  How's he doing now?

I think we might be siblings.  My dad has said no surgery for years.  But he got a terrible nosebleed 15 months ago or so, to the point where there was a foot-wide pool of blood on the floor.  (blood thinners ftw)  He did agree that I call 911 for that!  So you're absolutely right, no telling what he'll actually do when the rubber hits the road.
[odn8hq1] (score 1, diepte 6) Impressive??  In the following week he would fall asleep at his chair  and i would watch him and think he was just going to stop breathing.

He passed 1 1/2 weeks later.  (Last fall) He chose to go on hospice rather than having surgery.  He had been very sick for years.  We took him home, he had home health care.  It was quick.
[odo5th9] (score 1, diepte 7 OP) Just a lil joke about his heart rate, in poor taste.  I'm truly sorry if it was upsetting - we use a lot of dark humor around here and I let my typing get ahead of my brain.

May his memory be a blessing to you.
[ocq2517] (score 1, diepte 0) Have a conversation with him...I have told my nearly 93yr old father who is hoyer, bladder & bowel incontinent, & nearly a veg from neck down that he can either "get busy living-taking meds, doing pt & ot, eating, following directions (I am his 24/7 carer) or he can get busy dying & let me call hospice.  I am either all in or all out.  Elderly parent is stressful enough without refusing care or meds.
[ocnjw3j] (score 0, diepte 0) Go to your local drug store. Get the pee on a stick color things. Make him pee in a cup. Use the test strip to dip into the pee to see what is going on. Then call his doctor and ask for help. Unfortunately if he is still cognitively there he can choose to not go to a hospital or doctor. He can choose to pass away. I know that is a sad and uncomfortable situation, and I am very very sorry.

=== THREAD 1vqyvcr ===
SUBREDDIT: r/weddingplanning
DATUM: 2026-08-17  SCORE: 3  REACTIES: 33
TITEL: Shoes for a twelve hour wedding day when heels are not happening
POST (source_id=post):
I am on my feet from about nine in the morning through to whenever the band stops and I already know heels will not survive that. Every flat I own either looks cheap next to the dress or has me limping by hour three. My feet are narrow enough that most of them slip at the heel too, which rules out half the pretty options. What did you actually wear, and did it hold up once the dancing started?

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[p49b0mb] (score 26, diepte 0) Remember that if your dress is floor-length, the shoes will never be visible next to the dress. So it really, *really* doesn’t matter how they look.
[p49ajcm] (score 10, diepte 0) i opted not to do a second look so i got a pair of bridal converse and changed into those immediately after the ceremony lol
[p49b41m] (score 4, diepte 0) I have foot and pain issues and I wore white Birkenstocks. They were comfy and honestly not that bad looking.
[p4bux8g] (score 2, diepte 1) That’s not true.
[p49bp20] (score 2, diepte 0) I hate heels and I have a pair of Kailee P flats that look nice and bridal to get me through the day! I have not worn them for hours on end yet, but I'm hoping they'll work. I recommend maybe getting a pair of soft ballet flats to swap to in case your feet start to get beat up at the reception. [Here's the link to their website](https://www.kaileep.com/collections/bridal-shoes?utm_source=google_ads&utm_medium=branded&utm_campaign=search_-_purchase&gad_source=1&gad_campaignid=20535289149&gbraid=0AAAAADOf6swGwpts1mI-w8N3iXVqN-Vd_&gclid=EAIaIQobChMI5OjVu5molgMVClpHAR2HAykHEAAYASAAEgLEB_D_BwE), they have a lot of options for non-heel bridal shoes or even low/kitten heels.
[p49jcux] (score 2, diepte 0) I only wore heels for the ceremony and pictures. I took them off immediately after. Bought a really cute pair of sparkly flats to wear the rest of the time. They ended up coming off and i went barefoot.
[p4b8ree] (score 2, diepte 1) i had cute platform wedges with a fairly small heel and i STILL went barefoot halfway through dinner. i loved it
[p4d2lfn] (score 2, diepte 2) Yeah. My heels were like wedges. They were still too much.
[p49l8e4] (score 2, diepte 0) Naturalizers! Wore them for ten hours and my feet never hurt. Here are the ones I wore (and they come in narrow!):

https://www.naturalizer.com/product/womens-vera-dress-sandal-3019511/white-leather-ec0235773
[p4b17pf] (score 2, diepte 0) I wore heels for the ceremony and initial photos and quickly changed into some Keds triple kicks—they have some fun sparkly ones that look a bit nicer. They were still tennis shoes, but I was definitely ready for comfort after 2-3 hours, even wearing comfort heels.
[p4bjhdw] (score 2, diepte 0) I can play baseball in any heels from Naturalizer!
[p4csjjt] (score 1, diepte 1 OP) That sounds like a plan lol
[p4fbbz0] (score 1, diepte 2) And you can always dress up a pair of Converse (or other gym shoes) a bit by swapping the laces with satin or lace ribbons. I think wide white satin or satin in a color matching your wedding colors would be pretty.
[p4kro00] (score 1, diepte 1) I got mine customized on Etsy! Embroidered with my wedding flowers and wedding date.
[p49bh8z] (score 1, diepte 0) I am doing heels for first look, photos and ceremony. Then we are going to switch out to matching sneakers. I want to dance all night long without having to worry about foot pain ha
[p49bpao] (score 1, diepte 0) I also had a chunky pair of heels for pictures and the ceremony (my husband is significantly taller than me, and I got back pain after the engagement shoot in flats), and then changed into a pair of box fresh trainers for the evening.
[p49bysm] (score 1, diepte 0) Platform heels for the ceremony and pictures and then switched to platform tennis shoes for the reception.
[p49h232] (score 1, diepte 0) I wore some navy blue kitten heel Aerosoles.  And then wore my Birkenstocks once first look, ceremony, and first dance were done.
[p49jid9] (score 1, diepte 0) I wore sparkly gold kate spade sneakers for the ceremony, photos, and the whole party. The sneakers weren’t visible in any of the ceremony or first look photos/video because my dress was floor length
[p49omeb] (score 1, diepte 0) I had flats that sadly were way less comfy than I hoped they will be but if I could go back, I would have worn something like the petal sandals from Shapen. Super soft leather and very chic. 

https://preview.redd.it/c88zfap6bzjh1.jpeg?width=1125&format=pjpg&auto=webp&s=56e909eb5ee54b2e4e45ebee3c6f8339ad159108
[p49tgbc] (score 1, diepte 0) I wore heels for the ceremony, pictures, and dinner then for the reception I changed into white rothy flats! They were so comfortable and they still looked super cute in pictures!! I changed into a shorter dress so it was important to have something that I wouldn't mind people seeing & they were perfect. Bonus points I also wear them to work all the time now!
[p4bt0mf] (score 1, diepte 1) Do the Rothy shoes have any support? I just ordered a pair today as a possibility for welcome drinks (as a guest.) I’ll be walking on cobblestones and want something comfortable. They look really cute but also kind of flimsy so I’m glad yo hear that yours were comfortable.
[p4c438v] (score 1, diepte 2) I think they have really good support as far as flats go. The bottom is very cushioned too, it’s almost like slippers!
[p4fatml] (score 1, diepte 3) Thank you for the info! My DH is 6'6" so I can wear heels even though I'm 5'10"+, but I have flat feet and I like the stability of lower heels or flats. I'm looking forward to trying them!
[p4a2nbm] (score 1, diepte 0) I did a Vegas wedding, im taller than my husband, and it rained. I needed sturdy flats more than I needed a dress. The ones below were perfect, they come in white and pearly/opal sheens. Bonus I could match my nails to the pink-y pearly ones. 

https://marcjosephnewyork.com/products/east-village-women-white-pearlized-grainy
[p4a3eyt] (score 1, diepte 0) I bought a pair of Keds from their crossover with Rifle Paper Co—got em on eBay! They are embroidered with flowers that are vaguely close to my color scheme.
[p4a9woc] (score 1, diepte 0) Was fulling planning on rocking my new balance daily sneakers (it’s a long poofy dress, no one can see) since I have feet issues. But the sparkly silver Rothy flats (The Point) worked surprisingly well
[p4apiqd] (score 1, diepte 0) I changed in to custom embroidered converse. Feet were great the whole night
[p4cosvj] (score 1, diepte 0) For a twelve-hour day, I’d focus on a dressy flat or very low heel with a secure heel counter and an adjustable strap—pointed-toe Mary Janes or closed-toe slingbacks are often much more secure than open-back flats for narrow feet. A thin cushioned insole or heel grip can also help fine-tune the fit. Try the full setup at home first, then prioritise the pair you can comfortably dance in ✨
[p4ctmkl] (score 1, diepte 0) I wore vionoc flats all day, so comfy. After dinner I changed into white birkenstock flats. A++ decision on both ends
[p4ce4jy] (score 0, diepte 0) I wore hey dudes all day and then aft the end of the night when I went to sleep I put on Dr. Scholl's Tired Achy Feet Soothing & Reviving Foot Mask.
[p4aaec5] (score -3, diepte 0) Either wear heels or sneakers. Dont try and do a fancy flat since it’s just sad.

