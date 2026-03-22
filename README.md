# ananyakaur1205-sys.github.io
<!DOCTYPE html>

<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>LYIS 12-Month Marketing Plan 2026–27</title>
<link href="https://fonts.googleapis.com/css2?family=Lora:ital,wght@0,400;0,600;1,400&family=DM+Sans:wght@300;400;500;600&display=swap" rel="stylesheet">
<style>
:root {
  --navy:#1a2744;--teal:#2a7d6f;--gold:#c9933a;--cream:#f7f4ef;
  --slate:#4a5568;--lteal:#e8f4f1;--lgold:#fdf5e6;--conf:#7b3fa0;
  --lconf:#f3eaf8;--blue:#2563a8;--orange:#c05c3a;--muted:#8a9bb0;
  --green:#1a7a4a;--brown:#8b5e3c;--pink:#c05c7a;
}
*{box-sizing:border-box;margin:0;padding:0}
body{font-family:'DM Sans',sans-serif;background:var(--cream);color:var(--navy);font-size:15px;line-height:1.7}
/* HEADER */
.hdr{background:var(--navy);padding:48px 40px 36px;position:relative;overflow:hidden}
.hdr::before{content:'';position:absolute;top:-60px;right:-60px;width:280px;height:280px;border-radius:50%;border:2px solid var(--gold);opacity:.12}
.hdr::after{content:'';position:absolute;top:20px;right:100px;width:130px;height:130px;border-radius:50%;background:var(--teal);opacity:.1}
.hdr-label{font-size:10px;letter-spacing:3px;text-transform:uppercase;color:var(--gold);margin-bottom:10px}
.hdr-title{font-family:'Lora',serif;font-size:36px;font-weight:600;color:#fff;line-height:1.2;margin-bottom:10px}
.hdr-sub{font-size:14px;color:#9aafc4;font-style:italic}
/* NAV */
.nav{background:#fff;border-bottom:2px solid var(--lteal);display:flex;overflow-x:auto;padding:0 32px;position:sticky;top:0;z-index:100;box-shadow:0 2px 8px rgba(26,39,68,.06)}
.nav-btn{padding:14px 16px;border:none;background:none;cursor:pointer;font-family:'DM Sans',sans-serif;font-size:12px;color:var(--slate);border-bottom:3px solid transparent;white-space:nowrap;transition:all .2s;font-weight:500}
.nav-btn:hover{color:var(--teal)}
.nav-btn.active{color:var(--teal);border-bottom-color:var(--teal);font-weight:600}
/* PAGES */
.page{display:none;padding:36px 32px;max-width:920px;margin:0 auto}
.page.active{display:block}
/* TYPE */
h2{font-family:'Lora',serif;font-size:26px;font-weight:600;color:var(--navy);margin-bottom:16px}
h3{font-size:15px;font-weight:600;color:var(--navy);margin-bottom:8px;margin-top:20px}
p{color:var(--slate);margin-bottom:12px}
/* TAGS */
.tag{display:inline-block;border-radius:5px;padding:2px 9px;font-size:11px;font-weight:600;color:#fff;margin-right:4px;margin-bottom:2px}
/* CARDS */
.card{background:#fff;border:1px solid var(--lteal);border-radius:10px;overflow:hidden;margin-bottom:12px}
.card-hdr{padding:13px 16px;cursor:pointer;display:flex;justify-content:space-between;align-items:center;user-select:none}
.card-hdr:hover{filter:brightness(.97)}
.card-body{padding:14px 16px;border-top:1px solid var(--lteal);display:none}
.card.open .card-body{display:block}
.toggle{font-size:20px;font-weight:300;margin-left:10px;flex-shrink:0}
/* INFO BOXES */
.info{border-radius:8px;padding:14px 18px;margin-bottom:16px;font-size:14px;line-height:1.7}
.info-teal{background:var(--lteal);border:1px solid var(--teal);border-left:4px solid var(--teal)}
.info-gold{background:var(--lgold);border:1px solid var(--gold);border-left:4px solid var(--gold)}
.info-navy{background:var(--navy);color:#c8d4e4;border-radius:8px;padding:18px 20px}
.info-navy strong{color:var(--gold)}
.info-conf{background:var(--lconf);border:1px solid var(--conf);border-left:4px solid var(--conf)}
.info-blue{background:#eff6ff;border:1px solid var(--blue);border-left:4px solid var(--blue)}
/* PRINCIPLES */
.principle{display:flex;gap:14px;align-items:flex-start;background:#fff;border:1px solid var(--lteal);border-left:4px solid var(--teal);border-radius:8px;padding:14px 16px;margin-bottom:10px}
.p-num{font-size:22px;font-weight:700;color:var(--teal);opacity:.4;min-width:32px;font-family:'Lora',serif}
.p-title{font-weight:600;margin-bottom:4px;color:var(--navy)}
.p-body{font-size:13px;color:var(--slate)}
/* MIX */
.mix-grid{display:grid;grid-template-columns:repeat(3,1fr);gap:12px;margin:20px 0}
.mix-card{border-radius:10px;padding:20px 16px;text-align:center;color:#fff}
.mix-pct{font-size:32px;font-weight:700;margin-bottom:4px;font-family:'Lora',serif}
.mix-label{font-size:13px;font-weight:600;margin-bottom:6px}
.mix-desc{font-size:11px;opacity:.85}
/* EVIDENCE */
.ev-card{margin-bottom:12px;border-radius:8px;overflow:hidden;border:1px solid var(--lteal)}
.ev-hdr{background:var(--navy);padding:12px 16px;cursor:pointer;display:flex;justify-content:space-between;align-items:center;border-left:4px solid var(--navy)}
.ev-text{font-weight:600;color:#fff;font-size:13px}
.ev-ev{background:#fff;padding:12px 16px;display:none}
.ev-rec{background:var(--lteal);padding:10px 16px;display:none}
.ev-card.open .ev-ev,.ev-card.open .ev-rec{display:block}
.ev-label{font-size:10px;font-weight:700;letter-spacing:1.5px;text-transform:uppercase;margin-bottom:5px}
/* ECOSYSTEM */
.eco-card{margin-bottom:12px;border-radius:8px;overflow:hidden;border:1px solid var(--lteal)}
.eco-hdr{background:var(--teal);padding:12px 16px;display:flex;justify-content:space-between;align-items:center;cursor:pointer}
.eco-title{font-weight:600;color:#fff;font-size:14px}
.eco-badge{background:#fff;color:var(--teal);border-radius:20px;padding:2px 10px;font-size:11px;font-weight:700}
.eco-body{background:#fff;display:none}
.eco-card.open .eco-body{display:block}
.eco-item{display:flex;gap:10px;padding:9px 16px;border-bottom:1px dashed var(--lteal);font-size:13px;color:var(--slate);align-items:flex-start}
.eco-arrow{color:var(--teal);font-weight:700;flex-shrink:0;margin-top:1px}
/* PILLARS */
.pillar-card{margin-bottom:10px;border-radius:8px;overflow:hidden;border:1px solid var(--lteal)}
.pillar-hdr{padding:13px 16px;display:flex;align-items:center;gap:12px;cursor:pointer}
.pillar-icon{font-size:22px}
.pillar-info{flex:1}
.pillar-name{font-weight:600;font-size:14px;color:var(--navy);margin-bottom:2px}
.pillar-desc{font-size:12px;color:var(--slate);line-height:1.5}
.pillar-body{padding:14px 16px;border-top:1px solid var(--lteal);display:none}
.pillar-card.open .pillar-body{display:block}
.pillar-grid{display:grid;grid-template-columns:1fr 1fr;gap:14px;margin-top:10px}
.p-section-label{font-size:10px;font-weight:700;letter-spacing:1.5px;text-transform:uppercase;margin-bottom:7px}
.p-format{font-size:12px;color:var(--slate);margin-bottom:5px;display:flex;gap:6px}
/* CALENDAR */
.month-nav{display:flex;flex-wrap:wrap;gap:6px;margin-bottom:20px}
.month-btn{padding:5px 12px;border-radius:6px;border:1px solid var(--lteal);background:#fff;color:var(--slate);cursor:pointer;font-family:'DM Sans',sans-serif;font-size:12px;font-weight:500;transition:all .15s}
.month-btn:hover{border-color:var(--teal);color:var(--teal)}
.month-btn.active{background:var(--teal);color:#fff;border-color:var(--teal)}
.month-btn.conf.active{background:var(--conf);border-color:var(--conf)}
.month-display{display:none}
.month-display.active{display:block}
.month-hdr{border-radius:10px 10px 0 0;padding:16px 18px}
.month-label{font-size:10px;letter-spacing:2px;text-transform:uppercase;margin-bottom:5px}
.month-theme{font-family:'Lora',serif;font-size:17px;font-weight:600;color:#fff;margin-bottom:5px}
.month-anchor{font-size:12px;font-style:italic;line-height:1.5}
.month-body{background:#fff;border-radius:0 0 10px 10px;border:1px solid var(--lteal);border-top:none}
.week-label{padding:7px 16px;font-size:10px;font-weight:700;letter-spacing:1.5px;text-transform:uppercase;color:var(--teal);background:var(--lteal)}
.post-row{display:grid;grid-template-columns:110px 1fr;border-bottom:1px dashed var(--lteal)}
.post-row:last-child{border-bottom:none}
.post-pillar{padding:10px;display:flex;align-items:flex-start;justify-content:center;padding-top:12px}
.post-content{padding:10px 14px}
.post-type{font-weight:600;font-size:13px;color:var(--navy)}
.post-platform{font-size:11px;color:var(--muted);margin-bottom:4px}
.post-text{font-size:13px;color:var(--slate);line-height:1.6;margin-bottom:4px}
.post-asset{font-size:11px;font-style:italic;color:var(--teal)}
/* CONFERENCE */
.conf-phase{margin-bottom:14px;border-radius:10px;overflow:hidden;border:1px solid var(--lteal)}
.conf-phase-hdr{padding:14px 18px;cursor:pointer;display:flex;justify-content:space-between;align-items:flex-start}
.conf-phase-title{font-weight:700;font-size:15px;color:#fff;margin-bottom:4px}
.conf-phase-meta{display:flex;gap:8px;align-items:center;flex-wrap:wrap}
.conf-phase-mood{font-size:12px;color:rgba(255,255,255,.7);font-style:italic}
.conf-phase-body{padding:14px 18px;border-top:1px solid rgba(255,255,255,.15);display:none}
.conf-phase.open .conf-phase-body{display:block}
.conf-tactic{border-bottom:1px dashed rgba(255,255,255,.2);padding:10px 0}
.conf-tactic:last-child{border-bottom:none}
.conf-tactic-type{font-weight:600;font-size:13px;color:#fff;margin-bottom:3px}
.conf-tactic-desc{font-size:13px;color:rgba(255,255,255,.85);line-height:1.6}
.conf-tactic-asset{font-size:11px;font-style:italic;color:rgba(255,255,255,.6);margin-top:2px}
/* LIBRARY */
.lib-module{background:#fff;border:1px solid var(--lteal);border-left:4px solid var(--blue);border-radius:8px;margin-bottom:10px;padding:13px 16px}
.lib-step{background:#fff;border:1px solid var(--lteal);border-radius:8px;margin-bottom:10px;overflow:hidden}
.lib-step-hdr{padding:10px 16px;display:flex;justify-content:space-between;align-items:center;flex-wrap:wrap;gap:6px}
.lib-audience-grid{display:grid;grid-template-columns:1fr 1fr;gap:10px;margin-top:10px}
/* PD */
.pd-rhythm-card{background:#fff;border:1px solid var(--lteal);border-left:4px solid var(--brown);border-radius:8px;margin-bottom:12px;overflow:hidden}
.pd-rhythm-hdr{padding:11px 16px;background:#f9f5f0;display:flex;justify-content:space-between;align-items:center;flex-wrap:wrap;gap:6px}
.pd-table-hdr{display:grid;grid-template-columns:36px 120px 1fr 90px;background:var(--navy);padding:8px 14px}
.pd-table-row{display:grid;grid-template-columns:36px 120px 1fr 90px;padding:7px 14px;align-items:center;border-bottom:1px solid var(--lteal)}
/* PLATFORMS */
.plat-card{margin-bottom:16px;border-radius:10px;overflow:hidden;border:1px solid var(--lteal)}
.plat-hdr{background:var(--navy);padding:12px 18px;display:flex;justify-content:space-between;align-items:center}
.plat-detail{display:grid;grid-template-columns:1fr 1fr;gap:12px;padding:14px 18px;background:#fff}
.plat-section label{font-size:10px;font-weight:700;letter-spacing:1.5px;text-transform:uppercase;display:block;margin-bottom:4px;color:var(--teal)}
.plat-section.avoid label{color:var(--orange)}
.plat-section p{font-size:13px;line-height:1.6;color:var(--slate)}
.plat-tip{background:var(--lteal);padding:10px 18px;font-size:13px;font-style:italic;color:var(--teal)}
/* CHECKLIST */
.check-section{margin-bottom:16px;border-radius:10px;overflow:hidden;border:1px solid var(--lteal)}
.check-hdr{padding:10px 16px;font-weight:700;font-size:13px;color:#fff}
.check-item{display:flex;gap:10px;padding:9px 16px;border-bottom:1px solid var(--lteal);background:#fff;align-items:flex-start}
.check-item:last-child{border-bottom:none}
.check-box{width:18px;height:18px;border:2px solid var(--lteal);border-radius:4px;flex-shrink:0;margin-top:1px}
.check-item p{font-size:13px;color:var(--slate);margin:0}
/* RESPONSIVE */
@media(max-width:640px){
  .page{padding:20px 16px}
  .mix-grid,.pillar-grid,.plat-detail,.lib-audience-grid{grid-template-columns:1fr}
  .post-row{grid-template-columns:90px 1fr}
  .pd-table-hdr,.pd-table-row{grid-template-columns:30px 90px 1fr 70px}
  h2{font-size:22px}
  .hdr-title{font-size:26px}
}
</style>
</head>
<body>

<header class="hdr">
  <div class="hdr-label">LYIS · Social Media & Content Strategy</div>
  <h1 class="hdr-title">12-Month Marketing Plan</h1>
  <p class="hdr-sub">April 2026 – March 2027 · Built for a small remote team · Strategic, not sporadic</p>
</header>

<nav class="nav">
  <button class="nav-btn active" onclick="showPage('strategy',this)">Strategy</button>
  <button class="nav-btn" onclick="showPage('linkedin',this)">LinkedIn Evidence</button>
  <button class="nav-btn" onclick="showPage('ecosystem',this)">Content Ecosystem</button>
  <button class="nav-btn" onclick="showPage('pillars',this)">Content Pillars</button>
  <button class="nav-btn" onclick="showPage('calendar',this)">12-Month Calendar</button>
  <button class="nav-btn" onclick="showPage('conference',this)">Conference Plan</button>
  <button class="nav-btn" onclick="showPage('library',this)">LYISL Library Course</button>
  <button class="nav-btn" onclick="showPage('lyisq',this)">LYIS-Q</button>
  <button class="nav-btn" onclick="showPage('pd',this)">PD Sessions</button>
  <button class="nav-btn" onclick="showPage('platforms',this)">Platform Guide</button>
  <button class="nav-btn" onclick="showPage('checklist',this)">Handover</button>
</nav>

<!-- ═══════════════════════════════════════════ STRATEGY -->

<div id="strategy" class="page active">
  <h2>The Strategic Foundation</h2>
  <p>LYIS produces a monthly podcast, weekly blog, quarterly magazine, conference, qualification programme, library course, weekly PD sessions, and a book. The problem has never been a lack of content — it's been the lack of a system to make it all work together. This plan is that system.</p>
  <div class="principle"><div class="p-num">01</div><div><div class="p-title">Value before visibility</div><div class="p-body">70% of content should give something — insight, reflection, community — before it asks for anything. Earn attention with usefulness, not promotions.</div></div></div>
  <div class="principle"><div class="p-num">02</div><div><div class="p-title">Every asset, multiple uses</div><div class="p-body">One podcast = 4 social posts. One blog = 2 posts. One magazine = 8–10 posts across a quarter. One conference = 6 months of content. Nothing published once.</div></div></div>
  <div class="principle"><div class="p-num">03</div><div><div class="p-title">Batching over daily posting</div><div class="p-body">A small remote team cannot post every day spontaneously. Set aside one day per month to create 4–6 pieces of content. Schedule everything. Consistency beats frequency.</div></div></div>
  <div class="principle"><div class="p-num">04</div><div><div class="p-title">Members are your best content</div><div class="p-body">A quote from a working international school principal or librarian will always outperform a graphic from LYIS HQ. Build systems to collect member voices regularly.</div></div></div>
  <div class="principle"><div class="p-num">05</div><div><div class="p-title">Every programme has a distinct audience</div><div class="p-body">LYIS-Q speaks to principals and aspiring principals. The Library course speaks to librarians AND the principals who send them. PD sessions speak to school leaders broadly. Each needs its own tone and angle — not one generic voice for everything.</div></div></div>
  <div class="principle"><div class="p-num">06</div><div><div class="p-title">Conference marketing is year-round storytelling</div><div class="p-body">LYIS27 should be woven into content from April 2026 — as a slow-building story, not a promotional burst. The LYIS26 recap is the most powerful piece of LYIS27 marketing you will ever produce.</div></div></div>
  <div class="mix-grid">
    <div class="mix-card" style="background:var(--teal)"><div class="mix-pct">70%</div><div class="mix-label">Value content</div><div class="mix-desc">Insight, community, resources, ecosystem</div></div>
    <div class="mix-card" style="background:var(--navy)"><div class="mix-pct">20%</div><div class="mix-label">Brand content</div><div class="mix-desc">Behind the scenes, team, events</div></div>
    <div class="mix-card" style="background:var(--gold)"><div class="mix-pct">10%</div><div class="mix-label">Promotional</div><div class="mix-desc">Programmes, webinars, conference</div></div>
  </div>
</div>

<!-- ═══════════════════════════════════════════ LINKEDIN -->

<div id="linkedin" class="page">
  <h2>The LinkedIn Frequency Evidence</h2>
  <div class="info info-gold"><strong>Why this section exists:</strong> Posting twice daily on a company LinkedIn page and expecting employees to post daily about the company are common misconceptions about how the algorithm works. Sources: LinkedIn's own algorithm documentation, Hootsuite annual benchmark reports, Sprout Social publishing data, and Buffer's multi-year analysis.</div>
  <div id="ev-container"></div>
  <div class="info-navy"><strong>The practical test:</strong> Track engagement rate (comments + meaningful reactions ÷ impressions) rather than raw impressions. The engagement rate will be 3–5x higher on the quality approach — and that engagement rate triggers algorithmic amplification. <em>Post less. Mean it more.</em></div>
</div>

<!-- ═══════════════════════════════════════════ ECOSYSTEM -->

<div id="ecosystem" class="page">
  <h2>The Content Ecosystem</h2>
  <p>LYIS already produces more long-form content than most organisations its size. The opportunity is in repurposing. <strong>The rule: nothing gets published once.</strong></p>
  <div class="info info-teal"><strong>Every piece of long-form content generates at minimum 2 social posts.</strong> The work shifts from "what do I post today?" to "which piece of this week's content do I repurpose, and how?"</div>
  <div id="eco-container"></div>
  <div class="card" style="margin-top:20px">
    <div class="card-hdr" style="background:var(--navy);cursor:default"><span style="color:#fff;font-weight:600">📊 Monthly post volume from existing assets</span></div>
    <div class="card-body" style="display:block">
      <div style="display:grid;grid-template-columns:1fr 1fr;gap:8px;margin-bottom:14px">
        <div style="background:var(--lteal);border-radius:6px;padding:8px 12px;display:flex;justify-content:space-between;align-items:center"><span style="font-size:13px">Podcast (1 episode)</span><span class="tag" style="background:var(--teal)">3–4 posts</span></div>
        <div style="background:var(--lteal);border-radius:6px;padding:8px 12px;display:flex;justify-content:space-between;align-items:center"><span style="font-size:13px">Blog (4 posts)</span><span class="tag" style="background:var(--teal)">8 posts</span></div>
        <div style="background:var(--lteal);border-radius:6px;padding:8px 12px;display:flex;justify-content:space-between;align-items:center"><span style="font-size:13px">Magazine (quarterly)</span><span class="tag" style="background:var(--teal)">2–3/month</span></div>
        <div style="background:var(--lteal);border-radius:6px;padding:8px 12px;display:flex;justify-content:space-between;align-items:center"><span style="font-size:13px">Video databank</span><span class="tag" style="background:var(--teal)">4+/month</span></div>
        <div style="background:var(--lteal);border-radius:6px;padding:8px 12px;display:flex;justify-content:space-between;align-items:center"><span style="font-size:13px">Community voices</span><span class="tag" style="background:var(--teal)">4/month</span></div>
        <div style="background:var(--lteal);border-radius:6px;padding:8px 12px;display:flex;justify-content:space-between;align-items:center"><span style="font-size:13px">Conference + programmes</span><span class="tag" style="background:var(--teal)">4–6/month</span></div>
      </div>
      <div class="info-navy"><strong>Total: ~25–30 posts per month</strong> — enough for a strong, consistent presence across all platforms without creating anything new from scratch.</div>
    </div>
  </div>
</div>

<!-- ═══════════════════════════════════════════ PILLARS -->

<div id="pillars" class="page">
  <h2>Content Pillars</h2>
  <p>Every post belongs to one of these pillars. This gives whoever manages social media a clear decision framework. Click each to expand.</p>
  <div id="pillars-container"></div>
</div>

<!-- ═══════════════════════════════════════════ CALENDAR -->

<div id="calendar" class="page">
  <h2>12-Month Calendar</h2>
  <p>Each month has a theme, anchor rationale, and weekly post plan. <span class="tag" style="background:var(--conf)">🏛️ Purple</span> = conference content active. <span class="tag" style="background:var(--blue)">📚 Blue</span> = Library course content.</p>
  <div class="month-nav" id="month-nav"></div>
  <div id="month-displays"></div>
</div>

<!-- ═══════════════════════════════════════════ CONFERENCE -->

<div id="conference" class="page">
  <h2>LYIS27 Conference Marketing Plan</h2>
  <div class="info info-conf"><strong style="color:var(--conf)">Core principle:</strong> Conference marketing is year-round storytelling. Every phase answers: 'why does this matter to me, and why now?' The LYIS26 recap is the most powerful piece of LYIS27 marketing you will ever produce.</div>
  <div class="card" style="margin-bottom:18px">
    <div class="card-body" style="display:block">
      <h3 style="margin-top:0">📅 Is April/May too early to start LYIS27 content?</h3>
      <p style="font-size:13px">No. In April and May you're still sharing LYIS26 recap content — which <em>is</em> your best LYIS27 marketing. Introduce LYIS27 as a single soft line within a recap post. The two stories coexist: <em>look how good this was</em> → <em>imagine being there next time.</em><br><br><strong>Soft seed April–May. Build the story June–August. Proper Save the Date September.</strong></p>
    </div>
  </div>
  <div id="conf-phases"></div>
</div>

<!-- ═══════════════════════════════════════════ LIBRARY -->

<div id="library" class="page">
  <h2>LYISL Library Course — Marketing Plan</h2>
  <div class="info info-blue"><strong style="color:var(--blue)">Important:</strong> The LYISL events in Singapore (7–8 May) and Kuala Lumpur (11–12 May) <em>are</em> the Library course — they are the same thing. LYISL is the format name; the Library course is the content. All marketing is one unified campaign.<br><br><strong>Dual-audience principle:</strong> Librarians need to hear about professional identity and elevated role. Principals need to hear about school improvement and staff investment. Every post should be written for one of these two people — not a vague middle ground that reaches neither.</div>

  <div style="background:#fff;border:1px solid var(--lteal);border-radius:10px;padding:16px;margin-bottom:20px">
    <div style="display:grid;grid-template-columns:repeat(4,1fr);gap:10px;margin-bottom:16px">
      <div style="background:var(--navy);border-radius:8px;padding:10px 12px;text-align:center"><div style="font-size:16px;font-weight:700;color:var(--gold)">2 Days</div><div style="font-size:10px;color:#9aafc4;letter-spacing:1px;text-transform:uppercase;margin-top:2px">Duration</div></div>
      <div style="background:var(--navy);border-radius:8px;padding:10px 12px;text-align:center"><div style="font-size:16px;font-weight:700;color:var(--gold)">5</div><div style="font-size:10px;color:#9aafc4;letter-spacing:1px;text-transform:uppercase;margin-top:2px">Modules</div></div>
      <div style="background:var(--navy);border-radius:8px;padding:10px 12px;text-align:center"><div style="font-size:16px;font-weight:700;color:var(--gold)">In-Person</div><div style="font-size:10px;color:#9aafc4;letter-spacing:1px;text-transform:uppercase;margin-top:2px">Format</div></div>
      <div style="background:var(--navy);border-radius:8px;padding:10px 12px;text-align:center"><div style="font-size:16px;font-weight:700;color:var(--gold)">LYIS-L</div><div style="font-size:10px;color:#9aafc4;letter-spacing:1px;text-transform:uppercase;margin-top:2px">Certificate</div></div>
    </div>
    <div style="display:grid;grid-template-columns:1fr 1fr;gap:14px">
      <div><div style="font-size:10px;font-weight:700;color:var(--blue);letter-spacing:1.5px;text-transform:uppercase;margin-bottom:6px">Dates</div><div style="font-size:13px">🇸🇬 Singapore · 7–8 May 2026</div><div style="font-size:13px;margin-top:4px">🇲🇾 Kuala Lumpur · 11–12 May 2026</div></div>
      <div><div style="font-size:10px;font-weight:700;color:var(--blue);letter-spacing:1.5px;text-transform:uppercase;margin-bottom:6px">Course Leader</div><div style="font-size:13px;font-weight:600">Dr Sarah Pavey MSc FCLIP FRSA</div><div style="font-size:12px;color:var(--slate);line-height:1.5;margin-top:3px">20+ years experience · CILIP Fellowship · Author: The Innovative School Librarian, Playing Games in the Library, The Networked Librarian</div></div>
    </div>
  </div>

  <h3>The 5-Week Video Campaign</h3>
  <div class="info info-teal"><strong>The engine of this campaign is Dr Sarah Pavey's five module videos.</strong> One video per week in the five weeks leading up to each event. Each gives genuine insight — free value that also functions as the best possible course preview. Librarians and principals both get to see the quality of thinking before they commit. This is far more persuasive than any course description.</div>
  <div id="lib-campaign"></div>

  <h3 style="margin-top:24px">The 5 Modules — Dual Audience Messaging</h3>
  <p style="font-size:13px;margin-bottom:14px">For each module video post, write the caption for one audience. These are the angles for each module.</p>
  <div id="lib-modules"></div>

  <div class="info-navy" style="margin-top:16px"><strong>Dr Sarah Pavey — how to feature her:</strong> Don't reduce her to a credential list. Every post featuring her should lead with a question she's exploring or a position she holds on where school librarianship is going. If you can get even a 30-second talking-head clip of her saying something provocative about the future of school libraries, that single piece of content will outperform everything else in this campaign.</div>
</div>

<!-- ═══════════════════════════════════════════ LYIS-Q -->

<div id="lyisq" class="page">
  <h2>LYIS-Q — Marketing Plan</h2>
  <div class="info info-teal">LYIS-Q is marketed across three audiences simultaneously throughout the year. Each needs a different message — but they can coexist in the same content plan without competing.</div>

  <div style="display:grid;grid-template-columns:1fr 1fr 1fr;gap:12px;margin-bottom:24px">
    <div style="background:var(--green);color:#fff;border-radius:10px;padding:16px 14px">
      <div style="font-size:13px;font-weight:700;margin-bottom:6px">🎓 Current cohort</div>
      <div style="font-size:12px;opacity:.9;line-height:1.6">Celebrate progress. Build community. Collect midpoint Reels. Make them feel seen and proud of what they're doing.</div>
    </div>
    <div style="background:var(--blue);color:#fff;border-radius:10px;padding:16px 14px">
      <div style="font-size:13px;font-weight:700;margin-bottom:6px">📋 Next cohort</div>
      <div style="font-size:12px;opacity:.9;line-height:1.6">Applications open July. Recruitment peaks September. Lead with transformation: 'By the end of LYIS-Q, you will have...'</div>
    </div>
    <div style="background:var(--navy);color:#fff;border-radius:10px;padding:16px 14px">
      <div style="font-size:13px;font-weight:700;margin-bottom:6px">💡 General awareness</div>
      <div style="font-size:12px;opacity:.9;line-height:1.6">'What is LYIS-Q?' for people who've never heard of it. The participant Reels do this work automatically — let them run.</div>
    </div>
  </div>

  <h3>The Midpoint Video Brief</h3>
  <div class="info info-gold">You're at the midpoint of the current cohort now. This is the moment to collect participant videos — one question per person, 30–60 seconds, filmed on their phone. Assign one question per person so you get a series of distinct, focused clips rather than everyone answering the same thing.</div>

  <div style="background:#fff;border:1px solid var(--lteal);border-radius:10px;overflow:hidden;margin-bottom:20px">
    <div style="background:var(--green);padding:10px 16px"><span style="font-weight:700;color:#fff;font-size:13px">The outreach message</span></div>
    <div style="padding:14px 16px;font-size:13px;color:var(--navy);line-height:1.8;font-style:italic;border-bottom:1px solid var(--lteal)">"Hi [name], we're at the halfway point of LYIS-Q and we'd love to capture this in your own words. Would you be willing to film a short video — 30 to 60 seconds, on your phone, wherever you are — answering just one question? Your question is: <strong>[INSERT FROM LIST BELOW]</strong>. No script needed, no perfect lighting. Just you, speaking honestly. We may use it on our social channels and will always check with you before posting anything."</div>
    <div style="padding:14px 16px">
      <div style="font-size:11px;font-weight:700;color:var(--green);letter-spacing:1.5px;text-transform:uppercase;margin-bottom:10px">Assign one question per participant</div>
      <div id="lyisq-questions"></div>
    </div>
  </div>

  <h3>Timeline</h3>
  <div id="lyisq-timeline"></div>

  <div style="background:#fff;border:1px solid var(--lteal);border-radius:10px;padding:14px 16px;margin-top:8px">
    <div style="font-size:11px;font-weight:700;color:var(--green);letter-spacing:1.5px;text-transform:uppercase;margin-bottom:8px">Tips to send participants once they agree</div>
    <div style="display:grid;grid-template-columns:1fr 1fr;gap:8px">
      <div style="background:var(--lteal);border-radius:6px;padding:8px 11px;font-size:12px;color:var(--navy)">Film vertically — better for Reels and Stories</div>
      <div style="background:var(--lteal);border-radius:6px;padding:8px 11px;font-size:12px;color:var(--navy)">Natural light facing a window works best</div>
      <div style="background:var(--lteal);border-radius:6px;padding:8px 11px;font-size:12px;color:var(--navy)">Don't read from a script — talk to a colleague</div>
      <div style="background:var(--lteal);border-radius:6px;padding:8px 11px;font-size:12px;color:var(--navy)">Stumble? Pause and start the sentence again</div>
      <div style="background:var(--lteal);border-radius:6px;padding:8px 11px;font-size:12px;color:var(--navy)">Aim for 30–60 seconds — shorter is better</div>
      <div style="background:var(--lteal);border-radius:6px;padding:8px 11px;font-size:12px;color:var(--navy)">Add captions before posting — always</div>
    </div>
  </div>
</div>

<!-- ═══════════════════════════════════════════ PD -->

<div id="pd" class="page">
  <h2>PD Sessions — Marketing Rhythm</h2>
  <p>LYIS runs PD sessions almost every week. The solution to not over- or under-promoting is a tiered rhythm: monthly overview, weekly content-led spotlight, day-before nudge, post-session takeaway.</p>
  <div class="info info-gold"><strong>The principle:</strong> Every PD session post should give something valuable even to people who don't register. A post about 'Preventing Burnout' should include one genuine insight — not just a date and a link. This is what separates LYIS from organisations that just broadcast their schedule.</div>
  <div id="pd-rhythm"></div>
  <h3 style="margin-top:24px">Upcoming PD Sessions</h3>
  <div style="background:#fff;border-radius:10px;border:1px solid var(--lteal);overflow:hidden;margin-bottom:16px">
    <div class="pd-table-hdr">
      <div style="font-size:10px;font-weight:700;color:var(--gold);letter-spacing:1px;text-transform:uppercase">#</div>
      <div style="font-size:10px;font-weight:700;color:var(--gold);letter-spacing:1px;text-transform:uppercase">Date</div>
      <div style="font-size:10px;font-weight:700;color:var(--gold);letter-spacing:1px;text-transform:uppercase">Session</div>
      <div style="font-size:10px;font-weight:700;color:var(--gold);letter-spacing:1px;text-transform:uppercase">Type</div>
    </div>
    <div id="pd-table"></div>
  </div>
  <div class="info-navy"><strong>Sessions to prioritise for content-led spotlights:</strong> <span style="color:var(--gold)">Making Mental Health Visible</span> (Apr 25), <span style="color:var(--gold)">Preventing Burnout</span> (May 16), <span style="color:var(--gold)">Designing the Perfect School</span> (Jun 13), and <span style="color:var(--gold)">Building Your Personal Brand</span> (Jul 17). These four topics resonate beyond the existing LYIS community and are worth investing in content-led posts rather than reminders only.</div>
</div>

<!-- ═══════════════════════════════════════════ PLATFORMS -->

<div id="platforms" class="page">
  <h2>Platform Guide</h2>
  <p>LinkedIn and Instagram need to feel like the same brand in different registers — same values, different voice and aesthetic. Facebook supports community. YouTube is a long-term search asset.</p>
  <div id="platforms-container"></div>
</div>

<!-- ═══════════════════════════════════════════ CHECKLIST -->

<div id="checklist" class="page">
  <h2>Handover Checklist</h2>
  <p>Before leaving, complete as many of these as possible. Each item is a gift to your successor — it removes the blank-page problem and gives them a running start.</p>
  <div class="check-section">
    <div class="check-hdr" style="background:var(--orange)">⚡ Immediate — do now</div>
    <div class="check-item"><div class="check-box"></div><p>Edit the LYIS26 recap reel — 60–90s, music-led. The single most valuable thing you can produce before leaving.</p></div>
    <div class="check-item"><div class="check-box"></div><p>Send the LYIS-Q midpoint video brief to current cohort participants — one question per person.</p></div>
    <div class="check-item"><div class="check-box"></div><p>Post the LYISL Library course launch announcement — 5 weeks out from Singapore (7 May).</p></div>
    <div class="check-item"><div class="check-box"></div><p>Collect attendee quotes from LYIS26 — aim for 5. Name, face, genuine words.</p></div>
    <div class="check-item"><div class="check-box"></div><p>Pull 15 quotes from the LYIS book and brief a designer on quote cards.</p></div>
  </div>
  <div class="check-section">
    <div class="check-hdr" style="background:var(--teal)">📋 Before you leave</div>
    <div class="check-item"><div class="check-box"></div><p>Set up Buffer or Later and schedule at least 6 weeks of content ahead.</p></div>
    <div class="check-item"><div class="check-box"></div><p>Create a shared Google Drive folder: this plan, brand assets, member quote bank, conference footage, Dr Pavey videos.</p></div>
    <div class="check-item"><div class="check-box"></div><p>Write a 1-page brand voice guide: tone, what LYIS says, what LYIS never says, example posts that worked.</p></div>
    <div class="check-item"><div class="check-box"></div><p>Reach out to 3–4 returning conference attendees for 'why I return' videos or quotes (summer content).</p></div>
    <div class="check-item"><div class="check-box"></div><p>Designate someone at the Singapore/KL Library course events to capture live content — Stories + 1 LinkedIn post per day.</p></div>
    <div class="check-item"><div class="check-box"></div><p>Set up a monthly reminder to collect member quotes — the system that keeps content human.</p></div>
  </div>
  <div class="check-section">
    <div class="check-hdr" style="background:var(--navy)">🤝 For your successor</div>
    <div class="check-item"><div class="check-box"></div><p>Share this HTML file and the interactive React version (GitHub / CodeSandbox link).</p></div>
    <div class="check-item"><div class="check-box"></div><p>Walk them through the content ecosystem — which asset produces which posts.</p></div>
    <div class="check-item"><div class="check-box"></div><p>Explain the three LYIS-Q audiences and the Library course dual-audience principle.</p></div>
    <div class="check-item"><div class="check-box"></div><p>Introduce them to 2–3 LYIS members who are reliable content contributors.</p></div>
    <div class="check-item"><div class="check-box"></div><p>Share login access for all social platforms, scheduling tools, and analytics dashboards.</p></div>
  </div>
  <div class="info-navy" style="margin-top:8px"><strong>The handover note:</strong> What you're leaving behind isn't just a calendar — it's a way of thinking about content. The best gift you can give your successor is a simple decision framework: <em>Which pillar is this? Does it give value first? Is it consistent with our voice?</em> If they can answer those three questions, the rest follows.</div>
</div>

<script>
// ═══════════════════════════════════════ DATA

const EVIDENCE = [
  {claim:"Posting twice daily on a company page actively reduces reach",evidence:"LinkedIn's algorithm detects multiple posts from the same account within 24 hours and suppresses the second post. Each new post cannibalises your previous one. Documented in LinkedIn's own creator guidance and confirmed by Hootsuite, Sprout Social, and Buffer data across millions of accounts.",rec:"Maximum 1 post per day. Optimal: 3–5 per week for company pages with at least 18 hours between posts."},
  {claim:"Asking employees to post daily about the company trains the algorithm to ignore them",evidence:"Personal profiles posting daily only maintain reach when content is genuinely varied in format and authentically personal in voice. LinkedIn's internal data shows accounts posting 5+ times per week without format variety see reach decline by up to 30% within 6 weeks.",rec:"Employees should post about their own thinking and expertise — with LYIS as context, not the subject. Occasional genuine sharing outperforms daily obligation posting."},
  {claim:"Engagement rate determines reach — not post volume",evidence:"LinkedIn shows every post to a small 'test audience' first. If it earns meaningful comments in the first 60–90 minutes, it is amplified significantly. Ten posts with zero engagement = near-zero reach. One post with 30 genuine comments = substantial organic amplification.",rec:"Build posts that invite response: questions, contrarian takes, personal stories. A post shared by 3 employees with genuine commentary will outreach a daily posting schedule."},
  {claim:"Over-posting creates banner blindness — followers stop seeing you",evidence:"Audiences who see the same brand multiple times per day begin to scroll past automatically. Well-documented in digital marketing research (Nielsen Norman Group). Especially acute on professional networks where attention is limited.",rec:"Scarcity creates attention. If people know LYIS posts 3–4 times per week and every post is worth reading, they will seek it out. Daily variable-quality posting trains people to filter you out."},
];

const ECOSYSTEM = [
  {source:"Monthly Podcast",output:"3–4 posts per episode",posts:["60s audiogram or video clip — the most compelling 60 seconds, captioned. Post to Instagram Reels and LinkedIn native video on episode launch day.","Pull quote card — one memorable line, designed as an Instagram graphic. Post mid-week after launch.","LinkedIn teaser post — reframe as a standalone insight. Give context, provide the link at the end. Never open with 'Listen to our new podcast.'","Facebook discussion prompt — 'Our latest guest argues [X]. Do you agree?' Starts a conversation, extends the episode's life."]},
  {source:"Weekly Blog",output:"2 posts per blog post",posts:["LinkedIn post — give 80% of the value in the post itself. End with: 'link in comments.' Never open with 'Read our latest blog post.'","Instagram quote card — pull the most shareable sentence. Design it cleanly. Post 2–3 days after LinkedIn."]},
  {source:"Quarterly Magazine",output:"8–10 posts per issue",posts:["Cover reveal — treat it like a book launch: one strong image, a line about what's inside, a tone of celebration.","Feature spotlight (weeks 2–6) — one article per fortnight, teased with the key idea and contributor's name.","Contributor spotlight — celebrate members who wrote for it. Tag them if possible.","Quote cards (3–4 per issue) — pull the best lines. Design them. Space them out.","Behind the editorial — a short post on what went into building the issue."]},
  {source:"Video Databank (incoming)",output:"4+ posts per month",posts:["60–90s Instagram Reels — members speaking to camera perform exceptionally well. Always add captions.","LinkedIn native video — same clip posted natively (3x the reach of linked content).","YouTube Shorts — same clips with searchable, question-based titles.","Conference highlight clips — one great clip per month from the archives, not all at once."]},
];

const PILLARS = [
  {id:"community",icon:"🌍",name:"Community & Voices",color:"#2a7d6f",ratio:"30%",desc:"Member spotlights, peer perspectives, real stories. Awareness days become far more powerful when paired with a member voice rather than a branded graphic.",formats:["Member quote card","Short video interview (60–90s)","Poll / question prompt","Awareness day + member voice ('We asked [name]...')"],platforms:["LinkedIn","Instagram","Facebook"]},
  {id:"insight",icon:"💡",name:"Leadership Insight",color:"#1a2744",ratio:"25%",desc:"Research-backed ideas, practical frameworks, reflections. Often repurposed from the blog or podcast.",formats:["Blog-led carousel (5 slides)","Podcast clip teaser","Quote from LYIS book","LinkedIn long-form post"],platforms:["LinkedIn","YouTube"]},
  {id:"ecosystem",icon:"🎙",name:"Content Ecosystem",color:"#c05c7a",ratio:"20%",desc:"Repurposed from magazine, podcast, blog, video databank. Every piece of long-form content feeds social — nothing published once.",formats:["Podcast pull quote card","Blog teaser as LinkedIn insight","Magazine article spotlight","Video databank clip (Reel + LinkedIn native)"],platforms:["LinkedIn","Instagram","Facebook","YouTube"]},
  {id:"education",icon:"📚",name:"Practical Resources",color:"#c9933a",ratio:"15%",desc:"Useful, shareable content that gives value whether or not someone is a member.",formats:["Book excerpt graphic","Checklist / framework","Reading list","Pre/post conference prep guide"],platforms:["LinkedIn","Instagram","Facebook"]},
  {id:"behind",icon:"🔎",name:"Behind the Organisation",color:"#6b7fa3",ratio:"5%",desc:"Humanise the brand — primarily for Instagram and Facebook. More personal, more candid.",formats:["Team moment","Event prep peek","Values post","Milestone celebration"],platforms:["Instagram","Facebook"]},
  {id:"conf",icon:"🏛",name:"Conference Content",color:"#7b3fa0",ratio:"Woven in",desc:"LYIS27-specific storytelling. Never just a poster or registration reminder.",formats:["Destination story post","'Why I return' attendee story","Speaker question-led announcement","Attendee quote from previous year"],platforms:["LinkedIn","Instagram","Facebook"]},
  {id:"library",icon:"📖",name:"LYISL Library Course",color:"#2563a8",ratio:"5-week window",desc:"The LYISL in-person events ARE the Library course. Dual audience: librarians (professional identity) and principals (staff investment). Dr Pavey's 5 module videos are the campaign engine.",formats:["Dr Pavey module video (1 per week, 5 weeks out)","Librarian identity post","Principal case-for-investment post","Live event Stories","Post-event testimonial Reel"],platforms:["LinkedIn","Instagram","Facebook"]},
  {id:"lyisq",icon:"🎓",name:"LYIS-Q",color:"#1a7a4a",ratio:"Woven in",desc:"The principal qualification programme — marketed to current cohort (celebrate), next cohort (recruit), and general audiences (educate) simultaneously.",formats:["Cohort participant video Reel","'What I'm learning' quote card","Application open announcement","'What is LYIS-Q?' explainer post"],platforms:["LinkedIn","Instagram"]},
  {id:"pd",icon:"📗",name:"PD Sessions",color:"#8b5e3c",ratio:"Weekly rhythm",desc:"Weekly LYIS PD sessions — monthly overview, weekly content-led spotlight, day-before nudge, post-session takeaway. Every post gives value even to non-registrants.",formats:["Monthly PD round-up (1st Monday)","Weekly session spotlight (topic-led)","Day-before reminder (Stories + Facebook)","Post-session key takeaway"],platforms:["LinkedIn","Facebook","Instagram"]},
];

const PILLAR_MAP = {};
PILLARS.forEach(p => PILLAR_MAP[p.id] = p);

const CONF_PHASES = [
  {title:"Phase 1: Recap & Seed",period:"April – May 2026",color:"#6b7fa3",mood:"Reflective warmth → quiet curiosity",desc:"LYIS26 just finished. The recap content IS your best LYIS27 marketing. Introduce LYIS27 as a single whispered line within a recap post — not a new campaign.",tactics:[
    {type:"LYIS26 Recap Reel",desc:"60–90s music-led highlight video. Real faces, real energy. Post to all platforms. This single piece of content will do more for LYIS27 registrations than any poster.",asset:"Conference footage — edit immediately"},
    {type:"Attendee quote card series (3–5)",desc:"Space across April and May. Real name, real face, genuine words. Ask for these on the final conference day.",asset:"Collect on-site / within days"},
    {type:"Post-conference reflection (LinkedIn)",desc:"300 words on one key theme that emerged. Not a summary — a reflection. Positions LYIS as thinkers, not just event organisers.",asset:"Write fresh from conference notes"},
    {type:"LYIS27 soft seed",desc:"One line only at the end of a recap post: 'We're already thinking about LYIS27. We can tell you it's somewhere remarkable.' Nothing more.",asset:"Location confirmed"},
    {type:"Destination story (non-promo)",desc:"A post about the LYIS27 location framed as genuine interest — its history, culture, why it's meaningful for educators. Zero promotional language.",asset:"Research + write fresh"},
  ]},
  {title:"Phase 2: Build the Story",period:"June – September 2026",color:"#2a7d6f",mood:"Anticipation building — something is being made",desc:"One conference post per fortnight, woven into regular content. Build narrative, not noise. Make people feel like they're watching something take shape.",tactics:[
    {type:"'Why I return' series (3–4 stories)",desc:"Ask returning attendees: 'What keeps bringing you back?' 60 seconds max each. Your most persuasive conference content — free to produce.",asset:"Collect from returning members"},
    {type:"Behind the planning",desc:"'When we design a conference for school leaders, we ask ourselves...' A window into the intention, not the logistics.",asset:"Write fresh / short video"},
    {type:"Destination immersive post",desc:"A neighbourhood, a restaurant, the feel of the city. 'Here's where we're headed.' Make people feel they're already there.",asset:"Research + photography"},
    {type:"Speaker announcement #1 (question-led)",desc:"'We've invited someone spending their career asking: [question]...' Three sentences on why that matters now. Question first, name second.",asset:"Speaker confirmed"},
    {type:"Save the Date — proper launch (September)",desc:"Design-led. Location-featured. Feels like a personal invitation. 'LYIS27. [Location]. [Date]. We'd love you to be there.'",asset:"Design fresh — must look beautiful"},
  ]},
  {title:"Phase 3: Steady Drumbeat",period:"October – December 2026",color:"#c9933a",mood:"Reasons to come, not reminders to register",desc:"One conference post per week. Each one answers: 'why does this matter to me?' — not 'have you registered yet?' This is where most organisations go wrong.",tactics:[
    {type:"Speaker series (question-led)",desc:"Each confirmed speaker gets a post built around their question or theme. Lead with the question, not the name.",asset:"Speaker list"},
    {type:"Conference themes — not the schedule",desc:"'This year we're exploring: [theme 1], [theme 2], [theme 3].' A values statement, not a brochure.",asset:"Programme development"},
    {type:"'Who's coming to LYIS27?' post",desc:"Ask people to comment their school or country. Creates social proof, shows geographic breadth, drives algorithm amplification. Use once — powerful used sparingly.",asset:"Write fresh"},
    {type:"'What I wish I'd known' post",desc:"A returning attendee answers this honestly. Removes hesitation for first-timers, rekindles excitement in returning ones.",asset:"Collect from returning member"},
    {type:"Early bird / registration (outcome-led)",desc:"'Two days that have a way of changing the year that follows.' Mention the deadline once. The community converts — not urgency tactics.",asset:"Registration data"},
  ]},
  {title:"Phase 4: Final Countdown",period:"January – March 2027",color:"#c05c3a",mood:"Urgency + excitement — it's almost here",desc:"Weekly conference content from January. The week of and the week after the conference are your two biggest content moments of the year.",tactics:[
    {type:"Weekly countdown posts (12 to 1)",desc:"'X weeks to go — here's one thing we're excited about.' Each week spotlights something different: speaker theme, city, workshop format, community tradition.",asset:"Programme confirmed"},
    {type:"Practical destination guide",desc:"'Where to stay, what to eat, what to do the evening you arrive.' Posts like this get saved and forwarded by confirmed attendees.",asset:"Research + write"},
    {type:"Live conference content",desc:"Instagram Stories throughout conference days. One LinkedIn post per day from the room. Raw and genuine beats polished and delayed.",asset:"Capture live"},
    {type:"Post-conference warmth (within 48hrs)",desc:"'Thank you for LYIS27.' Short, genuine, image-led. Not the recap — the immediate human moment.",asset:"Write + photo post-event"},
    {type:"LYIS27 Recap Reel — seeds LYIS28",desc:"60–90s highlight reel. Post within one week. This is now your first piece of LYIS28 marketing.",asset:"Edit within the week — highest priority"},
  ]},
];

const LIB_CAMPAIGN = [
  {week:"5 weeks out",date:"~1st April",type:"Both",title:"Course launch announcement",content:"'The school librarian's role has changed fundamentally. Bookshelves and borrowing systems were just the beginning.' Introduce the LYISL Library course, Dr Sarah Pavey, and both locations. Lead with the evolved role — not dates and prices.",asset:"Course page + Dr Pavey bio + registration link",bg:"#f0f4ff",border:"#2563a8"},
  {week:"4 weeks out",date:"~8th April",type:"Both",title:"Module 1 video — Strategic Leadership",content:"Post Dr Pavey's Module 1 video natively on LinkedIn and as Instagram Reel. LinkedIn (principals): 'What would it mean for your school if your librarian led strategically — not just managed resources?' Instagram (librarians): 'The librarian as strategic leader. What that means, and how to become one.'",asset:"Dr Pavey Module 1 video",bg:"#f0f4ff",border:"#2563a8"},
  {week:"3 weeks out",date:"~15th April",type:"Librarian-led",title:"Module 2 video — Inclusive Learning Environments",content:"LinkedIn (principals): 'Your library is one of the few spaces every student can claim as their own — if it's designed that way.' Instagram (librarians): 'In international schools, inclusion is a design challenge. This module shows you how to meet it.'",asset:"Dr Pavey Module 2 video",bg:"#f0f4ff",border:"#2563a8"},
  {week:"2 weeks out",date:"~22nd April",type:"Split messaging",title:"Module 3 video + Principal post",content:"Two posts this week. (1) Dr Pavey Module 3 video + librarian caption: 'What's on your shelves tells students who belongs in the world of knowledge.' (2) Separate principal post: 'When did you last audit your library collection through a cultural lens?'",asset:"Dr Pavey Module 3 video + write fresh",bg:"#f0f4ff",border:"#2563a8"},
  {week:"1 week out",date:"~29th April",type:"Both",title:"Modules 4 + 5 videos — final push",content:"Module 4 Monday: 'Research skills, information literacy, intellectual independence — this is what a great library actually builds.' Module 5 Wednesday: 'If your library's impact isn't visible to school leadership, it might as well not exist.' Friday: final registration reminder.",asset:"Dr Pavey Module 4 + 5 videos",bg:"#fff3e0",border:"#c05c3a"},
  {week:"Event week",date:"7–8 May (SG) + 11–12 May (KL)",type:"Both",title:"Live content from both events",content:"Instagram Stories throughout both events — Dr Pavey in session, delegates at work, energy in the room. LinkedIn: one post per day with a quote or insight from the room. If you can capture a 30s clip of Dr Pavey speaking to camera, post it immediately. It is the best possible marketing for future cohorts.",asset:"Capture live — designate someone to film",bg:"#f0f9f0",border:"#1a7a4a"},
  {week:"Post-event",date:"Week of 18th May",type:"Both — seeds next cohort",title:"Testimonial Reels + reflection",content:"Ask 2–3 attendees to film 30–60s: 'What are you taking back to your school from this course?' These become your best marketing for the next LYISL Library run. Also post a reflection from Dr Pavey or the LYIS team: 'What we heard from school librarians in Singapore and KL this week…'",asset:"Collect from attendees on final day",bg:"#f0f9f0",border:"#1a7a4a"},
];

const LIB_MODULES = [
  {num:1,title:"Strategic Leadership in International Library Settings",hook:"The school librarian's role has shifted. You're no longer managing a collection — you're leading a learning culture. What does strategic leadership actually look like from inside a library?",lib:"This module reframes your professional identity. If you've ever felt underestimated in your school — this is where that changes.",prin:"A librarian with strategic leadership skills doesn't just run a library. They shape curriculum, drive reading culture, and contribute to whole-school goals."},
  {num:2,title:"Designing Inclusive Learning Environments",hook:"Inclusion isn't a tick-box exercise. It's a design challenge — and school librarians are uniquely positioned to lead it. What does a truly inclusive library look like in an international context?",lib:"International schools serve students from dozens of countries and cultures. This module gives you the frameworks to design a library that actually belongs to all of them.",prin:"Your library is one of the few spaces in school that every student can claim as their own. Module 2 gives your librarian the tools to make that true."},
  {num:3,title:"Resource Curation with Cultural Sensitivity",hook:"What's on your library shelves tells students who belongs in the world of knowledge — and who doesn't. Cultural sensitivity in resource curation isn't optional in international schools. It's the job.",lib:"This module gives you practical frameworks for auditing and building a collection that reflects the full range of your school community.",prin:"The books in your library communicate values. Module 3 ensures those values are the right ones — and gives your librarian the skills to keep them that way."},
  {num:4,title:"Fostering Lifelong Reading and Research Skills",hook:"The goal was never to teach students to use a library. It was to turn them into people who seek knowledge independently. How do we actually build that in an international school context?",lib:"This module moves from information literacy to genuine intellectual independence — and gives you the pedagogy to teach it.",prin:"Research and reading skills are among the most transferable things a student leaves school with. Module 4 shows how your librarian can be the person who builds them."},
  {num:5,title:"Measuring and Communicating Library Impact",hook:"If your library's impact isn't visible to school leadership, it might as well not exist. How do you measure what a great library actually does — and make sure the right people know about it?",lib:"This module gives you the language and tools to advocate for your library, your role, and the value you bring to school improvement.",prin:"How do you know if your library investment is working? Module 5 gives your librarian the frameworks to show you — in terms that matter to school leadership."},
];

const LYISQ_QUESTIONS = [
  "What's one thing LYIS-Q has made you think about differently as a leader?",
  "Finish this sentence: Before LYIS-Q, I thought… but now I think…",
  "What's one conversation from the course that has stayed with you — and why?",
  "If you could tell an aspiring principal one thing you've learned so far, what would it be?",
  "What has being part of this cohort given you that you didn't expect?",
  "What question has the course made you ask yourself that you hadn't asked before?",
  "Halfway through — what are you taking back into your school this term?",
];

const LYISQ_TIMELINE = [
  {period:"April 2026 — now",action:"Collect midpoint videos",detail:"Reach out this week. One question per participant. Space videos across May–June — don't post all at once.",color:"#1a7a4a"},
  {period:"May – June 2026",action:"Reels roll out (4 videos)",detail:"One per fortnight on Instagram + LinkedIn. Caption format: 'Halfway through LYIS-Q, we asked [name]: [question]'",color:"#1a7a4a"},
  {period:"June 2026",action:"'What is LYIS-Q?' awareness post",detail:"A plain-language explainer for people who've never heard of the programme. End with: applications for the next cohort open soon.",color:"#2563a8"},
  {period:"July 2026",action:"Applications open + final current cohort Reel",detail:"'Applications for the next LYIS-Q cohort are now open.' Lead with transformation. Include a quote from a current cohort member.",color:"#2563a8"},
  {period:"September 2026",action:"Final recruitment push — applications close",detail:"Lead with: 'By this time next year, you could be...' Include a quote from a current cohort member. This is your strongest recruitment post.",color:"#c05c3a"},
];

const PD_RHYTHM = [
  {format:"Monthly Round-Up",when:"First Monday of every month",platform:"LinkedIn + Facebook",how:"List the month's sessions — each framed as the question it answers, never just title and date. Pin this post at the top of the page for the month.",example:"'Here's what we're exploring in the LYIS PD calendar this May…' [session 1: question it answers] [session 2: question] Register at [link]."},
  {format:"Weekly Session Spotlight",when:"Monday or Tuesday before each session",platform:"LinkedIn (primary) + Instagram",how:"Lead with the idea or question the session will explore. Give something valuable in the post itself, then mention the session. The post should be worth reading even if someone doesn't register.",example:"For 'Preventing Burnout': 'One in three international school teachers reports feeling isolated in their role. But mental health in schools isn't just a teacher issue — it's a culture issue. Here's what we know about building schools where people can actually say how they're doing…' Then: 'We're exploring this on May 16th. Join us.' Link."},
  {format:"Day-Before Reminder",when:"Day before each session (or morning of)",platform:"Instagram Stories + Facebook",how:"Short and simple. Just: 'Tomorrow: [session title]. Still a few spots left. Link in bio.' On Stories: a countdown sticker to the session start time.",example:"Instagram Story: session title card + countdown timer + 'Register — link in bio'."},
  {format:"Post-Session Takeaway",when:"Within 24–48 hours after each session",platform:"LinkedIn",how:"100–150 words — one key idea that landed, or one question the session raised. Ask the facilitator or a participant for a one-line quote.",example:"'Yesterday's session on burnout left us with one thought: the schools that protect their staff aren't the ones with wellness programmes — they're the ones where leaders model boundaries. [Quote]. Our next session: [date/title]. Register at [link].'"},
];

const PD_SESSIONS = [
  {num:32,date:"Wed 25th March",title:"The LYIS Principal's Society (Meet 6)",type:"Community",hi:false},
  {num:33,date:"Thu 26th March",title:"The Teacher's Toolbox: Strategies for Language Success",type:"PD",hi:false},
  {num:34,date:"31st March",title:"Pedagogical Frameworks and Professional Learning: Developing A Professional Learning Cycle",type:"PD",hi:false},
  {num:35,date:"Thu 2nd April",title:"A Whole-School Approach to Academic and College Advising Amidst Insane Competition",type:"PD",hi:false},
  {num:36,date:"Thu 23rd April",title:"The LYIS Principal's Society (Meet 7)",type:"Community",hi:false},
  {num:37,date:"Sat 25th April",title:"Making Mental Health Visible in School Culture ⭐",type:"PD",hi:false},
  {num:38,date:"Tue 28th April",title:"EmpowerHer",type:"PD",hi:false},
  {num:39,date:"Thu 7th May",title:"LYISL Library Course | Singapore — Day 1",type:"In-Person",hi:true},
  {num:40,date:"Fri 8th May",title:"LYISL Library Course | Singapore — Day 2",type:"In-Person",hi:true},
  {num:41,date:"Mon 11th May",title:"LYISL Library Course | KL — Day 1",type:"In-Person",hi:true},
  {num:42,date:"Tue 12th May",title:"LYISL Library Course | KL — Day 2",type:"In-Person",hi:true},
  {num:43,date:"Thu 14th May",title:"Becoming a Senior Leader",type:"PD",hi:false},
  {num:44,date:"Sat 16th May",title:"Preventing Burnout: What Educators Need Before It's Too Late ⭐",type:"PD",hi:false},
  {num:45,date:"20th May",title:"Data and Student Supports: What School Leaders Should Know",type:"PD",hi:false},
  {num:46,date:"Mon 25th May",title:"The LYIS Principal's Society (Meet 8)",type:"Community",hi:false},
  {num:47,date:"28th May",title:"Evaluating and Monitoring Your Professional Learning and Pedagogical Framework",type:"PD",hi:false},
  {num:48,date:"Sat 13th June",title:"Designing the Perfect School: Challenge or Opportunity? ⭐",type:"PD",hi:false},
  {num:49,date:"Thu 17th July",title:"Building Your Personal Brand ⭐",type:"PD",hi:false},
  {num:50,date:"Tue 25th June",title:"The LYIS Principal's Society (Meet 9)",type:"Community",hi:false},
];

const PLATFORMS = [
  {name:"LinkedIn",badge:"PRIMARY · Highest ROI",audience:"Serving principals, aspiring leaders, school leadership teams",freq:"3–4x per week (company page). Personal profiles: max 1x daily, genuinely varied content only.",best:"Long-form posts, carousels, thought leadership, polls, podcast teasers, blog-led posts, native video",avoid:"Twice-daily posting (reduces reach). Hard sells. 'Check out our latest blog.' Not engaging back in comments.",tip:"LinkedIn rewards dwell time and early engagement. First line is everything. Posts earning comments in the first 60–90 minutes get amplified to 10x more people."},
  {name:"Instagram",badge:"SECONDARY · Brand & Visual Storytelling",audience:"Aspiring principals, younger leaders, visual learners — distinct identity from LinkedIn",freq:"3–4x per week feed + Stories daily (low effort, ephemeral)",best:"Quote cards, Reels (30–90s), carousels, behind-the-scenes, event energy, podcast audiograms",avoid:"Mirroring LinkedIn content without adaptation. Too much text in images. Inconsistent visual identity.",tip:"Instagram and LinkedIn should feel like the same brand in different registers. Stories are your low-effort, high-frequency touchpoint: polls, questions, quick updates."},
  {name:"Facebook",badge:"SUPPORTING · Community & Discussion",audience:"Established principals, existing members — skews slightly older",freq:"2–3x per week",best:"Discussion prompts, event announcements, community warmth posts, adapted LinkedIn content",avoid:"Using Facebook as a billboard. Post-and-ghost kills organic reach. Identical LinkedIn content with no adaptation.",tip:"Facebook rewards genuine community interaction above all else. A prompt inviting personal stories outperforms any graphic. Reply to every comment."},
  {name:"YouTube",badge:"LONG-TERM · Search Asset",audience:"All audiences — especially aspiring principals researching international school leadership",freq:"1–2 uploads per month to start",best:"Podcast video versions, webinar highlights, member interview series, conference session extracts",avoid:"Raw unedited recordings. Generic titles. Using it as a dump for everything.",tip:"YouTube is a search engine. Every video needs a keyword-rich title answering a question a principal would actually Google. Think: 'How to become an international school principal' — not 'LYIS Webinar March 2027.'"},
];

const MONTHS = [
  {month:"April 2026",conf:true,theme:"Conference Recap + LYISL Library Campaign Begins",anchor:"LYIS26 just finished. The Library course campaign (5-week video drip) starts now. Running in parallel: LYIS26 recap, LYIS27 soft seed, LYIS-Q midpoint video collection.",
    weeks:[
      {week:1,posts:[
        {p:"conf",type:"LYIS26 Recap Reel",plat:"All platforms",text:"60–90s music-led highlight video. Real faces, real energy. Post as Instagram Reel, LinkedIn native video, Facebook. No hard CTA — the footage does the selling. Number one post-conference priority.",asset:"Conference footage — edit immediately"},
        {p:"library",type:"Library Course launch announcement (5 weeks out)",plat:"LinkedIn + Instagram + Facebook",text:"'The school librarian's role has changed fundamentally.' Introduce the LYISL Library course, Dr Sarah Pavey, Singapore 7–8 May and KL 11–12 May. Lead with the evolved role — not dates and prices.",asset:"Course page + Dr Pavey bio + registration link"},
        {p:"pd",type:"Monthly PD round-up",plat:"LinkedIn + Facebook",text:"First Monday of April: list the month's sessions, each framed as the question it answers — not just title and date. Pin this post.",asset:"April PD schedule"},
      ]},
      {week:2,posts:[
        {p:"library",type:"Module 1 video — Dr Pavey: Strategic Leadership (4 weeks out)",plat:"LinkedIn + Instagram",text:"LinkedIn caption (principals): 'What would it mean for your school if your librarian led strategically?' Instagram caption (librarians): 'The librarian as strategic leader. What that means, and how to become one.' Registration link at end of both.",asset:"Dr Pavey Module 1 video"},
        {p:"conf",type:"Attendee quote card #1",plat:"Instagram + Facebook",text:"First of 3–5 LYIS26 attendee quote cards. Real name, real face, genuine words.",asset:"Collect on-site / within days"},
        {p:"pd",type:"PD session spotlight",plat:"LinkedIn",text:"Content-led post ahead of the next upcoming session. Lead with the idea the session explores — give value in the post, then mention the date.",asset:"Session topic — write fresh"},
      ]},
      {week:3,posts:[
        {p:"library",type:"Module 2 video — Dr Pavey: Inclusive Learning Environments (3 weeks out)",plat:"LinkedIn + Instagram",text:"LinkedIn (principals): 'Your library is one of the few spaces every student can claim as their own — if it's designed that way.' Instagram (librarians): 'In international schools, inclusion is a design challenge. This module shows you how to meet it.'",asset:"Dr Pavey Module 2 video"},
        {p:"lyisq",type:"LYIS-Q midpoint — video collection week",plat:"Internal outreach",text:"Reach out to current LYIS-Q participants for their 30–60s video responses. Do NOT post these yet — collect this week, space across May–June. Ask warmly: 'We're at the halfway point and we'd love to capture this in your own words.'",asset:"Video brief — one question per participant"},
        {p:"ecosystem",type:"Podcast clip",plat:"Instagram + LinkedIn",text:"60s audiogram or video clip from this month's podcast. Caption with the key takeaway.",asset:"Monthly podcast"},
      ]},
      {week:4,posts:[
        {p:"library",type:"Module 3 video + Principal post (2 weeks out)",plat:"LinkedIn + Instagram + Facebook",text:"Two posts: (1) Dr Pavey Module 3 video + librarian caption: 'What's on your shelves tells students who belongs in the world of knowledge.' (2) Separate principal post: 'When did you last audit your library collection through a cultural lens?'",asset:"Dr Pavey Module 3 video + write fresh"},
        {p:"community",type:"LYIS26 community appreciation post",plat:"LinkedIn + Facebook",text:"'People came from X countries and Y cities...' Warm, specific. One soft LYIS27 seed at the end.",asset:"Attendee data"},
      ]},
    ]
  },
  {month:"May 2026",conf:true,theme:"LYISL Library Course Goes Live — Singapore & KL",anchor:"The Library course runs Singapore 7–8 May and KL 11–12 May. Modules 4 + 5 posted in the final run-up week. Capture everything live. LYIS-Q midpoint Reels start rolling out.",
    weeks:[
      {week:1,posts:[
        {p:"library",type:"Modules 4 + 5 videos — final push (1 week out)",plat:"LinkedIn + Instagram",text:"Module 4 Monday: 'Research skills, information literacy, intellectual independence — this is what a great library actually builds.' Module 5 Wednesday: 'If your library's impact isn't visible to school leadership, it might as well not exist.' Friday: 'One week to Singapore. A few places remain.'",asset:"Dr Pavey Module 4 + 5 videos"},
        {p:"pd",type:"Monthly PD round-up",plat:"LinkedIn + Facebook",text:"May: 'Becoming a Senior Leader' (14th), 'Preventing Burnout' (16th), 'Principal's Society Meet 8' (25th). Frame each as the question it answers.",asset:"May PD schedule"},
      ]},
      {week:2,posts:[
        {p:"library",type:"LYISL Library Course LIVE — Singapore (7–8 May)",plat:"Instagram Stories + LinkedIn",text:"Instagram Stories throughout both days — Dr Pavey in session, delegates at work, energy in the room. LinkedIn: one post per day with a quote from Dr Pavey or a delegate. Post same day. If you can capture a 30s clip of Dr Pavey speaking to camera, post it immediately.",asset:"Capture live — designate someone to film"},
        {p:"lyisq",type:"LYIS-Q midpoint Reel #1",plat:"Instagram + LinkedIn",text:"First participant video. 30–60s, one question answered. Caption: 'Halfway through LYIS-Q, we asked [name]: [question].' Post as Reel and LinkedIn native video.",asset:"Collected participant video"},
      ]},
      {week:3,posts:[
        {p:"library",type:"Singapore post-event + KL LIVE (11–12 May)",plat:"Instagram + LinkedIn + Facebook",text:"Two things: (1) Post-Singapore photo carousel or reflection — 'What we heard from school librarians in Singapore.' (2) Live content from KL same week — Stories throughout, one LinkedIn post per day.",asset:"Singapore photos + notes / KL captured live"},
        {p:"lyisq",type:"LYIS-Q midpoint Reel #2",plat:"Instagram + LinkedIn",text:"Second participant video — different question, different person. Keep the caption format consistent.",asset:"Collected participant video"},
      ]},
      {week:4,posts:[
        {p:"library",type:"Southeast Asia reflection + first testimonial Reel",plat:"LinkedIn + Instagram",text:"'We just spent a week with school librarians in Singapore and KL. Here's what they told us.' 300 words — a genuine observation. Also post the first librarian testimonial Reel: 'What are you taking back to your school?' This seeds the next cohort.",asset:"Write fresh from both events + attendee video collected on final day"},
        {p:"conf",type:"Attendee quote card #3 (final LYIS26 recap)",plat:"Instagram + LinkedIn",text:"Close the LYIS26 recap chapter. After this, all conference content looks forward to LYIS27.",asset:"Attendee quotes"},
        {p:"pd",type:"PD spotlight — Preventing Burnout (16th May)",plat:"LinkedIn",text:"Content-led post: 'One thing every school leader should know about burnout before it's too late.' Then mention the May 16th session.",asset:"Session topic — write fresh"},
      ]},
    ]
  },
  {month:"June 2026",conf:false,theme:"End of Year — Reflection Season",anchor:"International school year closes. Principals are tired and contemplative. LYIS-Q midpoint Reels continue. PD sessions wind down for summer.",
    weeks:[
      {week:1,posts:[
        {p:"community",type:"Year-end reflective prompt",plat:"LinkedIn",text:"'To every international school principal wrapping up the year — what's one thing you'd tell yourself from September?' Typically your best-performing post of the month.",asset:"Write fresh"},
        {p:"pd",type:"Monthly PD round-up",plat:"LinkedIn + Facebook",text:"June: 'Designing the Perfect School' (13th June), 'Principal's Society Meet 9' (25th June). Frame as: 'The final sessions of the LYIS PD year — here's what we're exploring before summer.'",asset:"June PD schedule"},
      ]},
      {week:2,posts:[
        {p:"lyisq",type:"LYIS-Q midpoint Reel #3",plat:"Instagram + LinkedIn",text:"Third participant video. Caption now speaks to future cohorts too: 'This is what LYIS-Q looks like from the inside, halfway through.' Dual purpose: community content and recruitment signal.",asset:"Collected participant video"},
        {p:"conf",type:"'Why I return' story #1",plat:"Instagram + LinkedIn",text:"First of 3–4 returning conference attendee stories. 'What keeps bringing you back to the LYIS conference?' 60s max.",asset:"Collect from returning member"},
      ]},
      {week:3,posts:[
        {p:"ecosystem",type:"Podcast clip",plat:"Instagram + LinkedIn",text:"A clip that resonates with end-of-year energy — reflection, growth, looking ahead.",asset:"Monthly podcast"},
        {p:"pd",type:"PD spotlight — 'Designing the Perfect School' (13th June)",plat:"LinkedIn + Instagram",text:"Content-led: 'If you could design a school from scratch — what stays, and what goes?' That's the question we're exploring on June 13th.",asset:"Session topic — write fresh"},
      ]},
      {week:4,posts:[
        {p:"lyisq",type:"LYIS-Q awareness — 'What is LYIS-Q?'",plat:"LinkedIn",text:"'There's a question we get asked a lot: how do I actually prepare for the principalship?' Explain LYIS-Q in plain language. End with: applications for the next cohort open soon.",asset:"Write fresh — programme overview"},
        {p:"education",type:"Summer reading list",plat:"LinkedIn + Instagram",text:"'5 books for international school leaders to read this summer.' Include the LYIS book. Ask followers to add their own.",asset:"LYIS book + research"},
      ]},
    ]
  },
  {month:"July–Aug 2026",conf:false,theme:"Summer Slowdown — Batch & Build + LYIS-Q Applications Open",anchor:"Reduced cadence: 2–3 posts per week. Production sprint for Sept–Dec content. LYIS-Q next cohort recruitment begins.",
    weeks:[
      {week:1,posts:[
        {p:"ecosystem",type:"Video databank clip #1",plat:"LinkedIn + Instagram",text:"First clip from the incoming video databank. A member speaking to camera — 60–90s, captioned. Introduce the format.",asset:"Video databank"},
        {p:"lyisq",type:"LYIS-Q midpoint Reel #4 (final)",plat:"Instagram + LinkedIn",text:"Final participant video from the current cohort. The series closes.",asset:"Collected participant video"},
      ]},
      {week:2,posts:[
        {p:"conf",type:"'Why I return' story #2",plat:"LinkedIn",text:"Different angle — perhaps someone who came as an aspiring principal and returned as a serving one.",asset:"Collected from member"},
        {p:"lyisq",type:"LYIS-Q next cohort — applications open",plat:"LinkedIn",text:"'Applications for the next LYIS-Q cohort are now open.' Lead with transformation: 'By the end of LYIS-Q, you will have...' Include a quote from a current cohort member.",asset:"Application link + programme overview"},
      ]},
      {week:3,posts:[
        {p:"community",type:"Summer conversation prompt",plat:"Instagram + Facebook",text:"'What are you reading or thinking about this summer?' Casual, zero pressure. Reply to every comment.",asset:"Write fresh"},
      ]},
      {week:4,posts:[
        {p:"conf",type:"Destination deeper dive",plat:"Instagram",text:"A more immersive post on the LYIS27 location — a specific street, meal, view. No registration link.",asset:"Research + photography"},
        {p:"lyisq",type:"LYIS-Q application reminder",plat:"Instagram",text:"A warm visual reminder that applications are open. A quote or clip from a current participant, paired with: 'Applications for the next cohort are open.'",asset:"Participant quote / video clip"},
      ]},
    ]
  },
  {month:"September 2026",conf:true,theme:"New Year Energy + LYIS27 Save the Date + LYIS-Q Recruitment Peak",anchor:"Peak engagement month. New school year = principals open to investing. LYIS27 Save the Date launches. LYIS-Q next cohort recruitment peaks. PD new year launches.",
    weeks:[
      {week:1,posts:[
        {p:"community",type:"Welcome back video",plat:"All",text:"60s phone video from team or member: 'A new school year is starting — here's what we're looking forward to.' Warm, genuine, low production value is fine.",asset:"Film fresh"},
        {p:"pd",type:"Monthly PD round-up — new year launch",plat:"LinkedIn + Facebook",text:"September's PD round-up is your biggest of the year. List every September session with a one-line hook per session. Frame as: 'Here's what the LYIS PD year looks like — and it starts this month.'",asset:"Full September PD schedule"},
      ]},
      {week:2,posts:[
        {p:"conf",type:"LYIS27 Save the Date — proper launch",plat:"All platforms",text:"Design-led. Location prominent. Date confirmed. 'LYIS27. [Location]. [Date]. We'd love you to be there.' No sales language.",asset:"Design fresh — must look beautiful"},
        {p:"lyisq",type:"LYIS-Q next cohort — final recruitment push",plat:"LinkedIn",text:"'Applications for LYIS-Q close [date].' Lead with transformation: 'By this time next year, you could be...' Include a quote from a current cohort member.",asset:"Application deadline + cohort quote"},
      ]},
      {week:3,posts:[
        {p:"ecosystem",type:"September podcast launch",plat:"LinkedIn + Instagram",text:"New year energy. Audiogram clip for Instagram, full teaser post for LinkedIn with the most compelling line.",asset:"Monthly podcast"},
        {p:"conf",type:"'Why I return' story #3 (timed to Save the Date)",plat:"LinkedIn",text:"Third returning-attendee story published the same week as the Save the Date. Social proof lands harder when the date is live.",asset:"Collected from member"},
      ]},
      {week:4,posts:[
        {p:"ecosystem",type:"Q3 magazine launch",plat:"LinkedIn + Instagram",text:"Cover reveal, feature tease, contributor spotlight. Treat it like an event.",asset:"Quarterly magazine"},
        {p:"pd",type:"PD spotlight — 'Building Your Personal Brand' (17th July)",plat:"LinkedIn",text:"Personal brand resonates deeply with aspiring principals. Content-led: 'What does your professional reputation say about you as a leader?' Then mention the session.",asset:"Session topic — write fresh"},
      ]},
    ]
  },
  {month:"October 2026",conf:true,theme:"In-Person Events + Speaker Announcements Begin",anchor:"In-person sessions are content gold — capture everything. First LYIS27 speaker announcement this month.",
    weeks:[
      {week:1,posts:[
        {p:"behind",type:"Event build-up",plat:"Instagram + LinkedIn",text:"Pre-event content for any October in-person session: the theme, what delegates will explore, the energy of being in a room of international school leaders.",asset:"Event details"},
        {p:"ecosystem",type:"Blog-led insight post",plat:"LinkedIn",text:"Reframe this week's blog as a standalone LinkedIn insight. Give most of the value in the post. Link in comments.",asset:"Weekly blog"},
      ]},
      {week:2,posts:[
        {p:"community",type:"Live event content",plat:"Instagram + LinkedIn",text:"Day-of: candid photos, 30s clip, one quote from the room. Instagram Stories live; LinkedIn post same evening.",asset:"Capture at event"},
        {p:"conf",type:"Speaker announcement #1 (question-led)",plat:"LinkedIn",text:"'We've invited someone spending their career asking: [question]...' Three sentences on why that matters now. Question first, name second.",asset:"Speaker confirmed"},
      ]},
      {week:3,posts:[
        {p:"community",type:"Post-event reflection",plat:"LinkedIn",text:"A key theme, one quote from the room. A reflection, not a report.",asset:"Event notes"},
        {p:"ecosystem",type:"Podcast clip",plat:"Instagram",text:"October podcast: pull the most surprising 60s moment. Caption deliberately.",asset:"Monthly podcast"},
      ]},
      {week:4,posts:[
        {p:"conf",type:"Conference themes post",plat:"Instagram + Facebook",text:"'This year we're exploring: [theme 1], [theme 2], [theme 3].' A values statement — not a brochure.",asset:"Programme development"},
        {p:"education",type:"Awareness day + member voice",plat:"LinkedIn + Instagram",text:"October awareness day (e.g. World Mental Health Day) paired with a member's perspective. Always more powerful than a branded tile.",asset:"Member quote — collect in advance"},
      ]},
    ]
  },
  {month:"November 2026",conf:true,theme:"Aspiring Principals + Conference Community Building",anchor:"Serve the aspirants — your most active LinkedIn demographic. Begin community-building content for LYIS27.",
    weeks:[
      {week:1,posts:[
        {p:"community",type:"Aspiring principal story",plat:"LinkedIn",text:"'I wasn't sure I was ready for the principalship. Here's what changed.' First-person, from a member. Highest-engagement format for this audience.",asset:"Member story / write fresh"},
        {p:"conf",type:"'Who's coming to LYIS27?' post",plat:"LinkedIn",text:"Ask people to comment their school or country. Creates social proof, drives algorithm amplification. Use once — powerful used sparingly.",asset:"Write fresh"},
      ]},
      {week:2,posts:[
        {p:"conf",type:"Speaker announcement #2",plat:"LinkedIn + Instagram",text:"Different style to the first — if first was reflective, make this urgent and practical. Always: question first, name second.",asset:"Speaker confirmed"},
        {p:"ecosystem",type:"Magazine feature spotlight",plat:"LinkedIn + Instagram",text:"Q4 magazine likely launching. Feature one article per week.",asset:"Quarterly magazine"},
      ]},
      {week:3,posts:[
        {p:"education",type:"Aspirant resource post",plat:"LinkedIn + Instagram",text:"'How to build your leadership portfolio before you apply for a principalship.' Practical, specific, high shareability.",asset:"Write fresh / blog link"},
        {p:"ecosystem",type:"Podcast clip",plat:"Instagram + LinkedIn",text:"November podcast — choose a clip that resonates with aspiring principals.",asset:"Monthly podcast"},
      ]},
      {week:4,posts:[
        {p:"community",type:"Gratitude post",plat:"All",text:"End-of-November appreciation. Specific and human — name places people came from. Should feel like it's from a person.",asset:"Write fresh"},
      ]},
    ]
  },
  {month:"December 2026",conf:true,theme:"Year in Review + Conference Momentum",anchor:"Reduced cadence: 2–3 posts per week. Year in review doubles as LYIS27 marketing.",
    weeks:[
      {week:1,posts:[
        {p:"behind",type:"Year in review video",plat:"All",text:"60–90s compilation of 2026: LYIS26 moments, Library course energy, in-person events, member faces. Music-led. Also your best LYIS27 marketing.",asset:"Conference footage + event photos + Library course photos"},
      ]},
      {week:2,posts:[
        {p:"community",type:"Year-end community letter",plat:"LinkedIn",text:"A genuine letter — what this year meant, what's coming. Should feel like it's from a person. Specific details make it credible.",asset:"Write fresh"},
        {p:"ecosystem",type:"'Best of the year' blog round-up",plat:"LinkedIn",text:"'The 3 most-read LYIS pieces this year.' Surfaces your best content for people who missed it.",asset:"Blog archive / analytics"},
      ]},
      {week:3,posts:[
        {p:"conf",type:"Early bird / registration post",plat:"LinkedIn + Instagram",text:"'Two days that have a way of changing the year that follows. Early registration closes [date].' Outcome-led, warm, one CTA.",asset:"Registration data"},
      ]},
    ]
  },
  {month:"January 2027",conf:true,theme:"Final Countdown — 12 Weeks Out",anchor:"Conference is ~12 weeks away. Conference content increases to weekly from now.",
    weeks:[
      {week:1,posts:[
        {p:"insight",type:"New year leadership post",plat:"LinkedIn",text:"'What international school leaders are thinking about in 2027.' Bridges new year energy with LYIS's positioning.",asset:"Write fresh / blog link"},
        {p:"conf",type:"Countdown begins — 12 weeks",plat:"All",text:"'12 weeks to LYIS27. Here's one thing we're building into this year's conference...' Weekly countdown posts from now.",asset:"Programme confirmed"},
      ]},
      {week:2,posts:[
        {p:"conf",type:"Speaker announcement #3",plat:"LinkedIn",text:"Third speaker spotlight — keep the question-led format that's been working.",asset:"Speaker confirmed"},
        {p:"ecosystem",type:"January podcast launch",plat:"Instagram + LinkedIn",text:"New year energy podcast — a clip connecting to growth, ambition, new starts.",asset:"Monthly podcast"},
      ]},
      {week:3,posts:[
        {p:"conf",type:"Destination practical guide",plat:"Instagram + LinkedIn",text:"'Where to stay, what to eat, what to do the evening you arrive.' Gets saved and forwarded by confirmed attendees.",asset:"Research + write"},
        {p:"education",type:"Conference prep resource",plat:"LinkedIn",text:"'How to make the most of a leadership conference.' Useful whether or not someone is coming to LYIS27.",asset:"Write fresh"},
      ]},
      {week:4,posts:[
        {p:"conf",type:"Registration reminder (warm)",plat:"LinkedIn + Facebook",text:"'We'd love to see you there. Last few places.' One sentence on what people will experience. One link.",asset:"Registration data"},
      ]},
    ]
  },
  {month:"February 2027",conf:true,theme:"Pre-Conference Energy — It's Almost Here",anchor:"6–7 weeks to go. Attendees are excited and sharing. Non-attendees are experiencing FOMO.",
    weeks:[
      {week:1,posts:[
        {p:"conf",type:"Countdown — 7 weeks",plat:"All",text:"'7 weeks to LYIS27. This week we're thinking about [specific theme/session/moment].' Specific always beats vague.",asset:"Programme confirmed"},
        {p:"community",type:"First-timer story",plat:"LinkedIn",text:"'To anyone on the fence about their first LYIS conference: here's what a first-timer told us after they came.'",asset:"First-timer testimonial"},
      ]},
      {week:2,posts:[
        {p:"conf",type:"'What I wish I'd known' post",plat:"Instagram + LinkedIn",text:"A returning attendee answers: 'What do you wish you'd known before your first LYIS conference?' Removes hesitation, builds warmth.",asset:"Collect from returning member"},
        {p:"insight",type:"Conference-linked thought leadership",plat:"LinkedIn",text:"A post on one of LYIS27's key themes — positions LYIS as a thinking organisation.",asset:"Write fresh / conference theme"},
      ]},
      {week:3,posts:[
        {p:"conf",type:"Behind the scenes — conference prep",plat:"Instagram + Facebook",text:"Authentic clip or photo from conference preparation. 'We're getting ready. Are you?'",asset:"Film / photo on-site"},
        {p:"ecosystem",type:"Podcast clip",plat:"LinkedIn + Instagram",text:"February podcast: choose a clip connecting to conference themes.",asset:"Monthly podcast"},
      ]},
      {week:4,posts:[
        {p:"community",type:"Community warmth post",plat:"All",text:"Tag or mention people from the community — attending and not attending. LYIS should feel like a year-round community.",asset:"Write fresh"},
      ]},
    ]
  },
  {month:"March 2027",conf:true,theme:"Conference Week — Live, Then Recap",anchor:"Biggest content month of the year. Capture everything. The week after is where LYIS28 begins.",
    weeks:[
      {week:1,posts:[
        {p:"conf",type:"Final countdown + arrival",plat:"Instagram + LinkedIn",text:"'We're nearly there. [Location] is ready for us.' A photo of the venue or city the day before.",asset:"Film / photo on arrival"},
        {p:"conf",type:"Day 1 live content",plat:"Instagram Stories + LinkedIn",text:"Stories throughout the day. LinkedIn: one post end of Day 1 — a quote or moment from the room.",asset:"Capture live"},
      ]},
      {week:2,posts:[
        {p:"conf",type:"Day 2 content + closing energy",plat:"Instagram + LinkedIn",text:"Same as Day 1. End-of-conference: crowd shot, 30s clip of closing energy, closing reflection posted same evening.",asset:"Capture live"},
        {p:"conf",type:"Immediate post-conference warmth (within 48hrs)",plat:"All",text:"'Thank you for LYIS27.' Short, genuine, image-led. Not the recap — the immediate human moment.",asset:"Write + photo immediately"},
      ]},
      {week:3,posts:[
        {p:"conf",type:"LYIS27 Recap Reel — seeds LYIS28",plat:"All",text:"The 60–90s music-led highlight reel. Post within one week. This is now your first piece of LYIS28 marketing. The cycle begins again.",asset:"Edit within the week — highest priority"},
        {p:"community",type:"Post-conference reflection",plat:"LinkedIn",text:"'What came out of LYIS27.' Thoughtful 300-word reflection on themes, what the community carries home.",asset:"Write fresh"},
      ]},
      {week:4,posts:[
        {p:"conf",type:"Attendee quote cards — begin LYIS27 series",plat:"Instagram + Facebook",text:"First of 3–5 attendee quote cards. Space across April–May 2027. The cycle begins again.",asset:"Collect on-site / within days"},
        {p:"ecosystem",type:"Q1 2027 magazine launch",plat:"LinkedIn + Instagram",text:"The conference gives you excellent material for this issue. Cover reveal, feature tease, contributor spotlight.",asset:"Quarterly magazine"},
      ]},
    ]
  },
];

// ═══════════════════════════════════════ RENDER FUNCTIONS

function toggleCard(el){
  el.classList.toggle('open');
  const icon=el.querySelector('.toggle');
  if(icon) icon.textContent = el.classList.contains('open') ? '−' : '+';
}

function showPage(id,btn){
  document.querySelectorAll('.page').forEach(p=>p.classList.remove('active'));
  document.querySelectorAll('.nav-btn').forEach(b=>b.classList.remove('active'));
  document.getElementById(id).classList.add('active');
  btn.classList.add('active');
  window.scrollTo(0,0);
}

function showMonth(i,btn){
  document.querySelectorAll('.month-display').forEach(m=>m.classList.remove('active'));
  document.querySelectorAll('.month-btn').forEach(b=>b.classList.remove('active'));
  document.getElementById('month-'+i).classList.add('active');
  btn.classList.add('active');
}

function renderEvidence(){
  document.getElementById('ev-container').innerHTML = EVIDENCE.map(e=>`
    <div class="ev-card" onclick="toggleCard(this)">
      <div class="ev-hdr"><span class="ev-text">⚠ ${e.claim}</span><span class="toggle" style="color:var(--gold)">+</span></div>
      <div class="ev-ev"><div class="ev-label" style="color:var(--navy)">The evidence</div><p style="font-size:13px;color:var(--slate)">${e.evidence}</p></div>
      <div class="ev-rec"><div class="ev-label" style="color:var(--teal)">What to do instead</div><p style="font-size:13px;color:var(--navy)">${e.rec}</p></div>
    </div>`).join('');
}

function renderEcosystem(){
  document.getElementById('eco-container').innerHTML = ECOSYSTEM.map(e=>`
    <div class="eco-card" onclick="toggleCard(this)">
      <div class="eco-hdr"><span class="eco-title">🔄 ${e.source}</span><span class="eco-badge">${e.output}</span></div>
      <div class="eco-body">${e.posts.map(p=>`<div class="eco-item"><span class="eco-arrow">→</span><span>${p}</span></div>`).join('')}</div>
    </div>`).join('');
}

function renderPillars(){
  document.getElementById('pillars-container').innerHTML = PILLARS.map(p=>`
    <div class="pillar-card" onclick="toggleCard(this)" style="border-left:5px solid ${p.color}">
      <div class="pillar-hdr">
        <div class="pillar-icon">${p.icon}</div>
        <div class="pillar-info"><div class="pillar-name">${p.name}</div><div class="pillar-desc">${p.desc}</div></div>
        <span class="tag" style="background:${p.color}">${p.ratio}</span>
        <span class="toggle" style="color:${p.color}">+</span>
      </div>
      <div class="pillar-body">
        <div class="pillar-grid">
          <div><div class="p-section-label" style="color:${p.color}">Formats</div>${p.formats.map(f=>`<div class="p-format"><span style="color:${p.color};font-weight:700">→</span>${f}</div>`).join('')}</div>
          <div><div class="p-section-label" style="color:${p.color}">Platforms</div>${p.platforms.map(pl=>`<span class="tag" style="background:var(--lteal);color:var(--teal);margin-bottom:4px">${pl}</span>`).join('')}</div>
        </div>
      </div>
    </div>`).join('');
}

function renderCalendar(){
  const nav=document.getElementById('month-nav');
  const displays=document.getElementById('month-displays');
  nav.innerHTML = MONTHS.map((m,i)=>`
    <button class="month-btn ${m.conf?'conf':''} ${i===0?'active':''}" onclick="showMonth(${i},this)">
      ${m.month.replace(' 2026','').replace(' 2027','')}
    </button>`).join('');
  displays.innerHTML = MONTHS.map((m,i)=>{
    const hdrBg=m.conf?'var(--conf)':'var(--navy)';
    const labelCol=m.conf?'#e8d5f5':'var(--gold)';
    const anchorCol=m.conf?'#d5b8f0':'#9aafc4';
    const confBadge=m.conf?`<span class="tag" style="background:var(--gold);color:var(--navy)">🏛️ Conference active</span>`:'';
    const weeksHtml=m.weeks.map(w=>{
      const postsHtml=w.posts.map(post=>{
        const pillar=PILLAR_MAP[post.p]||{color:'#4a5568',icon:'•',name:post.p};
        return `<div class="post-row">
          <div class="post-pillar" style="background:${pillar.color}15">
            <span class="tag" style="background:${pillar.color};font-size:10px;text-align:center;line-height:1.3">${pillar.icon} ${pillar.name}</span>
          </div>
          <div class="post-content">
            <div class="post-type">${post.type}</div>
            <div class="post-platform">${post.plat}</div>
            <div class="post-text">${post.text}</div>
            <div class="post-asset">Asset: ${post.asset}</div>
          </div>
        </div>`;
      }).join('');
      return `<div class="week-label">WEEK ${w.week}</div>${postsHtml}`;
    }).join('');
    return `<div id="month-${i}" class="month-display ${i===0?'active':''}">
      <div class="month-hdr" style="background:${hdrBg}">
        <div class="month-label" style="color:${labelCol}">${m.month.toUpperCase()} ${confBadge}</div>
        <div class="month-theme">🎯 ${m.theme}</div>
        <div class="month-anchor" style="color:${anchorCol}">${m.anchor}</div>
      </div>
      <div class="month-body">${weeksHtml}</div>
    </div>`;
  }).join('');
}

function renderConference(){
  document.getElementById('conf-phases').innerHTML = CONF_PHASES.map((phase,i)=>`
    <div class="conf-phase" onclick="toggleCard(this)" style="background:${phase.color}">
      <div class="conf-phase-hdr">
        <div>
          <div class="conf-phase-title">${phase.title}</div>
          <div class="conf-phase-meta">
            <span class="tag" style="background:rgba(255,255,255,.25)">${phase.period}</span>
            <span class="conf-phase-mood">${phase.mood}</span>
          </div>
        </div>
        <span class="toggle" style="color:rgba(255,255,255,.7)">+</span>
      </div>
      <div class="conf-phase-body" style="background:${phase.color}ee">
        <p style="font-size:13px;color:rgba(255,255,255,.9);line-height:1.7;margin-bottom:14px">${phase.desc}</p>
        ${phase.tactics.map(t=>`<div class="conf-tactic"><div class="conf-tactic-type">${t.type}</div><div class="conf-tactic-desc">${t.desc}</div><div class="conf-tactic-asset">Asset: ${t.asset}</div></div>`).join('')}
      </div>
    </div>`).join('');
}

function renderLibrary(){
  document.getElementById('lib-campaign').innerHTML = LIB_CAMPAIGN.map(item=>`
    <div class="lib-step">
      <div class="lib-step-hdr" style="background:${item.bg};border-bottom:1px solid ${item.border}">
        <div style="display:flex;gap:8px;align-items:center">
          <span class="tag" style="background:${item.border}">${item.week}</span>
          <span style="font-weight:700;font-size:13px;color:var(--navy)">${item.title}</span>
        </div>
        <div style="display:flex;gap:5px">
          <span class="tag" style="background:var(--slate)">${item.type}</span>
          <span class="tag" style="background:${item.border}">${item.date}</span>
        </div>
      </div>
      <div style="padding:11px 16px">
        <div style="font-size:13px;color:var(--navy);line-height:1.65;margin-bottom:6px">${item.content}</div>
        <div style="font-size:11px;color:var(--teal);font-style:italic">Asset: ${item.asset}</div>
      </div>
    </div>`).join('');

  document.getElementById('lib-modules').innerHTML = LIB_MODULES.map(mod=>`
    <div class="lib-module">
      <div style="display:flex;gap:10px;align-items:flex-start;margin-bottom:8px">
        <div style="background:var(--blue);color:#fff;border-radius:50%;width:26px;height:26px;display:flex;align-items:center;justify-content:center;font-size:12px;font-weight:700;flex-shrink:0">${mod.num}</div>
        <div style="font-weight:700;font-size:13px;color:var(--navy);line-height:1.4">${mod.title}</div>
      </div>
      <div style="font-size:12px;color:var(--slate);font-style:italic;margin-bottom:10px;line-height:1.6;padding-left:36px">${mod.hook}</div>
      <div class="lib-audience-grid" style="padding-left:36px">
        <div style="background:var(--lteal);border-radius:6px;padding:9px 11px">
          <div style="font-size:10px;font-weight:700;color:var(--teal);letter-spacing:1.2px;text-transform:uppercase;margin-bottom:5px">📚 For librarians</div>
          <div style="font-size:12px;color:var(--navy);line-height:1.6">${mod.lib}</div>
        </div>
        <div style="background:#eff6ff;border-radius:6px;padding:9px 11px">
          <div style="font-size:10px;font-weight:700;color:var(--blue);letter-spacing:1.2px;text-transform:uppercase;margin-bottom:5px">🏫 For principals</div>
          <div style="font-size:12px;color:var(--navy);line-height:1.6">${mod.prin}</div>
        </div>
      </div>
    </div>`).join('');
}

function renderLYISQ(){
  document.getElementById('lyisq-questions').innerHTML = LYISQ_QUESTIONS.map((q,i)=>`
    <div style="display:flex;gap:10px;padding:7px 0;border-bottom:1px dashed var(--lteal);align-items:flex-start">
      <div style="background:var(--green);color:#fff;border-radius:50%;width:22px;height:22px;display:flex;align-items:center;justify-content:center;font-size:11px;font-weight:700;flex-shrink:0;margin-top:1px">${i+1}</div>
      <div style="font-size:13px;color:var(--navy)">${q}</div>
    </div>`).join('');

  document.getElementById('lyisq-timeline').innerHTML = LYISQ_TIMELINE.map(t=>`
    <div style="background:#fff;border:1px solid var(--lteal);border-left:4px solid ${t.color};border-radius:8px;padding:12px 16px;margin-bottom:10px">
      <div style="display:flex;gap:8px;align-items:center;margin-bottom:5px">
        <span class="tag" style="background:${t.color}">${t.period}</span>
        <span style="font-weight:700;font-size:13px;color:var(--navy)">${t.action}</span>
      </div>
      <div style="font-size:13px;color:var(--slate);line-height:1.6">${t.detail}</div>
    </div>`).join('');
}

function renderPD(){
  document.getElementById('pd-rhythm').innerHTML = PD_RHYTHM.map(r=>`
    <div class="pd-rhythm-card">
      <div class="pd-rhythm-hdr">
        <span style="font-weight:700;font-size:13px;color:var(--navy)">📗 ${r.format}</span>
        <div style="display:flex;gap:6px">
          <span class="tag" style="background:var(--brown)">${r.when}</span>
          <span class="tag" style="background:var(--teal)">${r.platform}</span>
        </div>
      </div>
      <div style="padding:11px 16px">
        <div style="font-size:13px;color:var(--slate);line-height:1.7;margin-bottom:10px">${r.how}</div>
        <div style="background:var(--lteal);border-radius:6px;padding:9px 12px;font-size:12px;color:var(--navy);line-height:1.65"><strong style="color:var(--teal)">Example: </strong>${r.example}</div>
      </div>
    </div>`).join('');

  document.getElementById('pd-table').innerHTML = PD_SESSIONS.map((s,i)=>`
    <div class="pd-table-row" style="background:${s.hi?'#fff8f0':i%2===0?'#fff':'var(--lteal)'}">
      <div style="font-size:11px;color:var(--muted)">${s.num}</div>
      <div style="font-size:12px;color:var(--slate)">${s.date}</div>
      <div style="font-size:12px;color:${s.hi?'var(--blue)':'var(--navy)'};font-weight:${s.hi?'600':'400'}">${s.title}</div>
      <div><span class="tag" style="background:${s.type==='In-Person'?'var(--blue)':s.type==='Community'?'var(--teal)':'var(--brown)'}">${s.type}</span></div>
    </div>`).join('');
}

function renderPlatforms(){
  document.getElementById('platforms-container').innerHTML = PLATFORMS.map(p=>`
    <div class="plat-card">
      <div class="plat-hdr">
        <span style="color:#fff;font-weight:700;font-size:16px">${p.name}</span>
        <span class="tag" style="background:var(--gold);color:var(--navy)">${p.badge}</span>
      </div>
      <div class="plat-detail">
        <div class="plat-section"><label>Audience</label><p>${p.audience}</p></div>
        <div class="plat-section"><label>Frequency</label><p style="font-weight:600;color:var(--navy)">${p.freq}</p></div>
        <div class="plat-section"><label>Best For</label><p>${p.best}</p></div>
        <div class="plat-section avoid"><label>Avoid</label><p>${p.avoid}</p></div>
      </div>
      <div class="plat-tip">💬 ${p.tip}</div>
    </div>`).join('');
}

// INIT
renderEvidence();
renderEcosystem();
renderPillars();
renderCalendar();
renderConference();
renderLibrary();
renderLYISQ();
renderPD();
renderPlatforms();
</script>

</body>
</html>
