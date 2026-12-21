<script lang="ts">
	import {
		IconMail,
		IconVideo,
		IconWorld,
		IconDeviceMobile,
		IconRocket,
		IconCode,
		IconServer,
		IconRobot,
		IconMenu2,
		IconX,
		IconBrandWhatsapp,
		IconBrandInstagram,
		IconBrandYoutube,
		IconBrandX,
		IconBrandGithub
	} from '@tabler/icons-svelte';
	import Theme from '#lib/components/Theme.svelte';

	// ── Edit these ───────────────────────────────────────────
	const name = 'Ravi Raj';
	const role = 'Software engineer';
	const email = 'hello@raviraj.xyz';
	const bookingUrl = 'https://cal.com/calravi/30min';
	const whatsappUrl = 'https://api.whatsapp.com/send?phone=919350167284';
	const ctaLabel = 'Book a free call';

	const navLinks = [
		{ label: 'Services', href: '#services' },
		{ label: 'Process', href: '#process' },
		{ label: 'About', href: '#about' }
	];

	// Replace the # handles with your own
	const socials = [
		{ label: 'Instagram', href: 'https://www.instagram.com/imr.artist', icon: IconBrandInstagram },
		{ label: 'YouTube', href: 'https://www.youtube.com/@iMrArtist', icon: IconBrandYoutube },
		{ label: 'X', href: 'https://x.com/eravitw', icon: IconBrandX },
		{ label: 'GitHub', href: 'https://github.com/ravixraj', icon: IconBrandGithub }
	];

	const services = [
		{
			icons: [IconWorld, IconDeviceMobile],
			title: 'Web & mobile',
			description: 'I build fast, polished web and mobile apps that people enjoy using.'
		},
		{
			icons: [IconRocket, IconCode],
			title: 'SaaS & MVPs',
			description: 'I take your idea from sketch to live product in weeks, not months.'
		},
		{
			icons: [IconServer, IconRobot],
			title: 'Backend & AI',
			description: 'I build secure APIs and AI agents that keep working while you sleep.'
		}
	];

	// Tech logos for the Experience section (Simple Icons CDN)
	const techLogos: Record<string, string> = {
		TypeScript: 'https://cdn.simpleicons.org/typescript/3178C6',
		'React Native': 'https://cdn.simpleicons.org/react/61DAFB',
		React: 'https://cdn.simpleicons.org/react/61DAFB',
		SvelteKit: 'https://cdn.simpleicons.org/svelte/FF3E00',
		'Tailwind CSS': 'https://cdn.simpleicons.org/tailwindcss/06B6D4',
		Hono: 'https://cdn.simpleicons.org/hono/E36002',
		Drizzle: 'https://cdn.simpleicons.org/drizzle/22C55E',
		PostgreSQL: 'https://cdn.simpleicons.org/postgresql/4169E1',
		'Node.js': 'https://cdn.simpleicons.org/nodedotjs/5FA04E',
		Bun: 'https://cdn.simpleicons.org/bun/FBF0DF',
		SQLite: 'https://cdn.simpleicons.org/sqlite/003B57',
		Cloudflare: 'https://cdn.simpleicons.org/cloudflare/F38020',
		Docker: 'https://cdn.simpleicons.org/docker/2496ED',
		Nginx: 'https://cdn.simpleicons.org/nginx/009639'
	};

	const steps = [
		{
			title: 'Idea',
			text: 'A free 30-minute call. Share your idea and goals, and I’ll map out what it takes.',
			note: 'bring a rough idea'
		},
		{
			title: 'Design & plan',
			text: 'I sketch the wireframes and plan the architecture in a few days.',
			note: ''
		},
		{
			title: 'Build & grow',
			text: 'I work in weekly sprints, and you see working code every Friday.',
			note: 'every Friday'
		},
		{
			title: 'Launch & support',
			text: 'I deploy it and give you 30 days of free support.',
			note: ''
		}
	];

	const journey = [
		{
			title: 'Founder & developer',
			company: 'Self-employed · Remote',
			period: 'Jan 2026 – now',
			datetime: '2026-01',
			text: 'Built websites and apps for 5+ clients end to end, from discovery to launch. Up to 2× conversions through performance, UX and SEO work.',
			tech: [
				'TypeScript',
				'React Native',
				'SvelteKit',
				'Tailwind CSS',
				'Hono',
				'Drizzle',
				'PostgreSQL',
				'Node.js',
				'SQLite',
				'Cloudflare'
			]
		},
		{
			title: 'Full-stack developer',
			company: 'Freelance · Remote',
			period: 'Sep – Oct 2025',
			datetime: '2025-09',
			text: 'Shipped 2 production SaaS apps, from database design to deployed UI.',
			tech: ['TypeScript', 'React', 'Bun', 'Hono', 'PostgreSQL', 'Docker', 'Nginx']
		}
	];

	let menuOpen = $state(false);
	const closeMenu = () => (menuOpen = false);

	// Rotating verb in the hero (stays still for reduced-motion users)
	const words = ['design', 'build', 'launch'];
	let wordIndex = $state(0);

	$effect(() => {
		if (window.matchMedia('(prefers-reduced-motion: reduce)').matches) return;
		const id = setInterval(() => (wordIndex = (wordIndex + 1) % words.length), 2000);
		return () => clearInterval(id);
	});
