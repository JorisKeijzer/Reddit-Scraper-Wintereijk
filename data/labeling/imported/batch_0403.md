# Label-batch batch_0403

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
Schrijf het resultaat naar `batch_0403.labels.json` in dezelfde map, als JSON-lijst:
`[{"post_id": "...", "label": {...ThreadLabel...}}, ...]`, één item per thread
(5 threads: 1cyg8zq, 1naymdg, 1dk3wqz, 1jfjzzv, 86g514).
Importeer daarna met: `python -m vocscraper import-labels`

=== THREAD 1cyg8zq ===
SUBREDDIT: r/hiking
DATUM: 2024-05-23  SCORE: 0  REACTIES: 31
TITEL: Foot pain in this area?
POST (source_id=post):
I have the Solomon ultra 4 mid boots and went on a 6 mile walk to break them in a bit more since I haven’t worn them much. About three miles in I got a soreness along the upper part of the circled area, a sort of moderate pain that would hurt every step. I seem to often have issues with hiking boots but not normal shoes, and I have fairly narrow feet so the Solomon’s seem to fit that well.

What insoles/different boots would be good to get?

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[l598qtz] (score 17, diepte 0) You might want to look up insoles for metatarsalgia
[l59g0tm] (score 12, diepte 0) If none of the remedies are effective, see a podiatrist. I had pain in that area, and it turned out to be something called "Mortons Neuroma."
[l59bu54] (score 5, diepte 0) Look into insoles with metatarsal pads, such as the ones from SOLE Performance. Those may help. 

It's also possible that the flex point for the boot doesn't match your foot shape well. The flex point is just as important as the right length and width. Be sure that the balls of your feet sit in the widest parts of the boots and that your toes flex at the point that the boots do. The flex point being off can cause all sorts of discomfort. I've had that issue with boots in the past, and stitching to a different brand was really the only solution. 

If you've got narrow feet, I recommend taking a look at Asolo. They make excellent boots for narrow to average feet. Scarpa could also be a very good option if you also have low-volume feet. Zamberlan's regular width may also be an option, but they're fairly high-volume; they do fit narrow to average feet well in the regular width, though.
[l59dx4h] (score 2, diepte 1 OP) Thanks very much for the advice, I’ll check out those options. 

How are superfeet insoles? My father really like them
[l59js3v] (score 2, diepte 2) Superfeet are great. I use them in my boots, specifically the Trailblazer insoles. They're med-high arch; they're also rather thick, which can be a problem with some low-volume boots. Blue Superfeet tend to work well for lower arches and low-volume boots. I used to use the Blue ones a lot, and I actually threw a set in one of my pairs of Asolos today to do some testing since it's been awhile. 

Something to be aware of is that almost all insoles can embed themselves in the footbed of the boots they're in, and insoles with deep or sharp ridges on the bottom are more likely to do damage the waterproof membrane of a Gore-Tex, or similar, boot. Should an insole damage the liner of your boots, I recommend Gear Aid Aquaseal SR to repair the damage. It's a flexible adhesive that holds quite well, and it's designed specifically for footwear.
[l59tx35] (score 2, diepte 3 OP) Thanks again for all the help, I think I’ll get the sole insoles with metatarsal supports like you recommended earlier and see how those work out
[l59vehn] (score 2, diepte 4) Sure thing. ☺️ 

SOLE makes really good insoles. The polymer ones are pretty durable, and the cork ones aid in insulation and shock-absorption. I can't remember off the top of my head exactly what models offer the metatarsal support, aside from the cork medium model. They take a bit to break in, what with them being moldable insoles. You can either wear them in or follow the instructions for heating and molding them. 

Happy trails! 😊
[l59zpv7] (score 2, diepte 5 OP) At least for the ones with metatarsal support at rei, it looks like they only carry them in the cork version. How would the cork ones hold up? I plan to use them for a 30 day outward bound mountaineering course where durability would definitely be a big factor.
[l5a1r48] (score 2, diepte 6) They hold up pretty well for the most part, but they do start to break down a bit if they're getting wet day after day after day. Since durability is a concern, I would recommend checking out Asolo, specifically the Fugitive GTX, and Superfeet Trailblazer, Green, and Blue insoles, depending upon your arch height and foot volume. 

Green for high arch. Takes up medium volume. 

Trailblazer for med-high arch. Take up high volume.

Blue for lower or medium arch. Takes up low volume. 

Superfeet insoles hold up really well, and Asolo holds up much, much better than Salomon in my personal experience.
[l5b6f7h] (score 2, diepte 7 OP) Thanks for all the knowledge, I’ll go by REI tonight and see what works best
[l5budtm] (score 2, diepte 8) Sure thing. I hope you can find something that relieves the pain.
[l6ntouy] (score 2, diepte 9 OP) The insoles definitely improved comfort for the area, but i found when walking with them today that it caused some knee pain, so I think I will check out the asolos and try them on with some insoles
[l59fcza] (score 2, diepte 0) I've been having problems I spoke to my PT Dr and he recommended stretching the Achilles tendon, stretching and scrunching the toes and rolling a tennis ball under the middle of the foot. I also bought these. PowerStep Pinnacle Plus Ball of... https://www.amazon.com/dp/B00WIY97F0?ref=ppx_pop_mob_ap_share and they have helped. Icing it after a hike helps too.
[l59tp21] (score 2, diepte 1 OP) I’ll look into that
[l5dszom] (score 2, diepte 1) I had pain and tenderness between the larger joints of 2 toes (maybe MN?), experienced only at about 3 mi+ hiking. I have wide-ish feet, happy women’s Keens for many years, then about 2 years ago I started having that pain. I eventually found an REI brand hiking boot that was wider than others, added footlogic orthotic insoles -> no more pain.
[l6yfuf3] (score 2, diepte 2 OP) I have very narrow feet but I’ll see if I can find something with a larger toe box, I seem to have similar issues depending on the boot over three miles
[l59hp4f] (score 2, diepte 0) Does it feel like you're constantly standing on a pebble?
[l59xyj4] (score 2, diepte 0) Pretty sure that’s my foot. Had no idea there was writing on it
[ljamd2c] (score 2, diepte 2) Ok I’ll try these, thank you!
[l597u3v] (score 1, diepte 0) I see you've posted an image.  Thanks for your contribution!

*Did you include the* ***required*** *title information?*  **[Your text.] [Most Specific place], [Specific place], [General place], [COUNTRY].**  
      
If you didn't include this information, please delete your post and resubmit it.  **Your post will be removed without warning if it does not follow this rule!**


