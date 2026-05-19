<template>
  <div class="c__demo">
    <madoka-view-slice v-for="(item, i) in s.list" :key="i" :src="item.src" :z-index="i" :stack-x="STACK_CENTER_X + s.offsets[i]" />
  </div>
</template>

<script setup lang="ts">
import MadokaViewSlice from "@/components/MadokaViewSlice.vue";
import kami1 from "@/assets/images/picture-album/kami_1.webp";
import kami5 from "@/assets/images/picture-album/kami_5.webp";
import bg1 from "@/assets/images/picture-album/bg1.jpg";
import bg2 from "@/assets/images/picture-album/bg2.jpg";
import bg3 from "@/assets/images/picture-album/bg3.jpg";

// 对称均匀分布：中心点向两侧等间距排列，距屏幕边缘保留 EDGE_MARGIN
/** 堆叠中心 X */
const STACK_CENTER_X = 180;
/** 距屏幕边缘最小间距 */
const EDGE_MARGIN = 40;

const computeOffsets = (total: number): number[] => {
  const halfCount = Math.floor(total / 2);
  const maxOffset = Math.min(STACK_CENTER_X - EDGE_MARGIN, window.innerWidth - EDGE_MARGIN - STACK_CENTER_X);
  const step = halfCount > 0 ? maxOffset / halfCount : 0;
  const offsets: number[] = [];
  if (total % 2 === 1) offsets.push(0);
  for (let i = 1; i <= halfCount; i++) {
    if (total % 2 === 1) {
      offsets.push(-i * step, i * step);
    } else {
      offsets.push(-(i - 0.5) * step, (i - 0.5) * step);
    }
  }
  return offsets;
};

const s = reactive({
  list: [{ src: kami1 }, { src: kami5 }, { src: bg1 }, { src: bg2 }, { src: bg3 }],
  offsets: computeOffsets(5),
});
</script>

<style scoped lang="less">
.c__demo {
  position: relative;
  width: 100vw;
  height: 100vh;
  overflow: hidden;
  background: linear-gradient(to bottom, #fff5f5, #ffd6e0);
}
</style>
