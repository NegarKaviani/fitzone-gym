<template>
  <div class="bg-white rounded-lg p-6 shadow-md ">
    <!-- Course Header -->
    <div class="flex justify-between items-center mb-3">
      <h3 class="text-xl font-bold text-gray-800">{{ course.name }}</h3>
      <span class="bg-indigo-500 text-white px-3 py-1 rounded-full font-bold text-sm">${{ course.fee }}</span>
    </div>

    <!-- Description -->
    <p class="text-gray-600 my-4 leading-relaxed">{{ course.description }}</p>

    <!-- Course Info -->
    <div class="bg-gray-100 p-3 rounded-lg my-4 space-y-2">
      <div class="flex justify-between text-sm text-gray-700">
        <span class="font-semibold">📅 Start Date:</span>
        <span class="text-blue-600 font-bold">{{ formatDate(course.startDate) }}</span>
      </div>
      <div class="flex justify-between text-sm text-gray-700">
        <span class="font-semibold">👥 Registered:</span>
        <span class="text-blue-600 font-bold">{{ course.participants.length }}</span>
      </div>
    </div>

    <!-- Register Button -->
    <button @click="openForm"
      class="w-full py-3 bg-indigo-500 text-white font-bold rounded-lg hover:bg-indigo-600 transition-colors duration-300">
      Register for Course
    </button>

    <!-- Registration Form Modal -->
    <div v-if="showForm" class="fixed inset-0 bg-black/80 flex justify-center items-center z-50 p-4"
      @click.self="closeForm">
      <div class="bg-white rounded-lg p-8 shadow-2xl max-w-md w-full relative">
        <!-- Close Button -->
        <button @click="closeForm" class="absolute top-3 right-4 text-gray-400 hover:text-gray-600 text-2xl font-bold">
          &times;
        </button>

        <!-- Form Title -->
        <h4 class="text-xl font-bold text-gray-800 mb-6">Register for {{ course.name }}</h4>

        <!-- Registration Form -->
        <form @submit.prevent="submitForm" class="space-y-4">
          <!-- Name Field -->
          <div>
            <label for="name" class="block text-gray-800 font-bold mb-2">Name:</label>
            <input v-model="formData.name" type="text" id="name" required placeholder="Enter your full name"
              class="w-full px-4 py-2 border border-gray-300 rounded-lg focus:outline-none focus:border-blue-500 focus:ring-2 focus:ring-blue-300" />
          </div>

          <!-- Email Field -->
          <div>
            <label for="email" class="block text-gray-800 font-bold mb-2">Email:</label>
            <input v-model="formData.email" type="email" id="email" required placeholder="Enter your email"
              class="w-full px-4 py-2 border border-gray-300 rounded-lg focus:outline-none focus:border-blue-500 focus:ring-2 focus:ring-blue-300" />
          </div>

          <!-- Submit Button -->
          <button type="submit"
            class="w-full py-3 bg-green-500 text-white font-bold rounded-lg hover:bg-green-600 transition-colors duration-300">
            Submit Registration
          </button>
        </form>

        <!-- Success Message -->
        <p v-if="successMessage" class="mt-4 text-green-600 font-bold text-center">
          {{ successMessage }}
        </p>
        <p v-if="errorMessage" class="mt-4 text-red-600 font-bold text-center">
          {{ errorMessage }}
        </p>
      </div>
    </div>

    <!-- Participants Section -->
    <div v-if="course.participants.length > 0" class="mt-6 pt-6 border-t border-gray-200">
      <h5 class="text-gray-800 font-bold mb-3">Registered Participants ({{ course.participants.length }})</h5>
      <ul class="space-y-2">
        <li v-for="(participant, index) in course.participants" :key="`${participant.id}`"
          class="p-2 bg-gray-100 rounded text-gray-700 text-sm">
          {{ participant.name }} - {{ participant.email }}
          <button @click="deleteParticipant(participant.id)"
            class="ml-2 text-red-500 hover:text-red-700 transition-colors duration-300 cursor-pointer">
            <svg xmlns="http://www.w3.org/2000/svg" class="h-4 w-4 inline-block" fill="none" viewBox="0 0 24 24"
              stroke="currentColor">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M6 18L18 6M6 6l12 12" />
            </svg>
          </button>
        </li>
      </ul>
    </div>
    <div v-if="course.participants.length === 0" class="text-gray-500 italic mt-4">
      No participants registered yet.
    </div>
  </div>
</template>

<script>
export default {
  name: 'CourseCard',
  emits: ['delete-participant', 'add-participant'],
  props: {
    course: {
      type: Object,
      required: true
    }
  },
  data() {
    return {
      showForm: false,
      formData: {
        name: '',
        email: ''
      },
      successMessage: '',
      errorMessage: ''
    };
  },
  methods: {
    openForm() {
      this.showForm = true;
      this.successMessage = '';
      this.errorMessage = '';
    },

    closeForm() {
      this.showForm = false;
      this.formData = { name: '', email: '' };
      this.successMessage = '';
      this.errorMessage = '';
    },

    submitForm() {
      const participant = {
        id: Date.now(),
        name: this.formData.name,
        email: this.formData.email
      };

      if (this.course.participants.some(p => p.email === participant.email)) {
        this.errorMessage = `Error: ${participant.email} is already registered for this course.`;
        return;
      }

      this.$emit('add-participant', {
        courseId: this.course.id,
        participant
      });

      this.successMessage = `${this.formData.name} has been registered successfully!`;
      this.errorMessage = '';
      this.formData = { name: '', email: '' };

      setTimeout(() => {
        this.closeForm();
      }, 1000);
    },

    formatDate(dateString) {
      const options = { year: 'numeric', month: 'long', day: 'numeric' };
      return new Date(dateString).toLocaleDateString('en-US', options);
    },

    deleteParticipant(participantId) {
      const index = this.course.participants.findIndex(p => p.id === participantId);
      if (index !== -1) {
        this.$emit('delete-participant', {
          courseId: this.course.id,
          participantIndex: index
        });
      }
    }
  }
};
</script>


<style scoped>
</style>
