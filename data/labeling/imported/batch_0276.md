# Label-batch batch_0276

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
Schrijf het resultaat naar `batch_0276.labels.json` in dezelfde map, als JSON-lijst:
`[{"post_id": "...", "label": {...ThreadLabel...}}, ...]`, één item per thread
(3 threads: y5js5d, 11qoo2l, aq2bdj).
Importeer daarna met: `python -m vocscraper import-labels`

=== THREAD y5js5d ===
SUBREDDIT: r/BarefootRunning
DATUM: 2022-10-16  SCORE: 43  REACTIES: 42
TITEL: Have you had glass/pebble stuck deep inside ur foot before? How the fuck does one gets it out, it's been 2 days and I can't dig it out without crying from pain.
POST (source_id=post):
(geen tekst)

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[isjynmw] (score 53, diepte 0) Nurse at the GP or minor injuries will do it for ya. Or you can ask someone you trust to do it - it seems harder to resist pain when you are doing it to yourself. Needle + sharp tweezers is my go-to.   


You could also try numbing the area with ice.  


Whatever you end up doing be careful with infection - run any tools through a flame, wash the area and hands, etc. etc.  


I'm not a medical professional but I've had a lot of splinters over the years :P
[isk2spj] (score 30, diepte 0) These things have the tendency to slowly poke out with time. A few days from now, you should know if there's anything there, as it'll likely be closer to the surface and easier to remove. I've had cactus spines come out on their own and they started of  so deep, I couldn't even see them a few days earlier.
[isk010x] (score 20, diepte 1 OP) Thanks. There might not be anything in there after all so I cleaned it up and bandaged it. Gonna leave it to heal and if there is still a sharp pain then I'll have a nurse fix it up cuz it's already deep inside behind healed up tissue, I can't do that shit myself.
[isk983f] (score 18, diepte 0) You could go and see a doctor.
[ism9j1z] (score 14, diepte 2) Nurse here! I would suggest going to your doctor/urgent care and having an X-ray done. If there’s anything in there it’ll pop up in the scan. I once put my hand through a window by accident on vacation  and thought I was in the clear. Fast forward 1 week into having 21 stitches and I was feeling a sharp pain with certain movements. Went back to a hospital in my hometown and on X-ray there was a tiny shard of glass in my palm still. Like another redditor said, when we heal we do push things to the surface if our skin but there’s still a chance of it getting buried in there and just healing wonky.

Im not offering medical advice, but I’d say do your due diligence and get it X-rayed!
[isl0oyu] (score 12, diepte 2) Water with Epson salt.
[isk5wac] (score 11, diepte 1 OP) That's a actually a huge relief and pretty sick that our bodies can do that. Thank u for this piece of info.
[iskot94] (score 9, diepte 0) You can try soaking your foot. I had success doing that to get a blackberry thorn out.
[ismo2na] (score 7, diepte 2) Get it checked by a doctor - you don’t want to b crying after they tel you they need to chop a part of your limb.  Because you didn’t come in early enough and now it’s infected beyond help.

 Not a medical professional of any sort. But infections can be a beeeach.
[iskb0e5] (score 7, diepte 1) I live in a place with cacti and just pray that I never step on one. One half mile stretch of the paved greenway typically has a handful of bits scattered onto the path. I’ve stepped on quite a few sand spurs though which has improved my confidence in being able to handle it. Also that’s my typical response to something painful. Do nothing and hope that it goes away on its own. 😅
[islsy3l] (score 7, diepte 2 OP) eh not necessarily that obvious to go to a doctor over a splinter.
[isnr4q0] (score 6, diepte 3) These instructions are terrifying! Overall, your body is amazing at healing itself. There's a tiny chance you're gonna lose a limb to infection. Little shards of metal and glass and stuff get embedded in people's skin all the time and they have no idea. Don't work yourself up thinking about it. Parkourist/ metal fabricator here
[isnp9t9] (score 6, diepte 3) If it grows in or develops an infection (swelling, red color, warmer than tissue around the spot) it is perfectly appropriate to visit a doctor.
[iskpnfa] (score 6, diepte 1 OP) Soaking it in water?
[isktilt] (score 6, diepte 0) Usually I grab the skin with thumb and index finger in a generous pinch, and then I keep rolling it between the fingers. After a while the shard will work its way back to the surface where I can grab it with tweezers.

That being said, as you mentioned, the intruder may already be gone. I have had that two or three times, the wound kept hurting when I stepped on it until it was all healed up, and then the pain was gone.

On the other hand, there have also been shards or splinters that I walked on for a week or two, thinking they were already gone, and then suddenly they came out.

 Never had one stuck forever/lost inside, though. :)
[ism1xgu] (score 5, diepte 2) I had a tiny piece of glass in my hand from a broken window. Original cut was near my base knuckle. Three years after the original incident, I picked at what felt like a scab on the side of my finger halfway between the first and second knuckles off my middle finger. Out popped the piece of glass that had been migrating up and out of my finger for three years.
[iskk95a] (score 5, diepte 0) Draw out salve is awesome for small stuff. I don't know about something like this though. Urgent care or er if you can afford to go.
[isl2heb] (score 4, diepte 0) Had a piece of glass in my foot for over a year. Glass is invisible in xRay. The surgeon did not want to cut my foot to pieces looking for it (and I guess was not convinced there even was a piece in there) 
 
