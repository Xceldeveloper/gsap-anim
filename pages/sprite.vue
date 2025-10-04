<template>
  <div class="xxx">
    <header class="header section">
      <div class="center">&darr;</div>
    </header>

    <section class="scene section" id="sticky">
      <img src="/static/pos-sequence/a0000.png" id="img" alt="" />
    </section>

    <section class="section">
      <div class="center">End</div>
    </section>
  </div>
</template>

<script lang="ts" setup>
import gsap from "gsap";
import { ScrollTrigger } from "gsap/ScrollTrigger";
import { onMounted } from "vue";

onMounted(() => {
  gsap.registerPlugin(ScrollTrigger);

  const images = [];

  // get all images from the DOM

  // use padstart to add 0 to the beginning of the string
  for (var i = 0; i < 51; i++) {
    images.push(
      "/static/pos-sequence/a" + i.toString().padStart(4, "0") + ".png"
    );
  }

  console.log(JSON.stringify(images, null, 2));

  var frame_count = 50,
    offset_value = 50;

  gsap.to(".viewer", {
    // backgroundPosition: -offset_value * frame_count * 2 + "px 50%",
    // backgroundImage: "url(" + images[-offset_value * frame_count * 2] + ")",
    //  ease: "steps(" + frame_count + ")", // use a stepped ease for the sprite sheet
    ease: "power2",
    duration: 10,
    scrollTrigger: {
      trigger: ".scene",
      start: "top top",
      end: "+=" + frame_count * offset_value,
      pin: true,
      scrub: 1,
      onUpdate: function (progress) {
        document.querySelector("img").src =
          images[(progress.progress * frame_count).toFixed(0)];
      },
    },
  });
});
</script>

<style lang="scss" scoped>
.xxx {
  .header {
    color: white;
    font-size: 50px;
  }

  .section {
    height: 50%;
    background: #293744;
    color: #899eb5;
  }

  .scene {
    height: 100%;
    width: 100%;
    background: #eaeaea;

    img {
      height: 100%;
      border: 1px solid red;
      width: 100%;
      object-fit: contain;
    }
  }

  .center {
    display: flex;
    justify-content: center;
    align-items: center;
    height: 100%;
  }

  .viewer {
    height: 100%;
    margin-left: auto;
    margin-right: auto;
    max-width: 200px;
    width: 100%;
    // background-image: url(https://s3-us-west-2.amazonaws.com/s.cdpn.io/210284/doodle-sprite.png);
    background-repeat: no-repeat;
    background-position: 0 50%;
  }
}
</style>
