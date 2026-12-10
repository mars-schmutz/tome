<script setup lang="ts">
import { models } from "../../../wailsjs/go/models";
import {
  setMaxHp,
  heal,
  takeDamage,
  setHitDice,
  setArmorClass,
  setDeathSaves,
} from "../../composables/useCharacter";

const { health } = defineProps<{ health: models.CharHealth }>();
</script>

<template>
</template>