After a very annoying year it worked its way out. The piece had gotten completely encased  by some sort of flesh looking like calluses inside my foot. I was very happy it was out.
[isl6zt1] (score 4, diepte 0) I just man up and dig it out with a pocket knife. Make sure to have isopropyl alcohol and bandages ready.
[ismdful] (score 4, diepte 0) Use a sharp sharp knife. Razor sharp to gently dig into it you'll feel the metal hit the glass . it makes a grinding noise .use the tip of the knife to pop it out
[isnlaw0] (score 4, diepte 0) I once stepped on a broken bottle while walking on a frozen snow barefoot. I didn't realised that my foot was harmed until I looked at the bottom. Bloody cut was right on the center of my sole 😶 
I'm not a barefooter, and this cut was deeper than I expected. And I'm not a guy that will go to the hospital with stuff like that. I tried my best to heal this Injury by myself. I didn't even told anyone about this, coz no one actually know that I like to walk barefoot in the snow sometimes. This cut was empty, but maybe not enough. I was checking a lot to see how it heals, it feels like something roundy is under the skin. After 1 year this thing was almost healed, thing under skin doesn't disappear, but then I noticed a bit of pain again and this place turned red. Happily after few month after that it was completely healed, pain and something under skin disappeared. For this moment (4 years later) I don't see anything in this place, it's empty and I doesn't feel anything wrong even under the skin, when I touch this place.

I don't recommend to go my way. I still like to walk barefoot in the snow, but this thing scared me. I googled about it a lot, about some dangerous bacteria and diseases you can get due to a cut. Find out that Tetanus bacteria and the others cannot survive in the winter cold. And this was just a broken glass jar, what can go wrong? I actually doesn't belive that some glass can stuck in your foot. And aren't the human feet supposed to be barefoot all the time? So I think feet can withstand such injuries by their own. The human body must be prepared for such injuries, because if not, we wouldn't have survived evolution. I also learned about foot anatomy to see what place I injured under the skin (it was the muscles and ligaments to bend the toes down). That is what was in my mind those days. Happily everything is normal, and I don't see any differences between my feet. I can move all my toes as usual.

So I think if you really know that something can stuck in your foot - the best way to reduce pain is something really cold. But as far as I know, your body can pull it off by its own, but it can take lot of months. And again, if you can do it, hospital is the best way to find out what is wrong. Don't be like me.
[iskmgw0] (score 3, diepte 0) Get a thin tip needle nose. Solves it all the time for me.
[isli69s] (score 3, diepte 2) I just filled a pan with warm water and let my foot soak for a while (half hour maybe? It was a while ago). The thorn had been in there two or three days, but came right out after soaking
[iskyzme] (score 3, diepte 0) Epsom salt and hot water soak and PRID put on top with a sock to cover
[isllsof] (score 3, diepte 1) Same thing happened to me, I had a tiny piece of invisible on x-ray glass that the nurse wouldn't dig around trying to find as it would do unnecessary damage. 
I could feel it when I walked and it was pretty uncomfortable. Some months later, when it had calmed down and I'd almost forgotten about it, I was putting a sock on and it caught on something, it was the tiny bit of green glass that had just worked its way completely out.
[isk1ogh] (score 2, diepte 0) I used to have an xActo knife for these things.
[ismp06f] (score 2, diepte 0) Just leave it it’ll work itself out
[jwjfqix] (score 1, diepte 3) Hi I know you wrote this a while ago so I hope you see this. I stepped on a broken glass and thought I got it out, when my friend was doing it I told her she broke it but she didn’t believe me. Fast forward two years later and a piece of glass literally pushed its way out my skin. It was freaky. But to the point sorry. Now I continue to get sharp pains as if there is still a piece of glass stuck around the original area. I went to the hospital and got a X-ray they said there was nothing. Can the X-ray see the glass, even if it’s not very big?? This pain makes no sense, it feels like it’s touching a nerve it’s excruciating.
[isnbljm] (score 1, diepte 2) I bet it’s nothing inside (even tho it feels like something) so best to do nothing. Give it some time.
[iskku6c] (score 1, diepte 1) Yeah, that tends to be what I do, sometimes it takes a while but just so long as you make sure it doesn’t get infected
[isls9qu] (score 1, diepte 1) This 

I had a small shard of glass in my foot that I was able to pull out easily almost popping like a pimple after a few days
[iskqt4o] (score 1, diepte 1 OP) The thing is I don't even see the little fucker, i just feel it by pressing doen in the skin and tissue over it, and it hurts more than the actual open wound that's right next to it. Though it might just be a deep wound and the thing actually fell out.

I had the idea of using ketamine which will deff numb out the pain really well but I might make myself a new hole on the wrong foot with that shit lmao
[isktrlz] (score 1, diepte 0) Bath and a needle!
[islrcqy] (score 1, diepte 0) Can you feel it if you drag something over it? (Like the edge of a knife or tweezers?) I’ll usually try to go in sideways with a needle and get it to slide out
[islss7n] (score 1, diepte 1 OP) no not at all. its completely under the thicc skin of the foot, tho im not sure its even there. Im gonna wait it out and see.
[ism1vz6] (score 1, diepte 0) I bought a 10mm medical blade and handle from Amazon. So sharp you don't feel it. Just be super careful obviously. I've cut all kinds of weird stuff out.
[isml2sl] (score 1, diepte 0) My wife can get almost anything out using a safety pin and a good pair of tweezers.

Most plant based things will cause an inflammation reaction and eventually produce enough pus that it'll just come out or be reachable after a couple of weeks. Metal and glass have to be pulled out because they won't necessarily elicit an inflammation reaction.
[ismyv9b] (score 1, diepte 0) I try to ignore my glass bits for as long as possible. After a few weeks sometimes a little pocket forms, then I trim around it or shave the skin thin. Poking around at this point is usually productive and I can dig it or scrape it out with a knife or needle.
[isnc86a] (score 1, diepte 0) You need to get it checked out by a doc. I've seen folks need surgery since the glass shards can become embedded. It's better to get it taken care of ASAP.
[isnqqkh] (score 1, diepte 0) Needle nose pliers. Do it a dozen times and it stops hurting
[isknkfh] (score 0, diepte 1 OP) Yeah a needle usually does the job everytime, but this one, despite its looks, is pretty damn deep dude. At the time I thought it was just a pebble stuck to my foot so I kept running and stepping on it which it obviously only dug deeper into my feet.

