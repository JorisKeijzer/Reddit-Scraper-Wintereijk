# Label-batch batch_0334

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
Schrijf het resultaat naar `batch_0334.labels.json` in dezelfde map, als JSON-lijst:
`[{"post_id": "...", "label": {...ThreadLabel...}}, ...]`, één item per thread
(5 threads: acrz8n, 1otyrb4, 63p6rh, su2fhv, ydj8xc).
Importeer daarna met: `python -m vocscraper import-labels`

=== THREAD acrz8n ===
SUBREDDIT: r/weddingplanning
DATUM: 2019-01-05  SCORE: 70  REACTIES: 37
TITEL: [Update] Cold Feet
POST (source_id=post):
Sorry I'm in mobile.

My fear were confirmed. From July to mid October FH engaged in a texting affair with a woman getting nude photos, encouraging more, discussing meeting up and describing sex with her   

She told him if she were marrying her boyfriend she wouldn't be sending nudes. She asked if he still plan on getting married. His reply "It's up in the air." He says he said that to just keep getting photos. She's on the other side of the country so a meet up wasn't likely but still discussed. He said he'd made it work if she did. He claims he said that to just keep her hopes up. 

Things have been great with us between October and tonight. We went through a lot and survived. But I am completely crushed. I gave him back the ring. I'm not sure what I should do. I feel so sad, mad, frustrated and hurt.

Edit: I have told him he needs to move out while I figure out what I want.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[edabbff] (score 135, diepte 0) You dont need him girl you are doing the right thing. Fuck him he will continue to do this. You need someone who loves AND respects you.
[edadwhk] (score 71, diepte 0) He went through a lot of talk to keep her sending nudes. Could he be doing the same to you, just to keep you in his life?? You deserve someone who you can trust fully and who isn’t gross and disrespectful to you. I’m so sorry this happened. No one can take this pain away from you. I hope you can soon see a future where you are in love with someone who deserves your love without a doubt.
[edawbb9] (score 37, diepte 2) You didn’t damage his image. He did that all on his own.
[edaborm] (score 35, diepte 0) I am so sorry first of all, that you are going through this. If I were you, I’d ask myself a few questions:
*Do I really feel in my heart that I can mentally and physically recover from this if we stay together?
*Am I/are we open to therapy if this relationship is still something I want to be involved in?

I can’t imagine what is going through your head and how difficult this must be. Don’t pressure yourself to stay in this relationship, no matter how far wedding planning has gone and whatever might be paid for already. No amount of money spent is worth staying for the hurt you’re going through.
[edatbx1] (score 26, diepte 1 OP) Thanks. I forgot what all happened when I woke and then it all came crushing back.
[edatfhd] (score 25, diepte 1 OP) So much talk. Months of it. I'm devastated.
[edaobez] (score 23, diepte 0) My best friend is married to someone who has been caught doing this exact shit multiple times since they got married (just 2 years ago). It did lead to her eventually finding out he had sex with someone else.  It’s devastating. Get away now. 

I’m so sorry, girl. You will get through this and you DESERVE BETTER.
[edaw8gz] (score 19, diepte 2) You have zero obligations to this loser. You know you deserve better than this. Don’t settle. You are worthy of someone who will be faithful to and honest with you.
[edae4nt] (score 15, diepte 0) Like everyone else, I'm so so so sorry. I've been through this too, and I know how easy it is to tell yourself that itll get better or to start feeling like everything else that's good in the relationship somehow makes up for this.

I know there are exceptions where this can be worked out, but in my opinion, I think you should leave him. You know that you're sad and hurt, but you really can't recognize how much this kind of thing hurts your self esteem until you get out of it. It's damaging. 

I do believe there are situations where you should really try to work on healing and getting back on the right track, particularly if you're already married or with kids. However, if there's a time for you to leave, it's now. It'll be even harder to leave if you do go through with the marriage and this happens again in a few years. And while it'll definitely hurt for a while, you'll eventually heal. That's harder to do if you stay in the relationship and pretend everything's okay. 

I know it's hard to see this some times, but there are better men out there and if you're patient you'll find one that will make you so glad you didn't waste your time with this one. No relationship is perfect, but I promise you'd rather marry someone that you argue with about leaving kitchen cabinets open than someone who hurts your self esteem and makes you feel constantly on edge and anxious. You don't have to feel that way, and you can be loved without that extra weight.

Again, I'm so sorry. Very few things are worse than finding out you've been betrayed by someone you loved. Just remember you don't need to lower your standards. A little heartache here is worth it if it means your self worth remains intact. You don't deserve this.
[edb35nq] (score 13, diepte 2) I think if you already had an incident that caused you to never fully trust him, and he's already violated any form of trust you might have rebuilt, you need to ask yourself if you want to spend your life with someone you can't trust.
[edatjuv] (score 12, diepte 2) Absolutely! You put your whole trust in this person you loved and you were building a life together. You’re grieving for what you had and what you saw yourself having in your joined future. I wish I could hug you and eat ice cream with you.
[edb0y6l] (score 11, diepte 7 OP) To hit him across the head with a frying pan.

Other than that, my first instinct says he'll do it again. My heart says the last few months have been great. I'm confused.
[edatljg] (score 10, diepte 1 OP) Sadly it's not the first time. The first time was a minor mishap. I forgave and I never fully trusted again.
[edazdwq] (score 9, diepte 0) Bullet dodged.
[edbsoz5] (score 9, diepte 2) >He has been apologizing to me non stop. Telling me he wants to fight for us. Begging me to not give up on him. Saying he has felt nothing but love from me for a while now and has felt the strength of our relationship. He says his actions were wrong and he isn't trying to justify them to me and he was 100% in the wrong.

Then why did he tell the girl to keep sending photos and that his marriage was "up in the air"?

Why did he do it in the first place, if he loves you so much and knows that it's wrong? If he's had an ongoing convo with this woman, it's not even a one-time dalliance, it's long term.

It sounds like he's able to *say* a lot. Nothing indicates that he can *do* the right thing.
[edblbuz] (score 9, diepte 0) You were getting cold feet because your instincts were correct. Ditch this asshole. Don’t ever compromise your love and self respect for someone who would do this. A few years from now you will see that getting exposed before you tied the knot and had a family was a bullet dodged. 

