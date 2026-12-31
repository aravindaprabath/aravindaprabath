<script>
	import Title from '#lib/components/Title.svelte';
	import Heading from '#lib/components/Heading.svelte';
	import { fly } from 'svelte/transition';
	let creativeThinkingHero =
		'https://images.unsplash.com/vector-1751292759569-4f83fdafac44?q=80&w=2592&auto=format&fit=crop&ixlib=rb-4.1.0&ixid=NHwxMjA3fDA%3D';
	// import creativeThinkingHero from '#lib/assets/blog/creative-thinking-hero.png';

	let show = $state(false);

	$effect(() => {
		show = true;
	});
</script>

{#if show}
	<main
		in:fly={{ y: 20, duration: 700 }}
		class="mb-10 flex w-full flex-col items-start justify-start gap-25"
	>
		<div class="pt-30">
			<Heading
				heading="Why Creative Thinking Is Still the Hardest Skill to Hire in the AI Era"
				content="Data from the World Economic Forum Future of Jobs Report 2027 shows why human creative thinking ranks right behind AI skills at the top of the global talent gap."
			/>
			<a
				class=" mt-4 inline-block font-figtree text-2xl leading-9 text-neutral-600 underline underline-offset-4"
				href="https://reports.weforum.org/docs/WEF_Future_of_Jobs_Report_2027.pdf"
				target="_blank"
				rel="noopener noreferrer"
			>
				World Economic Forum Jobs Report 2027
			</a>
		</div>

		<div class="flex w-full flex-col" in:fly={{ y: 20, duration: 700, delay: 300 }}>
			<div class="aspect-video w-full overflow-hidden">
				<img
					class="h-full w-full object-cover object-center transition-transform duration-300 hover:scale-[1.008]"
					src={creativeThinkingHero}
					alt="Neon Loom project preview"
				/>
			</div>
			<!-- <div class="mt-2 h-3 text-neutral-500 italic">
				Exploration 01 — Testing card surfaces, typographic contrast, and functional status accents
			</div> -->
		</div>

		<Title
			title="The Context"
			content="Every few weeks, a new tool promises to automate design, front-end development, or the entire product workflow. It is easy to look at that pace and assume that human judgment is slowly becoming optional. The data says otherwise. According to the World Economic Forum's Future of Jobs Report 2027—which surveyed more than 1,500 major global employers representing over 24 million workers across 28 industries and 55 economies—AI skills are only half the story. When you look closely at what companies are actually struggling to find, creative thinking stands right behind AI at the very top of the talent gap."
		/>

		<Title
			title="The Numbers Behind the Human Advantage"
			content="By 2032, employers expect 40% of workers' core skills to change, and they anticipate some form of workplace AI deployment across 79% of job roles. Naturally, AI literacy and AI, automation, and data application rank first and second among core skills for 2027. Yet seven of the top 10 core skills employers prioritize are non-technical, human-centric capabilities—including creative thinking, analytical thinking, resilience, collaboration, curiosity, and leadership. When asked which skills are currently the most difficult to hire for (Section 3.4, p. 49), AI literacy and AI, automation, and data application tied at the top at 33%. Directly behind them, creative thinking ranked as the next hardest skill to fill, ahead of most other technical disciplines. As the report notes from workplace recognition and job postings data, creative thinking is among the least-recognized skills, yet the most highly valued when it is."
		/>

		<Title
			title="Creative Thinking Isn't Just Making Things Look Good"
			content="In product design and engineering, creativity often gets flattened into visual polish or aesthetic flair. In the context of the Future of Jobs Report, it means something much broader: a cognitive skill that works alongside technical execution. By 2032, employers project 217 million jobs to be created and 128 million displaced. With traditional clerical, support, and even some routine digital and creative roles facing disruption, the report finds that creative thinking—paired with curiosity and lifelong learning and analytical thinking—does the most to narrow the gap for workers transitioning out of declining roles into growing ones. More than half of growing roles combine three or more broad skill groups, compared to just 14% of declining roles. Being able to connect ideas across design, systems thinking, and business problems is what separates a resilient role from an easily automated one."
		/>

		<div class="flex w-full flex-col" in:fly={{ y: 20, duration: 700, delay: 300 }}>
			<div class=" grid w-full grid-cols-[repeat(auto-fit,minmax(min(100%,500px),1fr))] gap-10">
				<div class="aspect-2/3 w-full overflow-hidden">
					<img
						class="h-full w-full object-cover object-center transition-transform duration-300 hover:scale-[1.008]"
						src="https://images.unsplash.com/vector-1754402489297-abcb874125c0?q=80&w=2670&auto=format&fit=crop&ixlib=rb-4.1.0&ixid=NHwxMjA3fDA%3D"
						alt=""
					/>
				</div>

				<div class="aspect-2/3 w-full overflow-hidden">
					<img
						class="h-full w-full object-cover object-center transition-transform duration-300 hover:scale-[1.008]"
						src="https://images.unsplash.com/vector-1753674272526-61ee8c282428?q=80&w=2670&auto=format&fit=crop&ixlib=rb-4.1.0&ixid=NHwxMjA3fDA%3D"
						alt=""
					/>
				</div>

				<div class="aspect-2/3 w-full overflow-hidden">
					<img
						class="h-full w-full object-cover object-center transition-transform duration-300 hover:scale-[1.008]"
						src="https://images.unsplash.com/vector-1792311631384-5a0b3d11334c?q=80&w=2574&auto=format&fit=crop&ixlib=rb-4.1.0&ixid=NHwxMjA3fDA%3D"
						alt=""
					/>
				</div>
			</div>
			<!-- <div class="mt-2 h-3 text-neutral-500 italic">
				Exploration 01 — Testing card surfaces, typographic contrast, and functional status accents
			</div> -->
		</div>

		<Title
			title="Using AI as a Tool, Not a Crutch"
			content="There is a clear distinction in how the report frames AI productivity: building workforce skills to apply AI effectively is the leading strategy (cited by 44% of employers), and around four in 10 roles are expected to involve task- or workflow-level augmentation under human oversight. More than half of surveyed employers (53%) are already observing the risk of workforce skill erosion from over-reliance on AI, yet only 29% are actively doing anything to mitigate it. If you hand the entire creative process over to a generator, you do not just get generic output—you slowly lose the ability to solve novel problems, evaluate trade-offs, and spot when something is wrong. AI works best as a research assistant or a sounding board when you are stuck. It cannot replace first-principles thinking, taste, or the ability to invent a solution to a messy, real-world constraint."
		/>

		<Title
			title="The Bottom Line"
			content="The future of product work is not a choice between being technical or being creative. AI literacy is becoming baseline infrastructure—cited as growing in demand by 82% of employers by 2032. But when everyone has access to the same models and generators, technical speed stops being a differentiator. What remains scarce—and genuinely hard to hire—is the human ability to think creatively, question defaults, and build things that actually work for people. "
		/>

		<a
			class=" mt-4 inline-block font-figtree text-2xl leading-9 text-neutral-600 underline underline-offset-4"
			href="https://reports.weforum.org/docs/WEF_Future_of_Jobs_Report_2027.pdf"
			target="_blank"
			rel="noopener noreferrer"
		>
			Source: World Economic Forum, Future of Jobs Report 2027 (December 2026).
		</a>
	</main>
{/if}
