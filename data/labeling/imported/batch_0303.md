# Label-batch batch_0303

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
Schrijf het resultaat naar `batch_0303.labels.json` in dezelfde map, als JSON-lijst:
`[{"post_id": "...", "label": {...ThreadLabel...}}, ...]`, één item per thread
(5 threads: 8c8r9r, 1bbiach, 4clcsn, 1g794he, 1apt5cc).
Importeer daarna met: `python -m vocscraper import-labels`

=== THREAD 8c8r9r ===
SUBREDDIT: r/Disneyland
DATUM: 2018-04-14  SCORE: 7  REACTIES: 40
TITEL: what are your best disneyland footcare tips?
POST (source_id=post):
We all know what a 14 hour day in the parks does to our feet. I get back to my hotel and the soles, particularly the front pads, of my feet feel so raw once i get my shoes and socks off it is paaainful to walk again. I always wear my Adidas Boost sneakers which are excellent.

What are all your best tips for healthy Disneyland feet? What kind of socks to wear? what tricks do you us to help?

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[dxdq94d] (score 15, diepte 0) I always cut down my toenails as short as I can before I go. I know that's TMI but I failed to do that one trip and deeply regretted it. Also wearing comfortable sneakers,  no other types of shoes. I've seen girls in heels in the park and honestly do not understand how or why, unless it's Dapper Day. Sometimes I wear inserts in the shoes. Sometimes not. I always carry aspirin and moleskin on me. At the end of the night, give my feet a soak in the hotel tub and my husband and I give each other foot massages before bed.
[dxdp6g5] (score 13, diepte 0) The best thing to do is consistently walk more so that a day in the parks isn’t a shock to the system.
[dxefulp] (score 8, diepte 1 OP) well yeah for sure. i walk about 3-5 miles a day for pleasure but walking for fourteen hours is not something anyone can really prepare for in their regular daily life haha.
[dxdr08b] (score 7, diepte 0) I got this tip from the Unofficial Guide to Disneyland book, which is great by the way and updated every year.

Bring “moleskin”- it’s cheap in sheets at CVS or Walgreens. If you get a blister, use it as an bandage. Saved my butt last time.
[dxe6bsn] (score 7, diepte 0) Although they are, in my opinion, the ugliest shoes ever invented... OMG I bought and wore Crocs around Disneyland for 5 days, whilst 5 months pregnant. I'm also not the smallest of people either. They were an utter god send. Ridiculously comfy even after hours on your feet standing around waiting for parades and queing etc
I've been to Disneyland Paris over 30 times and always tried different trainers, flip flops etc but when I went to Disneyland Cali I thought I'd try something else as I always ended up with aching/sore feet. Crocs worked a treat!
[dxe1c0b] (score 4, diepte 0) As much as I love my Converse for every day wear and work, they are pretty awful Disneyland walking shoes and tear up my feet.  This last trip I bought some of the slip on Sketcher sneakers with memory foam insoles and they were great, way less blisters than usual (and the ones I got really can't be helped by any shoes, just a problem with my feet) and they were very comfortable when standing in one place for awhile, like waiting for Fantasmic.  Having backup shoes to switch out mid day is also good, I did this one of my days and my feet were basically only slightly sore at the end of the day instead of in terrible pain.

Also wearing slightly thicker socks that go up past my ankles, as ugly as they look with shorts, helped a lot.  Ankle and no-shows tend to slide around on my feet and my heel ends up rubbing against them or the back of my shoes.
[dxefv8v] (score 3, diepte 1 OP) what's the moleskin for/do?
[dxfake8] (score 3, diepte 2) Use it to treat hotspots. You can apply the moleskin to any red, irritated areas of the foot to prevent blister formation.
[dxez7d5] (score 3, diepte 1) Crocs all the way in the park! I have a pair of hot pink ones covered in little fruits, they're actually pretty cute. Wore them for a week in the park and my feet felt  completely fine at the end of the day. They're the only shoes I take into the park now.
[dxetrxd] (score 3, diepte 0) Comfortable shoes. I usually wear Adidas Ultra Boosts
[dxemjx5] (score 2, diepte 2) You know your feet best, so listen to them. Not every tip is going to work.
[dxe676l] (score 2, diepte 0) My grandma makes hemp ointment and that works wonders. It worked within 10 mins.
[dxe6hgl] (score 2, diepte 0) Glad I’m not the only one.
[dxeutxe] (score 2, diepte 1 OP) me too!
[dxf0hbo] (score 2, diepte 0) By day 2 of my past Disney trips my feet would hate me, that is until I found theSkechers Go Walk sneakers. These plus some good athletic socks and a little of bit of anti-chaffing stuff (I blister on my baby toes easily) have been a such a life saver! I can go 12hrs for 3 days straight without any pain whatsoever. 🙌🏼🙌🏼🙌🏼
[dxf90g3] (score 2, diepte 1 OP) NICE i need to invest in good socks tbh mine always get so sweaty and that + rubbing on my shoes is probably a large part of the raw pain!
[dxfeozk] (score 2, diepte 2) Oh for sure! I know some people use hiking socks to help with the sweat and rubbing. Honestly, I just have some Saucony socks that are pretty thick for cushioning and those work quite well. I will typically spray on some deodorant on my feet (prevents them from smelling at the end of the day lol) then use the Gold Bond friction defense in my problem areas and finally throw on my Skechers. Good to go for a fun painless day at the parks :)
[dxfeus9] (score 2, diepte 2) Also, try going up half a size with shoes. I did so when I bought my skechers and I felt it allowed my foot to expand like it normally would from walking all day and therefore less rubbing as well.
[dxf8d0d] (score 2, diepte 0) I wear thick socks like my Stridelines that are made for moving your feet around more.

And people are mentioning moleskin but look it up to make sure you're using it right. Iirc if using it for a blister, you're supposed to cut a hole so that the blister goes in the hole with the moleskin around it.
[dxf8vpn] (score 2, diepte 0) Body Glide Foot Balm. Put it on every morning, re apply by 1pm
[dxf9j1a] (score 2, diepte 0) My recommendation would be to bring two pairs of shoes. One pair of sneakers that you wear all the time that are already broken in, and one pair of super comfy sandals (my favorites are oofos). Alternate which day you wear which shoes. If you go back to the hotel during the day, change your shoes. I’d also recommend using thick but soft socks to help cushion your feet
[dxfcu99] (score 2, diepte 2) Aw man that sucks!
[dxfbydz] (score 2, diepte 0) I wore Wright Coolmesh II double layer socks. They are actually made for running to prevent blisters but it really saved my feet when walking all day in the parks.
[dxfd0dh] (score 2, diepte 0) I always buy brand new socks before our trips. A new cushy pair every day hasn't done me wrong yet.
[dxdzozt] (score 1, diepte 0) I bring two pairs of shoes; the ones I wear into the park and another to switch into if my feet are having a hard time later on. This will allow your feet to break up the stress routine they become accustom to even within the same day. I always bring Ibuprofen as well to help with the swelling, but don't rely on this if you have health concerns and haven't consulted a doctor yet. Moleskin is definitely great, but choose a good pair of socks that are breathable and won't make your feet super sweaty. Your socks should always be your first form of protection. If you know you'll be getting blisters or have some areas that tend to get more raw, utilize that moleskin before they occur. Always make a point to just sit down and kick up your feetsies! Giving them a break will do wonders. Also, when you leave the parks and settle in for the night, soak those puppies in cold water for about 10-15 minutes. It'll help with the swelling, and the cold sensation will help with pain as well.    


