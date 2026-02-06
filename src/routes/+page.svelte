<script lang="ts">
	import { onMount } from 'svelte';

	let audioCtx: AudioContext;
	let oscillator: OscillatorNode;
	let playingSine = false;
	let frequency = 660;

	function startSine() {
		if (playingSine) return;

		if (!audioCtx) audioCtx = new AudioContext();

		oscillator = audioCtx.createOscillator();
		oscillator.type = 'sine';
		oscillator.frequency.setValueAtTime(frequency, audioCtx.currentTime); // A4 note
		oscillator.connect(audioCtx.destination);
		oscillator.start();

		playingSine = true;
	}

	function stopSine() {
		if (!playingSine) return;

		oscillator.stop();
		playingSine = false;
	}

	function changeGain(event: Event) {
		const target = event.target as HTMLInputElement;
		const gainValue = parseFloat(target.value);

		if (audioCtx) {
			const gainNode = audioCtx.createGain();
			gainNode.gain.setValueAtTime(gainValue, audioCtx.currentTime);
			oscillator.disconnect();
			oscillator.connect(gainNode).connect(audioCtx.destination);
		}
	}

	let mode;

	function setMode() {
		mode = document.getElementById('mode-select').value;
	}

	let startTime;
	let interval;
	let unit = 100;
	let left = false,
		right = false;

	let queue = [];

	function onKeyDown(event: Event) {
		if (event.key === 'j' || event.key === 'J') {
			left = true;
			document.querySelector('.key:nth-child(1)').classList.add('active');

			if (mode === 'manual' && !playingSine) {
				startSine();
			}
		} else if (event.key === 'k' || event.key === 'K') {
			right = true;
			document.querySelector('.key:nth-child(2)').classList.add('active');

			if (mode === 'manual' && !playingSine) {
				startSine();
			}
		}

		if ((mode === 'paddle' || mode === 'bug') && !interval) {
			interval = setInterval(() => {
				const now = performance.now();
				const elapsed = now - startTime;

				if (elapsed < unit) return;

				const popped = queue.pop();
				if (!popped) {
					if (left) {
						queue.push('.');
						queue.push(' ');
					} else if (right && mode === 'paddle') {
						queue.push('.');
						queue.push('.');
						queue.push('.');
						queue.push(' ');
					} else {
						if (mode === 'paddle' || (mode === 'bug' && !right)) {
							stopSine();
							clearInterval(interval);
							interval = null;
						} else if (mode === 'bug' && right) {
							queue.push('.');
						}
					}
					return;
				}

				if (popped === ' ' && playingSine) {
					stopSine();
				}

				if (popped === '.' && !playingSine) {
					startSine();
				}

				startTime = performance.now();
			});
		}
	}

	function onKeyUp(event: Event) {
		if (event.key === 'j' || event.key === 'J') {
			left = false;
			document.querySelector('.key:nth-child(1)').classList.remove('active');

			if (mode === 'manual' && !right) {
				stopSine();
			}
		} else if (event.key === 'k' || event.key === 'K') {
			right = false;
			document.querySelector('.key:nth-child(2)').classList.remove('active');

			if (mode === 'manual' && !left) {
				stopSine();
			}
		}
	}

	onMount(() => {
		mode = document.getElementById('mode-select').value;

		window.addEventListener('keydown', onKeyDown);
		window.addEventListener('keyup', onKeyUp);
	});
</script>

<div class="keys">
	<button class="key">J</button>
	<button class="key">K</button>
</div>
<div class="controls">
	<input type="range" min="0" max="1" step="0.01" oninput={changeGain} />
	<select id="mode-select" onchange={setMode}>
		<option value="paddle">패들</option>
		<option value="bug">버그</option>
		<option value="manual">수동</option>
	</select>
</div>

<style>
	.keys {
		display: flex;
		justify-content: center;
		margin-top: 20px;
	}

	.key {
		width: 100px;
		height: 200px;
		margin: 0 10px;
		background-color: lightgray;
		border: 2px solid black;
		border-radius: 10px;
	}

	.key:hover {
		background-color: darkgray;
	}

	.active,
	.key:active {
		background-color: gray;
	}

	.controls {
		display: flex;
		justify-content: center;
		margin-top: 20px;
		gap: 20px;
	}

	.controls input[type='range'] {
		width: 200px;
	}
</style>
