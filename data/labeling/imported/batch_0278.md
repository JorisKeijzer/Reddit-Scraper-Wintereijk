# Label-batch batch_0278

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
Schrijf het resultaat naar `batch_0278.labels.json` in dezelfde map, als JSON-lijst:
`[{"post_id": "...", "label": {...ThreadLabel...}}, ...]`, één item per thread
(3 threads: jjmduv, 155qvms, 1s5liof).
Importeer daarna met: `python -m vocscraper import-labels`

=== THREAD jjmduv ===
SUBREDDIT: r/pregnant
DATUM: 2020-10-28  SCORE: 347  REACTIES: 157
TITEL: No judgement, please: pregnant with cold feet
POST (source_id=post):
I'm 34+1. My husband and I have been very excited for this baby, who was perfectly planned and very much wanted. But now I feel like I'm getting cold feet. What if I'm not ready? What if mine and my husband's marriage changes and we're never the same towards each other? Am I going to miss it being just the two of us? What if the baby over-complicates our perfectly happy life together? What if I don't feel connected with her when she gets here? What if my husband doesn't?

Does/has anyone else felt this? I feel like a horrible person.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[gaditrg] (score 191, diepte 0) I am pregnant for the first time and have these feelings on and off all the time. I spiral downward in anxious thoughts about my body, my career, my relationship with the man I love, my hobbies, etc. 

One thought that works for me (and it may not work for everyone) is to try and remember how I felt when I adopted my dog. I was twenty-three and had no job, was travelling, and to be honest was not prepared for a dog at all. On top of it, I adopted a very large, difficult dog with a ton of trauma and behavioural issues. He is not the kind of dog who ca be baby-sat or walked by other people. At the time I was not as experienced with animals as I am now, and there were so many moments in the beginning where I thought to myself, “What have I done? Am I crazy? How am I ever going to find a place to live? How am I ever going to travel again? He and my boyfriend don’t get a long and now I’ve ruined my boyfriends life...” etc. Well fast-forward eight years and my dog is the greatest friend I could ever have asked for, and we have learned and grown together far beyond whatever I could have imagined at the time. For sure my life changed completely and the commitment/ sacrifices I had to make for him seemed huge, but every damn thing was worth it for him (and by the way he is now a super sociable, friendly, well-trained, and confident boy with a lot of friends). I could not imagine my life without him, and all the changes were worth it for the love and adventure we have had together. I know having a child is nothing like having a dog, but it comforts me to remember how scared and unsure I was at the beginning, and the rewards that came from taking this big step and learning to love in a new, less selfish way. I keep reminding myself that my life is not ending, it is evolving, and it will not always be easy but it will stretch my heart in new directions.
[gadjnc9] (score 86, diepte 1 OP) It's great that you used that example. After my husband and I bought our house, we really wanted a dog and we finally got one (and then another a couple months later). We're OBSESSED with our dogs and treat them like children. We've bonded so much over our love for our dogs and it's become a vital part of our relationship. So your example actually helps a lot. ❤️
[gadf35h] (score 48, diepte 0) 34+6 and feeling the same way, I think it’s a normal response. She was planned and is very much wanted, but it’s a lot of large life changes and unknowns, especially for us FTMs. I feel like once it’s closer, and she is here feelings will do a 360 all over again (in a good way!)💕
[gadpsx1] (score 37, diepte 0) My first kid is 4 and a half. I still wonder when I’m going to feel ready to be a parent! Baby will absolutely complicate your life. But, in my opinion, it’s a complication that is worth every inconvenience that comes with being a parent!
[gaduynk] (score 33, diepte 1) This is a great example. For what it’s worth, we have a 4 yo large, energetic dog and a 2 yo small, energetic toddler. Obviously there are differences, but I will always maintain that the principles for raising/training a dog are the same as raising a child. I said it before having a child jokingly, and after having a child I say it much less jokingly.
[gadzsr0] (score 32, diepte 3) We can only hope. Though, sometimes I feel like the dog understands (or at least listens to) “No” better than the child...

My typical comment is, “The only difference is crating your child and leaving the house is typically frowned upon.”
[gadggat] (score 31, diepte 0) Yep. Still feel this way on occasion and I'm 39 weeks. Things will change, and not knowing is hard. But one thing that stuck with me was from my FIL who never says anything helpful, nice, or encouraging. "You're life isn't ending, you are enriching it." 

Hope we all transition easily throughout this journey.
[gae5ewu] (score 29, diepte 0) I’m only 4 weeks postpartum but I wanted to chime in. I only recently started feeling a bond with my daughter. Those first 2 weeks were really rough. I love my daughter (of course) but did not feel a connection and constantly felt like I wasn’t cut out to be a mom. I’m sure the baby blues contributed to these feelings.

Around week 3, I felt like I turned a corner. I started feeling that mommy-baby connection and began to feel more confident in my parenting. There are still moments of frustration and uncertainty but things are much better than they were before. You’re gonna be great!
[gadf8p9] (score 19, diepte 1 OP) Thank you for sharing! Exact same situation here. I love my life with my husband so much and I just don't want a baby to change that in a negative way.
[gadz4x5] (score 18, diepte 2) Obviously I realize it's more than this, but I like to joke with people that at least my child will eventually learn how to use the bathroom, feed itself, and understand when/why I'm telling it no 🤣
[gady146] (score 18, diepte 0) I delivered on 10/21 and literally up until the time they laid her on my chest (even as I was pushing!), I was semi-freaking out that we weren’t ready. But let me tell you - as soon as she was on my chest all of my fears melted away. I can’t explain it any better than that. It will be alright, you’re allowed to have anxiety. And honestly - some moms don’t connect right away. Some moms take some time. Take it day by day, it never has to be anything more than that.

Edit: Corrected a word
[gadhuua] (score 16, diepte 0) I had this with my first and having it with my second. It's natural to feel scared about what's going to happen. Lots is going to change but soon you will have a tiny person who half you and half your husband and it will all seem silly. 