First and foremost, though, is to find a pair of shoes that are right for your needs. If you're wearing ill-fitted shoes, you're going to have a bad time, so make a point to come to the parks with a pair that will fit your needs. And one other thing: do NOT wear new shoes to the park! Break them in first before you run around for 13+ hours, if you'll be spending that much time there. It'll give your feet a chance to mold to the shoes and get used to the technology in them (arch support, gel in the heel, etc).
[dxefxkh] (score 1, diepte 1 OP) I did the shoe swap thing one trip and had SO MUCH REGRET. Switching to a different pair of sneakers was horrible lol. I always wear my adidas boost which are excellent, and then i switched to my nike frees and it was a mistaaaake. 

soaking feets afterward is a good tip!
[dxefz9i] (score 1, diepte 1 OP) I swapped shoes once on a trip and it was such a bad idea for me. It made things worse lol!

I always wear socks that come up my ankles, def helps the rubbing!
[dxf8czt] (score 1, diepte 2) I like to swap shoes every day. First day I wear my Adidas cloud foam and second day ultra boost. Going back and forth means that my feet never get too sore in particular places. Bringing just one pair means that pressure points are allowed to develop. 

Modern light weight sneakers make a big difference as well.
[dxfc0y2] (score 1, diepte 3 OP) Yeah I tried this and it was a big fail for me, personally! I did a full day with my adidas ultra boost, and the next day did my nike free, and it was AWFUL. My feet hurt so so badly in the second pair of shoes i ended up going back to my hotel only 2 hours into the day to put the adidas back on! good that it works for lots of people but def not for me!
[dxeo1ti] (score 1, diepte 1 OP) Nice! I'm glad! I wear a pair around my house and yard all the time.
[dxeqlu8] (score 1, diepte 2) Yes that's where I wear mine now, housework or out in the garden. Sort of my guilty pleasure
[dxfc1j1] (score 1, diepte 3 OP) mine are white and sparkly hahha they're like wedding crocs :x
[dxeg0eu] (score 1, diepte 1 OP) I think it's pretty common! Sweaty feet + constant rubbing of socks and shoe sole = raw skin 

D:
[dxeijad] (score 1, diepte 0) I wore Chacos and had no problems. I figured I wore them working at a camp in the mountains in college, hiking and walking around from 6am-10pm so they would be good. Turned out they were awesome. Only downside is if your family routinely steps on your feet like mine does. I’ve had these shoes for 16 years, and they still look brand new. https://www.chacos.com/US/en/z-2-npf-glacier/32166W.html

What I have is similar to the link above. The straps slide when you pull hard on them to make a perfect fit for your toes and feet.
[dxezg4d] (score 1, diepte 0) Agreed! Mine will always come with me now when I visit a Disney Park!
[dxfbxib] (score 1, diepte 1 OP) Yeah I tried this shoe tip on a visit last year and it was THE WORST for me. I switched my shoes and the foot pain was teeeerrible! It's good that it works for a lot of people but I've learned to just stick with the same shoes always haha!
[dxfc7gw] (score 1, diepte 1 OP) bookmarking these to buy when i go in january!
[dxfj9kk] (score 1, diepte 0) I been lucky with my walking shoes, I just can't imagine how bad it is for the people that are in sandals.
[dxgrn37] (score 1, diepte 1 OP) seriously!
[dxiec64] (score 1, diepte 0) Wear two layers of socks 👍

=== THREAD 1bbiach ===
SUBREDDIT: r/weddingplanning
DATUM: 2024-03-10  SCORE: 34  REACTIES: 40
TITEL: Did you get cold feet? 
POST (source_id=post):
For context I’ve been with my partner seven years and we have a daughter, we’ve had a daughter majority of our relationship. Since planning out marriage I’ve not felt excited at all, I thought this was anxiety related but now I’m four months out and I’m questioning if I’m doing it for the right reasons or if I’m just sailing along. I feel like we have nothing much in common besides our daughter… just wondering if doubts are usual before you get married? We get married in four months but I’m doubting everything…?!

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[ku9fo06] (score 152, diepte 0) I haven’t had cold feet and my wedding is in 12 days. However, my fiancé is my best friend. I miss him when I travel on work trips. I love laughing with him on the couch, watching TV with him, hiking with him, and going out to dinner just the two of us. I didn’t get cold feet because he is someone I want to spend the rest of my life with and I couldn’t imagine it any other way. 

I will say, we don’t share a ton of hobbies but we do have similar interests, values, and life goals. I guess it depends on what you mean when you say you “don’t have a ton in common”.
[ku9gouj] (score 86, diepte 0) When you’re apart, do you miss him, or do you feel relieved? 

This is the only question you need to ask yourself. Sending love.
[ku9uq0n] (score 70, diepte 2) My parents (married 40 years) gave me the best advice after my breakup with my bf of 8 years. They said he was very nice, but he wasn't funny. We didn't laugh together. They said laughter is the most important thing. Every morning they wake up, my mom says my dad tries to make a bid for effort to make her laugh. With my current fiancé, we are laughing all the time. It's truly my favorite thing. It brings me so much joy. You don't have to be dating a comedian, but you should find each other funny (even if they just try to be funny and it makes you eye roll). It's the effort to bring someone joy.
[ku9m240] (score 36, diepte 1) I could have wrote this myself. My partner is my best friend. We enjoy the same stuff and like spending time together. My wedding was 2 days ago and I felt so relaxed and happy all the way up to my wedding
[ku9h4d3] (score 33, diepte 0) I don’t have cold feet about the wedding, I think it has been a stressful process planning it but definitely no concern about who I’m marrying. Good for you however for acknowledging your feelings. 

People get married for all sorts of reasons. Do what makes you happy
[ku9khv2] (score 33, diepte 0) I went through moments of feeling overwhelmed at the finality of marriage and what a huge life choice I was making, but it wasn't anything to do with marrying HIM specifically.


