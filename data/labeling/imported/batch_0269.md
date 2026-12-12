# Label-batch batch_0269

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
Schrijf het resultaat naar `batch_0269.labels.json` in dezelfde map, als JSON-lijst:
`[{"post_id": "...", "label": {...ThreadLabel...}}, ...]`, één item per thread
(3 threads: 1vjqz2i, 1v9xz5p, 1kfh003).
Importeer daarna met: `python -m vocscraper import-labels`

=== THREAD 1vjqz2i ===
SUBREDDIT: r/walking
DATUM: 2026-08-09  SCORE: 56  REACTIES: 71
TITEL: How to walk for a long time without feet hurting?
POST (source_id=post):
What kind of shoes are people wearing? I see many posts about people doing upwards of 20,000 steps, but my feet hurt between 6000 and 8000 steps! I currently wear some waterproof merrells tennis shoes and rotate between two pairs of them. The kind of foot pain I get is a similar feeling to what I feel after standing for a long time. The whole bottoms of my feet turn red.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[p2nfxoc] (score 39, diepte 0) Brooks Ghost Max! I can't do my 10,000 steps a day without them. The ghost max 3's are on sale on Amazon for $109 currently.
[p2nwuzp] (score 22, diepte 0) time. 

keep it up, increasing slowly, and you’ll be where you want in no time
[p2ng82j] (score 19, diepte 0) I have had good experience with asics
[p2nu61x] (score 19, diepte 0) Stretching legs and feet is important :) PT exercises/stretches have also helped me!
[p2nfizw] (score 15, diepte 0) Brooks.
[p2nha7z] (score 15, diepte 0) Hoka Bondi.  
I can walk all day in them!
[p2ny0qf] (score 9, diepte 0) \+1 brooks ghost. Make sure you're replacing your shoes every 500 miles. I used to not do this and I dealt with the pain for weeks bc I just though I walked a lot. Shoes are expensive but your health can be too 🥲
[p2o3xvp] (score 8, diepte 1) ASICS are my go to .. I’ve had this pair for about 6 years now lol   


https://preview.redd.it/8807ohg1kdih1.jpeg?width=3024&format=pjpg&auto=webp&s=90dafb09a25c8399454bbfc5797c35be2690a2ef
[p2nqrbu] (score 8, diepte 0) Brooks Glycerin or Ghost... try the Max versions on if you think you might want extra cushion
[p2o14j4] (score 8, diepte 0) I got cheap Chinesium walking shoes (Nortive8) for exactly this reason. They are comfortable but as an added bonus I have walked so much more that my own tolerance has improved a lot. I can now wear sandals on the hottest days and easily get to 16k steps without turning my feet into hamburger.
One other thing I learned from x-country skiing 10km per day through winter... Merino wool socks! I got some short ones to wear in the shoes and the difference from regular cotton socks is drastic! No blisters.
[p2nh48i] (score 6, diepte 0) I wear Hoka Clifton 10s.
[p2nso08] (score 6, diepte 0) new balance
[p2ok21d] (score 6, diepte 0) Altra Escalante.

The main two features are: wide toe box, zero heel-to-toe drop.  These features let the foot do its natural thing, except with more padding.  It's sort-of a different approach than most shoes, but I find it very helpful.  (There is a waterproof version too, but I haven't tried it yet.)
[p2ntyx2] (score 5, diepte 1) I bought these after using Nike Air maxs.....holy heck are Brooks amazing. Had to get used to the rocker aspect of them, but now I dont leave the house without them.
[p2owgmi] (score 5, diepte 0) I haven't got a recommendation for shoes but I highly recommend ibuprofen gel after a long walk. Rub a tiny bit on the soles of your feet just before bed.
[p2pgcdg] (score 5, diepte 0) I actually hate Brooks and Bondi and all the new shoes with with mega foam bottoms.  I wear New Balance 608's,  old school.
[p2nrwn6] (score 4, diepte 0) Good ($$) insoles are a must. For shoes or boots that can't be resoled, the insole, midsoles and sole are the parts that wear. You can and should replace a 'non resoleable' shoe as soon as the sole and/or midsole 'wears out'.

The problem for many soles is that 'heel strikes' on concrete wear out the back corners of the sole and midsole unevenly so the rest of the shoe can look fine but...

Also, keep in mind that many of us who are walking that mileage are also either hiking or using trails that don't wear out resoleable boots in the same way concrete or asphault wear out Merrel, Keen, Oboz and various other brands.

So you can consider resoleable boots and replacement of insoles.
[p2oawj2] (score 4, diepte 1) So the past two days ive stretched before my walk (and when i got up in the morning, and my foot pain is so much better)
[p2o1d1a] (score 3, diepte 1) Nailed it.  They are the only shoe I wear since I found them many years ago.
[p2q260f] (score 3, diepte 1) I have the same shoes! So comfy!
[p2ol263] (score 3, diepte 2) https://preview.redd.it/8fnk5sycxdih1.jpeg?width=3024&format=pjpg&auto=webp&s=b6a1f51cc83a6155e9b9bc4f8b31ca34cb05e620

  
My gel nimbus 14 are over a decade old :) they’re still solid bc they were my back up pair, and then I stopped running for many years, but now they’re back getting good use for daily walking!
[p2nllnw] (score 3, diepte 1) Yes, Bondi
[p2no2x2] (score 3, diepte 0) Nike Vomero plus. I walk 20k a day
[p2nuloq] (score 3, diepte 0) New Balance 860 or 1080. Brooks Ghost or Ghost Max or Glycerin. Hoka Bondi or Clifton.
[p2ob1bm] (score 3, diepte 1 OP) Ohhhh, super helpful info on when to replace. Thank you!
[p2q9orx] (score 3, diepte 0) Hoka Clifton 9 has been pretty good to me. They’re pretty much done at this point and I am currently testing out the Hoka Clifton 11 (re-design)
[p2nko1t] (score 2, diepte 0) Best footwear depends on the terrain.