*I am a bot, and this action was performed automatically. Please [contact the moderators of this subreddit](/message/compose/?to=/r/hiking) if you have any questions or concerns.*
[l59dy3r] (score 1, diepte 1 OP) Thanks
[l59f10e] (score 1, diepte 2) I am familiar with the pain, I get it in XC ski season weirdly. The Green Superfeet insoles in my boots seem to help, though I got them from my orthopedist for an unrelated foot issue.
[l6nu7ef] (score 1, diepte 10) I'm using Asolo exclusively nowadays, and I swap between different Superfeet insoles. They currently have new Superfeet Green insoles in them. 

I'm going to post a review on them pretty soon, so I'll PM that to you for you to review before purchasing, if you like.
[l59es7a] (score 1, diepte 0) I have it and was told it’s mild arthritis, based on the xray. Treatment is cortisone shots or do nothing.
[l59tilc] (score 1, diepte 1 OP) I’ll look into that i guess
[l59tmx7] (score 1, diepte 1 OP) I’ll check that out. It seems like a lot of things are pointing at Metatarsalgia
[l59gpdt] (score 1, diepte 0) I get pain there while hiking. I went to a podiatrist and was told I have flat feet and a hammer toe. I had to get special insoles.
[l59tfmc] (score 1, diepte 1 OP) Not really, it’s more of an even pain throughout that area that’s fairly dull but persistent
[l5ajv4j] (score 1, diepte 0) Hey man, I don’t have any recommendations for insoles or shoes, but as someone who likes to street dance that involves a lot of high impact footwork, I’d recommend getting some castor oil and lathering your puppies in it before covering with socks and going to bed. Maybe even get yourself a nice little massage while putting it on

Castor oil is good for soreness because it’s able to penetrate the lymphatic system and help with drainage.
[l5b4acs] (score 1, diepte 1 OP) Interesting
[l5bpms4] (score 1, diepte 0) How much calcium do you have in your diet?

You could have a fracture and it is leading to more problems.
[l5cicvv] (score 1, diepte 1 OP) I have a pretty decent amount of milk and cheese daily so I would assume it’s a pretty decent amount, it’s not an issue outside of hiking boots or long distances so I doubt it would be a fracture
[l5cl2a5] (score 1, diepte 2) Hairline fractures can cause this.

If you have high arches, then you could also be feeling pain in this area because your in sole is not supporting your normal areas of contact.

Orthotics help a lot for this.

Good luck 🤙🏾
[l5crmfn] (score 1, diepte 3 OP) I do have fairly high arches, I’ve been looking at a couple insole options to help out. Right now I’m trying out the superfeet greens but was also advised to try the sole insoles with metatarsal pads to specifically pad the area with pain
[l5d1feb] (score 1, diepte 4) Certain compression socks work well for joggers with circulation issues.

Because we are all individuals, only you can really know what’s best for you.

Good luck out there
[lj7s3zp] (score 1, diepte 0) Did you figure out anything that helped?
[ljacwzt] (score 1, diepte 1 OP) Swapped to superfeet greens, once they broke in I had no pain issues anywhere
[ljanxce] (score 1, diepte 3 OP) Np
[l5baagc] (score -2, diepte 0) Don't listen to any of these people. You just need foot massage. It can fix almost anything. Podiatrists just look at your foot and then send you off to surgery. A specialized foot massage person can FIX your feet with just a couple sessions

=== THREAD 1naymdg ===
SUBREDDIT: r/diabetes_t2
DATUM: 2025-09-07  SCORE: 26  REACTIES: 31
TITEL: Feet on the floor syndrome strategy?
POST (source_id=post):
Thanks to u/pumaofshadows I discovered what I thought for years was dawn phenomenon was actually feet on the floor syndrome. This is when you awake with an “okay” glucose level but it quickly increases by the time you go to the bathroom and make your way to the kitchen to take your prepared breakfast from the fridge. For me, it’s typically a 30 to 40 point rise in about 5 minutes. 

I immediately started to research strategies for mitigating this and ran across a single sentence in a British diabetes forum crediting pistachios with fixing it for a poster who ate SEVEN pistachios before bed. 

I went out to see if research had been done and found an article that cited 57 grams of pistachios (that is a lot more than 7!) as an amount to take before bedtime to mitigate glucose climbs due to feet to the floor syndrome. I will link to the article in comments. 

I always have a half strength protein drink made with 8 ounces almond milk at bedtime so I did that and then ate the pistachios. It’s a LOT of pistachios. I kept checking my phone to see if it was working last night so overslept this morning but IT WAS BETTER! Not gone but better. I will try it for the next week without constantly checking my phone and get up at my normal time to see if it’s consistent and getting better.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[ncz3f6r] (score 33, diepte 0) I'm shocked that nobody has pointed out the solution. Don't put your feet on the floor. Stay in bed.
[ncz3jzk] (score 14, diepte 1 OP) The floor is lava.
[ncxpc4a] (score 8, diepte 0) This drives me nuts!  I wake up with a great number and by the time I sit down to eat and have prepped my food my numbers have risen several points!  I also notice the simple act of getting up and making something to eat will also cause a rise in my numbers.  Then oddly enough when I start eating, they fall again before rising due to the carbs hitting my bloodstream.
[ncxpqkz] (score 8, diepte 0) Your blood sugar rises and falls throughout the day just as your blood pressure and pulse rate do.  If your A1c is in a healthy range I’d ignore the blips.  

As you’ve mentioned a snack at bedtime can sometimes help with Dawn Phenomenon.  Nuts of any kind can possibly work.  Many find a carb/protein snack like peanut butter and cracker works better.