It sounds like you're genuinely unsure if this is the guy you want to be married to. There's nothing wrong with going to a couples councilor and putting a pause on the wedding. It'll be a lot more complicated (and expensive) if you divorce rather than sorting your feelings out on the front end.
[ku9e61m] (score 30, diepte 0) > I feel like we have nothing much in common besides our daughter

If you have nothing in common, then it sounds like you're not compatible. I would pump the brakes and ask yourself some hard questions. If you're already feeling this before marriage, it's a pretty good sign that you should maybe listen to your gut and see where it's coming from. 

We couldn't be more excited to say Yes cuz we'd been waiting for it for so long til we had the money. Imo it shouldn't be normalized to ignore your gut telling you no right before marriage. It should be a 200% yes -- if it's not an enthusiastic yes, it's a no.
[ku9h1xh] (score 28, diepte 1 OP) Thanks! It’s just little things we never know what to watch in the evenings because we don’t like the same stuff, we don’t have many laughs together, I like to listen to music and sing and dance around which he would rather just sit down. I think they’re all little things but when we don’t have our daughter I feel like there’s a massive void and one day she will grow up and won’t be around anywhere near as much as she is now to fill the space between us. 

Perhaps I am super anxious, I come from a family of failed relationships and parents who have “settled” and I can see now 20 years down the line they’re not happy and with the wrong people which is heartbreaking of course.
[kuagnpp] (score 21, diepte 1) This is good *unless* you have anxious attachment style and then you will always be sad when a person leaves the room 😅
[kua5xao] (score 20, diepte 0) I’m less than 90 days out of my wedding, and this is actually something similar to a conversation I had with my fiancé just yesterday. I was very transparent with my feelings because he’s my best friend. 

I told him I noticed I’ve been feeling anxious about our wedding - not because I wasn’t sure I wanted to marry him, but because of the finality of it. Marriage has been something I’ve wanted for myself for the longest time, and now that it’s finally here - and no longer a dream - does it feel scary. We plan to have kids soon, too, which is again something I’ve wanted for years. But the thought of it all ACTUALLY happening is actually nerve wrecking, because what will my dreams be when they’ve all come true?! 

Offering my thoughts in the hope that it helps you reframe yours.
[ku9vks5] (score 18, diepte 3 OP) This is amazing advice and so true! Laughter is just everything even if it is just silly things!
[ku9nbha] (score 16, diepte 2) Have you considered pre-marital counseling? Becoming a parent sometimes means that you stop being “partner A and partner B” as a default and instead are “Mom and Dad” naturally. Alone time gets diminished, you may be more tired, there’s more responsibilities, etc. I’m sure you have SOMETHING in common, that’s why you were initially attracted to them. 

A lot of people get cold feet and go through with it (or don’t!) and live happy lives. You never want to have regrets, whichever way. Maybe you two aren’t compatible anymore, maybe one person has too much of a mental load to tend to the relationship, maybe there are other distractions, maybe a lot of things. Talking it through and being open and honest before you make any decision might help to make the best decision for your family. 

Hoping the best for you regardless!
[ku9sdkm] (score 15, diepte 0) I can honestly say I did not. I felt anxious about the actual wedding and all the people. I felt stress about the planning process but I didn't for a minute question whether he was right for me or if I wanted to marry him. We're each other's person.
[ku9wxqu] (score 13, diepte 2) I’m stoked to be married but I tell people no all the time lol. Screw the haters, weddings suck to plan and families make you question everything. Look in your heart and think about why you said yes! I hope you find clarity and peace, lots of love.
[ku9mcfd] (score 12, diepte 2) I wouldn’t say we enjoy all the same stuff because we definitely are two different people. But we have found things we do enjoy doing together and a few shared hobbies/interests that we enjoy together. I’m a firm believer it’s important for couples to also have their own hobbies they do on their own/separate too
[ku9to2k] (score 10, diepte 0) My wedding isn’t until next year but I’m so excited to marry my fiancée. He and I have been together for the last 7 years and have been best friends for 10. We love spending time together so there hasn’t been any doubts. It’s okay if you have everything in common, but would you say you enjoy being around your partner? Do they make you feel happy or at ease? Does spending the next several decades and hitting milestones with your partner sound like something you’ll look forward to?
[kuampsa] (score 10, diepte 0) Yes I did. My engagement was awful with overthinking. My marriage has been beautiful. my therapist said that people who are prone to overthinking rarely have smooth engagements. I actually thought about calling off my wedding. Thank God I didn't.
[kublzvl] (score 9, diepte 2) my anxious attachment tells me to move continents and change my name every time i get so much as mildly frustrated fr. it’s exhausting. i love therapy lol
[kuahk0g] (score 9, diepte 0) I’ve been with my partner for 6 years, getting married in less than 7 months. I love him and know he’s going to be fantastic husband, but I still have a pretty bad case of cold feet. I’ve been in therapy, and have noticed that my cold feet have a lot more to do with my own feelings around marriage than they have to do with him. I’ve always been more independent, and while he’s always supported me having my own life, I’m terrified of losing my sense of self in marriage. We don’t have much in common besides both being runners, which has also been a bit contributor to the cold feet (though it has also added a fun dynamic to our relationship).

That being said, I’m still determined to marry him, and we now have a couples therapist helping us with some issues that have come up over the last year. We’re also looking at putting more effort into date nights, as there is still a strong connection to on when we actually take time doing something together. 

To sum this all up: you’re not alone in getting cold feet. Marriage itself involves a ton of work in resolving conflicts, keeping the spark alive, and day-to-day responsibilities like raising a kid. Take good care of yourself, try to get into therapy (individual or couples), and try going on a date night that both of you would enjoy.
[kua8w1w] (score 8, diepte 4) I have been married for 20 plus years. My husband and I drive each other nuts most days, but we also make each other laugh most days. We don't have a lot in common and have had so many struggles we never saw coming. We often tell people our marriage is rooted in the belief that we are both deeply flawed people who found that one person who could overlook our imperfections and just love us for who we are no matter what. I feel so lucky.
[ku9iwwi] (score 8, diepte 1 OP) Despite the stress have you also found it exciting? A lot of people keep asking if I’m excited which naturally I’m saying yes because it’s not socially acceptable to say no 🤣
[kub9tm6] (score 7, diepte 1) Omg I’ve had these same thoughts and you finally put them into the words that have been evading me! I keep saying that for my whole life, marriage has been something to look forward to. Something on the horizon. But now it’s here and it makes me feel old and also like what will my new dreams be?
[kuajf8c] (score 6, diepte 4) It's the effort! The bid for attention :)
[kuaqn9o] (score 6, diepte 2) I'm a weirdo who liked wedding planning but there were a few stressful moments. And in those moments, I knew that I would give up all the wedding nonsense and go the courthouse that day with my now-husband. Planning the wedding was fun but the thing I was most excited about was marrying the love of my life. The rest of it was just icing on the cake. 

