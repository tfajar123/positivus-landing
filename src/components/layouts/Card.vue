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
  padding: 3rem 3rem 4rem 3rem;
  background-color: #f3f3f3;
  border: 1px solid black;
  border-bottom: black 8px solid;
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
  background-color: #b9ff66;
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

@media (max-width: 1600px) {
  .card__box {
    padding: 3rem 2rem 4rem 2rem;
  }
  .right__card img {
    padding: 1rem 2rem;
    transform: scale(1);
  }
}

@media (max-width: 1350px) {
  .left__card h2 {
    font-size: 2rem;
  }
  .left__card .icon-more {
    font-size: 1.5rem;
  }
}

@media (max-width: 700px) {
  .card__box {
    flex-direction: column-reverse;
  }
  .right__card img {
    padding-bottom: 2rem;
    transform: scale(1.3);
  }

  .left__card .icon-more i {
    /* display: none; */
  }
  .left__card .icon-more {
    justify-content: center;
    padding-top: 2rem;
  }
}
</style>
