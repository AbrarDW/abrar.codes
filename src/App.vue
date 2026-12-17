<template>
  <div class="min-h-screen bg-ink-950 text-ink-text">
    <!-- Navbar -->
    <nav aria-label="Primary" class="fixed top-0 w-full z-50 bg-ink-950/80 backdrop-blur-xl border-b border-ink-line">
      <div class="max-w-6xl mx-auto px-4 sm:px-6 py-4 flex items-center justify-between font-mono text-sm">
        <a href="#" class="flex items-center gap-2 hover:text-accent transition-colors">
          <span class="text-accent">~/</span>abrar<span class="cursor-blink inline-block w-2 h-4 bg-accent"></span>
        </a>
        <div class="hidden sm:flex items-center gap-6 text-ink-muted">
          <a v-for="link in navLinks" :key="link.href" :href="link.href" class="hover:text-accent transition-colors">{{ link.label }}</a>
        </div>
        <button ref="menuButton" @click="menuOpen = !menuOpen" class="sm:hidden p-2 -mr-2 text-ink-muted hover:text-accent" :aria-expanded="menuOpen" aria-controls="mobile-menu" aria-label="Toggle menu">
          <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24" aria-hidden="true">
            <path v-if="!menuOpen" stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 6h16M4 12h16M4 18h16"/>
            <path v-else stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M6 18L18 6M6 6l12 12"/>
          </svg>
        </button>
      </div>
      <!-- Mobile menu -->
      <div v-if="menuOpen" id="mobile-menu" class="sm:hidden border-t border-ink-line px-4 py-4 space-y-3 font-mono text-sm text-ink-muted">
        <a v-for="link in navLinks" :key="link.href" :href="link.href" @click="menuOpen = false" class="block py-1 hover:text-accent transition-colors">{{ link.label }}</a>
      </div>
    </nav>

    <main class="max-w-6xl mx-auto px-4 sm:px-6">
      <!-- Hero -->
      <section class="pt-36 sm:pt-44 pb-24">
        <p class="font-mono text-ink-muted mb-5"><span class="text-accent">$</span> <span v-scramble.load>whoami</span></p>
        <h1 class="text-5xl sm:text-7xl lg:text-8xl font-bold leading-[0.95] sm:leading-none tracking-tighter" v-scramble.load>Abrar Dhalwala</h1>
        <p class="mt-7 text-xl sm:text-2xl text-ink-soft leading-snug sm:leading-8 max-w-3xl">
          Senior software engineer. 10+ years shipping full-stack web apps with Node, PHP, Python, Vue and TypeScript — fast, secure and easy to use.
        </p>
        <div class="flex flex-wrap gap-3 mt-12 font-mono text-sm">
          <a href="#contact" class="inline-flex items-center min-h-[48px] px-5 rounded-md bg-accent text-ink-950 font-semibold hover:brightness-110 transition">./get-in-touch</a>
          <a href="#experience" class="inline-flex items-center min-h-[48px] px-5 rounded-md border border-ink-border hover:border-accent hover:text-accent transition-colors">git log --career</a>
        </div>
        <div class="flex flex-wrap gap-3 mt-16 font-mono text-xs sm:text-sm">
          <span class="px-3 py-2 rounded-md border border-ink-border text-ink-muted">status: <span class="text-accent">open to opportunities</span></span>
          <span class="px-3 py-2 rounded-md border border-ink-border text-ink-muted">now: <span class="text-ink-text">{{ experience[0].company }}</span></span>
          <span class="px-3 py-2 rounded-md border border-ink-border text-ink-muted">location: <span class="text-ink-text">Abu Dhabi, UAE</span></span>
          <span class="px-3 py-2 rounded-md border border-ink-border text-ink-muted">since: <span class="text-ink-text">2015</span></span>
        </div>
      </section>

      <!-- Experience -->
      <section id="experience" class="py-16 scroll-mt-20">
        <p class="font-mono text-ink-muted mb-8"><span class="text-accent">$</span> <span v-scramble>git log --career --oneline</span></p>
        <ol class="rounded-xl border border-ink-border bg-ink-900 overflow-hidden">
          <li v-for="(job, i) in experience" :key="job.company"
              class="flex flex-wrap items-center gap-x-6 gap-y-2 px-5 sm:px-7 py-6 border-b border-ink-line last:border-b-0 hover:bg-white/2 transition-colors">
            <span :class="i === 0 ? 'bg-accent' : 'border-2 border-ink-muted'" class="w-3 h-3 rounded-full shrink-0"></span>
            <span class="font-mono text-sm text-ink-muted w-44">{{ job.period }}</span>
            <span class="w-full lg:w-80 text-xl sm:text-2xl font-semibold">{{ job.company }}</span>
            <span class="flex-1">
              <span class="block text-ink-soft">{{ job.role }}</span>
              <span class="block font-mono text-xs text-ink-muted mt-1">{{ job.location }}</span>
            </span>
            <span v-if="i === 0" class="font-mono text-xs px-2 py-1 rounded-sm border border-accent text-accent">HEAD → main</span>
            <span v-else-if="i === experience.length - 1" class="font-mono text-xs text-ink-muted">initial commit</span>
          </li>
        </ol>
      </section>

      <!-- Projects -->
      <section id="projects" class="py-16 scroll-mt-20">
        <h2 class="font-mono text-ink-muted mb-8"><span class="text-accent" aria-hidden="true">$</span> <span v-scramble>ls ~/projects</span></h2>
        <ul class="grid md:grid-cols-2 gap-5">
          <li v-for="(project, i) in projects" :key="project.repo"
              :class="{ 'md:col-span-2': i === 0 }"
              class="flex flex-col rounded-xl border border-ink-border bg-ink-900 overflow-hidden hover:border-ink-muted transition-colors">
            <img :src="`/projects/${project.image.file}`" :alt="project.image.alt" :width="project.image.width" :height="project.image.height"
                 loading="lazy" decoding="async"
                 :class="[i === 0 ? 'aspect-2/1' : 'aspect-16/10', project.image.whole ? 'object-contain p-5' : 'object-cover object-top']"
                 class="w-full bg-ink-950 border-b border-ink-border">
            <div class="flex flex-col flex-1 p-6 sm:p-7">
              <h3 :class="i === 0 ? 'text-2xl sm:text-3xl' : 'text-xl sm:text-2xl'" class="font-semibold">{{ project.name }}</h3>
              <p class="mt-2 text-ink-soft leading-relaxed max-w-3xl">{{ project.description }}</p>
              <p class="mt-4 font-mono text-xs text-syntax-string">{{ project.tags.join(' · ') }}</p>
              <div class="flex gap-6 mt-auto pt-4 font-mono text-sm text-ink-soft">
                <a :href="`${githubUrl}/${project.repo}`" target="_blank" rel="noopener" class="py-2 hover:text-accent transition-colors">source<span class="sr-only"> code for {{ project.name }}</span> <span aria-hidden="true">↗</span></a>
                <a :href="`${githubUrl}/${project.repo}/releases/latest`" target="_blank" rel="noopener" class="py-2 hover:text-accent transition-colors">download <span class="sr-only">{{ project.name }}</span> <span aria-hidden="true">↗</span></a>
              </div>
            </div>
          </li>
        </ul>
        <a :href="`${githubUrl}?tab=repositories`" target="_blank" rel="noopener" class="inline-block mt-6 py-2 font-mono text-sm text-ink-soft hover:text-accent transition-colors"><span class="text-accent" aria-hidden="true">→</span> all repos on github <span aria-hidden="true">↗</span></a>
      </section>

      <!-- Skills -->
      <section id="skills" class="py-16 scroll-mt-20">
        <p class="font-mono text-ink-muted mb-8"><span class="text-accent">$</span> <span v-scramble>cat stack.json</span></p>
        <pre class="p-6 sm:p-8 rounded-xl border border-ink-border bg-ink-900 font-mono text-sm sm:text-[15px] leading-loose text-ink-soft overflow-x-auto">{<template v-for="(category, i) in skillCategories" :key="category.key">
  <span class="text-syntax-key">"{{ category.key }}"</span>:{{ ' '.repeat(keyWidth - category.key.length) }}[<template v-for="(skill, j) in category.items" :key="skill"><span class="text-syntax-string">"{{ skill }}"</span><template v-if="j < category.items.length - 1">, </template></template>]<template v-if="i < skillCategories.length - 1">,</template></template>
}</pre>
      </section>

      <!-- About -->
      <section id="about" class="py-16 scroll-mt-20">
        <p class="font-mono text-ink-muted mb-8"><span class="text-accent">$</span> <span v-scramble>cat about.md</span></p>
        <div class="grid lg:grid-cols-5 gap-10">
          <div class="lg:col-span-3 space-y-6">
            <p class="text-2xl sm:text-3xl leading-snug sm:leading-9 tracking-tight">
              I turn smart ideas into elegant web applications — for small startups and established teams — with an eye on usability, performance and clean code.
            </p>
            <p class="text-lg text-ink-soft leading-relaxed">
              I love solving real problems and watching ideas become products that people rely on.
            </p>
          </div>
          <ul class="lg:col-span-2 space-y-4 text-ink-soft leading-relaxed">
            <li v-for="point in aboutPoints" :key="point" class="flex gap-3">
              <span class="font-mono text-accent">→</span>{{ point }}
            </li>
          </ul>
        </div>
      </section>

      <!-- Contact -->
      <section id="contact" class="py-16 pb-24 scroll-mt-20">
        <p class="font-mono text-ink-muted mb-8"><span class="text-accent">$</span> <span v-scramble>ping abrar</span></p>
        <div class="rounded-2xl border border-ink-border bg-ink-900 p-8 sm:p-14 flex flex-wrap items-end justify-between gap-8">
          <div class="flex-[1_1_420px]">
            <h2 class="text-4xl sm:text-6xl font-bold leading-none tracking-tight mb-4" v-scramble>Let’s build something.</h2>
            <p class="text-ink-soft text-lg leading-relaxed max-w-xl">Want to work together? I’m always up for new challenges. Send a direct question by email or DM and I’ll reply when I can. No soliciting, please.</p>
          </div>
          <div class="flex flex-wrap gap-3">
            <a href="mailto:abrardw2@gmail.com"
               class="inline-flex items-center min-h-[48px] px-5 rounded-md border border-ink-border font-mono text-sm hover:border-accent hover:text-accent transition-colors">
              email
            </a>
            <a :href="githubUrl" target="_blank" rel="noopener"
               class="inline-flex items-center min-h-[48px] px-5 rounded-md border border-ink-border font-mono text-sm hover:border-accent hover:text-accent transition-colors">
              github
            </a>
            <a href="https://www.linkedin.com/in/abrardw/" target="_blank" rel="noopener"
               class="inline-flex items-center min-h-[48px] px-5 rounded-md border border-ink-border font-mono text-sm hover:border-accent hover:text-accent transition-colors">
              linkedin
            </a>
            <a href="https://www.instagram.com/abrar.codes" target="_blank" rel="noopener"
               class="inline-flex items-center gap-2 min-h-[48px] px-5 rounded-md bg-accent text-ink-950 font-mono text-sm font-semibold hover:brightness-110 transition">
              <svg class="w-4 h-4" fill="currentColor" viewBox="0 0 24 24" aria-hidden="true"><path d="M12 2.163c3.204 0 3.584.012 4.85.07 3.252.148 4.771 1.691 4.919 4.919.058 1.265.069 1.645.069 4.849 0 3.205-.012 3.584-.069 4.849-.149 3.225-1.664 4.771-4.919 4.919-1.266.058-1.644.07-4.85.07-3.204 0-3.584-.012-4.849-.07-3.26-.149-4.771-1.699-4.919-4.92-.058-1.265-.07-1.644-.07-4.849 0-3.204.013-3.583.07-4.849.149-3.227 1.664-4.771 4.919-4.919 1.266-.057 1.645-.069 4.849-.069zM12 0C8.741 0 8.333.014 7.053.072 2.695.272.273 2.69.073 7.052.014 8.333 0 8.741 0 12c0 3.259.014 3.668.072 4.948.2 4.358 2.618 6.78 6.98 6.98C8.333 23.986 8.741 24 12 24c3.259 0 3.668-.014 4.948-.072 4.354-.2 6.782-2.618 6.979-6.98.059-1.28.073-1.689.073-4.948 0-3.259-.014-3.667-.072-4.947-.196-4.354-2.617-6.78-6.979-6.98C15.668.014 15.259 0 12 0zm0 5.838a6.162 6.162 0 100 12.324 6.162 6.162 0 000-12.324zM12 16a4 4 0 110-8 4 4 0 010 8zm6.406-11.845a1.44 1.44 0 100 2.881 1.44 1.44 0 000-2.881z"/></svg>
              @abrar.codes
            </a>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="border-t border-ink-line">
      <div class="max-w-6xl mx-auto px-4 sm:px-6 py-8 flex flex-col sm:flex-row items-center justify-between gap-4 font-mono text-xs text-ink-muted">
        <p>&copy; {{ new Date().getFullYear() }} Abrar Dhalwala</p>
        <p class="text-center">exit 0 — built with Vue + Vite + Tailwind and <a href="https://claude.com/claude-code" target="_blank" rel="noopener" class="text-ink-soft hover:text-accent transition-colors">Claude Code</a></p>
      </div>
    </footer>
  </div>