Talk to your husband about how you are feeling as that will help you feel closer to him and he can help you understand that things might change but not always in a bad way.
[gae1ogd] (score 14, diepte 4) I used that as one of my reasons why I left teaching and started working in a vet clinic. Muzzles are much more accepted in vet clinics than middle schools.
[gae5p04] (score 10, diepte 1 OP) Thank you for being honest!! These are the things that FTMs need to hear. We need to know that we're not terrible moms if we don't have that insane cosmic connection right at birth.
[gadxvzi] (score 9, diepte 3) Mostly, haha. I swear - they are just like siblings. They love each other dearly (dog because of the increase in treats, child due to the entertainment value), and also regularly annoy one another.
[gado4y1] (score 9, diepte 2) You know what the real problem is? From early on you get the idea that being pregnant is the most special time for a woman. It's magical..... fuck no it's not. It sucks. And as long as we keep telling other women 'enjoy this magical time' this stigma will not go away. 

When I was 8 weeks I had my checkup and asked if it was normal that I had no connection emotionally regarding my pregnancy. I felt horrible about it. Felt like a monster for not instantly loving the pregnancy and baby. Apparently 60 percent of women felt like me but no one talks about it. So you feel like you're all alone... 

Well just know that you are not... we're here with you..
[gadst7s] (score 9, diepte 0) Oh yeah, I think about this every day. It’s a terrifying life changing choice that you can’t take back. None of my friends have children, nor any of my cousins (I’m 29). Will it alienate me from everyone I know? I’m also so uncomfortable with the term “mother”. It sounds old and uncool. I like going to concerts and travel to exotic countries. I was always the cool and independent one. My relationship with my partner is already perfect, will this baby change it? What if we fight over little things and never have sex again? 

So many questions. My partner keeps me grounded by reminding me that life doesn’t end when you have children, you can even keep doing many of the things you did before (besides, we mostly stayed at home anyway). You will experience different things, together with someone new.
[gadg8x2] (score 8, diepte 2) I completely understand! We have had many sit down conversations about how, in a perfect world we want to try to manage us, and then also manage a family as well as ourselves individually. But babies aren’t predictable so we just have to do the best we can! Since we are so close due date wise and everything, if you want/need another mama to talk to, feel free to message me☺️
[gaedxgu] (score 8, diepte 5) But middle school is when you really NEED one! 😂
[gadocvo] (score 8, diepte 0) FTM here as well. 36+3 right now. One piece of advise my mom gave me was to make sure to still take time to date your husband. I’ve had anxious feelings about all the big changes coming our way very soon. But remembering to still take time for each other and that the baby is going to bring us closer, helps to calm those feelings. We planned this baby, and I’ve wanted to be a mom my entire life. We are over the moon excited to have her here very soon. We’ve also had conversations and openly talk about our anxious feelings like these. I think that helps me too.
[gadptwn] (score 8, diepte 0) Those feelings are normal. It's a major life change. I am currently terrified of this pregnancy and dealing with a medically complex baby. I know it will all be okay in the end. I am sure I can learn to use a feeding tube and manage oxygen tubing. It's going to be rough at first for you too but you will get through it eventually. Some people even like newborns
[gadyn0j] (score 8, diepte 0) I felt that until I left the hospital WITH my baby. Now I couldn’t imagine life without my perfect, snuggly baby. It’s a huge change but remember your baby already loves you and needs you! Take it one day at a time and you soon won’t remember life without your baby.
[gadqokz] (score 7, diepte 1 OP) Thank you for sharing!!
[gag73yg] (score 7, diepte 2) Gonna piggy-back off this comment. For the first 3 weeks, I regretted having my son. Not gonna lie, those first weeks suck BIG TIME. But, my son is a year old now and I love that kid more than anything else, and he bring so much joy to my life. 

Someone told me that it gets better in 3s, and I found it to be true. At 3 weeks, you start to bond. At 6 weeks, things get more predictable. At 9 weeks, your baby probably smiles and interacts more. At 3 months, your baby might giggle. At 6 months, he’s sleeping pretty well. At 9 months, your baby will have an amazing personality and will be his own little person. And at 12 months, you will never question how much you love that little human. 

I’ve only gotten to 12 months so far. My little guy turned 1 this month. But he’s amazing, and worth all of the really crappy times in the beginning
[gadmd4j] (score 6, diepte 0) Yes! Sometimes I don't think about it but other times I get really anxious and scared: oh my god this is going to cost money... all the sleepless nights... my vacations!!!! What the hell did we do??

Even though I've been wanting a kid for 10 years or so... it's weird but everyone tells me it's natural to feel like a douche because suddenly you're not sure anymore.
[gadxro0] (score 6, diepte 0) Perfectly natural.  You’ll be amazed what you can do when you have to.  Give yourself a break.  It’s ok to have feelings.  Just take it one day at a time and ask for help when you need it.
[gadxwok] (score 6, diepte 0) As said by pretty much everyone here : this is absolutely normal! It’s a big responsibility that you are going to take: being a mom (even thought we could also discuss that you already are one, lalala...). It’s a « forever » new role! Anybody who would not find this intimidating should get checked!

