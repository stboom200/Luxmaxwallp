# Luxmaxwallp
Seu wallpaper preferido 
<!DOCTYPE html>
<html lang="pt-br">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>AURA | Wallpapers Curados</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;600&family=Playfair+Display:ital,wght@0,400;0,700;1,400&display=swap" rel="stylesheet">
    
    <style>
        /* Configurações Globais */
        body {
            font-family: 'Inter', sans-serif;
            background-color: #050505;
            color: #e5e5e5;
        }
        h1, h2, h3, .serif {
            font-family: 'Playfair Display', serif;
        }
        
        /* Efeito Glassmorphism no Header */
        .glass-nav {
            background: rgba(5, 5, 5, 0.7);
            backdrop-filter: blur(10px);
            border-bottom: 1px solid rgba(255, 255, 255, 0.05);
        }

        /* Efeito de Hover nas Imagens */
        .wallpaper-card {
            break-inside: avoid;
            margin-bottom: 1.5rem;
            position: relative;
            overflow: hidden;
            border-radius: 12px;
            transition: transform 0.4s ease;
        }
        .wallpaper-card img {
            transition: transform 0.6s ease, filter 0.4s ease;
            width: 100%;
            display: block;
        }
        .wallpaper-card:hover img {
            transform: scale(1.05);
            filter: brightness(0.7);
        }
        .wallpaper-card:hover .overlay {
            opacity: 1;
        }

        /* Overlay de Download */
        .overlay {
            opacity: 0;
            transition: opacity 0.3s ease;
            background: linear-gradient(to top, rgba(0,0,0,0.8), transparent);
        }

        /* Animação de entrada */
        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(20px); }
            to { opacity: 1; transform: translateY(0); }
        }
        .animate-up {
            animation: fadeIn 0.8s ease forwards;
        }
    </style>
