<script setup>
	import {onMounted, ref} from "vue";
	import Card from "./Card.vue";
	import Button from "./Button.vue";

	const props = defineProps({
		link: String
	});

	let cards = ref([]);

	onMounted(() => {
		getCards();
	});

	async function getCards() {
		try {
			const res = await fetch(`${props.link}/random-words`);
			cards.value = await res.json();

			if(cards.value.length > 0) {
				cards.value.forEach((card, index) => {		// Вложение доп. свойств карт.
					card.state = 'closed';				//	Первичное состояние карты, по умолчанию - "закрыта".
					card.status = 'pending'				//	Вторичное состояние карты, по умолчанию - "в ожидании".
					card.num = index;				// Нумерация карт.
				});
			}
		} catch(error) {
			alert(`Сервис не отвечает: ${error.message}`);
			console.log(error);
		}
	}

	// Состояние выбранной карты: открыта / закрыта.
	function getOpenedCard(num, state) {
		cards.value[num].state = state;
	}

	// Статус выбранной карты: успех / провал / на рассмотрении.
	function getCardResult(num, status) {
		cards.value[num].status = status;
	}
</script>

<template>
	<div class="card-plate">
		<Card v-for="(card, index) in cards" :key="index" v-bind="card" @flip-card="getOpenedCard" @close-card="getCardResult" />
	</div>
	<div class="under-plate" v-if="cards.length > 0">
		<Button id="restart" @click="getCards()">Начать заново</Button>
	</div>
</template>

<style scoped>
	.card-plate {
		box-sizing: border-box;
		display: grid;
		grid-template-columns: repeat(5, 1fr);
		gap: 25px;
		justify-content: space-between;
		margin: 50px auto 15px;
		width: 85%;
	}
	.under-plate {
		display: flex;
		width: 100%;
	}
	.under-plate .button#restart {
		margin: 75px auto 15px;
	}
</style>