This was my second marriage and it felt so different from my first go around. My first husband wasn't bad for me or abusive, he just wasn't right for me. I was straight up nervous beforehand, and spent the whole night tossing and turning and barely slept. The night before my second wedding, I slept like a baby.

I think the fact that you're here asking this question tells you everything you need to know. And as someone who should have paid attention to the signs the first time around, I implore you to listen to your gut.
[ku9s301] (score 6, diepte 1) People can co-parent well and not be compatible as a couple
[ku9rlh5] (score 6, diepte 0) I’m a little under a year out, so too early for cold feet. But I don’t think I will experience it. We genuinely do prefer to spend our free time together, we have plenty of shared interests/values, and I hate being apart from him for more than a night. I don’t even want to imagine life without him. We haven’t been together for as long as you two have, but I’m not sure that matters.

I hope you’re able to determine what these feelings mean for you! My only advice is journaling, reflection and maybe individual therapy if you’re that conflicted
[kua814m] (score 6, diepte 0) I freak out because I’m introverted and my fiance didn’t want to elope, so I freak out imagining all our friends and family all at once with us being the center of attention. And about health insurance. Happy to marry him. 
As for being excited….The side of me that dreads the wedding (not the marriage) is bigger than the side that is excited, by a LOT. I hope it flips though!
[kuaggyh] (score 5, diepte 3) I absolutely love this. My fiancé will say dumb jokes or goofy things to me all the time. Sometimes they’re funny sometimes they’re not but it keeps our relationship light and fun.
[ku9wi8e] (score 5, diepte 0) I didn’t question it at all, and I’m very independent and felt the opposite in every previous relationship. We were together for nearly 5 years when we got married.

If you don’t feel great about the guy, I would seriously consider putting the brakes on the marriage and/or getting couples counseling.
[kua76ar] (score 4, diepte 2) A lot of people ask me that too, and I say “I’m excited for the actual day, because by then everything we’ve been planning will have come together, and it will be great to see everyone.”
[kua47ou] (score 4, diepte 0) No, can't say I did. We were together for 4 years before we got married and I knew who I was marrying, good and bad, and I was ready for it. We have different hobbies, but we have enough overlap we have things to talk about.
[kubls51] (score 4, diepte 0) i panicked HARD several times leading up to my wedding, yes. not at all since the wedding though. it’s a huge life thing! theoretically a commitment for the rest of your LIFE! my therapist just kept reminding me “nothing is *really* permanent” which was so true that i had to laugh about it. divorce might be hard but it’s always an option, which helped me calm down enough to appreciate that i am actually super glad i got married!
[ku9p86q] (score 3, diepte 0) Having a child is more permanent than a marriage license so idk what you want us to tell ya
[ku9w3vj] (score 3, diepte 0) I have been feeling anything but excited for our wedding but I know it’s because his parents have wreck things for us.
[kua6omp] (score 3, diepte 0) I had 0 doubts about my spouse. I had cold feet about a big wedding when I wanted something small and intimate. I’d talk to a couples therapist tbh.
[kugg11a] (score 3, diepte 0) I did. I had major cold feet to the point I almost called off the wedding. Getting cold feet is not uncommon but you’ll need to find out the reason why you’re getting cold feet. Stressing out about the wedding planning? Fear of commitments? You absolutely cannot spend the rest of life with him? To me, it was my insecurities and fear of making commitments. I personally love my own freedom and getting married feels like I’m being “locked up” and yet I’ve been with my husband for 6 years 

You might feel like you guys are so different and not compatible. But do you think that he definitely is NOT worth spending life with? If yes, then you prob would need to have a serious talk with him. But if the answer is no, then that means you think some part of it is still worth it. Find out the “worth it” part and strengthen it with him.

Many people have thought about leaving their partners. It is normal because we aren’t raised the same way. Marriage is not happily ever after. It needs patience and compromise from both of you. It needs to be managed. Love is not enough. So don’t feel discouraged if he’s not your best friend. I know mine isn’t. Every relationship is different. Trust yourself. Whatever you decide, stick with it and don’t look back. It’s hard but you know you’re doing the best you can with the feelings/knowledge you have at this time :)
[kufkz9m] (score 2, diepte 3) Laughter is joy, and I agree with this advice. My dad told me the same thing, and he said, "As long as he makes you laugh, nothing else matters," and now I know the importance of that advice.
[ku9qg74] (score 2, diepte 1 OP) Idk what that comment contributes? Literally not relevant to what I’ve asked at all
[ku9rvqj] (score 2, diepte 1 OP) Aw that’s lovely to hear you have such a lovely relationship with your partner! All the best in your wedding planning xxx
[kubm8hl] (score 2, diepte 1) wait i just remembered a couple months before our wedding where my wife and i both panicked at the same time and decided to still have the wedding and just decide that very morning if we would actually file the legal papers ahaha fuck she’s my best friend 😅
[kufvnqv] (score 2, diepte 0) Hi! I'm sorry you're going through this and feeling so conflicted. Also I find the commenters saying "my partner is and always has been my best friend" kind of insensitive. I'm getting married in a little over a year and I pretty much hate everything about planning the wedding, it is stressful, it costs way too much, there are family politics. 

I've been with my fiance for over 10 years. I have very seriously considered breaking up with him multiple times in that 10 years, most seriously probably 2 years ago. However, we have grown so much together and talk through and about everything. We don't have a ton in common, especially on paper, but we both make an effort to be genuinely interested in the what the other person cares about. I've had some cold feet moments since I got engaged last summer, but like someone else said I think that is about finality of marriage and the huge life step there. I can't imagine not talking to him every day, but we're long distance and have been for a while so I know I could do life without him and be happy. 

I always come back to the balance of relationships. are there more good moments than bad moments. Does your partner make you happy? Do they make an effort? Journaling or therapy could both be really helpful if either is your thing. Pro con list? 

Good luck, whatever you decide I'm sure you'll have a good life. (sorry for making this comment so long)
[kv0gfwv] (score 2, diepte 0) My situation was different, my fiance and I had been together for two years, no kids. I wasn't really excited for it, both because nothing would really be different, we were already living together, pretty much the same as if we were married. 
The only difference is the wedding would be an expensive and stressful day, then back to life as normal (after the name changing process and all that also)
I wasn't looking forward to the day very much, and was relieved when it was over. Now that I'm married to her I'm just as happy as I was before, which is very.
[kuh1pw0] (score 1, diepte 4) I love that! It's true, nothing else matters. Money will come and go, looks will as well. If you're laughing, you're connecting, you're attractive to each other, you're in a positive headspace, you want to please this person and they want to please you. Looking back at my 8 year relationship with my ex, we didn't really laugh together much after the first year. I stayed bc he was nice, I loved him, and I was scared to be alone.
[kuj9ufu] (score 1, diepte 2) I can totally relate - so glad someone out there shares the same feelings (and having their dreams come true!). Congrats ❤️
[kuc2w9l] (score 1, diepte 0) No, I have no cold feet whatsoever. I'm with my soulmate. We both feel this way. I dunno, you two might not be compatible.
(2 reacties met lagere score weggelaten)

