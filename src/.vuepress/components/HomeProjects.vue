<script setup>
const projects = [
  {
    name: "SKIP",
    category: "Android 应用",
    description: "基于 Android 无障碍服务的自动跳过开屏广告 App",
    image: "/assets/image/skip-docs/skip-icon.png",
    link: "https://skip.guoxicheng.top",
    source: "https://github.com/GuoXiCheng/SKIP",
    badges: [
      { url: "https://img.shields.io/github/stars/GuoXiCheng/SKIP", alt: "SKIP GitHub Star 数" },
      { url: "https://img.shields.io/github/languages/top/GuoXiCheng/SKIP?cacheSeconds=300", alt: "SKIP 仓库主要语言" },
    ],
  },
  {
    name: "微信搜一搜：小诚养基",
    category: "微信小程序",
    description: "指数基金历史净值分位查询、当日预估收益展示",
    image: "/assets/image/mini-program.png",
    link: "https://fund.guoxicheng.top/",
    badges: [
      {
        url: "https://img.shields.io/badge/WeChat-Mini%20Program-07C160?logo=wechat&logoColor=white",
        alt: "微信小程序",
      },
      {
        url: "https://img.shields.io/badge/Framework-uni--app-2B9939",
        alt: "Framework: uni-app",
        logo: "https://qiniu-web-assets.dcloud.net.cn/unidoc/zh/icon.png",
        label: "Framework",
        value: "uni-app",
      },
    ],
  },
  {
    name: "我的书架",
    category: "阅读与思考",
    description: "我的读书笔记和推荐书单",
    image: "/assets/image/book-shelf.png",
    link: "https://book.guoxicheng.top/",
    source: "https://github.com/GuoXiCheng/book",
    badges: [
      { url: "https://img.shields.io/github/stars/GuoXiCheng/book", alt: "GitHub Star 数" },
      {
        url: "https://img.shields.io/github/languages/top/GuoXiCheng/book?cacheSeconds=300",
        alt: "仓库主要语言",
      },
    ],
  },
  {
    name: "Knowledge Graph",
    category: "知识与文档",
    description: "个人知识库",
    image: "/assets/image/js-fullstack-icon.png",
    link: "https://knowledge.guoxicheng.top",
    source: "https://github.com/GuoXiCheng/knowledge",
    badges: [
      { url: "https://img.shields.io/github/stars/GuoXiCheng/knowledge", alt: "GitHub Star 数" },
      {
        url: "https://img.shields.io/github/languages/top/GuoXiCheng/knowledge?cacheSeconds=300",
        alt: "知识图谱 仓库主要语言",
      },
    ],
  },
  {
    name: "TinyCRUD",
    category: "开源工具",
    description: "基于 Issue API 的轻量级数据存储库",
    image: "/assets/image/tiny-crud-docs/tiny-crud-icon.png",
    link: "https://tinycrud.guoxicheng.top/",
    source: "https://github.com/GuoXiCheng/TinyCRUD",
    badges: [
      { url: "https://img.shields.io/github/stars/GuoXiCheng/TinyCRUD", alt: "TinyCRUD GitHub Star 数" },
      {
        url: "https://img.shields.io/github/languages/top/GuoXiCheng/TinyCRUD?cacheSeconds=300",
        alt: "TinyCRUD 仓库主要语言",
      },
    ],
  },
];
</script>