In the mean time, I am so sorry for what you’re going through.
[edaitmw] (score 8, diepte 0) I'm so sorry. I gave back my ex's ring for months before the wedding. Walking away was one if the hardest things I've ever done.
[edato92] (score 7, diepte 3 OP) I discovered it mid dinner and completely lost my appetite. I still feel like I want to throw up. This is the most awful thing I have ever felt
[edatdim] (score 6, diepte 1 OP) Thanks. I want to make it work but I feel like that's just obligation talking in my head.
[eddmwuv] (score 6, diepte 0) In response to some of your comments about the relationship going very well for the past few months- this very well could be because he was trying to subconsciously make up for what he had done. Even though you didn’t know, guilt was driving him to be a better partner, and that’s not what should make you be the best you can be. You should want to just be a good partner to someone all the time because you love them, you shouldn’t be thinking about what else is out there, and that’s what he was doing. When he was bored or frustrated or stressed or whatever he was, he was testing the waters to see what he could get away with, and doing things he shouldn’t have been doing.

Just because he has been a “new man” the last few months, doesn’t mean he will stay that way. What’s going to happen when you go through a rough patch (which all marriages inevitably do)? What’s going to happen if he travels for business? What’s going to happen if you had a kid and were busy and distracted by a baby? Your gut is telling you he will do this again because he has a history and has lied about it now. Don’t let his guilty conscious, and honeymoon phase for his guilt, trick you into thinking it will never happen again. If you still haven’t fully recovered the hurt and loss of trust from the last time this happened, it will only be worse this time. Trust is the basis of any healthy relationship. 

I’m not trying to tell you what to do, and I understand that relationship problems are not always black and white. But all you have to know is that you deserve better than you have been given, and if we’re to happen again- it would probably escalate to actual physical cheating. If that were to happen, wouldn’t you wish you moved on now instead of wasting precious time with someone who doesn’t value you the way you should be? I don’t doubt that this man loves you- but that doesn’t mean his actions can be excused and that doesn’t mean he hasn’t treated you like crap. You are not alone and you will find better.
[edal3up] (score 5, diepte 0) I'm so sorry this is happening to you. A long time ago I was engaged to someone who did similar things and the best thing you can do is get out of that relationship. I know how crushing this is but you deserve so much better and you will abdolutely find someone far better than this guy.
[edb0lug] (score 5, diepte 0) You need to move on. 

This behavior is not appropriate by any means and you are to good to let it slide. Value yourself. If you got back together, you would never forgive him. You would always wonder who he is texting, why he came home late, etc. 

I know it's significantly easier said than done but it's time to move on.
[edatgv1] (score 3, diepte 1 OP) I feel like I can't talk to anyone in person without damaging his image and I don't want to do that
[edatkch] (score 3, diepte 1 OP) It feels completely awful.
[edb01np] (score 3, diepte 1 OP) From mid October, when their communication ended, to last night our relationship has been at an all time high. We were working as a team, making decisions together and things were great. He told me that I have everything he could want and more and he couldn't ever imagine cheating. And he knew the signs and he'd talk to me before it went down that path.

Low and behold he's getting, and encouraging, nude photos from someone he wanted to fuck in the past. He's describing sex and how it would feel. I just feel sick to my stomach.

I really felt so strong in our relationship. I feel like a fool.
[edbdkru] (score 3, diepte 0) Trust is the single most important aspect of any relationship. Without it, you will never truly be happy, no matter what you tell yourself or what *he* tells you. You might have moments of happiness and be strong enough to move forward, but you will always have this scar and shadow of doubt. Sometimes trust can be rebuilt and a relationship can work with a scar, sometimes that shadow of doubt can be buried in the light of forgiveness and newfound devotion. But even so, every once in a while that shadow will resurface and you'll need to look at him and feel love and security in order to easily bury it again. 

You have to ask yourself if you think this man is capable of rebuilding trust with true devotion - if this isn't his first philandering, what is different about this time to make his promise of commitment real? Think really hard about what true happiness feels like for you.
[edcebu3] (score 3, diepte 0) This will only get worse if you get married
[edatjoi] (score 2, diepte 1 OP) Before him I had sworn to be single forever and was happy about it. I feel like that would be the same
[edayehq] (score 2, diepte 0) You did the right thing, as painful as it is right now. He doesn't deserve your love and trust, at least not in these current conditions. I'm proud of you for returning the ring. As someone who went through a bad long-term break-up, the only thing that helped was being surrounded by friends and family. Take time you need to grieve and be angry before you can consider reconciliation (which honestly I'd not be up for without some serious, serious counseling; if someone does that during what is supposed to be the happiest time in a couple's lifetime, what is going to happen when things get hard in your marriage?).
[edb08az] (score 2, diepte 3 OP) His texting was from end of July to mid October and has since ended
[edbdwql] (score 2, diepte 1 OP) His actions since he stopped talking to this other woman has been completely different. The first time was a PG version, and he bragged about me to her all the time.

This time a different woman and they were saying X rated things and her sending nudes. But since he stopped giving her energy and focused on us, he's been a new man. It feels so hard to wash that down the drain.

He has been apologizing to me non stop. Telling me he wants to fight for us. Begging me to not give up on him. Saying he has felt nothing but love from me for a while now and has felt the strength of our relationship. He says his actions were wrong and he isn't trying to justify them to me and he was 100% in the wrong.
[eddg04v] (score 1, diepte 2) Ultimately it's your choice and I hope you choose what's best for you. I hope your decision brings you happiness and peace of mind.
[edb0h2g] (score 1, diepte 5 OP) That is exactly what happened. He said he got carried away and realized it was wrong and felt he was in too deep. I told him if he has brought it to me when it happened and was honest we could have figured it out together.

He told me he is going to do everything he can to prove to me his love and commitment.
[edcd8ny] (score 1, diepte 9 OP) He told me that he woke up one day and asked himself what the fuck was he doing and then slowly ghosted in fear she'd out him to me
[edcd15k] (score 1, diepte 3 OP) His communication has ended with her back in October so he hasn't been asking for more. His actions since stopping have shown me how much he cares. He just had something off about him that caused me to question.
[edeg0q2] (score 1, diepte 0) Im so sorry you’re going through this.. thats heartbreaking.. thats terrible

=== THREAD 1otyrb4 ===
SUBREDDIT: r/weddingplanning
DATUM: 2025-11-11  SCORE: 33  REACTIES: 37
TITEL: wedding shoe dilemma
POST (source_id=post):
Hi all- having a formal wedding this spring. 



Already purchased my fairly formal satin-material-ish dress (attached photo here). 



But am struggling with shoes. I have, as I like to put it, medically bad feet.  Am in physical therapy because can't stop dislocating my ankles, knees, hip, etc. If I am not careful when I step my foot down, I end up in pain for the rest of the day. I also have entirely flat arches. 



Wearing small block heels made the day I got engaged a bit unbearable. Wearing flats always leaves my feet bleeding. Wearing regular heels I can only do for 1 hour before I can't stand the next day. So- I purchased combat boots and sole inserts. Am attaching a photo here of the combat boots. 



