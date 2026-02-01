<script lang="ts">
	import './layout.css';
	import favicon from '$lib/assets/favicon.png';
	import { BookOpen, ClipboardCheck, LayoutGrid, HomeIcon, ChevronDown } from '@lucide/svelte';
	import { page } from '$app/state';
	import { lastUpdated } from '$lib';
	import { goto } from '$app/navigation';

	let { children } = $props();

	let lecturesToggle = $state(false);
	let manualOverride = $state(null as null | boolean);
	let moduleDropdownOpen = $state(false);

	const modules = [
		{ href: '/', label: 'SDD Revision', id: 'sdd' },
		{ href: '/algorithms2/', label: 'Algorithms 2', id: 'algorithms2' },
		{ href: '/databases/', label: 'Databases', id: 'databases' },
		{ href: '/networks/', label: 'Networks', id: 'networks' },
		{ href: '/web-dev/', label: 'Web Development', id: 'webdev' }
	];

	// Determine current module based on path
	const currentModule = $derived(() => {
		const path = page.url.pathname;
		const found = modules.find((m) => m.href !== '/' && path.startsWith(m.href));
		return found || modules[0];
	});

	function toggleLectures() {
		manualOverride = !lecturesToggle;
		lecturesToggle = !lecturesToggle;
		// navigate to lectures if not already there
		if (manualOverride && !page.url.pathname.startsWith('/lectures')) {
			goto('/lectures');
		}
	}

	const categories = [
		{ href: '/lectures', label: 'Lectures', icon: BookOpen, id: 'lectures' },
		{ href: '/quizzes', label: 'Quizzes', icon: ClipboardCheck, id: 'quizzes' },
		{ href: '/tools', label: 'Tools', icon: LayoutGrid, id: 'tools' }
	];

	const weeks = [
		{ href: '/lectures/week1', label: 'Week 1: Introduction' },
		{ href: '/lectures/week2', label: 'Week 2: Module Coupling and Cohesion' },
		{ href: '/lectures/week3', label: 'Week 3: Software Testing' },
		{ href: '/lectures/week4', label: 'Week 4: Web Testing with JavaScript' },
		{ href: '/lectures/week5', label: 'Week 5: User Testing' },
		{ href: '/lectures/week6', label: 'Week 6: Version Control Systems' },
		{ href: '/lectures/week7', label: 'Week 7: Robust and Secure Programming' },
		{ href: '/lectures/week8', label: 'Week 8: Usability Testing' },
		{ href: '/lectures/week9', label: 'Week 9: Comprehensive Revision' },
		{ href: '/lectures/week10', label: 'Week 10: Final Lecture & Exam Prep' }
	];

	$effect(() => {
		const isLectureWeek = weeks.some((w) => page.url.pathname.startsWith(w.href)) || page.url.pathname === '/lectures';

		if (isLectureWeek) {
			if (manualOverride === null) {
				lecturesToggle = true;
			} else {
				lecturesToggle = manualOverride;
			}
		} else {
			lecturesToggle = false;
			manualOverride = null;
		}
	});
</script>

<svelte:head>
	<link rel="icon" href={favicon} />
</svelte:head>

