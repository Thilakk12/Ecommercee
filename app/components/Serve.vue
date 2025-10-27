<template>
    <div class="max-w-6xl mx-auto   mt-10 px-2 px-2">
        <div class="text-3xl flex flex-col items-center font-Nunito-ExtraBold pt-6">
            <h1>Industries We Serve</h1>
            <img src="/photos/marker.png" alt="marker">
        </div>
        <div class="mb-4 text-center font-Nunito-Regular pt-4 text-lg">
            <p>We have experience across a diverse range of industries, delivering tailored solutions that meet unique
                market demands.</p>
        </div>
        <div class="flex flex-col lg:flex-row gap-2 items-center">
            <div class=" grid grid-cols-1 sm:grid-cols-2 gap-5  w-full">
                <div v-for="(ser, index) in services" :key="index" class="flex items-center gap-3 rounded-xl p-2"
                    :class="ser.color">
                    <img :src="ser.image" alt="img" class="w-10 h-10" />
                    <div>
                        <h1 class="text-lg font-Nunito-Bold">{{ ser.heading }}</h1>
                    </div>
                </div>

            </div>

            <div class="w-full h-full flex justify-center items-center lg:justify-end mt-2">
                <img src="/photos/serveimage.jpg" alt="image">
            </div>
        </div>
    </div>
</template>

<script setup>
const services = [
    {
        image: '/photos/serve1.png',
        heading: 'Fashion',
        color: 'bg-[#EFF9F8]'
    },
    {
        image: '/photos/serve2.png',
        heading: 'Electronics',
        color: 'bg-[#FEF2F4]'

    },
    {
        image: '/photos/serve3.png',
        heading: 'Furniture',
        color: 'bg-[#FDF9EE]'
    },
    {
        image: '/photos/serve4.png',
        heading: 'Grocery',
        color: 'bg-[#EFFAF4]'
    },
    {
        image: '/photos/serve5.png',
        heading: 'Health & Beauty',
        color: 'bg-[#F7F4FF]'
    },
    {
        image: '/photos/serve6.png',
        heading: 'Automobile Accessories',
        color: 'bg-[#FEF7EF]'
    },
    {
        image: '/photos/serve7.png',
        heading: 'Food Delivery',
        color: 'bg-[#F4F4FE]'
    },
    {
        image: '/photos/serve8.png',
        heading: 'Jewellery',
        color: 'bg-[#FEF2F6]'
    }
]
</script>