My dad called these shoes the ugliest thing he has ever seen. Will this dress and these shoes look awful together? Am just feeling quite nervous.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[no9q8c9] (score 105, diepte 0) Tbh unless your dress has a slit or something peoole don’t see much anyway. Go for comfort! You don’t want to be miserable
[no9vogs] (score 41, diepte 0) I have, not counting our first dance (that had a lift and a swirl), exactly one entire photo among a literal thousand pictures where my shoes are visible. I switched to sneakers immediately after said dance, underneath an outfit that showed my feet. No one cared. 

If your dad puts your look - and not even a look, just your shoes!! - above your literal health and wellbeing, I have some choice words for him.

Also, I actually think the shoes go pretty well with the dress color-wise! It's certainly a bold statement shoe for a wedding, in a good way. Go for comfort.
[no9ygvw] (score 22, diepte 0) If I were you I'd literally get white/beige orthopedic slippers with arch support. Get a bunch of pearls, glue them on, make them look cute. For the moments where the front of the shoe peaks while walking or dancing, it'll look like you're wearing flats. Imo much cuter than chunky boots
[noacvyj] (score 18, diepte 1) You can still kinda see your shoes when you walk as they will peak from under but if you’re in pain, it will show on your face. So go for comfort instead of how it looks. You want to be happy and comfy!
[no9pi3m] (score 13, diepte 0) You are going to look amazing! I love boots with dresses. This is a non issue. It is bizarre for your dad to care what’s on your feet. When everything has arrived, put it on, take a pic, then ask here and on /r/fashion for advice to make it blend better. People will see what choices to make to help it blend. Own it though. Boots are so powerful. Clomp around your wedding in all your comfortable glory. You don’t need to spare a single regret! This is the right choice for you and this random lady in the world is rooting for it!!!
[no9r2va] (score 12, diepte 0) is the dress tea length/cropped so that the boots are visible? because that’s honestly a vibe and i’m into it. 

if the shoes are just peeking out of a full length dress could you maybe do like a white leather chelsea boot? that could be a touch more polished with this (beautiful!!) gown. i found these: [Thursday Boots](https://thursdayboots.com/products/womens-high-standard-heel-white-leather?view=mlp&utm_source=google&utm_medium=g&utm_campaign=21765356073&utm_content=741608346601&nbt=nb%3Aadwords%3Ag%3A21765356073%3A185506128188%3A741608346601&nb_adtype=pla&nb_kwd=&nb_ti=pla-2445644717183&nb_mi=102426604&nb_pc=online&nb_pi=40352638140506-1&nb_ppi=2445644717183&nb_placement=&nb_li_ms=&nb_lp_ms=&nb_fii=&nb_ap=&nb_mt=&gad_source=1&gad_campaignid=21765356073&gbraid=0AAAAADlRb0lpH9H1BAiGvJS85I7y4z6P0&gclid=CjwKCAiA2svIBhB-EiwARWDPji2MM9rf-emIoQr9EbJ3GbQKZBS56cgYCDOb6PuAlC4y_4Czg_7nzxoCIWEQAvD_BwE)

either way, you’re going to be on your feet for basically your whole wedding, so don’t maim yourself!
[noafghs] (score 9, diepte 0) https://preview.redd.it/x76hr74a6n0g1.jpeg?width=1946&format=pjpg&auto=webp&s=fce6de2189fd246aced7875d9f7d42e291e2eb3b

I just got married on Nov 1 and agree that comfort is the most important thing! It’s your big day, wear what you love. I bought these ivory Cole Haan oxfords and they were amazing. Super lightweight and has a slight platform as well!
[noa15qp] (score 6, diepte 0) I had bright blue painted shoes and there is exactly one photo where they’re visible. You can see the toe of one of them walking back up the aisle. That’s it. Nobody cared (and I switched shoes after half an hour to some block heels I bought for 15 quid.)

Also, those shoes are SUCH a vibe! I love the idea of you having this gorgeous mikado gown and these bad boys hiding underneath. Plus you’re wearing these shoes for 8-10+ hours, you don’t want to be thinking about dislocating anything. And if it is a short gown, it’ll look cool af. Like someone else said, you can always try the full look once you have it.
[noa73t0] (score 6, diepte 0) You won’t see the shoes from your dress and also it’s YOUR day wear what makes you feel good
[no9yc3v] (score 5, diepte 0) Do you have a favourite colour? Could you do a coloured boot instead of white if you’re having trouble finding options? I’m doing a burgundy-magenta colour. 

[Austin Belle & Bloom boots](https://www.belleandbloom.com/products/austin-suede-ankle-boot-merlot?variant=40837497094229&country=AU&currency=AUD&utm_medium=product_sync&utm_source=google&utm_content=sag_organic&utm_campaign=sag_organic&tp_cid=19248886733&tp_id=641138850924&tp_pid=shopify_AU_6917076582485_40837497094229&tp_source=google&utm_source=google&utm_medium=cpc&utm_campaign=19248886733&utm_term=&utm_content=641138850924&gad_source=1&gad_campaignid=19248886733&gbraid=0AAAAADmIdhwH0Ls9vosgDrvDkwHzUPp7c&gclid=CjwKCAiA2svIBhB-EiwARWDPjiHT5555b82kQVm-TkFQ8-muTRv92FwK8Vhcc6K-AFV6O-kXhmdoPBoC694QAvD_BwE)
[nobnvmq] (score 3, diepte 1) Yeah, you can’t tell from any of my picture that I wore red heels. Go for comfort!
[noa9cle] (score 3, diepte 0) I can't imagine a world where you need to take anyone seriously who puts aesthetics (that I don't agree with, these shoes look sick as hell) over your not just comfort but medical safety. Do you.
[noa9mf1] (score 3, diepte 0) Ignore your dad. And really who says that  someone with medical issues‽ lWear the shoes. If needed, maybe you can do something to make them look more formal.
[noacjnk] (score 3, diepte 0) My husband and I did the Custom wedding 
 Converse! I chose the slightly taller platforms cause I could do blue bottoms and tongue. SO COMFY and my photographers rooms some pics of them. You can also add insoles to them.
[noai747] (score 3, diepte 0) Go for safety and comfort! Dad is going to be fine...your health and safety is way more important. 

If your creative why not replace the laces with sparkly ribbon or have someone decorate your shoes... 

You arent alone. Many brides wear sneakers under their dresses just to be comfortable all day.
[nob9lsj] (score 3, diepte 0) https://preview.redd.it/dl3k8yh2xn0g1.jpeg?width=1371&format=pjpg&auto=webp&s=3365de47b0483ac40c68c2ec450ab1d8dfdc347e

Wear what you want! Its your day!

We both wore the same converse on our wedding even tho no one saw my wifes shoes due to her long skirt 😅💖
[noabf4f] (score 2, diepte 0) Honestly I don’t think I’ve ever seen the bride’s shoes at any of the weddings I’ve been to. The dress will cover them up. At my own wedding, there’s probably one photo where you can see my heels. No one will notice, and if they do, no one will care. It’s your day!
[nobqaor] (score 2, diepte 0) The most important thing is your health and comfort. You should wear these boots if you will be the most comfortable on a day where you be on your feet for many hours. 

Any pain or discomfort will show in your face and that ruins “the look” more than any shoes could.

I think “combat boots” look so cool with a delicate dress. And honestly no one will see them under a long dress.

Don’t forget that many brides change into sneakers for the dancing. So what’s the difference here. Wear the boots with confidence and just smile at your father who literally is “not in your shoes.”
[nocnb2z] (score 2, diepte 0) I was a bridesmaid for one of my best friends recently. She got the most gorgeous sparkling heels to wear the day of, but since the path from the place we were getting ready to the actual ceremony was grass she had some flip flops on and the wedding coordinator was carrying her heels for her to change before walking down the isle. 
When it was time to change the shoes she was just like “f* that, these are more comfortable, I’m keeping them on”. Her dress was actually a bit similar to yours and I can tell you that absolutely nobody knew she was wearing flip flops. Not a single person. Even the groom only knew because she shoed it to him afterwards. 

That being said: wear whatever makes you comfortable! They can even be bedroom slippers, nobody is gonna know with that dress. And if anyone does notice: then what?! The most important thing is that you can enjoy your day with your new spouse and loved ones, and not be in pain during it or afterwards
[noadkxz] (score 1, diepte 1) This!
[no9xyh9] (score 1, diepte 0) Who cares with other people think! Being comfortable and happy on your own wedding day is so much more important. I think when I get married I will do the same. You can always mention on your invite that guests are allowed to wear whatever shoes/clothes are comfortable to them. I think many would be grateful :)
[noabn90] (score 1, diepte 0) I wore heels for my ceremony and photos and then switched into the crocs “Brooklyn 4u” sandals, honestly I wish I had just worn the crocs all day. No one could see my feet anyways 🤷‍♀️