I remember having a few freakout during my first pregnancy (and I do have more for my second, 23sa), but I also strongly remember crying alone after the birth because I was so scared and stressed of not being good enough for this perfect baby! Which is silly... anyway, all this to say : you are normal/amazing, everything is gonna be fine/amazing, feeling anxious before this big new adventure only means your brain is still intact!
[gae24e8] (score 6, diepte 0) Please don't feel like a horrible person. I've been feeling these very similar feelings since about week 22 and I'm 30 weeks this week. This baby wasn't planned and was very unexpected, but we are very happy to be having her.
I still can't shake those feelings and what ifs though, so I have just said them out loud to my fiance and tried to process them with him. For me, the unknown is very scary, and this chapter of life we are about to enter into is the unknown. Neither of us have ever had a baby and thinking about how our life and dynamic might and will change gives me anxiety, even though I'm excited for our sweet baby girl to get here. I also remind myself that we raised a rambunctious hellion of a puppy together in a tiny apartment, with no backyard, while both holding down physical demanding full time jobs and finishing up our degrees, and as stressful as that was, we made it out on the other side and have an amazing dog, who we spoil and love more than anything. And I know, I know, a dog is different than a child, but she was the cutest, most high energy, terror of a puppy, and I have never cried so much in my entire life as I did during her first year of life 😅
[gadgc0j] (score 5, diepte 3 OP) Thank you so much ❤️ that's so kind of you!
[gadgk18] (score 5, diepte 1 OP) Thank you for sharing that!! Best wishes on your delivery ❤️
[gadv8sc] (score 5, diepte 2 OP) Haha! Do the dog and the toddler get along? 😂
[gadqk8n] (score 5, diepte 0) Oh man, I'm sad other people are also feeling this way, but really glad to have good company and not be alone in this.   
I'm a nervous wreck trying to figure out how this baby will fit into my existing life, or at least leave the parts I love intact. I think any major life change is hard, especially when there's no real way to prepare in advance.
[gadrjau] (score 5, diepte 1 OP) Exactly. I'm most afraid of a baby putting strain on my marriage. A baby makes everything high stakes. I'm very fortunate to not have to worry about things like money (my husband and I both have well-paying, flexible jobs), help (my MIL moved to our neighborhood to help raise her), safety, resources, or anything like that. My husband and I are both bipolar. We're medicated and stable, but it doesn't take much to knock us out of orbit, so to speak.
[gae5uql] (score 5, diepte 1) Thank you for sharing this. It's definitely important to normalize that not all parents have the immediate connection!
[gadyjsr] (score 4, diepte 4 OP) Hahaha! That's hilarious and wonderful.
[gae09rn] (score 4, diepte 3 OP) Haha! Both comments are hilarious 😂
[gadpe2n] (score 4, diepte 4) I have the smoothest pregnany I can ever imagine and I still don't like it. And I have a fear for the delivery. It's just not for me, but kids are. This pregnancy is just a small part of my life and I will get by, but if pregnancy was only a week I would sign up for it. 

Here in the Netherlands we tell our doctors in advance if we ever had mental health issues and they keep tabs on you. I can't imagine what it would be like without all our amazing safety nets. I hope your delivery will be smooth sailing so you can enjoy your daughter as soon as possible.
[gadqtjl] (score 4, diepte 0) These are absolutely normal fears, I felt the same with my first and sometimes even have doubts right now about if we're going to be able to handle the second. It's a huge change, there's going to be a whole new person in your world, it takes some time to adjust. Something that helped me was focusing on the fact that my husband and I are a team and communicate well, we got this. Not to say we haven't had our issues, but we talked through them and are ultimately stronger for it. Neither of us is alone (in the worries either).
[gadt6pz] (score 4, diepte 1 OP) Exactly. I just keep imagining my husband and I both being grumpy and hateful towards each other because we're tired and sleep deprived. We're home bodies and don't get out a ton, anyway. But I'm afraid that the stresses of having a baby will make us grow apart.
[gadzup5] (score 4, diepte 0) I have a one year old and can attest that everything changes. Your marriage will change. You have to be intentional about being kind and caring for your partner when you are low on sleep and wiped out from the baby. It will take a new level of growth and patience than you’ve likely be subjected to before, but as long as you can be supportive of one another, you’ll make it through. 

It’s not a bad idea to set up some therapy appointments, just to navigate this new chapter. It’s great to be aware of your worries. Use that energy to address solutions proactively. 

It’s a challenge, no doubt, but you will be great!
[gae056j] (score 4, diepte 0) IDK if I'm allowed to post here, I've been creeping for a few months. My husband and I just decided to have a baby and plan on starting to try in December. I felt I was super on board until we decided to do it and now I'm so freaked out. Like should we really give up our comfortable life? We have one dog and the three of us make up a nice little family, and I'm so scared that might change. Seeing this kinda helps, but I'm still extremely scared of our marriage changing. It's also kinda stressful that my biologic clock is ticking.
[gae1wxi] (score 4, diepte 1 OP) Well, my husband and I have been together for almost 5 years. He's 35, I'm 28. In February, before the whole planet went on lockdown, my husband and I had a discussion. We came to the conclusion that we're in the right place for a baby. In the grand scheme of things, we want children, no doubt about it. When we looked at where we were in our lives, we realized that this is the perfect time (again, this was before covid hit the US) for us to start a family. Great house in a safe neighborhood, well paying, flexible jobs working for the same major company, multiple family members anxiously waiting to help when we did eventually have a baby, and best of all, a perfectly happy marriage. Three of my close friends have all had babies in the last two months so I have emotional support. We knew that if we were going to start a family, it wouldn't ever be easier than it is right now. Based on what I've heard so far, it doesn't matter when you decide to have a baby, when the reality of the baby getting here literally any day now hits you, you likely will have moments of panic. Based on what I've heard here, you can't live in fear of something you really want because you're afraid of change. When I look at my future, I feel like my life would be emptier if I never had children. Now is as good a time as any for us. So we made it happen!
(116 reacties met lagere score weggelaten)

=== THREAD 155qvms ===
SUBREDDIT: r/Disneyland
DATUM: 2023-07-21  SCORE: 188  REACTIES: 83
TITEL: Crocs saved my feet during 2 full days at the park
POST (source_id=post):
I know footwear at the park is a big discussion, and it’s something I thought a lot about before my first trip as an adult last weekend. Of course, I wanted something that would offer lots of support, be comfortable to walk AND stand in for many hours, and keep my feet relatively cool (it was HOT last weekend!).

I decided to give my crocs a shot and they exceeded my expectations. After two 12-14 hour days, everything on my body was tired except for my feet. I wore socks with them not only because I’m very fashionable, but also to avoid blisters. However, the socks could easily come off on water rides. Crocs dry quickly. Support wasn’t an issue either. Those babies weren’t going anywhere once I flipped ‘em in sport mode. 

My gf and her family wore various types of sneakers and sandals, and all had sore feet at the end of the day, but not I. I seriously can’t get over how comfortable these were all day.

