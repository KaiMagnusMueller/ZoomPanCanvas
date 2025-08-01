<script context="module">
	export const prerender = true;
</script>

<script>
	import Counter from '$lib/Counter.svelte';
	import Canvas from '$lib/Canvas.svelte';
</script>

<svelte:head>
	<title>Home</title>
</svelte:head>

<Canvas/>

<style>
	section {
		display: flex;
		flex-direction: column;
		justify-content: center;
		align-items: center;
		flex: 1;
	}

	h1 {
		width: 100%;
	}
</style>
