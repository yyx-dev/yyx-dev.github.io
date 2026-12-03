<template>
  <article v-if="visible" class="qwenwork-offer" aria-labelledby="qwenwork-offer-title">
    <div class="qwenwork-offer-header">
      <p class="qwenwork-offer-title">
        <span class="qwenwork-offer-mark" aria-hidden="true">
          <img src="/logos/qwenwork.png" alt="" loading="lazy">
        </span>
        千问办公 免费拿一个月套餐方法：
      </p>
      <span class="qwenwork-offer-badge">
        官方限时活动
        <span class="qwenwork-countdown" role="timer" title="每 3 天自动重置">{{ countdown }}</span>
        <button
          class="qwenwork-offer-close"
          type="button"
          aria-label="关闭广告"
          title="关闭广告"
          @click="closeAd"
        >×</button>
      </span>
    </div>
    <ol>
      <li>
        下载指定安装包，新号注册后对话 1 次，
        <strong class="qwenwork-offer-subscription">免费送 1 个月个人订阅</strong>
        <span class="qwenwork-offer-bonus">+ MiniMax-M3.1-Flash 模型免费使用</span>
      </li>
      <li>
        领取后需与千问办公任意对话 4 天，每天一句即可。
        <small>用于确认真人使用，未完成对话要求可能会收回赠送订阅。</small>
      </li>
    </ol>
    <div class="qwenwork-offer-actions">
      <div class="qwenwork-offer-models">
        <strong>全接入，免费用</strong>
        <ul><li>DeepSeek</li><li>Qwen</li><li>GLM</li><li>MiniMax</li></ul>
      </div>
      <a
        class="qwenwork-offer-download"
        data-public-download=""
        data-entrance="newcomer_qwenwork_download"
        target="_blank"
        rel="noopener noreferrer"
        href="https://assets.qwenwork.cn/release/latest/qwenworkcn-setup-x64.exe?response-content-disposition=attachment%3Bfilename%3Dqwenworkcn-rentuibangDownload1061_setup-x64.exe"
      >
        下载指定安装包 <span aria-hidden="true">↓</span>
      </a>
    </div>
  </article>
</template>

<script setup>
import { ref, onMounted, onUnmounted } from 'vue'

const visible = ref(true)
const countdown = ref('0天07小时28分')
const CYCLE_START = new Date('2026-11-28T04:40:00Z').getTime()
const CYCLE_MS = 3 * 24 * 60 * 60 * 1000
let timer

function tick() {
  const remain = CYCLE_MS - ((Date.now() - CYCLE_START) % CYCLE_MS)
  const d = Math.floor(remain / 86400000)
  const h = Math.floor((remain % 86400000) / 3600000)
  const m = Math.floor((remain % 3600000) / 60000)
  countdown.value = `${d}天${String(h).padStart(2,'0')}小时${String(m).padStart(2,'0')}分`
}

function closeAd() {
  visible.value = false
}

onMounted(() => {
  tick()
  timer = setInterval(tick, 30000)
})
onUnmounted(() => clearInterval(timer))
</script>