I walk 11-13 miles every single day with occasional 14-17 mile days and have done for the last 16 months - a lot of it on road/sidewalk surfaces.

Up until recently, I'd only ever worn North Face Men's Hedgehog Hiking Trail Shoes for everything from alpine hikes to sidewalk strolls. They're comfortable, sturdy, stable, waterproof and supportive.

A few weeks ago, I got pair of Brooks Glycerin 23 for the walks over that specific terrain. They're a lot more cushioned and lighter, much better on that specific terrain. Took me a couple of weeks to adjust to the totally different feel, but now that I have, they're wonderful.

BTW, I still use the North Face for Trail walking. They're peerless for that type of ground.
[p2nmrm2] (score 2, diepte 0) Good shoes, practice, time
[p2o4rfa] (score 2, diepte 0) I found Inov8 they allow my foot to form to the walking bed. They have good grip and are super comfortable. I wear their waterproof hiking shoe. It cost about 135.00. I also had good results from Asics but those cost about 165.00. 

I found good walking shoes on sale at Sierra trading online for about 1/2 off retail. 

Good luck, happy shoe hunting. 😁
[p2o5l0z] (score 2, diepte 0) I use Orthofeet
[p2pe264] (score 2, diepte 1) I second Altras! They are what I run in, because of their wide toe box. They have different ones with varying levels of cushion. 

I also love my Luna Sandals, I've walked hundreds of miles in them, on all terrains, I couding concrete. They allow for natural strides and are the best for helping your feel get stronger.
[p2qa5rv] (score 2, diepte 1) Yes!!  I’ve been in vivos only for years, but running/walking over 5k they were making my feet hurt. The Altras give me the barefoot feel with just enough padding to protect my feet, especially my heels.
[p2ooc4d] (score 2, diepte 0) After reading a lot of reviews I got trail running shoes - ended up with Brooks as the brand.  Seems to have helped!  You might consider a consult with a running physiotherapist where they recommend shoe types or a Sports Podiatrist who does the same - keep in mind some will examine your foot and say exactly what shoe and model you need some will just say shoe type
[p2ophdr] (score 2, diepte 0) Brooks Ghost. 

Get last years. There was a weird heel thing with this years.
[p2oqjva] (score 2, diepte 0) People are quick to assume that new shoes will magically make things better. Proper footwear is crucial, but there’s so much more that needs to be considered. Perhaps it's your gait. Maybe you're overstriding. Maybe you're misaligned. Proper mechanics are just as important as footwear.
[p2rj384] (score 2, diepte 2) Exactly!
[p2pmgxe] (score 2, diepte 0) Physical therapist here. Time and consistency. Slowly increase your steps week by week. That’s the only answer. Good shoes will only get you so far. You need to build muscular endurance.
[p2pw8tf] (score 2, diepte 0) Skechers Go Walk Slip-Ins - extra wide. Smooth as butter.
[p2o6b64] (score 1, diepte 2) Kayano? I love Kayano but my threads are getting thin
[p2rq9gf] (score 1, diepte 2) What model are those
[p2tes7w] (score 1, diepte 3) gel nimbus 14 (no longer made), but I think they’re comparable to gel nimbus 10.1, which is currently on the market
[p2rq8b8] (score 1, diepte 1) What model
[p2telu6] (score 1, diepte 2) gel nimbus 14… they don’t make them anymore, but they still make gel nimbus. I’m lookin into gel nimbus 10.1 for my next one.
[p2rqe2j] (score 1, diepte 1) 860 is a stability shoe. The 1080 is not…
[p2p995r] (score 1, diepte 1) I love nortiv8! I have three pairs, the thick soles are what sold me.
[p2oahjt] (score 1, diepte 0) Good hiking shoes. Good socks. Some people bring more than one pair so they can change them. Moleskin to prevent blisters.
[p2on53v] (score 1, diepte 0) I have a few pairs I rotate through for work where I do on average 20k steps. Now these are only recommendations because I’m not a pediatrist. My favourites; 

Saucony Guide 18   
Brooks Ghost Max 3  
Brooks Adrenaline 25   
Nike Vomero 18
[p2onmbi] (score 1, diepte 0) Altra Olympus, you can thank me later.
[p2or94h] (score 1, diepte 0) Brooks Adrenaline GTS. Game changer.
[p2oudyb] (score 1, diepte 0) Vomero Plus and 361 Popblaze 6 for me
[p2rivka] (score 1, diepte 1) I don’t like thick soles, I’m afraid I’d turn my ankle!  I like ground feel with just a little padding.
[p2rpfwt] (score 1, diepte 1) I wore Ghosts and New Balance and my feet were screaming. The thick soles are the only ones (so far) that keep them from hurting that much. I didn't want the big thick soles but it turns out I have to have them.
[p3h8k8w] (score 1, diepte 1 OP) Muscles in the bottom of the feet?
[p3icrc7] (score 1, diepte 2) All of your leg muscles, but yes also your feet! Just because your muscles are STRONG enough to walk doesn’t mean they have the ENDURANCE to work for long periods of time.  Like any other activity, you have to build up your tolerance. 

Idk anything about your past relationship with walking, but if your previous normal was a very low amount of steps, you have to slowly increment your daily steps. Be patient but in time you’ll be able to walk longer!

I feel like that’s the secret, but at once I was silly enough to not answer your ACTUAL question , I do have two pairs of Brooks Ghost Max 3 that I alternate between for walking and working. I don’t replace my shoes until there is significant wear at the bottom so maybe once every year or so.
[p2po2k7] (score 1, diepte 0) I bought real hiking shoes and haven't had sore feet since. Lowa Renegade.

