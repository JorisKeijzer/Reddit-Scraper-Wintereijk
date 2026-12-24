# Label-batch batch_0357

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
Schrijf het resultaat naar `batch_0357.labels.json` in dezelfde map, als JSON-lijst:
`[{"post_id": "...", "label": {...ThreadLabel...}}, ...]`, één item per thread
(5 threads: 1cpmwtt, 7ybay7, 3a1fea, eqijxc, da3gjb).
Importeer daarna met: `python -m vocscraper import-labels`

=== THREAD 1cpmwtt ===
SUBREDDIT: r/AmazonFC
DATUM: 2024-05-11  SCORE: 15  REACTIES: 35
TITEL: Zappos shoes 
POST (source_id=post):
I haven’t ordered my shoes yet, I was wondering if y’all had any suggestions on which brand is more comfortable. I plan on getting insoles eventually for wtv shoes I get. TIA:)

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[l3m66x6] (score 21, diepte 0) Another vote for Reebok Fusion Flexweave. Look like sneakers, super lightweight, and they breathe! I've had 2 pairs and am getting ready to order a third. Good selection of colors also!
[l3lvvul] (score 11, diepte 0) Keens are pretty good, been working for about 2 1/2 months now and my feet feel great. Just remember any new shoe you buy will take about a week or two to break in.  You can break them in faster by wearing them around everyday before you start work so that way on your first day on the floor your feet won’t kill you. (Ballerina trick)
[l3lryfn] (score 7, diepte 0) I been here 6years all of them sucks still haven’t been able to find a good pair lol
[l3mswwq] (score 5, diepte 1) I had these and the composite toe box was digging into the side of my big toes causing lots of pain. Couldn't wear them. I even had the extra wide and still had issues. My feet are not even that wide. Don't recommend it
[l3lzgvp] (score 4, diepte 1) This is it. Reebok Fusion Flex weave is where it's at. 


Looking forward to ordering a fourth pair as soon as my credit resets in three weeks.
[l3mc7k2] (score 4, diepte 1) Agreed. Own two pairs and they’re the best I’ve had!
[l3mltgv] (score 4, diepte 0) If you have large feet get the Keen Utility in a wide. The composite toe box is asymmetrical which gives you more room for your toes.
[l3mqxq5] (score 4, diepte 0) Keens! I have 3 pairs! They are super comfortable to me
[l3mgl90] (score 3, diepte 1) Buy $200 keen boots , cost about 60-80 bucks on top of the credit. Well worth it
[l3ltn68] (score 3, diepte 0) Rebook Flexweaves and get the portalus insoles
[l3nddsk] (score 3, diepte 1) I love Keens in general, but the cap in their safety shoes always hurt me.  I’ve tried different widths and sizes but they all hurt in the end.  

Best results I’ve had are with Reeboks and Timberlands.

TLDR:  everyone’s feet are different and what works for one doesn’t work for another.  Zappos returns are easy and they usually give you the credit back to order a different pair right away.  Don’t be afraid to return them if the first pair doesn’t work out.
[l3maxpc] (score 3, diepte 0) The Keen low top has been a great shoe for me. Was a totally random pick.
[l3mbc1j] (score 3, diepte 0) Keen Utility has good shoes. Very light and spacious for your feet imo
[l3mgpow] (score 3, diepte 0) Keen boots, get ones that are 180-215 before credit. You’ll end up paying 60-80 bucks. Well worth it though
[l3mnu81] (score 3, diepte 0) Avenger Work Boots are so comfy. And super durable. So they are a 10/10. Highly recommended.
[l3mugxb] (score 3, diepte 0) Timberland Pro Radius Composite Safety Toe and make sure you have good insoles. I usually get a half size bigger since my feet swell from being on our feet for long hours and I wear thicker socks like merino wool to prevent blisters and keep my feet comfy/dry. These are good if you’re walking around a bunch I would say.
[l3ndzm2] (score 3, diepte 0) Im yet to have any luck with finding good safety shoes from zappos but if you search for them on Amazons app the like 40 dollar ones are actually comfortable as hell i just miss the days before the safety shoes😭
[l3nl2hj] (score 3, diepte 0) Keens is the way but make sure to replace the shoe laces. 
Not sure if they added more brands but I know for sure hiking brand shoes like solomon are the best when it comes to comfort.
[l3m2tms] (score 2, diepte 1) All the ones I get for free hurt like hell. I end up buying my own for 30-40 bucks. lol
[l3n0t17] (score 2, diepte 1) Agreed, I've been buying these for 3 years now after trying other shoea and keep coming back
[l3n7uto] (score 2, diepte 0) I got Reebok Flexagon. They hurt at first but now they're more comfortable. I did change the insoles but I think the ones they came with might have been better. I'm still new so I need to figure out the right insoles.
[l3ncz21] (score 2, diepte 0) CAT. Feel so comfortable
[l3noxvx] (score 2, diepte 0) I'm a nautilus person and for me, I don't need to bother with getting inserts as the insoles come with memory foam, they are the COMFIEST work shoes I've ever had
[l3ntlhz] (score 2, diepte 0) I have the Timberland Pro Powertrain Sport Mid Alloy Safety Toe EH Black Ripstop Nylon. I definitely recommend them.
[l3ooa6x] (score 2, diepte 0) Get what ever you think looks good. Just make sure you get extra wide so your toes have room in the safety cap.
[l3pbiwe] (score 2, diepte 0) I used to work in an aerospace company only reason why I don’t anymore is they sent the work to Mexicali and closed down my site but even at Amazon my top brand is wolverine’s
[l3rw0ng] (score 2, diepte 0) They all suck, but the only one I would recommend are the Reebok Flexweave Fusion. I go a half size down since they fit like boots (I have medium/narrow feet). I go the white ones and out of all the safety shoes I had, they were the most comfortable and breatheable.
[l3lnm7a] (score 1, diepte 0) Welcome to AmazonFC, please be sure to read our submission guidelines and remain respectful of your fellow users. If this post isn't up to par with our submission guidelines, please make use of the report feature. Once it crosses a certain threshold the post will automatically be removed for moderator review. See [Amazon Resources Mega thread](https://www.reddit.com/r/AmazonFC/comments/umjgzv/amazon_resources_megathread/) here. We have a [Discord](https://discord.com/invite/t7jARCs) for those wanting to socialize on a different level with the community. Please enjoy your stay!


