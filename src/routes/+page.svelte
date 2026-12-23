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
		IconBriefcase,
		IconSun,
		IconMoon,
		IconBrandWhatsapp,
		IconBrandInstagram,
		IconBrandYoutube,
		IconBrandX,
		IconBrandGithub
	} from '@tabler/icons-svelte';
	import { page } from '$app/state';
	import { Dock, DockIcon } from '#lib/components/ui/dock/index.js';
	import { Badge } from '#lib/components/ui/badge/index.js';
	import {
		Tooltip,
		TooltipContent,
		TooltipProvider,
		TooltipTrigger
	} from '#lib/components/ui/tooltip/index.js';
	import Theme from '#lib/components/Theme.svelte';

	// ── Edit these ───────────────────────────────────────────
	const name = 'Ravi';
	const role = 'Software engineer';
	const email = 'hello@raviraj.xyz';
	const bookingUrl = 'https://cal.com/calravi/30min';
	const whatsappUrl = 'https://api.whatsapp.com/send?phone=919350167284';
	const ctaLabel = "Let's Talk";

	// Replace the # handles with your own
	const socials = [
		{
			label: 'Instagram',
			href: 'https://www.instagram.com/imr.artist',
			icon: IconBrandInstagram,
			color: 'text-brand-instagram'
		},
		{
			label: 'YouTube',
			href: 'https://www.youtube.com/@iMrArtist',
			icon: IconBrandYoutube,
			color: 'text-brand-youtube'
		},
		{ label: 'X', href: 'https://x.com/eravitw', icon: IconBrandX, color: 'text-brand-x' },
		{
			label: 'GitHub',
			href: 'https://github.com/ravixraj',
			icon: IconBrandGithub,
			color: 'text-brand-github'
		},
		{ label: 'WhatsApp', href: whatsappUrl, icon: IconBrandWhatsapp, color: 'text-brand-whatsapp' }
	];

	const skillGroups = [
		{ title: 'Language & runtimes', skills: ['TypeScript', 'Python', 'Bun', 'Node.js'] },
		{ title: 'Frontend', skills: ['React', 'Next.js', 'SvelteKit', 'Tailwind CSS'] },
		{
			title: 'Backend & DB',
			skills: ['Hono', 'Express', 'Drizzle', 'PostgreSQL', 'SQLite', 'Redis']
		},
		{ title: 'DevOps tools', skills: ['Cloudflare', 'Docker', 'Nginx'] }
	];
	// Tech logos for the Work section (Simple Icons CDN)
	const techLogos: Record<string, string> = {
		TypeScript: 'https://cdn.simpleicons.org/typescript/3178C6',
		'React Native': 'https://cdn.simpleicons.org/react/61DAFB',
		React: 'https://cdn.simpleicons.org/react/61DAFB',
		'Next.js': 'https://cdn.simpleicons.org/nextdotjs/000000',
		SvelteKit: 'https://cdn.simpleicons.org/svelte/FF3E00',
		'Tailwind CSS': 'https://cdn.simpleicons.org/tailwindcss/06B6D4',
		Hono: 'https://cdn.simpleicons.org/hono/E36002',
		Express: 'https://cdn.simpleicons.org/express/000000',
		Drizzle: 'https://cdn.simpleicons.org/drizzle/22C55E',
		PostgreSQL: 'https://cdn.simpleicons.org/postgresql/4169E1',
		'Node.js': 'https://cdn.simpleicons.org/nodedotjs/5FA04E',
		Bun: 'https://cdn.simpleicons.org/bun/FBF0DF',
		SQLite: 'https://cdn.simpleicons.org/sqlite/003B57',
		Redis: 'https://cdn.simpleicons.org/redis/FF4438',
		Cloudflare: 'https://cdn.simpleicons.org/cloudflare/F38020',
		Docker: 'https://cdn.simpleicons.org/docker/2496ED',
		Nginx: 'https://cdn.simpleicons.org/nginx/009639',
		Python: 'https://cdn.simpleicons.org/python/3776AB',
	};

	const work = [
		{
			title: 'Founder & developer',
			company: 'Self-employed · Remote',
			role: 'Full Stack AI Engineer',
			period: 'Jan 2026 – now',
			datetime: '2026-01',
			icon: IconRocket,
			href: '#agency',
			points: [
				'Built websites and apps for 5+ clients end to end, from discovery to launch.',
				'Up to 2× conversions through performance, UX and SEO work.'
			],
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
		}
	];

	// ── Agency content ───────────────────────────────────────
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
	<title>Ravi Bhardwaj</title>
	<meta
		name="description"
		content="I build web apps, mobile apps and AI agents. From idea to launch in weeks, not months. Book a free 30-minute call."
	/>
	<meta
		name="keywords"
		content="web developer, mobile app developer, full stack developer, backend developer, sveltekit development, saas developer india, mvp development, ai agents, hire app developer, hire web developer, freelance developer"
	/>
	<meta name="author" content="Ravi Bhardwaj" />
	<meta name="robots" content="index, follow" />
	<link rel="canonical" href="https://raviraj.xyz" />

	<meta property="og:type" content="website" />
	<meta property="og:url" content="https://raviraj.xyz" />
	<meta property="og:title" content="Ravi Bhardwaj | Software Engineer" />
	<meta
		property="og:description"
		content="I build web apps, mobile apps and AI agents. From idea to launch in weeks, not months."
	/>
	<meta property="og:site_name" content="Ravi Bhardwaj" />
	<meta name="twitter:card" content="summary_large_image" />
	<meta name="twitter:creator" content="@eravitw" />
