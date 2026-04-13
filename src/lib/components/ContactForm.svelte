<form>
	<div>
		<label for="name">Name</label>
		<input type="text" id="name" name="name" required />
	</div>

	<div>
		<label for="email">Email Address</label>
		<input type="email" id="email" name="email" required />
	</div>

	<div>
		<label for="phone">Phone Number</label>
		<input type="tel" id="phone" name="phone" />
	</div>

	<div>
		<label for="message">Message</label>
		<textarea id="message" name="message" rows="8" required></textarea>
	</div>

	<button type="submit">Send Message</button>
</form>

<style>
	form {
		max-width: 32rem;
		display: grid;
		gap: 1rem;
	}

	div {
		display: grid;
	}

	label {
		font-weight: 500;
	}

	input {
		padding: 0.5rem;
		font: inherit;
		border: 1px solid #777777;
	}

	button {
		padding: 0.75rem;
		font: inherit;
		border: 1px solid #777777;
	}

	input,
	button {
		border-radius: 0.25rem;
	}
</style>
