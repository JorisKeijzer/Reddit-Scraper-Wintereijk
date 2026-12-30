# Label-batch batch_0390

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
Schrijf het resultaat naar `batch_0390.labels.json` in dezelfde map, als JSON-lijst:
`[{"post_id": "...", "label": {...ThreadLabel...}}, ...]`, één item per thread
(6 threads: g6dgj2, 1gaq49r, 1nz7p3a, 1xztnqy, lxxg97, 11n2q96).
Importeer daarna met: `python -m vocscraper import-labels`

=== THREAD g6dgj2 ===
SUBREDDIT: r/AdvancedRunning
DATUM: 2020-04-23  SCORE: 0  REACTIES: 32
TITEL: Best shows for fat feet?
POST (source_id=post):
So I have been running about 20-30 miles per week pretty casually for the last month or so. I am really trying to pick up my MPW to about 40. I am having issues with the shoes I currently wear. (Nike Pegasus). 
I feel having a better pair of shoes would really be beneficial. I have wide/flat feet. I would normally go to my local running shop but they are closed for the time being. Any recommendations on shoes that are good for flat feet would be much appreciated.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[fo8vlug] (score 18, diepte 0) Nike can be too narrow for a lot of people
[fo925x1] (score 6, diepte 0) I find ASICS and new balance to be best for wider feet!
[fo8yq4a] (score 5, diepte 0) Altras tend to be really roomy in the forefoot, but you may need to slowly transition to them, as they have a zero drop.
[fo94eey] (score 5, diepte 0) Altra or Hoka One One.
[fo8vfg8] (score 3, diepte 0) Are your feet hurting or feeling tight in the middle of the night or morning? What are your shoe issues?
[fo94x3k] (score 3, diepte 1 OP) I have a pair of new balance that are non running and they fit like a glove! I’ll
Have to check it out.
[fo9s5vb] (score 3, diepte 1) ASICS are on the narrow side normally.
[fo952mu] (score 2, diepte 1 OP) Hmm that would be a transition. Maybe a couple a days a week until I get used to the feeling?
[fo98uqo] (score 2, diepte 2) That should work. You will definitely feel it at first in your shins and calves, but I know some really fast runners who swear by them. Supposedly the zero drop helps prevent injury, too.
[fo9s2y4] (score 2, diepte 0) Saucony, New Balance or Mizuno are generally considered the widest brand's.

Or the brands above and Brooks, Hoka etc do wide fit options. 

If you want to stick with Nike the Infinity React is significantly wider than their normal last.
[fo94tho] (score 1, diepte 1 OP) Definitely in the morning. I feel like they just don’t fit right. They aren’t wide enough tho the length it about perfect. I have very awkward feet!
[fo9uo9t] (score 1, diepte 2) Your local store probably won't carry them, but some models do come in wide versions if you want to try.  But might not be enough as they are fairly narrow to start with.
[fo9iqkz] (score 1, diepte 2) If you’re looking for a daily trainer, try the 1080v10 in a wide sizing. It’s the first pair of shoes that I’ve purchased in wide and it’s changed my life. Only buying wide from here on out...looks like I’ll have to cut Nike out of my life. Been doing most of my miles in the Hoka Clifton 6 and NB anyway.
[fofufm5] (score 1, diepte 1) Agreed.  My feet are wide and flat, and Asics Gel Nimbus are the best fit I've found for them.
[foac8j7] (score 1, diepte 2) Not if you buy them wide. My dad runs in a pair.
[foacmoi] (score 1, diepte 3) Well if you buy wide fit you could buy almost any brand 🤷‍♂️
[foacqu0] (score 1, diepte 4) Yep. And they’d probably work for fat feet.
[fo95yo5] (score 1, diepte 0) Try brooks ghost 12. I use it for my runs. Doesn’t feel like I even have a shoe on.  I have Pegasus 35 and I feel it’s too hard and not enough cushioning
[fo98ykz] (score 1, diepte 1) Most Brooks shoes come in wides as well!
[fo9o7u0] (score 1, diepte 0) Asics are good for wide feet. I know you may think they're shoes for grandads from the 90s but this year's shoes are really good. Check out the novablast and glideride.
[fob21jx] (score 1, diepte 0) Saucony has worked really well for me. I have wide feet and really struggled with blisters on the inner side of my foot and big toes when running in Brooks and Hoka. 

After some time and many trips to the running store, I realized part of my issue was my overpronation and the stress is was putting on those “hot zones”. Saucony moderate stability shoes have been the ticket.
[focrshp] (score 1, diepte 0) As per u/yoga1992 \- do a virtual shoe fitting. It's going to be worth it. 

Opinions on shoes are like elbows - everyone has two. 

If you don't want to go down the virtual fit path, look into brands that offer wide sizes, like Asics and New Balance. They're running companies that offer up a model (or two) for virtually everyone. Buy from a place with a good return policy. Your local running store, preferably. They might offer curbside pick up.

What do you wear as your normal, every day shoes?
[focxszb] (score 1, diepte 0) I don't know much about shoes. Nike are my favorite casual wear as I like their aesthetics.

For running, I have a pair of Brooks Ghost 12 and a pair of Nike AirZoom Pegasus. I wore the Nike's one time and stuck with the Ghost 12s.
[fohyg6t] (score 1, diepte 0) You can get a lot of shoes in wide sizes. For example, if you are male the standard width is “D”, wide is “2E”, and extra-wide is “4E”. If you are female, the standard width is “B”, wide is “D”, and extra-wide is “2E”. 

You should look for shoes in wide sizes, a lot of times specialty running stores (and the internet) will have them. Try brooks, ASICS, Saucony
[fojawmz] (score 1, diepte 0) New balance
[fo9s4lq] (score 0, diepte 1) Hoka are notoriously narrow 🤦‍♂️
[foa5yxa] (score 0, diepte 2) Several wide options that might work though
[fo9b59e] (score -2, diepte 1 OP) I find myself always falling for how sleek they look and forget about functionality.
[fo9s3lc] (score -2, diepte 1) ASICS are narrow

=== THREAD 1gaq49r ===
SUBREDDIT: r/walking
DATUM: 2024-10-24  SCORE: 9  REACTIES: 32
TITEL: My feet kill.
POST (source_id=post):
It's been like this for about a month. They hurt the worst when i wake up in the morning.

