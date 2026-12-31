# Label-batch batch_0400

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
Schrijf het resultaat naar `batch_0400.labels.json` in dezelfde map, als JSON-lijst:
`[{"post_id": "...", "label": {...ThreadLabel...}}, ...]`, één item per thread
(2 threads: 1m3cyp5, jwjths).
Importeer daarna met: `python -m vocscraper import-labels`

=== THREAD 1m3cyp5 ===
SUBREDDIT: r/rheumatoid
DATUM: 2025-07-18  SCORE: 12  REACTIES: 31
TITEL: Share which tennis shoes help your feet feel better
POST (source_id=post):
F50 The ball of my foot and toes ache when I walk during the day. I bought some Hokas and they felt too tight for my feet even the wide ones . I wear size 10 shoe these days. 

Which tennis shoes have been good for your summer outings with the family?

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[n3vw7eo] (score 8, diepte 0) I do like Hokas a lot. I always look for the ones with the most cushion. Brooks are good. On Clouds are good, too, but I always have to size up. I think the CloudVistas have the most cushion.
[n3vpyqg] (score 5, diepte 0) Aasics are always comfortable. They also have some orthopedic lines with extra support
[n3vqu7g] (score 4, diepte 0) Kiziks are expensive but awesome, esp. with joint stiffness. No bending over.
[n3wbvea] (score 4, diepte 2) Brooks solved my foot problems. They were $100, I've worn them hard for almost 2 years and they still look sorta good.
[n3w4dht] (score 4, diepte 0) For me it was all about widening the toe box. Narrow toe box prevented my toes from spreading out causing balance issues. Balance issues have the knock on effect of messing with my knees and hips, for example, my knees would buckle inwards randomly when walking and the rest of my body would compensate to not fall over. This would cause all sorts of issues in my toes, balls of feet, mid bottom foot, heels, ankles, etc. 

I went nuclear and started buying minimalist barefoot shoes off Amazon as they're relatively cheap for an experiment, and they made a world of difference for walking. There is a learning curve but the pain now is mostly in my calves rather than joints and ligaments. 

However these are pretty horrid for standing, are rather unattractive, and certainly not for everyone. 

The take away though is the toe box. You can still find wide toe shoes in other styles that work just as well if not better. Hiking shoes, especially is sized wide are amazing, but things like Crocs work just as well.
[n3vvkji] (score 3, diepte 0) I wear men’s runners now and it saved me life lol and my feet
[n3x567h] (score 3, diepte 0) I like Altra brand, they have a nice roomy toe box and the Olympus model has the most cushion. I walk/hike/jog 2-4 miles every morning with my dog and my feet feel great
[n3vu11z] (score 2, diepte 0) I wear hokas myself, but Brooks is another great Name in footwear.
[n3vzbtg] (score 2, diepte 1 OP) I still wanna get some Hokas gonna keep looking for a good fit.
[n3whazr] (score 2, diepte 2) I’ve had good luck with the Hoka Torrent.
[n3vwecp] (score 2, diepte 0) Brooks. I can't say they make my feet feel better, but they don't make them hurt any worse. I had the same problem with Hokas as you.
[n3vx1j0] (score 2, diepte 0) Birkenstock runners for me. They've been the most comfortable off the shelf runner, sandal, and shoe for me. My high arches like the support and my foot is the exact shape of the bed.
[n3vyefl] (score 2, diepte 0) Brooks have been great for me.
[n3w1gyv] (score 2, diepte 0) new balance 530, if you have a nordstrom or nordstrom rack near you you might be able to order to the store to try on in person for free and then return if they don't fit you. that's what I did, you also might want to look into custom made orthotics for your feet. they cost as much as a new pair of sneakers or more so it could seem like buying two pairs of shoes but I think it makes shoes that could be better better
[n3waapr] (score 2, diepte 0) Ortho feet and kizicks both make awesome shoes you can put on hands free, I found them to help a lot with foot pain
[n3x1u4l] (score 2, diepte 0) I wear the New Balance 1080s. Super cushions wide toe box. I’m good with the regular width, but they come in wide and extra wide too. I wear mine with different inserts, but they’re still very cushioned.
[n3x7dxl] (score 2, diepte 0) Skechers D'lites
[n3xflv7] (score 2, diepte 0) Croc
[n3xjek8] (score 2, diepte 0) When I had a bad feet flare, the only shoes that fit my feet were saucony. I hope you find something that works for you! I LOVE Alegrio dress shoes. I bought them on super sale on eBay, new without tags for $32. I love the Mary Jane’s, but they have a lot of different styles. Very wide toe box.
[n3ylw78] (score 2, diepte 0) Recently bought slip in skechers. My feet were killing me and i was looking for something a little more comfortable and a little wider. They’ve been quite comfortable so far. But the real kicker is me no longer having to bend down or hurt my hands while wrangling on shoes. 

