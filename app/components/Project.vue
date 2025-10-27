<template>
    <div class="bg-[#FFFBFA] mt-4 sm:py-4">
        <div class="max-w-6xl mx-auto mt-4">
            <div class="text-3xl flex flex-col items-center text-center font-Nunito-ExtraBold">
                <h1>Project Enquiry</h1>
                <img src="/photos/marker.png" alt="marker">
            </div>
            <div class="text-center font-Nunito-Regular">
                <p>Let’s Build Your eCommerce Success Story!</p>
            </div>


            <div class="max-w-6xl mx-auto flex flex-col lg:flex-row gap-6 items-stretch p-6">

                <!-- Form Section (60%) -->
                <form
                    class="w-full lg:w-3/5 border-2 border-black rounded-2xl p-6 grid grid-cols-1 sm:grid-cols-2 gap-4 font-Nunito-Regular">

                    <!-- Full Name -->
                    <div class="flex flex-col">
                        <label for="name">Full Name*</label>
                        <input type="text" id="name" class="border rounded-md p-2" placeholder="Enter your Name" />
                    </div>

                    <!-- Company Name -->
                    <div class="flex flex-col">
                        <label for="companyName">Company Name*</label>
                        <input type="text" id="companyName" class="border rounded-md p-2"
                            placeholder="Enter your Company Name" />
                    </div>

                    <!-- Email -->
                    <div class="flex flex-col">
                        <label for="email">Email</label>
                        <input type="email" id="email" class="border rounded-md p-2" placeholder="Enter your email" />
                    </div>

                    <!-- Phone Number -->
                    <div class="flex flex-col">
                        <label for="phone">Phone Number</label>
                        <input type="tel" id="phone" class="border rounded-md p-2"
                            placeholder="Enter your phone number" />
                    </div>

                    <!-- Type of Business -->
                    <div class="flex flex-col">
                        <label for="business">Type of Business</label>
                        <select id="business" class="border rounded-md p-2">
                            <option value="" disabled selected>Select your business type</option>
                            <option  value="ecommerce">E-commerce</option>
                            <option value="retail">Retail</option>
                            <option value="services">Services</option>
                        </select>
                    </div>

                    <!-- Project Budget -->
                    <div class="flex flex-col">
                        <label for="budget">Project Budget</label>
                        <select id="budget" class="border rounded-md p-2">
                            <option value="" disabled selected>Select your budget</option>
                            <option value="low">1k - 5k</option>
                            <option value="medium">5k - 15k</option>
                            <option value="high">15k+</option>
                        </select>
                    </div>

                    <!-- Preferred Timeline -->
                    <div class="flex flex-col">
                        <label for="timeline">Preferred Timeline</label>
                        <select id="timeline" class="border rounded-md p-2">
                            <option value="" disabled selected>Select timeline</option>
                            <option value="1month">1 Month</option>
                            <option value="3months">3 Months</option>
                            <option value="6months">6 Months</option>
                        </select>
                    </div>

                    
                    <!-- Attach File (span 2 columns) -->
                    <div class="flex flex-col ">
                        <label for="attachment">Attach File</label>
                        <input type="file" id="attachment" class="border rounded-md p-2" />
                    </div>

                    <!-- Project Description (span 2 columns) -->
                    <div class="flex flex-col ">
                        <label for="ProjectDescription">Project Description</label>
                        <textarea type="text" id="ProjectDescription" class="border rounded-md p-2 h-20 overflow-y-auto resize-none"
                            placeholder="Enter project description" />
                    </div>

                    

                    <!-- What are you looking for (span 2 columns) -->
                    <div class="flex flex-col ">
                        <label for="lookingFor">What are you looking for?</label>
                        <textarea id="lookingFor" placeholder="Describe your requirements"
                            class="border rounded-md p-2 h-20 overflow-y-auto resize-none"></textarea>
                    </div>
                    <!-- Submit Button (span 2 columns) -->
                    <div class="sm:col-span-2 flex font-Nunito-ExtraBold">
                        <button type="submit" class="border rounded-xl px-6 bg-[#FF4E00] text-white">Submit</button>
                    </div>

                    

                </form>

                <!-- Image Section (40%) -->
                <div class="w-full lg:w-2/5 flex justify-center">
                    <img src="/photos/projects.jpg" alt="Illustration" class="w-full object-cover h-full rounded-xl" />
                </div>

            </div>





        </div>
    </div>
</template>

<script setup>

</script>