=== THREAD 4clcsn ===
SUBREDDIT: r/weddingplanning
DATUM: 2016-03-30  SCORE: 60  REACTIES: 40
TITEL: [RAVE] Shoes of Prey Custom Wedding Shoes
POST (source_id=post):
I love shoes. LOVE them. I'm a giant shoe addict, but I have very wide feet and finding shoes to fit them - especially beautiful heels can be incredibly difficult. My family is from an island (Guam) and my dad likes to joke that we have extra wide feet in case the island ever sinks.... Built in flippers. (Thanks a lot, dad...)

Someone recommended I check out ShoesOfPrey.com a while back when I started hunting, because they were fully custom and came in wide -AND- extra wide. Could it be?! 

After reading about 5 million and a half reviews, I finally decided to take the leap. 100% satisfaction guarantee in fit, color etc can't go wrong, right? So I played and played and made about 100 different versions before coming up with what I wanted. Ordered the custom swatches to make sure they matched my wedding dream shoe color ideas (they did!) 

I ordered them on March 13th and they were expected to be delivered around April 11th. I left for a trip out to Toronto (for more wedding planning things) on the 25th, and received a notice the morning I was leaving saying my shoes were being delivered THAT DAY! A full 2.5 weeks earlier than expected! WHAT?! I was so excited but soooo bummed because I wasn't going to be home to receive them. Set the delivery date to be the day I returned (3/29) and when I got home from my trip, THERE THEY WERE. I ripped those bad boys open (and took a billion photos while I did so) and low and behold, the most beautiful shoes I've ever owned, that fit so so so perfectly. I am in love, and I NEVER want to take them off...

Anyway. Shoes of Prey. I highly recommend. The shoes are wonderful quality, fit magnificently and are just stunning. The process is super easy, they came way faster than expected and are exactly what I envisioned. 

Without further ado, here they are, from design to final product.
[The Shoes](http://imgur.com/a/37OuX)

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[d1j6r1p] (score 7, diepte 0) Those are gorgeous!
[d1j7bkj] (score 7, diepte 0) Unggghh. I saw these in your facebook post and I've been on Shoes of Prey like DAILY since. So in love. I have NO idea how I'm going to make decisions on so many shoe options. Or why that is something I'm focusing on a year before my wedding. Thanks for your dirty rotten time wasting lovely gorgeous idea.
[d1j7hr7] (score 5, diepte 0) OMG I love those!!!!! I didn't even know this was a thing or I would have so done it.
[d1jcjx0] (score 5, diepte 0) Beautiful! My crazily-colored Shoes of Prey shoes are on their way and I can't wait (and I'm also a little nervous to see exactly how the colors are in person). I also agonized for hours and days designing and redesigning them. Will post pics when they arrive.
[d1j8llw] (score 4, diepte 0) ...And now there are shoes I never knew I wanted for my wedding.
[d1jc3no] (score 4, diepte 0) I did Shoes of Prey too! I was telling a family friend I wasn't happy with any of the shoes I'd seen, and she immediately (after we paid for lunch) took me to Nordstrom and bought me shoes as a gift. I don't have as many photos but [here are mine](http://i.imgur.com/YJafWC5.jpg)! I wanted something that I could wear again, I don't really wear heels, and these fit my light pinks, cream, and dark reds/purples color scheme.
[d1jd4yx] (score 4, diepte 1 OP) $229 regular, $248.92 with tax.  Free shipping & they did a rush processing for free as a surprise, (Normally $50). I hear that if you add the shoe to your cart but don't purchase, and it stays there for 2 weeks, they will send you a coupon for 10-20% off! I don't know if that is true or not... I couldn't wait... Haha!
[d1j7kmx] (score 3, diepte 1 OP) Hahaha! You're so welcome <3 It was hard.... I made a ridiculous amount of different variations before finally choosing these ones...  SO many hours poured into a decision that seems so small in the grand scheme.. but was so worthwhile. :)
[d1jbvoe] (score 3, diepte 0) When the picture of your shoes loaded I let out an audible gasp -- they're beautiful!!
[d1jd8mt] (score 3, diepte 1 OP) They were a little over $200. I paid a little extra because I needed the special width. I think they range anywhere from $199-$259 depending on what options you select. :)
[d1jm02p] (score 3, diepte 0) My shoes were my "splurge" item so I got some Shoes of Prey too. The presentation is ridiculous lol. I was very impressed with the quality and the packaging is unlike anything I'd ever seen before. Not even higher end shoes come with such nice little extras like the ribbon tie, heel tips, and different kinds of insoles.
[d1jns4d] (score 3, diepte 0) Right, well, this is my wedding shoe sorted.


... if I can ever decide on what I want them to look like. D:
[d1j7m2x] (score 2, diepte 1 OP) Thank you!!!!
[d1j7lt7] (score 2, diepte 1 OP) Thank you!!! I love them too. Just remember them for future big events! Haha :)
[d1jd0vr] (score 2, diepte 1 OP) Those are so awesome! I love the different colors mixed in! I almost went with flats too but then looked at platforms, and then finally was like.. what can I wear that will be comfortable for a longer period of time but also give me some height.. (I'm kind of short) :)
[d1jcc9o] (score 2, diepte 0) Do you mind if I ask how much they cost?
[d1jcpi2] (score 2, diepte 0) I have wide feet too, and I can't find anything I like that comes in wide, so I think I'm going to use Shoes of Prey also! Did you choose wide or extra wide?

Your shoes are super cute, btw!
[d1jcylo] (score 2, diepte 1 OP) I went with the extra wide! They say their 'Wide' is an E width and 'Extra Wide' is EE, which is what I am! :)
[d1jddpb] (score 2, diepte 0) Shoes of Prey glitter twins! I just got mine yesterday. They're gorgeous and holy cow is the packaging fancy.
[d1je24i] (score 2, diepte 0) Sooooo pretty :D

