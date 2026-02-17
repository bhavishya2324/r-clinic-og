<script>
  import { goto } from '$app/navigation';
</script>

<div class="min-h-screen bg-cover bg-center"
     style="background-image:url('/bg-rohit.jpg')">

  <div class="min-h-screen bg-gradient-to-br from-blue-900/90 to-slate-900/95
              flex items-center justify-center">

    <div class="text-center max-w-6xl w-full p-8">

      <img src="/rohit-logo.png" class="mx-auto h-32 mb-4 drop-shadow-xl" />

      <h1 class="text-4xl md:text-5xl font-bold text-white tracking-wide">
        रोहित अल्ट्रासाउंड सेंटर
      </h1>

      <p class="text-slate-300 mt-2 mb-12 text-lg">
        भाण्डेर (म.प्र.)
      </p>

      <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-8">

        <button class="card-btn" on:click={() => goto('/opd')}>
          🩺 OPD Bill
        </button>

        <button class="card-btn" on:click={() => goto('/ultrasound')}>
          🩻 Ultrasound
        </button>

        <button class="card-btn" on:click={() => goto('/pathology')}>
          🧪 Pathology
        </button>

        <button class="card-btn" on:click={() => goto('/xray')}>
          🦴 X-Ray
        </button>

      </div>

    </div>
  </div>
</div>


<!-- BLOG SECTION -->
<section class="blog-section">
  <div class="blog-card">
    <img src="/blog2.jpg" alt="Healthcare" />

    <div class="blog-content">
      <h2>रोहित क्लिनिक सेंटर की पैथोलॉजी सेवाएँ — सटीक जाँच, विश्वसनीय रिपोर्ट</h2>

      <p>
       रोहित क्लिनिक सेंटर की पैथोलॉजी लैब में आधुनिक तकनीक द्वारा रक्त, मूत्र एवं अन्य जैविक नमूनों की सटीक जाँच की जाती है। हमारे यहाँ प्रत्येक टेस्ट अनुभवी एवं प्रशिक्षित तकनीशियनों की निगरानी में किया जाता है, जिससे हर रिपोर्ट पूर्णतः विश्वसनीय और प्रमाणिक होती है।
      </p>

      <button class="read-btn">Read More</button>
    </div>
  </div>

  <div class="blog-card ">
    <img src="/blog1.jpg" alt="Healthcare" />

    <div class="blog-content">
      <h2>रोहित क्लिनिक सेंटर में सटीक जाँच, विश्वसनीय रिपोर्ट और आधुनिक तकनीक</h2>

      <p>
       रोहित क्लिनिक सेंटर में हम आधुनिक डिजिटल X-Ray एवं उन्नत पैथोलॉजी सेवाएँ प्रदान करते हैं, जहाँ हर जाँच अत्यधिक सटीकता और सावधानी के साथ की जाती है। हमारे यहाँ नवीनतम मशीनों द्वारा शरीर के अंदरूनी अंगों की स्पष्ट एवं विस्तृत जाँच की जाती है, जिससे रोगों की पहचान समय पर और सही तरीके से हो सके।
      </p>

      <button class="read-btn">Read More</button>
    </div>
  </div>

</section>



<style>
  
  .card-btn {
    @apply bg-white/10 backdrop-blur-xl border border-white/20
           rounded-2xl p-10 text-white text-xl font-semibold
           shadow-2xl transition-all duration-300
           hover:scale-105 hover:bg-white/20
           hover:shadow-blue-500/30;
  }

  /* HERO */
  .hero {
    height: 90vh;
    background-size: cover;
    background-position: center;
    position: relative;
  }

  .overlay {
    height: 100%;
    background: rgba(0, 0, 0, 0.55);
    color: white;
    display: flex;
    flex-direction: column;
    justify-content: center;
    align-items: center;
    text-align: center;
    padding: 20px;
  }

  .title {
    font-size: 48px;
    font-weight: 700;
    font-family: 'Noto Sans Devanagari', sans-serif;
  }

  .subtitle {
    font-size: 20px;
    margin-top: 10px;
    opacity: 0.9;
  }

  .buttons {
    margin-top: 30px;
    display: flex;
    gap: 16px;
    flex-wrap: wrap;
  }

  .btn {
    padding: 12px 28px;
    background: white;
    color: black;
    border-radius: 30px;
    font-weight: 600;
    transition: 0.3s ease;
  }

  .btn:hover {
    background: #2563eb;
    color: white;
    transform: translateY(-4px);
  }



  /* BLOG SECTION */
.blog-section {
  padding: 40px 16px;
  background: linear-gradient(135deg, #f8fafc, #eef2ff);
}

.blog-card {
  max-width: 1000px;
  margin: auto;
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 40px;
  align-items: center;
  background: white;
  border-radius: 18px;
  overflow: hidden;
  box-shadow: 0 20px 40px rgba(0,0,0,0.1);
}

.blog-card img {
  width: 100%;
  height: 100%;
  object-fit: cover;
}

.blog-content {
  padding: 30px;
}

.blog-content h2 {
  font-size: 26px;
  font-weight: 800;
  margin-bottom: 15px;
}

.blog-content p {
  font-size: 16px;
  line-height: 1.7;
  color: #334155;
}

/* ================= MOBILE ================= */
@media (max-width: 768px) {
  .blog-card {
    grid-template-columns: 1fr;
  }

  .blog-content {
    padding: 20px;
  }

  .blog-content h2 {
    font-size: 22px;
  }

  .blog-content p {
    font-size: 15px;
  }
}

/* ================= SMALL MOBILE ================= */
@media (max-width: 480px) {
  .blog-section {
    padding: 25px 12px;
  }

  .blog-content h2 {
    font-size: 20px;
  }

  .blog-content p {
    font-size: 14px;
  }
}

  .read-btn {
    margin-top: 20px;
    padding: 10px 20px;
    background: #0f172a;
    color: white;
    border-radius: 12px;
    transition: 0.3s ease;
  }

  .read-btn:hover {
    background: #1e293b;
  }

  /* MOBILE */
  @media (max-width: 768px) {
    .blog-card {
      grid-template-columns: 1fr;
    }

    .title {
      font-size: 32px;
    }
  }


</style>
