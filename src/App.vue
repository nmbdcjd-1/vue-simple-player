<script setup>
import { ref, computed, onMounted, onUnmounted } from 'vue'

const isPlaying = ref(false)
const currentTime = ref(0)
const duration = ref(0)
const volume = ref(0.8)
const currentTrackIndex = ref(0)
const audioPlayer = ref(null)
const isDragging = ref(false)

// Mock Playlist
const tracks = ref([
  {
    title: "Chill Lo-Fi Beats",
    artist: "Cat Vibes",
    cover: "https://images.unsplash.com/photo-1514888286974-6c03e2ca1dba?ixlib=rb-4.0.3&auto=format&fit=crop&w=300&q=80",
    url: "https://www.soundhelix.com/examples/mp3/SoundHelix-Song-1.mp3",
    isLocal: false
  },
  {
    title: "Midnight Meow",
    artist: "DJ AA",
    cover: "https://images.unsplash.com/photo-1573865526739-10659fec78a5?ixlib=rb-4.0.3&auto=format&fit=crop&w=300&q=80",
    url: "https://www.soundhelix.com/examples/mp3/SoundHelix-Song-2.mp3",
    isLocal: false
  },
  {
    title: "Purrfect Harmony",
    artist: "The Kittens",
    cover: "https://images.unsplash.com/photo-1495360019602-e05980bf549a?ixlib=rb-4.0.3&auto=format&fit=crop&w=300&q=80",
    url: "https://www.soundhelix.com/examples/mp3/SoundHelix-Song-3.mp3",
    isLocal: false
  }
])

const currentTrack = computed(() => tracks.value[currentTrackIndex.value])

// Format time (mm:ss)
const formatTime = (seconds) => {
  if (!seconds) return '0:00'
  const mins = Math.floor(seconds / 60)
  const secs = Math.floor(seconds % 60)
  return `${mins}:${secs < 10 ? '0' : ''}${secs}`
}

const togglePlay = () => {
  if (isPlaying.value) {
    audioPlayer.value.pause()
  } else {
    audioPlayer.value.play()
  }
  isPlaying.value = !isPlaying.value
}

const playTrack = (index) => {
  currentTrackIndex.value = index
  isPlaying.value = false
  setTimeout(() => {
    togglePlay()
  }, 100)
}

const nextTrack = () => {
  currentTrackIndex.value = (currentTrackIndex.value + 1) % tracks.value.length
  isPlaying.value = false
  setTimeout(() => {
    togglePlay()
  }, 100)
}

const prevTrack = () => {
  currentTrackIndex.value = (currentTrackIndex.value - 1 + tracks.value.length) % tracks.value.length
  isPlaying.value = false
  setTimeout(() => {
    togglePlay()
  }, 100)
}

const onTimeUpdate = () => {
  currentTime.value = audioPlayer.value.currentTime
}

const onLoadedMetadata = () => {
  duration.value = audioPlayer.value.duration
}

const onEnded = () => {
  nextTrack()
}

const seek = (e) => {
  const time = e.target.value
  audioPlayer.value.currentTime = time
  currentTime.value = time
}

const updateVolume = (e) => {
  audioPlayer.value.volume = e.target.value
  volume.value = e.target.value
}

// Drag and Drop Logic
const onDragOver = (e) => {
  e.preventDefault()
  isDragging.value = true
}

const onDragLeave = (e) => {
  e.preventDefault()
  isDragging.value = false
}

const onDrop = (e) => {
  e.preventDefault()
  isDragging.value = false
  
  const files = e.dataTransfer.files
  if (files.length > 0) {
    handleFiles(files)
  }
}

const handleFiles = (files) => {
  Array.from(files).forEach(file => {
    if (file.type.startsWith('audio/')) {
      const url = URL.createObjectURL(file)
      tracks.value.push({
        title: file.name.replace(/\.[^/.]+$/, ""),
        artist: "Local File",
        cover: "https://images.unsplash.com/photo-1470225620780-dba8ba36b745?ixlib=rb-4.0.3&auto=format&fit=crop&w=300&q=80", // Default cover
        url: url,
        isLocal: true
      })
    }
  })
}

