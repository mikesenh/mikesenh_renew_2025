<script>
    export let skillname = "skill_words_needed";
    export let projectname = "project_words_needed";
    export let alttext = "project_words_needed";
    export let projectlink = "/portfolio";
    export let imageSrc = "/project/toys/thumbnail.webp";
</script>

<div
			class="group hover:scale-105 transition bg-white p-5 rounded-2xl drop-shadow-xl w-full"
		>
			<div class="flex justify-between">
				<span
					><p class="text-lg">{skillname}</p>
					<h2 class="text-2xl font-semibold">{projectname}</h2></span
				>
				<a href={projectlink}
					><button class="transition scale-110 hover:scale-125"
						><img
							class="transition-color border-greyblack border-[3px] rounded-full p-1"
							src="/base/icons/upward-arrow.svg"
							alt=""
						/></button
					></a
				>
			</div>
			<div class="mb-4"></div>
			<a href={projectlink}
				><div class="img-click-container transition hover:scale-100">
					<img
						class="rounded-2xl w-full img-click-image"
						src={imageSrc}
						alt={alttext}
					/>
				</div></a
			>
		</div>