If you really wanted you could have a pair of “cuter” shoes for your details photos and to fake putting on in your getting ready photos if you are doing that but I don’t think it’s an issue if you don’t
[noagudd] (score 1, diepte 0) I wore platform converse under my dress. I was comfortable and almost no one was able to see them!
[noak395] (score 1, diepte 0) Why not a pair of wedding converse? 👟
[noakx8z] (score 1, diepte 0) I wore platform Toms under my dress all day, best decision ever. My dress was a-line, floor length with a train and not a single person saw my feet all day. I was UBER comfy. Don't set yourself up for hours of misery when no one will be able to see your shoes 😍
[noaohuh] (score 1, diepte 0) I got $6 shoes from Walmart and had my friend who is a great artist paint them to match my flowers. They were perfect. Now, if you have foot issues, i would maybe get some better shoes that the cheap Walmart ones but there are tons of Etsy shops that will do them and make them custom!
[noap6ph] (score 1, diepte 0) If your dress is floor length you won't be able to see your shoes, so I say wear whatever footwear you want.
[noaxupp] (score 1, diepte 0) Wear what you want, if combat boots are your normal style then go with that. But if not- what’s wrong with sneakers? White wedding sneakers are super popular & available in a huge variety of styles (from bedazzled with pearls or stones to clean Air Force ones). I wore white leather sneakers with ribbon laces and was hugely grateful that I did.
[nob10pg] (score 1, diepte 0) I feel like you can find something that looks better than the combat boots and still meets your needs.
[nob2eds] (score 1, diepte 0) Are combat boots your normal vibe? I say go for it, if that's the case!  You can always paint flowers or something pretty on them, should it float your boat.
[nobm964] (score 1, diepte 0) I wore crocs with my beautiful Maggie Sottero dress
[nobzf3n] (score 1, diepte 0) Embrace the punk-ish look!!

Think a French twist with something like Pink’s hair in the photo. It’ll look classy, fun, unique, and tie in with the shoes wonderfully!

I think wearing shoes you can enjoy your day in is more important than your father’s opinion about them.  You will be beautiful. Don’t let your father tear down your excitement.

https://preview.redd.it/ekj8l3qgjo0g1.jpeg?width=671&format=pjpg&auto=webp&s=9d5501f57d90de3a1885dc710904a3d5216ee856
[noc2fus] (score 1, diepte 0) Tbh I wore three different shoes at my wedding: first was a black pair that I can walk in (disabilities make it hard), then for reception changed into black heel timberlands, then later in reception danced in my socks lol

You wear whatever the hell you want on your feet, nobody will care. And anyone who does, doesn’t matter
[noc7lez] (score 1, diepte 0) Funny story I had the most beautiful heels for the day and I wore them for pics and got married in crocs because they broke😂 no one saw my crocs and it was very comfy hahahahahaa go for comfort!
[noczi90] (score 1, diepte 0) I have really bad foot problems & they're nowhere near what you've described. I'm so sorry you have to live with such awful complications in your life. Please wear the boots if that's what will allow you to enjoy your day in comfort. That's all that matters. They may be ugly to your dad but if you can be pain- & injury-free, they're the most beautiful shoes in the world.
[nof2i1w] (score 1, diepte 0) I agree with him when it comes to wedding attire but it is your wedding so do what makes you happy
[nog078i] (score 1, diepte 0) It’s your day wear what makes you feel comfortable. You see all kinda boot and sneakers with wedding dresses these days and it’s personal style. Don’t be in pain !!

=== THREAD 63p6rh ===
SUBREDDIT: r/weddingplanning
DATUM: 2017-04-05  SCORE: 38  REACTIES: 37
TITEL: bridesmaids ignored shoe request [vent]
POST (source_id=post):
Last night at my wedding rehearsal I found out that two of my bridesmaids have ignored the request that they choose shoes that are either black or silver. Other than the colour, they could choose heels, wedges, pumps, flats, whatever they wanted.
BM#3 has chosen 6 inch nude heels.
BM#2 has chosen gold sparkly heels.
MOH has chosen black flats. Thank god for MOH.

As it is now 2 days before the wedding, I've chosen not to tell them to go get different shoes. I promised myself early on I wouldn't become a bridezilla, and I'm proud to have stuck to that vow.

But my feelings are still... hurt? Disappointed? I never thought I'd be so affected by shoes. It also doesn't help that DFH is outraged on my behalf, and keeps telling me to tell them the shoes are not acceptable.
I know weddit will probably understand my feelings on this. I can't express what I'm feeling to my BM's so I'm venting here. It also doesn't help that pregnancy is probably affecting my emotions around this. I just feel so ignored by my bridesmaids... am I being ridiculous?

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[dfvxfke] (score 50, diepte 0) Who doesn't have a pair of black shoes just lying around anyway? I have like, three pairs of black strappy sandals just because black is good with everything.

