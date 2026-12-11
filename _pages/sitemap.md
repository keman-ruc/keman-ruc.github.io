---
layout: archive
title: "Sitemap"
permalink: /sitemap/
lang: en
locale: en_US
author_profile: true
---

## Pages

- [中文主页]({{ '/' | relative_url }})
- [English Homepage]({{ '/en/' | relative_url }})
- [代表性项目]({{ '/projects/' | relative_url }})
- [Selected Projects]({{ '/en/projects/' | relative_url }})
- [Publications]({{ '/publications/' | relative_url }})

An [XML sitemap]({{ '/sitemap.xml' | relative_url }}) is also available.

## Publication Details

{% assign publication_pages = site.publications | sort: "date" | reverse %}
<ul>
{% for publication in publication_pages %}
  <li><a href="{{ publication.url | relative_url }}">{{ publication.title | escape }}</a></li>
{% endfor %}
</ul>
