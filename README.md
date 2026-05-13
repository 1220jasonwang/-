[index.html](https://github.com/user-attachments/files/27684553/index.html)
# 个人网站1.0.1
个人网站制作过程
<!DOCTYPE html>
<html lang="zh-CN">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>AI训练师 - 个人网站</title>
  <style>
    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
    }

    :root {
      --bg-primary: #0a0a0f;
      --bg-secondary: #111118;
      --accent: #F97316;
      --accent-glow: rgba(249, 115, 22, 0.4);
      --text-primary: #ffffff;
      --text-secondary: #a0a0b0;
      --card-bg: #1a1a24;
    }

    html {
      scroll-behavior: smooth;
    }

    body {
      font-family: 'Inter', 'PingFang SC', sans-serif;
      background: var(--bg-primary);
      color: var(--text-primary);
      line-height: 1.6;
    }

    /* Navigation */
    nav {
      position: fixed;
      top: 0;
      left: 0;
      right: 0;
      z-index: 100;
      padding: 1.2rem 2rem;
      background: rgba(10, 10, 15, 0.85);
      backdrop-filter: blur(12px);
      border-bottom: 1px solid rgba(255,255,255,0.05);
      display: flex;
      justify-content: space-between;
      align-items: center;
    }

    .nav-logo {
      font-size: 1.2rem;
      font-weight: 700;
      color: var(--accent);
      text-decoration: none;
      letter-spacing: 1px;
    }

    .nav-links {
      display: flex;
      gap: 2.5rem;
    }

    .nav-links a {
      color: var(--text-secondary);
      text-decoration: none;
      font-size: 0.9rem;
      transition: color 0.3s;
    }

    .nav-links a:hover {
      color: var(--accent);
    }

    /* Hero Section */
    #hero {
      min-height: 100vh;
      display: flex;
      align-items: center;
      justify-content: center;
      position: relative;
      overflow: hidden;
    }

    #hero > div:first-child {
      position: absolute;
      top: 0;
      left: 0;
      width: 100%;
      height: 100%;
      z-index: 0;
    }

    .hero-content {
      position: relative;
      z-index: 10;
      text-align: center;
      padding: 0 2rem;
    }

    .hero-name {
      font-size: 3.5rem;
      font-weight: 800;
      margin-bottom: 1rem;
      background: linear-gradient(135deg, var(--text-primary), var(--accent));
      -webkit-background-clip: text;
      -webkit-text-fill-color: transparent;
      background-clip: text;
    }

    .hero-tagline {
      font-size: 1.3rem;
      color: var(--text-secondary);
      margin-bottom: 2.5rem;
      max-width: 500px;
      margin-left: auto;
      margin-right: auto;
    }

    .cta-button {
      display: inline-block;
      padding: 1rem 2.5rem;
      background: var(--accent);
      color: var(--bg-primary);
      text-decoration: none;
      font-weight: 600;
      border-radius: 8px;
      transition: all 0.3s;
      box-shadow: 0 0 30px var(--accent-glow);
    }

    .cta-button:hover {
      transform: translateY(-2px);
      box-shadow: 0 0 50px var(--accent-glow);
    }

    /* Section Styles */
    section {
      padding: 6rem 2rem;
      max-width: 1200px;
      margin: 0 auto;
    }

    .section-title {
      font-size: 2rem;
      font-weight: 700;
      margin-bottom: 3rem;
      text-align: center;
      position: relative;
    }

    .section-title::after {
      content: '';
      position: absolute;
      bottom: -10px;
      left: 50%;
      transform: translateX(-50%);
      width: 60px;
      height: 3px;
      background: var(--accent);
      border-radius: 2px;
    }

    /* Skills */
    #skills {
      background: var(--bg-secondary);
    }

    .skills-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
      gap: 1.5rem;
    }

    .skill-card {
      background: var(--card-bg);
      padding: 2rem;
      border-radius: 12px;
      border: 1px solid rgba(255,255,255,0.05);
      transition: all 0.3s;
    }

    .skill-card:hover {
      border-color: var(--accent);
      transform: translateY(-4px);
    }

    .skill-icon {
      font-size: 2rem;
      margin-bottom: 1rem;
    }

    .skill-name {
      font-size: 1.1rem;
      font-weight: 600;
      margin-bottom: 0.5rem;
    }

    .skill-desc {
      color: var(--text-secondary);
      font-size: 0.9rem;
    }

    /* Projects */
    .projects-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(320px, 1fr));
      gap: 2rem;
    }

    .project-card {
      background: var(--card-bg);
      border-radius: 12px;
      overflow: hidden;
      border: 1px solid rgba(255,255,255,0.05);
      transition: all 0.3s;
    }

    .project-card:hover {
      border-color: var(--accent);
      transform: translateY(-4px);
    }

    .project-image {
      width: 100%;
      height: 200px;
      background: linear-gradient(135deg, #1a1a2e, #16213e);
      display: flex;
      align-items: center;
      justify-content: center;
      font-size: 3rem;
    }

    .project-content {
      padding: 1.5rem;
    }

    .project-title {
      font-size: 1.2rem;
      font-weight: 600;
      margin-bottom: 0.5rem;
    }

    .project-desc {
      color: var(--text-secondary);
      font-size: 0.9rem;
      margin-bottom: 1rem;
    }

    .project-tags {
      display: flex;
      gap: 0.5rem;
      flex-wrap: wrap;
    }

    .project-tag {
      background: rgba(249, 115, 22, 0.15);
      color: var(--accent);
      padding: 0.25rem 0.75rem;
      border-radius: 20px;
      font-size: 0.8rem;
    }

    /* Contact */
    #contact {
      background: var(--bg-secondary);
    }

    .contact-container {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 3rem;
    }

    .contact-info {
      display: flex;
      flex-direction: column;
      gap: 1.5rem;
    }

    .contact-item {
      display: flex;
      align-items: center;
      gap: 1rem;
    }

    .contact-icon {
      width: 48px;
      height: 48px;
      background: var(--card-bg);
      border-radius: 12px;
      display: flex;
      align-items: center;
      justify-content: center;
      font-size: 1.5rem;
    }

    .contact-text {
      font-size: 0.95rem;
    }

    .contact-text a {
      color: var(--text-primary);
      text-decoration: none;
      transition: color 0.3s;
    }

    .contact-text a:hover {
      color: var(--accent);
    }

    .social-links {
      display: flex;
      gap: 1rem;
      margin-top: 1rem;
    }

    .social-link {
      width: 44px;
      height: 44px;
      background: var(--card-bg);
      border-radius: 10px;
      display: flex;
      align-items: center;
      justify-content: center;
      font-size: 1.2rem;
      text-decoration: none;
      transition: all 0.3s;
    }

    .social-link:hover {
      background: var(--accent);
      transform: translateY(-3px);
    }

    .contact-form {
      display: flex;
      flex-direction: column;
      gap: 1rem;
    }

    .form-group {
      display: flex;
      flex-direction: column;
      gap: 0.5rem;
    }

    .form-group input,
    .form-group textarea {
      background: var(--card-bg);
      border: 1px solid rgba(255,255,255,0.1);
      border-radius: 8px;
      padding: 1rem;
      color: var(--text-primary);
      font-size: 1rem;
      font-family: inherit;
      transition: border-color 0.3s;
    }

    .form-group input:focus,
    .form-group textarea:focus {
      outline: none;
      border-color: var(--accent);
    }

    .form-group textarea {
      min-height: 120px;
      resize: vertical;
    }

    .submit-btn {
      background: var(--accent);
      color: var(--bg-primary);
      border: none;
      padding: 1rem;
      border-radius: 8px;
      font-size: 1rem;
      font-weight: 600;
      cursor: pointer;
      transition: all 0.3s;
    }

    .submit-btn:hover {
      box-shadow: 0 0 30px var(--accent-glow);
      transform: translateY(-2px);
    }

    /* Responsive */
    @media (max-width: 768px) {
      .nav-links {
        display: none;
      }

      .hero-name {
        font-size: 2.5rem;
      }

      .contact-container {
        grid-template-columns: 1fr;
      }
    }
  </style>