If I go to the doctor I'm not gonna let them do shit without some anaesthesia, obviously i would've done it myself if it wasn't so painful.
[iskw02j] (score -5, diepte 1) What an interesting idea, I'm sure op never woulda thought of that

=== THREAD 11qoo2l ===
SUBREDDIT: r/BarefootRunning
DATUM: 2023-03-13  SCORE: 16  REACTIES: 42
TITEL: need advice about Morton’s Neuroma (inflamed nerve between the 3rd and 4th toes)
POST (source_id=post):
Hi everyone,

I'm trying to get the right footwear for me and I'm not sure what's the best course of action.

Recently I was diagnosed with Morton's neuroma, which is a benign growth on the nerve between the 3rd and 4th toes. I got one steroid injection and it was good for a while, but it got worse again after I bought a new pair of rollerblades that needed breaking in (the new liners need to be really tight so they mold to your foot, so it aggravated the situation).

The new doctor prescribed physiotherapy which didn't help much, and I started looking into it myself and came across toe stretchers and eventually minimalist shoes. I got Merell running shoes last autumn and Be Lenka boots for winter.

My issue is, my feet feel comfortable in minimalist shoes but only as long as I wear specific toe stretchers - the ones that have silicone pad under the forefoot ([like this one](https://imgs.search.brave.com/4esp8Eu9Ji9I4T9zgoh9Qy5zYibNjSMFxwuGQOqjbL8/rs:fit:1001:1001:1/g:ce/aHR0cHM6Ly9pNS53/YWxtYXJ0aW1hZ2Vz/LmNvbS9hc3IvZDlm/ODZiOTMtYmQ0OC00/NTM4LTg5MDktY2Vi/MWU4MGU1ODM0XzEu/NTYzYWRiMTczNmNj/MTBmYzhiMDNiMzNi/MzU4YThlMmMuanBl/Zw))

I thought as my toes spread out and my feet get used to the minimalist shoes, I'll be able to just wear the shoes without toes stretchers, but this isn't happening. When I use other toe stretchers without the pad, I feel the neuroma at the sole of my foot, like a pebble in the shoe. My guess is that I need some cushioning now, which minimalist shoes don't provide. I got a second steroid injection which reduced the pain, but the feeling when I step on that foot is very uncomfortable. The next option is surgery to remove it, but I'd like to try to deal with it conservatively, if possible.

Anyway, if anyone else has this condition, can you give me any recommendations about which minimalist shoes I should get? Do I need to get thicker insoles, or continue to wear toe stretchers with the pad under the forefoot? Is it a good idea to try to walk without them (last time I walked a little and the foot was swollen and uncomfortable the next day)? I'd appreciate any advice.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[jc4tsx0] (score 9, diepte 1) I'm not OP, but I recognize your username from some 2nd toe capsulitis posts you made a year or two ago. 

I just wanted to say thanks for taking the time to post and try to help others out, both now and back then. I was suffering from 2nd toe capsulitis and finding little that was much help when I came across some of your posts back then.

Your comments really made a difference for me and helped me to adjust my stride and improve things

Much appreciated, especially when the orthopedist that I saw was near useless!
[jc4gwz5] (score 7, diepte 0) I had the pebble in the shoe feeling, and it was capsulitis not a neuroma.

How did they diagnose you, was there any imaging?

Can you tell if its between the bones, or at the metatarsal head?  I think it can be tricky to differentiate sometimes, but if its possible to narrow it down that may help with a plan.

You may be able to gently palpate and determine its location relative to the bones. And/or for me, it was very uncomfortable to flex/extend the toe it was at - but not the neighbor toes.

Here's a post from awhile back with some more capsulitis info that may be of interest:
https://www.reddit.com/r/FootFunction/comments/gmzggg/learn_about_2nd_toe_capsulitis_metatarsalgia_ball/

Let me know if you have any questions, and I can try to help further!
[jc4z2aa] (score 4, diepte 2) Awesome, thanks for the feedback, I appreciate it.

Glad to hear things are feeling a bit nicer!
[jc4lshq] (score 3, diepte 1 OP) Thanks for your reply. The first doctor did an x-ray and ultrasound, the second doctor confirmed the diagnosis with ultrasound and measured its size (too bad he didn't wrute it in the copy of the record I got. The location also fits, between the 3rd and 4th fingers. I feel that since the last flare it got bigger so that I can actually palpate it at the sole of my foot... And that's why it bothers me when I step on it. I don't feel it at all unless I put weight on it

My question is, do minimalist shoes work for you? Do you use anything else to accomodate for capsulitis?
[jc4yz2x] (score 3, diepte 2) Its kind of a yes and no answer.

Yes in the sense that with minimal shoes its easier for the foot to feel the ground, and respond to those inputs.  And yes in that wearing minimal shoes comfortably became my goal when non-minimal more soft shoes made things worse.

No though, to the idea that minimal shoes can just fix these things by themselves.  While it can make some things stronger the way they work - which may feel good for awhile - typically the problem isn't a lack of strength.  And minimal shoes won't resolve those things reliably.

(like a big toe that doesn't extend up very much, or an alternative strategy thats in use for certain ankle positions like inversion/eversion)

Instead, I would recommend a) finding whatever helps to stop inflaming it, as thats always the first step.  

then b) figuring out the why of the neuroma.  There's always a reason which be captured in more detail.  Either there's not enough range of motion, and just too little space between the bones, or plenty range of motion, but its more passive than active the bones just end up too close together all the time, under load.  Either type of condition can create that neuroma adaptation, in my experience assessing people with that symptom.

then c) trying to adapt the 1 or 2 most meaningful factors to do the sort of thing they can't really do right now. If its a stiff foot, its getting more suppleness.  If its a supple foot, its probably getting more active control over that toe splay.  If its an inability to flex or extend the small toes, then its acquiring that back again. Everyone's story is a bit different, so we can't really say without an eval.

then d) as that change begins, I'd suggest starting to explore minimal shoes in short doses. 10 mins a day, and if thats ok after a week, then 20, then an hour, then a few hours etc.  It took me about 8 months to go through that process and then be able to use minimal shoes all day.  (and even then it wasn't great for me with my injury history overall, but it was better than the ultra cushioned shoes)