https://preview.redd.it/vu5xu8qlveih1.jpeg?width=1801&format=pjpg&auto=webp&s=34a4e1f8e028b7eb05a13dc1299a6a85bc55720b
[p2po7xo] (score 1, diepte 0) Brooks are the best!  If you have one nearby, go to a store that specializes in running/walking shoes.  They will analyze your stride, arches, etc., and advise the best Brooks shoe for you.
[p2ppyve] (score 1, diepte 0) Orthofeet has some great walking shoes and they come with inserts you can change out as needed
[p2pucfe] (score 1, diepte 0) It’s your shoes. That’s the problem.
[p2q6kd4] (score 1, diepte 0) I have high arches and while I love my new balance, best shoes for me are Birkenstocks. I can walk 15k on concrete without feeling anything, it’s amazing
[p2q7bnr] (score 1, diepte 0) Walk more regularly and more often and it becomes easier and easier. While I don't keep track of distance or steps anymore , I can go out for 50k+ any day with no issues
[p2qbsw9] (score 1, diepte 0) Brooks ghost 17
[p2qme50] (score 1, diepte 0) Saucony Echelon 10 with custom orthotics. Total game changer.
[p2qqcne] (score 1, diepte 0) I fell in love with Diadora Nucleo.. its like walking on a cloud
[p2qrtrc] (score 1, diepte 0) I just bought Nike Pegasus 41 running shoes and I keep saying wow I am SO glad I bought these shoes. I was wearing Nike frees before and man did my feet hurt.
[p2qu18h] (score 1, diepte 0) This isn't the same answer for everyone. Somepeople swear by Nikes, but I can't do them. For me, I need New Balance. 
An interesting aside- least year I saw ap podiatrist to be fitted for custom orthotics. He told me the worst shoes for your feet are Nike because they're too flat. Also, Crocks are bad for them.
[p2r01yh] (score 1, diepte 0) I may be weird but I wear classic converse low shoes and they are the only yea I ca walk 15,000 to 20,000 steps daily without feeling foot pain
[p2r0bst] (score 1, diepte 0) Hokas. I have walking shoes and hiking boots
[p2razxr] (score 1, diepte 0) Shoes are always huge!
[p2rb1ip] (score 1, diepte 0) Altra Escalante
[p2rp8b9] (score 1, diepte 0) I recently asked this group a similar question. Search for it for some great answers. The answer for me was Hoka Bondi with superfeet or Powerstep inserts. Powerstep are very hard and rigid, and hurt a little, but Superfeet aren't quite supportive enough. I'm still figuring out which one is best. But huge thick soles and arch support seem to be my solution.
[p2rr2bc] (score 1, diepte 0) I can go 25000 steps with my HOka's and have never had even an ounce of soreness. LOVE these shoes.
[p2rzqfk] (score 1, diepte 0) I splurged on Nike Vameros before a SoCal vacation where I did 30k steps at Universal and 20k at Disneyland. I was definitely feeling it by the end of each night but it was super manageable and that was after probably 10 hours. I recently walked 8 miles aka roughly 3.5 hours with the same shoes and while my legs were definitely a little sore, it would have been 100 times worse with inadequate shoes
[p2sk9mw] (score 1, diepte 0) Get some shoes with squishy soles. I have merrel Moab and have realised they aren’t the best for long walks. I switched to merrel speed strike 2 trek and they made so much difference.
[p3evh9y] (score 1, diepte 0) You adapt over time.
[p8oiugj] (score 1, diepte 0) Hoka Clifton 9 and 10. I walk 6 miles a day and rarely do my feet hurt.

=== THREAD 1v9xz5p ===
SUBREDDIT: r/walking
DATUM: 2026-07-29  SCORE: 14  REACTIES: 69
TITEL: Plantar fasciitis? Let’s create data
POST (source_id=post):
One of the most common injuries for heavy walking is plantar fasciitis

There is very little research and data on this injury and how to treat this injury no one seems to agree on this

So I’m going to create something that helps everyone figure out the top fixes 

So for those of you who have had plantar fasciitis and are 100% cured or pretty close to it 

comment down below the number one thing you did that you feel like helped the most first and then separately you may include anything else that helped

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[p0havf4] (score 24, diepte 0) A glance at Google Scholar suggests there is actually quite a bit of research and data about it. Why wouldn't there be for a common injury?
[p0h6r6g] (score 22, diepte 0) Rest and orthotics from a podiatrist, then gradually increasing pace and distance
[p0hc6e5] (score 19, diepte 0) Stretching my calves.  Tried pretty much every other remedy and nothing fixed it until I started stretching my calves properly.   Now I try to be proactive and stretch before, during and after walks but if I forget and I feel even a slight twing of it coming on I stretch and voila! gone.
[p0hrqov] (score 13, diepte 1) Same. Once I caved and bought the $500 orthotic custom molded inserts, along with easing up on walking for a bit (as exercise), within 10 days I was completely cured. I’ve never had it again.
[p0hshfm] (score 10, diepte 2) Have you tried looking? There is bloody loads of data.

The human body is complicated. There are endless conditions and diseases which have been studied for centuries but can't be easily resolved for everyone (or even many people).
[p0hkoos] (score 8, diepte 0) new shoes
[p0im7x3] (score 7, diepte 2) And so your solution to "very very very little" data is... to ask randoms, some of whom could be bots, what their anecdotal evidence is and that's gonna be more educational or informative?
[p0hi3zr] (score 6, diepte 0) Random cheap insoles from Amazon in my 1080 new balances, specifically the v14 version for some reason.
[p0hn8ap] (score 6, diepte 1) Same. I've been through orthotics, stretching, medical boots, physical therapy, steroid shots, and plantar release surgery on both, now I'm back to orthotics and stretching again. The joy of it all!
[p0hao57] (score 5, diepte 0) A combination of cortisone shots from the podiatrist and manual adjustment, dry needling, and TENS unit treatment from the chiropractor. 

