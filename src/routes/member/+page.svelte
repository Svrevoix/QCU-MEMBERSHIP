<script lang="ts">
	import { onMount } from 'svelte';
	import { fade, scale } from 'svelte/transition';
	import { goto } from '$app/navigation';
	import logo from '#lib/assets/qcu-cooperative-logo.png';

	type Theme = 'gold' | 'royal' | 'sky';
	type Section =
		'overview' | 'capital' | 'loans' | 'statements' | 'purchases' | 'forms' | 'voice' | 'profile';
	type ActivityFilter = 'All activity' | 'Payments' | 'Dividends';
	type Modal = { title: string; body: string; confirmSignOut?: boolean };
	type ProfileEdit = '' | 'office' | 'occupation' | 'address' | 'contact';
	type AddressKey = 'house' | 'street' | 'city' | 'barangay' | 'province' | 'zip';
	type AddressRecord = Record<AddressKey, string>;

	const memberSessionKey = 'qcu-member-id';
	const memberNo = '2026-1111';
	const fullName = 'Juan Dela Cruz';
	const firstName = 'Juan';
	const initials = 'JD';
	const initialOffice = 'FARM - SOIL';
	const initialAddress: AddressRecord = {
		house: '123 Sesame',
		street: '[Street]',
		city: 'Quezon City',
		barangay: 'San Bartolome',
		province: 'Metro Manila',
		zip: '[ZIP]'
	};
	const menu: { id: Section; label: string; icon: string }[] = [
		{
			id: 'overview',
			label: 'Overview',
			icon: 'M4 4h7v7H4zM13 4h7v7h-7zM4 13h7v7H4zM13 13h7v7h-7z'
		},
		{
			id: 'capital',
			label: 'Share Capital & Dividends',
			icon: 'M4 6c0-4 16-4 16 0s-16 4-16 0v12c0 4 16 4 16 0V6M4 12c0 4 16 4 16 0'
		},
		{ id: 'loans', label: 'My Loans', icon: 'M3 6h18v12H3zM3 10h18' },
		{ id: 'statements', label: 'Statements', icon: 'M6 3h9l4 4v14H6zM9 12h7M9 16h7' },
		{
			id: 'purchases',
			label: 'Store Purchase History',
			icon: 'M3 4h2l2.4 12h10.8l2-8H6M9 20h.01M17 20h.01'
		},
		{ id: 'forms', label: 'Forms & Resources', icon: 'M3 6h6l2 3h10v11H3z' },
		{ id: 'voice', label: "Member's Voice", icon: 'M4 5h16v11H9l-5 4z' },
		{
			id: 'profile',
			label: 'My Profile',
			icon: 'M20 21a8 8 0 0 0-16 0M12 11a4 4 0 1 0 0-8 4 4 0 0 0 0 8z'
		}
	];
	const activities = [
		{
			type: 'Payments' as const,
			title: 'Loan payment (part-paid) · Loan #2',
			date: 'November 28, 2026',
			amount: '₱1,500.00'
		},
		{
			type: 'Payments' as const,
			title: 'Loan payment · Loan #2',
			date: 'November 9, 2026',
			amount: '₱3,109.71'
		},
		{
			type: 'Payments' as const,
			title: 'Loan payment · Loan #2',
			date: 'October 9, 2026',
			amount: '₱3,109.71'
		},
		{
			type: 'Payments' as const,
			title: 'Loan payment · Loan #2',
			date: 'September 9, 2026',
			amount: '₱3,109.71'
		}
	];
	const statements = [
		{ date: 'November 9, 2026', loan: 'Loan #2', reference: 'SI28222', amount: '₱3,109.71' },
		{ date: 'October 9, 2026', loan: 'Loan #2', reference: 'SI28223', amount: '₱3,109.71' },
		{ date: 'September 9, 2026', loan: 'Loan #2', reference: 'SI28224', amount: '₱3,109.71' }
	];
	const storePurchases = [
		{
			date: 'November 26, 2026',
			reference: 'SP-2026-0042',
			item: 'Office supplies',
			amount: '₱1,500.00',
			status: 'Claimed'
		},
		{
			date: 'November 16, 2026',
			reference: 'SP-2026-0038',
			item: 'Cooperative goods',
			amount: '₱780.00',
			status: 'Paid'
		},
		{
			date: 'November 4, 2026',
			reference: 'SP-2026-0029',
			item: 'Campus essentials',
			amount: '₱420.00',
			status: 'Pending'
		}
	];
	const offices = [
		'FINANCE - Admin, 2F',
		'REGISTRAR - Admin, 2F',
		'HR - Admin, 3F',
		'COOP - Bautista Bldg, LG',
		'BSA - Bautista Bldg, UG',
		'EDUC - Bautista Bldg, 3F',
		'ENTREP - Bautista Bldg, 4F',
		'ENGINEERING - Bautista Bldg, 5F',
		'I.T - Bautista Bldg, 6F',
		'FARM - SOIL'
	];
	const occupations = [
		{ label: 'Managers', examples: 'school principals, store managers' },
		{ label: 'Professionals', examples: 'teachers, nurses, accountants' },
		{
			label: 'Technicians and associate professionals',
			examples: 'computer technicians, laboratory technicians'
		},
		{
			label: 'Clerical support workers',
			examples: 'office clerks, encoders, receptionists'
		},
		{
			label: 'Service and sales workers',
			examples: 'security guards, cooks, cashiers'
		},
		{
			label: 'Skilled agricultural, forestry and fishery workers',
			examples: 'farmers, gardeners'
		},
		{
			label: 'Craft and related trades workers',
			examples: 'carpenters, electricians, plumbers'
		},
		{
			label: 'Plant and machine operations, and assemblers',
			examples: 'drivers, machine operators'
		},
		{ label: 'Elementary occupations', examples: 'cleaners, messengers, helpers' },
		{ label: 'Armed forces occupations', examples: 'army officers' }
	];
	const addressFields: {
		key: AddressKey;
		label: string;
		options?: string[];
		canType?: boolean;
		placeholder?: string;
	}[] = [
		{ key: 'house', label: 'House, unit or room', placeholder: 'House, unit or room' },
		{ key: 'street', label: 'Street', placeholder: 'Street' },
		{
			key: 'city',
			label: 'City or municipality',
			options: ['Quezon City', 'Caloocan', 'Valenzuela', 'Malabon', 'San Jose del Monte'],
			canType: true
		},
		{
			key: 'barangay',
			label: 'Barangay',
			options: ['San Bartolome', 'Bagbag', 'Gulod', 'Novaliches Proper', 'Sauyo', 'Talipapa'],
			canType: true
		},
		{
			key: 'province',
			label: 'Province',
			options: ['Metro Manila', 'Bulacan', 'Rizal', 'Cavite', 'Laguna']
		},
		{ key: 'zip', label: 'ZIP code', placeholder: '1100' }
	];
	const peso = (value: number) =>
		`₱${value.toLocaleString('en-PH', { minimumFractionDigits: 2, maximumFractionDigits: 2 })}`;

	let authorized = $state(false);
	let section = $state<Section>('overview');
	let theme = $state<Theme>('gold');
	let now = $state(new Date());
	let filter = $state<ActivityFilter>('All activity');
	let noticesOpen = $state(false);
	let read = $state(false);
	let planOpen = $state(false);
	let planAmount = $state(5000);
	let planTerm = $state(6);
	let suggestion = $state('');
	let suggestionTopic = $state('');
	let sentSuggestion = $state(false);
	let selectedMood = $state<string | null>(null);
	let progressShown = $state(false);
	let modal = $state<Modal | null>(null);
	let toast = $state('');
	let toastTimer: ReturnType<typeof setTimeout> | undefined;
	let profileEdit = $state<ProfileEdit>('');
	let office = $state(initialOffice);
	let officeDraft = $state(initialOffice);
	let occupation = $state('Shopping center manager');
	let occupationDraft = $state('');
	let occupationSearch = $state('');
	let address = $state<AddressRecord>({ ...initialAddress });
	let addressDraft = $state<AddressRecord>({ ...initialAddress });
	let addressTyping = $state<Partial<Record<AddressKey, boolean>>>({});
	let addressError = $state('');
	let mobileOnFile = $state('+63 999 999 ••••');
	let emailOnFile = $state('juand•••••@gmail.com');
	let emailGone = $state(false);
	let mobileDraft = $state('');
	let emailDraft = $state('');
	let emailConfirmDraft = $state('');
	let removeEmailDraft = $state(false);
	let passwordConfirm = $state('');
	let contactError = $state('');
	let recentChanges = $state<{ date: string; type: string }[]>([]);

	const themeNames: Record<Theme, string> = {
		gold: 'Navy & Gold',
		royal: 'Midnight Royal',
		sky: 'Sky Mist'
	};
	const nextTheme: Record<Theme, Theme> = { gold: 'royal', royal: 'sky', sky: 'gold' };
	const shownActivities = $derived(
		activities.filter((item) => filter === 'All activity' || item.type === filter)
	);
	const filteredOccupations = $derived.by(() => {
		const query = occupationSearch.trim().toLowerCase();
		return occupations.filter((item) =>
			`${item.label} ${item.examples}`.toLowerCase().includes(query)
		);
	});
	const maskedEmail = $derived(emailGone ? 'None on file' : emailOnFile);
	const monthlyPayment = $derived((planAmount * 0.01) / (1 - Math.pow(1.01, -planTerm)));
	const dateLine = $derived(
		`Week ${Math.ceil((now.getDate() + new Date(now.getFullYear(), now.getMonth(), 1).getDay()) / 7)} · ${now.toLocaleDateString('en-US', { weekday: 'long', month: 'long', day: 'numeric', year: 'numeric' })}`
	);
	const greeting = $derived(
		now.getHours() < 12 ? 'Good morning' : now.getHours() < 18 ? 'Good afternoon' : 'Good evening'
	);
	const monthName = $derived(now.toLocaleDateString('en-US', { month: 'long', year: 'numeric' }));

	$effect(() => {
		const openedSection = section;
		progressShown = false;
		const frame = requestAnimationFrame(() => {
			if (section === openedSection) progressShown = true;
		});
		return () => cancelAnimationFrame(frame);
	});

	onMount(() => {
		if (sessionStorage.getItem(memberSessionKey) !== memberNo) {
			void goto('/login', { replace: true });
			return;
		}
		authorized = true;
		const clock = setInterval(() => (now = new Date()), 15000);
		return () => {
			clearInterval(clock);
			if (toastTimer) clearTimeout(toastTimer);
		};
	});

	function notify(message: string) {
		if (toastTimer) clearTimeout(toastTimer);
		toast = message;
		toastTimer = setTimeout(() => (toast = ''), 2800);
	}

	function signOut() {
		sessionStorage.removeItem(memberSessionKey);
		void goto('/login', { replace: true });
	}

	function showModal(title: string, body: string) {
		modal = { title, body };
	}

	function confirmSignOut() {
		modal = {
			title: 'Do you want to log out?',
			body: 'You will return to the member login screen.',
			confirmSignOut: true
		};
	}

	function handleWindowKeydown(event: KeyboardEvent) {
		if (event.key === 'Escape' && modal) modal = null;
	}

	function closeOnBackdrop(event: MouseEvent) {
		if (event.target === event.currentTarget) modal = null;
	}

	function recordProfileChange(type: string) {
		const date = new Date().toLocaleDateString('en-US', {
			month: 'long',
			day: 'numeric',
			year: 'numeric'
		});
		recentChanges = [{ date, type }, ...recentChanges];
		profileEdit = '';
		notify('Saved (preview only)');
	}

	function editOffice() {
		officeDraft = office;
		profileEdit = 'office';
	}

	function editOccupation() {
		occupationDraft = '';
		occupationSearch = '';
		profileEdit = 'occupation';
	}

	function editAddress() {
		addressDraft = { ...address };
		addressTyping = {};
		addressError = '';
		profileEdit = 'address';
	}

	function updateAddressField(key: AddressKey, event: Event) {
		addressDraft[key] = (event.currentTarget as HTMLInputElement | HTMLSelectElement).value;
		addressError = '';
	}

	function toggleAddressInput(key: AddressKey) {
		addressTyping = { ...addressTyping, [key]: !addressTyping[key] };
	}

	function saveAddress() {
		const zip = addressDraft.zip.trim();
		if (zip && zip !== '[ZIP]' && !/^\d{4}$/.test(zip)) {
			addressError = 'ZIP code should be 4 digits.';
			return;
		}
		address = { ...addressDraft };
		recordProfileChange('Address');
	}

	function saveOccupation() {
		if (!occupationDraft) {
			notify('Pick an occupation first.');
			return;
		}
		occupation = occupationDraft;
		recordProfileChange('Occupation');
	}

	function cancelProfileEdit() {
		profileEdit = '';
		passwordConfirm = '';
		contactError = '';
		addressError = '';
	}

	function editContact() {
		mobileDraft = '';
		emailDraft = '';
		emailConfirmDraft = '';
		removeEmailDraft = false;
		passwordConfirm = '';
		contactError = '';
		profileEdit = 'contact';
	}

	function maskEmail(email: string) {
		const [name, domain] = email.split('@');
		return `${name.slice(0, 4)}•••••@${domain}`;
	}

	function saveContact() {
		const digits = mobileDraft.replace(/[\s-]/g, '');
		if (!digits && !emailDraft && !removeEmailDraft) {
			contactError = 'Nothing to change yet.';
			return;
		}
		if (digits && !/^(09\d{9}|\+639\d{9})$/.test(digits)) {
			contactError = 'Check the mobile number format.';
			return;
		}
		if (emailDraft && (!emailDraft.includes('@') || emailDraft !== emailConfirmDraft)) {
			contactError = 'The two e-mail addresses must match.';
			return;
		}
		if (!passwordConfirm) {
			contactError = 'Enter your password.';
			return;
		}
		if (digits) mobileOnFile = `+63 *** *** ${digits.slice(-4)}`;
		if (removeEmailDraft) {
			emailGone = true;
		} else if (emailDraft) {
			emailGone = false;
			emailOnFile = maskEmail(emailDraft);
		}
		mobileDraft = '';
		emailDraft = '';
		emailConfirmDraft = '';
		passwordConfirm = '';
		recordProfileChange('Mobile number and e-mail');
	}

	function submitSuggestion() {
		if (suggestion.trim().length < 5) return;
		sentSuggestion = true;
		suggestion = '';
		notify('Thank you. Your suggestion was saved in this preview.');
	}