Today i noticed I have wore down the traction on the soles of my sketchers! I got them in April and have walked 10-14K steps everyday.

I guess I need new shoes as walking has become a serious part of my life. 

Any affordable, comfortable and long lasting suggestions would be greatly appreciated :')

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[ltfrh54] (score 5, diepte 0) Get a decent supportive walking shoe!  I like Brooks, and the come out with new updates all the time, so you can find "last season's" colors on sale.
[ltivgjn] (score 3, diepte 0) Also wear your old shoes to the good shoe store, they can fit you into something to address supination/pronation issues. The abnormal wear on the tread is caused by your gait.
[ltirx5n] (score 2, diepte 3 OP) I'll have to look into this! You're right, I need to get serious about foot health. I didn't think walking would become such a huge part of my life. Thank you!
[ltfrjj2] (score 2, diepte 0) Have you tried upgrading the insoles? I don’t walk or stand (at work) without superfeet or powerstep; they are just as important as the shoes to me
[ltfuda0] (score 2, diepte 1 OP) Thank you for the suggestion!! I'll look into this. it's my first time really getting into walking so I appreciate the help!!
[lthrvo5] (score 2, diepte 2) If ordering online wait for Cyber Monday
[ltg32t4] (score 2, diepte 0) Try Cloudsole Insoles.  I got them from Amazon.  Pretty comfortable.  I get about 7-14k steps per day.
[ltiskf9] (score 2, diepte 1 OP) Thank you I will! 
I thought sketchers was the real deal lol. I'm still a newbie so I truly appreciate your advice!
[lthqvo8] (score 2, diepte 0) I spent £175 on a pair of Scarpa Terra GTX walking boots a couple of months ago.
2 pairs of socks and some good insoles and I can walk for 20 miles and the only pains I get is my achilles in my left leg which i broke a couple years ago, and my back for keeping poor posture.
Good boots with ankle support will make walking a breeze.
[lti4dak] (score 2, diepte 0) Hurting worse in the morning sounds like plantar fasciitis maybe. I dealt with this last year and used YouTube videos for stretching and strengthening to get back on my feet pain free.
[lti5x60] (score 2, diepte 0) Go to a very good shoe store…get something like a Brooks, new balance, etc. Pay the $$$$$ price tag. Then go to Amazon and buy a second pair for less of the same shoe. Alternate them daily. I have plantar fasciitis chronic for years, most of my pain is in the morning. I spend $250 a year on two pairs of shoes. Right now I use Brooks Ariel. If it’s one area of my wardrobe I will spend money, it is good supportive shoes. I have had so many foot problems from bad shoes and wearing good shoes way too long. Feet can change, so get refitted every year is my opinion.
[ltlwcni] (score 2, diepte 0) If you elevate the foot of your mattress just a smidge (literally, even just 1" paperbacks under the foot of your mattress) it can really help calm foot pain/inflammation. 

I do this when I travel and walk 10x more than normal and whenever my plantar fasciitis threatens to flare up and it helps SO much.
[ltfug2b] (score 1, diepte 1 OP) I'll look into it, thank you so much!!
[ltfw93k] (score 1, diepte 2) None of this matters if you don’t have good insoles. Do you have one of those specialty shoe stores by you? They do all these tests and tell you what kind of shoe and insole would be best. After that, you go online and find replacements at a discount! Foot health is so important.
[ltftdvx] (score 1, diepte 0) When Black Friday rolls around you should get some walking shoes
[ltfu7xs] (score 1, diepte 1 OP) Awesome idea!!
[ltis781] (score 1, diepte 3 OP) Will do!
[ltis9qv] (score 1, diepte 1 OP) Thank you!
[ltg6213] (score 1, diepte 0) I don’t buy expensive sneakers anymore, I invest in insoles.
[ltg9dnq] (score 1, diepte 0) You're well over 500 miles. The foam in the sole above the tread has gone caput. 

And hurt how?
[ltisf66] (score 1, diepte 1 OP) The bottom, top and sides of my feet really hurt. Especially my left foot which I suspect I has plantar fasciatis.
[ltkm2op] (score 1, diepte 2) Work on transitioning the weight from your heel to the knife edge of your foot, to the ball. That may help. That sounds a lot more involved than what I’ve experienced.
[ltgf8z7] (score 1, diepte 0) Go to Dicks sporting goods and look on the end caps where they have clearance/discontinued shoes and get some real shoes! Skechers are… casual shoes at best.  Get some asics, mizunos, brooks, Nb.
[ltjmf1y] (score 1, diepte 2) I understand and also was thinking that the sticker shock of shoes in the Brooks caliber class can be really hard to stomach which is why I suggested looking at Dicks’ endcaps, same product just discounted! But you will enjoy these shoes for a long time even if you get new ones as you should every 1-2 years of regular running or walking. When I get new ones I move the old ones to my “around the house, doing diy projects” shoes bc they are still in such great shape and supportive.

Look at your old sketcher shoes from behind at the heel, is one part of the sole more worn than the other? Thats a mild gait imbalance or foot pronation and sometimes just the shoe sole design fixes it and sometimes inserts help more strong imbalances.
[lthe8ja] (score 1, diepte 0) I got some wide fit walking boots, half price on mountain warehouse (UK) and cloud insoles off amazon. My feet never hurt anymore but my knees hate me 😆
[ltisoch] (score 1, diepte 1 OP) Awesome! Why do your knees still hurt, lol?
[ltn4f39] (score 1, diepte 2) Idk, I asked the doctor and she said to not worry and to just walk on softer surfaces... I hike a lot so it's mostly soft anyway. She's not worried because I'm "still young"  I'm 37 and recently lost 40lbs so it's probably from being overweight for a while. I just make sure to take days off if they're really bad and not push myself too far
[ltisqmu] (score 1, diepte 1 OP) Amazing!!
[lti4db7] (score 1, diepte 1) Hello /u/Aware_Box_3300, it looks like you've listed YouTube in your post. YouTube links are not allowed in posts. Please ensure you comply with the sidebar Guidelines/Gules. 

*I am a bot, and this action was performed automatically. Please [contact the moderators of this subreddit](/message/compose/?to=/r/walking) if you have any questions or concerns.*
[ltisu6c] (score 1, diepte 1 OP) Yes I suspect I have this! Definitely need to get on my stretches.
[ltit2pz] (score 1, diepte 1 OP) Amazing advice thank you SO much for the tips!
[ltktnub] (score 1, diepte 0) Brooke’s glycerine 

ToPo brand! They have saved me Morton’s neuroma flair up on my left foot. Known for roomy toe box and low toe drop. 

Find a proper athletic footwear store near you. Get the proper fit based on your needs and angst. My local running store brings a physical therapist in once a week and howdie did he save my aching knees and feet! I have severe osteoarthritis (bone on bone) in both knees.
[ltodtqg] (score 1, diepte 0) Sounds like plantar fasciitis.  Especially if your heel hurts.  I’ve suffered for three years with painful feet.  I’ve spend so much money trying to cure it, I’ve given up.  But I have learned to live with it. 
Before I get out of bed, I stretch my feet and do circles to loosen up the tightness. I put on slippers immediately.  Slippers should have some arch support.  Do not go barefoot unless you are walking on grass.  My foot pain started when I went barefoot around the house during the pandemic.  Use arch supports and get a good walking shoe.  I wear Hokas with Protalus arch supports. I walk 3 miles about 4 -5 times a week and average 10-12k steps a day. You need to get blood flow to your feet.  The best way is a vibrator.  I use a vertical vibration plate from Vibration Therapeutic .  I bought it on Amazon for $400 to use for osteoporosis, but I found it helped my feet immensely.  I use it 20 minutes set to 30 htz and low amplitude.  Don’t listen to people who tell you to use ice. Rolling my arch on ice made my feet flare up worse, I think because it limits blood flow.  
One of the best shoes for the pain is Ooncept London. I don’t wear it to walk long distances because it’s not supportive enough, but when my heel hurts, those shoes relieve the pain almost as good as medication.  They are heavily padded in the heel so I can walk around the house or at the mall without a limp.  They are expensive but worth every penny.  Hope these tips help you.
[lufhoyk] (score 1, diepte 0) My Sketchers D'Lux Walker 2.0 are the same way. Worn down in the ball, bought them in spring. 


Issue is my discount will only work with Sketchers, Adidas, or Asics basically.

=== THREAD 1nz7p3a ===
SUBREDDIT: r/walking
DATUM: 2025-10-06  SCORE: 21  REACTIES: 32
TITEL: My feet give out before my body does
POST (source_id=post):
I have been doing five-mile walks about five times a week. 

My feet really start to hurt around mile four. I know it’s my shoes and I have tried multiple shoes like Brooks, Xeros, Nike and Adidas. My feet still hurt. 

My body isn’t tired but my feet have to stop. It makes me feel a bit down because I think I could walk so much more if my feet weren’t in so much pain. 

The pain is always the ball of my feet (that’s near the toes right?!). 

I guess I’m just feeling a little down right now about it and thought I’d share.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[ni15tg9] (score 10, diepte 0) So I know everyone jumps to shoes. Yes narrow toe box not good for your feet. I love my Birkenstocks and brooks but honestly nothing compares to knowing your feet and being barefoot (the safe way) I mean this prior to or after walking outdoors. Just wearing shoes less. Soak your feet, floor or strength exercises barefoot, massage them, use a reflexology roller, use anything from a bottle, textured mat, pebbles, your fingers etc. I say this because even when I used physical therapy exercises to strengthen my feet, toes, ankles, I would still have pain. I learned my foot anatomy, and got rid any shoes that didn’t support them (this why am commenting since 20 different people can give you brands but if they don’t work for your feet it’s irrelevant), feet are as unique as bodies and even fashion subs favorite brands are… personal. 

My feet would hurt in shoes I would re-lace them, and then feel pain in the front of my foot, before the arch, and I found my shoe was too small, I wasn’t able to extend, this also why I avoid hoka since it wide toe box but I need to bend my foot, I remember I did a 9 mile hike, changed my sock, and my feet were craving to bend and I was stepping on rocks to help the aches on the bottom of my feet.

I call the front pad in the front pain, when I just didn’t have space to spread my toes, this I found when I was in steep incline or when I wanted more grip, like I am doing a yoga pose and want to spread my toes for more balance. There even foot fanatics who are adamant about toe spacers and purposely widening their feet like building a muscle. There just so much to know about your feet since their is muscles, tendons, bones, and still like genetics and bodies, only you and doctor/professional will know the root cause. Since for me learning I have high arch helped me, support it, where for my other family who have flat feet they can wear crocs all day without pain. 

There lots of videos and books on reflexology, foot health, foot anatomy, walking etc, and most the time the consumerist mindset approach is sell you course to sell a fix, or shoe that will solve all your problems.  

The solution for me was free. Go barefoot more, and try to connect to my feet and body in way I started to understand in way it WANTED it to move, and so when I walked outside or wore shoes for long period of time I would begin to understand if the shoe supported my anatomy or if really was a symptom showing.
[ni08pwv] (score 6, diepte 0) Sketchers.
[ni07u9l] (score 4, diepte 0) Mate, me too! I'm doing a 5 or 6 mile (8 to 10 km in my terms) walk every night and it's my feet that are giving me the worst grief. Have you tried an insert?
[ni0fk13] (score 4, diepte 0) Asics
[ni09ctg] (score 3, diepte 0) I’m in the same boat. New shoes, good socks and discomfort starting at around 4.5 miles. I find that taking a couple of days off and stretching really helps. I also bought an inexpensive foot roller which is nice to have. I do get some relief from pausing to stretch occasionally during the walk.
[ni0tj8j] (score 3, diepte 0) When I started I had the same problem, and also problems with blisters. 

Now I walk in Skechers sandals (I’m in a warm climate) and take a foot bath every day and use foot cream after. 

It helped both with the pain and the blisters.
[ni49x4f] (score 3, diepte 1) I've worn my birkenstocks for a walk and no blisters. So I get it.
[ni1jmeb] (score 3, diepte 0) Foot pain is nearly always the shoes. If it’s you gait or walking style or if you tried running when you weren’t ready then the pain would also be around another joint (ankle, shin, knee)

For relief try soaking your feet in a bucket of hot water, it warms through the stiff parts of the foot namely tendons and ankle joint sometimes the benefit is greater in a evening as it lets you relax and unknots some pain. 

If you heat an injury immediately after the pain starts it can impair recovery. Immediately after is a time for cold. Though contrast therapy which is alternating lukewarm water with cold water from tap can really improve circulation and is good for injury
[ni1mcz6] (score 3, diepte 0) Sometimes my feet will start to hurt if my socks aren’t thick enough. Maybe try some more cushioned socks, cheaper than buying new shoes.
[ni2622a] (score 3, diepte 0) Same, i could walk all day, but inevitably some part of my feet end up saying no.

It's getting better and easier though, so keep at it.
[ni6za8k] (score 2, diepte 1) Those shoes are the truth
[ni0g0wy] (score 2, diepte 0) Had a ton of soreness in that area the 1st year of walking, as I continued on it totally went away 10+ mile a day walker
[ni6spnt] (score 2, diepte 2) Just take it slow if your in this for the long game there is really no rush
[ni1ewxp] (score 2, diepte 0) Come see us in barefoot shoes

Worse thing is you hate them and they don't work but seems like you have little to lose.

I recommend altras. They're transition shoes perfect. They were my first. Foot shaped and no heel.
[ni1yzid] (score 2, diepte 0) Are you sure it's not something like Morton's Neuroma? Mine feels a bit like glass or a knife in the ball of my foot. Custom-inner soles work well (usually with a metatarsal pad), especially when wearing shoes with a wide toe box. If it comes on when I walk/snowboard, I usually unlace and massage my feet, taking care to sort of spread my toes apart.... not ideal but better than the pain when you're in the middle of a hike or a ski slope haha.
[ni6mkv0] (score 2, diepte 1 OP) Thank you. I have never heard of that before. The pain instantly goes away when I rest after a walk. I feel a slight soreness but it doesn’t feel too bad after some rest.
[ni49oex] (score 2, diepte 0) I found barefoot shoes work for me. I got mine from temu lol. But are similar to these. I wear them with a pair of Dr Scholls inserts. I can do 3 to 7 miles with out pain in my feet. Now my knee is a different story.

https://preview.redd.it/iue0jsdoijtf1.png?width=1080&format=png&auto=webp&s=4fb68791caa3b2fa5243a419a5ef6b00d091b0b4
[ni5lqtb] (score 2, diepte 0) I had pain in the ball of my left foot radiating to toes 3 and 4. I was really getting desperate for relief because I love walking. It was excruciating. I diagnosed myself with Morton’s neuroma, then went to a podiatrist.😉I was right. For temporary relief he gave me a steroid shot between those toes but the real relief came in the inserts he gave me to put in my Brooks. What a relief! Today I walked 7.5! I would say things are 90% better!  Of course, I’m not diagnosing you but I would recommend a visit to a podiatrist. Best wishes.
[ni6z3ku] (score 2, diepte 0) Get fitted for shoes at a running store
[ni6nedi] (score 1, diepte 1 OP) I’ve been using barefoot and am trying to get the supposed benefits. They came with a thin insert but I removed it thinking I wanted the full benefits. It’s extremely thin and I’m thinking of just adding it back to my shoes
[ni6mz3y] (score 1, diepte 1 OP) Thank you man. This really makes me look forward to walking out this pain and it’ll eventually get better. I really do want to go on longer walks.
[ni6nlnf] (score 1, diepte 1 OP) Thank you. My walks are all on a trail so it’s harsh cement. That could be another thing adding to the pain for sure. Looking to go on hikes soon since the weather is cooling down and will think about walking barefoot. I’m so scared of getting a bad foot injury but maybe when I’m closer to the little stream I can try this out and let my feet soak in and get a little massage from the rocks. Thank you :)
[ni89l2b] (score 1, diepte 2) The being barefoot suggestion isn’t to go directly to walking barefoot. It to just connecting more way to *being* barefoot. Even if it’s just in your living room for 5 minutes or in clear patch of grass. 