</template>

<script setup>
import { ref, onMounted, onBeforeUnmount } from 'vue'
import { vScramble } from './effects'

const menuOpen = ref(false)
const menuButton = ref(null)

// Escape closes the mobile menu and returns focus to its toggle
function onKeydown(e) {
  if (e.key === 'Escape' && menuOpen.value) {
    menuOpen.value = false
    menuButton.value?.focus()
  }
}

onMounted(() => window.addEventListener('keydown', onKeydown))
onBeforeUnmount(() => window.removeEventListener('keydown', onKeydown))

const navLinks = [
  { href: '#experience', label: './experience' },
  { href: '#projects', label: './projects' },
  { href: '#skills', label: './stack' },
  { href: '#about', label: './about' },
  { href: '#contact', label: './contact' },
]

const experience = [
  { company: 'MyWhoosh', role: 'Senior Software Engineer', location: 'Abu Dhabi, UAE', period: 'Aug 2022 → now' },
  { company: 'Bacancy Technology', role: 'Senior Software Engineer', location: 'Remote', period: 'Jan 2022 → Jul 2022' },
  { company: 'Aecor Digital', role: 'Senior Software Engineer', location: 'Vadodara, India', period: 'Mar 2020 → Dec 2021' },
  { company: 'Netweb Software Pvt Ltd', role: 'Software Engineer', location: 'Vadodara, India', period: 'Feb 2017 → Mar 2020' },
  { company: 'Pixel Perfection', role: 'Software Engineer', location: 'Vadodara, India', period: 'Aug 2015 → Aug 2016' },
]

