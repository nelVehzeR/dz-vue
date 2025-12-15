<script setup>
import {ref} from "vue";
import Button from "./components/Button.vue";
import Score from "./components/Score.vue";
import Card from "./components/Card.vue";

const score = ref(100);
const cards = ref([
	{word: "armour-piercer", translation: "бронебойщик", state: "closed", status: "pending"},
	{word: "car", translation: "машина", state: "opened", status: "pending"},
	{word: "alarm", translation: "тревога", state: "opened", status: "success"},
	{word: "carrot", translation: "морковь", state: "opened", status: "fail"}
]); 
</script>

<template>
	<header>
		<div class="logo-title">Запомни слово</div>
		<Score points=100 />
	</header>
	<main class="main">
		<Button>Начать игру</Button>
	</main>
	<div class="card-plate">
		<Card v-for="(card, index) in cards"
			:key="card.word"
			:num="index + 1"
			:word="card.word"
			:translation="card.translation"
			:state="card.state"
			:status="card.status"
		/>
	</div>
</template>

<style scoped>
	header {
		display: grid;
		grid-template-areas: "title points";
		margin: 25px 25px 0;
		padding: 0;
		justify-items: anchor-center;
		justify-content: space-between;
		align-items: center;
	}
	.logo-title {
		font-family: var(--main-font);
		font-weight: Bold;
		font-size: 16px;
		line-height: 24px;
		text-transform: uppercase;
	}
	.card-plate {
		display: flex;
		flex-direction: row;
		gap: 25px;
	}
</style>