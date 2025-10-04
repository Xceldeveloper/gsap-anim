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

  //create a gsap timeline

  // const tl = gsap.timeline();

  // tl.to("#img", {
  //   scale: 1,
  //   ease: "none",
  //   filter: "blur(0px)",

  //   opacity: 1,
  //   duration: 1,
  //   scrollTrigger: {
  //     trigger: ".block",
  //     pin: true,
  //     start: "top top",
  //     scrub: 3,
  //     snap: 1,
  //     toggleActions: "restart pause reverse pause",
  //   },
  // }) // hide caption after this animation
  //   .to(".caption", {
  //     opacity: 0,
  //     duration: 1,
  //     scrollTrigger: {
  //       trigger: ".block",
  //       pin: true,
  //       start: "top top",
  //       scrub: 3,
  //       snap: 1,
  //       toggleActions: "restart pause reverse pause",
  //     },
  //   });

  // const blocks = gsap.utils.toArray(".block") as any;

  // blocks.forEach((block: any, i) => {
  //   let imagetimeLine = gsap.timeline();
  //   const imgc = block.querySelector(".imgc") as any;
  //   const img = imgc.querySelector("img") as any;

  // imagetimeLine.to(imgc, {
  //   scale: 1,
  //   duration: 1,
  //   scrollTrigger: {
  //     trigger: block,
  //     pin: true,
  //     start: "top top",
  //     end: "+=3000",
  //     toggleActions: "restart pause reverse pause",
  //     markers: true,
  //     onToggle: (self) => {
  //       console.log(self.isActive);

  //       if (self.isActive && self.progress) {
  //         console.log(self.progress);
  //         gsap.to(img, {
  //           filter: "blur(0px)",
  //           width: "60vw",
  //           height: "auto",
  //           duration: 1,
  //         });
  //       } else {
  //         gsap.to(img, {
  //           filter: "blur(10px)",
  //           duration: 1,
  //           height: "100%",
  //           width: "100%",
  //         });
  //       }
  //     },
  //   },
  // });

  //  imagetimeLine.to(block,{
  //   scale: 1,
  //   ease: "none",
  //   filter: "blur(0px)",
  //   scrollTrigger: {
  //     trigger: ".block",
  //     pin: true,
  //     start: "top top",
  //     scrub: 3,
  //     snap: 1,
  //     toggleActions: "restart pause reverse pause",
  //   },
  //  })
  // });
});
</script>

<style lang="scss">
.page {
  width: 100%;
  min-height: 500vh;
  //  background-color: rgb(9, 9, 9);

  img {
    max-width: 100%;
    height: auto;
  }

  .spacer {
    width: 100%;
    height: 100vh;
  }

  .block {
    width: 100vw;
    height: 100vh;
    margin: auto;
    display: flex;
    justify-content: center;
    align-items: center;

    .imgc {
      width: auto;
      height: auto;
      position: relative;
      border-radius: 10px;
      transform: scale(2);

      img {
        height: 100%;
        width: 100%;
        object-fit: cover;
        border-radius: inherit;
        // filter: blur(100px);
        // opacity: 0;
      }

      .caption {
        color: #fff;
        font-weight: bold;
        border-radius: inherit;
        height: 100%;
        position: absolute;
        top: 0;
        bottom: 0;
        width: 100%;
        background-color: rgba(0, 0, 0, 0.5);
        position: absolute;
        display: flex;
        justify-content: center;
        align-items: center;
        top: 0;
        opacity: 1;
        font-size: 50px;
        bottom: 0;
        opacity: 0;
        cursor: pointer;
        // ease in out

        transition: all 0.7s ease-in-out;

        &:hover {
          //  opacity: 1;
        }
      }
    }
  }
}
</style>