Hands down the best decision i made this year. The ease of just slipping them on and off without any kind of hassle, WHILE STANDING, is the best gift i could’ve gotten myself.
[n3ynxqv] (score 2, diepte 1 OP) Ohhhh way cool! Gonna go try some on
[n3zvgbh] (score 2, diepte 0) Keen.  They have slip on Mary Janes with hiking tread that are perfect
[n41je72] (score 2, diepte 0) Hokas were comfortable, and so were Brooks.  My podiatrist recommended that I try G-defy shoes. These have been a game changer!   He said to get a rocker type shoe to reduce the amount of shock to the forefoot, which is where I have some pretty bad damage from my RA.  You can often find them on sale and are cheaper than Brooks or Hokas and much more comfortable, in my opinion. I took the advice of my dad's podiatrist and rotate shoes, so I have 2 pairs.
[n43815w] (score 2, diepte 0) Sketchers step ins have saved me. 
I wear the pickleballcourt shoes everyday.
[n43mels] (score 2, diepte 0) TOMS and New Balance Men’s Walking shoes.
[n46484w] (score 2, diepte 0) I love Ryka knit slip-on loafers.  There's just enough structure in the foot bed to provide support without pressing on anything that's inflamed. The toe box is wider without looking clunky. The knit fabric has enough give to accommodate swelling, and it's porous for hot weather. They're sufficiently different from athletic shoe styling that I can wear them in business casual settings without feeling underdressed.


I've walked 10 miles in a day wearing them without discomfort.
[nzpceb5] (score 2, diepte 0) Please look into Oofos sneakers, slides and shoes.  They're a game changer.
[nzse78o] (score 2, diepte 2) They're worth every penny.  I have the sneakers plus have two pairs of their slides for around the house and a pair of their flip flops for summer and love all of them.gou will feel the difference as soon as you take your first step.
[nzsh7uq] (score 2, diepte 3 OP) Sounds good to me! I need to go look at the styles and see which ones I want to get
[og03swk] (score 2, diepte 0) Have a match of tennis with me
[og058qj] (score 2, diepte 2) Same here , I don't know how to serve but i also suck at backhand , but i somehow try to attempt everything from forehand
[og05j4l] (score 2, diepte 3 OP) Yeah, I can definitely just do the forehand part backhand. Oh heck no lol
[og05qcl] (score 2, diepte 4) Our battle would be legendary, would you like to talk more about it?
[og05z0n] (score 2, diepte 5 OP) 😂😂😂 I know what you’re getting at so go ahead
[og064qg] (score 2, diepte 6) Haha , sent you a dm already
[og0674u] (score 2, diepte 7 OP) 😂😂😂
[n3w74d3] (score 1, diepte 1) Kiziks are my go-to tennis shoes also. I love them!
[n3xb96h] (score 1, diepte 1 OP) 😎
[oc0172i] (score 1, diepte 1) I just ordered a pair of Skechers (I’ve worn two pairs years ago and already a fan but this was before RA diagnosis) off QVC, I sized up a half size but didn’t think to change from medium to wide width. 😩 I’ll see what happens when they come this week.
[n3z0ubi] (score 1, diepte 0) I buy the insoles from Merrell and put them in my other shoes/sneakers. They help my foot issues for around $20 a pair vs way more for the pair of shoes.
[n3ziajf] (score 1, diepte 0) I wear Cloves at work, and honestly, that’s the best my feet feel
[n3zrftk] (score 1, diepte 0) I like.my new balance shoes, and my birkenstock shoes
[n41lf9w] (score 1, diepte 1 OP) Oh great ! Thanks for sharing this w me! I’m an active mom and I need something to help me. I need a better tennis shoe asap! Gonna look into the ones you mentioned! 🙂
[n465dsv] (score 1, diepte 1 OP) Okay! Cool thanks 😎
[nzqle3g] (score 1, diepte 1 OP) Been looking at them but wasn’t sure if they’d be worth it. Which ones do have?
[og04wx8] (score 1, diepte 1 OP) You’re definitely gonna beat me because I suck at tennis
[og06d38] (score 1, diepte 7 OP) I don’t see it
[og06gg0] (score 1, diepte 8) I just sent it ,you send me one
[oychpb9] (score 1, diepte 0) Man I don't know about it , I play barefooted as I suck at it lol

