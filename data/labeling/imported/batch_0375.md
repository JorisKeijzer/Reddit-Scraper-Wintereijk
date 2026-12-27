# Label-batch batch_0375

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
Schrijf het resultaat naar `batch_0375.labels.json` in dezelfde map, als JSON-lijst:
`[{"post_id": "...", "label": {...ThreadLabel...}}, ...]`, één item per thread
(4 threads: 3576aa, 46pgzp, 5q0078, 132aggb).
Importeer daarna met: `python -m vocscraper import-labels`

=== THREAD 3576aa ===
SUBREDDIT: r/Fitness
DATUM: 2015-05-07  SCORE: 0  REACTIES: 33
TITEL: FAQ additions about thyroid, PCOS, flat feet, IBS, etc?
POST (source_id=post):
(geen tekst)

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[cr1m9l4] (score 5, diepte 0) > What do you guys think about adding a section about the various medical conditions often blamed for weight issues? 

Probably because if you've been diagnosed with a medical condition you shouldnt be seeking advice from reddit, but discussuing the issue directly with your physcian. 

And Rule 5.
[cr1tkqs] (score 3, diepte 2) Can you link me to anyone in this subreddit suggesting that their thyroid prevents them from losing weight?

You make a fine point, but the F in FAQ stands for "Frequently". I have been here for about 6 years and have seen this about 2 times total.
[cr1vfi1] (score 2, diepte 4) I asked you a legitimate question and you couldn't even do your due diligence to read the threads you posted.

I'm done here. If you're not going to actually put any effort into your point, I'm not going to put in effort from my side.
[cr1w82g] (score 2, diepte 6) I am talking about TDEE. Untreated hypothyroidism causes changes to someone's metabolism in changing the TDEE equation they are working with. Their calories out isn't going to be the same as someone with similar stats without untreated hypothyroidism. Same goes for untreated hyperthyroidism. Or medication induced hyperthyroidism/hypothyroidism. It changes the equation people are working with and I would rather we leave things that belong in a doctors office conversation out of this subreddit. If someone thinks they can't lose weight because of their thyroid, they need to go to the doctor. If someone thinks that their thyroid made them gain 100 pounds, they also need to go to their doctor. Thyroid diseases are medical conditions. And medical conditions should be discussed with a medical professional.
[cr1zh1n] (score 2, diepte 8) http://www.mdpi.com/1420-3049/19/8/11178

I never said significantly slower. But anything that changes the normal equation is best left to a doctor and not random people on the internet. 

I just have trouble with this subreddit giving out medical advice when we aren't medical professionals. What would you say to someone who is weighing their food, being honest about what they are eating and eating 1500 calories a day but still not losing weight? There are many people out there who struggle with this. Many people with hypothyroidism that is either unable to be treated or isn't being treated well have to eat very low calorie diets just to lose weight despite being honest and accurate with their intake. Their equations are different. At what point do we draw the line and say, oh well maybe you are the special snowflake that needs to go to the doctor without scaring people away or making them think that they don't have a problem when they very well could. I would rather answer a million silly threads about calorie consumption and how it all works then risk scaring off that one person who might legitimately have a medical condition. 

You also haven't even taken a moment to consider how side effects such as fatigue can change someone's TDEE. But that is a whole different banana and I have a feeling I am fighting a losing battle here.
[cr2lfon] (score 2, diepte 6) I think that this is not the problem in this subreddit that you think it is, but if you are willing to do the work I will include it in the FAQ.

The FAQ is a community document. If you want this done, write the entries.
[cr1whtx] (score 1, diepte 6) First thread references thyroid problems only in relation to food cravings (which is a thing that actually happens). There is no mention of the thyroid issues causing obesity or weight gain, only food problems. Let's ignore the fact that the OP doesn't even know how to track or manage calories - implying they never read the wiki in the first place so even if your majestic thyroid segment of the wiki that you want someone else to write for you were in there, they wouldn't have read it.

The second thread is yet another person aware that they need to fix their diet DESPITE thyroid problems but has also not read the wiki regarding tracking calories.

The third thread is an fake, undiagnosed medical problem from a fat person who is making excuses.

Basically, you found one nonsense thread and two threads of people already trying to manage their diet but doing it incorrectly **because they didn't read the wiki**. If they didn't read the wiki, how do you expect them to find this tidbit about the thyroid?
[cr1o6pp] (score 1, diepte 1) That's what I have always said. When someone comes to here and says they are doing everything in the wiki and nothing is working and they are wondering if they have a medical condition that might be changing the equation, I direct them to their medical provider. If a medical condition is making it difficult for someone to lose weight, this subreddit can't do anything specific for someone who has a medical condition other than direct them to a medical professional.
[cr1sx5r] (score 1, diepte 2) Then they need to talk to a registered dietitian if they have a doctor who is afraid to talk to them about weight. I am like 10lbs overweight when bulking and my doctor bitches at me. So idk a doctor that wouldn't talk to you about that. 

As far as adding a portion about how the smallest amount of individuals are fat because of illnesses and all that would be cool. The OP made it kinda came off as adding a portion talking about how someone might be fat because of illnesses and not eating habits.
[cr24vyo] (score 1, diepte 10) Where did I say that people are breaking the laws of thermodynamics? Where did I say that people are processing calories differently? No where. 

What I attempted to say was that when someone is not making enough T4 their body will not have the same metabolic rate as someone who is making enough T4. This does not imply that they are breaking the laws of thermodynamics. They are simply working with less calories out. The equation is that same but if the numbers they are playing with aren't right, then they are going to get bad results. This coupled with fatigue can cause a person to have a lower than typical calories out side of the equation meaning that they have to eat far less than someone with similar stats who doesn't have untreated hypothyroidism. I never once said that someone was breaking the laws of thermodynamics. Don't you put that shit on me. 

Also. Can you stop with the fucking weight gain is merely water weight issue? When did I question that? When did I challenge that? The only thing I am trying to get you to understand is that when someone is working with lower than normal calories out, they need to see a doctor because something isn't right. If someone thinks they have a thyroid problem, they need to see a doctor. They certainly don't need you telling them that they are full of shit. Leave that to the medical professionals. They do a pretty good job of it even to people who actually need help.

And where have I seen this? In my everyday life. It hasn't happened to me personally from a hypothyroidism perspective but I know those who it has effected. And I have experienced firsthand the flip side of this, the medicine induced hyperthyroidism side. Losing 6 pounds in a week while consuming the same intake as the previous weeks prior was fun. Not. Did I think I was breaking the laws of thermodynamics? No. But I certainly had a different calories out number now didn't I?
[cr1n4x0] (score 1, diepte 0) Flat fleet are blamed for weight issues?
[cr1ndkm] (score 1, diepte 1) They disperse the weight over a greater area so the individual always thinks they're lighter than they actually are?
[cr1nioq] (score 1, diepte 1 OP) Some people don't know that obesity is a big risk factor for flat feet, so it's used as an excuse to not be as active. Correlation versus causation confusion.
[cr1nm7y] (score 1, diepte 2) > so it's used as an excuse to not be as active