I'm half tempted to tell you to get Old Navy flip flops and tell them they can either chose their own black shoes or wear the flip flops. But honestly I don't know if it's worth doing anything over - nonetheless I don't think you're ridiculous. It's not like you picked a specific color, you literally picked the most neutral of all colors and gave them free reign in that color family.
[dfvz9ii] (score 22, diepte 1 OP) I think they've deliberately left it till two days before the wedding to tell me, knowing I won't make them a) potentially spend more money and b) rush to fix it two days before the event.
Maybe that's not being fair to them... maybe they just genuinely forgot I said black or silver. But I honestly thought it wouldn't be a big deal; I paid for their dresses, their jewellery, their hair pieces, their make up and their hair. The only thing that they had to spend money on - if they WANTED to buy new - was on shoes. Both of them went out and bought these heels. MOH chose a nice pair of black flats she already had.
[dfw03rl] (score 20, diepte 2) They're taking advantage of you, and I'm so sorry your bridesmaids would do that to you. If their intention is to stand out, is there an option to ask them to wear black or silver/gray shoes for the photos/ceremony then switch to whatever they want for the party? They must have *something* in that color family. Or seriously, cheap flip flops, at least for the photos. No one will notice under floor length gowns, but sparkly gold heels sticking out under the hem will be noticeable.
[dfw3nb2] (score 17, diepte 4) It doesn't make sense. Either your friends are being deliberately obtuse, in which case *tell your maid of honor and have her sort it out with them*, or (perhaps more likely) they really don't think it's a big deal because you told them about colors once and then didn't say anything when you found out what shoes they decided on.    
I would be *horrified* if I offhandedly chose shoes to go with a floor length dress that ended up causing my friend as much hurt as this appears to be causing you. It is *not* a big deal to ask them to find something different (better yet have your moh ask them) two days before. Or a day before. Or anytime before they arrive to get ready. Let them know they are welcome to wear whatever they want to the reception but you'd like the pictures to be uniform in that regard and to please find some sliver or black shoes for the ceremony.    
It's not inherently a big deal (no one in the history of anyone pays attention to bridesmaids' shoes) but if it matters to you, that's important enough, and it's an easy enough fix!
[dfw6987] (score 16, diepte 2) Let her pull them into line, they kinda deserve it.
[dfvwblb] (score 14, diepte 0) You're not being ridiculous at all. In fact, you gave them quite a bit of free range with being able to choose the *type* of shoe. I probably would've gone off (or my MOH - my little sister - would have done it for me).
[dfw5k6a] (score 9, diepte 0) I'm sure they wouldn't want you to feel hurt or ignored, so maybe (and I mean this in a reassuring way) you shouldn't read that much into it. Maybe you should talk to them, it might make you feel better. I assume they would apologize and feel terrible that they'd affected you so much, even if (for some bizarre reason) they didn't have ready access to black or silver shoes to fix the actual issue. I hope you feel better!
[dfvy5tw] (score 8, diepte 0) What length are the dresses? 

If I were you I would be pissed. You gave them TWO color options and basically said any type shoe..
[dfvzces] (score 7, diepte 1 OP) I haven't told my MOH about the shoe snaffu just yet. I'll tell her today, and she probably will want to pull them into line but I just don't see the point with 2 days to go. I just needed to vent my upset.
[dfw1czz] (score 6, diepte 3 OP) I'm sorry that they're doing this too. I'm just trying to let it go at this point, I don't want to upset them by letting them know they've upset me.., does that make sense? Maybe not...
[dfwqjru] (score 5, diepte 2) >  I paid for their dresses, their jewellery, their hair pieces, their make up and their hair.

Uhhh then they sound like bridesmaid-zillas. WTF? Shoes are like $30.
[dfvyzde] (score 5, diepte 1 OP) It's supposed to be a floor length evening dress, but now these two bridesmaids dresses will hang a good 2 inches off the ground.
[dfwlr9l] (score 5, diepte 4) I would tell them to go get some $10 flats at friggin Walmart. You paid for their dresses and everything, the least they can do is wear appropriate footwear
[dfw1ig4] (score 5, diepte 3 OP) I wore a horrible dress for my friends wedding, I called it the vagina dress in my mind. It was a lovely shade of pink, which looks horrible on me, and it had folds in the front which looked like the flaps of a vagina. I wore it without complaint, even though I looked disgusting in it, because my best friend asked me to. I also put up with horrible make up and a disgusting hair do. I bore it all without complaint, vowing to myself that I would just make sure that none of my bridesmaids would have a complaint about their hair, make up, or outfits on my wedding day.
[dfwboh0] (score 5, diepte 0) That's really not cool. If I can buy dyed-to-match periwinkle blue pumps to be a bridesmaid, they could have found black shoes.
[dfwjpsh] (score 4, diepte 2) Why would they pick to do that? I've never seen a long dress with that much gap look good.
[dfw49b0] (score 4, diepte 0) Not a bridezilla. They will throw off pictures because their feet will become a focal point. Especially next to your dress if either stand next to you. I agree that you should tell them they will either wear cheap dollar store shoes or go out and buy pretty shoes in the color specified. Thats not ok at all.

Thats like someone saying "Light blue dresses and cute pink shoes because the theme is Cotton Candy or Candy Land etc" and they go buy black shoes. Thats not cool
[dfvy5ph] (score 3, diepte 0) I'm afraid of something like this happening. I've told my bridesmaids no gold shoes or jewelry, and no crazy lime green or highlighter yellow sort of colors for anything otherwise whatever. I'm pretty sure at least one is going to go against my wishes.
[dfvz2l0] (score 3, diepte 1 OP) It's unfortunate that they either don't care or don't think it matters... but on this day, everything matters. I'm taking a deep breath and trying to let it go...
[dfwjr0m] (score 3, diepte 3 OP) Your guess is as good as mine! I loved that they were floor length, they're lovely dresses and the girls look stunning in them. Now there's going to be one girl with a floor length gown and two hanging a couple inches above. Gonna look weird. I might ask the photographer to avoid shots that show the hemlines...
[dfvyp1y] (score 3, diepte 0) You can always just ask politely now and say if you could please get this type of shoe. They don't have to buy it. They can wear an old pair, or borrow a pair.
[dfvzeb9] (score 3, diepte 1 OP) I could, but I'm scared of ugly pregnancy emotions making me sound like a horrible person. I just needed to vent in a safe place.
[dfw0peb] (score 3, diepte 2) Aww, fair enough. 

