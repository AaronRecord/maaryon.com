<script lang="ts">
	import { page } from "$app/state";
</script>

<h1>{page.status}</h1>
<p>
	{page.status === 404
		? "The page you were looking for could not be found."
		: page.error?.message}
</p>
