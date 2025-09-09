<script>
  import { onMount } from 'svelte';
  
  let isMenuOpen = false;
  let scrolled = false;
  
  const navItems = [
    { href: '#about', label: 'About', icon: 'M16 7a4 4 0 11-8 0 4 4 0 018 0zM12 14a7 7 0 00-7 7h14a7 7 0 00-7-7z' },
    { href: '#skills', label: 'Skills', icon: 'M9.663 17h4.673M12 3v1m6.364 1.636l-.707.707M21 12h-1M4 12H3m3.343-5.657l-.707-.707m2.828 9.9a5 5 0 117.072 0l-.548.547A3.374 3.374 0 0014 18.469V19a2 2 0 11-4 0v-.531c0-.895-.356-1.754-.988-2.386l-.548-.547z' },
    { href: '#experience', label: 'Experience', icon: 'M21 13.255A23.931 23.931 0 0112 15c-3.183 0-6.22-.62-9-1.745M16 6V4a2 2 0 00-2-2h-4a2 2 0 00-2-2v2m8 0V6a2 2 0 012 2v6a2 2 0 01-2 2H8a2 2 0 01-2-2V8a2 2 0 012-2V6' },
    { href: '#projects', label: 'Projects', icon: 'M19 11H5m14 0a2 2 0 012 2v6a2 2 0 01-2 2H5a2 2 0 01-2-2v-6a2 2 0 012-2m14 0V9a2 2 0 00-2-2M5 11V9a2 2 0 012-2m0 0V5a2 2 0 012-2h6a2 2 0 012 2v2M7 7h10' },
    { href: '#contact', label: 'Contact', icon: 'M3 8l7.89 4.26a2 2 0 002.22 0L21 8M5 19h14a2 2 0 002-2V7a2 2 0 00-2-2H5a2 2 0 00-2 2v10a2 2 0 002 2z' }
  ];
  
  onMount(() => {
    const handleScroll = () => {
      scrolled = window.scrollY > 50;
    };
    
    window.addEventListener('scroll', handleScroll);
    return () => window.removeEventListener('scroll', handleScroll);
  });
</script>

<nav class="fixed top-0 w-full z-50 transition-all duration-500 {scrolled ? 'py-2' : 'py-4'}">
  <!-- Glassmorphism Background -->
  <div class="absolute inset-0 bg-black/20 backdrop-blur-xl border-b border-white/10"></div>
  
  <!-- Glow Effect -->
  <div class="absolute inset-0 bg-gradient-to-r from-blue-500/5 via-purple-500/5 to-pink-500/5"></div>
  
  <div class="relative max-w-7xl mx-auto px-6">
    <div class="flex items-center justify-between">
      <!-- Logo with 3D Effect -->
      <a href="/" class="relative group">
        <div class="flex items-center space-x-3">
          <div class="relative">
            <div class="w-10 h-10 rounded-xl bg-gradient-to-r from-blue-600 to-purple-600 flex items-center justify-center glow-effect group-hover:scale-110 transition-all duration-300">
              <span class="text-white font-bold text-lg">AK</span>
            </div>
            <div class="absolute -inset-1 rounded-xl bg-gradient-to-r from-blue-600 to-purple-600 opacity-20 blur group-hover:opacity-40 transition-opacity"></div>
          </div>
          <span class="text-white font-bold text-xl group-hover:text-transparent group-hover:bg-gradient-to-r group-hover:from-blue-400 group-hover:to-purple-400 group-hover:bg-clip-text transition-all duration-300">
            Aman Kumar
          </span>
        </div>
      </a>
      
      <!-- Desktop Menu -->
      <div class="hidden md:flex items-center space-x-1">
        {#each navItems as item}
          <a 
            href={item.href} 
            class="group relative px-6 py-3 rounded-xl text-gray-300 hover:text-white transition-all duration-300 overflow-hidden"
          >
            <!-- Background effect -->
            <div class="absolute inset-0 bg-white/5 rounded-xl transform scale-0 group-hover:scale-100 transition-transform duration-300"></div>
            <div class="absolute inset-0 bg-gradient-to-r from-blue-600/20 to-purple-600/20 rounded-xl opacity-0 group-hover:opacity-100 transition-opacity duration-300"></div>
            
            <!-- Content -->
            <div class="relative flex items-center space-x-2">
              <svg class="w-4 h-4 opacity-70 group-hover:opacity-100 transition-opacity" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d={item.icon}></path>
              </svg>
              <span class="font-medium">{item.label}</span>
            </div>
            
            <!-- Hover line -->
            <div class="absolute bottom-0 left-1/2 w-0 h-0.5 bg-gradient-to-r from-blue-400 to-purple-400 group-hover:w-full group-hover:left-0 transition-all duration-300"></div>
          </a>
        {/each}
        
        <!-- CTA Button -->
        <div class="ml-6">
          <a href="#contact" class="btn-primary text-sm px-6 py-2">
            Hire Me
          </a>
        </div>
      </div>
      
      <!-- Mobile Menu Button -->
      <button 
        class="md:hidden relative w-12 h-12 rounded-xl bg-white/5 backdrop-blur-sm border border-white/10 flex items-center justify-center group"
        on:click={() => isMenuOpen = !isMenuOpen}
        aria-label="Toggle menu"
      >
        <div class="relative">
          <div class="w-6 h-0.5 bg-white transition-all duration-300 {isMenuOpen ? 'rotate-45 translate-y-0' : '-translate-y-2'}"></div>
          <div class="w-6 h-0.5 bg-white transition-all duration-300 {isMenuOpen ? 'opacity-0' : 'opacity-100'}"></div>
          <div class="w-6 h-0.5 bg-white transition-all duration-300 {isMenuOpen ? '-rotate-45 translate-y-0' : 'translate-y-2'}"></div>
        </div>
      </button>
    </div>
    
    <!-- Mobile Menu -->
    {#if isMenuOpen}
      <div class="md:hidden absolute top-full left-0 right-0 mt-2 mx-6">
        <div class="glass-card p-6 space-y-4">
          {#each navItems as item}
            <a 
              href={item.href} 
              class="group flex items-center space-x-4 p-3 rounded-xl text-gray-300 hover:text-white hover:bg-white/5 transition-all duration-300"
              on:click={() => isMenuOpen = false}
            >
              <div class="w-10 h-10 rounded-xl bg-gradient-to-r from-blue-600/20 to-purple-600/20 flex items-center justify-center group-hover:from-blue-600/40 group-hover:to-purple-600/40 transition-all duration-300">
                <svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                  <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d={item.icon}></path>
                </svg>
              </div>
              <span class="font-medium">{item.label}</span>
            </a>
          {/each}
          
          <div class="pt-4 border-t border-white/10">
            <a href="#contact" class="btn-primary w-full justify-center text-sm" on:click={() => isMenuOpen = false}>
              Let's Work Together
            </a>
          </div>
        </div>
      </div>
    {/if}
  </div>
</nav>

<!-- Navigation Spacing -->
<div class="h-20"></div>