<script lang="ts">
	import logo from '#lib/assets/qcu-cooperative-logo.png';

	type Theme = 'gold' | 'royal' | 'sky';

	let theme = $state<Theme>('gold');
	let amount = $state(20000);
	let term = $state(6);
	let rate = $state(1);
	let share = $state(10000);
	let buy = $state(12000);
	let divRate = $state(5);
	let patRate = $state(2);
	let stars = $state(0);
	let tags = $state<string[]>([]);
	let sent = $state(false);

	const themeNames: Record<Theme, string> = {
		gold: 'QCU Navy & Gold',
		royal: 'Midnight Royal',
		sky: 'Campus Sky Mist'
	};
	const themeSwatches: Record<Theme, string> = {
		gold: 'linear-gradient(135deg,#0b1330,#e9b52c)',
		royal: 'linear-gradient(135deg,#0b1440,#22d3ee)',
		sky: 'linear-gradient(135deg,#bfdbfe,#ffffff)'
	};
	const order: Theme[] = ['gold', 'royal', 'sky'];

	const peso = (value: number) =>
		`₱${value.toLocaleString('en-PH', { minimumFractionDigits: 2, maximumFractionDigits: 2 })}`;
	const whole = (value: number) => `₱${value.toLocaleString('en-PH')}`;

	function nextTheme() {
		theme = order[(order.indexOf(theme) + 1) % order.length];
	}

	function toggleTag(label: string) {
		sent = false;
		tags = tags.includes(label) ? tags.filter((tag) => tag !== label) : [...tags, label];
	}

	const monthly = $derived.by(() => {
		const r = rate / 100;
		return r === 0 ? amount / term : (amount * r) / (1 - Math.pow(1 + r, -term));
	});
	const interest = $derived(Math.max(0, monthly * term - amount));
	const dividend = $derived((share * divRate) / 100);
	const patronage = $derived((buy * patRate) / 100);
	const sentNote = $derived(sent ? (stars ? 'Thank you! (Preview only — nothing is sent yet.)' : 'Please choose a star rating first.') : '');
</script>

<svelte:head>
	<title>Membership Portal — Guest</title>
	<link rel="preconnect" href="https://fonts.googleapis.com" />
	<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin="anonymous" />
	<link href="https://fonts.googleapis.com/css2?family=Plus+Jakarta+Sans:wght@400;500;600;700;800&display=swap" rel="stylesheet" />
</svelte:head>