I’m sure you Disney veterans have already found what works for you, but if you’re still searching, give Crocs a try. Did I mention they’re like $30? I wouldn’t recommend buying the Disney pair for $60 on Main Street, but do you!

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[jswarex] (score 92, diepte 0) Am I the only person here that finds that Crocs have zero support? They have cushioning, but they have no arch support and they don't hold your feet in place. I'm sure they're fine for people without foot issues, but for plantar fasciitis they're at best better than being barefoot when moving around your house. And for flat feet, over pronation or supination they're probably only worse than rubber flip flops.
[jswehx5] (score 72, diepte 0) Agree! I wore tennis shoes on our 1st of 5 days and got blisters and had horrible pain. Wore crocs the rest of the days and while my feet aches and hurt from the first day blisters I had zero new issues!
[jsw9fxa] (score 42, diepte 0) Crocs are the best only if they're broken in and worn in. I live in them year round except for some cold days. Crocs flip flops for everyday wear and classic crocs for when you need sports mode.
[jswiqor] (score 41, diepte 1 OP) Get her on a runway! We love a comfy and stylish queen
[jswxum2] (score 35, diepte 1) I feel the same way. I have plantar fasciitis and flat feet, I need extra arch support. They’re a lot more expensive, but I swear by my Birkenstocks at the parks. If it gets cold, I just throw my Star Wars socks on!
[jswdn1p] (score 20, diepte 1) I have plantar fasciitis and I actually find crocs more suportive than any other footwear. Once I started wearing them, I no longer have any pain in my foot with them. Each person foot is their own and YMMV.
[jsxiads] (score 18, diepte 0) My secret is a shoe change.  I go in wearing Teavas and in the late afternoon switch to socks and shoes.  Its a complete foot reset.
[jswuesk] (score 16, diepte 0) Crocs with socks is the move for me. If I wear them too long for park days without socks they start to rub and get painful. I usually just wear Crocs if there is a chance for rain or know we will be doing water rides.
[jsww605] (score 12, diepte 0) I feel like I’m the only person on earth who doesn’t find crocs comfortable. When I step, they bend across top of my foot and drive me insane
[jsy6zm3] (score 10, diepte 2) Interesting, I live in Birkenstocks and yet find them to be rather uncomfortable at the parks
[jswgsh6] (score 10, diepte 0) I pretty much only wear Crocs at the park now!! I went through so many different sneakers to try to find the right pair to no avail. Finally decided to try Crocs and I don't think I'll ever go back 😅 They have completely alleviated all my knee, hip, and ankle pain from long days at the park.
[jsy21pm] (score 9, diepte 0) I used to be a solid anti croc woman. I hated crocs, I would scream their name in angry detest to my grave. And then my autistic friends said how they were the only shoe he’d ever wear. I bought a pair, swore I’d only wear them at home. Slowly they began being worn outside, at Walmart, then target, now I wear them to outfits.
I planned a weeklong trip to all of LA’s amusement parks (six flags, Disneyland, ca adventure, universal). I started with my ultra range.. my feet were crying. I swore I lost a little piggy my first day.  When I got back to the hotel, all my little piggies in toe (get it?) I swore I would bring my crocs in my backpack as a backup. The next day the sheer thought of even putting on my ultraranges made me quiver, but I did. I got to the Disney Mickey and friends parking lot before I popped my neon yellow bad boy crocs on and flipped those suckers in sports mode. My feet sang praise throughout the day. I could dance, I could prance, I could run with all the children throughout the park. My feet were happy.

I kept my crocs on for the rest of my week long trip. I will never not be wearing crocs to anything that involves walking. Crocs are the way to go. 
I have flat feet, finding shoes that work for me is incredibly difficult. I love my crocs.
[jsy6xma] (score 8, diepte 1) I live in Birkenstocks year round even when it is cold lol

I pretty much only wear other shoes (including Crocs) at the parks
[jswd9o1] (score 8, diepte 1) I agree with you. I have crocs and yeah they’re comfortable but I also agree they have zero support for long days. I hate how you have to wear socks with then or else your feet will slip and slide cause of the sweat.
[jswxkxf] (score 7, diepte 0) PREACH - crocs are my go-to for days visiting the DLR
[jsx09nc] (score 6, diepte 0) They gave me the absolute worst blisters last time. I can handle them at smaller parks like Universal or Knotts.  But never again at Disney.  Sticking with my Hokas.  And for reference, I wear crocs EVERY day. I have issues with my feet and even hard floors in our home have me in so much pain.  Wearing crocs eliminates this. I have indoor and outdoor crocs, even.

My point is everyone is different.
[jsygh1d] (score 6, diepte 0) Crocks absolutely destroy my lower back and I feel like I’m walking on unsteady marshmallows, they cause tremendous leg pain for me.
[jswii5x] (score 5, diepte 1 OP) Oof, that sounds painful. My personal experience with them was wonderful, but of course YMMV. As far your feet moving in them, my suckers were as secured as could be once that strap was flipped back onto my heel!
[jsxze3d] (score 5, diepte 0) My guess is you don't have very high arches.
[jsy8gyj] (score 4, diepte 2) I hate those. My feet sweat way too much and the fur gets all clammy.
[jsxcvjr] (score 4, diepte 1) I have really high arches and find I can’t be barefoot on tile anymore without a lot of pain later, so if I’m standing on my feet in the kitchen I keep my crocs handy.
[jsxkm0z] (score 4, diepte 1 OP) This is my girlfriend’s move too and it’s served her pretty well
[jsz6ho8] (score 4, diepte 0) Last year my husband and I went for our honeymoon and we each bought sketchers…. Life changing!! But I’ll give crocs a try next time! I’ve never had crocs but I keep hearing good things so excited to try
[jsw6nv9] (score 3, diepte 0) I went on my first Disney trip in 18 years this past May. My son and I definitely had Crocs in the rotation. They are also great to wear in the airport and while flying.
[jsyjtbn] (score 3, diepte 3) Same! I love my Birks but I’d get blisters in them at the parks.
[jsztuut] (score 3, diepte 3) Love them for walking around but hate standing for long waits in them, so they are not park shoes for me!
[jsybzsc] (score 3, diepte 1) I have flat feet and everyone kept telling me to try Crocs so I finally tried them on at a shoe store last month. 

Holy crow, they were so uncomfortable. I don't understand what everyone means when they say they're comfortable! They felt hard and had no cushioning, and my feet hurt being in them. It was unbearable. If that's my only other option, I'll stick to Converse and Tevas.
[jsx7qnb] (score 3, diepte 0) I have major back issues, and Crocs with socks is the only shoes for me at the parks. My legs are tired, but my feet are fine after 12 hour days.   


