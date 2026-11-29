<script setup>
import { ref } from 'vue'

const isMenuOpen = ref(false)
const closeMenu = () => {
  isMenuOpen.value = false
}
</script>

<template>
  <div class="page-noise"></div>
  <header class="nav" :class="{ open: isMenuOpen }">
    <a class="brand" href="#top" aria-label="拾光餐桌首页" @click="closeMenu"><span>拾光</span><i>TABLE</i></a>
    <button class="menu-toggle" aria-label="打开菜单" :aria-expanded="isMenuOpen" @click="isMenuOpen = !isMenuOpen"><span></span><span></span></button>
    <nav class="nav-links" aria-label="主导航">
      <a href="#story" @click="closeMenu">关于我们</a><a href="#menu" @click="closeMenu">当季菜单</a><a href="#space" @click="closeMenu">餐厅空间</a><a href="#visit" @click="closeMenu">到店信息</a>
    </nav>
    <a class="booking-link" href="#visit" @click="closeMenu">立即订座 <span>↗</span></a>
  </header>

  <main id="top">
    <section class="hero">
      <div class="hero-copy"><p class="eyebrow">SEASONAL CHINESE KITCHEN · 2024</p><h1>让每一餐，<em>恰好发生。</em></h1><p class="intro">从菜园到餐桌，我们用熟悉的食材，做一顿有时节、有温度的中国菜。</p><a class="button button-dark" href="#menu">探索当季菜单 <span>↓</span></a></div>
      <div class="hero-art" role="img" aria-label="餐桌上的当季菜肴"><div class="sun"></div><div class="plate"><div class="plate-inner"></div></div><span class="leaf leaf-one"></span><span class="leaf leaf-two"></span><span class="leaf leaf-three"></span><p>11<br><small>NOV</small></p></div>
      <aside class="hero-note"><span>01</span><p>以食物<br>安放日常</p><i>SCROLL TO EXPLORE</i></aside>
    </section>
    <section id="story" class="manifesto"><p class="eyebrow">OUR PHILOSOPHY</p><div class="manifesto-content"><h2>食物不必复杂，<br>只需要足够<em>诚实。</em></h2><p>清晨送到厨房的蔬菜，还带着露水；灶上慢煨的汤，留给时间完成。我们相信一餐饭的好，在于它让人重新感受季节，也感受彼此。</p></div><div class="manifesto-stamp">慢慢吃<br><span>EST. 2018</span></div></section>
    <section id="menu" class="signature"><div class="section-title"><p class="eyebrow">THIS SEASON'S TABLE</p><h2>时令上桌</h2><a href="#visit">查看完整菜单 <span>→</span></a></div><div class="dish-grid"><article class="dish dish-large"><div class="food-image food-a"><span>01</span></div><div class="dish-info"><h3>菌香笋衣卷</h3><p>山菌 / 春笋 / 豆乳</p><b>68</b></div></article><article class="dish"><div class="food-image food-b"><span>02</span></div><div class="dish-info"><h3>脆皮黄鱼</h3><p>黄鱼 / 油泼青花椒</p><b>128</b></div></article><article class="dish"><div class="food-image food-c"><span>03</span></div><div class="dish-info"><h3>桂花酒酿冰</h3><p>桂花 / 糯米 / 甜酒酿</p><b>38</b></div></article></div></section>
    <section id="space" class="space"><div class="space-image"><div class="window"></div><div class="table"></div><div class="vase"></div></div><div class="space-copy"><p class="eyebrow">A PLACE TO LINGER</p><h2>把时间留给<br><em>一张餐桌。</em></h2><p>窗外是城市的流动，窗内有一盏灯、一壶茶和不赶时间的晚餐。无论独自小坐，还是与朋友相聚，这里都为你留出恰好的位置。</p><a class="text-link" href="#visit">看看我们的空间 <span>→</span></a></div></section>
    <section id="visit" class="visit"><div><p class="eyebrow">COME DINE WITH US</p><h2>今晚，<em>一起吃饭吧。</em></h2></div><div class="visit-details"><p>中国·上海市静安区<br>愚园路 88 号，1F</p><p>周一至周日<br>11:30 — 14:00 · 17:30 — 22:00</p><a class="button button-light" href="tel:021-58888888">预约餐桌 <span>↗</span></a></div></section>
  </main>
  <footer><a class="brand" href="#top"><span>拾光</span><i>TABLE</i></a><p>© 2024 SHIGUANG TABLE</p><div><a href="#">小红书</a><a href="#">微信</a><a href="#">Instagram</a></div></footer>
</template>
