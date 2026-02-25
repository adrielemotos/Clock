<template>
    <div class="music-player">
        <div class="music-header">
            <span class="now"></span>
            <h3>Autumn Playlist 🍂</h3>
        </div>

        <iframe style="border-radius:16px" src="https://open.spotify.com/embed/playlist/004dqYVVhtQE3YcHUAH2DS"
            width="100%" height="152" frameborder="0"
            allow="autoplay; clipboard-write; encrypted-media; fullscreen; picture-in-picture">
        </iframe>
    </div>
</template>

<style scoped>
.music-player {
    width: 100%;
    max-width: 520px;
    padding: 20px 25px;
    border-radius: 25px;
    background: #7257335d;
    backdrop-filter: blur(15px);
    color: white;
    text-align: center;
    box-shadow: 0 15px 45px rgba(0, 0, 0, 0.384);
    transition: transform 0.3s ease;
    box-sizing: border-box;
}

.music-player:hover {
    transform: scale(1.02);
}

.music-header {
    margin-bottom: 15px;
}

.now {
    font-size: 0.85rem;
    opacity: 0.8;
    letter-spacing: 2px;
}

.music-player h3 {
    margin: 8px 0;
    font-weight: 600;
}
</style>