I also did physical therapy, but that didn't help much while everything was still inflamed. I've used the exercises I learned there to continue to strengthen up after receiving care from the podiatrist and chiropractor.
[p0jpvpt] (score 5, diepte 2) No. People have had it for years because it can be very difficult to treat and resolve - which is exactly what the large volume of literature shows and why the large volume of literature exists. 

Illnesses that are hard or presently impossible to cure are exactly the ones that attract a lot of research - Alzheimer's, cancer, MS, etc etc.
[p0hz9yd] (score 5, diepte 2) Ugh I wore a night time boot and a daytime boot for MONTHS and it only helped the tiniest bit. I'm so sorry.
[p0hu1l8] (score 5, diepte 0) I've had it in and off over the years. If I have a sedentary job and switch to something on my feet or suddenly need to walk more, it'll come up. But generally I prevent it or reduce it by rotating my walking shoes. I have Merrill hiking style shoes and basic converse and I never wear the same shoes more than 3 days in a row. My days off from work I wear whatever. Stretching the ankles and calves and squatting down a few times a day helps too.
[p0i9hs6] (score 5, diepte 0) I tried orthotics and just not walking as much but neither one helped. I suffered for at least a year. I got one of these splints and wore it while sleeping. It keeps the tendon stretched out so you don't have that burst of pain in the morning when you step on your foot. It's been a couple years now and I haven't had a recurrence!

https://preview.redd.it/pclfwllad7gh1.jpeg?width=1440&format=pjpg&auto=webp&s=1c4642f8510b217d5326065deb9ac552a331036c
[p0hl2n8] (score 4, diepte 0) Had?  Lol. It never goes away.   
Stretch, good shoes, good insoles, fight through the pain.
[p0imac6] (score 4, diepte 0) “Let’s create ~~data~~ anecdotes”
[p0ix6y6] (score 4, diepte 0) This won't be data, but I have gotten my pain level down to maybe 5% of what both were at two years ago by ignoring traditional advice.  I used to do everything the podiatrist told me -- orthotics, expensive cushiony shoes, rest, ice, various splints, etc. I didn't get better, I got much worse. I was to the point I sometimes had to use a walker to get to the bathroom in the morning.  I know people who have had unsuccessful surgeries for PF and I didn't want to do that. But I didn't just have PF, I had turf toe with one foot and a neuroma on the top of the other. Heel spurs in both.  My lower legs were completely stiff and sore. I nearly fell down the stairs every day.

I finally decided to try the opposite of what the doctors told me -- minimalist shoes, *more* walking, no orthotics, no recovery sandals-- just bare feet in the house. Ignore the fact I have high arches, ignore that I pronate.  From what those PT guys on youtube said, I had been letting my shoes do all the work and my feet muscles were atrophying.  I googled all the weird ways people fixed their feet and tried them (walked backwards in the house for a half hour every day as a stretch for the back of the legs, used a rebounder barefoot, used red light therapy). I fast either 19 or 20 hours a day and I think that helps a lot too. The neuroma didn't go away until I started fasting again for several months.

My next goal is to really work the glutes because I hear weak glutes may be the cause of PF in the first place. Any time we have a large muscle we're ignoring, there can be ripple effects.

I have a few minutes of manageable pain now right when I wake up, that's all.  Didn't get there overnight. I walk around 15-16k steps/day. I've been lurking here for a while. Hello! Nice to meet you!
[p0hpfed] (score 3, diepte 0) The boot. Then stretching
[p0ifx0l] (score 3, diepte 0) I got thicker soled shoes with inserts and always wear double layer socks. I stopped walking barefoot. Lots of stretching. After 6 months of little improvement I started swimming daily. After a month of swimming I could go on walks again.
[p0k7hn8] (score 3, diepte 2) So glad to hear it! The last thing the podiatrist told me was not to become one of those "barefoot people" because that would *really* mess up my feet!
[p0kv8ef] (score 3, diepte 4 OP) U walk 100 miles a week on concrete in barefoot shoes? Which ones?
[p0jf72v] (score 3, diepte 0) It started clearing up for me when I actually *stopped* wearing special shoes/slides designed to help plantar fasciitis around the house. A friend had told me they healed when they were advised to go barefoot around the house and it cleared up for them. Maybe it was some weird reverse placebo effect, I don’t know.
[p0m67h2] (score 2, diepte 4) > I spend 12 hours a day every day looking 

Looking where? In the forest?

Go look at Google Scholar or Pubmed.

> nobody agrees on anything

Again, the human body is complicated and there often isn't a single simple solution. Asking for random Reddit comments isn't going to fix that.
[p0hsrx8] (score 2, diepte 0) 1.  Boot, 24/7 (they make a sleeping boot)

2. Birks in the house. 

3. Numerous, like up to 10x/day, changing of shoes - flip flops then stiff tennis shoes, then Dansko clogs, then Hey Dude, then socks, rinse and repeat - ALL DAY long whenever possible.  I was constantly changing shoes for about a year. 

4. Stretches before getting up. Every. Single. Time.  Stretch out that ankle before attempting to put weight on it. 

