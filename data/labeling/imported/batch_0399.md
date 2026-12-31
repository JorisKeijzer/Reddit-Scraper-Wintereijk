# Label-batch batch_0399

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
Schrijf het resultaat naar `batch_0399.labels.json` in dezelfde map, als JSON-lijst:
`[{"post_id": "...", "label": {...ThreadLabel...}}, ...]`, één item per thread
(3 threads: 7095ic, 1pshjn9, 1ma3x9r).
Importeer daarna met: `python -m vocscraper import-labels`

=== THREAD 7095ic ===
SUBREDDIT: r/weddingplanning
DATUM: 2017-09-15  SCORE: 37  REACTIES: 31
TITEL: I think I'm getting cold feet
POST (source_id=post):
I'm not excited at all about tomorrow. I'm just scared. I feel like if anything our plane for our honeymoon is going to crash. What if we moved too fast? What if we weren't really made for each other? I can't stand this family. What if that was a huge sign I missed?

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[dn1d1z1] (score 93, diepte 0) Breathe.

>I'm not excited at all about tomorrow.

So I stalked your history and it seems this last month has been nothing but a stress-fest for you. There's a lot of moving parts and I wouldn't blame you if you were just done.

>I'm just scared. I feel like if anything our plane for our honeymoon is going to crash. 

This is anxiety speaking. Stress and anxiety elsewhere breeds more anxiety. 

>What if we moved too fast? What if we weren't really made for each other?

I think these thoughts are normal. Ugh I had nightmares for a month AFTER I got married that I had made a mistake in marrying. My friend told me she did too.

>I can't stand this family.

That does genuinely suck BUT if you live cross country from them like I do, you only have to see them maybe once a year. 

>What if that was a huge sign I missed?

I think we all think that. I remember thinking this is either the smartest or dumbest thing I'll ever do. But I was reassured by the fact he was my best friend, I had his full love and support, and the sex was pretty good. Been married three years and we are sailing along smoothly.

To me, you've listed lots of anxiety. Be calm, deep breaths. If you're up early, find a yoga video on YouTube to stretch and relax with. If your anxiety and doubts lie in the details of today and your lame in laws and NOT marrying your spouse, then I say you're okay.
[dn1l0dg] (score 32, diepte 0) Reading back on your posts, I would say you should contact a therapist for an emergency session today.

Look up "catastrophizing" -- it's a thing I suffer from where I constantly imagine a worst case scenario. There's a chance that this is happening to you. The key is to recognize it's happening, and then let yourself think whatever you need to think, but but be realistic. Let's say you get married and it was the wrong choice. Divorce sucks, but you will survive. Let's say you run away today. Your family/friends/FH will be thrown for a serious loop, but no one will die.

I think having an emergency session with a therapist with the explicit purpose of high anxiety about your wedding tomorrow will be calming and help you get clarity, either way you go.

And if you can't make that happen, just know that your worth as a person is not determined by other people's opinions or feelings. You will make it through either way. On the other side, fight like hell for your happiness either in your marriage or in starting over. You deserve it.

Also -- ask your friends for help. They want to be there for you.

Good luck
[dn1ns71] (score 25, diepte 0) >What if we weren't really made for each other? 

Honestly, NOBODY IS. It actually irks me when people say that my FH and I are "meant for each other". Having a good relationship isn't magic, this is HARD WORK. 

In moments of panic, I've gone back to [this](https://www.nytimes.com/2016/05/29/opinion/sunday/why-you-will-marry-the-wrong-person.html) essay by Alain de Botton.

Relevant quote:

>Compatibility is an achievement of love; it must not be its precondition.

Stop worrying about if the stars aligned to bring you together and just focus on whether you WANT it to work. Then make it work.


