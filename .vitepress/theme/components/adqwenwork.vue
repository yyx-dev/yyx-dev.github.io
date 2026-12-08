<template>
  <div v-if="visible && isHome" ref="noticeRef" class="download-site">
    <a
      class="download-notice"
      :href="downloadUrl"
      rel="noopener noreferrer"
    >
      <span class="download-notice-main">
        <span class="download-notice-icon">
          <img
            src="https://img.alicdn.com/imgextra/i1/O1CN019Gimo5xkNlC2XrKe_!!6000000004758-2-tps-1254-1254.png"
            alt=""
          />
        </span>
        <span class="download-notice-text">限时特惠：千问办公AI智能体白嫖活动！新用户首月送会员！再送500积分！点击本条，直接下载！</span>
      </span>
    </a>
    <button
      class="download-notice-close"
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

  isolation: isolate;
  overflow: hidden;
  border-bottom: 1px solid var(--vp-c-divider);
}

@keyframes download-sheen {
  from { transform: translateX(-47%); }
  to   { transform: translateX(57%); }
}

@media (prefers-reduced-motion: reduce) {
  .download-site::after { animation: none; }
}

.download-site .download-notice {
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

.download-notice-main {
  display: flex;
  align-items: center;
  gap: 8px;
  flex: 1;
  min-width: 0;
}

.download-notice-icon {
  display: flex;
  align-items: center;
  flex-shrink: 0;
}

.download-notice-icon img {
  width: 24px;
  height: 24px;
  display: block;
}

.download-notice-text {
  background-image: linear-gradient(120deg, #2f9e5f, #1f8f99, #6a5acd);
  -webkit-background-clip: text;
  background-clip: text;
  color: transparent;
  -webkit-text-fill-color: transparent;
  font-weight: 600;
}

.dark .download-notice-text {
  background-image: linear-gradient(120deg, #c8ffda, #adf8f9, #bcabff);
  -webkit-background-clip: text;
  background-clip: text;
  color: transparent;
  -webkit-text-fill-color: transparent;
}

.download-notice-close {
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
  cursor: pointer;
  transition: background-color .18s, color .18s, transform .18s;
  -webkit-tap-highlight-color: transparent;
}

.download-notice-close:hover {
  transform: scale(1.08);
}

</style>