=== THREAD jwjths ===
SUBREDDIT: r/diabetes
DATUM: 2020-11-18  SCORE: 69  REACTIES: 31
TITEL: My father has diabetic neuropathy in both feet
POST (source_id=post):
About 20 years ago, since then he's stop drinking alcohol, switched to diet soda ( I know its not much better, but he's trying), took his meds and checked his sugar.  A lot of life has happened, let me give a very short overview.

My dad has battled addiction for about 17 or so years. he's been through rehab, relapsed and then found cocaine.  The pandemic has made it hard to find any, and he's been clean since early April (something good came from this shit year I guess ). He lost his house and moved in with his sister and brother about 10 years ago.  I recently found out he has not been taken his meds or really seen a doctor in the last 3 years.  a little over a month ago he told me he has a pretty bad wound on his heel.  Its a pretty gnarly ulcer, I clean his wound everyday.  We've been seeing doctors (primary, podiatrist)  non stop since then.  Slowly we are getting him back on track, its not easy.  He's stubborn, and a loud arguer.  He's depressed, doesn't shower ofter and eats whatever is easiest, McDonald's and Wawa.  So here's were I need some help. 

I want to put together a meal plan that would be easy for him.  I want to make the meals so he doesn't have to worry about anything but his meds and his dog.  Tips and recipes, any advice really, would be very helpful.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[gcrhxss] (score 14, diepte 0) In general, avoid sugars and starches -- high starch foods like bread, rice, potatoes, and pastas have a higher glycemic index than table sugar.

https://www.health.harvard.edu/diseases-and-conditions/glycemic-index-and-glycemic-load-for-100-foods

***

For me, the r/keto way of eating was the answer to controlling my blood sugars:

* https://www.reddit.com/r/keto/wiki/keto_in_a_nutshell
* https://www.reddit.com/r/keto/wiki/faq

Before keto, I had an A1c of 7.3 while using both insulin and metformin. Since starting keto over three years ago, I no longer use T2D medications and my A1c has been as low as 5.2 without them. I was able to stop insulin immediately and weaned off the metformin months later.

My boilerplate on foods and recipes:

*** 

There are so many low carb options...

There are lots of low carb veggies – mushrooms, cauliflower, cabbage, broccoli, green beans, peppers, sugar snap peas, asparagus, radishes, celery, artichokes, onions, Brussels sprouts, tomatoes, ...

There are lots of proteins -- eggs, chicken, pork, beef, lamb, fish, seafood, ...

There are lots of fats -- olive oil, butter, avocado oil, heavy cream, coconut oil, mayo, cheese, ...

There are lots of nuts and seeds -- walnuts, pecans, macadamia, almonds, chia, pumpkin, sunflower, ...

There are lots of spices -- Salt, pepper, Italian seasoning, smoked paprika, onion powder, garlic powder, ginger, curry powder, ...

There are all kinds of sauces and condiments -- tomato sauce/paste, mustard, SF ketchup, SF BBQ sauce, salsa, guacamole, horseradish, SF jams/jellies, tartar sauce, ...

There are lots of baking supplies -- coconut flour, almond flour, flax meal, psyllium husk, Xanthan gum, extracts and SF syrups, unsweetened coconut or almond milks, artificial sweeteners, ...

And so many I left out. Almost an infinite number of combinations.

***