(Also I'm with you on the family thing. FH's parents are perfectly civil and generous toward me but I don't think we're ever really going to warm up to each other the way my family has with FH, and it makes me sad that I'm not excited to join this family.)
[dn1n3ot] (score 22, diepte 1) I think saying "please do not marry this man" to a girl the day before her wedding is horrifying when she's clearly extremely stressed and prone to make a rash decision. That sort of comment shouldn't come from someone that knows little to nothing about her situation.
[dn1ie46] (score 15, diepte 1) This is wonderful advice. Thanks for being honest about your feelings, I think more people need to hear that these feelings can happen to others and are normal!
[dn1ngre] (score 13, diepte 2) Seconding this. Just going off someone's post history doesn't give you a full picture of their lives or situation. People usually post when their on either end of extremes, extremely happy or extremely sad/stressed.
[dn1nbap] (score 13, diepte 0) Okay you probably feel like you don't have time for this but I would strongly suggest downloading the ebook of Emotionally Engaged;

Emotionally Engaged: A Bride's Guide to Surviving the "Happiest" Time of Her Life https://www.amazon.com/dp/B000SEGUXY/ref=cm_sw_r_cp_api_Db.UzbCGBM5RY

Flip to the cold feet sections (the author tells you where to find them in the intro). They're mini work books to help you reflect on your feelings and figure out if it actually is cold feet or wedding anxiety or something else entirely. I could not recommend this book more.

Only you can figure it out for yourself, but I'd strongly suggest taking the time to sort through your feelings today, either on your own, with a trusted family member or friend or even your FH. So much love to you!
[dn1q6wq] (score 11, diepte 1) Seconding this. I just don't believe in "the one." When times are tough, I remember that I chose to love and commit to this man, not that fate chose us for each other. It's up to us to put in the work and effort, not some cosmic alignment. Do you want to be with this person forever? Then make it happen.
[dn1czvu] (score 10, diepte 0) Is there anyone you can talk to privately that knows you both? Someone who can help you work through the natural nervousness and help you identify what the right solution for you is? Even just speaking about it out loud can help you see it for yourself.
[dn1ulq0] (score 10, diepte 1) I told my FH I didn't believe in soul mates and he got so sad. I had to explain that while I loved him more than anything in the world do I think he's he absolute best fit and I'd never ever find another love like him? No, because there are 7 billion people in this world and out of all those people I'm sure I could find another love or two but the IMPORTANT part is that I choose him. I choose him today and I'll choose him every day forever. So yeah, OP, maybe there's someone else out there that would be equally amazing but that isn't the point. You love the person you're marrying and you choose them.
[dn1tevh] (score 10, diepte 0) I didn't read your post history, but read through all the other comments on this before I added my two cents. From this post alone, it sounds like you're stressed and it's causing bad anxiety - that's why the plane crash is circling in your mind. Did you notice how you still see the two of you together in the plane? You want to be with this person. 

If you talk to your fiance(e), do these fears go away or become easier to handle while you're talking to them? If so, then those fears are unfounded.

You weren't "made for each other;" you made yourself into the wonderful, unique human being that you are. Your marriage and your partner are a choice you've already made, trust that you know what you want. You made this choice, it is in your hands, not the hands of the universe. 

You agreed to marry them, when you said yes you trusted this person to stay with you until the end. Trust that decision, it's like taking a test (bet you didn't see that analogy comin' ;)), trust the first answer if you have to guess - this is the same thing, trust your initial response, which was a yes. You already made the decision, trust your past self who made the decision. Current you has a lot going on and while this is all understandable, it isn't helping your emotional state. 

It's going to be ok. Plane crashes are rare, your brain had to dig pretty damn deep to find that one - it is all going to be ok. Call a friend, call your mom, cuddle with your pets, rewatch/reread the Harry Potter series, do something that comforts you. It's going be ok.
[dn1njaf] (score 9, diepte 3) ESPECIALLY because it's not like she's even been complaining about FH! She just sounds like she needs a bit more confidence in herself and that FH is marrying her because he loves her, and she is enough for him!
[dn1nt7t] (score 9, diepte 4) Seriously, also this is a literal quote from OP in a comment on a post she made "I only log into this account when I need to post angsty stuff I don't want on my regular account and I kinda forget about it when I'm normal again". It's a rant/upset account so obviously not a complete picture of her life.
[dn1qeia] (score 9, diepte 1) >Please do not marry this man. If you two are meant to be, you will have forever to figure it out without the legal ramifications.

As others have said, this is a bit harsh and not helpful. It's only contributing to the catastophizing. OP's post history indicates she has a mood disorder, as do I. In these situations, therapists have told me to think about the absolute worst case scenario and to think about whether I could handle it. In this case, the worst thing that could happen is that OP marries her fiance, the wedding is a disaster, and she later realizes that marrying him was a mistake and gets a divorce. The disaster wedding she could obviously handle. The bigger problem is the divorce. It would be messy, painful, and expensive, but she would survive. I feel like I'm going to be downvoted for saying this here, but **DIVORCE IS NOT THE END OF THE WORLD.** You shouldn't go into a marriage planning on it, but if it comes to it, OP will survive and be okay. There is no need for strangers to beg her not to get married. We're all gonna be okay.
[dn1rq9x] (score 9, diepte 1) OP, please listen to this advice.

Catastrophizing is no joke and was one of the hardest things for me, personally, to work through with my anxiety.

Being able to talk it through with a therapist can do wonders.
[dn1su5g] (score 5, diepte 0) Deep breath... Tomorrow is your wedding day, that's terrifying even if you are a perfect match. It's okay. My mom said the morning of her wedding, if there was any way to politely back out she would have. They have been together thirty years. Is he good to you? are you happy when you are together? can you see a life with him? If the answers are yes, trust the you who said yes. She was thinking more clearly. 

Also seconding " divorce is not the end of the world". If you call the wedding off today you will likely lose your partner. Which is more scary, losing the person you want to spend your life with or the possibility of a divorce? 

Also if he has ever laid a hand on you ignore everything I said and run.
[dn1d3li] (score 4, diepte 0) That sucks. I am sorry you feel that way. I know you are only a day away from your wedding, but there's always a solution. There is [this wikihow](http://www.wikihow.com/Break-off-an-Engagement) about breaking off an engagement. I think you might find it helpful because it's not only about HOW to break off an engagement, but also IF you should do it / alternative solutions and it explains why you may feel the way you feel.

You should read this and think about the reasons you are getting cold feet. Is this anxiety? Are you a little moody because you are sleep-deprived, hangry and over-worked? Have you feel anxious before "big life steps" in the past? 

If you actually do realize that this getting married is the wrong choice for *you*, know that it's never too late to call it off. Calling it off, even a day before the wedding, is better than going through a nasty, expensive divorce later on.

Whatever happens, good luck!
[dn1wbk8] (score 3, diepte 1) Didn't know this was a thing, and I feel like I suffer from this. So thank you - I too will look more into this.
[dn20h76] (score 3, diepte 2) Glad it was helpful! 

For what it's worth, this was nearly paralyzing for me and I didn't realize it was even a problem. I thought *everyone* was constantly imagining their parents going through foreclosure and having kidney failure and being in horrible car wrecks all the time. I went to the Grand Canyon with my FH and had what I now know is a panic attack because I knew he was going to fall in (he didn't).

I eventually saw a therapist (hilariously for an unrelated reason) who helped me understand I have generalized anxiety disorder (GAD) and with a bunch of behavioral therapy I developed methods to recognize and cope with these thoughts/feelings. I feel a million times better.

One weird thing I learned was that if you get nauseous in cars/buses, that's sometimes a symptom of GAD. I just always assumed i was pregnant or my kidneys were failing (catastrophizing) -- turns out that it was a reinforcing cycle of ACK!
[dn23le5] (score 3, diepte 4) Yep! Ok, so let me make a wild guess: You are amazing at your job.

These behaviors make us killer workers because we are ready for everything, even if it's exhausting in our personal lives.

It's actually amazing when you learn how to let it go. If you're in DC, I have an AMAZING therapist to recommend. If not, check out zoc doc. You are going to feel fantastic after you tackle this.
[dn1lnhd] (score 3, diepte 0) I have issues with anxiety and sometimes I think I'm anxious about one thing, but it's really something else. Could you be conflating your anxiety about having a wedding (and all of the social aspects it entails) with being married? Just a thought.
[dn24z6k] (score 3, diepte 1) Yeah, I'm never going to be a part of FH's family, either. There's a bit of a class divide, and they think I'm stuck-up. I'm mostly all right with it, though. FFIL has accepted me as a daughter since before we were engaged, and since he's the only one I like, it works. I'd prefer if FBIL liked me more, but he's autistic. He doesn't really like anyone except his turtle.

Besides, my family has been structured for several generations in such a way that husbands become part of OUR family, but daughters don't become part of his. (It has been all daughters, and one bachelor great-uncle, for quite a while. I have younger brothers and male cousins, but the oldest male cousin is only 18. However, we seem to be adopting his girlfriend, so the trend will likely continue.) My family loves FH. It's not a bad set-up.
[dn1oywa] (score 3, diepte 0) Hello. I also have issues with anxiety. I have had moments where I question my relationship with my fiance. Like you said, what if we moved too fast? What if I'm in love with being in love, not with him? What if we're both blinded by young love, and the realities of marriage will do our relationship in? 

One thing that reassures me about our relationship is that way that he can talk my anxiety down and comfort me. It helps that he's on the outside of my anxiety, so if there's someone you trust to talk to, it would be helpful I'm sure. What really works for me is confronting my anxiety with reality.

The fears and questions tend to come quickly, one after another, to overwhelm you. Try taking them one at a time and reasoning with them. What is that fear based off of? Is it based off of something real? In your case, is there some behavior of your fiance or issue in your relationship that is causing a fear of marrying him, or is it just a "what if?" that is tagging along with all these other fears related to the wedding? 

I can't tell you whether you were "made for each other," but if you trust him to stand by your side in good times and in bad, to work with you through any issues that arise in your marriage, if the person that you want by your side before, during, and after that stressful wedding day that you're dreading is him, then you can trust that you're making the right decision.

I honestly don't know if this will help you at all, because your anxiety may be very different from mine. Also, I wish I had advice for how to deal with the stress of the wedding tomorrow. I'm over 8 months out from my wedding, and I'm already worried that I'll be too stressed to enjoy the day. I guess the advice would be, try not to worry about the logistics of the day, try not to let your in-laws' comments and/or behavior upset you, and just focus on your husband. But I know that's much easier said than done!
[dn22nln] (score 3, diepte 0) A lot of people have already commented with advice. I just wanted to let you know that you are not alone. I felt all those things, even worrying about the plane crashing. I would be driving home from work and before I know it I'm crying because the plane is probably going to crash and no one will believe that he is my husband because none of the paperwork will have gone through yet and we will be stuck on an island with polar bears and OMG. 

As far as wondering if he is "the one" goes: the day before my wedding, I would not have trusted myself to make a clear, well thought out decision about something so major. Emotions are running too high. Think back to before your mind was clouded with wedding planning bullshit and you said yes to him. Think about all the reasons you said yes. After the wedding and the honeymoon has come and gone, you won't have to worry about any of the rest of. It will go back to you and your man sharing your lives together. 

Wedding planning is tough, especially if you're an anxious person. It's been months of constant planning and stress and worry and trying to predict the future and being overwhelmed and it all comes to a head tomorrow. You can do this!!! And it's going to be awesome! I hope you have the most beautiful and FUN wedding day!
[dn1xk3p] (score 2, diepte 1) This can also be helpful because a trusted friend can often see good or bad and can talk about the relationship some.
[dn1xiha] (score 2, diepte 1) This!!! It's most likely it's just cold feet but the healthiest thing is to take time to understand your feelings and where they are coming from.
[dn21k5l] (score 2, diepte 0) This will just be one more experience in life. Many people insist that marriage is a lifestyle change; it brings more security and support. Enter your wedding day and marriage with realistic expectations, and remember that no matter what, you'll always be an individual who can make her own decisions. You're strong, beautiful, and amazing! Inhale the good shit, exhale the bullshit. <3
[dn4vn5l] (score 1, diepte 1) I agree I want to save this and read it when my wedding gets closer - amazing advice - thank you!
[dn20vxi] (score 1, diepte 3) ....dear god. I thought the need for having a plan b for everything I imagined going wrong was just part of living with anxiety. I didn't realise how not normal my thoughts were. Seriously I feel like I carry the weight of everyone's worries on my shoulders because I'm worrying for them and what might happen to them if x, y, z does or doesn't happen. 

Maybe I really do need to get help :/  I've only dipped my toes into wedding planning but I've already got backups for my backups haha..
[dn1q61i] (score 1, diepte 0) If you're constantly worried about "what if," you will never really live in the moment. The only time I think it's truly valid to *really* worry about what if, is if you know your life, or the life of someone close to you may actually be in jeopardy. Any other time, you are just creating more stress for yourself than necessary.
(1 reacties met lagere score weggelaten)

=== THREAD 1pshjn9 ===
SUBREDDIT: r/weddingplanning
DATUM: 2025-12-21  SCORE: 7  REACTIES: 31
TITEL: Catholic ceremony cold feet
POST (source_id=post):
Im 9 months out from my wedding and in full panic mode about the ceremony we planned. Currently crying as I write this. 

I was raised catholic and had a very pleasant upbringing in the church: my parents weren’t too strict and our church didn’t preach fire and brimstone. It was nice but after my confirmation my parents got much more relaxed on church and we didnt go as mucu. My fiance was baptized catholic but his parents left the church for personal reasons when he was very young and mostly raised him without religion. 

When he proposed, my parents never questioned for a second that we’d have a catholic ceremony. I didn’t know what I wanted early in the wedding planning process and gave it some thought. There was a beautiful church by our new home that would make for a gorgeous ceremony- intricate stonework and stained glass, painted ceilings, a tourism-worthy organ set up. It’s truly so pretty in there and we would get great photos. Plus, I liked the idea of the significance of a religious ceremony over a rushed non-religious ceremony officiated by a stranger or a friend. 

So for those reasons, plus the fact that it would make my parents who are paying for the wedding very happy, we started the process of planning the catholic ceremony. We picked a cute venue close to the church and our house as well. We’ve started to meet with the deacon and for a minute i was happy with how planning was going. 

Then the logistical nightmare started making itself clear. 

We are trying to coordinate timing with the ceremony, the caterer and the dj. Our church will only do a 2pm wedding on Saturday and won’t budge. Our reception venue is down the street. We can’t imagine imposing a catholic gap on our guests when the venue is closer than their hotel would be. The earliest we could imagine starting cocktail hour is 4, but the venue’s catering and dj will only do 5 hours of service, so that has our Saturday wedding over at 9. Im already self conscious that nobody will dance and let loose, so to have the wedding over when the sun has barely set feels embarrassing to me. 

Logistics aside, this has been something of an emotional nightmare as well. Our ceremony chuch seems a bit more conservative than the church I grew up in. After attending a few masses they are much more outspoken about their pro life initiatives. I am liberal and support every women’s right to choose so I feel uncomfortable about this and am mortified of the idea that pro life rhetoric might come up during our wedding ceremony. My fiancé is liberal as well and his parents are extremely liberal. We usually get along great but I can just tell they are eye rolling about the silly religious wedding. Especially since, when I met their son, we were not involved in religion at all and never went to church. 

So his parents at best dont care and at worst hate the catholic ceremony, and a lot of other people I’ve talked too are not excited to learn about our ceremony either. I have two gay friends i’ve asked to have in my bridal party and I assume they will feel weird about the ceremony as well, I already preemptively apologized/ asked if they were comfortable and the told me it was completely fine. + I havent heard the priests say anything negative about the lgbt community. All of my other friends are non religious and liberal. When we told my fiancé’s family friend about the ceremony, they said “oof” right to my face. Yes it was rude but I’m now just upset to think who is saying “oof” behind my back. 

Im probably going to call off the catholic ceremony and coordinate doing a non religious ceremony at my reception venue which they allow. My parents will roll their eyes and be disappointed in my decision but they wont be beside themselves with grief. This has just been such a hard decision. We’ve already started the church wedding process and our wedding website lists the church as the ceremony venue. We haven’t sent invites yet but did send save the dates with the link to wedding website. 

Fyi: my fiance supports whatever i choose, he insists his family doesnt care and is happy about the ceremony, but I guess i have a little more intuition then him.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[nv9kekp] (score 46, diepte 0) Honestly sounds like you already know what you want to do deep down. The logistics alone would drive me crazy - a 2pm ceremony that ends your reception at 9pm on a Saturday is rough. Plus if you're spending the whole ceremony worried about what people are thinking instead of enjoying your moment, that's not great either

  
You said your parents won't be devastated, just disappointed, and that seems way more manageable than all this stress you're dealing with. The venue ceremony sounds like it would actually reflect who you and your fiancé are as a couple
[nv9suiw] (score 22, diepte 0) If having a Catholic mass means nothing to you and you don’t care to remain Catholic or raise your family Catholic then what is the point?
[nvaarsf] (score 21, diepte 0) Isn’t the church requiring you to do a Pre-Cana class? While I highly doubt anyone would start talking about abortion at your wedding, the Pre-Cana class would definitely cover natural family planning and things of that nature. It would give you and your fiancé a chance to discuss if you want to make your vows in the setting of agreeing to the tenets of a church that you aren’t actively participating in.

You say that you like what a Catholic wedding stands for, but you aren’t practicing and disagree with some of the teachings. Could you elaborate on what parts of the religious tradition you like? Is it simply the imagery of walking down the aisle and standing at the altar?

My fiancé’s family is more on the cultural Catholic side, and no one has objected to our church wedding. As for inviting friends who are LGBT, I wouldn’t worry much about that. They aren’t going to be shunned or turned away at the door. If they’re uncomfortable attending, then they can always join you at the reception. Our best man is gay and coming with his husband. 

But most importantly, I think you should decide if you want a civil marriage or a religious marriage. I’d never discourage anyone, particularly lapsed Catholics, from exploring the Church, but I also don’t think you should promise to live according to practices you don’t believe in. If you want to, in the future, your marriage could be convalidated in the church, should you want to start practicing again.
[nv9klht] (score 18, diepte 0) Yes you should call off this Catholic ceremony. The only positive thing you have said is that the church building is pretty.
[nv9n5bb] (score 13, diepte 0) I was also raised Catholic but it was mostly cultural Catholicism of the Jesuit/social justice flavor. Are you able to switch churches? You can give the some bullshit answer and you don’t have to say it’s because of the anti-choice stuff. My church was luckily very openly progressive and I was still feeling weird about inviting my trans friends (church is openly pro-LGBT but still) 

Honestly though, this sounds like more trouble than it’s worth if you aren’t 100% on board. If anyone asks, explaining the logistical hurdles should be more than enough
[nv9khi7] (score 11, diepte 0) Hi! I had a similar conundrum - I reeeeally hated the idea of the Catholic gap because of literally all the reasons you mentioned. 

I made the decision to have the ceremony be at the reception venue, and once that decision was made, my anxiety melted away. I felt so much better about my wedding day.

I still wanted a Catholic ceremony, though. So we had a tiny convalidation ceremony the following week! It was just us, and our parents/siblings, and closest friends. It was on a Saturday morning at 10:00 and we went out for a fun brunch after! It was perfect. Maybe give that option some thought? 

And if you're feeling pressure from your parents just explain to them you felt very anxious about the logistical nightmare of the Catholic gap, and you still want to have the sacrament without it being something that makes you feel so stressed. Tell them you'll be so much happier receiving the sacrament after the big hoopla when you can really be present with Christ. That's how I explained it to my mom and she was super supportive!
[nv9p3nj] (score 10, diepte 0) Your heart is not in the right place for a Catholic wedding or marriage. 
Do a civil ceremony and have your reception when you want.
[nv9nz62] (score 9, diepte 0) On the logistics side, maybe you could talk to the venue and arrange for an externally provided champagne/snack phase for two or three hours, maybe the'll agree for a small fee.

On the ceremony and morals side of things, I'd be stressed beyond the limit when you know the priests views, and can never be 100% they will stick to the agreed uppn script.
[nv9otz7] (score 8, diepte 0) Do you actually *want* a Catholic wedding?          

>my parents weren’t too strict and our church didn’t preach fire and brimstone. It was nice but after my confirmation my parents got much more relaxed on church and we didnt go as mucu. My fiance was baptized catholic but his parents left the church for personal reasons when he was very young and mostly raised him without religion.           

>There was a beautiful church by our new home that would make for a gorgeous ceremony- intricate stonework and stained glass, painted ceilings, a tourism-worthy organ set up. It’s truly so pretty in there and we would get great photos. Plus, I liked the idea of the significance of a religious ceremony over a rushed non-religious ceremony officiated by a stranger or a friend.      

So you want a beautiful church, that's fine.        

>We’ve started to meet with the deacon and for a minute i was happy with how planning was going.     

This person is still a stranger to you, so I don't see how it's any better than hiring another officiant or having a friend officiate.        

>We can’t imagine imposing a catholic gap on our guests when the venue is closer than their hotel would be.     

Then you either have your cocktail hour start early and your reception end early, or you find different venues.
[nvadzx4] (score 8, diepte 0) I don't know why you think a non-religious ceremony would be rushed or somehow impersonal. I've been to many many weddings officiated by friends/family/ Non-Denominational officiants that were exceptionally personal and filled with personal stories, and readings/ poetry that were important to the couple etc. If anything, it seems like the most impersonal weddings I've attended are the ones officiated by priests who seem to barely know the couple they are marrying, are often relying on a pre-existing script, and, in the worst case scenario, want to insert their own agenda into the remarks. 

Remember that a non-religious ceremony can be anything you want it to be. My ceremony included a champagne toast for all the guests!
[nva2u6s] (score 6, diepte 0) Girl I was tortured (by my *catholiiiiic* guilt) for years before getting married because I knew I’d be the first person on my mom’s side of the family not to get married in the church. All my other cousins did, and it’s super important to my grandpa. He goes to Latin mass, which is a whole other experience.

 Most of my cousins including me went to catholic school K-12, I even went to a Jesuit high school and Notre Dame for an advanced degree 😂 but I’m not practicing and have never gone to church as an adult outside weddings, funerals, and once with my grandpa. 

It felt weird not to start my marriage in the church but only because it’s what I’ve grown up seeing. It is not at all important to me or my fiance. It is a very difficult transition because it’s probably part of your identity. I’d really sit with it and decide if you want to start your marriage in the church, logistics should absolutely not hold you back. For Catholics, it’s a sacrament, a holy rite. You shouldn’t let a slightly off church community prevent you from receiving that, especially if you would likely go to regular services somewhere else. Your guests will abide and support you. 

But if it’s not important to you, it may be the right thing to skip it. For us, it felt like starting our marriage with a weird lie because we’re just not believers in that brand of religion.
[nv9l7x6] (score 4, diepte 0) I kinda feel this

I had a somewhat similar crash-out when the church informed us the latest they’d do our wedding was 1 PM. Luckily the church is closer to the hotel than the venue so we came to just accept the Catholic gap. 

My partner, his mother, and my parents are Catholic. We are not actively practicing but received all the sacraments. My fiance always envisioned he would get married in the church. 

Ultimately, you and your fiance need to decide what is the wedding y’all want—not your parents or your friends. 

If you really want to have a Catholic wedding to appease your parents you could consider a small immediate family only Catholic ceremony Friday before or even a few months before then a ceremony at your venue which is what all your guests would attend.
[nva6pi2] (score 4, diepte 0) don't you have to go to church regularly and attend a pre wedding weekend for a catholic ceremony?
[nv9w2fa] (score 3, diepte 0) It is your wedding, not your parents'. Make the choice that you want. Three cheers that your fiance is supporting you whichever way you go!
[nv9wszy] (score 3, diepte 0) It seems like there's a bit of a stretch, let me explain... It seems clear to me that the dream is to get married in church, in a church where you feel welcomed and where others can feel welcomed too, each according to their own sensibilities. After the ceremony, I seem to understand that you want to move to a location where you can stay until the evening, even including dancing.

If this is your dream, then I would advise you to start there. Not with the closest one available. I don't know if you have time to change location or church, but in nine months, you can really do a lot if you're not forced to go that route.

I would advise you to start from the dream and find suitable locations and suppliers to support and sustain that dream.

It may be a drastic solution, but you certainly still have time to make changes now, especially if you have the support of your family. Otherwise, at a certain point, it will become too late, and the only alternative would be the regret of a day forced by the decisions or impositions of others.

I hope you find the path that brings you closer to your dream.
[nvcv9i6] (score 3, diepte 1) I was surprised by that too. The catholic ceremony sounds like the *least* personal option. The priest will talk about whatever he wants and preach Catholicism, while the whole time the couple is thinking “nope, not that”. Have a close friend get officiated and write out a nice, personal script. It can be just as formal as the catholic one, but with the messages you want to hear. You’ve got time to collaborate and make it exactly what you want.
[nvay8mz] (score 3, diepte 0) Wedding photographer here! The gap between ceremony and reception is ALWAYS a pain! And honestly, you end up paying for several more hours of photography than you would otherwise. Also, given your stance, I would probably do the same. I would hate for my friends to feel uncomfortable, especially when you don’t have any personal ties to that church.
[nvd5j3h] (score 3, diepte 0) I feel this with some differences.. I was raised Catholic and am no longer practicing as an adult but I had the (sometimes seemingly rare) positive upbringing experience you describe and so did my partner. Our values no longer align with the church and it was never discussed to do a Catholic wedding. We also are pro choice and have several LGBT family members and friends attending who are very close to us.

However, I want to point out that there are other alternatives to your Catholic mass wedding than just a “rushed non religious service officiated by a stranger or a friend.” You can basically make your own ceremony these days and have someone you trust officiate. We chose a close friend who is well spoken, comfortable in front of crowds, wouldn’t make it about themselves (crazy that it’s a factor but you hear horror stories on Reddit!), and would spend time with us to write and make it meaningful for us. We feel most in tune with spirituality in the natural world so we chose a beautiful riverside venue and we couldn’t be more delighted that our day will reflect our values and us as a couple. And if we want it to be longer than 10-15 minutes? I doubt anyone will get up and leave. A Catholic wedding is typically an hour if you do a full Mass - you could choose some readings, do spirituality based pre-marital counseling outside the church (or even with that same deacon if you like them and think they will support your choice to not wed in the church). 

While being conscious and respectful of our guests’ experience l, my fiance and I often say something like “there’s only 2 people in this relationship, it only has to work for us.” So find what works for you and your person and let your day reflect who you are and who you want to be going into your marriage. Good luck!
[nv9n2wk] (score 2, diepte 0) Could you do a religious ceremony else where from the church? So it will appease your family, but you get to have it where and when you want?
[nvfj8i1] (score 2, diepte 1) Yes and no. You don’t have to attend mass regularly but you are required to do various pre-wedding activities and counseling called Pre-Cana.
[nvaes01] (score 2, diepte 0) I am so sorry you’re feeling this much pressure, but I wanted to chime in because I’m 8 months out from my own Catholic wedding and might have a different perspective that could help.

Regarding the logistics: Please don’t be embarrassed! Our ceremony is at 1:00 PM and cocktail hour doesn’t start until 3:30 PM. Even though the venue is close, we see the 'gap' as a win. It gives guests time to go back to the hotel and freshen up. It also gives my fiancé and I and even our family more time to take photos because you need about two hours to take photos so we won’t arrive until around 5 PM. We are also ending our night around 9:00 or 10:00 PM on purpose. We want that time alone as a couple at the end of the night and don't want to be zombies when we get to the hotel! A 9:00 PM finish is perfectly fine.

On the religious side: I think it’s important to remember that a Catholic wedding isn't just about a pretty building—it’s a sacrament with specific shared values. You mentioned the pro-life rhetoric; the reality is that the Church views marriage as being 'ordered toward the procreation and education of offspring.' That is why the Pre-Cana process is so focused on those topics. It’s designed to teach you how to grow as a couple within that specific faith framework.

If you are feeling this much friction with the Church’s teachings, it might be worth reflecting on why you want the Catholic ceremony. Is it for the 'photo-worthy' building, or do you want the actual commitment the Church requires?

At the end of the day, this is about what you and your fiancé want, not what your guests want. If you want the Catholic marriage, own it! Your guests' 'oofs' or 'eye-rolls' don't matter because the ceremony is for you two and God, not for them. But if you don't agree with the foundations of the Church, you might find more peace doing it at the venue. Don't worry about the save-the-dates; people change plans all the time. Do what makes you and your fiancé feel right, not what you think will please your friends.
(12 reacties met lagere score weggelaten)

=== THREAD 1ma3x9r ===
SUBREDDIT: r/Mommit
DATUM: 2025-07-26  SCORE: 27  REACTIES: 31
TITEL: Anyone else developed Plantar Fasciitis after having a baby?
POST (source_id=post):
When I get up in the morning I can barely walk on my feet for about 15 minutes. Does anyone else have this? It only began after having my son, I’d love to know if anything has helped.

REACTIES (gesorteerd op score; source_id tussen haken; OP = vraagsteller):
[n5c8kgk] (score 14, diepte 0) Yes!

- don’t walk barefoot. Always have shoes on.
- get shoes with good support. I had to give up on fashionable shoes. I bought slippers for the house with a cork bottom. They look like shoes for an 80 year old gnome but they helped immensely. The brand is Haflinger. Birkenstocks could also work but they didn’t work on my feet. I also bought new balance shoes the orthopedic looking ones that are super stiff and don’t bend in the sole. I went to a shoe store that is known for an “older crowd” and have lots of comfy and orthopedic shoes. 
- work on strengthening your muscles and stretching- I did a lot of pt stuff to work on calves, hamstrings, hips, core to help. I don’t remember specific exercises except for basic calf stretches where you put your foot on a step or the wall and stretch your calf. You can also stretch the upper or lower part of your calf depending on if you bend your knee.
- go to pt if you can if you really need help.
[n5d91yc] (score 6, diepte 0) Yes!!! Before you put your feet on the floor in the morning, sit on the edge of your bed and “draw” the alphabet with your feet. Pretend your big toe is the tip of a pen and write it in the air. It’s weird but it worked for me! There’s other really great advice in here but this was an immediate fix in addition to wearing shoes inside and regular stretching. Good luck! It won’t be like this forever.
[n5dl6tl] (score 6, diepte 0) I got it way before pregnancy/birth, but contrary to lots of advice, the ONLY thing that has worked for me is spending more time barefoot and in barefoot shoes and re-strengthening the muscles in my feet and calves along with more calf stretching. All the fancy arch support devices, foot massages, etc in the world I have tried, but slowly spending more and more time barefoot has been the biggest lifesaver. I put on my former running shoes with my PF arch supports in them the other day just to test it out again and my feet were in so much pain after just a 1-mile walk. Staying barefoot was my way out.
[n5bv5oz] (score 3, diepte 0) My doctor recommended calf stretches, wearing compression socks, and shoes with arch support. Also, they said never be barefoot.
[n5eipjs] (score 3, diepte 0) a lot of people here are saying don't go barefoot, but if you read into it that's actually the opposite of what you should be doing. being barefoot and doing foot strengthening exercises is the best way to resolve this. tons of people that have had specialist inserts previously have found that transitioning to being barefoot more / wearing barefoot shoes have found that the inserts weren't helping. will attach some links :) 

[vivobarefoot](https://www.vivobarefoot.com/uk/blog/alleviating-plantar-fasciitis-with-barefoot-shoes)

[interxpainclinic](https://interxpainclinic.com/bare-foot-shoes-and-plantar-fasciitis/)
[n5bxlay] (score 2, diepte 0) Yes I struggled with it off and on for almost 18 months 😭 I never had it before childbirth. I am not a doctor, I should have seen a physical therapist but this is what I learned from the internet


* In acute phase, avoided walking barefoot in the house. I wore slippers religiously.


* Rest as much as possible, slow walking was good high impact walking was not good, carrying a baby on longer walks on one hip as I was doing was not good.


* long calf & ankle stretches, two minutes per leg. I stand in triangle pose against a wall and lean forward pushing against the wall to stretch rear calf, then bend rear knee to stretch ankle. This was probably the biggest help in the acute phase.


* Fundamentally for me it was low strength in the core and glutes, bad posture when walking stretched and aggravated the tendon under my heel. So working on planks and glute strengthening (using a resistance band for clamshell stretch and crab walks). My husband and I are obsessed with glute workouts now 🤣 but they have helped tremendously with all the aches and pains of parenthood.


* Counterintutiviely I switched to an everyday sneaker with a firm rubber sole and less cushioning (like vans or chuck taylors). I can't explain this one but it works best for me. Too much cushioning is bad for my gait. But we are all individuals so I don't recommend this one per se.
[n5ddp5y] (score 2, diepte 0) Yes!!! It was very painful and it made me very depressed as someone who was extremely active pre pregnancy, to be in pain just from walking short distances. I switched to Hoka shoes and were them almost exclusively. I did lose a significant amount of weight, but I honestly think the Hokas did the trick. I’ve been painfree for almost a year now.
[n5dla53] (score 2, diepte 0) Yes. Jumproping and yoga have helped so much.
[n5brrhm] (score 1, diepte 0) I don't have that but my back would lock up every morning. So painful. I kept waiting for it to just get better but it never did. Just completed four weeks of physical therapy and I feel so much better. It's common for issues like this to happen postpartum.
[n5btitt] (score 1, diepte 0) I’ve had it since last few months. It’s mainly the shape or my feet and often time I have to take off without house shoes to manage my kids and I continue to do chores without them for a while till I get back to them. I took cortisol tablets and they helped one of my foot but the heel of the other hurts a lot at the moment. I visited an orthopaedic doctor and she suggested that I wear support inside my shoes. I recently got it made and it’s much better but the heel is not hundred percent cured. I will have to observe for next few weeks; but with two young kids, I guess I am looking at a slow recovery due to all the movement I do throughout the day.
[n5dw9rp] (score 1, diepte 1) Calf stretches!!! Fixes mine so quickly
[n5fqyye] (score 1, diepte 1) That’s interesting because always walking barefoot and in barefoot shoes is what completely fixed my PF overnight
[n5cfkhb] (score 1, diepte 0) My people! 
I complained to my mom about my foot pain after birth and she said “everyone’s feet ache after labor”. Fast forward 2 years and I finally realized I have plantar fasciitis. I’ve done inserts and rotate my work shoes. I also try doing stretches/roll my foot on a ball and wear slippers inside. About a month in and I can finally occasionally get out of bed in the morning without crying.
[n5cgc0b] (score 1, diepte 0) I’m not sure if it’s PF but yeah, my morning walk to the bathroom is a hobble. Walking while pregnant SUCKED for me so im pissed it’s still hard lol. I do a lot of stretching!
[n5cptof] (score 1, diepte 0) Yes! Carrying a baby all day on hard floors will wreak havoc on your feet. Fine house shoes with good support! I really like the waterproof Birkenstock slides.
[n5d3ed7] (score 1, diepte 0) I struggled with it before I was pregnant and then pregnancy made it worse. What helps outside of always having arch support (I highly recommend good memory foam slippers), is getting a foot massage roller (there are tons on Amazon) and rolling in the morning and at night. I bought a wooden one and I kid you not, it cures my flare ups within a day of starting to use it. The process of rolling is pretty painful (going slow with lots of pressure=not a fun time), but it is a lifesaver for me!!
[n5dxwlt] (score 1, diepte 1) What brand of memory foam slippers do you like?
[n5pex7y] (score 1, diepte 2) I bought an evshine brand off Amazon that I’ve really liked. If I’m having a bad flare up of arch pain, then I will pair them with a compression sock just for some extra support. But then have a hard sole in addition to the memory foam so it seems to help prevent the flare ups
[n5d8dc2] (score 1, diepte 0) My friends have. I developed Morton’s Neuroma, which is so painful and treatments aren’t working.
[n5d8qo8] (score 1, diepte 0) Yes, it was rough, I’m so sorry you’re dealing with that. It did go away but I did wear supporting shoes in the house and will not wear any sandals or other footwear without good support.
[n5djjf0] (score 1, diepte 0) Pregnant and it’s been sooo bad recently. My feet and legs feel sore and I have to hobble around for the first bit of my morning
[n5ejghr] (score 1, diepte 1) Same! I just posted a similar comment haha
[n5fr0y4] (score 1, diepte 1) Sameeeeee
[n5dr8rw] (score 1, diepte 0) Yes 😫 it started for me while I was pregnant with my second baby. I now wear oofos slides in the house at all times. I have plantar fasciitis inserts in my sneakers and if I want to wear sandals I wear the tall tevas with lots of cushion. I feel great unless I go barefoot for a while.
[n5ecv8u] (score 1, diepte 0) Yes and I had bursitis and needed cortisone. Shots
[n5ej9ug] (score 1, diepte 0) Oh yes, even wearing basically just crocs in the last trimester.

My advice might be counter to most people, but what helped me was actually going more barefoot, I even bought a couple of barefoot shoes (slightly cushioned ones like Lems). Also googled foot strengthening exercises and did a lot of leg stretches
[n5ekdl4] (score 1, diepte 0) Oh hell yea. It was sooo painful. If it makes you feel better, it does slowly go away over time.
[n5f72b9] (score 1, diepte 0) If it's sudden and you never had foot issues before pregnancy, definitely focus on the exercises, before special shoes/inserts and whatnot. 

Mine started shortly after giving birth and only lasted 2-3 months before going away completely. My son is 4 now and it's never returned.

Take a few minutes each morning and before bed every day and do like 10-15 reps of each exercise. The most helpful were basic calf raises and another exercise where you try to balance on one foot, with the other one lifted a bit behind you. Have both hands out stretched like you are trying to touch your toes and slowly lean forward, reaching your hands towards the floor. Go as far as you can go without falling over. Do this ten times for each leg. The exercise is going to feel awkward and super wobbly at first, but since it's balanced based, it is amazing for strengthening all the tiny muscles in the lower leg, ankle, and foot area. 

You can also do some foot/leg stretch routines. There are a ton of 10 minute or less ones to follow on YouTube.
[n5fwuck] (score 1, diepte 0) I have PF from years of retail work in ‘cute’ shoes on flat hard cement floors and years of being in kitchens on my feet 12+ hours a day.

What has worked for me (and this is coming from having that type of pain in the morning for YEARS and I’ve had less than 5 of those mornings in the last 6 months)
- barefoot outside in the grass/patio 
- firm soles on my shoes (birks in the summer, blundstones in the winter, converse with an insole year round) 
- structured/cushioned slipper inside
- compression sock (the ones made for PF) during the evening, especially when I’ve been on my feet for a long period of time. 

The socks especially was a game changer my first night I had them I put them on and teared up because I went from coming home from work and because my feet hurt so bad i couldn’t do anything for the first hour I was home, to being able to come home and being able to comfortably do things around the house before relaxing for the night.
[n5gfep4] (score 1, diepte 0) I did!  Taking 4 tart cherry supplement pills a day, rolling the affected part of my foot (side to heel) over a golf ball, and running my tens machine on the sore part (I had to stick both pads to my foot and run it as high as I could stand). It’s only very occasional now as these things have helped tremendously.
[n5hl7ho] (score 1, diepte 0) I had this but I don’t think it’s PF.  It has something to do with the hormone relaxin and it went away on its own both times after a few months.
[n5hv8zo] (score 1, diepte 0) Yes! Here's what I figured out (and pardon me yelling in all caps but I need to share this):   
MINE WAS FROM HOLDING MY BABY ON MY HIP ALL DAY

More info from my experience:   
  
\- I have a background in physical therapy  
\- I did a LOT of experimentation to figure out why I seemingly overnight developed PF  
\- Before I figured out what it was from, I tried all the shoe and foot stretching recommendations and none of it helped  
\- Ultimately, the root cause was my hips were severely imbalanced (and therefore my gait and stance) from carrying my baby on the same hip on and off all day  


What I did to heal it: 

\- Stopped carrying my baby on my hip  
\- I bought a TushBaby Hip carrier and made sure that when I carried him on it I did it without kicking out one hip to the side (and I very slightly flexed my core muscles to keep my posture straight  
\- Then, I did rehab exercises 2x a day: Pidgeon pose, hip flexor stretch, low lunges, lying hip rotation, etc.  If you google "hip stretches" you can pick like 4-5 and do them twice a day.    
\- I wore the bounciest crocs I could find all day in the house just to provide relief 

That's it.  It took about 5 months of 2x daily exercises, but it's all gone.  Now, I do the stretches (mostly) 1x daily and it hasn't returned. 

Hopefully that helps someone here because that PF pain is a BI$@$
[n5jq7mt] (score 1, diepte 0) Not PF specifically but my feet were KILLING me when I got up after being off them for a while (sleep, sitting for a while, etc). I finally started wearing sneakers around the house vs sandals or barefoot and it's made a huge difference. Hope it helps!

