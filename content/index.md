---
title: Documentation basics
---

# {{ title }}

<p>Working principles for documenting procedures when there is no documentation person: first steps, tool directions, and rules for writing reference docs that scan.</p>

## Contents

<ol class="toc">
{%- for chapter in collections.chapters %}
<li><time datetime="{{ chapter.date.toISOString().slice(0,10) }}">{{ chapter.date.toISOString().slice(0,10) }}</time><a href="{{ chapter.url }}">{{ chapter.data.title }}</a>{% if chapter.data.description %}<p class="dek">{{ chapter.data.description }}</p>{% endif %}</li>
{%- endfor %}
</ol>