It never really goes away but I can work with it now and walk hours each day without too much pain.
[p0huhyp] (score 2, diepte 0) I cured mine walking and jogging barefoot on the grass.
[p0i4ogo] (score 2, diepte 0) Reckon it was just stretching the calves that sorted me. Tried the insoles, rest, all that, but loosening them up each mornin was what actually fixed it.
[p0ieepy] (score 2, diepte 0) I only wore 2 kinds of shoes: dansko clogs and fit flops. Those were the only 2 brands that didn’t cause horrible pain. I had to put them on from the moment I slid my feet out of bed. They worked to cure it, however. After it was cured initially if I went a few weeks without wearing either of those brands, it came back. Now they are both heavily in my shoe rotation and I’m fine. I never walk barefoot, much as I love to, as it immediately becomes aggravated again.
[p0is5s5] (score 2, diepte 0) All the exercises, stretches, shoe inserts, night-time brace things, etc. that my podiatrist suggested were slightly helpful, but any bit of straying from the intense regimen had the PF right back where it started within a couple of days. Once I started wearing barefoot shoes, everything got better, stayed better, and I would now consider myself completely healed. I don’t even have to wear only barefoot shoes all the time, but they are my primary walking shoes now and my PF hasn’t resurfaced in over 3 years.
[p0k4drd] (score 2, diepte 1) Yes! I did the same-- switched to barefoot shoes and improving my foot strength and have had no issues since. (Am so relieved, too-- my brother had surgery to fix his and it came back, and my own PF was debilitating. I thought it would end up being some sort of lifelong thing but at this point I'd consider it completely healed.)
[p0kurrq] (score 2, diepte 1 OP) Thank you for that story very interesting consider strengthening the calves as well single leg calf raises helped tremendously for me 40,000 steps the other day zero pain no more morning pain either just about completely cured
[p0jdu0g] (score 2, diepte 0) Stretching my calves before walking.
Rolling a plastic bottle full of ice under my foot at my desk or easy chair in the evening. 
Better shoes.
[p0l4r0n] (score 2, diepte 0) Went to my sports injury guy. He did a bit of work on my calves and told me which stretches to do. No further issues.
[p0l5noa] (score 1, diepte 4) I think it's more that there are multiple conditions that can cause the flavor of pain we call plantar fascitis. I had tight calves. But my specialist also sent me to get an xray to see if I had torn fascia. I did not.

So a half dozen people might have different opinions, and they'd each be right in different cases.

It's like if you wanted to make a room dark, and one person said blow out all the candles and another said switch off all the lights and another said close all the curtains.

Each of them will be right, sometimes. It depends on why the room isn't dark.

And sometimes one is right for the wrong reason. A person runs to close the curtains and the draft they create blows out the candles. Stuff like that.
[p0ph5yy] (score 1, diepte 5 OP) The only data I know is teeny teeny tiny little studies, including like 40 people. There is very few actual studies on this. I really don’t know what you’re talking about. I mean I keep hearing it sounds nice but I don’t where are the studies. Do you have any links or sources? Probably not because they don’t exist.

The rathleff protocol? The tiniest study ever yeah I know about that again… VERY LITTLE DATA

People with a low IQ think they know everything
[p0pmdlz] (score 1, diepte 6) You don't actually have the first clue about how this works do you?

How have you spent hours searching and not figured out the utmost basics of research?

https://scholar.google.com/scholar?hl=de&as_sdt=0%2C5&q=plantar+fasciitis&btnG=

https://pubmed.ncbi.nlm.nih.gov/?term=plantar+fasciitis

Those should keep you busy for a few years.

If you are spending 12 hours a day then you might want to learn about evidence rating. Something which is very low to the point of meaningless when it comes to random single line reddit anicdotes.
[p0q78f3] (score 1, diepte 7 OP) Do u really need to to carefully articulate how wrong you actually are and publicly embarass you for calling out just how wrong you actually are? Fine 

One of the most interesting things I found while researching plantar fasciitis is how much we actually *don’t* know despite how common the condition is. An umbrella review looked at 96 systematic reviews and meta-analyses, which are supposed to represent the highest level of medical evidence. But only 4.2% were rated as high quality and 3.1% as moderate quality. Meanwhile, 17.7% were considered low quality and 75% were rated critically low quality. That means the majority of the research we rely on has serious limitations.

The most surprising part is that, despite hundreds of studies, the treatment with the strongest and most consistent evidence was shockwave therapy (ESWT). Coincidentally, it is also one of the treatments that costs the most money and requires access to a clinic. The success rate still is not very high 

plantar fasciitis is still a condition where science has more questions than answers. We still don’t have any understanding whatsoever on why some people recover in weeks while others suffer for years, which biomechanical factors actually matter the most, there is no agreement on that whatsoever or why some people respond to stretching while others need strengthening, how to determine who needs what and what the ideal long-term prevention strategy is. For a condition affecting millions of people, it is surprising how many areas remain under-researched
[p0hst8g] (score 1, diepte 0) I deal with plantar and one thing that helps is one of those leg compression machines from Amazon
[p0hvwgk] (score 1, diepte 0) Lots of walking, stretching the calves, ankles and toes. I go dancing a lot and jump around on the balls of my feet.
[p0i5m46] (score 1, diepte 0) Appreciate this post!

I've had this in both feet on and off for years. My doctor was useless telling me it's caused by being overweight like wtf, I've only ever gotten it when I'm at my lightest because I'm walking a lot. I was told to use good runner, but I was using ASICS, which are apparently the best for walking. 


I've been crippled because of it and when you don't drive it's very restricting.  I'm Irish from Ireland don't having a car using a big deal. 


So how I've gotten rid of it each time was rest and heat/cold on my feet. I also now use new balance to walk and Adidas for daily running around the place. I never were shoes, boots etc just runners which ard trainers to the Americand.
[p0ieek8] (score 1, diepte 0) Stretch calves, feet and toes everyday as well as standing on a prana mat everyday for a few minutes. Got rid of mine quickly and it’s never come back but I also continue to stretch everyday
[p0iiowj] (score 1, diepte 0) 1. Orthotics from professional   
2. Physical therapy  
3. Daily stretching  
Those three dug me out of the hole. I had entirely lost the ability to walk. Now I walk 12000 minimum a day. I am incredibly thankful.  
I am currently trying to train my feet to not require the orthotics. I can walk barefoot inside and am wearing running shoes for half my walks. So far so good.
[p0k3jsd] (score 1, diepte 1) Barefoot / zero drop shoes were what worked for me too.
[p0itabb] (score 1, diepte 0) Good shoes, stretching every single day, and often rolling my foot on a ball.
[p0iu4w5] (score 1, diepte 0) Never stopped walking 4+ miles a day. 
I don't know exactly what fixed it because I did all of the following:
1. Iced the painful area for 20 minutes after each walk. 
2. Used recommended arch support shoes (recommended by podiatrist)
3. Used a plantar fasciitis night splint
4. Received two steroid injections, 6 weeks apart. 
100% cured.
I battled this on my own for several months worth no improvement before going to the podiatrist.  By the time I went, I was in pain with every step all day long. I did not utilize ibuprofen or naproxen as I have side effects from these.
[p0iul1r] (score 1, diepte 0) Wearing the brace/sling/splint at night. Cured it 100% in a week or so.
[p0k885i] (score 1, diepte 3) I was told the same! My mom had terrible foot problems and needed orthotics all her life, so I grew up being told that my high arches were going to doom me to the same. Instead I did everything you're not supposed to do-- barefoot shoes with no cushioning or arch support-- and my feet today are completely healthy and happy. (I walk a crazy amount too-- over 100 miles a week, mostly on city streets-- so it's not like they're not being tested.) Love so much that you're listening to your own body too.
[p0rt02s] (score 1, diepte 5) I started with Whitins but now just use Feiyues-- those martial arts shoes-- with the insoles removed. My feet are pretty narrow so the Feiyues are roomy enough for them to flex; I like them in part because I'm a bit of a minimalist and as a go-to shoe they can be used for pretty much anything.
[p0mpcug] (score 1, diepte 2) Thank you, I will try that!
[p0l2qb6] (score 1, diepte 1) I could have written your response word for word. I had the same experience from my doctor and after 9 months with no improvement I finally saw a physical therapist. She gave me the exact opposite advice from my podiatrist and I got better and back to walking/running without pain after 2 months. It was a regime of strengthening my foot, ankle, calves and glutes.  The custom insoles had been making my feet weaker over the years and stretching wasn’t doing anything. I had even tried a couple of cortisone injections and none of them helped.  It’s been almost a year now and while that foot does feel tighter than the other first thing in the morning, the pain hasn’t returned with increased mileage and frequency.  I continue to do the exercises she gave me 3-4 times a week. Lifesaver!
[p0m9nn7] (score 1, diepte 2) Amazing! What exercises are you doing to strengthen your feet?
[p0oj49r] (score 1, diepte 3) I have three that I’ve found to be most effective:

1) toe yoga - standing or sitting alternate lifting just your big toes while keeping the rest down and holding for 10 seconds. Then switch and keep your big toes down and the others up for 10 seconds. I do 10 rounds each way of this and it’s easy to just do when you’re washing dishes or folding clothes, etc.  I will say it took me about 4 days or so until I could actually do it - the first few days I had to hold down the ones I wanted down with a foam roller until I could make the mind body connection. 

