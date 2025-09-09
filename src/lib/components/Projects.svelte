<script>
  const projects = [
    {
      title: "Blog App",
      description: "A comprehensive blog application designed and implemented using EdgeDB and SvelteKit, featuring admin capabilities for content management and user engagement through comments.",
      features: [
        "Admin user management system",
        "Content posting and management",
        "User comments and interaction",
        "Community-focused design"
      ],
      techStack: ["SvelteKit", "EdgeDB", "JavaScript", "CSS"],
      category: "Full-Stack",
      image: "/api/placeholder/600/400",
      githubUrl: "#",
      liveUrl: "#"
    },
    {
      title: "Flap Fury",
      description: "An engaging 2D game where players control a bird navigating through obstacles, featuring advanced physics and collision detection systems.",
      features: [
        "Advanced physics engine",
        "Collision detection system",
        "Smooth gameplay experience", 
        "25% improvement in user retention"
      ],
      techStack: ["Game Development", "Physics Engine", "JavaScript"],
      category: "Game Development",
      image: "/api/placeholder/600/400",
      githubUrl: "#",
      liveUrl: "#"
    },
    {
      title: "Wallpaper App", 
      description: "A user-friendly application leveraging the Unsplash API to provide high-quality wallpaper search and download functionality.",
      features: [
        "Unsplash API integration",
        "High-quality wallpaper search",
        "Download functionality",
        "20% improvement in navigation efficiency"
      ],
      techStack: ["API Integration", "JavaScript", "CSS", "Unsplash API"],
      category: "Mobile App",
      image: "/api/placeholder/600/400",
      githubUrl: "#",
      liveUrl: "#"
    },
    {
      title: "NOTES App",
      description: "A comprehensive CRUD application integrated with Firebase, enabling efficient note management with admin functionalities.",
      features: [
        "Firebase integration", 
        "CRUD operations",
        "Admin management panel",
        "35% reduction in administrative workload"
      ],
      techStack: ["Firebase", "JavaScript", "CRUD", "Admin Panel"],
      category: "Web App",
      image: "/api/placeholder/600/400",
      githubUrl: "#",
      liveUrl: "#"
    },
    {
      title: "CodeHub App",
      description: "An educational application providing a collection of C programming code snippets with copy, share, and execution capabilities.",
      features: [
        "C programming code snippets",
        "Copy and share functionality",
        "Code execution with output display",
        "Enhanced learning experience"
      ],
      techStack: ["C Programming", "Code Editor", "Educational Tool"],
      category: "Educational",
      image: "/api/placeholder/600/400",
      githubUrl: "#",
      liveUrl: "#"
    }
  ];
  
  let selectedCategory = "All";
  const categories = ["All", "Full-Stack", "Game Development", "Mobile App", "Web App", "Educational"];
  
  $: filteredProjects = selectedCategory === "All" 
    ? projects 
    : projects.filter(project => project.category === selectedCategory);
</script>