Have you read the wiki? Diet is the most important factor in weight management, not activity level.
[cr1so5c] (score 1, diepte 3 OP) i don't disagree with this.  being active is still important to overall health and fitness.
[cr1t3m9] (score 1, diepte 4) Then why does your post only talk about "weight issues"?
[cr1o2d8] (score 1, diepte 0) I have thyroid issues. Hashimoto's thyroiditis to be exact. I don't want or need a special section in the wiki/FAQ because I work with my doctor to ensure that my TSH and T4 levels are in range and thus, my medical condition does not effect my ability to lose/gain weight.
[cr1td0u] (score 1, diepte 2) I responded above with my explanation of my confusion! Sorry again!!
[cr1w012] (score 0, diepte 5 OP) i did? they were about people thinking their thyroid was making them fat.
[cr1masw] (score 0, diepte 0) There seems to be such a small fraction of individuals who are overweight because of these issues that it wouldn't really be needed. If they needed they could go to a doctor and have their BMR truly tested/get tested for other issues. However, the vast majority are overweight because of over eating and no exercise. 

So an addition would only be able to say is "see your doctor if the other stuff in this wiki don't work" .
[cr1sn26] (score 0, diepte 2 OP) i think people are more likely to think that they have one of these medical conditions rather than the more likely cause, underestimating calories and overestimating exercise.  if there was an section in the FAQ about what does and doesn't make it hard to lose weight they'd be able to more accurately target the problem.
[cr1skow] (score 0, diepte 1 OP) i agree that the vast majority overweight because of over eating and no exercise.  a large portion of those folks, however, *think* they are overweight because of junk science they really really want to believe.

also, doctors aren't great at talking to patients about weight. in this survey, only 39% of obese patients report a doctor talking to them about being obese.  it's an uncomfortable topic for both patient and doctor.
http://well.blogs.nytimes.com/2010/03/16/doctors-and-patients-not-talking-about-weight/?_r=0
[cr1t39d] (score 0, diepte 3 OP) noooo i want them to know that it's their eating habits!
[cr1tcfa] (score 0, diepte 4) Yeah I was confused and thought that you were saying that we needed a section about medical issues that can cause weight issues not a section about medical issues that are often blamed for causing weight issues when really it is calories in vs calories out. Sorry about that. 

You would have to exclude thyroid though. Untreated thyroid disease can actually effect someone's metabolism. Treated, not so much, but untreated, yes.
[cr1u19b] (score 0, diepte 5 OP) >Untreated thyroid disease can actually effect someone's metabolism



this is why we need an FAQ.   that's not how thyroid and metabolism works:



"Most
physicians no longer use BMR due to the complexity in
doing the test and because the BMR is subject to many
other influences other than the thyroid state"


"The cause of the weight gain in hypothyroid
individuals is also complex, and not always related to
excess fat accumulation. Most of the extra weight gained
in hypothyroid individuals is due to excess accumulation
of salt and water. Massive weight gain is rarely associated
with hypothyroidism. In general, 5-10 pounds of body
weight may be attributable to the thyroid, depending on
the severity of the hypothyroidism"

http://www.thyroid.org/wp-content/uploads/patients/brochures/Thyroid_and_Weight.pdf
[cr1xxug] (score 0, diepte 7 OP) But there isn't evidence that shows that hypothyroidism significantly effects your TDEE. That's my point. Sooo many people accept it as fact that hypothyroidism makes your metabolism significantly slower the evidence just isn't there.
[cr23x6w] (score 0, diepte 9 OP) >What would you say to someone who is weighing their food, being honest about what they are eating and eating 1500 calories a day but still not losing weight?  

That they're full of shit.


>Many people with hypothyroidism that is either unable to be treated or isn't being treated well have to eat very low calorie diets just to lose weight despite being honest and accurate with their intake. Their equations are different. 



That's not true! Where do you get this information from? You having all of these common misconceptions is proof that it needs to be in the FAQ! 


The excess weight gain is water and salt retention. One calorie does not get processed as like, 3 calories, which is what a lot of people think. You just retain water. Your body doesn't break the law of thermodynamics, even if you have thyroid issue.


This is so widely misunderstood, as we can see.
[cr268nh] (score 0, diepte 11 OP) what do you mean by "working with less calories out," and "working with lower than normal calories"?
[cr1tcuy] (score 0, diepte 5 OP) i dunno i think exercise helps me stay in my ideal weight range.  also, when i first got into health and fitness, exercise helped me value a calorie a lot more.  300 calories looks a lot different to me after i started exercising.
[cr2kvzb] (score 0, diepte 5 OP) oh hey there i just noticed you were a moderator! there's a ton of bad information out there about endocrinology, metabolism, and weight.  what do you guys think about making a dent in the bad-science cloud?
[cr1sube] (score 0, diepte 1 OP) the section wouldn't be for people who actually have Hashimoto's disease, it'd be for people who *think* they have the disease.  it's rare (1/1000) and can only account for 10-20 lbs in weight gain (mostly water).
[cr1sdxg] (score -1, diepte 1 OP) i am not advocating for general medical advice, just advocating to post current medical findings on obesity and thyroid function.  lots of people are certain that their altered thyroid function is the cause of their excess fat, rather than their excess fat causing the altered thyroid function.  there hasn't been a study that "proves" that thryoid issues cause weight gain.  what has been proven, however, is that losing weight can improve thyroid function.  

http://www.ncbi.nlm.nih.gov/pubmed/18690306
http://www.ncbi.nlm.nih.gov/pmc/articles/PMC3608008/
http://www.ncbi.nlm.nih.gov/pubmed/12864805
[cr1u6sn] (score -1, diepte 3 OP) http://www.reddit.com/r/Fitness/comments/34yuse/total_noob_hit_a_plateau_on_weight_loss_looking/
http://www.reddit.com/r/Fitness/comments/34uha4/looking_for_advice_on_how_to_lose_weight_in_my/
http://www.reddit.com/r/Fitness/comments/33ofz0/does_anyone_have_a_thyroid_problem_that_hinders/

^^^ here are the first three from:

http://www.reddit.com/r/Fitness/search?q=thyroid&sort=new&restrict_sr=on