2) standing on one leg in front of a chair or back of a couch (something to provide balance if you need it) lean forward just slightly and rotate body slowly from the hips side to side (not just twisting at the waist) The goal here is going nice and slow and trying not to use the chair/couch for balance. It’s still challenging for me after a year. I do 2-3 sets of 10 each side. 

3) Elevated toe raises. For this I have two books that are a couple inches thick, separated on the floor.  Standing on one leg at a time, place your foot so that only your big toe and ball are on one book and your heel is on the other - basically your arch will have no support underneath. Then lift and lower the 4 toes hanging off the edge up and down, making sure to push down with the big toe.  This doesn’t work on balance so feel free to hold onto anything.  I do this as many times as I can before I feel a good burn along the arch of the foot, maybe 40-50 times each side. 

Hope that helps!
[p1352vl] (score 1, diepte 4) Thank you so much for this detailed reply! I am on it! I hope it will work 🙏🏻
(21 reacties met lagere score weggelaten)

=== THREAD 1kfh003 ===
SUBREDDIT: r/walking
DATUM: 2025-05-05  SCORE: 241  REACTIES: 63
TITEL: Growing up is realizing I will have to buy expensive orthopedic shoes every few months.
POST (source_id=post):
I just bought these on March 7th and it’s May 5th today when I got these new ones. I did the math and I’ve walked 600k steps (roughly 300 miles) in these. They are the comfiest shoes I’ve ever had and really helped me with my foot, knee, and back pain more than anything else. 

However I won’t lie that I’m super bummed to have to spend over $150 every two months to keep up with my walking habits. Since I hurt my back in June of last year I’ve learned a lot about walking and shoes and I know they are worth the money in the end. It beats being in pain for sure. 

