<script>
  import { onMount } from 'svelte';
  
  let heroRef;
  let mounted = false;
  
  onMount(() => {
    mounted = true;
  });
</script>

<!-- Animated Background Elements -->
<div class="fixed inset-0 overflow-hidden pointer-events-none">
  {#each Array(6) as _, i}
    <div 
      class="absolute w-2 h-2 bg-blue-400 rounded-full opacity-20 floating"
      style="left: {Math.random() * 100}%; top: {Math.random() * 100}%; animation-delay: {i * 0.5}s;"
    ></div>
  {/each}
  
  {#each Array(4) as _, i}
    <div 
      class="absolute w-32 h-32 border border-purple-500/10 rounded-full floating"
      style="left: {Math.random() * 80}%; top: {Math.random() * 80}%; animation-delay: {i * 1}s; animation-duration: {4 + i}s;"
    ></div>
  {/each}
</div>

<section class="relative min-h-screen flex items-center justify-center overflow-hidden">
  <!-- Dynamic Grid Background -->
  <div class="absolute inset-0 opacity-20">
    <div class="absolute inset-0" style="background-image: linear-gradient(rgba(59, 130, 246, 0.1) 1px, transparent 1px), linear-gradient(90deg, rgba(59, 130, 246, 0.1) 1px, transparent 1px); background-size: 50px 50px;"></div>
  </div>
  
  <!-- Central Glow Effect -->
  <div class="absolute inset-0 bg-gradient-radial from-blue-500/10 via-transparent to-transparent"></div>
  
  <div bind:this={heroRef} class="relative max-w-6xl mx-auto px-6 py-20 text-center z-10">
    <div class="space-y-8">
      <!-- Animated Avatar/Logo Area -->
      <div class="relative mx-auto w-32 h-32 mb-8">
        <div class="absolute inset-0 rounded-full bg-gradient-to-r from-blue-500 to-purple-600 opacity-20 animate-pulse"></div>
        <div class="absolute inset-2 rounded-full bg-gradient-to-r from-blue-600 to-purple-700 flex items-center justify-center glow-effect">
          <span class="text-white font-bold text-2xl">AK</span>
        </div>
        <div class="absolute -inset-4 rounded-full border border-blue-500/30 floating"></div>
      </div>
      
      <!-- Main Title with 3D Effect -->
      <div class="space-y-4">
        <h1 class="text-4xl sm:text-5xl md:text-6xl lg:text-8xl font-black leading-tight">
          <span class="block text-white mb-2">Hi, I'm</span>
          <span class="block text-gradient glow-effect">Aman Kumar</span>
        </h1>
        
        <div class="relative">
          <h2 class="text-lg sm:text-xl md:text-2xl lg:text-4xl font-light text-blue-300 mb-2">
            Full-Stack Developer
          </h2>
          <div class="text-base sm:text-lg md:text-xl text-gray-300 max-w-4xl mx-auto leading-relaxed px-4">
            Passionate developer eager to leverage cutting-edge technologies and create 
            <span class="text-gradient font-semibold">innovative solutions</span> 
            that shape the future of digital experiences.
          </div>
        </div>
      </div>
      
      <!-- Enhanced Action Buttons -->
      <div class="flex flex-col sm:flex-row gap-6 justify-center items-center mt-12">
        <a href="#projects" class="btn-primary inline-flex items-center gap-3 group">
          <span>Explore My Work</span>
          <svg class="w-5 h-5 transform group-hover:translateX-1 transition-transform" fill="none" stroke="currentColor" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M17 8l4 4m0 0l-4 4m4-4H3"></path>
          </svg>
        </a>
        
        <a href="#contact" class="btn-secondary inline-flex items-center gap-3 group">
          <svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M8 12h.01M12 12h.01M16 12h.01M21 12c0 4.418-4.03 8-9 8a9.863 9.863 0 01-4.255-.949L3 20l1.395-3.72C3.512 15.042 3 13.574 3 12c0-4.418 4.03-8 9-8s9 3.582 9 8z"></path>
          </svg>
          <span>Let's Connect</span>
        </a>
      </div>
      
      <!-- Enhanced Contact Links with 3D Cards -->
      <div class="grid grid-cols-1 sm:grid-cols-3 gap-4 mt-12 max-w-4xl mx-auto px-4">
        <a 
          href="tel:+917979971209" 
          class="glass-card card-3d p-4 sm:p-6 group hover:scale-105 transition-all duration-500"
        >
          <div class="flex flex-col items-center space-y-3">
            <div class="w-12 h-12 rounded-full bg-gradient-to-r from-green-400 to-blue-500 flex items-center justify-center glow-effect">
              <svg class="w-6 h-6 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3 5a2 2 0 012-2h3.28a1 1 0 01.948.684l1.498 4.493a1 1 0 01-.502 1.21l-2.257 1.13a11.042 11.042 0 005.516 5.516l1.13-2.257a1 1 0 011.21-.502l4.493 1.498a1 1 0 01.684.949V19a2 2 0 01-2 2h-1C9.716 21 3 14.284 3 6V5z"></path>
              </svg>
            </div>
            <div class="text-center">
              <h3 class="text-white font-semibold">Phone</h3>
              <p class="text-blue-300 text-sm">+91-7979971209</p>
            </div>
          </div>
        </a>
        
        <a 
          href="mailto:2329.aman@gmail.com" 
          class="glass-card card-3d p-6 group hover:scale-105 transition-all duration-500"
        >
          <div class="flex flex-col items-center space-y-3">
            <div class="w-12 h-12 rounded-full bg-gradient-to-r from-purple-400 to-pink-500 flex items-center justify-center glow-effect">
              <svg class="w-6 h-6 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3 8l7.89 4.26a2 2 0 002.22 0L21 8M5 19h14a2 2 0 002-2V7a2 2 0 00-2-2H5a2 2 0 00-2 2v10a2 2 0 002 2z"></path>
              </svg>
            </div>
            <div class="text-center">
              <h3 class="text-white font-semibold">Email</h3>
              <p class="text-blue-300 text-sm">2329.aman@gmail.com</p>
            </div>
          </div>
        </a>
        
        <div class="glass-card card-3d p-6 group hover:scale-105 transition-all duration-500">
          <div class="flex flex-col items-center space-y-3">
            <div class="flex gap-3">
              <a 
                href="https://linkedin.com/in/amankumar" 
                class="w-10 h-10 rounded-full bg-gradient-to-r from-blue-600 to-blue-700 flex items-center justify-center glow-effect hover:scale-110 transition-transform"
                aria-label="LinkedIn"
              >
                <svg class="w-5 h-5 text-white" fill="currentColor" viewBox="0 0 20 20">
                  <path fill-rule="evenodd" d="M16.338 16.338H13.67V12.16c0-.995-.017-2.277-1.387-2.277-1.39 0-1.601 1.086-1.601 2.207v4.248H8.014v-8.59h2.559v1.174h.037c.356-.675 1.227-1.387 2.526-1.387 2.703 0 3.203 1.778 3.203 4.092v4.711zM5.005 6.575a1.548 1.548 0 11-.003-3.096 1.548 1.548 0 01.003 3.096zm-1.337 9.763H6.34v-8.59H3.667v8.59zM17.668 1H2.328C1.595 1 1 1.581 1 2.298v15.403C1 18.418 1.595 19 2.328 19h15.34c.734 0 1.332-.582 1.332-1.299V2.298C19 1.581 18.402 1 17.668 1z" clip-rule="evenodd"></path>
                </svg>
              </a>
              
              <a 
                href="https://github.com/amankumar" 
                class="w-10 h-10 rounded-full bg-gradient-to-r from-gray-700 to-gray-800 flex items-center justify-center glow-effect hover:scale-110 transition-transform"
                aria-label="GitHub"
              >
                <svg class="w-5 h-5 text-white" fill="currentColor" viewBox="0 0 20 20">
                  <path fill-rule="evenodd" d="M10 0C4.477 0 0 4.484 0 10.017c0 4.425 2.865 8.18 6.839 9.504.5.092.682-.217.682-.483 0-.237-.008-.868-.013-1.703-2.782.605-3.369-1.343-3.369-1.343-.454-1.158-1.11-1.466-1.11-1.466-.908-.62.069-.608.069-.608 1.003.07 1.531 1.032 1.531 1.032.892 1.53 2.341 1.088 2.91.832.092-.647.35-1.088.636-1.338-2.22-.253-4.555-1.113-4.555-4.951 0-1.093.39-1.988 1.029-2.688-.103-.253-.446-1.272.098-2.65 0 0 .84-.27 2.75 1.026A9.564 9.564 0 0110 4.844c.85.004 1.705.115 2.504.337 1.909-1.296 2.747-1.027 2.747-1.027.546 1.379.203 2.398.1 2.651.64.7 1.028 1.595 1.028 2.688 0 3.848-2.339 4.695-4.566 4.942.359.31.678.921.678 1.856 0 1.338-.012 2.419-.012 2.747 0 .268.18.58.688.482A10.019 10.019 0 0020 10.017C20 4.484 15.522 0 10 0z" clip-rule="evenodd"></path>
                </svg>
              </a>
            </div>
            <div class="text-center">
              <h3 class="text-white font-semibold">Social</h3>
              <p class="text-blue-300 text-sm">Let's connect!</p>
            </div>
          </div>
        </div>
      </div>
      
      <!-- Scroll Indicator -->
      <div class="absolute bottom-8 left-1/2 transform -translate-x-1/2">
        <div class="flex flex-col items-center space-y-2">
          <span class="text-blue-300 text-sm font-medium">Scroll to explore</span>
          <div class="w-6 h-10 border-2 border-blue-400 rounded-full flex justify-center">
            <div class="w-1 h-3 bg-blue-400 rounded-full mt-2 animate-bounce"></div>
          </div>
        </div>
      </div>
    </div>
  </div>
</section>

<style>
  @keyframes pulse {
    0%, 100% { opacity: 0.5; }
    50% { opacity: 1; }
  }
  
  .bg-gradient-radial {
    background: radial-gradient(circle at center, var(--tw-gradient-stops));
  }
</style>