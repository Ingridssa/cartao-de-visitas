<script setup lang="ts">
import { ref } from 'vue'

// Interfaces de Tipagem
interface Experience {
  role: string;
  company: string;
  period: string;
  description: string;
}

interface Contacts {
  github: string;
  linkedin: string;
  email: string;
}

interface Profile {
  name: string;
  title: string;
  bio: string;
  location: string;
  avatar: string;
  skills: string[];
  experiences: Experience[];
  contacts: Contacts;
}

// Dados Pessoais e Profissionais Tipados
const profile = ref<Profile>({
  name: 'Ingrid Soares',
  title: 'Desenvolvedor Front-end & UI/UX',
  bio: 'Apaixonada por criar interfaces intuitivas, aplicações web dinâmicas e experiências visuais marcantes.',
  location: 'Brasil',
  avatar: 'https://api.dicebear.com/7.x/bottts/svg?seed=Luis',
  skills: [
    'Vue.js', 
    'TypeScript',
    'React Native', 
    'JavaScript', 
    'HTML5 / CSS3', 
    'UI/UX Design', 
    'Figma', 
    'Git / GitHub'
  ],
  experiences: [
    {
      role: 'Desenvolvimento Front-end & Mobile',
      company: 'Projetos Pessoais / Freelance',
      period: '2025 - Presente',
      description: 'Criação de aplicações web interativas e prototipagem de telas no Figma.'
    },
    {
      role: 'Consultoria de Vendas & Atendimento',
      company: 'Setor de Telecomunicações',
      period: 'Experiência Profissional',
      description: 'Comunicação direta com clientes corporativos, negociação e resolução de problemas.'
    }
  ],
  contacts: {
    github: 'https://github.com/Ingridssa',
    linkedin: 'https://linkedin.com/in/ingrid-soares-a15135265',
    email: 'ingridsoaress765@gmail.com'
  }
})

// Controle de Aba Ativa restrito aos valores aceitos
type TabType = 'skills' | 'experience' | 'contact'
const activeTab = ref<TabType>('skills')

const isDarkTheme = ref<boolean>(true)

function toggleTheme(): void {
  isDarkTheme.value = !isDarkTheme.value
}
</script>

<template>
  <div :class="['card-container', isDarkTheme ? 'dark' : 'light']">
    <header class="card-header">
      <button class="theme-btn" @click="toggleTheme">
        {{ isDarkTheme ? '☀️ Modo Claro' : '🌙 Modo Escuro' }}
      </button>
      <img :src="profile.avatar" alt="Foto de perfil" class="avatar" />
      <h1>{{ profile.name }}</h1>
      <p class="subtitle">{{ profile.title }}</p>
      <p class="location">📍 {{ profile.location }}</p>
      <p class="bio">{{ profile.bio }}</p>
    </header>

    <!-- Navegação Interativa -->
    <nav class="tabs">
      <button 
        :class="{ active: activeTab === 'skills' }" 
        @click="activeTab = 'skills'">
        Habilidades
      </button>
      <button 
        :class="{ active: activeTab === 'experience' }" 
        @click="activeTab = 'experience'">
        Trajetória
      </button>
      <button 
        :class="{ active: activeTab === 'contact' }" 
        @click="activeTab = 'contact'">
        Contato
      </button>
    </nav>

    <!-- Conteúdo Dinâmico -->
    <section class="tab-content">
      <!-- Tab Habilidades -->
      <div v-if="activeTab === 'skills'" class="skills-grid">
        <span v-for="(skill, index) in profile.skills" :key="index" class="badge">
          {{ skill }}
        </span>
      </div>

      <!-- Tab Experiência -->
      <div v-else-if="activeTab === 'experience'" class="timeline">
        <div v-for="(exp, index) in profile.experiences" :key="index" class="timeline-item">
          <h3>{{ exp.role }}</h3>
          <p class="company"><strong>{{ exp.company }}</strong> • <span>{{ exp.period }}</span></p>
          <p>{{ exp.description }}</p>
        </div>
      </div>

      <!-- Tab Contato -->
      <div v-else-if="activeTab === 'contact'" class="contacts">
        <a :href="profile.contacts.github" target="_blank" rel="noopener" class="contact-link">GitHub</a>
        <a :href="profile.contacts.linkedin" target="_blank" rel="noopener" class="contact-link">LinkedIn</a>
        <a :href="'mailto:' + profile.contacts.email" class="contact-link">E-mail</a>
      </div>
    </section>
  </div>
</template>

<style scoped>
/* Estilos Gerais */
.card-container {
  max-width: 500px;
  margin: 40px auto;
  padding: 30px;
  border-radius: 16px;
  box-shadow: 0 10px 30px rgba(0, 0, 0, 0.2);
  font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
  transition: all 0.3s ease;
}

/* Temas */
.card-container.dark {
  background-color: #1e1e2e;
  color: #cdd6f4;
}

.card-container.light {
  background-color: #ffffff;
  color: #313244;
}

/* Header */
.card-header {
  text-align: center;
  position: relative;
}

.theme-btn {
  position: absolute;
  top: 0;
  right: 0;
  background: transparent;
  border: 1px solid currentColor;
  color: inherit;
  padding: 6px 12px;
  border-radius: 20px;
  cursor: pointer;
  font-size: 0.8rem;
}

.avatar {
  width: 110px;
  height: 110px;
  border-radius: 50%;
  border: 3px solid #89b4fa;
  margin-bottom: 12px;
}

h1 {
  margin: 0;
  font-size: 1.8rem;
}

.subtitle {
  color: #89b4fa;
  font-weight: 600;
  margin: 4px 0;
}

.location {
  font-size: 0.85rem;
  opacity: 0.8;
  margin-bottom: 12px;
}

.bio {
  font-size: 0.95rem;
  line-height: 1.4;
  margin-bottom: 24px;
}

/* Tabs */
.tabs {
  display: flex;
  justify-content: space-around;
  border-bottom: 2px solid rgba(255, 255, 255, 0.1);
  margin-bottom: 20px;
}

.tabs button {
  background: none;
  border: none;
  color: inherit;
  padding: 10px 16px;
  cursor: pointer;
  font-size: 0.95rem;
  opacity: 0.6;
  border-bottom: 2px solid transparent;
  transition: all 0.2s;
}

.tabs button.active {
  opacity: 1;
  border-bottom-color: #89b4fa;
  font-weight: bold;
}

/* Conteúdo */
.skills-grid {
  display: flex;
  flex-wrap: wrap;
  gap: 8px;
  justify-content: center;
}

.badge {
  background-color: rgba(137, 180, 250, 0.15);
  color: #89b4fa;
  padding: 6px 14px;
  border-radius: 12px;
  font-size: 0.85rem;
  font-weight: 500;
}

.timeline-item {
  margin-bottom: 16px;
  padding-left: 12px;
  border-left: 2px solid #89b4fa;
}

.timeline-item h3 {
  margin: 0;
  font-size: 1.05rem;
}

.company {
  font-size: 0.85rem;
  margin: 4px 0;
  opacity: 0.8;
}

.contacts {
  display: flex;
  flex-direction: column;
  gap: 10px;
}

.contact-link {
  display: block;
  text-align: center;
  background-color: #89b4fa;
  color: #11111b;
  padding: 10px;
  border-radius: 8px;
  text-decoration: none;
  font-weight: bold;
  transition: opacity 0.2s;
}

.contact-link:hover {
  opacity: 0.9;
}
</style>