<script setup>
import { ref } from 'vue'
import { courses as coursesData } from './data/courses'
import CourseCard from './components/CourseCard.vue'

const courses = ref(coursesData);

const handleAddParticipant = (payload) => {
  const course = courses.value.find(c => c.id === payload.courseId);

  if (course) {
    course.participants.push(payload.participant);
  }
}

const handleDeleteParticipant = (payload) => {
  const course = courses.value.find(c => c.id === payload.courseId);

  if (course) {
    course.participants.splice(payload.participantIndex, 1);
  }
}
</script>

<template>
  <div class="min-h-screen bg-gray-900 p-5 md:p-10">
    <header class="text-center text-white mb-10 md:mb-16 px-5 py-10">
      <h1 class="text-4xl md:text-5xl font-bold mb-2 drop-shadow-lg">💪 FitZone Gym</h1>
      <p class="text-lg md:text-xl opacity-90">Discover our amazing sport courses and start your fitness journey today!</p>
    </header>
    
    <main class="max-w-7xl mx-auto">
      <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
        <CourseCard 
          v-for="course in courses" 
          :key="course.id"
          :course="course"
          @add-participant="handleAddParticipant"
          @delete-participant="handleDeleteParticipant"
        />
      </div>
    </main>
  </div>
</template>
