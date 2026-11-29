<script lang="ts">
	import { goto } from '$app/navigation';

	const demoMemberId = '2026-1111';
	const demoPassword = 'silverdaddy124';
	const memberSessionKey = 'qcu-member-id';

	let theme = $state<'gold' | 'royal' | 'sky'>('gold');
	let memberId = $state('');
	let password = $state('');
	let showPassword = $state(false);
	let rememberMe = $state(false);
	let error = $state('');
	let phase = $state<'idle' | 'loading' | 'done'>('idle');
	let progress = $state(0);
	let timer: ReturnType<typeof setInterval> | undefined;
	let finishTimer: ReturnType<typeof setTimeout> | undefined;

	function updateMemberId(event: Event) {
		const digits = (event.currentTarget as HTMLInputElement).value.replace(/\D/g, '').slice(0, 8);
		memberId = digits.length > 4 ? `${digits.slice(0, 4)}-${digits.slice(4)}` : digits;
		error = '';
	}

	function submit(event: SubmitEvent) {
		event.preventDefault();
		if (phase === 'loading') return;
		if (!/^\d{4}-\d{4}$/.test(memberId)) {
			error = 'Enter your Membership ID in a 0000-0000 format.';
			return;
		}
		if (!password) {
			error = 'Enter your password.';
			return;
		}
		if (memberId !== demoMemberId || password !== demoPassword) {
			error = 'The Membership ID or password is incorrect.';
			return;
		}
		start();
	}

	function start() {
		if (timer) clearInterval(timer);
		if (finishTimer) clearTimeout(finishTimer);
		phase = 'loading';
		progress = 0;
		error = '';
		timer = setInterval(() => {
			progress = Math.min(100, progress + 4);
			if (progress === 100) {
				clearInterval(timer);
				finishTimer = setTimeout(() => {
					phase = 'done';
					sessionStorage.setItem(memberSessionKey, demoMemberId);
					void goto('/member');
				}, 900);
			}
		}, 130);
	}

	function reset() {
		if (timer) clearInterval(timer);
		if (finishTimer) clearTimeout(finishTimer);
		phase = 'idle';
		progress = 0;
		password = '';
	}

	const typed = $derived(
		(memberId.replace('-', '').length / 8) * 0.6 + (Math.min(password.length, 8) / 8) * 0.4
	);
	const growth = $derived(
		phase === 'idle' ? typed * 0.25 : phase === 'done' ? 1 : 0.25 + (0.75 * progress) / 100
	);
	const part = (from: number, span: number) => Math.max(0, Math.min(1, (growth - from) / span));
	const stem = $derived(0.28 + 0.72 * part(0, 0.85));
	const tipY = $derived(142 * (1 - stem));
	const crown = $derived(0.55 + 0.45 * part(0, 0.5));
	const mid = $derived(part(0.3, 0.25));
	const top = $derived(part(0.55, 0.25));
	const bloom = $derived(part(0.88, 0.12));
</script>

<svelte:head>
	<title>Member Login</title>
	<link rel="preconnect" href="https://fonts.googleapis.com" />
	<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin="anonymous" />
	<link
		href="https://fonts.googleapis.com/css2?family=Plus+Jakarta+Sans:wght@400;500;600;700;800&display=swap"
		rel="stylesheet"
	/>
</svelte:head>

