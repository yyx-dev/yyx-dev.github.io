<template>
  <div v-if="visible && isHome" ref="noticeRef" class="download-site">
    <a
      class="download2-notice"
      :href="downloadUrl"
      rel="noopener noreferrer"
    >
      <span class="download2-notice-main">
        <span class="download2-notice-icon">
          <img
            src="https://img.alicdn.com/imgextra/i1/O1CN019Gimo5xkNlC2XrKe_!!6000000004758-2-tps-1254-1254.png"
            alt=""
          />
        </span>
        <span class="download2-notice-text">限时特惠：千问办公AI智能体白嫖活动！新用户首月送会员！再送500积分！</span>
      </span>
      <span class="download2-notice-action">直接下载</span>
    </a>
    <button
      class="download2-notice-close"
      type="button"
      aria-label="关闭"
      @click.prevent.stop="close"
    >
      <svg viewBox="0 0 16 16" width="14" height="14" aria-hidden="true">
        <path
          d="M4 4l8 8M12 4l-8 8"
          stroke="currentColor"
          stroke-width="1.6"
          stroke-linecap="round"
          fill="none"
        />
      </svg>
    </button>
  </div>
</template>

<script setup>
import { ref, computed, watch, onMounted, onUnmounted } from 'vue'
import { useRoute } from 'vitepress'

const route = useRoute()

const downloadUrl =
  'https://assets.qwenwork.cn/release/latest/qwenworkcn-setup-x64.exe?response-content-disposition=attachment%3Bfilename%3Dqwenworkcn-rentuibangDownload1061_setup-x64.exe'

const isHome = computed(() => {
  const p = route.path
  return p === '/' || p === '/index.html'
})

const visible = ref(true)
const noticeRef = ref(null)
let observer = null
let resizeHandler = null

function setTopHeight(px) {
  document.documentElement.style.setProperty('--vp-layout-top-height', `${px}px`)
}

function syncTopHeight() {
  const el = noticeRef.value
  const h = el ? el.getBoundingClientRect().height : 0
  setTopHeight(h)
}

function close() {
  visible.value = false
  setTopHeight(0)
}

onMounted(() => {
  if (noticeRef.value) {
    observer = new ResizeObserver(syncTopHeight)
    observer.observe(noticeRef.value)
  }
  syncTopHeight()
  resizeHandler = syncTopHeight
  window.addEventListener('resize', resizeHandler)
})

onUnmounted(() => {
  observer?.disconnect()
  observer = null
  if (resizeHandler) {
    window.removeEventListener('resize', resizeHandler)
    resizeHandler = null
  }
  document.documentElement.style.removeProperty('--vp-layout-top-height')
})

watch(isHome, (home) => {
  if (!home) {
    setTopHeight(0)
  } else {
    requestAnimationFrame(() => {
      syncTopHeight()
      if (noticeRef.value && !observer) {
        observer = new ResizeObserver(syncTopHeight)
        observer.observe(noticeRef.value)
      }
    })
  }
})
</script>

