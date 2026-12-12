# Label-batch batch_0272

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
Schrijf het resultaat naar `batch_0272.labels.json` in dezelfde map, als JSON-lijst:
`[{"post_id": "...", "label": {...ThreadLabel...}}, ...]`, één item per thread
(3 threads: vs29s9, 1wxnjr9, tqjggv).
Importeer daarna met: `python -m vocscraper import-labels`

=== THREAD vs29s9 ===
SUBREDDIT: r/hiking
DATUM: 2022-07-05  SCORE: 21  REACTIES: 51
TITEL: I have Plantar Fasciitis, but there are more peaks I want to bag! What do I do??? :-(
POST (source_id=post):
I did a couple of 14-18 mile day hikes with 5,000 ft elevation gain over a span of 3 days. I wake up with pain in my arches and heels that subside throughout the day, but I can feel the pain when I walk upwards of a few miles.

What do y'all do to treat it? Definitely, gonna try to shed some weight for starters. I want to keep hiking, but I read that continued use can exacerbate the condition.

HELP! I am itching to get back on the trails!!!!!

Edit: BTW I've been wearing the same pair of Columbia hiking boots for about 2 years now. Socks may vary from hiking socks to thinner running socks.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[ieyp0p9] (score 27, diepte 0) PF is usually a *symptom* of something else, and what causes my PF might not be the same thing that causes your PF, so treatment can be tricky.

That said, if you're feeling the pain most in the morning (rather than during/after activity), that tells me it's probably the result of too-tight calf muscles, and a vicious cycle of the pain causing the muscles to tighten up, which results in more pain the next day, etc. 

When I had a similar thing, here's what worked for me:

1. Calf stretches before activity (usually the classic runner's calf stretch, but google "soleus stretch" for more)
2. Sleeping with a night splint until the AM pain went away ([this is the one I used](https://www.amazon.com/gp/product/B07G3DZFLF/ref=ppx_yo_dt_b_search_asin_title?ie=UTF8&psc=1), but there's a zillion, just look for one that pulls your toes upward toward your knee- not one that just stabilizes the foot)
3. Treating acute pain with a ball (I[ used this on](https://www.amazon.com/gp/product/B002QEY6NK/ref=ppx_yo_dt_b_search_asin_title?ie=UTF8&psc=1)e, but really anything around that size that won't squish when you put some weight on it will be fine)
4. Lowering pack weight (and bodyweight) to put less stress on your calves & feet
5. Strengthening your feet, legs, hips, and core so the weight and impact is more evenly distributed across your body
6. I switched to zero-drop footwear and that seemed to help a lot, but that might be more specific to my foot shape
[ieytle3] (score 17, diepte 0) Coming from a physical therapy assistant:

Your PF is very acute since you mention it happened after a few intense, long hikes, which puts you in a better position to fix it quick compared to someone who let's it go for a long time.

Seeing as you wear the same boots (don't believe the socks make a difference) I don't think you need to adjust anything there seeing as your feet have responded well over the last two years. I think your issue really stems from overuse. If your soles are worn out then you might want to get a new pair!

Freeze a plastic water bottle and roll your feet over top of it. That helps calm inflammation as well as massage the tendons. The ball idea someone gave is also good, but ice is definitely beneficial here!

Definitely do calf stretches especially when you wake up. As well as the rest of your legs. Some people sleep with their feet pointed down which keeps the arches of their feet in a shortened position. Upon standing, they instantly lengthen these tendons further worsening their PF.

My last advice, rest. It's the hardest thing to do, but PF is really hard to get to go away if you continue to exacerbating yourself.
[ieyq2k7] (score 9, diepte 1) I got plantar when I started wearing a shoe with 0 arch support.

What helped was a golf ball in alleviating the pain in the moment, and the golf ball in strengthening the plantar.

Rolling your calves and stretching your calves will help.
[iez83di] (score 6, diepte 2) It’s interesting to see how different people are and there isn’t one solution.  I was the opposite. Ran in shoes with substantial arch support, per the professional opinions and had persistent plantar. Switched to zero drop and then to sandals, haven’t had plantar in a decade.  

I use sandals with 0 arch support for most everything hiking and running unless it’s is super technical or steep. It changed everything. 

Tennis balls work wonders on the feet and back, btw.
[ieyq6lx] (score 5, diepte 1 OP) Appreciate your comment and the thought you put into it, my friend! You gave me a lot to read up on. Godspeed!
[ieyo58z] (score 4, diepte 0) Dr Scholl's plantar fasciitis insoles fixed my pain within a couple of weeks.
[ieyor91] (score 4, diepte 2) "...A couple of weeks"

"Was it immediate?"
[ieynot5] (score 3, diepte 0) Fascia fix sleeves, gel insoles( not memory foam), Acupuncture plus electrical stimulation.
[iezh0yq] (score 3, diepte 2) 100% I, along with a lot of others, developed PF during lockdown from pacing around at home without shoes on or just flat slippers. I bought some Birkenstocks to wear at home and it eventually fixed it so I take arch support seriously now.
[ieyzmse] (score 3, diepte 0) Superfeet green insoles


Put water in a small Dixie cup. Freeze. Pop bottom out and massage plantar. 

Get a therapeutic ball and roll foot on it.

Night splint.
[iez8gjo] (score 3, diepte 0) Have you ever heard of Oofos? Essentially flip flops/slides that are sold as recovery footwear. GREAT for PF and for wearing around the house too. Definitely worth looking into and seeing if there’s a running store near you or similar where you can try them on.
[iezbt0z] (score 3, diepte 0) Podiatrist here. Feel free to ask me anything.  All the info provided in prior replies is reasonable.
[iezyikj] (score 3, diepte 0) What worked for me the quickest and best was before taking the first step in the morning, I rolled a can of shaving cream under my feet (anything like that will work, it was a good size can and cold which felt good).   While you sleep the fascia gets tight and when you wake up and start walking you just start over irritating it.  No pain in about 5 days and anytime I feel a little twinge I just use the can.  Haven’t had major issue in years.
[ieypqlj] (score 2, diepte 3 OP) Hahaha... I mean, I don't know if they started hiking again right away and the pain gradually subsided for the couple of weeks. Or if they used it in everyday life for a few weeks before hiking again. Just lookin for details my dude.
[ieyqf2r] (score 2, diepte 4) I took a couple of weeks off hiking while the insoles did their job.
[ieyqide] (score 2, diepte 5 OP) Dandy. Thank you
[ieys4ry] (score 2, diepte 0) A good custom insole helps a lot. My wife had PF and got hers at a Good Feet store. It helped her a lot.
[ieytw7q] (score 2, diepte 0) For me, very rigid/stiff midsoles have been the best prevention type. If I go out there with trail runners or light hiking shoes, I'll have a much more limited range before plantar fasciitis flares up. With class B/C rigidity European hiking boots, I can actually do one-week self-supported hikes.
[ieyvao1] (score 2, diepte 0) 1) Use a tennis/lacrosse ball to roll out your arches
2) Stretch it out. Keeping your big toe planted, sit down on your heels. The goal is to have your knees on the ground, toes/balls of your feet on the ground, and touch your butt to your heel. Idk if this stretch has a name but I do it all the time
[ieyxmd7] (score 2, diepte 0) I suffered from this for a long time due to running. I got custom made orthotics for my shoes and haven’t had a problem since.
[iez9af3] (score 2, diepte 1) Came here to say that I bought a pair of Vionic flip flops that I wear around the house. My doc advised against being barefoot for long stretches on hardwood floors. After I got through the acute PF by icing/resting/ibuprofen for a few weeks, these have been a great intervention. I haven't had a flare-up in years. And, they feel so good after a long hike. Will also check out Oofos!
[if0ae99] (score 2, diepte 2) Have both OOFOS and Vionic footwear. They are comfy but TELIC shoes/flip flops are my favorite. Better arch than OOFOS. Although OOFOS were my first comfy flip flop. And yes I have a pair of TELIC for indoor and a separate pair for outdoor. LOVE LOVE LOVE my T E L I C flip flops. Check them out.
[iezs1il] (score 2, diepte 0) This may not work for everyone, but I struggled with PF for years hiking and running. About 3 years ago, I switched to minimal “barefoot style” shoes (Xero shoes for me but there are several similar brands) and it has made all the difference.  I will sometimes still tweak my arch on a rock or something but the pain is always gone within a few minutes. For me, it’s a miracle as I used to get knocked out for a week or two at a time.

Also, dropping heavy hiking boots for lightweight trail shoes was a game-changer.  It may not be for everyone but for me it’s been amazing.
[if00nkm] (score 2, diepte 0) Use roller massager and stretch foot/tendons in the morning.
[ieyq466] (score 1, diepte 1 OP) Ohhh thank you. I didn't know there was a difference between the gel vs memory foam. Gonna look into the other stuff you mentioned too.
[ieyqbym] (score 1, diepte 4) Take care of yourself OP.
[if0jjkg] (score 1, diepte 1) I second this. The arch support is the key to relieve the pain. It will eventually go away. I refuse to go anywhere without wearing insoles.
[if2fjym] (score 1, diepte 3) So the full story is that I've been running in 8-10mm drop shoes for years.
Then I bough zero drop trail running shoes without an arch support (i didn't know about transition periods).

So i just did a 20km run in them, and boy, oh boy was I in for a surprise🥵
[if2fbv2] (score 1, diepte 3) I think you should try and strengthen you legs by walking barefoot from time to time or shoes with no arch support.

Because I think arch support shoes is what weakened my feet 🥴
[ieyztn5] (score 1, diepte 1) In the same light as the original suggestion here (who sounds like they might have more experience with this than I), I’d suggest some of the [Knees Over Toes Guy Zero Program](https://www.amazon.com/Knee-Ability-Zero-Ben-Patrick/dp/B09KNGDYGL/ref=nodl_?dplnkId=6f0eaf72-e80e-4d70-a2b7-a796eae403fc). 

Of course, I’m not a doc and have minimal experience with PF but if calf tightness is the problem then this should help you unlock mobility through a progressive strengthening program.
[if01hjf] (score 1, diepte 1) Never go to the good feet store. They scam old people out of their money.
[if01rop] (score 1, diepte 2) Dammit! I’m an old person! I’ve been scammed!
[ieyuwt4] (score 1, diepte 0) Go to a podiatrist and get fitted for inserts. My feet didn't actually require the custom expensive ones, just some generic $50 ones that I can then replace with internet vendors.

The pain subsides during the day because the fascia are torn. It's worse in the morning because it heals overnight then you reinjure it by putting weight on it (my podiatrist said it's similar to pulling scabs off)

How many miles do you have on your boots? Roughly? Depending on the terrain, you may need to replace those because the bottoms wear out causing more of the impact to be absorbed by the fascia. But don't get new ones until you get fitted for the inserts. I have a pair of running shoes that have the correct arch support without the inserts, so you may not need them in every pair of shoes.

Stretch. Stretch. NO REALLY. STRETCH. Calf stretches should be a minimum of 30 seconds each leg 3-4x a day. Quads too because if the muscles are tight throughout the leg it pulls on the tendons down lower.

If you're a belly sleeper, try as much as you can to sleep on your side. If you belly sleep, your toes point, shortening the fascia as it's trying to repair itself. I'm a side sleeper but I use a soft ankle braces to keep my feet in a more flexed position. Cheaper than the boot the doc would give you.
[iez0gh1] (score 1, diepte 0) 3 steps got me fixed in 2 weeks while Ironman training via a Physical Therapist: massage your arches before you get out of bed (the arch contracts at night while sleeping/not loaded so most likely to stress in morning, hand massage or have a tennis ball or similar on the floor to roll your arch over for several mins).  Never walk barefooted on hard surfaces especially getting out of bed( I bought some Adidas slip on soccer sandals w arch support and kept right by my bed so I could immediately put on in the morning) Find some arch inserts for your shoes (I used New Balance Inserts w “arch support”.    2 more:   After hikes/runs use a frozen water bottle to roll your arch over (similar to tennis ball) and be careful on switching shoe brands if you have a shoe that works as they have different arch support characteristics (inserts can negate this issue)
[iggnms6] (score 1, diepte 3) Oofos are life! Mine are worn out though and I’m on my feet all day and walk around barefoot too much… 

I’ll have to check out Telic!
[iezav1g] (score 1, diepte 0) Hi there! I outfit hikers and backpackers at REI, and I’ve heard a lot of hikers who are in your exact scenario. You should look into Hoka’s Anacapa Mid GTX boots. Hoka’s tennis shoes are built for people with plantar fasciitis, and they’ve aimed to cater to that in their hiking boots as well. GORE-TEX waterproofing allows for durable, breathable waterproofing over nubuck leather, and their Vibram rubber soles last FOREVER. They also have something called a “meta rocker” implemented which keeps you off of your heels as much. Really great boots. Also try hiking insoles if you’re looking for a little extra support. If you’re in the US, any local REI should be able to outfit you to your needs– I know it’s been a lifesaver for me a couple times. I’d also be happy to help if you have any questions!
[iezazhq] (score 1, diepte 0) Arch supports and thick socks help mine.
[jbzsrg2] (score 1, diepte 1) Zero support shoes (“barefoot” shoes)… yes or no? I’ve been dealing with PF for more than 6 months now, wearing custom orthotics and doing countless daily exercises and stretches, and nothing has helped. So I’m ready to think outside the box 😅
[iezl07r] (score 1, diepte 0) Walk barefoot on uneven terrain more often. Plantar fasciitis is one of those things that happen when we get older and inactive. Throughout the day and first thing in the morning  do simple exercises like calf raises. There are a million videos from physical therapists about this. 

Relying on supportive boots and insoles is one method of dealing but I think if your feet are weak, they need to be get stronger.
[iezni5u] (score 1, diepte 0) Check this video out:
https://youtu.be/gkImPA_R7uI
[iezq1sb] (score 1, diepte 0) I cured my PF in three days following a tip from an NFL wide receiver friend of mine… Every day, twice a day, I filled up a 5 gallon Home Depot bucket with ice and water placed at the foot of my bed. Then I stuck my feet in there, and laid down and waited. Waited past the part where it tingles and hurts all the way until my feet were just completely numb. Three days of that and a year of PF was gone, never to return.
[iezro7h] (score 1, diepte 0) After I developed PF I got custom orthotics and threw out my converse. I wear supportive shoes and orthotics all the time now, not just on the trail. Can't emphasize good footwear enough.
[iezs6gq] (score 1, diepte 0) I have a different foot issue, Morton's neuroma/metatarsalgia, due to overdoing it hiking in less than ideal boots with less than ideal insoles. First thing is, the insoles that come with the boot are not gonna be great for long term, even if the boot is quality. I recommend [treadlabs](https://treadlabs.com/) insoles because they are more customizable and longer lasting than drugstore brands (like Dr schools etc) but a fraction of the price of custom orthotics. They are also million mile guaranteed. I buy the pain relief ones, which have made a world of difference. They're specifically designed to address issues like plantar fascitis.

The other thing is the boot itself. Depending on how many miles you put on them, 2 years may be as long as they keep their shape and supportability. I hike about 15-20 miles a week on average and my podiatrist has me in new boots at the start of every summer season.

And then, there's also the stretching, physical therapy, etc that others have recommended. Makes a huge difference. Lastly, get some supportive slippers/house shoes and try not to go barefoot until your plantar fascitis flare is long gone.

Hope this helps and happy hiking!
[iezv25a] (score 1, diepte 0) Ooo I’ve had the same issue. Some things I have found helpful are custom orthotics. I wear them only in my hiking books but that made a world of difference. The other is sleeping with a small brace on the foot that keeps it 90 degrees throughout the night. I used to have one of those giant boots but it was not comfortable and so clunky so I stopped using it. However the pain stayed so I found this much smaller brace that can be slept in and is small and light enough to even bring backpacking! Finding that brace really helped with recovery and getting rid of that pain that feels like you have a nail in your heel every time you step. Also one I’ve heard from friends is have a zero drop shoe to wear during the day. Hope this pain goes away and you can get back out on the trails!
[iezze19] (score 1, diepte 0) I have dealt with this before. These tools were super helpful.  


1. Lacrosse and golf ball: Use different size sports balls to massage out the bottom of your feet.  

2. I bought one of those blue wheel stretch tools, which has helped tremendously. Usually, PF is an issue with your calves being too tight so this opens it up. Using a wall works just as well.
3. Superfeet insoles: Helps you plant differently on your feet. Since I started using them for running and hiking, I have never dealt with PF issues again. Buy one pair and they last a long time.
[if0ck7k] (score 1, diepte 0) Rest, Pedag insoles and a roller helped mine.

https://pedagusa.com/shop-all/#
[if0xsfq] (score 1, diepte 0) If you can’t afford orthopedic insoles, try Sole insoles
[if2hbnn] (score 1, diepte 0) PF is awful you have my sympathies. Sadly it’s not easy to cure as you’re constantly impacting the injury site every time you move. 

Here’s a few things I did:

Calf stretches - classic runner stretch against a wall. Then the same but with bent knee to target the inner muscle. Hold each stretch for 2 minutes. I did this around 5 times per day. Dropping your heel on a step is great too. 

Superfeet green insoles. 

Rolling your foot and calf on a Golf ball regularly. 

Rest. Hardest thing of all! Mine only went away when lockdown was announced because I was no longer walking on it for work. I think I’d still have it otherwise.
[if2muvs] (score 1, diepte 0) Strasberg sock at night, massage ball and calves/shin stretches during the day, and about three months of no peakbagging or running (bicycles and swam instead) did the trick for me. Sorry it’s not what you want to hear, but you literally have a tear in a muscle if you have PF, and there’s no quick fix for it to heal.
[if83jmh] (score 1, diepte 0) r/FootFunction is a good resource

Don't push through it without addressing the cause, you'll only make it worse and eventually just simple walks bother it.  So yes, rest, see a PT or podiatrist. Odds are your shoes need replacement and you could use to build some strength as well as stretch/foam roll more.  It's relatively easy to fix, but requires consistency and focus.
(3 reacties met lagere score weggelaten)

=== THREAD 1wxnjr9 ===
SUBREDDIT: r/walking
DATUM: 2026-10-04  SCORE: 15  REACTIES: 50
TITEL: Q for women who walk a lot and have large feet
POST (source_id=post):
☹️

Pictured below are men's Brooks Glycerins after 7 months (left) / men's Brooks Ghost after 4 months (right)....

Ladies I have large large feet for a woman. Size 11.5 men's 4E width (MEN'S 4E, not women's 4E, women's wide is a rip off). Weigh 175lbs. I do on average 560k steps a month. If you're like me, what shoes do you wear?!?!? These things are so expensive and \*whispers\* um....for the hype and price tag and accolades I dont think they're the comfiest things ever...?

My hips are beginning to hurt and I'm not even 30 yet. ☹️

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[pdv7olz] (score 28, diepte 0) Go to a running store and let them reccomend something perfect for you. I did this, and the scan showed some interesting things about my feet. They put me in Altras a full size bigger than I usually wear, and my knee pain is gone.
[pdvcn0i] (score 17, diepte 0) A few things. 

You're letting the wear go way too low. Shoes and mattresses are two things to never ever skimp on. You spend a massive amount of time in them and both have a really strong impact on your body's alignment. Feet affect knees which affect the hips which affect the spine, etc. You are going to continue feeling worse and worse if you allow this trend to continue.

"Good" shoes are definitely pricey. It is worth it to consult a couple running shoe stores and a physical therapist to ensure you have a good gait. The wrong gait will wear out your shoes super fast.

Running shoes are recommended to be replaced every 3-500 miles. Yes walking has lower impact, but youre wearing these for over a thousand miles. 

Improve your gait and honestly consider replacing your shoes more often or decreasing your steps. The long term damage is not worth it.
[pdv4yoq] (score 11, diepte 0) Hoka Bondi 9

But even after a year my soles do not look like that. I walk 17-20k a day on average.

I think you have an issue with how you walk. That's a very specific wear pattern.

Have you had a physical therapist evaluate how you walk?
[pdwu2dx] (score 8, diepte 0) If you’re walking that much a month, you’ll need to replace them every 3 months or so. The support or any shoe will be completely worn down within 500 miles. Those are great shoes when they’re not worn down, but if you walk that much, you’ll need to replace shoes appropriately. I know it sucks with the price, but actually replacing properly I’m suddenly never sore.
[pdvb0fk] (score 7, diepte 0) ![gif](giphy|IGb9SA5L0XCNFlvYIt)
[pdvfnze] (score 6, diepte 0) Google tells me that 560k steps is about 280 miles.  My podiatrist tells me that in general running and walking shoes are good for only about 600 miles.  I second the notion that you see a PT for a gait assessment, but it also looks like you're expecting too much of your shoes.
[pdvmlwy] (score 6, diepte 0) I take a 20k walk every morning and I honestly stopped wearing running shoes years ago and switched to hiking boots. My walks are all on concrete sidewalks and gravel trails and the bottoms of running shoes just don’t hold up. I mean, I guess technically they do if I didn’t do a walk every day, but I would have to buy a new pair of shoes every two months. 

A few years back I started wearing Merrell hiking boots when I bought some for a hike in New Zealand but I wanted an all black shoe this year for a hike in Scotland and switched to Cloudrock hiking boot.
[pdwnuql] (score 6, diepte 0) Im male but for walking new balance 624 have been my go to. 

Also see a podiatrist / physio as the wear on one shoe at rear significantly more than on other (in the last photo anyway). 

The wear on the front may be attributed to scraping your feet as you walk. 

I walk about 4-5000km per year.
[pdwvtpn] (score 6, diepte 0) Those shoes are worn out. How many pairs do you have? I have multiple pairs of slightly different running and walking shoes that I rotate thru. They wear out less frequently than wearing one pair until they're dead, plus the slight variation between shoes means I never get weird blisters anymore and I don't get aches from the same gait.
[pdvbb87] (score 4, diepte 1 OP) I have not, ive heard people tell me to get a gait test but no one has ever recommended a physio. I didn't know they could help with stuff like this, I thought they were for post-op and injuries only
[pdvk0kp] (score 3, diepte 2) I think there’s a diff doctor that does that stuff. I wish I could remember, but when I had knee pain as a teen, I went to a doc and he told me my sneakers were a bad fit for me. Once I got sneakers that fit properly my knee pain went away. 

He might have been a physiatrist? I’m not sure. It’s very confusing.
[pdv9xze] (score 3, diepte 0) Just slightly worn shoes hurt my hip
[pdvbwul] (score 3, diepte 0) My brooks were wearing like that. I don’t have a resolution for you; I now get most of my steps barefoot indoors throughout the day. Large feet but heavier than you.
[pdvlm8l] (score 3, diepte 0) go on the brooks outlet site!! I used to dread having to replace my shoes every 1-2 months bc of this. bought 3 pairs of brooks for like roughly $125 total? And I just rotate them. Bought them back in spring 2026, and they’re still going strong. There is NO reason to put your wallet above your physical health. I hurt my ankle trying to walk in dead shoes like you, and was out of commission for almost 3 weeks. It’s not worth it!
[pdwx1ah] (score 3, diepte 2) My merrells have lasted me so so so long. They’re a fantastic shoe. Not the most stylish, but then again its more comfort over style for sure
[pdvmpn9] (score 3, diepte 1) https://preview.redd.it/xjnnq69hdith1.jpeg?width=1206&format=pjpg&auto=webp&s=e04c7abc02a8ae48f816b81036187ca7e586b9a5
[pdwjfuk] (score 3, diepte 0) I wear Altras
[pdxnm38] (score 3, diepte 1) I’m a woman with same size feet as OP and I really like the New Balance men’s wide walking or trail running shoes. They don’t hold up great tread wise so will need replacing every few months if walking a lot but they fit great and are really comfortable
[pdx5w2r] (score 3, diepte 2) Look at the Brooks restore too - basically refurbished shoes. I know it sounds weird but if you pick like new quality, they’re basically just tried on and returned for half the price. Have bought a few pairs at like new quality and they are genuinely zero wear
[pdwxm0k] (score 3, diepte 0) I would recommend going to a walking store and have your gait assessed.  It helped me with shoe wear and back oain
[pdwy2zd] (score 3, diepte 0) I walk 15-18K per day, and love Kuru sneakers. They have a wide toe box.
[pdxegvp] (score 2, diepte 4) I remember he wasn’t an orthopedist bc the orthopedist I went to first was useless. Didn’t even take 5 min to listen to me before trying to diagnose me.
[pdzkaj0] (score 2, diepte 3) Very true! Because they aren’t stylish I ONLY wear them during my walks. But I try to be as minimalist as possible when I travel so I had to find a shoe that I could wear during the hikes in the highlands and also when I was sightseeing in the cities (and match my outfits, haha). But the Merrell’s was definitely a game changer for me.
[pdxo991] (score 2, diepte 2) I have the Lone Peaks that are a trail running shoe. I also wear the Torin as my work shoe (I’m on my feet all day in a hospital). Altras have the widest toe box so that’s why I’ve switched to this brand and I have no complaints. They have a 30 day guarantee so could be worth trying out
[pe0suzu] (score 2, diepte 3) Yes they do
[pdwqb0p] (score 2, diepte 0) Maybe get some Hoka hiking boots with ankle support for that much walking.
[pdwqqha] (score 2, diepte 0) Merrell Moab 3 in men's 10 wide.
[pdwz06e] (score 2, diepte 1) I hate replacing my shoes, but if I can get a deal I’ll buy a few pairs at a time!
[pdwun48] (score 2, diepte 0) Hey! High five! Size 11, around 400 k steps a month. I have worn something from the Aasics gel venture series for 5 years now and replace for like 50/60 every 3 months.
[pdx161z] (score 2, diepte 0) Trail runners with vibram sole are more durable.  I have good luck with Altas.
[pf3pob1] (score 2, diepte 2) Vibram soles last very long. Mine are 6 months old and have 200 miles on them.  Hiked today down some sloped rocks. No slipping at all.
[pdxgfh1] (score 2, diepte 0) You’re wearing these shoes WAAAAAAY too long and that’s why you hurt. They should have been put in the Bin long before reaching this point.
[pdxvjlt] (score 2, diepte 0) If you are hiking I would get a Hoka trail shoe, if you walk on pavement the most Hoka Bondi 9 is excellent. If you can afford it I would recommend getting a couple pair that you can rotate. Also, I agree with others that you should get a gait assessment as that wear looks a bit strange.
[pe05vsb] (score 2, diepte 0) I am heavier than you (260 lbs) and walk around 10K steps per day. I have 3 pairs of nike airforce 1 shadow, they are like walking on clouds. I alternate between pairs (just for them to dry and not smell). I walk on regular floor though, it's not like hiking or such. Super comfy and not expensive.
[pdxd7s0] (score 1, diepte 3) Could have been a physiatrist, or an orthopedist.
[pdvmo54] (score 1, diepte 1) https://preview.redd.it/zmd29s5gdith1.jpeg?width=1206&format=pjpg&auto=webp&s=01a329e7048e5f0040df5abf5fa801822848cce8
[pdw23i1] (score 1, diepte 0) Can’t help with the shoes but what I do to manage costs is find a shoe that I like and then I buy a few at a time when they’re on steep sales or clearance. That means they’re 50-70% off retail. I usually have 3-4 pairs on hand at any time so I’m not stuck with retail prices. But it also means I don’t wear the latest in greatest styles/colorways.
[pdw6yag] (score 1, diepte 0) How tall are you?
[pdwjloe] (score 1, diepte 1 OP) 5'6 or 5'7
[pdwxh5i] (score 1, diepte 1 OP) I wear one pair straight until they give me pain. The shoes in the background belong to my mom unfortunately ☹️ I have seen Linda Sun and others recommend swapping between two sets of shoes but buying two pairs of Brooks at once would probably wipe me financially out for two months
[pdwyjq9] (score 1, diepte 0) I like to use DC Stags. My feet are wide and flat but I love walking. Got tired of Nike and Adidas not fitting so I went the skater shoe route. The DCs work beautifully 😍
[pdx3q1l] (score 1, diepte 0) I couldn’t help but think of Mrs. Hank Hill!!!!!!!!
[pdxcw14] (score 1, diepte 0) I like the Nike Winflo, I can usually find them half off if I'm not picky about color. I also like the Brooks. They have a hard 300 mile limit for sure.
[pdxtz3a] (score 1, diepte 0) You have one leg as dominant and weight bearing and another leg is your traversing one. You have underengaged glutes and your big toe is not being used and probably super stiff which makes your calves tight or non existent and your it bands all fucked up
[pdydryw] (score 1, diepte 0) I love my Merrell Moab 3s. On my second pair after hiking/walking mine to death last month. Comfiest pair of shoes I’ve ever owned and sturdy too. They go up to a 12 or 13. There’s a mens version too.
[pdxam6v] (score 0, diepte 1 OP) Are they a specifically trail running shoe if you dont mind me asking?
[pdzyk7n] (score 0, diepte 2 OP) Hi! For the trail running shoes, do you find the tread holds up a little longer than the regular walking/running shoes? 🙂
[pdx5j6l] (score 0, diepte 1 OP) Seen some suggestions for trail runners. I have never been on a trail nor have i ever run but if the soles are durable im gonna really think about going down this path!!
[pdzz7ae] (score 0, diepte 1 OP) Does she have big paddle feet too? 😭😭☹️
[pdwe7vw] (score -1, diepte 0) Either Nikes or sketches and you can almost always find sketches on sale where I live

=== THREAD tqjggv ===
SUBREDDIT: r/hiking
DATUM: 2022-03-28  SCORE: 10  REACTIES: 50
TITEL: My husband is having debilitating heel pain and is looking to replace his hiking boots. Any recommendations? He likes ASICS for walking/running if that gives a fit guide. I think his old boots just don’t have enough flex and cushion. Light weight, waterproof, mid ankle style. Thanks
POST (source_id=post):
(geen tekst)

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[i2idymd] (score 7, diepte 1) I had an injury over seas. They had to rebuild my left leg, ankle and foot. 

I thought my hiking adventures I had planned were over.

After several surgeries, casts, and staples, I went to physical therapy for 6 months to learn to walk again. After completion, I met with my orthopaedic surgeon, and was given the green light to pursue my love of hiking and camping.

The boots she recommended were Oboz.

I now know why. Without a doubt, they are the finest hiking boot I have ever worn in my life. I have been in the sport over 50 years.

Since finding them and a great pair of socks, I have been doing no less than 5K/day, up to 8K/day wearing Oboz Bridgers.

Oboz gave a part of life back to me and for that I am thankful. Their customer service is beyond wonderful, and combine with their product, it would be foolish not to consider them.

The support, traction, flexible light weight construction, is so comfortable, you want to keep them on after your hike. 

Check them out. You deserve it.
[i2hu979] (score 7, diepte 0) If it’s planters fasciitis, his problem is more than the wrong boots or shoes. There are exercises to relieve the heel pain.
[i2hj3hx] (score 3, diepte 0) Oboz are nice.  And Hoka Ones have spongier insoles.
[i2hkwyw] (score 3, diepte 0) Keens offer ankle support and are lightweight. That's all my husband wears and me too. Then get some Super Feet for heel support. Both can be found at REI.
[i2icup5] (score 3, diepte 2) I also really like my pair of Keen's. Lightweight, comfortable, and durable. Really are a great value. You could spend double and get a marginally better boot but keen's are perfect for me.
[i2hlkxq] (score 3, diepte 0) Try trail runners?
[i2i0xoo] (score 3, diepte 0) I see a lot of Oboz and I'd like to hop on that bandwagon. I love my Oboz. 

I also want to add that if he is having really bad heel pain, he might want to check with a podiatrist. It could be something more than his hiking boots. I'm not a foot doctor so I don't know for sure, but I'd check to be safe. They might recommend an insert or something.
[i2ige6m] (score 3, diepte 0) He should get diagnosed.  

Then find a shop with a boot fitter who has long experience and the shop has a good return policy.
[i2ht1e7] (score 2, diepte 1 OP) He’s definitely checking into Hoka but wonders about the width. He said he also saw the Oboz so he’ll look at those also thanks!
[i2ktmz2] (score 2, diepte 2) I second oboz. I have issues with my feet and Oboz boits or shoes provide amazing arch and heel support.
[i2hssut] (score 2, diepte 1 OP) Funny that’s exactly what I wear and told him, lol!
[i2hul1c] (score 2, diepte 2) That's is funny! Great minds think alike!
[i2ho9lt] (score 2, diepte 0) I wear ASICS for running, and I love Oboz, if that helps. I'm on my second pair. They are comfortable enough that I wear them in town sometimes.

Edited to add: I always use Superfeet too.
[i2hsj68] (score 2, diepte 1 OP) Great info thanks!
[i2hv7yz] (score 2, diepte 1 OP) Yes absolutely. I’ve had it. It’s a frustrating injury and he’s looking for answers on that as well. He has more comfort in his ASICS than his old hiking boots though.
[i2i3khn] (score 2, diepte 1 OP) Oh thanks. Yes I am nagging him on that end
[i2icf61] (score 2, diepte 2) Tell him Reddit is nagging him, too! Foot health is serious business, as I'm sure you know! Making the right choices about a possible problem now could mean the difference between being able bodied and mobile or restricted to a cane and short bursts of walking when he is older! It's probably something very treatable but... if it needs treating, it must be treated!! Best wishes!
[i2ibh37] (score 2, diepte 0) Believe it or not Adidas has some great high end hiking boots/shoes. I’ve got several pair with about 1200 miles between them.
[i2jwvoj] (score 2, diepte 1 OP) Yep  on it thanks!
[i2ilcau] (score 2, diepte 0) I just got a pair of [these](https://www.hoka.com/en/us/men-hiking/anacapa-mid-gore-tex/1122018.html) and the heel cushioning is ridiculous. Lightweight, waterproof, mid-ankle.
[i2jwzfk] (score 2, diepte 1 OP) Good to know
[i2ivvnm] (score 2, diepte 0) I wear Danner Mountain 600 and they are very comfortable to me. He should try on as many different boots as possible.
[i2jwdof] (score 2, diepte 1 OP) I actually have a pair of those. They are nice boots
[i2ixzlv] (score 2, diepte 0) Hoka makes hiking shoes
[i2jw82e] (score 2, diepte 1 OP) Thanks he’s going to try those!
[i2j2wwc] (score 2, diepte 0) my husband couldn't figure out why his heel hurt so bad but shrugged it off. turns out he had plantar fasciitis. that had been exacerbated by shrugging it off. 6 months of physical therapy every week,  then every other,  then once a month.  podiatrist recommended New Balance sneakers. hubs loves them.
[i2jwvz7] (score 2, diepte 0) KEEN 

believe it or not , GH BASS has a good pair also
[i2kn0nw] (score 2, diepte 1 OP) Ok thanks. I personally wasn’t a fan of Hokas when I tried them on but a friend loves them. I had pf and was told by my podiatrist that firm arch support was best but my pain was in my arch from over flexing and flattening and his feet are totally different. A pair of custom inserts with daily stretching and strengthening exercise helped me. Rarely have pain anymore and nothing like I had.
[i2kogxo] (score 2, diepte 2) I work in the medical field discovered Altra years ago when I had excruciating pf pain. The shoes all but cured me. I bought the Olympus which had max cushioning. Admittedly, I find Altra to be ridiculously expensive. So I tried Hoka because they had the same level of cushion and were cheaper. In six months time the pain came back. I bit the bullet and bought more Altras and again, am pain free. 
I have several styles of their shoes. The Lone Peak were excellent trail shoes. To be completely honest they lack in longevity and are spendy but I don’t have other options at this time. I figure $500/yr for shoes is cheaper and safer than surgery
[i2ko699] (score 2, diepte 2) Yea most people don’t put those kind of miles on them but for $200 or less it’s great quality.
[i2lhlv5] (score 2, diepte 0) Just use the ASICS problem solved.  You probably don’t actually need a boot. Very few people do.  ASICS probably makes a shoe for trail running that’s very similar to his street running shoe. If you really want more hiking orientated features buy that.  You do not need ankle high boots and they don’t have to be waterproof.
[i2lmlkx] (score 2, diepte 0) Add a pair of superfeet inserts to replace the manufacturer footbed. There are different styles and they go by color 
my personal match is “superfeet green”
[i2jwo7m] (score 1, diepte 2 OP) Wow! So glad you have recovered and can hike again! Definitely will try the Oboz.
[i2jwqmo] (score 1, diepte 3 OP) Thanks I agree
[i2hspgb] (score 1, diepte 1 OP) That’s a thought thanks
[i2iffq9] (score 1, diepte 2) I wear a LaSportiva Wildcat trail running shoe. It has worked well for me. On aggressive trails I wear a Salomon boot. Heel pain is terribly annoying.
[i2jwhkg] (score 1, diepte 3 OP) Thank you
[i2jwtsb] (score 1, diepte 3 OP) I agree. Thanks
[i2jwynk] (score 1, diepte 1 OP) I’ll have him check them out thanks!
[i2ixnf2] (score 1, diepte 0) Try eccentric heel raises
[i2jwa7g] (score 1, diepte 1 OP) Hmm interesting I’ll check those out
[i2jw68t] (score 1, diepte 1 OP) Thank You . He plans on seeing a doctor for it.
[i2k6fof] (score 1, diepte 1 OP) Ok thanks!
[i2kjqne] (score 1, diepte 0) If it’s pf, Hokas will exacerbate his problem. Altras were all that helped me.
[i2kqei4] (score 1, diepte 3 OP) I know when I had pf I would have spent anything to cure it. Thanks and glad you found an answer
[i2kn53g] (score 1, diepte 0) Salomon hiking shoes are amazing. I’ve had my pair for over a decade. Another friend of mine did the pacific coast trail twice in his (he put roughly 7k miles on his pair). They’re amazing.
[i2knydq] (score 1, diepte 1 OP) Ooh good to know. We probably won’t go that far though, lol! That’s pretty cool !
[i2kwkc0] (score 1, diepte 0) I have PF and have struggled with it for years. Everyone is diff, I wear zcoil shoes when it flairs.  They are ugly and bulky but they work.  I gave up converse flat shoes and flip flops.  I got the Oboz for hiking and the fresh foam new balance for everyday walking biking.   Ice rolling after activity, and pre and post  stretches help. Good luck.
[i2m4fjd] (score 1, diepte 1 OP) He uses them also to hunt and fish in wet conditions and water some ankle support rocky terrain but a pair of ASIC trail runners is a good idea for most hikes. Thanks
[i2m4kyl] (score 1, diepte 1 OP) Agree! We do both use those and they really help.
[kah2sqt] (score 1, diepte 0) I just bought a pair of Oboz Bridget waterproof boots and notice that the top of the boot in the back above the heel is digging into my leg. 

Will this get better as I break them in? Or will this chafing cause blisters when I’m hiking?

Thanks!!

