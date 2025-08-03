<script>
	import favicon from '$lib/assets/favicon.svg';

	let { children } = $props();
</script>

<svelte:head>
	<link rel="icon" href={favicon} />
	<title>Happy bf day</title>
</svelte:head>

{@render children?.()}

<style>
	@import url('https://fonts.googleapis.com/css2?family=Indie+Flower&family=Playwrite+AU+SA:wght@100..400&display=swap');
	:global {
		* {
			margin: 0;
			padding: 0;
			box-sizing: border-box;
		}

		body {
			background-color: var(--background);
			display: flex;
			align-items: center;
			justify-content:center;
			flex-direction:column;
			height: 100vh;
		}
	}
	:root {
			--primary: #fff;
			--background: #b389f7;
			--background-envelope: #b389f7;
			--solapa-envelope: #7f3be2;
			--body-envelope: #5f28a8;
			--shadow: rgba(0, 0, 0, 0.315);
			--text: #003049;
			--heart: #620063;
	}
</style>