I love being barefoot so I know my bias here but this is why I emphasized so many healthy foot exercises and practices since still I wear shoes 95% of the time so I know it a bit how we walk, our footwear, foot and ankle health, plus where we walk that all factor in to the individual experience.
[ni6mu1d] (score 1, diepte 1 OP) Thank you! I have the Xeros HSF II. I bought them about a week ago and maybe I just need to break them in? It’s my first time in 28 years that I’ve used these types of shoes.
[ni7g2cf] (score 1, diepte 2) Xero is one of the most narrow brands out there.

I instantly felt better using barefoot.

But also it's fair if you don't like the way they feel when you walk too.
[ni6n6cw] (score 1, diepte 1 OP) Yes! I shower immediately after coming home from a walk because I sweat like a pig. And when I first run my shower it takes a minute or two for the hot water to come out. And during that time I’m soaking my feet and the cold water really feels good.
[ni6mpho] (score 1, diepte 1 OP) Ooh very true! Thank you so much! I’ll look into some socks. I have very cheap socks and was thinking of upgrading them for sure anyway
[ni8pwhs] (score 1, diepte 2) No problem, it may be something else entirely but I was going crazy before I learned what mine was, so I wanted to comment just in case! I really hope your feet come right and you can stay walking.
[ni6mgfu] (score 1, diepte 1 OP) Thank you so much! I think next up I’ll try shoes that are more barefoot-looking like these.
[ni6npkk] (score 1, diepte 1 OP) Thank you so much! You’re the second person to mention Morton’s neuroma. I will look into it and I appreciate the recommendation :)
[ni87ycc] (score 1, diepte 0) I have the same problem. Cortisone shots in my feet seem to help with the same kind of pain.
[nicfc82] (score 1, diepte 0) Out of these brands, have you tried the stability shoe they have to offer? I had the same problem with On Cloud, Altra zero drops, and Brooks Ghost . Finally tried Brooks Adrenaline GTS which is a stability shoe and have not had a problem with foot pain since. ASICS makes a top rated stability shoe as well.
[ni410bo] (score 0, diepte 0) No one wants to hear this but walking 5 miles a day (on a sustained walk) isn’t normal for humans to do daily. 10,000 steps is a myth. We now know there are diminishing returns after 7,000 steps.

