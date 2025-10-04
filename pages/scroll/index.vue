<script setup lang="ts">
import { onMounted } from "vue";
// import { TweenMax, TimelineMax } from "gsap";
// import { ScrollMagicPluginGsap } from "scrollmagic-plugins";

import gsap from "gsap";
import { ScrollTrigger } from "gsap/ScrollTrigger";
// var controller = null;

// ScrollMagicPluginGsap(ScrollMagic, TweenMax, TimelineMax);

onMounted(() => {
  window.global ||= window;

  gsap.registerPlugin(ScrollTrigger);

  //   controller = new ScrollMagic.Controller();
  //   new ScrollMagic.Scene({
  //     triggerElement: ".container2",
  //     duration: 3000,
  //     triggerHook: 0,
  //   })
  //     .setPin(".container2")
  //     .setTween(".container2", 0.5, { opacity: 0 })
  //     .addTo(controller);

  gsap.to(".a", {
    x: "90%",
    rotation: 360,
    duration: 3,
    scrollTrigger: {
      trigger: ".a",
      markers: true,
      pin: true,
      toggleActions: "restart pause reverse pause",
      start: "top center",
    },
  });
});
</script>

<template>
  <div class="page">
    <div class="container1"></div>
    <div class="container2"><div class="a">A</div></div>
    <div class="container3"></div>
  </div>
</template>

<style lang="scss">
body {
  margin: 0;
  padding: 0;
}

.a {
  width: 100px;
  height: 100px;
  background-color: yellow;
  display: flex;
  justify-content: center;
  color: #000;
  align-items: center;
}

.pagex {
  width: 100%;
  min-height: 100%;
  background-color: #ededed;

  .container1 {
    width: 100%;
    height: 100vh;
    background-color: red;
    padding: 20px;
  }

  .container2 {
    width: 100%;
    height: 100vh;
    background-color: green;
  }

  .container3 {
    width: 100%;
    height: 100vh;
    background-color: blue;
  }
}
</style>
