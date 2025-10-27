<template>

    <div class="max-w-6xl mx-auto flex justify-center py-10 md:px-4 px-2 my-12">

        <div class="max-w-3xl w-full bg-white border-2 border-black rounded-2xl shadow-[0_4px_10px_rgba(0,0,0,0.5)] text-center p-8">
            <!-- Heading -->
            <div class="text-xl sm:text-3xl flex flex-col items-center text-center font-Nunito-ExtraBold">
                <h1>Ready to Build or Upgrade Your Online Store?</h1>
                <img src="/photos/marker.png" alt="marker" class="mt-2" />
            </div>

            <!-- Paragraph -->
            <div class="mt-4 font-Nunito-Regular text-md sm:text-xl">
                <p>
                    Let’s create an eCommerce platform that delivers powerful performance
                    and real business growth.
                </p>
            </div>

            <!-- Button -->
            <div class="mt-6 font-Nunito-Bold text-lg sm:text-xl">
                <button @click="handleScrollToBusiness" class="bg-[#FF4E00] text-white px-5 py-2 rounded-md hover:bg-[#e04300] transition">
                    Book a Free Consultation Today!
                </button>
            </div>
        </div>
    </div>
</template>

<script setup>
import { defineEmits } from 'vue'

const emit = defineEmits(['scrollToSection'])

const handleScrollToBusiness = () => {
  emit('scrollToSection', 'enquiry')
}

</script>