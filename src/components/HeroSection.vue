<script setup>
import { computed, nextTick, onMounted, onUnmounted, ref } from 'vue';
import gsap from 'gsap';
import { ScrollTrigger } from 'gsap/ScrollTrigger';
import { language, toggleLanguage } from '../store.js';

gsap.registerPlugin(ScrollTrigger);

const en = computed(() => language.value === 'EN');

const heroRoot = ref(null);
const mastheadLine = ref(null);
const stageRef = ref(null);
const incomingLayerRef = ref(null);
const incomingImgRef = ref(null);
const outgoingLayerRef = ref(null);
const captionRef = ref(null);
const leftColRef = ref(null);
const rightColRef = ref(null);

const activeIndex = ref(0);
const prevIndex = ref(null);
const transitionDir = ref(1);
const isPaused = ref(false);
const isHovered = ref(false);
const isInView = ref(true);
const prefersReducedMotion = ref(false);

const showcaseProjects = computed(() => [
  {
    id: 'dotlinetattu',
    number: '01',
    year: '2026',
    title: 'Dotlinetattu',
    role: en.value ? 'Tattoo Studio & Booking' : 'Studio Tato & Booking',
    stack: 'Next.js · Supabase · Midtrans',
    media: '/images/projects/dotlinetattu.png',
    coverFit: 'contain',
    liveLink: 'https://dotlinetattu.com/',
    stepIndex: 0,
  },
  {
    id: 'capluk',
    number: '02',
    year: '2026',
    title: 'Capluk Portfolio',
    role: en.value ? 'Cinematic Slide Deck' : 'Presentasi Sinematik',
    stack: 'Next.js · GSAP · TypeScript',
    media: 'https://res.cloudinary.com/workstation-/image/upload/q_auto/f_auto/v1775991363/capluk-portfolio/capluk-main.png',
    coverFit: 'cover',
    liveLink: 'https://capluk.mataquestudio.com/',
    stepIndex: 1,
  },
  {
    id: 'coach-yohanes',
    number: '03',
    year: '2026',
    title: 'Coach Yohanes',
    role: en.value ? 'Full-Stack Fitness Platform' : 'Platform Fitness Full-Stack',
    stack: 'Vue 3 · Laravel · Tailwind CSS',
    media: 'https://res.cloudinary.com/workstation-/image/upload/f_auto,q_auto/profile-bintang/dark/coach',
    coverFit: 'cover',
    liveLink: 'https://coachyohanes.com/',
    stepIndex: 2,
  },
  {
    id: 'oemah-bu-liek',
    number: '04',
    year: '2025',
    title: 'Oemah Bu Liek',
    role: en.value ? 'Restaurant Ops System' : 'Sistem Operasional Restoran',
    stack: 'Laravel · MySQL · Bootstrap',
    media: 'https://res.cloudinary.com/workstation-/image/upload/f_auto,q_auto/profile-bintang/dark/bu_liek',
    coverFit: 'cover',
    liveLink: 'https://omahbuliek.page.gd/',
    stepIndex: 3,
  },
]);

const currentProject = computed(() => showcaseProjects.value[activeIndex.value]);
const previousProject = computed(() => (prevIndex.value !== null ? showcaseProjects.value[prevIndex.value] : null));

let gsapCtx = null;
let progressTween = null;
let stageObserver = null;
let reduceMediaQuery = null;
let parallaxXTo = null;
let parallaxYTo = null;
const progressBarRefs = new Map();

function setProgressBarRef(index, el) {
  if (el) progressBarRefs.set(index, el);
  else progressBarRefs.delete(index);
}

function stopProgress() {
  if (progressTween) {
    progressTween.kill();
    progressTween = null;
  }
}

function resetAllProgressBars() {
  progressBarRefs.forEach((bar) => {
    gsap.set(bar, { scaleX: 0 });
  });
}

