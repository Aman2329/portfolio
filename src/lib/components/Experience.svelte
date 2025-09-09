<script>
  import { onMount } from 'svelte';
  
  let experienceSection;
  let visible = false;
  
  const experiences = [
    {
      title: "Backend Developer",
      company: "Credit Bharat",
      location: "Online",
      duration: "March 2024 - June 2024",
      type: "Remote",
      description: [
        "Developed and implemented several APIs to ensure smooth data exchange between services, resulting in a 25% reduction in response times.",
        "Designed user interfaces in Figma, leveraging Locofy AI for efficient front-end code generation, which reduced development time by 40%.",
        "Created a comprehensive database schema using Prisma, ensuring data integrity through foreign key relationships, enhancing data accuracy by 20%."
      ],
      techStack: ["Figma", "Locofy AI", "Prisma", "PostgreSQL", "SvelteKit"],
      color: "from-blue-500 to-cyan-500",
      icon: "M4 7v10c0 2.21 3.39 4 7.5 4s7.5-1.79 7.5-4V7c0 2.21-3.39 4-7.5 4S4 9.21 4 7zM4 7c0-2.21 3.39-4 7.5-4s7.5 1.79 7.5 4"
    },
    {
      title: "Web Developer", 
      company: "SPONSO BUSINESS INDIA PVT LTD",
      location: "Patna, India",
      duration: "Nov 2023 – Mar 2024",
      type: "On-site",
      description: [
        "Developed a responsive landing page utilizing HTML, CSS, JavaScript, and SvelteKit, resulting in a 30% increase in user engagement.",
        "Engaged in the 'Join Mates' app development for travelers using Flutter, contributing to a projected 15% increase in user retention.",
        "Designed the UI for TrainApp with Flutter, incorporating Lottie animations resulting in a 30% increase in user satisfaction."
      ],
      techStack: ["HTML", "CSS", "JavaScript", "Flutter", "SvelteKit"],
      color: "from-green-500 to-emerald-500",
      icon: "M10 20l4-16m4 4l4 4-4 4M6 16l-4-4 4-4"
    }
  ];
  
  onMount(() => {
    const observer = new IntersectionObserver((entries) => {
      entries.forEach((entry) => {
        if (entry.isIntersecting) {
          visible = true;
        }
      });
    }, { threshold: 0.2 });
    
    if (experienceSection) observer.observe(experienceSection);
    
    return () => observer.disconnect();
  });
</script>