Do you all find that walking on natural surfaces VS concrete makes a difference on the wear and tear of your shoes? Also- If anyone has any affordable orthopedic walking shoe recommendations let me know!

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[mqqp4cm] (score 137, diepte 0) What you can do is talk to a podiatrist, and get fitted for orthotics, which are prescription insoles. They can help fix your gait and save your shoes (and back and knees.)
[mqqyxgf] (score 88, diepte 2) I really just thought you were walking HEAVILY on one foot more than the other😭
[mqqkzua] (score 40, diepte 0) Are you sure you're not hopping rather than walking?
[mqqxyyi] (score 37, diepte 0) If you have a Fleet Feet near you, they will help you find the right shoes. No pressure from them to buy from their store either.
[mqqqf14] (score 31, diepte 1 OP) The right shoe is the brand new one for comparison.
[mqr0a9r] (score 29, diepte 0) Oofos are made for recovery, not for regular everyday walking on concrete. I use a pair of Hoka’s for walking and Oofos while I’m at home, so I would recommend something like that.
[mqrb1ad] (score 17, diepte 2) Lol maybe I missed that part in your description if not you might want to add that tidbit cuz I honestly thought something was wrong with your gait pattern
[mqri8xx] (score 16, diepte 1) That would allow OP to use more durable, but less (initially) uncomfortable shoes.
[mqrq897] (score 13, diepte 1) Any shoes you get at Fleet Feet will suffer the same fate as those pictured here. Fact is that aside of a few rare exceptions, most shoes don’t hold up on concrete for a long time.
[mqqqcji] (score 9, diepte 2 OP) That’s correct, the right side is the brand new shoes.
[mqr3oqd] (score 8, diepte 2) 20 years ago after bunion surgery, I needed to find a good supportive shoe that didn’t rub and was strong enough to provide good support and handle concrete. Post surgery I was still delicate and not walking as much but my regular normal has always been quite a lot because I don’t drive. I bought a pair of Keen’s sneaker/ closed toe sandal, hybrid,  and I never went back. I was really poor and could not afford to keep replacing shoes that were comfortable, but would wear out. Keens held up, even as my mileage picked up and I graduated back to my old long distance walking daily routine.

I have so many shoes from Keen now. Their waterproof hiking boots are supportive and amazingly easy to start walking right away without much or any breaking in needed. I have a collection of their classic sneakers/sandal hybrids. 
They are super handy because not only do I walk around to commute, I’m a dog walker now, so I am really on my feet quite a bit. 

Keen’s initial prices are not cheap although they do have sales. But they last long with a lot of mileage so I think you do save money over other shoes.
[mqqq0yy] (score 7, diepte 1) Lmao what do you even mean how? OP explained it in the post - they walked 300 miles in the left pair, the sole wore down, needed to be replaced. The right side is what it is supposed to look like.
[mqr2mh5] (score 7, diepte 2) Np! I’ve suffered from plantar fasciitis for over a decade and this combo has made my feet better than ever. My biggest recommendation is going to something like Fleet Feat and get a free scan of your feet to find the right shoe. Just because Hoka’s works perfectly for me, doesn’t necessarily mean it’ll be what your feet needs. Good luck!
[mqqncpy] (score 6, diepte 0) You're supposed to use both feet.

Kidding, but how does this happen?
[mqr4uig] (score 6, diepte 3) Omg - it must be one of those days LMAO
[mqqtajv] (score 6, diepte 0) If they wear like that they are not orthopedic man.
[mqqznac] (score 6, diepte 2) It's so very hard since our feet are so different. Oft a time sports stores have their "shoe guy/gal" who really know their stuff.

There's also a wide range in models from pronation to supination, every brand. My suggestion would be to hit a local trusted sports retailer and just ask.
[mqrjbs1] (score 6, diepte 3) I had plantar fasciitis hit me really badly almost 20 years ago. I went to an othropedic surgeon, he took a mold of my feet and ordered custom orthotics. I never had PF pain again ... except once. I went back and he told me to stretch my calves as the tightness of my calf muscle was not allowing the orthotics to work, so I did and he was right and I've been PF free since then.
[mqui4ot] (score 5, diepte 4) Those are a left and right shoe though ?
[mqtxfue] (score 5, diepte 1) Absolutely this. And note that it can take some time for your body to adapt to them, but they are game changers.
[mqriot8] (score 5, diepte 2) One thing you can do is wear your shoes until there is SOME wearing down, and then take a photo of the wear pattern on the shoes.

Or better yet, after the shoes are slightly worn down, go to a podiatrist, or high end shoe store and show them. They will be able to analyze how you are walking and make suggestions.
[mqr1j2y] (score 5, diepte 1 OP) Thank you for the recommendation!! I really love the support of these and how they don’t hurt me at all, even if I walk with a stomp. I will try something else for walking.
[mqufbi3] (score 3, diepte 4) Don't worry I thought the same thing lol
[mqqtiqs] (score 3, diepte 0) Surfaces totally make a difference on your shoes and your joints. If you can get on a softer surface- do it!
[mqsrhao] (score 3, diepte 0) i also grew up pretty poor, and the average lifespan of a standard, daily sneaker was 4-6 years, until i couldn’t fit in them, or until they fell apart at the seams. 

i didn’t realize until the past 6 months that replacing daily shoes every 4-6 months is the standard. it’s also quite ridiculous to me, and it’s made so much worse by the cost of high-quality shoes now.
[mqric86] (score 2, diepte 3) And had two right feet.
[mqsc649] (score 2, diepte 2) Oh good! I was gonna say you need an evaluation if one shoe looks like that. It’s insane how much easier it is to walk once you get your hips realigned.
[mqqzsn2] (score 2, diepte 3 OP) Thanks so much!
[mqr5fcd] (score 2, diepte 2) Find "neutral running shoes."

Also, get insoles for supination. Your Sole dot com sells them. They are also available at everyone's favorite/least favorite online retailer.
[mqrc9qr] (score 2, diepte 2) I also love Oofos and found the same issue with the soles wearing out after only a few months. 
I have Hokas and they are good but not as comfortable to walk in as oofos. I've switched to wearing sketchers at work and saving the oofos for the walks.
[mqrhtru] (score 2, diepte 0) You can get new soles put on most shoes; get a good pair with inserts and you should be able to get 2x the life out of the shoes before needing to buy new
[mqs9bgx] (score 2, diepte 0) It looks like you’ve got gait issues and are maybe dragging your feet. When I do 250-300 miles of standard walking in mine, the treads barely look worn.
[mqsdc6u] (score 2, diepte 0) I love my oofos, but I agree with others that hokas hold up a bit more on concrete so I wear them for walking. I do have a pair of oofos that I do wear just for walking sometimes though.
[mqt4uv0] (score 2, diepte 1 OP) Maybe that’s what growing up has taught me then.. walking a lot means buying a lot of shoes
[mqu0mtl] (score 2, diepte 0) I just laugh when someone says that walking is free! 

