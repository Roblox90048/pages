---
layout: post 
show_reading_time: false
title: About
description: My name is Utkarsh, and I am a student as DNHS.
permalink: /about/
---
layout: post
show_reading_time: true
title: About Me
description: My name is Utkarsh, and I am a student at DNHS.

---

## As a conversation Starter

Here are some places I have lived.

<!-- SECTION 1: Flag are made with JavaScript using Wikipedia images -->
<div id="grid_container"></div>

<script>
var outputElement = document.getElementById("grid_container");

// Clear the output
outputElement.innerHTML = '';

// Data array
const living_in_the_world = [
  {flag: "https://upload.wikimedia.org/wikipedia/commons/0/01/Flag_of_California.svg", greeting: "Hey", description: "California - forever"},
];

// Create grid container
const container = document.createElement('div');
container.id = 'grid_container';
container.style.display = 'grid';
container.style.gridTemplateColumns = 'repeat(auto-fill, minmax(150px, 1fr))';
container.style.gap = '10px';

// Loop through each location
for (const location of living_in_the_world) {
  // Create grid item
  const gridItem = document.createElement('div');
  gridItem.style.textAlign = 'center';
  
  // Create and add flag image
  const img = document.createElement('img');
  img.src = location.flag;
  img.alt = location.description + ' Flag';
  img.style.width = '100%';
  img.style.height = '100px';
  img.style.objectFit = 'contain';
  
  // Create description
  const description = document.createElement('p');
  description.textContent = location.description;
  description.style.margin = '5px 0';
  description.style.fontWeight = 'bold';
  
  // Create greeting
  const greeting = document.createElement('p');
  greeting.textContent = location.greeting;
  greeting.style.margin = '5px 0';
  greeting.style.fontStyle = 'italic';
  greeting.style.opacity = '0.7';
  
  // Add all elements to grid item
  gridItem.appendChild(img);
  gridItem.appendChild(description);
  gridItem.appendChild(greeting);
  
  // Add grid item to container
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

<!-- Section 3: Image Galley is made using Style and HTML and GitHub /images -->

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

<!-- This grid_container class is used by CSS styling and the id is used by JavaScript connection -->
<div class="grid-container" id="grid_container">
    <!-- content will be added here by JavaScript -->
</div>

<div class="image-gallery">
  <img src="{{site.baseurl}}/images/about/missionary.jpg" alt="Image 1">
</div>