</script>

<svelte:head>
	<title>Member Dashboard · QCU Consumers Cooperative</title>
	<meta name="robots" content="noindex" />
	<link rel="preconnect" href="https://fonts.googleapis.com" />
	<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin="anonymous" />
	<link
		href="https://fonts.googleapis.com/css2?family=Plus+Jakarta+Sans:wght@400;500;600;700;800&display=swap"
		rel="stylesheet"
	/>
</svelte:head>

<svelte:window onkeydown={handleWindowKeydown} />

{#if authorized}
	<div class="dashboard {theme}">
		<aside class="sidebar">
			<a class="brand" href="/" aria-label="QCU Consumers Cooperative">
				<img src={logo} alt="" />
				<span>Quezon City University Consumers Cooperative<strong>Member Dashboard</strong></span>
			</a>
			<nav aria-label="Member dashboard">
				<p class="group">Your membership</p>
				{#each menu.slice(0, 3) as item}
					<button
						class="nav-item"
						class:active={section === item.id}
						type="button"
						aria-current={section === item.id ? 'page' : undefined}
						onclick={() => (section = item.id)}
					>
						<svg viewBox="0 0 24 24" aria-hidden="true">
							<path d={item.icon}></path>
						</svg>{item.label}
					</button>
				{/each}
				<p class="group">Documents &amp; more</p>
				{#each menu.slice(3, 7) as item}
					<button
						class="nav-item"
						class:active={section === item.id}
						type="button"
						aria-current={section === item.id ? 'page' : undefined}
						onclick={() => (section = item.id)}
					>
						<svg viewBox="0 0 24 24" aria-hidden="true">
							<path d={item.icon}></path>
						</svg>{item.label}
					</button>
				{/each}
			</nav>
			<div class="sidebar-bottom">
				<button class="profile-link" type="button" onclick={() => (section = 'profile')}>
					<span class="avatar">{initials}</span>
					<span>{fullName}<small>Member {memberNo}</small></span>
				</button>
				<p class="sidebar-note">
					Empowering members through digital services.<br /><b>Together, we grow.</b>
				</p>
			</div>
		</aside>

		<main class="main">
			<header class="topbar">
				<span class="standing"><i></i>Member is in good standing</span>
				<button
					class="outline"
					type="button"
					aria-label="Change theme: {themeNames[theme]}"
					onclick={() => (theme = nextTheme[theme])}
				>
					{themeNames[theme]}
				</button>
				<div class="notice-wrap">
					<button
						class="notice-button outline"
						type="button"
						aria-label="Notifications"
						aria-expanded={noticesOpen}
						onclick={() => (noticesOpen = !noticesOpen)}
					>
						<svg viewBox="0 0 24 24" aria-hidden="true">
							<path d="M6 17V11a6 6 0 0112 0v6l2 2H4zM10 22h4"></path>
						</svg>{read ? '0' : '1'}
					</button>
					{#if noticesOpen}
						<div class="notice-card card">
							<h3>Notifications</h3>
							<p class="muted">
								{read ? 'You are all caught up.' : '1 new announcement from the cooperative.'}
							</p>
						</div>
					{/if}
				</div>
				<button
					class="avatar top-avatar"
					type="button"
					aria-label="My profile"
					onclick={() => (section = 'profile')}
				>
					{initials}
				</button>
			</header>

			<div class="content">
				{#if section === 'overview'}
					<section class="view">
						<div class="page-heading row">
							<div>
								<div class="eyebrow">{dateLine}</div>
								<h1>{greeting}, {firstName}.</h1>
								<p class="muted">A little overview of your membership. A lot of possibilities.</p>
							</div>
							<button class="primary" type="button" onclick={() => (section = 'statements')}>
								Get statement
							</button>
						</div>
						<div class="stats grid">
							<article class="card lift">
								<div class="eyebrow">Outstanding loan balance</div>
								<div class="big">₱25,000.00</div>
								<p class="muted">3 of 12 payments completed · 1 part-paid</p>
								<button
									class="text-button"
									type="button"
									onclick={() =>
										showModal(
											'Loan #2 details',
											'Your current outstanding balance is ₱25,000.00. Three of twelve payments are complete, with one part-paid.'
										)}
								>
									View loan details →
								</button>
							</article>
							<article class="card lift">
								<div class="eyebrow">Share capital</div>
								<div class="big">₱4,000.00</div>
								<p class="muted">
									Your stake in our shared future.<br />As of {now.toLocaleDateString('en-US')}
								</p>
								<button class="text-button" type="button" onclick={() => (section = 'capital')}>
									View shares →
								</button>
							</article>
							<article class="card lift">
								<div class="eyebrow">Latest dividends</div>
								<div class="big">—</div>
								<p class="muted">Good things grow together.<br />No dividends paid yet.</p>
								<button class="text-button" type="button" onclick={() => (section = 'capital')}>
									Details →
								</button>
							</article>
						</div>
						<article class="card">
							<div class="row">
								<h2>Recent activity</h2>
								<span class="muted">{shownActivities.length} entries</span>
							</div>
							<div class="filters" role="group" aria-label="Filter activity">
								{#each ['All activity', 'Payments', 'Dividends'] as item}
									<button
										class="outline"
										type="button"
										aria-pressed={filter === item}
										onclick={() => (filter = item as ActivityFilter)}
									>
										{item}
									</button>
								{/each}
							</div>
							<div class="table-scroll">
								<table class="records-table activity-table">
									<colgroup>
										<col style="width: 22%" /><col style="width: 53%" /><col style="width: 25%" />
									</colgroup>
									<thead>
										<tr>
											<th scope="col">Date</th><th scope="col">Activity</th><th
												scope="col"
												class="numeric"
											>
												Amount
											</th>
										</tr>
									</thead>
									<tbody>
										{#each shownActivities as item}
											<tr>
												<td>{item.date}</td><td>{item.title}</td><td class="numeric">
													{item.amount}
												</td>
											</tr>
										{:else}
											<tr><td colspan="3" class="empty-cell">No dividend activity yet.</td></tr>
										{/each}
									</tbody>
								</table>
							</div>
							<div class="row table-footer">
								<p class="muted">Account activity updates as it happens.</p>
								<button class="text-button" type="button" onclick={() => (section = 'statements')}>
									View statements →
								</button>
							</div>
						</article>
						<article class="card announcement">
							<div class="row">
								<span class="tag">Pinned announcement</span><button
									class="outline"
									type="button"
									onclick={() => (read = true)}
								>
									{read ? 'Read' : 'Mark as read'}
								</button>
							</div>
							<h2>[Announcement heading from the cooperative]</h2>
							<p class="muted">[Short preview of the announcement.]</p>
							<button
								class="text-button"
								type="button"
								onclick={() => {
									noticesOpen = true;
									read = true;
								}}
							>
								Read full announcement →
							</button>
						</article>
						<article class="card community row">
							<div>
								<h2>More than a membership. A community.</h2>
								<p>Your participation helps build a stronger cooperative for everyone.</p>
							</div>
							<button class="primary" type="button" onclick={() => (section = 'voice')}>
								Let's stay connected →
							</button>
						</article>
					</section>
				{:else if section === 'capital'}
					<section class="view">
						<div>
							<h1>Shares &amp; Dividends</h1>
							<p class="muted">Your contribution to a future we build together.</p>
						</div>
						<article class="card lift">
							<div class="eyebrow">Total share capital</div>
							<div class="big">₱4,000.00</div>
							<div class="bar" role="img" aria-label="4,000 of 4,000 pesos">
								<span class="progress-fill" style:width={progressShown ? '100%' : '0%'}></span>
							</div>
							<p class="muted">₱4,000.00 of ₱4,000.00 maximum · Member since March 2024</p>
						</article>
						<div class="grid">
							<article class="card lift">
								<div class="eyebrow">Latest dividend</div>
								<h2>No dividends yet</h2>
								<p class="muted">
									They appear here once a year's dividend has been paid. Declared annually, subject
									to coop performance and General Assembly approval.
								</p>
							</article>
							<article class="card lift">
								<div class="eyebrow">Lifetime dividends</div>
								<div class="big">₱0.00</div>
								<p class="muted">
									Paid to you, all years. Counts only payouts the cooperative has actually paid.
								</p>
							</article>
						</div>
						<article class="card">
							<h2>Share capital record</h2>
							<p class="muted">Current balance summary.</p>
							<div class="table-scroll">
								<table class="records-table">
									<colgroup>
										<col style="width: 18%" /><col style="width: 18%" /><col style="width: 22%" />
										<col style="width: 16%" /><col style="width: 110px" /><col
											style="width: 140px"
										/>
									</colgroup>
									<thead>
										<tr>
											<th scope="col">Date</th><th scope="col">Reference</th><th scope="col">
												Description
											</th><th scope="col" class="numeric">Amount</th><th
												scope="col"
												class="status-heading"
											>
												Status
											</th><th scope="col" class="action-heading">Action</th>
										</tr>
									</thead>
									<tbody>
										<tr>
											<td>Current</td><td>—</td><td>Total share capital</td><td class="numeric">
												₱4,000.00
											</td>
											<td class="status-cell"><span class="tag success">Recorded</span></td>
											<td class="action-cell">
												<button
													class="text-button"
													type="button"
													onclick={() =>
														showModal(
															'Share capital details',
															'Your current share capital balance is ₱4,000.00.'
														)}
												>
													View
												</button>
											</td>
										</tr>
									</tbody>
								</table>
							</div>
						</article>
						<article class="card">
							<h2>Dividend history</h2>
							<p class="muted">Paid dividends appear here.</p>
							<div class="table-scroll">
								<table class="records-table">
									<colgroup>
										<col style="width: 18%" /><col style="width: 18%" /><col style="width: 22%" />
										<col style="width: 16%" /><col style="width: 110px" /><col
											style="width: 140px"
										/>
									</colgroup>
									<thead>
										<tr>
											<th scope="col">Date</th><th scope="col">Reference</th><th scope="col">
												Description
											</th><th scope="col" class="numeric">Amount</th><th
												scope="col"
												class="status-heading"
											>
												Status
											</th><th scope="col" class="action-heading">Action</th>
										</tr>
									</thead>
									<tbody>
										<tr>
											<td colspan="6" class="empty-cell">No dividends have been paid yet.</td>
										</tr>
									</tbody>
								</table>
							</div>
						</article>
					</section>
				{:else if section === 'loans'}
					<section class="view">
						<div>
							<h1>Loans</h1>
							<p class="muted">Your loan at a glance, with the details that matter.</p>
						</div>
						<article class="card">
							<div class="row">
								<h2>Loan #2</h2>
								<span class="tag success">Active</span>
							</div>
							<div class="big">₱25,000.00</div>
							<p class="muted">
								Total outstanding as of {now.toLocaleDateString('en-US')}, including any penalty and
								overdue service charge.
							</p>
							<div class="loan-facts grid">
								<div><span class="eyebrow">Monthly due</span><b>₱3,109.71</b></div>
								<div><span class="eyebrow">Next due date</span><b>December 9, 2026</b></div>
								<div><span class="eyebrow">Released</span><b>August 9, 2026</b></div>
							</div>
							<div class="bar" role="img" aria-label="3 of 12 payments made, 1 part-paid">
								<span class="progress-fill" style:width={progressShown ? '25%' : '0%'}></span>
								<i class="progress-fill part-paid" style:width={progressShown ? '8.33%' : '0%'}></i>
							</div>
							<p class="muted">3 of 12 payments made, 1 part-paid</p>
						</article>
						<article class="card">
							<div class="eyebrow">You can borrow up to</div>
							<div class="big">₱10,000.00</div>
							<p class="muted">
								₱35,000.00 limit for Plantilla members, less your unpaid loan principal of
								₱25,000.00 · 1%/mo interest · 2% service fee
							</p>
							<button class="primary" type="button" onclick={() => (planOpen = !planOpen)}>
								{planOpen ? 'Close loan planner' : 'Plan a loan'}
							</button>
							{#if planOpen}
								<div class="planner">
									<label class="field">
										Amount: {peso(planAmount)}<input
											type="range"
											min="1000"
											max="10000"
											step="500"
											bind:value={planAmount}
										/>
									</label>
									<div class="filters" role="group" aria-label="Loan term">
										{#each [3, 6, 12] as months}<button
												class="outline"
												type="button"
												aria-pressed={planTerm === months}
												onclick={() => (planTerm = months)}
											>
												{months} months
											</button>{/each}
									</div>
									<div class="grid">
										<div><span class="eyebrow">Monthly</span><b>{peso(monthlyPayment)}</b></div>
										<div>
											<span class="eyebrow">Total interest</span><b>
												{peso(monthlyPayment * planTerm - planAmount)}
											</b>
										</div>
										<div>
											<span class="eyebrow">2% service fee</span><b>{peso(planAmount * 0.02)}</b>
										</div>
									</div>
									<p class="muted">
										Estimate on a diminishing balance. The coop office confirms actual terms.
									</p>
								</div>
							{/if}
						</article>
						<article class="card">
							<h2>Amortization schedule · Loan #2</h2>
							<p class="muted">Sample schedule for layout only.</p>
							<div class="table-scroll">
								<table class="records-table">
									<colgroup>
										<col style="width: 18%" /><col style="width: 18%" /><col style="width: 22%" />
										<col style="width: 16%" /><col style="width: 110px" /><col
											style="width: 140px"
										/>
									</colgroup>
									<thead>
										<tr>
											<th scope="col">Date</th><th scope="col">Reference</th><th scope="col">
												Description
											</th><th scope="col" class="numeric">Amount</th><th
												scope="col"
												class="status-heading"
											>
												Status
											</th><th scope="col" class="action-heading">Action</th>
										</tr>
									</thead>
									<tbody>
										{#each ['September 9, 2026', 'October 9, 2026', 'November 9, 2026', 'December 9, 2026'] as date, i}
											<tr>
												<td>{date}</td><td>INST-{String(i + 1).padStart(2, '0')}</td><td>
													Loan #2 payment
												</td>
												<td class="numeric">₱3,109.71</td>
												<td class="status-cell">
													<span class:success={i < 3} class="tag">
														{i < 3 ? 'Paid' : 'Upcoming'}
													</span>
												</td>
												<td class="action-cell">
													<button
														class="text-button"
														type="button"
														onclick={() =>
															showModal('Loan payment details', `${date} · Loan #2 · ₱3,109.71`)}
													>
														View
													</button>
												</td>
											</tr>
										{/each}
									</tbody>
								</table>
							</div>
						</article>
					</section>
				{:else if section === 'statements'}
					<section class="view">
						<div>
							<h1>Statements</h1>
							<p class="muted">A clear record of your membership.</p>
						</div>
						<article class="card">
							<div class="row">
								<div>
									<h2>Loan #2 Statement of Account</h2>
									<p class="muted">₱35,000.00 · released Aug 9, 2026</p>
								</div>
								<div class="row">
									<span class="tag success">Active</span><button
										class="primary"
										type="button"
										onclick={() =>
											showModal(
												'Statement preview',
												'This sample statement is for preview only. No PDF is generated or downloaded.'
											)}
									>
										Download PDF
									</button>
								</div>
							</div>
							<button
								class="text-button"
								type="button"
								onclick={() =>
									showModal(
										'Loan #2 statement details',
										'Loan #2 was released August 9, 2026. The original amount was ₱35,000.00.'
									)}
							>
								View statement details →
							</button>
							<p class="muted">
								Each statement is a password-protected PDF. To open it, use your LAST NAME in
								capital letters followed by the last 4 digits of your mobile number on file.
								Lower-case letters also work.
							</p>
						</article>
						<article class="card">
							<h2>Electronic copies</h2>
							<p class="muted">An electronic copy of each loan payment.</p>
							<div class="table-scroll">
								<table class="records-table">
									<colgroup>
										<col style="width: 18%" /><col style="width: 12%" /><col style="width: 18%" />
										<col style="width: 16%" /><col style="width: 110px" /><col
											style="width: 140px"
										/>
									</colgroup>
									<thead>
										<tr>
											<th scope="col">Date</th><th scope="col">Loan</th><th scope="col">
												Invoice No.
											</th><th scope="col" class="numeric">Amount</th><th
												scope="col"
												class="status-heading"
											>
												Status
											</th><th scope="col" class="action-heading">Action</th>
										</tr>
									</thead>
									<tbody>
										{#each statements as statement}
											<tr>
												<td>{statement.date}</td><td>{statement.loan}</td><td>
													{statement.reference}
												</td>
												<td class="numeric">{statement.amount}</td><td class="status-cell">
													<span class="tag success">Paid</span>
												</td>
												<td class="action-cell">
													<button
														class="text-button"
														type="button"
														onclick={() =>
															showModal(
																'Statement preview',
																'This sample statement is for preview only. No PDF is generated or downloaded.'
															)}
													>
														Download PDF
													</button>
												</td>
											</tr>
										{/each}
									</tbody>
								</table>
							</div>
							<p class="muted">
								Need a statement or older records? Ask at the coop office, QCU San Bartolome campus.
							</p>
						</article>
					</section>
				{:else if section === 'purchases'}
					<section class="view">
						<div>
							<h1>Store Purchase History</h1>
							<p class="muted">A clear record of purchases made through the cooperative store.</p>
						</div>
						<article class="card">
							<h2>Recent purchases</h2>
							<p class="muted">Illustrative sample records for this dashboard preview.</p>
							<div class="table-scroll">
								<table class="records-table">
									<colgroup>
										<col style="width: 18%" /><col style="width: 18%" /><col style="width: 20%" />
										<col style="width: 16%" /><col style="width: 110px" /><col
											style="width: 140px"
										/>
									</colgroup>
									<thead>
										<tr>
											<th scope="col">Date</th><th scope="col">Reference</th><th scope="col">
												Item
											</th><th scope="col" class="numeric">Amount</th><th
												scope="col"
												class="status-heading"
											>
												Status
											</th><th scope="col" class="action-heading">Action</th>
										</tr>
									</thead>
									<tbody>
										{#each storePurchases as purchase}
											<tr>
												<td>{purchase.date}</td><td>{purchase.reference}</td><td>
													{purchase.item}
												</td>
												<td class="numeric">{purchase.amount}</td>
												<td class="status-cell">
													<span class:success={purchase.status !== 'Pending'} class="tag">
														{purchase.status}
													</span>
												</td>
												<td class="action-cell">
													<button
														class="text-button"
														type="button"
														onclick={() =>
															showModal(
																'Purchase details',
																`${purchase.date} · ${purchase.reference} · ${purchase.item} · ${purchase.amount}`
															)}
													>
														View
													</button>
												</td>
											</tr>
										{/each}
									</tbody>
								</table>
							</div>
						</article>
					</section>
				{:else if section === 'forms'}
					<section class="view">
						<div>
							<h1>Forms &amp; Resources</h1>
							<p class="muted">
								Your membership essentials, within reach. Print, sign and bring these to the coop
								office.
							</p>
						</div>
						<article class="card">
							<h2>Membership documents</h2>
							<p class="muted">Required under the Articles of Cooperation and Bylaws.</p>
							{#each ['Membership and Subscription Agreement', 'Application for Membership'] as document}<div
									class="list-row"
								>
									<div>
										<b>{document}</b>
										<p class="muted">
											Your membership application and agreement with the cooperative.
										</p>
									</div>
									<button
										class="outline"
										type="button"
										onclick={() =>
											showModal(
												'Form preview',
												'This form is a layout preview only. No document is generated.'
											)}
									>
										Open to print
									</button>
								</div>{/each}
						</article>
						<article class="card">
							<h2>Proof of membership</h2>
							<p class="muted">
								Print it, then bring it to the coop office to be signed and sealed.
							</p>
							<div class="list-row">
								<div>
									<b>Certificate of Membership</b>
									<p class="muted">
										No. {memberNo} · admitted March 4, 2024 · Printed as JUAN DELA CRUZ
									</p>
								</div>
								<button
									class="outline"
									type="button"
									onclick={() =>
										showModal(
											'Certificate preview',
											'This certificate is a layout preview only. No document is generated.'
										)}
								>
									Open to print
								</button>
							</div>
						</article>
						<article class="card">
							<h2>Loan documents</h2>
							<div class="list-row">
								<div>
									<b>Pledge of Deposits and Authority</b>
									<p class="muted">Loan #2 · ₱35,000.00 · released Aug 9, 2026</p>
								</div>
								<button
									class="outline"
									type="button"
									onclick={() =>
										showModal(
											'Form preview',
											'This form is a layout preview only. No document is generated.'
										)}
								>
									Open to print
								</button>
							</div>
						</article>
						<p class="muted">
							Forms open in a new tab for printing. Your name, address and office on these forms
							come from My profile.
						</p>
						<button class="text-button" type="button" onclick={() => (section = 'profile')}>
							Edit your profile →
						</button>
					</section>
				{:else if section === 'voice'}
					<section class="view">
						<div class="voice-heading">
							<h1>Member's Voice</h1>
							<p class="muted">
								Your cooperative gets better when we hear from you. Send ideas to the office.
							</p>
						</div>
						<article class="card">
							<div class="eyebrow">Polls</div>
							<h2>[Poll question from the cooperative]</h2>
							<div class="filters">
								{#each ['[Choice A]', '[Choice B]', '[Choice C]'] as choice}<button
										class="outline"
										type="button"
										onclick={() => notify('Your poll choice was saved in this preview.')}
									>
										{choice}
									</button>{/each}
							</div>
							<p class="muted">
								Poll results are hidden until at least 5 members have voted, to protect voters.
							</p>
						</article>
						<article class="card">
							<h2>How was the coop this month?</h2>
							<p class="muted">{monthName} · one tap · you can change it until the month ends.</p>
							<div class="filters moods">
								{#each ['Not great', 'Okay', 'Great'] as mood, i}<button
										class="mood-option outline"
										class:selected={selectedMood === mood}
										type="button"
										aria-pressed={selectedMood === mood}
										onclick={() => {
											selectedMood = mood;
											notify(`Saved: ${mood}, for ${monthName}.`);
										}}
									>
										<svg viewBox="0 0 24 24" aria-hidden="true">
											<circle cx="12" cy="12" r="10"></circle>
											<circle cx="9" cy="9" r="0.8" class="eye"></circle>
											<circle cx="15" cy="9" r="0.8" class="eye"></circle>
											{#if i === 0}
												<path d="M8 16c1-1.6 2.3-2.4 4-2.4s3 .8 4 2.4"></path>
											{:else if i === 1}
												<path d="M8.5 15h7"></path>
											{:else}
												<path d="M8 14c1 1.6 2.3 2.4 4 2.4s3-.8 4-2.4"></path>
											{/if}
										</svg>
										{mood}
									</button>{/each}
							</div>
						</article>
						<article class="card">
							<h2>Suggestion box</h2>
							{#if !sentSuggestion}<label class="field">
									Your suggestion<textarea rows="5" maxlength="2000" bind:value={suggestion}
									></textarea>
								</label>
								<p class="muted">
									{suggestion.length.toLocaleString('en-US')} / 2,000 characters · At least 5 characters.
								</p>
								<label class="field">
									Topic (optional)<select bind:value={suggestionTopic}>
										<option value="">Choose a topic</option><option>Loans</option><option>
											Savings and shares
										</option><option>Service at the office</option><option>
											The member portal
										</option><option>Other</option>
									</select>
								</label><button
									class="primary"
									type="button"
									disabled={suggestion.trim().length < 5}
									onclick={submitSuggestion}
								>
									Send
								</button>{:else}<p class="muted" role="status">
									Thank you. Your suggestion was saved in this preview.
								</p>
								<button class="outline" type="button" onclick={() => (sentSuggestion = false)}>
									Send another suggestion
								</button>{/if}
						</article>
					</section>
				{:else}
					<section class="view profile-view">
						<div class="profile-heading">
							<h1>My profile</h1>
							<p class="muted">Member {memberNo}. You sign in with this number.</p>
						</div>
						<article class="card profile-card">
							<h2>Details only the coop office can change</h2>
							<div class="detail"><span>Name</span><b>{fullName}</b></div>
							<div class="detail"><span>Membership number</span><b>{memberNo}</b></div>
							<div class="detail"><span>Birthday</span><b>January 1, 1990</b></div>
							<div class="detail"><span>Civil status</span><b>Single</b></div>
							<div class="detail">
								<span>Membership status</span><b class="success-text">Active</b>
							</div>
							<div class="detail"><span>Member since</span><b>March 4, 2024</b></div>
							<p class="muted">
								Something wrong here? Bring a valid ID to the coop office, QCU San Bartolome campus.
								Only the coop office can correct these details.
							</p>
							<button class="outline" type="button" onclick={() => (section = 'forms')}>
								Membership certificate
							</button>
						</article>
						<article class="card profile-card">
							<h2>Your office</h2>
							<p class="muted">
								Where you work at the university. If your office moved — even for a while, like
								during renovations — change it here.
							</p>
							{#if profileEdit !== 'office'}
								<div class="detail"><span>Office</span><b>{office}</b></div>
								<button class="profile-action outline" type="button" onclick={editOffice}>
									Change office
								</button>
							{:else}
								<label class="field">
									Office
									<select class="profile-input" bind:value={officeDraft}>
										{#each offices as option}<option value={option}>{option}</option>{/each}
									</select>
								</label>
								<div class="profile-actions">
									<button
										class="primary"
										type="button"
										onclick={() => {
											office = officeDraft;
											recordProfileChange('Office');
										}}
									>
										Save office
									</button>
									<button class="outline" type="button" onclick={cancelProfileEdit}>Cancel</button>
								</div>
							{/if}
						</article>
						<article class="card profile-card">
							<h2>Your occupation</h2>
							<p class="muted">The kind of work you do. Pick the closest one from the list.</p>
							{#if profileEdit !== 'occupation'}
								<div class="detail"><span>Occupation</span><b>{occupation}</b></div>
								<button class="profile-action outline" type="button" onclick={editOccupation}>
									Change occupation
								</button>
							{:else}
								<p class="muted">
									Tap or click the box to choose by kind of work, or type part of the job, like
									“teacher” or “clerk”.<br />On file: {occupation}.
								</p>
								<input
									class="profile-input"
									aria-label="Search occupations"
									placeholder="Type part of the job"
									bind:value={occupationSearch}
								/>
								<div class="occupation-list" role="group" aria-label="Choose occupation">
									{#each filteredOccupations as item}
										<button
											class="occupation-option outline"
											type="button"
											aria-pressed={occupationDraft === item.label}
											onclick={() => (occupationDraft = item.label)}
										>
											<b>{item.label}</b><span>For example: {item.examples}</span>
										</button>
									{:else}
										<p class="muted">No matching occupations. Try another search.</p>
									{/each}
								</div>
								<div class="profile-actions">
									<button class="primary" type="button" onclick={saveOccupation}>
										Save occupation
									</button>
									<button class="outline" type="button" onclick={cancelProfileEdit}>Cancel</button>
								</div>
							{/if}
						</article>
						<article class="card profile-card">
							<h2>Address</h2>
							{#if profileEdit !== 'address'}
								<div>
									{#each addressFields as field}
										<div class="detail">
											<span>{field.label}</span><b>{address[field.key] || '—'}</b>
										</div>
									{/each}
								</div>
								<button class="profile-action outline" type="button" onclick={editAddress}>
									Change address
								</button>
							{:else}
								{#each addressFields as field}
									<div class="address-field">
										<label class="field">
											{field.label} (optional)
											{#if field.options && !(field.canType && addressTyping[field.key])}
												<select
													class="profile-input"
													value={addressDraft[field.key]}
													onchange={(event) => updateAddressField(field.key, event)}
												>
													<option value="">Choose from the list</option>
													{#each field.options as option}<option value={option}>
															{option}
														</option>{/each}
												</select>
											{:else}
												<input
													class="profile-input"
													value={addressDraft[field.key]}
													placeholder={field.placeholder}
													oninput={(event) => updateAddressField(field.key, event)}
												/>
											{/if}
										</label>
										{#if field.canType}
											<button
												class="text-button"
												type="button"
												onclick={() => toggleAddressInput(field.key)}
											>
												{addressTyping[field.key]
													? 'Choose from the list'
													: 'Not in the list? Type it yourself'}
											</button>
										{/if}
									</div>
								{/each}
								<p class="muted">ZIP code is 4 digits, like 1100.</p>
								<div class="form-error" role="alert">{addressError}</div>
								<div class="profile-actions">
									<button class="primary" type="button" onclick={saveAddress}>Save address</button>
									<button class="outline" type="button" onclick={cancelProfileEdit}>Cancel</button>
								</div>
							{/if}
						</article>
						<article class="card profile-card">
							<h2>Mobile number and e-mail</h2>
							{#if profileEdit !== 'contact'}
								<div class="detail"><span>Mobile number</span><b>{mobileOnFile}</b></div>
								<div class="detail"><span>E-mail address</span><b>{maskedEmail}</b></div>
								<p class="muted">
									Your statement PDFs are password-protected. To open them, use your LAST NAME in
									capital letters followed by the last 4 digits of your mobile number on file. For
									example, a member surnamed Dela Cruz whose mobile number ends in 1234 would enter
									DELACRUZ1234. Lower-case letters also work.
								</p>
								<button class="profile-action outline" type="button" onclick={editContact}>
									Change
								</button>
							{:else}
								<label class="field">
									New mobile number (optional)
									<input
										class="profile-input"
										type="tel"
										bind:value={mobileDraft}
										oninput={() => (contactError = '')}
									/>
								</label>
								<p class="muted">
									On file: {mobileOnFile}. Leave blank to keep it. Any format: 0xxx xxx xxxx or +63
									xxx xxx xxxx.
								</p>
								<label class="field">
									New e-mail address (optional)
									<input
										class="profile-input"
										type="email"
										bind:value={emailDraft}
										oninput={() => (contactError = '')}
									/>
								</label>
								<p class="muted">
									On file: {maskedEmail}. Leave blank to keep it. You do not need an e-mail address
									to use this portal; you sign in with your membership number.
								</p>
								<label class="field">
									Type the new e-mail address again
									<input
										class="profile-input"
										type="email"
										bind:value={emailConfirmDraft}
										oninput={() => (contactError = '')}
									/>
								</label>
								<label class="remove-email">
									<input type="checkbox" bind:checked={removeEmailDraft} />
									Remove my e-mail address
								</label>
								<p class="muted">
									A new mobile number is saved as soon as you press Save, and your statement PDFs
									then open with your LAST NAME and the last 4 digits of the NEW number. If you
									change your e-mail address, we send a link to the new address. It changes when you
									open that link, and we then send a short notice to your current address.
								</p>
								<div class="detail">
									<span>Your membership number</span><b>{memberNo} (cannot be changed)</b>
								</div>
								<label class="field">
									Your password
									<input
										class="profile-input"
										type="password"
										autocomplete="current-password"
										bind:value={passwordConfirm}
										oninput={() => (contactError = '')}
									/>
								</label>
								<p class="muted">To confirm it is you. A few wrong tries sign you out.</p>
								<div class="form-error" role="alert">{contactError}</div>
								<div class="profile-actions">
									<button class="primary" type="button" onclick={saveContact}>Save</button>
									<button class="outline" type="button" onclick={cancelProfileEdit}>Cancel</button>
								</div>
							{/if}
						</article>
						<article class="card profile-card">
							<h2>Your recent changes</h2>
							{#if recentChanges.length}
								{#each recentChanges as change}
									<div class="change-row">
										<span>{change.date}</span><b>{change.type}</b><span class="tag success">
											Saved
										</span>
									</div>
								{/each}
							{:else}
								<p class="muted">No changes yet.</p>
							{/if}
							<p class="muted">
								The coop office sees every change you make here, with your membership number, the
								time and the network address it came from. Your change history is kept for 180 days.
								The coop's audit log keeps a permanent record of every change.
							</p>
						</article>
						<button class="signout outline" type="button" onclick={confirmSignOut}>Sign out</button>
					</section>
				{/if}
			</div>
		</main>
		{#if toast}<div class="toast" role="status">{toast}</div>{/if}
		{#if modal}
			<div
				class="modal-backdrop"
				role="presentation"
				transition:fade={{ duration: 200 }}
				onclick={closeOnBackdrop}
			>
				<dialog
					open
					class="modal-card card"
					aria-modal="true"
					aria-labelledby="modal-title"
					transition:scale={{ duration: 200, start: 0.95 }}
				>
					<h2 id="modal-title">{modal.title}</h2>
					<p class="muted">{modal.body}</p>
					<div class="modal-actions">
						<button class="outline" type="button" onclick={() => (modal = null)}>
							{modal.confirmSignOut ? 'Stay signed in' : 'Close'}
						</button>
						{#if modal.confirmSignOut}
							<button class="primary" type="button" onclick={signOut}>Yes, log out</button>
						{/if}
					</div>
				</dialog>
			</div>
		{/if}
	</div>
{/if}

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
	:global(button, input, select, textarea) {
		font: inherit;
	}
	.gold {
		--bg: #0a1126;
		--bg2: #101a36;
		--card: #17213f;
		--text: #fff;
		--muted: #bcc6e2;
		--line: rgba(255, 255, 255, 0.14);
		--accent: #ffd04a;
		--btn: linear-gradient(110deg, #f2b824, #ffe27d, #f2a824);
		--btntext: #17203f;
		--ok: #3fdc8c;
	}
	.royal {
		--bg: #06102e;
		--bg2: #0b1a47;
		--card: #11245c;
		--text: #fff;
		--muted: #bacbf2;
		--line: rgba(255, 255, 255, 0.16);
		--accent: #5fd2ff;
		--btn: linear-gradient(110deg, #4cc9ff, #a5e8ff, #38b6ff);
		--btntext: #06163a;
		--ok: #4de39a;
	}
	.sky {
		--bg: #eef5ff;
		--bg2: #e3efff;
		--card: #fff;
		--text: #10214a;
		--muted: #43557f;
		--line: rgba(16, 33, 74, 0.15);
		--accent: #1253bd;
		--btn: linear-gradient(110deg, #1253bd, #2270d6, #0f4aa8);
		--btntext: #fff;
		--ok: #0d6e3d;
	}
	.dashboard {
		min-height: 100dvh;
		background: var(--bg);
		color: var(--text);
		font-family: 'Plus Jakarta Sans', system-ui, sans-serif;
	}
	.dashboard button:not(:disabled),
	.dashboard a {
		transition:
			transform 200ms ease,
			box-shadow 200ms ease,
			border-color 200ms ease,
			background-color 200ms ease,
			color 200ms ease;
	}
	.dashboard button:not(:disabled):hover,
	.dashboard a:hover,
	.dashboard .lift:hover {
		transform: translateY(-2px) scale(1.02);
		box-shadow: 0 10px 24px #0003;
	}
	.dashboard button:not(:disabled):active,
	.dashboard a:active {
		transform: scale(0.98);
	}
	.sidebar {
		position: fixed;
		z-index: 10;
		inset: 0 auto 0 0;
		width: 280px;
		min-height: 100dvh;
		padding: 22px 16px;
		display: flex;
		flex-direction: column;
		gap: 20px;
		overflow-y: auto;
		background: var(--bg2);
		border-right: 1px solid var(--line);
	}
	.brand {
		display: flex;
		align-items: center;
		gap: 10px;
		color: var(--text);
		text-decoration: none;
	}
	.brand img {
		width: 58px;
		height: 38px;
		object-fit: contain;
		border-radius: 8px;
		background: #fff;
	}
	.brand span {
		font-size: 12px;
		font-weight: 800;
		line-height: 1.4;
	}
	.brand strong {
		display: block;
		color: var(--accent);
	}
	nav {
		display: flex;
		flex-direction: column;
		gap: 4px;
	}
	.group {
		margin: 12px 10px 4px;
		color: var(--muted);
		font-size: 10px;
		font-weight: 800;
		letter-spacing: 1.6px;
		text-transform: uppercase;
	}
	.nav-item {
		display: flex;
		align-items: center;
		gap: 10px;
		min-height: 44px;
		padding: 8px 12px;
		border: 0;
		border-radius: 12px;
		background: transparent;
		color: var(--text);
		text-align: left;
		font-size: 13px;
		font-weight: 700;
		cursor: pointer;
	}
	.nav-item svg {
		flex: 0 0 18px;
		width: 18px;
		height: 18px;
		fill: none;
		stroke: currentColor;
		stroke-width: 2;
		stroke-linecap: round;
		stroke-linejoin: round;
	}
	.nav-item:hover {
		background: var(--line);
	}
	.nav-item.active {
		background: var(--btn);
		color: var(--btntext);
	}
	.sidebar-bottom {
		margin-top: auto;
	}
	.profile-link {
		width: 100%;
		display: flex;
		align-items: center;
		gap: 10px;
		padding: 10px;
		border: 1px solid var(--line);
		border-radius: 16px;
		background: transparent;
		color: var(--text);
		text-align: left;
		font-weight: 700;
		cursor: pointer;
	}
	.profile-link small {
		display: block;
		margin-top: 3px;
		color: var(--muted);
		font-size: 11px;
		font-weight: 500;
	}
	.avatar {
		flex: 0 0 42px;
		width: 42px;
		height: 42px;
		display: inline-flex;
		align-items: center;
		justify-content: center;
		border: 0;
		border-radius: 50%;
		background: var(--btn);
		color: var(--btntext);
		font-weight: 800;
		cursor: pointer;
	}
	.sidebar-note {
		padding: 0 10px;
		color: var(--muted);
		font-size: 12px;
		line-height: 1.7;
	}
	.sidebar-note b {
		color: var(--accent);
	}
	.main {
		height: 100dvh;
		margin-left: 280px;
		overflow-y: auto;
		overscroll-behavior: contain;
	}
	.topbar {
		position: sticky;
		z-index: 5;
		top: 0;
		min-height: 76px;
		padding: 14px clamp(16px, 3vw, 34px);
		display: flex;
		align-items: center;
		justify-content: flex-end;
		gap: 10px;
		background: color-mix(in srgb, var(--bg) 92%, transparent);
		border-bottom: 1px solid var(--line);
		backdrop-filter: blur(12px);
	}
	.standing {
		display: inline-flex;
		align-items: center;
		gap: 8px;
		margin-right: auto;
		padding: 8px 12px;
		border: 1px solid var(--ok);
		border-radius: 999px;
		color: var(--ok);
		font-size: 12px;
		font-weight: 800;
	}
	.standing i {
		width: 8px;
		height: 8px;
		border-radius: 50%;
		background: var(--ok);
	}
	.outline,
	.primary {
		min-height: 42px;
		padding: 0 15px;
		border-radius: 999px;
		font-size: 13px;
		font-weight: 800;
		cursor: pointer;
	}
	.outline {
		border: 1.5px solid var(--line);
		background: transparent;
		color: var(--text);
	}
	.outline:hover,
	.outline[aria-pressed='true'] {
		border-color: var(--accent);
	}
	.outline[aria-pressed='true'] {
		background: var(--btn);
		color: var(--btntext);
	}
	.primary {
		border: 0;
		background: var(--btn);
		color: var(--btntext);
	}
	.primary:disabled {
		opacity: 0.5;
		cursor: not-allowed;
	}
	.notice-wrap {
		position: relative;
	}
	.notice-button {
		display: flex;
		align-items: center;
		gap: 8px;
	}
	.notice-button svg {
		width: 18px;
		height: 18px;
		fill: none;
		stroke: currentColor;
		stroke-width: 2;
	}
	.notice-card {
		position: absolute;
		top: 50px;
		right: 0;
		z-index: 12;
		width: 260px;
		box-shadow: 0 20px 40px #0005;
	}
	.top-avatar {
		flex-basis: 42px;
	}
	.content {
		max-width: 1100px;
		margin: 0 auto;
		padding: 28px clamp(16px, 3vw, 34px) 60px;
	}
	.view {
		display: flex;
		flex-direction: column;
		gap: 18px;
	}
	h1 {
		margin: 0;
		font-size: clamp(28px, 3.5vw, 38px);
		line-height: 1.2;
		letter-spacing: -0.7px;
	}
	h2 {
		margin: 0 0 6px;
		font-size: 20px;
	}
	h3 {
		margin: 0 0 8px;
	}
	.page-heading {
		align-items: center;
	}
	.eyebrow {
		color: var(--muted);
		font-size: 11px;
		font-weight: 800;
		letter-spacing: 1px;
		text-transform: uppercase;
	}
	.page-heading .eyebrow {
		margin-bottom: 8px;
	}
	.muted {
		margin: 6px 0 0;
		color: var(--muted);
		font-size: 13px;
		line-height: 1.65;
	}
	.row {
		display: flex;
		flex-wrap: wrap;
		align-items: center;
		justify-content: space-between;
		gap: 12px;
	}
	.grid {
		display: grid;
		grid-template-columns: repeat(auto-fit, minmax(min(100%, 210px), 1fr));
		gap: 16px;
	}
	.card {
		min-width: 0;
		padding: 20px;
		border: 1px solid var(--line);
		border-radius: 20px;
		background: var(--card);
	}
	.lift {
		transition:
			transform 200ms ease,
			border-color 200ms ease,
			box-shadow 200ms ease;
	}
	.lift:hover {
		border-color: var(--accent);
	}
	.big {
		margin: 8px 0;
		font-size: 30px;
		font-weight: 800;
		letter-spacing: -0.5px;
	}
	.text-button {
		align-self: flex-start;
		min-height: 38px;
		padding: 0;
		border: 0;
		background: transparent;
		color: var(--accent);
		font-weight: 800;
		text-align: left;
		cursor: pointer;
	}
	.filters {
		display: flex;
		flex-wrap: wrap;
		gap: 8px;
		margin: 14px 0;
	}
	.table-scroll {
		width: 100%;
		overflow-x: auto;
	}
	.records-table {
		width: 100%;
		min-width: 760px;
		table-layout: fixed;
		border-collapse: collapse;
		font-size: 13px;
	}
	.activity-table {
		min-width: 640px;
	}
	.records-table th,
	.records-table td {
		padding: 12px 10px;
		border-bottom: 1px solid var(--line);
		text-align: left;
		vertical-align: middle;
		white-space: nowrap;
	}
	.records-table th {
		color: var(--muted);
		font-size: 10px;
		font-weight: 800;
		letter-spacing: 0.8px;
		text-transform: uppercase;
	}
	.records-table .numeric {
		text-align: right;
		font-family: ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, monospace;
		font-variant-numeric: tabular-nums;
		font-weight: 500;
	}
	.records-table .status-heading,
	.records-table .status-cell {
		text-align: center;
	}
	.records-table .status-cell .tag {
		display: inline-flex;
		min-width: 86px;
		justify-content: center;
	}
	.records-table .action-heading,
	.records-table .action-cell {
		text-align: right;
	}
	.records-table .action-cell .text-button {
		align-self: auto;
		white-space: nowrap;
	}
	.records-table .empty-cell {
		padding: 24px 12px;
		color: var(--muted);
		text-align: center;
	}
	.table-footer {
		margin-top: 8px;
	}
	.list-row {
		display: flex;
		flex-wrap: wrap;
		align-items: center;
		justify-content: space-between;
		gap: 12px;
		padding: 13px 0;
		border-top: 1px solid var(--line);
		font-size: 13px;
	}
	.list-row > div {
		min-width: 180px;
	}
	.list-row .muted {
		display: block;
	}
	.tag {
		display: inline-flex;
		align-items: center;
		padding: 5px 10px;
		border: 1px solid var(--accent);
		border-radius: 999px;
		color: var(--accent);
		font-size: 11px;
		font-weight: 800;
		white-space: nowrap;
	}
	.tag.success,
	.success-text {
		border-color: var(--ok);
		color: var(--ok);
	}
	.bar {
		height: 10px;
		display: flex;
		overflow: hidden;
		border-radius: 9999px;
		background: var(--line);
	}
	.bar span {
		background: var(--ok);
	}
	.bar i {
		background: var(--accent);
	}
	.bar .progress-fill {
		flex: 0 0 auto;
		width: 0;
		transition: width 700ms ease-out;
	}
	.bar .part-paid {
		background: var(--accent);
	}
	.announcement h2 {
		margin-top: 14px;
	}
	.community {
		color: #fff;
		background: linear-gradient(120deg, #16306e, #2457b8, #12704f);
	}
	.community p {
		margin: 6px 0 0;
		font-size: 13px;
	}
	.loan-facts {
		margin: 18px 0;
	}
	.loan-facts > div,
	.planner .grid > div {
		display: flex;
		flex-direction: column;
		gap: 6px;
	}
	.planner {
		display: flex;
		flex-direction: column;
		gap: 14px;
		margin-top: 18px;
	}
	.field {
		display: flex;
		flex-direction: column;
		gap: 8px;
		font-size: 13px;
		font-weight: 700;
	}
	input[type='range'] {
		width: 100%;
		accent-color: var(--accent);
	}
	textarea,
	.field select,
	.profile-input {
		width: 100%;
		min-height: 46px;
		padding: 12px;
		border: 1px solid var(--line);
		border-radius: 12px;
		background: var(--bg2);
		color: var(--text);
	}
	textarea {
		min-height: auto;
	}
	.detail {
		display: flex;
		flex-wrap: wrap;
		justify-content: space-between;
		gap: 12px;
		padding: 12px 0;
		border-top: 1px solid var(--line);
		font-size: 13px;
	}
	.detail b {
		text-align: right;
		overflow-wrap: anywhere;
	}
	.profile-view {
		max-width: 760px;
	}
	.profile-card {
		display: flex;
		flex-direction: column;
		gap: 12px;
	}
	.profile-actions {
		display: flex;
		flex-wrap: wrap;
		justify-content: flex-start;
		gap: 10px;
	}
	.profile-action {
		align-self: flex-start;
	}
	.occupation-list {
		max-height: 300px;
		display: flex;
		flex-direction: column;
		gap: 6px;
		overflow-y: auto;
	}
	.occupation-option {
		flex-shrink: 0;
		display: flex;
		flex-direction: column;
		align-items: flex-start;
		gap: 2px;
		padding: 8px 14px;
		border-radius: 14px;
		text-align: left;
	}
	.occupation-option span {
		font-size: 12px;
		font-weight: 500;
	}
	.address-field {
		display: flex;
		flex-direction: column;
		gap: 6px;
	}
	.remove-email {
		display: flex;
		align-items: center;
		gap: 10px;
		min-height: 44px;
	}
	.remove-email input {
		width: 20px;
		height: 20px;
		accent-color: var(--accent);
	}
	.form-error {
		min-height: 20px;
		color: var(--accent);
		font-size: 13px;
		font-weight: 700;
	}
	.change-row {
		display: grid;
		grid-template-columns: minmax(130px, 1fr) minmax(130px, 2fr) auto;
		align-items: center;
		gap: 12px;
		padding: 12px 0;
		border-top: 1px solid var(--line);
		font-size: 13px;
	}
	.voice-heading {
		margin-bottom: 6px;
	}
	.moods {
		align-items: stretch;
	}
	.mood-option {
		min-width: 104px;
		min-height: 86px;
		display: flex;
		flex-direction: column;
		align-items: center;
		justify-content: center;
		gap: 6px;
	}
	.mood-option svg {
		width: 28px;
		height: 28px;
		fill: none;
		stroke: currentColor;
		stroke-width: 1.8;
		stroke-linecap: round;
		stroke-linejoin: round;
	}
	.mood-option svg .eye {
		fill: currentColor;
		stroke: none;
	}
	.mood-option.selected {
		border-color: #fbbf24;
		background: rgb(251 191 36 / 15%);
		color: #fcd34d;
	}
	.modal-backdrop {
		position: fixed;
		inset: 0;
		z-index: 50;
		display: flex;
		align-items: center;
		justify-content: center;
		padding: 20px;
		background: rgb(0 0 0 / 60%);
		backdrop-filter: blur(4px);
	}
	.modal-card {
		position: relative;
		width: min(100%, 440px);
		max-height: calc(100dvh - 40px);
		margin: 0;
		padding: 26px;
		overflow-y: auto;
		border: 1px solid var(--line);
		background: var(--card);
		color: var(--text);
		box-shadow: 0 24px 70px #0007;
	}
	.modal-actions {
		display: flex;
		flex-wrap: wrap;
		justify-content: flex-end;
		gap: 12px;
		margin-top: 22px;
	}
	.signout {
		align-self: flex-start;
	}
	.toast {
		position: fixed;
		z-index: 20;
		right: 16px;
		bottom: 16px;
		max-width: 340px;
		padding: 14px 18px;
		border: 1px solid var(--accent);
		border-radius: 14px;
		background: var(--card);
		font-weight: 700;
		box-shadow: 0 12px 30px #0004;
	}
	button:focus-visible,
	a:focus-visible,
	input:focus-visible,
	select:focus-visible,
	textarea:focus-visible {
		outline: 3px solid var(--accent);
		outline-offset: 2px;
	}
	@media (max-width: 760px) {
		.sidebar {
			position: sticky;
			inset: auto;
			top: 0;
			width: 100%;
			min-height: 0;
			max-height: 190px;
			padding: 10px 12px;
			gap: 6px;
			border-right: 0;
			border-bottom: 1px solid var(--line);
		}
		.brand img {
			width: 44px;
			height: 32px;
		}
		.brand span {
			font-size: 11px;
		}
		nav {
			flex-direction: row;
			overflow-x: auto;
			gap: 5px;
			scrollbar-width: thin;
		}
		.group {
			display: none;
		}
		.nav-item {
			flex: 0 0 auto;
			min-height: 38px;
			padding: 6px 10px;
			font-size: 12px;
			white-space: nowrap;
		}
		.nav-item svg {
			width: 16px;
			height: 16px;
			flex-basis: 16px;
		}
		.sidebar-bottom {
			display: none;
		}
		.main {
			height: auto;
			min-height: calc(100dvh - 130px);
			margin-left: 0;
			overflow: visible;
		}
		.topbar {
			top: 0;
			min-height: 64px;
			padding: 10px 14px;
			gap: 6px;
		}
		.standing {
			padding: 7px 9px;
			font-size: 10px;
		}
		.outline,
		.primary {
			min-height: 38px;
			padding: 0 11px;
			font-size: 12px;
		}
		.content {
			padding-top: 20px;
		}
	}
	@media (max-width: 480px) {
		.sidebar {
			max-height: 172px;
		}
		.nav-item {
			gap: 6px;
			padding: 6px 8px;
		}
		.topbar {
			flex-wrap: wrap;
			justify-content: flex-start;
		}
		.standing {
			flex: 1 1 100%;
			margin-right: 0;
		}
		.page-heading {
			align-items: flex-start;
		}
		.list-row {
			align-items: flex-start;
		}
	}
	@media (prefers-reduced-motion: reduce) {
		*,
		*::before,
		*::after {
			animation: none !important;
			transition: none !important;
			scroll-behavior: auto !important;
		}
	}
</style>