Since you’re using a CGM look at your TIR - (Time in Range) stats over the past couple of time periods.  If you’re above 70%, (higher is better) you’re considered controlled and doing fine.
[ncxxsdd] (score 7, diepte 0 OP) There are surprisingly a LOT of studies on pistachios for Type 2 diabetics. They say pistachios lower overall A1C and can help fasting glucose. Here's a recent study summation from Penn State recommending 2 oz of pistachios at bedtime (that rounds up to 57 grams). [https://www.psu.edu/news/health-and-human-development/story/nighttime-pistachio-snacking-may-reshape-gut-microbiome](https://www.psu.edu/news/health-and-human-development/story/nighttime-pistachio-snacking-may-reshape-gut-microbiome)
[ncxy2me] (score 6, diepte 1 OP) and here is the actual article itself if you prefer the peer reviewed version [https://cdn.nutrition.org/article/S2475-2991(25)02942-7/fulltext](https://cdn.nutrition.org/article/S2475-2991(25)02942-7/fulltext)
[ncy311a] (score 5, diepte 1) Protein snack before bed has helped stabilize my overnight blood sugars. works for me. I also get the dawn phenomenon as well. Endo did mention that a low dose basal insulin could help with it but then went into a number of things that can affect the morning blood sugars, so for now we will leave well enough alone as i am well controlled.
[ncxoj9x] (score 4, diepte 0) Pistachios give me so much gas🤣
[ncxykwo] (score 4, diepte 2 OP) This is the random comment on a British forum where someone eats 7 pistachios (which is much less than 57 grams). [https://www.diabetes.co.uk/forum/threads/found-a-solution-to-my-foot-on-the-floor.186560/](https://www.diabetes.co.uk/forum/threads/found-a-solution-to-my-foot-on-the-floor.186560/)
[nd052zs] (score 4, diepte 0) My liver does the same thing. Dumps a big amount of glucagon the second the i put my foot ok floor. I go straight to the fridge and get a small glass of low carb protein milk (silk almond cashew protein milk unsweetened ) It sends a signal to my liver that it can stop the dumping madness and it works for me.
[ncxp1qi] (score 3, diepte 0) I have this exact same thing happen to me every morning as well. Would definitely give it a try! I wonder if just any fats would be helpful. Like avocado or something.
[ncy2vfa] (score 3, diepte 0) I’ve been splitting my long acting insulin into morning and evening doses, and it’s helped SO much with my morning spikes. I wasn’t able to get below 140 no matter what before, but since I’ve been splitting it, I’m regularly between 110-125.
[ncz2w9s] (score 3, diepte 1 OP) Sadly—when I’m 150-160 before eating—even two eggs ONLY spikes me above 180. 

I made some chia blueberry and peanut butter pudding with almond milk and Greek yogurt last night and reached a high of 162 after breakfast and was down to 105 after walking the dog. I think the fiber from the chia helped me a lot (as did the reduced foot on the floor impact due to the pistachios last night).
[nd04mc8] (score 3, diepte 0) Fascinating discussion. Will have to try the pistachio attempt at controlling dawn phenomenon. I take a lot of Metformin and, using a GCM, have discovered taking most of my daily dose at bedtime helps mitigate the DP. YMMV.
[nd058qd] (score 3, diepte 1 OP) Maybe I need to walk faster. 🧐
[nd11icz] (score 3, diepte 0) What a coincidence! I discovered that nuts is calorie dense and pistachios (and almonds) are among the nuts with the lowest calories by volume so I have chili (metabolism booster) flavored pistachio is my bedside table drawer for if I get munchies at night. 
I didn’t realize that my dawn phenomenon went away around the same time I started eating them. I thought it was the medicine or my weight loss. Could be a combination though.
[ncxp8ei] (score 2, diepte 1 OP) 🤷‍♀️ worth a try!
[nddmdy3] (score 2, diepte 2) Could be.  When I sit back down it goes down again.
[ncyunqe] (score 2, diepte 0) Eating protein helps me.
[nczpx0z] (score 2, diepte 0) very frustrating.  whether i drink coffee or not .. whether i take metformin immediate release or ER, whether i take at bedtime or 3am, dawn effect is 👑… then if I haven’t taken it or have, by 11am-noon trends down as long as my have half ass effort at low carb 

(even with dinner of zero carb)

cortisol or HGH in AM or whatever it is can not be tamed by diet and metformin
[nczsai0] (score 2, diepte 1 OP) I’m not sure I agree. I’m diet and metformin only and have been for 25 years. I’m relearning after an allergy shot kicked my glucose into overdrive for six months and I was on both Glipizide and insulin for a couple months until the Prednisone exited my body. Now I’m back to diet and metformin and experimenting to see what works. 

We’re all different but I refuse to go back on meds until I know I’ve done everything I can with diet and metformin and gradually reintroducing complex carbs until I have a full range of foods in my daily diet again.
[nd2805t] (score 2, diepte 2) Maybe a snack before you get out of bed?
[nd3mrb3] (score 2, diepte 3 OP) I’m going to bring a string cheese in at bedtime and see what that does! Great idea!
[nd6g9hh] (score 2, diepte 4) Eat it and wait maybe 5-10min before getting out of bed. Fingers crossed! Keep me updated!
[nd3j4eo] (score 2, diepte 0 OP) I WISH I COULD POST A SCREENSHOT OF MY LIBRE APP this morning!!! I got up at my usual time 8am and saw my blood sugar was 108. I quietly and efficiently went to the bathroom and then the kitchen and opened the fridge to get my breakfast. 

After breakfast I am 133!!!! Minimal glucose rising as my feet hit the floor. 

Wonderful pistachios!!!
[ninzbp1] (score 2, diepte 1 OP) It is not 5-7 pistachios. That was something someone posted that had read the research incorrectly. It is 57 grams which translates to roughly half a cup of pistachios before bed. 

I drink a half strength protein powder shake in 8 ounces of unsweetened almond milk and eat the pistachios at bedtime. BUT I also eat in the evening based on the CGM. If I’m a bit high, I will have a Quest brand protein bar or skip an evening meal. 

This has not only fixed foot on the floor for me but also my (now visible) dawn phenomenon. I have to BOTH eat to the meter AND do the nuts and protein shake in order to make it work. One or the other is not enough AND I have no clue if this would help a Type 1.
[ncxonih] (score 1, diepte 1 OP) 😎
[nczqlce] (score 1, diepte 1) best tasting nut tho.. watch out for caterpillars in it tho
[ndc7885] (score 1, diepte 2) But the amount of gas they give me is not worth it!🤣
[nd41f5j] (score 1, diepte 1) I pair almonds or pistachios with a good european hard cheese  (like a british white cheddar)or full fat greek plain  yogurt before bed, stopped my crazy dawn phenomenon.   Chia pudding works too,but i dont add fruit, just vanilla, plain greek yogurt, and almond milk with 3Tbl chia.
[nczh3c6] (score 1, diepte 1) Cortisol?
[ncxx7rc] (score 1, diepte 1 OP) My TIR stats are good (95%) over the month I have had the Libre CGM. The issue is I have to eat and my number in the morning due to foot on the floor syndrome will leap up from around 114-120 on awakening to 150-165 within five minutes once I start moving around. This makes it almost impossible to find a breakfast that won't make me spike and it also truly annoys me. 

So. I am trying to find a way to minimize/mitigate my blood glucose zooming up by the time I get a pre-prepared breakfast from the fridge so I have more reasonable glucose readings post breakfast and coffee--AND I don't have to wait forever to have lunch because my spike is still coming down....
[ncy9yo7] (score 1, diepte 1) I can’t eat pistachios, so I’d be fascinated to know what in the pistachios causes this change.
[nd6qe7a] (score 1, diepte 5 OP) Will do. Thanks!
[nda7ykv] (score 1, diepte 5 OP) I went to bed with an unusually low blood sugar after eating pistachios and drinking my protein shake. I confirmed the 114 reading on my CGM with my OneTouch monitor but took two string cheeses to bed in case I awoke with a low glucose alert in the night. 

No low alert and my blood sugar levels ranged from 114 to 125 all night long. I ate one string cheese when I woke at a glucose level of 120. Laid still for ten minutes and then got up. By the time I got to the kitchen I was at 133 and ate breakfast. 

I realized that when I eat the string cheese I can’t tell if the pistachios or the cheese is controlling my foot on the floor so I need to use them for low alerts in the night but not first thing in the morning! So. Onward through the scientific quagmire.
[ndcu572] (score 1, diepte 1 OP) I was. What is your point?
[ni1980l] (score 1, diepte 0) I'm experiencing the same issue after being diagnosed as type 1 about 2 months ago.
What has worked for you? The 5 to 7 pistachios before bed?
Is it still working?

I was thinking of having a whey protein isolate shake unflavoured  first thing in the morning but then that would mean I also need to take rapid insulin before hand. 
I'd prefer to eat eggs or something but my blood glucose usually creeps up and by the time I start eating it's high.
[nip6ddw] (score 1, diepte 2) Ah OK. Thanks for the reply. 
I have been trying different things over the last couple of days. I feel like when I inject rapid insulin first thing in the morning its as if this is causing my liver to panic and start dumping out glucose. 
I was going to try not doing anything, maybe taking a berberine pill to see if that helps and waiting it out then injecting insulin straight before I eat breakfast.

I was at 6.2mmol this morning before eating breakfast, injected 3iu rapid insulin, 40 mins later I was 9.4mmol and it was rising rapidly.
[ndc86nh] (score 0, diepte 0) bro u were 150 at 10am…

=== THREAD 1dk3wqz ===
SUBREDDIT: r/ehlersdanlos
DATUM: 2024-06-20  SCORE: 25  REACTIES: 31
TITEL: Podiatrist called my feet “bags of bones”
POST (source_id=post):
Hi all. I’ve been struggling with crippling plantar fasciitis for over a year and have tried strengthening and supportive shoes to no avail. This 4th podiatrist I saw finally understands EDS and said my feet are basically just bags of bones. 
Has anyone had any relief from custom insoles? Foot pain has seriously affected my quality of life

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[l9fe50q] (score 9, diepte 0) Bag of bones if definitely how my feet used to feel.
Nowdays not that much, but first step was to simply rest, as in avoid walking and standing on my feet until pain went away. The pain usually comes from inflammation, and I did work in the past with door to door sales, so I quit the job and stayed a few weeks most of my time in bed, and mainly getting up for needed things as cooking, grocerie buying by bike, and etc since I was living by myself.
Once rested, physio, strengthening the feet, and understanding my limitations, as in avoid walking over 10 minutes, not running, avoid standing, and etc. 
I still can't walk as much as before, but I am able to go on longer walks now, and at most rest for a day or two. 
I do use insoles as well, but my main recommendation would be to rest, understand and respect the limits of your body, and physio.
[l9f86z7] (score 7, diepte 2) I recommend trying to get massage trigger point gun if you can or have a family member or loved one massage you, it's truly surprising how much better I can walk after my partner massages my glutes, thighs and calves thoroughly. Tension in the lower half of my body impacts my ability to stand, sit and walk. Tension in my upper body ( shoulders, shoulder blade, upper back, neck etc) tends to give headaches and arm pain.
[l9g4lnq] (score 5, diepte 0) First of all, rude. 

Second of all, HAH. Not wrong I guess?

Insoles made a huge difference for me. I have the same issues. Chronic, recurrent PF that even made an ultrasound tech ask if I was okay. It took a while to find someone who understood it. He suggested a compromise. Rather than being molded exactly to my feet, they're built on custom angles. "Flat" is my natural shape and he didn't want to work against that. The fitting process sucked but it was worth it in the end.
[l9f7gys] (score 4, diepte 0) I got horrible foot pain (not diagnosed, I do have an ed diagnosis to be clear just not foot one other then the piezogenic papules, something else is going on)



I found ergofoot slippers on Amazon and they have amazing arch support it's very firm foam. I'm a bigger lady and they don't collapse or stop supporting me after a day of wearing them.



I can actively be having what feels like a foot cramp and my hip being out and I'll put them on and my pain goes down noticably even if not the entire way


You said you already tried shoes though :(


Do you have severe painful muscle tension in your gluteal muscles, thighs or calves by any chance?
[l9ghtvv] (score 4, diepte 0) Dude, I put no fat on my feet. Even 30-40 lbs. heavier I never had any fat there. My body just doesn't lay it down there. IT makes my feet look like skeleton feet and I can't even wear slides without being in so much pain. I laughed when I saw your title. Like, yep, seems correct.
[l9g6x10] (score 3, diepte 3 OP) Very floppy hypermobile feet that squish when I stand up. Also lots of soft tissue
[l9gmhn5] (score 3, diepte 0) I've worn custom orthotics since I was a kid.
I learned a lot of KT tape support but it's important you be careful with removing it to not tear your skin.
This January, and be forewarned, not a happy ending here, I thought I was dealing with my usual pronation weak ankles pain....nope, finally got to a podiatrist by March, my ligaments were torn in half, complete tear. So I had to do the surgery. It's been awful. 4 weeks bed rest, and it'll be months of PT..... the only hopeful part is Dr put an artificial ligament support so I'm hoping I will have "normal" feet finally in my life. I can't begin the pain of recovery at first. 2.5 months post op I'm starting to not have to live around it as much.
[l9hav9t] (score 3, diepte 0) Yes, but they had to be made from plaster casts - any of the other moulding methods didn't work because the bones of my feet just collapse so then the "support" doesn't actually support. AFO's can sometimes be helpful too, but make sure you have a good physio for exercises if you get them to help prevent muscle atrophy.
[l9f7vkp] (score 2, diepte 1 OP) Yep lots of muscle knots , I’m doing a lower body strengthening program so they are often fatigued. Thanks for the info on the slippers; I’ll have a look!
[l9f9ji9] (score 2, diepte 4) I hope you find some good answers from people who are more educated about your specific topic than I am <3 good luck
[l9g3oag] (score 2, diepte 1 OP) Soft, squishy and no structure . Like bones in a bag I guess
[l9g4urb] (score 2, diepte 1 OP) Glad you found something that worked for you! Gives me hope haha
[l9grkbi] (score 2, diepte 0) I've had plantar fasciitis pain since I was about 9, been wearing custom insoles since then and I really notice a difference in pain if I wear shoes that don't fit them for a few days. For me they also help my ankles and knees stay in the right position so I roll my ankles less often. I've had lots of moulds taken of my feet over the years but as an adult you really only need one mould taken and the insoles can last years if you get the right density. They can take a little while to get used to (are uncomfortable/painful for the first week or so) but really help my feet just be in a more "natural"/restful state instead of jiggling about in my shoes trying to stay upright.
[l9h4sbm] (score 2, diepte 0) Hoka shoes. Expensive but it made the plantar fasciitis not as bad. Still kicks in after a few miles. But not insanely like most shoes
[l9h6j2n] (score 2, diepte 0) I got stay-pegs (i think they were called) put in both feet it was life changing. Went from tons of pain and poor foot positioning to having essentially perfect gait.
[l9holhq] (score 2, diepte 0) I was just told I have like no fat padding left and should talk to my foot doctor about a fat pad transfer. Mind blown
[l9hotjh] (score 2, diepte 0) On topic: very much second (or third or fourth) on the insoles! They help a lot.


Slightly off topic: during my genetic examination they told me the same but then on my hands, and they said it was "a bag of carrots". She even made her colleague feel too (with my permission!) because she'd heard the phrase but never actually felt the thing it described. They were very enthusiastic over my bag-of-carrots-hands. Happy to have made their day I suppose?
[l9j5w3l] (score 2, diepte 1 OP) Carrots and bones here too haha
[l9j6ok0] (score 2, diepte 2) Tbh I find it very fitting. I'd never heard if before but went "huh. That's accurate." They left my feet in peace and quiet though, they do feel way less carrot-y
[l9j33kx] (score 2, diepte 0) Same for me, my dad, others from his family. My nickname in middle school was bag o bones. But it really is difficult with feet. I have worn plenty of orthotics made for my feet and I mostly wear Brooks & New Balance. I have easy on and off "house shoes" with gel Insoles. I can't wear sooooooo many shoes. I love heels but that a pretty obvious no can do. The heels of my feet are basically bones with skin covering them. I also have very long narrow toes.  I had surgery on my feet in my teens, it helped for a while but it didn't hold. My current pod only advises orthotics as she says "People like you have very malleable feet, surgery won't hold".  But yes to answer your question, very boney, very long, and hypermobile.
[l9jsrsy] (score 2, diepte 0) Didn't get my hEDS diagnosis until recently at 46 but I have had foot issues my whole life.  I have been wearing custom orthotics for 30 years now.  They help wonders. My podiatrist, when I was young, told me my tendons were very loose.  I've had 4 bunion surgeries already because of it.
[l9f6d6z] (score 1, diepte 0) Hi /u/Particular_Bath8869,

It looks like you are looking for information on how common something is in individuals with EDS or related conditions. If you are looking for information/data on how common a particular symptom or condition is with EDS (or any of its comorbidities), or whether there is any connection at all—it is always best to ask for links to reputable studies or websites, instead of or in addition to personal experiences. Without studies, it is almost impossible to determine the prevalence or incidence of something with EDS, especially when compared to asking for anecdotal experiences on the internet. 

"DAE posts" and other such posts tend to create or encourage illusory correlations (i.e., a sense of connection where there may not be one) due to the fact that people who do experience what is being asked about are more likely to reply than those who do not. Personal experiences are or can be valuable regardless of the aforementioned, but please keep in mind that not everything shared is a sign of EDS, and many shared experiences might be completely unrelated to EDS. 

This is an automated message. If the contents of this message do not apply to your post, please ignore them. Thank you!

[Please check out the wiki](/r/ehlersdanlos/wiki/index/) or the links in the sidebar for resources and information on EDS, seeking a diagnosis, and more.  

*I am a bot, and this action was performed automatically. Please [contact the moderators of this subreddit](/message/compose/?to=/r/ehlersdanlos) if you have any questions or concerns.*
[l9f8hnh] (score 1, diepte 3 OP) Thanks so much
[l9g4xbi] (score 1, diepte 2) Oh, I was trying to figure out if I had the same thing. Is he referring to your skin or extra fatty tissue because I don't see how your foot bones could have no structure? I have very slim flat feet with thin skin, but my foot has structure.
[l9houet] (score 1, diepte 1) I use the term “hamburger meat” for my feet
[l9j5q7s] (score 1, diepte 1 OP) All the best for your healing ❤️‍🩹
[l9j5z7s] (score 1, diepte 1 OP) Glad you found something that works for you
[l9j65mx] (score 1, diepte 1 OP) Thanks for the info
[l9j2p69] (score 1, diepte 0) Custom insoles messed up my feet bad. I only wore them for a month or so, and it took 6 months to recover. I just use superfeet now.
[l9g142y] (score 0, diepte 0) Why would he call your feet a bag of bones?.
[l9gncea] (score 0, diepte 0) Your podiatrist should take a mold of your feet and create custom orthotics. These have been a game changer for me—that and giving up my flip flops and Chuck Taylor’s.

=== THREAD 1jfjzzv ===
SUBREDDIT: r/ehlersdanlos
DATUM: 2025-03-20  SCORE: 5  REACTIES: 31
TITEL: Caveats for plantar fasciitis treatment for zebras?
POST (source_id=post):
Hello,   
My autistic teen daughter has a lot of foot pain even with custom-made insoles and supportive shoes.  
I will make her an appointment with a foot specialist, but I have been disappointed by how little medical professionals know about EDS or CTDs.   
My question for you is this:   
From your own experience, if we get "standard" recommendations for treatment for plantar fasciitis (which is what I expect will happen), is there anything that my daughter should either NOT do, or do with great care? For example, the achilles stretch or hamstring stretch?  
I really feel like we are having to figure this out on our own, which is daunting.

Thank you.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[mirjivu] (score 9, diepte 0) If you can, look for a podiatrist and a PT that specialize in hyper mobility or Eds. 

My absolutely non medical, just have spent a lot of time as a patient and as an athlete, hunch is that there’s probably a mechanical issue elsewhere that needs addressing. Perhaps a hyper mobile knee that’s causing a calf to overwork and be too tight that in turn is pulling on the fascia (again, not a diagnosis just a random chain example). If I were going in, I’d ask them to evaluate the areas above and below as well just to make sure its considered. 

You’re right that stretching doesn’t usually do us a lot of good, and can make things worse. I’d reiterate that if the provider isn’t familiar with hypermobility and ask for complimentary strengthening exercises. And if you have bandwidth, do a search on google scholar for a paper on the topic that could help educate a provider who’s unfamiliar but willing to learn. (I did a very quick search and didn’t find anything super credible, but I suspect 5-10 minutes of searching would turn something up)

My personal experience was wearing a night splint is what finally fixed it for me. But I was in my early 20s, undiagnosed, and still an athlete so it’s hard to say if I was symptomatic or not - this may have just been run of the mill refusal to wear proper shoes on my commute bc I cared more about being fashionable. It was so long ago I don’t trust my memory on that. I truly don’t know if that would be a good choice here, but know it’s a common one for non-EDS folks.
[mis2agh] (score 6, diepte 0) This is purely personal experience, I fixed mine using footwear and never being barefoot 😭. I was plagued with it for years. Tried and failed with orthotics and physio exercises. I have found prevention is the only thing that works for me- I wear crocs at home and then only good trail or walking runners (altra, inov8, Merrill) other times
[mirjjp6] (score 3, diepte 0) Hi! I have mild Eds - one year I had plantar fasciitis that was terrible, nothing worked until I went to a podiatrist who did a red light laser therapy. It took about a week and a half before I could step in the morning without flinching/almost collapsing in pain, so it wasn’t an immediate result but I have to say after each session I noticed improvement   Before that i tried stretches, boots, ibuprofen, ice, heat etc. I’m a pharmacist so I was really suspect of the red light working, but here I am years later with a sprained foot and again it’s the only thing that helped.
[mita61l] (score 3, diepte 1) I have lipoedema as well as EDS so my thighs, butt & stomach are huge but I can squat with my heels down. It's taken a bunch of work and if I don't keep doing it then my ankles get tight & it's harder but I just have my feet wider apart to make room for my thighs and belly.
[mirrzur] (score 2, diepte 1 OP) Wow. Thank you. I'm fairly certain that I would never have come across that treatment option without your suggestion.
[mit4uga] (score 2, diepte 1) I second these foot wear brand! You want something with the best sole
[mis5j4o] (score 2, diepte 0) I've had recurring issues with plantar fasciitis. Tried all the rolling a frozen water bottle under my feet. I'm also autistic and night splints were sensory hell for me.

The things that have helped me the most:

1) I now always have a bed with some kinda footboard. Right now it's a pillow wedged between the foot of the bed and my wall. I'm a side sleeper, and I wedge a foot in between the mattress and pillow. When I roll over, I switch feet. This acts sort of like a night splint,but also helps stabilize my whole leg when I sleep.

2) PT for ankle stabilization.

3) strengthening the muscles that lift the inner arch. (In my case, this meant PT for my tibialis anterior: https://www.physio-pedia.com/Tibialis_Anterior)

I also had a torn proximal hamstring that was throwing off my gait. (Misdiagnosed as "just" SI joint dysfunction for years. But TBF, the symptoms do overlap.) Hopefully your daughter isn't dealing with something like that, but given your other comments it does sound like it's worth getting a second opinion on her knee pain.

Ive personally had much better luck with PMNR specialists than orthopedists. A lot of orthos who know about EDS are highly specialized surgeons, so they really only look at the one joint they treat. PMNR specialists seem to be a little better at looking at how anatomy in one part of your body affects everything else.
[mis69p3] (score 2, diepte 1) Just also wanted to add that as an Autistic person with hEDS, I've got reduced proprioception (sense of where my body is in space). Stomping my feet when I walk provides a lot if proprioceptive input, but is also painful over time. Worth checking if this is something your daughter is maybe doing too?

I also make sure to do my foot and ankle exercises in bare feet, because it gives me better proprioceptive input. And I find it's easier not to accidentally hyperextend. I wear supportive shoes the rest of the time

If it turns out that your daughter also has poor proprioception, it's worth letting any PT know. There are modifications one can make to exercises so it's easier for your brain to tell where your body is, and not hyperextend things quite so much.
[mis61uc] (score 2, diepte 0) Wearing minimalist shoes. If I wear normal shoes now afterwards my feet hurt SO MUCH
[mis9v35] (score 2, diepte 0) I have mild hEDS and progressive plantar fasciitis and some things I've noticed over the years
1) Standard insoles that put support under arch make it worse unless accompanied by strong ankle and heel support.  My golden combo is hiking boots that fit SNUG around the ankle and TONS of extra room in the toe box, Dr Scholl's PF insoles and sometimes vetwrap around the ankle.  I still need to elevate them often.   I also really like motion control running shoes for every day wear.  They are pricey but last a long time.  You can get them at dicks sporting goods now. 
2) DO the stretches and the exercises.  I actually have to stretch more as I age, because it's the uneven tightness that causes the most pain.  The muscles on the front of your leg and foot have to be strong, you do have to stretch out your Achilles tendon, solius etc.  The biggest thing is that you stretch after your exercise or when you're done for the day before you go to bed, not in the morning and not just before exercise.  Do dynamic stretching before exercising, which is going through your range of motion slowly and carefully and making sure you exercise a whole range of motion and not overdo any one particular exercise.  If you squat down you should be able to put your heels on the ground (I can't anymore because I'm too fat in my legs lol) 
3) Epsom salt poultices are your friend.  Soaks are nice but the poultice does the  most for inflammation.   
4) self massage, learn to put the joints where they need to be with manual adjustment. 


