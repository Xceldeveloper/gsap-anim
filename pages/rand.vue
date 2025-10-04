<template>
  <div class="page">
    <div class="spacer"></div>
    <div class="block">
      <div class="imgc">
        <img id="img" src="/static/ariana-cat.jpg" alt="" />
        <div class="caption">Ariana Grande</div>
      </div>
    </div>

    <div class="spacer"></div>
  </div>
</template>

<script lang="ts" setup>
import gsap from "gsap";
import { ScrollTrigger } from "gsap/ScrollTrigger";
import { onMounted } from "vue";

onMounted(() => {
  gsap.registerPlugin(ScrollTrigger);
});
</script>

<style lang="scss">
.page {
  width: 100%;
  min-height: 500vh;
  //  background-color: rgb(9, 9, 9);
}
</style>
