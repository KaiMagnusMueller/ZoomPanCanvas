<script>
	import Header from '$lib/header/Header.svelte';
import Toolbar from '$lib/Toolbar.svelte';
	import '../app.css';
</script>

<Toolbar/>

<main>
	<slot />
</main>
<!-- 
<footer>
	<p>visit <a href="https://kit.svelte.dev">kit.svelte.dev</a> to learn SvelteKit</p>
</footer> -->

<style>
	main {
		/* flex: 1; */
		/* display: flex;
		flex-direction: column;
		padding: 1rem; */
		width: 100vw;
		height: 100vh;
		/* max-width: 1024px; */
		margin: 0;
		box-sizing: border-box;
	}

	footer {
		display: flex;
		flex-direction: column;
		justify-content: center;
		align-items: center;
		padding: 40px;
	}

	footer a {
		font-weight: bold;
	}

	@media (min-width: 480px) {
		footer {
			padding: 40px 0;
		}
	}
</style>
