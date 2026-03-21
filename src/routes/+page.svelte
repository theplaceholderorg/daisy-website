<script>
	let dmgUrl = $state('https://github.com/theplaceholderorg/daisy-app/releases/latest');

	async function loadVersion() {
		try {
			const res = await fetch('/version.json');
			const data = await res.json();
			if (data.dmgUrl) dmgUrl = data.dmgUrl;
		} catch {}
	}

	$effect(() => { loadVersion(); });
</script>

<svelte:head>
	<title>Daisy</title>
</svelte:head>

<div class="landing">
	<img class="background" src="/blue-bg.webp" alt="" aria-hidden="true" />

	<!-- Header -->
	<header>
		<img class="logo-icon" src="/daisy.png" alt="Daisy logo" />
		<span class="logo-text">Daisy</span>
	</header>

	<!-- Plant -->
	<div class="plant-container">
		<img class="plant" src="/plant.png" alt="Daisy plant" />
	</div>

	<!-- Bees -->
	<div class="bee bee-right">
		<img src="/bee.png" alt="" />
	</div>
	<div class="bee bee-left">
		<img src="/bee.png" alt="" />
	</div>

	<!-- Footer -->
	<footer>
		<a href={dmgUrl} class="download-btn">Download for macOS</a>
		<a href="/" class="discord-link">Join us on discord</a>
	</footer>
</div>

<style>
	:global(html, body) {
		margin: 0;
		padding: 0;
		overflow: hidden;
		height: 100%;
		width: 100%;
	}

	.landing {
		position: relative;
		width: 100vw;
		height: 100vh;
		overflow: hidden;
		font-family: 'Courier New', Courier, monospace;
		color: white;
		background: #679fdf;

		--plant-h: min(72vh, 85vw / 0.7506);
		--plant-w: calc(var(--plant-h) * 0.7506);
		--plant-left: calc(50vw - var(--plant-w) / 2);
		--plant-top: calc(50vh - var(--plant-h) / 2 - 2vh);
	}

	/* Background */
	.background {
		position: absolute;
		inset: 0;
		width: 100%;
		height: 100%;
		object-fit: fill;
		z-index: 0;
		pointer-events: none;
	}

	/* Header */
	header {
		position: absolute;
		top: 2.5vh;
		left: 50%;
		transform: translateX(-50%);
		display: flex;
		flex-direction: column;
		align-items: center;
		gap: 4px;
		z-index: 10;
	}

	.logo-icon {
		width: 48px;
		height: 48px;
		object-fit: contain;
	}

	.logo-text {
		font-size: clamp(14px, 1.22vw, 21px);
		font-weight: bold;
		letter-spacing: 0.2em;
		color: #6b563a;
	}

	/* Plant Container */
	.plant-container {
		position: absolute;
		left: var(--plant-left);
		top: var(--plant-top);
		width: var(--plant-w);
		height: var(--plant-h);
		z-index: 2;
		pointer-events: none;
	}

	.plant {
		width: 100%;
		height: 100%;
		object-fit: contain;
	}

	/* Bees */
	.bee {
		position: absolute;
		z-index: 3;
		pointer-events: none;
	}

	.bee img {
		width: 100%;
		height: 100%;
		object-fit: contain;
	}

	.bee-right {
		left: calc(var(--plant-left) + var(--plant-w) * 0.90);
		top: calc(var(--plant-top) + var(--plant-h) * 0.45);
		width: calc(var(--plant-h) * 0.065);
		height: calc(var(--plant-h) * 0.065);
	}

	.bee-left {
		left: calc(var(--plant-left) + var(--plant-w) * -0.05);
		top: calc(var(--plant-top) + var(--plant-h) * 0.12);
		width: calc(var(--plant-h) * 0.065);
		height: calc(var(--plant-h) * 0.065);
		transform: scaleX(-1);
	}

	/* Footer */
	footer {
		position: absolute;
		bottom: 3vh;
		left: 50%;
		transform: translateX(-50%);
		display: flex;
		flex-direction: column;
		align-items: center;
		gap: 0.7em;
		z-index: 10;
	}

	.download-btn {
		display: inline-block;
		padding: 0.6em 2em;
		background: #6b563a;
		color: white;
		text-decoration: none;
		border-radius: 9999px;
		font-size: clamp(11px, 0.93vw, 16px);
		letter-spacing: 0.2em;
		font-weight: bold;
	}

	.discord-link {
		font-size: clamp(10px, 0.81vw, 14px);
		letter-spacing: 0.2em;
		color: white;
		text-decoration: none;
	}
</style>
