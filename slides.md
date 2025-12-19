---
# try also 'default' to start simple
theme: neversink
# random image from a curated Unsplash collection by Anthony
# like them? see https://unsplash.com/collections/94734566/slidev
background: https://cover.sli.dev
# some information about your slides (markdown enabled)
title: MEA-NAP
info: |
  Talk in Hong Kong (2025) about MEA-NAP 
# apply UnoCSS classes to the current slide
class: text-center
# https://sli.dev/features/drawing
drawings:
  persist: false
# slide transition: https://sli.dev/guide/animations.html#slide-transitions
transition: slide-left
# enable MDC Syntax: https://sli.dev/features/mdc
mdc: true
# duration of the presentation
duration: 35min
---


<img src="/mea-nap-logo.png" class="mx-auto mt-10 w-[90%]" />

A flexible network analysis pipeline for neuronal 2D and 3D organoid multielectrode recordings

Timothy Sit @ HK 2025

---
layout: side-title
---

:: title ::

# Talk outline 

:: content ::

<div class="mt-45">

<v-clicks>

1. Network analysis as a tool to study neural networks
2. MEA-NAP: a toolbox for network analysis
3. Future directions of MEA-NAP

</v-clicks>

</div>


---
layout: section 
color: sky-light
---

# Part I : Network analysis as a tool to study neural networks 

---
layout: side-title
color: sky-light
---

:: title :: 

# The nervous system as a network

:: content ::


If we understand every part of this network and how are they connected, do we understand the nervous system?


---
layout: side-title
color: sky-light
---

:: title :: 

# A network of 302 neurons 

C(aenorhabditis) elegans

:: content ::

<div class="relative h-full flex items-center justify-center">

  <!-- Image 1 -->
  <img
    src="/c-elegans.jpg"
    class="mx-auto mt-10 w-[100%] absolute inset-0"
    v-click-hide="2"
  />

  <!-- Image 2 + citation -->
  <div
    class="absolute inset-0 flex flex-col items-center"
    v-click="2"
    v-click-hide="3"
  >
    <img
      src="/c-elegans-neural-network-figure-1-right.png"
      class="mx-auto mt-10 w-[100%]"
    />

  <div class="text-sm text-center mt-4">
    Yan & Vertes et al., 2017, <i>Nature</i>
  </div>
</div>

</div>



---
layout: side-title
color: sky-light
---

:: title ::

# The brain from a network scientists's perspective 


1. Nodes as neurons
2. Edges as connections

:: content :: 

<div class="relative w-full h-full flex items-center justify-center mt-30">
  <!-- Drawing area -->
  <div class="relative w-[70%] h-[50%]">
    <svg viewBox="0 0 800 400" class="w-full h-full">
      <!-- Nodes (visible from the start) -->
      <circle cx="200" cy="200" r="42" class="fill-white stroke-blue" stroke-width="4" />
      <circle cx="600" cy="200" r="42" class="fill-white stroke-blue" stroke-width="4" />

  <!-- Optional node labels -->
  <text x="200" y="215" text-anchor="middle" class="fill-blue" font-size="13">A</text>
  <text x="600" y="215" text-anchor="middle" class="fill-blue" font-size="13">B</text>

  <!-- Edge: appears on click 2 -->
  <line
    x1="242" y1="200" x2="558" y2="200"
    class="stroke-blue transition-all duration-500"
    stroke-linecap="round"
    stroke-width="6"
    v-click="2"
    v-click-hide="3"
  />

  <!-- Edge: thicker version appears on click 3 -->
  <line
    x1="242" y1="200" x2="558" y2="200"
    class="stroke-blue transition-all duration-500"
    stroke-linecap="round"
    stroke-width="18"
    v-click="3"
  />

  <!-- "edge" label appears with the edge (click 2), hides when switching to weight (click 3) -->
  <g v-click="2" v-click-hide="3">
    <rect x="360" y="135" width="90" height="40" rx="10" class="fill-white/90" />
    <text x="405" y="163" text-anchor="middle" class="fill-blue" font-size="13">edge</text>
  </g>

  <!-- "edge weight" label appears with thick edge (click 3) -->
  <g v-click="3">
    <rect x="320" y="255" width="170" height="44" rx="12" class="fill-white/90" />
    <text x="405" y="285" text-anchor="middle" class="fill-blue" font-size="13">edge weight</text>
  </g>