The main accommodation for capsulitis is to keep the toes from extending up, so that involves stiffer insoles or shoe soles that don't bend at the ball of the foot.

The main accommodation I've seen for a neuroma is to keep the bones from getting too close together.  So, either wider toebox shoes, toe spacers, toe socks, although even if you make more space, if you don't also acquire the intrinsic ability to do it with the foot itself I'd say you're missing the greatest resolving input.

You might also look at how your foot makes plantar force into the ground. If you do something like shortfoot or arch domes, do the bones move closer together?  If so, then the problem is the movement strategy for doing that - which would imply a lack of toe flexion and midfoot control to pull the ball of foot down, so the compensation in lieu of that would be to squeeze them together.  Toe spacers or more space wouldn't solve for that sort of thing, so the spacers would have to be used indefinitely since there'd be no other inherent mechanism to stop that from happening.  

Here's ones way to begin exploring toe splay control, though I'd probably prioritize this after toe flexion/extension usually - and its worth noting that even as you developed these other abilities, it would likely take awhile for the neuroma to adapt away, and perhaps if its very well entrenched may not disappear completely.  At least thats my sense from talking to people.  So whatever plan is in place to keep it from getting inflamed would likely be good to keep going for some time.

Dr James Chung - toe splay pails/rails:
https://www.instagram.com/p/B_KXHXvnjYB/
[jc4m4cl] (score 3, diepte 0) I had this condition and it was pretty eye watering. I run 5 miles a day and have for quite some time. I ran on it. I found the first mile was really painful. Miles 2 and 3 less so, and it got numb in miles 4 and 5. I went on like this for weeks and it finally went away. Not sure what happened.
[jc4zoeh] (score 3, diepte 0) I had 2 large Morton neuromas in my right foot. Barefoot running made it worse for me. I also had steroid injections which helped a ton with the pain and inflammation but after 2 years of those I had muscle atrophy around the injection site. 

Morton’s Neuroma became really debilitating for me. I ended up getting the surgery to remove it, followed by 3 Interventional Radiology Ablation treatments. Now I wear custom orthotics in all my shoes, bought much higher quality shoes than before with wider tow boxes and I also run with Hoka’s. I keep my feet strong by doing yoga, Pilates and all weightlifting exercises barefoot. I also wear Correct Toes as often as I can remember. 

Everyone’s journey is different. I saw multiple podiatrists, sports medicine doctors, physiotherapists orthopaedic specialists, orthopaedic surgeons etc. during this journey. None of them recommended barefoot running due to the chronic inflammation is already happening in your foot as a neuroma is basically your body creating a tissue barrier around your nerves to protect them from impact and inflammation due to many factors (running gait, poor fitting shoes, etc)
[jc4ottj] (score 2, diepte 1 OP) Thanks for your reply! Yeah, when I had a flare, sometimes it would get better after running, although the first kilometer was quite hard. But it never went away 100%. Even now as I don't have pain anymore, I wonder of that feeling of a pebble in the shoe will go away...

What footwear do you use for running?
[jc4vxcv] (score 2, diepte 2) Vibrams. I wear EL-X in the summer (or SeeYas) and Vtrails or Vtreks in the winter.
[jc4riu7] (score 2, diepte 0) Do not get surgery. Nothing good will come of it. I was diagnosed with a MN. I wore Haflinger clogs for two years and kept going for more support and more cushion. Nothing helped. 

Then, I decided to go in the opposite direction and added in foot strengthening exercises. No problems now and all I wear are minimalist shoes. I’m an avid hiker.
[jc4yg67] (score 2, diepte 0) I used to run a lot before my Morton’s neuralgia flared up (not a true neuroma, but pain in that location with toe numbness and all that). My pain became worse and worse until I discovered barefoot shoes. My first buy were Lems primal 2s. They were a real game changer. Now I have several pairs of Vivobarefoot shoes too but I can’t run with zero cushion. The first shoes that have allowed me to run again are the Altra lone peak 6. They are the only shoes altra makes in the “original foot shape” that also come in wide. They are truly a trail runner, but I use them on the road because they are my best option.
[jc6qhjy] (score 2, diepte 0) I have Morton’s neuroma and when it’s inflamed I find that a metatarsal pad plus ibuprofen help quite a bit. My current daily shoe is a lems primal zen, which has a bit more padding that the more truly barefoot shoes.  Often I use the lems primal 2 also, but if I were to be waking around a lot (&gt;10 steps) it can be a bit painful.  

