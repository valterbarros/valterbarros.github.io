---
layout: default
title: Artigos
description: "Artigos de Valter Barros sobre desenvolvimento web, frontend, Go, carreira em tecnologia e o impacto da IA na vida dos programadores."
lang: pt-BR
---

# Artigos

Aqui está a lista de posts:

<ul>
  {% for post in site.posts %}
    <li>
      <time datetime="{{ post.date | date_to_xmlschema }}">{{ post.date | date: "%d/%m/%Y" }}</time> — 
      <a href="{{ post.url | relative_url }}">{{ post.title }}</a>
    </li>
  {% endfor %}
</ul>

<hr>

<style>
  .section-informations {
    position: absolute;
    translate: -50%;
    left: 50%;
  }
</style>

{% include contact.html locale="pt" %}
