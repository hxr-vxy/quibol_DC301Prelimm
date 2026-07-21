<script setup>
const subject = ref(["Programming 1", "Im", "Networking", "DC301", "IPT"])
</script>

<template>

    <ul>
    <li v-for="sub in subject" :key="subject">{{ sub }}</li>
  </ul>

</template>