I tried orthotics and they add so much bulk to the shoe that they’re uncomfortable…. I don’t find them more helpful than a metatarsal pad by itself.
[jc75ct2] (score 2, diepte 2) I usually feel slight discomfort there yes, like a small lump is between the 3rd and 4th metatarsal.  I don’t always use a metatarsal pad, but I try to if it’s getting inflamed.
[jcalnt3] (score 2, diepte 4) Maybe…. It comes and goes for me. One other thing I’ve done is to wear socks like injiji (or a knockoff). The mild toe spacing from the sock seems to help.
[jc7kt0o] (score 2, diepte 0) Thicker insoles would possibly help. I had my MN removed via surgery but some footwear still gives me slight pain. I’ve found that a metatarsal pad can give me some relief. (I need to wear safety boots at work &amp; 99% of these don’t agree with my feet).
[jc7nyr5] (score 2, diepte 1 OP) Thank you, that's what I was thinking about. Could you maybe share about how your surgery went? How bad was your neuroma to warrant that? How long did you take to recover? What's the main difference between before and after? This option is not entirely off the table for me, although I'd prefer improving with more conversative treatment, but maybe eventually this won't be feasible
[jcca277] (score 2, diepte 5 OP) Wow amazing results! Wish you a lot of health in the future
[jccl6jb] (score 2, diepte 7 OP) Thank you
[kvq9beo] (score 1, diepte 1) I know this is an old thread but I was diagnosed with capsulitis last June.  Do you still have it? What can I do to heal it other than ice and elevation? My doctor released me to start running again since nothing but inflammation is visible.  She stated that I needed to start moving my foot again after being down for about 7 months.
[kx1a5iu] (score 1, diepte 2) I still feel that tissue from time to time, as it seems like its become slightly larger than it otherwise would have been - and every once in awhile there's some discomfort that doesn't last long.  But I'd say its 99% gone.

Here's an older thread with some more info:
https://www.reddit.com/r/FootFunction/comments/gmzggg/learn_about_2nd_toe_capsulitis_metatarsalgia_ball/

I don't know that passive modalities like ice/elevation/massage/rest will help it heal in a way thats particularly useful, because those things won't alter the articular abilities of the affected toe, or the reasons why it happened in the first place.  That means if we return to the same activities with a toe/foot managing load in the same way, its not uncommon to have the symptoms recur.

While ice/elevation/rest can certainly help it feel better in the short run, its because we're not asking that much of the area, rather than having it re-learn whatever skills have gone missing.

You may be able to accommodate around it with some particular insoles or shoes - but figuring out what the toe/foot can't do, and earning those abilities back is generally the only way to make it feel better persistently.

Let me know if you have any questions on all that, and if you're cleared for this type of thing, here's one way to start getting in touch with how well you can use the muscles in the sole of the foot: 
https://www.articular.health/posts/midfoot-supination-assessment-4-of-4-activepassive-ratio
[jc4wl5j] (score 1, diepte 3 OP) Thanks! Maybe it's time for me to look get vibrams as well
[jc4sc73] (score 1, diepte 1 OP) Yeah, I don't want to do surgery as every surgery has possible complications. I love running tho! 