This is my own personal observations about ME, not medical advice and everyone is different.
[mitjbiq] (score 2, diepte 3) Thanks. We have a big bath that helps a lot with my joint pain & I've put a lot of work in to stay strong enough & mobile enough to be able to get in & out of it. 15 years ago I could barely stand up from my chair. Things went backwards again when I had spinal surgery & covid turning up meant the hospitals and physio shut down during my rehab. Taken me 5 years to mostly get back to where I was.
[mitkf2s] (score 2, diepte 4) Oh goodness that took a lot of strength! Covid kicked my butt, I'm still not back and it's been a few years.    Big bath makes a HUGE difference!  I can't soak in our tub so no Epsom soaks like I used to do but the hot tub is GREAT for de-swelling.  Best drink purchase ever.
[misb5gn] (score 2, diepte 0) Doing the stretches damaged my Achilles tendon and it’s never been the same again over ten years (and many rounds of physio/podiatry/rehab programs) later. I used to be able to (apparently) stretch my muscles without it overly stretching my ligaments, tendons, etc. I seem to have lost that ability sometime in my mid- to late 20s.
[mit52aq] (score 2, diepte 0) I only know about it from what my mom went through. She ended up in a boot and in pt. Pt helping the most. At least it’s only of these things that comes and goes so it’s not an all the time thing at least. 
I did see this recently and wondered if it might help
https://www.kttape.com/products/kt-health-plantar-fasciitis-tape
[mith8da] (score 2, diepte 2) No problem, I don’t know how well it works but makes sense in theory. I use KT Tape on my knees all the time and it works great. I’m very glad we live in the era of KT Tape!
[mitb6so] (score 2, diepte 0) I get the foot pain when my calves & hamstrings are tight. And tight is relative. I could still reach the ground fine when bending forward so was told my hamstrings were fine but if I don't do the dynamic hamstring stretches regularly then the pain comes back. I have to do them laying down in a way that supports my lower back or that goes out.

