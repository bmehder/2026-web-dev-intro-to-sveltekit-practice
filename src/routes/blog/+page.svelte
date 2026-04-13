<script>
	import { formatDate } from '$lib/utils.js'
	import PageTitle from '$lib/components/PageTitle.svelte'

	let { data } = $props()

	$inspect(data)
</script>

<PageTitle title="Blog"></PageTitle>

<section>
	<div class="outer">
		<div class="inner">
			<h2>Recent Posts</h2>
			<div class="article-wrapper">
				{#each data.posts as post}
					<article>
						<div>
							<a href="/blog/{post.slug}"><img src={post.meta.image} alt=""></a>
							<h3><a href="/blog/{post.slug}">{post.meta.title}</a></h3>
							<div class="date">{formatDate(post.meta.date)}</div>
						</div>
						<div>{post.meta.excerpt}</div>
						<a href="/blog/{post.slug}">Read More &raquo</a>
					</article>
				{/each}
			</div>
		</div>
	</div>
</section>

<style>
	.article-wrapper {
		display: grid;
		gap: 3rem;
	}

	article {
		max-width: 65ch;
		display: grid;
		gap: 1rem;
		padding-bottom: 3rem;
		border-bottom: 1px solid;
	}

	h3 {
		margin-bottom: 0;
	}

	.date {
		font-size: 0.8rem;
		opacity: 0.7;
	}
</style>