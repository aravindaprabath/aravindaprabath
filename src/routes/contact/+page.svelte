<script lang="ts">
	let firstName = '';
	let lastName = '';
	let email = '';
	let phone = '';
	let subject = '';

	let company = '';
	let projectType = '';
	let budget = '';
	let timeline = '';
	let requirements = '';

	let submitted = false;
	let submitting = false;
	let submitError = '';

	async function submitContact(event: SubmitEvent) {
		event.preventDefault();
		if (submitting) return;

		submitting = true;
		submitError = '';

		try {
			const response = await fetch('/api/contact', {
				method: 'POST',
				headers: { 'Content-Type': 'application/json' },
				body: JSON.stringify({
					firstName,
					lastName,
					email,
					phone,
					company,
					projectType,
					budget,
					timeline,
					subject,
					requirements
				})
			});

			if (!response.ok) {
				const result = await response.json().catch(() => null);
				throw new Error(result?.message || 'Unable to send your enquiry. Please try again.');
			}

			submitted = true;
		} catch (error) {
			submitError =
				error instanceof Error ? error.message : 'Unable to send your enquiry. Please try again.';
		} finally {
			submitting = false;
		}
	}
</script>

<svelte:head>
	<title>Contact | Aravinda Prabath</title>
	<meta
		name="description"
		content="Get in touch for project enquiries, collaborations, or business requirements."
	/>
</svelte:head>

