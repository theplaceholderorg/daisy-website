<script lang="ts">
	const annotations = [
		{
			id: 'petal',
			side: 'right' as const,
			bold: 'Petal',
			light: 'Agents',
			description: 'What is petal? What is petal? What is petal? What is petal?'
		},
		{
			id: 'bee',
			side: 'left' as const,
			bold: 'Bee',
			light: 'Agents',
			description: 'What is bee? What is bee? What is bee? What is bee?'
		},
		{
			id: 'stem',
			side: 'right' as const,
			bold: 'Stem',
			light: 'Project',
			description: 'What is stem? What is stem? What is stem? What is stem?'
		},
		{
			id: 'root',
			side: 'left' as const,
			bold: 'Root',
			light: 'Source',
			description: 'What is root? What is root? What is root? What is root?'
		}
	];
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

	<!-- Annotations -->
	{#each annotations as annotation (annotation.id)}
		<div class="annotation {annotation.id}">
			<div class="header-row">
				{#if annotation.side === 'right'}
					<div class="dot"><img src="/white-button.svg" alt="" /></div>
					<div class="line"></div>
					<div class="title">
						<strong>{annotation.bold}</strong>
						<span>{annotation.light}</span>
					</div>
				{:else}
					<div class="title">
						<strong>{annotation.bold}</strong>
						<span>{annotation.light}</span>
					</div>
					<div class="line"></div>
					<div class="dot"><img src="/white-button.svg" alt="" /></div>
				{/if}
			</div>
			<div class="body">
				<p>{annotation.description}</p>
				<a href="/" class="learn-more">
					Learn More <img src="/plus.svg" alt="" />
				</a>
			</div>
		</div>
	{/each}

	<!-- Footer -->
	<footer>
		<a href="/" class="download-btn">Download</a>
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

		--plant-h: min(78vh, 85vw / 0.7506);
		--plant-w: calc(var(--plant-h) * 0.7506);
		--plant-left: calc(50vw - var(--plant-w) / 2);
		--plant-top: calc(50vh - var(--plant-h) / 2 + 2vh);
		--btn-size: clamp(28px, 2.9vw, 50px);
		--btn-half: calc(var(--btn-size) / 2);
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

	/* Annotations - shared */
	.annotation {
		position: absolute;
		z-index: 5;
	}

	.header-row {
		display: flex;
		align-items: center;
		width: 100%;
	}

	.dot {
		width: var(--btn-size);
		height: var(--btn-size);
		min-width: var(--btn-size);
		max-width: var(--btn-size);
		min-height: var(--btn-size);
		max-height: var(--btn-size);
		flex-shrink: 0;
		flex-grow: 0;
		cursor: pointer;
		pointer-events: auto;
		position: relative;
		z-index: 1;
	}

	.dot img {
		width: 100%;
		height: 100%;
		display: block;
	}

	.line {
		flex: 1;
		height: 1px;
		background: rgba(255, 255, 255, 0.8);
		min-width: 10px;
	}

	.title {
		white-space: nowrap;
		font-size: clamp(14px, 1.22vw, 21px);
		letter-spacing: 0.2em;
		flex-shrink: 0;
	}

	/* Right-side: [dot] [line] [title] — line overlaps into dot, gap before title */
	.annotation.petal .dot,
	.annotation.stem .dot {
		margin-right: calc(-1 * var(--btn-half));
	}
	.annotation.petal .title,
	.annotation.stem .title {
		margin-left: 20px;
	}

	/* Left-side: [title] [line] [dot] — line overlaps into dot, gap after title */
	.annotation.bee .dot,
	.annotation.root .dot {
		margin-left: calc(-1 * var(--btn-half));
	}
	.annotation.bee .title,
	.annotation.root .title {
		margin-right: 20px;
	}

	.title strong {
		font-weight: bold;
	}

	.title span {
		font-weight: normal;
		margin-left: 0.5em;
	}

	.body {
		margin-top: 5px;
	}

	.body p {
		font-size: clamp(10px, 0.81vw, 14px);
		letter-spacing: 0.2em;
		line-height: 1.6;
		margin: 0;
		max-width: clamp(200px, 18.5vw, 320px);
	}

	.learn-more {
		display: inline-flex;
		align-items: center;
		gap: 0.4em;
		font-size: clamp(10px, 0.81vw, 14px);
		letter-spacing: 0.2em;
		color: white;
		text-decoration: none;
		margin-top: 0.5em;
	}

	.learn-more img {
		width: 1em;
		height: 1em;
	}

	/* Right-side annotations: dot on left, text on right */
	.annotation.petal .body,
	.annotation.stem .body {
		margin-left: auto;
		text-align: left;
		max-width: clamp(200px, 18.5vw, 320px);
	}

	/* Left-side annotations: text on left, dot on right */
	.annotation.bee .body,
	.annotation.root .body {
		text-align: left;
		max-width: clamp(200px, 18.5vw, 320px);
	}

	/* Petal - right-side, top-right flower */
	.annotation.petal {
		top: calc(var(--plant-top) + var(--plant-h) * 0.11);
		left: calc(var(--plant-left) + var(--plant-w) * 0.53 - var(--btn-half));
		right: 4vw;
	}

	/* Bee - left-side, left flower bud */
	.annotation.bee {
		top: calc(var(--plant-top) + var(--plant-h) * 0.22);
		left: 5vw;
		right: calc(100% - var(--plant-left) - var(--plant-w) * 0.03 - var(--btn-half));
	}

	/* Stem - right-side, stem junction */
	.annotation.stem {
		top: calc(var(--plant-top) + var(--plant-h) * 0.67);
		left: calc(var(--plant-left) + var(--plant-w) * 0.52 - var(--btn-half));
		right: 4vw;
	}

	/* Root - left-side, root base */
	.annotation.root {
		top: calc(var(--plant-top) + var(--plant-h) * 0.88);
		left: 5vw;
		right: calc(100% - var(--plant-left) - var(--plant-w) * 0.48 - var(--btn-half));
	}

	/* Footer */
	footer {
		position: absolute;
		bottom: 3vh;
		right: 4vw;
		display: flex;
		flex-direction: column;
		align-items: flex-end;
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
		font-family: 'Courier New', Courier, monospace;
		font-size: clamp(11px, 0.93vw, 16px);
		letter-spacing: 0.2em;
		font-weight: bold;
	}

	.discord-link {
		font-family: 'Courier New', Courier, monospace;
		font-size: clamp(10px, 0.81vw, 14px);
		letter-spacing: 0.2em;
		color: white;
		text-decoration: none;
	}
</style>
