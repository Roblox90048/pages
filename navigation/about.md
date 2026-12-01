---
layout: post
show_reading_time: false
title: About
description: My name is Utkarsh, and I am a student at DNHS.
permalink: /about/
---

## As a conversation Starter

Here are some places I have lived.

<!-- SECTION 1: Flag are made with JavaScript using Wikipedia images -->
<div id="grid_container"></div>

<script>
var outputElement = document.getElementById("grid_container");
outputElement.innerHTML = '';

const living_in_the_world = [
  {flag: "https://wikimedia.org", greeting: "Hey", description: "California - forever"},
];

const container = document.createElement('div');
container.style.display = 'grid';
container.style.gridTemplateColumns = 'repeat(auto-fill, minmax(150px, 1fr))';
container.style.gap = '10px';

for (const location of living_in_the_world) {
  const gridItem = document.createElement('div');
  gridItem.style.textAlign = 'center';
  
  const img = document.createElement('img');
  img.src = location.flag;
  img.alt = location.description + ' Flag';
  img.style.width = '100%';
  img.style.height = '100px';
  img.style.objectFit = 'contain';
  
  const description = document.createElement('p');
  description.textContent = location.description;
  description.style.margin = '5px 0';
  description.style.fontWeight = 'bold';
  
  const greeting = document.createElement('p');
  greeting.textContent = location.greeting;
  greeting.style.margin = '5px 0';
  greeting.style.fontStyle = 'italic';
  greeting.style.opacity = '0.7';
  
  gridItem.appendChild(img);
  gridItem.appendChild(description);
  gridItem.appendChild(greeting);
  container.appendChild(gridItem);
}

outputElement.appendChild(container);
</script>

---

<!-- SECTION 2: Journey descriptions are made with Markdown using emojis -->

### Journey through Life

Here is what I did at those places

- 🏫 Monterey Ridge Elementary
- 🏫 Oak Valley
- 🏫 Del Norte

### Culture, Family, and Fun

Everything for me, as for many others, revolves around family and faith. Oh, to stay in context of this site ... don't forget I like code, code, coding.

- My family consists of 5 people.

---

<!-- Section 3: Image Gallery is made using Style and HTML and GitHub /images -->

<style>
    .image-gallery {
        display: flex;
        flex-wrap: nowrap;
        overflow-x: auto;
        gap: 10px;
    }

    .image-gallery img {
        max-height: 150px;
        object-fit: cover;
        border-radius: 5px;
    }
</style>

<div class="image-gallery">
  <img src="{{site.baseurl}}/images/about/missionary.jpg" alt="Image 1">
</div>