<style scoped>
/* 主容器 + 两层扫光伪元素（文件里已有，你只复制了主容器，缺 ::before/::after 和 keyframes） */
.qwenwork-offer{
  position:relative; isolation:isolate; container-type:inline-size; overflow:hidden;
  display:grid; grid-template-columns:minmax(0,1fr) auto; gap:14px 24px;
  margin-bottom:52px; padding:19px 22px;
  border:1px solid transparent; border-radius:20px;
  background:linear-gradient(105deg,#092d24 4%,#074637 58%,#11624e) padding-box,
    linear-gradient(115deg,#5cf7ad,#adf8f9 35%,#bcabff 63%,#ffd6a3 83%,#6dffba) border-box;
  box-shadow:0 9px 24px -13px #057456b3;
  color:#f1fff8;
}
.qwenwork-offer::before,.qwenwork-offer::after{content:"";position:absolute;z-index:-1;pointer-events:none}
.qwenwork-offer::before{
  inset:0;
  background:repeating-linear-gradient(122deg,#edfff608 0 1px,transparent 1px 5px),
    linear-gradient(115deg,transparent 47%,#3af5c42b 62%,#73c9ff40 70%,#c183ff38 79%,#ffc89126 88%,transparent);
}
.qwenwork-offer::after{
  inset:-25% 0;
  background:linear-gradient(114deg,transparent 26%,#44ffc024 37%,#a1ffdc49 45%,#f1fffc65 49%,#91c4ff52 53%,#db9eff48 57%,#ffda9e30 62%,transparent 73%);
  transform:translateX(30%);
  animation:qwenwork-sheen 5.5s ease-in-out infinite alternate;
}
@keyframes qwenwork-sheen{from{transform:translateX(-47%)}to{transform:translateX(57%)}}

/* header 区：文件里是 grid 两列，不是 flex */
.qwenwork-offer-header{display:grid;grid-template-columns:minmax(0,1fr) auto;align-items:start;gap:8px 12px;grid-column:1/-1}
.qwenwork-offer-title {display:flex;align-items:center;gap:10px;margin:0;font-size:20px;line-height:1.2}

/* 徽标 + 倒计时 */
.qwenwork-offer-badge{
  display:inline-flex;justify-self:end;align-items:center;gap:7px;padding:5px 9px;
  border:1px solid #ffd78d99;border-radius:99px;background:#33270fc9;color:#ffe6b2;
  font-size:12px;font-weight:800;line-height:1.25;white-space:nowrap;
}
.qwenwork-countdown{padding-inline-start:7px;border-inline-start:1px solid #ffd78d80;font-variant-numeric:tabular-nums;color:#fff2cd}

/* 图标 */
.qwenwork-offer-mark{display:block;isolation:isolate;overflow:hidden;flex:none;width:46px;height:46px;border-radius:12px;background:#29ca68}
.qwenwork-offer-mark img{display:block;width:100%;height:auto;filter:grayscale(1) brightness(2) contrast(2);mix-blend-mode:screen}

/* 有序列表 */
.qwenwork-offer ol{align-self:center;margin:0;padding-inline-start:1.4em;font-size:14px;line-height:1.55;font-weight:600;list-style: decimal}
.qwenwork-offer ol li + li{margin-top:9px}
.qwenwork-offer ol li::marker{color:#b0ffd5;font-weight:800}
.qwenwork-offer ol strong,.qwenwork-offer-bonus{color:#c8ffda;font-weight:850}
.qwenwork-offer-subscription,.qwenwork-offer-bonus{display:block}
.qwenwork-offer-subscription{white-space:nowrap}
.qwenwork-offer ol small{display:block;color:#e5f8ee;font-size:12px;font-weight:500}

/* 操作区 + 模型列表 */
.qwenwork-offer-actions{display:grid;gap:8px}
.qwenwork-offer-models{padding:8px 10px;border:1px solid #c1ffdd40;border-radius:12px;background:#072e28b3;font-size:12px}
.qwenwork-offer-models strong{color:#c8ffda}
.qwenwork-offer-models ul{display:grid;grid-template-columns:repeat(2,minmax(0,1fr));gap:4px 10px;margin:4px 0 0;padding:0;list-style:none;font-weight:750}

/* 下载按钮 */
.qwenwork-offer .qwenwork-offer-download{
  display:inline-flex;align-items:center;justify-content:center;align-self:center;gap:9px;
  min-height:44px;padding:8px 16px;border-radius:12px;background:#ddffe9;color:#073f2c;
  font-size:14px;font-weight:800;text-decoration:none;white-space:nowrap;
}
.qwenwork-offer .qwenwork-offer-download:hover{background:#fff}
.qwenwork-offer-download:focus-visible{outline:2px solid #fff;outline-offset:3px}

/* 响应式 */
@container (max-width:420px){
  .qwenwork-offer-header{grid-template-columns:minmax(0,1fr)}
  .qwenwork-offer-badge{grid-row:1}
}
@media(max-width:600px){
  .qwenwork-offer{grid-template-columns:minmax(0,1fr);gap:12px;padding:16px}
  .qwenwork-offer-actions{justify-items:start}
  .qwenwork-offer-models ul{display:flex;flex-wrap:wrap;gap:4px 12px}
}
@media(prefers-reduced-motion:reduce){.qwenwork-offer::after{animation:none}}

/* 修改原有：justify-self 从 badge 移到 wrap */
.qwenwork-offer-badge-wrap {display: inline-flex;align-items: center;gap: 8px;justify-self: end}
.qwenwork-offer-badge {
  display: inline-flex;align-items: center;gap: 7px;padding: 5px 9px;
  border: 1px solid #ffd78d99;border-radius: 99px;background: #33270fc9;color: #ffe6b2;
  font-size: 12px;font-weight: 800;line-height: 1.25;white-space: nowrap
}

/* 关闭按钮：和徽标同高、圆形、低干扰 */
.qwenwork-offer-close {
  display: grid;place-items: center;width: 26px;height: 26px;margin-inline-start: 4px;padding: 0;border: 1px solid #ffd78d66;
  border-radius: 50%;background: #33270fc9;color: #ffe6b2;font-size: 18px;line-height: 1;cursor: pointer;transition: background .2s, color .2s, transform .2s;
}
.qwenwork-offer-close:hover {background: #5a4520;color: #fff;transform: scale(1.08);}
.qwenwork-offer-close:focus-visible {outline: 2px solid #fff;outline-offset: 2px;}

/* 窄屏时 header 折叠为单列，wrap 靠左，和徽标对齐 */
@container (max-width:420px) {.qwenwork-offer-badge-wrap {justify-self: start;}}
</style>