I'm the type of bridesmaid that you could dress me up in a bright orange tutu with purple heels and I would wear it LOL, so I cannot understand why they just won't get some simple shoes!
[dfx1kzd] (score 3, diepte 5 OP) Lol no saint, just love my bestie to death. And as for paying for everything for them, I knew that their financial positions are not as well off as mine at this point in time.
[dfwomev] (score 2, diepte 1) This. It's not like OP requested some obscure pair of shoes and a bridesmaid was like "Sorry, all I can do is either nude or black because of $$." She legit asked for something that is in most people's closets.
[dfvzs5k] (score 2, diepte 2) That's really all you can do. Though I would/will be petty and say something about the shoes not looking cohesive, or something along those lines when everyone is getting ready.
[dfxanbx] (score 2, diepte 4) Maybe tell them to go barefoot during the formal photos? Tell them it's because you want all of the dresses touching the ground in the pictures.
[dfwvsbk] (score 2, diepte 4) You pay for your bridesmaids dresses, makeup, etc. AND you wear a vagina dress with no complaints to the bride?? I'm pretty sure you're actually a saint
[dfvzowv] (score 2, diepte 0) Ack I'm so sorry!  You are handling it much better than I think I would!
[dfw8jgr] (score 2, diepte 0) My passive aggressive ass would ask, "Is there any reason you chose to NOT go with the shoe colors I asked you to?"
[dfwo7av] (score 2, diepte 0) MY MOH did the same thing to me, although I'm still a month away from D-Day. I wanted silver shoes, and even told her where she could buy them from. 

She kept sending me pictures of nude / pink shoes (my colours are pink, her dress is pink) that she liked more. 

She eventually went and got a pair of pink and nude shoes for the wedding. I just left it.
[dfwvklp] (score 2, diepte 0) That's frustrating! Especially since you gave them a wide variety of options. The nude heels, I would be annoyed but ultimately let it go (6 inches though?? Ouch! You couldn't pay me to wear 6 inch heels) but the SPARKLY GOLD HEELS? Is she the type that wants to be the center of attention? That's what it would comes across as to me!
[dfw1089] (score 1, diepte 1 OP) I'm well practiced at hiding my emotions. Usually my close friends can tell that I'm upset, but I'm putting it down to that they're really excited about the wedding that they haven't picked up on it. I'm handling it well externally, but internally I'm a mess. I'm trying to remind myself that there are bigger issues and more important things than the colour of shoes at a wedding.
[dfwaimr] (score 1, diepte 1 OP) Thank you, I'm starting to. I think I just needed to vent and reassurance that I wasn't crazy to feel the way I feel. It's hard to judge if I'm being an unreasonable person because of preggo hormones at the moment.
[dfx1nc6] (score 1, diepte 0 OP) Lol it can be a lot depending on your financial situation.
[dfx1q2q] (score 1, diepte 0 OP) I feel you.
[dfx1xp5] (score 1, diepte 0 OP) The girl in the 6 inch heels is young, and very short. I think that's why she's gone for such high heels. My only comment to her was to make sure she was comfortable in them as she would have to wear them all night, or to pack an extra pair of comfy shoes in case her feet get sore.
Actually, it's completely surprising that she's gone for sparkly gold, and a complete surprise she's gone for heels - she doesn't typically want to stand out, she's a bit of a tomboy and I've never seen her in heels before!

=== THREAD su2fhv ===
SUBREDDIT: r/gout
DATUM: 2022-02-16  SCORE: 18  REACTIES: 37
TITEL: Does gout ever switch feet? I feel like I’m just getting over pain in my left foot and now it’s switching to my right ankle. Any experience ?
POST (source_id=post):
(geen tekst)

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[hx7d217] (score 25, diepte 0) Oh hell yes,too much experience. That shit jumps around all over the place. Toes,ankles,elbows,knees. It fucking sucks for sure
[hx7l8a1] (score 9, diepte 1) Couldn't have said any better than this right here. Gout sucks.
[hx7ji41] (score 9, diepte 0) I can't say for sure, but I have had situations where there is gout pain in my right foot, so I am putting 100% of my weight on my left foot. After a week or so when my right foot stops hurting,  my left foot starts to hurt from putting all the weight on it for a week.
[hx7hrmf] (score 6, diepte 0) Yes, gout can move around because the urate deposits often are in multiple locations; flares can hit any of them.
[hx7szz5] (score 6, diepte 0) Drink absolutely shit loads of water
[hx9xy31] (score 3, diepte 1) Feel you
[hx7vusl] (score 3, diepte 0) Yes it does.

My last big flare in January 17 started in my right foot (arch, inside) but jumped over to the left foot the next day. My right foot, terrifyingly painful the day before, was perfectly fine the next day.
It stayed in my left foot until march.
[hx981o6] (score 2, diepte 1) THIS is the answer
[hxab2oc] (score 2, diepte 1) Ever had hips? 

I just had it on the right side, currently affecting my right knee even a couple of months later. I can't bend down to put on right socks and shoes.
[hxarm1m] (score 2, diepte 2) Ouch!! No hips,yet!! Sounds terrible man
[hxegafh] (score 2, diepte 3) Wouldn't wish this on my mortal enemy
[hxk8070] (score 2, diepte 1) Agreed.   Literally dealing with it now
[hx7mcvo] (score 2, diepte 0) Mine does.  Either foot and different locations.
[hx7ob5r] (score 2, diepte 0) Mine did. 

I had both feet and both knees over the years.
[hx7r7tq] (score 2, diepte 0) Yup. Switches a lot for me
[hx8seyp] (score 2, diepte 1) See, I do that, and I have to get up to the bathroom and every time I have to move my elevated foot to the floor it hurts 100x worse.

Took the colchicine, so I feel a little better, but how long does it take effect?  I remember last time (the first time) I felt better in a shorter period of time.  I also had stronger pain meds then.
[hxaevht] (score 2, diepte 2) Colchicine takes several hours if not more to really kick in, ideally you take it at the start and then it somewhat stops the development of severe gout
[hx8ijjt] (score 2, diepte 0) Sometimes this shit starts under my feet!
[hxc1co7] (score 2, diepte 0) Yes.
[hxawpow] (score 1, diepte 3) A day later and I am noticing more improvement... I was able to sleep much more last night.  Hopefully by tomorrow I'll be able to get back to work (I have to stand and go up and down stairs for my job).

For some reason I thought that the colchicine worked faster two years ago, but I guess it was the pain meds that were higher strength.  Either way, I'm going to a rheumatologist when this is done to get a home supply of colchicine and a subscription to allopurinol.
[hx7zmzg] (score 1, diepte 0) Yup! I hate it, it moves around.
[hx80nf1] (score 1, diepte 0) Yes.  My first attack was on my left foot big toe.  Since then almost every other one has been my right foot big toe and occasionally related creakiness in my left foot at the ankle (thank god no real ankle attack though).
[hx82h23] (score 1, diepte 0) I’ve had it jump from foot to foot to knee to foot back to knee etc..
[hx8a8u2] (score 1, diepte 0) Yes!

