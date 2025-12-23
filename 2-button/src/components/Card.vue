<script setup>
import {inject, onUpdated, ref} from 'vue';

	const props = defineProps({
		num: Number,
		word: String,
		translation: String,
		state: {type: String, default: 'closed'},
		status: {type: String, default: 'pending'}
	});

	const emit = defineEmits('flip-card', 'close-card');

	// Перевернуть карточку
	const flipCard = () => {
		emit('flip-card', props.num, props.state === 'closed' ? 'opened' : 'closed');
	}

	// Завершить карточку
	function closeCard(result) {
		points.value = points.value + (result === 'success' ? 10 : -4);
		points.value = points.value < 0 ? 0 : points.value;
		
		emit('close-card', props.num, props.status = result);
	}

	let isOpened = ref(false);			// Карточка открыта?
	let isDone = ref(false);			//	Карточка завершена?
	let isSuccess = ref(false);		// Карточка отгадана?

	const points = inject("points");

	onUpdated(() => {
		isOpened.value = props.state == 'opened';
		isDone.value = props.status != 'pending';
		isSuccess.value = props.status == 'success';
	});
</script>

<template>
	<div class="card-outer">
		<div class="card-num">
			<span>{{ props.num + 1 }}</span>
		</div>
		<div class="card-result" v-show="isDone">
			<img v-show="isSuccess" id="result-icon" src="./img/svg/check.svg" />
			<img v-show="!isSuccess" id="result-icon" src="./img/svg/cancel.svg" />
		</div>
		<div class="card-action" v-show="!isOpened">
			<button @click="flipCard">перевернуть</button>
		</div>
		<div class="card-rating" v-show="isOpened">
			<div class="rate-variants" v-show="!isDone">
				<button id="success" @click="closeCard('success')"><img src="./img/svg/check.svg" /></button>
				<button id="fail" @click="closeCard('fail')"><img src="./img/svg/cancel.svg" /></button>
			</div>
			<span v-show="isDone">завершено</span>
		</div>
		<div class="card-inner">
			<span>{{ isOpened ? props.translation : props.word }}</span>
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
		text-align: center;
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
		position: absolute;
		top: 335px;
		left: 75px;
		z-index: 9999;
		display: flex;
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
	.card-rating span {
		background: var(--card-bg-color);
		font-size: 11px;
		font-weight: 700;
		left: 80px;
		letter-spacing: 2px;
		padding: 3px;
		position: absolute;
		text-transform: uppercase;
		top: 338px;
		z-index: 9999;
	}
	.card-result img {
		display: block;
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