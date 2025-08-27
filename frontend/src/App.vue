<template>
  <div class="bg-gray-100 min-h-screen">
    <!-- navbar -->
     <nav class="bg-white shadow-md">
      <div class="mx-auto container px-4 py-3">
        <div class="flex  items-center justify-between">
          <!-- logo -->
         <div class="flex items-center gap-2">
          <img src="/logo.png" alt="logo" width="60">
          <span class="text-2xl font-bold text-blue-600">ElectroHub</span>
         </div>

         <!-- desktop menu -->
          <div class="hidden md:flex items-center justify-center gap-4">
            <a class="text-gray-600 font-bold hover:text-blue-600" href="#">Home</a>
            <a class="text-gray-600 font-bold hover:text-blue-600" href="#about">About Us</a>
            <a class="text-gray-600 font-bold hover:text-blue-600" href="#features">Features</a>
            <a class="text-gray-600 font-bold hover:text-blue-600" href="#contact">Contact Us</a>
            <a class="text-white bg-blue-600 px-4 py-2 rounded-md font-bold" href="#">Login</a>
          </div>

          <!-- mobile menu -->
           <div class="md:hidden">
            <button @click="showMenu = !showMenu">
              <img src="/dial-pad.png" alt="phone" width="40">
            </button>
           </div>
        </div>

        <div v-if="showMenu" class="md:hidden flex flex-col items-center space-y-3 border-t">
          <a class="text-gray-600 font-bold hover:text-blue-600" href="#">Home</a>
          <a class="text-gray-600 font-bold hover:text-blue-600" href="#about">About Us</a>
          <a class="text-gray-600 font-bold hover:text-blue-600" href="#features">Features</a>
          <a class="text-gray-600 font-bold hover:text-blue-600" href="#contact">Contact Us</a>
          <a class="text-white bg-blue-600 px-4 py-2 rounded-md font-bold" href="#">Login</a>
        </div>
      </div>
     </nav>

     <!-- hero section -->
      <section class="bg-gradient-to-r from-blue-600 to-purple-600 py-16">
        <div class="container mx-auto px-4">
          <div class="">
            <h3 class="text-center text-5xl font-bold text-white">Welcome to ElectroHub</h3>
            <p class="text-white text-center mt-4 mb-6 mx-auto max-w-2xl text-xl">Your one-stop destinationfor the latest electronics and gadgets at unbeatable prices.</p>

            <!-- buutons -->
             <div class="flex justify-center items-center gap-8 mb-4">
              <button class="bg-white px-6 py-3 text-blue-600 font-bold rounded-md">Shop Now</button>
              <button class="border rounded-md px-6 py-3 hover:bg-white hover:text-blue-600 font-bold text-white">View Details</button>
             </div>
          </div>
        </div>
      </section>

      <!-- featured products section -->
       <section class="bg-white py-16">
        <div class="container mx-auto px-4">
          <!-- title -->
           <h3 class="text-center text-3xl font-bold mb-12">Featured Products</h3>

           <!-- products -->
            <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
              <div v-for="(product, index) in products" class="bg-gray-50 rounded-md shadow-md hover:shadow-lg" :key="index">
                <!-- image -->
                 <div class="bg-gray-400 flex items-center justify-center h-64 rounded-md">
                  <img :src="product.image" :alt="product.image" width="90">
                 </div>

                 <!-- desc -->
                  <div class="p-4">
                    <h3 class="text-xl font-bold mb-2">{{ product.name }}</h3>
                    <p class="text-lg font-bold text-blue-600">{{ product.price }}</p>

                    <!-- add to cart button -->
                     <button class="w-full text-white rounded-md bg-blue-600 p-2 font-bold mt-4">
                      Add to Cart
                     </button>
                  </div>
              </div>
            </div>
        </div>
       </section>

       <!-- about section -->
        <section id="about" class="py-16 bg-gray-50">
          <div class="container mx-auto px-4">
            <!-- title -->
             <h3 class="text-center mb-12 font-bold text-3xl">About Us</h3>

             <div class="flex flex-col md:flex-row items-center gap-8">
              <!-- image -->
              <div class="bg-gray-300 rounded-md h-80 w-full md:w-1/2 flex justify-center items-center">
                <img src="/logo.png" alt="logo.png" width="300">
              </div>

              <!-- desc -->
               <div class="md:w-1/2">
                <h3 class="text-center text-2xl font-bold mb-4">Why Choose ElectroHub?</h3>
                <p class="text-gray-600 text-lg mb-8">At ElectroHub, we&apos;re passionate about technology and committed to bringing you the latest 
                  electronic devices from trusted brands around the world. Since 2020, we&apos;ve been tech enthusiasts 
                  with high-quality products at competitive prices.
                </p>

                <ul class="space-y-3">

                  <li class="flex gap-1">
                    <img src="/checked.png" alt="checked" width="30">
                    <span>5+ years of industry experience</span>
                  </li>

                  <li class="flex gap-1">
                    <img src="/checked.png" alt="checked" width="30">
                    <span>Authentic products with manufacturer warranty</span>
                  </li>

                  <li class="flex gap-1">
                    <img src="/checked.png" alt="checked" width="30">
                    <span>Free shipping on orders over 15,000</span>
                  </li>

                  <li class="flex gap-1">
                    <img src="/checked.png" alt="checked" width="30">
                    <span>30-day money-back guarantee</span>
                  </li>
                </ul>
               </div>
             </div>
          </div>
        </section>

        <!-- features section -->
         <section id="features" class="py-16 bg-white">
          <div class="container mx-auto px-4">
            <!-- title -->
             <h3 class="text-center text-3xl mb-12 font-bold">Why Shop With Us?</h3>

             <!-- features -->
              <div class="grid grid-cols-1 md:grid-cols-3 gap-4">
                <div class="bg-gray-100 shadow-md p-8" v-for="(feature, index) in features" :key="index">
                    <!-- image -->
                    <img :src="feature.image" :alt="feature.image" width="40">
                    <div class="text-center">
                      <h3 class="font-bold text-xl mb-2">{{ feature.title }}</h3>
                      <p class="text-gray-500">{{ feature.desc }}</p>
                    </div>
                </div>
              </div>
          </div>
         </section>

         <!-- contact section -->
          <section id="contact" class="bg-gray-50 py-16">
            <div class="container mx-auto px-4">
              <!-- title -->
               <h3 class="text-center font-bold text-3xl mb-12">Contact Us</h3>

               <div class="flex flex-col md:flex-row items-center gap-4">
                <!-- form -->
                <div class="bg-white rounded-md p-8 shadow-md md:w-1/2 w-full">
                  <form action="">
                    <!-- title -->
                     <h3 class="font-bold text-xl mb-4">Send us a message</h3>

                     <!-- name -->
                      <div class="">
                        <label class="block text-gray-600 mb-2" for="name">Name</label>
                        <input class="rounded-md outline-none w-full border p-2 hover:border-blue-600 mb-2" type="text" name="name" id="name" placeholder="Your name">
                      </div>

                      <!-- email -->
                       <div class="">
                        <label class="block text-gray-600 mb-2" for="email">Email</label>
                        <input class="rounded-md outline-none w-full border p-2 hover:border-blue-600 mb-2" type="email" name="email" id="email" placeholder="Your email">
                       </div>

                       <!-- message -->
                        <div class="">
                          <label class="block text-gray-600 mb-2" for="message">Message</label>
                          <textarea class="rounded-md outline-none w-full border p-2 hover:border-blue-600 mb-2" name="message" id="message" rows="4" placeholder="Your message"></textarea>
                        </div>

                        <!-- button -->
                         <button class="rounded-md bg-blue-600 w-full p-2 font-bold text-white">
                          Send Message
                         </button>
                  </form>
                </div>

                <!-- contact info -->
                 <div class="md:w-1/2 w-full bg-white rounded-md p-8 shadow-md">
                  <!-- title -->
                   <h3 class="font-bold text-xl mb-4">Get in touch</h3>
                   <!-- contacts -->
                    <div class="flex gap-2 items-center" v-for="(contact, index) in contacts" :key="index">
                      <!-- image -->
                        <img :src="contact.image" :alt="contact.image" width="40">
                        <div class="">
                        <h3 class="font-bold mb-2">{{ contact.title }}</h3>
                        <div class="" v-for="(line, i) in contact.desc" :key="i">
                          <p class="mb-1 text-gray-500">{{ line }}</p>
                        </div>
                        </div>
                    </div>
                 </div>
               </div>
            </div>
          </section>

          <!-- footer -->
           <footer class="bg-gray-900 py-12">
            <div class="container mx-auto px-4">

              <div class="grid grid-cols-1 md:grid-cols-4 gap-4">
                <!-- ElectroHub -->
                <div class="">
                  <h3 class="text-white font-bold mb-2">ElectroHub</h3>
                  <p class="text-gray-500">Your trusted partner for all electronics since 2020</p>
                </div>

                <!-- Quick Links -->
                  <div class="">
                    <h3 class="text-white font-bold mb-2">Quick Links</h3>

                    <ul class="space-y-3">
                      <li class="flex flex-col">
                        <a class="text-gray-500 hover:text-white" href="#">Home</a>
                        <a class="text-gray-500 hover:text-white" href="#about">About Us</a>
                        <a class="text-gray-500 hover:text-white" href="#features">Features</a>
                        <a class="text-gray-500 hover:text-white" href="#contact">Contact Us</a>
                      </li>
                    </ul>
                  </div>

                  <!-- Categories -->
                  <div class="">
                    <h3 class="text-white font-bold mb-2">Categories</h3>
                    <ul class="space-y-3">
                      <li class="flex flex-col">
                        <a class="text-gray-500 hover:text-white" href="#">Smartphones</a>
                        <a class="text-gray-500 hover:text-white" href="#">Laptops</a>
                        <a class="text-gray-500 hover:text-white" href="#">Audio devices</a>
                        <a class="text-gray-500 hover:text-white" href="#">Accessories</a>
                      </li>
                    </ul>
                  </div>

                  <!-- NewsLetter -->
                    <div class="">
                      <h3 class="text-white font-bold mb-2">Newsletter</h3>
                      <p class="text-gray-500 mb-4">Subscribe for updates and offers</p>

                      <input class="p-2 rounded-l-md outline-none" type="email" name="email" id="email" placeholder="mutidawilz@gmail.com">
                      <button class="rounded-r-md bg-blue-600 p-2 text-white">Subscribe</button>
                    </div>
              </div>
              <!-- copyright -->
               <p class="text-white mt-4">©{{ new Date().getFullYear() }}. All rights reserved</p>
            </div>
           </footer>
  </div>
</template>

<script setup>
import { ref } from 'vue';

const showMenu = ref(false);

const products = [
  { name: "Wireless Earbuds", price: "400", image: "/earbuds.png" },
  { name: "Smart Watch", price: "700", image: "/smartwatch.png" },
  { name: "4K Monitor", price: "8000", image: "/4k.png" },
]

const features = [
  { title: "Secure Payment", desc: "All transactions are encrypted and secure with multiple paymnet options.", image: "/lock.png" },
  { title: "Fast Delivery", desc: "We ship nationwide with delivery in 2-3 business days for most items.", image: "/cargo-truck.png" },
  { title: "24/7 Support", desc: "Our customer service team is available around the clock to assist you.", image: "/customer-support.png"}
]

const contacts = [
  { title: "Address", desc: ["123 Tech Street"], image: "/address.png" },
  { title: "Phone", desc: ["+254 791 738 418"], image: "/phone.svg" },
  { title: "Email", desc: ["mutidawilz@gmail.com"], image: "/email.svg" },
  { title: "Working Hours", desc: ["Monday-Friday: 9am-8pm", "Saturday-Sunday: 10am-6pm"], image: "/hour.png" },
]
</script>
