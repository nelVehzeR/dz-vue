<script setup>
	import {onMounted, ref} from "vue";
	import Card from "./Card.vue";

	const props = defineProps({
		link: String
	});

	let cards = ref([]);

	onMounted(async () => {
		try {
			const res = await fetch(`${props.link}/random-words`);
			cards.value = await res.json();

			if(cards.length > 0) {
				cards.forEach((card, index) => {		// Вложение доп. свойств карт.
					card.state = 'closed';				//	Первичное состояние карты, по умолчанию - "закрыта".
					card.status = 'pending'				//	Вторичное состояние карты, по умолчанию - "в ожидании".
					card.num = index + 1;				// Нумерация карт.
				});
			}
		} catch(error) {
			console.log(error);
		}
	});
</script>

<template>
	<div class="card-plate">
		<Card v-for="(card, index) in cards" :key="index" v-bind="card"/>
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
</style>