<div id="top" class="guest-page {theme}">
	<div class="nav-wrap">
		<nav aria-label="Main">
			<a href="#top" aria-label="Back to top" class="logo-link"><img src={logo} alt="QCU Consumers Cooperative logo" /></a>
			<div class="nav-links">
				<a class="navlink" href="#loans">Loans</a>
				<a class="navlink" href="#dividends">Dividends</a>
				<a class="navlink" href="#join">How to Join</a>
				<a class="navlink" href="#faq">FAQs</a>
			</div>
			<button type="button" class="theme-toggle" onclick={nextTheme} aria-label="Change theme" title={themeNames[theme]}>
				<span style={`background:${themeSwatches[theme]}`}></span>
			</button>
			<a class="btn nav-login" href="/login" data-sveltekit-reload>Log in →</a>
		</nav>
	</div>

	<header class="hero">
		<div class="sec split hero-content">
			<div>
				<h2 class="pill">Membership Portal · Guest mode</h2>
				<h1 class="h1">
					<span class="mask"><span>Your membership,</span></span>
					<span class="mask"><span class="shine">your community.</span></span>
				</h1>
				<p class="lead">Plan a loan, estimate your dividends and see how to join — no account needed. Members can log in for their records.</p>
				<div class="actions">
					<a class="btn" href="/login" data-sveltekit-reload>Log in →</a>
					<a class="btn" href="#join">How to join ↓</a>
				</div>
			</div>
			<div class="card float account-preview">
				<div class="field"><span>QCU Cooperative</span><span class="accent">Guest preview</span></div>
				<div class="small preview-label">Share capital</div>
				<div class="blurred-preview" aria-hidden="true">₱00,000.00</div>
				<div class="result preview-results">
					<div>Dividends<b aria-hidden="true" class="blurred">₱0,000</b></div>
					<div>Loan balance<b aria-hidden="true" class="blurred">₱0,000</b></div>
				</div>
				<p class="small preview-lock">🔒︎ Log in to see your own account.</p>
			</div>
		</div>
	</header>

	<section class="sec previews" aria-label="What you can do here">
		<h2 class="pill">Previews</h2>
		<h2 class="h2"><span class="mask"><span>Everything in <span class="shine">one place</span></span></span></h2>
		<div class="grid preview-grid">
			<a class="card lift preview-card" href="/login" data-sveltekit-reload><span class="doc"><span class="ln half"></span><span class="ln"></span><span class="ln three-quarter"></span></span><b>Find a form</b><span class="small block">The simplified paperworks.</span><span class="small accent block">Log in to use →</span></a>
			<a class="card lift preview-card" href="/login" data-sveltekit-reload><span class="doc"><span class="doc-row"><span class="ln two-fifth"></span><span class="ln fifth accent-line"></span></span><span class="doc-row"><span class="ln over-half"></span><span class="ln fifth accent-line"></span></span></span><b>Get a statement</b><span class="small block">Your account on record.</span><span class="small accent block">Log in to use →</span></a>
			<a class="card lift preview-card" href="/login" data-sveltekit-reload><span class="doc"><span class="ln bar"><span class="ln sixty accent-line"></span></span><span class="ln over-third"></span></span><b>Manage a loan</b><span class="small block">As you keep on moving forward.</span><span class="small accent block">Log in to use →</span></a>
			<a class="card lift preview-card" href="#loans"><span class="doc chart"><span class="chart-bar short"></span><span class="chart-bar medium"></span><span class="chart-bar tall"></span></span><b>Plan a loan</b><span class="small block">See what you can borrow.</span><span class="small accent block">Try it now →</span></a>
			<a class="card lift preview-card" href="#feedback"><span class="doc stars-preview">★★★★★</span><b>Share feedback</b><span class="small block">As your voice matters.</span><span class="small accent block">Try it now →</span></a>
		</div>
	</section>

	<div class="section-alt">
		<section id="loans" class="sec split">
			<div>
				<h2 class="pill">Loans</h2>
				<h2 class="h2"><span class="mask"><span>Borrow from your</span></span><span class="mask"><span class="shine">cooperative</span></span></h2>
				<p class="lead">Use the calculator to plan a loan, then apply at the coop office.</p>
				<div class="ready">
					<h2 class="h2 ready-title"><span class="mask"><span>Ready to <span class="shine">apply?</span></span></span></h2>
					<a class="btn" href="/login" data-sveltekit-reload>Log in →</a>
				</div>
			</div>
			<div class="card calculator">
				<b class="calculator-title">Loan Estimator</b>
				<div>
					<label class="field" for="amt"><span>Loan amount</span><span class="accent">{whole(amount)}</span></label>
					<input id="amt" type="range" min="5000" max="100000" step="1000" bind:value={amount} />
				</div>
				<div role="group" aria-label="Loan term" class="term-options">
					<button type="button" class="opt" aria-pressed={term === 3} onclick={() => (term = 3)}>3 months</button>
					<button type="button" class="opt" aria-pressed={term === 6} onclick={() => (term = 6)}>6 months</button>
					<button type="button" class="opt" aria-pressed={term === 12} onclick={() => (term = 12)}>12 months</button>
				</div>
				<div>
					<label class="field" for="rate"><span>Sample interest per month</span><span class="accent">{rate}%</span></label>
					<input id="rate" type="range" min="0" max="3" step="0.25" bind:value={rate} />
				</div>
				<div class="result" aria-live="polite">
					<div>Monthly amortization<b>{peso(monthly)}</b></div>
					<div>Total interest<b>{peso(interest)}</b></div>
					<div>Total to repay<b>{peso(monthly * term)}</b></div>
				</div>
				<div class="small">Estimate only, on a diminishing balance. The rate and amount range are samples, not coop policy — confirm actual terms and fees at the coop office.</div>
			</div>
		</section>
	</div>

	<section id="dividends" class="sec split">
		<div class="card calculator">
			<b class="calculator-title">Share Capital &amp; Dividend Estimator</b>
			<div><label class="field" for="share"><span>Share capital</span><span class="accent">{whole(share)}</span></label><input id="share" type="range" min="1000" max="100000" step="1000" bind:value={share} /></div>
			<div><label class="field" for="buy"><span>Yearly coop purchases</span><span class="accent">{whole(buy)}</span></label><input id="buy" type="range" min="0" max="60000" step="500" bind:value={buy} /></div>
			<div><label class="field" for="dr"><span>Sample dividend rate</span><span class="accent">{divRate}%</span></label><input id="dr" type="range" min="0" max="10" step="0.5" bind:value={divRate} /></div>
			<div><label class="field" for="pr"><span>Sample patronage refund rate</span><span class="accent">{patRate}%</span></label><input id="pr" type="range" min="0" max="5" step="0.5" bind:value={patRate} /></div>
			<div class="result" aria-live="polite"><div>Dividend<b>{peso(dividend)}</b></div><div>Patronage refund<b>{peso(patronage)}</b></div><div>Estimated yearly<b>{peso(dividend + patronage)}</b></div></div>
			<div class="small">Illustration only, not a promise of returns. Actual rates and computation depend on coop performance and policy.</div>
		</div>
		<div>
			<h2 class="pill">Dividends</h2>
			<h2 class="h2"><span class="mask"><span>Let your share capital</span></span><span class="mask"><span class="shine">work for you</span></span></h2>
			<p class="lead">Declared annually, subject to coop performance and General Assembly approval.</p>
		</div>
	</section>

	<div class="section-alt">
		<section id="feedback" class="sec split">
			<div>
				<h2 class="pill">Community</h2>
				<h2 class="h2"><span class="mask"><span>More than a membership.</span></span><span class="mask"><span class="shine">A community.</span></span></h2>
				<p class="lead">Your participation helps build a stronger cooperative for everyone.</p>
				<div class="grid quotes">
					<div class="card float small">“[Member quote — add with their permission]”</div>
					<div class="card float small delayed">“[Member quote — add with their permission]”</div>
				</div>
			</div>
			<div class="card feedback-card">
				<div class="score" aria-live="polite">{stars ? `${stars}.0` : '—'}</div>
				<div class="small">{stars ? 'Your rating' : 'Tap a star to rate'}</div>
				<div role="group" aria-label="Your rating" class="rating">
					{#each [1, 2, 3, 4, 5] as number}
						<button type="button" onclick={() => { stars = number; sent = false; }} aria-label={`${number} of 5 stars`} aria-pressed={number === stars} style={`color:${number <= stars ? '#e5a91c' : '#8590ad'}`}>★</button>
					{/each}
				</div>
				<div class="tag-options">
					{#each ['Friendly staff', 'Fair prices', 'Fast service', 'Needs improvement'] as label}
						<button type="button" class="opt" aria-pressed={tags.includes(label)} onclick={() => toggleTag(label)}>{label}</button>
					{/each}
				</div>
				<button type="button" class="btn feedback-button" onclick={() => (sent = true)}>Share feedback</button>
				<div role="status" class="small sent-note">{sentNote}</div>
			</div>
		</section>
	</div>

	<section id="join" class="sec">
		<h2 class="pill">How to Join</h2>
		<h2 class="h2"><span class="mask"><span>Five steps to <span class="shine">joining</span></span></span></h2>
		<p class="lead">Primarily open to QCU employees per coop policy; student programs may be offered — inquire at the office.</p>
		<div class="split join-layout">
			<ol class="steps">
				<li class="reveal card lift"><b>01 · Check eligibility</b><div class="lead step-copy">Generally open to QCU employees (e.g., with at least 2 years of service). Confirm criteria with the coop office.</div></li>
				<li class="reveal card lift"><b>02 · Prepare requirements</b><div class="lead step-copy">Valid ID, QCU Employee ID, recent photo, and initial share capital as prescribed by policy.</div></li>
				<li class="reveal card lift"><b>03 · Submit your application</b><div class="lead step-copy">File your documents at the coop office, or reach us by email or phone.</div></li>
				<li class="reveal card lift"><b>04 · Orientation &amp; approval</b><div class="lead step-copy">Attend orientation if scheduled; applications are reviewed per policy before activation.</div></li>
				<li class="reveal card lift"><b>05 · Save &amp; access services</b><div class="lead step-copy">Begin your capital build-up and access member services. Welcome aboard.</div></li>
			</ol>
			<div>
				<h2 class="pill">Requirements</h2>
				<div class="requirements">
					<div class="slide card requirement"><span class="accent">✓</span> Valid government ID</div>
					<div class="slide card requirement"><span class="accent">✓</span> QCU Employee ID</div>
					<div class="slide card requirement"><span class="accent">✓</span> Recent 1×1 photo</div>
					<div class="slide card requirement"><span class="accent">✓</span> Initial share capital &amp; membership fee</div>
				</div>
				<p class="small">Amounts are set by policy and may change — confirm at the coop office.</p>
			</div>
		</div>
	</section>

	<section id="faq" class="sec faq">
		<h2 class="pill">FAQs</h2>
		<h2 class="h2"><span class="mask"><span>Common <span class="shine">questions</span></span></span></h2>
		<div class="faq-list">
			<details><summary>Who can join?</summary><p>Primarily QCU employees, subject to coop policies. Please check with the office for any updates.</p></details>
			<details><summary>How much is the initial share capital?</summary><p>Set by policy and may change from time to time. Contact the coop office for current amounts and payment options.</p></details>
			<details><summary>Can students join?</summary><p>Student participation may be offered via specific programs. Please inquire with the coop for availability.</p></details>
			<details><summary>Where do I submit requirements?</summary><p>File your documents at the coop office during business hours (Mon–Fri, 8:00 AM–5:00 PM), or reach us by email or phone.</p></details>
		</div>
	</section>

	<section class="sec final-section">
		<div class="card reveal final-card">
			<h2><span class="mask"><span>Ready to be a member-owner?</span></span></h2>
			<p>Help your community, earn from what you already spend, and grow your savings — help · earn · grow.</p>
			<div class="actions final-actions">
				<a class="btn" href="https://qcu-mainhub.vercel.app/#contact" target="_blank" rel="noopener">Visit the coop office →</a>
				<a class="btn" href="/login" data-sveltekit-reload>Member login →</a>
			</div>
		</div>
	</section>

	<footer>
		<div>© 2026 Quezon City University Consumers Cooperative</div>
		<b>Your membership, your community.</b>
	</footer>
</div>

<style>
	:global(*) { box-sizing: border-box; }
	:global(html) { scroll-behavior: smooth; }
	:global(body) { margin: 0; }
	:global(button, input) { font: inherit; }

	.gold {
		--bg:#0a1126; --bg2:#101a36; --card:#17213f; --text:#fff; --muted:#bcc6e2;
		--line:rgba(255,255,255,.15); --accent:#ffd04a;
		--btn:linear-gradient(110deg,#f2b824,#ffe27d,#f2a824); --btntext:#17203f;
		--nav:rgba(13,21,45,.74); --shine:linear-gradient(100deg,#e5a91c,#fff0b0,#e5a91c,#ffd04a);
	}
	.royal {
		--bg:#06102e; --bg2:#0b1a47; --card:#11245c; --text:#fff; --muted:#bacbf2;
		--line:rgba(255,255,255,.16); --accent:#5fd2ff;
		--btn:linear-gradient(110deg,#4cc9ff,#a5e8ff,#38b6ff); --btntext:#06163a;
		--nav:rgba(8,20,58,.74); --shine:linear-gradient(100deg,#e5a91c,#fff0b0,#e5a91c,#ffd04a);
	}
	.sky {
		--bg:#f3f8ff; --bg2:#e3efff; --card:#fff; --text:#10214a; --muted:#43557f;
		--line:rgba(16,33,74,.15); --accent:#1253bd;
		--btn:linear-gradient(110deg,#1253bd,#2270d6,#0f4aa8); --btntext:#fff;
		--nav:rgba(255,255,255,.76); --shine:linear-gradient(100deg,#7a5200,#a87400,#7a5200,#8f6200);
	}

	.guest-page { background:var(--bg); color:var(--text); font-family:'Plus Jakarta Sans',system-ui,sans-serif; overflow-x:clip; }
	a { color:var(--accent); text-decoration:none; }
	a:hover { color:var(--text); }
	.sec { box-sizing:border-box; max-width:1120px; margin:0 auto; padding:84px 20px; scroll-margin-top:84px; }
	.split { display:grid; grid-template-columns:repeat(auto-fit,minmax(min(100%,420px),1fr)); gap:44px; align-items:center; }
	.grid { display:grid; grid-template-columns:repeat(auto-fit,minmax(min(100%,200px),1fr)); gap:16px; }
	.card { background:var(--card); border:1px solid var(--line); border-radius:24px; padding:24px; box-sizing:border-box; }
	.accent { color:var(--accent); }
	.block { display:block; }
	.small { font-size:12px; line-height:1.6; color:var(--muted); }
	.lift { transition:transform .35s cubic-bezier(.2,1.4,.4,1),border-color .35s,box-shadow .35s; }
	.lift:hover { transform:translateY(-7px); border-color:var(--accent); box-shadow:0 22px 44px rgba(0,0,0,.25); }

	.nav-wrap { position:sticky; top:16px; z-index:50; height:0; display:flex; justify-content:center; }
	nav { box-sizing:border-box; height:60px; max-width:calc(100% - 24px); display:flex; align-items:center; gap:6px; padding:0 10px; border-radius:999px; background:var(--nav); backdrop-filter:blur(14px); border:1px solid var(--line); box-shadow:0 12px 34px rgba(0,0,0,.25); }
	.logo-link { display:flex; flex-shrink:0; }
	.logo-link img { width:66px; height:36px; object-fit:contain; border-radius:999px; background:#fff; }
	.nav-links { display:flex; overflow-x:auto; min-width:0; scrollbar-width:none; }
	.navlink { display:inline-flex; align-items:center; min-height:40px; padding:0 12px; border-radius:999px; color:var(--text); font-size:14px; font-weight:700; white-space:nowrap; transition:transform .25s; }
	.navlink:hover { background:var(--line); color:var(--text); transform:translateY(-2px); }
	.theme-toggle { flex-shrink:0; width:40px; height:40px; border-radius:50%; border:2px solid var(--accent); padding:5px; background:transparent; cursor:pointer; }
	.theme-toggle span { display:block; width:100%; height:100%; border-radius:50%; }

	.pill { display:inline-block; margin:0; padding:7px 16px; border-radius:999px; background:var(--btn); color:var(--btntext); font-size:12px; font-weight:800; text-transform:uppercase; letter-spacing:2px; animation:pill 1s cubic-bezier(.2,.8,.2,1) both; }
	.mask { display:block; overflow:hidden; padding-bottom:.08em; }
	.mask>span { display:block; animation:lift 1s cubic-bezier(.2,.8,.2,1) both; }
	.h1 { margin:16px 0; font-size:clamp(38px,6vw,68px); line-height:1.1; font-weight:800; letter-spacing:-2px; }
	.h2 { margin:14px 0; font-size:clamp(30px,4.4vw,46px); line-height:1.14; font-weight:800; letter-spacing:-1px; }
	.shine { background:var(--shine); background-size:250% 100%; -webkit-background-clip:text; background-clip:text; color:transparent; animation:shimmer 4s linear infinite; }
	.lead { margin:0; font-size:17px; line-height:1.7; color:var(--muted); }
	.btn { display:inline-flex; align-items:center; justify-content:center; min-height:48px; padding:0 24px; border:0; border-radius:999px; background:var(--btn); background-size:220% 100%; color:var(--btntext); font:800 15px 'Plus Jakarta Sans',system-ui,sans-serif; cursor:pointer; animation:shine 5s ease infinite; transition:transform .25s,box-shadow .25s; }
	.btn:hover { color:var(--btntext); transform:translateY(-3px) scale(1.03); box-shadow:0 14px 30px rgba(0,0,0,.3); }
	.btn:active { transform:scale(.97); }
	.nav-login { min-height:40px; padding:0 16px; white-space:nowrap; }

	.hero { background:radial-gradient(circle at 85% 15%,rgba(233,181,44,.22),transparent 40%),radial-gradient(circle at 10% 90%,rgba(56,130,246,.25),transparent 45%); }
	.hero-content { padding-top:130px; }
	.actions { display:flex; flex-wrap:wrap; gap:14px; margin-top:28px; }
	.account-preview { max-width:420px; width:100%; justify-self:center; }
	.field { display:flex; justify-content:space-between; gap:12px; font-size:14px; font-weight:700; }
	.preview-label { margin:24px 0 8px; }
	.blurred-preview { font-size:38px; font-weight:800; filter:blur(8px); }
	.preview-results { margin-top:18px; }
	.preview-lock { margin:18px 0 0; text-align:center; }
	.blurred { filter:blur(6px); }
	.float { animation:float 5s ease-in-out infinite; }

	.previews { padding-top:30px; }
	.preview-grid { margin-top:26px; }
	.preview-card { display:block; height:100%; color:var(--text); }
	.preview-card:hover { color:var(--text); }
	.doc { height:96px; border-radius:14px; background:var(--bg2); padding:14px; display:flex; flex-direction:column; justify-content:center; gap:8px; margin-bottom:16px; }
	.ln { display:block; height:7px; border-radius:7px; background:var(--line); }
	.half { width:50%; } .three-quarter { width:75%; } .two-fifth { width:40%; } .fifth { width:20%; } .over-half { width:55%; } .over-third { width:45%; }
	.doc-row { display:flex; justify-content:space-between; }
	.accent-line { background:var(--accent); }
	.bar { height:12px; } .sixty { width:60%; height:12px; background:var(--btn); }
	.chart { flex-direction:row; align-items:flex-end; }
	.chart-bar { flex:1; border-radius:5px; background:var(--line); } .chart-bar.short { height:30%; } .chart-bar.medium { height:55%; } .chart-bar.tall { height:100%; background:var(--btn); }
	.stars-preview { flex-direction:row; align-items:center; font-size:26px; color:var(--accent); letter-spacing:4px; }

	.section-alt { background:var(--bg2); }
	.ready { margin-top:34px; } .ready-title { font-size:32px; }
	.calculator { display:flex; flex-direction:column; gap:16px; }
	.calculator-title { font-size:20px; }
	input[type=range] { width:100%; height:32px; margin:0; accent-color:var(--accent); cursor:pointer; }
	.term-options { display:flex; flex-wrap:wrap; gap:10px; }
	.opt { min-height:44px; padding:0 18px; border-radius:999px; border:1.5px solid var(--line); background:transparent; color:var(--text); font:700 14px 'Plus Jakarta Sans',system-ui,sans-serif; cursor:pointer; transition:transform .25s,background .25s; }
	.opt:hover { transform:translateY(-2px); border-color:var(--accent); }
	.opt[aria-pressed="true"] { background:var(--btn); color:var(--btntext); border-color:transparent; }
	.result { display:grid; grid-template-columns:repeat(auto-fit,minmax(130px,1fr)); gap:12px; }
	.result div { padding:16px; border-radius:16px; background:var(--bg2); font-size:12px; color:var(--muted); }
	.result b { display:block; margin-top:6px; font-size:22px; color:var(--text); }

	.quotes { margin-top:26px; } .delayed { animation-delay:1.5s; }
	.feedback-card { text-align:center; }
	.score { font-size:56px; font-weight:800; } .rating { display:flex; justify-content:center; gap:4px; margin:14px 0; }
	.rating button { width:48px; height:48px; border:0; background:transparent; cursor:pointer; font-size:34px; }
	.tag-options { display:flex; flex-wrap:wrap; justify-content:center; gap:8px; }
	.feedback-button { margin-top:18px; } .sent-note { min-height:20px; margin-top:8px; }

	.join-layout { align-items:start; margin-top:34px; }
	.steps { list-style:none; margin:0; padding:0 0 0 22px; border-left:3px solid var(--accent); display:flex; flex-direction:column; gap:16px; }
	.step-copy { font-size:15px; } .requirements { display:flex; flex-direction:column; gap:12px; margin:18px 0 12px; }
	.requirement { padding:18px; }
	.faq { max-width:820px; padding-top:20px; }
	.faq-list { display:flex; flex-direction:column; gap:10px; }
	details { background:var(--card); border:1px solid var(--line); border-radius:16px; padding:0 20px; }
	summary { display:flex; justify-content:space-between; gap:16px; align-items:center; min-height:60px; font-weight:700; cursor:pointer; list-style:none; }
	summary::-webkit-details-marker { display:none; } summary::after { content:'+'; font-size:24px; color:var(--accent); } details[open] summary::after { content:'−'; }
	details p { margin:0 0 18px; line-height:1.65; color:var(--muted); }
	.slide { animation:slidein .8s ease both; }
	.final-section { padding-top:20px; }
	.final-card { text-align:center; padding:44px 24px; color:#fff; background:radial-gradient(circle at 10% 0%,rgba(255,255,255,.2),transparent 35%),linear-gradient(120deg,#16306e,#2457b8,#12704f); }
	.final-card h2 { margin:0 0 10px; font-size:32px; } .final-card p { margin:0 0 24px; line-height:1.6; }
	.final-actions { justify-content:center; margin-top:0; }
	footer { padding:32px 20px 100px; text-align:center; background:#061d3f; color:#c8d6f0; font-size:14px; line-height:1.8; } footer b { color:#ffd54a; }

	@keyframes pill { from { opacity:0; letter-spacing:7px; clip-path:inset(0 100% 0 0 round 999px); } to { opacity:1; letter-spacing:2px; clip-path:inset(0 0 0 0 round 999px); } }
	@keyframes lift { from { transform:translateY(105%); } to { transform:translateY(0); } }
	@keyframes shimmer { from { background-position:100% 0; } to { background-position:-150% 0; } }
	@keyframes shine { 0%,100% { background-position:0 0; } 50% { background-position:100% 0; } }
	@keyframes slidein { from { opacity:0; transform:translateX(-60px); } to { opacity:1; transform:none; } }
	@keyframes up { from { opacity:0; transform:translateY(36px); } to { opacity:1; transform:none; } }
	@keyframes float { 50% { transform:translateY(-12px); } }

	@supports (animation-timeline: view()) {
		.pill { animation-timing-function:linear; animation-timeline:view(); animation-range:entry 0% cover 22%; }
		.mask>span { animation-timing-function:linear; animation-timeline:view(); animation-range:entry 0% cover 22%; }
		.reveal { animation:up linear both; animation-timeline:view(); animation-range:entry 0% entry 70%; }
		.slide { animation-timing-function:linear; animation-timeline:view(); animation-range:entry 0% entry 90%; }
	}

	@media (max-width:760px) {
		.sec { padding:64px 16px; }
		.hero-content { padding-top:110px; }
		nav { gap:2px; }
		.nav-links { max-width:46vw; }
		.navlink { padding:0 8px; font-size:12px; }
		.nav-login { padding:0 12px; }
	}
	@media (max-width:520px) {
		.nav-wrap { top:8px; }
		nav { max-width:calc(100% - 16px); height:54px; }
		.logo-link img { width:52px; }
		.theme-toggle { width:36px; height:36px; }
		.nav-login { min-height:36px; font-size:13px; }
		.h1 { font-size:38px; }
	}
	@media (prefers-reduced-motion: reduce) {
		:global(*) { animation:none!important; transition:none!important; }
	}
</style>