<style scoped>
/* ── 主容器：承载泛光背景 ───────────────────────────── */
.download-site {
  box-sizing: border-box;
  position: fixed;
  top: 0;
  left: 0;
  right: 0;
  width: 100%;
  z-index: 100;
  display: flex;
  align-items: center;
  justify-content: center;

  /* 背景层：深色渐变 + 隔离，让伪元素扫光只在本层内叠加 */
  isolation: isolate;
  overflow: hidden;
  background: linear-gradient(105deg, #092d24 4%, #074637 58%, #11624e);
  border-bottom: 1px solid var(--vp-c-divider);
}

/* 斜纹肌理 + 静态高光带（对应第二个文件的 ::before） */
.download-site::before {
  content: "";
  position: absolute;
  inset: 0;
  z-index: -1;
  pointer-events: none;
  background:
    repeating-linear-gradient(122deg, #edfff608 0 1px, transparent 1px 5px),
    linear-gradient(
      115deg,
      transparent 47%,
      #3af5c42b 62%,
      #73c9ff40 70%,
      #c183ff38 79%,
      #ffc89126 88%,
      transparent
    );
}

/* 移动的泛光光带（对应第二个文件的 ::after + keyframes） */
.download-site::after {
  content: "";
  position: absolute;
  inset: -25% 0;
  z-index: -1;
  pointer-events: none;
  background: linear-gradient(
    114deg,
    transparent 26%,
    #44ffc024 37%,
    #a1ffdc49 45%,
    #f1fffc65 49%,
    #91c4ff52 53%,
    #db9eff48 57%,
    #ffda9e30 62%,
    transparent 73%
  );
  transform: translateX(30%);
  animation: download-sheen 5.5s ease-in-out infinite alternate;
}

@keyframes download-sheen {
  from { transform: translateX(-47%); }
  to   { transform: translateX(57%); }
}

@media (prefers-reduced-motion: reduce) {
  .download-site::after { animation: none; }
}

/* ── 链接主体 ───────────────────────────────────────── */
.download-site .download2-notice {
  box-sizing: border-box;
  position: relative;
  z-index: 1;
  color: var(--vp-c-text-1);
  background: transparent;
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 8px;
  width: 100%;
  max-width: none;
  height: 52px;
  min-height: 52px;
  padding: 10px 20px;
  margin: 0;
  text-decoration: none;
  font-size: 14px;
  transition: background-color .18s;
  flex: 1;
  min-width: 0;
}

.download-site .download2-notice:hover {
  background: #ffffff14;
}

.download2-notice-main {
  display: flex;
  align-items: center;
  gap: 8px;
  flex: 1;
  min-width: 0;
}

.download2-notice-icon {
  display: flex;
  align-items: center;
  flex-shrink: 0;
}

.download2-notice-icon img {
  width: 24px;
  height: 24px;
  display: block;
}

/* 文字：改为亮色，才能在深色泛光背景上可读 */
.download2-notice-text {
  background-image: linear-gradient(120deg, #c8ffda, #b0ffd5, #e5f8ee);
  -webkit-background-clip: text;
  background-clip: text;
  color: transparent;
  -webkit-text-fill-color: transparent;
  font-weight: 600;
}

.dark .download2-notice-text {
  background-image: linear-gradient(120deg, #c8ffda, #adf8f9, #bcabff);
  -webkit-background-clip: text;
  background-clip: text;
  color: transparent;
  -webkit-text-fill-color: transparent;
}

.download2-notice-action {
  flex-shrink: 0;
  white-space: nowrap;
  font-size: 15px;
  font-weight: 600;
  line-height: 24px;
  color: #ddffe9;
  text-decoration: underline;
  text-underline-offset: 3px;
  cursor: pointer;
}

/* ── 关闭按钮：配合深色背景改为浅色描边 ─────────────── */
.download2-notice-close {
  position: relative;
  z-index: 1;
  flex: none;
  display: inline-flex;
  align-items: center;
  justify-content: center;
  align-self: center;
  width: 28px;
  height: 28px;
  margin: 0 12px;
  padding: 0;
  border: 1px solid #ffd78d66;
  border-radius: 9999px;
  background: #33270fc9;
  color: #ffe6b2;
  cursor: pointer;
  transition: background-color .18s, color .18s, transform .18s;
  -webkit-tap-highlight-color: transparent;
}

.download2-notice-close:hover {
  background: #5a4520;
  color: #fff;
  transform: scale(1.08);
}

.download2-notice-close:focus-visible {
  outline: 2px solid #fff;
  outline-offset: 2px;
}

/* ── 响应式 ─────────────────────────────────────────── */
@media (max-width: 768px) {
  .download-site .download2-notice {
    height: auto;
    min-height: 52px;
    font-size: 13px;
    flex-wrap: wrap;
    padding: 10px 16px;
  }
  .download2-notice-main {
    flex-wrap: wrap;
  }
  .download2-notice-action {
    margin-left: auto;
  }
  .download2-notice-close {
    margin: 0 8px;
  }
}
</style>