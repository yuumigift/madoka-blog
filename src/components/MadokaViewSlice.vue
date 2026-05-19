<template>
  <div
    v-madoka-move="{ enabled: () => true, onMove: Slice.onMove }"
    class="slice-window"
    :class="{
      'is-expanded': Slice.expanded,
      'is-hovered': Slice.hovered && !Slice.expanded,
      'is-animating': Slice.animating,
    }"
    :style="{
      left: `${Slice.x}px`,
      top: `${Slice.y}px`,
      width: `${Slice.width}px`,
      height: `${Slice.height}px`,
      zIndex: Slice.expanded ? Z_EXPANDED : Slice.hovered ? Z_HOVERED : props.zIndex,
      transform: `rotate(${Slice.rotation}deg)`,
    }"
    @mousedown="Slice.onMouseDown"
    @mouseenter="Slice.onMouseEnter"
    @mouseleave="Slice.onMouseLeave"
    @click="Slice.onClick"
  >
    <div
      class="slice-window__viewport"
      :style="{
        width: `${VIEWPORT_W * (1 - viewportAnim.progress) + Slice.width * viewportAnim.progress}px`,
        height: `${VIEWPORT_H * (1 - viewportAnim.progress) + Slice.height * viewportAnim.progress}px`,
        transform: `rotate(${-Slice.rotation * (1 - viewportAnim.progress)}deg) translate(${-Slice.x * (1 - viewportAnim.progress)}px, ${-Slice.y * (1 - viewportAnim.progress)}px)`,
      }"
    >
      <div
        class="slice-window__background"
        :style="{
          backgroundImage: `url(${props.src})`,
        }"
      />
    </div>
  </div>
</template>

<script setup lang="ts">
import gsap from "gsap";

const props = defineProps<{
  src: string;
  zIndex?: number;
  stackX?: number;
}>();

// ============================================================
// 常量
// ============================================================

// --- 堆叠布局 ---
/** 堆叠中心 X（未旋转时卡片底边中点的 X 坐标） */
const STACK_CENTER_X = 180;
/** 堆叠中心 Y（屏幕垂直居中） */
const STACK_CENTER_Y = typeof window !== "undefined" ? window.innerHeight / 2 : 400;

// --- 卡片尺寸 ---
/** 堆叠态宽度 */
const STACK_CARD_W = 300;
/** 堆叠态高度 */
const STACK_CARD_H = 300;
/** 展开态宽度 */
const EXPAND_CARD_W = 800;
/** 展开态高度 */
const EXPAND_CARD_H = 600;

// --- 展开位置 ---
/** 展开态 X（屏幕右侧留 50px 间距） */
const EXPAND_X = window.innerWidth - EXPAND_CARD_W - 50;
/** 展开态 Y */
const EXPAND_Y = 100;

// --- 旋转 ---
/** 旋转偏移范围：在此 X 偏移内旋转从 0 线性过渡到 MAX_ROTATION_DEG */
const ROTATION_RANGE = 100;
/** 最大旋转角度（在 ROTATION_RANGE 偏移处达到） */
const MAX_ROTATION_DEG = 10;

// --- 锚点（transform-origin: 0 0 时卡片底边中点的目标屏幕位置） ---
/** 锚点 X */
const ANCHOR_X = STACK_CENTER_X + STACK_CARD_W / 2;
/** 锚点 Y */
const ANCHOR_Y = STACK_CENTER_Y + STACK_CARD_H;

// --- z-index ---
const Z_EXPANDED = 10;
const Z_HOVERED = 5;

// --- 视口 ---
/** 视口宽度（屏幕宽） */
const VIEWPORT_W = window.innerWidth;
/** 视口高度（屏幕高） */
const VIEWPORT_H = window.innerHeight;

// 背景铺满动画进度：0=切片视窗，1=铺满卡片
const viewportAnim = reactive({ progress: 0 });

const Slice = (() => {
  // 堆叠初始位置（由父组件传入偏移量，供收起动画回位）
  const stackX_offset = props.stackX ?? STACK_CENTER_X;
  const stackRotation = ((stackX_offset - STACK_CENTER_X) / ROTATION_RANGE) * MAX_ROTATION_DEG;
  // 矫正坐标：transform-origin 为 0 0，补偿使卡片底边中点落在 ANCHOR
  const rad = (stackRotation * Math.PI) / 180;
  const stackX = ANCHOR_X - (STACK_CARD_W / 2 * Math.cos(rad) - STACK_CARD_H * Math.sin(rad));
  const stackY = ANCHOR_Y - (STACK_CARD_W / 2 * Math.sin(rad) + STACK_CARD_H * Math.cos(rad));

  // 标记本次 mousedown 是否发生了拖拽
  let hasDragged = false;

  const onMouseDown = () => {
    hasDragged = false;
  };

  // 拖拽位移
  const onMove = (deltaX: number, deltaY: number) => {
    hasDragged = true;
    s.x += deltaX;
    s.y += deltaY;
  };

  // hover 入
  const onMouseEnter = () => {
    if (s.expanded) return;
    s.hovered = true;
  };

  // hover 出
  const onMouseLeave = () => {
    s.hovered = false;
  };

  // 仅纯点击（无拖拽）触发展开/收起
  const onClick = () => {
    if (hasDragged || s.animating) return;
    s.animating = true;

    if (s.expanded) {
      // 收起回堆叠位置
      gsap.to(s, {
        x: stackX,
        y: stackY,
        width: STACK_CARD_W,
        height: STACK_CARD_H,
        rotation: stackRotation,
        duration: 1,
        ease: "power2.inOut",
        onComplete: () => {
          s.expanded = false;
          s.animating = false;
        },
      });
      // 背景同步缩回切片模式
      gsap.to(viewportAnim, {
        progress: 0,
        duration: 1,
        ease: "power2.inOut",
      });
    } else {
      // 展开到右侧
      gsap.to(s, {
        x: EXPAND_X,
        y: EXPAND_Y,
        width: EXPAND_CARD_W,
        height: EXPAND_CARD_H,
        rotation: 0,
        duration: 1,
        ease: "power2.inOut",
        onComplete: () => {
          s.expanded = true;
          s.animating = false;
        },
      });
      // 背景同步铺满卡片
      gsap.to(viewportAnim, {
        progress: 1,
        duration: 1,
        ease: "power2.inOut",
      });
    }
  };

  const s = reactive({
    x: stackX,
    y: stackY,
    width: STACK_CARD_W,
    height: STACK_CARD_H,
    rotation: stackRotation,

    expanded: false,
    hovered: false,
    animating: false,

    onMouseDown,
    onMove,
    onMouseEnter,
    onMouseLeave,
    onClick,
  });

  return s;
})();
</script>

<style scoped lang="less">
.slice-window {
  position: absolute;
  overflow: hidden;
  background: transparent;
  border-radius: 16px;
  box-shadow: 0 2px 12px rgba(0, 0, 0, 0.12);
  cursor: grab;
  transform-origin: 0 0;
  transition: box-shadow 0.3s ease;

  &.is-hovered {
    box-shadow: 0 8px 30px rgba(0, 0, 0, 0.22);
  }

  &.is-animating {
    transition: none;
  }

  &:active {
    cursor: grabbing;
  }

  &.is-expanded {
    cursor: default;
  }

  .slice-window__viewport {
    position: absolute;
    left: 0;
    top: 0;
    transform-origin: 0 0;
    pointer-events: none;
  }

  .slice-window__background {
    width: 100%;
    height: 100%;
    background-repeat: no-repeat;
    background-position: center;
    background-size: cover;
  }
}
</style>
