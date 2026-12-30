<script>
	import Heading from '#lib/components/Heading.svelte';
	import { fly } from 'svelte/transition';

	let show = $state(false);

	$effect(() => {
		show = true;
	});
	const creativeThinkingCover =
		'https://images.unsplash.com/photo-1788715831360-ec4b46ced2fd?q=80&w=2574&auto=format&fit=crop&ixlib=rb-4.1.0&ixid=NHwxMjA3fDA%3D';
	const northbeamPayCover =
		'https://images.unsplash.com/photo-1514066558159-fc8c737ef259?q=80&w=2574&auto=format&fit=crop&ixlib=rb-4.1.0&ixid=NHwxMjA3fDA%3D';
	const canopymetricsCover =
		'https://images.unsplash.com/photo-1496346181985-c973038ae99d?q=80&w=2574&auto=format&fit=crop&ixlib=rb-4.1.0&ixid=NHwxMjA3fDA%3D';
	const vanguardFinancialCover =
		'https://images.unsplash.com/photo-1785429756307-764a3f29ae82?q=80&w=2574&auto=format&fit=crop&ixlib=rb-4.1.0&ixid=NHwxMjA3fDA%3D';
	const StackStoreCover =
		'https://images.unsplash.com/photo-1760530615627-c7b1d14ec740?q=80&w=2508&auto=format&fit=crop&ixlib=rb-4.1.0&ixid=NHwxMjA3fDA%3D';
	const eyeCandyCover =
		'https://images.unsplash.com/photo-1720029204991-0cfe71d296b9?q=80&w=2574&auto=format&fit=crop&ixlib=rb-4.1.0&ixid=NHwxMjA3fDA%3D';

	let projectList = $state([
		{
			projectName: 'Creative Thinking',
			projectCover: creativeThinkingCover,
			description: 'Why Creative Thinking Is Still the Hardest Skill to Hire in the AI Era',
			projectUrl: '/projects/creativethinking'
		},

		{
			projectName: 'Solstice',
			projectCover: northbeamPayCover,
			description:
				'A vibrant visual identity and editorial system for a culture-forward creative festival, balancing bold typography with a warm, sunlit palette.',
			projectUrl: '/projects/northbeampay'
		},

		{
			projectName: 'Wild Common',
			projectCover: canopymetricsCover,
			description:
				'A nature-led brand world for an independent goods company, built through organic forms, expressive print, and considered packaging.',
			projectUrl: '/canopymetrics'
		},
		{
			projectName: 'Good Measure',
			projectCover: vanguardFinancialCover,
			description:
				'A playful identity and campaign for a modern craft spirits studio, pairing rich illustration with a precise, collectible design language.',
			projectUrl: '/vanguardfinancial'
		},
		{
			projectName: 'Field Notes',
			projectCover: StackStoreCover,
			description:
				'A tactile publication and digital archive celebrating everyday landscapes through photography, interviews, maps, and experimental layouts.',
			projectUrl: '/stackstore'
		},
		{
			projectName: 'Kinetica',
			projectCover: eyeCandyCover,
			description:
				'A motion-led identity for an independent design studio, exploring rhythm, transformation, and bright geometric forms across digital and print.',
			projectUrl: '/eyecandy'
		},
		{
			projectName: 'Sunday Service',
			projectCover: northbeamPayCover,
			description:
				'A relaxed hospitality brand and launch campaign rooted in long lunches, local makers, expressive menus, and sun-drenched moments.',
			projectUrl: '/northbeampay'
		},

		{
			projectName: 'The Green Room',
			projectCover: canopymetricsCover,
			description:
				'A bold brand refresh for a community arts space, translating its creative energy into a flexible sign system and an inviting digital experience.',
			projectUrl: './canopymetrics'
		},
		{
			projectName: 'Odd Objects',
			projectCover: vanguardFinancialCover,
			description:
				'A whimsical art direction project celebrating curious objects, unconventional materials, and the visual stories hidden in ordinary things.',
			projectUrl: './vanguardfinancial'
		}
	]);
</script>

