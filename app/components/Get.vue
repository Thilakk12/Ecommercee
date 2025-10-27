

<template>
 <div class="bg-[#FAFBFF] mt-14 p-6">
     <div class="max-w-6xl mx-auto flex flex-col items-center ">
    <div class="text-3xl text-center font-Nunito-ExtraBold">
      <h1>What You’ll Get</h1>
      <img src="/photos/marker.png" alt="marker" class="mx-auto">
    </div>

    <div class="grid grid-cols-1 sm:grid-cols-4 gap-4 mt-6">
      <div v-for="(point, index) in points" :key="index" class="text-center">
        <img :src="point.image" alt="img" class="w-10 h-10 mx-auto mb-2" />
        <h2 class="font-Nunito-Bold">{{ point.heading }}</h2>
        <p class="text-sm text-gray-600 font-Nunito-Regular">{{ point.desc }}</p>
      </div>
    </div>
  </div>
 </div>
</template>

<script setup>
const points = [
    {
        image: '/photos/get1.png',
        heading: 'Custom Stores',
        desc: 'Shopify, WooCommerce, Magento, Laravel'
    },
    {
        image: '/photos/get2.png',
        heading: 'UI/UX Design',
        desc: 'Designs that drive sales'
    },
    {
        image: '/photos/get3.png',
        heading: 'Mobile Apps',
        desc: 'Can be scalable to have your own Android and IOS Apps.'
    },
    {
        image: '/photos/get4.png',
        heading: 'Secure Payments',
        desc: 'Safe and easy transactions'
    },
    {
        image: '/photos/get5.png',
        heading: 'Inventory Control',
        desc: 'Real-time product management'
    },
    {
        image: '/photos/get6.png',
        heading: 'Order Tracking',
        desc: 'Automated updates & analytics'
    },
    {
        image: '/photos/get7.png',
        heading: 'SEO & Speed',
        desc: 'Fast, high-ranking performance'
    },
    {
        image: '/photos/get8.png',
        heading: 'Ongoing Support',
        desc: 'Reliable maintenance & updates'
    }
]
</script>