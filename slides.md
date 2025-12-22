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

Timothy Sit (Research Fellow, Sainsbury Wellcome Centre, UK) @ HK 2025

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

<div v-click="2">

If we understand every part of this network and how are they connected, do we understand the nervous system?

</div>

:: content ::

<div v-click="1">

<img src="/nervous-system-diagram.png" class="mx-auto mt-0 w-[80%]" />

</div>

---
layout: side-title
color: sky-light
---

:: title :: 

# A network of 302 neurons 

C(aenorhabditis) elegans

<div v-click="2">

 - By applying control theory principles to the network, predicted that 12 classes of neurons are necessary to drive movement

</div>

<div v-click="3">

 - This led to the discovery of a new neuron type responsible for movement

</div>


:: content ::

<div class="relative h-full flex items-center justify-center">

  <!-- Image 1 -->
  <img
    src="/c-elegans.jpg"
    class="mx-auto mt-10 w-[100%] absolute inset-0"
    v-click="1"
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
      class="mx-auto mt-10 w-[100%]" v-click="2"
    />

  <div class="text-sm text-center mt-4" v-click="2">
    Yan & Vertes et al., 2017, <i>Nature</i>
  </div>
</div>

<!-- Image 3 + citation -->
  <div
    class="absolute inset-0 flex flex-col items-center"
    v-click="3"
  >
    <img
      src="/yah-nature-figure-1.png"
      class="mx-auto mt-10 w-[100%]"
    />

  <div class="text-sm text-center mt-4" v-click="3">
    Yan & Vertes et al., 2017, <i>Nature</i>
  </div>
</div>

</div>


---
layout: side-title
color: sky-light
---

:: title ::

# The brain from a network scientist's perspective

<!-- ========================= -->
<!-- TITLE-SIDE TEXT (absolute) -->
<!-- ========================= -->
<div class="relative mt-6 h-[320px]">

<!-- PHASE 1: nodes & edges -->
<div
  class="absolute inset-0"
  v-click="2"
  v-click-hide="4"
>

1. Nodes as neurons  
2. Edges as connections  

</div>

<!-- PHASE 2: node-level metrics -->
<div
  class="absolute inset-0"
  v-click="4"
  v-click-hide="6"
>

<div v-click="4">

**Node-level metrics**

- **Node degree** – how many edges are connected to this node?
- **Betweenness centrality** – how often does a node lie on the shortest path between two nodes?

</div>

</div>

<!-- PHASE 3: network-level metrics -->
<div
  class="absolute inset-0"
  v-click="6"
>

**Network-level metrics**

- **Network density** – how strongly connected is the network overall?
- **Number of modules** – how many tightly interconnected nodes are there?

</div>

</div>

:: content ::


<!-- Give the content column a real height and a positioning context -->
<div class="relative w-full h-full min-h-[520px]">

  <!-- PHASE 1: SVG (clicks 1–3) -->
  <div
    class="absolute inset-0 flex items-center justify-center"
    v-click="1"
    v-click-hide="4"
  >
    <div class="w-[80%] max-w-[900px] h-[420px] flex items-center justify-center">
      <svg viewBox="0 0 800 400" class="w-full h-full">
        <circle cx="200" cy="200" r="42" class="fill-white stroke-blue" stroke-width="4" />
        <circle cx="600" cy="200" r="42" class="fill-white stroke-blue" stroke-width="4" />

  <text x="200" y="215" text-anchor="middle" class="fill-blue" font-size="13">A</text>
  <text x="600" y="215" text-anchor="middle" class="fill-blue" font-size="13">B</text>

  <line
    x1="242" y1="200" x2="558" y2="200"
    class="stroke-blue transition-all duration-500"
    stroke-linecap="round"
    stroke-width="6"
    v-click="2"
    v-click-hide="3"
  />

  <line
    x1="242" y1="200" x2="558" y2="200"
    class="stroke-blue transition-all duration-500"
    stroke-linecap="round"
    stroke-width="18"
    v-click="3"
  />

  <g v-click="2" v-click-hide="3">
    <rect x="360" y="135" width="90" height="40" rx="10" class="fill-white/90" />
    <text x="405" y="163" text-anchor="middle" class="fill-blue" font-size="13">edge</text>
  </g>

  <g v-click="3">
    <rect x="320" y="255" width="170" height="44" rx="12" class="fill-white/90" />
    <text x="405" y="285" text-anchor="middle" class="fill-blue" font-size="13">edge weight</text>
  </g>
</svg>
</div>
  </div>

  <!-- PHASE 2: Node-level images (clicks 4–5) -->
  <div
    class="absolute inset-0 flex items-center justify-center"
    v-click="4"
    v-click-hide="6"
  >
    <div class="flex items-center justify-center gap-8 w-full px-6" v-click="4">
      <img src="/ND.png" class="w-[48%] max-h-[480px] object-contain" />
      <img src="/BC.png" class="w-[48%] max-h-[480px] object-contain" />
    </div>
  </div>

  <!-- PHASE 3: Network-level images (click 6+) -->
  <div
    class="absolute inset-0 flex items-center justify-center"
    v-click="6"
  >
    <div class="flex items-center justify-center gap-8 w-full px-6" v-click="6">
      <img src="/Dens.png" class="w-[48%] max-h-[480px] object-contain" />
      <img src="/nMod.png" class="w-[48%] max-h-[480px] object-contain" />
    </div>
  </div>

