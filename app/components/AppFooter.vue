<template>
    <div class=" bg-[#262A3C] ">

        

  

        <div class="max-w-6xl mx-auto  px-2 pt-4 text-[#FFFFFF] ">


            <div class="grid grid-cols-6 gap-4">

                <div class="col-span-6 sm:col-span-2 space-y-2">
                    <div>
                        <img src="/photos/logo.png" alt="logo" class="p-2 rounded-md w-[10rem] bg-white mb-4"></img>
                        <p>
                            UXCrafts delivers custom web, mobile, and marketing solutions, helping businesses grow with
                            innovative, scalable digital technologies.
                        </p>
                    </div>
                    <div class="space-y-2 mb-2">
                        <h1 class="border-b border-[#FFFFFF] w-fit font-Nunito-Bold text-white mb-2">
                            Address
                        </h1>
                        <div class="flex gap-2 items-center">
                            <MapPinned class="w-10 text-white" />
                            <p>UX Crafts, opp. Cyber Towers, Surya Enclave, Madhapur, Hyderabad - 500081</p>
                        </div>
                        <div class="flex gap-2">
                            <Phone class="text-white" />
                            <p>+91 90321 78910</p>
                        </div>

                        <div class="flex gap-2">
                            <Mail class="text-white" />
                            <p>info@uxcrafts.com</p>
                        </div>

                    </div>
                </div>

                <div class=" col-span-6 sm:col-span-1 space-y-2">
                    <h1 class="border-b border-[#FFFFFF] w-fit font-Nunito-Bold text-white">Company</h1>
                    <p class="mt-4">Home</p>
                    <p>Services</p>
                    <p>Hire us</p>
                    <p>About us</p>
                    <p>Case Studies</p>
                    <p>Contact us</p>
                </div>

                <div class=" col-span-6 sm:col-span-1 space-y-2">
                    <h1 class="border-b border-[#FFFFFF] w-fit font-Nunito-Bold text-white">Quick Links</h1>
                    <p class="mt-4">Blog</p>
                    <p>Careers</p>
                    <p>Privacy Policy</p>
                    <p>Terms & Conditions</p>
                </div>

                <div class="col-span-6 sm:col-span-2 space-y-2">
                    <div>
                        <h1 class="border-b border-[#FFFFFF] w-fit font-Nunito-Bold text-white">Newsletter</h1>
                        <div class="flex border-b border-[#FFFFFF] w-fit  mt-2 space-y-2">
                            <label for="email">
                                <Mail class="text-white mr-2" />
                            </label>
                            <input type="email" id="email" placeholder="Enter your email Id"
                                class=" focus:outline-none">
                            <ArrowRight class="text-white" />
                        </div>
                    </div>

                    <div>
                        <h1 class="border-b border-[#FFFFFF] w-fit font-Nunito-Bold  mt-6">Follow Us</h1>
                        <div class="flex gap-4 mt-2 text-black">
                            <Facebook class="bg-white rounded-full w-10 h-9 p-1" />
                            <Twitter class="bg-white rounded-full w-10 h-9 p-1" />
                            <Instagram class="bg-white rounded-full w-10 h-9 p-1" />
                            <Linkedin class="bg-white rounded-full w-10 h-9 p-1" />
                        </div>
                    </div>
                </div>

            </div>

        </div>
        <div class="border-t-2 border-white mt-2"></div>
        <div class="max-w-6xl mx-auto flex justify-center py-2 pb-2">
            <a href="" class="">© 2024 All Rights Reserved | UX Crafts</a>
        </div>
    </div>
</template>

<script setup>

import { MapPinned, Phone, Mail, ArrowRight, Facebook, Twitter, Instagram, Linkedin } from 'lucide-vue-next';
</script>