<section id="experience" bind:this={experienceSection} class="relative section-padding overflow-hidden">
  <!-- Background Effects -->
  <div class="absolute inset-0 opacity-5">
    <div class="absolute inset-0" style="background-image: repeating-linear-gradient(45deg, transparent, transparent 2px, rgba(59, 130, 246, 0.1) 2px, rgba(59, 130, 246, 0.1) 4px); background-size: 28px 28px;"></div>
  </div>
  
  <!-- Floating Elements -->
  <div class="absolute top-32 left-16 w-24 h-24 bg-blue-500/5 rounded-full blur-xl floating"></div>
  <div class="absolute bottom-40 right-20 w-32 h-32 bg-green-500/5 rounded-full blur-xl floating" style="animation-delay: 3s;"></div>
  
  <div class="relative max-w-7xl mx-auto">
    <!-- Section Header -->
    <div class="text-center mb-12 sm:mb-16 md:mb-20 {visible ? 'animate-fadeInUp' : 'opacity-0'}">
      <h2 class="text-3xl sm:text-4xl md:text-5xl lg:text-7xl font-black mb-6">
        <span class="text-white">Professional</span>
        <span class="text-gradient"> Experience</span>
      </h2>
      <div class="w-16 sm:w-20 md:w-24 h-1 bg-gradient-to-r from-blue-500 to-purple-500 mx-auto mb-6 sm:mb-8 rounded-full"></div>
      <p class="text-base sm:text-lg md:text-xl text-gray-300 max-w-4xl mx-auto leading-relaxed px-4">
        My journey in the tech industry, contributing to 
        <span class="text-gradient font-semibold">innovative projects</span> 
        and delivering impactful solutions that drive business growth.
      </p>
    </div>
    
    <!-- Futuristic Timeline -->
    <div class="relative">
      <!-- Desktop Timeline Line -->
      <div class="hidden md:block absolute left-1/2 transform -translate-x-0.5 h-full w-1 bg-gradient-to-b from-blue-500 via-purple-500 to-green-500 opacity-30 rounded-full"></div>
      <div class="hidden md:block absolute left-1/2 transform -translate-x-0.5 h-full w-0.5 bg-gradient-to-b from-blue-400 via-purple-400 to-green-400 rounded-full glow-effect"></div>
      
      <!-- Mobile Timeline Line -->
      <div class="md:hidden absolute left-8 top-0 h-full w-1 bg-gradient-to-b from-blue-500 via-purple-500 to-green-500 opacity-30 rounded-full"></div>
      <div class="md:hidden absolute left-8 top-0 h-full w-0.5 bg-gradient-to-b from-blue-400 via-purple-400 to-green-400 rounded-full glow-effect"></div>
      
      <!-- Experience Cards -->
      <div class="space-y-12 md:space-y-24">
        {#each experiences as exp, index}
          <!-- Desktop Layout -->
          <div class="hidden md:flex relative items-center {index % 2 === 0 ? '' : 'flex-row-reverse'}">
            <!-- Timeline Node -->
            <div class="absolute left-1/2 transform -translate-x-1/2 z-20">
              <div class="w-16 h-16 rounded-full bg-gradient-to-r {exp.color} flex items-center justify-center glow-effect shadow-2xl">
                <svg class="w-8 h-8 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                  <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d={exp.icon}></path>
                </svg>
              </div>
              <div class="absolute -inset-2 rounded-full bg-gradient-to-r {exp.color} opacity-20 blur animate-pulse"></div>
            </div>
            
            <!-- Experience Card -->
            <div class="w-5/12 {index % 2 === 0 ? 'mr-auto pr-16' : 'ml-auto pl-16'}">
              <div class="glass-card p-8 card-3d hover:scale-105 transition-all duration-500 {visible ? 'animate-fadeInUp' : 'opacity-0'}" style="animation-delay: {index * 0.3}s;">
                <!-- Card content for desktop -->
                <div class="flex items-start justify-between mb-6">
                  <div class="flex-1">
                    <h3 class="text-2xl font-bold text-white mb-2">
                      {exp.title}
                    </h3>
                    <h4 class="text-xl font-semibold mb-3">
                      <span class="text-gradient">{exp.company}</span>
                    </h4>
                    <div class="flex flex-wrap gap-3 text-sm text-gray-300">
                      <span class="flex items-center gap-2">
                        <svg class="w-4 h-4 text-blue-400" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                          <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M17.657 16.657L13.414 20.9a1.998 1.998 0 01-2.827 0l-4.244-4.243a8 8 0 1111.314 0z"></path>
                          <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15 11a3 3 0 11-6 0 3 3 0 016 0z"></path>
                        </svg>
                        {exp.location}
                      </span>
                      <span class="flex items-center gap-2">
                        <svg class="w-4 h-4 text-purple-400" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                          <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M8 7V3a2 2 0 012-2h4a2 2 0 012 2v4m-6 0V9a2 2 0 002 2h4a2 2 0 002-2V7m-6 0h6a2 2 0 012 2v10a2 2 0 01-2 2H8a2 2 0 01-2-2V9a2 2 0 012-2z"></path>
                        </svg>
                        {exp.duration}
                      </span>
                    </div>
                  </div>
                  
                  <div class="px-4 py-2 bg-gradient-to-r {exp.color} bg-opacity-20 rounded-full border border-opacity-30">
                    <span class="text-white text-sm font-medium">{exp.type}</span>
                  </div>
                </div>
                
                <!-- Achievements -->
                <div class="space-y-4 mb-6">
                  {#each exp.description as point}
                    <div class="flex items-start gap-3 group">
                      <div class="w-2 h-2 rounded-full bg-gradient-to-r {exp.color} mt-2 glow-effect flex-shrink-0"></div>
                      <p class="text-gray-300 leading-relaxed group-hover:text-white transition-colors duration-300">
                        {point}
                      </p>
                    </div>
                  {/each}
                </div>
                
                <!-- Tech Stack -->
                <div class="pt-6 border-t border-white/10">
                  <h5 class="text-white font-semibold mb-4 flex items-center gap-2">
                    <svg class="w-5 h-5 text-gradient" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                      <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M10.325 4.317c.426-1.756 2.924-1.756 3.35 0a1.724 1.724 0 002.573 1.066c1.543-.94 3.31.826 2.37 2.37a1.724 1.724 0 001.065 2.572c1.756.426 1.756 2.924 0 3.35a1.724 1.724 0 00-1.066 2.573c.94 1.543-.826 3.31-2.37 2.37a1.724 1.724 0 00-2.572 1.065c-.426 1.756-2.924 1.756-3.35 0a1.724 1.724 0 00-2.573-1.066c-1.543.94-3.31-.826-2.37-2.37a1.724 1.724 0 00-1.065-2.572c-1.756-.426-1.756-2.924 0-3.35a1.724 1.724 0 001.066-2.573c-.94-1.543.826-3.31 2.37-2.37.996.608 2.296.07 2.572-1.065z"></path>
                      <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15 12a3 3 0 11-6 0 3 3 0 016 0z"></path>
                    </svg>
                    Technologies Used
                  </h5>
                  <div class="flex flex-wrap gap-2">
                    {#each exp.techStack as tech, techIndex}
                      <div class="glass-card px-3 py-1.5 text-sm hover:scale-110 transition-all duration-300" style="animation-delay: {techIndex * 0.1}s;">
                        <span class="text-gray-300 font-medium">{tech}</span>
                      </div>
                    {/each}
                  </div>
                </div>
              </div>
            </div>
          </div>
          
          <!-- Mobile Layout -->
          <div class="md:hidden relative flex items-start">
            <!-- Timeline Node -->
            <div class="absolute left-8 transform -translate-x-1/2 z-20">
              <div class="w-12 h-12 rounded-full bg-gradient-to-r {exp.color} flex items-center justify-center glow-effect shadow-2xl">
                <svg class="w-6 h-6 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                  <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d={exp.icon}></path>
                </svg>
              </div>
              <div class="absolute -inset-1 rounded-full bg-gradient-to-r {exp.color} opacity-20 blur animate-pulse"></div>
            </div>
            
            <!-- Experience Card -->
            <div class="ml-20 flex-1">
              <div class="glass-card p-6 card-3d hover:scale-105 transition-all duration-500 {visible ? 'animate-fadeInUp' : 'opacity-0'}" style="animation-delay: {index * 0.3}s;">
                <!-- Mobile Card Header -->
                <div class="mb-4">
                  <div class="flex items-center justify-between mb-3">
                    <div class="px-3 py-1 bg-gradient-to-r {exp.color} bg-opacity-20 rounded-full border border-opacity-30">
                      <span class="text-white text-xs font-medium">{exp.type}</span>
                    </div>
                  </div>
                  
                  <h3 class="text-xl font-bold text-white mb-1">
                    {exp.title}
                  </h3>
                  <h4 class="text-lg font-semibold mb-3">
                    <span class="text-gradient">{exp.company}</span>
                  </h4>
                  
                  <div class="flex flex-col gap-2 text-sm text-gray-300">
                    <span class="flex items-center gap-2">
                      <svg class="w-4 h-4 text-blue-400" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M17.657 16.657L13.414 20.9a1.998 1.998 0 01-2.827 0l-4.244-4.243a8 8 0 1111.314 0z"></path>
                        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15 11a3 3 0 11-6 0 3 3 0 016 0z"></path>
                      </svg>
                      {exp.location}
                    </span>
                    <span class="flex items-center gap-2">
                      <svg class="w-4 h-4 text-purple-400" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M8 7V3a2 2 0 012-2h4a2 2 0 012 2v4m-6 0V9a2 2 0 002 2h4a2 2 0 002-2V7m-6 0h6a2 2 0 012 2v10a2 2 0 01-2 2H8a2 2 0 01-2-2V9a2 2 0 012-2z"></path>
                      </svg>
                      {exp.duration}
                    </span>
                  </div>
                </div>
                
                <!-- Mobile Achievements -->
                <div class="space-y-3 mb-6">
                  {#each exp.description as point}
                    <div class="flex items-start gap-3 group">
                      <div class="w-1.5 h-1.5 rounded-full bg-gradient-to-r {exp.color} mt-2 glow-effect flex-shrink-0"></div>
                      <p class="text-gray-300 text-sm leading-relaxed group-hover:text-white transition-colors duration-300">
                        {point}
                      </p>
                    </div>
                  {/each}
                </div>
                
                <!-- Mobile Tech Stack -->
                <div class="pt-4 border-t border-white/10">
                  <h5 class="text-white font-semibold mb-3 text-sm flex items-center gap-2">
                    <svg class="w-4 h-4 text-gradient" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                      <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M10.325 4.317c.426-1.756 2.924-1.756 3.35 0a1.724 1.724 0 002.573 1.066c1.543-.94 3.31.826 2.37 2.37a1.724 1.724 0 001.065 2.572c1.756.426 1.756 2.924 0 3.35a1.724 1.724 0 00-1.066 2.573c.94 1.543-.826 3.31-2.37 2.37a1.724 1.724 0 00-2.572 1.065c-.426 1.756-2.924 1.756-3.35 0a1.724 1.724 0 00-2.573-1.066c-1.543.94-3.31-.826-2.37-2.37a1.724 1.724 0 00-1.065-2.572c-1.756-.426-1.756-2.924 0-3.35a1.724 1.724 0 001.066-2.573c-.94-1.543.826-3.31 2.37-2.37.996.608 2.296.07 2.572-1.065z"></path>
                      <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15 12a3 3 0 11-6 0 3 3 0 016 0z"></path>
                    </svg>
                    Tech Stack
                  </h5>
                  <div class="flex flex-wrap gap-2">
                    {#each exp.techStack as tech}
                      <div class="glass-card px-2 py-1 text-xs hover:scale-110 transition-all duration-300">
                        <span class="text-gray-300 font-medium">{tech}</span>
                      </div>
                    {/each}
                  </div>
                </div>
              </div>
            </div>
          </div>
        {/each}
      </div>
      
      <!-- Timeline End -->
      <div class="absolute bottom-0 left-1/2 md:left-1/2 md:transform md:-translate-x-1/2 left-8 transform -translate-x-1/2">
        <div class="w-4 h-4 rounded-full bg-gradient-to-r from-blue-400 to-purple-400 glow-effect"></div>
      </div>
    </div>
  </div>
</section>

<style>
  @keyframes fadeInUp {
    from { opacity: 0; transform: translateY(40px); }
    to { opacity: 1; transform: translateY(0); }
  }
  
  .animate-fadeInUp {
    animation: fadeInUp 0.8s ease-out;
  }
</style>