I also get foot pain from the small bones in my feet shifting around haven't found a way to stop that yet.
[miu1rj4] (score 2, diepte 0) From what I understand, cortisone shots are very bad for us. Research it before you agree to something like that. I found that taping my foot to take the burden off of my tendon was the best way to heal it quickly. I also never allow my feet to walk a step without my orthopaedics on. PF sucks!
[miux5x3] (score 2, diepte 2) No. I learned it from my physiotherapist. You take a piece of tape and place it across the ball of your foot, then tape around your heel, anchoring it to the tape on the ball of your foot. Then you finish taping it in towards the centre of your foot until it's basically like a cast of just the bottom of your foot. It would often last me 2 days. Icing it was also very helpful, although it hurt like crazy. I hope I described it well enough?  There is probably YouTubes showing it. I just learned this pre-internet lol.
[mj46ofb] (score 2, diepte 3 OP) Thank you.
[miy32k0] (score 2, diepte 0) Yeah, we don't usually get actual plantar fasciitis. Our feet are hypermobile, and it causes pain. 

Find a physical therapist locally who is knowledgeable about hypermobility, or look for resources online. There are a lot of physical therapists with EDS making content now. Watch your daughter while she is doing the exercises and make sure her form is perfect. Slower, fewer reps with perfect form are way more valuable than many reps with bad form for us.
[mirhhzx] (score 1, diepte 0) commenting and saving, i need to know too. my plantar fasciitis hasn't fully fixed itself in the last 3 years 😅. it's been pretty bad.
[mirrtap] (score 1, diepte 1 OP) I'm sorry to hear that. Plantar fasciitis is tenacious.   
Just wondering: do you have an opinion on silicone toe spreaders?
[misbueo] (score 1, diepte 2) it's pretty much fine if i'm barefoot, and i only really wear shoes when i go outside, and try to stick to ones that don't flare it up badly. it's not THAT bad anymore, thankfully. i had one summer where i couldn't wear anything but flip flops 😅
[mirrm16] (score 1, diepte 1 OP) Thanks for your reply. There is some good solid advice in there.    
There is indeed a good chance that the pain could stem from her knees, since her knees also hurt.   
In fact, the pain did start there. The doctor always blamed it on growing pains.   
But then again, she does have flat feet, so suspecting plantar fasciitis is also reasonable.  
We're going to have another look at her shoes--I don't think that they are all supportive.  
  
 What kind of night splint were you wearing, and would you still wear one today now that you know that you have EDS?  