*I am a bot, and this action was performed automatically. Please [contact the moderators of this subreddit](/message/compose/?to=/r/AmazonFC) if you have any questions or concerns.*
[l3of22f] (score 1, diepte 1) I've tried quite a few different zappos shoes and I will vouch for keens as well. They're the only ones that have been comfortable for me
[l3rzffh] (score 1, diepte 2) I have this issue with my big toe. I'm currently using 4e new balance and while it's the best I found I do still get some toe pain on the side. I'm not sure if width is really my issue. Have you found shoes that don't cause this?
[lkh3wns] (score 1, diepte 3) Keen Flint II Sport Carbon Toe have an asymmetrical toe box, which gives my toes room, without rubbing. Most of the Keen safety shoes have this feature, which is why I own 1 pair of Keen boots, and 4 pairs of the composite-toe sneaker style. Women's 8.5 W were too short, but  9W were too big. 9 regular made my toe rub. Worked with the Zappos person, and found that a Men's 6W is my perfect size. Received and sent back like 5 pairs of shoes before trying these.
[l3nyw33] (score 1, diepte 1) I have fat feet and these were great for me, 2 pairs of socks though l. One lightweight and one thicker. Don't go 3 pairs
[l3n7d16] (score 1, diepte 0) Timberland boots
[l3o837f] (score 1, diepte 0) Fuck that they all suck im gonna wear plain nike shoes
[l3pmdhk] (score 1, diepte 0) Volcoms
[l3m5o07] (score -6, diepte 0) Wear your own shoes if u don’t wanna ruin your feet all of them are terrible

=== THREAD 7ybay7 ===
SUBREDDIT: r/Plumbing
DATUM: 2018-02-18  SCORE: 2  REACTIES: 35
TITEL: Main Sewer Line - 42' feet into camera scope, please help!
POST (source_id=post):
Hi everyone! 

So I bought a house and had an inspection and countered at a reduced price which we're happy about. The only open open is the plumbing inspection I ordered that can be discussed with the seller. We wanted to get an idea on the main drain pipe though so hired a plumber but unfortunately I am traveling and couldn't be there. They sent the video but no report and we need to act quick. I've uploaded the video to youtube. 

https://youtu.be/y0cDCfVLebA

The main pipe looks really good except for the section at 42'. 

1) Is this a significant amount of roots? The house is build in 1980 and was never redone.
2) at 25' is this where the plumber says it's out of the house? Meaning starting from the front foundation out towards the front lawn. Issue is there is a big pavi-uni 

Curious on everyones thoughts! 

Thanks in advance!

Steve

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[duf5g7w] (score 3, diepte 2) Yeah should be good to go after a rodding.
[duf6khv] (score 3, diepte 4) No I can’t. No idea on where you’re located and I’m not here to throw out a number that could be completely wrong for your location. Contact a few local plumbers and see what their rodding rates are. Shouldn’t take more than 2 hours based on what I saw in the video.
[duf2no5] (score 2, diepte 0) Naw, just needs a rod.
[dufcyqi] (score 2, diepte 4) You don't get roots from pipe in good condition. No matter what you claim this is something that may turn in to a replacement sooner then you think. Save up, you may not need it but I have replaced many that started like this.
[dufx3n6] (score 2, diepte 3) Even in the 60s we had rubber gaskets that sealed the joint. They keep the roots out fine for a while, but once roots are getting in the system is broken and will need to be worked on at some point.

Also roto rooter is a company name, not the name of a tool FYI.

Edit. Also some very locational advice, city sure as hell won't handle the main connection here on a replacement, and snakes can punch through clay lines very easily at times, which may make replacement required.
[duf3pd9] (score 1, diepte 1 OP) An auger you are referring to? Nothing overly concerning then?
[duf5zib] (score 1, diepte 3 OP) Can you elaborate on what's involved for a rodding and for 80 feet of overall sewer line. Thanks!
[duf8lob] (score 1, diepte 5 OP) Having just that information that you provided is awesome. Much appreciated. A few hours of work and then using a root killing product and I should be good to go.

Thanks a lot for all your help!
[duf6263] (score 1, diepte 1 OP) Thanks for the response. Can you elaborate on what is involved in the original cleaning for an 80 foot span. Roots located at 42 feet.

What do you recommend for a product for the root killer. No issues with it eating at the pipe? How does it get to the top and sides of the pipe? Any good products you recommend would be greatly appreciated!

Thanks again
[duf8jug] (score 1, diepte 1 OP) That's what I'm worried about but as you stated and a few of the other people on here it doesn't look bad at all which is nice. Cleaning out the roots and using a product appears to be the consensus!

Appreciate the detailed feedback!
[dufcooj] (score 1, diepte 2) You should never have roots in your line.  If you have roots in your line, it's broken.   If something is broken you replace it.
[dufcrw2] (score 1, diepte 3 OP) You think you're going to replace every line that gets some roots in them lol? Do you have any idea how costly that is and how quickly you can get roots?
[dug1pal] (score 1, diepte 4) Every clay sewer will get replaced, yes.
[dug51a1] (score 1, diepte 5 OP) Absolutely. Just you don't replace it on first sign of some small roots. You can either use foaming product diligently or I guess use an auger first then foaming product diligently. That's where I'm hungup right now... Whether the auger is needed
[dufcnfc] (score 1, diepte 1) Removing all the roots is not a true statement.
[dug32mm] (score 1, diepte 5) Chemicals like copper sulfate can help, but are not a guaranteed fix at all.

More then likely the seals rotted away, they we're probably there at install. I installed miles of clay pipe, concrete pipe, some asbestos pipe, and dealt with a lot of Orangeburg.

Once roots get in it's a matter of time till it needs to be repaired at the intrusion or replaced completely. You can keep killing the roots but they will keep making holes bigger. I also don't snake clay pipe without a waiver though, if roots are getting through at a week connection a snake can punch right through if not done by someone skilled in it. Not saying it is guaranteed to go through, but it can.

Saying roto rooter when giving advice about a snake seems stupid, someone will google what you say and get nothing but ads for the company, and in a lot of places that specific company has some shady practices.  Give them the proper name to help them know what they need.
[dug6r01] (score 1, diepte 7) Funny thing I have been here for over 4 years almost exclusively in this sub giving my advice away for free that I usually charge for, including trying to keep spam and assholes out of here for free.

