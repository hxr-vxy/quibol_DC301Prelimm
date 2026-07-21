<!-- <script setup>
import HelloWorld from './components/HelloWorld.vue'
</script>

<template>
  <HelloWorld />
</template> -->

<!-- //Part 2 -->

<script setup>
import { ref } from 'vue'
import StudentProfile from './components/StudentProfile.vue'
import CourseList from './components/CourseList.vue'

// Task1
const name = "harvey"
const program = "CAST"
const year = 3
const course = "BSIT"

//Task2
const counter = ref(0)

function present() {
  counter.value++;
}

function absent() {
  counter.value--;
}

//Task3

const studFace = "https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQ1BD3AukbI9liNcx_Q_TtFUeta9ZwazHeV3g&s"

//Task4
const subject = ref(["Programming 1", "Im", "Networking", "DC301", "IPT"])

//Task5
const status = ref(true)


</script>

<template>

  <h1>Student Dashboard Application</h1><hr>
  <!-- Task3 -->
  <img :src="studFace">
  <hr>

  <!-- Task1 -->
  <StudentProfile />

  <hr>
  <!-- Task2 -->
  <p>Enrollment Status: {{ counter }}</p>
  <button @click="present">Present</button>
  <button @click="absent">Present</button>

  <hr>

  <CourseList />

  <hr>

  <!-- Task5 -->
  <p :class="({enroll : status})" v-if="status == true">Enrolled</p>
  <p :class="({notEnroll : status})" v-else-if="status == false">Not Enrolled</p>
  <hr>

  <!-- Task6 -->
  <p v-if="subject.length >= 5">Regular Student</p>
  <p v-else="subject.length < 5">Irregular Student</p>
  <hr>

</template>

<style>
.enroll{
  color: green;
}

.notEnroll{
  color: red;
}
</style>