Any opinion on silicone toe spreaders?
[mj491eu] (score 1, diepte 3 OP) Thank you. That is encouraging what you write, because the new PT, despite not seeming to be aware of CTDs or hypermobility, does appear to be operating under the hypothesis of incorrect tracking and not a muscle imbalance (as I had feared going in).

I am thinking that the PT might be helpful for the knees/hips and low back, but we might need to treat the feet separately, which is ok. Anything to get relief.
[mis5p5v] (score 1, diepte 2) After that plantar fasciitis treatment I do! I have the mitopro. I like it but it’s no where near the effectiveness of the medical grade laser at the office.
[mj49aw4] (score 1, diepte 3 OP) Oh, excellent, good to know. Any tips on selecting a product?
[mitgyay] (score 1, diepte 2) Excellent!  Lipoedema is not fun, but the fact that you still have strength and mobility enough is excellent!
[misot0p] (score 1, diepte 0) I have hEDS and have recently been battling severe plantar fasciitis for over a year now.  I have been to three different PT's and finally found one that is EDS knowledgeable and it made a world of difference.   The other two PT's were too aggressive with the exercises and I ended up regressing each time.  Once I found the EDS PT, I made more progress in two months than the last six with the others.  

A few things that made a huge difference in improving PF for me; strengthen, strengthen, strengthen!!!  Literally as simple as balancing on one foot for 45 seconds several times a day.  Then lots of calf raises.  PF isn't just in the foot.  It's all the muscles and tendons through the calf and ankle that affect it. Acupuncture and manual therapy focused on the calf/ankle/foot is what finally got it to calm down for me.  I would also suggest focusing on exercises that connect the big toe to the ground to get the foot to plant properly.  Once I retrained my brain to put pressure on the big toe, I started making more progress.  Also, if she can tolerate it, maybe try dry needling to release some of the tighter calf muscles that stretching will not work on.

