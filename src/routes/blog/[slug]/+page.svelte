<script>
	import { formatDate } from '$lib/utils.js'
	import PageTitle from '$lib/components/PageTitle.svelte'

	const { data } = $props()

	const Post = $derived(data.post.component)
</script>

<PageTitle title={data.post.meta.title}></PageTitle>

<article>
  <div class="outer">
    <div class="inner">
      <div class="post-wrapper">
        <Post></Post>
      </div>
    </div>
  </div>
</article>

<style>
  .post-wrapper {
    max-width: 75ch;
  }
</style>