=== THREAD 46pgzp ===
SUBREDDIT: r/weddingplanning
DATUM: 2016-02-20  SCORE: 18  REACTIES: 33
TITEL: Ladies who are terrible at walking in heels, share your wedding shoes with me!
POST (source_id=post):
Hello lovelies. Im getting married June the 24th in Vegas!! Its soon!!

Im not a big heel wearer, I tend to wear flats 99% of the time, and when there is an occasion that requires me to wear heels, my feet are dead within a few hours and I walk like bambi on ice.

I can walk in wedge shoes, but I havent seen any really lovely ones that are bridal. My dress is a fishtail, so my shoes will pretty much be invisible. However, as I will be in vegas I will be partying that night and will be wearing a shorter white dress that I plan to also wear my heels with.

Im 5ft2 on a good day, and my HTB is 5ft11/6ft. I dont want to have to stand on my tippy toes when we get to kiss haha.

Thank you!!

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[d071hg3] (score 7, diepte 0) I got one inch kitten heels (blue fabric, white polka dots, and a bow on the back) and was able to comfortably change to flats with minimal issues getting around in my dress for the reception. I would recommend doing something where, if you change into flats, you aren't tripping over your dress the rest of the night. 

I know you said there is a height disparity, but focus on being comfortable! You will be able to enjoy yourself so much more!

Edit: just saw you are changing dresses. Heels with the short dress, flats with the ceremony dress!
[d075akw] (score 5, diepte 0) My FH and I decided to be really lame and I'm going to be wearing [these](https://s-media-cache-ak0.pinimg.com/236x/05/0e/38/050e383e981351bd90fd92da2df99d58.jpg) and he will be wearing [these](http://i.ebayimg.com/images/i/120919426909-0-1/s-l1000.jpg)