One thing negative about non-new Crocs is that they are super slippery when you’re walking on wet floors, even on the sidewalks. I found this out when it was raining one day at the park, and I had to hold onto my friend while walking because my Crocs kept sliding out from under me!
[jsxuzc1] (score 3, diepte 0) My son wore them last week all week and it was the first time EVER that he didn’t complain that his feet hurt!
[jsxxg2x] (score 3, diepte 0) I have 6 pairs of Disney crocs🩷
[jsy5lqd] (score 3, diepte 1 OP) It was a joy to read your Ode to Crocs. Thank you for sharing your story with the world. The implication of a Walmart-Target acceptability order made me laugh.

I’m glad your little piggies are doing the happy dance now that they’ve found their forever home. It really is hard not to live in these things 24/7…
[jsy44uj] (score 3, diepte 0) I've worn a few different types of sneakers at Disney parks (Nike, Vans, Airwalk, Adidas, Walmart brand), and on my last trip to DL back in May, I wore two different pairs of On Cloud sneakers that are well broken in, and I had zero issues. No tired feet, no back pain, no blisters. They were perfect.
I wear cross around my house, and once in a while out to the store, and I couldn't see myself wearing them all day at the parks. But everyone has their preferences, so choose what fits best for you, and don't worry about being fashionable. It's Disney, have fun, experience the Magic, have a Dole Whip, hug Mickey, and bask is Walt's dream.
[jsys9r1] (score 3, diepte 0) I have plantar fasciitis in one foot, arthritis in the other and very flat feet.  I was meeting friends at the park the other day, and when I left my house and grabbed my New Balance shoes to throw on once I got there (I wear my Oofos till the absolute last possible second) 
Well it turns out I grabbed 2 left shoes, so I had to wear the Oofos all day at the park. 
By hour 8, I was still chugging along without having to sit down to take them off or rub my feet! I was shocked! I barely noticed! I mean, yes there was a little bit of soreness after a while but nothing like when I wear closed-toed shoes.
If I had another pair of shoes to change into I bet I would have gotten even more mileage. 
The Oofos were a rec from my orthopedic doctor to help with any foot pain. They’re awesome.
[jsytb3m] (score 2, diepte 2) Birks are the only way I go in the parks
[jt0198c] (score 2, diepte 2) I have super high arches and my Crocs are so comfy and supportive. On the other end, I spent $100 on a pair of Birkenstocks and can’t wear them for more than an hour because it feels like the footbed is stabbing into my arch
[jt1hh5b] (score 2, diepte 2) I have plantar fasciitis as well and my croc flip flops are sometimes the only shoes I can wear when it flares up. They are also my park shoes because I don't want remove my feet or set the shoes on fire at the end of the day. I \*want\* to wear birks, but they just don't like my feet.
[jsx1ccb] (score 2, diepte 1 OP) Did you go barefoot in the crocs? I was worried about blisters too
[jsx36oi] (score 2, diepte 2) Nope. I wear Feetures at the parks.  Same with my Hokas. The issue is that my feet are skinny and boney (unlike the rest of me).  So they slide around in the crocs, and even with the socks, this created enough friction to create the worst blisters of my life. To be fair we did ALL the egg hunts at all three locations. So we walked more than ever. But our visits are becoming more walky as we figure ways to beat lines without that dumb Genie.
[jsx5e8s] (score 2, diepte 3 OP) Yeah, that doesn’t sound fun. I do love Hokas though! Fantastic running shoes. I should give them a try at the park sometime and compare
[jsx4yt9] (score 2, diepte 0) Nike Huaraches are the best shoes I’ve worn at the park.
[jsx85w1] (score 2, diepte 1 OP) I forgot how slippery my crocs were when I first got them, you’re right! Great point. Break those boys in lol
[jsxe2xu] (score 2, diepte 0) I’ve never worn crocs but my neighbor swears by them too. Personally I love wearing Easy spirit thallows for like $45-$60 they are better than my special $250 walking shoes… best comfort and water resistant
[jsxfg3b] (score 2, diepte 0) Heck yeah.  I buy a fresh pair for every trip to DL.  I have no shame.  Long story short they saved me after days as Disney World now I won't got to DL without them.
[jsxju7r] (score 2, diepte 1) YOU CAN!!!!
[jsxkdum] (score 2, diepte 1 OP) Only if you’re ready for the Fashion Icon lifestyle
[jsxi7z3] (score 2, diepte 0) When I visit, I usually go for a 5 day hopper pass and spend all day in the parks opening to close. I only wear my crocs and have never had sore feet or back issues. I swear by them.
[jsxknlp] (score 2, diepte 1 OP) Amen!!
[jsxuv88] (score 2, diepte 0) I only wear crocs with socks when I go to Disney parks. Saved me from sore and stiff feet the following days.
[jszwk53] (score 2, diepte 1) My husband and I both have high arches, and we love our crocs, but there is zero heel support, and after a while in the park, especially standing in line, that really starts to hurt. Socks help, and not wearing them all day but as a half day relief shoe helps too.
[jsy7d0j] (score 2, diepte 2) It truly is
[jsy87ih] (score 2, diepte 0) teva sandals are awesome for the parks
[jsykwx8] (score 2, diepte 0) Do you want to know what's hilarious my husband and I did the same thing. We were in the park with matching outfits, and we had just finished riding grizzly bear rapids when the blister on my right foot popped, and I was like, I can't wear my vans. Mind you it was only like 1000am and we weren't going back so I ended up buying Haunted Mansion Crocs might of not have matched lol but hey it saved a trip out of the park.
[jsyvctq] (score 2, diepte 0) The pro move is to rent a locker for $7 bucks and bring sneakers, crocs or whatever you feel is most comfortable for you and switch mid day. It’s a great feeling to do that, since shoes offer different pressure points depending on the maker. Skechers are my “Go To” choice of walking around shoes at Disneyland. 🙌
[jszs7g8] (score 2, diepte 0) my husband, who is a cast member,  wears crocs on his shift.  they make black work crocs, saves his feet with all the walking he has to do !!
[jt33uor] (score 2, diepte 0) This trip wife wore crocs for 5 days at the park and never complained once. Second to last trip she wore regular shoes shes had that were broken in. Complained 4-5 times a day. Complained about footwear all the previous times we’ve gone. 

