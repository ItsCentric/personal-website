<svelte:head>
	<title>Isaiah Stockton | Software Engineer</title>
	<meta
		name="description"
		content="Isaiah Stockton, software engineer. A new site is on the way. Resume, GitHub and LinkedIn are here."
	/>
</svelte:head>

<main>
	<h1>Isaiah Stockton</h1>
	<p>Software engineer. I'm building a new site, and it'll be here soon.</p>
	<ul>
		<li><a href="/resume.pdf">Resume</a></li>
		<li><a href="https://github.com/ItsCentric">GitHub</a></li>
		<li><a href="https://www.linkedin.com/in/isaiahstockton">LinkedIn</a></li>
	</ul>
</main>

<style>
	main {
		display: flex;
		min-height: 100vh;
		flex-direction: column;
		justify-content: center;
		gap: 1.5rem;
		padding: 2rem clamp(1.5rem, 8vw, 8rem);
		background: linear-gradient(#4318b0, #1a0654);
		color: #fff;
		font-family: Inter, system-ui, sans-serif;
	}
	h1 {
		font-size: clamp(2.5rem, 8vw, 6rem);
		font-weight: 800;
		line-height: 1;
	}
	p {
		max-width: 36rem;
		font-size: 1.25rem;
	}
	ul {
		display: flex;
		flex-wrap: wrap;
		gap: 1rem 2rem;
	}
	a {
		display: inline-block;
		padding: 0.5rem 0;
		color: #ff9ad0;
		font-size: 1.25rem;
		font-weight: 600;
		text-decoration: underline;
		text-underline-offset: 0.25em;
	}
	a:hover,
	a:focus-visible {
		color: #fff;
	}
</style>