Because why not? It is our wedding.
[d07eax6] (score 4, diepte 0) I don't wear heels! Too many ankle injuries to walk comfortably/confidently that I won't re-injure myself. I had been eyeing [these shoes on Anthropologie's website](http://www.shoppermandy.com/wp-content/uploads/2015/11/37549961_070_b.jpg) for weeks, so when they went on sale for 45% off, I took it as a sign and jumped on them (good thing, too, because turns out "sale" meant "clearance" and they are not available anymore). THEY ARE PERFECT - stars are my "thing," and they are even more glittery in person than I'd expected. It is seriously going to be a challenge not wearing them for the next 6 months lol
[d07k7kz] (score 3, diepte 3) Wear them while vacuuming! It seriously works since you walk front and back, side to side, in circles.
[d072bgc] (score 3, diepte 0) I broke three bones in my foot on Christmas Eve, and I'm getting married 8 weeks from today (!!!!!). My Orthopedic doctor said no heels, so I'm sticking with [these flats]( http://imgur.com/Gj0m73V ). Now I just need to find orthotics that fit inside them, because the ones the doctor gave me are too wide D:

At this point I'm just hoping I'm not still limping when it's time to go down the aisle, and that I can make it through a couple dances at the reception!
[d06ydzj] (score 2, diepte 0) I am terrible in heels and look like Bambi on ice too. I am wearing heels though because I fell in love [with them](http://www.irregularchoice.com/womens/bridal/i-love-you.html). They are quite chunky so not the worst. I have been practicing around the house but I'm still not good with them yet. My plan is to suffer with them for as long as I can and then change into some glittery flats [like these](http://www.revolveclothing.com/kate-spade-new-york-willa-flat-in-gold-glitter/dp/KATS-WZ29/?d=F&sectionURL=http%3A%2F%2Fwww.shopstyle.co.uk%2Faction%2FloadRetailerProductPage%3Fbq%3D%252Fbrowse%253Fcat%253Dflats%2526fts%253Dgold%252520glitter%252520flats%2526limit%253D40%2526offset%253D80%26ctc%3D1%26ctnc%3D5%26ctr%3D12%26device%3Ddesktop%26exit%3DProductCell-Image%26id%3D492789295%26project%3DJetWhite%26searchId%3Db9a768c3-af67-47a9-8742-ccc2a495c483%26version%3D1.27.115)

I tried for ages to find some wedges I liked but most of them had cork wedges which didn't look right.
[d07cbsj] (score 2, diepte 3) Wear them around the house: while your cooking dinner, relaxing with FS, doing wedding crafts. The linen needs to mold to your feet and then they are amazing comfortable.
[d074u1g] (score 2, diepte 1) **Women's Tevolio Amalia Pumps** 

||||
--:|:--|:--
High|$29.99|Target (New)
Low|$21.00|Target (New)
|Average|$29.99|30 Day

[Price History Chart](http://i.imgur.com/APqBOD9.png) | [FAQ](http://www.reddit.com/r/PriceZombie/wiki/index)
[d0758id] (score 2, diepte 0) I may end up wearing something different, but I have [these](http://www.polyvore.com/cgi/img-thing?.out=jpg&size=l&tid=143171301) shoes in a camel color that I think will be perfect. I have crazy high arches so not only are heels uncomfortable, but they are probably not even healthy for me to wear. This pair is so comfy though. I think the chunky heel really helps, despite probably being 2.5-3" in height.
[d0803ng] (score 2, diepte 1) Not at all lame! We're wearing matching Vans. Love that look.
[d07s040] (score 2, diepte 0) If you must wear heels, I recommend Capezio character shoes. Small heels, black or nude, strap that goes over the top of the foot so it stays on, literally made for dancing and moving in. I've used my pair for nearly 4 years for every special event and my feet rarely hurt after.
[d082qwl] (score 2, diepte 0) I love heels, but our venue is a brick garden patio, and we are going to be dancing, etc so I didn't want to wear stilettos all night! I am also 5'2" and FH is 6' so I wasn't comfortable in flats all day. I settled on these [wedges](http://www.dsw.com/shoe/kelly+.and.+katie+alice+wedge+pump?prodId=308871). I got the gold/silver two tone - they are really lovely in person. Also I am changing into an 'after party' dress that is short with both gold and silver beading, so the gold/silver two tone will look great with both dresses.
[d072c7h] (score 1, diepte 1) I love those heels!! Very charming :)
[d06yitd] (score 1, diepte 0) Also struggle with heels and am in a similar height situation!! I am wearing Angela Nuran shoes. They were my accessory splurge but they are so damn comfy!! Check them out
[d073x3w] (score 1, diepte 1) Hey i was checking out their store and they have some very pretty ones! I didn't see any prices, do you know roughly how much they run? Looks like the only authorized shoe dealer is about 2 hours away from me.
[d0aukfv] (score 1, diepte 2) The ones I got were about $275. So a lot but hopefully worth the comfort!
[d06zf9y] (score 1, diepte 0) I bought tom's! They are wedge strapped sandals that I got in all white. I decided comfort was far more important to me!
[d075huc] (score 1, diepte 1) I wonder if they improved the wedge since I bought a pair (black canvas upper, straw wedge), because those have killed my feet on multiple occasions. I've relegated them to "events I don't have to walk in much" only.
[d075kmw] (score 1, diepte 2) I hope so! Part of me thinks I should wear them to break them in or to at least try them out, even though they feel super comfy right now. However, they are white and I'm worried I will dirty them :/
[d071ub7] (score 1, diepte 0) I love [these shoes](http://us.asos.com/ASOS-TIME-FLIES-Two-Part-Wedges/185be4/?iid=5666431&CTAref=Saved+Items+Page&mporgp=Lw..) from asos, but have the problem that with an extra 5 inches I would be taller than my FH, so I'm probably keeping it to flats which is great because that's what I would end up in after an hour anyways. (also may have fallen in love with a dress that can't be bustled anyways!)
[d073276] (score 1, diepte 0) http://www.dsw.com/shoe/steve+madden+heaven+glitter+ballet+flat?prodId=dsw12prod3100092


We're getting married on June 24 in Alaska so there was no way I was wearing heels.  I guess there would be no way I'd wear them period.  I hate heels.
[d07337t] (score 1, diepte 0) My FH is taller than me by quite a bit.. and I'm just wearing ballet shoes because comfort is definitely more important! I told him he's going to be bending down to kiss me for his entire life so he might as well do it on the day we start our life together!
[d074f5f] (score 1, diepte 0) Mine are 1 1/4 inch and so comfortable to walk in they feel flat- I have never worn heels in my life before these. They're called Prophet - Taxi and I had them custom bedazzled to look like ruby slippers.
[d074k87] (score 1, diepte 0) I have scoliosis so it kills my back the next day when I wear heels. As a result I don't wear them much. I did buy heels for the wedding but they are only 1 inch, so I imagine they should be ok. I looked forever to find a low heel (found them on a trip to Nashville for $15!!!) I could wear all night. Bonus - my shoes are actually really comfy.
[d074tuc] (score 1, diepte 0) I love the height, but I'm terrible in heels and my wedding will be on the grass.  I got [these](http://www.target.com/p/women-s-tevolio-amalia-pumps/-/A-15838400#prodSlot=_3_9) awesome wedges from Target (and the broach is removable!)
[d076lao] (score 1, diepte 0) I designed [these](http://i.imgur.com/6DevMnF.png) on Shoes of Prey! I love them!  You can pick colors, heel heights/shape, widths, and fabrics.  I actually went to one of the Nordstrom's near me that has a [Shoes of Prey](https://www.shoesofprey.com/) shop inside.
[d077w0c] (score 1, diepte 0) I'm not a heels person either but have a similar height situation! I'm wearing [these 2 inch heels](http://www.asos.com/asos/asos-sparkle-embellished-heels/prod/pgeproduct.aspx?iid=5721894&clr=Cornflowerblue&SearchQuery=sparkle+embellished&pgesize=5&pge=0&totalstyles=5&gridsize=3&gridrow=1&gridcolumn=3) from ASOS. The ankle strap makes them easier to walk in and the shorter heel is comfortable. 

I'm going to make sure I have a pair of comfy flats on hand, just in case though!
[d078lk8] (score 1, diepte 0) I'm only wearing heels because I'm used to teaching in them, with emergency sandals on the side just in case :) Been wearing my wedding shoes out to break them in beforehand so they won't cause blisters.

I would look out for Christian Siriano for payless, or if you have a DSW in your area they have affordable (and comfy!) heels there too.
[d07a2oc] (score 1, diepte 0) Davids bridal has some nice shoes that you can have personalized to one of their dozens of colours!
[d07bf3q] (score 1, diepte 0) I went ahead and got these shoes in Nude. Super comfy and perfect for walking in grass.
http://m.macys.com/shop/product/bar-iii-phoebe-lace-up-ballet-flats-only-at-macys?ID=2635306&swatchColor=Black
[d07fmgk] (score 1, diepte 0) I am wearing flat sandals of some sort, since FH and I are the same height, HOWEVER, I have a pair of [Toms wedges](http://www.toms.com/women/womens-shoes/wedges?cid=ps_usbrand&utm_source=bing&utm_medium=cpc&utm_term=toms%20wedges&utm_campaign=US+Brand+Wedges+-+Exact&utm_content=PBu2A1X9_dc|pcrid|9496755665|pkw|toms%20wedges|pmt|be|) that I absolutely love and I think are super comfortable to walk around in.  I would highly recommend them!
[d07o5pm] (score 1, diepte 0) I'm not a big fan of heels and don't feel like wobbling around painfully all day, or going barefoot at any point. I found these ballet shoes on etsy. 

https://www.etsy.com/ca/listing/231686282/wedding-flats-white-teal-bridal-shoes
[d07sgjd] (score 1, diepte 0) These don't scream bridal but I got the C[ole Haan Lise Sandal in optic white](http://www.6pm.com/cole-haan-lise-sandal-optic-white?zhlfid=139&kpid=34796289). It was important for me to get a heel with a strap so there was no danger of me stumbling out of my shoes. Also the heel is only 3.5" inches and the heels were comfortable to walk in. I have wide feet and high arches so comfort and leather material were important for me. All of the beautiful satin Badgely Mischka shoes were too painful :( But I love that these look very modern and I'll be able to wear them again on other occasions!

=== THREAD 5q0078 ===
SUBREDDIT: r/weddingplanning
DATUM: 2017-01-25  SCORE: 5  REACTIES: 33
TITEL: Help me find non-ugly wedding shoes that won't make my orthopedist cringe?
POST (source_id=post):
In July, I broke the 5th metatarsal in my foot.  Three months in a non-walking cast, two surgeries, lots of PT, a few months in a walking boot, a month in regular sneakers and crutches I rebuild muscle, and I'm finally mostly walking unassisted with only minimal pain.  (Pro tip: don't break your foot.  It's awful.)

I'm getting married in June and have accepted that I won't be wearing heels.  (No big deal, as I was never a regular heel-wearer anyway.)  I had been planning on buying a pair of ballet flats or the glittery Kate Spade Keds, but at my last appointment my orthopedist reacted to this idea with absolute horror.  (Inadequate cushioning and support, he said.)

Basically, I need something that's like the bulky, ugly, New Balance walking sneakers that I've been living in since getting the OK to ditch the boot... except not ugly.  My dress is ivory, and I'd like ivory/white/sparkly, but honestly, so long as the shoes don't look like they belong in the gym, I'll be happy.

Any suggestions?

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[dcv6b7q] (score 10, diepte 0) Have you talk to your dr about prescription shoe inserts, maybe that would allow you cute flats and you'd have them for any future shoes.
[dcv6nuc] (score 9, diepte 0) What about an oxford with an insole? You could play around with it and find some with a pop of colour, or make them your '[something blue](https://s-media-cache-ak0.pinimg.com/564x/22/02/9e/22029e6c5671b456c78832aac852c37e.jpg)'.
[dcvbimx] (score 7, diepte 0) Clarks has a wedding collecion!!

http://www.clarksusa.com/us/c/wedding-collection-bride-groom

I actually saw a nice pair of white ones in clarks the other day, but like you I am an ivory dress. but champagne might work
[dcv6y3g] (score 5, diepte 0) [Actual New Balance Sneakers](https://www.jcrew.com/womens_category/ingoodcompany/newbalance/PRD~06690/06690.jsp?N=17+10047&Nbrd=J&Nloc=en_US&Nrpp=48&Npge=1&Ntrm=new+balance&isSaleItem=false&color_name=GOLD%20SALT&isFromSearch=true&isNewSearch=true&hash=row1)

[Not sure if dance sneakers means they are more supportive?](https://www.allaboutdance.com/dance-clothing/product-view/style_PA133022.html?camp=GoogleShopping_PA133022&utm_source=GoogleShopping&utm_medium=cpc&utm_term=PA133022&utm_campaign=Products&gclid=Cj0KEQiAk5zEBRD9lfno2dek0tsBEiQAWVKyuO0_wc2hyugtA1FyDJz7n3VThXTLKVkGNj6vBuADcD8aAuik8P8HAQ)

[Multi colored sparkly!](http://www.stevemadden.com/product/LEVELS-G/238443.uts?locale=en-US&selectedColor=GLITTER-MULTI&cm_mmc=cpc-_-google-_-pla-_-pmd&gclid=Cj0KEQiAk5zEBRD9lfno2dek0tsBEiQAWVKyuDuen3-DxHdnE6TBBjIOTeq2KI1DYZIuHQhSqRB5ZC4aAl3Y8P8HAQ)
[dcv8vt4] (score 3, diepte 0) Or Danskos? If you're in the US, are you near any "the walking company" stores? They only sell comfy shoes.
[dd0wl6a] (score 2, diepte 1 OP) That's a thought... Thank you!
[dcv7s8e] (score 2, diepte 0) Take a look at clarks shoes they tend to have decent support and some cute styles!
[dcvbzfg] (score 2, diepte 0) Taos footwear has some great looking shoes and they are very comfortable and offer a lot of support!
[dcvcugv] (score 2, diepte 0) Can you go barefoot for the ceremony/photos? Or maybe that's worse?

I have some oxfords with great support from Clarks. 

Dance shoes often have good support too. 

I made a post about this topic before. I'll add a link if I can find it. 

EDIT: [Here's the link to the previous long post about a similar issue.](https://www.reddit.com/r/weddingplanning/comments/59sm7o/helpmefind_friday/d9cfer1/)
[dd0wvwg] (score 2, diepte 1 OP) Thank you!  (I figured there was no way I was the first person to ask but my searching somehow failed.)
[dd0xx2g] (score 2, diepte 1 OP) Thank you for both links!
[dd0wmyj] (score 1, diepte 1 OP) I have, but the issue is a lot of cute, barely-there shoes (my pre-broken-foot preference) aren't deep enough to support the insole.  Thanks!
[dd0wkz6] (score 1, diepte 1 OP) Thank you!
[dd0wrwf] (score 1, diepte 1 OP) Thanks!
[dcv8pkv] (score 1, diepte 0) What about flat-ish cowboy boots? https://goo.gl/images/41mbi6
[dcw1eas] (score 1, diepte 1) I second this.  I love the Walking Company!
[dd0wri6] (score 1, diepte 1 OP) That's a thought!  It's so funny, since breaking my foot navigating NYC has become such a PITA I've been 100% focused on online shopping.  The Walking Company didn't even occur to me!  Thanks!
[dcvb0sq] (score 1, diepte 0) Can you wear sandals?  I have several pairs of metallic Birkenstocks (the [gizeh] (http://nymphashion.com/wp-content/uploads/2015/08/973502_Birkenstock-gizeh-Fringe-Graceful-Pearl-White-Fringe-Regular-745411-GIZEH-L51.jpg) style) that are insanely comfortable, cushy, and supportive and I get compliments on them all the time.  I have two pairs with the metal fringe, they're pretty noisy.  

I have two pairs without fringe, one silver metallic and one white pearl sheen. 

If not, Dansko makes some reasonably cute [comfort flats] (https://www.google.com/search?q=birkenstock+gizeh+fringe&biw=1440&bih=736&tbm=isch&source=lnms&sa=X&ved=0ahUKEwjiobf3mtzRAhVGVWMKHWx_DgoQ_AUIMCgB#tbm=isch&q=dansko+flats&imgrc=qyb7oskRrSg1vM%3A). 

Depending on your budget, you may have luck with Frye. They make a variety of flats, oxfords, and booties that are very cute and crazy comfy.  I own five pairs of Frye shoes, and four are 'I could walk for miles' comfy, one is a fairly high heel and is incredibly comfy for the heel height, but still not 'walk for miles' comfy.
[dd0x0bt] (score 1, diepte 1 OP) Sadly no, on any open-back sandals (per my doctor, I'm never allowed to wear flip-flops or shoes without a back strap again - shoes with an open back lack "rear foot control" and as a result you end up curling your toes to make sure they stay on your foot, which messes up the muscles or something).   

Thanks for the suggestions!
[dd0z5qu] (score 1, diepte 2) Even the birkenstocks? They don't flop at all and fit more like a sneaker. The strap is very far back on your foot and the beds are super flexible. Worth asking!
[dd1ni7j] (score 1, diepte 3 OP) Even the birkenstocks, sadly. Nothing without a heel strap or closed heel.
[dd0wk8c] (score 1, diepte 1 OP) How did I not know that?  Pre-broken foot, I lived in Clarks for work!  Thank you!
[dd0wup2] (score 1, diepte 1 OP) Thanks!
[dcve0ky] (score 1, diepte 0) I have plantar fasciitis and wear Earth/Earthies shoes pretty exclusively now. I wore a pair of wedges as a bridesmaid and then wore them all summer long!
[dd0x3mu] (score 1, diepte 1 OP) Okay, I'm going to have to find somewhere local that sells them.  It's a brand I'd never heard of, but a quick glance at the website reveals not one but *three* options that look promising.  Thank you!
[dcvj575] (score 1, diepte 0) Check out Rieker and also Vionic shoes - they have great arch support, I've worn them all summer despite my arch problems. I think theyay have a style or two that's wedding-y.
[dd0x7pe] (score 1, diepte 1 OP) Ooooh, I like a lot of these.  Thank you!
[dcvjvum] (score 1, diepte 0) Don't have much advice as I have sucky feet too (plantar fasciitis) but found this post interesting because my FH just broke the same exact bone in his foot. Though his must not be near as serious as yours because he just got put in a walking boot. We are hoping for a speedy recovery. He loves dancing at weddings and if he can't dance comfortably at our wedding I'm going to be heartbroken. :(
[dd0xway] (score 1, diepte 1 OP) Your poor fiancé!  

Depending on where the break was, the recovery time for 5th metatarsal breaks varies really widely, per my doctor.  I broke basically the slowest part of the bone to heal, and the fracture was pretty severely displaced, so recovery meant waiting for the swelling to go down enough for them to operate (i.e., manually put the bone back in place and install a titanium plate and screws to hold it there), then waiting for the bone to heal with the metal in place (took longer than normal because my body hates me), then ultimately, another surgery to remove the metal because it was palpable through the skin and causing horrible pain whenever anything came into contact with it.  Basically, my recovery time ended up being about twice the normal recovery time.

Once your FH’s out of the boot and walking again in normal shoes again, I *highly* recommend [this brace] (http://www.bioskin.com/bio-skin-braces-and-supports/foot-and-ankle-braces-and-support/aftr-ankle-brace.html).  It's an ankle brace, but coming out of the cast and boot left my ankle weak and really stiff.  A good brace (i.e., not one that you can pick up at the local CVS) is kind of a game changer for me.  (Obviously, he should talk with his doctor about it.)  Also high on the broken-foot-healing recommendation list is ice packs with velcro attached to them.  Much easier to ice when you're not constantly having to adjust the ice pack.   My fingers are crossed for a speedy recovery for him!
[dcvkjep] (score 1, diepte 0) [Have you an this article?](http://offbeatbride.com/orthopedic-chic-wedding-shoes/)
[dcvklhx] (score 1, diepte 0) [This post is also worth cross referencing](https://www.reddit.com/r/weddingplanning/comments/5q0604/can_we_talk_about_shoes_for_a_minute/?st=IYCJDC4U&sh=2346a6aa)
[dcvmiht] (score 1, diepte 0) I would get an all white pair of sneakers that work for you and decorate them yourself! Get out the rhinestones, fabric paint, etc, and give them some sparkle. I'm sure there are many DIY tutorials.
[dd0xy6r] (score 1, diepte 1 OP) That's a thought!  Thanks!

=== THREAD 132aggb ===
SUBREDDIT: r/rheumatoid
DATUM: 2023-04-28  SCORE: 8  REACTIES: 33
TITEL: Ball of foot and toe pain.
POST (source_id=post):
RA diagnosis pending. My appointment is in august (soonest available and yes I called every single rheumatologist in driving distance. I'm on a cancellation list tho) RH factor and ANA negative. C reactive protein was normal. HOWEVER. For the last 4 months I've been struggling with pain in the ball of my feet. They feel bruised when I walk. Same with my toes. Specifically my last 3 toes. Worse with inactivity. I've also been dealing with on and off swelling of those toes too. Both feet. This pain and swelling comes and goes. I will feel almost normal for a week, and then randomly wake up with the pain again. X rays and ultrasound of both feet and toes have been done and deemed completely normal. No findings for my pain and swelling. Saw a foot specialist and he and my doctor agreed ruling out RA would be a smart decision. As far as other joint pain, I have had issues with my elbow and shoulder but I never know if it's due to working out or this. As previously mentioned I have to wait until August to see the rheumatologist and that is stressing me out more than anything else. My fear is how much worse I could get by then. I have a vacation coming up next week and the amount of anxiety and fear I'm feeling around the whole possible diagnosis is making me absolutely stressed and not excited whatsoever. If this is indeed RA, do you guys think I would get significantly worse before August? I should add I do workout 3x a week and im trying to keep up with that too as I know movement can help. I guess im just scared. Nobody to talk to about this.. any encouragement or advice appreciated

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[ji46qwn] (score 5, diepte 2) Being diagnosed with RA has been a mixed bag for me. After spending so long wondering what the heck was wrong with me, it was a relief to know the cause. However, what I later found out is that it can still take awhile to find the right medication to address the pain, and I am still experiencing foot pain while I wait to discover the right treatment for me. 

But just because that is my experience doesn’t mean yours will be the same, if you even get diagnosed. Some get better pretty quickly after being started on the right medication. For some folks like myself, there’s more of a trial-and-error process involved.

It’s great that you’re remaining active though! With that and trying to get on all your local doctors’ waitlists, it really sounds like you’re doing everything you can to proactively stay on top of your health. Nice job! And sorry you’re going through this. I know it really sucks!
[ji476jy] (score 4, diepte 2) Yep, just the feet and nowhere else. Hopefully it never progresses to other joints.
[ji4xex9] (score 4, diepte 1 OP) Sorry for my ignorance, is PSA psoriatic arthritis? 

The swelling is mostly around the knuckles. For example rarely at the base of the toe. From the first knuckle up to the tip basically. I am absolutely going to be looking into better shoes and some anti inflammatory meds as your recommended. 

Can I ask what your symptoms with PSA have been? How they started etc ? Only if you're willing to share of course.
[ji4537r] (score 3, diepte 0) I have also experienced pain in the ball of my foot due to RA. I went for an entire year going from podiatrist to podiatrist before one of them finally thought to send me to a rheumatologist (that was in December, and I still couldn’t see the rheumatologist until March). 

I’m sorry you can’t get in any sooner, and I hope someone has a cancellation so that you don’t have to wait until August! 

I don’t have as much experience with the toe-swelling, but I can speak to having pain in the ball of the foot. You mention working with a foot specialist. Have they mentioned orthotics at all? They might have some suggestions of store-bought orthotics you can look into and they may be able to add some padding to help offload the pressure on the areas that are causing you pain. Or shoes that are good for forefoot pain (Oofos for indoor house shoes, Hokas for outdoor activities)? Those two things are pretty much what got me by until I got diagnosed.

I’m still in the process of finding a medication that works for me, so I can really relate to what you’re going through. Hang in there!
[ji45g7i] (score 3, diepte 1 OP) Thank you so much for taking the time to comment. I really appreciate it! I actually am looking into orthotics actually so I'm glad to hear they helped you! Hopefully they'll do the same for me. 

May I ask how you are doing now that you've been diagnosed?
[ji4765a] (score 3, diepte 3 OP) Thank you for sharing all of that. I'm sorry to hear you're still struggling. Sending you all the good vibes and hope you find the right treatment soon!
[ji45n4q] (score 3, diepte 1 OP) Also, was the foot pain the only symptom you were having at the time of the diagnosis ?
[ji54dai] (score 3, diepte 2) Yes, PsA is psoriatic arthritis ☺️

It might be worth comparing your swelling to pics of Dactylitis (sausage digits).

And also chat to your GP or a pharmacist before taking any meds (disclaimer: I’m not giving medical advice 😉).

Of course.. it’s a bit of a long story though so apologies! This is what I’m dealing with (diagnosed last week):

Morning stiffness and mild aching in several joints (knees, hips and thumbs) - lasts all day but is worse for the first 3-4 hours. My hips protest against too much walking, and sitting in the same position for too long also makes my hips and knees upset. Thumbs are often painful with movement (i.e. opening jars, washing hair etc.).

Throbbing, sometimes with toothache-like pain, in the balls of my feet that feels like I’m walking barefoot over stones most of the time.

Sharper, searing pains that have a strange diurnal pattern and usually start around 16:00 but are gone by the following morning, only to return later in the day. This seems to happen in a couple of joints for about 3 days in a row, then I get a reprieve of a couple of days, before it pops back up somewhere else. So far this has happened in my ring and index finger DIP joints, one thumb and rib/sternum. Feels like my fingers are going to explode sometimes. I believe this is enthesitis.

I’ve also been having some on-and-off aching at the bottom of my pelvis that feels sort of bruised, and a sharp pain in my SI joints, that alternates from left to right.

I have practically no visible swelling, although since my feet started hurting I’ve not been able to fit them into my normal shoes. Tenderness is a similar story; it’s pretty mild and only an issue if a joint is flaring up.

Diagnosis was made on the basis of a complete turnaround in symptoms for three glorious weeks after an IM steroid injection, and physical examination by my rheumatologist. In fact, my symptoms before the steroid were comparatively mild, but all hell broke loose when that wore off and it feels like things have escalated quickly since.

I don’t have psoriasis, yet. My diagnosis in my clinic notes is technically “inflammatory polyarthritis, probable PsA sine psoriasis” (sine = Latin for without). In my appointment, my rheumy didn’t mention the inflammatory polyarthritis, only PsA so I believe that’s what he’s treating me for.

It’s really unpredictable and when I’m flaring up, I get exhausted to the point that I need to nap. 

I’m not too familiar with RA but I believe the migratory nature of my pain and enthesitis is a hallmark of PsA.

Hope that helps x
[ji47lvy] (score 2, diepte 3 OP) Have you also had normal blood work as well?
[ji4uofe] (score 2, diepte 0) Are your entire toes swollen or just around the knuckles? 

I have pain in my feet from PsA, similar to how you describe, and just bought some new balance fresh foam which are amazing - feels like walking on clouds. They’re really well padded and have a wide toe box to accommodate swelling.

While you wait for your rheumatologist appointment, can you get some NSAIDs prescribed by your GP?

I can’t take oral NSAIDs so I use a topical gel and put ice packs on my feet when they get bad. At the very least, this helps me sleep.
[ji6i88j] (score 2, diepte 3 OP) Thank you so much for sharing that was super helpful! Actually my swelling looks identical to Dactylitis! Wow. That is really good to know. I'm sorry to hear how much you struggled.. right now my feet and toes seem to be the biggest issue. I don't have any other super obvious issues going on. Hard to tell sometimes what is what.. 

How are you doing now ? On medication and managing better? Has your blood work always Been negative and normal ??
[ji6jp7a] (score 2, diepte 5 OP) Great idea on the diary idea! Definitely going to do that. Thanks for being an open book I appreciate it! Have you had to take any time off work or are you still working as normal?
[ji6mz29] (score 2, diepte 7 OP) Happy to hear you got an extension! I totally understand. 

It really depends on the day. Yesterday and today my feet and toes are extremely tender. But previously to the last 2 days I had almost a week of no pain. So kind of off and on lately. I do walk a lot for my job but I love my job, so making it work. Going to see if I can get some orthotics for my shoes to help with that. I leave for vacation next week and am hoping the pain will at least remain manageable while I'm gone
[ji6xksr] (score 2, diepte 8) Thanks - me too! Gives me some breathing space and a safety net.

Sorry to hear you're suffering at the moment. Hope you get a good week while you're on vacation! 🤞 Sounds like some down-time will be very welcome too.

Orthotics should definitely help. I did look into them as well but I'm not living in an English speaking country and I couldn't get the guy in the shop to understand the problem isn't mechanical, it's a disease, and I need lots of padding 😂 (will try when I go home to the UK in the summer).

If you're in the market for shoes too, have a search for HOKA on this sub and read though a few of the posts - various brands were recommended for comfy shoes. I settled on new balance as they were the best fit for me (I went to the mall and tried on a bunch), but there are lots of good options.
[ji54s6m] (score 2, diepte 2) Just to add, this started in my thumbs in about September last year, then my knees and hips started hurting around the end of November. In March this year my fingers started acting up and the rest has been in the last 3-4 weeks after the steroid injection wore off. I only raised it with my GP in March and she referred me straight to the rheumatologist.
[ji503vw] (score 2, diepte 2) Also, I think other possibilities could be lupus or fibromyalgia which are similar. And I know it’s frustrating and scary but there’s no telling if you will get better or worse before august.. but my symptoms got SO much worse and I got diagnosed literally a week before I went to live in rural Zambia africa for 6 weeks & survived by a lot of support and prayer, honestly. Rooting for ya!
[ji4yyj7] (score 2, diepte 1 OP) I also worry about medication side effects.. i know I'm getting ahead of myself but I'm so sensitive to meds unfortunately.. would you say you live a pretty normal life now ? Able to still work etc ? Are you in stage 1 ? Sorry for all the questions feel free not to reply if you don't want
[ji4zm4r] (score 2, diepte 2) totally valid. I was so scared to take meds too because of side effects. Started with humira and it was fine, but then hydroxychloroquine and I didn’t notice too much of a difference and then methotrexate totally helped me. I actually never have had major side effects! Maybe two times I can remember feeling nauseous and the biggest thing for me is brain fog and fatigue. I’m in college so my capacities have definitely shifted but I’m thankful for my incredible friends who helped me! The last month I have started lifting ten pound dumbbells and I tear up sometimes because I’m so thankful to be able to try and strengthen my muscles and move and sweat again!!! Everyone’s experience is different from what I read but there’s so much hope I promise!
[ji6hm8l] (score 2, diepte 1 OP) I'm so sorry. I'm also in my 20s (27 next week). I can relate to almost everything you said. It's very scary. Please stay in touch and keep me posted. We will both be okay!
[ji5hl5k] (score 2, diepte 0) Sore feet ball of feet was where mine began, as well as a little edem. Great, as I stood all day! When it started all my bloods were negative and then a year later I had a massive explosion and it raced everywhere. Luckily (?) my booods went haywire then. Keep trying and I am so sorry, I definitely feel your pain.
[ji6hh6s] (score 2, diepte 1 OP) Thank you! How are you doing now ?
[ji6j9mu] (score 1, diepte 4) No problem!

If I were you, while you wait for your rheumatologist appt, I'd keep a detailed diary (use XLS or similar) of you pain and stiffness, the durations, and what that stops you from doing. This was what helped me get a diagnosis. I was really specific about describing the pain. And I was able to say, for instance, my knees were hot for 45-60mins when I woke up and stiff until 10:30-11:00.

All of this came on kinda suddenly and it was hard to keep up, so the diary really helped.

Thank you 😊  I only started taking DMARDs 10 days ago so still dealing with the same crap. I have not so bad days, as well as bad days, but trying to stay positive. Now that I have a diagnosis, we can treat/manage it.

And yes, PsA is seronegative so no markers in blood. Some people (about 50%) have raised inflammatory markers - ERS and CRP. Mine were within limits, but ESR was at the top of the acceptable range. 

Hope you can get some relief soon. Happy to answer any Qs you have - just shout up!
[ji6m24o] (score 1, diepte 6) No worries!

I'm doing a FT MSc at the moment and I've just about been managing to stay on schedule. I chatted to the program coordinator and student services earlier this week about it and they've given me an extension for my final exam which is great. So I can wait until I have a not so bad day to take it and not feel guilty about any random naps I need to take  😂

Are your feet causing your problems at work? x
[ji4xh9o] (score 1, diepte 0) unfortunately this is how my RA started- balls of my feet and toes were very painful and sore when I walked for a couple hours into the morning… had no idea why. Went to foot specialists and thought it would go away, but then after a few months my shoulders and wrists and then hands suddenly flared up within a week so I got blood work done and found out it was RA. I hope you can get an appointment sooner! It was so hard to deal with but I wake up every morning now so in awe because the medication has taken all almost all the pain!
[ji4ysyb] (score 1, diepte 1 OP) I'm happy to hear that the meds really help! That gives me some hope. My blood work has all been negative and normal which makes things more complex.. i just hope my body takes it easy on me until I'm able to be seen in august. That's my biggest fear is how much worse it could get before then.
[ji6htcm] (score 1, diepte 3 OP) Thank you so much! My doctor seemed pretty convinced it was not lupus. She definitely thinks it's RA or PSA. But or course rheumatologist will know for sure.. anyway Africa wow! That's amazing I've always wanted to go. I have Hawaii next week and hope at the very least my body will cooperate for the week I am there lol
[ji4y0au] (score 1, diepte 0) I've had nothing but major problems with my feet I heard that a lot of people have problems with their feet with rheumatoid arthritis
[ji4y286] (score 1, diepte 1) My podiatrist said he's never seen somebody with a bigger bursa sack in somebody's foot in his entire life of his practice of 35 years
[ji54qa9] (score 1, diepte 0) I am going through something very similar to you. I am just at the beginning of my journey and got my blood work done. I’m only 20 years old and for years I’ve had random pain in the ball of my foot (deemed sesamoiditis) random pain in my wrists and fingers (deemed tendinitis) and my knees get bright red and hot randomly and hurt far too much for my age (I was told to lose weight when I saw the doctor about my knees the first time, i weigh 160) My body aches far more than it should for a 20 year old woman. I’m almost always tired, I get cold in 80 degree weather, my body cracks and pops in ways it shouldn’t. I am just now trying to get my answers but it seems my RH factor and ANA are negative, don’t know if I got a CRP test, and I’m still waiting for my Lyme results to come in. I heard it can take years to get a diagnosis. It seems like whatever’s wrong with me has been there for a long time but happening slowly and now I feel like the pace is starting to pick up as I’m hurting more and more. My biggest fear is being told nothings wrong with me as I sit here and get worse. I hope we both get the answers we deserve
[l54u7oh] (score 1, diepte 1) Covidddd are the jabski I bet caused this. did to me and a lot of other people
[l57l6gs] (score 1, diepte 2) What is the jabski
[ji6hj6p] (score 1, diepte 1 OP) So sorry to hear that. Thank you for sharing. May I ask how you are doing now that you're diagnosed?
[ji8yeqt] (score 1, diepte 2) Oh! It is okay. No need to apologise. Just trying to encourage you to keep going. For me it has been 13 years since then, and I am mostly okay. I am relatively responsive to meds. All the flareups I've had since then have been when my doctor tried to taper them to see if the remission held. :)
[ji5plzp] (score 1, diepte 0) Oh god the toe pain. So small, yet so loud. This is gonna sound weird, but make sure to stretch your toes. I didn’t when my symptoms first started and now I have hammertoe which makes things worse
[jij9e75] (score 1, diepte 2) My journey to diagnosis and appropriate treatment as a young female with seronegative disease has felt like a chess game/the hunger games…. But I’m now with a peds rheumatologist who literally saved me from flunking grad school
[k1kvx2z] (score 1, diepte 0) Did you ever find out what you have?
[l7l3ale] (score 1, diepte 0) U know shott vacationnnnnn
[mkr0oks] (score 1, diepte 0) This may sound like a weird suggestion, but somewhere in my quest for finding answers to similar pains I came across a you tube video where the suggestion was made to read Dr John Sarno's book- the divided mind- so I did! This led me down a path of discovery in the science of mind and body- the two aren't separate from each other like we've been taught in western medicine.... Long story short after suffering for over a year and seeing multiple Drs I learned about TMS (TENSION MY MYONEURAL SYNDROME). This takes some work, but when you actually accept that you're not broken or sick- but that your mind is actually sending you the pain or other symptoms as a distraction to dealing with your pent up / bottled up emotions you will begin to find relief and eventually stop worrying about these things and get back to living your best life- It doesn't happen quickly, but I can promise you it can happen!
[muq6klo] (score 1, diepte 0) Hi - hoping you're doing well! Just wondering if you ultimately were ever diagnosed with anything?? My issues are similar to yours
[nciet7n] (score 1, diepte 1) Hi, were you ever diagnosed with RA?
[ncieuaz] (score 1, diepte 0) Hi, were you ever diagnosed with RA?

