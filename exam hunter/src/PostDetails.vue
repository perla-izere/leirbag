<template>
  <div class="details">
    <h2>{{ post.title }}</h2>

    <p>{{ post.body }}</p>

    <p><strong>Likes:</strong> {{ post.reactions.likes }}</p>
    <p><strong>Views:</strong> {{ post.views }}</p>
  </div>
</template>

<script>
export default{
  props:["post"]
}
</script>