<script>
  import { onMount } from 'svelte';
  
  let aboutSection;
  let visible = false;
  
  onMount(() => {
    const observer = new IntersectionObserver((entries) => {
      entries.forEach((entry) => {
        if (entry.isIntersecting) {
          visible = true;
        }
      });
    }, { threshold: 0.2 });
    
    if (aboutSection) observer.observe(aboutSection);
    
    return () => observer.disconnect();
  });
</script>

<section id="about" bind:this={aboutSection} class="relative section-padding overflow-hidden">
  <!-- Background Pattern -->
  <div class="absolute inset-0 opacity-5">
    <div class="absolute inset-0" style="background-image: radial-gradient(circle at 1px 1px, rgba(59, 130, 246, 0.5) 1px, transparent 0); background-size: 40px 40px;"></div>
  </div>
  
  <!-- Floating Elements -->
  <div class="absolute top-20 left-10 w-20 h-20 bg-blue-500/10 rounded-full blur-xl floating"></div>
  <div class="absolute top-40 right-20 w-32 h-32 bg-purple-500/10 rounded-full blur-xl floating" style="animation-delay: 2s;"></div>
  <div class="absolute bottom-20 left-1/3 w-16 h-16 bg-pink-500/10 rounded-full blur-xl floating" style="animation-delay: 4s;"></div>
  
  <div class="relative max-w-7xl mx-auto">
    <!-- Section Header -->
    <div class="text-center mb-12 sm:mb-16 md:mb-20 {visible ? 'animate-fadeInUp' : 'opacity-0'}">
      <h2 class="text-3xl sm:text-4xl md:text-5xl lg:text-7xl font-black mb-6">
        <span class="text-white">About</span>
        <span class="text-gradient"> Me</span>
      </h2>
      <div class="w-16 sm:w-20 md:w-24 h-1 bg-gradient-to-r from-blue-500 to-purple-500 mx-auto mb-6 sm:mb-8 rounded-full"></div>
      <p class="text-base sm:text-lg md:text-xl text-gray-300 max-w-3xl mx-auto leading-relaxed px-4">
        A passionate developer with a strong foundation in computer science, dedicated to creating 
        <span class="text-gradient font-semibold">innovative digital solutions</span> that push the boundaries of technology.
      </p>
    </div>
    
    <div class="grid lg:grid-cols-2 gap-16 items-start">
      <!-- Education Section -->
      <div class="space-y-8 {visible ? 'animate-slideInFromLeft' : 'opacity-0'}" style="animation-delay: 0.2s;">
        <div class="glass-card p-8 card-3d">
          <h3 class="text-3xl font-bold text-white mb-8 flex items-center gap-3">
            <div class="w-10 h-10 rounded-xl bg-gradient-to-r from-blue-500 to-purple-600 flex items-center justify-center glow-effect">
              <svg class="w-6 h-6 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 6.253v13m0-13C10.832 5.477 9.246 5 7.5 5S4.168 5.477 3 6.253v13C4.168 18.477 5.754 18 7.5 18s3.332.477 4.5 1.253m0-13C13.168 5.477 14.754 5 16.5 5c1.746 0 3.332.477 4.5 1.253v13C19.832 18.477 18.246 18 16.5 18c-1.746 0-3.332.477-4.5 1.253"></path>
              </svg>
            </div>
            Education Journey
          </h3>
          
          <div class="space-y-6">
            <!-- B.Tech -->
            <div class="relative">
              <div class="glass-card p-6 hover:scale-105 transition-all duration-300">
                <div class="flex items-start gap-4">
                  <div class="w-3 h-3 rounded-full bg-gradient-to-r from-blue-400 to-blue-600 mt-2 glow-effect"></div>
                  <div class="flex-1">
                    <h4 class="text-xl font-bold text-white mb-2">
                      B.Tech. Computer Science Engineering
                    </h4>
                    <div class="flex items-center gap-4 mb-3">
                      <span class="px-3 py-1 bg-blue-500/20 text-blue-300 rounded-full text-sm font-medium border border-blue-500/30">
                        8.91 CGPA
                      </span>
                      <span class="text-gray-400 text-sm">2021 – 2025</span>
                    </div>
                    <p class="text-gray-300">Sambhram Institute of Technology (VTU)</p>
                  </div>
                </div>
              </div>
              
              <!-- Connecting Line -->
              <div class="absolute left-6 top-16 w-0.5 h-8 bg-gradient-to-b from-blue-500 to-green-500 opacity-50"></div>
            </div>
            
            <!-- Higher Secondary -->
            <div class="relative">
              <div class="glass-card p-6 hover:scale-105 transition-all duration-300">
                <div class="flex items-start gap-4">
                  <div class="w-3 h-3 rounded-full bg-gradient-to-r from-green-400 to-green-600 mt-2 glow-effect"></div>
                  <div class="flex-1">
                    <h4 class="text-lg font-semibold text-white mb-2">
                      Higher Secondary Education
                    </h4>
                    <div class="flex items-center gap-4 mb-3">
                      <span class="px-3 py-1 bg-green-500/20 text-green-300 rounded-full text-sm font-medium border border-green-500/30">
                        79.2%
                      </span>
                      <span class="text-gray-400 text-sm">2020</span>
                    </div>
                    <p class="text-gray-300">Delhi Public School (CBSE)</p>
                  </div>
                </div>
              </div>
              
              <div class="absolute left-6 top-16 w-0.5 h-8 bg-gradient-to-b from-green-500 to-purple-500 opacity-50"></div>
            </div>
            
            <!-- Secondary -->
            <div class="glass-card p-6 hover:scale-105 transition-all duration-300">
              <div class="flex items-start gap-4">
                <div class="w-3 h-3 rounded-full bg-gradient-to-r from-purple-400 to-purple-600 mt-2 glow-effect"></div>
                <div class="flex-1">
                  <h4 class="text-lg font-semibold text-white mb-2">
                    Secondary Education
                  </h4>
                  <div class="flex items-center gap-4 mb-3">
                    <span class="px-3 py-1 bg-purple-500/20 text-purple-300 rounded-full text-sm font-medium border border-purple-500/30">
                      87.2%
                    </span>
                    <span class="text-gray-400 text-sm">2018</span>
                  </div>
                  <p class="text-gray-300">Chapra Central School (CBSE)</p>
                </div>
              </div>
            </div>
          </div>
        </div>
      </div>
      
      <!-- Achievements Section -->
      <div class="space-y-8 {visible ? 'animate-slideInFromRight' : 'opacity-0'}" style="animation-delay: 0.4s;">
        <div class="glass-card p-8 card-3d">
          <h3 class="text-3xl font-bold text-white mb-8 flex items-center gap-3">
            <div class="w-10 h-10 rounded-xl bg-gradient-to-r from-yellow-500 to-orange-600 flex items-center justify-center glow-effect">
              <svg class="w-6 h-6 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 12l2 2 4-4M7.835 4.697a3.42 3.42 0 001.946-.806 3.42 3.42 0 014.438 0 3.42 3.42 0 001.946.806 3.42 3.42 0 013.138 3.138 3.42 3.42 0 00.806 1.946 3.42 3.42 0 010 4.438 3.42 3.42 0 00-.806 1.946 3.42 3.42 0 01-3.138 3.138 3.42 3.42 0 00-1.946.806 3.42 3.42 0 01-4.438 0 3.42 3.42 0 00-1.946-.806 3.42 3.42 0 01-3.138-3.138 3.42 3.42 0 00-.806-1.946 3.42 3.42 0 010-4.438 3.42 3.42 0 00.806-1.946 3.42 3.42 0 013.138-3.138z"></path>
              </svg>
            </div>
            Achievements & Recognition
          </h3>
          
          <div class="space-y-6">
            <!-- Hackathon Achievement -->
            <div class="glass-card p-6 card-3d hover:scale-105 transition-all duration-300 border-l-4 border-yellow-500">
              <div class="flex items-start gap-4">
                <div class="text-3xl">🏆</div>
                <div>
                  <h4 class="text-lg font-bold text-white mb-2">
                    Top-10 Finalist - KODIKON 4.0
                  </h4>
                  <p class="text-gray-300 text-sm mb-3">
                    Competed against 342 teams in a national-level hackathon, showcasing innovative problem-solving skills.
                  </p>
                  <span class="px-3 py-1 bg-yellow-500/20 text-yellow-300 rounded-full text-xs font-medium">
                    National Recognition
                  </span>
                </div>
              </div>
            </div>
            
            <!-- Research Paper -->
            <div class="glass-card p-6 card-3d hover:scale-105 transition-all duration-300 border-l-4 border-blue-500">
              <div class="flex items-start gap-4">
                <div class="text-3xl">📚</div>
                <div>
                  <h4 class="text-lg font-bold text-white mb-2">
                    Published Research Paper
                  </h4>
                  <p class="text-gray-300 text-sm mb-3">
                    "AI Interview Simulator and Course Generator" published in IRJMETS with Impact Factor 8.187.
                  </p>
                  <span class="px-3 py-1 bg-blue-500/20 text-blue-300 rounded-full text-xs font-medium">
                    International Publication
                  </span>
                </div>
              </div>
            </div>
            
            <!-- Academic Excellence -->
            <div class="glass-card p-6 card-3d hover:scale-105 transition-all duration-300 border-l-4 border-green-500">
              <div class="flex items-start gap-4">
                <div class="text-3xl">🎯</div>
                <div>
                  <h4 class="text-lg font-bold text-white mb-2">
                    O Grade Excellence (91-100%)
                  </h4>
                  <p class="text-gray-300 text-sm mb-3">
                    Outstanding performance in core subjects: C, OOPS Java, R Programming, Python, C#, DBMS Lab, and Mathematics.
                  </p>
                  <span class="px-3 py-1 bg-green-500/20 text-green-300 rounded-full text-xs font-medium">
                    Academic Excellence
                  </span>
                </div>
              </div>
            </div>
          </div>
        </div>
        
        <!-- Soft Skills -->
        <div class="glass-card p-8 card-3d">
          <h4 class="text-2xl font-bold text-white mb-6 flex items-center gap-3">
            <div class="w-8 h-8 rounded-lg bg-gradient-to-r from-pink-500 to-purple-600 flex items-center justify-center">
              <svg class="w-5 h-5 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M17 20h5v-2a3 3 0 00-5.356-1.857M17 20H7m10 0v-2c0-.656-.126-1.283-.356-1.857M7 20H2v-2a3 3 0 015.356-1.857M7 20v-2c0-.656.126-1.283.356-1.857m0 0a5.002 5.002 0 019.288 0M15 7a3 3 0 11-6 0 3 3 0 016 0zm6 3a2 2 0 11-4 0 2 2 0 014 0zM7 10a2 2 0 11-4 0 2 2 0 014 0z"></path>
              </svg>
            </div>
            Core Strengths
          </h4>
          <div class="grid grid-cols-2 gap-3">
            {#each ['Team Collaboration', 'Flexible Adaptation', 'Strategic Decision Making', 'Constructive Feedback'] as skill}
              <div class="glass-card p-3 text-center hover:scale-105 transition-all duration-300">
                <span class="text-gray-300 text-sm font-medium">{skill}</span>
              </div>
            {/each}
          </div>
        </div>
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
  
  .animate-slideInFromLeft {
    animation: slideInFromLeft 0.8s ease-out;
  }
  
  .animate-slideInFromRight {
    animation: slideInFromRight 0.8s ease-out;
  }
</style>