<script setup>
import DefaultTheme from "vitepress/theme";
import { onMounted } from "vue";
import { useRouter } from "vitepress";
import mediumZoom from "medium-zoom";

import adsterra from "./adsterra.vue";
import adsense from "./adsense.vue";
import adqwenwork_offer from '../components/adqwenwork-offer.vue'
import adqwenwork_notice from '../components/adqwenwork-notice.vue'

const { Layout } = DefaultTheme;
const router = useRouter();

// Setup medium zoom with the desired options
const setupMediumZoom = () => {
  mediumZoom("[data-zoomable]", {
    background: "transparent",
  });
};

// Apply medium zoom on load
onMounted(setupMediumZoom);

// Subscribe to route changes to re-apply medium zoom effect
router.onAfterRouteChange = setupMediumZoom;
</script>

<template>
  <Layout>
    <template #layout-top>
      <adqwenwork_notice />
    </template>
    <template #doc-before>
      <adqwenwork_offer />
    </template>
    <template #aside-ads-after>
      <adsense />
    </template>
  </Layout>
</template>

<style>
.medium-zoom-overlay {
  backdrop-filter: blur(5rem);
}

.medium-zoom-overlay,
.medium-zoom-image--opened {
  z-index: 999;
}
</style>