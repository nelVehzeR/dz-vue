<script setup>
import {ref} from "vue";
import Button from "./components/Button.vue";
import Score from "./components/Score.vue";
import Card from "./components/Card.vue";

const score = ref(100);
const card_data = ref({
	word: "armour-piercer",
	translation: "бронебойщик",
	state: "opened",
	status: "pending"
}); 
</script>

<template>
	<header>
		<div class="logo-title">Запомни слово</div>
		<Score points="100"/>
	</header>
	<main class="main">
		<Button>Начать игру</Button>
	</main>
	<Card/>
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
</style>