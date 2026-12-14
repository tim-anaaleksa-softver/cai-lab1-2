<script>
	// U 2. vežbi zameniti ovaj URL adresom dobijenom sa Render-a
	const API_URL = 'https://cai-lab1-2.onrender.com';

	let tasks = $state([]);
	let newTitle = $state('');
	let newPriority = $state('srednji');
	let loading = $state(true);
	let errorMsg = $state('');

	async function loadTasks() {
		try {
			const res = await fetch(API_URL);
			if (!res.ok) throw new Error('Greška pri učitavanju');
			tasks = await res.json();
		} catch (err) {
			errorMsg = 'Nije moguće povezati se sa PHP API-jem. Proverite da li server radi.';
		} finally {
			loading = false;
		}
	}

	async function addTask(e) {
		e.preventDefault();
		if (!newTitle.trim()) return;

		try {
			const res = await fetch(API_URL, {
				method: 'POST',
				headers: { 'Content-Type': 'application/json' },
				body: JSON.stringify({ title: newTitle, priority: newPriority })
			});

			if (res.ok) {
				const created = await res.json();
				tasks = [...tasks, created];
				newTitle = '';
			}
		} catch (err) {
			errorMsg = 'Greška pri slanju zadatka!';
		}
	}

	$effect(() => {
		loadTasks();
	});
</script>

<main style="max-width: 500px; margin: 2rem auto; font-family: sans-serif;">
	<h1>Timski Task Board (Svelte 5 + PHP)</h1>
	<p class="brojac">Ukupno zadataka: {tasks.length}</p>

	<form onsubmit={addTask} style="display: flex; gap: 0.5rem; margin-bottom: 1.5rem;">
		<input
			type="text"
			bind:value={newTitle}
			placeholder="Unesite novi zadatak..."
			style="flex: 1; padding: 0.5rem;"
		/>
		<select bind:value={newPriority} style="padding: 0.5rem;">
			<option value="nizak">Nizak</option>
			<option value="srednji">Srednji</option>
			<option value="visok">Visok</option>
		</select>
		<button type="submit" style="padding: 0.5rem 1rem; cursor: pointer;">Dodaj</button>
	</form>

	{#if errorMsg}
		<p style="color: red;">{errorMsg}</p>
	{/if}

	{#if loading}
		<p>Učitavanje zadataka...</p>
	{:else}
		<ul style="list-style: none; padding: 0;">
			{#each tasks as task (task.id)}
				<li style="padding: 0.75rem; border-bottom: 1px solid #ddd;">
					{task.done ? '✅' : '⏳'} {task.title}
					{#if task.priority} <small>({task.priority})</small>{/if}
				</li>
			{/each}
		</ul>
	{/if}
</main>

<style>
	h1 { color: #6d1a36; }
	.brojac { font-weight: bold; color: #555; }
	li:hover { background: #f7f2ea; }
</style>