I rotate many pairs of Brooks, Saucony, ASICS, etc running shoes + insoles + longer laces and they are expensive. I wear out the mesh uppers before the soles look worn. I probably get similar mileage. I rotate daily because I want to avoid repetitive injuries. My fav are the Brooks Ghost Max since I am mostly on asphalt. 

I had PF years ago. I always add the original Powerstep insoles to any shoe or boot, even slippers and never go barefoot. I am looking at the utility of arch strengthening exercises (foot shortening) because this is getting ridiculous. 

Add in seasonal clothing, gear packs, water bottles and such and walking is an expensive sport!
[mqwzsc5] (score 1, diepte 5) Oh oops!
[mqriqn0] (score 1, diepte 3 OP) I can’t edit the post :(
[mqrqmdx] (score 1, diepte 1) What shoes have interchangeable soles??
[mqvfd3h] (score 1, diepte 3) Can you link an example, you mean like the soles literally detach from the shoe and you can slap a new one on? Like you can buy replacement soles? I am so confused about this.
[mqvu2h8] (score 1, diepte 5) These don’t appear to exist in the USA. I won’t believe it until you post a link of these interchangeable sole shoes.
[mqvwhqd] (score 1, diepte 7) You’re still not providing proof. What’s a brand I can google?
[mqqvww7] (score 1, diepte 1 OP) Do you have any recommendations for better shoes? I am still learning. I can definitely just do my own research but if you wanna make a suggestion I’m open!
[mqqx6pc] (score 1, diepte 0) Lol yeah concrete is gonna eat that foam
[mr3t0r2] (score 1, diepte 1) Do you use shoes at home?
[mr3v0wo] (score 1, diepte 2) No, my “home shoes” are oofos
[mqrc523] (score 1, diepte 0) Those are Oofos, which are recovery shoes, not walking shoes. You should get a pair of running shoes.
[mqrjlx3] (score 1, diepte 1) I never hear of them before. They are like crocs?

I might try a pair to use as indoor slippers if they are as comfy as everyone seems to say they are!
[mqsd3ne] (score 1, diepte 2) They are even better than crocs!
[mqrhzc7] (score 1, diepte 0) What kind of shoes are they?

Try this ... take the old pair, sand down the tread, then buy replacement rubber soles ($10 online) and some contact cement and glue the new soles to the prepared old shoes. Trim the new soles and try them out. Since you're going to throw out the old ones anyway, do this experiment. Should cost less than $20 to try.

The problem with comfy shoes is that the comfort comes from soft rubber soles, which in turn wear down fast. If you use things like rubber sole savers or even a layer of shoe goo, you can at least provide abrasion resistance to the outsole.

If the insole/midsole is compressed to the point that it's no longer cushioning, then they can be tossed, but here it seems like abrasion of the outsole is the real problem.
[mqt4ei6] (score 1, diepte 1 OP) Could it also be the surfaces you’re walking on or how much you weigh? I walk on exclusively pavement and concrete and weigh 77kg.
[mqt9gkq] (score 1, diepte 2) I weigh 91kg and walk on all different surfaces. But it’s more likely the softness of the sole in combination with the surface.
[mqtfogt] (score 1, diepte 3 OP) You’re right, and I definitely might drag my feet a bit- but I try not to! lol
[mqtgr2y] (score 1, diepte 4) My sister shuffles her feet and her shoes wear like yours. Many colleges with athletic programs offer gait training - my husband did it a few years ago and benefited greatly.
[mqt4pao] (score 1, diepte 1 OP) Yeah these are super expensive and I also grew up the same exact way. I would wear my shoes into oblivion but it was fine because my body didn’t hurt. lol. Now with knee, foot, and back pain, I basically have no choice if I don’t want to suffer!! & they know that because orthopedic shoe prices are unrealistic.
[mqsxwh8] (score 1, diepte 0) 300 miles is good for almost every exercise shoe as far as I know.
[mqto2so] (score 1, diepte 0) I had this same issue throughout my childhood.. i'd say even worse than this. Because my one shoe looked like someone has made a slant cut on the sole. 

I started practicing yoga and that fixed my posture and helped with the balance too. Now my shoes wear out the same way. No changing shoes every 3 months.
[mr06h6c] (score 1, diepte 0) Curious if they can be resoled?
[mr67z8b] (score 1, diepte 0) Oofos seem to wear down faster than other sneakers from what I’ve seen over the years.
[mqu3u6z] (score 0, diepte 2) Typical high quality ones. But most shoes today are made in one piece where you can't replace it so you have to look around

Thanks for down votes from all the reddit morons with the head up their own ass 😆
[mqvviug] (score 0, diepte 6) lamo. I guess Google isn't a friend of yours
[mqrrm12] (score 0, diepte 0) You can find these cheaper on secondhand sites like Poshmark or eBay.
[mqt08rk] (score 0, diepte 0) Maybe you should look into strengthening your feet and legs. You would be amazed what it can fix.
[mqvfu2y] (score -1, diepte 4) Yes. Pretty much like you describe it.
[mqrj9t3] (score -1, diepte 0) Try going to the chiropractor. I had one leg shorter than the other and she fixed it with a quick pull lol
[mqrqhkm] (score -1, diepte 1) I agree!
[mqqqbmm] (score -8, diepte 0) or maybe you "just" get some proper shoes where you can change the outer sole?