<div class="mb-10 flex h-auto w-full">
	{#if show}
		<div
			in:fly={{ y: 20, duration: 800 }}
			id="myDiv"
			class=" mt-10 flex h-max w-full shrink-0 flex-col items-start justify-start py-0 md:w-250 md:py-20"
		>
			<!-- logo  -->
			<div class=" mb-3 flex h-auto w-full flex-col">
				<div>
					<div class=" text-4xl font-bold text-neutral-950">Hey, I'm Aravinda</div>
				</div>
				<div class=" mt-2 font-figtree text-2xl leading-9 text-neutral-600">
					Product Design & Engineering (UI/UX) • Creative Thinking • Art
				</div>
				<!-- <div class=" italic">Product • Brand • Graphic Designer</div> -->
			</div>
			<!-- logo  -->

			<!-- Intro  -->
			<div class=" mb-10 flex w-full flex-col justify-start gap-5">
				<div class=" text-xl leading-8 text-neutral-500">
					<!-- Designing purposeful design systems, user interfaces, visual identities, and brand assets
					for modern products and growing teams. Currently available for remote freelance, full-time
					or contract collaborations.  -->

					This is my design studio and creative playground, a space to explore, experiment, and
					share ideas. I bridge product design, front-end engineering, and brand systems to build
					digital experiences that feel genuinely human. In a landscape crowded with AI and
					automated noise, I focus on what’s hardest to replace—analytical problem-solving, visual
					craft, and original creative direction. Open to full-time roles and collaborative product
					teams.
				</div>
				<!-- <div class="flex flex-row flex-wrap gap-2">
					<a
						href="mailto:apranthilaka@gmail.com,apranthilaka@outlook.com"
						target="_blank"
						rel="noopener noreferrer"
						class="w-auto rounded-md border bg-neutral-950 px-4 py-2 text-lg text-white"
					>
						Get in contact
					</a>
					<a
						href="mailto:apranthilaka@gmail.com,apranthilaka@outlook.com"
						target="_blank"
						rel="noopener noreferrer"
						class="w-auto rounded-md border bg-neutral-950 px-4 py-2 text-lg text-white"
					>
						WhatsApp
					</a>
					<a
						href="mailto:apranthilaka@gmail.com,apranthilaka@outlook.com"
						target="_blank"
						rel="noopener noreferrer"
						class="w-auto rounded-md border bg-neutral-950 px-4 py-2 text-lg text-white"
					>
						Telegram
					</a>
				</div> -->
			</div>
			<!-- Intro  -->
			<!-- main links  -->
			<!-- <div class=" flex h-auto w-full flex-row flex-wrap justify-start gap-5">
				<a
					href="mailto:apranthilaka@gmail.com,apranthilaka@outlook.com"
					target="_blank"
					rel="noopener noreferrer"
					class="flex items-center justify-center border-b border-neutral-300 text-[17px] leading-8 text-neutral-500 transition-all delay-100 hover:border-neutral-500 hover:text-neutral-950"
				>
					Get in contact
				</a>

				<a
					href="https://x.com/aravinda_design"
					target="_blank"
					rel="noopener noreferrer"
					class="flex items-center justify-center border-b border-neutral-300 text-[17px] leading-8 text-neutral-500 transition-all delay-100 hover:border-neutral-500 hover:text-neutral-950"
				>
					WhatsApp
				</a>

				<a
					href="https://x.com/aravinda_design"
					target="_blank"
					rel="noopener noreferrer"
					class="flex items-center justify-center border-b border-neutral-300 text-[17px] leading-8 text-neutral-500 transition-all delay-100 hover:border-neutral-500 hover:text-neutral-950"
				>
					Telegram
				</a>
				<a
					href="https://x.com/aravinda_design"
					target="_blank"
					rel="noopener noreferrer"
					class="flex items-center justify-center border-b border-neutral-300 text-[17px] leading-8 text-neutral-500 transition-all delay-100 hover:border-neutral-500 hover:text-neutral-950"
				>
					Twitter/X
				</a>
			</div> -->
			<!-- main links   -->
		</div>
	{/if}
</div>

<div class="flex flex-col items-center gap-10">
	<div class="grid w-full grid-cols-[repeat(auto-fit,minmax(min(100%,500px),1fr))] gap-10">
		{#each projectList as project, index (project.projectName)}
			<a
				href={project.projectUrl}
				in:fly|global={{ y: 50, duration: 500, delay: 100 + index * 150 }}
				class="mb-3 flex flex-col overflow-hidden"
			>
				<div class="aspect-4/5 w-full overflow-hidden">
					<img
						class="h-full w-full object-cover object-center transition-transform duration-300 hover:scale-[1.008]"
						src={project.projectCover}
						alt={project.projectName}
					/>
				</div>
				<div class="flex-1 bg-white py-3">
					<p class="mt-2 text-xl font-semibold text-neutral-950">
						{project.projectName}
					</p>
					<p class="mt-1 line-clamp-2 text-[20px] leading-7 text-neutral-500">
						{project.description}
					</p>
				</div>
			</a>
		{/each}
	</div>
</div>

<!-- Monkwork crafts original brand and visual identities. In a digital world full of AI, audiences are actively searching for what’s genuine. We deliver authentic, human-made work that sets your company apart and earns real customer trust. We don’t use AI for our work, everything we create is original, embracing human emotion, creativity, and real human effort over automationt—because human-made is the new luxury. -->
