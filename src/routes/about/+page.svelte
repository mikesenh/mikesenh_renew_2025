<script lang="ts">

	import Accordion7 from '../../components/Accordion7.svelte';
	import Typewriter from 'svelte-typewriter';
	import Marginwrapper2 from '../../components/Marginwrapper2.svelte';


	import { onMount } from 'svelte';
	import { asset } from '$app/paths';

  let sound: HTMLAudioElement;

  onMount(() => {
    // Runs only in the browser, not during SSR
    sound = new Audio('/sounds/click.mp3');
  });

  function playClickSound() {
    sound?.play();
  }

</script>

<Marginwrapper2>
	<div class="flex flex-col lg:flex-row items-start gap-8 my-12">
		<img
			src="about/me_mike_2025_1x.webp"
			alt="About Me Icon"
			class="shadow-xl w-full max-w-xs object-contain border-neutral-950 border-8 rounded-full mx-auto lg:mx-0"
		/>

		<div class="flex-1">
			<div class="text-center sm:text-center lg:text-left mb-6">
				<div>
					<h1 class="text-2xl lg:text-4xl font-bold mb-1">
						<Typewriter mode="loopOnce" cursor={false} element="span">
							<span>Hi I'm Michael Hoang Tran</span>
							<span>But, You Can Call Me Mike!</span>
							<span>Here is a Little Bit About Me:</span>
							<span>About Michael Tran:</span>
						</Typewriter>
						&nbsp;
					</h1>

					<p class="text-lg lg:text-2xl font-medium">
						<span>Illustrator, Graphic Designer & Web Developer</span>
					</p>
				</div>
			</div>
			<p class="text-base lg:text-lg mt-3 text-left">
				I am a creative at heart, with a passion for design and development in everything, I love to
				learn and grow. I want to create things that matter and be a part of something bigger than
				myself. I specialize in creating full-stack meta-framework website, with added background
				knowleged in UX psychology to create a underlying strategy for a unique and impactful
				website, because I like pure code, and sound logic.
			</p>
			<p class="text-base lg:text-lg mt-3 text-left">
				If you are reading this as a employer of sorts: I'm currently looking for work! and I would
				love to work for you! It does not have to related to web development or graphic design, I am
				open to any job that will help me grow and learn and be a part of something bigger.
			</p>
			<Typewriter mode="loopOnce" cursor={false} element="span"></Typewriter>
			<Typewriter delay={15000} mode="loopOnce" cursor={false} element="span"></Typewriter>

			<div class="flex justify-center lg:justify-start gap-6 mt-6">
				<a
					onclick={playClickSound}
					href={asset('about/Michael Tran Resume.pdf')}
					class="flex flex-row items-center hover:scale-110 transition-transform cursor-pointer"
					target="_blank"
  					rel="noopener noreferrer"
				>
					<img
						src="about/paperclip-solid-full.svg"
						alt="About Me Icon"
						class="w-8 lg:w-10 h-8 lg:h-10 mr-1 object-contain"
						style="view-transition-name: aboutme-icon;"
					/>
					<span class="text-base lg:text-lg font-medium">Resume</span>
				</a>
			</div>
		</div>
	</div>

	<div class="flex flex-col lg:flex-row md:flex-col my-27">
		<div class="basis-1/3 mr-5">
			<h3 class="text-3xl font-bold mb-2">Core Quotes:</h3>
			<p class="text-xl mb-5">What I value, what I seek, what I believe, and what I'll do.</p>
		</div>

		<div class="grid grid-cols-1 md:grid-cols-2 xl:grid-cols-2 2xl:grid-cols-4 gap-5">
			<div class="border-neutral-300 select-none bg-white rounded-2xl px-5 shadow-xl border-2 p-5">
				<div class="flex">
					<img class="h-12" src="/about/value_1.webp" alt="" />
					<span class="self-center mr-3 font-semibold ml-3 text-2xl">aimHigh</span>
				</div>
				<p class="py-3 text-lg">
					"Keep your eyes on the stars, but remember to keep your feet on the ground."
				</p>
			</div>

			<div class="border-neutral-300 select-none bg-white rounded-2xl px-5 shadow-xl border-2 p-5">
				<div class="flex">
					<img class="h-12" src="/about/value_2.webp" alt="" />
					<span class="self-center mr-3 font-semibold ml-3 text-2xl">goodDesign</span>
				</div>
				<p class="py-3 text-lg">
					"Design is not just what it looks like and feels like. Design is how it works."
				</p>
			</div>

			<div class="border-neutral-300 select-none bg-white rounded-2xl px-5 shadow-xl border-2 p-5">
				<div class="flex">
					<img class="h-12" src="/about/value_3.webp" alt="" />
					<span class="self-center mr-3 font-semibold ml-3 text-2xl">selfHelp</span>
				</div>
				<p class="py-3 text-lg">
					“Do the best you can until you know better. Then when you know better, do better.”
				</p>
			</div>

			<div class="border-neutral-300 select-none bg-white rounded-2xl px-5 shadow-xl border-2 p-5">
				<div class="flex">
					<img class="h-12" src="/about/value_4.webp" alt="" />
					<span class="self-center mr-3 font-semibold ml-3 text-2xl ">problemSolved</span>
				</div>
				<p class="py-3 text-lg">
					"Happiness comes from solving problems. The keyword here is solving."
				</p>
			</div>
		</div>
	</div>

	<div class="grid grid-cols-1 md:grid-cols-1 lg:grid-cols-2 items-start gap-6 p-6">
  <!-- Image -->
  <div>
    <img src="/about/education_art.webp" alt="Example" class="w-full" />
  </div>

  <!-- Text -->
  <div>
    <h3 class="text-3xl font-bold mb-1">Educational Background</h3>
    <p class="text-xl mb-4">Degrees / Certifications</p>

    <h4 class="text-2xl font-semibold">
      Bachelor of Science in Web Development and UX Design
    </h4>
    <p class="text-lg">Weber State University, Ogden, Utah</p>
    <p class="text-lg font-medium">
      Certificates of Proficiency: Fullstack Web Development, User Experience Design
    </p>
    <br />

    <h4 class="text-2xl font-semibold">
      Associate of Science in Computer Science and Information Technology
    </h4>
    <p class="text-lg">Salt Lake Community College, Salt Lake City, Utah</p>
    <p class="text-lg">
      Certificate of Proficiency: Programming Essentials, Computer Science Fundamentals
    </p>
  </div>