<template>
  <section id="home-projects" class="home-projects" aria-labelledby="projects-title">
    <div class="projects-heading">
      <div>
        <p class="eyebrow">SELECTED WORKS</p>
        <h2 id="projects-title">作品与项目</h2>
        <p class="section-description">一些关于代码、工具和阅读的记录。</p>
      </div>
      <span class="project-count">{{ String(projects.length).padStart(2, "0") }} / PROJECTS</span>
    </div>

    <div class="project-grid">
      <article v-for="project in projects" :key="project.name" class="project-card">
        <div class="card-top">
          <span class="project-category">{{ project.category }}</span>
          <img :src="project.image" alt="" class="project-image" loading="lazy" />
        </div>
        <h3>{{ project.name }}</h3>
        <p class="project-description">{{ project.description }}</p>
        <div v-if="project.badges" class="project-badges">
          <template v-for="badge in project.badges" :key="badge.url">
            <span v-if="badge.logo" class="badge-with-logo" role="img" :aria-label="badge.alt">
              <span class="badge-label"><img :src="badge.logo" alt="" loading="lazy" />{{ badge.label }}</span>
              <span class="badge-value">{{ badge.value }}</span>
            </span>
            <img v-else :src="badge.url" :alt="badge.alt" loading="lazy" />
          </template>
        </div>
        <div class="project-links">
          <a :href="project.link" target="_blank" rel="noopener noreferrer"> 访问项目 </a>
          <a v-if="project.source" :href="project.source" target="_blank" rel="noopener noreferrer"> GitHub </a>
        </div>
      </article>
    </div>
  </section>
</template>

<style scoped>
.home-projects {
  padding: calc(var(--navbar-height) + 2rem) 0 4rem;
}

.projects-heading {
  display: flex;
  justify-content: space-between;
  align-items: end;
  gap: 1.5rem;
  margin-bottom: 2rem;
}

.eyebrow,
.project-count {
  color: var(--theme-color);
  font-size: 0.72rem;
  font-weight: 700;
  letter-spacing: 0.14em;
}

.home-projects h2 {
  margin: 0.45rem 0;
  padding: 0;
  border: 0;
  font-size: clamp(1.7rem, 3vw, 2.25rem);
}

.section-description {
  margin: 0;
  color: var(--text-color-light);
}

.project-count {
  white-space: nowrap;
}

.project-grid {
  display: grid;
  grid-template-columns: repeat(3, minmax(0, 1fr));
  gap: 1rem;
}

.project-card {
  display: flex;
  flex-direction: column;
  min-width: 0;
  padding: 1.5rem;
  border: 1px solid var(--vp-c-border);
  border-radius: 1rem;
  background: var(--bg-color);
  transition:
    border-color 0.2s ease,
    transform 0.2s ease;
}

.project-card:hover {
  transform: translateY(-4px);
  border-color: var(--theme-color);
}

.card-top {
  display: flex;
  align-items: flex-start;
  justify-content: space-between;
  gap: 1rem;
  min-height: 4.5rem;
}

.project-category {
  color: var(--theme-color);
  font-size: 0.78rem;
  font-weight: 600;
}

.project-image {
  width: 3.5rem;
  height: 3.5rem;
  border-radius: 0.75rem;
  object-fit: contain;
}

.home-projects h3 {
  margin: 1rem 0 0.5rem;
  font-size: 1.2rem;
}

.project-description {
  flex: 1;
  margin: 0 0 1.5rem;
  color: var(--text-color-light);
  font-size: 0.9rem;
  line-height: 1.7;
}

.project-badges {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  gap: 0.4rem;
  margin-bottom: 1rem;
}

.project-badges img {
  max-width: 100%;
}

.badge-with-logo {
  display: inline-flex;
  overflow: hidden;
  height: 20px;
  border-radius: 3px;
  color: #fff;
  font:
    11px Verdana,
    Geneva,
    sans-serif;
}

.badge-label,
.badge-value {
  display: inline-flex;
  align-items: center;
  padding: 0 5px;
}

.badge-label {
  gap: 4px;
  background: #555;
}

.badge-label img {
  width: 14px;
  height: 14px;
}

.badge-value {
  background: #2b9939;
}

.project-links {
  display: flex;
  flex-wrap: wrap;
  gap: 1rem;
  padding-top: 1rem;
  border-top: 1px solid var(--vp-c-border);
  font-size: 0.85rem;
  font-weight: 600;
}

@media (max-width: 900px) {
  .project-grid {
    grid-template-columns: repeat(2, minmax(0, 1fr));
  }
}

@media (max-width: 560px) {
  .projects-heading {
    align-items: flex-start;
    flex-direction: column;
    gap: 0.75rem;
  }

  .project-grid {
    grid-template-columns: 1fr;
  }
}

@media (prefers-reduced-motion: reduce) {
  .project-card {
    transition: none;
  }

  .project-card:hover {
    transform: none;
  }
}
</style>
