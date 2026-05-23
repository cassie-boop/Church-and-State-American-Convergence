# Church-and-State-American-Convergence
Interactive and clickable HTML documenting the ways the foundation separating Church and state is eroding at the National, Regional, State and Local level
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Church & State: Michigan's Convergence</title>
<style>
  @import url('https://fonts.googleapis.com/css2?family=Playfair+Display:wght@400;700;900&family=IBM+Plex+Mono:wght@400;600&family=IBM+Plex+Sans:wght@300;400;500;600&display=swap');

  :root {
    --ink: #1a1208;
    --paper: #f5f0e8;
    --accent-red: #b5281c;
    --accent-gold: #c8860a;
    --accent-green: #2d5a1b;
    --accent-blue: #1a3a5c;
    --accent-purple: #4a2060;
    --accent-dominion: #7a1010;
    --rule: #c8b89a;
    --highlight: #f0e030;
    --warn: #e05a20;
  }

  * { box-sizing: border-box; margin: 0; padding: 0; }

  body {
    background: var(--paper);
    color: var(--ink);
    font-family: 'IBM Plex Sans', sans-serif;
    font-size: 11px;
    line-height: 1.4;
    min-height: 100vh;
  }

  /* SOURCE LINKS */
  .src {
    display: inline-block;
    font-family: 'IBM Plex Mono', monospace;
    font-size: 7px;
    color: var(--accent-blue);
    text-decoration: none;
    border-bottom: 1px dotted var(--accent-blue);
    margin-left: 3px;
    vertical-align: middle;
    opacity: 0.75;
  }
  .src:hover { opacity: 1; }

  /* PRINT STYLES */
  @media print {
    body { font-size: 9px; }
    .page { box-shadow: none !important; margin: 0 !important; }
    @page { margin: 0.4in; size: 11in 17in landscape; }
  }

  .page {
    width: 1100px;
    margin: 20px auto;
    padding: 32px 36px 40px;
    background: var(--paper);
    box-shadow: 0 4px 40px rgba(0,0,0,0.15);
    position: relative;
  }

  /* HEADER */
  .header {
    border-bottom: 3px double var(--ink);
    padding-bottom: 14px;
    margin-bottom: 20px;
    display: flex;
    justify-content: space-between;
    align-items: flex-end;
  }

  .title-block h1 {
    font-family: 'Playfair Display', serif;
    font-size: 28px;
    font-weight: 900;
    letter-spacing: -0.5px;
    line-height: 1;
    color: var(--ink);
  }

  .title-block h1 span {
    color: var(--accent-red);
  }

  .title-block .subtitle {
    font-family: 'IBM Plex Mono', monospace;
    font-size: 9px;
    letter-spacing: 2px;
    text-transform: uppercase;
    color: #666;
    margin-top: 4px;
  }

  .header-meta {
    text-align: right;
    font-family: 'IBM Plex Mono', monospace;
    font-size: 8.5px;
    color: #888;
    line-height: 1.6;
  }

  /* LEGEND */
  .legend {
    display: flex;
    gap: 16px;
    margin-bottom: 16px;
    padding: 8px 12px;
    background: rgba(0,0,0,0.04);
    border-left: 3px solid var(--ink);
    flex-wrap: wrap;
  }

  .legend-item {
    display: flex;
    align-items: center;
    gap: 5px;
    font-size: 8.5px;
    font-family: 'IBM Plex Mono', monospace;
  }

  .legend-dot {
    width: 10px;
    height: 10px;
    border-radius: 2px;
  }

  /* MAIN GRID */
  .grid {
    display: grid;
    grid-template-columns: 1fr 1fr 1fr 1fr;
    grid-template-rows: auto auto auto;
    gap: 12px;
    align-items: start;
  }

  /* CARDS */
  .card {
    border: 1.5px solid;
    padding: 10px 12px;
    position: relative;
  }

  .card-title {
    font-family: 'Playfair Display', serif;
    font-size: 11px;
    font-weight: 700;
    text-transform: uppercase;
    letter-spacing: 0.5px;
    margin-bottom: 7px;
    padding-bottom: 5px;
    border-bottom: 1px solid currentColor;
  }

  .card ul {
    list-style: none;
    padding: 0;
  }

  .card ul li {
    padding: 2px 0 2px 10px;
    position: relative;
    font-size: 9.5px;
    line-height: 1.35;
  }

  .card ul li::before {
    content: '▸';
    position: absolute;
    left: 0;
    font-size: 7px;
    top: 3px;
  }

  .card ul li strong {
    font-weight: 600;
  }

  .tag {
    display: inline-block;
    font-family: 'IBM Plex Mono', monospace;
    font-size: 7px;
    padding: 1px 4px;
    border-radius: 2px;
    text-transform: uppercase;
    letter-spacing: 0.5px;
    vertical-align: middle;
    margin-left: 3px;
  }

  /* COLOR THEMES */
  .theme-dominion { border-color: var(--accent-dominion); border-width: 2px; background: #fdf5f5; }
  .theme-dominion .card-title { color: var(--accent-dominion); }
  .theme-dominion ul li::before { color: var(--accent-dominion); }

  .theme-red { border-color: var(--accent-red); }
  .theme-red .card-title { color: var(--accent-red); }
  .theme-red ul li::before { color: var(--accent-red); }

  .theme-gold { border-color: var(--accent-gold); }
  .theme-gold .card-title { color: var(--accent-gold); }
  .theme-gold ul li::before { color: var(--accent-gold); }

  .theme-green { border-color: var(--accent-green); }
  .theme-green .card-title { color: var(--accent-green); }
  .theme-green ul li::before { color: var(--accent-green); }

  .theme-blue { border-color: var(--accent-blue); }
  .theme-blue .card-title { color: var(--accent-blue); }
  .theme-blue ul li::before { color: var(--accent-blue); }

  .theme-purple { border-color: var(--accent-purple); }
  .theme-purple .card-title { color: var(--accent-purple); }
  .theme-purple ul li::before { color: var(--accent-purple); }

  .theme-warn { border-color: var(--warn); border-width: 2px; }
  .theme-warn .card-title { color: var(--warn); }
  .theme-warn ul li::before { color: var(--warn); }

  /* TAGS */
  .tag-red { background: var(--accent-red); color: white; }
  .tag-gold { background: var(--accent-gold); color: white; }
  .tag-green { background: var(--accent-green); color: white; }
  .tag-blue { background: var(--accent-blue); color: white; }
  .tag-warn { background: var(--warn); color: white; }
  .tag-alert { background: #b5281c; color: #fff0c0; font-weight: 700; }

  /* SPAN CARDS */
  .span-2 { grid-column: span 2; }
  .span-3 { grid-column: span 3; }
  .span-4 { grid-column: span 4; }

  /* CENTER NODE */
  .center-node {
    border: 3px solid var(--accent-red);
    background: #fff8f6;
    padding: 14px 16px;
    text-align: center;
    position: relative;
  }

  .center-node::before {
    content: '★ KEY FIGURE ★';
    font-family: 'IBM Plex Mono', monospace;
    font-size: 7px;
    letter-spacing: 2px;
    color: var(--accent-red);
    display: block;
    margin-bottom: 4px;
  }

  .center-node h2 {
    font-family: 'Playfair Display', serif;
    font-size: 20px;
    font-weight: 900;
    color: var(--accent-red);
    line-height: 1;
  }

  .center-node .role-list {
    margin-top: 8px;
    display: flex;
    flex-direction: column;
    gap: 3px;
    text-align: left;
  }

  .center-node .role-item {
    display: flex;
    align-items: baseline;
    gap: 6px;
    font-size: 9.5px;
    padding: 3px 6px;
    background: rgba(181,40,28,0.06);
    border-left: 2px solid var(--accent-red);
  }

  .role-num {
    font-family: 'IBM Plex Mono', monospace;
    font-weight: 600;
    color: var(--accent-red);
    font-size: 9px;
    flex-shrink: 0;
  }

  /* ALERT BOX */
  .alert-box {
    background: #fff8c0;
    border: 2px solid var(--accent-gold);
    padding: 8px 10px;
    display: flex;
    align-items: flex-start;
    gap: 6px;
  }

  .alert-icon {
    font-size: 14px;
    flex-shrink: 0;
    margin-top: -1px;
  }

  .alert-box p {
    font-size: 9px;
    line-height: 1.4;
  }

  .alert-box strong {
    font-weight: 600;
    color: var(--warn);
  }

  /* CONNECTOR ROWS */
  .section-label {
    grid-column: span 4;
    font-family: 'IBM Plex Mono', monospace;
    font-size: 8px;
    letter-spacing: 3px;
    text-transform: uppercase;
    color: #888;
    padding: 8px 0 2px;
    border-top: 1px solid var(--rule);
    margin-top: 4px;
  }

  /* DIVIDER */
  .divider {
    grid-column: span 4;
    height: 1px;
    background: linear-gradient(to right, var(--rule), transparent);
    margin: 4px 0;
  }

  /* FOOTER */
  .footer {
    margin-top: 18px;
    padding-top: 10px;
    border-top: 2px double var(--ink);
    display: flex;
    justify-content: space-between;
    align-items: flex-start;
    gap: 20px;
  }

  .footer-note {
    font-family: 'IBM Plex Mono', monospace;
    font-size: 8px;
    color: #777;
    line-height: 1.6;
    max-width: 400px;
  }

  .footer-key {
    font-family: 'IBM Plex Mono', monospace;
    font-size: 8px;
    color: #777;
    text-align: right;
    line-height: 1.6;
  }

  /* ARROW */
  .arrow-right::after {
    content: ' →';
    font-size: 9px;
  }

  /* HIGHLIGHTED ROW */
  li.highlight-row {
    background: #fff8c0;
    padding: 2px 2px 2px 10px;
    margin: 2px -2px;
    border-radius: 2px;
  }

  /* CHAIN ROW */
  .chain {
    display: flex;
    align-items: center;
    gap: 0;
    flex-wrap: wrap;
    margin-top: 6px;
  }

  .chain-node {
    background: var(--ink);
    color: var(--paper);
    padding: 3px 7px;
    font-family: 'IBM Plex Mono', monospace;
    font-size: 8px;
    font-weight: 600;
    white-space: nowrap;
  }

  .chain-arrow {
    color: var(--accent-red);
    font-size: 11px;
    padding: 0 3px;
    font-weight: 700;
  }

  .chain-node.local {
    background: var(--accent-red);
  }

  /* WATERMARK */
  .watermark {
    position: absolute;
    top: 50%;
    left: 50%;
    transform: translate(-50%, -50%) rotate(-30deg);
    font-family: 'Playfair Display', serif;
    font-size: 100px;
    font-weight: 900;
    color: rgba(0,0,0,0.025);
    pointer-events: none;
    white-space: nowrap;
    z-index: 0;
  }

  .content { position: relative; z-index: 1; }

  /* SPECIAL: DEVOS BOX */
  .devos-grid {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 6px;
    margin-top: 6px;
  }

  .devos-item {
    background: rgba(74,32,96,0.06);
    padding: 5px 7px;
    border-left: 2px solid var(--accent-purple);
    font-size: 9px;
    line-height: 1.35;
  }

  .devos-item strong {
    font-weight: 600;
    display: block;
    font-size: 8.5px;
    margin-bottom: 1px;
  }

  /* LOCAL SECTION BG */
  .local-section {
    background: rgba(181,40,28,0.03);
    border: 1px dashed rgba(181,40,28,0.3);
    padding: 12px;
    grid-column: span 4;
  }

  .local-section-title {
    font-family: 'IBM Plex Mono', monospace;
    font-size: 8px;
    letter-spacing: 3px;
    text-transform: uppercase;
    color: var(--accent-red);
    margin-bottom: 10px;
    padding-bottom: 4px;
    border-bottom: 1px solid rgba(181,40,28,0.3);
  }

  .local-grid {
    display: grid;
    grid-template-columns: 1fr 1.2fr 1fr 1fr;
    gap: 10px;
  }
</style>
</head>
<body>
<div class="page">
  <div class="watermark">MICHIGAN</div>
  <div class="content">

    <!-- HEADER -->
    <div class="header">
      <div class="title-block">
        <h1>CHURCH <span>&</span> STATE:<br>Michigan's Convergence</h1>
        <div class="subtitle">How LifeWise Academy, the DeVos Network & the Muskegon County GOP Connect · A Documented Ecosystem Map</div>
      </div>
      <div class="header-meta">
        Research: Cassie Nastase<br>
        Muskegon, Michigan · March 2026<br>
        All connections documented via public records
      </div>
    </div>

    <!-- LEGEND -->
    <div class="legend">
      <div class="legend-item"><div class="legend-dot" style="background:var(--accent-dominion)"></div> Dominionist Infrastructure</div>
      <div class="legend-item"><div class="legend-dot" style="background:var(--accent-purple)"></div> National Donors / Dark Money</div>
      <div class="legend-item"><div class="legend-dot" style="background:var(--accent-blue)"></div> Legal / Policy Infrastructure</div>
      <div class="legend-item"><div class="legend-dot" style="background:var(--accent-gold)"></div> Political Layer</div>
      <div class="legend-item"><div class="legend-dot" style="background:var(--accent-green)"></div> LifeWise Academy</div>
      <div class="legend-item"><div class="legend-dot" style="background:var(--accent-red)"></div> Local Muskegon Network</div>
      <div class="legend-item"><div class="legend-dot" style="background:var(--warn); border-radius:50%"></div> ⚠ Documented warning flag</div>
    </div>

    <!-- MAIN GRID -->
    <div class="grid">

      <!-- SECTION LABEL: DOMINIONIST -->
      <div class="section-label" style="color:var(--accent-dominion);border-top-color:var(--accent-dominion);">▌ TIER 0 — DOMINIONIST INFRASTRUCTURE: THE SEVEN MOUNTAIN MANDATE</div>

      <!-- ZIKLAG -->
      <div class="card theme-dominion">
        <div class="card-title">Ziklag <span class="tag tag-warn">SECRET NETWORK</span></div>
        <ul>
          <li>Invitation-only donor network · members must have <strong>$25M+ net worth</strong> <a href="https://www.propublica.org/article/inside-ziklag-secret-christian-charity-2024-election" class="src" target="_blank">ProPublica ↗</a></li>
          <li>Explicitly organized around the <strong>Seven Mountain Mandate</strong> — goal: "take dominion over the Seven Mountains"</li>
          <li>Education mountain chair stated (2021): <em>"our goal is to take down the education system as we know it today"</em></li>
          <li>DeVos-aligned families among documented 7MM donor ecosystem</li>
          <li>$12M spent to influence 2024 election · recipients include Alliance Defending Freedom</li>
          <li>Lance Wallnau is Ziklag's documented "Seven Mountains visionary & advisor"</li>
        </ul>
      </div>

      <!-- LANCE WALLNAU -->
      <div class="card theme-dominion span-2">
        <div class="card-title">Lance Wallnau → Truth & Liberty Coalition → Joel Penton / LifeWise</div>
        <div style="display:grid;grid-template-columns:1fr 1fr 1fr;gap:8px;margin-top:4px;">
          <div>
            <div style="font-family:'IBM Plex Mono',monospace;font-size:8px;letter-spacing:1px;text-transform:uppercase;color:var(--accent-dominion);margin-bottom:4px;">Lance Wallnau</div>
            <ul>
              <li>Called <strong>"father of American Dominionism"</strong> by Baptist Joint Committee for Religious Liberty <a href="https://en.wikipedia.org/wiki/Lance_Wallnau" class="src" target="_blank">Wikipedia ↗</a></li>
              <li>Ziklag advisor · co-founder Truth & Liberty Coalition</li>
              <li>Self-described Christian nationalist · Trump "prophesied president"</li>
              <li>Linked to January 6th mobilization by religion scholars</li>
              <li>Popularized the Seven Mountain Mandate framework now guiding Ziklag</li>
            </ul>
          </div>
          <div style="border-left:1px solid rgba(122,16,16,0.2);padding-left:8px;">
            <div style="font-family:'IBM Plex Mono',monospace;font-size:8px;letter-spacing:1px;text-transform:uppercase;color:var(--accent-dominion);margin-bottom:4px;">Truth & Liberty Coalition</div>
            <ul>
              <li>Co-founded by Wallnau, Andrew Wommack, David Barton <a href="https://www.truthandliberty.net/bios/joel-penton" class="src" target="_blank">Source ↗</a></li>
              <li>Explicitly 7MM-organized · "true reformation of nations"</li>
              <li><strong>Joel Penton</strong> (LifeWise CEO) listed with bio on their website</li>
              <li>Penton has appeared on their show — documented bridge between dominionist infrastructure and LifeWise national program</li>
            </ul>
          </div>
          <div style="border-left:1px solid rgba(122,16,16,0.2);padding-left:8px;">
            <div style="font-family:'IBM Plex Mono',monospace;font-size:8px;letter-spacing:1px;text-transform:uppercase;color:var(--accent-dominion);margin-bottom:4px;">The Chain</div>
            <div class="chain" style="flex-direction:column;gap:3px;margin-top:2px;">
              <div class="chain-node" style="background:var(--accent-dominion);font-size:8px;">Ziklag</div>
              <div class="chain-arrow" style="color:var(--accent-dominion);padding:0 0 0 8px;">↓</div>
              <div class="chain-node" style="background:var(--accent-dominion);font-size:8px;">Wallnau</div>
              <div class="chain-arrow" style="color:var(--accent-dominion);padding:0 0 0 8px;">↓</div>
              <div class="chain-node" style="background:var(--accent-dominion);font-size:8px;">Truth & Liberty</div>
              <div class="chain-arrow" style="color:var(--accent-dominion);padding:0 0 0 8px;">↓</div>
              <div class="chain-node" style="background:var(--accent-green);font-size:8px;">Penton / LifeWise</div>
              <div class="chain-arrow" style="color:var(--accent-red);padding:0 0 0 8px;">↓</div>
              <div class="chain-node local" style="font-size:8px;">RP Elementary, April 20</div>
            </div>
          </div>
        </div>
      </div>

      <!-- TIM DUNN DOMINIONIST -->
      <div class="card theme-dominion">
        <div class="card-title">Tim Dunn — Dominionist Donor Chain</div>
        <ul>
          <li>CrownQuest CEO · Midland, Texas · documented in dominionist donor infrastructure</li>
          <li>Has stated <strong>only Christians should hold leadership</strong> positions</li>
          <li>Ziklag/Wallnau donor ecosystem connection</li>
          <li class="highlight-row"><strong>$5M → Great Lakes Conservative Fund → Mike Rogers 2026 MI Senate</strong></li>
          <li>On board: First Liberty Institute (LifeWise's formal legal partner)</li>
          <li>The same money ecosystem funding the national campaign to capture the <em>education mountain</em> is funding Michigan's next U.S. Senate candidate</li>
        </ul>
      </div>

      <div class="divider"></div>

      <!-- SECTION LABEL: NATIONAL -->
      <div class="section-label">▌ TIER 1 — NATIONAL DONOR & POLICY INFRASTRUCTURE</div>

      <!-- DEVOS FAMILY -->
      <div class="card theme-purple span-2">
        <div class="card-title">DeVos Family Network</div>
        <div class="devos-grid">
          <div class="devos-item">
            <strong>Betsy DeVos</strong>
            Led school choice national agenda · Spent $250M+ on pro-voucher activity through <em>American Federation for Children</em>
            <a href="https://www.nbcnews.com/politics/politics-news/betsy-devos-american-federation-children-private-school-rcna76307" class="src" target="_blank">NBC News ↗</a>
          </div>
          <div class="devos-item">
            <strong>Dick DeVos</strong>
            Co-founded all major DeVos political movements · DeVos Family Foundation · MI Freedom Fund · GLEP
            <a href="https://en.wikipedia.org/wiki/Betsy_DeVos" class="src" target="_blank">Wikipedia ↗</a>
          </div>
          <div class="devos-item">
            <strong>Edgar Prince (Betsy's father)</strong>
            Co-founded <em>Family Research Council</em> · Edgar & Elsa Prince Foundation = documented ADF donor
            <a href="https://www.rollingstone.com/politics/politics-features/betsy-devos-holy-war-126026/" class="src" target="_blank">Rolling Stone ↗</a>
          </div>
          <div class="devos-item">
            <strong>Richard & Helen DeVos Foundation</strong>
            Documented donor to <em>Alliance Defending Freedom</em> — which co-authored LifeWise model RTRI bill
            <a href="https://www.splcenter.org/fighting-hate/extremist-files/group/alliance-defending-freedom" class="src" target="_blank">SPLC ↗</a>
          </div>
        </div>
      </div>

      <!-- FAMILY RESEARCH COUNCIL -->
      <div class="card theme-purple">
        <div class="card-title">Family Research Council <span class="tag tag-blue">Project 2025</span></div>
        <ul>
          <li>Project 2025 organizer & partner</li>
          <li>Hosted LifeWise CEO Joel Penton <strong>twice</strong> on podcast <a href="https://youtu.be/euQg_53K6nk?si=VTNM1_btctYUpNkJ" class="src" target="_blank">Ep.1 ↗</a> <a href="https://youtu.be/xBhbXlGIguE?si=NL7eDGS89kHlH9VK" class="src" target="_blank">Ep.2 ↗</a></li>
          <li>Rep. Tim Walberg (MI-5) appeared on FRC broadcast <em>alongside LifeWise founder</em> <a href="https://www.facebook.com/watch/?v=677232914769444" class="src" target="_blank">Video ↗</a></li>
          <li>FRC frames any LifeWise opposition as part of the "LGBT agenda"</li>
        </ul>
      </div>

      <!-- HERITAGE FOUNDATION -->
      <div class="card theme-blue">
        <div class="card-title">Heritage Foundation <span class="tag tag-blue">Project 2025</span></div>
        <ul>
          <li>Led Project 2025</li>
          <li>Hosted Joel Penton on <em>Daily Signal</em> podcast <a href="https://youtu.be/Ka5hYlt-HiE?si=MHejJvrXLuV-F_wo" class="src" target="_blank">Video ↗</a></li>
          <li>Awarded LifeWise its <strong>Innovation Award</strong> — September 2025 <a href="https://www.heritage.org/press/heritage-awards-over-1-million-conservative-organizations-2025-innovation-prizes" class="src" target="_blank">Source ↗</a></li>
          <li>Project 2025 partner alongside ADF & FRC — both directly promote LifeWise</li>
        </ul>
      </div>

      <!-- ALLIANCE DEFENDING FREEDOM -->
      <div class="card theme-blue">
        <div class="card-title">Alliance Defending Freedom <span class="tag tag-warn">SPLC Hate Group</span></div>
        <ul>
          <li>Powerful Christian legal org — co-authored LifeWise <strong>model RTRI bill</strong> <a href="https://azmirror.com/2026/01/28/arizona-republicans-advance-bill-forcing-schools-to-excuse-students-for-bible-classes/" class="src" target="_blank">AZ Mirror ↗</a></li>
          <li>Funded by Edgar/Elsa Prince Foundation + Richard/Helen DeVos Foundation</li>
          <li>Project 2025 partner alongside Heritage & FRC</li>
          <li>SPLC designated hate group for anti-LGBTQ positions <a href="https://www.splcenter.org/fighting-hate/extremist-files/group/alliance-defending-freedom" class="src" target="_blank">SPLC ↗</a></li>
        </ul>
      </div>

      <!-- FIRST LIBERTY -->
      <div class="card theme-blue">
        <div class="card-title">First Liberty Institute</div>
        <ul>
          <li>Formal LifeWise <strong>legal partner</strong> <a href="https://firstliberty.org/about/" class="src" target="_blank">Source ↗</a></li>
          <li>Featured in LifeWise documentary film</li>
          <li>Tim Dunn (TX oil billionaire) on board</li>
          <li>Co-authored LifeWise model RTRI bill with ADF</li>
          <li class="highlight-row">Documented bill presented to NACL Dec. 2024; members voted to adopt it <a href="https://azmirror.com/2026/01/28/arizona-republicans-advance-bill-forcing-schools-to-excuse-students-for-bible-classes/" class="src" target="_blank">AZ Mirror ↗</a></li>
        </ul>
      </div>

      <!-- TIM DUNN -->
      <div class="card theme-purple">
        <div class="card-title">Tim Dunn <span class="tag tag-warn">TX Oil Billionaire</span></div>
        <ul>
          <li>CrownQuest Operating (Midland, TX)</li>
          <li><strong>$5 million+</strong> to Great Lakes Conservative Fund for Rogers (2026) — 98%+ of PAC funding</li>
          <li>On board of First Liberty Institute <a href="https://firstliberty.org/about/" class="src" target="_blank">Source ↗</a></li>
          <li>Rogers' single largest outside donor</li>
        </ul>
      </div>

      <!-- NACL + FARACI -->
      <div class="card theme-blue span-2">
        <div class="card-title">National Assoc. of Christian Lawmakers + Matthew Faraci</div>
        <div style="display:grid;grid-template-columns:1fr 1fr;gap:8px;margin-top:4px;">
          <div>
            <div style="font-family:'IBM Plex Mono',monospace;font-size:8px;letter-spacing:1px;text-transform:uppercase;color:var(--accent-blue);margin-bottom:4px;">NACL</div>
            <ul>
              <li>LifeWise presented model RTRI bill to members December 2024 <a href="https://azmirror.com/2026/01/28/arizona-republicans-advance-bill-forcing-schools-to-excuse-students-for-bible-classes/" class="src" target="_blank">AZ Mirror ↗</a></li>
              <li>Bill explicitly cites ADF & First Liberty as contributors</li>
              <li>Members voted to adopt as model legislation</li>
              <li>Goal: change "may" to <strong>"shall"</strong> in state released-time laws — eliminating school board discretion</li>
              <li>Funded by ADF, First Liberty, American Family Association</li>
            </ul>
          </div>
          <div style="border-left:1px solid rgba(26,58,92,0.2);padding-left:8px;">
            <div style="font-family:'IBM Plex Mono',monospace;font-size:8px;letter-spacing:1px;text-transform:uppercase;color:var(--accent-blue);margin-bottom:4px;">Matthew Faraci <span class="tag tag-alert">⚠ KEY STRATEGIST</span></div>
            <ul>
              <li>NACL Advisory Board Member — Jewish & America-Israel Affairs</li>
              <li>Founder, <strong>Gideon300</strong> — conservative public affairs agency</li>
              <li>Co-Founder & Executive Producer, <em>The Chosen</em></li>
              <li>Former Bush Administration spokesman, Dept. of Labor</li>
              <li class="highlight-row">At Dec. 2024 NACL meeting publicly named the "may vs. shall" targeting strategy: focus on red states where districts can still say no and be <strong>"very aggressive"</strong> <a href="https://azmirror.com/2026/01/28/arizona-republicans-advance-bill-forcing-schools-to-excuse-students-for-bible-classes/" class="src" target="_blank">AZ Mirror ↗</a></li>
              <li>Called the U.S. "a Christian nation that tolerates other religions" on record</li>
              <li>The bridge between ADF/First Liberty model legislation and NACL's legislative distribution network</li>
            </ul>
          </div>
        </div>
      </div>

      <div class="divider"></div>

      <!-- SECTION LABEL: POLITICAL -->
      <div class="section-label">▌ TIER 2 — POLITICAL LAYER</div>

      <!-- MIKE ROGERS -->
      <div class="card theme-gold span-2" style="border-width:2px;">
        <div class="card-title" style="font-size:14px;">★ Mike Rogers — 2026 Michigan U.S. Senate Candidate</div>
        <ul>
          <li><strong>Endorsed by Trump</strong> · Sentinel Action Fund committed $15M+</li>
          <li>DeVos family direct donations: $46,200 + campaign appearances · $4M+ to MI 2024 races <a href="https://gandernewsroom.com/2023/10/31/anti-public-school-billionaire-betsy-devos-bankrolls-mike-rogers-senate-campaign/" class="src" target="_blank">Gander ↗</a></li>
          <li>$5M from Tim Dunn / Great Lakes Conservative Fund (2026)</li>
          <li><strong>Faith Coalition Leadership Team</strong> — 7 members, all with documented education connections <a href="https://rogersforsenate.com/news/rogers-announces-faith-coalition-leadership-team" class="src" target="_blank">Source ↗</a></li>
          <li>Endorsed by Bergman (MI-1), McClain (MI-9), Moolenaar (MI-2)</li>
        </ul>
        <div style="margin-top:8px; font-size:8.5px; font-family:'IBM Plex Mono',monospace; color:#888;">FAITH COALITION MEMBERS WITH EDUCATION CONNECTIONS ↓</div>
        <div style="margin-top:4px; display:grid; grid-template-columns:1fr 1fr 1fr; gap:4px;">
          <div style="background:rgba(200,134,10,0.08);padding:4px 6px;border-left:2px solid var(--accent-gold);font-size:9px;"><strong>Tim Cross</strong> — Muskegon<br>County GOP Chair + Whitehall board trustee <a href="https://www.abc12.com/news/politics/faith-leader-for-rogers-senate-campaign-didnt-believe-midland-church-sex-assault-victims/article_3eee19e5-7ab2-4b02-bde5-fc89b939569e.html" class="src" target="_blank">ABC12 ↗</a></div>
          <div style="background:rgba(200,134,10,0.08);padding:4px 6px;border-left:2px solid var(--accent-gold);font-size:9px;"><strong>Luke Meerman</strong> — MI House<br>School Aid subcommittee + Muskegon county <a href="https://gophouse.org/member/replukemeerman/about" class="src" target="_blank">Source ↗</a></div>
          <div style="background:rgba(200,134,10,0.08);padding:4px 6px;border-left:2px solid var(--accent-gold);font-size:9px;"><strong>Sen. Damoose</strong> — wife Margo<br>on Harbor Springs School Board</div>
          <div style="background:rgba(200,134,10,0.08);padding:4px 6px;border-left:2px solid var(--accent-gold);font-size:9px;"><strong>Linda Lee Tarver</strong> — Lansing<br>2022 MI State Board of Ed. candidate</div>
          <div style="background:rgba(200,134,10,0.08);padding:4px 6px;border-left:2px solid var(--accent-gold);font-size:9px;"><strong>Brian Ford</strong> — Ludington<br>Connected to Cross via Many Waters Ministries</div>
          <div style="background:rgba(200,134,10,0.08);padding:4px 6px;border-left:2px solid var(--accent-gold);font-size:9px;"><strong>Lorenzo Sewell</strong> + <strong>Alexandria Taylor</strong><br>Trump surrogates / election denial</div>
        </div>
      </div>

      <!-- AFC -->
      <div class="card theme-purple">
        <div class="card-title">American Federation for Children</div>
        <ul>
          <li>Betsy DeVos's national school privatization lobbying operation</li>
          <li>Spent <strong>$250M+</strong> on pro-voucher political activities</li>
          <li>Central engine of school privatization movement across 30+ states</li>
          <li>Aligned with GLEP (MI)</li>
        </ul>
      </div>

      <!-- MI ORGS -->
      <div class="card theme-purple">
        <div class="card-title">Michigan DeVos Organizations</div>
        <ul>
          <li><strong>GLEP</strong> — Great Lakes Education Project · endorses MI political candidates aligned w/ school choice · Founded by Betsy + Dick DeVos</li>
          <li><strong>Michigan Freedom Fund</strong> — DeVos-tied dark money group</li>
          <li><strong>Let MI Kids Learn</strong> — attempt to create private school scholarship tax credits · received $3M+ from DeVos family</li>
          <li><strong>Acton Institute</strong> (GR) — DeVos on board · Focus: school choice + Christian education</li>
          <li><strong>Mackinac Center</strong> — DeVos-funded · supports school choice · opposes public school funding</li>
        </ul>
      </div>

      <div class="divider"></div>

      <!-- SECTION LABEL: LIFEWISE -->
      <div class="section-label">▌ TIER 3 — LIFEWISE ACADEMY: NATIONAL STRUCTURE → MICHIGAN → MUSKEGON</div>

      <!-- LIFEWISE NATIONAL -->
      <div class="card theme-green">
        <div class="card-title">LifeWise Academy — National</div>
        <ul>
          <li>Founded 2018 by Joel Penton (Hilliard, OH) · division of <em>Stand for Truth</em> <a href="https://en.wikipedia.org/wiki/LifeWise_Academy" class="src" target="_blank">Wikipedia ↗</a></li>
          <li>Operates in 34 states · ~100,000 students · 1,600 staff <a href="https://www.nbc4i.com/news/local-news/hilliard/lifewise-academy-experiences-great-growth-amid-criticism/" class="src" target="_blank">NBC4 ↗</a></li>
          <li>Penton: describes public schools as a <strong>"mission field"</strong></li>
          <li>Franchise model: 10-step process includes <strong>"running for school board"</strong> <a href="https://lifewise.org/launch/" class="src" target="_blank">Source ↗</a></li>
          <li>Heritage Foundation Innovation Award — Sept. 2025 <a href="https://www.heritage.org/press/heritage-awards-over-1-million-conservative-organizations-2025-innovation-prizes" class="src" target="_blank">Source ↗</a></li>
          <li>Southern Baptist Convention provides curriculum</li>
          <li class="highlight-row"><strong>Local fundraising model:</strong> all funds raised by local churches and community members immediately become property of LifeWise, Inc. If a program fails or a community withdraws, funds are held for one year then redirected to the national launch fund <a href="https://lifewise.org/launch/" class="src" target="_blank">Source ↗</a></li>
        </ul>
        <div class="chain" style="margin-top:8px;">
          <div class="chain-node">Penton (CEO)</div>
          <div class="chain-arrow">→</div>
          <div class="chain-node">Stemen (SVP, 12 states)</div>
          <div class="chain-arrow">→</div>
          <div class="chain-node">Ruprecht (Regional, MI)</div>
          <div class="chain-arrow">→</div>
          <div class="chain-node local">LOCAL DIRECTORS</div>
        </div>
      </div>

      <!-- LIFEWISE MICHIGAN -->
      <div class="card theme-green">
        <div class="card-title">LifeWise — Michigan Footprint</div>
        <ul>
          <li><strong>Olivet Community Schools</strong> — active (2024, ~170 students)</li>
          <li><strong>Lowell Area Schools</strong> / Cherry Creek Elementary — active Oct. 2025</li>
          <li><strong>Whitehall District Schools</strong> — Steps 5–6 · Tim Cross is trustee</li>
          <li><strong>Montague Area Public Schools</strong> — Steps 5–6</li>
          <li><strong>Shelby Public Schools</strong> — Steps 5–6 <a href="https://respectpublicschools.com" class="src" target="_blank">Respect Public Schools ↗</a></li>
          <li class="highlight-row"><strong>Reeths-Puffer Schools</strong> — <span class="tag tag-warn">APRIL 20, 2026 LAUNCH</span> · No board vote documented <a href="https://us4.campaign-archive.com/home/?u=8ff3cba0c04fd0c57fb0082b9&id=32659f56e5" class="src" target="_blank">Newsletter ↗</a></li>
          <li><strong>Living Water Bible Church</strong> (Muskegon) — purchased branded school bus for LifeWise RP program · located outside the Reeths-Puffer district</li>
        </ul>
      </div>

      <!-- WEST MICHIGAN DISTRICTS -->
      <div class="card theme-green span-3">
        <div class="card-title">West Michigan Expansion — Per Respect Public Schools <a href="https://respectpublicschools.com" class="src" target="_blank">Source ↗</a></div>
        <div style="display:grid;grid-template-columns:repeat(5,1fr);gap:5px;margin-top:6px;">
          <div style="background:rgba(45,90,27,0.12);border-left:3px solid #b5281c;padding:4px 6px;border-radius:2px;">
            <div style="font-size:8.5px;font-weight:600;color:#b5281c;">LAUNCHED</div>
            <div style="font-size:9px;font-weight:600;">Thornapple Kellogg</div>
            <div style="font-size:8px;color:#666;">Middleville · Feb. 2026</div>
          </div>
          <div style="background:rgba(45,90,27,0.08);border-left:3px solid #c8860a;padding:4px 6px;border-radius:2px;">
            <div style="font-size:8.5px;font-weight:600;color:#c8860a;">STEP 9</div>
            <div style="font-size:9px;font-weight:600;">Rockford</div>
            <div style="font-size:8px;color:#666;">Near launch</div>
          </div>
          <div style="background:rgba(45,90,27,0.08);border-left:3px solid #c8860a;padding:4px 6px;border-radius:2px;">
            <div style="font-size:8.5px;font-weight:600;color:#c8860a;">STEP 9</div>
            <div style="font-size:9px;font-weight:600;">Northview Public</div>
            <div style="font-size:8px;color:#666;">Near launch</div>
          </div>
          <div style="background:rgba(45,90,27,0.06);border-left:3px solid #1a3a5c;padding:4px 6px;border-radius:2px;">
            <div style="font-size:8.5px;font-weight:600;color:#1a3a5c;">STEP 8</div>
            <div style="font-size:9px;font-weight:600;">Forest Hills</div>
            <div style="font-size:8px;color:#666;">Advancing</div>
          </div>
          <div style="background:rgba(45,90,27,0.06);border-left:3px solid #1a3a5c;padding:4px 6px;border-radius:2px;">
            <div style="font-size:8.5px;font-weight:600;color:#1a3a5c;">STEP 8</div>
            <div style="font-size:9px;font-weight:600;">Byron Center</div>
            <div style="font-size:8px;color:#666;">Advancing</div>
          </div>
          <div style="background:rgba(45,90,27,0.05);border-left:3px solid #4a2060;padding:4px 6px;border-radius:2px;">
            <div style="font-size:8.5px;font-weight:600;color:#4a2060;">STEP 6</div>
            <div style="font-size:9px;font-weight:600;">West Ottawa</div>
            <div style="font-size:8px;color:#666;">Organizing</div>
          </div>
          <div style="background:rgba(45,90,27,0.04);border-left:3px solid #666;padding:4px 6px;border-radius:2px;">
            <div style="font-size:8.5px;font-weight:600;color:#555;">STEP 4</div>
            <div style="font-size:9px;font-weight:600;">Whitecloud</div>
            <div style="font-size:8px;color:#666;">Early stage</div>
          </div>
          <div style="background:rgba(45,90,27,0.04);border-left:3px solid #666;padding:4px 6px;border-radius:2px;">
            <div style="font-size:8.5px;font-weight:600;color:#555;">STEP 4</div>
            <div style="font-size:9px;font-weight:600;">Caledonia</div>
            <div style="font-size:8px;color:#666;">Early stage</div>
          </div>
          <div style="background:rgba(45,90,27,0.04);border-left:3px solid #666;padding:4px 6px;border-radius:2px;">
            <div style="font-size:8.5px;font-weight:600;color:#555;">STEP 4</div>
            <div style="font-size:9px;font-weight:600;">Hudsonville</div>
            <div style="font-size:8px;color:#666;">Early stage</div>
          </div>
          <div style="background:rgba(45,90,27,0.04);border-left:3px solid #666;padding:4px 6px;border-radius:2px;">
            <div style="font-size:8.5px;font-weight:600;color:#555;">STEP 4</div>
            <div style="font-size:9px;font-weight:600;">Zeeland</div>
            <div style="font-size:8px;color:#666;">Early stage</div>
          </div>
          <div style="background:rgba(45,90,27,0.04);border-left:3px solid #666;padding:4px 6px;border-radius:2px;">
            <div style="font-size:8.5px;font-weight:600;color:#555;">STEP 4</div>
            <div style="font-size:9px;font-weight:600;">Hamilton</div>
            <div style="font-size:8px;color:#666;">Early stage</div>
          </div>
          <div style="background:rgba(45,90,27,0.04);border-left:3px solid #666;padding:4px 6px;border-radius:2px;">
            <div style="font-size:8.5px;font-weight:600;color:#555;">STEP 4</div>
            <div style="font-size:9px;font-weight:600;">Grandville</div>
            <div style="font-size:8px;color:#666;">Early stage</div>
          </div>
          <div style="background:rgba(45,90,27,0.04);border-left:3px solid #666;padding:4px 6px;border-radius:2px;">
            <div style="font-size:8.5px;font-weight:600;color:#555;">STEP 4</div>
            <div style="font-size:9px;font-weight:600;">Grand Rapids Public</div>
            <div style="font-size:8px;color:#666;">Early stage</div>
          </div>
          <div style="background:rgba(45,90,27,0.04);border-left:3px solid #666;padding:4px 6px;border-radius:2px;">
            <div style="font-size:8.5px;font-weight:600;color:#555;">STEP 4</div>
            <div style="font-size:9px;font-weight:600;">Grand Haven</div>
            <div style="font-size:8px;color:#666;">Early stage</div>
          </div>
        </div>
        <div style="margin-top:6px;font-size:8px;color:#666;font-family:'IBM Plex Mono',monospace;">Steps 1–4: organizing · Step 6: seeking approval · Steps 8–9: near launch · Step 10: launched</div>
      </div>

      <!-- BEN RUPRECHT -->
      <div class="card theme-green">
        <div class="card-title">Ben Ruprecht — Regional Rep.</div>
        <ul>
          <li>Based in Auburn, IN</li>
          <li>Responsible for ALL Michigan programs + N. Indiana, IL, WI, IA, MO, KS, NE</li>
          <li>On record: prefers school-day scheduling because it <strong>maximizes enrollment</strong></li>
          <li>All Michigan local directors report through this regional structure</li>
          <li>All Michigan programs — including RP's April 20 launch — are his responsibility</li>
        </ul>
      </div>

      <!-- BENJ SPENCER -->
      <div class="card theme-red">
        <div class="card-title">Benj Spencer — LifeWise RP Director <span class="tag tag-alert">⚠ KEY LOCAL LINK</span></div>
        <ul>
          <li>LifeWise Reeths-Puffer Program Director · <strong>April 20, 2026 launch</strong> <a href="https://www.facebook.com/reel/1981894392541018" class="src" target="_blank">Video ↗</a></li>
          <li>Lives in <strong>Egelston Township</strong> — which feeds Reeths-Puffer Schools</li>
          <li>Elected Republican Precinct Delegate, Egelston Twp. Precinct 3 (2022) <a href="https://ballotpedia.org/Muskegon_County,_Michigan,_elections,_2024" class="src" target="_blank">Ballotpedia ↗</a></li>
          <li>Ran for <strong>Egelston Township Board of Trustees</strong> (2024) <a href="https://ballotpedia.org/Muskegon_County,_Michigan,_elections,_2024" class="src" target="_blank">Ballotpedia ↗</a></li>
          <li class="highlight-row"><strong>Muskegon County GOP Communications Committee Vice Chair</strong> — reports directly to Chair Tim Cross <a href="https://www.muskegongop.com/single-post/muskegon-county-republicans-precinct-delegate-endorsed-candidates" class="src" target="_blank">Muskegon GOP ↗</a></li>
        </ul>
      </div>

      <div class="divider"></div>

      <!-- LOCAL SECTION -->
      <div class="local-section">
        <div class="local-section-title">▌ TIER 4 — MUSKEGON COUNTY: THE CENTRAL LOCAL NODE</div>

        <div class="local-grid">
          <!-- TIM CROSS -->
          <div class="card theme-red" style="border-width:2.5px; background:#fff8f6;">
            <div class="card-title" style="font-size:12px;">★ TIM CROSS<br><span style="font-size:9px;font-weight:400;font-family:'IBM Plex Sans',sans-serif;">The Central Convergence Point</span></div>
            <div class="role-list">
              <div class="role-item"><span class="role-num">①</span> <span><strong>Chair</strong>, Muskegon County Republican Executive Committee <a href="https://www.muskegongop.com/executive-committee" class="src" target="_blank">Source ↗</a></span></div>
              <div class="role-item"><span class="role-num">②</span> <span>Founding Pastor, <strong>Living Word Church Muskegon</strong> (Barclay Ministries affiliate) <a href="https://lwcofmuskegon.org/about-us" class="src" target="_blank">Source ↗</a></span></div>
              <div class="role-item"><span class="role-num">③</span> <span>Member, <strong>Righteous Preachers Network</strong> <a href="https://youtu.be/fPGLRgh8smU?si=RdYttNFnNqrRYmfw" class="src" target="_blank">Video ↗</a></span></div>
              <div class="role-item"><span class="role-num">④</span> <span>Member, <strong>Mike Rogers' Faith Coalition Leadership Team</strong> <a href="https://rogersforsenate.com/news/rogers-announces-faith-coalition-leadership-team" class="src" target="_blank">Source ↗</a></span></div>
              <div class="role-item"><span class="role-num">⑤</span> <span>Elected Trustee, <strong>Whitehall District Schools Board</strong> <a href="https://www.whitehallschools.net/ourdistrict/boardofeducation/tim-cross/" class="src" target="_blank">Source ↗</a></span></div>
            </div>
          </div>

          <!-- MUSKEGON GOP EC -->
          <div class="card theme-gold span-2">
            <div class="card-title">Muskegon County GOP Executive Committee — Documented Education & LifeWise Connections <a href="https://www.muskegongop.com/executive-committee" class="src" target="_blank">Full EC ↗</a></div>
            <div style="display:grid;grid-template-columns:1fr 1fr;gap:6px;margin-top:6px;">
              <ul>
                <li class="highlight-row"><strong>Tim Cross</strong> (Chair) — Whitehall board trustee · LifeWise advancing to vote · Living Word Church founder · Rogers Faith Coalition · Righteous Preachers Network <a href="https://www.abc12.com/news/politics/faith-leader-for-rogers-senate-campaign-didnt-believe-midland-church-sex-assault-victims/article_3eee19e5-7ab2-4b02-bde5-fc89b939569e.html" class="src" target="_blank">ABC12 ↗</a></li>
                <li class="highlight-row"><strong>Benj Spencer</strong> (Comms Vice Chair) — LifeWise RP Program Director · Egelston Twp. Precinct Delegate · 2024 board candidate · reports to Cross <a href="https://www.muskegongop.com/single-post/muskegon-county-republicans-precinct-delegate-endorsed-candidates" class="src" target="_blank">Muskegon GOP ↗</a></li>
                <li><strong>Tom Zeimer</strong> (at-large) — Ran with Cross as "conservative candidates" for Whitehall school board 2022 · currently Whitehall City Council <a href="https://muskegonpundit.blogspot.com/2022/10/november-2022-election-state-wide.html" class="src" target="_blank">Source ↗</a></li>
                <li><strong>Tammy Vrosh</strong> (at-large) — GOP-endorsed Mona Shores school board candidate 2022 <a href="https://muskegonpundit.blogspot.com/2022/10/november-2022-election-state-wide.html" class="src" target="_blank">Source ↗</a></li>
              </ul>
              <ul>
                <li><strong>Malinda Pego</strong> (ex-officio) — Former acting MI GOP state chair (Karamo crisis, Jan. 2024) <a href="https://ballotpedia.org/Republican_Party_of_Michigan" class="src" target="_blank">Ballotpedia ↗</a> · Named speaker at Oct. 2022 Unite America rally at Living Word Church</li>
                <li><strong>Deb Null</strong> (Vice Chair) — Named speaker at Oct. 2022 Unite America rally · endorsed Bernadette Smith for National Committeewoman</li>
                <li><strong>Michelle Hazekamp</strong> (Secretary) — Chaired 2022 convention slate that elected Cross to EC · former Comms Committee Chair <a href="https://www.muskegongop.com/executive-committee" class="src" target="_blank">Muskegon GOP ↗</a></li>
                <li><strong>Luke Meerman</strong> (statutory, state rep.) — MI House Appropriations Subcommittee on School Aid & Education · endorsed by GLEP & Michigan Freedom Network <a href="https://gophouse.org/member/replukemeerman/about" class="src" target="_blank">Source ↗</a></li>
                <li><strong>John Moolenaar</strong> (statutory, federal rep.) — Co-chair, Congressional School Choice Caucus <a href="https://moolenaar.house.gov/media-center/press-releases/congressman-moolenaar-senator-scott-introduce-national-school-choice" class="src" target="_blank">Source ↗</a></li>
              </ul>
            </div>
            <div style="margin-top:8px;padding:5px 8px;background:rgba(200,134,10,0.08);border-left:2px solid var(--accent-gold);font-size:9px;">
              <strong>Oct. 16, 2022 Unite America Rally:</strong> Organized by MIGOP Ethnic Vice Chair Bernadette Smith · Planned for Hackley Park, moved to Living Word Church (Tim Cross's church) due to rain · Confirmed speakers: Tim Cross, Sondra Cross, Malinda Pego, Deb Null, Tudor Dixon, John Gibbs, Ryan Kelley · Topics listed: school boards, curriculum, local government
              <a href="https://uniteformichigan.com/event/muskegon-unite-america" class="src" target="_blank">Event listing ↗</a>
              <a href="https://happeningnext.com/event/muskegon-unite-america-rally-with-tudor-dixon-eid3a09ed9q7s" class="src" target="_blank">Venue confirmation ↗</a>
              <a href="https://www.facebook.com/livingwordmuskegon" class="src" target="_blank">Church post ↗</a>
            </div>
          </div>

          <!-- WHITEHALL ORIGIN -->
          <div class="card theme-red">
            <div class="card-title">The Whitehall Precedent<br><span style="font-size:8px;font-weight:400;">How the playbook works in practice</span></div>
            <ul>
              <li><strong>2021:</strong> Whitehall HS Gay-Straight Alliance sends Pride week email. Cross appears at board meeting, calls resources "pornographic."</li>
              <li><strong>2022:</strong> Cross & Tom Zeimer run together for Whitehall school board as "the conservative candidates." Cross wins. <a href="https://muskegonpundit.blogspot.com/2022/10/november-2022-election-state-wide.html" class="src" target="_blank">Source ↗</a></li>
              <li><strong>Now:</strong> LifeWise advances to Steps 5–6 at Whitehall — Cross will vote on it.</li>
              <li class="highlight-row">This is the LifeWise franchise model — including "running for school board" — documented in real time. <a href="https://lifewise.org/launch/" class="src" target="_blank">LifeWise model ↗</a></li>
            </ul>
          </div>

          <!-- BARCLAY / WARNING -->
          <div class="card theme-warn">
            <div class="card-title">⚠ Barclay Ministries Scandal</div>
            <ul>
              <li>Cross has 40-year documented connection to Mark Barclay ministries network <a href="https://www.abc12.com/news/politics/faith-leader-for-rogers-senate-campaign-didnt-believe-midland-church-sex-assault-victims/article_3eee19e5-7ab2-4b02-bde5-fc89b939569e.html" class="src" target="_blank">ABC12 ↗</a></li>
              <li><strong>Brandon Saylor</strong> — sentenced 2024, 5–15 yrs, child sex crimes</li>
              <li><strong>James Randolph</strong> (Barclay's son-in-law) — sentenced 25–40 yrs <a href="https://www.abc12.com/news/crime/former-living-word-church-pastor-sentenced-to-25-years-in-prison/article_26b03d0f-d6bc-44e4-b965-19a15fbf35cf.html" class="src" target="_blank">ABC12 ↗</a></li>
              <li><strong>Randy Saylor</strong> — no contest Jan. 2026, 11 counts, 10+ yr minimum <a href="https://www.mlive.com/news/saginaw-bay-city/2026/03/michigan-youth-minister-with-prior-rape-conviction-sentenced-for-sexual-abuse-of-minor.html" class="src" target="_blank">MLive ↗</a></li>
              <li class="highlight-row">Cross admitted on YouTube he initially did not believe the victims. Identified himself as member of the Righteous Preachers Network. <a href="https://youtu.be/fPGLRgh8smU?si=RdYttNFnNqrRYmfw" class="src" target="_blank">Video ↗</a></li>
              <li>Rogers campaign has not responded. Cross remains listed on Faith Coalition page. <a href="https://michigandems.com/two-weeks-later-mike-rogers-still-silent-about-his-campaign-leader-who-didnt-believe-midland-church-sex-assault-victims/" class="src" target="_blank">MI Dems ↗</a></li>
            </ul>
          </div>
        </div>
      </div>

      <!-- ALERT ROW -->
      <div class="alert-box span-4">
        <div class="alert-icon">⚠</div>
        <p><strong>THE DOCUMENTED CORE FINDING:</strong> The Chair of the Muskegon County Republican Party (Tim Cross) simultaneously sits on a school board where LifeWise is advancing, serves on a U.S. Senate candidate's Faith Coalition, and has a 40-year connection to a ministry network with three convicted child sex abusers — while his party's Communications Vice Chair (Benj Spencer) runs LifeWise at the county's largest school district. NACL Advisory Board Member Matthew Faraci publicly named the national strategy at the December 2024 NACL meeting: target states where school boards can still say no, and be "very aggressive" in changing that. At least five additional Muskegon County GOP Executive Committee members have documented education governance connections. <strong>All connections sourced from public records, official filings, court documents, and on-record statements.</strong></p>
      </div>

    </div>

    <!-- FOOTER -->
    <div class="footer">
      <div class="footer-note">
        METHODOLOGY: All claims sourced from public records including Muskegon County official election results, Muskegon County GOP website, Michigan Secretary of State filings, Ballotpedia, court records, YouTube videos, official campaign materials, and on-record statements. Network connections are documented, not inferred. Correlation is noted; coordination is not claimed where not documented.
      </div>
      <div class="footer-key">
        Research: Cassie Nastase<br>
        Muskegon, MI<br>
        March 2026<br><br>
        Interactive network map available.<br>
        Contact for full documentation.
      </div>
    </div>

  </div><!-- /content -->
</div><!-- /page -->
</body>
</html>
