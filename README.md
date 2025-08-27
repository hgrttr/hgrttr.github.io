<!DOCTYPE html>
<html>
<head>
  <meta charset="utf-8" name="viewport" content="width=device-width, initial-scale=1, maximum-scale=1, user-scalable=no">
  <title>❤你好❤</title>
  <style>
    /* 基础缩放样式 */
    .zoom-container {
      display: inline-block;
      overflow: hidden;
      margin-bottom: 20px;
      animation: slideIn 1s ease-out;
    }
    
    .scalable-image {
      transition: transform 0.3s ease;
      cursor: pointer;
      max-width: 100%;
      height: auto;
      animation: imageFade 1.5s ease;
    }
    
    /* 鼠标悬停放大效果 */
    .scalable-image:hover {
      transform: scale(1.05);
    }
    
    /* 缩放控制按钮 */
    .zoom-controls {
      margin: 10px 0;
      text-align: center;
      animation: fadeIn 2s ease;
    }
    
    .zoom-btn {
      background: #eee;
      border: 1px solid #ccc;
      padding: 5px 10px;
      margin: 0 5px;
      cursor: pointer;
      border-radius: 3px;
      transition: all 0.3s ease;
    }
    
    .zoom-btn:hover {
      background: #f0f0f0;
      transform: translateY(-2px);
    }
    
    /* 枫叶动画 */
    @keyframes fall {
      0% { transform: translateY(-100px) rotate(0deg); }
      100% { transform: translateY(100vh) rotate(360deg); }
    }

    .leaf {
      position: absolute;
      width: 30px;
      height: 30px;
      background: #ff6b6b;
      clip-path: polygon(50% 0%, 80% 30%, 100% 0%, 100% 70%, 80% 100%, 50% 70%, 20% 100%, 0% 70%, 0% 0%, 20% 30%);
      opacity: 0.8;
      z-index: -1;
      animation: fall 10s linear infinite;
    }

    /* 全局入场动画 */
    @keyframes fadeIn {
      from { opacity: 0; transform: translateY(20px); }
      to { opacity: 1; transform: translateY(0); }
    }

    @keyframes slideIn {
      from { transform: translateX(-50px); opacity: 0; }
      to { transform: translateX(0); opacity: 1; }
    }

    @keyframes imageFade {
      0% { opacity: 0; transform: scale(0.9); }
      100% { opacity: 1; transform: scale(1); }
    }

    /* 音乐播放器样式增强 */
    #music-player {
      width: 100%;
      max-width: 500px;
      margin: 20px auto;
      padding: 20px;
      background: linear-gradient(145deg, #f8f8f8, #e0e0e0);
      border-radius: 15px;
      box-shadow: 0 5px 15px rgba(0,0,0,0.1);
      font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
      animation: fadeIn 1.5s ease;
    }

    .player-controls {
      gap: 15px;
      margin-bottom: 20px;
    }

    .player-btn {
      background: #4a6fa5;
      color: white;
      border: none;
      border-radius: 50%;
      width: 50px;
      height: 50px;
      font-size: 18px;
      cursor: pointer;
      transition: all 0.3s ease;
      box-shadow: 0 3px 6px rgba(0,0,0,0.16);
    }

    .player-btn:hover {
      background: #3a5a80;
      transform: scale(1.05);
    }

    .player-btn:active {
      transform: scale(0.95);
    }

    .progress-container {
      height: 8px;
      border-radius: 8px;
      overflow: hidden;
      box-shadow: inset 0 1px 3px rgba(0,0,0,0.1);
    }

    #progress-bar {
      height: 100%;
      width: 0%;
      background: linear-gradient(to right, #4a6fa5, #6a8eaf);
      border-radius: 8px;
      transition: width 0.1s ease;
    }

    .time-display {
      font-size: 14px;
      color: #666;
      margin: 10px 0;
    }

    #volume-control {
      width: 80%;
      margin: 15px 0;
      accent-color: #4a6fa5;
    }

    .song-info {
      text-align: center;
      margin-top: 15px;
      font-weight: bold;
      color: #333;
      font-size: 18px;
    }

    body {
      background: #f0f8ff;
      padding: 20px;
      font-family: 'Arial Rounded MT Bold', 'Arial', sans-serif;
    }

    h1 {
      color: #2c3e50;
      text-align: center;
      animation: fadeIn 2s ease;
      text-shadow: 2px 2px 4px rgba(0,0,0,0.1);
    }

    i {
      display: block;
      text-align: center;
      color: #7f8c8d;
      margin: 10px 0;
      font-style: italic;
    }
  </style>