</div>

	<div class="flex flex-col md:flex-row mt-20 gap-6">
		<!-- Left Column -->
		<div class="lg:w-1/2 md:w-full">
			<h2 class="text-3xl font-bold mb-4">Soft Skill</h2>
			<p class="text-lg mb-4">
				communication, teamwork, <span style="color: #019fdf; font-weight: bold;"
					>problem-solving</span
				>, adaptability, empathy, time management, creativity, leadership,
				<span style="color: #f9b723; font-weight: bold;">emotional intelligence</span>, active
				listening, conflict resolution, critical thinking, decision-making, collaboration,
				resilience, patience, negotiation, organization, interpersonal skills, stress management,
				self-awareness, positivity, flexibility, attention to detail, mentoring, coaching,
				persuasion,
				<span style="color: #63bc48; font-weight: bold;">open-mindedness</span>, accountability,
				networking, curiosity, initiative, cultural awareness, confidence, tact, patience,
				diplomacy, collaboration, feedback acceptance, prioritization, enthusiasm,
				<span style="color: #e4383f; font-weight: bold;">motivational</span>, reliability,
				resourcefulness, self-discipline.
			</p>
		</div>

		<!-- Right Column -->
		<div class="md:w-1/2">
			<h2 class="text-3xl font-bold mb-4">Hard Skill</h2>
			<p class="text-lg mb-4">
				<span style="color: #019fdf; font-weight: bold;">HTML, CSS, JavaScript,</span> Tailwind CSS,
				React, Svelte, Python, SQL, MongoDB, data analysis, Excel, Photoshop, Illustrator, InDesign,
				<span style="color: #f9b723; font-weight: bold;">Figma </span>, video editing, SEO, digital
				marketing, project management software, Git, version control, cloud computing, networking,
				cybersecurity, AI, API integration, Linux, Windows Server, testing and debugging,
				<span style="color: #63bc48; font-weight: bold;">UX/UI design</span>, technical writing,
				database management, Agile methodology, Canva, illustrations, animations, electronics,
				<span style="color: #e4383f; font-weight: bold;">content management</span>,
				WordPress, bookkeeping, statistical analysis, welding, cooking, procreate and quality
				assurance.
			</p>
		</div>
	</div>

	<div class="mx-5 md:mx-16 lg:mx-16 xl:mx-16 my-12 pb-6 2xl:mx-48 cursor-default">
		<h3 class="text-4xl text-center font-semibold">FAQs</h3>
		<p class="text-lg text-center">Frequently Asked Questions</p>
		<div class="border-8 border-neutral-950 rounded-3xl mt-10">
			<Accordion7
				items={[
					{
						question: 'tell me more about yourself?',
						answer: `I'm a first-generation college student, proudly graduating summa cum laude. I've been working since the age of fourteen, so I have a lot of work experience! I'm also deeply loyal and I tend to follow my heart. Additionally, I enjoy reading self-help books and I like to homemake on my freetime. I am still figuring things out, but I an happy to be here and I am excited to see where life takes me.`
					},
					{
						question: 'what is the purpose of this site?',
						answer:
							'Ultimately, this site is a place for me to showcase my work, my skills, and my personality. It’s a space where I can share a bit about myself. I believe in showing what I can do, rather than just telling you. This site includes projects from my early days as a novice to future work that reflects my growth into a professional.'
					},
					{
						question: 'what do you bring to the table?',
						answer:
							`I bring a unique blend of skills in programming, design, and problem-solving, with a strong foundation in web development and UX design. This allows me to be both a designer and a developer, the architect, the builder, and the structural engineer. I bring a duality that combines vision with the ability to make it a reality. I’m also a quick learner, adaptable, and always eager to take on new challenges. I have a strong work ethic and a passion for creating unique and meaningful hand-crafted work!`
					}
					// Add more here
				]}
			/>
		</div>
	</div>
</Marginwrapper2>