const removeTrack = (index) => {
  if (tracks.value[index].isLocal) {
    URL.revokeObjectURL(tracks.value[index].url)
  }
  tracks.value.splice(index, 1)
  // Adjust index if needed
  if (currentTrackIndex.value >= tracks.value.length) {
    currentTrackIndex.value = 0
  }
}
</script>

<template>
  <div 
    class="app-container"
    @dragover="onDragOver" 
    @dragleave="onDragLeave" 
    @drop="onDrop"
  >
    <!-- Drag Overlay -->
    <div v-if="isDragging" class="drag-overlay">
      <div class="drop-message">
        <span class="icon">📂</span>
        <h2>Drop music here to add! 喵!</h2>
      </div>
    </div>

    <div class="glass-panel main-layout">
      
      <!-- Left: Player -->
      <div class="player-section">
        <div class="album-art" :class="{ 'playing': isPlaying }">
          <img :src="currentTrack?.cover" alt="Album Art" />
          <div class="vinyl-center"></div>
        </div>

        <div class="track-info">
          <h2>{{ currentTrack?.title || 'No Track' }}</h2>
          <p>{{ currentTrack?.artist || 'Unknown' }}</p>
        </div>

        <div class="progress-bar">
          <span>{{ formatTime(currentTime) }}</span>
          <input 
            type="range" 
            min="0" 
            :max="duration || 100" 
            :value="currentTime" 
            @input="seek"
            class="slider"
          >
          <span>{{ formatTime(duration) }}</span>
        </div>

        <div class="controls">
          <button @click="prevTrack" class="control-btn secondary">
            <svg viewBox="0 0 24 24" width="24" height="24"><path fill="currentColor" d="M6 6h2v12H6zm3.5 6l8.5 6V6z"/></svg>
          </button>
          
          <button @click="togglePlay" class="control-btn primary">
            <svg v-if="!isPlaying" viewBox="0 0 24 24" width="32" height="32"><path fill="currentColor" d="M8 5v14l11-7z"/></svg>
            <svg v-else viewBox="0 0 24 24" width="32" height="32"><path fill="currentColor" d="M6 19h4V5H6v14zm8-14v14h4V5h-4z"/></svg>
          </button>
          
          <button @click="nextTrack" class="control-btn secondary">
            <svg viewBox="0 0 24 24" width="24" height="24"><path fill="currentColor" d="M6 18l8.5-6L6 6v12zM16 6v12h2V6h-2z"/></svg>
          </button>
        </div>

        <div class="volume-control">
          <svg viewBox="0 0 24 24" width="20" height="20"><path fill="currentColor" d="M3 9v6h4l5 5V4L7 9H3zm13.5 3c0-1.77-1.02-3.29-2.5-4.03v8.05c1.48-.73 2.5-2.25 2.5-4.02zM14 3.23v2.06c2.89.86 5 3.54 5 6.71s-2.11 5.85-5 6.71v2.06c4.01-.91 7-4.49 7-8.77s-2.99-7.86-7-8.77z"/></svg>
          <input 
            type="range" 
            min="0" 
            max="1" 
            step="0.01" 
            :value="volume" 
            @input="updateVolume"
            class="slider volume-slider"
          >
        </div>
      </div>

      <!-- Right: Playlist -->
      <div class="playlist-section">
        <h3>Playlist 
          <span class="playlist-count">{{ tracks.length }} songs</span>
        </h3>
        <div class="playlist-scroll">
          <div 
            v-for="(track, index) in tracks" 
            :key="index"
            class="playlist-item"
            :class="{ 'active': index === currentTrackIndex }"
            @click="playTrack(index)"
          >
            <div class="item-cover">
              <img :src="track.cover" alt="cover">
            </div>
            <div class="item-info">
              <span class="item-title">{{ track.title }}</span>
              <span class="item-artist">{{ track.artist }}</span>
            </div>
            <div class="item-actions">
               <div v-if="index === currentTrackIndex && isPlaying" class="equalizer">
                 <div class="bar"></div><div class="bar"></div><div class="bar"></div>
               </div>
               <button v-if="track.isLocal" @click.stop="removeTrack(index)" class="remove-btn">×</button>
            </div>
          </div>
        </div>
        <div class="drop-hint">
          Drag & drop audio files here to add 喵~
        </div>
      </div>

    </div>

    <!-- Hidden Audio Element -->
    <audio 
      ref="audioPlayer" 
      :src="currentTrack?.url" 
      @timeupdate="onTimeUpdate" 
      @loadedmetadata="onLoadedMetadata"
      @ended="onEnded"
    ></audio>
  </div>
