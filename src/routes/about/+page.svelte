<script lang="ts">
	import InfoSection from '$lib/components/about/InfoSection.svelte';
	import TerminalSimBase from '$lib/components/terminal-sim-base.svelte';
	import TerminalSimCommand from '$lib/components/terminal-sim-command.svelte';

	const educations: InfoRecord[] = [
		{
			heading: 'School',
			subHeading: 'Degree',
			year: '2020 - 2021',
			descriptions: ['Whatever']
		}
	];
</script>

<TerminalSimBase>
	<TerminalSimCommand command="cd ~/victor-lau" />
	<TerminalSimCommand command="ls -l resume.pdf" />
	<p class="mb-4">
		<a href="/resume.pdf" download class="text-blue-500 hover:underline">
			-r--r--r-- 1 user user 1.2M Jan 1 2023 resume.pdf
		</a>
	</p>
	<InfoSection command="cat about-me.md" title="About Me">
		<p>
			I am a passionate and results-oriented Software Engineer with [Number] years of experience in
			building and maintaining web applications. My expertise lies in [Your key skills, e.g.,
			full-stack development, front-end technologies like Svelte and React, back-end with Node.js
			and Python].
		</p>
		<p class="mt-2">
			I thrive in collaborative environments and am always eager to learn new technologies and take
			on challenging problems.
		</p>
	</InfoSection>
	<InfoSection command="cat skills.md" title="Skills">
		<ul class="ml-4 list-inside list-disc">
			<li>Languages: TypeScript, JavaScript, Python, Java</li>
			<li>Frameworks/Libraries: Svelte, React, Node.js, Express</li>
			<li>Tools: Git, Docker, Vite, Webpack</li>
			<li>Databases: PostgreSQL, MongoDB, SQLite</li>
			<li>Other: REST APIs, GraphQL, CI/CD, Unit Testing</li>
		</ul>
	</InfoSection>

	<InfoSection command="cat work-experience.md" title="Work Experience" records={educations} />
	<InfoSection command="cat education.md" title="Education" records={educations} />
</TerminalSimBase>