</div>




---
layout: side-title
color: sky-light
---

:: title ::

# Studying brains beyond worms 

<div v-click="1">

- Microelectrode array (MEA) : allow study of neuronal cell cultures, including human disease models

</div>

<div v-click="2">

- Organoids: allow for studying neuronal activity potentially more similar to the brain, organoids can be made from human-derived stem cells

</div>

:: content ::

<div class="relative w-full h-full min-h-[520px]">

  <!-- Slide 1 -->
  <div class="absolute inset-0 flex flex-col items-center justify-center"
       v-click="1" v-click-hide="2">
    <img src="/mea-schroeter.png" class="w-[80%] max-h-[480px] object-contain" />
    <div class="mt-3 text-sm opacity-80" v-click="1">
      Schroeter et al. 2015 <i>Journal of Neuroscience</i>
    </div>
  </div>

  <!-- Slide 2 -->
  <div class="absolute inset-0 flex flex-col items-center justify-center"
       v-click="2" v-click-hide="3">
    <img src="/alico.png" class="w-[80%] max-h-[480px] object-contain" v-click="2"/>
    <div class="mt-3 text-sm opacity-80" v-click="2">
      Giandomenico, Mierau, … Sit et al. 2019 <i>Nature Neuroscience</i>
    </div>
  </div>

  <!-- Slide 3 -->
  <div class="absolute inset-0 flex flex-col items-center justify-center"
       v-click="3">
    <img src="/alico-paper-network.png" class="w-[100%] max-h-[480px] object-contain" />
    <div class="mt-3 text-sm opacity-80">
      Giandomenico, Mierau, … Sit et al. 2019 <i>Nature Neuroscience</i>
    </div>
  </div>

</div>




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

<div class="relative mx-auto mt--5 w-full h-[60vh] overflow-hidden" v-click="1">
  <img
    src="/mea-nap-overview-v2.png"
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

<v-clicks>

1. Specify input data location 
2. Specify spreadsheet containing list of files
3. Set parameters 
4. Click run!

</v-clicks>

:: content :: 

<div v-click="1">

<img src="/mea-nap-gui-mac.png" class="mx-auto mt-10 w-[100%]"/>

</div>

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
" v-click="1">

- Threshold-based methods
- Template-based methods


</div>

<div v-click="2">

Further post-hoc processing

</div>

<div class="
  !text-left
  [&_ul]:!text-left
  [&_li]:!text-left
  [&_ul]:pl-15
  [&_ul>li]:ml-0
  [&_ul>li]:pl-0
" v-click="2">


- artifact removal
- waveform alignment
- refractory period

</div>


:: content :: 


<div class="relative w-full h-full min-h-[520px]">

  <!-- Slide 1 -->
  <div class="absolute inset-0 flex flex-col items-center justify-center"
       v-click="1" v-click-hide="2">

  <img src="/mea-nap-paper-spike-detection.png" class="mx-auto mt-0 w-[100%]"/>

  Wavelet method from Nedadic and Burdick 2005 <i>. IEEE Transactions on Biomedical Engineering </i>

  </div>

  <!-- Slide 2 -->
  <div class="absolute inset-0 flex flex-col items-center justify-center"
       v-click="2" v-click-hide="3">

  <img src="/Waveforms.png" class="mx-auto mt-0 w-[70%]" v-click="2"/>

  </div>

  <!-- Slide 3 -->
  <div class="absolute inset-0 flex flex-col items-center justify-center"
       v-click="3">

  <img src="/mea-nap-gui-advanced-spike-detection-mac.png" class="mx-auto mt-0 w-[100%]"/>

  </div>

</div>





---
layout: side-title
color: orange
---

:: title :: 

# Step 2: Basic actvitiy analysis

:: content :: 

<div class="relative w-full h-[60vh] mx-auto mt-20">

  <!-- 33% -->
  <div
    class="absolute inset-x-0 top-0 overflow-hidden"
    style="height: 17%;"
    v-click="1"
  >
    <img
      src="/meanap-paper-neuronal-activity.png"
      class="w-full h-auto"
    />
  </div>

  <!-- 100% -->
  <div
    class="absolute inset-x-0 top-0 overflow-hidden"
    style="height: 100%;"
    v-click="2"
  >
    <img
      src="/meanap-paper-neuronal-activity.png"
      class="w-full h-auto"
    />
  </div>

</div>


---
layout: side-title
color: orange
---

:: title :: 

# Step 3: Inferring the network

<div v-click="1">

- A basic approach will be to take the Pearson's correlation 

</div>

<div v-click="2">

- Here instead we applied a more robust approach called the Spike-time tiling coefficient
(Cutts and Eglen 2014, Journal of Neuroscience)

</div>

<div v-click="4">

- We further test the calculated correlations against a null distribution to make sure the connections are not purely due to chance

