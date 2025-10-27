<script setup>
import Main from '@/components/Main.vue';
import Packages from '~/components/Packages.vue';
import Business from '~/components/Business.vue';
import Get from '@/components/Get.vue';
import Serve from '~/components/Serve.vue';
import Card from '@/components/Card.vue';
import Project from '@/components/Project.vue';
import { ref, onMounted } from 'vue'

// Refs to your components or DOM sections
const projectRef = ref(null)
// Add more refs as needed

function scrollToSection(section) {
  const el = document.getElementById(`${section}-section`)
  if (el) {
    el.scrollIntoView({ behavior: 'smooth' })
  }
}

function taptoSection(section)
{
    const el = document.getElementById(`${section}-section`)
    if(el)
{
    el.scrollIntoView({ behavior: 'smooth'})
}
}


</script>

<template>
<Main />
<Packages @taptoSection="taptoSection" />
<Business />
<Get />
<Serve />
<Card @scrollToSection="scrollToSection" />
<Project id="enquiry-section" />
</template>