Been there, done that and have and have the tshirt!
[hx8b0ss] (score 1, diepte 0) Switches all kinds of joints
[hx8b24j] (score 1, diepte 0) Mine does
[hx8jgoz] (score 1, diepte 0) Everywhere. I know when I get it in one foot, eventually it will move to the other so my relief will be temporary.
[hx8ym8p] (score 1, diepte 0) Yep, had this recently. I was just getting over a bout in my right foot and woke up feeling we all know in my left.
[hx96m6a] (score 1, diepte 0) Definitely I just had gout in my right toe then mid foot then locked up my ankle... Then hurt my knee somehow was the size of a watermelon... Started to go away in my right foot then attacked my left toe!! Then left mid foot then left ankle... Right knee healed then all of a sudden my left knee is full of fluid!!! Have been in bed since December 15th... Gout in feet is gone now but my knee is jacked up bad still...
[hx9e254] (score 1, diepte 0) Mine did.  Both big toes, both heels, and both outer sides of my feet.
[hx9t50m] (score 1, diepte 0) It ping pongs all over the place. Sucks when it feels like it is starting to go away, then I notice my knee feeling a little stiff. 

Right now it is in the ankle and big toe of my right foot. Shit suuuucks
[hx9wkuk] (score 1, diepte 0) Yes and it SUCKS
[hx9y10m] (score 1, diepte 0) Yes it does . I've had gout for more than a decade . Not once do I remember having it on my big toe!
[hxanmrd] (score 1, diepte 0) Mine can change feet overnight
[hxbh0yp] (score 1, diepte 0) Yes, it flip flopped from my right big toe to my left big toe for no rhyme or reason at all. It was so frustrating at the time, but I finally got my gout under control with my diet and losing a few pounds. Good luck!
[hybnu0w] (score 1, diepte 0) Gout is very painful. Please seek [medical treatment](https://gouteducation.org/what-is-gout/gout-treatment/) if you need are in constant pain. It can lead to other conditions as well if not treated. [Find a gout specialist in your area](https://gouteducation.org/gsn/).
[i14yzi4] (score 1, diepte 0) It switches to feet and joints overnight
[ijb1bk7] (score 1, diepte 0) Oh no, came here looking for this and I found it 😭 I’ve had gout in my right toe ONLY for past 5-6 years and just last night my left ankle is aching. Don’t remember tweaking it from working out or anything and really scared it’s gout 😭😭😭
[ki5vsxx] (score 1, diepte 0) I am dealing with this right now. Full blown left foot flare up. Started at the bottom of my foot and moved to toe. As I’m healing and pretty much pain free my right foot ball of foot and pinky toe have been aching.
[l1nk5q2] (score 1, diepte 0) 100% yes. Just like the kids song "Head, and shoulders, knees and toes (knees and toes)!..."
[mw2gom4] (score 1, diepte 0) First time feeling it switch to my other foot.  After it resolved with colchine, it started back up again in my regular foot, and been 3 days without resolution. 

All the while I was sick and had fallen on a cactus with fire ants while mountain biking in Costa Rica. I’m thinking the cactus needling and fire ant venom had somehow made gout flares more frequent and severe.  Fire ant venom was surely what made me ill as I’m sure my immune system was compromised.
[n3fcmah] (score 1, diepte 0) Dealing with gout now. ,started in right. Big toe now it's switching to the left 🤦🏾
[nmx2xiu] (score 1, diepte 0) Suggestions on what to do about the pain. It is excruciating at night. On Allopurinol and Colchicine. Then doc prescribed steroids for the inflammation and that helped but then it jumped to the other foot and now is in the mid foot. Feels like my foot is smashed and I get no relief until morning. When will it stop??

=== THREAD ydj8xc ===
SUBREDDIT: r/gout
DATUM: 2022-10-25  SCORE: 12  REACTIES: 37
TITEL: My pain occurs at the top of my right foot and progress down along the outside of my foot. It feels like my foot is broken but it’s not needle like or in my big toe. Has anyone else here been diagnosed with gout where the location is not on the big toe and not needle like?
POST (source_id=post):
(geen tekst)

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[itsjsb9] (score 8, diepte 0) I get it in either foot, but in the middle of my foot/top, to the outer edge - just like you've described. It fucking sucks. Can't rest your foot on its side, pointing your toes up when you lay down is painful under the weight of your own damn foot. Putting weight on it hurts, taking weight off it hurts.

Get yourself on Allo if you aren't already!
[itsi36z] (score 3, diepte 0) Yeah it sucks big time I've gone from big toe to whole foot,to ankle to knee. Know I have it in the elbow and I want it amputated it's bloody terrible
[itsi9sk] (score 3, diepte 0) Yes, knee and Achilles heel. Knee pain was diagnosed as “runners knee” but I am 99% certain it was dehydration/GOUT.

when in doubt…it is Gout!
Drink water! Strive for a gallon each day.
[itudwfo] (score 3, diepte 4) Active Army, Ft Jackson SC.
I am a very fit 52 YO male, runner, 34 year vet.
I went in this summer for knee pain. X-rays showed no damage so it was diagnosed as “runners knee”. I was bummed. Running my 4th marathon this weekend.

Took time off training, stretched, strengthened…no issues! Then after a couple of 11+ mile runs…I  did a 14 miler. No pain but I noticed i had not peed but once after my run. I hydrated but not enough. Knee was swollen and stiff over the next 3 days. I’m convinced it was gout. Now I am very conscious of my hydration. 600ml at wake-up, and at least 5 more 600ml servings the rest of the day. I eat a banana to help with electrolytes…as well as drinking Gatorade during runs. Eat as healthy as I can…eat the rainbow ( fruits and veggies).

It’s often tough to diagnose gout when the individual is not healthy looking. It effects mostly obese, older folks but anyone can get it. I’m big but very active.

I am on 300mg allo and colichise (wrong spelling)
[itufsod] (score 3, diepte 0) Prior to getting stable on meds, mine always presented as either strained Achilles tendon or low ankle sprain. For the longest time misdiagnosed as recurrent tendonitis, but allopurinol and probenecid got uric acid levels under control and haven't had a flare in years.
[itubnx2] (score 2, diepte 1) In the heel where it meets the ankle or are you talking base of the calcaneus and tendon?
[itulmzl] (score 2, diepte 6) I don’t know that catching a flare is all that important, as UA can be high,normal or even low, then. If you have a UA of 7, and symptoms, I’d press them for allo. 7 mos, now. Changed my life.
[itsncwj] (score 2, diepte 1 OP) Thanks I’m on Allopurinol. Have been since February then just had another flare this week though it wasn’t severe. Ugh.
[itsxeci] (score 2, diepte 0) Oh, I thought I was the only one. When I had it, 2 months ago, I thought it was due to tennis which I played the day before. Been hearing that gout usually will hit your joints area (especially big toes), but I ignored it and moved on with my life. The next day, it got worst and I went to the doctor. That's when my life changed. Gout positive, 11.26mg/dL.

The second flare (a few days ago) started in the same area too but later with some bonus addition, all around my joints. Fun! From my fingers to my elbows, all the way to my feet. They were very stiff. And yes, I am on allopurinol as advised by my pharmacist.
[itt40h1] (score 2, diepte 0) I typically get it on my ankles but I haven’t had one since the beginning of the year due to allopurinol
[itt42br] (score 2, diepte 0) Inside heel always. Skin will be reddish and warm. And bloody painful to move.
[itt87tz] (score 2, diepte 0) Absolutely! Currently having a flare there right now (allo-induced). It seems like over the years I got progressively more prone to this spot. Like someone else mentioned; it’s kind of like the top of the foot out more towards the pinky toe side. So annoying!
[itu8cn0] (score 2, diepte 0) I posted last week about this side of foot pain, completely get it. It's not gout like at all. No needling pain, just as you've described just feels like a fracture with weight on it, but is basically fine otherwise, unless i flex my foot away from my body, then it aches. It usually comes quickly and for me disappears much quicker than toe gout. I also have never had it at the same time as the toe. 

It's not a traditional gout symptom and had me doubting if it was anything to do with gout but this is why I use reddit!!
[itucjnc] (score 2, diepte 0) Yep. Basically in upper arch and ankles. I’ve never had it in the big toe. Now that I’m on allo if it tries to creep up on me (normally due to dehydration along with some excessive bourbon drinking and sugar consumption), it presents as a dull ache in the arch and/or ankle and I can knock it out with indomethacin and water before it gets bad.
[iwz9oyy] (score 2, diepte 2) Nope, never really.
[ituhizp] (score 2, diepte 0) Same here… got my very first flare 3 weeks ago at the big toe and after a week in I will randomly get pain on the top of the foot but it goes away in a day but comes back after few days again…

Not on allo but following diet with drinking lots of water…
[itv3tq8] (score 2, diepte 0) Yes. I call it stage 2. No longer big toe but larger joints. Knee, ankle, elbow, hand. Just had a combo attack, right knee and left ankle simultaneously. Hurt like a MFer but fast action at the start of the flare up reduced the totality of the attack. Prednisone plus colchicine for 24 hours took care of it. The trick is to medicate early. The longer you wait, the longer it takes to break up the crystals. This works for me and gout affects everyone differently so you need to find what works best for you.
[itucqsn] (score 1, diepte 2) Where heel and ankle meet. Not low near heel…higher up. Told it was a “bug bite”.
[itud1ro] (score 1, diepte 3) Wow, there are some really bad doctors out there.
[ituhl67] (score 1, diepte 5) Yeah, it's crazy who it can effect. My uncle has it and he's a cross country cycler and racer. Super lean and super athletic (though, in retrospect, he does enjoy martinis and shellfish a bit much for his own good?).

I'm 36, pretty active (yoga, martial arts, lifting), but a little overweigh. I'm in a diagnosis spiral trying to catch a flare up in the act for my doc. My first doc said I was a "medical anomaly" from all my foot pain, but I went to an Ortho and he ordered labs right away. UA was around 7 so now I'm following up with them in a few months or if I catch a flare in the act.
[itulzw0] (score 1, diepte 7) There is the possibility of false positives or inaccurate UA readings. Only my UA was high, none of the other inflammatory indicators were outside of normal ranges. The Rheumatologist my Ortho referred me to wanted me to experiment with diet and a few lifestyle changes first and check in after a couple months. That, or if I have a flare up, come in to confirm the gout diagnosis w/ ultrasound or drawing fluids.  I respect the approach and I haven't had any symptoms for the last couple months.
[itun1y4] (score 1, diepte 8) That’s good. You have to trust your docs, but I also had very bad right side of foot pain (also toe and knee on other occasions). Walkable only by putting all my weight on the inside of the foot. I believe there is a “chronic” gout too: Not a flare, not agony. Just mild to moderate discomfort across a wide area, like the whole foot. Supporting this, the overall size of my right foot and ankle has decreased by maybe 10% since starting 100 of allo, and is now the same size as the left, with the same defined veins and tendons as the left.
[itskhag] (score 1, diepte 0) Could be Cuboid Syndrome.
[itso48j] (score 1, diepte 1 OP) Interesting. Never heard of that. Thanks.
[itsunvd] (score 1, diepte 0) Yes, I’ve had it in my knee, but primarily in my ankle and most recently down the outside of my foot.
[ittkph2] (score 1, diepte 0) Yes.
[ittnly7] (score 1, diepte 0) I've got it currently in both knees and ankle. wouldn't wish this pain on anyone😰 I've also had it on my hip joint as well.😮‍💨
[ittur64] (score 1, diepte 0) Yeah. For me the pain “travels”.
But the most common area of inflammation is the transition between tarsal and metatarsal area…
[itu5yh1] (score 1, diepte 0) I get it there too but the worst was my ankle.
[itxfwpu] (score 1, diepte 1 OP) Thsnks
[itx58mr] (score 1, diepte 1 OP) Thanks!
[iwp9lih] (score 1, diepte 1 OP) I’m having similar pain in ankle/Achilles. It feels like it’s sprained as you said. Did you ever feel a pop or hear your ankle crack?
[itx54tk] (score 1, diepte 1 OP) Thanks!
[itx9520] (score 1, diepte 1) whats going to be stage 3? I was afraid to ask but I did, thanks for the answer
[itxa659] (score 1, diepte 2) Not looking forward to that.
[itvp15h] (score 1, diepte 0) Oddly enough, only my first attack was in my big toe. Ever since then it has decided to move around my body, but it seems to really enjoy attacking the tops of my feet, my Achilles, or the absolute worst: my knees.
[itwecio] (score 1, diepte 0) Top and out of foot for past two years and more recently left ankle after I rolled it helping my in-laws love house. Started Allo 2 days ago, hoping they will be a thing of the past now!
[itxjk9p] (score 1, diepte 0) Yes this is where it would hit me prior to my first big toe flare and official diagnosis. In hindsight it made sense, as the dull throbbing persistent ache felt the exact same. It sucks. Definitely thought it was a sprain but did nothing to cause a sprain.
[iudl5ls] (score 1, diepte 0) I'm 34 and I've had gout in almost all of my lower extremity joints on both sides (big toe, ankle, upper part of foot, knee, even had it in my elbow an fingers).

