<template>
  <div class="container py-4">
    <nav class="pill-navbar mb-4">
      <a href="#" class="brand-name">Alfriezrysen</a>
      <ul class="nav-links">
        <li><a href="#about">Me</a></li>
        <li><a href="#experience">Experience</a></li>
        <li><a href="#education">Education</a></li>
      </ul>
    </nav>

    <main class="bento-grid">
      <aside class="bento-card profile-sidebar">
        <div class="card-meta">
          <span>BSCS</span>
          <span>ASIA PACIFIC COLLEGE</span>
        </div>

        <img :src="profileImg" alt="Alfriezrysen E. Godilon" class="profile-img my-3" />

        <h2 class="h5 fw-bold text-center mb-1">Alfriezrysen E. Godilon</h2>
        <p class="text-muted small text-center mb-3">Computer Science Student</p>

        <div class="badge-group">
          <span class="pill-badge badge-blue">BSCS at APC</span>
          <span class="pill-badge badge-purple">Online Gaming</span>
          <span class="pill-badge badge-teal">Music Lover</span>
          <span class="pill-badge badge-indigo">Interested in Tech</span>
          <span class="pill-badge badge-slate">Learning More About Programming</span>
        </div>
      </aside>

      <section id="about" class="bento-card about-card">
        <span class="section-tag">Something about me</span>
        <h1 class="hero-title mt-2">Hello! I'm Alfriezrysen, welcome to my personal space.</h1>

        <p class="text-secondary mt-3">
          I am an undergraduate student pursuing a degree in <strong>Computer Science</strong>.
          Outside of learning about programming, I enjoy playing online games (spend my time mostly doing this 😎), listening to music, and exploring new technologies.
        </p>

        <p class="text-secondary mt-3">
          As of this moment, I am exploring Web Programming just to do this Web Page. In this website, I just plan to make it as simple as I can get without it actually looking blank. So far, so good. That is all.
        </p>
      </section>

      <section class="bento-card goals-card">
        <span class="section-tag">Goals & Focus</span>
        <h3 class="h5 fw-bold mt-2">Goals In Life / Dream</h3>
        <p class="text-secondary mb-3">
          To become successful in the tech industry and achieve my personal goals through continuous learning and building practical software.
        </p>
      </section>

      <section id="experience" class="bento-card experience-card">
        <span class="section-tag">Programming Experience</span>
        <p class="text-secondary small mt-2">
          Being taught and learning by myself about Python, CSS, HTML, and more.
        </p>

        <div class="table-responsive mt-3">
          <table class="table table-hover align-middle mb-0">
            <thead class="table-light">
              <tr>
                <th>Skill</th>
                <th>Experience Level</th>
              </tr>
            </thead>
            <tbody>
              <tr v-for="item in skills" :key="item.skill">
                <td class="fw-semibold">{{ item.skill }}</td>
                <td>
                  <span class="badge bg-primary-subtle text-primary rounded-pill">
                    {{ item.level }}
                  </span>
                </td>
              </tr>
            </tbody>
          </table>
        </div>
      </section>

      <section id="education" class="bento-card education-card">
        <span class="section-tag">Education & Hobbies</span>

        <h4 class="h6 fw-bold mt-3 mb-2">Education Background</h4>
        <ul class="clean-list mb-3">
          <li><strong>College:</strong> BS in Computer Science</li>
          <li><strong>Secondary:</strong> Senior High School & Junior High School</li>
          <li><strong>Primary:</strong> Elementary Education</li>
        </ul>

        <h4 class="h6 fw-bold mb-2">Hobbies & Interests</h4>
        <ol class="clean-list mb-0">
          <li>Playing online games</li>
          <li>Listening to music</li>
          <li>Learning new technologies</li>
        </ol>
      </section>
    </main>

    <section class="bento-card gallery-card mt-4">
      <span class="section-tag">Photo Gallery</span>

      <div class="gallery-grid mt-3">
        <img
          v-for="(photo, index) in galleryPhotos"
          :key="photo.alt"
          :src="photo.src"
          :alt="photo.alt"
          class="gallery-img"
        />
      </div>
    </section>
  </div>
</template>

<script>
import profileImg from '../assets/Self.jpg'
import self1 from '../assets/Self1.jpg'
import self2 from '../assets/Self2.jpg'
import self3 from '../assets/Self3.jpg'
import self4 from '../assets/Self4.jpg'

export default {
  name: 'PersonalProfile',
  data() {
    return {
      profileImg,
      skills: [
        { skill: 'HTML', level: 'Beginner' },
        { skill: 'CSS', level: 'Beginner' },
        { skill: 'Python', level: 'Toddler' },
        { skill: 'Javascript', level: 'Toddler' }
      ],
      galleryPhotos: [
        { src: self1, alt: 'Gallery photo 1' },
        { src: self2, alt: 'Gallery photo 2' },
        { src: self3, alt: 'Gallery photo 3' },
        { src: self4, alt: 'Gallery photo 4' }
      ]
    }
  }
}
</script>

<style scoped>
/* Optional component-specific styles */
</style>