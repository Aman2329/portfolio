<script>
  import { onMount } from 'svelte';
  
  let skillsSection;
  let visible = false;
  let animatedSkills = {};
  
  const skillCategories = [
    {
      title: "Programming Languages",
      icon: "M8 9l3 3-3 3m5 0h3M5 20h14a2 2 0 002-2V6a2 2 0 00-2-2H5a2 2 0 00-2 2v12a2 2 0 002 2z",
      color: "from-blue-500 to-cyan-500",
      skills: [
        { name: "Java", level: 90, icon: "☕" },
        { name: "JavaScript", level: 85, icon: "🟨" },
        { name: "C/C#", level: 80, icon: "⚡" },
        { name: "Python", level: 70, icon: "🐍" }
      ]
    },
    {
      title: "Frameworks & Libraries", 
      icon: "M19 11H5m14 0a2 2 0 012 2v6a2 2 0 01-2 2H5a2 2 0 01-2-2v-6a2 2 0 012-2m14 0V9a2 2 0 00-2-2M5 11V9a2 2 0 012-2m0 0V5a2 2 0 012-2h6a2 2 0 012 2v2M7 7h10",
      color: "from-purple-500 to-pink-500",
      skills: [
        { name: "SvelteKit", level: 90, icon: "🔥" },
        { name: "HTML5/CSS3", level: 95, icon: "🎨" },
        { name: "Bootstrap", level: 85, icon: "🅱️" },
        { name: "SpringBoot", level: 75, icon: "🍃" }
      ]
    },
    {
      title: "Databases & Tools",
      icon: "M4 7v10c0 2.21 3.39 4 7.5 4s7.5-1.79 7.5-4V7c0 2.21-3.39 4-7.5 4S4 9.21 4 7zM4 7c0-2.21 3.39-4 7.5-4s7.5 1.79 7.5 4",
      color: "from-green-500 to-emerald-500",
      skills: [
        { name: "PostgreSQL", level: 80, icon: "🐘" },
        { name: "EdgeDB", level: 75, icon: "📊" },
        { name: "Prisma", level: 85, icon: "⚙️" },
        { name: "Git/GitHub", level: 90, icon: "🔗" }
      ]
    },
    {
      title: "UI/UX & Other Tools",
      icon: "M7 21a4 4 0 01-4-4V5a2 2 0 012-2h4a2 2 0 012 2v12a4 4 0 01-4 4zM7 3H5v12a2 2 0 002 2 2 2 0 002-2V3zM15 3h-2v12a4 4 0 004 4 4 4 0 004-4V5a2 2 0 00-2-2h-4z",
      color: "from-orange-500 to-red-500",
      skills: [
        { name: "Figma", level: 85, icon: "🎯" },
        { name: "Android Studio", level: 80, icon: "📱" },
        { name: "Visual Studio", level: 85, icon: "💻" },
        { name: "Jira", level: 70, icon: "📋" }
      ]
    }
  ];
  
  onMount(() => {
    const observer = new IntersectionObserver((entries) => {
      entries.forEach((entry) => {
        if (entry.isIntersecting) {
          visible = true;
          // Animate skill bars with stagger
          setTimeout(() => {
            skillCategories.forEach((category, categoryIndex) => {
              category.skills.forEach((skill, skillIndex) => {
                setTimeout(() => {
                  animatedSkills[`${categoryIndex}-${skillIndex}`] = skill.level;
                }, (categoryIndex * 200) + (skillIndex * 100));
              });
            });
          }, 500);
        }
      });
    }, { threshold: 0.2 });
    
    if (skillsSection) observer.observe(skillsSection);
    
    return () => observer.disconnect();
  });
</script>

