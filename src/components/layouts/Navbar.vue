<template>
  <div class="navbar__container">
    <div class="logo">
      <img src="@/assets/positivus-logo.png" alt="" />
    </div>
    <div class="links">
      <a href="#">About Us</a>
      <a href="#">Services</a>
      <a href="#">Use Cases</a>
      <a href="#">Pricing</a>
      <a href="#">Blog</a>
      <button class="btn">Request a quote</button>
    </div>
    <div class="menu"><i class="ri-menu-line"></i></div>
  </div>
</template>

<script setup></script>

<style>
.navbar__container {
  position: sticky;
  top: 0;
  width: 100%;
  height: 10vh;
  display: flex;
  align-items: center;
  padding: 0 7rem;
  justify-content: space-between;
  background-color: #fff;
  box-shadow: 0px 4px 10px 0px rgba(0, 0, 0, 0.05);
  z-index: 100;
}

.navbar__container img {
  cursor: pointer;
  width: 100%;
}

.navbar__container .links {
  display: flex;
  gap: 3rem;
  align-items: center;
  font-size: 1.2rem;
  font-weight: 500;
  cursor: pointer;
}
.navbar__container .links a {
  color: black;
}
.navbar__container .links .btn {
  padding: 0.8rem 1.8rem;
  border-radius: 10px;
  background-color: white;
  color: black;
  border: 1px solid black;
  cursor: pointer;
  font-size: 1rem;
}

.navbar__container .menu {
  display: none;
  cursor: pointer;
  font-size: 2rem;
}

@media (max-width: 1300px) {
  .navbar__container {
    padding: 0 5rem;
  }
  .navbar__container .links {
    gap: 1.5rem;
  }
}

@media (max-width: 1100px) {
  .navbar__container {
    padding: 0 4rem;
  }
  .navbar__container .links {
    gap: 1.3rem;
    font-size: 1rem;
  }
  .navbar__container .links .btn {
    padding: 0.5rem 1.2rem;
    font-size: 0.8rem;
  }

  .navbar__container img {
    width: 80%;
  }
}
@media (max-width: 900px) {
  .navbar__container .links {
    gap: 0.8rem;
    font-size: 0.8rem;
  }
  .navbar__container .links .btn {
    padding: 0.3rem 0.8rem;
    font-size: 0.6rem;
  }
}

@media (max-width: 750px) {
  .navbar__container {
    padding: 0 2rem;
  }
  .navbar__container .links {
    display: none;
  }

  .navbar__container .menu {
    display: block;
  }
}
</style>
