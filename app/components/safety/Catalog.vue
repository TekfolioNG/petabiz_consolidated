<!-- app/components/safety/Features.vue -->
<script setup>
import videoIntegrationImg from '~/assets/img/command-center.webp'; // TODO: replace, current image shows drone/badge imagery
import evidenceImg from '~/assets/img/command.webp';
import crimeCenterImg from '~/assets/img/crime_center.webp';
import dashboardImg from '~/assets/img/cybercrime.webp';
import platesImg from '~/assets/img/dashboard.webp'; // TODO: replace, current image shows dashcam imagery
import analyticsImg from '~/assets/img/driver.webp';
import alertsImg from '~/assets/img/gadget.webp';
import fieldConnectivityImg from '~/assets/img/network-imagery.webp'; // TODO: replace, current image shows body-camera imagery
import cyberImg from '~/assets/img/police.webp';

const items = [
  {
    type: 'text',
    title: 'Real-Time Crime Centers',
    description: 'We integrate live video, sensor, and dispatch data into one centralized command view, giving operators a complete, real-time picture for faster, better-informed decisions.'
  },
  { type: 'image', src: crimeCenterImg, alt: 'Operators working in a real-time crime center' },
  {
    type: 'text',
    title: 'Video and Sensor Integration',
    description: 'Feeds from cameras, sensors, and field systems are brought together on one platform, extending situational awareness far beyond ground units.'
  },
  { type: 'image', src: videoIntegrationImg, alt: 'Integrated video and sensor monitoring' },
  {
    type: 'text',
    title: 'Field Connectivity',
    description: 'Resilient wireless and network infrastructure keeps field teams, vehicles, and command centers connected, so critical data reaches operators when it matters.'
  },
  { type: 'image', src: fieldConnectivityImg, alt: 'Connected field operations' },
  {
    type: 'text',
    title: 'License Plate Recognition',
    description: 'Integrated AI-powered recognition flags vehicles of interest in real time across roadways and checkpoints, helping locate suspects and stolen vehicles faster.'
  },
  { type: 'image', src: platesImg, alt: 'Roadway license plate recognition' },
  {
    type: 'text',
    title: 'Predictive Crime Analytics',
    description: 'AI models turn historical and real-time data into actionable intelligence. This proactive, digitized approach strengthens prevention, not just response.'
  },
  { type: 'image', src: analyticsImg, alt: 'Predictive crime analytics' },
  {
    type: 'text',
    title: 'Digital Evidence Management',
    description: 'Secure, chain-of-custody-compliant platforms keep every file encrypted and access-controlled from capture to courtroom.'
  },
  { type: 'image', src: evidenceImg, alt: 'Digital evidence management' },
  {
    type: 'text',
    title: 'Community Alert Systems',
    description: 'Real-time notifications reach residents directly during emergencies, strengthening the connection between agencies and the people they protect.'
  },
  { type: 'image', src: alertsImg, alt: 'Community emergency alert notifications' },
  {
    type: 'text',
    title: 'Cybersecurity for Public Safety Networks',
    description: 'As public safety systems become increasingly digitized, watertight cybersecurity protects sensitive law enforcement data and infrastructure around the clock.'
  },
  { type: 'image', src: cyberImg, alt: 'Cybersecurity for public safety networks' },
  {
    type: 'text',
    title: 'Unified Command Dashboards',
    description: 'Every agency, unit, and incident comes together in one connected, real-time view, enabling coordinated, AI-supported decision-making.'
  },
  { type: 'image', src: dashboardImg, alt: 'Unified command dashboard' }
]
</script>

<template>
  <section class="w-full bg-slate-50 py-20 sm:py-24">
    <div class="mx-auto max-w-7xl px-6 lg:px-8">
      <div class="mx-auto max-w-3xl text-center">
        <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-slate-900">
          Modern, AI-Powered Public Safety Systems
        </h2>
        <p class="mt-4 text-base sm:text-lg text-slate-900">
          Working with established technology providers, we integrate digitized, AI-driven systems that help public
          security agencies see more, respond faster, and protect their communities.
        </p>
      </div>

      <div class="mt-16 grid grid-cols-1 gap-5 sm:grid-cols-2 lg:grid-cols-3">
        <template v-for="item in items" :key="item.title || item.src">
          <div v-if="item.type === 'image'" class="min-h-[280px] overflow-hidden rounded-2xl">
            <img :src="item.src" :alt="item.alt" class="h-full w-full object-cover" loading="lazy">
          </div>

          <div v-else
            class="flex min-h-[280px] flex-col justify-center rounded-2xl border border-slate-100 bg-white p-8 transition-all duration-300 hover:-translate-y-1 hover:border-sky-100 hover:shadow-xl hover:shadow-slate-200/60">
            <h3 class="text-xl sm:text-2xl font-semibold text-slate-900">
              {{ item.title }}
            </h3>
            <p class="mt-4 text-base leading-relaxed text-slate-900">
              {{ item.description }}
            </p>
          </div>
        </template>
      </div>
    </div>
  </section>
</template>