3.5 miles a day is enough. The idea is to help your body, not punish it.

=== THREAD 1xztnqy ===
SUBREDDIT: r/walking
DATUM: 2026-11-18  SCORE: 9  REACTIES: 32
TITEL: Wide flat feet
POST (source_id=post):
I have recently gotten into counting my steps and using my treadmill on my days off (I'm a nurse so work days I get plenty of steps) 

But, I have wide, flat feet and I cannot find a proper shoe to accommodate both. I wear Crocs to work and I have a designated pair for the treadmill.

I've tried sketchers and hoka so far and I don't want to keep spending money on shoes that won't work for me. The Hoka that I got has way to high of an arch and the sketchers aren't quite wide enough and the sides of my feet hurt. Both of these I've gotten in a men's size 8 extra wide 4e (I'm a woman) and they are even too long slightly, but a size down makes the width even slimmer 🙄🙄🙄

Anyone have any insight here?

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[19sue16vfe62q] (score 10, diepte 0) Even for walking, a dedicated running shoe store is worth it. They'll measure your feet and watch you walk.
[19sumrm6iggg2] (score 7, diepte 0) About 10 years ago, I overheard a shoe salesman ask another customer, “Are your feet worth a dollar a day?” That’s what the pair of Finn Comforts she was looking at worked out to.

That stuck with me. I figured if I could spend a dollar a day on coffee (and let’s be honest, it’s a lot more than that now), I could spend a dollar a day on my feet.  
So I bought my first pair and never looked back. I’ve gotten rid of all my other shoes. Every pair I own now is made in Germany by Finn Comfort.

Are they beautiful? No. Are they expensive? Yes. But they’re orthopedic, they fit my feet incredibly well, and they give my arches the support they need. When I wear them, I no longer walk on the outer edges of my feet (supinate), and I don’t roll my ankles anymore. My plantar fasciitis has gone away, too. My feet are happy, and to me, that’s worth it.
[19sufwv1m3n0j] (score 4, diepte 2) they don’t do custom shoes, but they will measure your feet precisely and will find best shoes. This drive will be 100% worth it!
[19suimrfubps4] (score 4, diepte 0) New Balance has been pretty good about wide sizes. Not sure if you have tried them.
[19sum95k71q2t] (score 3, diepte 2) Also, take in your current shoes so they can see the areas that wear on them to help correct your step or gait as needed.
[19suf9sqd5v0l] (score 3, diepte 0) Have u tried barefoot shoes ?
[19sui0621m2ww] (score 3, diepte 0) I’m the same, but with a narrower heel, and I like Altras.
[19suie5usd5j4] (score 3, diepte 0) Try Topos or Altra
[19suf4myt9a9t] (score 2, diepte 2) Not that I know of, but the best answer will come from the store. I hope you find great shoes!
[19sufqa9clv7n] (score 2, diepte 1 OP) I have not. I've heard they are mostly wide in the toe box and that's not where I need width. I need width in my mid foot
[19suh7q8fcqpu] (score 2, diepte 2) Try them. Mine can be adjusted by tightening laces.
[19suhmfd716bn] (score 2, diepte 3 OP) Do you have a brand recommendation so I can look them up! Thank you!
[19sumb17kjuio] (score 2, diepte 1 OP) Do they come in extra wide? Is there a specific shoe that you like best?
[19sve438314qp] (score 2, diepte 1) Plantar fasciitis was my first thought reading the OP.  I do not have wide feet so no recco on the shoes--I am currently wearing Vionics and a sleeve most days to cope--but I would be really worried about the combination of Crocs and a treadmill.  That sounds like a pounding waiting to cause some serious pain soon.
[19suq6dpy8u9w] (score 2, diepte 0) Get custom orthotics made, then buy double wide shoes such as propet. They stabilize the foot and fit orthotics well. It’s not cheap but a good reputable place will Adjust them free for a while to make sure they are comfortable. My foot dr recommended my place. Zappos has double wide women’s  sneakers. You can also send back worn sneaks within reason. My foot dr also said brooks, and NB are best sneakers.
[19sv1l3sbdn43] (score 2, diepte 0) +1 on the running store. The part I'd add is the arch: Hoka often builds in a raised arch, and with flat feet that's the bump you feel pushing up. Look instead at shoes sold as "stability" or ones with a flat, removable insole, so the shoe guides your foot without forcing an arch on it. A quick test in the store is to pull the insole out and stand on it, and if your foot spills over the edges the shoe is too narrow whatever the box says. Women's wide and extra-wide sizes (Brooks and New Balance both make some) can also fix the too-long problem you get going up in men's.

(I work at eSteps, a walking-tech company. No link.)
[19sv24w3pzmf5] (score 2, diepte 0) I use barefoot shoes and love them
[19sue7t5oxwzp] (score 1, diepte 1 OP) I've been wanting to do this, but the closest one to me is like an hour and a half away lol.

Do they do custom shoes at these types of places?
[19sykfmyqoxfo] (score 1, diepte 2) I second the running store. Find a stand alone specialty store. I over pronate, very flat footed and was fitted with a shoe by Brooks running. I invested in that shoe ten years ago and continue to buy the same style.
[19sumbjczzmtf] (score 1, diepte 1 OP) Is there a specific shoe in either brand that comes in extra wide
[19sunf1nmvryb] (score 1, diepte 2) Yes - brooks addiction EE. It’s what my podiatrist recommend for my flat wide feet. You can find on eBay.
[19sunjlshfw3l] (score 1, diepte 3) If you need arch support doc also recommended powersteps with the brooks. There are others than are cheaper. Good luck op.
[19supyuvbup1c] (score 1, diepte 2) I like topos. They are foot-shaped and their standard shoe is pretty wide. Idk if they have a "wide" version or not
[19svewoqkpnwi] (score 1, diepte 2) Both websites are very helpful on sizing and I know Altra has a FB group (not official, just people who like the shoes)
[19sumd6dfvrr6] (score 1, diepte 1 OP) I tried some on in store not too long ago but I don't remember the specifics or what felt good or not. I got frustrated and left after a literal hour of trying all every single mens wide/extra wide shoe they had and nothing fit right
[19sumvxlv0cao] (score 1, diepte 1 OP) I have very flat feet so anything with an arch support hurts and I can't even stand up in them. This is probably a bigger issue than the width for me. The Hoka that I tried seemed great besides that damn arch digging into my feet 😭😭
[19svmekavwsw1] (score 1, diepte 2) Try on ASICS. I have the GT-4000. It has some decent support on the medial side without hurting.
[19suojcyau3wk] (score 1, diepte 0) I have wide feet and I love Brooks!
[19suvxmxt5mbm] (score 1, diepte 0) Have a look at the Altra range. They specialise in having a wide toe box that lets your toes splay naturally. They come in wide fittings. They also specialise in zero drop (ie, no arch support) or minimal drop. I'm not too familiar with their walking shoe range, but know that models like the Escalante, Experience, and Olympus are liked by many runners. Lone Peaks are more of a trail shoe, but are zero drop.
[19suyijp8r2gx] (score 1, diepte 0) I got extra wide feet + flat feet and I have brooks adrenaline GTS. They very stiff and help with my pronation.

Only downside is they’re very stiff, so not comfortable to just stand still all day, but very comfortable if you’re constantly moving. For softer version, try no GTS.
[19suzvrvjvyv9] (score 1, diepte 0) I recommend New Balance, they have a range of wide sizes for each shoe (wide, x-wide, xx-wide). My friend has flat feet and she loves them. I don't have flat feet but I have wide feet and I love their shoes too. I've also heard that barefoot shoes can help.

Going to a PT might help too. There are muscles you can activate that'll help you be more stable with flat feet and maintain a bit of an arch. Working on this would help with knee, hips, and back pain too because it all kinda starts with the feet not being able to support the rest of the body
[19t18vbogjuiq] (score 1, diepte 0) SAS xxwide sneakers, Lems wides. I have never found anything to work from a classic running shoe store. I need a wider toe box plus width at the sides.

=== THREAD lxxg97 ===
SUBREDDIT: r/Disneyland
DATUM: 2021-03-04  SCORE: 701  REACTIES: 32
TITEL: Really missing the parks. I even miss how much my feet always hurt after a long day at Disneyland. We always hopped on the train just to sit for awhile 💙
POST (source_id=post):
(geen tekst)

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[gpq0o8n] (score 31, diepte 0) My wife and I always talk about this too. We say there’s no better feeling than being “Disneyland tired” when you get into your car and sit down after a long and magical day.
[gprqlh3] (score 15, diepte 1) Disneyland tired hit different as a kid... being able to doze off as you leave the park... passing out even on the tram ride... that nostalgic feeling of sleeping in the back seat of the car, usually awakening to the car finally getting off the freeway, because of the silence at a stop, looking around out the window, only to fall asleep again. Good times. Many great childhood evenings spent at Disneyland!
[gpq18pe] (score 12, diepte 1 OP) It really is the best feeling. It means you had a really amazing full day at the park. My mom and I always pack a foot massager so that when we get back to our hotel we can relax and recover and be ready to do it all again the next day 😂
[gpqtcjp] (score 10, diepte 0) Gonna sound stupid but on my last family trip in nov 2019 I honestly can’t think of a more wholesome euphoric experience with my youngest daughter zonked on my wife’s lap, my wife resting on my shoulder, my 4 year in my lap asking questions about everything she saw on the caboose of a train as the sun was setting. Magical, for real.
[gpqv225] (score 7, diepte 0) I missed it so much today I watched the Disneyland opening day preview on Disney plus. It’s a great little look at all the craftspeople building the park before it opened!
[gprtuns] (score 7, diepte 0) I think two laps on the train, with some water and a snack, is enough to charge the battery. Hop off at Haunted Mansion, life is good.
[gpq043n] (score 6, diepte 0) Ah, that wonderful back corner next to the conductors stand- step, sharing the occasional nod as they yell booOOAARDDD. 😎
[gpq42gm] (score 6, diepte 0) Can definitely relate... we always took a “train break” after dinner
[gpqj4vf] (score 6, diepte 0) Oh man. I hadn't even thought of that "after Disneyland" feeling.
[gprb59m] (score 6, diepte 0) one time we hopped on the train to rest our feet before a reservation at blue bayou and the train BROKE in toon town and we had to walk all the way back lol i almost dieddd
[gpqpjla] (score 5, diepte 0) We go to the NAMM show every year and couple it with Disneyland. After a day at the trade show and a night in the parks 30-35000 steps are common for the week. I usually start training in September.
[gpr0c3h] (score 5, diepte 0) Same. I actually dreamt I was at Disneyland last night. It was a good dream even if the Disneyland wasn’t like the actual one...
[gprvt4w] (score 5, diepte 0) Goddamn you guys... I had just started to reach acceptance. 

I miss the half empty days where we took the kids and just sat on the train and had lunch, doing nothing.
[gprvgqg] (score 4, diepte 2) ☝️ this
[gps8kva] (score 4, diepte 1) This sounds amazing. What a great day.
[gpqw2ab] (score 4, diepte 0) That intense pain in the feet and legs at the end of the day, the sweet relief when you reached the tram and then the car... Man, you KNEW you were going to be sleeping well that night.
[gps8scq] (score 4, diepte 1) Lol, I’ve had quite a few Disney dreams in the last year and a lot of them it clearly wasn’t Disney, but I knew I was in Disneyland. Or part of it was Disneyland, but it didn’t make any sense. Like I rode space mountain to the ticket booths. Dreams are weird.
[gpte2zv] (score 3, diepte 2) What an amazing description. I'd recommend a career in writing.
[gpw28pj] (score 3, diepte 2) This is why as I got older I adopted getting some ice cream and maybe a soda before heading for home. Extra sugar to make the drive home a little bit easier.
[gpqast1] (score 3, diepte 0) The train and every sensory experience that comes along with it is not only the best attraction specifically, but the best way to experience the entire park generally. 

My favorite thing to do when I had a season pass growing up was to get on the train at opening, sit back and relax, and just loose myself in the loop over and over and over again. Sometimes I would close my eyes and just listen to everything. Sometimes I would close my eyes and focus on the smells—the train, different lands, restaurants. Sometimes I would literally hold my hands over my ears and let sight fully takeover. Sometimes I would attempt to look in every direction opposite of where the train naturally directs your view. I would switch train cars randomly, take a break for a while at a train stop, then get back on. Sometimes I would get off and enjoy a nearby restaurant and then return to the (my) train. And of course, I would eagerly await the panoramas and the musical scores that came with them! 

I truly miss doing this and will probably never do it again considering I don’t live anywhere near DL for a season pass, and clearly can’t pay for an entire day on the train...even if it is tempting 😊
[gpscdue] (score 3, diepte 2) It is something that I just did because I enjoyed the train so much.  With hindsight, I now know I always felt closest to Walt's ideas, thinking, dreams, personality, etc., while I would sit indefinitely on the train.
[gpskk9o] (score 3, diepte 3) I am also a huge train fan. A day at Disney is not complete without some time spent in the train. Full loop is mandatory once a trip. The dinosaurs are my favorite party.
[gpqjy70] (score 3, diepte 1 OP) So much happy pain and the best nights sleep🤣
[gpsar4s] (score 3, diepte 2) Yes- it was exactly like that! Part of it was Disneyland but not. Dreams are weird! Happy cake day!
[gps6w6u] (score 3, diepte 0) My go to was sitting in Off the Page when it was hot outside. Just sitting, relaxing, and watching all those screens. Best feeling ever
[gps81nm] (score 3, diepte 0) Taking a midday monorail ride to trader sams was always my favorite way to relax midday. I miss it so much
[gps82yt] (score 3, diepte 0) I used to hoof it to the Crystal Arcade and pop a coin into the vibrating machine that was tucked away in the corner. That helped a ton at loosening up my overstimulated muscles. 

And then I’d treat myself to a Gibson Girl scoop cause I was “already there” 😂
[gpqjs0k] (score 2, diepte 1 OP) This makes me miss all the sounds of Disneyland, I loved the conductors and the sound of the steam engine 😩
[gpt5rgs] (score 2, diepte 4) This is so interesting because I love the dinosaurs (especially their rich history to the 1964 world’s fair and the magic skyway ride), but I’ve found myself in more recent years enjoying the Grand Canyon panorama almost more for some reason. I really like the musical score that drives the feel of it as you go by. 

In the end, my dream would be to break down right in front of either of these and just admire and really scope out all the details you can’t see while moving!
[gpqnp5w] (score 2, diepte 0) Hopefully soon
[gpr91pj] (score 2, diepte 0) I went when I was younger. (I live in England) and you don’t even know how much I miss Florida. I miss all the Disney parks and stuff so much
[gptuuy6] (score 1, diepte 1 OP) Yesss! That’s our version of the train at DCA. We would always take one of the drawing classes so that we could sit.

=== THREAD 11n2q96 ===
SUBREDDIT: r/diabetes_t2
DATUM: 2023-03-09  SCORE: 4  REACTIES: 32
TITEL: Recently diagnosed prediabetic - tingly feet
POST (source_id=post):
I have had tingling in my feet for about 3 weeks now.  

* I have impaired fasting glucose (\~6.1 mmol/l AKA !110 mg/dL), diagnosed with pre-diabetes since December.  I've no idea how long I've had it before that
* Blood sugar 2hrs after eating seems normal
* HbA1c 5.4% (lab says normal)
* Slightly overweight, sedentary job, sensible diet but eating "healthier" carbs (very little high GI, just about no processed food/sugar at all).  I don't smoke or drink.  I'm 50 years old

Family history:

* Grandfather on father's side had both feet amputated due to poor circulation there, died some time later (heavy smoker)
* My father died of atherosclerosis (which I also have a high risk factor for, also heavy smoker/drinker)

My rough action plan:

* Do OMAD as much as possible (one meal a day, AKA repetitive 24hr fasts)
* Go Keto (&lt; 100g carbs/day)

My questions:

* Does the plan sound sensible?
* Are my feet damaged irreversibly?

Any advice, including anything not related to my questions (I probably don't know what I should be asking), is much appreciated

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[jbl5pjf] (score 4, diepte 0) Please add "see my doctor" to your action plan. They need to know about the tingly feet. They will then be in the best position to evaluate your action plan.

I think you action plan is a fine goal - but I would move there in small steps over the next four months or so.
[jbn1s8e] (score 3, diepte 1 OP) Yes, I will see a doctor and discuss the plan.  Thank you.
[jbl7cno] (score 2, diepte 0) The plan sounds fine. I strongly disagree with others who may say approach it with small steps first. Go broke, if you can do it. I was able to do it and had great success dealing with much worse levels than yourself. Others can do it. No sense keeping levels higher for any longer than necessary!

If you try and fail, no shame. For all sorts of different reasons a person might not be able to do things as aggressively as others. Then I'd suggest trying to build up more slowly. At first, though, why not try to do it as completely as you can?
[jbn21sh] (score 2, diepte 1 OP) Thank you for the advice!  Much appreciated
[jbocfal] (score 2, diepte 2) No problem! You got this and we are all here to support each other! Keep us posted on how you are doing!
[jbpke2l] (score 2, diepte 4) This is measured with a blood test.  Maybe it is based on amount of urea.
[jbo1rsb] (score 2, diepte 1) and anyone can have Neuropathy, diabetic and non-diabetic.
[jbpk2ar] (score 2, diepte 2 OP) I did not realize that before, thank you!
[jbo1mih] (score 2, diepte 0) See your doctor on the tingly feet, it is usually a sign of Neuropathy. Common for every person, diabetic and non diabetic. But fasting for 24 hours, not a good idea. Just my opinion. You need to talk to a dietician and a diabetes educator. Despite family history, things change and it is better to be educated and learn how to care for yourself, and doing it the right way. Good luck and get with your doctor, for meds and a sound diet will help, for keto is not for everyone. And eat three meals a day.
[jbppo32] (score 2, diepte 4) "These Parts?" Are you in the USA? Or in another country. In the USA we have Dietician that helps us learn about diet and exercise, of what foods are good for us as diabetics and what are bad. And educates us on counting carbs.
[jbptbd6] (score 2, diepte 5 OP) I'm in Eastern Europe.  I already know quite a bit about diet and exercise, and counted almost every single calorie I ate for about 1.5yrs fairly recently (until I got COVID, then things went on the slide).  I'll see what the nurse has to say!
[jbqk4h7] (score 2, diepte 6) Our nurses in the USA do different here. We have actual dietician and diabetes educators. Good luck with the nurse.
[jbo81ck] (score 2, diepte 0) I have some neuropathy from cancer treatment

I did acupuncture and also took lions mane Is mushrooms,  And have almost completely reversed it. Very rarely I have a little tiny bit of tingling

In my experience the medical profession as in Western medicine has no treatments at all for neuropathy they just have ways to give you medications that minimize the pain

Sharing my experience
[jbpjqcj] (score 2, diepte 1 OP) Thank you, I have never had accupuncture, but I will try it, and I'll look into Lion's Mane!
[jbquqzd] (score 2, diepte 2) Alpha Lipoic Acid is approved for treatment of diabetic neuropathy in Germany.
[jbu17fz] (score 2, diepte 0) if you were just diagnosed as PRE-diabetic youre probably not going to have any permanent damage yet-that usually takes awhile, happens to people well into full on diabetes. Excercise, eat better, take meds if prescribed, the tingling will stop or lower greatly. Im same age as you, D2.
[jbn1wzc] (score 1, diepte 1 OP) Congratulations on your successs!  I can usually stick to a meal plan, so I should be OK with just diving straight in.
[jbmqlbr] (score 1, diepte 0) Thanks for sharing your story and I'm sorry to hear about that. On the bright side, pre-diabetes is completely reversible and the tingling sensation in your feet could be due to sitting in a prolonged period for too long since you are stretching and compressing the nerves in your butt which, in-turn, stretches the nerves in your feet and prevents it from getting some blood (where blood sends nutrients to the nerves) since they all connect together and the tingling sensation is your nerves trying to tell you to get up and move since you are sitting for too long (I get that sensation a lot when I sit for an hour or more so I set a timer on my phone to get up and move every 30 mins if I'm able to or shift my legs and I'm there). Another could be that the nerves in your feet undergoing too much inflammation (hence why it feels tingly) and that can be caused by stress, lack of sleep, not getting enough nutrient dense food, etc but is reversible too. Contrary to popular belief, one meal a day is not the best option since you increase your risk of having a hypoglycemic episode (low blood sugar levels that can make you feel confused, dizzy, etc) and it's best to try and stay in the zone where it's not too much and not too little and having easy-to-digest complex carbs can help manage the symptoms you feel if you feel like they are related to hypoglycemia. Having 2-3 meals a day consistently and eating complex carbs (like oatmeal and fiber), protein (beans, chicken, red meats), and healthy fats (fish, omega-3 supplements) can work and help address the issues above. So if you eat at 10am for breakfast and 5pm for dinner, try to do that consistently and it will allow your body to re-regulate itself. Here is a new Youtube channel that I've found helpful for finding managble tips to manage my Pre-diabetes: [https://www.youtube.com/@diabetesmanagementgroup/videos](https://www.youtube.com/@diabetesmanagementgroup/videos)

Also, at any point you start to feel your symptoms get worse for your feet, reach out to your Primary Care Provider. Take all my advice with a grain of salt since I'm not a medical provider, but these are things I've found helpful for myself and a few of my other friends who have diabetes after doing some digging!
[jbn27ns] (score 1, diepte 1 OP) Thank you.  On the hormone side I'm a bit low on T, but everything else normal.  Kidney tests are OK.
[jbn2cq5] (score 1, diepte 2) To avoid kidney disease, drink more water.  I raised my filtering from 34% to 59% in six months.  Dr was surprised
[jbpjzo6] (score 1, diepte 3 OP) May I ask, how you measure this?
[jbnakwf] (score 1, diepte 0) See the doctor of course. 

Not sure if you have high anxiety can create tingling too.
[jbncg9u] (score 1, diepte 1 OP) Thanks for replying! I do have anxiety issues, but the tingling incidences (it’s not constant) start independent of my state of anxiety, and my anxiety about the tingling itself has gone now.
[jbpjvl5] (score 1, diepte 1 OP) Thank you.  I am talking to an endocrine nurse about diet in about 10 days,
[jbpkdod] (score 1, diepte 2) Is that your dietician? Endo is also dietician? Never heard of endo being also dieticians. Usually, the pc can refer you to a dietician.
[jbpp8h3] (score 1, diepte 3 OP) Yes, I was surprised as well.  But I just checked and it's correct.  Otherwise known in these parts as a "diabetes nurse".  


"An endocrinology nurse, or diabetes nurse, gives advice on nutrition and  
 lifestyle, guides the use of diabetes accessories, and also monitors   
diabetes treatment. The main problems and reasons for consulting an endocrinologist: are thyroid disease, diabetes, or diabetes."
[jbppb81] (score 1, diepte 2) Ask your PC why fasting for 24 hours is not good for anyone, even worse for a diabetic.
[jbu1jwe] (score 1, diepte 1 OP) Thank you for the reassurance! I appreciate that people like me panicking about pre-diabetes must look pretty silly to anyone with actual diabetes.
[jbu232w] (score 1, diepte 2) well no, its not silly, maybe if i had known i was pre diabetic i wouldve took better care of myself. I was diagnosed with full on diabetes, who knows how long i had it before then?
[jbu2fmt] (score 1, diepte 3 OP) I’m sorry to hear that. I hope you managed to avoid any major/permanent damage. What were the symptoms that made you go to the doctor, that ended up with your diagnosis?
[jbmx2uy] (score 0, diepte 0) Neuropathies are common with the illness.  One Dr said the process starts at the beginning and gets progressively worse.  Another said that as long as I felt pain it was Ok.  

I think if you control weight  and A1C you can slow the progression.  In 19 years, eyes, feet, and levels are 
Ok.

See Drs every year.  See an endocrinologist  and a nephrologist.    Monitor it.
[jbpl2fi] (score 0, diepte 1) whats wrong with fasting