</head>
<body>

  <!-- Navigation -->
  <nav>
    <a href="#" class="nav-logo">AI TRAINER</a>
    <div class="nav-links">
      <a href="#skills">技能</a>
      <a href="#projects">作品</a>
      <a href="#contact">联系</a>
    </div>
  </nav>

  <!-- Hero Section -->
  <section id="hero">
    <div id="antigravity-container"></div>
    <div class="hero-content">
      <h1 class="hero-name">你的名字</h1>
      <p class="hero-tagline">赋能AI模型，让机器更懂人心 | 专注于模型训练与优化</p>
      <a href="#contact" class="cta-button">获取联系方式</a>
    </div>
  </section>

  <!-- Skills Section -->
  <section id="skills">
    <h2 class="section-title">专业技能</h2>
    <div class="skills-grid">
      <div class="skill-card">
        <div class="skill-icon">🧠</div>
        <div class="skill-name">模型训练</div>
        <div class="skill-desc">熟悉主流深度学习框架，精通NLP/CV模型微调与优化</div>
      </div>
      <div class="skill-card">
        <div class="skill-icon">📊</div>
        <div class="skill-name">数据工程</div>
        <div class="skill-desc">数据清洗、标注、清洗 pipeline 构建，提升数据质量</div>
      </div>
      <div class="skill-card">
        <div class="skill-icon">⚡</div>
        <div class="skill-name">性能优化</div>
        <div class="skill-desc">模型压缩、量化、蒸馏，降低延迟提升推理效率</div>
      </div>
      <div class="skill-card">
        <div class="skill-icon">🎯</div>
        <div class="skill-name">效果评估</div>
        <div class="skill-desc">建立评估体系，A/B测试，持续监控模型表现</div>
      </div>
    </div>
  </section>

  <!-- Projects Section -->
  <section id="projects">
    <h2 class="section-title">项目作品</h2>
    <div class="projects-grid">
      <div class="project-card">
        <div class="project-image">🤖</div>
        <div class="project-content">
          <h3 class="project-title">智能对话系统</h3>
          <p class="project-desc">基于大语言模型的客服机器人，支持多轮对话与意图识别</p>
          <div class="project-tags">
            <span class="project-tag">LLM</span>
            <span class="project-tag">RAG</span>
            <span class="project-tag">LangChain</span>
          </div>
        </div>
      </div>
      <div class="project-card">
        <div class="project-image">🔍</div>
        <div class="project-content">
          <h3 class="project-title">语义搜索优化</h3>
          <p class="project-desc">向量检索+关键词混合搜索，召回率提升40%</p>
          <div class="project-tags">
            <span class="project-tag">Embedding</span>
            <span class="project-tag">Milvus</span>
            <span class="project-tag">Recall</span>
          </div>
        </div>
      </div>
      <div class="project-card">
        <div class="project-image">📝</div>
        <div class="project-content">
          <h3 class="project-title">文本分类平台</h3>
          <p class="project-desc">自动化文本分类训练平台，零代码定制业务分类器</p>
          <div class="project-tags">
            <span class="project-tag">BERT</span>
            <span class="project-tag">Fine-tune</span>
            <span class="project-tag">UI</span>
          </div>
        </div>
      </div>
    </div>
  </section>

  <!-- Contact Section -->
  <section id="contact">
    <h2 class="section-title">联系我</h2>
    <div class="contact-container">
      <div class="contact-info">
        <div class="contact-item">
          <div class="contact-icon">📧</div>
          <div class="contact-text">
            <div style="color: var(--text-secondary); font-size: 0.85rem;">邮箱</div>
            <a href="mailto:your@email.com">your@email.com</a>
          </div>
        </div>
        <div class="contact-item">
          <div class="contact-icon">📍</div>
          <div class="contact-text">
            <div style="color: var(--text-secondary); font-size: 0.85rem;">所在地</div>
            <div>上海</div>
          </div>
        </div>
        <div class="social-links">
          <a href="https://github.com/yourname" target="_blank" class="social-link" title="GitHub">
            <svg width="20" height="20" viewBox="0 0 24 24" fill="currentColor"><path d="M12 0c-6.626 0-12 5.373-12 12 0 5.302 3.438 9.8 8.207 11.387.599.111.793-.261.793-.577v-2.234c-3.338.726-4.033-1.416-4.033-1.416-.546-1.387-1.333-1.756-1.333-1.756-1.089-.745.083-.729.083-.729 1.205.084 1.839 1.237 1.839 1.237 1.07 1.834 2.807 1.304 3.492.997.107-.775.418-1.305.762-1.604-2.665-.305-5.467-1.334-5.467-5.931 0-1.311.469-2.381 1.236-3.221-.124-.303-.535-1.524.117-3.176 0 0 1.008-.322 3.301 1.23.957-.266 1.983-.399 3.003-.404 1.02.005 2.047.138 3.003.404 2.291-1.552 3.297-1.23 3.297-1.23.653 1.653.242 2.874.118 3.176.77.84 1.235 1.911 1.235 3.221 0 4.609-2.807 5.624-5.479 5.921.43.372.823 1.102.823 2.222v3.293c0 .319.192.694.801.576 4.765-1.589 8.199-6.086 8.199-11.386 0-6.627-5.373-12-12-12z"/></svg>
          </a>
          <a href="https://www.xiaohongshu.com/user/profile/yourid" target="_blank" class="social-link" title="小红书">
            <svg width="20" height="20" viewBox="0 0 24 24" fill="currentColor"><path d="M12 2C6.48 2 2 6.48 2 12s4.48 10 10 10 10-4.48 10-10S17.52 2 12 2zm0 3c1.66 0 3 1.34 3 3s-1.34 3-3 3-3-1.34-3-3 1.34-3 3-3zm0 14.2c-2.5 0-4.71-1.28-6-3.22.03-1.99 4-3.08 6-3.08 1.99 0 5.97 1.09 6 3.08-1.29 1.94-3.5 3.22-6 3.22z"/></svg>
          </a>
        </div>
      </div>
      <form class="contact-form" onsubmit="handleSubmit(event)">
        <div class="form-group">
          <input type="text" placeholder="姓名" required>
        </div>
        <div class="form-group">
          <input type="email" placeholder="邮箱" required>
        </div>
        <div class="form-group">
          <textarea placeholder="留言内容..." required></textarea>
        </div>
        <button type="submit" class="submit-btn">发送消息</button>
      </form>
    </div>
  </section>

  <script src="https://unpkg.com/react@18/umd/react.production.min.js"></script>
  <script src="https://unpkg.com/react-dom@18/umd/react-dom.production.min.js"></script>
  <script src="https://unpkg.com/antigravity@latest"></script>

  <script>
    const { useState, useEffect, useRef } = React;

    // Antigravity component wrapper
    function AntigravityHero() {
      const containerRef = useRef(null);

      useEffect(() => {
        if (containerRef.current && window.Antigravity) {
          const root = ReactDOM.createRoot(containerRef.current);
          root.render(React.createElement(window.Antigravity, {
            count: 550,
            magnetRadius: 15,
            ringRadius: 6,
            waveSpeed: 0.5,
            waveAmplitude: 1.5,
            particleSize: 1.5,
            lerpSpeed: 0.1,
            color: "#F97316",
            autoAnimate: true,
            particleVariance: 1,
            rotationSpeed: 0.8,
            depthFactor: 1.1,
            pulseSpeed: 3.2,
            particleShape: "sphere",
            fieldStrength: 9
          }));
        }
      }, []);

      return null;
    }

    // Initialize Antigravity
    document.addEventListener('DOMContentLoaded', function() {
      const container = document.getElementById('antigravity-container');
      if (container && window.Antigravity) {
        const root = ReactDOM.createRoot(container);
        root.render(React.createElement(window.Antigravity, {
          count: 550,
          magnetRadius: 15,
          ringRadius: 6,
          waveSpeed: 0.5,
          waveAmplitude: 1.5,
          particleSize: 1.5,
          lerpSpeed: 0.1,
          color: "#F97316",
          autoAnimate: true,
          particleVariance: 1,
          rotationSpeed: 0.8,
          depthFactor: 1.1,
          pulseSpeed: 3.2,
          particleShape: "sphere",
          fieldStrength: 9
        }));
      }
    });

    // Form handler
    function handleSubmit(e) {
      e.preventDefault();
      alert('感谢您的留言！我会尽快回复您。');
      e.target.reset();
    }
  </script>
</body>
</html>