I do [cheap and easy keto meal preps](https://www.reddit.com/r/OgreZed/comments/92x7pi/my_cheap_and_easy_method_of_keto_slow_bake_sheet) based on the proteins that are on sale in a given week.

My meal preps are a variation on [sheet pan meals](https://alldayidreamaboutfood.com/keto-sheet-pan-meals), with a nod to slow cooking via crockpots.

Otherwise, my [pantry list](https://www.reddit.com/r/keto/comments/60v7dc/tips_on_starting_keto/dfa0vz6/) is mostly geared around [lazy microwave recipes](https://www.reddit.com/r/diabetes/comments/7r38lu/recipe_ideas_for_breakfast_lunch_dinner_and_snacks/dsu15y8/).

**Favorite meals**:

* [Joseph's Lavash Bread](https://imgur.com/a/Bc08tZt) or [Chaffles](https://www.reddit.com/r/Chaffles/comments/dgvt7x/_/f3geb19) can be the start of a lot of tasty items.
* [Cheesewiches](https://imgur.com/a/Eq1aXt0)
* "Everything" omelets
* [Pizza](https://www.reddit.com/r/keto/comments/eux0a4/pizza_lover/ffuvdpa)
* Meat and veggie "dump" soups (includes [chili](https://www.reddit.com/r/keto/comments/7dq1y3/ketoground_beef_chicken_dinner_ideas/dq0mg71) and curries)
* Smoked salmon + capers + Jalapeno cream cheese + chopped hard-boiled eggs + diced onions

**Favorite side dishes**:

* Steamed green beans, or asparagus, or sugar snap peas, drowning in butter and black pepper
* Stuffed mushrooms or peppers
* [Cabbage Alfredo](https://www.reddit.com/r/keto/comments/cgfxly/keto_and_sides/euieyl6/), topped with soft-boiled eggs
* [Spanish Rice(d) Cauliflower](https://www.reddit.com/r/ketorecipes/comments/f45f60/looking_for_easy_cauliflower_rice_recipes/fhpxc0i/)
* [Faux-tato salad](https://imgur.com/w6IopBt)

**Favorite snacks**:

* [Cheese crisps](https://imgur.com/gallery/AKtOS)
* [Egg Loaf](https://imgur.com/a/XeyqACq) or [Fluffy Coconut Flour Pancake Rounds](https://imgur.com/a/qvQo0FL) or [Chaffles](https://www.reddit.com/r/Chaffles/comments/cveyfh/best_chaffee_for/ey3yb5i/) with sugar-free syrup
* [Chia pudding](https://www.nickoskitchen.net/blog/basic-chia-seed-pudding)
* [No-bake cheesecake fluff](https://www.reddit.com/r/ketorecipes/comments/6tps7g/request_favorite_keto_desserts/dlmllk3/)
* [Easy pecan cookies](https://stepawayfromthecarbs.com/easy-low-carb-pecan-cookies/), although I usually add [Lilly's chocolate chips and unsweetened coconut](https://imgur.com/a/aikv8Zn).
* [Chocolate donuts](https://alldayidreamaboutfood.com/low-carb-classic-chocolate-donuts/), although I make as [cupcakes](https://imgur.com/a/8XKtCzw)
* [Chocolate Coconut Haystacks or Bark](https://imgur.com/a/S72xJKW)
* Root beer float (diet root beer + HWC)
* Breyers Carb Smart or Halo Top or Enlightened ice cream.
* [SmartCakes](https://www.netrition.com/smart-baking-smartcake.html) are a delicious low carb commercial product, although a little expensive.

I subscribe to these YouTube channels for all kinds of **recipe ideas**:

* [Serious Keto](https://www.youtube.com/channel/UCecoI0NlmzY8H8NlP6v3YRg/videos)
* [Joe Duff, the Diet Chef](https://www.youtube.com/c/TheDietChef/videos)
* [Gayle McLeod](https://www.youtube.com/channel/UCWpUpLD3I6a0J8dYJtG4BKg/videos)
* [RuledMe](https://www.youtube.com/user/IRuledMe/videos)
* [All Day I Dream About Food](https://www.youtube.com/channel/UCjRbcOrdH4KoLZHZmcUqixA/videos)
* [TPH Keto Desserts](https://www.youtube.com/user/LymricalProductions/videos)
* [Papa G](https://www.youtube.com/user/meglinusa/playlists)
* [Anna's Kitchen](https://www.youtube.com/user/AnnasKitchen63/videos)
* [Keto Connect](https://www.youtube.com/playlist?list=PL9Jh-cEcSjukvvD5X9p11vTb4PCCoJAfg)
* [Headbanger's Kitchen](https://www.youtube.com/playlist?list=PLjfmJ_cu2bt7JiQLTdVzYHzvVMvhmMBwX)
* [Cooking Keto with Kristie](https://www.youtube.com/channel/UCFGt_87bzlJXHxzvsU8leOQ/playlists)
* [Yum Nibbles](https://www.youtube.com/channel/UCIqvtkIHHpfnLTXdxruZCtQ/playlists)
* [Nic Corbin Meal Prep](https://www.youtube.com/playlist?list=PL1_p3S36hlm5NL4HazvdOJz93QYcj4aSx)
* [Highfalutin' Low Carb](https://www.youtube.com/channel/UCHhMFg6MNHc-VeqRHBghIJA/videos)
* [Caveman Keto](https://www.youtube.com/user/CavemanKeto/videos)
* [Keto Cooking Guide](https://www.youtube.com/channel/UClNlMiw1byyujnxRxxi2o0w/playlists)
* [The Sugar-free Mom](https://www.youtube.com/user/TheSugarfreemom/videos)
* [Chad Hates Carbs](https://www.youtube.com/channel/UC4OCOB-UctnE4QaK8EQIbng)
* [Clean & Delicious Keto Recipes Playlist](https://www.youtube.com/playlist?list=PL9eWEHQPXHwVZLkYk2eiDpYZ5YJjpspev)

***

You can even eat low carb junk food and fast food. You just need to make different choices. A few restaurant references I've saved:

* [Fast Food Quick Reference Guide](https://www.reddit.com/r/Keto_Food/comments/bvea22/keto_fast_food_order_quick_reference_guide)
* [This guy](http://mrskinnypants.com/) has a lot of "How to order low carb at ..." items for various restaurants. Or just Google [that phrase](https://www.google.com/search?newwindow=1&q=%22How+to+order+low+carb+at%22) and add whichever restaurant you're curious about.
* A [Reddit thread on fast food orders](https://www.reddit.com/r/keto/comments/5thodu/whats_your_favourite_ketofriendly_fast_food_order/)
* A [fast food table](http://ketorecipes.com/fast-food-table/)
[gcqtmab] (score 12, diepte 1 OP) yeah, he has type 2.  Its funny cause he seems to be in high spirits, always joking.  But we're taking steps, baby steps, to get him back to some sort of normalcy.  Thank you
[gcqp6ya] (score 11, diepte 0) WaWa if used right can be diabetic friendly.
[gcr406r] (score 10, diepte 0) On the note of meal plans, have you considered any of the prepared meal delivery services online? Several are starting to offer lower carb options.

It costs a bit more than going to the store and fast food, but I've been finding the meals nice to have on hand for the roughly 50% of meals where I don't have a ton of time to do meal prep, and having a predetermined menu to choose from is helpful too (it's personally a struggle for me to keep coming up with new low-carb meal ideas so that's handy).

I've been using Factor75 for the last month or so to great effect. The thing I like about their menu is that it's mostly low-carb, with a few higher carb options, instead of the other way around.

It's not the cheapest (like $12 a meal), but it's a good way to offer some guide rails to make it easy and more frictionless to do the right thing.
[gcqto72] (score 7, diepte 1 OP) fair, its probably better then most quick meal places.
[gcs11i9] (score 5, diepte 1) I’m a type 2 who takes insulin. I’ve found that averaging 20-30 carbs per meal works best for me. Took some trial and error to get there, but finding complex carbs and managing portions helped. You are very right about counting carbs. Once I figured my “number” out my sugars started averaging 114. Taking depression meds helped me stop emotional eating. 

Cravings for things I couldn’t have was my hardest thing to overcome. Things I found that helped were: 

Aldi has cauliflower crackers and chips (one reminds me of Doritos!) that help with cravings. They also carry Fit&Active bread (18 carbs, 3 fiber, & 5 protein for two slices) and tortillas (11 carbs, 7 fiber, & 2 protein per tortilla). 

Walmart carries a line called RealGood that has low carb, high fiber/protein options of things that would normally be off limits (pizza rolls, breakfast sandwiches). 

Chia seed pudding is wonderful and reminds me of tapioca. 

Aldi’s Fit&Active line of drinks have no carbs and sugar (peach tea, fruit punch, and lemonade flavors are great). 

Almond milk (vanilla, unsweetened) blended with ice and the SlimFast Diabetic Vanilla shake powder tastes like a birthday cake milkshake. 

Right now my only struggle is finding a good cereal to eat that I can enjoy more than one serving of. Lol.
[gcr9jys] (score 4, diepte 0) You should check out Omaha steaks, they just came out with some low carb healthy premade frozen dinners for $5ea, they are very good, I am type1 with a pump for 20+ years. It's worth a look.
[gcr6tck] (score 3, diepte 1 OP) yeah, its definitely going to be an on going situation with my dad.  He's a pain in the ass but he trusts me more than most.  Thank you
[gcr6p16] (score 3, diepte 1 OP) I've been researching some delivery meal plans, and yes, it is a smidge more than id like to spend.  that's why I wanted to try to be like those companies.  I'll check out Factor75 though. thanks!
[gcrfzqg] (score 3, diepte 0) Lowering carbs is one way.

Non-starchy vegetables and meats, fish, poultry, eggs, cheese if he likes cheese; olives, avocados, salads, mushrooms. 

Lessen or eliminate: rice, potatoes, pasta, chips, cereals, corn, wheat, bread, sugars and deserts.

Fruit is iffy -- some say yes but whole actual fruit; some say berries only. Most say store bought fruit juice is a no.  

Exercise off the excess glucose.

Test often with a glucometer.

Every once in a while, just don't eat for a day. Reset the belly and blood sugar. 

There are "sugar substitutes" but some good portion of people do not have great reactions to them, so you have to try them out in small quantities first. Food is addictive, too, in some ways, so you know -- "moderation" may or may not be a good idea as far as junk food. It's easy to fall back into old habits or to feel like, "I got away with that all right last time; I can do it again. I deserve it." You didn't say what his actual glucose readings are like, and that's fine, but the glucose readings are what should be guiding the foods in the end.
[gcs59eu] (score 3, diepte 0) You're awesome for taking care of him. You have lots of info here about food, so i want to say something about the ulcer instead.

Have him see a vein specialist. This isn't so much a skin condition as it is a circulation issue. A podiatrist will only be able to do so much.

If his neuropathy is painful, you might do a bit of research into Benfotiamine and Alpha Lipoic Acid. Those helped me a lot, but I'm not a medical profesional so do your own research.

Good luck!
[gcsoe8b] (score 2, diepte 2) I have no advise to give but this short post touched my heart. May god bless his soul and let you be your fathers shine and light. You are a good child.
[gcrl0lc] (score 2, diepte 0) You've gotten some great advice on "how", but you absolutely need to get your dad talking to a mental health professional as well.  Depression is not something you just "get over".  Depression plus a chronic condition with complications is causing some major issues for him.

He may have a happy face, or a cheerful demeanor, but there's some underlying stuff that he _has_ to deal with.  

Don't get stuck on "why don't you take your meds!" yelling or fighting about it.  Treatment, and self-care are things that he has to choose to do, and _want_ to do, for his own reasons.  No amount of cajouling or bargaining is going to work, unless you are willing to literally be there 24/7 monitoring his every move.
[gcs9s5m] (score 2, diepte 1) Came here to say this too! The majority of people who’s top taking their meds are depressed or overwhelmed. Diabetes is a chronic disease state that has to be handled every single day. It becomes a lot. People with depression can absolutely smile. It’d be more helpful to figure out mental health first. 

Then I do think a consistent diet should be next. Even if carbs are high it helps the medication dosing be more consistent. OP I’d also ask his PCP/GP if they can refer to a dietitian. Check with his insurance about coverage if that’s a concern but it’s nice to have someone explain it all. My site generally recommends 15 grams of carbs for a snack (only one snack between meals) and 30-45 grams of carbs total at meals. 

Thank you for checking his ulcers!! Make sure he follows instructions on how to clean the wounds and follow up. Neuropathy to ulcers to infection is how amputations occur. It’s so fortunate you caught it in time but he needs to keep up with his feet. 

Talk to your dad about what he’s willing to take for medication and what his goals are. I also like to remind people (because I hear it a lot) that they can’t “just eat whatever they want and die”. It sounds harsh I know, but lots of people burn out during management of diabetes and say they want to eat what they want. I remind them that they can lose sight, limbs, and have kidney problems.  But everyone needs the tools to feel like they can handle it instead of being too overwhelmed. Talk to a doctor or pharmacist about optimizing his plans and follow up. 

You can do this! I’ve already seen some great low carb options listed in this thread. Best of luck!!
[gcs6esf] (score 2, diepte 1) I think you mean arterial not vein. He should have noninvasive arterial studies as part of his treatment and potentially angiogram and see vascular surgeon or interventional radiologist or interventional cardiologist. Arterial status is one important part of wound care.
[gcs6hhj] (score 2, diepte 0) I would get him Juven as well. It’s a protein supplement for wound healing made by the company that makes Ensure. You can get it on Amazon or a pharmacy.
[gcs9k57] (score 2, diepte 0) Diabetic heel wounds are difficult to heal without a proper treatment plan.  Hopefully most of what share has been done or is in process.  The diabetes needs to get controlled.  Make sure he gets an A1c and get on proper meds.   The wound needs to be clear of infection and to determine this blood work needs be done CRP and Sed rate and if elevated a xray needs to be taken to determine bone infection. If the xray is negative a follow up a MRI may still need to be done.  If infected a infectious disease referral needs to happen for a possible coarse of IV antibiotics.  Diabetics likely have vascular disease and appropriate testing and referral needs to be done.  If he smokes get him to quit.  Heel ulcer are treated by offloading and the gold standard is be placed in a total contact cast and many physicians ( including podiatrists)don't do them.  If the foot is at risk of amputation a referral to be made to a wound clinic that has hyperbaric oxygen therapy.  Unfortunately the neuropathy is likely permanent excluding a new medical breakthrough.  I wish you all the best.
[gcr2tbi] (score 1, diepte 0) yeah, tough situation. I always say you can't help a diabetic unless they help themselves first, because you can' t keep them from cheating on the diet. with your dad I would focus on him getting a consistent amount of carbs each day, even if high, at least then he could get a proper dosage on his medication. that is probably the best you could do.
[gcrhz4a] (score 1, diepte 1) Like in other seeds and nuts, sunflower also are an excellent source of proteins loaded with fine quality amino acids such as tryptophan that are essential for growth, especially in children. Just 100 g of seeds provide about 21 g of protein (37% of daily-recommended values).
[gcritq5] (score 1, diepte 0) Your dad is very lucky to have you in his life. This is a lot of effort on your part and I really want to commend you for it. 

Here's are some basic food choices for you, that I hope will be easy enough. I'm jot sure what type of diabetes your dad has, or his treatment plan, so you may have to count the carbs, but I hope this helps with some ideas.

Breakfast:
High fibre fruit like berries
Whole wheat English muffin toasted with becel
Boiled egg (if you have time)

Lunch:
Sandwich with whole wheat bread, low sodium deli meat, lettuce, tomato
Carrot & celery sticks

Dinner:
Roasted chicken with sweet potato, zucchini, cauliflower, broccoli,  peppers, onions (whatever low carb veggies he likes). This is also good cause ypu can cook it once and pack up the leftovers for a few meals.


Snacks:
Stick to snacks that are fairly low carbohydrate, like berries, apples, celery sticks with peanut butter (if he's a kid at heart). If he misses savory foods, try looking up recipes for baked cauliflower chips, or the easier but probably less preferred alternative, kale chips.

I hope this helps. I hope your dad feels better soon.
[gcrm483] (score 1, diepte 0) This may seem insignificant but I found out about a study that showed a correlation between working while standing and smaller BG levels spikes after a meal. As I said, they found a correlation, not a causation, but you dont lose anything for trying, he could even improve his posture
[gcrqcfy] (score 1, diepte 0) Lettuce wrapped tacos or taco salad made with the normal seasoning and ground turkey is very healthy and almost no carbs. Tastes amazing. Can put tomato, cheese, sour cream, etc.
(8 reacties met lagere score weggelaten)