<div class="page {theme}">
	<main class="portal">
		<header class="portal-header">
			<a class="brand" href="/" data-sveltekit-reload aria-label="Back to guest portal">
				<div class="logo">LOGO</div>
				<div class="brand-copy">
					<div class="company-name">[Quezon City University Consumers Cooperative]</div>
					<div class="portal-name">Membership Portal</div>
				</div>
			</a>
			<div class="themes" aria-label="Choose a color theme">
				<button
					type="button"
					class:active={theme === 'royal'}
					class="theme-button royal-swatch"
					aria-label="Midnight Royal theme"
					aria-pressed={theme === 'royal'}
					title="Midnight Royal"
					onclick={() => (theme = 'royal')}
				>
					<span></span>
				</button>
				<button
					type="button"
					class:active={theme === 'sky'}
					class="theme-button sky-swatch"
					aria-label="Campus Sky Mist theme"
					aria-pressed={theme === 'sky'}
					title="Campus Sky Mist"
					onclick={() => (theme = 'sky')}
				>
					<span></span>
				</button>
				<button
					type="button"
					class:active={theme === 'gold'}
					class="theme-button gold-swatch"
					aria-label="QCU Navy and Gold theme"
					aria-pressed={theme === 'gold'}
					title="QCU Navy & Gold"
					onclick={() => (theme = 'gold')}
				>
					<span></span>
				</button>
			</div>
		</header>

		<div class="portal-body">
			<section class="story">
				<svg
					class="plant"
					viewBox="0 0 320 260"
					role="img"
					aria-label="A plant that grows as you sign in"
				>
					<ellipse cx="160" cy="226" rx="120" ry="24" fill="#355c36"></ellipse>
					<ellipse cx="160" cy="220" rx="17" ry="11" fill="#b27a37"></ellipse>
					<g class="sway">
						<path
							d="M160 220 C157 185 163 140 160 78"
							fill="none"
							stroke="#25703f"
							stroke-width="6"
							stroke-linecap="round"
							style={`transform-origin:160px 220px; transform:scaleY(${stem})`}
						></path>
						<g style={`transform:translateY(${tipY}px); transition:transform .35s ease-out`}>
							<g style={`transform-origin:160px 78px; transform:scale(${crown})`}>
								<path d="M160 80 C140 48 108 54 100 72 C118 94 146 96 160 80Z" fill="#4cc97a"
								></path>
								<path d="M160 80 C180 52 214 58 222 78 C202 100 174 98 160 80Z" fill="#37b566"
								></path>
							</g>
						</g>
						<g style={`transform-origin:160px 168px; transform:scale(${mid})`}>
							<path d="M160 168 C138 138 104 142 94 162 C114 184 144 186 160 168Z" fill="#3fbd6c"
							></path>
							<path d="M160 168 C182 140 218 142 228 160 C208 186 176 186 160 168Z" fill="#57d386"
							></path>
						</g>
						<g style={`transform-origin:160px 124px; transform:scale(${top})`}>
							<path d="M160 124 C142 100 114 100 104 116 C120 136 146 140 160 124Z" fill="#62dc91"
							></path>
							<path d="M160 124 C178 98 208 100 218 114 C204 136 176 140 160 124Z" fill="#43c673"
							></path>
						</g>
						<g style={`transform-origin:160px 62px; transform:scale(${bloom})`}>
							<circle cx="160" cy="40" r="15" fill="#ffd54a"></circle>
							<circle cx="181" cy="55" r="15" fill="#ffd54a"></circle>
							<circle cx="173" cy="80" r="15" fill="#ffd54a"></circle>
							<circle cx="147" cy="80" r="15" fill="#ffd54a"></circle>
							<circle cx="139" cy="55" r="15" fill="#ffd54a"></circle>
							<circle cx="160" cy="62" r="15" fill="#b27a37"></circle>
						</g>
					</g>
					<g fill="#ffd54a">
						<circle class="twinkle one" cx="70" cy="120" r="5"></circle>
						<circle class="twinkle two" cx="96" cy="70" r="4"></circle>
						<circle class="twinkle three" cx="230" cy="62" r="5"></circle>
						<circle class="twinkle four" cx="256" cy="124" r="4"></circle>
					</g>
					{#if phase === 'loading'}
						<g fill="#6fd3ff">
							<circle class="drop" cx="132" cy="170" r="4"></circle>
							<circle class="drop two" cx="188" cy="150" r="4"></circle>
							<circle class="drop three" cx="150" cy="130" r="3"></circle>
						</g>
					{/if}
				</svg>

				<h1>Help. <span class="earn">Earn.</span> <span class="grow">Grow.</span></h1>
				<div class="mission">
					<div class="mission-title">Empowering Members Through Digital Services</div>
					<div>Your Cooperative, Your Partner in Progress</div>
					<div>A Digital Service for Our Valued Members</div>
				</div>
				<div class="benefits">
					<div>
						<b class="benefit-number">01</b>
						<div><b>Dividends</b> <span>- annual patronage refunds</span></div>
					</div>
					<div>
						<b class="benefit-number">02</b>
						<div><b>Loans</b> <span>- balances & amortization</span></div>
					</div>
					<div>
						<b class="benefit-number">03</b>
						<div><b>Statements</b> <span>- downloadable PDFs</span></div>
					</div>
				</div>
			</section>

			<section class="access">
				{#if phase !== 'done'}
					<form onsubmit={submit} novalidate>
						<div class="form-heading">
							<h2>Welcome back</h2>
							<p>Sign in with your Membership ID.</p>
						</div>
						<div class="field">
							<label for="mid">Membership ID</label>
							<input
								id="mid"
								type="text"
								inputmode="numeric"
								autocomplete="username"
								placeholder="2026-0000"
								maxlength="9"
								value={memberId}
								oninput={updateMemberId}
							/>
							<div class="field-hint">Format: year-number, e.g. 2026-0000</div>
						</div>
						<div class="field">
							<label for="pw">Password</label>
							<div class="password-row">
								<input
									id="pw"
									type={showPassword ? 'text' : 'password'}
									autocomplete="current-password"
									placeholder="Enter your password"
									bind:value={password}
								/>
								<button type="button" onclick={() => (showPassword = !showPassword)}>
									{showPassword ? 'Hide' : 'Show'}
								</button>
							</div>
						</div>
						<div class="form-options">
							<label class="remember">
								<input type="checkbox" bind:checked={rememberMe} /> Remember me
							</label>
							<a href="#help">Forgot password?</a>
						</div>
						<div class="error" role="alert">{error}</div>
						<button class="submit" type="submit" disabled={phase === 'loading'}>
							{phase === 'loading' ? `Growing your account… ${progress}%` : 'Sign In'}
						</button>
						<div class="progress"><div style={`width:${progress}%`}></div></div>
						<div class="demo-hint">
							Temporary demo login: <b>2026-1111</b> / <b>silverdaddy124</b>
						</div>
						<div id="help" class="help">Need help? Visit your cooperative office.</div>
					</form>
				{:else}
					<div class="success" role="status">
						<svg
							viewBox="0 0 24 24"
							fill="none"
							stroke="currentColor"
							stroke-width="2"
							aria-hidden="true"
						>
							<circle cx="12" cy="12" r="10"></circle><path d="M7.5 12.5l3 3 6-6.5"></path>
						</svg>
						<h2>You're in!</h2>
						<p>Signed in as member <b>{memberId}</b></p>
						<button type="button" onclick={reset}>Replay animation</button>
					</div>
				{/if}
			</section>
		</div>
	</main>
</div>

<style>
	:global(*) {
		box-sizing: border-box;
	}
	:global(html, body) {
		margin: 0;
		min-height: 100%;
	}
	:global(body) {
		font-family: 'Plus Jakarta Sans', system-ui, sans-serif;
	}
	:global(button, input) {
		font: inherit;
	}
	.royal {
		--page: linear-gradient(135deg, #050b24 0%, #122a7a 50%, #0a6fb8 100%);
		--hero: linear-gradient(165deg, #0b1440, #16307f);
		--card: #0f1a3d;
		--text: #fff;
		--muted: #b9c6ee;
		--line: rgba(255, 255, 255, 0.14);
		--field: rgba(255, 255, 255, 0.07);
		--fieldline: #6f82bd;
		--accent: #4cc9ff;
		--btn: linear-gradient(90deg, #4cc9ff, #8fe0ff);
		--btntext: #06163a;
		--earn: #ffd54a;
		--grow: #3fdc8c;
	}
	.sky {
		--page: linear-gradient(135deg, #dcecff 0%, #f6fbff 45%, #c9e2fb 100%);
		--hero: linear-gradient(165deg, #eaf4ff, #cfe4fb);
		--card: #fff;
		--text: #11214a;
		--muted: #43557f;
		--line: rgba(17, 33, 74, 0.14);
		--field: #f4f8fe;
		--fieldline: #7787ab;
		--accent: #1458c9;
		--btn: linear-gradient(90deg, #1458c9, #1d6fd8);
		--btntext: #fff;
		--earn: #9a6200;
		--grow: #0f7a45;
	}
	.gold {
		--page: linear-gradient(135deg, #070d1f 0%, #17264d 58%, #8a6a14 100%);
		--hero: linear-gradient(165deg, #131c3a, #1b2150);
		--card: #111a33;
		--text: #fff;
		--muted: #c3cbe3;
		--line: rgba(255, 255, 255, 0.14);
		--field: rgba(255, 255, 255, 0.07);
		--fieldline: #7480a6;
		--accent: #ffd04a;
		--btn: linear-gradient(90deg, #f2b824, #ffdc6b);
		--btntext: #17203f;
		--earn: #ffd54a;
		--grow: #3fdc8c;
	}
	.page {
		min-height: 100vh;
		padding: 32px 16px;
		display: flex;
		align-items: center;
		justify-content: center;
		background: var(--page);
		background-size: 180% 180%;
		animation: drift 16s ease infinite;
		color: var(--text);
	}
	.portal {
		width: 100%;
		max-width: 1080px;
		border-radius: 28px;
		overflow: hidden;
		background: var(--card);
		border: 1px solid var(--line);
		box-shadow: 0 30px 80px rgba(0, 0, 0, 0.35);
		animation: rise 0.7s ease both;
	}
	.portal-header {
		display: flex;
		flex-wrap: wrap;
		align-items: center;
		justify-content: space-between;
		gap: 16px;
		padding: 20px 28px;
		border-bottom: 1px solid var(--line);
	}
	.brand,
	.brand-copy {
		display: flex;
	}
	.brand {
		align-items: center;
		gap: 14px;
		color: var(--text);
		text-decoration: none;
	}
	.brand-copy {
		flex-direction: column;
		gap: 2px;
	}
	.logo {
		width: 52px;
		height: 52px;
		flex-shrink: 0;
		border-radius: 14px;
		border: 2px dashed var(--fieldline);
		display: flex;
		align-items: center;
		justify-content: center;
		font-size: 11px;
		font-weight: 700;
		color: var(--muted);
	}
	.company-name {
		font-size: 18px;
		font-weight: 800;
	}
	.portal-name {
		font-size: 13px;
		color: var(--muted);
	}
	.themes {
		display: flex;
		align-items: center;
		gap: 4px;
	}
	.theme-button {
		width: 44px;
		height: 44px;
		border-radius: 50%;
		border: 2px solid transparent;
		background: transparent;
		padding: 7px;
		cursor: pointer;
	}
	.theme-button.active {
		border-color: var(--accent);
	}
	.theme-button span {
		display: block;
		width: 100%;
		height: 100%;
		border-radius: 50%;
	}
	.royal-swatch span {
		background: linear-gradient(135deg, #0b1440, #2563eb, #22d3ee);
	}
	.sky-swatch span {
		background: linear-gradient(135deg, #bfdbfe, #fff, #bfdbfe);
	}
	.gold-swatch span {
		background: linear-gradient(135deg, #0b1330, #1e2a55, #e9b52c);
	}
	.portal-body {
		display: flex;
		flex-wrap: wrap;
	}
	.story {
		flex: 1 1 420px;
		min-width: 0;
		box-sizing: border-box;
		padding: 32px 36px 36px;
		background: var(--hero);
		display: flex;
		flex-direction: column;
		gap: 18px;
	}
	.plant {
		width: 100%;
		max-width: 340px;
		align-self: center;
	}
	.sway {
		transform-origin: 160px 220px;
		animation: sway 5s ease-in-out infinite;
	}
	h1 {
		margin: 0;
		font-size: 42px;
		line-height: 1.15;
		font-weight: 800;
		letter-spacing: -1px;
	}
	.earn {
		color: var(--earn);
	}
	.grow {
		color: var(--grow);
	}
	.mission {
		display: flex;
		flex-direction: column;
		gap: 8px;
		font-size: 13px;
		color: var(--muted);
	}
	.mission-title {
		font-size: 20px;
		font-weight: 700;
		line-height: 1.35;
		color: var(--text);
	}
	.benefits {
		display: flex;
		flex-direction: column;
		font-size: 14px;
	}
	.benefits > div {
		display: flex;
		gap: 18px;
		padding: 13px 0;
		border-top: 1px solid var(--line);
	}
	.benefits > div:last-child {
		border-bottom: 1px solid var(--line);
	}
	.benefit-number {
		color: var(--accent);
	}
	.benefits span {
		color: var(--muted);
	}
	.access {
		flex: 1 1 380px;
		min-width: 0;
		box-sizing: border-box;
		padding: 40px 36px;
		display: flex;
		flex-direction: column;
		justify-content: center;
	}
	form {
		display: flex;
		flex-direction: column;
		gap: 18px;
		width: 100%;
		max-width: 400px;
		margin: 0 auto;
	}
	.form-heading {
		display: flex;
		flex-direction: column;
		gap: 6px;
	}
	h2 {
		margin: 0;
		font-size: 30px;
		font-weight: 800;
	}
	.form-heading p {
		margin: 0;
		font-size: 15px;
		color: var(--muted);
	}
	.field {
		display: flex;
		flex-direction: column;
		gap: 8px;
	}
	.field label {
		font-size: 14px;
		font-weight: 700;
	}
	.field input {
		height: 52px;
		width: 100%;
		box-sizing: border-box;
		padding: 0 16px;
		border-radius: 14px;
		border: 1.5px solid var(--fieldline);
		background: var(--field);
		color: var(--text);
		font-size: 16px;
		font-weight: 500;
	}
	.field:first-of-type input {
		font-size: 18px;
		font-weight: 600;
		letter-spacing: 2px;
	}
	input::placeholder {
		color: var(--muted);
		opacity: 0.8;
	}
	.field-hint {
		font-size: 12px;
		color: var(--muted);
	}
	.password-row {
		display: flex;
		gap: 8px;
	}
	.password-row input {
		flex: 1;
		min-width: 0;
	}
	.password-row button {
		width: 72px;
		height: 52px;
		border-radius: 14px;
		border: 1.5px solid var(--fieldline);
		background: transparent;
		color: var(--text);
		font-size: 13px;
		font-weight: 700;
		cursor: pointer;
	}
	.form-options {
		display: flex;
		flex-wrap: wrap;
		align-items: center;
		justify-content: space-between;
		gap: 8px;
		font-size: 14px;
	}
	.remember {
		display: flex;
		align-items: center;
		gap: 8px;
		min-height: 44px;
		cursor: pointer;
	}
	.remember input {
		width: 18px;
		height: 18px;
		accent-color: var(--accent);
	}
	a {
		color: var(--accent);
		text-decoration: none;
	}
	a:hover {
		color: var(--text);
	}
	.form-options a {
		display: inline-flex;
		align-items: center;
		min-height: 44px;
		font-weight: 700;
	}
	.demo-hint {
		padding: 12px;
		border: 1px solid var(--line);
		border-radius: 12px;
		color: var(--muted);
		font-size: 12px;
		line-height: 1.6;
		text-align: center;
	}
	.demo-hint b {
		color: var(--text);
	}
	input:focus-visible,
	button:focus-visible,
	a:focus-visible {
		outline: 3px solid var(--accent);
		outline-offset: 2px;
	}
	.error {
		min-height: 20px;
		font-size: 14px;
		font-weight: 600;
		color: var(--earn);
	}
	.submit {
		position: relative;
		overflow: hidden;
		height: 54px;
		border: 0;
		border-radius: 14px;
		background: var(--btn);
		color: var(--btntext);
		font-size: 16px;
		font-weight: 800;
		cursor: pointer;
	}
	.submit:disabled {
		cursor: wait;
	}
	.progress {
		height: 6px;
		border-radius: 6px;
		background: var(--line);
		overflow: hidden;
	}
	.progress div {
		height: 100%;
		background: var(--grow);
		transition: width 0.2s linear;
	}
	.help {
		font-size: 13px;
		text-align: center;
		color: var(--muted);
	}
	.success {
		display: flex;
		flex-direction: column;
		align-items: center;
		gap: 16px;
		text-align: center;
		animation: rise 0.6s ease both;
	}
	.success svg {
		width: 76px;
		height: 76px;
		color: var(--grow);
	}
	.success p {
		margin: 0;
		font-size: 15px;
		color: var(--muted);
	}
	.success p b {
		color: var(--text);
	}
	.success button {
		height: 48px;
		padding: 0 24px;
		border-radius: 14px;
		border: 1.5px solid var(--fieldline);
		background: transparent;
		color: var(--text);
		font-size: 14px;
		font-weight: 700;
		cursor: pointer;
	}
	.twinkle {
		animation: twinkle 2.8s ease-in-out infinite;
	}
	.twinkle.one {
		animation-duration: 2.6s;
	}
	.twinkle.two {
		animation-duration: 3.1s;
		animation-delay: 0.5s;
	}
	.twinkle.three {
		animation-duration: 2.8s;
		animation-delay: 0.9s;
	}
	.twinkle.four {
		animation-duration: 3.4s;
		animation-delay: 0.2s;
	}
	.drop {
		animation: drop 1s linear infinite;
	}
	.drop.two {
		animation-delay: 0.35s;
	}
	.drop.three {
		animation-delay: 0.65s;
	}
	@keyframes drift {
		0% {
			background-position: 0% 50%;
		}
		50% {
			background-position: 100% 50%;
		}
		100% {
			background-position: 0% 50%;
		}
	}
	@keyframes sway {
		0%,
		100% {
			transform: rotate(-2deg);
		}
		50% {
			transform: rotate(2deg);
		}
	}
	@keyframes twinkle {
		0%,
		100% {
			opacity: 0.35;
			transform: translateY(0);
		}
		50% {
			opacity: 1;
			transform: translateY(-7px);
		}
	}
	@keyframes rise {
		from {
			opacity: 0;
			transform: translateY(18px);
		}
		to {
			opacity: 1;
			transform: none;
		}
	}
	@keyframes drop {
		0% {
			opacity: 0;
			transform: translateY(-30px);
		}
		30% {
			opacity: 1;
		}
		100% {
			opacity: 0;
			transform: translateY(55px);
		}
	}
	@media (max-width: 800px) {
		.page {
			align-items: flex-start;
			padding: 16px 10px;
		}
		.portal {
			border-radius: 22px;
		}
		.portal-header {
			padding: 16px 18px;
		}
		.story,
		.access {
			flex-basis: 100%;
		}
		.story {
			padding: 24px 22px 28px;
		}
		.access {
			padding: 32px 22px;
		}
		h1 {
			font-size: 36px;
		}
	}
	@media (max-width: 430px) {
		.brand {
			gap: 10px;
		}
		.logo {
			width: 44px;
			height: 44px;
		}
		.company-name {
			font-size: 15px;
		}
		.portal-header {
			gap: 10px;
		}
		.theme-button {
			width: 40px;
			height: 40px;
		}
		h1 {
			font-size: 32px;
		}
	}
	@media (prefers-reduced-motion: reduce) {
		:global(*) {
			animation: none !important;
			transition: none !important;
		}
	}
</style>
