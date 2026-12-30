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
		'https://images.unsplash.com/photo-1571867424488-4565932edb41?q=80&w=2574&auto=format&fit=crop&ixlib=rb-4.1.0&ixid=NHwxMjA3fDA%3D';
	const canopymetricsCover =
		'https://images.unsplash.com/photo-1756218976873-faa7b8636f2e?q=80&w=2670&auto=format&fit=crop&ixlib=rb-4.1.0&ixid=NHwxMjA3fDA%3D';
	const vanguardFinancialCover =
		'https://images.unsplash.com/photo-1757207445614-d1e12b8f753e?q=80&w=2596&auto=format&fit=crop&ixlib=rb-4.1.0&ixid=NHwxMjA3fDA%3D';
	const StackStoreCover =
		'https://images.unsplash.com/photo-1606107557195-0e29a4b5b4aa?q=80&w=2400&auto=format&fit=crop&ixlib=rb-4.1.0&ixid=NHwxMjA3fDA%3D';
	const eyeCandyCover =
		'https://images.unsplash.com/photo-1720029204991-0cfe71d296b9?q=80&w=2574&auto=format&fit=crop&ixlib=rb-4.1.0&ixid=NHwxMjA3fDA%3D';

	let projectList = $state([
		{
			projectName: 'Creative Thinking - Article',
			projectCover: creativeThinkingCover,
			description: 'Why Creative Thinking Is Still the Hardest Skill to Hire in the AI Era',
			projectUrl: '/projects/creativethinking'
		},

		{
			projectName: 'Clearpath for Northbeam Pay',
			projectCover: northbeamPayCover,
			description:
				'Redesigning a small-business payments platform to replace fragmented screens with clear transaction feedback, reliable document uploads, and trustworthy revenue data.',
			projectUrl: '/projects/northbeampay'
		},

		{
			projectName: 'Canopy Metrics',
			projectCover: canopymetricsCover,
			description:
				'Canopy Metrics Designing an enterprise ESG reporting platform from the ground up to replace scattered supplier spreadsheets with automated emissions tracking and audit-ready compliance.',
			projectUrl: '/projects/canopymetrics'
		},
		{
			projectName: 'Vanguard Financial',
			projectCover: vanguardFinancialCover,
			description:
				'Vanguard Financial Systems (VFS) for Aether Treasury Redesigning an enterprise treasury platform to replace manual spreadsheets with real-time cash tracking and automated currency hedging.',
			projectUrl: '/projects/vanguardfinancial'
		},
		{
			projectName: 'Stack Store',
			projectCover: StackStoreCover,
			description:
				'A tactile publication and digital archive celebrating everyday landscapes through photography, interviews, maps, and experimental layouts.',
			projectUrl: '/projects/stackstore'
		},
		{
			projectName: 'Eye Candy',
			projectCover: eyeCandyCover,
			description:
				'I love designing and experimenting with app components. After years of bringing ideas to life in Figma, I moved to code to explore polished interactions, responsive layouts, and real-world behavior—then test the results here.',
			projectUrl: '/projects/eyecandy'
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
					craft, and original creative direction. Open to full-time positions and collaborations.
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
