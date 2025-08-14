<!DOCTYPE html>
<html lang="fr">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Nans - Vidéaste & Monteur Freelance</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700&display=swap');
        
        body {
            font-family: 'Inter', sans-serif;
            background-color: #0a0a0a;
            color: #f8f8f8;
            scroll-behavior: smooth;
        }
        
        .hero-video {
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            object-fit: cover;
            z-index: -1;
            opacity: 0.3;
        }
        
        .skill-card {
            transition: all 0.3s ease;
            background: rgba(20, 20, 20, 0.7);
            backdrop-filter: blur(10px);
        }
        
        .skill-card:hover {
            transform: translateY(-5px);
            box-shadow: 0 10px 25px rgba(255, 0, 100, 0.2);
        }
        
        .nav-link {
            position: relative;
        }
        
        .nav-link::after {
            content: '';
            position: absolute;
            width: 0;
            height: 2px;
            bottom: -2px;
            left: 0;
            background-color: #ff0064;
            transition: width 0.3s ease;
        }
        
        .nav-link:hover::after {
            width: 100%;
        }
        
        .animate-on-scroll {
            opacity: 0;
            transform: translateY(20px);
            transition: opacity 0.6s ease, transform 0.6s ease;
        }
        
        .animate-on-scroll.visible {
            opacity: 1;
            transform: translateY(0);
        }
        
        .gradient-text {
            background: linear-gradient(45deg, #ff0064, #ff7b00);
            -webkit-background-clip: text;
            background-clip: text;
            color: transparent;
        }
    </style>
</head>
<body>
    <!-- Navigation -->
    <nav class="fixed w-full z-50 bg-black bg-opacity-80 backdrop-filter backdrop-blur-lg">
        <div class="container mx-auto px-6 py-4">
            <div class="flex justify-between items-center">
                <a href="#" class="text-2xl font-bold gradient-text">NANS</a>
                <div class="hidden md:flex space-x-8">
                    <a href="#home" class="nav-link text-white hover:text-pink-500 transition">Accueil</a>
                    <a href="#skills" class="nav-link text-white hover:text-pink-500 transition">Compétences</a>
                    <a href="#about" class="nav-link text-white hover:text-pink-500 transition">Infos</a>
                </div>
                <button class="md:hidden focus:outline-none" id="mobile-menu-button">
                    <svg class="w-6 h-6 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg">
                        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 6h16M4 12h16M4 18h16"></path>
                    </svg>
                </button>
            </div>
        </div>
        <!-- Mobile Menu -->
        <div class="md:hidden hidden bg-black bg-opacity-90 w-full" id="mobile-menu">
            <div class="px-2 pt-2 pb-3 space-y-1 sm:px-3">
                <a href="#home" class="block px-3 py-2 text-white hover:bg-gray-800 rounded-md">Accueil</a>
                <a href="#skills" class="block px-3 py-2 text-white hover:bg-gray-800 rounded-md">Compétences</a>
                <a href="#about" class="block px-3 py-2 text-white hover:bg-gray-800 rounded-md">Infos</a>
            </div>
        </div>
    </nav>

    <!-- Hero Section -->
    <section id="home" class="relative h-screen flex items-center justify-center overflow-hidden">
        <video autoplay muted loop class="hero-video">
            <source src="https://assets.mixkit.co/videos/preview/mixkit-woman-walking-through-a-dark-alley-34521-large.mp4" type="video/mp4">
        </video>
        <div class="container mx-auto px-6 z-10 animate-on-scroll">
            <div class="max-w-3xl mx-auto text-center">
                <h1 class="text-4xl md:text-6xl font-bold mb-6">Je suis <span class="gradient-text">Nans</span></h1>
                <p class="text-lg md:text-xl mb-8 text-gray-300">Vidéaste & Monteur Freelance</p>
                <p class="text-base md:text-lg mb-10 leading-relaxed">
                    Je raconte des histoires à travers l'image et le montage, en donnant vie aux projets avec créativité et précision. 
                    Travailler sur chaque détail pour que la vidéo soit fluide et captivante, c'est ce qui me passionne au quotidien.
                </p>
                <a href="#skills" class="inline-block px-8 py-3 bg-gradient-to-r from-pink-600 to-orange-500 text-white rounded-full font-medium hover:opacity-90 transition">
                    Découvrir mon travail
                </a>
            </div>
        </div>
    </section>

    <!-- Skills Section -->
    <section id="skills" class="py-20 bg-gradient-to-b from-black to-gray-900">
        <div class="container mx-auto px-6">
            <div class="text-center mb-16 animate-on-scroll">
                <h2 class="text-3xl md:text-4xl font-bold mb-4">Mes <span class="gradient-text">Compétences</span></h2>
                <div class="w-20 h-1 bg-gradient-to-r from-pink-600 to-orange-500 mx-auto"></div>
            </div>
            
            <div class="grid grid-cols-1 md:grid-cols-2 gap-8 max-w-4xl mx-auto">
                <!-- Software Skills -->
                <div class="animate-on-scroll">
                    <div class="skill-card p-8 rounded-xl border border-gray-800">
                        <div class="flex items-center mb-6">
                            <div class="p-3 rounded-full bg-gradient-to-r from-pink-600 to-orange-500 mr-4">
                                <i class="fas fa-laptop-code text-white text-xl"></i>
                            </div>
                            <h3 class="text-xl font-bold">Logiciels</h3>
                        </div>
                        <ul class="space-y-4">
                            <li class="flex items-center">
                                <div class="w-8 h-8 rounded-full bg-gray-800 flex items-center justify-center mr-3">
                                    <i class="fas fa-play text-pink-500"></i>
                                </div>
                                <span>After Effects</span>
                            </li>
                            <li class="flex items-center">
                                <div class="w-8 h-8 rounded-full bg-gray-800 flex items-center justify-center mr-3">
                                    <i class="fas fa-film text-orange-500"></i>
                                </div>
                                <span>DaVinci Resolve Studio</span>
                            </li>
                            <li class="flex items-center">
                                <div class="w-8 h-8 rounded-full bg-gray-800 flex items-center justify-center mr-3">
                                    <i class="fas fa-cut text-blue-400"></i>
                                </div>
                                <span>Premiere Pro</span>
                            </li>
                        </ul>
                    </div>
                </div>
                
                <!-- Editing Skills -->
                <div class="animate-on-scroll">
                    <div class="skill-card p-8 rounded-xl border border-gray-800">
                        <div class="flex items-center mb-6">
                            <div class="p-3 rounded-full bg-gradient-to-r from-pink-600 to-orange-500 mr-4">
                                <i class="fas fa-edit text-white text-xl"></i>
                            </div>
                            <h3 class="text-xl font-bold">Expertises</h3>
                        </div>
                        <ul class="space-y-4">
                            <li class="flex items-center">
                                <div class="w-8 h-8 rounded-full bg-gray-800 flex items-center justify-center mr-3">
                                    <i class="fas fa-magic text-purple-500"></i>
                                </div>
                                <span>Motion Design</span>
                            </li>
                            <li class="flex items-center">
                                <div class="w-8 h-8 rounded-full bg-gray-800 flex items-center justify-center mr-3">
                                    <i class="fas fa-music text-green-400"></i>
                                </div>
                                <span>Sound Editing</span>
                            </li>
                            <li class="flex items-center">
                                <div class="w-8 h-8 rounded-full bg-gray-800 flex items-center justify-center mr-3">
                                    <i class="fas fa-palette text-yellow-400"></i>
                                </div>
                                <span>Color Correction</span>
                            </li>
                            <li class="flex items-center">
                                <div class="w-8 h-8 rounded-full bg-gray-800 flex items-center justify-center mr-3">
                                    <i class="fas fa-wave-square text-red-400"></i>
                                </div>
                                <span>Rythme & Pacing</span>
                            </li>
                        </ul>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- About Section -->
    <section id="about" class="py-20 bg-black">
        <div class="container mx-auto px-6">
            <div class="max-w-4xl mx-auto">
                <div class="text-center mb-16 animate-on-scroll">
                    <h2 class="text-3xl md:text-4xl font-bold mb-4">À <span class="gradient-text">propos</span></h2>
                    <div class="w-20 h-1 bg-gradient-to-r from-pink-600 to-orange-500 mx-auto"></div>
                </div>
                
                <div class="grid grid-cols-1 md:grid-cols-2 gap-12 items-center">
                    <div class="animate-on-scroll">
                        <div class="relative group">
                            <div class="absolute -inset-1 bg-gradient-to-r from-pink-600 to-orange-500 rounded-lg blur opacity-25 group-hover:opacity-100 transition duration-200"></div>
                            <div class="relative bg-gray-900 rounded-lg p-8 h-full">
                                <h3 class="text-2xl font-bold mb-4">Qui suis-je ?</h3>
                                <p class="text-gray-300 leading-relaxed">
                                    Passionné par l'image et le storytelling, je mets mon expertise en montage vidéo au service de vos projets. 
                                    Chaque vidéo est une opportunité de créer quelque chose d'unique, de captivant et de mémorable.
                                </p>
                                <p class="text-gray-300 leading-relaxed mt-4">
                                    Mon approche allie technique et créativité pour donner vie à votre vision avec précision et émotion.
                                </p>
                            </div>
                        </div>
                    </div>
                    
                    <div class="animate-on-scroll">
                        <div class="relative group">
                            <div class="absolute -inset-1 bg-gradient-to-r from-pink-600 to-orange-500 rounded-lg blur opacity-25 group-hover:opacity-100 transition duration-200"></div>
                            <div class="relative bg-gray-900 rounded-lg p-8 h-full">
                                <h3 class="text-2xl font-bold mb-4">Contact</h3>
                                <div class="space-y-4">
                                    <div class="flex items-center">
                                        <div class="w-10 h-10 rounded-full bg-gradient-to-r from-pink-600 to-orange-500 flex items-center justify-center mr-4">
                                            <i class="fas fa-envelope text-white"></i>
                                        </div>
                                        <a href="mailto:contact@nansvideo.com" class="hover:text-pink-500 transition">contact@nansvideo.com</a>
                                    </div>
                                    <div class="flex items-center">
                                        <div class="w-10 h-10 rounded-full bg-gradient-to-r from-pink-600 to-orange-500 flex items-center justify-center mr-4">
                                            <i class="fas fa-phone text-white"></i>
                                        </div>
                                        <span>+33 6 12 34 56 78</span>
                                    </div>
                                </div>
                                
                                <h4 class="text-xl font-bold mt-8 mb-4">Réseaux sociaux</h4>
                                <div class="flex space-x-4">
                                    <a href="#" class="w-10 h-10 rounded-full bg-gray-800 flex items-center justify-center hover:bg-pink-600 transition">
                                        <i class="fab fa-instagram text-white"></i>
                                    </a>
                                    <a href="#" class="w-10 h-10 rounded-full bg-gray-800 flex items-center justify-center hover:bg-blue-600 transition">
                                        <i class="fab fa-vimeo-v text-white"></i>
                                    </a>
                                    <a href="#" class="w-10 h-10 rounded-full bg-gray-800 flex items-center justify-center hover:bg-blue-400 transition">
                                        <i class="fab fa-linkedin-in text-white"></i>
                                    </a>
                                    <a href="#" class="w-10 h-10 rounded-full bg-gray-800 flex items-center justify-center hover:bg-red-600 transition">
                                        <i class="fab fa-youtube text-white"></i>
                                    </a>
                                </div>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Footer -->
    <footer class="py-8 bg-gray-900">
        <div class="container mx-auto px-6">
            <div class="flex flex-col md:flex-row justify-between items-center">
                <p class="text-gray-400 mb-4 md:mb-0">© 2023 Nans Vidéaste. Tous droits réservés.</p>
                <div class="flex space-x-6">
                    <a href="#" class="text-gray-400 hover:text-white transition">Mentions légales</a>
                    <a href="#" class="text-gray-400 hover:text-white transition">Politique de confidentialité</a>
                </div>
            </div>
        </div>
    </footer>

    <script>
        // Mobile menu toggle
        document.getElementById('mobile-menu-button').addEventListener('click', function() {
            const menu = document.getElementById('mobile-menu');
            menu.classList.toggle('hidden');
        });

        // Smooth scrolling for anchor links
        document.querySelectorAll('a[href^="#"]').forEach(anchor => {
            anchor.addEventListener('click', function (e) {
                e.preventDefault();
                
                const targetId = this.getAttribute('href');
                const targetElement = document.querySelector(targetId);
                
                if (targetElement) {
                    // Close mobile menu if open
                    document.getElementById('mobile-menu').classList.add('hidden');
                    
                    window.scrollTo({
                        top: targetElement.offsetTop - 80,
                        behavior: 'smooth'
                    });
                }
            });
        });

        // Scroll animation
        function checkScroll() {
            const elements = document.querySelectorAll('.animate-on-scroll');
            
            elements.forEach(element => {
                const elementTop = element.getBoundingClientRect().top;
                const windowHeight = window.innerHeight;
                
                if (elementTop < windowHeight - 100) {
                    element.classList.add('visible');
                }
            });
        }

        // Run on load and scroll
        window.addEventListener('load', checkScroll);
        window.addEventListener('scroll', checkScroll);
    </script>
</body>
</html>