<main class="contact-page">
	<section class="intro" aria-labelledby="contact-title">
		<p class="eyebrow">Let's work together</p>
		<h1 id="contact-title">Have a project in mind?</h1>
		<p class="intro-copy">
			Tell me what you're building. Share a few details below and I'll get back to you to discuss
			the next steps.
		</p>

		<div class="contact-details">
			<a href="mailto:hello@aravindaprabath.com">
				<span class="detail-icon" aria-hidden="true">@</span>
				<span><small>Email</small>hello@aravindaprabath.com</span>
			</a>
			<a href="tel:+94000000000">
				<span class="detail-icon" aria-hidden="true">☎</span>
				<span><small>Phone</small>+94 00 000 0000</span>
			</a>
		</div>
	</section>

	<section class="form-card" aria-label="Contact and business requirement form">
		{#if submitted}
			<div class="success" role="status">
				<div class="success-icon">✓</div>
				<h2>Thank you!</h2>
				<p>Your message has been received. I'll be in touch soon.</p>
				<button type="button" on:click={() => (submitted = false)}>Send another enquiry</button>
			</div>
		{:else}
			<form on:submit|preventDefault={submitContact}>
				<div class="form-section">
					<h2>Contact information</h2>
					<div class="two-col grid">
						<label>
							<span>First name *</span>
							<input bind:value={firstName} name="firstName" autocomplete="given-name" required />
						</label>
						<label>
							<span>Last name *</span>
							<input bind:value={lastName} name="lastName" autocomplete="family-name" required />
						</label>
						<label>
							<span>Email address *</span>
							<input bind:value={email} name="email" type="email" autocomplete="email" required />
						</label>
						<label>
							<span>Phone number</span>
							<input bind:value={phone} name="phone" type="tel" autocomplete="tel" />
						</label>
					</div>
				</div>

				<div class="divider"></div>

				<div class="form-section">
					<h2>Business requirements</h2>
					<div class="two-col grid">
						<label>
							<span>Company / Organisation</span>
							<input bind:value={company} name="company" autocomplete="organization" />
						</label>
						<label>
							<span>Project type *</span>
							<select bind:value={projectType} name="projectType" required>
								<option value="" disabled selected>Select a type</option>
								<option>Website</option>
								<option>Web application</option>
								<option>Mobile application</option>
								<option>E-commerce</option>
								<option>UI / UX design</option>
								<option>Consulting</option>
								<option>Other</option>
							</select>
						</label>
						<label>
							<span>Estimated budget</span>
							<select bind:value={budget} name="budget">
								<option value="" selected>Select a range</option>
								<option>Under $1,000</option>
								<option>$1,000 – $5,000</option>
								<option>$5,000 – $10,000</option>
								<option>$10,000+</option>
								<option>Not sure yet</option>
							</select>
						</label>
						<label>
							<span>Expected timeline</span>
							<select bind:value={timeline} name="timeline">
								<option value="" selected>Select a timeline</option>
								<option>ASAP</option>
								<option>1–3 months</option>
								<option>3–6 months</option>
								<option>6+ months</option>
								<option>Flexible</option>
							</select>
						</label>
						<label class="full">
							<span>Project subject *</span>
							<input bind:value={subject} name="subject" required />
						</label>
						<label class="full">
							<span>Tell me about your requirements *</span>
							<textarea
								bind:value={requirements}
								name="requirements"
								rows="5"
								required
								placeholder="Goals, features, target audience, and any other useful details..."
							></textarea>
						</label>
					</div>
				</div>

				{#if submitError}
					<p class="form-error" role="alert">{submitError}</p>
				{/if}
				<button class="submit" type="submit" disabled={submitting}>
					{submitting ? 'Sending…' : 'Send enquiry'} <span aria-hidden="true">→</span>
				</button>
			</form>
		{/if}
	</section>
</main>

<style>
	:global(*) {
		box-sizing: border-box;
	}

	.contact-page {
		min-height: 100vh;
		display: grid;
		grid-template-columns: minmax(240px, 0.72fr) minmax(480px, 1.28fr);
		gap: clamp(3rem, 7vw, 7rem);
		align-items: center;
		max-width: 1240px;
		margin: 0 auto;
		padding: 6rem 2rem;
		color: #111827;
	}

	.intro {
		align-self: start;
		padding-top: 2.5rem;
	}
	.eyebrow {
		margin: 0 0 1rem;
		color: #6d5dfc;
		font-size: 0.78rem;
		font-weight: 800;
		letter-spacing: 0.16em;
		text-transform: uppercase;
	}

	h1 {
		margin: 0;
		font-size: clamp(3rem, 6vw, 5.5rem);
		line-height: 0.98;
		letter-spacing: -0.065em;
		max-width: 620px;
	}

	.intro-copy {
		max-width: 430px;
		margin: 1.8rem 0 2.5rem;
		color: #64748b;
		font-size: 1.05rem;
		line-height: 1.75;
	}

	.contact-details {
		display: grid;
		gap: 0.85rem;
	}
	.contact-details a {
		display: flex;
		align-items: center;
		gap: 0.85rem;
		color: #1f2937;
		text-decoration: none;
		font-size: 0.92rem;
		font-weight: 700;
	}
	.contact-details small {
		display: block;
		margin-bottom: 0.15rem;
		color: #94a3b8;
		font-size: 0.68rem;
		text-transform: uppercase;
		letter-spacing: 0.09em;
	}
	.detail-icon {
		display: grid;
		place-items: center;
		width: 44px;
		height: 44px;
		border: 1px solid #e5e7eb;
		border-radius: 50%;
		color: #6d5dfc;
		background: #fff;
	}

	.form-card {
		border: 1px solid #e9e9ef;
		border-radius: 24px;
		background: #fff;
		box-shadow: 0 20px 60px rgba(28, 25, 66, 0.08);
		padding: clamp(1.5rem, 3.5vw, 3rem);
	}
	.form-section h2 {
		margin: 0 0 1.35rem;
		font-size: 1.05rem;
		letter-spacing: -0.02em;
	}
	.divider {
		height: 1px;
		background: #ececf2;
		margin: 2rem 0;
	}
	.grid {
		display: grid;
		gap: 1.15rem 1rem;
	}
	.two-col {
		grid-template-columns: repeat(2, minmax(0, 1fr));
	}
	.full {
		grid-column: 1 / -1;
	}
	label span {
		display: block;
		margin-bottom: 0.5rem;
		color: #374151;
		font-size: 0.78rem;
		font-weight: 700;
	}
	input,
	select,
	textarea {
		width: 100%;
		border: 1px solid #e3e5ea;
		border-radius: 10px;
		background: #fff;
		color: #111827;
		font: inherit;
		font-size: 0.88rem;
		outline: none;
		transition:
			border-color 160ms ease,
			box-shadow 160ms ease;
	}
	input,
	select {
		height: 48px;
		padding: 0 0.9rem;
	}
	textarea {
		resize: vertical;
		min-height: 130px;
		padding: 0.85rem 0.9rem;
	}
	input:focus,
	select:focus,
	textarea:focus {
		border-color: #8074f9;
		box-shadow: 0 0 0 3px rgba(109, 93, 252, 0.11);
	}
	textarea::placeholder {
		color: #adb4c0;
	}
	.submit {
		width: 100%;
		height: 52px;
		margin-top: 1.5rem;
		border: 0;
		border-radius: 10px;
		background: #6d5dfc;
		color: #fff;
		font: inherit;
		font-weight: 800;
		cursor: pointer;
		transition:
			transform 160ms ease,
			background 160ms ease;
	}
	.submit span {
		float: right;
		margin-right: 0.25rem;
	}
	.submit:hover:not(:disabled) {
		background: #5c4cea;
		transform: translateY(-1px);
	}
	.submit:disabled {
		cursor: wait;
		opacity: 0.7;
	}
	.form-error {
		margin: 1rem 0 0;
		color: #b91c1c;
		font-size: 0.85rem;
	}

	.success {
		min-height: 520px;
		display: flex;
		flex-direction: column;
		align-items: center;
		justify-content: center;
		text-align: center;
	}
	.success-icon {
		display: grid;
		place-items: center;
		width: 64px;
		height: 64px;
		border-radius: 50%;
		background: #efedff;
		color: #6d5dfc;
		font-size: 1.5rem;
	}
	.success h2 {
		margin: 1.25rem 0 0.5rem;
	}
	.success p {
		color: #64748b;
	}
	.success button {
		margin-top: 1rem;
		border: 0;
		background: transparent;
		color: #6d5dfc;
		font-weight: 800;
		cursor: pointer;
	}

	@media (max-width: 900px) {
		.contact-page {
			grid-template-columns: 1fr;
			gap: 2.5rem;
			padding-top: 3.5rem;
		}
		.intro {
			padding-top: 0;
		}
		h1 {
			max-width: 500px;
		}
	}
	@media (max-width: 560px) {
		.contact-page {
			padding: 2.5rem 1rem 4rem;
		}
		h1 {
			font-size: 3.1rem;
		}
		.two-col {
			grid-template-columns: 1fr;
		}
		.full {
			grid-column: auto;
		}
		.form-card {
			border-radius: 16px;
		}
	}
</style>