function startProgress() {
  stopProgress();
  resetAllProgressBars();

  const bar = progressBarRefs.get(activeIndex.value);
  if (!bar) return;

  if (isPaused.value || prefersReducedMotion.value) {
    gsap.set(bar, { scaleX: 1 });
    return;
  }

  progressTween = gsap.fromTo(
    bar,
    { scaleX: 0 },
    {
      scaleX: 1,
      duration: 5.5,
      ease: 'none',
      paused: isHovered.value || !isInView.value || document.hidden,
      onComplete: () => {
        const next = (activeIndex.value + 1) % showcaseProjects.value.length;
        selectProject(next, true);
      },
    }
  );
}

function syncProgressPlayback() {
  if (!progressTween) return;
  if (isPaused.value || isHovered.value || !isInView.value || document.hidden || prefersReducedMotion.value) {
    progressTween.pause();
  } else {
    progressTween.play();
  }
}

function togglePause() {
  isPaused.value = !isPaused.value;
  if (isPaused.value) {
    stopProgress();
    const bar = progressBarRefs.get(activeIndex.value);
    if (bar) gsap.set(bar, { scaleX: 1 });
  } else {
    startProgress();
  }
}

async function selectProject(index, fromAuto = false) {
  if (index === activeIndex.value) return;

  const total = showcaseProjects.value.length;
  transitionDir.value = fromAuto || index > activeIndex.value || (activeIndex.value === total - 1 && index === 0) ? 1 : -1;
  prevIndex.value = activeIndex.value;
  activeIndex.value = index;

  await nextTick();

  const incoming = incomingLayerRef.value;
  const incomingImg = incomingImgRef.value;
  const outgoing = outgoingLayerRef.value;
  const caption = captionRef.value;

  if (incoming) gsap.killTweensOf(incoming);
  if (incomingImg) gsap.killTweensOf(incomingImg);
  if (outgoing) gsap.killTweensOf(outgoing);
  if (caption) gsap.killTweensOf(caption);

  if (prefersReducedMotion.value) {
    if (incoming) {
      gsap.fromTo(incoming, { opacity: 0 }, { opacity: 1, duration: 0.25, ease: 'power1.out' });
    }
    if (caption) {
      gsap.fromTo(caption, { opacity: 0 }, { opacity: 1, duration: 0.2, ease: 'power1.out' });
    }
  } else {
    const startClip = transitionDir.value > 0 ? 'inset(100% 0% 0% 0%)' : 'inset(0% 0% 100% 0%)';
    if (outgoing) {
      gsap.fromTo(
        outgoing,
        { scale: 1, opacity: 1 },
        { scale: 0.96, opacity: 0.35, duration: 0.65, ease: 'power2.out' }
      );
    }
    if (incoming) {
      gsap.fromTo(
        incoming,
        { clipPath: startClip },
        {
          clipPath: 'inset(0% 0% 0% 0%)',
          duration: 0.72,
          ease: 'power3.inOut',
        }
      );
    }
    if (incomingImg) {
      gsap.fromTo(
        incomingImg,
        { scale: 1.12, x: 0, y: 0 },
        { scale: 1, duration: 0.85, ease: 'power3.out' }
      );
      setupStageParallax();
    }
    if (caption) {
      gsap.fromTo(
        caption,
        { y: 12, opacity: 0 },
        { y: 0, opacity: 1, duration: 0.45, delay: 0.16, ease: 'power3.out' }
      );
    }
  }

  startProgress();
}

function setupStageParallax() {
  if (!incomingImgRef.value || prefersReducedMotion.value) {
    parallaxXTo = null;
    parallaxYTo = null;
    return;
  }
  parallaxXTo = gsap.quickTo(incomingImgRef.value, 'x', { duration: 0.5, ease: 'power3.out' });
  parallaxYTo = gsap.quickTo(incomingImgRef.value, 'y', { duration: 0.5, ease: 'power3.out' });
}

