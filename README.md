<!--
Stories by Dolly Shah - Single-file website (index.html)
How to use:
1) Save this content as `index.html` in a folder.
2) Open `index.html` in a browser to preview locally.
3) To host: upload this file to GitHub Pages (as repository's index) or Netlify (drag & drop) or any static host.
4) Editing content: use the "Admin → Add Story" form on the site to add stories locally (saved in the browser). To permanently add stories, edit the `SAMPLE_STORIES` array in the HTML and re-upload.

Features included:
- Dark & elegant reading-friendly theme
- Home / Stories / Feedback / Achievements / About / Contact sections
- Sample story displayed and a Stories gallery
- Client-side feedback form saved to localStorage
- Simple "Add Story" admin form (no server) to add demo stories for now
- Responsive, mobile-first layout

Note: This is a static, client-side site. For comments and publishing features with multiple authors or real persistence, you'll need a backend or a service (e.g., Netlify Functions, Firebase, or a CMS).
-->

<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width,initial-scale=1">
  <title>Stories by Dolly Shah</title>
  <meta name="description" content="Stories, poems and achievements by Dolly Shah">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Merriweather:wght@300;400;700&family=Inter:wght@300;400;600&display=swap" rel="stylesheet">
  <style>
    :root{
      --bg:#0f1720; /* near-black for elegant dark */
      --card:#0e2430; /* deep teal/blue card */
      --muted:#9fb6bf; /* muted cyan */
      --accent:#f6c85f; /* warm gold accent */
      --glass: rgba(255,255,255,0.03);
      --max-width:1100px;
    }
    *{box-sizing:border-box}
    html,body{height:100%}
    body{
      margin:0;
      font-family:Inter, system-ui, -apple-system, 'Segoe UI', Roboto, 'Helvetica Neue', Arial;
      background: linear-gradient(180deg,var(--bg),#081018 120%);
      color:#e6eef2;
      -webkit-font-smoothing:antialiased;
      -moz-osx-font-smoothing:grayscale;
      line-height:1.6;
    }
    .container{max-width:var(--max-width);margin:0 auto;padding:28px}
    header{display:flex;align-items:center;justify-content:space-between;padding:18px 0}
    .brand{display:flex;align-items:center;gap:14px}
    .logo{width:48px;height:48px;border-radius:8px;background:linear-gradient(135deg,var(--accent),#f08f5b);display:flex;align-items:center;justify-content:center;font-weight:700;color:#081018}
    h1.brand-title{font-family:Merriweather, serif;margin:0;font-size:1.35rem}
    nav a{color:var(--muted);text-decoration:none;margin:0 10px;font-weight:500}
    nav a:hover{color:var(--accent)}

    /* Hero */
    .hero{display:grid;grid-template-columns:1fr;gap:18px;align-items:center;padding:28px 0}
    .hero-card{background:var(--glass);border-radius:12px;padding:20px;backdrop-filter:blur(4px);box-shadow:0 6px 18px rgba(2,6,10,0.6)}
    .hero h2{font-family:Merriweather, serif;margin:0 0 6px;font-size:1.8rem}
    .hero p.lead{color:var(--muted);margin:0 0 12px}
    .cta-row{display:flex;gap:12px}
    .btn{background:transparent;border:1px solid rgba(255,255,255,0.06);color:var(--accent);padding:8px 14px;border-radius:8px;text-decoration:none;font-weight:600}
    .btn.secondary{color:var(--muted);border-color:transparent}

    /* Layout */
    .split{display:grid;grid-template-columns:1fr 380px;gap:26px;margin-top:20px}
    .card{background:var(--card);padding:18px;border-radius:12px}
    .story{padding:14px;border-radius:10px;background:linear-gradient(180deg, rgba(255,255,255,0.02), transparent);margin-bottom:12px}
    .story h3{margin:0 0 8px;font-family:Merriweather, serif}
    .story p{color:#d8e6eb;margin:0}

    .meta{color:var(--muted);font-size:0.9rem;margin-bottom:8px}
    .small{font-size:0.9rem;color:var(--muted)}

    /* Stories grid */
    .stories-grid{display:grid;grid-template-columns:repeat(1,1fr);gap:12px}

    /* Sidebar */
    .sidebar .panel{margin-bottom:12px}
    .achievements li{margin-bottom:8px}

    /* Forms */
    label{display:block;font-size:0.9rem;color:var(--muted);margin-bottom:6px}
    input[type="text"], textarea{width:100%;padding:10px;border-radius:8px;border:1px solid rgba(255,255,255,0.04);background:transparent;color:inherit}
    textarea{min-height:120px}
    .muted-note{color:var(--muted);font-size:0.9rem}

    footer{padding:28px 0;color:var(--muted);text-align:center}

    /* Responsive */
    @media (max-width:900px){
      .split{grid-template-columns:1fr}
      .logo{width:44px;height:44px}
      .hero h2{font-size:1.4rem}
    }

    /* Tiny utilities */
    .tag{display:inline-block;padding:6px 10px;border-radius:999px;background:rgba(0,0,0,0.2);color:var(--muted);font-size:0.85rem}

  </style>
</head>
<body>
  <div class="container">
    <header>
      <div class="brand">
        <div class="logo">DS</div>
        <div>
          <h1 class="brand-title">Stories by Dolly Shah</h1>
          <div class="small">Short stories • Poems • Creative writing</div>
        </div>
      </div>
      <nav>
        <a href="#home">Home</a>
        <a href="#stories">Stories</a>
        <a href="#feedback">Feedback</a>
        <a href="#achievements">Achievements</a>
        <a href="#about">About</a>
        <a href="#contact">Contact</a>
      </nav>
    </header>

    <main id="home">
      <section class="hero">
        <div class="hero-card">
          <h2>Welcome — step into a quiet corner of stories</h2>
          <p class="lead">Read original short stories and poems by Dolly Shah. Cozy, reflective, and crafted for readers who love slow, emotional narratives.</p>
          <div class="meta">Updated: <span id="updatedAt"></span></div>
          <div class="cta-row">
            <a class="btn" href="#stories" onclick="scrollToSection('stories')">Read latest</a>
            <a class="btn secondary" href="#about" onclick="scrollToSection('about')">About the author</a>
            <a class="btn" href="#add" onclick="openAdd()">Admin → Add Story</a>
          </div>
        </div>

        <div class="card">
          <div class="small">Featured Story</div>
          <article class="story" id="featured">
            <!-- Featured story will be injected here -->
          </article>
          <div class="small">Latest poems • short reads • serialized pieces</div>
        </div>
      </section>

      <section id="stories" style="margin-top:20px">
        <div class="split">
          <div>
            <div class="card">
              <h3 style="margin-top:0">Stories & Poems</h3>
              <p class="muted-note">Browse by category or read sequentially. Click any item to open the full view.</p>

              <div class="stories-grid" id="storiesGrid">
                <!-- Stories list injected here -->
              </div>
            </div>

            <div class="card" style="margin-top:12px">
              <h3 style="margin-top:0">Full Story View</h3>
              <div id="fullView" style="min-height:120px;color:#dbeff5"></div>
            </div>
          </div>

          <aside class="sidebar">
            <div class="panel card">
              <h4 style="margin-top:0">Subscribe</h4>
              <p class="muted-note">Get notified when a new story goes live. (Client-side only newsletter — saves locally.)</p>
              <label for="emailSub">Email</label>
              <input id="emailSub" type="text" placeholder="you@example.com">
              <div style="margin-top:8px"><button class="btn" onclick="subscribe()">Subscribe</button></div>
              <div id="subscriberNote" class="small" style="margin-top:8px"></div>
            </div>

            <div class="panel card">
              <h4 style="margin-top:0">Search</h4>
              <input id="search" type="text" placeholder="Search titles or content" oninput="renderStories()">
            </div>

            <div class="panel card">
              <h4 style="margin-top:0">Quick Tags</h4>
              <div style="display:flex;gap:8px;flex-wrap:wrap;margin-top:8px">
                <button class="tag" onclick="filterTag('Poem')">Poem</button>
                <button class="tag" onclick="filterTag('Short Story')">Short Story</button>
                <button class="tag" onclick="filterTag('Reflective')">Reflective</button>
              </div>
            </div>

            <div class="panel card">
              <h4 style="margin-top:0">Feedback Snapshot</h4>
              <div id="feedbackPreview" class="small">No feedback yet</div>
            </div>

          </aside>
        </div>
      </section>

      <section id="feedback" style="margin-top:22px">
        <div class="card">
          <h3 style="margin-top:0">Leave Feedback</h3>
          <p class="muted-note">Readers, please share your thoughts — it means a lot to the author.</p>
          <label for="fbName">Name</label>
          <input id="fbName" type="text" placeholder="Your name">
          <label for="fbText" style="margin-top:8px">Message</label>
          <textarea id="fbText" placeholder="What did you feel while reading..."></textarea>
          <div style="margin-top:8px"><button class="btn" onclick="submitFeedback()">Send Feedback</button></div>
        </div>
      </section>

      <section id="achievements" style="margin-top:22px">
        <div class="card">
          <h3 style="margin-top:0">Achievements</h3>
          <p class="muted-note">Awards, publications, events and milestones.</p>
          <ul class="achievements" id="achList">
            <!-- achievements injected here -->
          </ul>
        </div>
      </section>

      <section id="about" style="margin-top:22px">
        <div class="card">
          <h3 style="margin-top:0">About Dolly Shah</h3>
          <p class="muted-note">Dolly Shah is a storyteller and poet. She writes short fiction that explores memory, home and small moments. This site collects her recent and older works.</p>
          <p class="small">Want to help manage Dolly's stories? Use the "Admin → Add Story" button in the header to add a demo story for the site. For permanent content management, I'll provide a short guide for using GitHub later.</p>
        </div>
      </section>

      <section id="contact" style="margin-top:22px">
        <div class="card">
          <h3 style="margin-top:0">Contact</h3>
          <p class="muted-note">For reading requests, events or collaborations, email: <a href="mailto:dolly@example.com" style="color:var(--accent)">dolly@example.com</a></p>
          <div style="margin-top:12px">
            <label for="contactName">Your name</label>
            <input id="contactName" type="text" placeholder="Name">
            <label for="contactMsg" style="margin-top:8px">Message</label>
            <textarea id="contactMsg" placeholder="Write a short message"></textarea>
            <div style="margin-top:8px"><button class="btn" onclick="sendContact()">Send</button></div>
          </div>
        </div>
      </section>

    </main>

    <footer>
      © <span id="year"></span> Dolly Shah — Handcrafted stories. Proudly built with care.
    </footer>
  </div>

  <!-- Admin add story modal (simple) -->
  <div id="addModal" style="display:none;position:fixed;inset:0;background:rgba(2,6,10,0.6);align-items:center;justify-content:center;padding:20px">
    <div style="max-width:700px;background:var(--card);padding:18px;border-radius:12px">
      <h3 style="margin-top:0">Add Story (admin)</h3>
      <label>Title</label>
      <input id="addTitle" type="text">
      <label style="margin-top:8px">Category</label>
      <input id="addCategory" type="text" placeholder="Poem, Short Story, etc">
      <label style="margin-top:8px">Excerpt</label>
      <input id="addExcerpt" type="text">
      <label style="margin-top:8px">Full text</label>
      <textarea id="addFull"></textarea>
      <div style="display:flex;gap:8px;margin-top:10px;justify-content:flex-end">
        <button class="btn secondary" onclick="closeAdd()">Cancel</button>
        <button class="btn" onclick="saveStory()">Save</button>
      </div>
      <p class="muted-note" style="margin-top:8px">Stories saved here live in your browser (localStorage). For permanent publishing, edit the HTML or use a CMS.</p>
    </div>
  </div>

  <script>
    // ---------- SAMPLE DATA (edit here if you want permanent sample stories) ----------
    const SAMPLE_STORIES = [
      {
        id: 's1',
        title: 'The Light on the Verandah',
        category: 'Short Story',
        excerpt: 'Every evening she would sweep the dust and wait for the light to find her.',
        full: `Every evening she would sweep the dust from the wooden floor and wait for the light to find her. The neighbour's dog barked once and then fell quiet. She made tea and listened to the kettle's small complaint while the sky cooled. It was not a story about large things; it was a story about the way a city folds into itself and gives you back the memory of home.`,
        date: '2025-08-11'
      },
      {
        id: 'p1',
        title: 'Rain on the Tin Roof',
        category: 'Poem',
        excerpt: 'Tiny drums on tin, a conversation of drops.',
        full: `Tiny drums on tin. A slow conversation of drops, counting the minutes. She pressed her forehead to the cool glass and let the rain take away the sharp edges of the week.`,
        date: '2025-07-28'
      }
    ];

    // ---------- Utility & Rendering ----------
    const $ = id => document.getElementById(id);
    const storiesKey = 'dolly_stories_v1';
    const feedbackKey = 'dolly_feedback_v1';
    const subsKey = 'dolly_subs_v1';

    function getStories(){
      const saved = localStorage.getItem(storiesKey);
      if(saved) return JSON.parse(saved);
      // otherwise seed
      localStorage.setItem(storiesKey, JSON.stringify(SAMPLE_STORIES));
      return SAMPLE_STORIES.slice();
    }

    function saveStories(arr){
      localStorage.setItem(storiesKey, JSON.stringify(arr));
    }

    function renderStories(){
      const grid = $('storiesGrid');
      const full = $('fullView');
      grid.innerHTML='';
      const q = $('search').value.trim().toLowerCase();
      let stories = getStories();
      if(q){
        stories = stories.filter(s=> (s.title+s.full+s.excerpt).toLowerCase().includes(q));
      }
      stories.forEach(s=>{
        const el = document.createElement('div'); el.className='story';
        el.innerHTML = `<div class="meta">${s.category} • <span style=\"color:var(--muted)\">${s.date}</span></div><h3>${s.title}</h3><p>${s.excerpt}</p>`;
        el.onclick = ()=> showFull(s.id);
        grid.appendChild(el);
      });
      if(stories.length===0){ grid.innerHTML='<div class="small">No stories found.</div>' }
    }

    function showFull(id){
      const story = getStories().find(s=>s.id===id);
      if(!story) return;
      $('fullView').innerHTML = `<h3 style=\"font-family:Merriweather, serif\">${escapeHtml(story.title)}</h3><div class=\"meta\">${story.category} • ${story.date}</div><p style=\"white-space:pre-wrap\">${escapeHtml(story.full)}</p>`;
      // scroll
      location.hash = '#fullView';
    }

    function escapeHtml(text){ return (text||'').replace(/&/g,'&amp;').replace(/</g,'&lt;').replace(/>/g,'&gt;'); }

    function setFeatured(){
      const stories = getStories();
      const f = stories[0];
      if(!f) return;
      $('featured').innerHTML = `<div class="meta">${f.category} • ${f.date}</div><h3>${f.title}</h3><p>${f.excerpt}</p><div style=\"margin-top:8px\"><a class=\"btn\" onclick=\"showFull('${f.id}')\">Read full</a></div>`;
    }

    // Feedback handling
    function getFeedback(){
      const f = localStorage.getItem(feedbackKey);
      return f?JSON.parse(f):[];
    }
    function submitFeedback(){
      const name = $('fbName').value.trim()||'Anonymous';
      const text = $('fbText').value.trim();
      if(!text){ alert('Please write a message.'); return }
      const arr = getFeedback(); arr.unshift({name,text,date:new Date().toISOString()});
      localStorage.setItem(feedbackKey, JSON.stringify(arr));
      $('fbName').value='';$('fbText').value='';
      renderFeedbackPreview();
      alert('Thank you for your feedback — it has been saved locally.');
    }

    function renderFeedbackPreview(){
      const arr = getFeedback();
      const el = $('feedbackPreview');
      if(arr.length===0){ el.textContent='No feedback yet.'; return }
      el.innerHTML = `<strong>${arr[0].name}</strong>: ${arr[0].text.substring(0,120)}${arr[0].text.length>120?'...':''}`;
    }

    // Achievements
    const ACHIEVEMENTS = [
      'Published in "The Quiet Pages" anthology, 2024',
      'Winner — Local Writers Circle short story contest, 2023',
      'Guest reader at City Library — "Evening of Stories", 2022'
    ];
    function renderAchievements(){
      const ul = $('achList'); ul.innerHTML='';
      ACHIEVEMENTS.forEach(a=>{ const li=document.createElement('li'); li.textContent=a; ul.appendChild(li); });
    }

    // Subscribers (client-side only)
    function subscribe(){
      const email = $('emailSub').value.trim(); if(!email){ $('subscriberNote').textContent='Enter an email.'; return }
      const s = JSON.parse(localStorage.getItem(subsKey)||'[]');
      if(s.includes(email)){ $('subscriberNote').textContent='Already subscribed.'; return }
      s.push(email); localStorage.setItem(subsKey, JSON.stringify(s)); $('subscriberNote').textContent='Subscribed (saved locally).'; $('emailSub').value='';
    }

    // Contact (simulated)
    function sendContact(){
      const name = $('contactName').value.trim()||'Friend';
      const msg = $('contactMsg').value.trim();
      if(!msg){ alert('Write a message first.'); return }
      alert('Thanks '+name+'. Message saved locally.');
      $('contactName').value='';$('contactMsg').value='';
    }

    // Admin add story
    function openAdd(){ $('addModal').style.display='flex'; }
    function closeAdd(){ $('addModal').style.display='none'; }
    function saveStory(){
      const t=$('addTitle').value.trim(); const c=$('addCategory').value.trim()||'Short Story'; const ex=$('addExcerpt').value.trim(); const full=$('addFull').value.trim();
      if(!t||!full){ alert('Title and full text required.'); return }
      const arr = getStories(); const id = 's'+Date.now(); arr.unshift({id,title:t,category:c,excerpt:ex||full.slice(0,140),full,date:new Date().toISOString().slice(0,10)});
      saveStories(arr); renderAll(); closeAdd();
    }

    // small helpers
    function filterTag(tag){ const arr = getStories().filter(s=>s.category.toLowerCase().includes(tag.toLowerCase())); renderStoriesFiltered(arr); }
    function renderStoriesFiltered(arr){ const grid=$('storiesGrid'); grid.innerHTML=''; if(arr.length===0){grid.innerHTML='<div class="small">No stories</div>';return} arr.forEach(s=>{const el=document.createElement('div');el.className='story';el.innerHTML=`<div class="meta">${s.category} • <span style=\"color:var(--muted)\">${s.date}</span></div><h3>${s.title}</h3><p>${s.excerpt}</p>`;el.onclick=()=>showFull(s.id);grid.appendChild(el);}); }

    function scrollToSection(id){document.querySelector('#'+id).scrollIntoView({behavior:'smooth'});} 

    function renderAll(){ renderStories(); setFeatured(); renderFeedbackPreview(); renderAchievements(); }

    // initialize
    document.addEventListener('DOMContentLoaded', ()=>{
      $('year').textContent = new Date().getFullYear();
      document.getElementById('updatedAt').textContent = new Date().toLocaleDateString();
      renderAll();
      // show first story by default
      const stories = getStories(); if(stories.length) showFull(stories[0].id);
    });

  </script>
</body>
</html>
# Stories-by-Dolly-
