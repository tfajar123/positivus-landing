<template>
  <div class="card__box">
    <div class="left__card">
      <h2><span>Search engine optimization</span></h2>
      <div class="icon-more">
        <i class="ri-arrow-right-up-line"></i> Learn more
      </div>
    </div>
    <div class="right__card">
      <img src="@/assets/card-img/seo.png" alt="" />
    </div>
  </div>
</template>

<script setup></script>

<style>
.card__box {
  width: 100%;
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 4rem 3rem;
  background-color: #b9ff66;
  border: 1px solid black;
  border-radius: 2rem;
}

.left__card {
  height: 100%;
  display: flex;
  flex-direction: column;
  justify-content: space-between;
}

.left__card h2 {
  font-size: 2.5rem;
  font-weight: 600;
  padding: 0.1rem 0.5rem;
  border-radius: 0.5rem;
}
.left__card h2 span {
  background-color: #fff;
  padding: 0 0.5rem;
  -webkit-box-decoration-break: clone;
  border-radius: 0.5rem;
}

.left__card .icon-more {
  font-size: 2rem;
  display: flex;
  align-items: center;
}
.left__card .icon-more i {
  margin-right: 0.5rem;
  background-color: black;
  color: #b9ff66;
  border-radius: 50%;
  padding: 0.3rem;
  text-align: center;
}
.right__card img {
  padding: 1rem 3rem;
  transform: scale(1.2);
}
</style>