I don’t have footwear issues but I may have to get a pair for next time
[jt3klqg] (score 2, diepte 0) I wore mine back in April
[jt4vkim] (score 2, diepte 0) I became a croc convert Feb 2022 when I was in Disney World for 7 days of parks. The first two days my usual shoes failed me and I was in a lot of pain. Desperate I sent my wife out to buy “just whatever” crocs in my size 30 minutes before the store closed. I figured so many people wore them I would give it a shot.  

I was able to wear them for the next five full park days without issue. When I got home I bought a more basic white pair to go with more outfits 🤣
[jt759ec] (score 2, diepte 0) Anything broken in. I can't do crocs as my feet slide around in them too much and rub them raw if i wear them for too long. 
Reef sandals, nike waffle debut, or my platform vans are no issue at all.
[jsvjv80] (score 1, diepte 0) Hello! Your post has been removed because it looks like you’re asking for advice or have a question about the parks. Take a moment to read our FAQ and any pinned posts. If you have further questions you may ask in the weekly questions/advice thread or visit /r/DisneyPlanning.
#**If you believe that this is an error, **please wait 24 hours before messaging the mods**. We are on the subreddit multiple times a day to double check submissions**.
Thank you!

*I am a bot, and this action was performed automatically. Please [contact the moderators of this subreddit](/message/compose/?to=/r/Disneyland) if you have any questions or concerns.*
[jsw8skm] (score 1, diepte 0) I personally wear the Crocs “Santa Cruz” slip ons for casual wear and at Disney. 

