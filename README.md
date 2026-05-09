<!DOCTYPE html>
<html lang="vi">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>I Love You</title>
    <style>
        body { margin: 0; overflow: hidden; background-color: #000; }
        canvas { display: block; }
        #overlay-text {
            position: absolute;
            top: 50%;
            left: 50%;
            transform: translate(-50%, -50%);
            color: white;
            font-family: 'Arial', sans-serif;
            font-size: 5vw;
            font-weight: bold;
            text-shadow: 0 0 20px #ff007f, 0 0 40px #ff007f;
            pointer-events: none;
            text-align: center;
            z-index: 10;
        }
    </style>
</head>
<body>
    <div id="overlay-text">I LOVE YOU BBE</div>

    <script type="importmap">
        {
            "imports": {
                "three": "https://unpkg.com/three@0.160.0/build/three.module.js"
            }
        }
    </script>

    <script type="module">
        import * as THREE from 'three';

        // 1. Khởi tạo Scene
        const scene = new THREE.Scene();
        const camera = new THREE.PerspectiveCamera(75, window.innerWidth / window.innerHeight, 0.1, 1000);
        const renderer = new THREE.WebGLRenderer({ antialias: true });
        renderer.setSize(window.innerWidth, window.innerHeight);
        document.body.appendChild(renderer.domElement);

        // 2. Tạo các vật thể bay (Chữ và Trái tim)
        const objects = [];
        const loader = new THREE.FontLoader(); // Chú ý: Để dùng font 3D cần file json font

        // Tạo các hạt sáng bay lơ lửng (Stars)
        const starGeometry = new THREE.SphereGeometry(0.05, 24, 24);
        const starMaterial = new THREE.MeshBasicMaterial({ color: 0xffffff });

        for (let i = 0; i < 300; i++) {
            const star = new THREE.Mesh(starGeometry, starMaterial);
            star.position.set(
                (Math.random() - 0.5) * 50,
                (Math.random() - 0.5) * 50,
                (Math.random() - 0.5) * 50
            );
            scene.add(star);
            objects.push({ mesh: star, speed: Math.random() * 0.02 + 0.01 });
        }

        // Tạo các khối hộp đại diện cho ảnh (Vì bạn bỏ ảnh nên tôi dùng màu sắc neon)
        const boxGeometry = new THREE.BoxGeometry(1.5, 1, 0.1);
        for (let i = 0; i < 20; i++) {
            const material = new THREE.MeshBasicMaterial({ 
                color: Math.random() * 0xffffff,
                transparent: true,
                opacity: 0.7
            });
            const box = new THREE.Mesh(boxGeometry, material);
            box.position.set(
                (Math.random() - 0.5) * 20,
                (Math.random() - 0.5) * 20,
                (Math.random() - 0.5) * 20
            );
            scene.add(box);
            objects.push({ mesh: box, speed: Math.random() * 0.01 + 0.005 });
        }

        camera.position.z = 5;

        // 3. Hiệu ứng Camera di chuyển theo chuột
        let mouseX = 0, mouseY = 0;
        document.addEventListener('mousemove', (e) => {
            mouseX = (e.clientX - window.innerWidth / 2) / 100;
            mouseY = (e.clientY - window.innerHeight / 2) / 100;
        });

        // 4. Animation Loop
        function animate() {
            requestAnimationFrame(animate);

            // Camera lắc nhẹ theo chuột
            camera.position.x += (mouseX - camera.position.x) * 0.05;
            camera.position.y += (-mouseY - camera.position.y) * 0.05;
            camera.lookAt(scene.position);

            // Các vật thể trôi về phía camera
            objects.forEach(obj => {
                obj.mesh.position.z += 0.05;
                if (obj.mesh.position.z > 5) {
                    obj.mesh.position.z = -15;
                }
                obj.mesh.rotation.x += 0.01;
                obj.mesh.rotation.y += 0.01;
            });

            renderer.render(scene, camera);
        }

        animate();

        // Xử lý khi resize trình duyệt
        window.addEventListener('resize', () => {
            camera.aspect = window.innerWidth / window.innerHeight;
            camera.updateProjectionMatrix();
            renderer.setSize(window.innerWidth, window.innerHeight);
        });
    </script>
</body>
</html>