</svelte:head>

{#snippet techIcon(name: string, size = 'size-11')}
	<Tooltip>
		<TooltipTrigger>
			{#snippet child({ props })}
				<span
					{...props}
					class="flex {size} items-center justify-center rounded-md border-2 border-graphite bg-card p-2 shadow-[2px_2px_0_var(--graphite)]"
				>
					<img
						src={techLogos[name]}
						alt={name}
						class="size-full object-contain {name === 'Next.js' || name === 'Express'
							? 'dark:invert'
							: ''}"
						loading="lazy"
					/>
				</span>
			{/snippet}
		</TooltipTrigger>
		<TooltipContent>{name}</TooltipContent>
	</Tooltip>
{/snippet}

{#snippet dockLink(href: string, label: string, Icon: typeof IconBriefcase, active = false)}
	<Tooltip>
		<TooltipTrigger>
			{#snippet child({ props })}
				<DockIcon>
					<a
						{...props}
						{href}
						aria-label={label}
						aria-current={active ? 'page' : undefined}
						target={href.startsWith('http') ? '_blank' : undefined}
						rel={href.startsWith('http') ? 'noopener noreferrer' : undefined}
						class="grid size-full place-items-center rounded-full transition-colors {active
							? 'bg-primary text-primary-foreground'
							: 'text-card-foreground hover:bg-accent hover:text-primary'}"
					>
						<Icon class="size-5" />
					</a>
				</DockIcon>
			{/snippet}
		</TooltipTrigger>
		<TooltipContent side="top">{label}</TooltipContent>
	</Tooltip>
{/snippet}

<TooltipProvider delayDuration={200}>
<!-- Pencil wobble filter used by .sketch borders -->
<svg width="0" height="0" class="absolute" aria-hidden="true" focusable="false">
	<filter id="rough" x="-5%" y="-5%" width="110%" height="110%">
		<feTurbulence type="fractalNoise" baseFrequency="0.025" numOctaves="2" seed="4" result="n" />
		<feDisplacementMap in="SourceGraphic" in2="n" scale="2.5" />
	</filter>
</svg>

<main class="mx-auto flex min-h-[100dvh] max-w-4xl flex-col gap-14 px-4 pt-10 pb-32 sm:gap-16 sm:px-6 sm:pt-12">
	<!-- ───────── Hero ───────── -->
	<section id="hero">
		<div class="flex items-center justify-between gap-4 sm:gap-8">
			<div class="flex flex-1 flex-col space-y-1.5">
				<h1
					class="text-3xl leading-tight font-bold tracking-tight sm:text-5xl xl:text-6xl/none"
				>
					Hi, I'm {name}
				</h1>
				<p class="text-sm font-medium text-muted-foreground sm:text-base">{role}</p>
			</div>

			<span
				class="relative flex size-24 shrink-0 overflow-hidden rounded-md border-2 border-graphite bg-card shadow-[3px_3px_0_var(--graphite)] sm:size-32"
			>
				<img
					src="/ravi.jpg"
					alt="Portrait of {name}"
					class="aspect-square h-full w-full object-cover"
					width="144"
					height="144"
				/>
			</span>
		</div>
	</section>

	<!-- ───────── About ───────── -->
	<section id="about" class="space-y-8">
		<div class="space-y-2">
			<span class="hand block text-2xl leading-none sm:text-3xl">the person behind the code</span>
			<h2 class="text-2xl font-bold tracking-tight sm:text-3xl">About</h2>
		</div>
		<div class="max-w-prose space-y-4 text-pretty font-sans text-base leading-7 text-muted-foreground">
			<p>
				I’m a self-taught developer. I learned by building, reading engineering blogs and
				learning from people around me.
			</p>
			<p>
				I mainly work with
				<span class="rounded bg-muted px-1 underline decoration-graphite/50 underline-offset-4"
					>TypeScript and Python</span
				>
				on a daily basis, and I'm exploring the AI field while staying comfortable owning the entire stack.
			</p>
			<p>Outside of coding, I enjoy cooking, traveling, painting, and gaming.</p>
		</div>

		<div class="flex flex-wrap items-center gap-3 pt-1">
			<a href="mailto:{email}" class="btn btn-ghost">
				<IconMail class="size-4" />
				{email}
			</a>
			{#each socials as { label, href, icon: Icon, color } (label)}
				<Tooltip>
					<TooltipTrigger>
						{#snippet child({ props })}
							<a
								{...props}
								{href}
								target="_blank"
								rel="noopener noreferrer"
								aria-label={label}
								class="sketch flex size-11 items-center justify-center transition-transform hover:-translate-y-0.5 {color}"
							>
								<Icon class="size-5" />
							</a>
						{/snippet}
					</TooltipTrigger>
					<TooltipContent side="top">{label}</TooltipContent>
				</Tooltip>
			{/each}
		</div>
		<p class="pencil" style="margin-left: 0; margin-top: 1rem;">I reply within 24 hours</p>
	</section>

	<!-- ───────── Work Experience ───────── -->
	<section id="work" class="space-y-8">
		<div class="space-y-2">
			<span class="hand block text-2xl leading-none sm:text-3xl">where I've been</span>
			<h2 class="text-2xl font-bold tracking-tight sm:text-3xl">Work Experience</h2>
		</div>

		<div class="flex min-h-0 flex-col gap-y-4">
			{#each work as item (item.title)}
				<a href={item.href} class="sketch block p-5 sm:p-7">
					<div class="flex">
						<div class="flex-none">
							<span
								class="flex size-12 items-center justify-center rounded-md border-2 border-graphite bg-muted text-primary"
							>
								<item.icon class="size-5" />
							</span>
						</div>
						<div class="ml-4 flex flex-1 flex-col">
							<div class="flex flex-col">
								<div class="flex items-start justify-between gap-x-4 text-base">
									<h3 class="font-semibold leading-snug sm:text-lg">
										{item.title}
									</h3>
									<time
										datetime={item.datetime}
										class="shrink-0 text-right text-xs leading-relaxed font-medium text-muted-foreground tabular-nums sm:text-sm"
									>
										{item.period}
									</time>
								</div>
									<div class="mt-1 text-sm leading-relaxed text-muted-foreground">
									{item.role} · {item.company}
								</div>
							</div>
								<ul class="mt-3 list-disc space-y-2 pl-4 text-sm leading-6 text-muted-foreground">
								{#each item.points as point (point)}
									<li>{point}</li>
								{/each}
							</ul>
							<div class="mt-4 flex flex-wrap items-center gap-2">
								{#each item.tech as t (t)}
									<Badge
										variant="outline"
										class="h-6 rounded-[7px_5px_8px_6px/5px_8px_6px_7px] border-graphite bg-card text-card-foreground shadow-[2px_2px_0_var(--graphite)]"
									>
										{t}
									</Badge>
								{/each}
							</div>
						</div>
					</div>
				</a>
			{/each}
		</div>
		<p class="pencil" style="margin: 0.25rem 0 0 auto;">learning by building</p>
	</section>

	<!-- ───────── Skills ───────── -->
	<section id="skills" class="space-y-8">
		<div class="space-y-2">
			<span class="hand block text-2xl leading-none sm:text-3xl">my toolkit</span>
			<h2 class="text-2xl font-bold tracking-tight sm:text-3xl">Skills</h2>
		</div>
		<div class="grid gap-4 sm:grid-cols-2 sm:gap-5">
			{#each skillGroups as group (group.title)}
				<div class="sketch space-y-4 p-5 sm:p-6">
					<h3 class="hand text-xl leading-tight font-semibold sm:text-2xl">{group.title}</h3>
					<div class="flex flex-wrap gap-2.5">
						{#each group.skills as skill (skill)}
							{@render techIcon(skill)}
						{/each}
					</div>
				</div>
			{/each}
		</div>
		<p class="pencil" style="margin: 0.25rem 0 0 auto;">always curious, always learning</p>
	</section>

	<!-- ───────── Agency (all agency-related content) ───────── -->
	<section id="agency" class="space-y-16">
		<div class="space-y-8">
			<div class="flex flex-col items-center gap-3 text-center">
				<span class="hand text-2xl leading-none sm:text-3xl">the agency side</span>
				<p class="max-w-3xl text-center text-3xl leading-tight font-bold tracking-tight sm:text-4xl lg:text-5xl">
					I&#32;
					<span class="relative inline-block text-left align-baseline text-primary">
						{#each words as w, i (w)}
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
				</p>
				<p class="max-w-xl text-base leading-7 text-muted-foreground">
					End-to-end development, I handle all of it myself.
				</p>
			</div>

			<h2 class="pencil pencil-down" style="font-size: 2rem;">What I Provide</h2>

			<div class="grid gap-6 md:grid-cols-3">
				{#each services as s (s.title)}
					<div class="sketch flex flex-col gap-5 p-5 sm:p-6">
						<div class="relative flex h-32 items-center justify-center rounded-lg bg-muted/60 sm:h-36">
							{#each s.icons as Icon, i (i)}
								<span
									class="absolute flex size-12 items-center justify-center rounded-lg border-2 border-graphite bg-card shadow-[2px_2px_0_var(--graphite)] {i ===
									0
										? '-translate-x-8 -translate-y-1 -rotate-6 text-primary'
										: 'translate-x-8 translate-y-3 rotate-6 text-muted-foreground'}"
								>
									<Icon class="size-5" />
								</span>
							{/each}
						</div>
						<div>
							<h3 class="text-lg font-semibold">{s.title}</h3>
							<p class="mt-1 text-sm leading-relaxed text-muted-foreground">
								{s.description}
							</p>
						</div>
					</div>
				{/each}
			</div>
		</div>

		<div class="space-y-8">
				<div class="flex flex-col items-center gap-3 text-center">
					<span class="hand text-2xl leading-none sm:text-3xl">a real sequence</span>
				<h2 class="text-2xl font-bold tracking-tight sm:text-3xl">How I work</h2>
				<p class="max-w-xl text-base leading-7 text-muted-foreground">
					Four steps from first call to launch.
				</p>
			</div>

			<ol class="grid gap-10 md:grid-cols-2 lg:grid-cols-4">
				{#each steps as step, i (step.title)}
					<li class="flex flex-col items-center gap-2 text-center">
						<span
							class="hand flex size-12 items-center justify-center rounded-full border-2 border-dashed border-graphite text-4xl leading-none text-foreground"
						>
							{i + 1}
						</span>
						<h3 class="mt-2 text-base font-semibold leading-snug sm:text-lg">{step.title}</h3>
						<p class="text-sm leading-6 text-muted-foreground">{step.text}</p>
						{#if step.note}
							<p class="pencil" style="margin: 0.55rem auto 0;">{step.note}</p>
						{/if}
					</li>
				{/each}
			</ol>
		</div>

		<div
			class="sketch flex flex-col items-start gap-5 p-6 sm:p-8 md:flex-row md:items-center md:justify-between"
		>
			<h2 class="text-2xl font-bold tracking-tight sm:text-3xl">
				Let’s turn your idea into a product.
			</h2>
			<div class="flex flex-col items-start gap-2 md:items-end">
				<div class="flex flex-wrap gap-3">
					<a
						href={bookingUrl}
						target="_blank"
						rel="noopener noreferrer"
						class="btn btn-primary"
					>
						<IconVideo class="size-4" />
						{ctaLabel}
					</a>
					<a
						href={whatsappUrl}
						target="_blank"
						rel="noopener noreferrer"
						class="btn bg-brand-whatsapp text-brand-whatsapp-foreground"
					>
						<IconBrandWhatsapp class="size-4" />
						WhatsApp
					</a>
				</div>
				<p class="pencil" style="margin: 0.15rem 0 0 auto;">
					free 30-min call, no pressure
				</p>
			</div>
		</div>
	</section>
</main>

<!-- ───────── Dock ───────── -->
<div class="pointer-events-none fixed inset-x-0 bottom-4 z-50 flex justify-center px-4">
	<div class="pointer-events-auto max-w-full">
		<Dock
			aria-label="App navigation"
			class="border-graphite shadow-[3px_3px_0_var(--graphite)]"
			iconSize={44}
		>
			{@render dockLink('#agency', 'Agency', IconBriefcase, page.url.hash === '#agency')}
			{@render dockLink('mailto:' + email, 'Mail', IconMail)}
			{@render dockLink(bookingUrl, "Let's Talk", IconVideo)}
			<Tooltip>
				<TooltipTrigger>
					{#snippet child({ props })}
						<DockIcon>
							<Theme
								{...props}
								variant="ghost"
								class="size-full rounded-full text-card-foreground hover:bg-accent hover:text-primary"
							>
								<IconSun size={20} class="dark:hidden" />
								<IconMoon size={20} class="hidden dark:block" />
							</Theme>
						</DockIcon>
					{/snippet}
				</TooltipTrigger>
				<TooltipContent side="top">Theme</TooltipContent>
			</Tooltip>
		</Dock>
	</div>
</div>
</TooltipProvider>
