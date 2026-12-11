---
layout: page
title: "Prepare for Programming with Python"
permalink: /prepare/
---

{% assign workshop = site.pages | where: "path", "index.md" | first %}

<p class="lead">
  <strong>{{ workshop.startdate | date: "%A, %B %-d, %Y" }}</strong>, {{ workshop.humantime }}<br>
  {{ workshop.address }}
</p>

<p>No previous programming experience is required. Please complete these steps <strong>before</strong> the workshop:</p>

<ol>
  <li><a href="#python">Install Python</a> (Miniforge, or Anaconda on UDE-managed computers) and check that Jupyter Notebook starts.</li>
  <li><a href="#data">Download the lesson data</a>.</li>
  <li>Fill out the <a href="{{ site.pre_survey }}{{ site.github.project_title }}" target="_blank" rel="noopener noreferrer">pre-workshop survey</a>.</li>
  <li>Read the <a href="https://docs.carpentries.org/policies/coc/" target="_blank" rel="noopener noreferrer">Code of Conduct</a>.</li>
</ol>

<p>On the day, bring your laptop and its charging cable.</p>

{% include swc/setup.html %}

<div class="card mb-2" id="data">
  <div class="card-header">
    <h5>Lesson data</h5>
  </div>
  <div class="card-body">
    <ol>
      <li>Create a new folder called <code>swc-python</code> on your Desktop.</li>
      <li>Download <a href="https://swcarpentry.github.io/python-novice-inflammation/data/python-novice-inflammation-data.zip">python-novice-inflammation-data.zip</a> and move it into that folder.</li>
      <li>Unzip it (double-click on most computers). You should now have a folder <code>data</code> inside <code>swc-python</code> that contains <code>inflammation-01.csv</code> and other files.</li>
    </ol>
  </div>
</div>

<div class="alert alert-secondary">
  <strong>Need help?</strong> If something does not work, email
  {% for email in workshop.email %}<a href="mailto:{{ email }}">{{ email }}</a>{% unless forloop.last %} or {% endunless %}{% endfor %}
  before the workshop, or bring your laptop and arrive about 15 minutes early.
</div>