I think that this is such a good idea. I already got my wedding shoes but I kind of want a pair from them just for funsies.
[d1jejfr] (score 2, diepte 0) Thanks for posting this! I have already designed the shoes and thought about buying them but have been looking at reviews. I have never bought designer shoes not spent this much on shoes. BUT... I want shoes I love for my wedding that match my colors and that I can wear all night. Your review might just push me over the edge.
[d1jq0lq] (score 2, diepte 0) Ahhhh! I did not need to know about this site.
[d1js98e] (score 2, diepte 1 OP) Seattle has this too! There is a store section on their website that lists a few different locations
[d1jx3gp] (score 2, diepte 0) Halp! Are yours the gold glitter or bronze glitter??
[d1kf8ze] (score 2, diepte 3 OP) The bronze may work. I hear that if you call them with color questions, they will either send free swatches or a coupon to refund the swatches when you purchase the shoes. Might be worth checking into!
[d1k1clq] (score 2, diepte 0) I love them! I never could pull the trigger on Shoes of Prey, because my feet are so horrible to fit (flat footed, 9.5 AAA narrow heel), but also the indecisiveness with all the options was virtually paralyzing. 

These are awesome though and I'm glad you took the plunge and they worked out!!
[d1jd161] (score 1, diepte 1 OP) Thank you!!!! :D
[d1jemk2] (score 1, diepte 2) 5'0" reporting in :) I went with flats because I just felt like, if I did heels I'd change into flats anyway at some point, and I didn't want to worry about my dress being the right length for two different heights. I am super jealous of people who can wear heels comfortably!
[d1jiole] (score 1, diepte 2) Haha interesting. Thank you!
[d4jm8gv] (score 1, diepte 2) Do you have any coupons left?  I was designing my shoes in pink glitter and bright pink bow but I think yours look better. I'll take a coupon if you have one!
[d4jn5nh] (score 1, diepte 3 OP) Sure do, if you can wait until I get home tonight! Shoot me a PM. :)
[d4jnrzo] (score 1, diepte 4) Will do!
[d4zg823] (score 1, diepte 4) A little late, but do you have any coupon codes left?
[d1jd6n6] (score 1, diepte 1 OP) Yay!!! I can't wait to see them! I keep looking for more posts, especially the comparison of the design vs the real shoe! It's really fun to see everyone's different ideas come to life!
[d1jyz4l] (score 1, diepte 2) Thanks! Good to know!
[d1jd092] (score 1, diepte 0) Were they expensive?
[d1jdh92] (score 1, diepte 1 OP) YAAAAASSSS QUEEEEEN! Glitter everywhere!!!
[d1js8cu] (score 1, diepte 1 OP) That's the hardest part!!!
[d1jr3bw] (score 1, diepte 0) If you're in or near SF, you can go to the Nordstrom at the mall off Powell and they have all the material options in all the colors available in swatches so you can see and feel what your designs feel like. Plus they have blanks of the different styles in different sizes so you can try them on!
[d1jt9yt] (score 1, diepte 0) well theres goes my evening. these are lovely.
[d1ju2x9] (score 1, diepte 0) Those are amazing!!!! oh my goodness, I'm jealous.
[d1jzj97] (score 1, diepte 1 OP) Bronze! It used to be called chocolate but it's more of a coppery bronze, which was perfect.
[d1kes4u] (score 1, diepte 2) Thank you! The gold looks a bit too light for me. I'm looking for something around the pyrite range.
[d1k2skx] (score 1, diepte 0) I just submitted my order; I cannot wait to get my shoes in! Thank god for your post, and the fact that I saw it *before* my wedding haha. I have everything else nailed down, but I was agonizing over the shoes and this completely fixed that :D.
[d3wn0ho] (score 1, diepte 0) There have been some prior negative or inconsistent reviews of this company as far as finished product is concerned. What about comfort since you've had them for a while and anyone who has worn my regularly?
[d3y55iy] (score 1, diepte 1 OP) I've been breaking mine in since I received them, and they are so comfortable now. All shoes need to be broken in prior to wearing them for the 'big day'. Most people don't consider this and just throw them on on the day and then get upset when they aren't broken in.

=== THREAD 1g794he ===
SUBREDDIT: r/rheumatoid
DATUM: 2024-10-19  SCORE: 40  REACTIES: 40
TITEL: Why do my feet feel like I am walking on nothing but bone?
POST (source_id=post):
If I am not wearing shoes and am on a non-carpeted floor my feet feel like there is no flesh. Like I feel so much pain in my feet without shoes it’s unbearable- but why? 

Other areas are like this as well… kneeling on my knees feels like I’m leaning into rocks. The idea of “planking” seems so outlandish when I consider the pain that will exist in my elbows. Why is this a thing?

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[lsoo1xj] (score 18, diepte 0) That sounds like me before being diagnosed and being put on meds. Sounds like you're untreated or your Rx isn't working.... If you have ra.
[lsp4k61] (score 17, diepte 0) I’ve never thought to describe the pain as this, but spot on
[lspp5pa] (score 8, diepte 0) I relate to this so much, I never thought to describe the pain like that. I couldn’t stand wearing socks/slippers and had to be barefoot and now I cannot walk around the house without some form of cushioning for my feet due to this feeling.
[lsse07i] (score 8, diepte 0) It’s called metatarsalgia & you have to find shoes with a lot of cushioning.  Your knees have bone-like calcifications.  I keep garden kneeler pads in every room or I can’t kneel at all.  Mine are bone on bone & it’s osteoarthritis.  Your elbows are the same.  Anywhere you have a joint.  January 2025 will be 30 years for me although the first eight years they thought I had Lupus.  My sister had MS.
[lsp4j94] (score 7, diepte 1 OP) I’m trying meds but maybe they aren’t working if my feet feel like this?
[lsp0ufx] (score 7, diepte 0) I can’t walk on bare floors without shoes/slippers either. I have very thin feet and no padding. I think it’s just a matter of physiological  changes as I’ve aged. For me, this isn’t related to my RA.
[lsp94qf] (score 6, diepte 2) RA is a fun disease because random joints will just hurt. There’s no real rhyme or reason a lot of them time. 

Obviaouly if you go for a hike or something it’s expected your feet could hurt. 

 But you can wake up and your left shoulder hurts and the next morning it’s fine and your right knee hurts, other times nothing or everything will hurt
[lsu5jfe] (score 5, diepte 4) Also oofos, but I know they’re a bit $$
[lsqk70f] (score 4, diepte 3) I still can't walk barefoot, anywhere. Thick soled shoes or slides everywhere. Clarks Cloudsteppers are wonderful.
[lspac4o] (score 3, diepte 2) I'm going to say yes. Once my meds started working all that went away. Rinvoq is what worked for me after the usual ones (methotrexate hydrochloriquine, leflonimade(?)) stopped working after a few months. Dr. Switched up the drug program.
[lsr64h4] (score 3, diepte 5) Not the Glisons, they still exist, and are flip-flops. They're good, too, but i started getting foot fatigue from "gripping" them when I walked.
[lsow0yo] (score 3, diepte 0) Have you been diagnosed with RA or are you just describing pain? 