</script>

<svelte:head>
	<title>Ravi Raj | Web, Mobile & AI Agent Developer</title>
	<meta
		name="description"
		content="I build web apps, mobile apps and AI agents. From idea to launch in weeks, not months. Book a free 30-minute call."
	/>
	<meta
		name="keywords"
		content="web developer, mobile app developer, sveltekit development, saas developer india, mvp development, ai agents, hire app developer, freelance developer"
	/>
	<meta name="author" content="Ravi Raj" />
	<meta name="robots" content="index, follow" />
	<link rel="canonical" href="https://agency.raviraj.xyz" />

	<meta property="og:type" content="website" />
	<meta property="og:url" content="https://agency.raviraj.xyz" />
	<meta property="og:title" content="Ravi Raj | Web, Mobile & AI Agent Developer" />
	<meta
		property="og:description"
		content="I build web apps, mobile apps and AI agents. From idea to launch in weeks."
	/>
	<meta property="og:site_name" content="Ravi Raj" />
	<!-- Add a 1200×630 image at /static/og-image.png, then uncomment -->
	<!-- <meta property="og:image" content="https://agency.raviraj.xyz/og-image.png" /> -->
	<meta name="twitter:card" content="summary_large_image" />
	<meta name="twitter:creator" content="@eravitw" />
</svelte:head>

<!-- Pencil wobble filter used by .sketch borders -->
<svg width="0" height="0" class="absolute" aria-hidden="true" focusable="false">
	<filter id="rough" x="-5%" y="-5%" width="110%" height="110%">
		<feTurbulence type="fractalNoise" baseFrequency="0.025" numOctaves="2" seed="4" result="n" />
		<feDisplacementMap in="SourceGraphic" in2="n" scale="2.5" />
	</filter>
</svg>