function handleStagePointerMove(event) {
  if (prefersReducedMotion.value || !window.matchMedia('(hover: hover) and (pointer: fine)').matches) return;
  const el = stageRef.value;
  if (!el) return;
  const rect = el.getBoundingClientRect();
  const relX = Math.max(0, Math.min(1, (event.clientX - rect.left) / rect.width));
  const relY = Math.max(0, Math.min(1, (event.clientY - rect.top) / rect.height));

  if (parallaxXTo && parallaxYTo) {
    parallaxXTo((relX - 0.5) * -14);
    parallaxYTo((relY - 0.5) * -10);
  }
}

function handleStagePointerLeave() {
  if (parallaxXTo && parallaxYTo) {
    parallaxXTo(0);
    parallaxYTo(0);
  }
}

function handleMagneticMove(event) {
  if (prefersReducedMotion.value || !window.matchMedia('(hover: hover) and (pointer: fine)').matches) return;
  const el = event.currentTarget;
  const rect = el.getBoundingClientRect();
  const dx = ((event.clientX - rect.left) / rect.width - 0.5) * 12;
  const dy = ((event.clientY - rect.top) / rect.height - 0.5) * 10;
  gsap.to(el, { x: dx, y: dy, duration: 0.3, ease: 'power3.out', overwrite: 'auto' });
}

function handleMagneticLeave(event) {
  const el = event.currentTarget;
  gsap.to(el, { x: 0, y: 0, duration: 0.55, ease: 'elastic.out(1, 0.5)', overwrite: 'auto' });
}

function jumpToFeaturedCaseStudy(stepIndex) {
  const el = document.getElementById(`step-${stepIndex}`);
  if (el) {
    const offset = window.innerWidth < 768 ? 100 : 80;
    const top = el.getBoundingClientRect().top + window.scrollY - offset;
    window.scrollTo({
      top,
      behavior: prefersReducedMotion.value ? 'auto' : 'smooth',
    });
  }
}

function handleVisibilityChange() {
  syncProgressPlayback();
}

function handleReducedMotionChange(event) {
  prefersReducedMotion.value = event.matches;
  if (event.matches) {
    isPaused.value = true;
    stopProgress();
    const bar = progressBarRefs.get(activeIndex.value);
    if (bar) gsap.set(bar, { scaleX: 1 });
  }
}

onMounted(() => {
  reduceMediaQuery = window.matchMedia('(prefers-reduced-motion: reduce)');
  prefersReducedMotion.value = reduceMediaQuery.matches;
  if (prefersReducedMotion.value) {
    isPaused.value = true;
  }
  reduceMediaQuery.addEventListener('change', handleReducedMotionChange);
  document.addEventListener('visibilitychange', handleVisibilityChange);

  stageObserver = new IntersectionObserver(
    ([entry]) => {
      isInView.value = entry.isIntersecting;
      syncProgressPlayback();
    },
    { threshold: 0.1 }
  );
  if (heroRoot.value) stageObserver.observe(heroRoot.value);

  gsapCtx = gsap.context(() => {
    const mm = gsap.matchMedia();

    mm.add('(prefers-reduced-motion: no-preference)', () => {
      const intro = gsap.timeline({ defaults: { ease: 'power3.out' } });

      intro
        .from(mastheadLine.value, { scaleX: 0, transformOrigin: 'left center', duration: 0.75, ease: 'power3.inOut' }, 0)
        .from('.js-hero-nav', { y: -10, opacity: 0, duration: 0.45, stagger: 0.05 }, 0.08)
        .from('.js-hero-line', { yPercent: 112, rotateZ: 1.2, duration: 0.85, stagger: 0.09, ease: 'power4.out' }, 0.16)
        .from('.js-hero-fade', { y: 18, opacity: 0, duration: 0.6, stagger: 0.08 }, 0.42)
        .from(
          '.js-hero-stage',
          { clipPath: 'inset(100% 0% 0% 0%)', duration: 0.9, ease: 'power4.inOut' },
          0.25
        )
        .from('.js-hero-stage-img', { scale: 1.12, duration: 1.0, ease: 'power3.out' }, 0.25)
        .from('.js-hero-row', { y: 14, opacity: 0, duration: 0.48, stagger: 0.06 }, 0.55);

      // Scroll-linked subtle spatial parallax as hero exits upward
      if (leftColRef.value && rightColRef.value) {
        gsap.to(leftColRef.value, {
          yPercent: -6,
          ease: 'none',
          scrollTrigger: {
            trigger: heroRoot.value,
            start: 'top top',
            end: 'bottom top',
            scrub: 0.6,
          },
        });
        gsap.to(rightColRef.value, {
          yPercent: -11,
          ease: 'none',
          scrollTrigger: {
            trigger: heroRoot.value,
            start: 'top top',
            end: 'bottom top',
            scrub: 0.6,
          },
        });
      }
    });

    mm.add('(prefers-reduced-motion: reduce)', () => {
      gsap.from('.js-hero-fade, .js-hero-line, .js-hero-stage, .js-hero-row', {
        opacity: 0,
        duration: 0.3,
        ease: 'power1.out',
      });
    });
  }, heroRoot.value);

  setupStageParallax();
  startProgress();
});

