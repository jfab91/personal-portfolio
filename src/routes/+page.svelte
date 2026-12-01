<script lang="ts">
	import { HeroSection, AboutSection } from '#components';

	const { data } = $props();
	const { experience } = $derived(data);
</script>

<HeroSection />
<AboutSection {experience} />