<section id="projects" class="section-padding bg-gray-50 dark:bg-gray-900">
  <div class="max-w-6xl mx-auto">
    <div class="text-center mb-16">
      <h2 class="text-4xl md:text-5xl font-bold text-gray-900 dark:text-white mb-6">
        Featured Projects
      </h2>
      <p class="text-lg text-gray-600 dark:text-gray-300 max-w-3xl mx-auto mb-8">
        A showcase of my recent work, demonstrating skills in full-stack development, mobile applications, and innovative solutions.
      </p>
      
      <!-- Category Filter -->
      <div class="flex flex-wrap justify-center gap-4 mb-12">
        {#each categories as category}
          <button 
            class="px-4 py-2 rounded-full transition-all {selectedCategory === category 
              ? 'bg-blue-600 text-white shadow-lg' 
              : 'bg-white dark:bg-gray-800 text-gray-600 dark:text-gray-300 hover:bg-blue-50 dark:hover:bg-gray-700'}"
            on:click={() => selectedCategory = category}
          >
            {category}
          </button>
        {/each}
      </div>
    </div>
    
    <!-- Projects Grid -->
    <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-8">
      {#each filteredProjects as project}
        <div class="bg-white dark:bg-gray-800 rounded-xl shadow-sm overflow-hidden hover:shadow-xl transition-all duration-300 group">
          <!-- Project Image -->
          <div class="relative h-48 bg-gradient-to-br from-blue-400 to-purple-600 overflow-hidden">
            <div class="absolute inset-0 bg-black/20 flex items-center justify-center">
              <h3 class="text-white text-xl font-bold">{project.title}</h3>
            </div>
            
            <!-- Hover Overlay -->
            <div class="absolute inset-0 bg-black/60 opacity-0 group-hover:opacity-100 transition-opacity duration-300 flex items-center justify-center gap-4">
              <a 
                href={project.githubUrl}
                class="p-2 bg-white/20 hover:bg-white/30 rounded-full text-white transition-colors"
                aria-label="View on GitHub"
              >
                <svg class="w-5 h-5" fill="currentColor" viewBox="0 0 20 20">
                  <path fill-rule="evenodd" d="M10 0C4.477 0 0 4.484 0 10.017c0 4.425 2.865 8.18 6.839 9.504.5.092.682-.217.682-.483 0-.237-.008-.868-.013-1.703-2.782.605-3.369-1.343-3.369-1.343-.454-1.158-1.11-1.466-1.11-1.466-.908-.62.069-.608.069-.608 1.003.07 1.531 1.032 1.531 1.032.892 1.53 2.341 1.088 2.91.832.092-.647.35-1.088.636-1.338-2.22-.253-4.555-1.113-4.555-4.951 0-1.093.39-1.988 1.029-2.688-.103-.253-.446-1.272.098-2.65 0 0 .84-.27 2.75 1.026A9.564 9.564 0 0110 4.844c.85.004 1.705.115 2.504.337 1.909-1.296 2.747-1.027 2.747-1.027.546 1.379.203 2.398.1 2.651.64.7 1.028 1.595 1.028 2.688 0 3.848-2.339 4.695-4.566 4.942.359.31.678.921.678 1.856 0 1.338-.012 2.419-.012 2.747 0 .268.18.58.688.482A10.019 10.019 0 0020 10.017C20 4.484 15.522 0 10 0z" clip-rule="evenodd"></path>
                </svg>
              </a>
              
              <a 
                href={project.liveUrl}
                class="p-2 bg-white/20 hover:bg-white/30 rounded-full text-white transition-colors"
                aria-label="View Live Demo"
              >
                <svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                  <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M10 6H6a2 2 0 00-2 2v10a2 2 0 002 2h10a2 2 0 002-2v-4M14 4h6m0 0v6m0-6L10 14"></path>
                </svg>
              </a>
            </div>
          </div>
          
          <!-- Project Content -->
          <div class="p-6">
            <div class="flex items-center justify-between mb-3">
              <span class="px-2 py-1 bg-blue-100 dark:bg-blue-900/30 text-blue-800 dark:text-blue-300 text-xs font-medium rounded">
                {project.category}
              </span>
            </div>
            
            <h3 class="text-xl font-bold text-gray-900 dark:text-white mb-3">
              {project.title}
            </h3>
            
            <p class="text-gray-600 dark:text-gray-300 text-sm mb-4 line-clamp-3">
              {project.description}
            </p>
            
            <!-- Features -->
            <div class="mb-4">
              <h4 class="text-sm font-semibold text-gray-900 dark:text-white mb-2">Key Features:</h4>
              <ul class="text-xs text-gray-600 dark:text-gray-300 space-y-1">
                {#each project.features.slice(0, 3) as feature}
                  <li class="flex items-start gap-1">
                    <span class="w-1 h-1 bg-blue-500 rounded-full mt-1.5 flex-shrink-0"></span>
                    {feature}
                  </li>
                {/each}
              </ul>
            </div>
            
            <!-- Tech Stack -->
            <div class="flex flex-wrap gap-1 mt-4">
              {#each project.techStack as tech}
                <span class="px-2 py-1 bg-gray-100 dark:bg-gray-700 text-gray-600 dark:text-gray-300 text-xs rounded">
                  {tech}
                </span>
              {/each}
            </div>
          </div>
        </div>
      {/each}
    </div>
    
    <!-- View More Projects -->
    <div class="text-center mt-12">
      <a 
        href="#contact" 
        class="inline-flex items-center gap-2 px-6 py-3 bg-gradient-to-r from-blue-600 to-purple-600 text-white rounded-lg font-medium hover:from-blue-700 hover:to-purple-700 transition-all"
      >
        Want to see more projects?
        <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24">
          <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M17 8l4 4m0 0l-4 4m4-4H3"></path>
        </svg>
      </a>
    </div>
  </div>
</section>