Same benefits of regular crocs. Just a different style.
[jsy83gx] (score 1, diepte 1) time to get the fur lined crocs
[jsybge5] (score 1, diepte 3) awesome.  I love that for you
[jsyl7k0] (score 1, diepte 2) They're so wide that allow over pronators and supinators to move side to side. The strap doesn't help with that. I'm not sure why you're saying they offer support. The manufacturer says otherwise.
[jsxntax] (score 1, diepte 2) I had professional Crocs with arches for work. They don't make the model that worked for me anymore so I switched to Birkenstock clogs. I have the regular ones and a pair with replaceable insoles. For the parks I just rotate tennis shoes. There are so many breathable shoes now me feet never get hot.
[k0a55eu] (score 1, diepte 1) Sounds like u Need to size down, sounds like they are too big.
[k0b8upa] (score 1, diepte 2) Thanks, I have not tried that actually. I wear a size 12.5 (which Crocs doesn't make so I had tried the 13)
[k76a9ij] (score 1, diepte 3) I wear 13, had to try size 10 was closest fit, still most uncomfortable shoes on earth I don't get how people like them,barefoot on rocks feels better than these garbage things.
[jswz34l] (score 1, diepte 0) Crocs are a good option for a lot of people. Ngl I can’t make them work for me because I have quite narrow feet, but in the winter I do like wearing mine with socks when I’m just puttering around. And I always see people wearing crocs at the parks and I recommend them to people. 

For me, I am 100% a sandals person most of the time. For theme parks I’ll go waterproof, so my Sanuk yoga mats, chacos, tevas, and Birkenstocks (EVA if I want waterproof). I’ve walked more than 20 mi in *all* of them and I don’t get sore feet with any of them. Obvs people should do what works for them, but if anyone is looking for other options those are what work for me (obviously all broken in, but the Sanuks straight up don’t need to be broken in lol).
[jsy86km] (score 1, diepte 1) Yess finally someone says it, bought them just for my trip haha
[jsxktyt] (score 1, diepte 1 OP) I just looked these up. I had never seen or heard of them, but I remember seeing a ton of people wearing them last weekend. They look comfortable!
[jsxhb23] (score 1, diepte 0) This post is giving me confidence that maybe I too can wear crocs and socks in public!
[jsxjj03] (score 1, diepte 0) Crocs with socks is THE way to do Disney!!!
[jt0ndv6] (score 1, diepte 2) I get texture blisters too. Any texture / raised shaping at all on an insole area I get blisters along it.
[jsy9rvw] (score 1, diepte 0) Enjoy your croc tan, I wear socks with my crocs to avoid it.
[jszx572] (score 1, diepte 1) I have Disney crocs so the vent holes on top are Mickey shaped. I have yet to get little Mickey tans but it’ll be cute when I do!
[jsygcqi] (score 1, diepte 0) Team tevas. No way would I wear shoes that had to be worn with socks. This girl needs her grizzly river rapids 🤣
[jsygwn6] (score 1, diepte 0) My husband is a mountain climber. After summiting and getting down one time his feet were killing him because of his mountaineering boots. He still had a 12 mile hike out so he put on his crocs and he said they were awesome. Plus, they are lightweight enough that he didn’t mind hauling them up the mountain. I think they are pretty comfy, but definitely not for long without socks.
[jsygwni] (score 1, diepte 0) My mom and I swear my the Nike kawa sandals. We wear those sandals for hours. I would show change around noon from tennis shoes to sandals, but recently I just start my day in sandals with socks and then take off the socks as it gets warmer.
(8 reacties met lagere score weggelaten)

=== THREAD 1s5liof ===
SUBREDDIT: r/Disneyland
DATUM: 2026-03-28  SCORE: 675  REACTIES: 60
TITEL: Walt on the design of Disneyland: "I've been studying the way people move at museums and other entertainment places. Everybody's got tired feet. I don't want that to happen in this place."
POST (source_id=post):
I don't know why, but this strikes me as extra funny since I'm not sure my feet have ever felt as worn out as after we visit a Disney park.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[ocvia1a] (score 265, diepte 0) If you don’t rest your feet for at least one full lap of the Disneyland Railroad what are we even doing?
[ocvik6x] (score 175, diepte 0) I wonder what Walt would have thought an acceptable wait time was, because that gets to my feet way more than the walking.
[ocvgcga] (score 165, diepte 0) As I walk 14 miles in one day at Disneyland.
[ocvfc2k] (score 130, diepte 0) Can't have tired feet if your feet have been completely worn off, down to bloody nubs
[ocvqo4e] (score 78, diepte 1) First lap is for the nap. Second is for the ache.
[ocvg6i9] (score 73, diepte 0) To be fair, when he said this, the park was almost half the size it is now. (And that’s just Disneyland, not even taking into account DCA)
[ocvkuqy] (score 72, diepte 1) That’s the kicker. Prob OG park he may have been right. Then they added New Orleans, critter country, toon town, galaxy’s edge…
[ocvs1du] (score 62, diepte 1) That the neat part: there are pictures of the park when Walt was around and there are loooong cues for a lot of the rides.

I think a lot of people still get caught up in the marketing aspect of Walt himself. He was obviously thoughtful when designing the park, but there’s no way he didn’t want huge lines.
[ocvifyx] (score 61, diepte 1) Plus every bench wasn’t rope dropped by somebody’s grandma.
[ocvstfd] (score 36, diepte 2) No way? Think about it - what are people doing when they are in line? Nothing. What are people doing when they are out of line? Finding new ways to spend money. He seemed very focused on the customer experience from what I know of him. I can't imagine he'd want people's feet to hurt from standing in line for hours.
[ocvgqv3] (score 30, diepte 0) sleeping on great moments with mr lincoln was your first mistake
[ocvkua7] (score 30, diepte 0) I think the key point here is that back in 1955, Walt didn’t imagine that we’d be taking multiday trips to Disneyland and spending 3-5 days walking all around not only Disneyland, but DCA and Downtown Disney as well. When he built and opened the park, people drove in, spent a day there, and went home. And that was that.
[ocwh8nz] (score 28, diepte 2) i nap in the tiki room
[ocwbtb8] (score 17, diepte 3) Didn't he say something like 'if the line is longer than 15 minutes, there has to be entertainment' or am I going crazy
[ocvo6hc] (score 17, diepte 0) It’s not the walking so much as the standing in line for so long.
[ocwj9rv] (score 11, diepte 4) Definitely sounds like a Disneyism.
[ocvjgbz] (score 11, diepte 0) It’s always fun to look at my logged steps and how they rocket up during park visits. 
But honestly it doesn’t feel that bad walking. It’s the standing (in lines) that takes its toll.
[ocvim1f] (score 10, diepte 0) I’m literally dying halfway through day 1.
[ocvs1bz] (score 9, diepte 0) Too bad he didn’t think to include more places for people to SIT-
[ocw2gt4] (score 8, diepte 2) *queues
[ocvt8li] (score 7, diepte 0) Park was half the size it is now, lines for rides were shorter, and the train was meant to be a legitimate fast travel around the park. This quote worked, at a time
[ocw4bpp] (score 7, diepte 0) My plantar fasciitis says what …
[ocwdj5l] (score 7, diepte 0) The mass exodus of benches along pathways has absolutely knocked time how much time and money I spend in the park.

I’ve got nerve damage in the feet. I would 100% stay longer if I had more places to rest. More food, more merch. But no, way less seating than in the past. I miss the days the hub was completely surrounded by benches.
[ocwjt2s] (score 6, diepte 3) I feel like Lightning Lanes are a lowkey way of getting people to pay an entry fee *and* buy a type of ticket book ticket lol
[ocwlyh2] (score 6, diepte 0) This is the cumulative result of about four decades of poor planning\* and the disasters that were skip-the-line passes, Project Stardust, and "app integration". Compounding this issue is the budget cutting on transportation rides like the Disneyland Railroad and the Monorail, which results in fewer trains, slower operations, and unreasonable waits. Nowadays Disneyland is spread out and lacking in rest areas, and the long wait times and stupid apps have made it completely impractical to run your day as a normal free flowing path through the park.

\*"Poor Planning" here refers to the lack of balance in where new attractions, restaurants, and shows have been built. This really started with the additions of Splash Mountain and ToonTown, which both interfered with the hub-and-spoke layout of the park by creating dead-ends. Splash Mountain was a particular problem due to being such a huge draw that could only be reached by fighting past two of the most popular rides in the park. The issue with the Critter Country dead-end has been fixed, but the rest of the park is still composed heavily of clusters of major attractions with long or otherwise tedious walks in between. The removal of benches and the addition of skip-the-line passes and live wait time trackers made this problem a lot worse, because now people race to and from rides that are way too far apart, with nowhere to stop in between. Many of these problems are by design. The Defunctland video on FastPass outlines this better than I can.
[ocvi2x8] (score 5, diepte 1 OP) In my defense, it was closed when we visited!
[ocwjlzd] (score 5, diepte 4) He could have said, and probably did, but again: saying it as the face and image of Disney and then actually implementing it during the busiest times of his growing theme park are two very different things. Walt was the dreamer, but he also had people specifically for the business aspect of the parks. I promise you a lot of lines were longer than 15 mins and they did not all have entertainment (unless you count the elaborate queues, which might actually be what he was referring to).
[ocw7t6r] (score 5, diepte 1) I live up in LA, and that’s how I do it… but 8am-12am, on your feet all day, even every few years… it’s a lot. I’m exhausted by the end of the day and I don’t even have kids.
[ocvljay] (score 5, diepte 0) I average like 12 miles per day when visiting the parks.  Thats basically a half marathon every day lol
[ocvv4pb] (score 4, diepte 2) that was also the time of ticket books. 

At this point i wish they would bring those back
[ocw0rur] (score 4, diepte 0) This is not an ad but On Cloud shoes have completely taken away the pain for these trips for me
[ocwjpaw] (score 3, diepte 3) Ahhh thank you, I actually know this one, too lmao. Thanks for that, I’ll leave it as a reminder.
[ocw9v2m] (score 3, diepte 0) Thank goodness he didn’t live to see Epcot. 😂
[od1r6re] (score 2, diepte 2) What bench?
[od55rcl] (score 2, diepte 4) The lightning on the railroad scares me even when I’m awake
[ocwzmfe] (score 2, diepte 4) I don't think long lines are a measure of success, and I don't think Disney would think that either. But we'll never know what he would think of the modern Disney experience. So it's probably a fruitless discussion.
[od5hcou] (score 2, diepte 5) Yeah that’s the one.  Fastpass was great because you could ride a couple extra rides during your visit that day.  But it meant way fewer people were waiting in line than previously, and all those people trying to walk around at the same time (especially from land to land) caused huge amounts of gridlock on busy days.  Add parades and fireworks and 10,000 strollers and yikes.
[ocvuawp] (score 2, diepte 0) my feet feel most tired walking back to the car
[ocwbe4h] (score 2, diepte 0) Just got home from a three day trip and I kid you not, my feet are currently in my foot massager. So. Much. Pain.
[od221b8] (score 2, diepte 0) I was just at Disneyland and felt there could easily be way more places to sit..... I guess they used up all the available space with merchandise stores.
[od2pq8u] (score 2, diepte 0) Put. The. Goddamn. Benches. Back.
[od3iaey] (score 2, diepte 0) There used to be more benches.  They were removed for flow of people.  

Capitalism!  *jazz hands*
[ocvh25b] (score 1, diepte 0) Are there any stats around wait times during the early years of the park? 

We clock on average 22-24k steps a day at DL but obviously the park is bigger now and we don't always choose rides bases on proximity.
[od1amuz] (score 1, diepte 3) This.
[od54dsk] (score 1, diepte 3) Dafuq?

![gif](giphy|5xtDarE6xDVfXhudrVK)
[odqohkv] (score 1, diepte 2) That’s smart
[odqoeg6] (score 1, diepte 1) Same! Everytime I go to the wall so I can close my eyes for a power nap after my Dole Whip lol
[ocvxz9v] (score 1, diepte 3) They kinda figured that out already with fast passes and then figured out that people will pay for it too
[ocvyw8l] (score 1, diepte 4) Fast passes were not a thing when Walt Disney was alive.
[ocwj9rt] (score 1, diepte 3) For sure, but all of it with the intent of making money (obviously, that isn’t a negative imo; it *is* a business). What I’m getting at is that he wouldn’t be against the super long lines anyway because, well, that’s what a successful theme park looks like.

I do think that he wouldn’t agree with the current decision to cut live entertainment, though, as he would definitely see the value it brings.
[ocx6mst] (score 1, diepte 3) There’s a great YouTube about this but I’m not going to go find it at 1am.  Explains (among other things) that more people in line means you can fit more people into the park.  Every visitor walking around simultaneously means you have a problem, because nobody would be able to move.
[od4utke] (score 1, diepte 4 OP) I'll bet you're thinking of this excellent video from Defunctland!

https://www.youtube.com/watch?v=9yjZpBq1XBE
[od15z62] (score 1, diepte 3) sounds like they should have mobile backpack style “shops” to sell small merch, drinks, food right in the lines.

many parents would say yes.   

seems almost too easy
[ocx2pu5] (score 1, diepte 2) I doubt many of the original rides were people eaters. We know Peter Pan and Dumbo aren't for sure.
[ocvle4z] (score 1, diepte 0) The parks have gotten a lot bigger over the years
[ocvnzt5] (score 1, diepte 0) Disneyland is like double the size of Walt’s park and now we have DCA and ids a resort
[ocvxue6] (score 1, diepte 0) Wall-E chairs when?
[od6vefa] (score 1, diepte 1) Wore my on clouds all day yesterday. Was a great decision.
[ocwoo0j] (score 1, diepte 1) I just spent 17 hours at DL and DCA last Monday. Solo trip: from 7 am at security until midnight when I left after exiting my last ride.  No hotel break. What helped my feet was building in 3 long wine plus appetizer “lounge” breaks at noon (lamplight), 5 (Carthay), and 9 (cafe Orleans.)  I guess they served as my “bench” alternative and they were also my meals.
[ocwmay2] (score 1, diepte 0) Omg my new orthopedic Hokas needed deep therapy and spiritual healing after only 2 days at Dmk in October. I could barely walk back to the hotel. But most of the damage was standing in line, not walking. I love the parks deeply but that pain weighs heavily on my number of visits.
[oczcfgf] (score 1, diepte 0) Animation studio is a good nap place. Wish they hadn’t taken the benches
[od0n3yq] (score 1, diepte 0) Gotta remember, the parks as we know them now were not what Walt was envisioning. His major inspiration was the carousel at Griffin Park. A trip to Disneyland was supposed to be a chill outing.
[od0ohfn] (score 1, diepte 0) I always tell my friends that my favorite ride at the park is the park bench
[od0p08m] (score 1, diepte 0) Back in Walt’s day they didn’t use benches as pin trading locations & crowd control. (I know the pin trading is fixed/better now but still mad about it)
[od1fp5y] (score 1, diepte 0) I think he meant it metaphorically like they weren't inspired to push on and walk more than they've ever walked before to see and experience it all!
[od1mfst] (score 1, diepte 0) Just wait and see how much fatter the world has come in 70+ years
[od2u1nr] (score 1, diepte 0) just came back from DC and walked museums  and subways from 9 to 5 everyday. I was way more sore and walked out than Disney.
[od5pvmu] (score 1, diepte 0) Nah, I can walk fifteen miles in a day at Disneyland and be ready to go again in the morning. Any other place and I couldn't get up the next day
[od9yxwa] (score 1, diepte 0) Lmfao. To be fair he did try everything before he died. 


Horse drawn carriages, monorail, that one haunted car, the train, the people mover, the illusion that the castle is a short walk, river boat. 


Expansion just made a lot of dead ends and made the park unoptomized for walking. 


Toon town is a dead end, poohs corner is a dead end, galaxy edge is a spaced out u turn dead end, big thunder mountain you'll get lost trying to find it. 


The next expansion would probably be a use case as using the river as an actual port. You would need to expansion the train tracks to cut around galaxy edge. 

Then open a port where the river water tracks are for boat drop offs across the way.
[odd6hml] (score 1, diepte 1 OP) I support this take because I literally got lost trying to find Big Thunder Mountain when I visited Disneyland. That said, I found it a lot easier and much less frustrating to traverse Disneyland than the Magic Kingdom.

