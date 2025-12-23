<script setup>
import {ref, provide} from "vue";
import Button from "./components/Button.vue";
import Score from "./components/Score.vue";
import CardPlate from "./components/CardPlate.vue";

const API_ENDPOINT = "http://localhost:8080/api";

const score = ref(0);		// Баллы.
provide("points", score);

const gameStarted = ref(false);

function startGame() {
	if(gameStarted.value == false) {
		gameStarted.value = true;
	}
}
</script>

<template>
	<header>
		<div class="logo-title">Запомни слово</div>
		<Score :points=score />
	</header>
	<main class="main">
		<Button id="start" @click="startGame()" v-if="!gameStarted">Начать игру</Button>
		<CardPlate :link="API_ENDPOINT" v-if="gameStarted"/>
	</main>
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
		font-weight: Bold;
		font-size: 16px;
		line-height: 24px;
		text-transform: uppercase;
	}
	.main {
		display: flex;
		flex-direction: column;
	}

	.main .button#start {
		margin: auto;
		padding: 0;
		position: absolute;
		top: 45%;
		left: 40%;
	}
</style>