Nobody here can tell you why you’re in pain. RA is diagnosed through blood test and a physical exam of your joints including X-rays. 

Definitely bring it up to your primary care and they’ll help decide which tests are needed.
[lsqke4k] (score 3, diepte 1) Same. Clarks cloudsteppers are AMAZING for me. I have several of their sandals/slides.
[lsq7kwq] (score 3, diepte 0) I can so relate to this.

Shoe shopping was hellish before as I have feet like an elephant, but now it's almost impossible.

Going barefoot is out of the question. Kneeling is excruciating (and I am considered in remission).

I don't really give myself enough grace with this.  I just keep pushing because anything else makes me feel lazy.
[lsqk03i] (score 3, diepte 0) That was my first sign something was wrong. I was dx 2 years later.
[lsqpc0i] (score 2, diepte 4) Thanks for the suggestion!
[lsr40dw] (score 2, diepte 5) Late last year? They actually don't make my favorite style anymore, I think they were Arla Gilson's, so I found them new on Ebay. 😂
[lsvr2vd] (score 2, diepte 5) Oofos helped my feet so much. I wear my oofos flip flops 100% of the time even in winter. Their sports shoes are too tight so I haven't bought them.
[lsp4dzj] (score 2, diepte 1 OP) I have been diagnosed with RA earlier this year but am not sure why I’m having certain pains.
[lsp0rv1] (score 2, diepte 0) I was diagnosed 5 years ago and am well treated but still have this issue much of the time. Not everyone has the exact same experience with RA and I don’t have a great answer as to why it happens. I have basically adjusted my routine to always have shoes on. My go to for around the house are the Oofos slides. I have tried a million different things but those seem to provide a good amount of cushion and are most comfortable. Sorry I can’t give any additional detail on why but hopefully it eases up a bit with treatment.
[lsvrnwz] (score 2, diepte 1) My dr said most people lose the fat on the bottoms of their feet. Remember how chubby babies feet are? I wear cheap flip flops in the shower.
[lsp9v8f] (score 2, diepte 0) It’s really weird but since getting diagnosed with RA I’m never without socks. I used to love being barefoot. Kinda the same feeling.
[lsqkkpa] (score 2, diepte 1) Clarks cloudsteppers are a god-send to me!
[lsr0ga1] (score 2, diepte 0) I hear and understand, my friend.

I have issues with my feet as well. I'm fine standing/walking short distances, whether that is barefoot or with shoes on, but walking/standing for long periods of time is a guarantee for pain.

Like, I'm going to Six Flags with my new romantic partner next weekend and we're going to be there for about 8-9 hrs. I fully expect, even with foam padding added to the soles of my shoes on the inside, that I'm going to be *hurting* something fierce by the time we get home.
[lsr2q87] (score 2, diepte 0) I am the same, it's horrible. I read that RA CAN "cause fat pad atrophy in the feet, which can lead to foot pain and deformities" and that made me feel I wasn't imagining it. I paid for bespoke insoles and they help a lot. I've been on MTX and SFZ. for 12 years and it's never helped.  A podiatrist told me to ask my consultant to up my medication, I did, he said no 😔
[lstkp2i] (score 2, diepte 0) I also experience the "kneeling on my knees feels like I’m leaning into rocks". It's awfulll
[lswtyqf] (score 2, diepte 0) I like anything from Skechers D’lites line. The memory foam very supportive but because of swollen toes , one may need a wide width.
[lsr0euw] (score 1, diepte 4) Thank you for the suggestion, when is the last time you purchased these?
[lsr91x0] (score 1, diepte 6) That's exactly the problem I'm having, I go into the store and they say we have these now and they're not comfortable.
[lsqpicc] (score 1, diepte 1) I too love oofos shoes!
[lstsq6v] (score 1, diepte 2 OP) I will definitely have to check that brand out!
[lt232g9] (score 1, diepte 1) Same. I used to be barefoot all the time and now the only time I don’t have slippers on inside the house is when I’m
in the shower.
[lsqmpu3] (score 1, diepte 2) I will check them out, thank you!
[lsqlego] (score 1, diepte 0) I felt like that before my diagnosis! Haven't felt like it since my meds started working though. Maybe you should ask your rheumatologist about this; it might be a sign you should try more or different meds.
[lsr0597] (score 1, diepte 0) Oh yes I know the feeling. I'm looking for a decent pair of slippers myself but they're hard to come by.
[lsrv5it] (score 1, diepte 1 OP) Oh my gawd.. good luck lol
[lsu10l7] (score 1, diepte 2) Thanks.

I fully plan of taking a travel-sized bottle of Tyelenol or something similar for the pain with me in case it gets too bad. And if I asked nicely, New Fella  would probably rub my feet when we got back to his house afterwards. LOL
[lstsl2e] (score 1, diepte 1 OP) Thank You!! This was incredibly informative! Can you tell me the shoe brands you buy?
[lsy4b44] (score 1, diepte 2) I wear Fitflops & Abeo exclusively.  They are very cushioning.  Good luck!
[lstsmhd] (score 1, diepte 1 OP) I know it sucks 😫
[lsx6rq5] (score 1, diepte 0) Same here! My knees and feet are so painful all the time. They feel exactly how you describe it.
[lt00pc2] (score 1, diepte 0) Any tennis shoes from the Skechers Max Cushioning Elite line, and FitFlops made it possible for me to walk comfortably again!! Phew! I’ll have to try Oofos as well as so many are recommending them here, they must be excellent. 

I wish you well in finding your best comfort way, friend! It is painful until relief is found. You will find it💖🍀💫
[ltf1qiz] (score 1, diepte 0) Sounds like bone spurs. I have them , very painful
[lur0bdv] (score 1, diepte 0) I am walking on bone waiting on knee surgery Have 2 pain dr 2 arthritis dr they don’t write pain meds on a quest for one that does
[mkyt5jj] (score 1, diepte 0) This is one of the most reletable things i have heard in a while, i need to have shoes on 24/7 apart from when im asleep. The flesh under my feet just faded away and i cant walk without something to cushion under my feet
[mkytv4g] (score 1, diepte 1 OP) The Dr. Scholls shoe inserts are the only reason I can walk.
[lsrb5gt] (score 0, diepte 0) I’ve been wondering-did not think it could be RA related, but my heels hurt so badly when they even just rest unaccompanied by shoes. If I wear sandals or something just drive with the bottom of my foot resting against the floor and they just start HURTING and I always think I must have bruised it or something