</div> 

:: content :: 


<div class="h-full flex items-center justify-center">

  <div v-click="3">

  <img src="/sttc-illustration.png" class="mx-auto mt-0 w-[80%]"/>

  </div>

  <div v-click="4">

  <img src="/sttc-cartoon.png" class="mx-auto mt-0 w-[100%]"/>

  </div>

</div>

<div v-click="5">

<img src="/meanap-raster-to-network.png" class="mx-auto mt-0 w-[100%]"/>

</div>

---
layout: side-title
color: orange
---

:: title :: 

# Step 4: Network analysis

<div v-click="1">

- Node level metrics : mean edge weight, node degree ..

</div>

<div v-click="2">

- Network level metrics: density, modules, participation coefficient

</div>

<div v-click="5">

- Dimensionality metrics: effective rank, non-negative matrix factorisation

</div>

:: content :: 


<div class="relative w-full h-[60vh] mx-auto mt-20">

  <!-- 33% -->
  <div
    class="absolute inset-x-0 top-0 overflow-hidden"
    style="height: 19%;"
    v-click="3" v-click-hide="5"
  >
    <img
      src="/meanap-paper-network-analysis.png"
      class="w-full h-auto"
    />
  </div>

  <!-- 100% -->
  <div
    class="absolute inset-x-0 top-0 overflow-hidden"
    style="height: 100%;"
    v-click="4" v-click-hide="5"
  >
    <img
      src="/meanap-paper-network-analysis.png"
      class="w-full h-auto"
    />
  </div>

  <div
    class="absolute inset-x-0 top-0 overflow-hidden"
    style="height: 100%;"
    v-click="5"
  >

  <img
    src="/mea-nap-network-features-table.png"
    class="w-full h-auto"
  />

  </div>

</div>






---
layout: side-title
color: orange
titlewidth: is-3
---

:: title :: 

# Stage 5: Statistical comparisons


<v-clicks>

 - t-tests, ANOVA
 - Linear mixed effects models 
 - Regression and classification

</v-clicks>

:: content :: 

<div class="relative w-full h-[60vh] mx-auto mt-20">


  <div
    class="absolute inset-x-0 top-0 overflow-hidden"
    style="height: 100%;"
    v-click="1" v-click-hide="2"
  >
  <img src="/sig-table-bw.png" class="mx-auto mt-10 ml-[-20] w-[120%] max-w-none"/>

</div>

<div
    class="absolute inset-x-0 top-0 overflow-hidden"
    style="height: 100%;"
    v-click="2"
  >
  <img src="/alex-and-tim-paper.png" class="mx-auto mt-0 w-[80%] max-w-none"/>

  Dunn, Sit et al 2025 <i>biorXiv </i> Mecp2 deficiency impairs microscale cortical network topology and dynamics in a Rett syndrome mouse model 

</div>

</div>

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


<v-clicks>

- Compatible with suite2p <img src="/suite2p-logo.png" class="mx-auto mt-5 w-[10%]"/>

- Allow for integration of cell type information 

</v-clicks>

:: content :: 

<div v-click="1">

<img src="/neuronsfiring_560.gif" class="mx-auto mt-0 w-[60%]"/>

</div>

<div v-click="3">

<img src="/meanap-celltype-local-efficiency.png" class="mx-auto mt-0 w-[80%]"/>

</div>



---
layout: side-title
color: green
---

:: title :: 

# Stimulation analysis (MEA-STIM)

- Automatic detection of electrical stimulation
- Analysis of activity and network changes pre/post stimulation

:: content :: 


<div class="relative w-full h-full min-h-[520px]">

  <!-- Slide 1 -->
  <div class="absolute inset-0 flex flex-col items-center justify-center"
       v-click="1" v-click-hide="2">

  <img src="/meastim-single-channel-raster.png" class="mx-auto mt-0 w-[80%]"/>

  </div>

  <!-- Slide 2 -->
  <div class="absolute inset-0 flex flex-col items-center justify-center"
       v-click="2" >

  <img src="/meastim-spike-latency.png" class="mx-auto mt-0 w-[80%]"/>

  </div>

</div>




---
layout: side-title
color: yellow
---
:: title:: 

# Summary and Acknowledgments

<v-clicks>

- Network analysis is a powerful tool for understanding the function of the nervous system
- MEA-NAP provides a streamlined toolbox for extracting activity, inferring network connectivity, and performing network analysis 
- We are planning to expand our toolbox beyond microelectrode array data

</v-clicks> 

:: content :: 

<div class="relative w-full h-full min-h-[520px]">

  <!-- Slide 1 -->
  <div class="absolute inset-0 flex flex-col items-center justify-center"
       v-click="4" v-click-hide="5">

  <img src="/meanap-paper-coauthors.png" class="mx-auto mt-0 w-[100%]"/>

  </div>

  <!-- Slide 2 -->
  <div class="absolute inset-0 flex flex-col items-center justify-center"
       v-click="5">

  <img src="/sandlab-members.png" class="mx-auto mt-0 w-[80%]"/>

  </div>




</div>


