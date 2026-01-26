<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Mystic Soul Tarot: The Ash of Fate</title>
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Cinzel:wght@400;700&family=Noto+Serif+SC:wght@300;500&display=swap');

        body { margin: 0; overflow: hidden; background-color: #000000; font-family: 'Cinzel', serif; user-select: none; }
        #canvas-container { width: 100vw; height: 100vh; position: absolute; top: 0; left: 0; z-index: 1; }
        
        /* UI Overlay */
        #ui-layer {
            position: absolute; top: 0; left: 0; width: 100%; height: 100%; z-index: 10;
            pointer-events: none; display: flex; flex-direction: column; justify-content: space-between; padding: 20px;
            box-sizing: border-box;
        }

        /* 装饰边框 */
        .frame-corner {
            position: absolute; width: 60px; height: 60px; pointer-events: none; opacity: 0.5;
            border: 2px solid #F2C979; transition: opacity 0.5s;
        }
        .tl { top: 15px; left: 15px; border-right: none; border-bottom: none; }
        .tr { top: 15px; right: 15px; border-left: none; border-bottom: none; }
        .bl { bottom: 15px; left: 15px; border-right: none; border-top: none; }
        .br { bottom: 15px; right: 15px; border-left: none; border-top: none; }

        /* 顶部信息 */
        .header { text-align: center; margin-top: 30px; pointer-events: auto; }
        .title {
            color: #F2C979; font-size: 1.8rem; letter-spacing: 0.2em;
            text-shadow: 0 0 15px rgba(242, 201, 121, 0.4); margin-bottom: 5px;
            font-weight: 700;
        }
        .subtitle { color: #888; font-size: 0.8rem; letter-spacing: 0.1em; font-family: sans-serif; }

        /* 模式切换与状态 */
        .controls {
            display: flex; gap: 15px; justify-content: center; margin-top: 15px;
        }
        .btn {
            background: rgba(20, 20, 20, 0.8); border: 1px solid #555; color: #aaa;
            padding: 5px 15px; font-size: 0.7rem; cursor: pointer; border-radius: 20px;
            transition: all 0.3s; pointer-events: auto; text-transform: uppercase;
        }
        .btn:hover, .btn.active { border-color: #F2C979; color: #F2C979; box-shadow: 0 0 10px rgba(242, 201, 121, 0.2); }

        /* 底部指引 */
        .guide-container {
            text-align: center; margin-bottom: 20px;
            background: linear-gradient(to top, rgba(0,0,0,0.9), transparent);
            padding: 20px; border-radius: 20px;
        }
        .guide-text {
            color: #ccc; font-size: 0.9rem; letter-spacing: 0.1em; line-height: 1.6;
            text-shadow: 0 2px 4px rgba(0,0,0,0.8);
        }
        .highlight { color: #F2C979; font-weight: bold; }
        .gesture-icon { font-size: 1.2em; vertical-align: middle; margin: 0 5px; }

        /* 历史记录面板 */
        #history-panel {
            position: absolute; top: 100px; left: 20px; width: 220px; bottom: 100px;
            overflow-y: auto; pointer-events: auto; 
            padding: 10px; display: flex; flex-direction: column; gap: 10px;
            scrollbar-width: none; /* Firefox */
        }
        #history-panel::-webkit-scrollbar { display: none; } /* Chrome */
        
        .history-card {
            background: rgba(10, 5, 10, 0.7); border: 1px solid #333;
            padding: 10px; border-radius: 8px; color: #aaa; font-size: 0.8rem;
            transition: all 0.3s; border-left: 3px solid #555;
        }
        .history-card.reversed { border-left-color: #a33; }
        .history-card.upright { border-left-color: #3a3; }
        .history-name { color: #F2C979; font-weight: bold; margin-bottom: 4px; }
        .history-coffee { font-style: italic; font-size: 0.7rem; color: #888; }

        /* 加载与调试 */
        .loading {
            position: absolute; top: 50%; left: 50%; transform: translate(-50%, -50%);
            color: #F2C979; font-size: 16px; text-align: center; letter-spacing: 0.2em; width: 100%;
            z-index: 20;
        }
        #debug-cam {
            position: absolute; bottom: 20px; right: 20px; width: 120px; height: 90px;
            border: 1px solid #333; border-radius: 8px; opacity: 0.5;
            background: #000; overflow: hidden; transform: scaleX(-1); pointer-events: none;
        }
        #debug-cam video { width: 100%; height: 100%; object-fit: cover; }
        
        /* 交互反馈准星 */
        #cursor {
            position: absolute; width: 20px; height: 20px; border: 2px solid rgba(255, 255, 255, 0.5);
            border-radius: 50%; pointer-events: none; transform: translate(-50%, -50%);
            transition: width 0.2s, height 0.2s, border-color 0.2s;
            z-index: 15; display: none;
        }
        #cursor.active { width: 40px; height: 40px; border-color: #F2C979; background: rgba(242, 201, 121, 0.1); }
        #cursor.locked { border-color: #ff4444; width: 10px; height: 10px; background: #ff4444; }

    </style>
    
    <script type="importmap">
    {
        "imports": {
            "three": "https://cdn.jsdelivr.net/npm/three@0.160.0/build/three.module.js",
            "three/addons/": "https://cdn.jsdelivr.net/npm/three@0.160.0/examples/jsm/",
            "@mediapipe/tasks-vision": "https://esm.sh/@mediapipe/tasks-vision@0.10.3"
        }
    }
    </script>
</head>
<body>

    <div id="loading" class="loading">
        Initializing the Void...<br>
        <span style="font-size: 0.7em; opacity: 0.7;">(Loading Models & Textures)</span>
    </div>

    <!-- 光标反馈 -->
    <div id="cursor"></div>

    <div id="ui-layer">
        <div class="frame-corner tl"></div><div class="frame-corner tr"></div>
        <div class="frame-corner bl"></div><div class="frame-corner br"></div>

        <div class="header">
            <div class="title">Tarot of Ashes</div>
            <div class="subtitle">Fate is revealed, then fades away</div>
            <div class="controls">
                <button id="mode-btn" class="btn" onclick="toggleInputMode()">🖱️ Mouse Mode</button>
                <button id="audio-btn" class="btn" onclick="toggleAudio()">🔇 Sound Off</button>
            </div>
        </div>

        <div id="history-panel">
            <!-- Cards go here -->
            <div style="text-align:center; opacity:0.5; font-size:0.7rem;">- History -</div>
        </div>

        <div class="guide-container">
            <div class="guide-text" id="guide-msg">
                <span class="gesture-icon">👋</span> <span class="highlight">OPEN</span> to Explore<br>
                <span class="gesture-icon">👌</span> <span class="highlight">PINCH</span> to Grab<br>
                <span class="gesture-icon">✊</span> <span class="highlight">FIST</span> to Confirm
            </div>
        </div>
    </div>

    <div id="debug-cam"><video id="webcam" autoplay playsinline></video></div>
    <div id="canvas-container"></div>

    <script type="module">
        import * as THREE from 'three';
        import { FilesetResolver, HandLandmarker } from '@mediapipe/tasks-vision';

        // --- Configuration ---
        const CONFIG = {
            cardCount: 22, // Major Arcana count usually
            radius: 8.0,
            cardWidth: 1.6,
            cardHeight: 2.8,
            pinchThreshold: 0.08, // Hand normalized distance
            lerpSpeed: 0.1
        };

        // --- Data: Major Arcana (Simplified) ---
        // Using stable Placeholders/Emoji for reliability, but structure supports Images
        const TAROT_DB = [
            { id: 0, name: "The Fool", nameCN: "愚者", color: "#E8D5B5", icon: "🤡", coffee: "Cold Brew" },
            { id: 1, name: "The Magician", nameCN: "魔术师", color: "#A8D8FF", icon: "🪄", coffee: "Espresso" },
            { id: 2, name: "High Priestess", nameCN: "女祭司", color: "#B5BCE8", icon: "🌙", coffee: "Latte" },
            { id: 3, name: "The Empress", nameCN: "皇后", color: "#F8B5C6", icon: "👑", coffee: "Rose Latte" },
            { id: 4, name: "The Emperor", nameCN: "皇帝", color: "#F8B5B5", icon: "🏛️", coffee: "Irish Coffee" },
            { id: 5, name: "The Hierophant", nameCN: "教皇", color: "#DBE8B5", icon: "🗝️", coffee: "Macchiato" },
            { id: 6, name: "The Lovers", nameCN: "恋人", color: "#FFC4D6", icon: "💞", coffee: "Mocha" },
            { id: 7, name: "The Chariot", nameCN: "战车", color: "#E6E6E6", icon: "🛡️", coffee: "Iced Americano" },
            { id: 8, name: "Strength", nameCN: "力量", color: "#FFDCB5", icon: "🦁", coffee: "Cappuccino" },
            { id: 9, name: "The Hermit", nameCN: "隐士", color: "#B5E8DA", icon: "🕯️", coffee: "Pour Over" },
            { id: 10, name: "Wheel of Fortune", nameCN: "命运之轮", color: "#D4B98C", icon: "🎡", coffee: "Affogato" },
            { id: 11, name: "Justice", nameCN: "正义", color: "#CBB5E8", icon: "⚖️", coffee: "Cold Drip" },
            { id: 12, name: "The Hanged Man", nameCN: "倒吊人", color: "#C4D4E8", icon: "🧘", coffee: "Flat White" },
            { id: 13, name: "Death", nameCN: "死神", color: "#A0A0A0", icon: "💀", coffee: "Black Coffee" },
            { id: 14, name: "Temperance", nameCN: "节制", color: "#E8C4B5", icon: "🏺", coffee: "Tea Latte" },
            { id: 15, name: "The Devil", nameCN: "恶魔", color: "#553333", icon: "⛓️", coffee: "Dark Roast" },
            { id: 16, name: "The Tower", nameCN: "高塔", color: "#8B4513", icon: "⚡", coffee: "Red Eye" },
            { id: 17, name: "The Star", nameCN: "星星", color: "#FFFFE0", icon: "✨", coffee: "Star Frappe" },
            { id: 18, name: "The Moon", nameCN: "月亮", color: "#F0F8FF", icon: "🦞", coffee: "Night Blend" },
            { id: 19, name: "The Sun", nameCN: "太阳", color: "#FFD700", icon: "☀️", coffee: "Sunny Citrus" },
            { id: 20, name: "Judgement", nameCN: "审判", color: "#E6E6FA", icon: "🎺", coffee: "Cortado" },
            { id: 21, name: "The World", nameCN: "世界", color: "#98FB98", icon: "🌍", coffee: "Global Blend" }
        ];

        // --- State ---
        const state = {
            inputMode: 'mouse', // 'hand' or 'mouse'
            cursor: { x: 0, y: 0 }, // Normalized -1 to 1
            gesture: 'OPEN', // OPEN, PINCH, FIST, POINT
            
            hoveredCard: null,
            selectedCard: null, // The card currently being dragged/viewed
            confirmedCard: null, // The card that was confirmed and is disintegrating
            
            deck: [], // Array of card objects
            audioEnabled: false,
        };

        // --- Globals ---
        let scene, camera, renderer, raycaster;
        let ashSystem;
        let handLandmarker, video;
        let audioCtx;

        // ==========================================
        // 1. THREE.JS SCENE SETUP
        // ==========================================
        function initThree() {
            const container = document.getElementById('canvas-container');
            
            scene = new THREE.Scene();
            scene.fog = new THREE.FogExp2(0x000000, 0.02);

            camera = new THREE.PerspectiveCamera(50, window.innerWidth / window.innerHeight, 0.1, 100);
            camera.position.set(0, 0, 14);

            renderer = new THREE.WebGLRenderer({ antialias: true, alpha: true });
            renderer.setSize(window.innerWidth, window.innerHeight);
            renderer.setPixelRatio(Math.min(window.devicePixelRatio, 2));
            renderer.toneMapping = THREE.ACESFilmicToneMapping;
            renderer.toneMappingExposure = 1.2;
            container.appendChild(renderer.domElement);

            raycaster = new THREE.Raycaster();

            // Lights
            const ambient = new THREE.AmbientLight(0xffffff, 2.0);
            scene.add(ambient);
            
            const spot = new THREE.SpotLight(0xffd700, 30);
            spot.position.set(0, 10, 10);
            spot.penumbra = 0.5;
            scene.add(spot);

            const rim = new THREE.PointLight(0x88aaff, 10, 20);
            rim.position.set(0, -5, 5);
            scene.add(rim);

            // Init Systems
            createDeck();
            initAshSystem();
            
            window.addEventListener('resize', onResize);
            
            // Mouse Listeners (Fallback)
            document.addEventListener('mousemove', onMouseMove);
            document.addEventListener('mousedown', () => { if(state.inputMode==='mouse') state.gesture = 'PINCH'; });
            document.addEventListener('mouseup', () => { if(state.inputMode==='mouse') {
                // If we were pinching a card, releasing implies cancel unless we hold for long? 
                // Let's map Click-Release to Open, but maybe Right Click or Key press for Fist?
                // For simplicity: Mouse Down = Pinch. To Confirm (Fist), use Spacebar or long press?
                // Let's use: Mouse Down = Pinch. Spacebar = Fist.
                state.gesture = 'OPEN'; 
            }});
            document.addEventListener('keydown', (e) => { if(e.code === 'Space' && state.inputMode==='mouse') state.gesture = 'FIST'; });
            document.addEventListener('keyup', (e) => { if(e.code === 'Space' && state.inputMode==='mouse') state.gesture = 'OPEN'; });
        }

        // --- Card Factory ---
        function createCardTexture(data, isFront) {
            const canvas = document.createElement('canvas');
            canvas.width = 512; canvas.height = 896; // ~9:16
            const ctx = canvas.getContext('2d');

            if (!isFront) {
                // BACK: Victoria Style W
                const grad = ctx.createLinearGradient(0, 0, 512, 896);
                grad.addColorStop(0, '#420B12'); grad.addColorStop(1, '#1a0508');
                ctx.fillStyle = grad; ctx.fillRect(0,0,512,896);
                
                // Argyle Pattern
                ctx.fillStyle = '#2b050a';
                const dw = 128, dh = 200;
                for(let y=-dh; y<896+dh; y+=dh/2) {
                    let off = (y/(dh/2))%2===0 ? 0 : dw/2;
                    for(let x=-dw+off; x<512+dw; x+=dw) {
                        ctx.beginPath(); ctx.moveTo(x,y); ctx.lineTo(x+dw/2, y+dh/2);
                        ctx.lineTo(x, y+dh); ctx.lineTo(x-dw/2, y+dh/2); ctx.fill();
                    }
                }
                
                // W Logo
                ctx.save(); ctx.translate(256, 448);
                ctx.strokeStyle = '#F2C979'; ctx.lineWidth = 8; ctx.lineCap='round'; ctx.lineJoin='round';
                ctx.shadowColor = '#F2C979'; ctx.shadowBlur = 15;
                ctx.beginPath();
                ctx.moveTo(-60, -40); ctx.bezierCurveTo(-80, -20, -70, 0, -40, 60); ctx.lineTo(-10, -20);
                ctx.lineTo(20, 40); ctx.bezierCurveTo(40, -10, 60, -50, 80, -30);
                ctx.stroke();
                ctx.restore();
                
                // Border
                ctx.strokeStyle='#F2C979'; ctx.lineWidth=6; ctx.strokeRect(10,10,492,876);
            } else {
                // FRONT: Rider-Waite Art (Simulated/Emoji)
                ctx.fillStyle = '#111'; ctx.fillRect(0,0,512,896);
                
                // Art Area
                ctx.fillStyle = '#000'; ctx.fillRect(20, 80, 472, 600);
                
                // Icon (Placeholder for Image)
                ctx.font = '180px serif'; ctx.fillStyle='#fff'; ctx.textAlign='center'; ctx.textBaseline='middle';
                ctx.shadowColor = data.color; ctx.shadowBlur=30;
                ctx.fillText(data.icon, 256, 380);
                ctx.shadowBlur=0;

                // Load Image Async (Try to load, if fail keep emoji)
                // In a real app, we would use data.url. Here assuming URL might fail or be cross-origin
                // We keep the emoji as reliable fallback.
                
                // Text Info
                const bottomY = 750;
                ctx.fillStyle = '#1a1a1a'; ctx.fillRect(20, 700, 472, 180);
                
                // Title
                ctx.fillStyle = '#F2C979'; ctx.font = 'bold 32px Cinzel'; ctx.textBaseline='alphabetic';
                ctx.fillText(data.name.toUpperCase(), 256, 60);
                
                // Coffee
                ctx.fillStyle = '#fff'; ctx.font = 'bold 36px serif';
                ctx.fillText(data.coffee, 256, bottomY);
                ctx.fillStyle = '#888'; ctx.font = 'italic 24px serif';
                ctx.fillText(data.coffeeDesc, 256, bottomY + 35);
                
                // Border
                ctx.strokeStyle='#9c7c3e'; ctx.lineWidth=4; ctx.strokeRect(20,20,472,856);
            }

            const tex = new THREE.CanvasTexture(canvas);
            tex.colorSpace = THREE.SRGBColorSpace;
            return tex;
        }

        function createDeck() {
            // Pick random cards from DB to form a deck
            // Just use all of them for now
            const geometry = new THREE.BoxGeometry(CONFIG.cardWidth, CONFIG.cardHeight, 0.02);
            
            // Shared Back Texture
            const backTex = createCardTexture({}, false);
            const backMat = new THREE.MeshStandardMaterial({ map: backTex, roughness: 0.4, metalness: 0.4 });
            const sideMat = new THREE.MeshStandardMaterial({ color: 0x222222 });

            TAROT_DB.forEach((data, i) => {
                const frontTex = createCardTexture(data, true);
                const frontMat = new THREE.MeshStandardMaterial({ map: frontTex, roughness: 0.4, metalness: 0.1 });
                
                const card = new THREE.Mesh(geometry, [sideMat, sideMat, sideMat, sideMat, frontMat, backMat]);
                
                // Metadata
                card.userData = { 
                    id: i,
                    data: data,
                    isUpright: Math.random() > 0.5, // Random Orientation
                    basePos: new THREE.Vector3(), // Target orbit position
                    velocity: new THREE.Vector3(),
                    state: 'IDLE' // IDLE, HOVER, SELECTED, DISINTEGRATING
                };

                // Initial Position (Circle)
                const angle = (i / TAROT_DB.length) * Math.PI * 2;
                card.position.x = Math.cos(angle) * CONFIG.radius;
                card.position.z = Math.sin(angle) * CONFIG.radius - 5;
                card.position.y = (Math.random() - 0.5) * 2;
                
                card.lookAt(0,0,0); // Face center initially
                card.userData.basePos.copy(card.position); // Store orbit base

                state.deck.push(card);
                scene.add(card);
            });
        }

        // ==========================================
        // 2. ASH PARTICLE SYSTEM (Shader)
        // ==========================================
        function initAshSystem() {
            // Use InstancedBufferGeometry for high performace particles
            // Or simple Points for simplicity in single file. Let's use Points.
            const particleCount = 3000;
            const geo = new THREE.BufferGeometry();
            const pos = new Float32Array(particleCount * 3);
            const sizes = new Float32Array(particleCount);
            const life = new Float32Array(particleCount); // 0 to 1
            const velocity = new Float32Array(particleCount * 3);

            // Init off-screen
            for(let i=0; i<particleCount; i++) {
                pos[i*3+1] = -1000; 
                life[i] = 0;
            }

            geo.setAttribute('position', new THREE.BufferAttribute(pos, 3));
            geo.setAttribute('size', new THREE.BufferAttribute(sizes, 1));
            geo.setAttribute('life', new THREE.BufferAttribute(life, 1));
            geo.setAttribute('velocity', new THREE.BufferAttribute(velocity, 3)); // Helper attr

            // Custom Shader
            const mat = new THREE.ShaderMaterial({
                uniforms: {
                    color: { value: new THREE.Color(0xF2C979) }
                },
                vertexShader: `
                    attribute float size;
                    attribute float life;
                    varying float vLife;
                    void main() {
                        vLife = life;
                        vec4 mvPosition = modelViewMatrix * vec4(position, 1.0);
                        gl_PointSize = size * (10.0 / -mvPosition.z) * life; // Scale by life
                        gl_Position = projectionMatrix * mvPosition;
                    }
                `,
                fragmentShader: `
                    uniform vec3 color;
                    varying float vLife;
                    void main() {
                        if (length(gl_PointCoord - vec2(0.5)) > 0.5) discard; // Circle
                        gl_FragColor = vec4(color, vLife); // Fade out
                    }
                `,
                transparent: true,
                depthWrite: false,
                blending: THREE.AdditiveBlending
            });

            ashSystem = new THREE.Points(geo, mat);
            ashSystem.userData = { active: false };
            scene.add(ashSystem);
        }

        function triggerAshEffect(card) {
            const geo = ashSystem.geometry;
            const pos = geo.attributes.position.array;
            const sizes = geo.attributes.size.array;
            const life = geo.attributes.life.array;
            const vel = geo.attributes.velocity.array;
            const count = geo.attributes.position.count;

            // Spawn particles at card position
            // We approximate card shape as a box volume
            const center = card.position.clone();
            const halfW = CONFIG.cardWidth/2;
            const halfH = CONFIG.cardHeight/2;

            for(let i=0; i<count; i++) {
                // Random position within card volume
                pos[i*3] = center.x + (Math.random()-0.5) * halfW * 2;
                pos[i*3+1] = center.y + (Math.random()-0.5) * halfH * 2;
                pos[i*3+2] = center.z;

                // Velocity: Up + Noise
                vel[i*3] = (Math.random()-0.5) * 0.05; // X spread
                vel[i*3+1] = Math.random() * 0.1 + 0.02; // Up speed
                vel[i*3+2] = (Math.random()-0.5) * 0.05; // Z spread

                life[i] = 1.0; // Reset life
                sizes[i] = Math.random() * 5.0 + 2.0;
            }

            geo.attributes.position.needsUpdate = true;
            geo.attributes.life.needsUpdate = true;
            ashSystem.userData.active = true;
            
            // Hide card
            card.visible = false;
            
            // Play Sound
            playSound('reveal');
        }

        function updateAsh() {
            if(!ashSystem.userData.active) return;
            
            const geo = ashSystem.geometry;
            const pos = geo.attributes.position.array;
            const life = geo.attributes.life.array;
            const vel = geo.attributes.velocity.array;
            const count = geo.attributes.position.count;
            
            let aliveCount = 0;

            for(let i=0; i<count; i++) {
                if(life[i] > 0) {
                    life[i] -= 0.015; // Decay
                    
                    // Add Turbulence (Simplex-ish noise simplified)
                    vel[i*3] += Math.sin(pos[i*3+1]*5) * 0.002; 

                    pos[i*3] += vel[i*3];
                    pos[i*3+1] += vel[i*3+1];
                    pos[i*3+2] += vel[i*3+2];
                    aliveCount++;
                } else {
                    life[i] = 0;
                }
            }

            geo.attributes.position.needsUpdate = true;
            geo.attributes.life.needsUpdate = true;

            if(aliveCount === 0) {
                ashSystem.userData.active = false;
                // Callback: Generate Next (Respawn card in deck or just remove)
                if(state.confirmedCard) {
                    // Logic to remove confirmed card is handled in main loop
                    // Here we just finish effect
                }
            }
        }

        // ==========================================
        // 3. INPUT & INTERACTION
        // ==========================================
        
        function onMouseMove(e) {
            if(state.inputMode !== 'mouse') return;
            // Normalize -1 to 1
            state.cursor.x = (e.clientX / window.innerWidth) * 2 - 1;
            state.cursor.y = -(e.clientY / window.innerHeight) * 2 + 1;
        }

        window.toggleInputMode = function() {
            state.inputMode = state.inputMode === 'hand' ? 'mouse' : 'hand';
            document.getElementById('mode-btn').innerText = state.inputMode === 'hand' ? '👋 Hand Mode' : '🖱️ Mouse Mode';
            document.getElementById('mode-btn').classList.toggle('active', state.inputMode === 'mouse');
        };

        // Hand Logic
        async function initMediaPipe() {
            try {
                const vision = await FilesetResolver.forVisionTasks("https://cdn.jsdelivr.net/npm/@mediapipe/tasks-vision@0.10.3/wasm");
                handLandmarker = await HandLandmarker.createFromOptions(vision, {
                    baseOptions: { modelAssetPath: `https://storage.googleapis.com/mediapipe-models/hand_landmarker/hand_landmarker/float16/1/hand_landmarker.task`, delegate: "GPU" },
                    runningMode: "VIDEO", numHands: 1
                });
                video = document.getElementById("webcam");
                const constraints = { video: { facingMode: "user", width: { ideal: 640 }, height: { ideal: 480 } } };
                
                const stream = await navigator.mediaDevices.getUserMedia(constraints);
                video.srcObject = stream;
                video.onloadeddata = () => {
                    document.getElementById('loading').style.display = 'none';
                    state.loaded = true;
                    state.inputMode = 'hand'; // Auto switch to hand on success
                    document.getElementById('mode-btn').innerText = '👋 Hand Mode';
                    predictWebcam();
                };
            } catch (err) {
                console.warn("Camera failed, fallback to mouse", err);
                document.getElementById('loading').style.display = 'none';
                state.inputMode = 'mouse';
                document.getElementById('mode-btn').innerText = '🖱️ Mouse Mode (Cam Failed)';
            }
        }

        async function predictWebcam() {
            if (!handLandmarker || state.inputMode !== 'hand') {
                requestAnimationFrame(predictWebcam); return;
            }
            let startTimeMs = performance.now();
            if (video.currentTime > 0) {
                const results = handLandmarker.detectForVideo(video, startTimeMs);
                processHand(results);
            }
            requestAnimationFrame(predictWebcam);
        }

        function processHand(results) {
            if (results.landmarks && results.landmarks.length > 0) {
                const lm = results.landmarks[0];
                
                // 1. Cursor Position (Index Finger Tip #8)
                // MediaPipe x is 0-1 (left-right), y is 0-1 (top-bottom)
                // Three.js needs -1 to 1
                // Mirror X for self-view
                const cx = (1 - lm[8].x) * 2 - 1;
                const cy = -(lm[8].y) * 2 + 1;
                
                // Smooth cursor
                state.cursor.x += (cx - state.cursor.x) * 0.2;
                state.cursor.y += (cy - state.cursor.y) * 0.2;

                // 2. Gesture Detection
                const thumbTip = lm[4];
                const indexTip = lm[8];
                const middleTip = lm[12];
                const ringTip = lm[16];
                const pinkyTip = lm[20];
                const wrist = lm[0];

                // Pinch: Thumb & Index close
                const pinchDist = Math.hypot(thumbTip.x - indexTip.x, thumbTip.y - indexTip.y);
                
                // Fist: Fingers curled (Tip below PIP is rough check, simpler: Tips close to wrist)
                const isFist = (
                    dist(middleTip, wrist) < 0.3 && 
                    dist(ringTip, wrist) < 0.3 && 
                    dist(pinkyTip, wrist) < 0.3
                );

                if (isFist) state.gesture = 'FIST';
                else if (pinchDist < CONFIG.pinchThreshold) state.gesture = 'PINCH';
                else state.gesture = 'OPEN';

            } else {
                // No hand
            }
        }
        function dist(a, b) { return Math.hypot(a.x - b.x, a.y - b.y); }

        // ==========================================
        // 4. MAIN LOGIC LOOP
        // ==========================================
        function updateLogic() {
            // Update Cursor Visual
            const cursorEl = document.getElementById('cursor');
            const sx = (state.cursor.x + 1) / 2 * window.innerWidth;
            const sy = (-state.cursor.y + 1) / 2 * window.innerHeight;
            cursorEl.style.left = sx + 'px';
            cursorEl.style.top = sy + 'px';
            cursorEl.style.display = state.inputMode ? 'block' : 'none';
            cursorEl.className = state.gesture === 'PINCH' ? 'active' : (state.gesture === 'FIST' ? 'locked' : '');

            // Handle Interactions
            // 1. Raycast
            raycaster.setFromCamera(state.cursor, camera);
            
            // Filter: Only interactable cards (Visible and not currently confirmed/disintegrating)
            const activeCards = state.deck.filter(c => c.visible && c !== state.confirmedCard);
            const intersects = raycaster.intersectObjects(activeCards);

            if (state.selectedCard) {
                // --- STATE: DRAGGING / VIEWING (PINCHED) ---
                const card = state.selectedCard;
                
                if (state.gesture === 'OPEN') {
                    // Release
                    card.userData.state = 'IDLE';
                    state.selectedCard = null;
                    playSound('swipe');
                } else if (state.gesture === 'FIST') {
                    // Confirm!
                    confirmCard(card);
                } else {
                    // Continue Holding: Move to front of camera
                    // Using vector interpolation
                    const targetPos = new THREE.Vector3(0, 0, 10); // Close to camera (Z=14)
                    targetPos.unproject(camera); // Actually we want World Space. Camera is at 0,0,14. 
                    // Let's set world pos directly relative to camera
                    // Target: Center of screen, z=10 (4 units from camera)
                    card.position.lerp(new THREE.Vector3(0, 0, 10), 0.1);
                    
                    // Rotate to face camera upright
                    // If card is reversed (userData.isUpright=false), we want to show it upside down? 
                    // No, usually we reveal it by flipping Y.
                    // Let's handle the reveal logic in Confirm. 
                    // While holding, just face front (Back side visible if not revealed yet? Or peek?)
                    // Let's assume Back is visible until FIST.
                    // Back is Z- in our geometry logic usually, depends on mesh construction.
                    // Our mesh: [side, side, side, side, Front(Z+), Back(Z-)]
                    // So rotation.y = PI shows front. rotation.y = 0 shows back (UV mapping dep).
                    // Actually usually Front is +Z. Let's checking Rotation.
                    // In createDeck: rotation.y is set? No defaults. LookAt(0,0,0) makes -Z face center.
                    
                    // Let's just make it float nicely
                    card.rotation.x = THREE.MathUtils.lerp(card.rotation.x, 0, 0.1);
                    card.rotation.y = THREE.MathUtils.lerp(card.rotation.y, Math.PI, 0.1); // Show Back
                    card.rotation.z = THREE.MathUtils.lerp(card.rotation.z, 0, 0.1);
                }

            } else {
                // --- STATE: BROWSING ---
                if (intersects.length > 0) {
                    const hit = intersects[0].object;
                    if (state.hoveredCard !== hit) {
                        // New Hover
                        state.hoveredCard = hit;
                        playSound('hover');
                    }
                    
                    if (state.gesture === 'PINCH') {
                        // Grab it!
                        state.selectedCard = hit;
                        state.hoveredCard = null;
                        hit.userData.state = 'SELECTED';
                    } else {
                        // Just Hovering
                        hit.scale.setScalar(1.1);
                    }
                } else {
                    state.hoveredCard = null;
                }
            }

            // Update All Cards Positions (Orbit)
            state.deck.forEach(card => {
                if (card === state.selectedCard || card === state.confirmedCard) return;

                // Return to orbit
                card.scale.setScalar(THREE.MathUtils.lerp(card.scale.x, 1.0, 0.1));
                card.position.lerp(card.userData.basePos, 0.05);
                // Gentle rotation
                card.rotation.y += 0.005;
            });
        }

        function confirmCard(card) {
            if(state.confirmedCard) return; // Busy
            state.confirmedCard = card;
            state.selectedCard = null; // Release selection
            
            // 1. Reveal Animation (Flip)
            // Determine Rotation based on Upright/Reversed
            const targetRotZ = card.userData.isUpright ? 0 : Math.PI; // 180 deg if reversed
            
            // We use a tween-like logic in animate loop, but for simplicity let's force a sequence
            // Since we are in a loop, let's set a flag on the card
            card.userData.state = 'REVEALING';
            card.userData.revealTime = 0;
            
            // Add to history
            addToHistory(card.userData.data, card.userData.isUpright);
        }

        function updateRevealingCards() {
            if(!state.confirmedCard) return;
            const card = state.confirmedCard;
            
            if(card.userData.state === 'REVEALING') {
                card.userData.revealTime += 0.02;
                
                // Move to center face up
                card.position.lerp(new THREE.Vector3(0, 0, 11), 0.1);
                
                // Flip Logic: From Back(PI) to Front(0)
                // If Reversed, Z goes to PI
                const targetZ = card.userData.isUpright ? 0 : Math.PI;
                
                card.rotation.y = THREE.MathUtils.lerp(card.rotation.y, 0, 0.1); // Face Front
                card.rotation.z = THREE.MathUtils.lerp(card.rotation.z, targetZ, 0.1);
                
                // Wait a bit then disintegrate
                if(card.userData.revealTime > 1.5) {
                    triggerAshEffect(card);
                    // Reset Logic: Remove from deck array, pick new one or recycle?
                    // Prompt says "remove from deck, generate next".
                    // Let's just recycle it to a new random position for endless play
                    state.deck = state.deck.filter(c => c !== card);
                    // Actually ash effect hides it. We can respawn it later.
                    state.confirmedCard = null;
                    
                    setTimeout(() => {
                        // Respawn as new card
                        resetCard(card);
                    }, 2000);
                }
            }
        }

        function resetCard(card) {
            // Reset props
            card.visible = true;
            card.scale.setScalar(0); // Pop in
            card.position.set(0, -10, 0); // Fly up from bottom
            card.userData.state = 'IDLE';
            card.userData.isUpright = Math.random() > 0.5;
            
            // Randomize new orbit pos
            const angle = Math.random() * Math.PI * 2;
            card.userData.basePos.set(
                Math.cos(angle) * CONFIG.radius,
                (Math.random() - 0.5) * 2,
                Math.sin(angle) * CONFIG.radius - 5
            );
            
            state.deck.push(card);
        }

        // --- UI & Utils ---
        function addToHistory(data, isUpright) {
            const panel = document.getElementById('history-panel');
            const div = document.createElement('div');
            div.className = `history-card ${isUpright ? 'upright' : 'reversed'}`;
            div.innerHTML = `
                <div class="history-name">${data.nameCN} ${isUpright ? '' : '<span style="color:#d44; font-size:0.8em;">(逆)</span>'}</div>
                <div class="history-coffee">☕ ${data.coffee}</div>
            `;
            panel.prepend(div);
        }

        // --- Audio ---
        window.toggleAudio = function() {
            if(!audioCtx) {
                audioCtx = new (window.AudioContext || window.webkitAudioContext)();
            }
            state.audioEnabled = !state.audioEnabled;
            if(state.audioEnabled) audioCtx.resume();
            else audioCtx.suspend();
            document.getElementById('audio-btn').innerText = state.audioEnabled ? "🔊 Sound On" : "🔇 Sound Off";
        };

        function playSound(type) {
            if(!state.audioEnabled || !audioCtx) return;
            const osc = audioCtx.createOscillator();
            const gain = audioCtx.createGain();
            osc.connect(gain);
            gain.connect(audioCtx.destination);

            const t = audioCtx.currentTime;
            
            if(type === 'hover') {
                osc.frequency.setValueAtTime(200, t);
                osc.frequency.exponentialRampToValueAtTime(300, t+0.1);
                gain.gain.setValueAtTime(0.05, t);
                gain.gain.linearRampToValueAtTime(0, t+0.1);
                osc.start(); osc.stop(t+0.1);
            } else if (type === 'swipe') {
                osc.frequency.setValueAtTime(150, t);
                gain.gain.setValueAtTime(0.1, t);
                gain.gain.linearRampToValueAtTime(0, t+0.2);
                osc.start(); osc.stop(t+0.2);
            } else if (type === 'reveal') {
                // Magical Sparkle
                const notes = [523, 659, 784, 1046];
                notes.forEach((f, i) => {
                    const o = audioCtx.createOscillator();
                    const g = audioCtx.createGain();
                    o.type = 'sine';
                    o.frequency.value = f;
                    o.connect(g); g.connect(audioCtx.destination);
                    g.gain.setValueAtTime(0, t + i*0.05);
                    g.gain.linearRampToValueAtTime(0.1, t + i*0.05 + 0.05);
                    g.gain.exponentialRampToValueAtTime(0.001, t + i*0.05 + 1.0);
                    o.start(t + i*0.05); o.stop(t + i*0.05 + 1.0);
                });
            }
        }

        // ==========================================
        // MAIN LOOP
        // ==========================================
        function animate() {
            requestAnimationFrame(animate);
            updateLogic();
            updateRevealingCards();
            updateAsh();
            renderer.render(scene, camera);
        }

        function onResize() {
            camera.aspect = window.innerWidth / window.innerHeight;
            camera.updateProjectionMatrix();
            renderer.setSize(window.innerWidth, window.innerHeight);
        }

        // Boot
        initThree();
        initMediaPipe(); // Try cam, fallback mouse handled internally
        animate();

    </script>
</body>
</html>