The first doctor prescribed arch support insoles, and I think it helped for a while - until it didn't. The second doctor prescribed some kind of pad to elevate my forefoot but I didn't quite understand what exactly he meant (I'm not fluent in the language of the country where I currently live), and my internet search led me to these silicone pads with toe extenders, and eventually to minimalist shoes.

I'm very glad to hear that they helped you! I've been using toe separators for 7 months and minimalist shoes for 5. How long would after you got started did it take you to see improvement? I should probably also do more foot strengthening exercises. I did at first but then i got lazy amd I guess I assumed that wearing minimalist shoes will help on its own...
[jc6endc] (score 1, diepte 2) Metatarsal pad might help you. It creates a transverse arch that can be lacking due to wearing tight toe boxes shoes.
[jc6lhwj] (score 1, diepte 3 OP) Oh, I guess that's the name of the thing that I'm wearing. But I was hoping I can stop wearing it at some point as my feet get healthier in minimalist shoes... Do you think that's even an option for me at this point?
[jc6xxjz] (score 1, diepte 4) The picture you have attached is not a metatarsal pad.  [met pads](https://www.amazon.com/Metatarsal-Pads-Relief-Mortons-Neuroma/dp/B008DW1DJE)
[jc7eihb] (score 1, diepte 5 OP) Well, I googled and I saw that there are different types of these pads. The ones that I have are also called metatarsal
 https://www.amazon.com/FSZBWL-Metatarsal-Transparent-Breathable-Honeycomb/dp/B0BKZWZ8G5/ref=mp_s_a_1_12?keywords=metatarsal+pads&amp;qid=1678810420&amp;sr=8-12

Actually, I do have the one you attached too, but I couldn't figure out how to stick them to feel comfortable. Now this item has a much better description than the one that I bought and I'll try to use them again. Thanks for the suggestion!
[jc6exm6] (score 1, diepte 2) I've been in minimalist shoes for about a year. I would say it took about 9 months of continuous work to not have any pain issues any longer. 

People always say to me "I need arch support" and I reply "well, most people don't want to hear this, but arch support is like a crutch for your feet and weakens them over time."
[jc6lqeu] (score 1, diepte 3 OP) I see. Maybe I just continue wearing what I do and observe what happens in 6 months or so. 

Yeah, after switching to minimalist I realized how bad arch support was for me. My soles were always tired at the end of the day but not anymore. It's crazy how much difference it made
[jc7t1o8] (score 1, diepte 4) Definitely be patient with the process; it takes a while to undue decades (at least in my case, lol) of slowly weakening our feet.
[jca4oit] (score 1, diepte 5 OP) You're right!
[jivfa5m] (score 1, diepte 1) Which exercises did you do?
[jiwl5e5] (score 1, diepte 2) I started with trying to pick up a wash cloth off my shower floor with my toes. This helps to stretch it out. 

Last year, I bought a mobo board while I started my journey to permanent minimalist shoes. I wear nothing but toe socks, which helps spread my toes and encourages full fit engagement. 

I wear Correct Toes as often as I can. I wear Splays, Vivobarefoot Abibas and Magna Forest ESCs (hiking), and Mukishoes Igneous in the winter. For running, I wear Altras, though I don’t love them. I find them too squishy off the road.
[kjcnmkr] (score 1, diepte 1) Can I ask what foot strengthening exercises you did, and where you found the info? I just got diagnosed and am getting cortisone shots and was told not to bend my.toes forward for at least 3 months so I have a carbon fiber insert.
[kjcodxx] (score 1, diepte 2) I grabbed a washcloth in the shower with my toes, bought a mobo board to store my arches and ankles. It’s all a system and there are lots of good exercises on the internet. Anything is better than nothing and support is a crutch for your feet.
[oqudrh9] (score 1, diepte 3) I know this is an old thread but which exercises do you do on the mobo board? My PT encouraged me to get one and showed me a few exercises to do, but I'm wondering if there are any others I should add in. I can't find good info online about using the mobo to treat MN specifically.
[jc4z0t8] (score 1, diepte 1 OP) I see. What are they like? Similar to minimalist shoes except for sole thickness? I was thinking of getting something like this actually, or maybe adding insoles to minimalist shoes
[jc5lxj2] (score 1, diepte 1) I just picked up a pair of these, and the treads are like extra cushioning when walking on paved surfaces (I'm not a runner, but I can walk forever).

The first time I wore them after months of wearing only Lunas or Xero Z-Trails, I had to watch my gait, so I didn't revert to my old habit of long strides that put more pressure on my heels.

Having plenty of toe wiggle-room in a closed-toe shoe is a game changer!
(33 reacties met lagere score weggelaten)

=== THREAD aq2bdj ===
SUBREDDIT: r/BarefootRunning
DATUM: 2019-02-13  SCORE: 11  REACTIES: 42
TITEL: What assortment of minimalist and regular shoes do you have what do you use them for?
POST (source_id=post):
I included regular shoes because many of the shoes I list are different levels of minimal.

Barefeet for short runs (all I can do right now) and walks

Altra torin and lone peak for teaching PE while trying to get over plantar fasciitis and toe capsulitis 

Lems primal 2 for future teaching shoe

Merrel snow boots

Crocs for around the yard

I’m thinking about getting a pair of Bedrock cairn sandals for all of the above except snow

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[egczvu9] (score 5, diepte 0) I have 8 pairs of New Balance Minimus Zeros and I use them all for running.
[egdds76] (score 3, diepte 1) How wide is the toebox? It's hard to tell from pictures. I'm looking around for a 4mm shoe.
[egd00gd] (score 3, diepte 0) Vibrams are for my favorite runs and days I really want to enjoy it in a non rocky trail. I also nj use them running in new places /vacations. I would be tempted to use them all the time if I wasnt too lazy to clean them more. Although I'd still switch

Vivobarefoots are my favorite all around running shoes or general shoes on a day i might do something active but dont plan too. They look good, feel great l, and are a good balance of protection and feel.        
      
I have a pair of mizunos I really like. Honestly I use them more for switching shoes to keep them from getting too sweaty/smelly or on days where I'm going long on a treadmill or am low energy and might not keep my form as sharp as I'd like. I got them on sale while I didnt have vivobarefoots anymore and they're good shoes, have never felt bad. I dont know if I'd buy another pair when they need replacing though just because I'd prefer minimalist trail shoes for the same purpose.   
      
I've also really enjoyed skoras in the past and had no complaints but they were expensive. I'm considering giving there new fit models a shot when I stop using the mizunos. They always have holiday discounts so hopefully I can catch one of those. Got my last 2 pairs on a buy 1 get 1 50% off. There lower end model seems to have improved a lot and the higher end just has additional color options. The high end was honestly an amazing shoe, maybe the best I've owned in form and appearance but I still would never pay 180 for it.   
      
I'm pretty intrigued by altras but havent tried them yet.
[egd14al] (score 3, diepte 0) Vivobarefoot: Fulhams for everyday life; Primus trail swimruns for hiking and trail running; Primus lite for street running. Formerly also had a pair of Ababa canvas, but these have worn out.

A pair of Xeros for when flip flops are called for.

And a pair of Carets for when I need smart shoes. Formerly also had a pair of Vivo Lisbons, but I found these to be uncomfortable and frankly, they look a bit ridiculous, so I don't wear them anymore.

I don't own any 'regular shoes' -- my feet can't tolerate them anymore.
[eggnmp7] (score 2, diepte 1) You may want to hurry if you're interested in Skora.  They went out of business once and, based on their stock options over the last year, are headed that way again.
[egeejzv] (score 2, diepte 2) I had a pair of Gobis before, and wore them until they wore out. They were all right, but I actually prefer the look of the Fulhams -- the tongue and laces of the Gobis had a bit of a floppy look after a while, whereas the Fulhams are at least as comfortable/minimalist, but I'd say they're definitely sleeker/smarter looking.
[egf75tz] (score 2, diepte 4) I err on the larger side of my sizing as toe space is a high priority for me, but the ankles on mine at least aren't narrow at all. They come up high enough to visibly be ankle boots (just past my ankle bone).

As for settings, I'm a man so for me, I wouldn't be able to wear them in smarter settings, as they're definitely fashionable ankle boots, rather than formal shoes (though perhaps in the US this would be different) -- however I'm fairly sure women would be able to wear them in those settings.
[egdgwye] (score 2, diepte 0) I'm a Vivobarefoot advertisement for some reason.

&#x200B;

Primus road for running

&#x200B;

Ra II for daily work use (I work in a school)

&#x200B;

Tracker SG (FG?) for hiking and being out in wet and cold weather (I live in southern Sweden)

&#x200B;

Edit: I don't use normal shoes anymore. I don't think I ever will. The few times I use my old shoes they just make my toes squashed and make my back hurt.
[egljh45] (score 2, diepte 3) Right on! Thank you! I was looking at the torin but  the escalante seemed to have higher reviews. After having 3 kids the front of my foot has widened significantly so I am making sure that I have a wide toe box.
[egdj4z8] (score 2, diepte 0) Bare feet for running

Xero huaraches and fitkicks for running when the surface is really bad.

Xero shoes and vivobarefoot shoes for jeans

Old Navy flip flops for shopping

One pair of loafers for when I need to put on a lizard suit. Worn them once.
[egeh9p4] (score 2, diepte 4) You are welcome. 🙏 Good luck
[egdm1o5] (score 2, diepte 0) * 2 pairs of Lems Prima IIs for around the office in winter
* Xero Z-Treks for around the office in summer
* Luna Monos with leather straps replacing the original nylon for casual summer wear
* Luna Origens with 72" leather laces for rought trail and gravel runs.
* Xero DIY 6mm huaraches with 72" laces for not-quite-so-rough conditions
* Huaraches made from $15 in scrap leather I got at the local Rendezvous festival for use with Luna Tabu booties when it's below freezing.

I like huaraches. :)
[egczg2a] (score 1, diepte 0) I have like every sandal brand made.  most I never use.  I run Lunas, and a pair of Xero Cloud for treadmill.

I also have a few pairs of sockwas I use for the gym or light rain runs.
[egdpd7z] (score 1, diepte 2) The toe box is very spacious. My toes get claustrophobic when they can't splay.
[egfmynm] (score 1, diepte 1) Do they even still make those? I have an old pair but haven't seen anything other than the 10s or 20s in years
[eggneod] (score 1, diepte 2) Not to my knowledge.  Stopped about 4 years back.
[eged1pf] (score 1, diepte 1) How do you like your Fulhams? I was considering getting those over the Gobi II.
[egekdcz] (score 1, diepte 3) How narrow is the ankle/how high does it come up? Can you wear them in dressier settings?
[egd4z1w] (score 1, diepte 0) Xero DIY sandals: for trail running and summer hikes.

Skinners: for walking around town in winter.

Skinners one size too big plus waterproof socks: for winter hikes.

That's my entire shoe collection.
[egd6xoz] (score 1, diepte 0) I ditched all my "normal" shoes. Its winter so I'm wearing my Kuuvas a lot, I wear my lems occasionally, in the summer I wear my softstars a lot at work. I wear mostly sandals, Shammas, in the summer when I'm hiking or paddling, or barefoot when I'm not working. I run rocky trails mostly so I'm usually in the shammas. Its taken quite a while to find shoes that work for me but the Kuuvas, softstars and shammas are my rotation now. Going to buy some more Feelmax products too, I really love my kuuvas, most comfortable boots I've ever worn.
[eh9r62u] (score 1, diepte 1) How long have you had the Ra II for? I was debating getting a pair for work.

I’m looking at switching to barefoot for work but I normally burn through normal shoes in around half a year and I’m hesitant at spending probably double what I’d normally pay on one pair.
[eh9wok7] (score 1, diepte 2) At least two years, they don't even have any wear. Not sure how they did it. I think it's one of those get what you pay for scenarios. Go for it, I'm sure it'll be healthy for you.
[egdialz] (score 1, diepte 0) Unshod for all running, Vivobarefoot Primus Lite for day to day stuff, and Vivobarefoot Ra II for work.
[egdiqqo] (score 1, diepte 0) Xero for crossfit/lifting stuff. 

Altra escalate 1 and 1.5 for road running (basically the same shoe). 

Brooks Cascadia (Not minimalist) for trails. 

Newton Boco (more minimal) for trails.
[egks9ze] (score 1, diepte 1) I am currently running in xero prios but need more impact absorption. I have been looking into Altra escalante. Any feedback appreciated. Thank you!
[eglit9i] (score 1, diepte 2) It’s pretty perfect imo. They don’t feel like minimalist shoes, but are still zero drop. 

Might be the right amount of impact absorption you’re looking for. Might want to go up to the Torin for a little more, but the torin looks like they have a spot near the toe area that looks like it will tear (my other altras have torn in that same spot) - escalante doesn’t have that spot. 

Basically, escalante is my favorite road shoe ever and  is cushioned enough for marathon+ training. 

One note, I’m at about 200 miles and they’ve lost their original ‘spring’, but we are minimalist runners so that’s fine.
[egeah4w] (score 1, diepte 1) I know they are only ~20 but how do the fitkicks wear? Also, what kind of build do you have?
[egebym4] (score 1, diepte 2) I have a medium build. Not tall. 

The fitkicks probably have about 50 street miles and 20 trail miles before they start to tear at the seams. I keep wearing them till they fall apart. They have never given me a blister or problem while running.
[eged3zv] (score 1, diepte 3) Sounds like a house or gym shoe for me. Thanks for the info!
[egdjcak] (score 1, diepte 0) Vivobarefoot stealth 2, merrell vapor gloves, Vibram v-runs, Luna venados, all for road running and i use the Luna’s and stealths for everyday casual wear. 

Only other shoes I have is some boots for if I have to be outside multi ours in sub freezing weather and snow and a pair of vans that are used almost solely squash spiders in my house/basement.
[egdlocn] (score 1, diepte 0) Running: 

* Xero sandals (forget model, but I ended up removing their adjustable strap stuff and lacing myself on a pre-made sole.
* Xero Prio: Use for colder days, darkness, when I've had the sandals catch rocks or flip.  I also use these are general sneakers for errands, etc.
* Merrel VG3: too tight for my taste, but I use them occasionally when I forget (apparently).

Non-running:

* Sperry Gold Cup Boat Shoes - highly recommend the gold cup for comfort and durability.  May replace them with a  zero drop brand when they do go.  I overexerted them a the sole leaks in the wet now - not a good feature for a boat shoe...
* Sperry loafers (black) - my most frequent work shoe in a business casual environment.  These are pretty much zero drop, but are too loose for my taste now.  I feel like I'm sliding around.  Will be replaced with Lems 9to5 when they wear out. 
* Xero Hana - around, errands.  House slippers without putting on the back.  Made excellent hospital shoes for my wife when she had our twins.  Easily paid for themselves on that alone.
* Rainbow flip flops - Used to wear almost constantly as a Floridian, particularly through college.  The arch is annoying now, and they aren't as stable as being barefoot.  Now I prefer the Hanas or sandals (though I may go with a more normal looking sandal in the future.

There are a few other pairs in my closet that I never wear: two different sneakers, wing tip Oxfords that are virtually new from right before I found this hobby, tux shoes.  I should declutter the floor of my closet...
[egdm0bo] (score 1, diepte 0) Lems Boulder Boots - I wear these pretty much every day

Lems Primal 2 brown - I have an old hole filled pair I use for exercise and short dry hikes/canoeing

Lems Primal 2 black - casual wear in warmer months

Lems Mariner - If I need something a little nicer looking

Kuuva 4 Hiking Boot - Most hiking (I live in Scotland)
[ege75es] (score 1, diepte 0) Currently in heavy rotation:

* Lems Primal 2 - to work and every day most of the time. 
* Lems Boulder Boot - usually for rain, sometimes as a "nicer" shoe (black canvas, have had them for years now).
* Softstar Runamoc Dash - runs, hikes, workouts, sometimes non work everyday. 
* Luna Oso Flaco - runs (trail or longer road)
* Sanuk flip flops - around the house. 
* Barefoot - around the house, occasional short runs. 

Less often but still come out periodically:

* Xero Prio - runs and workouts now and then.
* Softstar Moc3 - runs occasionally.
* Xero Venture - runs.

Retired:

Too many to name.
[eger6j2] (score 1, diepte 0) Too many.

Casual: New Balance Minimus MT10, Merrell vapor gloves, Altra Samson and vibram CVTs, Xero 4mms.

Road Running: barefoot, vibram elx and v-run, Altra Escalante Racer, Xero z-trail

Trail: Merrell trail Glove, Altra Superior 4, Xero Z-trail
[egeutw0] (score 1, diepte 0) Sorry this is more zero drop vs minimalist...I could really use some cheap casual no drop shoes.  I have run in Altras for 6 months and will invest in some flat flip flops soon and when I have meetings I just wear normal dress shoes and deal with it (I'm driving or sitting in a meeting room 90% of the time after all) but I don't think I can afford continuing to buy casual Altras just for regular life.  

Any ideas?  Are there regular shoe brands out there that are zero drop that I just don't know about?  You type zero drop into google and the algorithm gives you only the fancy shit.
[egexmej] (score 1, diepte 0) xero hana's, coaltons for general daily wear/office shoe

lems boulder boot for commute to work in a car and sometimes the office

lems primal 2/xero prios for gym shoes

NB minimus mt10v1 for stationary bike in my basement

i have some sanuk sidewalk surfers as well for the summer i sometimes wear
[egf3mah] (score 1, diepte 0) Earth Runners for running and hiking.

Fitkicks for casual wear and yard work.

Xero Pacificas are my warm wool shoes for cold weather.

Softstar bullhide leather soled Dash Run Amoc for dress shoes and ballroom dancing.
[egf7n1i] (score 1, diepte 0) 8+ pairs of vibram fivefingers for walking, hiking, running trails and road.
[eggmdla] (score 1, diepte 0) Work:  Lems Primal 2, Lems Boulder Boot Leather, Lems Nine2Five, Softstar Shoes Hawthorne Chukka

Almost Everything Else: Bedrock Cairns, Xero Shoes Hana

Running: Bedrock Cairns
[eglgqsh] (score 1, diepte 0) Hiking and running:
OG Luna sandals
Vivo Primus Trek
Xero Prio
Skinners

Winter:
Tadeevo

For work:
Vivo Slyde

Just bought 3 Vivos with the recent sale: Scott 2.0, Primus Lux and Borough
[egu4ums] (score 1, diepte 0) Merrel vapor glove 3s for exercise, vivobarefoot primus lite for casual and exercise, earthrunner sandals for summer, wildling boots for winter, vivobarefoot motus for tennis and basketball
[ei2bx5y] (score 1, diepte 0) I've started to get into minimal shoes seriously only recently. I previously had some knock-off FiveFingers that I only ever wore at the beach. And they were the kind that tightened around the ankles so they actually cut into them.

&#x200B;

Anyway, since I've started wearing minimal shoes more seriously, I've only got two at the moment: Vibram V-trek (casual, everyday wear) and Vibram V-Alpha (hiking, going to the beach, etc.) Considering getting a pair of Vivobarefoot boots for my workplace.
[em1xy5b] (score 1, diepte 0) I only wear barefoot shoes now, but I do have 2 pairs of fancy boots for winter that I tried to get as small a heel as possible, still try not to reach for them unless its very cold or slippery as they make my heels hurt so much. But I have the xero shoes Prio and Lenas and the DIY sandals too. Prios for walking/hiking/sport/ mostly everyday use, and the lenas I now keep mostly for when I need a black shoe at work. They both need to be replaced though as the insides have a lot of wear (to be fair though, because I slip them on when still tied) and the toe portion of the soles are coming apart from the shoe, I do wish they would sew the soles on top of the glue, it would be easy to have it blend in and not be seen, other minimalist shoes have sewn soles... but I have had them for, gosh, maybe 3 years, and TONS of use from all my jobs involving a lot of walking. And my knee pain from a mildly improperly tracking knee cap has all but vanished, only if I go way too hard during sports would it ever come back, so no going back to regular shoes for me!!  


I do want to look at other brands for replacing the Lenas though, something with a bit more style, they aren't the best looking in my opinion and I like to get the most use out of as few shoes as possible.
[eph2mba] (score 1, diepte 0) Here's my list:

\-2 pairs of VFFs (KSO & Komodo Sport). Use mostly for workouts.

\-1 pair OG Merrell Trail Gloves. Use for general wear, and sometimes running.

\-1 pair Lems Nine2Five (for work)

\-1 pair Xero Shoes DIY huaraches (for running/summertime)

\-1 pair Bedrock Cairn 3D sandals (for hiking)

\-1 pair Merrell All Out Blaze water shoe (for hiking)