const githubUrl = 'https://github.com/AbrarDW'

// The first project gets the full-width card. Images live in public/projects:
// 2:1 for the first, 16:10 for the rest; `whole` fits an odd-shaped image without cropping.
const projects = [
  {
    name: 'LPS',
    repo: 'LPS',
    description: 'Turns your home PC into a VPS host: run Ubuntu servers and deploy web apps on your own hardware, all from a web dashboard.',
    tags: ['Go', 'React', 'Docker'],
    image: { file: 'lps.webp', width: 1920, height: 960, alt: 'LPS dashboard showing a running VPS and two deployed apps' },
  },
  {
    name: 'res-watch',
    repo: 'res-watch',
    description: 'Live CPU, GPU, memory and disk use for every app and process, in 2D and 3D charts. Runs on Linux, macOS and Windows.',
    tags: ['Go', 'WebSocket', 'ECharts'],
    image: { file: 'res-watch.webp', width: 1120, height: 700, alt: 'res-watch charting CPU, memory and disk use for selected processes' },
  },
  {
    name: 'Afterboot',
    repo: 'afterboot',
    description: 'Reopens your apps after a Windows 11 restart and puts their windows back where they were.',
    tags: ['Go', 'Wails', 'Vue'],
    image: { file: 'afterboot.webp', width: 1120, height: 700, alt: 'Afterboot showing a map of saved windows across two screens' },
  },
  {
    name: 'wdgt',
    repo: 'wdgt',
    description: 'A tiny always-on-top CPU, GPU, RAM and battery monitor for Windows 11.',
    tags: ['Go', 'Win32'],
    image: { file: 'wdgt.webp', width: 600, height: 719, whole: true, alt: 'wdgt panel with CPU, GPU, RAM and battery readings' },
  },
  {
    name: 'Windows Disk Peek',
    repo: 'windows-disk-peek',
    description: 'Shows what’s filling up your drives in a private, offline report.',
    tags: ['C#', 'HTML'],
    image: { file: 'windows-disk-peek.webp', width: 1120, height: 700, alt: 'Windows Disk Peek report showing used space per drive and by file type' },
  },
]

const skillCategories = [
  { key: 'languages', items: ['Node', 'PHP', 'Python', 'Go', 'TypeScript', 'JavaScript'] },
  { key: 'frameworks', items: ['NestJS', 'Laravel', 'FastAPI', 'Iris', 'Vue', 'React', 'Next.js'] },
  { key: 'data', items: ['MySQL', 'MongoDB', 'Redis'] },
  { key: 'realtime', items: ['WebSocket', 'RabbitMQ'] },
  { key: 'cloud', items: ['AWS S3', 'AWS Lambda', 'AWS EC2', 'Vercel'] },
  { key: 'tools', items: ['Jest', 'SonarQube', 'Jira', 'GitHub', 'GitLab'] },
]

// Pads keys so the arrays in stack.json line up
const keyWidth = Math.max(...skillCategories.map(c => c.key.length)) + 1

const aboutPoints = [
  'Full-stack apps, from backend services to interactive frontends.',
  'Close collaboration with clients and teams to build solutions that stay intuitive and maintainable.',
  'Diploma in Computer Engineering, M.S. University, Vadodara (2010–2014).',
]
</script>
