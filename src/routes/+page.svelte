<script>
	import PageTitle from '$lib/components/PageTitle.svelte'
</script>

<PageTitle title="Welcome to SvelteKit"></PageTitle>

<section>
  <div class="outer">
    <div class="inner">
      <h2>First Subheading</h2>
      <p>Lorem ipsum dolor sit amet consectetur adipisicing elit. Debitis voluptates sapiente ut delectus placeat. Tempore quas reprehenderit nobis deleniti omnis, aperiam aspernatur animi laboriosam odio. Quas, iusto esse. Numquam deleniti atque debitis ab voluptates, qui optio vitae, quam sint, distinctio facilis accusantium. Tempore quas reprehenderit nobis deleniti omnis, aperiam aspernatur animi laboriosam odio.</p>

      <p>Sit amet consectetur adipisicing elit. Debitis animi laboriosam odio. Quas, iusto esse. Numquam deleniti atque debitis ab voluptates, qui optio vitae, quam sint, distinctio facilis accusantium. Tempore quas reprehenderit nobis deleniti omnis, aperiam aspernatur animi laboriosam odio.</p>
    </div>
  </div>
</section>

<section class="section-2">
  <div class="outer">
    <div class="inner">
      <h2 class="sr-only">Another Subheading</h2>
      <p>Lorem ipsum dolor sit amet consectetur adipisicing elit. Debitis voluptates sapiente ut delectus placeat. Tempore quas reprehenderit nobis deleniti omnis, aperiam aspernatur animi laboriosam odio. Quas, iusto esse. Numquam deleniti atque debitis ab voluptates, qui optio vitae, quam sint, distinctio facilis accusantium.</p>
    </div>
  </div>
</section>

<section>
  <div class="outer">
    <div class="inner">
      <h2>Resources:</h2>
      <p>Visit <a href="https://svelte.dev/docs/kit">svelte.dev/docs/kit</a> to read the documentation</p>
    </div>
  </div>
</section>

<style>
  .section-2 .outer {
    background-color: #efefef;
  }
</style>