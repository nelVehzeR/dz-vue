<script setup>
const emit = defineEmits(['flip-card']);

function flipCard() {
	emit('flip-card');
}
</script>

<template>
	<div class="card-outer">
		<div class="card-num">
			<span>01</span>
		</div>
		<div class="card-result">
			<img id="result-icon" src="./img/svg/check.svg" />
		</div>
		<div class="card-action">
			<button @click="flipCard">перевернуть</button>
		</div>
		<div class="card-rating">
			<div class="rate-variants" >
				<button id="success"><img src="./img/svg/check.svg" /></button>
				<button id="fail"><img src="./img/svg/cancel.svg" /></button>
			</div>
		</div>
		<div class="card-inner">
			<span>word</span>
		</div>
	</div>
</template>

<style scoped>
	.card-outer, .card-num, .card-action,
	.card-rating, .card-result {
		box-sizing: border-box;
		display: flex;
		height: 376px;
		width: 250px;
	}
	.card-outer {
		background: var(--card-bg-color);
		border-radius: 16px;
		box-shadow: 0 0 16px rgba(0, 0, 0, 0.15);
		font-family: var(--main-font);
		font-weight: 400;
		height: 376px;
		padding: 0;
		width: 250px;
	}
	.card-inner {
		border: 1px solid var(--card-border-color);
		border-radius: 12px;
		display: flex;
		height: 320px;
		margin: auto;
		width: 212px;
	}
	.card-inner > span {
		display: block;
		font-weight: 400;
		margin: auto;
		padding: 0;
	}
	.card-num, .card-action,
	.card-rating, .card-result {
		position: absolute;
	}
	.card-num span, .card-action button {
		background: var(--card-bg-color);
		display: block;
		height: fit-content;
		padding: 0 3px;
		position: relative;
		width: fit-content;
	}
	.card-num span {
		left: 35px;
		top: 20px;
	}
	.card-action button {
		border: none;
		cursor: pointer;
		font-weight: 700;
		left: 80px;
		letter-spacing: 2px;
		padding: 3px;
		text-transform: uppercase;
		top: 340px;
		z-index: 9999;
	}
	.card-rating .rate-variants {
		position: relative;
		top: 335px;
		left: 75px;
		z-index: 9999;
		display: none;
		background: var(--card-bg-color);
		width: 105px;
		justify-content: space-between;
		align-content: center;
		margin: 0;
		padding: 0 10px;
		box-sizing: border-box;
	}
	.card-rating .rate-variants button {
		cursor: pointer;
		border: none;
		background: none;
		padding: 0;
		margin: 0;
	}
	.card-result img {
		display: none;
		margin: auto;
		padding: 0 5px;
		position: absolute;
		top: 10px;
		left: 103px;
		width: 36px;
		height: 36px;
		background: var(--card-bg-color);
	}
</style>