</head>
<body class="antialiased">

    <nav class="glass-nav fixed w-full z-50 top-0 py-4">
        <div class="container mx-auto px-6 flex justify-between items-center">
            <a href="#" class="text-2xl font-bold tracking-widest text-white serif">AURA<span class="text-amber-500">.</span></a>
            <div class="hidden md:flex space-x-8 text-sm font-light text-gray-300">
                <a href="#" class="hover:text-white transition">Curadoria</a>
                <a href="#" class="hover:text-white transition">Abstrato</a>
                <a href="#" class="hover:text-white transition">Natureza</a>
                <a href="#" class="hover:text-white transition">Arquitetura</a>
            </div>
            <button class="px-5 py-2 border border-white/20 rounded-full hover:bg-white hover:text-black transition text-xs tracking-wider uppercase">
                Login
            </button>
        </div>
    </nav>

    <header class="relative h-[80vh] flex items-center justify-center overflow-hidden">
        <div class="absolute inset-0 z-0">
            <img src="https://images.unsplash.com/photo-1618005182384-a83a8bd57fbe?q=80&w=2564&auto=format&fit=crop" class="w-full h-full object-cover opacity-60">
            <div class="absolute inset-0 bg-gradient-to-b from-[#050505]/40 via-transparent to-[#050505]"></div>
        </div>

        <div class="relative z-10 text-center px-4 animate-up">
            <p class="text-amber-500 tracking-[0.3em] text-xs uppercase mb-4">A Arte no seu Digital</p>
            <h1 class="text-5xl md:text-7xl font-bold text-white mb-6 leading-tight">Elevando a estética<br><span class="italic font-light text-gray-400">da sua tela.</span></h1>
            
            <div class="mt-8 max-w-md mx-auto relative group">
                <input type="text" placeholder="Busque por 'Minimalista', 'Neon'..." 
                    class="w-full py-4 px-6 rounded-full bg-white/10 backdrop-blur-md border border-white/20 text-white placeholder-gray-400 focus:outline-none focus:bg-white/20 focus:border-white/40 transition">
                <svg class="w-5 h-5 text-gray-400 absolute right-6 top-4" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M21 21l-6-6m2-5a7 7 0 11-14 0 7 7 0 0114 0z"></path></svg>
            </div>
        </div>
    </header>

    <section class="container mx-auto px-6 py-20">
        <div class="flex justify-between items-end mb-12">
            <div>
                <h2 class="text-3xl text-white mb-2">Destaques da Semana</h2>
                <div class="h-1 w-20 bg-amber-500"></div>
            </div>
            <div class="flex space-x-2">
                <button class="text-gray-400 hover:text-white transition">Recentes</button>
                <span class="text-gray-600">/</span>
                <button class="text-gray-400 hover:text-white transition">Populares</button>
            </div>
        </div>

        <div class="columns-1 md:columns-2 lg:columns-3 gap-6 space-y-6" id="gallery-grid">
            </div>

        <div class="text-center mt-20">
            <button id="loadMoreBtn" class="px-8 py-3 border border-gray-700 rounded text-sm hover:border-amber-500 hover:text-amber-500 transition tracking-widest uppercase">
                Carregar Mais
            </button>
        </div>
    </section>

    <footer class="border-t border-white/10 py-12 bg-black">
        <div class="container mx-auto px-6 text-center">
            <h3 class="serif text-2xl mb-4 text-white">AURA.</h3>
            <p class="text-gray-500 text-sm mb-8">Curadoria visual para mentes exigentes.</p>
            <div class="text-xs text-gray-700">
                &copy; 2024 Aura Wallpapers. All rights reserved.
            </div>
        </div>
    </footer>

    <script>
        // Array de Imagens de Alta Qualidade (Unsplash)
        const wallpapers = [
            { url: 'https://images.unsplash.com/photo-1493246507139-91e8fad9978e?w=800&q=80', title: 'Alpes Serenos', category: 'Natureza' },
            { url: 'https://images.unsplash.com/photo-1550684848-fac1c5b4e853?w=800&q=80', title: 'Neon Future', category: 'Abstrato' },
            { url: 'https://images.unsplash.com/photo-1486406146926-c627a92ad1ab?w=800&q=80', title: 'Estrutura Moderna', category: 'Arquitetura' },
            { url: 'https://images.unsplash.com/photo-1614850523459-c2f4c699c52e?w=800&q=80', title: 'Liquid Gold', category: 'Abstrato' },
            { url: 'https://images.unsplash.com/photo-1470071459604-3b5ec3a7fe05?w=800&q=80', title: 'Foggy Forest', category: 'Natureza' },
            { url: 'https://images.unsplash.com/photo-1494438639946-1ebd1d20bf85?w=800&q=80', title: 'Minimal White', category: 'Minimalismo' },
            { url: 'https://images.unsplash.com/photo-1506744038136-46273834b3fb?w=800&q=80', title: 'Yosemite Valley', category: 'Natureza' },
            { url: 'https://images.unsplash.com/photo-1534237710431-e2fc698436d0?w=800&q=80', title: 'Concrete Void', category: 'Arquitetura' },
            { url: 'https://images.unsplash.com/photo-1620121692029-d088224ddc74?w=800&q=80', title: 'Dark Gradient', category: 'Abstrato' }
        ];

        const gallery = document.getElementById('gallery-grid');

        function renderGallery() {
            wallpapers.forEach(img => {
                const card = document.createElement('div');
                card.className = 'wallpaper-card group cursor-pointer';
                card.innerHTML = `
                    <img src="${img.url}" loading="lazy" alt="${img.title}">
                    <div class="overlay absolute inset-0 flex flex-col justify-end p-6">
                        <span class="text-amber-500 text-xs tracking-wider uppercase mb-1">${img.category}</span>
                        <div class="flex justify-between items-end">
                            <h3 class="text-white text-lg font-serif">${img.title}</h3>
                            <button onclick="downloadImage('${img.url}')" class="bg-white text-black rounded-full p-2 hover:bg-amber-500 hover:text-white transition">
                                <svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 16v1a3 3 0 003 3h10a3 3 0 003-3v-1m-4-4l-4 4m0 0l-4-4m4 4V4"></path></svg>
                            </button>
                        </div>
                    </div>
                `;
                gallery.appendChild(card);
            });
        }

        function downloadImage(url) {
            alert('Iniciando download de alta resolução...');
            // Lógica real de download iria aqui
        }

        // Renderizar inicial
        renderGallery();

        // Botão Carregar Mais (Simulação)
        document.getElementById('loadMoreBtn').addEventListener('click', function() {
            this.innerHTML = '<span class="animate-pulse">Carregando...</span>';
            setTimeout(() => {
                renderGallery(); // Adiciona as mesmas imagens para simular scroll infinito
                this.textContent = 'Carregar Mais';
            }, 1000);
        });
    </script>
</body>
</html>
