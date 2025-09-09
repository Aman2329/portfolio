<script>
  import Hero from '$lib/components/Hero.svelte';
  import About from '$lib/components/About.svelte';
  import Skills from '$lib/components/Skills.svelte';
  import Experience from '$lib/components/Experience.svelte';
  import Projects from '$lib/components/Projects.svelte';
  import Contact from '$lib/components/Contact.svelte';
  import Navigation from '$lib/components/Navigation.svelte';
</script>

<svelte:head>
  <title>Aman Kumar - Developer Portfolio</title>
  <meta name="description" content="Professional portfolio of Aman Kumar, a skilled developer specializing in SvelteKit, Flutter, and full-stack development." />
</svelte:head>

<Navigation />
<Hero />
<About />
<Skills />
<Experience />
<Projects />
<Contact />