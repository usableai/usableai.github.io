---
layout: page
title: Team
subtitle: "The people behind AIXLab ♥"
---

<div class="aix-section-label">How we work</div>
<h2 class="aix-section-title">Collaboration</h2>

<p>
  We work closely with industry and clinical partners to ground our research in real
  data and real problems. We are always looking for industrial collaborators, and for
  master's students to join us as interns or to write their master's thesis with us.
</p>

<p>
  We care about open communication. Our students work directly with industry partners,
  testing their ideas against industrial problems and in real testbeds and environments.
  This keeps the research grounded and gives students firsthand exposure to how AI
  systems actually get used.
</p>

<p>
  At AIXLab, we support one another and invest in building strong personal connections. We give each other room to think and help one another grow, both as researchers and as people. Every PhD student takes ownership of their research, with the freedom to shape its direction and the support to produce work they can be proud of. Independent and critical thinking are central to our lab culture. We expect everyone to form their own views, question assumptions (particularly our own), and remain open to evidence that challenges their thinking.
</p>

<p>
  Interested in joining or collaborating?
  <a href="/opportunities">See open positions</a>
  or email <a href="mailto:yinan@chalmers.se">yinan@chalmers.se</a>.
</p>

<h2 class="aix-section-title" style="margin-top:3rem">Members <em style="font-weight:400; font-size:.55em; color:var(--text-muted); margin-left:.6rem; letter-spacing:.02em; vertical-align:middle">— alphabetic order</em></h2>

{% assign active = site.data.members | where: "group", "active" | sort: "name" %}
{% assign alumni = site.data.members | where: "group", "alumni" | sort: "name" %}

<section class="aix-team-group">
<h2 class="aix-team-group__heading">Active Members</h2>
<div class="aix-team-grid">
{% for member in active %}{% include member-card.html member=member %}{% endfor %}
</div>
</section>

{% if alumni and alumni.size > 0 %}
<section class="aix-team-group aix-team-group--alumni">
<h2 class="aix-team-group__heading">Alumni</h2>
<div class="aix-team-grid">
{% for member in alumni %}{% include member-card.html member=member %}{% endfor %}
</div>
</section>
{% endif %}