<div class="flex h-screen w-full bg-slate-900">
	<aside class="kraft hidden w-72 shrink-0 flex-col border-r border-slate-800 bg-slate-900 text-slate-200 shadow-xl md:flex">
		<!-- Logo/Brand Header with Module Dropdown -->
		<div class="relative border-b border-slate-800/30 px-4 py-3">
			<button
				onclick={() => (moduleDropdownOpen = !moduleDropdownOpen)}
				onblur={() => setTimeout(() => (moduleDropdownOpen = false), 150)}
				class="paper-card paper-btn-hover group flex w-full cursor-pointer items-center gap-3 px-3 py-2.5 transition-all duration-200"
			>
				<div class="flex h-10 w-10 shrink-0 items-center justify-center rounded-xl border border-slate-700 bg-gradient-to-br from-slate-700 via-slate-800 to-slate-900 shadow-sm">
					<BookOpen class="h-5 w-5 text-white" />
				</div>
				<div class="paper-ink flex-1 text-left">
					<p class="text-[10px] font-semibold uppercase tracking-wider text-slate-400/80">Current Module</p>
					<p class="font-bold text-white">{currentModule().label}</p>
				</div>
				<div class="flex h-7 w-7 items-center justify-center rounded-lg border border-slate-700 bg-slate-800 transition-colors">
					<ChevronDown class={`h-4 w-4 text-slate-300 transition-transform duration-200 ${moduleDropdownOpen ? 'rotate-180' : ''}`} />
				</div>
			</button>

			{#if moduleDropdownOpen}
				<div class="paper-card absolute left-4 right-4 top-[80px] z-50 overflow-hidden rounded-xl">
					<div class="stitch-top"></div>
					<div class="px-4 py-3">
						<p class="text-[10px] font-bold uppercase tracking-wider text-slate-400/80">Switch Module</p>
					</div>
					<div class="p-2">
						{#each modules as mod}
							<a
								href={mod.href}
								class={`group/item flex items-center gap-3 rounded-lg px-3 py-2.5 text-sm font-semibold transition-all duration-150 ${
									currentModule().id === mod.id ? 'border-2 border-slate-600 bg-slate-800 text-white shadow-sm' : 'paper-ink border-2 border-transparent hover:bg-slate-800/60'
								}`}
							>
								<div
									class={`flex h-7 w-7 items-center justify-center rounded-lg text-xs font-bold ${currentModule().id === mod.id ? 'bg-slate-800 text-white' : 'border border-slate-700 bg-slate-700/80 text-slate-300'}`}
								>
									{mod.label.charAt(0)}
								</div>
								<span class="paper-ink flex-1">{mod.label}</span>
								{#if currentModule().id === mod.id}
									<svg class="h-4 w-4 text-white" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2.5">
										<path stroke-linecap="round" stroke-linejoin="round" d="M5 13l4 4L19 7" />
									</svg>
								{/if}
							</a>
						{/each}
					</div>
				</div>
			{/if}
		</div>

		<nav class="flex-1 space-y-1 overflow-y-auto px-3 py-4">
			<!-- Homepage -->
			<a
				href="/"
				class={`group flex items-center gap-3 rounded-lg px-3 py-2.5 text-sm font-semibold transition-all duration-150
			${page.url.pathname === '/' ? 'bg-slate-800 text-white shadow-md' : 'text-slate-300 hover:bg-slate-800'}`}
			>
				<HomeIcon class={`h-5 w-5 shrink-0 ${page.url.pathname === '/' ? 'text-white' : 'text-slate-300 group-hover:text-white'}`} />
				<span>Home</span>
			</a>

			<div class="pb-1 pt-4">
				<p class="px-3 text-[11px] font-bold uppercase tracking-wider text-slate-400">Main Menu</p>
			</div>

			<!-- Lectures -->
			<details class="group" open={lecturesToggle}>
				<summary
					onclick={(e) => {
						e.preventDefault();
						toggleLectures();
					}}
					class={`flex cursor-pointer list-none items-center gap-3 rounded-lg px-3 py-2.5 text-sm font-semibold transition-all duration-150 ${
						page.url.pathname.startsWith('/lectures') ? 'bg-slate-800 text-white shadow-md' : 'text-slate-300 hover:bg-slate-800'
					}`}
				>
					<BookOpen class={`h-5 w-5 shrink-0 ${page.url.pathname.startsWith('/lectures') ? 'text-white' : 'text-slate-300 group-hover:text-white'}`} />
					<span class="flex-1">Lectures</span>
					<ChevronDown class={`h-4 w-4 transition-transform duration-200 ${lecturesToggle ? 'rotate-180' : ''}`} />
				</summary>

				<div class="mt-1 space-y-0.5 pl-4">
					{#each weeks as week}
						<a
							href={week.href}
							class={`flex items-center gap-2 rounded-lg px-3 py-2 text-sm transition-all duration-150 ${
								page.url.pathname === week.href
									? 'border-l-2 border-slate-600 bg-slate-800/60 font-semibold text-white'
									: 'border-l-2 border-transparent text-slate-300 hover:border-slate-700 hover:bg-slate-800/50 hover:text-slate-200'
							}`}
						>
							<div class={`h-1.5 w-1.5 rounded-full ${page.url.pathname === week.href ? 'bg-slate-500' : 'bg-slate-700'}`}></div>
							{week.label}
						</a>
					{/each}
				</div>
			</details>

			<!-- Other categories -->
			{#each categories.slice(1) as cat}
				<a
					href={cat.href}
					class={`group flex items-center gap-3 rounded-lg px-3 py-2.5 text-sm font-semibold transition-all duration-150
			${page.url.pathname.startsWith(cat.href) ? 'bg-slate-800 text-white shadow-md' : 'text-slate-300 hover:bg-slate-800'}`}
				>
					<cat.icon class={`h-5 w-5 shrink-0 ${page.url.pathname.startsWith(cat.href) ? 'text-white' : 'text-slate-300 group-hover:text-white'}`} />
					{cat.label}
				</a>
			{/each}
		</nav>

		<!-- Footer -->
		<div class="border-t border-slate-800/30 p-4">
			<div class="paper-card flex items-center gap-3 p-3">
				<div class="flex h-8 items-center justify-center rounded-md bg-indigo-600 px-2 py-1 text-xs font-semibold text-white shadow-sm">WIP</div>
				<div class="flex-1">
					<p class="text-sm font-semibold text-slate-100">Work in Progress</p>
					<p class="text-xs text-slate-400">Updated {lastUpdated.toLocaleDateString()}</p>
				</div>
			</div>
		</div>
	</aside>
	{@render children()}
</div>
