---
layout: default
title: Samagra
permalink: /initiatives/samagra/
---

<div class="initiative-page-hero">
  <a href="{{ site.baseurl }}/lab_initiatives/" class="initiative-back"><i class="ph ph-arrow-left"></i> Lab Initiatives</a>
  <p class="story-label"><i class="ph ph-hammer"></i> Lab Initiative</p>
  <h1 class="initiative-page-h">Samagra</h1>
  <p class="initiative-page-tag">The AI Crafting Programme. 100 days of building real software with AI.</p>
</div>

<p class="idt-lead">How many coding tutorials have you saved and never finished? Samagra starts from a simple idea: knowing how something works and actually making it work are two different things. So instead of another course to watch, it is a 100-day programme from IIT Ropar where you build real software with AI, from the first day.</p>

<p class="idt-note">Prompting is only one part of it. Samagra teaches you to decide what to build, guide AI models and coding tools, read and understand the code they produce, test it, and ship software that works.</p>

<div class="idt-actions">
  <a href="https://samagra.annam.ai/" target="_blank" rel="noopener" class="idt-btn"><i class="ph ph-globe"></i> samagra.annam.ai</a>
</div>

## Samagra 2026, by the numbers

<div class="idt-stats">
{% for s in site.data.samagra.stats %}  <div class="idt-stat"><span class="idt-stat-n">{{ s.number }}</span><span class="idt-stat-l">{{ s.label }}</span></div>
{% endfor %}</div>

## How it works

<div class="idt-cards">
  <div class="idt-card">
    <div class="idt-card-icon"><i class="ph ph-chats-circle"></i></div>
    <div class="idt-card-name">Start with a conversation</div>
    <p class="idt-card-desc">Every learner begins with a short chat with Yaksha, the lab's AI interviewer, about their background, how they use AI today and what they hope to build. It takes about ten minutes and it is not a test.</p>
  </div>
  <div class="idt-card">
    <div class="idt-card-icon"><i class="ph ph-play-circle"></i></div>
    <div class="idt-card-name">Learn on ViBe</div>
    <p class="idt-card-desc">Each module comes with concept videos, hands-on tutorials and short quizzes on ViBe, the lab's learning platform, along with module-wise notes on the Samagra dashboard that learners can make their own. Samagra learners have their own ViBe:</p>
    <a href="https://vibe.vicharanashala.org" target="_blank" rel="noopener" class="idt-card-link"><i class="ph ph-arrow-square-out"></i> vibe.vicharanashala.org</a>
  </div>
  <div class="idt-card">
    <div class="idt-card-icon"><i class="ph ph-users-three"></i></div>
    <div class="idt-card-name">Build together</div>
    <p class="idt-card-desc">Live sessions at 8 PM, a daily informal room at 9 PM for debugging and co-working, a Q&amp;A desk open 11 AM to 11 PM, and a community forum where no question is a silly one.</p>
  </div>
</div>

## The modules

<div class="idt-pillars">
{% for m in site.data.samagra.modules %}  <div class="idt-pillar"><span class="idt-pillar-n">{{ forloop.index }}</span><span class="idt-pillar-t"><strong>{{ m.name }}</strong><br>{{ m.desc }}</span></div>
{% endfor %}</div>

## Latest live sessions

{% assign samagra_sessions = site.data.samagra.sessions | reverse %}
<div class="idt-sessions">
{% for s in samagra_sessions limit: 3 %}  <div class="idt-session">
    <div class="idt-session-title">{{ s.title }}</div>
    <div class="idt-session-by">{{ s.date }}</div>
  </div>
{% endfor %}</div>

{% if samagra_sessions.size > 3 %}
<details class="idt-more">
  <summary class="idt-btn idt-btn-ghost"><span class="idt-more-show">See more sessions</span><span class="idt-more-hide">Show fewer</span></summary>
  <div class="idt-sessions">
{% for s in samagra_sessions offset: 3 %}    <div class="idt-session">
      <div class="idt-session-title">{{ s.title }}</div>
      <div class="idt-session-by">{{ s.date }}</div>
    </div>
{% endfor %}  </div>
</details>
{% endif %}

<div class="idt-cta">
  <div class="idt-cta-t">Ready to stop collecting tutorials?</div>
  <p>Find out more about Samagra and the next batch on the programme site.</p>
  <div class="idt-actions">
    <a href="https://samagra.annam.ai/" target="_blank" rel="noopener" class="idt-btn"><i class="ph ph-arrow-square-out"></i> Visit Samagra</a>
  </div>
</div>