</head>
<body>  
  <h1 class="title-animation">呢嚎！</h1>
  <i>下滑</i>  
  <i>播放音乐！！</i>
  
  <!-- 添加缩放容器 -->
  <div class="zoom-container">
    <img id="scalableImg" src="2580.jpg" class="scalable-image" 
         alt="动态缩放图片" width="100%">
  </div>
  
  <!-- 缩放控制按钮 -->
  <div class="zoom-controls">
    <button class="zoom-btn" onclick="zoomImage(1.2)">放大</button>
    <button class="zoom-btn" onclick="zoomImage(0.8)">缩小</button>
    <button class="zoom-btn" onclick="resetZoom()">重置</button>
  </div>
  
  <!-- 音乐播放器 -->
  <div id="music-player">
    <div class="player-controls">
      <button id="prev-btn" class="player-btn">⏮</button>
      <button id="play-btn" class="player-btn">▶</button>
      <button id="next-btn" class="player-btn">⏭</button>
    </div>
    
    <div class="progress-container">
      <div id="progress-bar"></div>
    </div>
    
    <div class="time-display">
      <span id="current-time">0:00</span>
      <span id="total-time">0:00</span>
    </div>
    
    <input type="range" id="volume-control" min="0" max="1" step="0.01" value="0.7">
    
    <div class="song-info">
      <span id="song-title">邓紫棋</span> - 
      <span id="artist">唯一</span>
    </div>
    
    <audio id="audio-player">
      <source src="e.mp3" type="audio/mpeg">
      您的浏览器不支持音频播放。
    </audio>
  </div>

  <script>
    // 图片缩放功能
    let currentScale = 1;
    const image = document.getElementById('scalableImg');
    
    function zoomImage(factor) {
      currentScale *= factor;
      image.style.transform = `scale(${currentScale})`;
    }
    
    function resetZoom() {
      currentScale = 1;
      image.style.transform = 'scale(1)';
    }
    
    image.addEventListener('dblclick', () => {
      currentScale = currentScale === 1 ? 1.5 : 1;
      image.style.transform = `scale(${currentScale})`;
    });
    
    // 音乐播放器功能
    const audioPlayer = document.getElementById('audio-player');
    const playButton = document.getElementById('play-btn');
    const prevButton = document.getElementById('prev-btn');
    const nextButton = document.getElementById('next-btn');
    const progressBar = document.getElementById('progress-bar');
    const progressContainer = document.querySelector('.progress-container');
    const currentTimeDisplay = document.getElementById('current-time');
    const totalTimeDisplay = document.getElementById('total-time');
    const volumeControl = document.getElementById('volume-control');
    const songTitle = document.getElementById('song-title');
    const artist = document.getElementById('artist');
    
    let isPlaying = false;
    
    // 播放/暂停控制
    playButton.addEventListener('click', () => {
      if (isPlaying) {
        audioPlayer.pause();
        playButton.textContent = '▶';
      } else {
        audioPlayer.play();
        playButton.textContent = '⏸';
      }
      isPlaying = !isPlaying;
    });
    
    // 更新进度条
    audioPlayer.addEventListener('timeupdate', () => {
      const progressPercent = (audioPlayer.currentTime / audioPlayer.duration) * 100;
      progressBar.style.width = `${progressPercent}%`;
      
      // 更新时间显示
      currentTimeDisplay.textContent = formatTime(audioPlayer.currentTime);
    });
    
    // 设置进度条点击跳转
    progressContainer.addEventListener('click', (e) => {
      const width = progressContainer.clientWidth;
      const clickX = e.offsetX;
      const duration = audioPlayer.duration;
      
      audioPlayer.currentTime = (clickX / width) * duration;
    });
    
    // 音量控制
    volumeControl.addEventListener('input', () => {
      audioPlayer.volume = volumeControl.value;
    });
    
    // 歌曲加载后更新总时长
    audioPlayer.addEventListener('loadedmetadata', () => {
      totalTimeDisplay.textContent = formatTime(audioPlayer.duration);
    });
    
    // 歌曲结束处理
    audioPlayer.addEventListener('ended', () => {
      isPlaying = false;
      playButton.textContent = '▶';
      progressBar.style.width = '0%';
      currentTimeDisplay.textContent = '0:00';
    });
    
    // 上一首/下一首按钮
    prevButton.addEventListener('click', () => {
      songTitle.textContent = "邓紫棋";
      artist.textContent = "唯一";
    });
    
    nextButton.addEventListener('click', () => {
      songTitle.textContent = "邓紫棋";
      artist.textContent = "唯一";
    });
    
    // 时间格式化函数
    function formatTime(seconds) {
      const min = Math.floor(seconds / 60);
      const sec = Math.floor(seconds % 60);
      return `${min}:${sec < 10 ? '0' : ''}${sec}`;
    }

    // 生成枫叶特效
    function createLeaves() {
      const numLeaves = 20;
      for (let i = 0; i < numLeaves; i++) {
        const leaf = document.createElement('div');
        leaf.className = 'leaf';
        leaf.style.left = Math.random() * 100 + 'vw';
        leaf.style.animationDuration = 5 + Math.random() * 10 + 's';
        leaf.style.animationDelay = Math.random() * 10 + 's';
        document.body.appendChild(leaf);
      }
    }

    // 页面加载完成后启动特效
    window.addEventListener('DOMContentLoaded', createLeaves);
  </script>
</body>
</html>
