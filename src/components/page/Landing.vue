<template>
  <div class="container">
    <section class="landing__section">
      <div class="left__side">
        <h1 class="title">Navigating the digital landscape for success</h1>
        <p>
          Our digital marketing agency hepls business grow and succeed online
          through a range of service include SEO, PPC, social media marketing,
          and content creation.
        </p>
        <button>Book a consultation</button>
      </div>
      <div class="right__side">
        <img src="@/assets/Illustration.png" alt="" />
      </div>
    </section>

    <section class="company__section">
      <img src="@/assets/company-logo/amazon.png" alt="" />
      <img src="@/assets/company-logo/dribbble.png" alt="" />
      <img src="@/assets/company-logo/hubspot.png" alt="" />
      <img src="@/assets/company-logo/notion.png" alt="" />
      <img src="@/assets/company-logo/netflix.png" alt="" />
      <img src="@/assets/company-logo/zoom.png" alt="" />
    </section>

    <section class="services__section">
      <div class="description">
        <h1>Services</h1>
        <p>
          At our digital marketing agency, we offer a range of services to help
          business grow and succeed online. These services include:
        </p>
      </div>
      <div class="card__wrapper">
        <Card />
        <Card />
        <Card />
        <Card />
        <Card />
        <Card />
      </div>
    </section>
  </div>
</template>

<script setup>
import Card from '@/components/layouts/Card.vue';
</script>

<style>
.container {
  padding: 2rem 7rem;
  margin: 0 auto;
}
.landing__section {
  display: flex;
  width: 100%;
  height: 70vh auto;
  align-items: center;
}

.left__side {
  width: 50%;
}

.left__side h1 {
  font-size: 6rem;
  font-weight: 500;
}
.left__side p {
  padding-top: 3rem;
  font-size: 1.6rem;
  margin-right: 5rem;
}

.left__side button {
  padding: 1.6rem 2rem;
  font-size: 1.6rem;
  border-radius: 20px;
  background-color: black;
  color: white;
  border: 1px solid black;
  margin-top: 3rem;
  cursor: pointer;
  transition: all 0.3s ease-in-out;
}

.left__side button:hover {
  background-color: white;
  border: 1px solid black;
  color: black;
}

.right__side {
  width: 50%;
  display: flex;
  justify-content: center;
}
.right__side img {
  transform: scale(1.2);
}
@media (max-width: 1350px) {
  .right__side img {
    transform: scale(1);
  }
  .left__side h1 {
    font-size: 5rem;
  }
  .container {
    padding: 2rem 4rem;
  }
}

@media (max-width: 1200px) {
  .right__side img {
    transform: scale(0.8);
  }
}

@media (max-width: 900px) {
  .left__side h1 {
    font-size: 4rem;
  }
  .left__side p {
    font-size: 1.2rem;
  }
  .left__side button {
    padding: 1rem 2rem;
    font-size: 1rem;
  }
  .right__side img {
    transform: scale(0.6);
  }
  .container {
    padding-top: 1rem;
  }
}
@media (max-width: 750px) {
  .container {
    padding: 3rem 2rem;
  }
  .landing__section {
    flex-direction: column;
  }
  .left__side {
    width: 100%;
  }
  .right__side {
    width: 100%;
  }
}

@media (max-width: 400px) {
  .container {
    padding: 1rem;
  }
  .left__side h1 {
    font-size: 2.2rem;
  }
  .left__side p {
    padding-top: 1rem;
    font-size: 1rem;
  }
}

.company__section {
  margin-top: 5rem;
  width: 100%;
  height: 10vh;
  display: flex;
  flex-wrap: wrap;
  justify-content: space-between;
  align-items: center;
  filter: grayscale(1);
}
.company__section img {
  transform: scale(1.2);
}

@media (max-width: 1100px) {
  .company__section img {
    transform: scale(1);
  }
}

@media (max-width: 750px) {
  .company__section {
    margin-top: 0;
  }
  .company__section img {
    transform: scale(1);
  }
}

.services__section {
  display: flex;
  flex-direction: column;
  margin-top: 5rem;
  gap: 2rem;
}

.description {
  width: 100%;
  display: flex;
  align-items: center;
  gap: 2rem;
}

.description h1 {
  background-color: #b6ff66;
  padding: 0.1rem 0.3rem;
  font-size: 3.5rem;
  font-weight: 500;
  border-radius: 0.5rem;
}

.description p {
  font-size: 1.3rem;
}

.card__wrapper {
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  gap: 2rem;
}

@media (max-width: 1100px) {
  .card__wrapper {
    grid-template-columns: repeat(1, 1fr);
  }
  .description h1 {
    font-size: 2.5rem;
  }
  .description p {
    font-size: 1rem;
  }
}

@media (max-width: 600px) {
  .description {
    flex-direction: column;
  }
}
</style>
