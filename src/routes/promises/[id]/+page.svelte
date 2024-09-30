<script lang="ts">
	import ClarificationLog from '$components/PromiseList/ClarificationLog.svelte';

	export let data;
	console.log(JSON.stringify(data, null, 2));
</script>

<div class="mx-auto flex max-w-[1280px] flex-col gap-3 px-4 py-6">
	<ClarificationLog clarificationLogs={data.promise.clarificationLogs} />
</div>
