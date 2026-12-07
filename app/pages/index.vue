<script setup lang="ts">

useSeoMeta({
  title: 'Petabiz Nigeria Ltd',
  ogTitle: 'Petabiz Nigeria Ltd',
  titleTemplate: 'Petabiz Nigeria Ltd',
  description: 'Global technologies for Enterprise Success.',
  ogDescription: 'Global technologies for Enterprise Success',

  twitterCard: 'summary_large_image',
  twitterTitle: 'Petabiz Nigeria Ltd',
  twitterDescription: 'Global technologies for Enterprise Success',

  ogImage: {
    url: 'https://petabiz.com/networkcables.webp',
    width: 1200,
    height: 630,
    alt: 'Petabiz Nigeria Ltd - Trusted Tech Partner'
  },
  twitterImage: 'https://petabiz.com/networkcables.webp'
})

</script>

<template>
  <div class="space-y-0">
    <HomeHero />
    <HomeIntro />
    <HomeAssurance />
    <HomeLogos />
    <HomeCta />
  </div>
</template>
