<!DOCTYPE html>
<html lang="pt-BR" class="scroll-smooth">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Atelier Lumière | Eventos, Gastronomia & Fotografia</title>
    
    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    
    <!-- Google Fonts: Cormorant Garamond (Serif elegante) e Plus Jakarta Sans (Sans moderna) -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Cormorant+Garamond:ital,wght@0,400;0,600;0,700;1,400&family=Plus+Jakarta+Sans:wght@300;400;500;600;700&display=swap" rel="stylesheet">
    
    <!-- Font Awesome para Ícones -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">

    <!-- Configuração personalizada do Tailwind -->
    <script>
        tailwind.config = {
            theme: {
                extend: {
                    colors: {
                        gold: {
                            300: '#E5C76B',
                            400: '#D4AF37',
                            500: '#C5A059',
                            600: '#A6823E',
                            700: '#85652B',
                        },
                        cream: {
                            50: '#FDFBF7',
                            100: '#F8F4EC',
                            200: '#EFE8D8',
                        },
                        obsidian: {
                            800: '#242220',
                            900: '#181715',
                            950: '#0F0E0D',
                        }
                    },
                    fontFamily: {
                        serif: ['"Cormorant Garamond"', 'serif'],
                        sans: ['"Plus Jakarta Sans"', 'sans-serif'],
                    }
                }
            }
        }
    </script>
