# Label-batch batch_0315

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
Schrijf het resultaat naar `batch_0315.labels.json` in dezelfde map, als JSON-lijst:
`[{"post_id": "...", "label": {...ThreadLabel...}}, ...]`, één item per thread
(4 threads: 1ik6cl6, aeluck, mxpzik, 1o6v7up).
Importeer daarna met: `python -m vocscraper import-labels`

=== THREAD 1ik6cl6 ===
SUBREDDIT: r/ehlersdanlos
DATUM: 2025-02-07  SCORE: 25  REACTIES: 47
TITEL: How do you go about choosing shoes that don't injure you?
POST (source_id=post):
I have had great success with Aetrex sandals and flip flops when it comes to preventing pain from over pronating. But open shoes does still make me roll my ancle - I mistep so my heel goes to the side outside of the shoe. Or for flip flops, they will fly off when I take a step forward because my foot is too flat to keep it on. 

Closed shoes obviously stay on but I still get pain from overpronating, over extending my big toes etc. 

If you guys have been on a similar journey and have learned tricks to spot a good safe shoe for you, would you mind sharing? 

My goal is to wear a platform sandal or flip flop but I guess that aint happening lol. 

I'm planning on getting aetrex insoles but would like to have more strategies for either spotting a good shoe or tweaking shoes to make them safer.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[mbjvtfv] (score 22, diepte 0) I went on a 20yr journey of trying every special shoe under the sun and every one of them brought pain. 

The only brand i can comfortablly walk in with almost no pain, are Crocs. The thicker the platform, the more comfortable the shoe. It's the only thing i wear anymore if I need to walk. 

I've also learned that my shoe needs are very specific and shoes that work for others may not work for me.  I tried everything other people recommended and no one ever brought up Crocs. It wasn't until I tried them out of curiosity that I found them to be perfect. They are also much more affordable. 

Eventually, I learned that walking/standing is what caused the pain, not the shoes. So now I use a rollator and a wheelchair and that's made the biggest difference. 

Good luck on your journey!
[mbjxgoh] (score 13, diepte 0) At 53 (this year lol)I decided that I'm only wearing soft footbed Birkenstock from now on.
[mbjyt9u] (score 9, diepte 0) I strictly wear mid calf lace up boots. Typically made for military or police. They have to walk and stand a lot so it makes sense and then I can't roll my ankles as easily.
[mbkkvs7] (score 6, diepte 0) Generally speaking I have to vote for Barefoot Shoes and also Vans (not all variants though) 🙂
I have like 6-7 different Vivos for different  usages, also I live my Snipe and Wildling Shoes. Vans are more of casual / fashionable choice for me. I prefer the “Atwood” the most.
[mbk34tj] (score 5, diepte 1) Same here! They are definitely an investment for me, but worth every penny.
[mbjxxnr] (score 4, diepte 0) My ankles are a big problem stability and pain wise. My feet are a big problem width and sensitivity wise. I have a very high arch and usually arch supports aren’t high enough for me and I pronate down into the arch support so I don’t wear those anymore. Instead of arch supports, I look for shoes that have a slight heel because it helps me fire my inner ankle muscle that is also responsible for maintaining the arch. Right now my favorite shoes in the whole world are a pair of Ariat Chelsea boots. The heel is just high enough to engage my ankle without feeling like a true heeled shoe. They’re also wide width and the ankle area provides a lot of support without getting in the way of my ankle working normally. 

I’ve started looking at summer shoes that would hit the same marks and have landed on some from dr scholls that I might end up trying. They have an elastic strap that wraps around the front of the ankle and a slight heel.
[mbjz25i] (score 3, diepte 1 OP) Very interesting that you figured out the solution was to help the right ankle muscle firing and then you figured out how to do help it do so! I love that. I think I need to engineer my way through this challenge as well.
[mbk6eir] (score 3, diepte 1) I had a pair of Oakley boots for the desert, sooo comfy. But so slippery when not in Desert.
[mbk6urw] (score 3, diepte 0) for me thé only shoes i can wear these days are doc martens. ive spent so much money trying out different styles of shoe and the only ones that i can afford are doc martens because they’re the least painful and i only have to replace them every few years, whereas a lot of the other brands i would like to try are more expensive, and i just can’t risk them not working out for me
[mbjwxmf] (score 2, diepte 1 OP) Thank you much! I'm curious about how a rollator works. Sorry if this is a dumb question. I've obviously seen them before but I don't fully understand how it helps alleviate pain. Is it because some of the body weight can be put on the arms by resting the arms onto the handle of the rollator? Or does it only help by offering a place to sit down when needed? Only asking so I'll be better able to tell when I might need one.
[mbqfqok] (score 2, diepte 2) Please ask! or Dm me! Lol, I feel like it works like magic!! I was at my local medical supply store, and decided to give one of their rollators a try.  Suddenly, I was walking like I had never walked before. It felt so smooth and easy. I have less pain walking with one.

It also helps a lot with the pain of standing, cause you have a seat! I honestly didn't realize how much I had to stand on a daily basis until I rented a rollator.
For example, waiting for the light at crosswalks, waiting for an elevator, and then being in the elevator, waiting for the bus if there are no seats available, being in line at the grocery store, you get it.

Your Medical supply store should offer rentals if you're interested. Give it a test drive for yourself to see if it's good for you.
[mbkpcso] (score 2, diepte 1) Agreed! Side note- I have a pair of the brown mule style, and I get SO many compliments on them, people don’t even realize they’re crocs!
[mbkqi7y] (score 2, diepte 2) They have so many stylish shoes now!!
[mbjwc0x] (score 2, diepte 0) So much trial and error.  I found Alegria at a local shop originally but the website has so much more to choose from. They make nursing shoes and tons of other styles. Not everything is exactly high fashion but it's nice to have options for a high arch and wide width that's more than just black and brown.
[mbk613w] (score 2, diepte 0) I wear Chaco sandals in the summer, and Blundstone boots with superfeet insoles in the winter.
[mbkbcem] (score 2, diepte 0) I’m gravitating towards more sneakers, and for those, I’ve realized I can’t wear bulky or cushiony ones- it feels good initially but I end up in pain after a few hours in them, almost like my muscles have had to overwork to stay stabilized? I also feel like I’m going to  lose my balance in them. I have to go for extra width too. Currently going for ASICS, New Balance, and Brooks brands. I would love to find something that works well for dressier occasions and summer, I’ll probably go through some of the mentions in this post.
[mbkd0hw] (score 2, diepte 1 OP) I have heard something similar about mattresses. They said that hypermobile people might prefer a firm mattress over a soft one. I can't remember the exact explanation why but I guess the softness just allows the joints to move too much. Maybe its the same thing with shoes. 

