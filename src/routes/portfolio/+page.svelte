<script lang="ts">

	import GlobalMarginX from '../../components/GlobalMarginX.svelte';


	import DisplayProjectSlide from '../../components/DisplayProjectSlide.svelte';

let sound: HTMLAudioElement | undefined;

// Runs only in the browser
if (typeof window !== "undefined" && typeof Audio !== "undefined") {
	sound = new Audio("/sounds/click.mp3");
}

export function playClickSound(): void {
	if (sound) {
		sound.currentTime = 0;
		void sound.play(); // void to ignore the returned Promise
	}
}
</script>

<GlobalMarginX>
	<div class="grid grid-cols-1 lg:grid-cols-2 xl:grid-cols-2 2xl:grid-cols-3 gap-6 mt-10">
		<DisplayProjectSlide
    img_src="/project/toys/thumbnail.webp"
    img_alt="project: Incredibly Interconnectable Toys"
    extra_string="Web Design"
    title_string="Incredibly Interconnectable Toys"
    
    link_href="/portfolio/project-iit"
  />
  <DisplayProjectSlide
    img_src="/project/grace/thumbnail.png"
    img_alt="project: Incredibly Interconnectable Toys"
    extra_string="Web Development & Design"
    title_string="Grace Company - Website"
        link_href="/portfolio/project-grace"
    
  />
  <DisplayProjectSlide
  img_src="/project/agawa/thumbnail.webp"
  img_alt="agawa thumbnail - japanese restaurant website"
  extra_string="Web Design / UI Design / Branding"
  title_string="Agawa - Logo & Website"

  link_href="/portfolio/project-agawa"

/>
<DisplayProjectSlide
img_src="/project/autosew/thumbnail.webp"
img_alt="project: The Grace Company work: UX, UI & Web Development"
extra_string="UX/UI Design"
title_string="AutoSew - UX/UI "
link_href="/portfolio/project-autosew"
/>
<DisplayProjectSlide
img_src="/project/wildwood/thumbnail.webp"
img_alt="project: coloring book personal project"
extra_string="Illustration & Drawing"
title_string="Wildwood Mandalas"
link_href="/portfolio/project-wildwood"
/>

<DisplayProjectSlide
    img_src="/project/janadhi/thumbnail.webp"
    img_alt="project: janadhi web design"
    extra_string="Web Design & Branding*"
    title_string="Janadhi & Company"
    link_href="/portfolio/project-janadhi"
  />

  <DisplayProjectSlide
    img_src="/project/teabean/thumbnail.webp"
    img_alt="project: teabean package"
    extra_string="Illustration & Graphic Design"
    title_string="TeaBean Co - Logo & Packaging"

    link_href="/portfolio/project-teabean"
  />

  <DisplayProjectSlide
    img_src="/project/cbproject/thumbnail.webp"
    img_alt="project: coloring book personal project"
    extra_string="Illustration & Drawing"
    title_string="Simple Flowers - Product"

    link_href="/portfolio/project-cbproject"
  />

  <DisplayProjectSlide
img_src="/project/jagrock/thumbnail.webp"
img_alt="project: jagrock logo design"
extra_string="Logo Design / Branding "
title_string="Jagrock Games - Logo"

link_href="/portfolio/project-jagrock"
/>

  <DisplayProjectSlide
    img_src="/project/snap/thumbnail.webp"
    img_alt="project: snap brochure"
    extra_string="Graphic Design"
    title_string="USDA SNAP - Brochure"

    link_href="/portfolio/project-snap"
  />

  <DisplayProjectSlide
    img_src="/project/eiko/thumbnail.webp"
    img_alt="project: eiko cafe"
    extra_string="Branding & Graphic Design"
    title_string="Eiko Cafe Menu"

    link_href="/portfolio/project-eiko"
  />
	</div>
</GlobalMarginX>

