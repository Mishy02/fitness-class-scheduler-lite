<!-- src/App.vue -->
<template>
  <div class="app">
    <div class="container">
      <!-- Header -->
      <header class="header">
        <h1>🏋️ FlexZone Fitness</h1>
        <div class="stats">
          <span>Classes: {{ totalSessions }}</span>
          <span v-if="nextSession">Next: {{ nextSession.name }}</span>
        </div>
      </header>

      <!-- Main Content -->
      <main>
        <!-- Add Class Form -->
        <section class="form-section">
          <h2>➕ Add New Class</h2>
          <form @submit.prevent="addSession" class="form">
            <div class="form-group">
              <input v-model="newSession.name" placeholder="Class Name" required />
              <input v-model="newSession.coach" placeholder="Coach" required />
            </div>
            <div class="form-group">
              <input type="date" v-model="newSession.date" required />
              <input type="time" v-model="newSession.time" required />
              <input type="number" v-model.number="newSession.capacity" placeholder="Capacity" min="1" max="50" required />
            </div>
            <button type="submit">Add Class</button>
          </form>
        </section>

        <!-- Classes List -->
        <section class="list-section">
          <div class="list-header">
            <h2>📅 Scheduled Classes</h2>
            <input v-model="searchQuery" placeholder="Search..." />
          </div>

          <!-- Empty State -->
          <div v-if="filteredSessions.length === 0" class="empty-state">
            <p>No classes scheduled yet!</p>
          </div>

          <!-- Sessions List -->
          <div v-else class="sessions">
            <div v-for="session in filteredSessions" :key="session.id" class="session-card">
              <div class="session-info">
                <h3>{{ session.name }}</h3>
                <p>👨‍🏫 {{ session.coach }}</p>
                <p>📅 {{ formatDate(session.date) }} ⏰ {{ session.time }}</p>
                <p>👥 Capacity: {{ session.capacity }}</p>
              </div>
              <button @click="deleteSession(session.id)" class="delete-btn">🗑️</button>
            </div>
          </div>
        </section>
      </main>
    </div>
  </div>
</template>

<script>
export default {
  name: 'App',
  data() {
    return {
      newSession: {
        name: '',
        coach: '',
        date: '',
        time: '',
        capacity: null
      },
      sessions: [],
      searchQuery: '',
      nextId: 1
    }
  },
  computed: {
    totalSessions() {
      return this.sessions.length
    },
    filteredSessions() {
      if (!this.searchQuery.trim()) {
        return this.sessions.sort((a, b) => new Date(a.date) - new Date(b.date))
      }
      const query = this.searchQuery.toLowerCase()
      return this.sessions.filter(session => 
        session.name.toLowerCase().includes(query) || 
        session.coach.toLowerCase().includes(query)
      )
    },
    nextSession() {
      const now = new Date()
      const upcoming = this.sessions
        .filter(session => new Date(session.date) >= now)
        .sort((a, b) => new Date(a.date) - new Date(b.date))
      return upcoming[0] || null
    }
  },
  mounted() {
    this.loadSessions()
  },
  methods: {
    addSession() {
      // Basic validation
      if (!this.newSession.name || !this.newSession.coach || !this.newSession.date || !this.newSession.time || !this.newSession.capacity) {
        alert('Please fill all fields')
        return
      }

      this.sessions.push({
        id: this.nextId++,
        ...this.newSession
      })

      // Reset form
      this.newSession = { name: '', coach: '', date: '', time: '', capacity: null }
      
      this.saveSessions()
    },
    
    deleteSession(id) {
      this.sessions = this.sessions.filter(session => session.id !== id)
      this.saveSessions()
    },
    
    saveSessions() {
      localStorage.setItem('fitnessSessions', JSON.stringify(this.sessions))
      localStorage.setItem('nextId', this.nextId.toString())
    },
    
    loadSessions() {
      const saved = localStorage.getItem('fitnessSessions')
      const savedId = localStorage.getItem('nextId')
      
      if (saved) this.sessions = JSON.parse(saved)
      if (savedId) this.nextId = parseInt(savedId)
    },
    
    formatDate(dateString) {
      return new Date(dateString).toLocaleDateString('en-US', { 
        month: 'short', 
        day: 'numeric',
        year: 'numeric'
      })
    }
  }
}
</script>

<style>
/* Base Styles */
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

body {
  font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Oxygen, Ubuntu, sans-serif;
  background: #0f0f23;
  color: #fff;
  min-height: 100vh;
}

.app {
  padding: 20px;
  max-width: 800px;
  margin: 0 auto;
}

/* Header */
.header {
  background: linear-gradient(135deg, #7b2cbf 0%, #4a148c 100%);
  padding: 20px;
  border-radius: 12px;
  margin-bottom: 30px;
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.header h1 {
  font-size: 1.8rem;
  font-weight: 600;
}

.stats {
  display: flex;
  flex-direction: column;
  gap: 8px;
  font-size: 0.9rem;
  color: #e0aaff;
}

/* Form */
.form-section, .list-section {
  background: #1a1a2e;
  padding: 20px;
  border-radius: 12px;
  margin-bottom: 20px;
}

h2 {
  color: #e0aaff;
  margin-bottom: 20px;
  font-size: 1.3rem;
}

.form {
  display: flex;
  flex-direction: column;
  gap: 15px;
}

.form-group {
  display: flex;
  gap: 10px;
  flex-wrap: wrap;
}

.form-group input {
  flex: 1;
  min-width: 150px;
  padding: 12px;
  background: #2d2d44;
  border: 2px solid #444;
  border-radius: 8px;
  color: #fff;
  font-size: 1rem;
}

.form-group input:focus {
  outline: none;
  border-color: #7b2cbf;
}

button {
  padding: 12px 24px;
  background: #7b2cbf;
  color: white;
  border: none;
  border-radius: 8px;
  font-size: 1rem;
  font-weight: 600;
  cursor: pointer;
  transition: all 0.3s ease;
}

button:hover {
  background: #9d4edd;
  transform: translateY(-2px);
}

/* List Section */
.list-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 20px;
  flex-wrap: wrap;
  gap: 15px;
}

.list-header input {
  padding: 10px 15px;
  background: #2d2d44;
  border: 2px solid #444;
  border-radius: 8px;
  color: #fff;
  min-width: 200px;
}

/* Sessions */
.empty-state {
  text-align: center;
  padding: 40px;
  color: #888;
  font-size: 1.1rem;
}

.sessions {
  display: flex;
  flex-direction: column;
  gap: 15px;
}

.session-card {
  background: #2d2d44;
  padding: 15px;
  border-radius: 8px;
  display: flex;
  justify-content: space-between;
  align-items: start;
  border-left: 4px solid #7b2cbf;
}

.session-info h3 {
  color: #e0aaff;
  margin-bottom: 8px;
}

.session-info p {
  color: #ccc;
  margin: 4px 0;
  font-size: 0.9rem;
}

.delete-btn {
  background: #dc3545;
  padding: 8px 16px;
  font-size: 0.9rem;
}

.delete-btn:hover {
  background: #e35d6a;
}

/* Responsive */
@media (max-width: 600px) {
  .header {
    flex-direction: column;
    gap: 15px;
    text-align: center;
  }
  
  .form-group {
    flex-direction: column;
  }
  
  .form-group input {
    min-width: 100%;
  }
  
  .list-header {
    flex-direction: column;
    align-items: stretch;
  }
  
  .list-header input {
    min-width: 100%;
  }
}
</style>