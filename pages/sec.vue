<template>
  <div>
    <div class="spacer"></div>
    <div class="wrapper">
      <div class="sec">
        <div class="run-way">
          <div class="run-way__patch">0</div>
          <div class="run-way__patch">1</div>
          <div class="run-way__patch">2</div>
          <div class="run-way__patch">3</div>
          <div class="run-way__patch">4</div>
        </div>
        <div class="box">
          <div>{{ secIndex }}</div>
        </div>
      </div>
    </div>
    <div class="spacer">ss</div>

    <div class="slide">
      <div class="slidedown"></div>
      <div class="slideFriend"></div>
    </div>

    <div class="spacer"></div>
    <div class="grid"></div>

    <div class="grid"></div>

    <div class="grid"></div>

    <div class="spacer"></div>
  </div>
</template>

<script lang="ts" setup>
import gsap from "gsap";
import { ScrollTrigger } from "gsap/ScrollTrigger";
import { onMounted, ref } from "vue";

const secIndex = ref(0);

//watch secIndex and update the run-way patch

watch(secIndex, (val) => {
  if (val !== -1) {
    gsap.fromTo(
      ".box > div",
      {
        scale: 0,
        duration: 0,
        opacity: 0.3,
      },
      {
        scale: 1,
        duration: 1.5,
        ease: "elastic.out(1, 0.4)",
        opacity: 1,
      }
    );
  } else {
  }
});

onMounted(() => {
  gsap.registerPlugin(ScrollTrigger);

  gsap.to(".slidedown", {
    duration: 1,
    scrollTrigger: {
      trigger: ".slidedown",
      start: "top top",
      end: "bottom bottom",
      onUpdate: (progress) => {
        console.log(progress.progress);
        gsap.to(".slidedown", {
          y: progress.progress * 400,
        });
      },
    },
  });

  const timeline = gsap.timeline();

  const grids = gsap.utils.toArray(".grid") as any;
  const gridtimeLine = gsap.timeline();

  grids.forEach((grid: any, i) => {
    gridtimeLine.to(grid, {
      duration: 1,
      scrollTrigger: {
        trigger: grid,
        scrub: true,
        start: "top bottom",
        end: "top +80%",
        toggleActions: "restart pause reverse pause",
        onEnter: () => {
          gsap.to(grid, {
            y: -50,
            ease: "ease-in-out",
            duration: 1,
          });
        },
        onLeaveBack: () => {
          gsap.to(grid, {
            y: 0,
            ease: "power3.inOut",
          });
        },
        onUpdate: (progress) => {
          gridtimeLine.to(grid, {
            opacity: progress.progress,
          });
        },
      },
    });
  });

  //   const texts = gsap.utils.toArray(".text") as any;

  //   texts.forEach((text, i) => {
  //     var tl = gsap.timeline({
  //       scrollTrigger: {
  //         trigger: ".sec",
  //         start: "top center",
  //         scrub: true,
  //         snap: 1,
  //         pin: true,
  //         toggleActions: "play none reverse none",
  //         invalidateOnRefresh: true,
  //       },
  //     });

  //     tl.to(text, { opacity: 1 });
  //   });

  const patches = gsap.utils.toArray(".run-way__patch") as any;

  timeline.from(".run-way", {
    duration: 100,
    scrollTrigger: {
      trigger: ".run-way",
      start: "top +=20px",
      end: "bottom bottom",
      pin: ".box",
      onToggle: (self) => {
        if (!self.isActive) {
          secIndex.value = -1;
          gsap.to(".box > div", {
            opacity: 0.2,
          });
        } else {
          gsap.to(".box > div", {
            opacity: 1,
          });
        }
      },

      toggleActions: "restart pause reverse pause",
      invalidateOnRefresh: true,
    },
  });

  patches
    .forEach((patch, index) => {
      timeline.to(patch, {
        duration: 1,
        scrollTrigger: {
          trigger: patch,
          start: "center center",
          end: "bottom center",
          toggleActions: "restart pause reverse pause",
          onToggle: (self) => {
            if (self.isActive) {
              secIndex.value = index;
              gsap.to(patch, {
                backgroundColor: "red",
                duration: 1,
              });
            } else {
              gsap.to(patch, {
                backgroundColor: "yellow",
                duration: 1,
              });
            }
          },
        },
      });
    })
    .delay(1);

  // gsap.to(".slidedown", {
  //   duration: 1,
  //   y: 400,
  //   scrollTrigger: {
  //     trigger: ".slidedown",
  //     scrub: 3,
  //     start: "top +=200",
  //     end: "bottom top",
  //     snap: 1,
  //     toggleActions: "restart pause reverse pause",
  //   },
  // });
});
</script>

<style lang="scss" scoped>
.spacer {
  width: 100%;
  min-height: 100vh;
  box-sizing: border-box;
}

.wrapper {
  width: 100vw;
  height: auto;
  border: 1px solid red;
}

.sec {
  width: 100vw;
  height: auto;
  display: flex;

  .run-way {
    width: 35%;
    height: auto;
    // padding: 200px 0;
    background-color: lightgray;
    padding-bottom: 100px;

    &__patch {
      width: 100%;
      height: 200px;
      border: 1px solid black;
      background-color: yellow;
      margin-top: 200px;

      &:first-child {
        margin-top: 0px;
      }
    }

    .text {
      font-weight: 500;
      font-size: 30px;
      display: block;
      margin: 100px auto;
    }

    .text:first-child {
      margin-top: 80%;
      color: yellow;
      margin: 100vh auto;
    }

    .text:last-child {
      margin-bottom: 80%;
      color: yellow;
    }
  }

  .box {
    flex: 1;
    // background-color: green;
    height: 100vh;
    display: flex;
    justify-content: center;
    align-items: center;

    div {
      width: 300px;
      height: 300px;
      border-radius: 20px;
      background-color: rgb(150, 74, 150);
      display: flex;
      justify-content: center;
      align-items: center;
      margin: auto;
    }
  }
}

.slide {
  display: flex;
  .slidedown {
    width: 50%;
    height: 400px;
    background-color: red;
  }

  .slideFriend {
    flex: 1;
    height: 400px;
    margin-top: 200px;
    background-color: blue;
  }
}

.grid {
  width: 90%;
  height: 400px;
  margin: 50px auto;
  background-color: orange;
  box-shadow: 0px 0px 5px rgba(0, 0, 0, 0.5);
  border-radius: 50px;
  opacity: 0;
}
</style>
