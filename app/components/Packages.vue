<template>
    <div class="max-w-6xl mx-auto px-2 ">
        <div>
            <div class="lg:text-3xl text-2xl text-center font-Nunito-ExtraBold py-10 mt-6">
                <h1>Flexible eCommerce Packages</h1>
                <img src="/photos/marker.png" alt="marker" class="mx-auto">
            </div>

            <div class="grid grid-cols-6">
                <div class="col-span-2 sm:text-xl font-Nunito-Bold">
                    <button v-for="tab in tabs" :key="tab" @click="activeTab = tab"
                        class="flex py-5 text-center rounded-l-3xl border-2 border-[#DDDDDD] w-full px-2 "
                        :class="activeTab === tab ? 'w-full p-2  text-[#FF4E00]  rounded-l-3xl border-[#FF4E00] border-r-0 font-Nunito-Bold bg-[#FFF6F4]' : 'text-black hover:text-[#FF4E00] '">
                        {{ tab }}
                    </button>
                </div>

                <div class="text-black bg-[#FFF6F4] p-2 col-span-4 ">
                    <div v-if="activeTab === 'Website'" class="grid grid-cols-1 sm:grid-cols-4 gap-4 items-center">
                        <div class="col-span-2 ml-2">
                            <h1 class="text-xl font-Nunito-Bold">₹9,999/- per month</h1>
                            <ul class="list-disc list-inside mt-2 space-y-1 font-Nunito-Regular">
                                <li>Responsive online store design</li>
                                <li>Mobile login & easy product browsing</li>
                                <li>Secure payments & order tracking</li>
                                <li>Sales reports & SEO-ready setup</li>
                            </ul>
                            <button @click="scroll" class="border px-3 md:px-8 py-1 mt-3 rounded bg-[#FF4E00] text-white font-Nunito-ExtraBold">
                                Book a Demo
                            </button>
                        </div>
                        <div class="col-span-2 flex justify-center items-center">
                            <img src="/photos/package1.png" alt="image1" class="h-[15rem]">
                        </div>
                    </div>

                    <div v-else-if="activeTab === 'Website + Mobile app'" class="grid grid-cols-1 sm:grid-cols-4 gap-4 items-center">
                        <div class="col-span-2 ml-2">
                            <h1 class="text-xl font-Nunito-Bold"><strong>₹29,999/- per month</strong></h1>
                            <ul class="list-disc list-inside font-Nunito-Regular">
                                <li>Website + Android & iOS apps</li>
                                <li>Mobile login & seamless shopping</li>
                                <li>Secure checkout & order tracking</li>
                                <li>Push notifications & analytics</li>
                                <li>Play Store & App Store charges extra</li>
                            </ul>
                            <button @click="scroll" class="border px-3 md:px-8 py-1 mt-3 rounded bg-[#FF4E00] text-white font-Nunito-ExtraBold">Get Started</button>
                        </div>
                        <div class="col-span-2 flex justify-center items-center">
                            <img src="/photos/package2.png" alt="image1" class="h-[15rem]">
                        </div>
                    </div>
                    <div v-else-if="activeTab === 'Enterprise Plan'" class="grid grid-cols-1 sm:grid-cols-4 gap-4 items-center">
                        <div class="col-span-2 ml-2">
                            <ul class="list-disc list-inside">
                                <li>Tailor-made websites & mobile apps</li>
                                <li>Advanced integrations & automation solutions</li>
                                <li>Scalable systems built for high performance</li>
                                <li>End-to-end security & dedicated support</li>
                                <li>Flexible modules and custom feature development</li>
                                <li>Pricing customized as per project scope</li>
                            </ul>
                            <button @click="scroll" class="border px-3 md:px-8 py-1 mt-3 rounded bg-[#FF4E00] text-white font-Nunito-ExtraBold">Contact Us</button>
                        </div>
                        <div class="col-span-2 flex justify-center items-center">
                            <img src="/photos/package3.png" alt="image1">
                        </div>
                    </div>
                </div>
            </div>

        </div>
    </div>
</template>

<script setup>
import { ref } from 'vue'
const tabs = ['Website', 'Website + Mobile app', 'Enterprise Plan']
const activeTab = ref('Website')

import { defineEmits } from 'vue'
const emit = defineEmits(['taptoSection'])

const scroll = () => {
    emit('taptoSection', 'enquiry')
}
</script>