<section id="skills" bind:this={skillsSection} class="relative section-padding overflow-hidden">
  <!-- Background Effects -->
  <div class="absolute inset-0 opacity-5">
    <div class="absolute inset-0" style="background-image: linear-gradient(45deg, rgba(59, 130, 246, 0.3) 25%, transparent 25%), linear-gradient(-45deg, rgba(139, 92, 246, 0.3) 25%, transparent 25%); background-size: 60px 60px;"></div>
  </div>
  
  <!-- Floating Code Symbols -->
  <div class="absolute top-20 left-20 text-4xl text-blue-500/20 floating">{'<>'}</div>
  <div class="absolute top-40 right-32 text-3xl text-purple-500/20 floating" style="animation-delay: 1s;">{'{}'}</div>
  <div class="absolute bottom-32 left-16 text-5xl text-pink-500/20 floating" style="animation-delay: 2s;">[]</div>
  <div class="absolute bottom-20 right-20 text-3xl text-green-500/20 floating" style="animation-delay: 3s;">()</div>
  
  <div class="relative max-w-7xl mx-auto">
    <!-- Section Header -->
    <div class="text-center mb-12 sm:mb-16 md:mb-20 {visible ? 'animate-fadeInUp' : 'opacity-0'}">
      <h2 class="text-3xl sm:text-4xl md:text-5xl lg:text-7xl font-black mb-6">
        <span class="text-white">Technical</span>
        <span class="text-gradient"> Skills</span>
      </h2>
      <div class="w-16 sm:w-20 md:w-24 h-1 bg-gradient-to-r from-blue-500 to-purple-500 mx-auto mb-6 sm:mb-8 rounded-full"></div>
      <p class="text-base sm:text-lg md:text-xl text-gray-300 max-w-4xl mx-auto leading-relaxed px-4">
        A comprehensive showcase of my technical expertise and proficiency levels across 
        <span class="text-gradient font-semibold">cutting-edge technologies</span> and development tools.
      </p>
    </div>
    
    <!-- Skills Grid -->
    <div class="grid lg:grid-cols-2 gap-10 mb-16">
      {#each skillCategories as category, categoryIndex}
        <div class="glass-card p-8 card-3d hover:scale-105 transition-all duration-500 {visible ? 'animate-fadeInUp' : 'opacity-0'}" style="animation-delay: {categoryIndex * 0.1}s;">
          <!-- Category Header -->
          <div class="flex items-center gap-4 mb-8">
            <div class="w-12 h-12 rounded-xl bg-gradient-to-r {category.color} flex items-center justify-center glow-effect">
              <svg class="w-7 h-7 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d={category.icon}></path>
              </svg>
            </div>
            <h3 class="text-2xl font-bold text-white">
              {category.title}
            </h3>
          </div>
          
          <!-- Skills List -->
          <div class="space-y-6">
            {#each category.skills as skill, skillIndex}
              <div class="group">
                <div class="flex justify-between items-center mb-3">
                  <div class="flex items-center gap-3">
                    <span class="text-2xl">{skill.icon}</span>
                    <span class="text-gray-300 font-semibold">{skill.name}</span>
                  </div>
                  <div class="flex items-center gap-2">
                    <div class="w-8 h-8 rounded-lg bg-gradient-to-r {category.color} flex items-center justify-center text-white text-sm font-bold glow-effect">
                      {skill.level}
                    </div>
                    <span class="text-gray-400 text-sm">%</span>
                  </div>
                </div>
                
                <!-- 3D Progress Bar -->
                <div class="relative">
                  <div class="w-full h-3 bg-gray-800 rounded-full overflow-hidden shadow-inner">
                    <div class="h-full bg-gradient-to-r {category.color} rounded-full transition-all duration-2000 ease-out relative overflow-hidden"
                         style="width: {animatedSkills[`${categoryIndex}-${skillIndex}`] || 0}%;">
                      <!-- Shine Effect -->
                      <div class="absolute inset-0 bg-gradient-to-r from-transparent via-white/20 to-transparent transform -skew-x-12 animate-shimmer"></div>
                    </div>
                  </div>
                  <!-- Glow Effect -->
                  <div class="absolute inset-0 rounded-full bg-gradient-to-r {category.color} opacity-30 blur-sm scale-105"></div>
                </div>
              </div>
            {/each}
          </div>
        </div>
      {/each}
    </div>
    
    <!-- Core Competencies -->
    <div class="text-center {visible ? 'animate-fadeInUp' : 'opacity-0'}" style="animation-delay: 0.6s;">
      <h3 class="text-3xl font-bold text-white mb-4">
        Core <span class="text-gradient">Competencies</span>
      </h3>
      <p class="text-gray-300 mb-8">Technologies and methodologies that define my professional expertise</p>
      
      <div class="flex flex-wrap justify-center gap-4 max-w-5xl mx-auto">
        {#each ['Full-Stack Development', 'Mobile App Development', 'Database Design', 'API Development', 'UI/UX Design', 'Version Control', 'Agile Methodologies', 'Problem Solving'] as competency, index}
          <div class="glass-card px-6 py-3 hover:scale-110 transition-all duration-300 card-3d group" style="animation-delay: {index * 0.1}s;">
            <span class="text-gray-300 font-medium group-hover:text-gradient transition-all duration-300">
              {competency}
            </span>
          </div>
        {/each}
      </div>
    </div>
  </div>
</section>

<style>
  @keyframes shimmer {
    0% { transform: translateX(-100%) skewX(-12deg); }
    100% { transform: translateX(300%) skewX(-12deg); }
  }
  
  .animate-shimmer {
    animation: shimmer 2s infinite;
  }
  
  @keyframes fadeInUp {
    from { opacity: 0; transform: translateY(40px); }
    to { opacity: 1; transform: translateY(0); }
  }
  
  .animate-fadeInUp {
    animation: fadeInUp 0.8s ease-out;
  }
</style>