=== THREAD 1apt5cc ===
SUBREDDIT: r/Fibromyalgia
DATUM: 2024-02-13  SCORE: 27  REACTIES: 40
TITEL: Do you have foot pain?
POST (source_id=post):
I am not sure if it’s related to fibromyalgia… I get this severe pain/contraction/spasm in my feet and toes. It started separately to the full body pain.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[kq892if] (score 9, diepte 0) Yes I have terrible pain in the feet. I’m 100% sure it’s related to the fibromyalgia.
[kq8dp3e] (score 9, diepte 0) Yes - standing or long walks gets painful. When I’m flared, I feel like I need to flex and stretch my feet and toes, but my toes will get stuck in one position with a muscle cramp. Feels like a Charlie horse in my feet.
[kq8fnda] (score 4, diepte 2) Aee you taking a magnesium supplement? If not, you should look into it.
[kqa8m3p] (score 4, diepte 0) All the time. The bones of my feet ache constantly, sometimes it feels like someone is scraping a hot knife along them.
[kq8bw6f] (score 3, diepte 0) Yes I have the same I feel it’s tied to my fibromyalgia because it’s terrible during flairs.  and moderately hurts like the rest of my body on a good day
[kq8cyj9] (score 3, diepte 1 OP) I feel like my toes are all crunched up and won’t relax lol it’s so annoying. At least other people have it so it isn’t some new alignment.
[kq8h5vf] (score 2, diepte 3 OP) I don’t. I will thanks!
[kq8ht8z] (score 2, diepte 4) There’s also magnesium lotions that I have found to be very helpful.
[kq8nd2q] (score 2, diepte 6) Seriously. And my favorite way for magnesium is an epsom salt bath. Good luck with everything. Pain sucks.
[kq8y60t] (score 2, diepte 6) There’s both. One is an oil spray, which is more concentrated. The other is a pump lotion. Make sure you don’t get it into an open wound.
[kq8za9p] (score 2, diepte 7) Do you have a brand suggestion? The ones I’ve tried have been sticky and irritated my skin. I haven’t been able to find a supplement that I could take orally - even the gentlest hurts my stomach.
[kq8fioz] (score 2, diepte 0) My foot pain is the worst thing about my fibromyalgia. Cymbalta helped with that pain the most.
[kq8fkmh] (score 2, diepte 0) Yes, I sure do. But we know now that I have tarsal tunnel. I'll need surgery for it this year before it gets worse 

You may want to go see a podiatrist. That and a nerve study is how I found out about the tarsal tunnel And also the carpal tunnel that I have.
[kq9duld] (score 2, diepte 1 OP) My dr refused to test me for POTS because “everyone  would test positive for POTS” 🙄
[kq9dzaf] (score 2, diepte 1 OP) I was thinking toe socks or even weirdly enough the things they use when they give you a pedicure to separate toes might help
[kqgf9rc] (score 2, diepte 2) Try it all and see what works!
[kqaykr1] (score 2, diepte 0) I didn’t notice that my feet were incredibly tense until they started releasing some of the tension
[kqbcw6z] (score 2, diepte 0) See a podiatrist.  There are a couple of underlying foot conditions associated with Fibromyalgia.  Not everything is Fibromyalgia.
[kqfv5ji] (score 2, diepte 0) Yes but its been worse lately with a bit d deficiency- feels like bone pain. 

They can hurt when standing a long time or wearing rubbish shoes too. 

It's rubbish to have to think about every little thing you do/wear/eat to make sure it doesn't set something off isn't it
[kq8d7gr] (score 1, diepte 1 OP) Any recommendations? I tired icy hot and it’s just not strong enough for how bad the spasms are.
[kq8ciey] (score 1, diepte 0) Yes.  :(
[kq8e8z8] (score 1, diepte 1 OP) That’s exactly what it feels like my toes are like cramped and stuck.
[kq8i2l8] (score 1, diepte 5 OP) That sounds easier than another pill lol
[kq8nswp] (score 1, diepte 7 OP) Thanks!
[kq8nly8] (score 1, diepte 6) Can make one that can be sprayed on the skin from magnesium chloride and distilled water. Apparently can use epsom salt instead but it doesn't absorb quite as well. Or look for any magnesium leg cramp lotion. The tiktok/insta pharmacist "Phil's My Pharmacist" has a good breakdown of which magnesium supplement is best for which concerns
[kq8x5n0] (score 1, diepte 5) THIS… is it a spray?
[kq95rxr] (score 1, diepte 8) Life-Flo is the spray I have, and I gave my lotion to my MIL to try, so I am unsure of that one. They may be the same. I can’t remember, sorry. The lotion does leave kind of a residue, but it hasn’t bothered me at all.
[kq8dvz4] (score 1, diepte 0) Magnesium. It will 100% help with muscle spasm.
[kq8ea57] (score 1, diepte 1 OP) Thanks!
[kq8ohbf] (score 1, diepte 0) If I'm running around a lot I get severe cramping like pain. I also have a random toe that feels like the tendon is stiff and hurts to move it randomly. We have never been able to figure out a trigger.
[kq8x2ry] (score 1, diepte 0) POTS? My feet and legs when I’m on them too much, and I feel like it’s mostly just standing and not moving, movement while standing is fine or I feel no/less pain. I have bunions in both feet, surgery on one so that pain is gone however the cramp is still there at the end of the day mostly. 

Can it be Rx related? I’m taking gabapentin and duloxotine…
[kq8yl4i] (score 1, diepte 0) OMG...Yes!!!  Burning in the arches, aches in the heels of my feet, painful when my husband tries to massage, aches when I'm lying in bed with my knees pulled up and feet flat on the bed,  excruciating pain when I stand too long while cooking. Compression socks really help to alleviate the pain and swelling.
[kq8zl6r] (score 1, diepte 0) Electrolyte drinks may also help.
[kq95jad] (score 1, diepte 0) Foot pain is the one constant I have with fubro.  Compression socks make a huge difference for me.  Amazon even has cute designs and colors available.   Best wishes
[kqghw57] (score 1, diepte 3 OP) That’s fair lol
[kq975pi] (score 1, diepte 0) Yes. Magnesium glycinate, bananas, and pickles help. I also get shooting/electric nerve pain in my big toes (feels like somebody is stabbing my toe with an electrified ice pick). Fun times
[kqaf9wf] (score 1, diepte 0) Yep. My entire life. My feet are so shit. They cramp super easily, they’re super stiff all the time etc
[kqasbcc] (score 1, diepte 0) I have had nerve pain and neuropathy symptoms for years.  I can barely tolerate any pressure on it sometimes.
[kqb1qe0] (score 1, diepte 1 OP) That’s a really good point lol I think my feet have been numb for a while
[kqgi1jm] (score 1, diepte 1 OP) It is rubbish!

