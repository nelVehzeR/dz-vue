<script setup></script>

<template>
	<button class="button">
		<slot/>
	</button>
</template>

<style scoped>
.button {
	background: var(--primary-color);
	border: none;
	border-radius: 100px;
	color: var(--secondary-txt-color);
	cursor: pointer;
	display: block;
	font-family: var(--main-font);
	font-weight: 400;
	font-style: normal;
	font-size: 24px;
	height: 68px;
	line-height: 36px;
	letter-spacing: 0%;
	padding: 16px 10px;
	text-align: center;
	width: 335px;
}
</style>