I've learned that PF is highly individualized and once I started exploring movement in my ankle and foot that felt good to me, coupled with the EDS PT I was able to get relief.  Hoping you find something that works for your daughter!
[mit1iar] (score 1, diepte 0) Get the orthopedic inserts asap.  There is a cascade of issues that come from not having supportive orthotics.  Back, shoulders. Etc.  

I got my inserts at a regular Ortho and they work.  They made a huge difference. Don't try to find the perfect doctor before you treat it. Get it treated and upgrade your doctor if you find a better one. But leaving it untreated to find the right doctor is a bad idea.
[mitf9ee] (score 1, diepte 1 OP) Thank you, but she has expensive custom-made orthotics and they are rather new.   
In fact, the professional who made them is the only professional I have found so far who has experience with EDS.
[mitfmsy] (score 1, diepte 1 OP) Thanks for that. I hadn't really thought about taping her feet. I just ordered tape so that we can start taping her knees.
[miutt9i] (score 1, diepte 1 OP) What does taping it look like for you? Did you watch a youtube video for guidance?
[miuxaij] (score 0, diepte 2) Sorry for the meandering reply, glad it was helpful! Also probably important to note that while my pain can be incredibly debilitating and I’m prone to joints not staying where they should, I suspect I’m on the milder side of symptomatic. Most of the time I can adapt by using bracing, mobility aids like a cane, and pacing. A lot of people in my life might not know I have a disability if I weren’t also advocating for improved accessibility. So take all of my experience with a grain of salt if your daughter’s experience is different. 

Knowing next to nothing about your daughter I think plantar fasciitis is probably reasonable too! It’s common for a lot of folks, especially flat feet. Only suggested the mechanics piece bc I find that for my body it’s never just one thing when I have lingering pain. 

Re splint, I just used a basic one from the drug store that looks like a knee high sock with the strap that velcros to your shin. I honestly don’t know what I would do today. I’m fortunate to have a great care team thats knowledgeable about EDS and hypermobile bodies who has also been incredible at helping me learn about my body. With that knowledge, if I didn’t have the ability to get in to see a provider and I was in a lot of pain that didn’t seem like it was stemming from somewhere else, I would probably give it a go and see if it felt better or worse. I would also probably do the rolling on a lacrosse ball or ice ball treatment bc I know my body responds well to gentle myofacial massage (pretty commonly suggested on YouTube etc if you want a video)

I don’t know much about toe spreaders :/ sorry I can’t be more helpful on that! 

