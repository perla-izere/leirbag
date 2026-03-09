<template>
  <div class="container">
    <h1>Posts</h1>

    <div class="grid">
      <div 
        class="card" 
        v-for="post in posts" 
        :key="post.id"
        @click="selectPost(post)"
      >
        <h3>{{ post.title }}</h3>
        <p>{{ post.body.substring(0, 60) }}...</p>
      </div>
    </div>

    <PostDetails v-if="selectedPost" :post="selectedPost"/>
  </div>
</template>

<script>
import PostDetails from "./PostDetails.vue"

export default {
  components:{
    PostDetails
  },

  data(){
    return{
      posts:[],
      selectedPost:null
    }
  },

  mounted(){
    fetch("https://dummyjson.com/posts")
      .then(res => res.json())
      .then(data =>{
        this.posts = data.posts
      })
  },

  methods:{
    selectPost(post){
      this.selectedPost = post
    }
  }
}
</script>

<style>
.container{
  padding:20px;
}

.grid{
  display:grid;
  grid-template-columns: repeat(3,1fr);
  gap:20px;
}

.card{
  border:1px solid #ccc;
  padding:15px;
  cursor:pointer;
  border-radius:8px;
}

.card:hover{
  background:#0e0d0d;
}
</style>