<!-- ───────── Header ───────── -->
<header class="sticky top-0 z-50 border-b border-border bg-background/90 backdrop-blur">
	<nav
		aria-label="Main navigation"
		class="mx-auto flex h-16 max-w-6xl items-center justify-between px-4 sm:px-6 lg:px-8"
	>
		<a href="/" class="hand text-3xl leading-none text-foreground" onclick={closeMenu}>
			{name}
		</a>

		<ul class="hidden items-center gap-1 md:flex">
			{#each navLinks as link}
				<li>
					<a
						href={link.href}
						class="rounded-md px-3 py-2 text-sm font-medium text-muted-foreground transition-colors hover:text-foreground"
					>
						{link.label}
					</a>
				</li>
			{/each}
		</ul>

		<div class="hidden items-center gap-3 md:flex">
			<Theme />
			<a href={bookingUrl} target="_blank" rel="noopener noreferrer" class="btn btn-primary">
				<IconVideo class="size-4" />
				{ctaLabel}
			</a>
		</div>

		<div class="flex items-center gap-2 md:hidden">
			<Theme />
			<button
				type="button"
				class="flex size-9 items-center justify-center rounded-md hover:bg-accent"
				aria-label={menuOpen ? 'Close menu' : 'Open menu'}
				aria-expanded={menuOpen}
				onclick={() => (menuOpen = !menuOpen)}
			>
				{#if menuOpen}<IconX class="size-5" />{:else}<IconMenu2 class="size-5" />{/if}
			</button>
		</div>
	</nav>

	{#if menuOpen}
		<div class="border-t border-border bg-background px-4 py-3 md:hidden">
			<ul class="flex flex-col">
				{#each navLinks as link}
					<li>
						<a
							href={link.href}
							onclick={closeMenu}
							class="block rounded-md px-3 py-2.5 text-sm font-medium text-muted-foreground hover:bg-accent hover:text-foreground"
						>
							{link.label}
						</a>
					</li>
				{/each}
			</ul>
			<a
				href={bookingUrl}
				target="_blank"
				rel="noopener noreferrer"
				onclick={closeMenu}
				class="btn btn-primary mt-3 w-full"
			>
				<IconVideo class="size-4" />
				{ctaLabel}
			</a>
		</div>
	{/if}
</header>

<main>
	<!-- ───────── Hero ───────── -->
	<section
		id="top"
		class="mx-auto flex max-w-6xl flex-col items-center px-4 pt-20 pb-20 text-center sm:px-6 md:pt-28 md:pb-28 lg:px-8"
	>
		<h1 class="max-w-4xl text-3xl leading-[1.12] font-bold tracking-tight text-balance md:text-5xl">
			<span class="sr-only">I design, build and launch web, apps and AI agents.</span>
			<span aria-hidden="true">
				I&#32;
				<span class="relative inline-block text-left align-baseline text-primary">
					{#each words as w, i}
						<span
							class="whitespace-nowrap transition-all duration-500 ease-out motion-reduce:transition-none {i ===
							wordIndex
								? 'relative translate-y-0 opacity-100'
								: i === (wordIndex + words.length - 1) % words.length
									? 'absolute top-0 left-0 -translate-y-3 opacity-0'
									: 'absolute top-0 left-0 translate-y-3 opacity-0'}"
						>
							{w}
						</span>
					{/each}
				</span>
				&#32;web, apps and&#32;
				<span class="relative inline-block whitespace-nowrap">
					AI agents.
					<svg
						class="scribble pointer-events-none absolute -bottom-2 left-0 h-3 w-full text-primary"
						viewBox="0 0 200 12"
						preserveAspectRatio="none"
						fill="none"
						stroke="currentColor"
						stroke-width="3"
						stroke-linecap="round"
						aria-hidden="true"
					>
						<path d="M3 8 C 40 2, 80 11, 120 5 S 180 3, 197 7" />
					</svg>
				</span>
			</span>
		</h1>

		<div class="mt-10 flex flex-col items-center">
			<div class="flex flex-wrap justify-center gap-4">
				<a href={bookingUrl} target="_blank" rel="noopener noreferrer" class="btn btn-primary">
					<IconVideo class="size-4" />
					{ctaLabel}
				</a>
				<a href="#process" class="btn btn-ghost">See how I work</a>
			</div>
			<p class="pencil" style="margin: 1rem auto 0;">free 30-min call, no pressure</p>
		</div>
	</section>

	<!-- ───────── Services ───────── -->
	<section id="services" class="mx-auto max-w-6xl px-4 py-16 sm:px-6 md:py-20 lg:px-8">
		<h2 class="text-center text-3xl font-bold tracking-tight md:text-4xl">What I Provide</h2>
		<p class="mx-auto mt-2 max-w-xl text-center text-muted-foreground">
			End-to-end development, I handle all of it myself.
		</p>

		<div class="mt-8 grid gap-6 md:grid-cols-3">
			{#each services as s (s.title)}
				<div class="sketch flex flex-col gap-5 p-6">
					<!-- two icon tiles, slightly shifted and tilted like photos on a desk -->
					<div class="relative flex h-36 items-center justify-center rounded-lg bg-muted/60">
						{#each s.icons as Icon, i}
							<span
								class="absolute flex size-16 items-center justify-center rounded-xl border-2 border-graphite bg-card shadow-[3px_3px_0_var(--graphite)] {i ===
								0
									? '-translate-x-8 -translate-y-1 -rotate-6 text-primary'
									: 'translate-x-8 translate-y-3 rotate-6 text-muted-foreground'}"
							>
								<Icon class="size-7" />
							</span>
						{/each}
					</div>
					<div>
						<h3 class="text-lg font-semibold">{s.title}</h3>
						<p class="mt-1 text-sm leading-relaxed text-muted-foreground">{s.description}</p>
					</div>
				</div>
			{/each}
		</div>
	</section>

	<!-- ───────── Process (a real sequence, so numbered) ───────── -->
	<section id="process" class="mx-auto max-w-6xl px-4 py-16 sm:px-6 md:py-20 lg:px-8">
		<h2 class="text-center text-3xl font-bold tracking-tight md:text-4xl">How I work</h2>
		<p class="mx-auto mt-2 max-w-xl text-center text-muted-foreground">
			Four steps from first call to launch.
		</p>

		<ol class="mt-10 grid gap-6 md:grid-cols-2 lg:grid-cols-4">
			{#each steps as step, i (step.title)}
				<li class="flex flex-col items-center gap-2 text-center">
					<span
						class="hand flex size-12 items-center justify-center rounded-full border-2 border-dashed border-graphite text-3xl leading-none text-foreground"
					>
						{i + 1}
					</span>
					<h3 class="mt-2 text-lg font-semibold">{step.title}</h3>
					<p class="text-sm leading-relaxed text-muted-foreground">{step.text}</p>
					{#if step.note}<p class="pencil" style="margin: 0.55rem auto 0;">{step.note}</p>{/if}
				</li>
			{/each}
		</ol>
	</section>

	<!-- ───────── About ───────── -->
	<section id="about" class="mx-auto max-w-6xl px-4 py-16 sm:px-6 md:py-20 lg:px-8">
		<div class="grid gap-10 md:grid-cols-2 md:gap-14">
			<div>
				<div class="flex items-center gap-4">
					<img
						src="/ravi.jpg"
						alt="Portrait of {name}"
						class="size-20 -rotate-2 rounded-lg border-2 border-graphite object-cover"
						width="80"
						height="80"
					/>
					<div>
						<h2 class="text-2xl font-bold tracking-tight md:text-3xl">{name}</h2>
						<p class="text-sm text-muted-foreground">{role}</p>
					</div>
				</div>

				<div class="mt-6 max-w-prose space-y-3 leading-relaxed text-muted-foreground">
					<p>
						I’m a self-taught developer. I learned by building, reading engineering blogs and
						learning from people around me.
					</p>
					<p>
						I mainly work with
						<span class="rounded bg-muted px-1 underline decoration-gray-400/50 underline-offset-4"
							>TypeScript, Python or Rust</span
						>
						on a daily basis, and I'm comfortable owning the entire stack.
					</p>
					<p>Outside of coding, I enjoy cooking, traveling, painting, and gaming.</p>
				</div>

				<h3 class="hand mt-10 text-2xl text-foreground">Say hi</h3>
				<div class="mt-2 flex flex-wrap gap-3">
					<a href="mailto:{email}" class="btn btn-ghost">
						<IconMail class="size-4" />
						{email}
					</a>
				</div>

				<ul class="mt-5 flex flex-wrap gap-2.5">
					{#each socials as { label, href, icon: Icon }}
						<li>
							<a
								{href}
								target="_blank"
								rel="noopener noreferrer"
								aria-label={label}
								class="sketch flex size-11 items-center justify-center text-muted-foreground transition-transform hover:-translate-y-0.5 hover:text-primary"
							>
								<Icon class="size-5" />
							</a>
						</li>
					{/each}
				</ul>
				<p class="pencil" style="margin-left: 0; margin-top: 1rem;">I reply within 24 hours</p>
			</div>

			<div>
				<h3 class="text-2xl font-bold tracking-tight md:text-3xl">Experience</h3>
				<ol class="mt-6 space-y-8 border-l border-dashed border-graphite pl-6">
					{#each journey as item (item.title)}
						<li class="relative">
							<span
								class="absolute top-2 left-[-1.9rem] size-2.5 rounded-full bg-primary ring-4 ring-background"
							></span>
							<div class="flex flex-col gap-0.5 sm:flex-row sm:items-baseline sm:justify-between">
								<h4 class="font-semibold">{item.title}</h4>
								<time datetime={item.datetime} class="text-sm text-muted-foreground">
									{item.period}
								</time>
							</div>
							<p class="text-sm text-muted-foreground">{item.company}</p>
							<p class="mt-2 text-sm leading-relaxed text-muted-foreground">{item.text}</p>
							<div class="mt-3 flex flex-wrap items-center gap-2">
								{#each item.tech as t}
									{#if techLogos[t]}
										<img
											src={techLogos[t]}
											alt={t}
											title={t}
											class="size-6 rounded-md border border-border bg-background p-1"
											loading="lazy"
										/>
									{:else}
										<span class="chip">{t}</span>
									{/if}
								{/each}
							</div>
						</li>
					{/each}
				</ol>
			</div>
		</div>
	</section>
</main>

<section
	aria-label="Get started"
	class="mx-auto max-w-6xl px-4 pt-0 pb-16 sm:px-6 md:pb-20 lg:px-8"
>
	<div
		class="sketch flex flex-col items-start gap-5 p-8 md:flex-row md:items-center md:justify-between"
	>
		<h2 class="text-2xl font-bold tracking-tight md:text-3xl">
			Let’s turn your idea into a product.
		</h2>
		<div class="flex flex-wrap gap-3">
			<a href={bookingUrl} target="_blank" rel="noopener noreferrer" class="btn btn-ghost">
				<IconVideo class="size-4" />
				{ctaLabel}
			</a>
			<a href={whatsappUrl} target="_blank" rel="noopener noreferrer" class="btn btn-ghost">
				<IconBrandWhatsapp class="size-4" />
				WhatsApp
			</a>
		</div>
	</div>
</section>
