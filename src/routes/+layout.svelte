<script lang="ts">
	import favicon from '$lib/assets/favicon.svg';

	let { children } = $props();
	const o = {
		a,
		b
		c,
	}
</script>

<svelte:head>
	<link rel="icon" href={favicon} />
</svelte:head>

{@render children()}