</svg>
</div>

</div>



---
layout: side-title
color: sky-light
---

:: title ::

# Studying brains beyond worms 

:: content ::

 - something about MEAs 
 - something about organoids 



---
layout: side-title
color: sky-light
---

:: title ::

# What can we do with all this data? 

:: content :: 





---
layout: section 
color: orange
---

# Part II : MEA-NAP : a toolbox for network analysis 

---
layout: side-title
color: orange
clicks: 3
---

:: title :: 

# What is MEA-NAP?

<v-click>

MEA-NAP is a (MATLAB-based) software toolbox that takes in raw voltage data from microelectrode arrays, extracts neural activity and outputs their network properties

</v-click>

<v-click>

It is divided into 5 main steps

</v-click>


:: content :: 

<div class="relative mx-auto mt--5 w-full h-[60vh] overflow-hidden">
  <img
    src="/mea-nap-overview.png"
    class="absolute top-0 left-0 w-full transition-transform duration-700 ease-in-out"
    :class="$slidev.nav.clicks >= 3 ? '-translate-y-[40%]' : 'translate-y-0'"
  />
</div>

---
layout: side-title
color: orange
---

:: title :: 

# How do I get access to MEA-NAP?

:: content :: 

<v-click>

Code publicly available on github: https://github.com/SAND-Lab/MEA-NAP

</v-click>

<v-click>

<div class="h-full flex items-center justify-center">

<img src="/mea-nap-cell-reports-methods-cover.jpg" class="mx-auto mt-10 w-[50%]"/>
<img src="/mea-nap-graphical-abstract-and-title.png" class="mx-auto mt-10 w-[65%]" />

</div>

</v-click>

---
layout: side-title
color: orange
---

:: title :: 

# How do I use MEA-NAP?

1. Specify input data location 
2. Specify spreadsheet containing list of files
3. Set parameters 
4. Click run!


:: content :: 


<img src="/mea-nap-gui-ubuntu.png" class="mx-auto mt-10 w-[100%]"/>


---
layout: side-title
color: orange
---

:: title :: 

# Step 1: Spike detection 

<div class="
  !text-left
  [&_ul]:!text-left
  [&_li]:!text-left
  [&_ul]:pl-15
  [&_ul>li]:ml-0
  [&_ul>li]:pl-0
">

- Threshold-based methods
- Template-based methods


</div>

Further post-hoc processing

<div class="
  !text-left
  [&_ul]:!text-left
  [&_li]:!text-left
  [&_ul]:pl-15
  [&_ul>li]:ml-0
  [&_ul>li]:pl-0
">


- artifact removal
- waveform alignment
- refractory period

</div>


:: content :: 


<img src="/mea-nap-paper-spike-detection.png" class="mx-auto mt-30 w-[100%]"/>

<img src="/mea-nap-gui-advanced-spike-detection.png" class="mx-auto mt-5 w-[100%]"/>

TODO: include waveform 
TODO: include GUI parts



---
layout: side-title
color: orange
---

:: title :: 

# Step 2: Basic actvitiy analysis

:: content :: 


---
layout: side-title
color: orange
---

:: title :: 

# Step 3: Inferring the network

:: content :: 


---
layout: side-title
color: orange
---

:: title :: 

# Step 4: Network analysis

:: content :: 



---
layout: side-title
color: orange
---

:: title :: 

# Example application of MEA-NAP

:: content :: 




---
layout: section 
color: green 
---

# Part III : Future directions of MEA-NAP 



---
layout: side-title
color: green
---

:: title :: 

# Calcium activity pipeline (CAT-NAP)

- Compatible with suite2p
- Allow for integration of cell type information 

:: content :: 

<img src="/suite2p-logo.png" class="mx-auto mt-5 w-[40%]"/>

---
layout: side-title
color: green
---

:: title :: 

# Stimulation analysis (MEA-STIM)

:: content :: 



---

# Summary and Acknowledgments



