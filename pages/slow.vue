<template>
  <div class="slow">
    <div class="wrapper">
      <div class="boxes">
        <div class="box">1ssssss</div>
        <div class="box">2</div>
        <div class="box">3</div>
        <div class="box">4</div>
        <div class="box">5</div>
        <div class="box">6</div>
        <div class="box">7</div>
        <div class="box">8</div>
        <div class="box">9</div>
        <div class="box">10</div>
      </div>
    </div>

    <div class="dashboard" id="mainContainer">
      <button class="m-3 py-2 px-2 bg-gray-200" id="pauser">Pause/Play</button>
      <button class="m-3 py-2 px-2 bg-gray-200" id="reset">Reset</button>
    </div>
  </div>
</template>

<script lang="ts" setup>
import gsap from "gsap";
import { ScrollTrigger } from "gsap/ScrollTrigger";
import { onMounted, ref } from "vue";

onMounted(() => {
  gsap.registerPlugin(ScrollTrigger);

  //Setup Variables
  const setHeight = 100; //height of the boxes
  const numBoxes = document.querySelectorAll(".box").length; //quantity of boxes

  //initially colorize each box and position in a row
  gsap.set(".box", {
    y: (i) => i * setHeight,
  });

  // Gsap Time //
  const totalHeight = numBoxes * setHeight;
  const wrapOffsetTop = setHeight / -2;
  const wrapOffsetBottom = totalHeight + wrapOffsetTop;
  var wrap = gsap.utils.wrap(wrapOffsetTop, wrapOffsetBottom);
  const yheight = "+=" + totalHeight * -1;
  // console.log("Num Boxes: " + numBoxes +". Total Box Height: " +totalHeight);

  const tl = gsap.timeline();

  tl.to(".box", {
    duration: 5,
    ease: "none",
    y: yheight, //move each box the total height of all boxes to upwards
    modifiers: {
      y: gsap.utils.unitize(wrap), //force y value to wrap when it reaches -100
    },
    repeat: -1,
  });

  //Helpers
  const pauser = document.getElementById("pauser");
  pauser.onclick = function () {
    tl.paused(!tl.paused());
  };

  const reset = document.getElementById("reset");
  reset.onclick = function () {
    tl.restart();
    tl.paused(true);
  };
});
</script>

<style lang="scss" scoped>
.slow {
  background-color: red;
  .wrapper {
    height: 80%;
    max-height: 470px;
    min-height: 141px;
    width: 200px;
    overflow: hidden;
    border: 1px solid yellow;
  }
  .wrapper::after {
    height: 78%;
    max-height: 468px;
    min-height: 280px;
    content: "";
    position: absolute;
  }
  .boxes {
    top: -50px;
    position: relative;
    border: 1px solid blue;
  }
  .box {
    height: 100px;
    width: 200px;
    font-size: 25px;
    line-height: 94px;
    text-align: center;
    border: 1px solid #000;
    background-color: brown;
  }
}
</style>
