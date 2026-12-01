<script lang="ts">
	import { Button } from '#components';
	import { onMount } from 'svelte';

	let visible = false;

	const text1 = 'I’m a Software Developer turning complex ideas into seamless scalable';
	const text2 = 'systems';
	const words1 = text1.split(' ');
	const words2 = text2.split(' ');

	function openLinkedIn() {
		window.open('https://www.linkedin.com/in/jfab91/', '_blank');
	}

	onMount(() => {
		visible = true;
	});
</script>

<section class="mx-[10vw] max-w-[960px] pt-9 md:pt-14 lg:mx-[20vw]">
	<h3 class="text-2xl leading-[1.3]">Hello I'm Fabricio</h3>
	<div class="bg-dark-gray mb-8 h-1 w-10"></div>
	<h1 class="text-6xl leading-[1.1] font-bold md:text-6xl lg:text-[80px]">
		{#each words1 as word, i (i)}
			<span class="word inline-block" class:visible style="--delay: {i * 0.1}s">
				{word}
			</span>
			<!-- eslint-disable-next-line svelte/no-useless-mustaches -- keeps the space between inline-block words -->
			{' '}
		{/each}
	</h1>
	<h1 class="text-dark-gray mb-8 text-6xl leading-[1.1] font-bold md:text-6xl lg:text-[80px]">
		{#each words2 as word, i (i)}
			<span class="word inline-block" class:visible style="--delay: {(words1.length + i) * 0.1}s">
				{word}
			</span>
			<!-- eslint-disable-next-line svelte/no-useless-mustaches -- keeps the space between inline-block words -->
			{' '}
		{/each}
	</h1>
	<Button onclick={openLinkedIn}>Let's connect</Button>
</section>

<style>
	.word {
		opacity: 0;
		transform: translateX(-20px);
		transition: all 0.6s ease-in;
		transition-delay: var(--delay);
	}

	.word.visible {
		opacity: 1;
		transform: translateX(0);
	}
</style>