</template>

<style scoped>
@import url('https://fonts.googleapis.com/css2?family=Poppins:wght@300;500;700&display=swap');

/* Global Layout */
.app-container {
  display: flex;
  justify-content: center;
  align-items: center;
  min-height: 100vh;
  width: 100vw;
  background: linear-gradient(135deg, #f6d365 0%, #fda085 100%);
  font-family: 'Poppins', sans-serif;
  color: #333;
  position: relative;
  overflow: hidden;
  padding: 20px;
  box-sizing: border-box;
}

.drag-overlay {
  position: absolute;
  top: 0; left: 0; right: 0; bottom: 0;
  background: rgba(255, 255, 255, 0.8);
  z-index: 100;
  display: flex;
  justify-content: center;
  align-items: center;
  backdrop-filter: blur(5px);
  border: 4px dashed #fda085;
}

.drop-message {
  text-align: center;
  font-size: 2rem;
  color: #fda085;
  font-weight: bold;
}

.glass-panel {
  background: rgba(255, 255, 255, 0.25);
  box-shadow: 0 8px 32px 0 rgba(31, 38, 135, 0.37);
  backdrop-filter: blur(8px);
  -webkit-backdrop-filter: blur(8px);
  border-radius: 20px;
  border: 1px solid rgba(255, 255, 255, 0.18);
  display: flex;
  flex-direction: row; /* Side by side */
  width: 900px;
  max-width: 95vw;
  height: 500px;
  max-height: 90vh;
  overflow: hidden;
}

/* Sections */
.player-section {
  flex: 1;
  padding: 2rem;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  border-right: 1px solid rgba(255,255,255,0.2);
  min-width: 300px;
}

.playlist-section {
  flex: 1;
  padding: 1.5rem;
  background: rgba(255,255,255,0.1);
  display: flex;
  flex-direction: column;
  min-width: 300px;
}

/* Responsive: Stack on mobile */
@media (max-width: 768px) {
  .glass-panel {
    flex-direction: column;
    height: auto;
    overflow-y: auto;
  }
  .player-section {
    border-right: none;
    border-bottom: 1px solid rgba(255,255,255,0.2);
    padding: 1.5rem;
  }
}

/* Player Styles */
.album-art {
  width: 180px;
  height: 180px;
  margin-bottom: 1.5rem;
  border-radius: 50%;
  overflow: hidden;
  position: relative;
  box-shadow: 0 10px 20px rgba(0,0,0,0.2);
  transition: transform 0.5s ease;
  animation: spin 10s linear infinite;
  animation-play-state: paused;
}
.album-art.playing { animation-play-state: running; }
.album-art img { width: 100%; height: 100%; object-fit: cover; }

.vinyl-center {
  position: absolute;
  top: 50%; left: 50%;
  transform: translate(-50%, -50%);
  width: 30px; height: 30px;
  background: #333;
  border-radius: 50%;
  border: 2px solid white;
}

@keyframes spin { from { transform: rotate(0deg); } to { transform: rotate(360deg); } }

.track-info { text-align: center; }
.track-info h2 { font-size: 1.1rem; margin: 0 0 0.2rem; font-weight: 700; }
.track-info p { font-size: 0.9rem; color: #555; margin-bottom: 1rem; }

.progress-bar {
  width: 100%;
  display: flex;
  align-items: center;
  gap: 10px;
  margin-bottom: 1rem;
  font-size: 0.75rem;
}

.slider {
  -webkit-appearance: none;
  width: 100%;
  height: 4px;
  border-radius: 2px;
  background: rgba(255,255,255,0.5);
  outline: none;
  cursor: pointer;
}
.slider::-webkit-slider-thumb {
  -webkit-appearance: none;
  width: 12px; height: 12px;
  border-radius: 50%;
  background: #fff;
  box-shadow: 0 2px 5px rgba(0,0,0,0.2);
}

.controls {
  display: flex;
  justify-content: center;
  align-items: center;
  gap: 20px;
  margin-bottom: 1rem;
}
.control-btn {
  background: none; border: none; cursor: pointer; color: #333;
  display: flex; align-items: center; justify-content: center;
  transition: transform 0.1s;
}
.control-btn:active { transform: scale(0.9); }
.control-btn.primary {
  width: 50px; height: 50px;
  border-radius: 50%;
  background: #fff;
  box-shadow: 0 4px 10px rgba(0,0,0,0.1);
  color: #fda085;
}

.volume-control {
  display: flex;
  align-items: center;
  gap: 10px;
  width: 80%;
  color: #555;
}

/* Playlist Styles */
.playlist-section h3 {
  margin: 0 0 1rem;
  font-size: 1.1rem;
  display: flex;
  justify-content: space-between;
  align-items: baseline;
}
.playlist-count { font-size: 0.8rem; font-weight: normal; opacity: 0.7; }

.playlist-scroll {
  flex: 1;
  overflow-y: auto;
  padding-right: 5px;
}
/* Scrollbar styling */
.playlist-scroll::-webkit-scrollbar { width: 6px; }
.playlist-scroll::-webkit-scrollbar-thumb { background: rgba(0,0,0,0.1); border-radius: 3px; }

.playlist-item {
  display: flex;
  align-items: center;
  padding: 8px 10px;
  margin-bottom: 8px;
  background: rgba(255,255,255,0.4);
  border-radius: 10px;
  cursor: pointer;
  transition: background 0.2s, transform 0.1s;
}
.playlist-item:hover { background: rgba(255,255,255,0.6); }
.playlist-item.active { 
  background: rgba(255,255,255,0.9); 
  border-left: 4px solid #fda085;
}

.item-cover {
  width: 40px; height: 40px;
  border-radius: 6px;
  overflow: hidden;
  margin-right: 12px;
  flex-shrink: 0;
}
.item-cover img { width: 100%; height: 100%; object-fit: cover; }

.item-info { flex: 1; overflow: hidden; display: flex; flex-direction: column; }
.item-title { font-size: 0.9rem; font-weight: 500; white-space: nowrap; overflow: hidden; text-overflow: ellipsis; }
.item-artist { font-size: 0.75rem; color: #666; }

.item-actions {
  margin-left: 10px;
}

.remove-btn {
  background: none; border: none; color: #999; font-size: 1.2rem; cursor: pointer; padding: 0 5px;
}
.remove-btn:hover { color: #ff5555; }

.drop-hint {
  margin-top: 1rem;
  padding: 1rem;
  border: 2px dashed rgba(255,255,255,0.4);
  border-radius: 10px;
  text-align: center;
  font-size: 0.85rem;
  color: #666;
}

/* Equalizer Animation */
.equalizer {
  display: flex;
  gap: 2px;
  height: 12px;
  align-items: flex-end;
}
.bar {
  width: 3px;
  background: #fda085;
  animation: equalize 1s infinite;
}
.bar:nth-child(1) { animation-delay: 0.2s; height: 6px; }
.bar:nth-child(2) { animation-delay: 0.4s; height: 10px; }
.bar:nth-child(3) { animation-delay: 0.1s; height: 8px; }

@keyframes equalize {
  0% { height: 4px; }
  50% { height: 12px; }
  100% { height: 4px; }
}

</style>
