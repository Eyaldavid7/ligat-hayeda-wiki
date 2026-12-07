---
title: Playing the game
nav_order: 2
has_children: true
permalink: /playing/
---

# Playing the game

<style>
.pp{--pitch:#0b3d26;--pitch2:#0f6b3f;--accent:#0f6b3f;--soft:#eef6f1;--ink:#1f2a37;--mute:#5b6675;--line:#d5dde5;--gold:#ffb81c;--gold2:#f59e0b;--led:#ffcf3a;margin:0 0 2.2rem}
.pp *{box-sizing:border-box}
.pp img{display:block;max-width:100%;height:auto}
.pp-hero{position:relative;overflow:hidden;border-radius:20px;padding:30px 26px 0;color:#fff;background:repeating-linear-gradient(90deg,rgba(255,255,255,.035) 0 56px,rgba(0,0,0,0) 56px 112px),radial-gradient(120% 90% at 50% 0%,#14834d 0%,#0f6b3f 38%,#0b3d26 100%)}
.pp-hero::before{content:"";position:absolute;left:50%;bottom:-150px;width:300px;height:300px;margin-left:-150px;border:2px solid rgba(255,255,255,.13);border-radius:50%}
.pp-hero::after{content:"";position:absolute;left:0;right:0;bottom:0;border-top:2px solid rgba(255,255,255,.13)}
.pp-tag{display:inline-flex;align-items:center;gap:8px;font-size:.74rem;font-weight:700;letter-spacing:.08em;text-transform:uppercase;color:var(--led);background:rgba(0,0,0,.35);border:1px solid rgba(255,207,58,.35);padding:5px 11px;border-radius:999px}
.pp-tag b{font-family:ui-monospace,Menlo,Consolas,monospace;letter-spacing:0;background:#000;color:var(--led);padding:1px 6px;border-radius:4px}
.pp .pp-title{font-size:2.45rem;line-height:1.05;font-weight:800;letter-spacing:-.02em;margin:16px 0 12px;color:#fff;max-width:620px}
.pp .pp-title em{font-style:normal;color:var(--led)}
.pp .pp-sub{font-size:1.06rem;line-height:1.5;color:rgba(255,255,255,.86);max-width:590px;margin:0 0 20px}
.pp-ctas{display:flex;flex-wrap:wrap;gap:12px;align-items:center;margin-bottom:8px}
.pp a.pp-btn{display:inline-flex;align-items:center;gap:10px;font-weight:800;font-size:1.08rem;color:#1b1200;text-decoration:none;background:linear-gradient(180deg,#ffc94a,var(--gold2));padding:14px 26px;border-radius:999px;box-shadow:0 5px 0 #b86e00,0 12px 24px rgba(0,0,0,.28);transition:transform .15s ease,box-shadow .15s ease}
.pp a.pp-btn:hover,.pp a.pp-btn:focus-visible{transform:translateY(-2px);box-shadow:0 7px 0 #b86e00,0 16px 28px rgba(0,0,0,.32);color:#1b1200}
.pp a.pp-btn:active{transform:translateY(3px);box-shadow:0 2px 0 #b86e00,0 6px 12px rgba(0,0,0,.25)}
.pp a.pp-btn:focus-visible,.pp a.pp-ghost:focus-visible{outline:3px solid #fff;outline-offset:3px}
.pp a.pp-ghost{display:inline-flex;align-items:center;gap:6px;color:#fff;font-weight:700;text-decoration:none;padding:12px 18px;border-radius:999px;border:2px solid rgba(255,255,255,.45)}
.pp a.pp-ghost:hover{background:rgba(255,255,255,.1);color:#fff}
.pp-note{font-size:.8rem;color:rgba(255,255,255,.7);margin:6px 0 0}
.pp-phones{position:relative;display:flex;justify-content:center;align-items:flex-end;gap:0;margin:20px auto 0;max-width:600px;height:400px;padding-top:30px;box-sizing:content-box}
.pp-phone{position:relative;flex:0 0 auto;width:186px;border-radius:30px;padding:7px;background:#0c0f12;box-shadow:0 0 0 2px #2c3440,0 20px 40px rgba(0,0,0,.45)}
.pp-phone::before{content:"";position:absolute;top:12px;left:50%;width:54px;height:13px;margin-left:-27px;border-radius:8px;background:#0c0f12;z-index:2}
.pp-phone img{border-radius:23px;width:100%;aspect-ratio:600/1298;object-fit:cover;object-position:top}
.pp-phones .pp-phone{margin:0 -22px}
.pp-phones .pp-phone:nth-child(1){transform:rotate(-7deg) translateY(30px);z-index:1}
.pp-phones .pp-phone:nth-child(2){width:206px;transform:translateY(-6px);z-index:3;animation:pp-float 5s ease-in-out infinite}
.pp-phones .pp-phone:nth-child(3){transform:rotate(7deg) translateY(30px);z-index:1}
@keyframes pp-float{0%,100%{transform:translateY(-6px)}50%{transform:translateY(-14px)}}
@media (prefers-reduced-motion:reduce){.pp-phones .pp-phone:nth-child(2){animation:none}.pp a.pp-btn{transition:none}}
.pp-strip{display:flex;flex-wrap:wrap;gap:8px 18px;justify-content:center;padding:14px 10px;margin:0 -26px;background:rgba(0,0,0,.38);position:relative;z-index:4;font-size:.84rem;font-weight:700;color:#fff}
.pp-strip span{white-space:nowrap}
.pp-he{direction:rtl;unicode-bidi:isolate}
.pp-eyebrow{font-size:.74rem;font-weight:800;letter-spacing:.1em;text-transform:uppercase;color:var(--accent);margin:0 0 4px}
.pp .pp-lead{color:var(--mute);font-size:1rem;margin:0 0 18px;max-width:640px}
.pp-steps{display:grid;grid-template-columns:repeat(5,1fr);gap:14px;counter-reset:pp}
.pp-step{text-align:center}
.pp-step .pp-phone{width:100%;max-width:150px;margin:0 auto;border-radius:22px;padding:5px}
.pp-step .pp-phone::before{top:9px;width:38px;height:9px;margin-left:-19px}
.pp-step .pp-phone img{border-radius:18px}
.pp-min{display:inline-block;margin:12px 0 6px;font-family:ui-monospace,Menlo,Consolas,monospace;font-weight:800;font-size:.86rem;color:var(--led);background:#0c0f12;padding:3px 9px;border-radius:6px;letter-spacing:.04em}
.pp-step b{display:block;color:var(--ink);font-size:.95rem;line-height:1.2;margin-bottom:3px}
.pp-step span.pp-s{display:block;color:var(--mute);font-size:.8rem;line-height:1.4}
.pp-grid{display:grid;grid-template-columns:repeat(3,1fr);gap:16px}
.pp-card{display:flex;flex-direction:column;background:#fff;border:1px solid var(--line);border-radius:16px;overflow:hidden;box-shadow:0 1px 2px rgba(16,24,40,.06);transition:transform .18s ease,box-shadow .18s ease}
.pp-card:hover{transform:translateY(-3px);box-shadow:0 12px 26px rgba(16,24,40,.12)}
.pp-shot{height:230px;overflow:hidden;background:radial-gradient(100% 100% at 50% 0%,#14834d,#0b3d26);display:flex;justify-content:center;padding-top:18px}
.pp-shot .pp-phone{width:150px;border-radius:22px;padding:5px;box-shadow:0 0 0 2px #2c3440,0 14px 28px rgba(0,0,0,.4)}
.pp-shot .pp-phone::before{top:9px;width:38px;height:9px;margin-left:-19px}
.pp-shot .pp-phone img{border-radius:18px}
.pp-body{padding:14px 16px 16px}
.pp-body b{display:block;font-size:1rem;color:var(--ink);line-height:1.25;margin-bottom:5px}
.pp-body>span{display:block;font-size:.86rem;color:var(--mute);line-height:1.45}
.pp-body>span.pp-pill{display:inline-block}
.pp-pill{display:inline-block;font-size:.68rem;font-weight:800;letter-spacing:.06em;text-transform:uppercase;padding:2px 8px;border-radius:999px;background:var(--soft);color:var(--accent);margin-bottom:8px}
.pp-pill.k{background:#fff4d6;color:#8a5a00}
.pp-txt{background:var(--soft);border-color:#cfe6d8}
.pp-txt .pp-big{font-size:2rem;line-height:1;padding:18px 16px 0}
.pp-gal{display:flex;gap:14px;overflow-x:auto;scroll-snap-type:x mandatory;padding:6px 4px 16px;-webkit-overflow-scrolling:touch;scrollbar-width:thin}
.pp-gal figure{flex:0 0 150px;margin:0;scroll-snap-align:start}
.pp-gal .pp-phone{width:150px;border-radius:22px;padding:5px}
.pp-gal .pp-phone::before{top:9px;width:38px;height:9px;margin-left:-19px}
.pp-gal .pp-phone img{border-radius:18px}
.pp-gal figcaption{font-size:.76rem;color:var(--mute);text-align:center;margin-top:8px;line-height:1.3}
.pp-seasons{display:grid;grid-template-columns:repeat(2,1fr);gap:14px}
.pp a.pp-season{display:flex;gap:14px;align-items:flex-start;text-decoration:none;background:#fff;border:1px solid var(--line);border-left:5px solid var(--accent);border-radius:14px;padding:14px 16px;color:var(--ink);transition:background .15s ease}
.pp a.pp-season:hover{background:var(--soft)}
.pp-ic{flex:0 0 46px;height:46px;border-radius:12px;display:grid;place-items:center;font-size:1.5rem;background:var(--soft)}
.pp-season b{display:block;font-size:1rem;line-height:1.25;text-align:left}
.pp-season i{display:block;font-style:normal;color:var(--accent);font-weight:700;font-size:.86rem;margin:2px 0 4px}
.pp-season span.pp-s{display:block;color:var(--mute);font-size:.84rem;line-height:1.45}
.pp-final{border-radius:20px;padding:30px 26px;text-align:center;color:#fff;background:repeating-linear-gradient(90deg,rgba(255,255,255,.035) 0 56px,rgba(0,0,0,0) 56px 112px),linear-gradient(160deg,#0f6b3f,#0b3d26)}
.pp .pp-final .pp-title{font-size:1.9rem;margin:10px auto 8px}
.pp .pp-final .pp-sub{margin:0 auto 20px}
.pp-final .pp-ctas{justify-content:center}
@media (max-width:900px){.pp-steps{grid-template-columns:repeat(3,1fr)}.pp-grid{grid-template-columns:repeat(2,1fr)}}
@media (max-width:560px){
.pp-hero{padding:24px 16px 0}
.pp .pp-title{font-size:1.9rem}
.pp .pp-sub{font-size:.98rem}
.pp a.pp-btn{width:100%;justify-content:center}
.pp a.pp-ghost{width:100%;justify-content:center}
.pp-phones{height:290px;margin-top:14px;padding-top:24px}
.pp-phone{width:128px;border-radius:22px;padding:5px}
.pp-phone::before{top:9px;width:38px;height:9px;margin-left:-19px}
.pp-phone img{border-radius:18px}
.pp-phones .pp-phone{margin:0 -16px}
.pp-phones .pp-phone:nth-child(2){width:146px}
.pp-strip{margin:0 -16px;font-size:.78rem}
.pp-steps{grid-template-columns:1fr;gap:12px}
.pp-step{display:grid;grid-template-columns:84px 1fr;gap:14px;align-items:center;text-align:left}
.pp-step .pp-phone{max-width:84px;border-radius:16px;padding:4px}
.pp-step .pp-phone::before{display:none}
.pp-step .pp-phone img{border-radius:13px}
.pp-step .pp-min{margin-top:0}
.pp-grid{grid-template-columns:1fr;gap:12px}
.pp-card{flex-direction:row}
.pp-shot{flex:0 0 112px;height:auto;min-height:170px;max-height:200px;padding-top:12px}
.pp-shot .pp-phone{width:90px;border-radius:15px;padding:4px}
.pp-shot .pp-phone::before{display:none}
.pp-shot .pp-phone img{border-radius:12px}
.pp-txt .pp-big{flex:0 0 112px;text-align:center;padding:18px 0 0;font-size:2.4rem}
.pp-body{padding:12px 14px 14px}
.pp-strip{gap:4px 12px;padding:10px 8px}
.pp-seasons{grid-template-columns:1fr}
.pp-final{padding:26px 16px}
}
</style>

<div class="pp">
<div class="pp-hero">
<span class="pp-tag"><b>90'</b> ליגת הידע · Knowledge League</span>
<p class="pp-title">Homework that plays like a <em>football season</em>.</p>
<p class="pp-sub">This week's school material becomes a league. A right answer is a goal for you; a wrong one is a goal for the other team. Win cups, build your starting eleven, fill the sticker album, and get ready for the real test at school.</p>
<div class="pp-ctas">
<span class="pp-btn" style="cursor:default">Private family beta · opening to families later</span>
<a class="pp-ghost" href="#how-it-works">How it works ↓</a>
</div>
<p class="pp-note">One web page. Nothing to install. Phone, tablet or computer. Today it is a private beta for one family; other families can join after the privacy and legal checks.</p>
<div class="pp-phones" aria-hidden="false">
<div class="pp-phone"><img src="../assets/screens/play-album.jpg" alt="The sticker album: player cards with ratings and flags" loading="lazy" width="600" height="1298"></div>
<div class="pp-phone"><img src="../assets/screens/play-hattrick.jpg" alt="A maths match: a right answer and a big hat-trick celebration, 10:0 on the scoreboard" width="600" height="1298"></div>
<div class="pp-phone"><img src="../assets/screens/play-result.jpg" alt="Full time: 8:0, three gold cups and confetti" loading="lazy" width="600" height="1298"></div>
</div>
<div class="pp-strip"><span>⚽ Goals for right answers</span><span>🔍 VAR second chance</span><span>🏆 Cups &amp; trophies</span><span>🃏 Sticker album</span><span>🔊 English read aloud</span></div>
</div>
</div>

## A match in 60 seconds {#how-it-works}

<div class="pp">
<p class="pp-lead">Every match is one topic from class, against a made-up opponent. Eight questions, a few minutes, and a real score at the end.</p>
<div class="pp-steps">
<div class="pp-step"><div class="pp-phone"><img src="../assets/screens/play-home.jpg" alt="The home screen with the season picker" loading="lazy" width="600" height="1298"></div><div><span class="pp-min">00'</span><b>Pick a season</b><span class="pp-s">Body, maths or English: each school subject is its own season.</span></div></div>
<div class="pp-step"><div class="pp-phone"><img src="../assets/screens/play-fixtures.jpg" alt="The fixture list: one match per topic, with cups won so far" loading="lazy" width="600" height="1298"></div><div><span class="pp-min">05'</span><b>Pick your fixture</b><span class="pp-s">One match per topic, up to the cup final.</span></div></div>
<div class="pp-step"><div class="pp-phone"><img src="../assets/screens/play-goal.jpg" alt="A right answer about the skeleton: a big goal celebration" loading="lazy" width="600" height="1298"></div><div><span class="pp-min">23'</span><b>Right answer = GOAL</b><span class="pp-s">Your team scores and the celebration fills the screen.</span></div></div>
<div class="pp-step"><div class="pp-phone"><img src="../assets/screens/play-var.jpg" alt="The VAR check banner: one wrong option is crossed out, try again" loading="lazy" width="600" height="1298"></div><div><span class="pp-min">61'</span><b>Missed? VAR check</b><span class="pp-s">One wrong option is crossed out. Get it now and their goal is cancelled.</span></div></div>
<div class="pp-step"><div class="pp-phone"><img src="../assets/screens/play-explain.jpg" alt="The explanation card after a miss: the right answer and a short remember line" loading="lazy" width="600" height="1298"></div><div><span class="pp-min">90'</span><b>Learn from the miss</b><span class="pp-s">The right answer and one short "remember" line, every time.</span></div></div>
</div>
</div>

## Why kids love it

<div class="pp">
<p class="pp-lead">It looks and sounds like football, because a 9-year-old fan should feel at home in the first ten seconds.</p>
<div class="pp-grid">
<div class="pp-card"><div class="pp-shot"><div class="pp-phone"><img src="../assets/screens/play-result.jpg" alt="Full time with three gold cups" loading="lazy" width="600" height="1298"></div></div><div class="pp-body"><span class="pp-pill k">Cups &amp; trophies</span><b>Win up to 3 cups a match</b><span>The better you play, the more cups. Cups add up to trophies, and your level in that topic goes up.</span></div></div>
<div class="pp-card"><div class="pp-shot"><div class="pp-phone"><img src="../assets/screens/play-returnleg.jpg" alt="A return-leg card on the home screen: the opponent comes back" loading="lazy" width="600" height="1298"></div></div><div class="pp-body"><span class="pp-pill k">Return leg</span><b>Lost? Get your revenge</b><span>A badly lost match comes back 2-5 days later as a <span class="pp-he">משחק גומלין</span>, with the first-leg score on the card.</span></div></div>
<div class="pp-card"><div class="pp-shot"><div class="pp-phone"><img src="../assets/screens/play-lineup.jpg" alt="The starting eleven on a pitch, 4-4-2" loading="lazy" width="600" height="1298"></div></div><div class="pp-body"><span class="pp-pill k">Your team</span><b>Build your starting eleven</b><span>Pick a formation and put your stars on the pitch. Trophies unlock new players.</span></div></div>
<div class="pp-card"><div class="pp-shot"><div class="pp-phone"><img src="../assets/screens/play-album.jpg" alt="The sticker album with player cards" loading="lazy" width="600" height="1298"></div></div><div class="pp-body"><span class="pp-pill k">Sticker album</span><b>Collect the cards</b><span>Player cards with ratings and flags. The next sticker is always a few cups away.</span></div></div>
<div class="pp-card"><div class="pp-shot"><div class="pp-phone"><img src="../assets/screens/play-worldcup.jpg" alt="The weekly World Cup and Champions League" loading="lazy" width="600" height="1298"></div></div><div class="pp-body"><span class="pp-pill k">Tournaments</span><b>World Cup &amp; Champions League</b><span>New every week: pick a national team or a club and fight your way through the stages to the trophy.</span></div></div>
<div class="pp-card"><div class="pp-shot"><div class="pp-phone"><img src="../assets/screens/play-man-of-the-match.jpg" alt="Version B: man of the match and the season report after a big win" loading="lazy" width="600" height="1298"></div></div><div class="pp-body"><span class="pp-pill k">Matchday drama</span><b>Walk-out &amp; man of the match</b><span>In version B of the game, each match starts with a walk-out and ends with a <span class="pp-he">שחקן המשחק</span>.</span></div></div>
</div>
</div>

## Why parents love it

<div class="pp">
<p class="pp-lead">The football is the wrapper. Underneath, it is your child's real school material, with honest numbers for you.</p>
<div class="pp-grid">
<div class="pp-card"><div class="pp-shot"><div class="pp-phone"><img src="../assets/screens/play-english-read.jpg" alt="An English reading passage with a speaker button" loading="lazy" width="600" height="1298"></div></div><div class="pp-body"><span class="pp-pill">English</span><b>English with a natural-sounding recorded voice</b><span>Short stories with questions. Tap 🔊 and a natural voice reads the passage aloud (made with a modern text-to-speech voice). A daily refresh with new passages and words is planned.</span></div></div>
<div class="pp-card"><div class="pp-shot"><div class="pp-phone"><img src="../assets/screens/play-english-vocab.jpg" alt="A vocabulary question: what does see mean" loading="lazy" width="600" height="1298"></div></div><div class="pp-body"><span class="pp-pill">Levels</span><b>Levels that grow with him</b><span>Every topic has its own level. Harder questions open as he rises. English reading and vocabulary each go from 1 to 10.</span></div></div>
<div class="pp-card"><div class="pp-shot"><div class="pp-phone"><img src="../assets/screens/play-countdown.jpg" alt="The test countdown banner on the home screen: 3 days left" loading="lazy" width="600" height="1298"></div></div><div class="pp-body"><span class="pp-pill">Test on Thursday</span><b>A countdown to the real test</b><span>Set the date of the school test. The home screen counts down and tells him what to practise each day.</span></div></div>
<div class="pp-card"><div class="pp-shot"><div class="pp-phone"><img src="../assets/screens/play-parents.jpg" alt="The parents' area: matches, accuracy and activity" loading="lazy" width="600" height="1298"></div></div><div class="pp-body"><span class="pp-pill">Parents' area</span><b>Honest numbers, behind a lock</b><span><span class="pp-he">מעקב הורים</span>: matches, accuracy, weak topics and tips. For English reading, a short daily report is planned.</span></div></div>
<div class="pp-card pp-txt"><div class="pp-big">📸</div><div class="pp-body"><span class="pp-pill">Your school pages</span><b>Built from what the class learns</b><span>A parent photographs the class pages and a new season is made from them with an AI helper. You approve every step before your child sees a single question.</span></div></div>
<div class="pp-card pp-txt"><div class="pp-big">🧠</div><div class="pp-body"><span class="pp-pill">Real learning</span><b>Mistakes become practice</b><span>Every miss shows why. Questions he gets wrong come back later in training, and lost topics return as a return leg a few days on.</span></div></div>
</div>
</div>

## See it on a phone

<div class="pp">
<div class="pp-gal" role="list" aria-label="Screenshots of the game">
<figure role="listitem"><div class="pp-phone"><img src="../assets/screens/play-home.jpg" alt="Home screen with seasons" loading="lazy" width="600" height="1298"></div><figcaption>My seasons</figcaption></figure>
<figure role="listitem"><div class="pp-phone"><img src="../assets/screens/play-fixtures.jpg" alt="Fixture list" loading="lazy" width="600" height="1298"></div><figcaption>The fixture list</figcaption></figure>
<figure role="listitem"><div class="pp-phone"><img src="../assets/screens/play-goal.jpg" alt="Goal celebration" loading="lazy" width="600" height="1298"></div><figcaption>Goal!</figcaption></figure>
<figure role="listitem"><div class="pp-phone"><img src="../assets/screens/play-hattrick.jpg" alt="Hat-trick in a maths match" loading="lazy" width="600" height="1298"></div><figcaption>Hat-trick in maths</figcaption></figure>
<figure role="listitem"><div class="pp-phone"><img src="../assets/screens/play-var.jpg" alt="VAR check" loading="lazy" width="600" height="1298"></div><figcaption>VAR check</figcaption></figure>
<figure role="listitem"><div class="pp-phone"><img src="../assets/screens/play-explain.jpg" alt="Explanation after a miss" loading="lazy" width="600" height="1298"></div><figcaption>Why it was wrong</figcaption></figure>
<figure role="listitem"><div class="pp-phone"><img src="../assets/screens/play-result.jpg" alt="Result with cups" loading="lazy" width="600" height="1298"></div><figcaption>Full time, 3 cups</figcaption></figure>
<figure role="listitem"><div class="pp-phone"><img src="../assets/screens/play-lineup.jpg" alt="Starting eleven" loading="lazy" width="600" height="1298"></div><figcaption>Starting eleven</figcaption></figure>
<figure role="listitem"><div class="pp-phone"><img src="../assets/screens/play-album.jpg" alt="Sticker album" loading="lazy" width="600" height="1298"></div><figcaption>Sticker album</figcaption></figure>
<figure role="listitem"><div class="pp-phone"><img src="../assets/screens/play-worldcup.jpg" alt="World Cup and Champions League" loading="lazy" width="600" height="1298"></div><figcaption>World Cup &amp; CL</figcaption></figure>
<figure role="listitem"><div class="pp-phone"><img src="../assets/screens/play-returnleg.jpg" alt="Return leg" loading="lazy" width="600" height="1298"></div><figcaption>Return leg</figcaption></figure>
<figure role="listitem"><div class="pp-phone"><img src="../assets/screens/play-countdown.jpg" alt="Test countdown" loading="lazy" width="600" height="1298"></div><figcaption>Test countdown</figcaption></figure>
<figure role="listitem"><div class="pp-phone"><img src="../assets/screens/play-english-read.jpg" alt="English reading" loading="lazy" width="600" height="1298"></div><figcaption>English reading 🔊</figcaption></figure>
<figure role="listitem"><div class="pp-phone"><img src="../assets/screens/play-english-vocab.jpg" alt="English vocabulary" loading="lazy" width="600" height="1298"></div><figcaption>Vocabulary</figcaption></figure>
<figure role="listitem"><div class="pp-phone"><img src="../assets/screens/play-parents.jpg" alt="Parents' area" loading="lazy" width="600" height="1298"></div><figcaption>Parents' area</figcaption></figure>
<figure role="listitem"><div class="pp-phone"><img src="../assets/screens/play-man-of-the-match.jpg" alt="Man of the match" loading="lazy" width="600" height="1298"></div><figcaption>Man of the match (B)</figcaption></figure>
</div>
</div>

## What you'll learn

<div class="pp">
<p class="pp-lead">Each school subject is a season. The trophies, the album and the team are shared across all of them.</p>
<div class="pp-seasons">
<a class="pp-season" href="../seasons/body.html"><span class="pp-ic">🦴</span><span><b class="pp-he">גוף האדם</b><i>The human body · science</i><span class="pp-s">Movement, muscles, bones and joints, with a 3D skeleton you can turn.</span></span></a>
<a class="pp-season" href="../seasons/maths.html"><span class="pp-ic">🔢</span><span><b class="pp-he">מספרים בתחום הרבבה</b><i>Numbers up to 10,000 · maths</i><span class="pp-s">Place value, comparing, the number line, mental and column sums.</span></span></a>
<a class="pp-season" href="../seasons/english-homework.html"><span class="pp-ic">🥕</span><span><b class="pp-he">אנגלית: ירקות, פירות, ch ו-sh</b><i>English homework</i><span class="pp-s">One week's homework: fruit and vegetable words, and the ch and sh sounds.</span></span></a>
<a class="pp-season" href="../seasons/english-read.html"><span class="pp-ic">📖</span><span><b class="pp-he">קריאה ומילים באנגלית</b><i>English reading &amp; vocabulary</i><span class="pp-s">Short passages read aloud, and words that come back until they stick. A daily refresh is planned.</span></span></a>
</div>
</div>

<div class="pp">
<div class="pp-final">
<span class="pp-tag"><b>00'</b> Kick-off</span>
<p class="pp-title">A few minutes. One match. <em>Let's play.</em></p>
<p class="pp-sub">Open it on the phone, pick a season and kick off.</p>
<div class="pp-ctas"><span class="pp-btn" style="cursor:default">Private family beta · opening to families later</span><a class="pp-ghost" href="../parents.html">For parents →</a></div>
</div>
</div>

## Pages in this section

| Page | What it covers |
|---|---|
| [Matches and stations](matches.md) | Stations, levels, the test-review station, the cup final, question types |
| [The league: team, cups and album](league.md) | Trophies, the starting eleven, the album, World Cup and Champions League, "my week" |
| [Helpers: VAR, return leg, test date, sports](helpers.md) | The new learning helpers and the sport choice |
| [Version A and version B](versions.md) | The two versions of the football layer and how they are compared |