I was being nice and trying to lead you to the correct information. The clay pipe had seals, that's how it was installed. When these seals go bad is when roots get in. If roots can get in, stuff can get out and contaminate soil also.
[dug47na] (score 1, diepte 4) With no seals in Wedge-Lok, I wonder how we ever got a water test.
[dug4wcd] (score 1, diepte 5) This was 1962, small town, good ol’ boys. The test was buying the inspector a beer or two.
[dug6386] (score 1, diepte 6) In '62 Phoenix was a small town.  That never would have passed.
[dug6vr1] (score 1, diepte 5) I was trying to be nice and give him a way out, but the ignorance is shining too bright.
[dug49e2] (score 1, diepte 1) Starting to sound like elder abuse.
[dug574m] (score 1, diepte 2) Dad loved it and I had to watch him to keep him from doing too much. I gave him a small bladed shovel. I once caught him picking up a 20 foot tree trunk by himself. I could not even budge it. I made him put it down and I got my chainsaw out to cut it up. He was mad because “I did not need to do all that extra work. It was just a tree trunk.”
[dufvk4g] (score 1, diepte 0) I think it's going to be a problem ever 5 years based on what I see. There is also a belly, a sewer repair might be worth it if it needs a snaking more often then that.
[dug4vh8] (score 1, diepte 1 OP) Hi there, thanks for your response. The belly you mean the part after the roots (after 42') where it drops into water ?

My plan is to do every 4 months root killer with foam action as standard upkeep. Still debating whether to get it initially done with the auger then the 4 month treatment.

From other posters and a lot of research, it seems if you're very diligent with it you can really keep it under control for a long time.
[dug8ojx] (score 1, diepte 2) I would agree. The roots aren't too bad in this case. But second thing, no tampons or baby wipes should be flushed in this situation.
[dug9fib] (score 1, diepte 3 OP) Absolutely. We're good with that but a good reminder is needed. Especially with friends coming over with babies!
[dugcugn] (score 1, diepte 4) I recommend a nice framed sign, in the powder room bathroom. The house warming  could turn into a house issue very easily.
[dugeblh] (score 1, diepte 5 OP) Might just go the diaper Genie route in each bathroom. Works for wipes, tapons and diapers.
[dugpt99] (score 1, diepte 6) Good call!
[duf5kph] (score 0, diepte 0) You can buy a root killer and treat your sewer line twice a year after the initial cleaning. You will never have a problem as long as you don’t miss a time.
[duf707k] (score 0, diepte 0) Have plumber use the clean out to run a Roto rooter through line. If he uses a cutting head it will get rid of all roots. Those roots really do not look that bad. 

Use any root killer. There used to be a company called Root-Rid that I really liked. I cannot find their product any more. They would send me a postcard when it was time to use their product.  

The root killer is just copper sulphate. It will not hurt the pipes or your trees. 

Sometime down the road, you can think about replacing the sewer line with PVC. I put my 70 year old father digging his out. It took him about 2 weeks. It was great having him busy and leaving me alone for 2 weeks. You will probably need a permit. City will handle the connection to the main. We have not had any problems with the sewer line since we did that. We did lose 7 trees after taking out clay sewer line though.
[dug296m] (score 0, diepte 4) I agree that the system will eventually need work. I used Root-Rid for 10 years faithfully and never had to have the line cleaned. Before that, the line had to be cleaned every 2 months. Our system had 2 foot sections of 4 inch clay pipe. It never had any seals on it. The pipe was just slip fit with no evidence of ever having any seal of any kind on it. The tree roots would work their way in through the joints. The pipes themselves were perfect when I had my father dig them up. The house was built in 1962.

I am a handyman. I have used Root-Rid or a product like it on several of my customer’s houses. It is effective and a lot cheaper than replacing a sewer line. $5 every 6 months. Many of my customers do not have money to replace a sewer line. 

I know that Roto Rooter is a company. You understood what I was saying. 

In my area, the city does the final connection to the main city line if the homeowner is doing their own work. I should have been more clear that different cities have different rules. The OP would have found out about this when they pulled the permit anyway. 

I saved a lot of money and kept Dad out of my hair for 2 weeks by having him do the digging. Dad has had dementia for years but still had a strong body. He is 88 now. He loved to go out and do work like this as long as he could.
[dufqqux] (score -1, diepte 2) This is obviously a clay sewer pipe. The pipe pieces are laid together with no sealer in the joints. There is nothing to keep the roots out. This is what was used for many years. You either run a roto rooter through them or use root rid. There will always be tree roots in them. Nothing is broken. It is just the way they were made. Until PVC came along, this is all there was. I have seen much worse root problems than this and the system was fine. There were no breaks or cracks.

=== THREAD 3a1fea ===
SUBREDDIT: r/running
DATUM: 2015-06-16  SCORE: 12  REACTIES: 35
TITEL: HELP! My feet go into crazy cramps when I run.
POST (source_id=post):
I've been trying to get my running on for some months now, but I've had to stop for various reasons. One reoccuring reason is though that my feet cramp like a motherfucker after just a few minutes. I have had a running test done, bought shoes that's supposed to fit and work and bought a pair of soles to support my feet even more, but it just gets worse!
I don't know what to do! Any advice, help,what not is very welcome!

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[cs8cxws] (score 3, diepte 0) Are you drinking enough water during the day? I usually only cramp from dehydration.
[cs8dhf7] (score 3, diepte 4) How long have you been running? If you're a new runner, maybe you're confusing the term cramps with just general discomfort?

There is a whole network of tiny little baby muscles in your feet and lower legs that work differently when your running. They might just need some waking up, if you're starting running from scratch or are using a new pair of shoes. Best way to work on that is the same way you build any other muscle- tear and rebuild. Leave plenty of time to let the things grow back stronger, and don't push them to the point of significant damage which causes time off.
[cs8e4bn] (score 3, diepte 1) Water, bananas, stretching, good fitting socks and shoes. This is what helped me get past my foot cramps.
[cs8kliu] (score 3, diepte 3) Well, potassium. Bananas are a good source is all
[cs8oxz8] (score 3, diepte 3) People always say water and bananas, but the money is really in pickle juice to get rid of cramps.
[cs8de4z] (score 3, diepte 0) This was a serious issue for me in ski boots after being away from the sport for a while. It may just be your feet adjusting to the new activity. You can strength train your foot. Look into things like toe yoga, picking up marbles, squishing a towel. It sounds a bit silly, but it helps. Your shoes are probably fine.
[cs8qeag] (score 2, diepte 4 OP) Okay, thanks
[cs8dg2h] (score 2, diepte 0) Possibly a stupid question, but are your socks roomy enough? I recently had bad foot cramping for the first time after getting new socks, and I'm pretty sure it's because they were too tight and causing my toes to curl.
[cs8e8tv] (score 2, diepte 1 OP) Well, I bought running socks and I don't think they are to small, but I'll try out some other socks and see how it goes!
[cs8dgcp] (score 2, diepte 0) Do your feet cramp when you walk?
[cs8lk1j] (score 2, diepte 2) I'd get some different shoes, because those shoes are not working for you. If they are not working for walking, there is nothing you are going to be able to change regarding stride etc. to make them work for running. 

Make sure you are being good to your feet on your off time. When you are home, take off your shoes.
[cs8d2ow] (score 1, diepte 1 OP) Yes, I drink a lot of water, so I don't think it could be that
[cs8d81g] (score 1, diepte 2) Not an expert, but I think cramping usually points towards diet related issues.  If it isn't the water intake, it could still be the way your body utilizes the water. Are you getting enough salt, potassium? How far in do your feet start cramping?
[cs8dcy9] (score 1, diepte 3 OP) Altmost right away - I feel like it might have something to do with the way me feet land on the ground?
[cs8e7t2] (score 1, diepte 5 OP) It feels like cramps, but then again, I'm quite new. It first began when I bought expensive runningshoes actually. Could it be because I'm running "correctly" now? So my muscles need to wake up, as you call it?
[cs8foef] (score 1, diepte 6) Maybe? Like I said, I'm no expert. Don't be afraid to try different things, and focus on small, sustainable improvements. Sounds like you'll be going through a lot of new experiences and physical changes if you're relatively new to the sport.

I've never purchased expensive running shoes, so I can't comment on that. There is such a good thing as good form, and while shoes can promote better form, you can't rely on the shoes to do all the work.

Keep stretching, watch your sodium and water intake, and just keep on keeping on, I would say.
[cs8jqvx] (score 1, diepte 7 OP) Thanks for your input - I really appreciate it
[cs8hu04] (score 1, diepte 4) It's true I had major foot problems when I had an electrolyte imbalance. I had to take a saline laxative one time and one of my feet went numb for a couple months. Make sure your electrolytes are good. Bananas, milk and sports drinks every time you sweat.
[cs8joxk] (score 1, diepte 5 OP) what do you mean with sport drinks?
[cs8k77g] (score 1, diepte 6) >what do you mean with sport drinks?

To drink them, preferable, or I suppose you could do some sort of sports drink rectal infusion. Whatever floats your boat. The point is to replace lost electrolytes from sweating when you run or workout. It keeps your electrolytes balanced, hopefully, and prevents problems associated with electrolyte imbalance, like cramps. Or in my case, my foot went numb for two months. Ect...
[cs8jyx6] (score 1, diepte 2 OP) Bananas? Really?
[cs8kkme] (score 1, diepte 3) Filling and great for your joints.
[cs8pip2] (score 1, diepte 3) Yes. The potassium in bananas is good for muscle cramps!
[cs8e9xi] (score 1, diepte 1 OP) Oh yes, I've heard of this before! I'll totally have to look into it!
[cs8jt2d] (score 1, diepte 1 OP) Not normally no, but in those shoes, yes. Also, I used to be a waiter (stopped in october) and after very long shifts, my arch would hurt/cramp like a bitch
[cs8gp1v] (score 1, diepte 0) try less foot support or even running totally barefoot on lush grass(bonus it feels amazing).
[cs8jud5] (score 1, diepte 1 OP) Actually, I do this when I give up on the shoes. I'm running on a treadmill these days though, but without shoes from time to time
[cs8h812] (score 1, diepte 0) I recently bought new running insoles for my shoes to help get rid of plantar fasciitis...what they actually did was cause my feet/calf muscles to cramp up for the first 4-6 miles of any given run and made my supination worse. I'm returning them as they had a guarantee...
[cs8irua] (score 1, diepte 0) Do you tense up your toes at all, or do you spread them when running? I have a life-long habit of squeezing my toes together/tensing my whole foot instead of letting my upper legs do the work. If this sounds like you, try metatarsal pads for support or the Birkenstock blue footbed and actively tell/train yourself to relax your feet and use the right body mechanics. I also use SmartToes toe spreaders.
[cs8jxas] (score 1, diepte 1 OP) I've always been tensing up my toes - it's awfully annoying. The soles I have in my shoes now, looks like the Birchenstock ones you're talking about. FranklyI think it has gotten worse, since I started using those.
[cs8lpyg] (score 1, diepte 2) So major metatarsal support? I would look into stretching your toes and releasing the tension in your feet and lower legs.

Practice spreading your toes when you walk, get used to the feeling. Try toe spreaders while resting.
[cs8ohk9] (score 1, diepte 0) How are your arches? And are you wearing an appropriate shoe? If you have low/fallen or high (i.e., outside of "normal"), that could be contributing to the issue.  I have low arches and if I run in a shoes without appropriate support, my feet go tingly and my plantar fascia gets all kinds of angry/spasm-y.
[cs8p7mv] (score 1, diepte 1 OP) That's why I bought those expensive shoes
[cs8qms3] (score 1, diepte 0) I have foot cramps in my feet if I rapidly change elevation of my shoes and then run or lift. So if I wear heels all day, when I put on the running shoes I have to wait like 30 min and walk around barefoot for awhile first, or I will get foot cramps. Just something you might consider.
[cs8qmli] (score 0, diepte 0) I've had this aswell. I got cramps during runs which numbed my toes, made me feel like my foot didn't even land on the ground. What helped me was grinding my arch on a tennisball. I usually just kept one in the shower and did this routine pretty much every time I showered, worked wonders!

=== THREAD eqijxc ===
SUBREDDIT: r/AdvancedRunning
DATUM: 2020-01-18  SCORE: 14  REACTIES: 35
TITEL: [Gear] Is it normal for Nike Zoomfly 3s to "destroy" your feet on the first run?
POST (source_id=post):
I \[22M\] am planning on running a March marathon in Zoomflys. Took them for a spin on my 15 mile progressive LR ( [https://www.strava.com/activities/3022073616](https://www.strava.com/activities/3022073616) ) today and they really hurt on every impact. The ball/forefoot of my foot where I strike almost feels bruised and it hurts to even walk barefoot after.

Is this a normal thing in the process of breaking in Zoomflys?

My alternative thought is that I don't naturally land on my midfoot, so maybe I don't take advantage of the "rocking" that zoomflys / the carbon-fiber plate are supposed to provide. This could be resulting in a ton of force being applied straight into the ball of my foot, which feels like running on asphalt that actively pushes against you (the carbon fiber plate).

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[fesr851] (score 72, diepte 0) No. This isn't normal for any shoes. "Breaking in" shoes is largely overrated. If a shoe feels bad on the first run, it's probably bad for your feet.
[festfhn] (score 47, diepte 2) >Some feel good after 50km, some not until 200km.

You're suggesting some people will find that shoes need 120 miles(!) before they "feel good" on them? That's bad advice.
[fesvle5] (score 28, diepte 2) If it takes 200km to break in a shoe you aren't breaking in the shoe you are just adjusting your feet/muscles/stride to the shoes.
[fesuz3g] (score 15, diepte 2) Your experience is your experience, but a good general rule is that the shoes *should* feel pretty good from the start. I've never had shoes that feel actively bad end up working well. Maybe a *little* bit as it conforms to my foot, but it's never drastic.
[fesrdy2] (score 14, diepte 1 OP) Thanks for the response! That makes sense.
[fesr6pu] (score 11, diepte 0) I've put 300 miles on one pair of zoomfly flyknits (not exactly the same model as yours, but I believe the sole should be), and 20 miles on a second pair and this hasn't happened to me.   I don't know if speed matters (it shouldn't), since I'm quite a bit slower than you are - did a 3:30 marathon in them, and a number of 6-10 miles runs at around 7:00/mile. I'm 200 lbs and a midfoot striker.
[feufm9x] (score 10, diepte 1) Breaking in shoes is really more about dress shoes or shoes with a board last sole (like a thin, dense, cardboard under the insole). Running shoes are typically slip last (cloth material) and shouldn't require the same type of break in.
[fet68fk] (score 10, diepte 0) Breaking in shoes is more about finding if there's any seams or contact points and getting adjusted to those new contours. I bought a pair that sort of pinched the side of my foot, gave them 3 runs of 3-5 miles each and took them back. If it doesn't feel comfortable within 10 miles I'd say they're not the right shoes for you
[fesw0w2] (score 8, diepte 3) Agree, if the shoes dont feel good on that first run or hurt in any way, I simply never ever wear them again. 

In  contrast many shoes feel absolutely amazing from the get go and I love that first run in new shoe of a version I know works for me.
[fewfoaa] (score 5, diepte 2) Who are you who are so wise in the ways of shoes?
[fet0y24] (score 4, diepte 0) TIL that zoomflys 3 has carbon fiber plate lol, been wearing mines for a month and had no idea, they're so comfy
[fet9u73] (score 3, diepte 1 OP) Seems spot on. Luckily fleet feet has 60 day returns lol
[fetd72p] (score 3, diepte 0) I had a similar Zoomfly experience, despite being fine in the Vaporfly -- one little trial run for an hour and ended up with a bruise on the foot right in the same area. Chocked it up to the ZF being firmer than the VF, plus the larger drop didn't get along with my gait. Just not the right shoe for some people!
[fete7s6] (score 3, diepte 0) These shoes don’t fit your feet and you shouldn’t have bought them.  If they destroyed your feet on the first run it should have been pretty apparent in the store where you tried them on that these didn’t feel right.

Some discomfort where wearing new shoes isn’t uncommon, but nothing more.  Whoever fit your feet was more interested in the sale than the fit...or you were that customer who insisted on the shoe and they didn’t want to argue with you.  As a specialty running store worker I have sold a lot of Nike’s to people who didn’t fit them because “it’s all they ever wear” and won’t trying anything else.
[fet6x2h] (score 2, diepte 4) I buy from stores with good return policies, makes me confident in spending a large amount because, as happened to me, I bought a $140 pair that left a chafed crease on the side of one foot. A no questions 30 day policy (as long as you didn't wreck them), was plenty to find out they were wrong and go switch them out for my second choice.
[fewjb93] (score 2, diepte 3) When i was younger and stuck working in retail, i worked at too many different shoe store. 5 different stores for 3 different companies.
[fev7bin] (score 2, diepte 1) Yeah.  I buy shoes that immediately feel great when I put them on.
[fezbf3i] (score 2, diepte 1) Try bending them.
[fetiw1c] (score 2, diepte 0) I have a weird relationship with my ZF 1's. Dont really like them, but did use the for a marathin PB last year. Didn't really give me any problems last year although I would never call them comfy. Took them out for a long run with tempo sections a few weeks ago and they wrecked my feet. Same as you described. Didn't really impact me after the run but they've been at the back of the wardrobe since. I have a pair of the ZF flyknits which I really like. May give the ZF3 a spon given they are more similar to the flyknits.
[fex40mc] (score 2, diepte 0) I had the EXACT same thing with the zoom flys. That “rocking” motion you’re describing annihilated my Achilles. 
I returned them almost immediately - if they’re causing problems, they’re not the right shoe. I’m interested that you had the same issues as I did though. Maybe that’s why they’re not as popular as the Pegasus
[fexc4hw] (score 2, diepte 0) I tried the zoom fly flyknit for 3 runs and had the same sensation as you. That the ground was pushing into my forefoot. My forefoot hurt on every impact on the 3rd run. Also that last run flared up my 1year + dormant post tibial tendinitis.... so... does anyone wants a pair of zoom flys flyknit worn 15 miles?  What a waste of money....
Don’t buy into the hype if your feet do not want the hype.
[fezxyty] (score 2, diepte 0) My first zoomfly heated my feet so much that I could only run 2-3 miles on them. Then I bought another pair and I never had that problem again... Maybe its just another production error
[ff4z0ig] (score 2, diepte 0) Yes, the Vaporfly Next% destroyed my feet after my first run in them. Felt like someone had taken a sledgehammer and smashed the balls of my feet a few times. Felt like a giant bruise. I almost returned the shoes. 

Gave the shoes a rest for 2 weeks, put them back on--no issues since. 

I think you'll be fine...just give them a break for a bit and try them later after your feet recover.
[fet74j7] (score 1, diepte 1) I will say the sole in the flyknits and the 3 is supposed to be the same but I think the 3 is way softer. I wonder if Nike changed the rubber compound a little. 

Just my personal observation with the two shoes.
[feths79] (score 1, diepte 2) Are they your first pair with a carbon plate?

I’ve gone through 3 or 4 pairs and I can put a brand new pair on and go run 15 miles without an issue.  The first time I ran with a carbon plate in general, my quads hurt so bad lol.
[fess88v] (score 1, diepte 0) The shoes don’t fit you. Try a wider insole.
[fet9q10] (score 1, diepte 1 OP) Interesting. It's a pain right on the striking zone and that's it.
[ff3mpfq] (score 1, diepte 2 OP) just don't try too hard
[fet9s74] (score 1, diepte 1 OP) I got mine from Fleet Feet.
[fewixmo] (score 1, diepte 0) Haven’t run in those so I have no idea. I’d run lower mileage East days in them if I were in your situation. I had the same issue as you but with the Pegasus 36. They just had to open up a bit, now they’re my most comfortable fit honestly.
[ff3mrqf] (score 1, diepte 1 OP) So weird - the Pegasus 36 are my trainers and I had no problems with them.
[ffbu1az] (score 1, diepte 0) Hey, I actually had this happen to me. 

Are you wearing the correct size? In the original size I bought, had trouble getting the laces confortably snug and afterwards my feet hurt. Downsized half a size and had none of these issues after my first run in them. Loved them. 

As some others say though, if you’re a heel striker this still may not help and the carbon fiber plate may be pushing back on you too much.
[fet11c7] (score -1, diepte 0) there are a lot of vaporfly knockoffs out there that look identical, box bag upper/sole everything - not sure why they'd copy the zoomfly as it's much less expensive but maybe yours is fake unless you got it from reliable source (even then someone might have done an exchange on purpose)

(and no it's not forefoot running, I know sub/elite forefoot runners that use that shoe without problem)
[fesrgdc] (score -5, diepte 1 OP) Yeah, I think my problem is that I'm a forefoot striker

edit: guess not!
[fessyq2] (score -32, diepte 1) Disagree. Every pair of shoes I've ever worn has needed breaking in. Some feel good after 50km, some not until 200km. With the Zoomfly Flyknit in particular I'm at 50km into my first pair, and still experience almost exactly what OP is describing - definitely the worst a shoe has felt this far in. But it's starting to feel like it's turning a corner. My theory is that the carbon plate, as a more rigid part of the structure, reduces the speed at which a shoe can "settle in" to the specific shape of your foot.

=== THREAD da3gjb ===
SUBREDDIT: r/BarefootRunning
DATUM: 2019-09-27  SCORE: 13  REACTIES: 34
TITEL: Small size, wide feet, zero drop and... more padding?
POST (source_id=post):
I'm not 100% sure if I'm in the right place, so if there's anywhere I should redirect my questions to, please let me know. Looking for everyday shoes instead of running shoes, but I'm hoping everyone's extensive barefoot experience can help me out. Bear with me for the long post, I'm trying to lay out what small amount of research I've done instead of throwing a question out into the void and expecting others to do the work for me. 

TL;DR: Looking for women's US \~5.5, wide at the ball of the foot (not necessarily toe box), zero drop, and >5mm stack height shoes. Shipping to Canada preferred but USA works too. 

I was first interested in barefoot shoes because I have wide feet. I've never been able to purchase men's shoes for added width because I'm a US 5.5 women's and men's shoes often don't go that small. I've had boy's shoes in the past, but the ultra bright colours and extra bits and bobs are not suitable for anything except a casual workplace, and I'm trying to get into office work. 

I had the [Lems Primal 2](https://www.lemsshoes.com/products/womens-primal-2) as my first pair of barefoot shoes. The zero drop has been amazing for my back and hyperextended knees, I will never go back to shoes with any sort of drop. I wore the Lems with the insoles for a stack height of 12.5mm. I found this amount of cushioning to be pretty comfortable, since most of the surfaces I stood on were hard tile. I did find the toe box to be too roomy on the big toe side, since my feet are actually widest at the ball of the foot rather than the toes (see image). I'd wind up stepping on the empty toe box near my big toe sometimes and the extra space felt clunky on my feet. 

My current pair are the [Vivobarefoot Primus Lite](https://www.vivobarefoot.com/us/womens/active/primus-lite-womens) (pictured). I like the shape of this toe box more than the Lems, it fits my toes better. The mesh on the shoes stretched to fit the ball of my foot. But even with the stretching, the shoes will only fit across the ball of my foot without the insole. Even after a year of wear, I can't put the 3mm insole in without the ball of my foot being squished. So I've been wearing them with only the 3mm height of the sole, which I find to be too little cushion for the surfaces I typically stand on. At the end of the day, there's pain in the bottoms of my feet, and I feel like the tissue has been "crushed" with not enough cushioning. It's also cold in Canada, so when fall rolls around, I find my feet get cold because of the super close contact with the ground. Wearing thicker socks to keep my feet warm means I'm getting pinched at the ball of the foot again. 

I've been eyeing the [Vivobarefoot Stealth II](https://www.vivobarefoot.com/us/womens/active/stealth-ii-womens) as my next pair. They look "taller" at the ball of the foot and I'm really hoping I can wear them with the insoles to help cushion my feet. But they've been out of stock in all sizes for weeks and I'm worried that's a sign that they're phasing them out completely. 

I've poked around this subreddit and here are some of my thoughts with what seem to be popular recommendations: 

Altra gets a lot of recommendations, and maybe their [Vanish R](https://www.altrarunning.com/shop/mens-shoes-road/vanish-r-alu1812f?variationId=000#hero=0) is what I'm looking for? Wide at the ball of the foot though the 14mm stack height is probably the top end of what I'm willing to wear. I do love that the Vivo Primus Lite bend easily with my foot. 

Merrell's [Trail Glove 5](https://www.merrell.com/CA/en_CA/trail-glove-5/36369W.html?dwvar_36369W_color=J19998) and [Vapor Glove 4](https://www.merrell.com/CA/en_CA/vapor-glove-4/36371W.html?dwvar_36371W_color=J52506) don't look wide enough for my feet, unfortunately. 

[Softstar Primal RunAmoc](https://www.softstarshoes.com/adult-shoes/casual-everyday/primal-runamoc.html) and [Softstar Dash RunAmoc](https://www.softstarshoes.com/adult-shoes/adult-dash-runamoc.html) are highly recommended sometimes but I... don't like how they look. Maybe it's just the leather? Should I just suck up the aesthetics and try them? A pretty expensive "try it" but people do sing their praises. 

I like the style of [Feelgrounds](https://www.feelgrounds.com/products/feelgrounds-barefoot-shoes), but they also look too narrow and they only go down to a US 6 women's, so if they run large at all they'll be too long. 

Lastly, the [Xero Prio](https://xeroshoes.com/shop/closed-toe-shoes/prio-women/) also look promising in terms of width. My only concern is if I have to wear them without the insoles, stack height is only 5.5mm, which is better than the 3mm I have right now, but is still less than the 12.5mm that I liked with the Lems. 

If you've actually read this all, I'm amazed, thank you so much for caring about a stranger's shoe hunt. Anyone who has similar feet to me, I'd love to hear your favourites. Owners of the above shoes, what are thoughts on them? Especially long-term things like durability. If there's something I haven't mentioned, please point me in that direction so I can look at more options. I'm eager to hear everyone's thoughts and recommendations! 

https://preview.redd.it/u9xjzve416p31.jpg?width=3120&format=pjpg&auto=webp&s=8f6e6e9526346e24d991d58b5c5cce2cb018d787

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[f1nujfc] (score 6, diepte 1) Zero Drop + Wide Toe Box + Padding = The definition of what Altra makes.
[f1nldja] (score 5, diepte 0) Altra?
[f1qfajc] (score 4, diepte 0) I'm exactly the same. Wide 6 women's foot so I can't fit into men's sizing which tends to be wider (lucky dudes). Just bought the Vanish R's and I hated them. While they are unisex, they're meant to be snug and low volume, and therefore skinnier. Did not match my foot even when I sized up 1.5 sizes. I settled on the Altra solstice, which aren't bad but I wish they had them in a wide. Waiting on a pair of Altra Kayenta's to be delivered. I also use Merrel Vapor gloves or Vivos when I can deal with a low stack. 

While wider than traditional shoes, I really wish minimalist shoe companies would offer actual wide width options.
[f1ocjyu] (score 3, diepte 2) Escalante is very NOT wide.  As a wide footie, I push the limits of the Superior which is my favorite shoe.  I tried the Escalante on and I hang off the sole by like an inch.
[f8nuc3d] (score 3, diepte 3 OP) Hey, back with a report! I wound up going with the Xero Prio in women's 5.5. I find that width wise, they're surprisingly comfortable! As I recall, both Lems Primal 2 and Vivo Primus Lite that I had required a at least some stretching sideways, but these Prios feel so much roomier right off the bat. They're a tad tight with the insoles in so I'm going to stretch them a little without the insole and then put the insoles back in. The level of cushioning is fine without the insole but slightly comfier with, so that's how I'd like to wear them eventually. Shape wise, there's still some room beside my big toes, but oh well, that seems to be a curse of my angled big toes. At least there's room for me to try toe spacers if I decide to? I'm much happier with the fit of the Prios out of the box than I remember being with either the Lems or Vivos. 

P.S. I did also get to try the Altra Solstice shoe. I found that the toe box had a ton of room, both vertically and horizontally. However, the area where it the tongue is stitched to the shoe was WAY too small! Seriously, I tried them on for about 5 seconds, took them off and returned them, and my foot was hurting a solid half hour later. I don't understand why they would make a shoe with so much room in the toe box and then put this super tiny stitched down space right before it!
[f1olz4k] (score 2, diepte 4) My feet are so wide it usually works or it doesn’t.  Standard 9 last is ~ 95-100 mm at the metatarsal.  I’m more like 130 mm.  If I have to size up by 5 sizes it defeats the premise.  I can make some shoes that are “close” work by sizing up.  

That said, running is special.  I don’t run super long, 5-10 milers 2-4x per week.  Occasionally I run longer or do big hikes like Colorado 14’ers.  You go too big, though, and you hit other issues real quick.  

Sizing up has always been the goto advice.  I’m a freak, I know it.  My only point is that from this freak’s interesting perspective the Escalante is quite narrow.  If there’s one thing this freak knows it’s narrow vs wide shoes.
[f1s3nkm] (score 2, diepte 6) The Superior has been great.  I do run a lot of trails.  

The old One has held up well and works.  

I want to try the Solstice and the Vanish, but I’ll probably have to order them when my Ones wear out.  I only know about the Escalante because a local shop carries them and I tried them on.  

Quick moment of conjecture:  I’ve seen a lot of shoes in the minimal or zero drop category start wide and end up small.  Lems did this, too.  Toe splay is important, but the reality is that there’s a much wider market for meeting people halfway...give them the sense that it’s a step better, but don’t go all the way to freak land.  

I can’t say for sure, but I do know a lot of people who think Altras look weird, and I wonder how much they’ve narrowed to accommodate the impressions of this wider market.

Lots of people buy running shoes with the intention of running but mostly use them for walking or hiking or even just around town/casual office work.  This means fashion is still sorta important for a lot of people.
[f1nmkkq] (score 2, diepte 0) Softstar just came out with a new style, you might like it. They textured their leather to look like suede.

https://www.softstarshoes.com/adult-shoes/primal-sawyer.html
[f1po9co] (score 2, diepte 1) My problem with Soft Star is the the toe box it wide but shallow.  The leather presses against the top of your toes, and that makes them look weird
[f3ayj2l] (score 2, diepte 3 OP) Hi foot twin!! :D Let's keep each other posted on our shoe successes!
[f1s7zhx] (score 2, diepte 3 OP) Hey that's an idea! I guess going down a size without the inserts would give me more stretching leeway but still gets me around 9mm of stack height. I'm amazed that your Lems have lasted so long! Do you wear them every day or less frequently than that? Mine were pretty run down after about a year. But I did wear them literally every day and worked in a bakery so I had to wash them on occasion to get all the flour out. Maybe that contributed to the increased wear. You've been super helpful :) Hope your next shoes fit great too!
[f1sliaz] (score 2, diepte 5 OP) I haven't tried Correct Toes, but maybe I should do some reading. And I'll try to update for sure!
[f1olgat] (score 2, diepte 0) Your feet *should* be widest at the toes - the only reason they are not is constrictive footwear use in the past. See how your big toe tilts towards the other toes at the knuckle? The bones in your feet and toes should be aligned, not twisted at the joints.

The solution is simple, though!

Size up! Get bigger shoes so your toes have wiggle room. The heel of the shoe should fit well enough that the shoe isn't floppy on your foot, and if your feet slide forwards in your shoes while walking, that's not because the shoe is too big, that's user error: you are overstriding. Correcting this should help with your knee problems, too.

Get shoes big enough you can comfortably fit thick wool socks in during the winter. Get shoes that are soft and supple and light, so the "excess" length (you get used to it fast, and suddenly the space feels *essential*, not excessive) won't feel clunky on your feet. 

I'd recommend sticking to Vivobarefoot personally, they have the supplest soles and shoes out of the ones I've come across. Adaba is my summer go-to, the comfort is *incredible*, and Scott 2.0 is perfect for the long, cold northern winter. I bought the ladies version for my fiancee and she loves those cute little boots!
[f1s0kwg] (score 2, diepte 1 OP) Oof thank you for that. I was leaning more and more towards the Vanish Rs specifically after the first few comments. I did wonder about that strange size chart, so thanks for clearing that up. Funny that you settled on the Solstice style, because that was my runner up to the Vanish Rs. Maybe I'll go with the Solstice if I get Altras. If you remember to, I'd like to hear your thoughts on the Kayentas too once you get them!
[f2008hb] (score 2, diepte 1 OP) Thanks for your two cents on the Prios. I will definitely try to find that sizing template. And no, I haven't commented on FB about my feet, but hey it's nice to know I'm not the only one!
[f1odx6f] (score 1, diepte 3) The width is fine for me, but I don't have much of a wide foot.  I do have serious complaints with the volume of the current model.  It pushed down firmly on my foot and left it in pain.  I had to return it and go with the Torin 4.
[f1ohbi0] (score 1, diepte 3) And I'm guessing you size up a half or full? I'm usually a 13 but need a 14 to avoid the squeeze.
[f1rx48q] (score 1, diepte 5 OP) Thanks for your insight on the Escalantes. I think I'm pretty much in the same boat. My partner is a men's 10.5 and our feet are THE SAME WIDTH. Albiet, he does have somewhat narrow feet, but still, I'm with you on feeling like I have to go up way too many sizes to get a width that's comfortable. Guess I'll have to skip the Escalantes. Did you ever find any Altra styles that were a bit wider?
[f1s74qa] (score 1, diepte 7 OP) Very interesting... I wouldn't be surprised if they did sway a little to accommodate fashion. I just hope that maybe one day they realize they should make wide options for minimal shoes too! I will have to keep the Superior on my radar, thanks!
[f1ofbe7] (score 1, diepte 1) Altra.
[f1ppbtn] (score 1, diepte 2) Yeah, I've had that with my dash pair. Well, plus mine are a size too big. I wonder if they'll ever add leather inside as a toe cap to fix that, they have an option to add some inside the heel for extra friction.
[f1rxeqq] (score 1, diepte 3 OP) I think I'll pass on Softstar as well then. It's specifically how the shoe meets the sole that I don't like the look of (the same on most of their shoes) and a shallow toe box is pretty much the same problem that I have with the Vivos right now. Thanks for the information!
[f1nvkyl] (score 1, diepte 0) Favourites right now are New Balance Minimus. I do like the Merrell Trail shoes but I've wanted the NB for so long and they are definitely a more comfortable shoe, albeit not barefoot.
[f1ryby6] (score 1, diepte 1 OP) I don't mind being able to feel the ground less (I am looking for more padding after all) but the 4mm drop makes me hesitant to try the Minimus shoes. I guess it's really not that much of a drop, but my back is so much happier with completely flat shoes. Nevertheless, thank you.
[f1t73c2] (score 1, diepte 2) No worries, good luck!
[f3ah2xr] (score 1, diepte 2) I have the minimus in wide and it is still too narrow for me. I've also sized up in them in a size and still too narrow. Not cripplingly so, but there are definitely wider options on the market.

I've been looking at Softstars and while they looked absolutely hideous to me at first, they've been growing on me. I'm definitely at a point in my life where I choose comfort over fashion and will probably be getting a pair in the near future. I would get an all black pair to try to make it look sleeker.

But also, holy crap, I have literally *never* seen anyone with similar foot dimensions as me in person. I'm a size 4.5-5 and 14E (lol), and I've had people call my feet duck feet or hooves. Thank goodness you exist 🙏[https://imgur.com/eZZJm7T](https://imgur.com/eZZJm7T) (I coincidentally just took this photo today for something else)
[f1ok531] (score 1, diepte 0) I have similar feet and size and the most success I've had is with the Lems Primal. What size were you wearing in Lems? Is it possible it's still a size too big? If so, maybe going down a size would help with the clunkiness you feel in the toe box area. I think my pair were a 5/6 and it was perfect me.
[f1ryx6j] (score 1, diepte 1 OP) I was wearing 5.5 US/38 EU. You make a fair point though, after wearing them for a while, they did start to feel too long. Maybe I should revisit them in a 4.5 US. How recently have you had the Primals? I'm worried that going down a size would mean they won't be able to stretch wide enough. When I first put on the 5.5s, they were pretty snug already at the ball of my foot :/ Do you find that they're super strechy width wise?
[f1s0tf4] (score 1, diepte 2) It's been 5 years, so quite awhile now. I def need to buy a new pair. Hmm I tried to find the size on my pair and it's completely worn off now, but it's def the smallest pair of shoes I own so pretty snug I guess, and yet still by far the rommiest width wise. I'm not sure what their return policy is to Canada but I think it's worth a shot. I actually ended up taking the insert out of mine but it was still roomie with it in so the next pair I buy think I'll leave the insert in, at least for awhile. But they're honestly still super comfortable with the insert removed so that may be an option for you in the winter- try thick socks and insert removed. I know you like the extra cushion from the insert though. Was just a thought since I didn't notice a huge a difference in my Primals with it removed. I've had a few pair of Softstars too, and I think the next pair I buy will be their new Primal. Looks perfect for our foot shape. Hoping it's good match 😁
[f1sk8kn] (score 1, diepte 4) No, my Lems only lasted a couple years really- sorry that was kind of a deceptive answer, haha. I've been mostly wearing my Softstars the past 3 years but still have my old Lems. Not really sure why, haha, I need to throw them out and get a new pair. Another thought is Correct Toes, have you tried them? I used to wear them all the time in my Primals and it felt like heaven. Not at first, there was an adjustment period, but after that it was the best feeling and pretty much the combo of the Primals and Correct Toes removed all my foot pain. May be worth looking into, may solve the problem also of your toes feeling too spacious in the Lems. If you remember to, give an update later on what ended up working for you :) I know how hard it is to find shoes that work so I'll be curious and can maybe learn about another good shoe too :)
[f1s321k] (score 1, diepte 1 OP) Thanks for taking the time to be so thorough. Here's the thing though. When I didn't understand that I had wide feet, I'd buy size 6-7 to fit the width of my feet. My heels didn't fall out if I tied up the shoes properly. But I tripped on the toes. Like a clown. All the time. I had too-long shoes for years and I never once managed to get used to the excess length. My old shoes all had deep scrapes on the toes from being dragged on concrete and banged against stairs and curbs and whatnot. The 5.5 Vivos I have are just at the top end of a good length for me, so I'm really reluctant to size up. I'm so, so fed up with too long shoes :( I haven't heard of Adaba though, so I will definitely go take a look at their offerings. Thanks!

Edit: Oh wait, the Ababas are Vivos, whoops! :P
[f24o9kw] (score 1, diepte 2) Hey here's a comparison of Solstice (coral, worn) vs Kayentas (purple, new). In everyday shoes I usually wear a 6.5, in running shoes I size up by 1-1.5. The Kayentas are 7.5s but feel almost a tad more narrow than the Solstice in a 7. Tbh, they are pretty similar, I'd be happy with either, but prefer the Solstice slightly. The Altra website has a good return policy, so you can always order a couple pairs to try on yourself. 


https://imgur.com/a/ORivCir/
[f25qs1u] (score 1, diepte 3 OP) The Solstice do look a tiniest bit wider. Thanks for the pictures!
(1 reacties met lagere score weggelaten)