onUnmounted(() => {
  stopProgress();
  if (stageObserver) stageObserver.disconnect();
  if (reduceMediaQuery) reduceMediaQuery.removeEventListener('change', handleReducedMotionChange);
  document.removeEventListener('visibilitychange', handleVisibilityChange);
  if (gsapCtx) gsapCtx.revert();
});
</script>

<template>
  <section id="home" ref="heroRoot" class="hero-section relative w-full min-w-0 overflow-x-clip bg-dark-bg text-slate-100">
    <div class="hero-container mx-auto flex min-h-screen w-full min-w-0 max-w-[1360px] flex-col justify-between px-5 pt-6 pb-12 sm:px-8 lg:px-10 lg:pt-8 lg:pb-16">

      <!-- TOP ARCHITECTURAL MASTHEAD -->
      <header class="relative pb-5">
        <div class="flex items-center justify-between gap-4">
          <!-- Brand Wordmark -->
          <div class="js-hero-nav flex items-center">
            <a href="#home" class="group inline-flex items-baseline gap-1 text-base font-extrabold tracking-tight text-white sm:text-lg focus-visible:outline-2 focus-visible:outline-offset-4 focus-visible:outline-primary">
              <span>BINTANG</span>
              <span class="text-primary">CODES</span>
            </a>
          </div>

          <!-- Right Status + Mobile Language Toggle -->
          <div class="js-hero-nav flex items-center gap-3">
            <span class="hidden items-center gap-2 text-xs font-medium text-slate-300 sm:inline-flex">
              <span class="h-2 w-2 rounded-full bg-emerald-400" aria-hidden="true"></span>
              <span>{{ en ? 'Available for work' : 'Tersedia untuk proyek' }}</span>
            </span>

            <button
              type="button"
              @click="toggleLanguage"
              class="inline-flex min-h-[40px] min-w-[44px] cursor-pointer items-center justify-center rounded-md border border-white/15 px-3 py-1.5 font-mono text-xs font-bold tracking-widest text-slate-200 transition-colors hover:border-primary hover:text-primary focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-primary lg:hidden"
              :aria-label="en ? 'Switch language to Indonesian' : 'Ganti bahasa ke Inggris'"
            >
              {{ language }}
            </button>
          </div>
        </div>

        <!-- Animated Hairline Divider -->
        <div ref="mastheadLine" class="mt-5 h-px w-full bg-white/10" aria-hidden="true"></div>
      </header>

      <!-- MAIN ASYMMETRIC EDITORIAL GRID -->
      <div class="my-auto grid grid-cols-1 items-center gap-12 py-10 lg:grid-cols-12 lg:gap-12 xl:gap-16 lg:py-14">

        <!-- LEFT COLUMN: TYPOGRAPHIC EDITORIAL STATEMENT (7 cols) -->
        <div ref="leftColRef" class="min-w-0 lg:col-span-7 flex flex-col">
          <p class="js-hero-fade mb-5 font-mono text-[11px] font-semibold tracking-[0.22em] text-primary uppercase">
            {{ en ? 'Bali, Indonesia · Frontend & Full-Stack Developer' : 'Bali, Indonesia · Pengembang Frontend & Full-Stack' }}
          </p>

          <h1 class="hero-display font-bold tracking-[-0.035em] text-white">
            <span class="hero-line-mask block overflow-hidden">
              <span class="js-hero-line block">
                {{ en ? 'Building fast' : 'Membangun web' }}
              </span>
            </span>
            <span class="hero-line-mask block overflow-hidden">
              <span class="js-hero-line block">
                {{ en ? 'web products' : 'yang cepat' }}
              </span>
            </span>
            <span class="hero-line-mask block overflow-hidden">
              <span class="js-hero-line block text-primary">
                {{ en ? 'with craft.' : '& presisi.' }}
              </span>
            </span>
          </h1>

          <p class="js-hero-fade mt-7 max-w-xl text-base leading-relaxed text-slate-300 sm:text-lg">
            {{ en
              ? 'I am Bintang Aprilian. I turn Figma designs and business workflows into production websites, booking platforms, and full-stack web apps for clients in Indonesia and abroad.'
              : 'Saya Bintang Aprilian. Saya mengubah desain Figma dan alur bisnis menjadi website produksi, platform booking, dan aplikasi web full-stack untuk klien lokal maupun internasional.'
            }}
          </p>

          <!-- Primary + Archive Magnetic CTAs -->
          <div class="js-hero-fade mt-9 flex flex-wrap items-center gap-3.5 sm:gap-4">
            <a
              href="#scrollytelling"
              @pointermove="handleMagneticMove"
              @pointerleave="handleMagneticLeave"
              class="hero-cta-primary group inline-flex min-h-[48px] items-center gap-3 rounded-lg bg-primary px-6 py-3 text-sm font-bold tracking-wide text-slate-950 transition-colors hover:bg-sky-400 focus-visible:outline-2 focus-visible:outline-offset-3 focus-visible:outline-primary"
            >
              <span>{{ en ? 'Explore Selected Work' : 'Lihat Karya Pilihan' }}</span>
              <svg class="h-4 w-4 transition-transform duration-200 group-hover:translate-y-0.5" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24" aria-hidden="true">
                <path stroke-linecap="round" stroke-linejoin="round" d="M19 14l-7 7m0 0l-7-7m7 7V3" />
              </svg>
            </a>

            <router-link
              to="/projects"
              @pointermove="handleMagneticMove"
              @pointerleave="handleMagneticLeave"
              class="inline-flex min-h-[48px] items-center gap-2.5 rounded-lg border border-white/15 bg-white/[0.03] px-5 py-3 text-sm font-semibold text-white transition-colors hover:border-primary/60 hover:bg-white/[0.06] hover:text-primary focus-visible:outline-2 focus-visible:outline-offset-3 focus-visible:outline-primary"
            >
              <span>{{ en ? 'View Full Archive' : 'Lihat Semua Proyek' }}</span>
              <span class="font-mono text-xs text-slate-400">(19)</span>
            </router-link>
          </div>
        </div>

        <!-- RIGHT COLUMN: INTERACTIVE GSAP SELECTED WORK DECK (5 cols) -->
        <div
          ref="rightColRef"
          class="min-w-0 lg:col-span-5 flex flex-col"
          @mouseenter="isHovered = true; syncProgressPlayback()"
          @mouseleave="isHovered = false; syncProgressPlayback()"
          @focusin="isHovered = true; syncProgressPlayback()"
          @focusout="isHovered = false; syncProgressPlayback()"
        >
          <div class="rounded-2xl border border-white/10 bg-[#0B1121] p-3 sm:p-4">
            <!-- Telemetry Top Bar -->
            <div class="mb-3 flex items-center justify-between gap-3 px-1">
              <div class="flex items-center gap-2.5 font-mono text-[11px] tracking-widest text-slate-400 uppercase tabular-nums">
                <span class="font-bold text-primary">{{ currentProject.number }}</span>
                <span class="text-slate-600">/</span>
                <span>0{{ showcaseProjects.length }}</span>
                <span class="hidden text-slate-600 sm:inline">·</span>
                <span class="hidden truncate text-slate-300 sm:inline">{{ currentProject.role }}</span>
              </div>

              <button
                type="button"
                @click="togglePause"
                class="inline-flex min-h-[32px] min-w-[32px] cursor-pointer items-center justify-center gap-1.5 rounded border border-white/10 px-2.5 py-1 font-mono text-[10px] font-semibold tracking-wider text-slate-300 uppercase transition-colors hover:border-primary/60 hover:text-primary focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-primary"
                :aria-label="isPaused ? (en ? 'Play project showcase rotation' : 'Putar rotasi proyek') : (en ? 'Pause project showcase rotation' : 'Jeda rotasi proyek')"
                :aria-pressed="isPaused"
              >
                <svg v-if="isPaused" class="h-3 w-3" fill="currentColor" viewBox="0 0 24 24" aria-hidden="true">
                  <path d="M8 5v14l11-7z" />
                </svg>
                <svg v-else class="h-3 w-3" fill="currentColor" viewBox="0 0 24 24" aria-hidden="true">
                  <path d="M6 5h4v14H6zm8 0h4v14h-4z" />
                </svg>
                <span>{{ isPaused ? (en ? 'Play' : 'Putar') : (en ? 'Pause' : 'Jeda') }}</span>
              </button>
            </div>

            <!-- Dual-Layer GSAP Clip-Path Stage -->
            <div
              ref="stageRef"
              @pointermove="handleStagePointerMove"
              @pointerleave="handleStagePointerLeave"
              class="js-hero-stage relative aspect-[16/10] w-full overflow-hidden rounded-xl border border-white/8 bg-slate-950"
            >
              <!-- Outgoing layer (for seamless GSAP wipe transitions) -->
              <div
                v-if="previousProject"
                ref="outgoingLayerRef"
                class="pointer-events-none absolute inset-0 z-0"
                aria-hidden="true"
              >
                <img
                  :src="previousProject.media"
                  :alt="''"
                  width="800"
                  height="500"
                  class="h-full w-full"
                  :class="previousProject.coverFit === 'contain' ? 'object-contain bg-[#090d16] p-3' : 'object-cover'"
                />
              </div>

              <!-- Active incoming layer -->
              <div
                ref="incomingLayerRef"
                class="absolute inset-0 z-10 overflow-hidden"
              >
                <img
                  ref="incomingImgRef"
                  :src="currentProject.media"
                  :alt="`${currentProject.title} preview`"
                  width="800"
                  height="500"
                  fetchpriority="high"
                  class="js-hero-stage-img h-full w-full will-change-transform"
                  :class="currentProject.coverFit === 'contain' ? 'object-contain bg-[#090d16] p-3' : 'object-cover'"
                />
              </div>

              <!-- Subtle Bottom Legibility Scrim -->
              <div class="pointer-events-none absolute inset-x-0 bottom-0 z-20 h-28 bg-gradient-to-t from-[#060b16] via-[#060b16]/80 to-transparent"></div>

              <!-- Active Project Caption Overlay -->
              <div ref="captionRef" class="absolute inset-x-0 bottom-0 z-30 flex items-end justify-between gap-3 p-4">
                <div class="min-w-0">
                  <p class="truncate text-base font-bold text-white sm:text-lg">{{ currentProject.title }}</p>
                  <p class="truncate font-mono text-[11px] text-slate-300">{{ currentProject.stack }}</p>
                </div>

                <div class="flex shrink-0 items-center gap-2">
                  <button
                    type="button"
                    @click="jumpToFeaturedCaseStudy(currentProject.stepIndex)"
                    class="inline-flex min-h-[36px] cursor-pointer items-center rounded-md border border-white/15 bg-slate-950/85 px-3 py-1.5 text-xs font-semibold text-slate-100 transition-colors hover:border-primary hover:text-primary focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-primary"
                  >
                    {{ en ? 'Case study' : 'Detail' }}
                  </button>
                  <a
                    v-if="currentProject.liveLink"
                    :href="currentProject.liveLink"
                    target="_blank"
                    rel="noopener noreferrer"
                    class="inline-flex min-h-[36px] min-w-[36px] items-center justify-center rounded-md bg-primary px-2.5 py-1.5 text-slate-950 transition-colors hover:bg-sky-400 focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-primary"
                    :aria-label="`${en ? 'Visit live site for' : 'Kunjungi situs'} ${currentProject.title}`"
                  >
                    <svg class="h-4 w-4" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24" aria-hidden="true">
                      <path stroke-linecap="round" stroke-linejoin="round" d="M7 17L17 7M17 7H8M17 7v9" />
                    </svg>
                  </a>
                </div>
              </div>
            </div>

            <!-- Interactive 4-Row Project Index Selector -->
            <div class="mt-3 divide-y divide-white/[0.06]" role="tablist" :aria-label="en ? 'Selected projects preview' : 'Pratinjau proyek pilihan'">
              <button
                v-for="(project, idx) in showcaseProjects"
                :key="project.id"
                type="button"
                role="tab"
                :aria-selected="activeIndex === idx"
                @click="selectProject(idx)"
                class="js-hero-row group relative flex min-h-[46px] w-full cursor-pointer items-center justify-between gap-3 px-2.5 py-2.5 text-left transition-colors focus-visible:outline-2 focus-visible:outline-offset-[-2px] focus-visible:outline-primary"
                :class="activeIndex === idx ? 'bg-white/[0.04]' : 'hover:bg-white/[0.025]'"
              >
                <div class="flex min-w-0 items-center gap-3">
                  <span
                    class="font-mono text-[11px] font-bold tabular-nums transition-colors"
                    :class="activeIndex === idx ? 'text-primary' : 'text-slate-500 group-hover:text-slate-300'"
                  >
                    {{ project.number }}
                  </span>
                  <span
                    class="truncate text-sm font-semibold transition-colors"
                    :class="activeIndex === idx ? 'text-white' : 'text-slate-300 group-hover:text-white'"
                  >
                    {{ project.title }}
                  </span>
                </div>

                <div class="flex shrink-0 items-center gap-3">
                  <span class="hidden text-xs text-slate-400 sm:inline lg:hidden xl:inline">{{ project.role }}</span>
                  <span class="font-mono text-[11px] text-slate-500 tabular-nums">{{ project.year }}</span>
                </div>

                <!-- Hairline GSAP Progress Track -->
                <span class="pointer-events-none absolute inset-x-0 bottom-0 h-[2px] bg-white/[0.04]" aria-hidden="true">
                  <span
                    :ref="(el) => setProgressBarRef(idx, el)"
                    class="block h-full w-full origin-left scale-x-0 bg-primary will-change-transform"
                  ></span>
                </span>
              </button>
            </div>
          </div>
        </div>
      </div>

      <!-- Quiet bottom breathing spacer -->
      <div class="h-2" aria-hidden="true"></div>

    </div>
  </section>
</template>

<style scoped>
.hero-display {
  font-size: clamp(2.75rem, 6.2vw, 5.4rem);
  line-height: 1.02;
}

.hero-line-mask {
  padding-bottom: 0.06em;
}
</style>