FWIW, my knee started hurting around 12 and I also got the growing pain run around + being a young athlete PT had me working on a muscle imbalance. I realized literally today that my pain then was very similar to my pain now when my knee isn’t tracking correctly. 

If I didn’t have EDS I’d suspect the current pain is run of the mill muscle imbalance so that made sense as a diagnosis back then. Now I know it’s probably that + compensating bc of stretchy ligaments so what fatigues another person can take out my body in half the time + need to do a mental body scan and see if anything else might be a little off and be asking for support or tlc.

=== THREAD 86g514 ===
SUBREDDIT: r/goodyearwelt
DATUM: 2018-03-22  SCORE: 103  REACTIES: 30
TITEL: Waxed flesh out of the box (and on feet) - 1035 is my favorite Viberg last.
POST (source_id=post):
(geen tekst)

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[dw4vt80] (score 8, diepte 0) Seriously, the 1035s are comfier than my Indy Boots, and that’s saying something. I’ve got the brown waxed flesh, though, and now I’m tempted to get black ones too. They look great
[dw4sh98] (score 6, diepte 1 OP) To me, the 1035 last is just a tad shorter and rounder in the toe over the 2030.  I think because of this it fits my foot better. 

I like the 2030 on other folks but, it’s just not for me.
[dw56roa] (score 5, diepte 1) Have you asked them? And it’s possible a 13 works for you. Viberg lasts run huge.
[dw4szux] (score 3, diepte 1) I found I can go a half size down in the 1035 because it's not as narrow in the toe which just creates a better fitting boot all the way around for me
[dw4tg2m] (score 3, diepte 0) I wanted these bad, but no 9s :( I will say I'm more than pleased with my Olive ones however. Its one of the few boots I thought looked just as good in person as it did in the color corrected photographs on the internet. Thay being said, if these are 9 then you want to get rid of them hit me up!
[dw4tc58] (score 2, diepte 3) Yup.
[dw5128i] (score 2, diepte 1) It's a more anatomically correct shaped last thst fits my foot better than the 2030 and still looks awesome.
[dw53rke] (score 2, diepte 3) 11.5 in the 1035 and a 12 in 2030. I could squeeze into the 11.5 2030 in thin socks and it's be tight, but I never wear thin socks with boots.
[dw51029] (score 2, diepte 2) I got the naturals and totally agree with you on the fit. It's incredible. These look awesome and I can't wait to see the black waxed flesh age!
[dw54f9d] (score 2, diepte 1 OP) I remember these pictures, it’s the moment I decided “yep, definitely getting the black waxed right now”.  

I tried to like the 2030 (bought and sold 2 pairs), but I felt just like you mentioned.  Even though they fit ok, there was just too much room at the toe for me. 

I hope Viberg plans more with the 1035.
[dw55zg8] (score 2, diepte 3 OP) Yes! This happens to me too, I just figured it was my thin feet.
  
I doesn't bother me at all though.  On their website, I noticed this even happens on their stock photos.
[dw4s5os] (score 1, diepte 0) Why do you like the 1035 > 2030?
[dw4t6nj] (score 1, diepte 2) Gotcha. Half size down from 2030 right?
[dw4u1d2] (score 1, diepte 4 OP) I’ve read that people go half down from 2030 but, there’s just no way I could do that.

I don’t think the arch length would be right for me - however - I am already sizing down a full size from Brannock anyway (10D), due to thin, low volume feet.  

Everyone is different but, I wear a 9 in 1035 and 2030, with the 1035 fitting noticeably better.
[dw4uodn] (score 1, diepte 5) Man where did you get the browns in a 9?! I looked like everyday at viberg.com for those bad boys!
[dw4uqga] (score 1, diepte 6 OP) Haha. I was quick! I signed up for the email notification and bought them the same day (last week sometime).
[dw4ut3c] (score 1, diepte 7) Daaaaaaamn yoooouuuuuu!
[dx8n8wl] (score 1, diepte 8 OP) Hey man, I’m going to sell my brown waxed flesh Vibergs (size 9).  Thought I’d let you know first - I’ll let them go for a good price. 

Send me a DM if you’re interested!
[dxneoow] (score 1, diepte 9) What ya looking to get for em? And how come your selling em, they are such a good looking boot. Speaking of, got any current condition pics?
[dw53hxi] (score 1, diepte 2) You do the half down from 2030 too?
[dw5jt0o] (score 1, diepte 4) Cool, and you’re a 12.5 brannock?
[dw5mkir] (score 1, diepte 5) Between a 12 and 12.5. I wear an 11.5 barrie with thin to medium socks. I'd say I'm closer to 12, though. Division road recommends the same size for 1035 as they do for the 2030, and they know what they're doing.
[dw4zezn] (score 1, diepte 1 OP) I was worried the brown and black were going to be too similar because of the stock photos but, that’s not the case. 

I got the black pair first and love them. I’m hoping the natural restocks in my size!
[dw50ys9] (score 1, diepte 0) Got any pics of the side profile?
[dw529gq] (score 1, diepte 0) I wish there was a place I could try on the 1035 last.
[dw53zn0] (score 1, diepte 0) I agree with the [1035 being a hair shorter than the 2030](https://imgur.com/a/V0hlE) (pictures compare black waxed flesh with brown kudu, size 8.5 for each)

That being said, the 2030 last seems to squish my pinky toe...I find myself not wearing it much (if ever). Part of my wants to give the 2030 another shot in a half size larger, but I'm afraid it might look too large and clownish...there's just so many more options on the 2030 last
[dw55exe] (score 1, diepte 2) glad i could inspire :)
when i lace up my 1035s all the up, i find that the facings at the top of the boot touch when i tie my laces...do you find the same thing? doesn't really affect much, i'm just sort of self-conscious about it.
[dw559qc] (score 1, diepte 0) Does viberg make any 14’s?! I hate this sub sometimes, because most of these shoemakers stop at 13. Breaks my heart.
[dw7jwri] (score 1, diepte 2) Checked out their website again, will need to go and get measured.
[dwc3uwp] (score 1, diepte 0) Little late to this thread, but I noticed that they don't seem to be lined, nor do they seem to have a traditional wrap of leather around the inside top of the throat that unlined Vibergs usually have.  Does this make the top of the boot feel flimsy at all?  

Either way they look great.
[dwchkjh] (score 1, diepte 1 OP) It doesn’t feel flimsy or any sense of lacking structure at all to me. 

I did notice the lining like you mentioned but, for some reason it doesn’t seem to matter in this make up. 

These are starting to break in and they are very, very comfortable.
[dwckbg1] (score 1, diepte 2) Awesome. Yeah it looks like it’s Essex leather, in which case that inside would be super soft given that it’s flesh-out.

