<script>
  let { title } = $props()
</script>

<div>
  <div class="outer">
    <div class="inner">
      <h1>{title}</h1>
    </div>
  </div>
</div>

<style>
  .inner {
    padding-block: 1.5rem;
    border-bottom: 1px solid;
  }
</style>