And I hear you with the summer and occasion wear shoes.. its my biggest struggle too.
[mbl7u96] (score 2, diepte 0) The moment I found barefoot shoes is the moment I found peace stg - I have some simple ones and a hiking boot variety that supports my ankles! Before I'd end up with aches in my feet from shoes squishing me, it just never felt good.
[mbq9o3z] (score 2, diepte 1 OP) Does a rollator help just by offering a seat when the user needs a break from standing, or is it helpful in other ways too?
[mbjtqx2] (score 1, diepte 0) The OP flaired their post as "Questions". Please keep any and all comments to **personal experiences only**. If any factual information or advice is provided, please cite a **reputable website or study** linked within your post. No one in this sub is a *verified* medical professional, and as such, we do not allow medical advice to be given or asked for. For more information on this rule, [please visit this link](https://www.reddit.com/r/ehlersdanlos/wiki/index/rules/#wiki_r.2Fehlersdanlos_rules).

*I am a bot, and this action was performed automatically. Please [contact the moderators of this subreddit](/message/compose/?to=/r/ehlersdanlos) if you have any questions or concerns.*
[mblmw9q] (score 1, diepte 1) Yes!  London Fly makes great flatish lace-ups. I was even able to wear their subtle heels at one point (alas, no longer)
[mbk3n71] (score 1, diepte 0) I like Birkenstocks in all forms (I have clogs, Mary Jane’s and sandals from them) and they’re the only shoes I don’t have to put an insert in. I roll my ankles easily but have found that slip on shoes like Birks are the best for me, everything else is so bulky I tend to trip more often.
[mbk4i61] (score 1, diepte 1 OP) Ah yes, this is something I struggled with putting into words - shoes too bulky make me trip more! But open shoes like birkenstocks flies off my flat feet and I still over pronate in them. I think that sums up my problem: too big makes me trip. Too flat/open doesnt support enough or stay on.
[mbk3p90] (score 1, diepte 0) ASICS sneakers. I’m also biased because I’m required to wear those with my AFOs.
[mbk54en] (score 1, diepte 1 OP) I'm glad to see asics mentioned, they are pretty available online and even a bit trendy now. I'll have to look more into them.
[mbkaxwb] (score 1, diepte 0) I find a brand that works and just buy nothing but them until they stop making them or make a change that makes them eat my feet.
[mbnswnl] (score 1, diepte 2) Wow thanks for the mattress mention. I'm dealing with that now & though I love my softer bed I'm wondering if my horrible mornings have to do with that. Hmm... Another side-quest to go on. This sure is an expensive diagnosis :(
[mbn2kf8] (score 1, diepte 1) New balance and brooks are my favorite so far!
[mbkciou] (score 1, diepte 0) For my feet I find the 10 eyelet doc martens I've worn every day for 6 years are pretty good, but they don't have quite as much ankle support as I need to be honest
[mbkd08v] (score 1, diepte 0) Somehow heels? I obviously don't wear them to work/exercise, but in my fun time I'm wearing heels. Something about the way it engages my leg muscles and forces me to have better posture. Especially a good platform boot, too. Platforms do all the favors for my poor toes.

I also have luck wearing slingbacks instead of regular sandals, as much as I want a cute strappy summer sandal.
[mbkg1lt] (score 1, diepte 0) I personally have a few criteria to look at because of my specific needs. You're are probably going to be a bit different.   
First is flat soles, or minimal drop. Anything with a higher heel makes my knees hurt, even if it's just rubber boots. Weight is also a consideration, where anything too heavy puts too much strain on my ankles. And sort of a combination of those, I usually go for thinner soles. Anything too thick and hard makes me feel unsteady, especially as on uneven ground, they force all of that up to the ankle, rather than being handled in the foot. I typically go for more minimalist shoes due to that (and the fact my feet are really wide). Sometimes I'll add a cheaper arch support insert if I need it (my favourite was an Airplus one I saw at Walmart, and never saw again). 

I also look at the style and how things stay on. High tops and boots are great because they support the ankles a lot more (so far, Lems Summit boots have been my favourite). If something is more open, I need to have at least a strap across the back like Crocs and some other sandals, if not being fully enclosed like Keen's sandals or even wearing water shoes in summer. for flip flops, think of something like a gladiator sandal instead, since your foot is strapped to the sole. You could try Strip Straps, but I've DIY'd my own and found it wasn't as helpful as getting something more secure around the heel.
[mbklnks] (score 1, diepte 0) I tried a pair of Hoka One One trainers, and honestly, they've been life changing for me. Their structure prevents pronating and I can feel my joints come into correct alignment when I put them on. They're not exactly chic, but they're perfect for me.
[mbl49gx] (score 1, diepte 0) I only wear crocs, birks, or Uggs. Or I’m barefoot 99% of the time. I cannot wear sneakers
[mbl8o56] (score 1, diepte 0) I wear Taos boots. They're expensive but my first pair look like new after 2 years of very regular wear in all kinds of conditions. They also had no breaking in period. I still have a pair of Doc Martin's I can't wear because breaking them in is too hard. I also love my Brooks for sneakers.

I can't really do open toe because I need the support, no suggestions on that front. I wear Ugg slippers because I like the support they provide at home though
[mblened] (score 1, diepte 0) I’m the opposite! I can’t wear supportive shoes they cause me so much pain. I live in flat T-strap sandals, foam old navy flip flops, and 5” stiletto heels. Anything else and my body and feet hurt so badly. I run too and my running shoes come off the second I stop running. Like I stretch after my run in my driveway barefoot.
[mblq1tc] (score 1, diepte 0) I have ankle issues and I have found Hoka mach 5 works for me. It wraps around my ankles , making them feel secure and supported. The cushioned footbed is also very comfortable. I wear them every day now regardless of the weather
[mblqhj0] (score 1, diepte 0) Birkenstocks seem to be the best for me with the soft cork bed
[mbmr1gh] (score 1, diepte 0) I have some crocs that I wear with ankle braces and some fake doc martins that I have had for 6 years that support my ankles and are so comfortable but they are my only pairs of shoes and they have done me well lol but I recommend insoles x
[mbmtp9r] (score 1, diepte 0) In 2021 when I moved to Germany I needed new running shoes because after 2 months here I was walking everywhere (still do) and I went to the sport store in my downtown area and I discovered On Cloud. OMG those were life changers. Yes I have gone through several pairs since then and have found different models feel better than others. I know wear exclusively the Cloud Monster 2. I have the first addition that I wore down but it took me a lot longer to wear out over their On Cloud 2. Those are simple everyday shoe whereas the Cloud Monster was a running shoe that had been tested for distance.

For me it is trial and error when it comes to shoes.
[mbn08zi] (score 1, diepte 0) Oh I *hate* show shopping. I currently have a pair of cheap ass ankle boots that aren't too painful to walk in. 
When they go I'll probably buy the exact same pair.
[mbng2ks] (score 1, diepte 0) For me it's barefoot/ zero drop shoes that were a win. I have to pick shoes that support my hips staying in. My best fitting shoes are LEMS boots. I also go barefoot a lot in summer and around my house which is surprisingly easy on my joints.
[mbp4zbp] (score 1, diepte 0) i used to have foot pain - back then, i found these specific foam/faux leather/fabric flipflops from decathlon to not trigger/worsen pain and cramps at all. the more used they were, the better.

if no foot pain, oddly enough, vans. i have a pair that basically has a hole worn in the sole. i like classic slip on (but theyre evil if theyre not broken in well), half cab are the fucking best, and a most others aren't bad either as long as the sole is low and flat.

and yet another odd one, new rock boots (this one specific discontinued model, but it's on a fairly low sole with around 1.5cm extra height at the heel). but they're pretty heavy and might be worsening muscle cramping. they are white yellow and black and have a big metal buckle and spikes on the front yellow bit, and they have loads of elastic so they just slip on easily. match nothing and look cartoony as hell. the best.

i used to wear docs as well, but for some reason they just cause pain now, when they used to be my most comfortable shoe.
[mbq93fe] (score 1, diepte 0) Cloudies or Crocs while doing chores at home- I used to be barefoot most of the time- this is the closest to barefoot I have found. Asics used to be my go to for walking any distance, but it's gotten harder to do that. Thinking about that rollator.
[mbqavcq] (score 1, diepte 2) I'm hoping it will help by having a rest spot and easing the weight while I walk. I also have POTS so that seat will definitely help with that. I'm not sure if the amount of weight off the lower half will be stressful on my upper half. Once I make that leap to purchasing, I will definitely be wanting a return window. 😅
[mbqalz8] (score 1, diepte 0) I'm hoping it will help by having a rest spot and easing the weight while I walk. I also have POTS so that seat will definitely help with that. I'm not sure if the amount of weight off the lower half will be stressful on my upper half. Once I make that leap to purchasing, I will definitely be wanting a return window. 😅
[mbqgxo3] (score 1, diepte 0) Hiking boots have worked the best for me.
[mbs9745] (score 1, diepte 0) I’ve had pretty good luck with barefoot running shoes. They have lots of room for spread and are usually pretty flexible. I’ve found that it’s much more comfortable than shoes with built in structure— it sounds like that might fill the same niche as the sandals. I really like the merrell bare access 2s; they have a little more padding than the most stripped down shoes. I usually have an awful time with ankle stability, but these have just the right support + natural feel.
[mbswqmx] (score 1, diepte 0) Skechers! The memory foam soles are comfy even for longer times I have to stand and I recently also got a pair of their Birkenstock style sandals which have better arch support and grooves for where your toes should sit. Highly recommend!
[mbwtq8k] (score 1, diepte 0) I went to a specialized running store where they analyzed my gait and gave me shoes that will help me walk better. If you have anything like that in your area I definitely recommend!
[mxdfig2] (score 1, diepte 0) A little late to the convo, but I wear hiking boots 75% of the time. Overv the ankle hiking boots are great, they have excellent ankle support and don't wear down as fast as sneakers.

=== THREAD aeluck ===
SUBREDDIT: r/skeptic
DATUM: 2019-01-10  SCORE: 137  REACTIES: 47
TITEL: How reddit skeptics debunked a fake "nude" bath photo of a politician's feet published by right-wing publisher the Daily Caller.
POST (source_id=post):
(geen tekst)

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[edqglah] (score 58, diepte 0) You can tell that the right and/or Russia is pretty frightened by Alexandria Ocasio-Cortez by the amount of fake news that is being passed around about her already.  I just saw a story where she apparently tweeted something about treating America like we've been treating Palestine, but it turns out that the tweet was from an account trying to look like her official one.   A local newspaper tweeted about the story being a hoax, and predictably, Trump supporters filled the comments section talking about how it was true or that they didn't care because she really does hate America.

Edit: My mistake.  The fake tweet was targeting Rashida Tlaib.
[edqcge8] (score 52, diepte 0) ZOMG  - people are *bathing*  in the *nude*  now!!!???
[edqsh8l] (score 47, diepte 1) They criticized Michelle Obama, who didn't even hold office, for wearing a sleeveless dress.
[edqvnwp] (score 40, diepte 3) Yeah, there is nothing wrong with Melania being photographed nude as a model on it's own merits.  There *is* a problem with people who previously lost their minds about Michelle Obama's sleeveless dress suddenly being okay with a far more... revealing... look at FLOUTS.  

Oh and also Melania may have been working illegally at the time, and boy howdy does that look bad vis-a-vis 45's distaste for illegal immigration and his concern about the loss of American jobs to said immigrants.  

So Melania's story is one of America, she came looking for a better life, maybe skirted some laws about her ability to work in the US, and ended up taking a job that American's didn't want anymore (Wife to our esteemed POTUS).  

Also something something "chain migration" something.  Another case of, "rules for thee but not for me."
[edqqysz] (score 35, diepte 0) Would an image of someone in the bath without any nudity whatsoever even rate as shocking in this post-Trump world, even with a woman?
[edqorzd] (score 26, diepte 1) I doubt Russia is afraid of AOC.  It's probably just their M.O. of sowing discord wherever they can via social media.
[edqnli9] (score 20, diepte 1) Yeah, it's becoming a trend. Any rising star of the democratic party finds themselves in the crosshairs of the rabid right. 

Not saying that all republicans are that way, but Fox and Breitbart are tenacious about it. They have found a genius way to make money and spread their message while just taking unfounded non-stop pot shots at their political opponents.
[edqti8i] (score 20, diepte 1) I would find an image of a clothed politician in a water-filled bath to be much more worrying.
[edquhya] (score 18, diepte 1) She keeps making the right kind of people mad, so she must be doing something right.
[edqty78] (score 17, diepte 2) Well yeah, but that was before the "tasteful nudes" of Melania (which I am not disagreeing with, I don't care, but they surely would have 3 years ago).
[edr1fbj] (score 17, diepte 0) Met up with an internet famous friend, she casually mentions "Oh, uh, by the way, you're on wikifeet." My first response was "How on earth did you identify my feet?"  "Um, remember that time we recorded your dog being funny? I edited it so you wouldn't appear, but your feet still show up and apparently my fans thought they were mine." 

&#x200B;

&#x200B;
[edqkphg] (score 15, diepte 1) The nevernudes are multiplying.  It's not just dozens of them anymore.
[edrihye] (score 14, diepte 0) Wait, so there wasn't like, any actual nudity visible in the photo, beyond the legs of this woman who isn't Ocasio-Cortez?

I assumed it was like her face photoshopped onto a fully naked woman.

How bizarre.
[edres5g] (score 12, diepte 4) It doesn't count if the immigrant is white.
[edrcea6] (score 12, diepte 1) A photo was posted on reddit of a woman holding a vape pen and showing her feet in the bath. It was claimed these were the feet and vape pen of Alexandria Ocasio-Cortez.

Over on wikifeet they have archives of many people's feet, including Ms Ocasio-Cortez. It was noted that the pictured feet had a condition called brachydactyly - basically short finger and toe bones - whereas confirmed feet photos of Cortez show she doesn't. Thus the feet and vape pen aren't hers.

Don't think Reddit had much to do with the debunking, other than giving the original image some publicity.
[edrio1t] (score 12, diepte 1) I think you misread this article somehow
[edrprwy] (score 12, diepte 1) Right-wingers were freaking out about a video of her *dancing in high school.* It's like they need a woman to hate, and they don't really care who or why.
[edqjqwc] (score 11, diepte 0) > And what’s the verdict? If you must know, the wikiFeet community has rated her feet 3.25 stars out of five, which means she has “OK feet”.

I laughed.
[edrmbdq] (score 11, diepte 4) No may have been, Melania Trump unquestionably worked illegally on a tourist visa. It's worth noting that her husband set up a new task force to go over the paperwork of naturalized citizens with a fine tooth comb looking for the slightest error and then denaturalizing them, stripping them of their US citizenship, and deporting them. Yes, really. [https://www.vox.com/2018/7/18/17561538/denaturalization-citizenship-task-force-janus](https://www.vox.com/2018/7/18/17561538/denaturalization-citizenship-task-force-janus)

&#x200B;

Under Donald's guidelines, Melania shouldn't be a US citizen.

&#x200B;

Oh, and for extra bonus evil points, she brought her parents to the USA after becoming a citizen herself in a perfect example of family migration, which her husband demonizes with the term "chain migration" and is trying to ban.
[edr4cv0] (score 10, diepte 0) That is the most annoyingly-written article I've come across in a very long time. Would anyone be kind enough to summarize it for me in a way that doesn't sound like my friend's hyper 10-year-old telling a story?
[edqrmud] (score 7, diepte 1) Depends if the person in the photo has an R or a D next to their name.
[edr2nn0] (score 7, diepte 1) You're gonna send some people on an interesting search to find out which ones the fake feet are.
[edriold] (score 7, diepte 1) Username checks out
[edrin7k] (score 6, diepte 1) The kind of person who hates Ocasio-Cortez is willing to resort to really fucking cheap methods in an attempt to make her look bad. 

I don't really know how pretending someone else's feet were her feet was meant to do that (when I first heard about this, I assumed it was a fully naked woman with her face photoshopped on, but apparently not? It's just some feet and a bit of leg?), but that was the idea.

Weird, innit.
[edrpb98] (score 5, diepte 1) > is pretty frightened by Alexandria Ocasio-Cortez

It could be that. It could also be that she is popular and therefore is the best person to attack to create a diversion or rile up the base. Young, brown and a woman? You're pushing a lot of buttons that get Republicans rabid.
[edrb1q6] (score 5, diepte 2) With all the far right vaping neck beards out there? That would be the height of hypocrisy. So, plausible I guess.
[edrpdnl] (score 4, diepte 2) It's still only dozens, but it's a couple more dozen.
[edqzw1w] (score 4, diepte 1) No, someone with D next to their name is bathing in the nude.
[edr5v4f] (score 4, diepte 1) I'm guessing it's the vape pen?
[edr2rcp] (score 4, diepte 1) Oh, get off your high horse.
[edrh58d] (score 4, diepte 2) Thank you! TIL that there's a website out there that keeps records of specific people's feet (I guess I should have suspected that) and that my stubby toes might be a result of brachydactyly, not because I'm part Hobbit as some of my friends like to tease me.
[edryk4b] (score 3, diepte 1) Trying to suggest she was vaping weed in the tub and posting it to IG a couple years ago.
[eds768b] (score 3, diepte 0) This is almost as bad as the photoshopped pictures of Joe Biden going around to make it look like he was groping his daughter in law. 

When you have to stoop to lying to prove a point, it just proves you don’t have a legitimate one.
[edsyssh] (score 2, diepte 2) I think a young, brown, woman, socialist that is as popular as she is is what is so frightening to the conservative base.
[edtg0l5] (score 1, diepte 3) There are now baker's dozens of us now!
[edrn8hz] (score 1, diepte 1) I think that tweet thing  was Rashida Tlaib, not AOC.
[edsytsv] (score 1, diepte 2) Oh shit, you're totally right.
[kx8o9cg] (score 1, diepte 2) Moochelle didn’t have ovaries either.
[edsvxx6] (score 1, diepte 1) I am being reminded of an old Star Trek episode where it was shocking that there was a fully dressed person in a shower!
[edvd4ua] (score 1, diepte 1) Wait I don't get it; everyone's talking about how there's no nudity, but I somewhat clearly see the woman (who is not Ocasio-Cortez) in the reflection of the faucet. Including her Bristol cities.
[edryq6o] (score 1, diepte 3) Don't worry, brachydactyly is just the scientific word for being part Hobbit.
[edrj2t1] (score 1, diepte 2) I did a reverse image search and came up with the original: https://i.4pcdn.org/pol/1542941441311.jpg

I don't see this as possible to mistake.
[edrbttw] (score 1, diepte 0) This article is awful. The formatting is awful. There is next to no actual information except for a link to a vice editorial. 

I generally support AOC too but why is this in r/skeptic?
[edry8p2] (score 0, diepte 1) the standards are lower here if its against a certain political group.
[eds2hi0] (score -1, diepte 2) I agree; they probably did.  Or they didn't read the article at all.

In fairness, the article reads remarkably like it was written by an asshole.
[edr715z] (score -3, diepte 0) In the larger picture (and even here, somewhat) the hands and feet clearly belong to an obese woman, whereas Sandy is svelte.

I refuse to believe this is a thing.

EDIT: full pic at https://i.4pcdn.org/pol/1542941441311.jpg
[edr1r66] (score -11, diepte 0) I'm not sure which of these is more pathetic:    

1.  someone faked a photo of a person's feet    
2.  someone took the time to debunk the faked photo    
3.  someone wrote an article about the debunking of fake feet photo   
4.  someone made a reddit post about an article about debunked fake feet photo   
5.  random internet jackholes responded to reddit thread about debunked fake feet photo

the fact that I'm a member of group #5 does not need to be brought to my attention.
[edrd5xe] (score -16, diepte 0) I love how incredulously gullible this sub is for anything anti-right.

=== THREAD mxpzik ===
SUBREDDIT: r/skeptic
DATUM: 2021-04-24  SCORE: 37  REACTIES: 46
TITEL: MIT researchers say you're no safer from Covid indoors at 6 feet or 60 feet in new study
POST (source_id=post):
(geen tekst)

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[gvsnmkm] (score 13, diepte 2) >Why am I being downvoted? I don't care about the karma, I'm genuinely curious about what's wrong with my understanding of the aforementioned study. 

1.  One negative vote isn't some conspiracy of downvotes

2.  You didn't really add anything substantive.
[gvrx27p] (score 12, diepte 0) > These models are all based on the premise that the space of interest is well mixed; thus, the pathogen is distributed uniformly throughout. In such well-mixed spaces, one is no safer from airborne pathogens at 60 ft than 6 ft. 

Well duh. If you assume that there is an equal distribution of viral particles throughout the environment, then you have an equal chance of infection no matter where you stand.
[gvr8lu0] (score 10, diepte 2) Sure: 

https://www.msn.com/en-us/health/medical/scientists-suggest-covid-19-may-be-airborne-in-new-open-letter/ar-BB16pl33
[gvsr84m] (score 9, diepte 0) I’m quite skeptical at least of the accuracy of the above media reporting on the study. As other have addressed, the “60 ft 6 ft” quote is an assumption, not a conclusion. This is assumed only indoors when wearing masks. What the study actually shows is that under the assumptions given above, we can calculate the Cumulative Exposure Time (CET) as a guideline for how many individuals we ought to allow in a space instead of using arbitrary occupancy restrictions.
[gvqo212] (score 8, diepte 0) Last July a group of scientists sent an open letter to the WHO decrying their claim that COVID was not normally transmitted via aerosol.

I remember the choir superspreader event and thinking there's no way one infected individual sprayed enough saliva droplets in the faces of the other singers to infect dozens in just one evening. 

I can't believe it's taken a year for the notion of aerosol spread to finally gain some traction.
[gvrc2x8] (score 8, diepte 5) There is a review of this letter and it has some pretty serious criticisms:

https://www.publichealthontario.ca/-/media/documents/ncov/research/2020/07/research-morawska-clininfectdis-its-time-to-address-airborne-transmission.pdf
[gvrgnf3] (score 8, diepte 7) > But how hard is it to believe that people can generate infectious mucosal and saliva droplets 10 μm in diameter, but not 2.5 μm in diameter?

My belief requires evidence, not credulity.

If this author is Zdenek Bazant, then I know him and his work. He was the first to describe a peer reviewed collapse mechanism on 9/11 from a structural engineering perspective. I read his papers many times then. I recalI him as being highly arrogant and dismissive of critique. I don't remember him as a professor of chemical engineering, but memory is unreliable and perhaps I am mistaken. It's been more than 15 years, I think. Here, again,  he speaks of 'fear mongering'. This is highly inappropriate with more than half a million dead in the United States alone. 

If that is indeed him (edit: nope, not him, much younger, perhaps related?) , then he is talking way, way out of his known field of expertise and that is always a huge red flag. His paper states he does not even consider non-aerosol transmission,  so fomites and 'regular'  respiratory droplets are ostensibly ignored.

He cites several (super)spreader events which appear to defy conventional wisdom regarding coronavirus transmission. Ignoring the fact that health organisations have furthered a hybrid model for a long while now, this tactic is a well familiar one from lockdown skeptics. The problem then becomes one of gigo: the assumptions plugged into his mathematical model. If these assumptions are in any way unreliable, the entire paper becomes useless. In other words: the empiricaility of his paper is undermined by premises derived from several cherry picked spreader events for which many basic facts are uncertain. 

For example: one thing that always comes up is where travelers were seated, completely ignoring how they may have interacted before the trip while waiting, queuing or dining. Or visiting the toilet. Or switching seats. Or walking up and down an aisle.  Or touching things touched by a spreader.

If you want to claim a model as a source of truth, its underpinning assumptions must be rigorously scrutinised. His model could be of unparalleled mathematical beauty, yet catastrophically wrong. 

So yes, I have plenty of doubts.
[gvtyhh7] (score 7, diepte 6) They made the leap from "there are this many particles in a given volume" to "social distancing guidelines are not based in science". I wouldn't have taken issue with it had they not done interviews saying things that directly contradict the WHO and CDC guidelines on the basis of a single comp phys study.

I only have a problem with a couple of comp scientists making global pandemic policy judgments and communicating them directly to the public. It is irresponsible and ignorant. COVID19 isn't just a fluid dynamics problem.

Misinformation is rampant and the researcher's claims are [already being used](https://michaelsavage.com/mit-researchers-say-youre-no-safer-from-covid-indoors-at-6-feet-or-60-feet-in-new-study-challenging-social-distancing-policies/) as fuel (just look at that bolding job).
[gvr8819] (score 6, diepte 1) > Last July a group of scientists sent an open letter to the WHO decrying their claim that COVID was not normally transmitted via aerosol.

Do you have a source for this?
[gvu546t] (score 6, diepte 2) > You don't have to understand the math...

If you did you would have noticed that none of those equations you quoted have any coordinates nor are they in vector notation. You would also notice that they are integrating with respect to droplet radius (Eq. 2), not space or time as would be the case in an inhomogeneous room.

A well-mixed room **is** the assumption of an equal distribution of particles. That's what it means.

In a separate section toward the end, the researchers go on to expand the well-mixed room.

> The model developed herein describes the risk of small respiratory drops (r<rc) in the case where the entirety of the room is well mixed. There are undoubtedly circumstances where there are substantial spatial and temporal variations of the pathogen concentration from the mean (7, 42).

In this section, you will notice that the equations are spatially dependent (although rudimentary). That is the opposite of a well-mixed room.

For more information on the well-mixed room assumption, see [Appendix 1A](https://www.pnas.org/content/pnas/suppl/2021/04/13/2018995118.DCSupplemental/pnas.2018995118.sapp.pdf).

However, the paper doesn't actually use the expanded model for their recommendations so the point is moot.

> Finally, we stress that our guideline is based on the average concentration of aerosols within the room.
  
  

> maybe just.... maybe you don't understand what's going on... Just at the very least try to understand the main point of a study before dismissing it with "Well duh".

I understand the impetus to attack someone on Reddit who appears to be making a snap judgment. Most of the time, that is the appropriate response.

In this instance, however, I believe my original statement was entirely justified: The researchers are using the well-mixed room assumption which guarantees equal infection between 6ft and 60ft. Although my "Duh" exclamation was more directed toward the news article than the researchers, so I should have made that clear.

Furthermore, the well-mixed room assumption was not "the main point of a study". It was just that: an assumption. The main point of the article was:

> Above all, our study makes clear the inadequacy of the Six-Foot Rule in mitigating indoor airborne disease transmission, and offers a rational, physically informed alternative for managing life in the time of COVID-19.

About which I said nothing. I stated a fact about the consequences of an assumption and tried to frame the ridiculousness of a news article using it as a headline. That is not the same as questioning a single assumption or the conclusion of a study. There are other problems with the study, but I'm not going to discuss them further here.

If it helps allay your suspicions, my BS is in physics. It's certainly not as prestigious as those MIT professors, but I definitely do understand "what's going on". At least enough to make the claim that I did.
[gvspd69] (score 5, diepte 0) Until someone repeats this I’m going to put it under the category of not understanding the difference of being exposed to enough virus to infect versus one virus particle is in the same room and I can’t guarantee it won’t come near me sometime in the next ten years.

Also helps if either one of them has ever had any applicable training in any related field to the subject at hand.
[gvrltzq] (score 4, diepte 9) I was mistaken, it's another Bazant. But if the 'Z' in his middle name is any indication, as well as the chosen field, maybe they're related,  who knows. 

Other than that, I don't think anybody at this point denies that airborne transmission can occur. This is the 'hybrid' model I referenced previously. The point of contention is whether or not aerosols are the *main* transmission route. Given medical consensus on the matter, I don't think so. It could change, though. The paper in the Lancet again does the same thing Bazant is doing: it takes well-known superspreader events and then takes *reported circumstances* as empirically absolute. 

The epidemiology of coronavirus is highly complex and varied:

https://www.thelancet.com/journals/lanwpc/article/PIIS2666-6065(20)30052-3/fulltext

And that is without elaborating on the effect of e.g. humidity..

If the premise is to be able to say: your health policies are without any scientific merit,  therefore we should ignore them completely, then that illustrates the risk.
[gvs3tr6] (score 4, diepte 13) > You said "main"

I know what I said.

>  And I'm saying that it doesn't matter if aerosol is the main route.

I don't care what you say, I care what your source which you haven't read,  says. They draw the line there even if you don't. 

> If aerosol transmission is significant, then that would explain a lot of the apparent failures of lockdowns, masks, social distancing, and other NPIs based on droplet transmission without blaming non-compliance among the citizenry.

> It would also, I suppose irritate the fuck out of me considering that implementing all the thus far recommended NPIs at my business has cost me, Jesus, maybe 100k or more? 

Our business implemented more than required and the cost never even comes close to this. So maybe don't make things up?

> Who cares?

You and your overly fragile budget do.

If you're right, and provided your estimation of cost is remotely credible, your cost has just increased 50—fold.

After all that screeching just now, it's abundantly clear you *care*.
[gvstcq5] (score 4, diepte 15) > Maybe you should imagine a world beyond your understanding. You know, a world in which a business owner has to reduce the number of workers on the floor to ensure you can provide the 6+ foot physical distancing as required by the local health authorities. 

That is *exactly* what we did.

What is wrong with you? Do you think you're special?
[gvrriw5] (score 4, diepte 7) It doesn't matter how hard or easy it is to believe something. What matters is whether the evidence supports the belief or not. The problem with using cherry picked anectodal events is that there are no controls for any other variables, so you can't really rely on hypothesized causation relationships. Plausibility doesn't allow you to accept something as true, it just allows you to not reject it as implausible.
[gvrv9ji] (score 4, diepte 8) > It doesn't matter how hard or easy it is to believe something.  What matters is whether the evidence supports the belief or not.

Well, sort of.  You might be interested in thinking about Bayes' theorem here.

The strength of priors definitely influences likelihood, and those priors themselves may rest on a body of strong evidence.  

One may have a very good reason to expect airborne transmission as a more substantial route of transmission than the average health authority suggests.  And that will correspondingly increase the confidence in airborne transmission *actually being a substantial route of transmission* as incremental evidence suggests it to be so.
[gvsndh0] (score 4, diepte 2) You are missing the forest for the trees.

These people are not qualified to make the claim in the first place.  Regardless of how impressive their credentials.
[gvtsita] (score 4, diepte 4) This is not a fluid dynamics problem.

It is the epidemiological equivalent of the joke "Assume a spherical human".
[gvre8v8] (score 3, diepte 6) Sure. There's bound to be people criticizing the notion--especially when it negates much of the NPIs those same people were advocating. 

But how hard is it to believe that people can generate infectious mucosal and saliva droplets 10 μm in diameter, but not 2.5 μm in diameter?

How hard is it to believe that in dry air a 10 μm infectious droplet might not desiccate down to 2.5 μm or less before sedimenting out? 

Whether something is droplet or aerosol is really just where it sits on a size spectrum, and I don't even think there's a universally accepted delineation between the two. 

People were supposedly getting infected without leaving their cabins on the Diamond Princess, and all those superspreader events where dozens of people got infected by a single person in a short period of time made it hard for me to imagine that it was all just droplet transmission.
[gvriov3] (score 3, diepte 8) Ha. If that is indeed the same Bazant of 9/11 fame (or infamy depending on how preposterous you think the "crush-down, crush-up" hypothesis of collapse is), then I agree with you about him, although undoubtedly for different reasons.

But in any case, the reason the aerosol transmission idea is currently gaining traction has nothing to do with him, and everything to do with this paper from the Lancet:

*Ten scientific reasons in support of airborne transmission of SARS-CoV-2* (link: https://www.thelancet.com/journals/lancet/article/PIIS0140-6736(21)00869-2/fulltext)
[gvsvq6a] (score 3, diepte 17) > Why in the world would you think I was making up a $100k loss?

That's not what you said. You specifically said not just any loss, but a loss incurred specifically by implementing coronavirus measures.

What did we spend? 10k? 20k? At most. 

Guess what the cost would be if the principal route of transmission were aerosol?  Might as well close up shop. Or everybody dresses up like they're in the movie Outbreak.
[gvr9x3y] (score 2, diepte 3) Thanks.
[gvrnqqz] (score 2, diepte 11) > If an infectious virus spreads predominantly through large respiratory droplets that fall quickly, the key control measures are reducing direct contact, cleaning surfaces, physical barriers, physical distancing, use of masks within droplet distance, respiratory hygiene, and wearing high-grade protection only for so-called aerosol-generating health-care procedures. Such policies need not distinguish between indoors and outdoors, since a gravity-driven mechanism for transmission would be similar for both settings. But if an infectious virus is ***mainly*** airborne, an individual could potentially be infected when they inhale aerosols produced when an infected person exhales, speaks, shouts, sings, sneezes, or coughs. Reducing airborne transmission of virus requires measures to avoid inhalation of infectious aerosols, including ventilation, air filtration, reducing crowding and time spent indoors, use of masks whenever indoors, attention to mask quality and fit, and higher-grade protection for health-care staff and front-line workers.2

Did you read your own link or not?  It uses several other ways of phrasing ('primarily', 'dominance' ) this very position.

Do you support the stricter measures suggested in this paper?
[gvtl1nf] (score 2, diepte 9) Good point. I just get a little nervous when anyone says "is it so hard to believe" about anything scientific, if it's not connected to a conclusion about rigorous evidence. Not saying this is a direct comparison in this exact case, but it's kinda like the difference between saying "is it so hard to believe that the earth is round" as a response to thousands of years of experiments vs "is it so hard to believe that the earth is flat" as a response to looking toward the horizon. (An Extreme example) But obviously you are correct here.
[gvtnhwp] (score 2, diepte 10) Yeah I'm with you on that.  There are definitely certain phrases that raise my skeptical hackles.
[gvsppbk] (score 2, diepte 3) Who wild be qualified to make mathematical models except for mathematicians?
[gvuswzv] (score 2, diepte 5) Not exactly. I think the mixed-room assumption is quite valid under the (extreme) circumstances of the article. It is just silly for the news article to focus on the result of an assumption rather than the actual research results. Namely, that social distancing guidelines should be amended for indoor spaces to include an occupancy-over-time limit, not just a spatial one. 

The researchers seem to be advocating replacing  
"Your restaurant, with 500 square feet, can support 10 people."  
with  
"Your restaurant, with 3 air exchanges per hour, can support 10 people per hour."
[gvuuht5] (score 2, diepte 6) No it isn't a good assumption.

Infection requires a higher level of exposure and that will always be higher near a source.
[gvv2y3x] (score 2, diepte 7) I agree with your statement about infection exposure and I imagine the researchers would as well, but the article isn't evaluating near-source exposure.

They are specifically ignoring that type of exposure because they assume mask-wearing and social distancing adherence. That's why I added the *extreme circumstances* caveat.

> We have focused here primarily on airborne transmission, for which infection arises through inhalation of a critical quantity of airborne pathogen, and neglected the roles of both contact and large-drop transmission (6).  

> Adherence to the Six-Foot Rule would limit large-drop transmission, and adherence to our guideline, Eq. 5, would limit long-range airborne transmission.  

> We emphasize that our guideline was developed specifically with a view to mitigating the risk of long-range airborne transmission.  

> Finally, we reiterate that the wearing of masks largely eliminates the risk of respiratory jets, and so makes the well-mixed room approximation considered here all the more relevant.  


The researchers fully acknowledge the necessity of masks and 6ft distancing. Although their statements to the public were less than clear on that fact. I have no idea whether that's the fault of the researchers or the reporters.

Furthermore, a lot of responses to the research, OPs article included, portray the results as "challenging" social distance measures. But that implies that social distancing doesn't work (and that's how anti-maskers are taking it). That doesn't seem to be what the researchers are saying at all. If anything, this methodology suggests making recommendations more restrictive.

> Above all, our study makes clear the **inadequacy** of the Six-Foot Rule in mitigating indoor airborne disease transmission, and offers a rational, physically informed alternative for managing life in the time of COVID-19. [bold: me]

[Figure 3](https://www.pnas.org/content/pnas/118/17/e2018995118/F3.large.jpg) is great.
[gvvnw3p] (score 2, diepte 8) Basically the CDC guidelines for the last 6 months
(16 reacties met lagere score weggelaten)

=== THREAD 1o6v7up ===
SUBREDDIT: r/CampingandHiking
DATUM: 2025-10-14  SCORE: 12  REACTIES: 39
TITEL: I hate dealing with plantar fasciitis because everyone gives contradictory advice
POST (source_id=post):
Like if you ask people how they deal with plantar fasciitis, they give wildly different responses. Some swear by going barefoot while tours need as much shoe cushioning as possible. Calf stretches and raises work for some while it doesn’t for others. Some say it should only last a few months while others say it can last for years and never heal fully. Others promote pseudoscience. It’s so hard to treat this when so many people disagree on the symptoms. All sorts of feet pain get lumped under plantar fasciitis. It feels like modern medicine doesn’t fully understand plantar fasciitis

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[njja0gc] (score 26, diepte 0) Go see a physiotherapist and take their advice as they are a professional.

I got a regime for my feet that completely solved all of my cramping and pain issues.

Still do the excercises regularly, that do include calf stretches (not raises tho) and most importantly a squash ball self massage.

Good luck with your issues.
[njjb5qg] (score 17, diepte 0) Most of the apparent contradiction comes from the fact that 2 things need to be balanced in a way that is unique to each person: avoiding reinjury and building upresilience to future injuries. For example: going barefoot will strengthen the feet and help reduce the risk of future flareups, but if the tissues are already acutely injured and shortened it can worsen the injury in a self reinforcing manner. Whereas orthotics can take away the tissue stressors that cause injury, but also allow the tissues to shorten and weaken, allowing for reinjury if the foot experiences a large increase in stress in the future. In other words, the solution to this condition might be thought as something like "all of the above"

It's very possible to recover from this, but it requires persistence, diligence, curiousity, experimentation, etc. For many people there won't be a single plug and play answer without any follow up, but that doesn't mean improvement isn't possible.
[njjayid] (score 10, diepte 1) I went to a physiotherapist, did their exercises, and took their advice. After a week of this my foot abruptly became so overwhelmingly, painfully swollen that I could not sleep. I went to an urgent care center, where the doctor prescribed anti-inflammatories and told me to get insoles. This worked almost immediately.

Alas, this only reinforces OP's complaint.
[njjfazj] (score 5, diepte 2) So now you might be able to tell one what the other advised, and that may help them give you more tailored advice. 

Theres a thing in medicine called “pertinent negatives”. It helps to narrow down what something is by figuring out what it isnt.
[njjfeql] (score 5, diepte 0) At first glance I read this as “palantir fascists” - which means I definitely need to go for a hike and touch some grass. 

Also - sorry about the foot problems.
[njjawpk] (score 4, diepte 1 OP) I already fired two different podiatrists and two physical therapists for not helping
[njjj5aw] (score 4, diepte 0) As someone who has dealt with this, who has had people ask me about how to deal with it, and who is going back to school to be a physical therapist, I blame a couple of things.

One, no they don't entirely understand it. Two, it definitely appears to be pain in the same location with multiple possible causes and what helps address one cause does not help address a different cause. Three, the patients and nuance to stick with something long enough for it to work while also being willing to tweak and change things for systematic reasons requires a patience that too few people (health care providers and patients) display.

I'm sorry it's been a problem. There are clinical practice guidelines for physical therapists on the matter, but even those can only help so much.
[njjetpm] (score 3, diepte 2) I mean it should be based on your precise situation.

I'd follow their advice to the letter and see if it helps.

They have helped me through many muscular -skeltal issues over the years.
[njjj7mz] (score 3, diepte 0) I received more advice for plantar fasciitis than any other problem I’ve had in my 65 years. It was incredibly frustrating and irritating. Nothing worked. I had it for about a year until I went on a 2 week trip where I was totally out of my regular exercise and daily routine. I spent much less time on my feet, more sitting. And that cured it. Maybe it just had run its course. But that’s my story. I feel your pain and I hope you find relief soon
[njjajb4] (score 2, diepte 1 OP) My physio said the opposite. Do cal raises and not stretches
[njjilmi] (score 2, diepte 4) I'm sorry to hear that you are dealing with this issue. Sounds like a really tough situation.

Wish I had more advice to give but my issues were pretty much all resolved with physio and rmt massages.
[njjexr1] (score 2, diepte 1 OP) It’s just so frustrating though that you see so many people promote pseudoscience too when it comes to plantar fasciitis
[njjglo1] (score 2, diepte 1) This is the best reply.
[njjf0o3] (score 2, diepte 1 OP) Already tried that sadly. Doesn’t help
[njjf5e0] (score 2, diepte 1 OP) I saw podiatry for five years now
[njjf7gx] (score 2, diepte 0) I hate dealing with it mostly because it’s painful.
[njjf8xb] (score 2, diepte 0) At the advice of a podiatrist who essentially said “trust me bro,” I got some cheap insoles from amazon that actually worked amazingly well. I was skeptical, but it’s the thing that finally worked for me. The brand is “Brison” running insoles. I am not in any way associated with them, just passing along something to try.
[njjgd1d] (score 2, diepte 0) I had it for a decade. The fix was wearing Birkenstocks in the house and never being barefoot. That simple change started alleviating the pain within a few weeks and within 3 months it was gone completely. I’ve been without pain for about 4 years now.
[njjkcaa] (score 2, diepte 0) It's different for different people.  Mine was cured by hiking a steep downhill grade on rocks.  The repeated bashing of my arch by the rocks seems to have scrubbed the damaged tissue away.  No more pain!
[njjf3k3] (score 1, diepte 3 OP) I did follow their advice for two years, and I got sick and tired of wasting money on things that don’t work
[njja6oy] (score 1, diepte 0) plantar fasciitis is tendinitis of the plantar fascia. so start there. and also a doctor or physicial therapist is gonna be your best bet in terms of advice
[njjnzu2] (score 1, diepte 2) You may want to consult an orthopedist that specializes in foot/ankle injuries. My podiatrist recently referred me to one, as he does a different surgery for it than she does.
[njjje17] (score 1, diepte 1) That's probably true for most musculoskeletal injuries. But professionals simply disagree as to whether PF involves tissue damage at all. It...probably doesn't involve tissue "shortening," and no muscles are DIRECTLY involved. Your answer sounds common sense, but it's really just conjecture. The truth is we don't know.
[njjqx9w] (score 1, diepte 2) I was actually trying to be really careful to use the word "tissues" rather than muscles for that reason
[njjcfue] (score 1, diepte 0) Tennis ball. Thank me later.
[njjcy7y] (score 1, diepte 0) Learn to tape it (use Leukotape P), the tape offloads the fascia and gives it a chance to heal.

I fixed my wife's and then mine. 

Everything else is important too - right shoes, stretch, strengthen, ice.
[njjkz6x] (score 1, diepte 1) That’s what worked for me.
[njjfb9a] (score 1, diepte 2) Do you think it’s working or is it time for a physical therapist who will look at your movement patterns and more than just feet
[njjftt3] (score 1, diepte 0) my doctor recommended voltaren gel (diflonenc) , before it was available over the counter. it worked really well for me and cleared mine up within a few weeks. maybe worth a try
[njjfu2h] (score 1, diepte 0) Cymbalta was life changing for me. It was a pleasantly unexpected and miraculous side effect of needing an adjustment for depressive disorder.
[njjgrmd] (score 1, diepte 0) I got a steroid shot in my left foot and it was 90% better almost instantly, I noticed while I was while I was walking to my truck.  Few years later I got another in my right foot that took a few days to get better but they now are both pain free still after a few years.
[njjh8g6] (score 1, diepte 0) Plantar release for me next Monday, been dealing with it for years. Hoping a not high percentage procedure pays off.
[njjjuo7] (score 1, diepte 1 OP) I already spent months just sitting in a chair, and it didn’t go away for me
[njjnebf] (score 1, diepte 1) THIS.   I suffered in my late 40s from plantar fasciitis, did all the random recommended therapies, and much like my elbow tendinitis, it did just kind of disappear randomly.  Blessed now at age 55 to have basically forgotten my experience with plantar fasciitis.
[njjkbov] (score 1, diepte 0) After stretches, massage balls, and splints didn’t work, i went to a podiatrist. He gave me a cortisone shot in my foot (very painful but very effective), and recommended orthotics and more exercises. That was in July’25 and still doing reasonably well, only minor pain after hiking or on my feet all day. Little to no pain when I get out of bed now. I expect the cortisone shot will eventually wear off and I will need another shot, but for now, Im feeling much better.
[njjmv2i] (score 1, diepte 0) I found yoga, in particular downward dog really helped.  I wore a boot every night for two years and once I started doing yoga I only have to wear the boot occasionally when my running shoes are wearing down.
[njjntge] (score 1, diepte 0) Every human body is different and everyone moves differently on their feet, wears different shoes, has different activity levels, had different length and tightness of calf and hamstring muscles, different laxity in tendons and joints, different weights, different motor skills, and a different history of how it developed. This one in particular is going to depend on multitude of interacting and unique patterns.

What you need to do to sort out the helpful from the unhelpful is start to understand *your* unique factors and the see who has similarities to you. Don't take advice on blonde hair if you're a brunette!
[njjdyy8] (score 0, diepte 0) Stop asking people advice then? Get a professional opinion and try that for the recommended amount of time (months?) then go from there
[njjihrl] (score 0, diepte 0) This guy again???