</head>
<body class="bg-cream-50 text-obsidian-900 font-sans antialiased selection:bg-gold-500 selection:text-white overflow-x-hidden">

    <!-- ================= CABEÇALHO / NAVEGAÇÃO ================= -->
    <header id="navbar" class="fixed w-full top-0 z-50 transition-all duration-300 bg-obsidian-950/90 backdrop-blur-md border-b border-gold-500/20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="flex justify-between items-center h-20">
                <!-- Logo -->
                <a href="#inicio" class="flex items-center space-x-3 group">
                    <div class="w-10 h-10 rounded-full border border-gold-400 flex items-center justify-center text-gold-400 group-hover:bg-gold-400 group-hover:text-obsidian-950 transition-colors">
                        <i class="fa-solid fa-crown text-sm"></i>
                    </div>
                    <div>
                        <span class="font-serif text-2xl font-bold tracking-wider text-cream-50 block leading-none">ATELIER LUMIÈRE</span>
                        <span class="text-[10px] tracking-[0.25em] text-gold-400 uppercase block mt-1">Eventos & Alta Gastronomia</span>
                    </div>
                </a>

                <!-- Menu Desktop -->
                <nav class="hidden md:flex items-center space-x-8">
                    <a href="#sobre" class="text-sm font-medium text-cream-100 hover:text-gold-400 transition-colors">Sobre Nós</a>
                    <a href="#servicos" class="text-sm font-medium text-cream-100 hover:text-gold-400 transition-colors">Serviços</a>
                    <a href="#galeria" class="text-sm font-medium text-cream-100 hover:text-gold-400 transition-colors">Galeria</a>
                    <a href="#simulador" class="text-sm font-medium text-cream-100 hover:text-gold-400 transition-colors">Simulador</a>
                    <a href="#depoimentos" class="text-sm font-medium text-cream-100 hover:text-gold-400 transition-colors">Depoimentos</a>
                    <a href="#contato" class="px-5 py-2.5 rounded-full bg-gold-500 hover:bg-gold-400 text-obsidian-950 font-semibold text-sm transition-all shadow-lg shadow-gold-500/20">
                        Solicitar Orçamento
                    </a>
                </nav>

                <!-- Botão Menu Mobile -->
                <button id="mobile-menu-btn" aria-label="Abrir Menu" class="md:hidden text-cream-50 hover:text-gold-400 p-2 rounded-lg focus:outline-none">
                    <i class="fa-solid fa-bars text-2xl"></i>
                </button>
            </div>
        </div>

        <!-- Menu Mobile Dropdown -->
        <div id="mobile-menu" class="hidden md:hidden bg-obsidian-900 border-b border-gold-500/20 px-4 pt-2 pb-6 space-y-2">
            <a href="#sobre" class="mobile-link block px-3 py-3 rounded-lg text-base font-medium text-cream-100 hover:bg-obsidian-800 hover:text-gold-400">Sobre Nós</a>
            <a href="#servicos" class="mobile-link block px-3 py-3 rounded-lg text-base font-medium text-cream-100 hover:bg-obsidian-800 hover:text-gold-400">Nossos Serviços</a>
            <a href="#galeria" class="mobile-link block px-3 py-3 rounded-lg text-base font-medium text-cream-100 hover:bg-obsidian-800 hover:text-gold-400">Galeria de Eventos</a>
            <a href="#simulador" class="mobile-link block px-3 py-3 rounded-lg text-base font-medium text-cream-100 hover:bg-obsidian-800 hover:text-gold-400">Simulador de Orçamento</a>
            <a href="#depoimentos" class="mobile-link block px-3 py-3 rounded-lg text-base font-medium text-cream-100 hover:bg-obsidian-800 hover:text-gold-400">Depoimentos</a>
            <a href="#contato" class="mobile-link block mt-4 text-center px-5 py-3 rounded-full bg-gold-500 text-obsidian-950 font-bold">
                Solicitar Orçamento
            </a>
        </div>
    </header>

    <!-- ================= HERO BANNER ================= -->
    <section id="inicio" class="relative min-h-screen flex items-center justify-center pt-20 overflow-hidden bg-obsidian-950">
        <!-- Imagem de Fundo com Overlay Escuro Elegante -->
        <div class="absolute inset-0 z-0">
            <img src="https://images.unsplash.com/photo-1519225421980-715cb0215aed?auto=format&fit=crop&w=1920&q=80" 
                 onerror="this.src='https://placehold.co/1920x1080/181715/C5A059?text=Atelier+Lumiere+Eventos'" 
                 alt="Decoração de casamento luxuosa" 
                 class="w-full h-full object-cover opacity-40 scale-105">
            <div class="absolute inset-0 bg-gradient-to-t from-obsidian-950 via-obsidian-950/60 to-obsidian-950/80"></div>
        </div>

        <!-- Conteúdo Central -->
        <div class="relative z-10 max-w-5xl mx-auto px-4 sm:px-6 lg:px-8 text-center">
            <span class="inline-block py-1.5 px-4 rounded-full border border-gold-400/50 bg-obsidian-900/60 text-gold-300 text-xs sm:text-sm tracking-[0.2em] uppercase mb-6 backdrop-blur-sm">
                Excelência em cada detalhe
            </span>
            <h1 class="font-serif text-4xl sm:text-6xl lg:text-7xl font-bold text-cream-50 leading-tight mb-6">
                Transformamos seus sonhos em <span class="text-gold-400 italic font-normal">celebrações inesquecíveis</span>
            </h1>
            <p class="text-cream-200 text-base sm:text-xl max-w-2xl mx-auto font-light leading-relaxed mb-10">
                Solução completa para o seu evento: decoração autoral, buffet artesanal com salgados, doces finos e cascata de chocolate, equipe de garçons de alto padrão e estúdio fotográfico próprio.
            </p>
            <div class="flex flex-col sm:flex-row items-center justify-center gap-4">
                <a href="#simulador" class="w-full sm:w-auto px-8 py-4 rounded-full bg-gold-500 hover:bg-gold-400 text-obsidian-950 font-bold text-base transition-all shadow-xl shadow-gold-500/20 flex items-center justify-center gap-2">
                    <i class="fa-solid fa-calculator"></i>
                    Simular Orçamento Agora
                </a>
                <a href="#servicos" class="w-full sm:w-auto px-8 py-4 rounded-full border border-cream-200/40 hover:border-gold-400 text-cream-50 hover:text-gold-300 font-medium text-base transition-all backdrop-blur-sm">
                    Conhecer Nossos Serviços
                </a>
            </div>
        </div>

        <!-- Indicador de Rolagem -->
        <a href="#sobre" aria-label="Rolar para baixo" class="absolute bottom-8 left-1/2 -translate-x-1/2 text-gold-400 animate-bounce">
            <i class="fa-solid fa-chevron-down text-xl"></i>
        </a>
    </section>

    <!-- ================= SOBRE NÓS ================= -->
    <section id="sobre" class="py-20 lg:py-28 bg-cream-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="grid grid-cols-1 lg:grid-cols-2 gap-12 lg:gap-16 items-center">
                <!-- Coluna de Imagem -->
                <div class="relative">
                    <div class="rounded-2xl overflow-hidden shadow-2xl border-4 border-white">
                        <img src="https://images.unsplash.com/photo-1511795409834-ef04bbd61622?auto=format&fit=crop&w=1000&q=80" 
                             onerror="this.src='https://placehold.co/800x600/EFE8D8/181715?text=Nossa+Historia'" 
                             alt="Mesa posta elegante para evento" 
                             class="w-full h-[420px] sm:h-[500px] object-cover">
                    </div>
                    <!-- Selo Flutuante -->
                    <div class="absolute -bottom-6 -right-4 sm:right-6 bg-obsidian-900 text-cream-50 p-6 rounded-2xl shadow-xl border border-gold-500/30 max-w-[220px]">
                        <p class="font-serif text-4xl font-bold text-gold-400">+12 Anos</p>
                        <p class="text-xs text-cream-200 mt-1 leading-relaxed">De dedicação, carinho e perfeição realizando festas e casamentos.</p>
                    </div>
                </div>

                <!-- Coluna de Texto -->
                <div>
                    <span class="text-gold-600 font-semibold tracking-widest uppercase text-xs">Nossa Essência</span>
                    <h2 class="font-serif text-3xl sm:text-5xl font-bold text-obsidian-900 mt-2 mb-6 leading-tight">
                        Tudo o que sua festa precisa em um só lugar, com afeto e sofisticação.
                    </h2>
                    <p class="text-obsidian-800/80 text-base sm:text-lg leading-relaxed mb-6">
                        O <strong>Atelier Lumière</strong> nasceu da paixão por reunir pessoas e celebrar a vida. Entendemos que organizar um evento exige tempo e dedicação, por isso reunimos os quatro pilares fundamentais de uma grande festa sob a mesma curadoria.
                    </p>
                    <p class="text-obsidian-800/80 text-base leading-relaxed mb-8">
                        Desde o perfume das flores na decoração até o sabor inesquecível dos nossos salgados assados na hora, a elegância do atendimento dos nossos garçons e o olhar sensível do nosso estúdio de fotografia: cuidamos de tudo para que você seja apenas um convidado na sua própria festa.
                    </p>

                    <!-- Diferenciais -->
                    <div class="grid grid-cols-2 gap-6 pt-4 border-t border-cream-200">
                        <div class="flex items-start gap-3">
                            <div class="w-10 h-10 rounded-xl bg-gold-500/15 text-gold-600 flex items-center justify-center shrink-0">
                                <i class="fa-solid fa-gem"></i>
                            </div>
                            <div>
                                <h4 class="font-bold text-obsidian-900 text-sm">Gestão Integrada</h4>
                                <p class="text-xs text-obsidian-800/70 mt-0.5">Sincronia total entre buffet, salão e fotos.</p>
                            </div>
                        </div>
                        <div class="flex items-start gap-3">
                            <div class="w-10 h-10 rounded-xl bg-gold-500/15 text-gold-600 flex items-center justify-center shrink-0">
                                <i class="fa-solid fa-heart"></i>
                            </div>
                            <div>
                                <h4 class="font-bold text-obsidian-900 text-sm">Feito Sob Medida</h4>
                                <p class="text-xs text-obsidian-800/70 mt-0.5">Personalizamos cada detalhe ao seu estilo.</p>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- ================= NOSSOS SERVIÇOS ================= -->
    <section id="servicos" class="py-20 lg:py-28 bg-obsidian-950 text-cream-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="text-center max-w-3xl mx-auto mb-16">
                <span class="text-gold-400 font-semibold tracking-widest uppercase text-xs">O Que Oferecemos</span>
                <h2 class="font-serif text-3xl sm:text-5xl font-bold mt-2 mb-4">Nossos Quatro Pilares de Excelência</h2>
                <p class="text-cream-200/80 text-base">Contrate pacotes completos ou serviços individuais adaptados ao tamanho da sua celebração.</p>
            </div>

            <div class="grid grid-cols-1 md:grid-cols-2 gap-8">
                <!-- Card 1: Decoração -->
                <div class="bg-obsidian-900 rounded-2xl overflow-hidden border border-gold-500/20 hover:border-gold-400/60 transition-all group flex flex-col">
                    <div class="h-60 overflow-hidden relative">
                        <img src="https://images.unsplash.com/photo-1478146896981-b80fe463b330?auto=format&fit=crop&w=900&q=80" 
                             onerror="this.src='https://placehold.co/800x500/242220/D4AF37?text=Decoracao+Exclusiva'" 
                             alt="Decoração floral e iluminação" 
                             class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-500">
                        <div class="absolute top-4 left-4 bg-obsidian-950/80 backdrop-blur-md text-gold-400 px-3 py-1 rounded-full text-xs font-semibold border border-gold-500/30">
                            Cenografia & Design
                        </div>
                    </div>
                    <div class="p-8 flex-1 flex flex-col">
                        <div class="flex items-center gap-3 mb-3">
                            <i class="fa-solid fa-wand-magic-sparkles text-gold-400 text-xl"></i>
                            <h3 class="font-serif text-2xl font-bold text-cream-50">Decoração Personalizada</h3>
                        </div>
                        <p class="text-cream-200/80 text-sm leading-relaxed mb-6 flex-1">
                            Projetos cenográficos exclusivos para casamentos, 15 anos, aniversários e eventos corporativos. Trabalhamos com arranjos florais naturais, mobiliário sofisticado, painéis modernos e iluminação cênica aconchegante.
                        </p>
                        <ul class="space-y-2 text-xs text-cream-100 border-t border-obsidian-800 pt-4">
                            <li class="flex items-center gap-2"><i class="fa-solid fa-check text-gold-400"></i> Arranjos florais naturais e permanentes</li>
                            <li class="flex items-center gap-2"><i class="fa-solid fa-check text-gold-400"></i> Mesas de bolo, lounges e iluminação decorativa</li>
                        </ul>
                    </div>
                </div>

                <!-- Card 2: Buffet & Cascata de Chocolate -->
                <div class="bg-obsidian-900 rounded-2xl overflow-hidden border border-gold-500/20 hover:border-gold-400/60 transition-all group flex flex-col">
                    <div class="h-60 overflow-hidden relative">
                        <img src="https://images.unsplash.com/photo-1555244162-803834f70033?auto=format&fit=crop&w=900&q=80" 
                             onerror="this.src='https://placehold.co/800x500/242220/D4AF37?text=Buffet+e+Cascata+de+Chocolate'" 
                             alt="Buffet de salgados, doces e cascata de chocolate" 
                             class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-500">
                        <div class="absolute top-4 left-4 bg-obsidian-950/80 backdrop-blur-md text-gold-400 px-3 py-1 rounded-full text-xs font-semibold border border-gold-500/30">
                            Gastronomia Artesanal
                        </div>
                    </div>
                    <div class="p-8 flex-1 flex flex-col">
                        <div class="flex items-center gap-3 mb-3">
                            <i class="fa-solid fa-utensils text-gold-400 text-xl"></i>
                            <h3 class="font-serif text-2xl font-bold text-cream-50">Buffet, Doces & Cascata de Chocolate</h3>
                        </div>
                        <p class="text-cream-200/80 text-sm leading-relaxed mb-6 flex-1">
                            Cardápio irresistível preparado com ingredientes selecionados. Variedade completa de salgados finos fritos e assados na hora, doces tradicionais e gourmet, além da nossa famosa Cascata de Chocolate com frutas frescas da estação.
                        </p>
                        <ul class="space-y-2 text-xs text-cream-100 border-t border-obsidian-800 pt-4">
                            <li class="flex items-center gap-2"><i class="fa-solid fa-check text-gold-400"></i> Salgados tradicionais, folhados e gourmet quentinhos</li>
                            <li class="flex items-center gap-2"><i class="fa-solid fa-check text-gold-400"></i> Mesa de doces finos & Cascata de Chocolate Belga</li>
                        </ul>
                    </div>
                </div>

                <!-- Card 3: Equipe de Garçons -->
                <div class="bg-obsidian-900 rounded-2xl overflow-hidden border border-gold-500/20 hover:border-gold-400/60 transition-all group flex flex-col">
                    <div class="h-60 overflow-hidden relative">
                        <img src="https://images.unsplash.com/photo-1530103862676-de8c9debad1d?auto=format&fit=crop&w=900&q=80" 
                             onerror="this.src='https://placehold.co/800x500/242220/D4AF37?text=Servico+de+Garcons'" 
                             alt="Serviço de garçons e recepção" 
                             class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-500">
                        <div class="absolute top-4 left-4 bg-obsidian-950/80 backdrop-blur-md text-gold-400 px-3 py-1 rounded-full text-xs font-semibold border border-gold-500/30">
                            Hospitalidade & Etiqueta
                        </div>
                    </div>
                    <div class="p-8 flex-1 flex flex-col">
                        <div class="flex items-center gap-3 mb-3">
                            <i class="fa-solid fa-champagne-glasses text-gold-400 text-xl"></i>
                            <h3 class="font-serif text-2xl font-bold text-cream-50">Equipe de Garçons & Copeiras</h3>
                        </div>
                        <p class="text-cream-200/80 text-sm leading-relaxed mb-6 flex-1">
                            Profissionais treinados, uniformizados a rigor e sempre sorridentes para garantir que nenhum convidado fique sem atendimento. Cuidamos do serviço volantes de comidas, bebidas, organização de copa e limpeza contínua.
                        </p>
                        <ul class="space-y-2 text-xs text-cream-100 border-t border-obsidian-800 pt-4">
                            <li class="flex items-center gap-2"><i class="fa-solid fa-check text-gold-400"></i> Garçons experientes e devidamente uniformizados</li>
                            <li class="flex items-center gap-2"><i class="fa-solid fa-check text-gold-400"></i> Equipe de apoio de cozinha, fritadeira e copa</li>
                        </ul>
                    </div>
                </div>

                <!-- Card 4: Estúdio de Fotografia -->
                <div class="bg-obsidian-900 rounded-2xl overflow-hidden border border-gold-500/20 hover:border-gold-400/60 transition-all group flex flex-col">
                    <div class="h-60 overflow-hidden relative">
                        <img src="https://images.unsplash.com/photo-1516035069371-29a1b244cc32?auto=format&fit=crop&w=900&q=80" 
                             onerror="this.src='https://placehold.co/800x500/242220/D4AF37?text=Estudio+de+Fotografia'" 
                             alt="Fotógrafo registrando evento" 
                             class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-500">
                        <div class="absolute top-4 left-4 bg-obsidian-950/80 backdrop-blur-md text-gold-400 px-3 py-1 rounded-full text-xs font-semibold border border-gold-500/30">
                            Memórias Eternas
                        </div>
                    </div>
                    <div class="p-8 flex-1 flex flex-col">
                        <div class="flex items-center gap-3 mb-3">
                            <i class="fa-solid fa-camera-retro text-gold-400 text-xl"></i>
                            <h3 class="font-serif text-2xl font-bold text-cream-50">Estúdio de Fotografia</h3>
                        </div>
                        <p class="text-cream-200/80 text-sm leading-relaxed mb-6 flex-1">
                            Registros espontâneos e emocionantes de cada sorriso e abraço. Nosso estúdio oferece cobertura fotográfica completa do evento, ensaios pré-evento (pré-wedding ou 15 anos), galeria digital em alta resolução e álbuns diagramados.
                        </p>
                        <ul class="space-y-2 text-xs text-cream-100 border-t border-obsidian-800 pt-4">
                            <li class="flex items-center gap-2"><i class="fa-solid fa-check text-gold-400"></i> Cobertura completa com equipamentos profissionais</li>
                            <li class="flex items-center gap-2"><i class="fa-solid fa-check text-gold-400"></i> Entrega rápida de fotos tratadas e opção de álbum</li>
                        </ul>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- ================= GALERIA DE EVENTOS COM FILTROS ================= -->
    <section id="galeria" class="py-20 lg:py-28 bg-cream-100">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="text-center max-w-3xl mx-auto mb-12">
                <span class="text-gold-600 font-semibold tracking-widest uppercase text-xs">Portfólio</span>
                <h2 class="font-serif text-3xl sm:text-5xl font-bold text-obsidian-900 mt-2 mb-4">Momentos Que Já Realizamos</h2>
                <p class="text-obsidian-800/80 text-base">Explore nossos trabalhos filtrando por especialidade.</p>
            </div>

            <!-- Botões de Filtro -->
            <div id="gallery-filters" class="flex flex-wrap justify-center gap-3 mb-12">
                <button data-filter="todos" class="filter-btn active px-6 py-2.5 rounded-full text-sm font-semibold transition-all bg-obsidian-900 text-gold-400 shadow-md">
                    Todos os Registros
                </button>
                <button data-filter="decoracao" class="filter-btn px-6 py-2.5 rounded-full text-sm font-semibold transition-all bg-white text-obsidian-800 hover:bg-gold-500/20 border border-cream-200">
                    Decoração
                </button>
                <button data-filter="buffet" class="filter-btn px-6 py-2.5 rounded-full text-sm font-semibold transition-all bg-white text-obsidian-800 hover:bg-gold-500/20 border border-cream-200">
                    Buffet & Cascata
                </button>
                <button data-filter="garcons" class="filter-btn px-6 py-2.5 rounded-full text-sm font-semibold transition-all bg-white text-obsidian-800 hover:bg-gold-500/20 border border-cream-200">
                    Equipe & Serviço
                </button>
                <button data-filter="fotografia" class="filter-btn px-6 py-2.5 rounded-full text-sm font-semibold transition-all bg-white text-obsidian-800 hover:bg-gold-500/20 border border-cream-200">
                    Estúdio Fotográfico
                </button>
            </div>

            <!-- Grid da Galeria -->
            <div id="gallery-grid" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-6">
                <!-- Item 1 -->
                <div class="gallery-item group relative rounded-2xl overflow-hidden shadow-lg bg-obsidian-900 h-72" data-category="decoracao">
                    <img src="https://images.unsplash.com/photo-1519741497674-611481863552?auto=format&fit=crop&w=800&q=80" 
                         onerror="this.src='https://placehold.co/600x400/181715/C5A059?text=Decoracao+Casamento'" 
                         alt="Decoração de casamento" class="w-full h-full object-cover group-hover:scale-110 transition-transform duration-500 opacity-90">
                    <div class="absolute inset-0 bg-gradient-to-t from-obsidian-950/90 via-transparent to-transparent flex flex-col justify-end p-6">
                        <span class="text-gold-400 text-xs uppercase tracking-wider font-semibold">Decoração</span>
                        <h4 class="font-serif text-xl font-bold text-white">Cerimônia Clássica em Dourado</h4>
                    </div>
                </div>

                <!-- Item 2 -->
                <div class="gallery-item group relative rounded-2xl overflow-hidden shadow-lg bg-obsidian-900 h-72" data-category="buffet">
                    <img src="https://images.unsplash.com/photo-1541592106381-b31e9677c0e5?auto=format&fit=crop&w=800&q=80" 
                         onerror="this.src='https://placehold.co/600x400/181715/C5A059?text=Salgados+e+Petiscos'" 
                         alt="Salgados e petiscos" class="w-full h-full object-cover group-hover:scale-110 transition-transform duration-500 opacity-90">
                    <div class="absolute inset-0 bg-gradient-to-t from-obsidian-950/90 via-transparent to-transparent flex flex-col justify-end p-6">
                        <span class="text-gold-400 text-xs uppercase tracking-wider font-semibold">Buffet</span>
                        <h4 class="font-serif text-xl font-bold text-white">Seleção de Salgados Finos & Folhados</h4>
                    </div>
                </div>

                <!-- Item 3 -->
                <div class="gallery-item group relative rounded-2xl overflow-hidden shadow-lg bg-obsidian-900 h-72" data-category="fotografia">
                    <img src="https://images.unsplash.com/photo-1520854221256-17451cc331bf?auto=format&fit=crop&w=800&q=80" 
                         onerror="this.src='https://placehold.co/600x400/181715/C5A059?text=Ensaio+Fotografico'" 
                         alt="Fotografia de noivos" class="w-full h-full object-cover group-hover:scale-110 transition-transform duration-500 opacity-90">
                    <div class="absolute inset-0 bg-gradient-to-t from-obsidian-950/90 via-transparent to-transparent flex flex-col justify-end p-6">
                        <span class="text-gold-400 text-xs uppercase tracking-wider font-semibold">Estúdio de Fotografia</span>
                        <h4 class="font-serif text-xl font-bold text-white">Ensaio & Cobertura Emocional</h4>
                    </div>
                </div>

                <!-- Item 4 -->
                <div class="gallery-item group relative rounded-2xl overflow-hidden shadow-lg bg-obsidian-900 h-72" data-category="buffet">
                    <img src="https://images.unsplash.com/photo-1578985545062-69928b1d9587?auto=format&fit=crop&w=800&q=80" 
                         onerror="this.src='https://placehold.co/600x400/181715/C5A059?text=Doces+e+Chocolate'" 
                         alt="Doces e chocolate" class="w-full h-full object-cover group-hover:scale-110 transition-transform duration-500 opacity-90">
                    <div class="absolute inset-0 bg-gradient-to-t from-obsidian-950/90 via-transparent to-transparent flex flex-col justify-end p-6">
                        <span class="text-gold-400 text-xs uppercase tracking-wider font-semibold">Buffet & Cascata</span>
                        <h4 class="font-serif text-xl font-bold text-white">Doces Finos & Cascata de Chocolate</h4>
                    </div>
                </div>

                <!-- Item 5 -->
                <div class="gallery-item group relative rounded-2xl overflow-hidden shadow-lg bg-obsidian-900 h-72" data-category="garcons">
                    <img src="https://images.unsplash.com/photo-1514362545857-3bc16c4c7d1b?auto=format&fit=crop&w=800&q=80" 
                         onerror="this.src='https://placehold.co/600x400/181715/C5A059?text=Servico+de+Garcons'" 
                         alt="Serviço de bebidas e garçons" class="w-full h-full object-cover group-hover:scale-110 transition-transform duration-500 opacity-90">
                    <div class="absolute inset-0 bg-gradient-to-t from-obsidian-950/90 via-transparent to-transparent flex flex-col justify-end p-6">
                        <span class="text-gold-400 text-xs uppercase tracking-wider font-semibold">Equipe de Garçons</span>
                        <h4 class="font-serif text-xl font-bold text-white">Atendimento Volante & Coquetelaria</h4>
                    </div>
                </div>

                <!-- Item 6 -->
                <div class="gallery-item group relative rounded-2xl overflow-hidden shadow-lg bg-obsidian-900 h-72" data-category="decoracao">
                    <img src="https://images.unsplash.com/photo-1464366400600-7168b8af9bc3?auto=format&fit=crop&w=800&q=80" 
                         onerror="this.src='https://placehold.co/600x400/181715/C5A059?text=Festa+15+Anos'" 
                         alt="Salão decorado para festa" class="w-full h-full object-cover group-hover:scale-110 transition-transform duration-500 opacity-90">
                    <div class="absolute inset-0 bg-gradient-to-t from-obsidian-950/90 via-transparent to-transparent flex flex-col justify-end p-6">
                        <span class="text-gold-400 text-xs uppercase tracking-wider font-semibold">Decoração</span>
                        <h4 class="font-serif text-xl font-bold text-white">Recepção Nocturne & Iluminação</h4>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- ================= SIMULADOR / CALCULADORA DE ORÇAMENTO ================= -->
    <section id="simulador" class="py-20 lg:py-28 bg-cream-50">
        <div class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="text-center max-w-3xl mx-auto mb-14">
                <span class="text-gold-600 font-semibold tracking-widest uppercase text-xs">Planejamento Transparente</span>
                <h2 class="font-serif text-3xl sm:text-5xl font-bold text-obsidian-900 mt-2 mb-4">Simulador de Orçamento</h2>
                <p class="text-obsidian-800/80 text-base">Selecione a quantidade de convidados e marque os serviços desejados para ter uma estimativa imediata do seu evento.</p>
            </div>

            <div class="bg-white rounded-3xl shadow-2xl border border-cream-200 overflow-hidden grid grid-cols-1 lg:grid-cols-12">
                <!-- Controles (Esquerda) -->
                <div class="lg:col-span-7 p-6 sm:p-10 space-y-8">
                    <!-- Controle de Convidados -->
                    <div>
                        <div class="flex justify-between items-center mb-3">
                            <label for="guest-slider" class="font-bold text-obsidian-900 text-base flex items-center gap-2">
                                <i class="fa-solid fa-users text-gold-600"></i>
                                Número de Convidados
                            </label>
                            <span id="guest-count-display" class="px-4 py-1 rounded-full bg-gold-500/15 text-gold-700 font-bold text-lg">
                                80 pessoas
                            </span>
                        </div>
                        <input type="range" id="guest-slider" min="20" max="300" step="10" value="80" 
                               class="w-full h-2.5 bg-cream-200 rounded-lg appearance-none cursor-pointer accent-gold-500">
                        <div class="flex justify-between text-xs text-obsidian-800/60 mt-2">
                            <span>20 (Intimista)</span>
                            <span>150 (Médio)</span>
                            <span>300 (Grande Porte)</span>
                        </div>
                    </div>

                    <!-- Seleção de Serviços -->
                    <div>
                        <h3 class="font-bold text-obsidian-900 text-base mb-4">Escolha os Serviços Desejados:</h3>
                        <div class="space-y-3">
                            <!-- Opção Decoração -->
                            <label class="flex items-center justify-between p-4 rounded-2xl border border-cream-200 hover:border-gold-400 cursor-pointer transition-all bg-cream-50/50">
                                <div class="flex items-center gap-3.5">
                                    <input type="checkbox" id="srv-decoracao" class="service-checkbox w-5 h-5 rounded accent-gold-500 cursor-pointer" checked>
                                    <div>
                                        <span class="font-bold text-obsidian-900 block text-sm sm:text-base">Decoração Completa</span>
                                        <span class="text-xs text-obsidian-800/70">Arranjos florais, mesa principal e iluminação</span>
                                    </div>
                                </div>
                                <span class="text-xs font-semibold text-gold-700 bg-gold-500/10 px-3 py-1 rounded-full">Pacote Base</span>
                            </label>

                            <!-- Opção Buffet Salgados e Doces -->
                            <label class="flex items-center justify-between p-4 rounded-2xl border border-cream-200 hover:border-gold-400 cursor-pointer transition-all bg-cream-50/50">
                                <div class="flex items-center gap-3.5">
                                    <input type="checkbox" id="srv-buffet" class="service-checkbox w-5 h-5 rounded accent-gold-500 cursor-pointer" checked>
                                    <div>
                                        <span class="font-bold text-obsidian-900 block text-sm sm:text-base">Buffet de Salgados & Doces</span>
                                        <span class="text-xs text-obsidian-800/70">Salgados fritos/assados na hora + doces finos</span>
                                    </div>
                                </div>
                                <span class="text-xs font-semibold text-gold-700 bg-gold-500/10 px-3 py-1 rounded-full">Por pessoa</span>
                            </label>

                            <!-- Opção Cascata de Chocolate -->
                            <label class="flex items-center justify-between p-4 rounded-2xl border border-cream-200 hover:border-gold-400 cursor-pointer transition-all bg-cream-50/50">
                                <div class="flex items-center gap-3.5">
                                    <input type="checkbox" id="srv-cascata" class="service-checkbox w-5 h-5 rounded accent-gold-500 cursor-pointer" checked>
                                    <div>
                                        <span class="font-bold text-obsidian-900 block text-sm sm:text-base">Cascata de Chocolate</span>
                                        <span class="text-xs text-obsidian-800/70">Chocolate derretido + espetinhos de frutas da estação</span>
                                    </div>
                                </div>
                                <span class="text-xs font-semibold text-gold-700 bg-gold-500/10 px-3 py-1 rounded-full">Adicional</span>
                            </label>

                            <!-- Opção Garçons -->
                            <label class="flex items-center justify-between p-4 rounded-2xl border border-cream-200 hover:border-gold-400 cursor-pointer transition-all bg-cream-50/50">
                                <div class="flex items-center gap-3.5">
                                    <input type="checkbox" id="srv-garcons" class="service-checkbox w-5 h-5 rounded accent-gold-500 cursor-pointer" checked>
                                    <div>
                                        <span class="font-bold text-obsidian-900 block text-sm sm:text-base">Equipe de Garçons & Copeiras</span>
                                        <span class="text-xs text-obsidian-800/70">Proporção ideal de profissionais por convidado</span>
                                    </div>
                                </div>
                                <span class="text-xs font-semibold text-gold-700 bg-gold-500/10 px-3 py-1 rounded-full">Por equipe</span>
                            </label>

                            <!-- Opção Estúdio Fotografia -->
                            <label class="flex items-center justify-between p-4 rounded-2xl border border-cream-200 hover:border-gold-400 cursor-pointer transition-all bg-cream-50/50">
                                <div class="flex items-center gap-3.5">
                                    <input type="checkbox" id="srv-foto" class="service-checkbox w-5 h-5 rounded accent-gold-500 cursor-pointer">
                                    <div>
                                        <span class="font-bold text-obsidian-900 block text-sm sm:text-base">Estúdio de Fotografia</span>
                                        <span class="text-xs text-obsidian-800/70">Cobertura completa + fotos digitais em alta resolução</span>
                                    </div>
                                </div>
                                <span class="text-xs font-semibold text-gold-700 bg-gold-500/10 px-3 py-1 rounded-full">Cobertura</span>
                            </label>
                        </div>
                    </div>
                </div>

                <!-- Resumo Financeiro (Direita) -->
                <div class="lg:col-span-5 bg-obsidian-950 text-cream-50 p-6 sm:p-10 flex flex-col justify-between">
                    <div>
                        <span class="text-gold-400 text-xs uppercase tracking-widest font-semibold">Resumo da Simulação</span>
                        <h3 class="font-serif text-2xl font-bold mt-1 mb-6">Investimento Estimado</h3>

                        <div id="simulator-breakdown" class="space-y-3 text-sm border-b border-obsidian-800 pb-6 mb-6">
                            <!-- Preenchido dinamicamente via JavaScript -->
                        </div>

                        <div id="combo-badge" class="hidden mb-6 p-3 rounded-xl bg-gold-500/15 border border-gold-400/40 text-gold-300 text-xs flex items-center gap-2.5">
                            <i class="fa-solid fa-sparkles text-base"></i>
                            <span><strong>Desconto Combo Aplicado (10%):</strong> Você selecionou 4 ou mais serviços!</span>
                        </div>
                    </div>

                    <div>
                        <div class="mb-6">
                            <span class="text-xs text-cream-200/70 block">Valor Total Estimado:</span>
                            <span id="total-price" class="font-serif text-4xl sm:text-5xl font-bold text-gold-400">R$ 0,00</span>
                            <span id="per-guest-price" class="text-xs text-cream-200/70 block mt-1">Média de R$ 0,00 por convidado</span>
                        </div>

                        <button id="transfer-quote-btn" type="button" class="w-full py-4 px-6 rounded-full bg-gold-500 hover:bg-gold-400 text-obsidian-950 font-bold text-sm transition-all shadow-lg shadow-gold-500/20 flex items-center justify-center gap-2">
                            <span>Enviar Esta Simulação para Contato</span>
                            <i class="fa-solid fa-arrow-right"></i>
                        </button>
                        <p class="text-[11px] text-cream-200/50 text-center mt-3">
                            *Valores aproximados para referência. O orçamento oficial será enviado após análise da data e local.
                        </p>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- ================= DEPOIMENTOS ================= -->
    <section id="depoimentos" class="py-20 lg:py-28 bg-cream-100 border-t border-cream-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="text-center max-w-3xl mx-auto mb-16">
                <span class="text-gold-600 font-semibold tracking-widest uppercase text-xs">Histórias Reais</span>
                <h2 class="font-serif text-3xl sm:text-5xl font-bold text-obsidian-900 mt-2 mb-4">O Que Dizem Nossos Clientes</h2>
                <p class="text-obsidian-800/80 text-base">A satisfação de quem confiou seus momentos mais preciosos à nossa equipe.</p>
            </div>

            <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
                <!-- Depoimento 1 -->
                <div class="bg-white p-8 rounded-2xl shadow-lg border border-cream-200 flex flex-col justify-between">
                    <div>
                        <div class="flex text-gold-400 text-sm mb-4">
                            <i class="fa-solid fa-star"></i><i class="fa-solid fa-star"></i><i class="fa-solid fa-star"></i><i class="fa-solid fa-star"></i><i class="fa-solid fa-star"></i>
                        </div>
                        <p class="text-obsidian-800/90 text-sm italic leading-relaxed mb-6">
                            "Contratamos o pacote completo para o casamento da minha filha e foi impecável! Os salgados chegavam quentinhos nas mesas, a cascata de chocolate foi o sucesso da noite e a decoração parecia coisa de cinema."
                        </p>
                    </div>
                    <div class="flex items-center gap-3 border-t border-cream-100 pt-4">
                        <div class="w-11 h-11 rounded-full bg-obsidian-900 text-gold-400 font-serif font-bold flex items-center justify-center text-lg">
                            MC
                        </div>
                        <div>
                            <h4 class="font-bold text-obsidian-900 text-sm">Mariana Costa</h4>
                            <span class="text-xs text-obsidian-800/60">Casamento • 150 convidados</span>
                        </div>
                    </div>
                </div>

                <!-- Depoimento 2 -->
                <div class="bg-white p-8 rounded-2xl shadow-lg border border-cream-200 flex flex-col justify-between">
                    <div>
                        <div class="flex text-gold-400 text-sm mb-4">
                            <i class="fa-solid fa-star"></i><i class="fa-solid fa-star"></i><i class="fa-solid fa-star"></i><i class="fa-solid fa-star"></i><i class="fa-solid fa-star"></i>
                        </div>
                        <p class="text-obsidian-800/90 text-sm italic leading-relaxed mb-6">
                            "Ter o estúdio de fotografia junto com a decoração e o buffet facilitou muito a minha vida! Os garçons foram extremamente educados e atentos com os idosos da família. Recomendo de olhos fechados."
                        </p>
                    </div>
                    <div class="flex items-center gap-3 border-t border-cream-100 pt-4">
                        <div class="w-11 h-11 rounded-full bg-obsidian-900 text-gold-400 font-serif font-bold flex items-center justify-center text-lg">
                            RA
                        </div>
                        <div>
                            <h4 class="font-bold text-obsidian-900 text-sm">Ricardo & Amanda</h4>
                            <span class="text-xs text-obsidian-800/60">Bodas de Prata • 90 convidados</span>
                        </div>
                    </div>
                </div>

                <!-- Depoimento 3 -->
                <div class="bg-white p-8 rounded-2xl shadow-lg border border-cream-200 flex flex-col justify-between">
                    <div>
                        <div class="flex text-gold-400 text-sm mb-4">
                            <i class="fa-solid fa-star"></i><i class="fa-solid fa-star"></i><i class="fa-solid fa-star"></i><i class="fa-solid fa-star"></i><i class="fa-solid fa-star"></i>
                        </div>
                        <p class="text-obsidian-800/90 text-sm italic leading-relaxed mb-6">
                            "A festa de 15 anos da minha filha foi mágica. Os doces finos eram deliciosos e as fotos ficaram prontas super rápido, com uma qualidade incrível. Carinho e profissionalismo em cada detalhe!"
                        </p>
                    </div>
                    <div class="flex items-center gap-3 border-t border-cream-100 pt-4">
                        <div class="w-11 h-11 rounded-full bg-obsidian-900 text-gold-400 font-serif font-bold flex items-center justify-center text-lg">
                            FS
                        </div>
                        <div>
                            <h4 class="font-bold text-obsidian-900 text-sm">Fernanda Silveira</h4>
                            <span class="text-xs text-obsidian-800/60">Festa de 15 Anos • 120 convidados</span>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- ================= FORMULÁRIO DE CONTATO / ORÇAMENTO ================= -->
    <section id="contato" class="py-20 lg:py-28 bg-obsidian-950 text-cream-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-start">
                <!-- Informações de Contato -->
                <div class="lg:col-span-5 space-y-8">
                    <div>
                        <span class="text-gold-400 font-semibold tracking-widest uppercase text-xs">Fale Conosco</span>
                        <h2 class="font-serif text-3xl sm:text-5xl font-bold mt-2 mb-4">Vamos Planejar Seu Evento?</h2>
                        <p class="text-cream-200/80 text-base leading-relaxed">
                            Preencha o formulário ao lado com os detalhes da sua festa. Nossa equipe entrará em contato rapidamente com uma proposta personalizada e disponibilidade de data.
                        </p>
                    </div>

                    <div class="space-y-5">
                        <div class="flex items-start gap-4">
                            <div class="w-12 h-12 rounded-2xl bg-obsidian-900 border border-gold-500/30 text-gold-400 flex items-center justify-center shrink-0">
                                <i class="fa-brands fa-whatsapp text-xl"></i>
                            </div>
                            <div>
                                <h4 class="font-bold text-cream-50">WhatsApp & Telefone</h4>
                                <p class="text-sm text-cream-200/70">(41) 99999-8888</p>
                                <span class="text-xs text-gold-400">Atendimento de Seg a Sáb, das 9h às 19h</span>
                            </div>
                        </div>

                        <div class="flex items-start gap-4">
                            <div class="w-12 h-12 rounded-2xl bg-obsidian-900 border border-gold-500/30 text-gold-400 flex items-center justify-center shrink-0">
                                <i class="fa-solid fa-envelope text-lg"></i>
                            </div>
                            <div>
                                <h4 class="font-bold text-cream-50">E-mail Comercial</h4>
                                <p class="text-sm text-cream-200/70">contato@atelierlumiere.com.br</p>
                            </div>
                        </div>

                        <div class="flex items-start gap-4">
                            <div class="w-12 h-12 rounded-2xl bg-obsidian-900 border border-gold-500/30 text-gold-400 flex items-center justify-center shrink-0">
                                <i class="fa-solid fa-location-dot text-lg"></i>
                            </div>
                            <div>
                                <h4 class="font-bold text-cream-50">Nosso Atelier & Estúdio</h4>
                                <p class="text-sm text-cream-200/70">Av. República Argentina, 1500 - Água Verde, Curitiba - PR</p>
                            </div>
                        </div>
                    </div>
                </div>

                <!-- Formulário -->
                <div class="lg:col-span-7 bg-obsidian-900 p-6 sm:p-10 rounded-3xl border border-gold-500/20 shadow-2xl">
                    <!-- Mensagem de Sucesso (Oculta inicialmente) -->
                    <div id="form-success-box" class="hidden text-center py-10 space-y-4">
                        <div class="w-16 h-16 rounded-full bg-emerald-500/20 text-emerald-400 border border-emerald-500/40 flex items-center justify-center mx-auto text-3xl">
                            <i class="fa-solid fa-check"></i>
                        </div>
                        <h3 class="font-serif text-3xl font-bold text-cream-50">Solicitação Enviada com Sucesso!</h3>
                        <p id="success-summary-text" class="text-cream-200/80 text-sm max-w-md mx-auto leading-relaxed"></p>
                        <button id="new-quote-btn" type="button" class="mt-4 px-6 py-3 rounded-full border border-gold-400 text-gold-400 hover:bg-gold-400 hover:text-obsidian-950 text-sm font-semibold transition-all">
                            Fazer Nova Solicitação
                        </button>
                    </div>

                    <!-- Formulário Interativo -->
                    <form id="contact-form" novalidate class="space-y-5">
                        <div class="grid grid-cols-1 sm:grid-cols-2 gap-5">
                            <div>
                                <label for="client-name" class="block text-xs font-semibold uppercase tracking-wider text-cream-200 mb-2">Seu Nome Completo *</label>
                                <input type="text" id="client-name" required placeholder="Ex: Ana Paula Silva"
                                       class="w-full px-4 py-3 rounded-xl bg-obsidian-950 border border-obsidian-800 focus:border-gold-400 focus:outline-none text-cream-50 text-sm">
                                <span class="error-msg hidden text-xs text-rose-400 mt-1">Por favor, informe seu nome.</span>
                            </div>
                            <div>
                                <label for="client-phone" class="block text-xs font-semibold uppercase tracking-wider text-cream-200 mb-2">WhatsApp / Telefone *</label>
                                <input type="tel" id="client-phone" required placeholder="(41) 99999-9999"
                                       class="w-full px-4 py-3 rounded-xl bg-obsidian-950 border border-obsidian-800 focus:border-gold-400 focus:outline-none text-cream-50 text-sm">
                                <span class="error-msg hidden text-xs text-rose-400 mt-1">Informe um telefone válido.</span>
                            </div>
                        </div>

                        <div class="grid grid-cols-1 sm:grid-cols-3 gap-5">
                            <div>
                                <label for="client-email" class="block text-xs font-semibold uppercase tracking-wider text-cream-200 mb-2">E-mail *</label>
                                <input type="email" id="client-email" required placeholder="voce@email.com"
                                       class="w-full px-4 py-3 rounded-xl bg-obsidian-950 border border-obsidian-800 focus:border-gold-400 focus:outline-none text-cream-50 text-sm">
                                <span class="error-msg hidden text-xs text-rose-400 mt-1">Informe um e-mail válido.</span>
                            </div>
                            <div>
                                <label for="event-type" class="block text-xs font-semibold uppercase tracking-wider text-cream-200 mb-2">Tipo de Evento</label>
                                <select id="event-type" class="w-full px-4 py-3 rounded-xl bg-obsidian-950 border border-obsidian-800 focus:border-gold-400 focus:outline-none text-cream-50 text-sm">
                                    <option value="Casamento">Casamento</option>
                                    <option value="Aniversário / 15 Anos">Aniversário / 15 Anos</option>
                                    <option value="Festa Infantil">Festa Infantil</option>
                                    <option value="Formatura">Formatura</option>
                                    <option value="Evento Corporativo">Evento Corporativo</option>
                                    <option value="Outro">Outro</option>
                                </select>
                            </div>
                            <div>
                                <label for="event-date" class="block text-xs font-semibold uppercase tracking-wider text-cream-200 mb-2">Data Prevista *</label>
                                <input type="date" id="event-date" required
                                       class="w-full px-4 py-3 rounded-xl bg-obsidian-950 border border-obsidian-800 focus:border-gold-400 focus:outline-none text-cream-50 text-sm">
                                <span class="error-msg hidden text-xs text-rose-400 mt-1">Selecione uma data.</span>
                            </div>
                        </div>

                        <div>
                            <label for="client-message" class="block text-xs font-semibold uppercase tracking-wider text-cream-200 mb-2">Detalhes do Evento & Serviços de Interesse</label>
                            <textarea id="client-message" rows="4" placeholder="Conte-nos sobre o local, número estimado de convidados, estilo da decoração ou dúvidas sobre o buffet e fotografia..."
                                      class="w-full px-4 py-3 rounded-xl bg-obsidian-950 border border-obsidian-800 focus:border-gold-400 focus:outline-none text-cream-50 text-sm"></textarea>
                        </div>

                        <button type="submit" class="w-full py-4 px-8 rounded-full bg-gold-500 hover:bg-gold-400 text-obsidian-950 font-bold text-base transition-all shadow-xl shadow-gold-500/20 flex items-center justify-center gap-2">
                            <i class="fa-solid fa-paper-plane"></i>
                            <span>Solicitar Orçamento Personalizado</span>
                        </button>
                    </form>
                </div>
            </div>
        </div>
    </section>

    <!-- ================= RODAPÉ ================= -->
    <footer class="bg-obsidian-950 border-t border-obsidian-800 py-10 text-center text-cream-200/60 text-xs">
        <div class="max-w-7xl mx-auto px-4 flex flex-col sm:flex-row justify-between items-center gap-4">
            <div class="flex items-center gap-2">
                <i class="fa-solid fa-crown text-gold-400"></i>
                <span class="font-serif text-base font-bold text-cream-50 tracking-wider">ATELIER LUMIÈRE</span>
            </div>
            <p>&copy; 2026 Atelier Lumière Eventos & Gastronomia. Todos os direitos reservados.</p>
            <div class="flex space-x-4 text-base text-gold-400">
                <a href="#inicio" aria-label="Instagram" class="hover:text-cream-50 transition-colors"><i class="fa-brands fa-instagram"></i></a>
                <a href="#inicio" aria-label="Facebook" class="hover:text-cream-50 transition-colors"><i class="fa-brands fa-facebook"></i></a>
                <a href="#contato" aria-label="WhatsApp" class="hover:text-cream-50 transition-colors"><i class="fa-brands fa-whatsapp"></i></a>
            </div>
        </div>
    </footer>

    <!-- ================= LÓGICA JAVASCRIPT ================= -->
    <script>
        document.addEventListener('DOMContentLoaded', () => {
            // 1. MENU MOBILE
            const mobileMenuBtn = document.getElementById('mobile-menu-btn');
            const mobileMenu = document.getElementById('mobile-menu');
            const mobileLinks = document.querySelectorAll('.mobile-link');

            mobileMenuBtn.addEventListener('click', () => {
                mobileMenu.classList.toggle('hidden');
            });

            mobileLinks.forEach(link => {
                link.addEventListener('click', () => {
                    mobileMenu.classList.add('hidden');
                });
            });

            // 2. FILTRO INTERATIVO DA GALERIA
            const filterBtns = document.querySelectorAll('.filter-btn');
            const galleryItems = document.querySelectorAll('.gallery-item');

            filterBtns.forEach(btn => {
                btn.addEventListener('click', () => {
                    // Atualiza visual dos botões
                    filterBtns.forEach(b => {
                        b.classList.remove('bg-obsidian-900', 'text-gold-400', 'shadow-md');
                        b.classList.add('bg-white', 'text-obsidian-800', 'border', 'border-cream-200');
                    });
                    btn.classList.remove('bg-white', 'text-obsidian-800', 'border', 'border-cream-200');
                    btn.classList.add('bg-obsidian-900', 'text-gold-400', 'shadow-md');

                    const selectedFilter = btn.getAttribute('data-filter');

                    galleryItems.forEach(item => {
                        const category = item.getAttribute('data-category');
                        if (selectedFilter === 'todos' || category === selectedFilter) {
                            item.classList.remove('hidden');
                        } else {
                            item.classList.add('hidden');
                        }
                    });
                });
            });

            // 3. SIMULADOR / CALCULADORA DE ORÇAMENTO
            const guestSlider = document.getElementById('guest-slider');
            const guestCountDisplay = document.getElementById('guest-count-display');
            const chkDecoracao = document.getElementById('srv-decoracao');
            const chkBuffet = document.getElementById('srv-buffet');
            const chkCascata = document.getElementById('srv-cascata');
            const chkGarcons = document.getElementById('srv-garcons');
            const chkFoto = document.getElementById('srv-foto');
            const checkboxes = document.querySelectorAll('.service-checkbox');

            const breakdownContainer = document.getElementById('simulator-breakdown');
            const totalPriceEl = document.getElementById('total-price');
            const perGuestPriceEl = document.getElementById('per-guest-price');
            const comboBadge = document.getElementById('combo-badge');

            const formatBRL = (value) => {
                return value.toLocaleString('pt-BR', { style: 'currency', currency: 'BRL' });
            };

            let currentSimulationSummary = '';

            function calculateEstimate() {
                const guests = parseInt(guestSlider.value, 10);
                guestCountDisplay.textContent = `${guests} pessoas`;

                let subtotal = 0;
                let selectedCount = 0;
                let breakdownHTML = '';
                let summaryLines = [`Convidados: ${guests} pessoas`];

                // Cálculo Decoração (Base fixa + proporcional ao porte)
                if (chkDecoracao.checked) {
                    const price = 1400 + (guests * 12);
                    subtotal += price;
                    selectedCount++;
                    breakdownHTML += `<div class="flex justify-between"><span>Decoração Personalizada</span><span class="font-semibold text-cream-50">${formatBRL(price)}</span></div>`;
                    summaryLines.push(`- Decoração Personalizada (${formatBRL(price)})`);
                }

                // Cálculo Buffet (Salgados + Doces por pessoa)
                if (chkBuffet.checked) {
                    const price = guests * 55;
                    subtotal += price;
                    selectedCount++;
                    breakdownHTML += `<div class="flex justify-between"><span>Buffet Salgados & Doces</span><span class="font-semibold text-cream-50">${formatBRL(price)}</span></div>`;
                    summaryLines.push(`- Buffet Salgados & Doces (${formatBRL(price)})`);
                }

                // Cálculo Cascata de Chocolate
                if (chkCascata.checked) {
                    const price = 550 + (guests * 9);
                    subtotal += price;
                    selectedCount++;
                    breakdownHTML += `<div class="flex justify-between"><span>Cascata de Chocolate & Frutas</span><span class="font-semibold text-cream-50">${formatBRL(price)}</span></div>`;
                    summaryLines.push(`- Cascata de Chocolate (${formatBRL(price)})`);
                }

                // Cálculo Garçons (1 profissional a cada 25 convidados + copeira)
                if (chkGarcons.checked) {
                    const waitersNeeded = Math.max(2, Math.ceil(guests / 25));
                    const price = (waitersNeeded * 240) + 220; // Garçons + apoio cozinha
                    subtotal += price;
                    selectedCount++;
                    breakdownHTML += `<div class="flex justify-between"><span>Equipe (${waitersNeeded} garçons + copa)</span><span class="font-semibold text-cream-50">${formatBRL(price)}</span></div>`;
                    summaryLines.push(`- Equipe de Garçons e Copa (${formatBRL(price)})`);
                }

                // Cálculo Estúdio de Fotografia
                if (chkFoto.checked) {
                    const price = guests > 120 ? 2100 : 1650;
                    subtotal += price;
                    selectedCount++;
                    breakdownHTML += `<div class="flex justify-between"><span>Estúdio de Fotografia</span><span class="font-semibold text-cream-50">${formatBRL(price)}</span></div>`;
                    summaryLines.push(`- Estúdio de Fotografia (${formatBRL(price)})`);
                }

                if (selectedCount === 0) {
                    breakdownHTML = `<p class="text-cream-200/60 italic">Selecione ao menos um serviço ao lado para visualizar os valores.</p>`;
                }

                // Desconto combo de 10% ao selecionar 4 ou mais serviços
                let finalTotal = subtotal;
                if (selectedCount >= 4) {
                    finalTotal = subtotal * 0.90;
                    comboBadge.classList.remove('hidden');
                    summaryLines.push(`* Desconto Combo 10% aplicado!`);
                } else {
                    comboBadge.classList.add('hidden');
                }

                breakdownContainer.innerHTML = breakdownHTML;
                totalPriceEl.textContent = formatBRL(finalTotal);
                const perGuest = guests > 0 ? (finalTotal / guests) : 0;
                perGuestPriceEl.textContent = `Média de ${formatBRL(perGuest)} por convidado`;

                summaryLines.push(`Estimativa Total: ${formatBRL(finalTotal)}`);
                currentSimulationSummary = summaryLines.join('\n');
            }

            guestSlider.addEventListener('input', calculateEstimate);
            checkboxes.forEach(chk => chk.addEventListener('change', calculateEstimate));
            calculateEstimate(); // Inicializa cálculo

            // Transferir simulação para o formulário de contato
            const transferBtn = document.getElementById('transfer-quote-btn');
            const messageInput = document.getElementById('client-message');

            transferBtn.addEventListener('click', () => {
                messageInput.value = `Olá! Fiz uma simulação no site e gostaria de verificar disponibilidade para:\n\n${currentSimulationSummary}\n\nAguardo retorno!`;
                document.getElementById('contato').scrollIntoView({ behavior: 'smooth' });
                setTimeout(() => document.getElementById('client-name').focus(), 600);
            });

            // 4. VALIDAÇÃO E ENVIO DO FORMULÁRIO DE CONTATO
            const contactForm = document.getElementById('contact-form');
            const successBox = document.getElementById('form-success-box');
            const successSummaryText = document.getElementById('success-summary-text');
            const newQuoteBtn = document.getElementById('new-quote-btn');

            // Máscara simples de telefone brasileiro
            const phoneInput = document.getElementById('client-phone');
            phoneInput.addEventListener('input', (e) => {
                let v = e.target.value.replace(/\D/g, '').slice(0, 11);
                if (v.length > 6) {
                    v = `(${v.slice(0, 2)}) ${v.slice(2, 7)}-${v.slice(7)}`;
                } else if (v.length > 2) {
                    v = `(${v.slice(0, 2)}) ${v.slice(2)}`;
                }
                e.target.value = v;
            });

            contactForm.addEventListener('submit', (e) => {
                e.preventDefault();
                let isValid = true;

                const nameInput = document.getElementById('client-name');
                const emailInput = document.getElementById('client-email');
                const dateInput = document.getElementById('event-date');
                const eventType = document.getElementById('event-type').value;

                // Validação Nome
                if (nameInput.value.trim().length < 3) {
                    nameInput.nextElementSibling.classList.remove('hidden');
                    isValid = false;
                } else {
                    nameInput.nextElementSibling.classList.add('hidden');
                }

                // Validação Telefone
                if (phoneInput.value.replace(/\D/g, '').length < 10) {
                    phoneInput.nextElementSibling.classList.remove('hidden');
                    isValid = false;
                } else {
                    phoneInput.nextElementSibling.classList.add('hidden');
                }

                // Validação E-mail
                const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/;
                if (!emailRegex.test(emailInput.value.trim())) {
                    emailInput.nextElementSibling.classList.remove('hidden');
                    isValid = false;
                } else {
                    emailInput.nextElementSibling.classList.add('hidden');
                }

                // Validação Data
                if (!dateInput.value) {
                    dateInput.nextElementSibling.classList.remove('hidden');
                    isValid = false;
                } else {
                    dateInput.nextElementSibling.classList.add('hidden');
                }

                if (!isValid) return;

                // Formata data para exibição amigável
                const [year, month, day] = dateInput.value.split('-');
                const formattedDate = `${day}/${month}/${year}`;

                successSummaryText.textContent = `Obrigada, ${nameInput.value.trim()}! Recebemos seu interesse para ${eventType} na data ${formattedDate}. Nossa equipe entrará em contato pelo WhatsApp ${phoneInput.value} em breve.`;

                contactForm.classList.add('hidden');
                successBox.classList.remove('hidden');
            });

            newQuoteBtn.addEventListener('click', () => {
                contactForm.reset();
                successBox.classList.add('hidden');
                contactForm.classList.remove('hidden');
            });
        });
    </script>
</body>
</html>
