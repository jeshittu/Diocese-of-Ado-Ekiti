<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Methodist Church Nigeria | Diocese of Ado-Ekiti</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css" rel="stylesheet">
    <link href="https://fonts.googleapis.com/css2?family=Playfair+Display:wght@400;600;700&family=Inter:wght@300;400;500;600&display=swap" rel="stylesheet">
    <script>
        tailwind.config = {
            theme: {
                extend: {
                    colors: {
                        methodist: {
                            red: '#8B0000',
                            gold: '#D4AF37',
                            cream: '#F5F5DC',
                            dark: '#1a1a1a'
                        }
                    },
                    fontFamily: {
                        serif: ['Playfair Display', 'serif'],
                        sans: ['Inter', 'sans-serif']
                    }
                }
            }
        }
    </script>
    <style>
        .gradient-text {
            background: linear-gradient(135deg, #8B0000 0%, #D4AF37 100%);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
        }
        .hero-pattern {
            background-image: url("data:image/svg+xml,%3Csvg width='60' height='60' viewBox='0 0 60 60' xmlns='http://www.w3.org/2000/svg'%3E%3Cg fill='none' fill-rule='evenodd'%3E%3Cg fill='%23D4AF37' fill-opacity='0.05'%3E%3Cpath d='M36 34v-4h-2v4h-4v2h4v4h2v-4h4v-2h-4zm0-30V0h-2v4h-4v2h4v4h2V6h4V4h-4zM6 34v-4H4v4H0v2h4v4h2v-4h4v-2H6zM6 4V0H4v4H0v2h4v4h2V6h4V4H6z'/%3E%3C/g%3E%3C/g%3E%3C/svg%3E");
        }
        .timeline-line {
            background: linear-gradient(to bottom, #8B0000, #D4AF37);
        }
        .card-hover {
            transition: all 0.3s ease;
        }
        .card-hover:hover {
            transform: translateY(-5px);
            box-shadow: 0 20px 40px rgba(139, 0, 0, 0.15);
        }
        .audio-wave {
            animation: wave 1.5s ease-in-out infinite;
        }
        @keyframes wave {
            0%, 100% { height: 20%; }
            50% { height: 100%; }
        }
        .section-fade {
            opacity: 0;
            transform: translateY(20px);
            transition: all 0.6s ease;
        }
        .section-fade.visible {
            opacity: 1;
            transform: translateY(0);
        }
        .cross-decoration {
            position: relative;
        }
        .cross-decoration::before,
        .cross-decoration::after {
            content: '';
            position: absolute;
            background: #D4AF37;
        }
        .cross-decoration::before {
            width: 2px;
            height: 40px;
            top: -20px;
            left: 50%;
            transform: translateX(-50%);
        }
        .cross-decoration::after {
            width: 40px;
            height: 2px;
            top: 0;
            left: 50%;
            transform: translateX(-50%);
        }
    </style>
</head>
<body class="font-sans bg-gray-50 text-gray-800 overflow-x-hidden">

    <!-- Navigation -->
    <nav class="fixed w-full bg-white/95 backdrop-blur-md shadow-lg z-50 border-b-4 border-methodist-gold">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="flex justify-between items-center h-20">
                <div class="flex items-center space-x-4">
                    <div class="w-12 h-12 bg-methodist-red rounded-full flex items-center justify-center text-white font-bold text-xl border-2 border-methodist-gold">
                        M
                    </div>
                    <div>
                        <h1 class="font-serif text-xl font-bold text-methodist-red leading-tight">Methodist Church Nigeria</h1>
                        <p class="text-xs text-gray-600 font-medium">Diocese of Ado-Ekiti</p>
                    </div>
                </div>
                
                <div class="hidden md:flex items-center space-x-8">
                    <a href="#home" class="text-gray-700 hover:text-methodist-red font-medium transition">Home</a>
                    <a href="#history" class="text-gray-700 hover:text-methodist-red font-medium transition">Our History</a>
                    <a href="#circuits" class="text-gray-700 hover:text-methodist-red font-medium transition">Circuits</a>
                    <a href="#sermons" class="text-gray-700 hover:text-methodist-red font-medium transition">Sermons</a>
                    <a href="#podcast" class="text-gray-700 hover:text-methodist-red font-medium transition">Podcast</a>
                    <a href="#blog" class="text-gray-700 hover:text-methodist-red font-medium transition">Blog</a>
                    <a href="#giving" class="bg-methodist-red text-white px-6 py-2 rounded-full hover:bg-red-900 transition font-medium shadow-lg hover:shadow-xl transform hover:-translate-y-0.5">
                        <i class="fas fa-heart mr-2"></i>Give
                    </a>
                </div>

                <button onclick="toggleMobileMenu()" class="md:hidden text-gray-700 hover:text-methodist-red">
                    <i class="fas fa-bars text-2xl"></i>
                </button>
            </div>
        </div>

        <!-- Mobile Menu -->
        <div id="mobileMenu" class="hidden md:hidden bg-white border-t border-gray-200">
            <div class="px-4 pt-2 pb-6 space-y-2">
                <a href="#home" class="block px-3 py-2 text-gray-700 hover:bg-methodist-red hover:text-white rounded-md">Home</a>
                <a href="#history" class="block px-3 py-2 text-gray-700 hover:bg-methodist-red hover:text-white rounded-md">History</a>
                <a href="#circuits" class="block px-3 py-2 text-gray-700 hover:bg-methodist-red hover:text-white rounded-md">Circuits</a>
                <a href="#sermons" class="block px-3 py-2 text-gray-700 hover:bg-methodist-red hover:text-white rounded-md">Sermons</a>
                <a href="#podcast" class="block px-3 py-2 text-gray-700 hover:bg-methodist-red hover:text-white rounded-md">Podcast</a>
                <a href="#blog" class="block px-3 py-2 text-gray-700 hover:bg-methodist-red hover:text-white rounded-md">Blog</a>
                <a href="#giving" class="block px-3 py-2 bg-methodist-red text-white rounded-md text-center font-bold">Online Giving</a>
            </div>
        </div>
    </nav>

    <!-- Hero Section -->
    <section id="home" class="relative pt-20 min-h-screen flex items-center hero-pattern bg-gradient-to-br from-white via-gray-50 to-methodist-cream overflow-hidden">
        <div class="absolute inset-0 opacity-10">
            <div class="absolute top-20 left-10 w-64 h-64 bg-methodist-gold rounded-full blur-3xl"></div>
            <div class="absolute bottom-20 right-10 w-96 h-96 bg-methodist-red rounded-full blur-3xl"></div>
        </div>

        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-20 relative z-10">
            <div class="grid md:grid-cols-2 gap-12 items-center">
                <div class="space-y-8 section-fade">
                    <div class="inline-block px-4 py-2 bg-methodist-red/10 text-methodist-red rounded-full text-sm font-semibold tracking-wide uppercase border border-methodist-red/20">
                        <i class="fas fa-cross mr-2"></i>Est. 1842 • Diocese of Ado-Ekiti
                    </div>
                    <h1 class="font-serif text-5xl md:text-7xl font-bold text-gray-900 leading-tight">
                        Living Faith, <br>
                        <span class="gradient-text">Transforming Lives</span>
                    </h1>
                    <p class="text-xl text-gray-600 leading-relaxed max-w-lg">
                        Welcome to the Methodist Church Nigeria, Diocese of Ado-Ekiti. Under the episcopal leadership of <strong>Rt. Rev. Jeremiah Abidemi M. Shittu</strong>, we continue the legacy of faith established in 1842.
                    </p>
                    <div class="flex flex-wrap gap-4">
                        <a href="#sermons" class="bg-methodist-red text-white px-8 py-4 rounded-full font-semibold hover:bg-red-900 transition shadow-lg hover:shadow-xl transform hover:-translate-y-1 flex items-center">
                            <i class="fas fa-play-circle mr-2"></i> Watch Sermons
                        </a>
                        <a href="#history" class="border-2 border-methodist-gold text-methodist-dark px-8 py-4 rounded-full font-semibold hover:bg-methodist-gold hover:text-white transition flex items-center">
                            <i class="fas fa-book-open mr-2"></i> Our Heritage
                        </a>
                    </div>
                    
                    <div class="grid grid-cols-3 gap-6 pt-8 border-t border-gray-200">
                        <div>
                            <div class="text-3xl font-bold text-methodist-red">1842</div>
                            <div class="text-sm text-gray-600">Founded</div>
                        </div>
                        <div>
                            <div class="text-3xl font-bold text-methodist-red">200+</div>
                            <div class="text-sm text-gray-600">Local Churches</div>
                        </div>
                        <div>
                            <div class="text-3xl font-bold text-methodist-red">50k+</div>
                            <div class="text-sm text-gray-600">Members</div>
                        </div>
                    </div>
                </div>
                
                <div class="relative section-fade">
                    <div class="relative rounded-2xl overflow-hidden shadow-2xl border-4 border-white">
                        <img src="https://images.unsplash.com/photo-1548625149-fc4a29cf7092?w=800&h=600&fit=crop" alt="Church Interior" class="w-full h-auto object-cover">
                        <div class="absolute inset-0 bg-gradient-to-t from-black/60 to-transparent flex items-end p-8">
                            <div class="text-white">
                                <p class="font-serif text-2xl italic">"The best of all is, God is with us"</p>
                                <p class="text-sm mt-2 opacity-90">— John Wesley</p>
                            </div>
                        </div>
                    </div>
                    <div class="absolute -bottom-6 -left-6 bg-white p-6 rounded-xl shadow-xl border-l-4 border-methodist-gold max-w-xs hidden md:block">
                        <p class="text-sm text-gray-600 italic">"Preaching the gospel, making disciples, and serving humanity across Ekiti State and beyond."</p>
                        <p class="text-xs font-bold text-methodist-red mt-2">— Rt. Rev. J.A.M. Shittu</p>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- History Timeline Section -->
    <section id="history" class="py-24 bg-white relative overflow-hidden">
        <div class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="text-center mb-16 section-fade">
                <div class="cross-decoration inline-block mb-4"></div>
                <h2 class="font-serif text-4xl md:text-5xl font-bold text-gray-900 mb-4">History of Methodist Church Nigeria</h2>
                <p class="text-xl text-gray-600 max-w-3xl mx-auto">From the arrival of Thomas Birch Freeman in 1842 to the establishment of the Diocese of Ado-Ekiti, journey through our rich heritage of faith.</p>
            </div>

            <div class="relative">
                <!-- Timeline Line -->
                <div class="absolute left-1/2 transform -translate-x-1/2 w-1 h-full timeline-line rounded-full hidden md:block"></div>

                <!-- Timeline Events -->
                <div class="space-y-12">
                    <!-- 1842 -->
                    <div class="relative section-fade">
                        <div class="md:flex items-center justify-between">
                            <div class="md:w-5/12 md:text-right pr-8">
                                <div class="bg-methodist-cream p-6 rounded-xl border-l-4 border-methodist-red shadow-lg">
                                    <span class="text-methodist-red font-bold text-2xl font-serif">1842</span>
                                    <h3 class="text-xl font-bold text-gray-900 mt-2">The Arrival</h3>
                                    <p class="text-gray-600 mt-2 text-sm leading-relaxed">
                                        On September 24, 1842, Rev. Thomas Birch Freeman, accompanied by William and Mrs. de Graft, arrived in Badagry from the Gold Coast (Ghana). This marked the beginning of Christianity and Methodism in Nigeria.
                                    </p>
                                </div>
                            </div>
                            <div class="absolute left-1/2 transform -translate-x-1/2 w-4 h-4 bg-methodist-gold rounded-full border-4 border-white shadow-lg hidden md:block"></div>
                            <div class="md:w-5/12 pl-8 mt-4 md:mt-0">
                                <img src="https://images.unsplash.com/photo-1561525140-c2a4cc68e4bd?w=400&h=300&fit=crop" alt="Historical Church" class="rounded-lg shadow-md w-full">
                            </div>
                        </div>
                    </div>

                    <!-- 1842 December -->
                    <div class="relative section-fade">
                        <div class="md:flex items-center justify-between flex-row-reverse">
                            <div class="md:w-5/12 md:text-left pl-8">
                                <div class="bg-methodist-cream p-6 rounded-xl border-r-4 border-methodist-red shadow-lg">
                                    <span class="text-methodist-red font-bold text-2xl font-serif">Dec 1842</span>
                                    <h3 class="text-xl font-bold text-gray-900 mt-2">Abeokuta Mission</h3>
                                    <p class="text-gray-600 mt-2 text-sm leading-relaxed">
                                        Following an invitation from King Sodeke of Abeokuta, Freeman established the second mission station. The first Christmas service in Nigeria was held under the Agia Tree in Badagry.
                                    </p>
                                </div>
                            </div>
                            <div class="absolute left-1/2 transform -translate-x-1/2 w-4 h-4 bg-methodist-gold rounded-full border-4 border-white shadow-lg hidden md:block"></div>
                            <div class="md:w-5/12 pr-8 text-right mt-4 md:mt-0">
                                <div class="bg-white p-4 rounded-lg shadow-md inline-block">
                                    <i class="fas fa-tree text-4xl text-methodist-gold"></i>
                                </div>
                            </div>
                        </div>
                    </div>

                    <!-- 1893 -->
                    <div class="relative section-fade">
                        <div class="md:flex items-center justify-between">
                            <div class="md:w-5/12 md:text-right pr-8">
                                <div class="bg-methodist-cream p-6 rounded-xl border-l-4 border-methodist-red shadow-lg">
                                    <span class="text-methodist-red font-bold text-2xl font-serif">1893</span>
                                    <h3 class="text-xl font-bold text-gray-900 mt-2">Primitive Methodists Arrive</h3>
                                    <p class="text-gray-600 mt-2 text-sm leading-relaxed">
                                        Missionaries from the Primitive Methodist Church arrived from Fernando Po, establishing presence East of the Niger River. This created two distinct Methodist traditions in Nigeria.
                                    </p>
                                </div>
                            </div>
                            <div class="absolute left-1/2 transform -translate-x-1/2 w-4 h-4 bg-methodist-gold rounded-full border-4 border-white shadow-lg hidden md:block"></div>
                            <div class="md:w-5/12 pl-8 mt-4 md:mt-0">
                                <div class="bg-white p-6 rounded-lg shadow-md">
                                    <div class="flex items-center space-x-4">
                                        <i class="fas fa-ship text-3xl text-methodist-red"></i>
                                        <div>
                                            <p class="font-bold text-gray-900">Fernando Po Mission</p>
                                            <p class="text-sm text-gray-600">Southern Coast Expansion</p>
                                        </div>
                                    </div>
                                </div>
                            </div>
                        </div>
                    </div>

                    <!-- 1962 -->
                    <div class="relative section-fade">
                        <div class="md:flex items-center justify-between flex-row-reverse">
                            <div class="md:w-5/12 md:text-left pl-8">
                                <div class="bg-methodist-cream p-6 rounded-xl border-r-4 border-methodist-red shadow-lg">
                                    <span class="text-methodist-red font-bold text-2xl font-serif">1962</span>
                                    <h3 class="text-xl font-bold text-gray-900 mt-2">Autonomy & Conference</h3>
                                    <p class="text-gray-600 mt-2 text-sm leading-relaxed">
                                        The Western and Eastern Districts united to form the Conference of Methodist Church Nigeria, achieving autonomy from the British Methodist Church.
                                    </p>
                                </div>
                            </div>
                            <div class="absolute left-1/2 transform -translate-x-1/2 w-4 h-4 bg-methodist-gold rounded-full border-4 border-white shadow-lg hidden md:block"></div>
                            <div class="md:w-5/12 pr-8 text-right mt-4 md:mt-0">
                                <div class="bg-methodist-red text-white p-6 rounded-lg shadow-lg">
                                    <p class="font-serif text-lg font-bold">Independence Achieved</p>
                                    <p class="text-sm opacity-90">Self-governing Conference established</p>
                                </div>
                            </div>
                        </div>
                    </div>

                    <!-- 1976 -->
                    <div class="relative section-fade">
                        <div class="md:flex items-center justify-between">
                            <div class="md:w-5/12 md:text-right pr-8">
                                <div class="bg-methodist-cream p-6 rounded-xl border-l-4 border-methodist-red shadow-lg">
                                    <span class="text-methodist-red font-bold text-2xl font-serif">1976</span>
                                    <h3 class="text-xl font-bold text-gray-900 mt-2">Episcopal System</h3>
                                    <p class="text-gray-600 mt-2 text-sm leading-relaxed">
                                        Adoption of the episcopal system of governance, leading to the appointment of Bishops. The first Bishop of Nigeria Annual Conference was elected in 1992.
                                    </p>
                                </div>
                            </div>
                            <div class="absolute left-1/2 transform -translate-x-1/2 w-4 h-4 bg-methodist-gold rounded-full border-4 border-white shadow-lg hidden md:block"></div>
                            <div class="md:w-5/12 pl-8 mt-4 md:mt-0">
                                <div class="bg-white p-6 rounded-lg shadow-md border-2 border-methodist-gold">
                                    <i class="fas fa-chess-king text-3xl text-methodist-gold mb-2"></i>
                                    <p class="font-bold text-gray-900">Bishop D.P. Dabale</p>
                                    <p class="text-sm text-gray-600">First Bishop of MCN (1992)</p>
                                </div>
                            </div>
                        </div>
                    </div>

                    <!-- Diocese Creation -->
                    <div class="relative section-fade">
                        <div class="md:flex items-center justify-between flex-row-reverse">
                            <div class="md:w-5/12 md:text-left pl-8">
                                <div class="bg-gradient-to-br from-methodist-red to-red-900 text-white p-6 rounded-xl shadow-xl border-4 border-methodist-gold">
                                    <span class="text-methodist-gold font-bold text-2xl font-serif">Present Day</span>
                                    <h3 class="text-xl font-bold mt-2">Diocese of Ado-Ekiti</h3>
                                    <p class="mt-2 text-sm leading-relaxed opacity-90">
                                        The Diocese of Ado-Ekiti was created as part of the expansion of Methodist Church Nigeria. Under the leadership of Rt. Rev. Jeremiah Abidemi M. Shittu, the Diocese serves multiple Circuits and Sections across Ekiti State.
                                    </p>
                                </div>
                            </div>
                            <div class="absolute left-1/2 transform -translate-x-1/2 w-6 h-6 bg-methodist-red rounded-full border-4 border-methodist-gold shadow-xl hidden md:block animate-pulse"></div>
                            <div class="md:w-5/12 pr-8 text-right mt-4 md:mt-0">
                                <img src="https://images.unsplash.com/photo-1438232992991-995b7058bbb3?w=400&h=300&fit=crop" alt="Modern Church" class="rounded-lg shadow-lg w-full">
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Circuits and Sections -->
    <section id="circuits" class="py-24 bg-gray-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="text-center mb-16 section-fade">
                <h2 class="font-serif text-4xl font-bold text-gray-900 mb-4">Circuits & Sections</h2>
                <p class="text-gray-600 max-w-2xl mx-auto">Our Diocese is organized into various Circuits and Sections, comprising Local Churches and Preaching Stations across Ekiti State.</p>
            </div>

            <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-8">
                <!-- Circuit Cards -->
                <div class="bg-white rounded-xl shadow-lg overflow-hidden card-hover border-t-4 border-methodist-red section-fade">
                    <div class="p-6">
                        <div class="flex items-center justify-between mb-4">
                            <h3 class="text-xl font-bold text-gray-900">Ado-Ekiti Circuit</h3>
                            <span class="bg-methodist-red/10 text-methodist-red text-xs font-bold px-3 py-1 rounded-full">Headquarters</span>
                        </div>
                        <p class="text-gray-600 text-sm mb-4">Cathedral Circuit comprising the Diocesan Headquarters and surrounding local churches.</p>
                        <ul class="space-y-2 text-sm text-gray-700">
                            <li class="flex items-center"><i class="fas fa-church text-methodist-gold mr-2"></i> Cathedral Church of the Ascension</li>
                            <li class="flex items-center"><i class="fas fa-map-marker-alt text-methodist-gold mr-2"></i> Oke-Bola, Ado-Ekiti</li>
                            <li class="flex items-center"><i class="fas fa-users text-methodist-gold mr-2"></i> 15 Local Churches</li>
                        </ul>
                    </div>
                </div>

                <div class="bg-white rounded-xl shadow-lg overflow-hidden card-hover border-t-4 border-methodist-gold section-fade">
                    <div class="p-6">
                        <div class="flex items-center justify-between mb-4">
                            <h3 class="text-xl font-bold text-gray-900">Ikere-Ekiti Circuit</h3>
                            <span class="bg-methodist-gold/10 text-methodist-gold text-xs font-bold px-3 py-1 rounded-full">Urban</span>
                        </div>
                        <p class="text-gray-600 text-sm mb-4">Serving the ancient town of Ikere and its environs with vibrant youth programs.</p>
                        <ul class="space-y-2 text-sm text-gray-700">
                            <li class="flex items-center"><i class="fas fa-church text-methodist-red mr-2"></i> St. Paul's Methodist Church</li>
                            <li class="flex items-center"><i class="fas fa-map-marker-alt text-methodist-red mr-2"></i> Ikere-Ekiti</li>
                            <li class="flex items-center"><i class="fas fa-users text-methodist-red mr-2"></i> 8 Local Churches</li>
                        </ul>
                    </div>
                </div>

                <div class="bg-white rounded-xl shadow-lg overflow-hidden card-hover border-t-4 border-methodist-red section-fade">
                    <div class="p-6">
                        <div class="flex items-center justify-between mb-4">
                            <h3 class="text-xl font-bold text-gray-900">Igede-Ekiti Circuit</h3>
                            <span class="bg-methodist-red/10 text-methodist-red text-xs font-bold px-3 py-1 rounded-full">Rural</span>
                        </div>
                        <p class="text-gray-600 text-sm mb-4">Covering the Igede region with focus on agricultural community outreach.</p>
                        <ul class="space-y-2 text-sm text-gray-700">
                            <li class="flex items-center"><i class="fas fa-church text-methodist-gold mr-2"></i> Methodist Church, Igede</li>
                            <li class="flex items-center"><i class="fas fa-map-marker-alt text-methodist-gold mr-2"></i> Igede-Ekiti</li>
                            <li class="flex items-center"><i class="fas fa-users text-methodist-gold mr-2"></i> 6 Local Churches</li>
                        </ul>
                    </div>
                </div>

                <div class="bg-white rounded-xl shadow-lg overflow-hidden card-hover border-t-4 border-methodist-gold section-fade">
                    <div class="p-6">
                        <div class="flex items-center justify-between mb-4">
                            <h3 class="text-xl font-bold text-gray-900">Iyin-Ekiti Circuit</h3>
                            <span class="bg-methodist-gold/10 text-methodist-gold text-xs font-bold px-3 py-1 rounded-full">Developing</span>
                        </div>
                        <p class="text-gray-600 text-sm mb-4">Historic circuit with strong emphasis on education and scholarship.</p>
                        <ul class="space-y-2 text-sm text-gray-700">
                            <li class="flex items-center"><i class="fas fa-church text-methodist-red mr-2"></i> Trinity Methodist Church</li>
                            <li class="flex items-center"><i class="fas fa-map-marker-alt text-methodist-red mr-2"></i> Iyin-Ekiti</li>
                            <li class="flex items-center"><i class="fas fa-users text-methodist-red mr-2"></i> 5 Local Churches</li>
                        </ul>
                    </div>
                </div>

                <div class="bg-white rounded-xl shadow-lg overflow-hidden card-hover border-t-4 border-methodist-red section-fade">
                    <div class="p-6">
                        <div class="flex items-center justify-between mb-4">
                            <h3 class="text-xl font-bold text-gray-900">Are-Ekiti Section</h3>
                            <span class="bg-methodist-red/10 text-methodist-red text-xs font-bold px-3 py-1 rounded-full">Section</span>
                        </div>
                        <p class="text-gray-600 text-sm mb-4">Preaching stations and fellowship centers in the Are region.</p>
                        <ul class="space-y-2 text-sm text-gray-700">
                            <li class="flex items-center"><i class="fas fa-home text-methodist-gold mr-2"></i> Fellowship Centers</li>
                            <li class="flex items-center"><i class="fas fa-map-marker-alt text-methodist-gold mr-2"></i> Are-Ekiti</li>
                            <li class="flex items-center"><i class="fas fa-users text-methodist-gold mr-2"></i> 4 Preaching Stations</li>
                        </ul>
                    </div>
                </div>

                <div class="bg-white rounded-xl shadow-lg overflow-hidden card-hover border-t-4 border-methodist-gold section-fade">
                    <div class="p-6">
                        <div class="flex items-center justify-between mb-4">
                            <h3 class="text-xl font-bold text-gray-900">Afao-Ekiti Section</h3>
                            <span class="bg-methodist-gold/10 text-methodist-gold text-xs font-bold px-3 py-1 rounded-full">Outreach</span>
                        </div>
                        <p class="text-gray-600 text-sm mb-4">Mission field focusing on evangelism and community development.</p>
                        <ul class="space-y-2 text-sm text-gray-700">
                            <li class="flex items-center"><i class="fas fa-home text-methodist-red mr-2"></i> Preaching Stations</li>
                            <li class="flex items-center"><i class="fas fa-map-marker-alt text-methodist-red mr-2"></i> Afao-Ekiti</li>
                            <li class="flex items-center"><i class="fas fa-users text-methodist-red mr-2"></i> 3 Preaching Points</li>
                        </ul>
                    </div>
                </div>
            </div>

            <div class="mt-12 text-center section-fade">
                <button onclick="alert('Complete directory available at the Diocesan Office')" class="bg-methodist-red text-white px-8 py-3 rounded-full font-semibold hover:bg-red-900 transition shadow-lg">
                    <i class="fas fa-download mr-2"></i> Download Full Directory
                </button>
            </div>
        </div>
    </section>

    <!-- Video Sermons -->
    <section id="sermons" class="py-24 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="flex flex-col md:flex-row justify-between items-center mb-12 section-fade">
                <div>
                    <h2 class="font-serif text-4xl font-bold text-gray-900 mb-2">Video Sermons</h2>
                    <p class="text-gray-600">Watch powerful messages from our Diocesan Bishop and guest ministers</p>
                </div>
                <div class="mt-4 md:mt-0 flex space-x-2">
                    <button onclick="filterSermons('all')" class="sermon-filter active px-4 py-2 rounded-full bg-methodist-red text-white text-sm font-medium transition">All</button>
                    <button onclick="filterSermons('bishop')" class="sermon-filter px-4 py-2 rounded-full bg-gray-200 text-gray-700 hover:bg-gray-300 text-sm font-medium transition">Bishop's Messages</button>
                    <button onclick="filterSermons('guest')" class="sermon-filter px-4 py-2 rounded-full bg-gray-200 text-gray-700 hover:bg-gray-300 text-sm font-medium transition">Guest Ministers</button>
                </div>
            </div>

            <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-8" id="sermonGrid">
                <!-- Sermon 1 -->
                <div class="sermon-card group cursor-pointer" data-category="bishop">
                    <div class="relative rounded-xl overflow-hidden shadow-lg aspect-video bg-gray-900">
                        <img src="https://images.unsplash.com/photo-1507692049790-de58290a4334?w=600&h=400&fit=crop" alt="Sermon Thumbnail" class="w-full h-full object-cover opacity-80 group-hover:opacity-60 transition">
                        <div class="absolute inset-0 flex items-center justify-center">
                            <div class="w-16 h-16 bg-white/20 backdrop-blur-sm rounded-full flex items-center justify-center group-hover:scale-110 transition border-2 border-white">
                                <i class="fas fa-play text-white text-2xl ml-1"></i>
                            </div>
                        </div>
                        <div class="absolute bottom-0 left-0 right-0 bg-gradient-to-t from-black/80 to-transparent p-4">
                            <span class="text-methodist-gold text-xs font-bold uppercase tracking-wider">Latest</span>
                            <h3 class="text-white font-bold text-lg mt-1">The Faith of Our Fathers</h3>
                            <p class="text-gray-300 text-sm">Rt. Rev. J.A.M. Shittu • 45 mins</p>
                        </div>
                    </div>
                </div>

                <!-- Sermon 2 -->
                <div class="sermon-card group cursor-pointer" data-category="guest">
                    <div class="relative rounded-xl overflow-hidden shadow-lg aspect-video bg-gray-900">
                        <img src="https://images.unsplash.com/photo-1445445290350-18a3b86e0b5a?w=600&h=400&fit=crop" alt="Sermon Thumbnail" class="w-full h-full object-cover opacity-80 group-hover:opacity-60 transition">
                        <div class="absolute inset-0 flex items-center justify-center">
                            <div class="w-16 h-16 bg-white/20 backdrop-blur-sm rounded-full flex items-center justify-center group-hover:scale-110 transition border-2 border-white">
                                <i class="fas fa-play text-white text-2xl ml-1"></i>
                            </div>
                        </div>
                        <div class="absolute bottom-0 left-0 right-0 bg-gradient-to-t from-black/80 to-transparent p-4">
                            <h3 class="text-white font-bold text-lg">Walking in Holiness</h3>
                            <p class="text-gray-300 text-sm">Rev. Dr. Sunday Oni • 38 mins</p>
                        </div>
                    </div>
                </div>

                <!-- Sermon 3 -->
                <div class="sermon-card group cursor-pointer" data-category="bishop">
                    <div class="relative rounded-xl overflow-hidden shadow-lg aspect-video bg-gray-900">
                        <img src="https://images.unsplash.com/photo-1504052434569-70ad5836ab65?w=600&h=400&fit=crop" alt="Sermon Thumbnail" class="w-full h-full object-cover opacity-80 group-hover:opacity-60 transition">
                        <div class="absolute inset-0 flex items-center justify-center">
                            <div class="w-16 h-16 bg-white/20 backdrop-blur-sm rounded-full flex items-center justify-center group-hover:scale-110 transition border-2 border-white">
                                <i class="fas fa-play text-white text-2xl ml-1"></i>
                            </div>
                        </div>
                        <div class="absolute bottom-0 left-0 right-0 bg-gradient-to-t from-black/80 to-transparent p-4">
                            <h3 class="text-white font-bold text-lg">Diocesan Convention 2024</h3>
                            <p class="text-gray-300 text-sm">Rt. Rev. J.A.M. Shittu • 1 hr 12 mins</p>
                        </div>
                    </div>
                </div>

                <!-- Sermon 4 -->
                <div class="sermon-card group cursor-pointer" data-category="guest">
                    <div class="relative rounded-xl overflow-hidden shadow-lg aspect-video bg-gray-900">
                        <img src="https://images.unsplash.com/photo-1519834785169-98be25ec3f84?w=600&h=400&fit=crop" alt="Sermon Thumbnail" class="w-full h-full object-cover opacity-80 group-hover:opacity-60 transition">
                        <div class="absolute inset-0 flex items-center justify-center">
                            <div class="w-16 h-16 bg-white/20 backdrop-blur-sm rounded-full flex items-center justify-center group-hover:scale-110 transition border-2 border-white">
                                <i class="fas fa-play text-white text-2xl ml-1"></i>
                            </div>
                        </div>
                        <div class="absolute bottom-0 left-0 right-0 bg-gradient-to-t from-black/80 to-transparent p-4">
                            <h3 class="text-white font-bold text-lg">The Great Commission</h3>
                            <p class="text-gray-300 text-sm">Rev. Dr. John Wesley Oke • 52 mins</p>
                        </div>
                    </div>
                </div>

                <!-- Sermon 5 -->
                <div class="sermon-card group cursor-pointer" data-category="bishop">
                    <div class="relative rounded-xl overflow-hidden shadow-lg aspect-video bg-gray-900">
                        <img src="https://images.unsplash.com/photo-1516450360452-9312f5e86fc7?w=600&h=400&fit=crop" alt="Sermon Thumbnail" class="w-full h-full object-cover opacity-80 group-hover:opacity-60 transition">
                        <div class="absolute inset-0 flex items-center justify-center">
                            <div class="w-16 h-16 bg-white/20 backdrop-blur-sm rounded-full flex items-center justify-center group-hover:scale-110 transition border-2 border-white">
                                <i class="fas fa-play text-white text-2xl ml-1"></i>
                            </div>
                        </div>
                        <div class="absolute bottom-0 left-0 right-0 bg-gradient-to-t from-black/80 to-transparent p-4">
                            <h3 class="text-white font-bold text-lg">Annual Thanksgiving</h3>
                            <p class="text-gray-300 text-sm">Rt. Rev. J.A.M. Shittu • 40 mins</p>
                        </div>
                    </div>
                </div>

                <!-- Sermon 6 -->
                <div class="sermon-card group cursor-pointer" data-category="guest">
                    <div class="relative rounded-xl overflow-hidden shadow-lg aspect-video bg-gray-900">
                        <img src="https://images.unsplash.com/photo-1529070538774-1843cb3265df?w=600&h=400&fit=crop" alt="Sermon Thumbnail" class="w-full h-full object-cover opacity-80 group-hover:opacity-60 transition">
                        <div class="absolute inset-0 flex items-center justify-center">
                            <div class="w-16 h-16 bg-white/20 backdrop-blur-sm rounded-full flex items-center justify-center group-hover:scale-110 transition border-2 border-white">
                                <i class="fas fa-play text-white text-2xl ml-1"></i>
                            </div>
                        </div>
                        <div class="absolute bottom-0 left-0 right-0 bg-gradient-to-t from-black/80 to-transparent p-4">
                            <h3 class="text-white font-bold text-lg">Youth Empowerment</h3>
                            <p class="text-gray-300 text-sm">Rev. Mrs. Grace Adeyemi • 35 mins</p>
                        </div>
                    </div>
                </div>
            </div>

            <div class="mt-12 text-center">
                <button class="border-2 border-methodist-red text-methodist-red px-8 py-3 rounded-full font-semibold hover:bg-methodist-red hover:text-white transition">
                    <i class="fas fa-archive mr-2"></i> View Archive
                </button>
            </div>
        </div>
    </section>

    <!-- Podcast Section -->
    <section id="podcast" class="py-24 bg-gradient-to-br from-gray-900 to-methodist-dark text-white relative overflow-hidden">
        <div class="absolute inset-0 opacity-10">
            <div class="absolute top-0 left-0 w-full h-full" style="background-image: repeating-linear-gradient(45deg, transparent, transparent 35px, rgba(212,175,55,.1) 35px, rgba(212,175,55,.1) 70px);"></div>
        </div>

        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 relative z-10">
            <div class="grid md:grid-cols-2 gap-12 items-center">
                <div class="section-fade">
                    <div class="inline-block px-4 py-2 bg-methodist-gold/20 text-methodist-gold rounded-full text-sm font-semibold mb-4 border border-methodist-gold/30">
                        <i class="fas fa-podcast mr-2"></i> Audio Ministry
                    </div>
                    <h2 class="font-serif text-4xl md:text-5xl font-bold mb-6">Methodist Voice Podcast</h2>
                    <p class="text-gray-300 text-lg mb-8 leading-relaxed">
                        Listen to inspiring messages, Bible studies, and discussions on Christian living. Available on all major podcast platforms.
                    </p>

                    <!-- Audio Player -->
                    <div class="bg-white/10 backdrop-blur-md rounded-2xl p-6 border border-white/20 mb-8">
                        <div class="flex items-center space-x-4 mb-4">
                            <button onclick="togglePlay()" id="playBtn" class="w-14 h-14 bg-methodist-gold rounded-full flex items-center justify-center text-methodist-dark hover:scale-105 transition shadow-lg">
                                <i class="fas fa-play text-xl ml-1"></i>
                            </button>
                            <div class="flex-1">
                                <h4 class="font-bold text-lg" id="trackTitle">Episode 24: The Wesleyan Heritage</h4>
                                <p class="text-sm text-gray-400">Rt. Rev. J.A.M. Shittu • 32:15</p>
                            </div>
                        </div>
                        
                        <!-- Progress Bar -->
                        <div class="w-full bg-gray-700 rounded-full h-2 mb-4 cursor-pointer" onclick="seek(event)">
                            <div id="progressBar" class="bg-methodist-gold h-2 rounded-full w-0 transition-all duration-300"></div>
                        </div>

                        <div class="flex justify-between items-center text-xs text-gray-400">
                            <span id="currentTime">0:00</span>
                            <div class="flex space-x-1 h-8 items-end">
                                <div class="w-1 bg-methodist-gold audio-wave" style="animation-delay: 0s;"></div>
                                <div class="w-1 bg-methodist-gold audio-wave" style="animation-delay: 0.1s;"></div>
                                <div class="w-1 bg-methodist-gold audio-wave" style="animation-delay: 0.2s;"></div>
                                <div class="w-1 bg-methodist-gold audio-wave" style="animation-delay: 0.3s;"></div>
                                <div class="w-1 bg-methodist-gold audio-wave" style="animation-delay: 0.4s;"></div>
                            </div>
                            <span id="duration">32:15</span>
                        </div>
                    </div>

                    <div class="flex space-x-4">
                        <a href="#" class="flex items-center space-x-2 bg-white/10 hover:bg-white/20 px-4 py-2 rounded-lg transition border border-white/10">
                            <i class="fab fa-apple text-2xl"></i>
                            <div class="text-left">
                                <div class="text-xs text-gray-400">Listen on</div>
                                <div class="text-sm font-bold">Apple Podcasts</div>
                            </div>
                        </a>
                        <a href="#" class="flex items-center space-x-2 bg-white/10 hover:bg-white/20 px-4 py-2 rounded-lg transition border border-white/10">
                            <i class="fab fa-spotify text-2xl text-green-400"></i>
                            <div class="text-left">
                                <div class="text-xs text-gray-400">Listen on</div>
                                <div class="text-sm font-bold">Spotify</div>
                            </div>
                        </a>
                    </div>
                </div>

                <div class="space-y-4 section-fade">
                    <h3 class="font-serif text-2xl font-bold mb-6 text-methodist-gold">Recent Episodes</h3>
                    
                    <div class="bg-white/5 rounded-xl p-4 hover:bg-white/10 transition cursor-pointer border border-white/10" onclick="loadTrack(0)">
                        <div class="flex items-center space-x-4">
                            <div class="w-12 h-12 bg-methodist-red rounded-lg flex items-center justify-center text-white font-bold">24</div>
                            <div class="flex-1">
                                <h4 class="font-bold text-white">The Wesleyan Heritage</h4>
                                <p class="text-sm text-gray-400">Understanding our roots in the Methodist tradition</p>
                            </div>
                            <span class="text-sm text-gray-500">32:15</span>
                        </div>
                    </div>

                    <div class="bg-white/5 rounded-xl p-4 hover:bg-white/10 transition cursor-pointer border border-white/10" onclick="loadTrack(1)">
                        <div class="flex items-center space-x-4">
                            <div class="w-12 h-12 bg-methodist-red rounded-lg flex items-center justify-center text-white font-bold">23</div>
                            <div class="flex-1">
                                <h4 class="font-bold text-white">Living in Grace</h4>
                                <p class="text-sm text-gray-400">Exploring the doctrine of sanctification</p>
                            </div>
                            <span class="text-sm text-gray-500">28:45</span>
                        </div>
                    </div>

                    <div class="bg-white/5 rounded-xl p-4 hover:bg-white/10 transition cursor-pointer border border-white/10" onclick="loadTrack(2)">
                        <div class="flex items-center space-x-4">
                            <div class="w-12 h-12 bg-methodist-red rounded-lg flex items-center justify-center text-white font-bold">22</div>
                            <div class="flex-1">
                                <h4 class="font-bold text-white">Circuit Leadership</h4>
                                <p class="text-sm text-gray-400">Interview with Circuit Stewards</p>
                            </div>
                            <span class="text-sm text-gray-500">45:20</span>
                        </div>
                    </div>

                    <div class="bg-white/5 rounded-xl p-4 hover:bg-white/10 transition cursor-pointer border border-white/10" onclick="loadTrack(3)">
                        <div class="flex items-center space-x-4">
                            <div class="w-12 h-12 bg-methodist-red rounded-lg flex items-center justify-center text-white font-bold">21</div>
                            <div class="flex-1">
                                <h4 class="font-bold text-white">Youth and Mission</h4>
                                <p class="text-sm text-gray-400">Engaging the next generation</p>
                            </div>
                            <span class="text-sm text-gray-500">36:10</span>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Blog Section -->
    <section id="blog" class="py-24 bg-methodist-cream">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="text-center mb-16 section-fade">
                <h2 class="font-serif text-4xl font-bold text-gray-900 mb-4">Diocesan Blog</h2>
                <p class="text-gray-600 max-w-2xl mx-auto">News, reflections, and updates from the Diocese of Ado-Ekiti</p>
            </div>

            <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-8">
                <!-- Blog Post 1 -->
                <article class="bg-white rounded-xl shadow-lg overflow-hidden card-hover section-fade">
                    <div class="h-48 bg-gray-200 relative overflow-hidden">
                        <img src="https://images.unsplash.com/photo-1519491050282-cf00c82424ae?w=600&h=400&fit=crop" alt="Blog Image" class="w-full h-full object-cover">
                        <div class="absolute top-4 left-4 bg-methodist-red text-white text-xs font-bold px-3 py-1 rounded-full">News</div>
                    </div>
                    <div class="p-6">
                        <div class="flex items-center text-sm text-gray-500 mb-3">
                            <i class="far fa-calendar mr-2"></i> March 3, 2024
                            <span class="mx-2">•</span>
                            <i class="far fa-user mr-2"></i> Diocesan Office
                        </div>
                        <h3 class="text-xl font-bold text-gray-900 mb-3 hover:text-methodist-red transition">Annual Diocesan Conference 2024</h3>
                        <p class="text-gray-600 text-sm mb-4 line-clamp-3">
                            The 2024 Annual Diocesan Conference will hold from April 15-21, 2024 at the Cathedral Church of the Ascension, Ado-Ekiti. All Circuit Stewards and Secretaries are requested to attend.
                        </p>
                        <a href="#" class="text-methodist-red font-semibold text-sm hover:underline">Read More →</a>
                    </div>
                </article>

                <!-- Blog Post 2 -->
                <article class="bg-white rounded-xl shadow-lg overflow-hidden card-hover section-fade">
                    <div class="h-48 bg-gray-200 relative overflow-hidden">
                        <img src="https://images.unsplash.com/photo-1504052434569-70ad5836ab65?w=600&h=400&fit=crop" alt="Blog Image" class="w-full h-full object-cover">
                        <div class="absolute top-4 left-4 bg-methodist-gold text-methodist-dark text-xs font-bold px-3 py-1 rounded-full">Reflection</div>
                    </div>
                    <div class="p-6">
                        <div class="flex items-center text-sm text-gray-500 mb-3">
                            <i class="far fa-calendar mr-2"></i> February 28, 2024
                            <span class="mx-2">•</span>
                            <i class="far fa-user mr-2"></i> Rt. Rev. J.A.M. Shittu
                        </div>
                        <h3 class="text-xl font-bold text-gray-900 mb-3 hover:text-methodist-red transition">The Lenten Journey: A Call to Holiness</h3>
                        <p class="text-gray-600 text-sm mb-4 line-clamp-3">
                            As we enter the season of Lent, we are reminded of the Wesleyan emphasis on Christian perfection and the pursuit of holiness. This season calls us to self-examination and spiritual renewal.
                        </p>
                        <a href="#" class="text-methodist-red font-semibold text-sm hover:underline">Read More →</a>
                    </div>
                </article>

                <!-- Blog Post 3 -->
                <article class="bg-white rounded-xl shadow-lg overflow-hidden card-hover section-fade">
                    <div class="h-48 bg-gray-200 relative overflow-hidden">
                        <img src="https://images.unsplash.com/photo-1469571486292-0ba58a3f068b?w=600&h=400&fit=crop" alt="Blog Image" class="w-full h-full object-cover">
                        <div class="absolute top-4 left-4 bg-methodist-red text-white text-xs font-bold px-3 py-1 rounded-full">Community</div>
                    </div>
                    <div class="p-6">
                        <div class="flex items-center text-sm text-gray-500 mb-3">
                            <i class="far fa-calendar mr-2"></i> February 15, 2024
                            <span class="mx-2">•</span>
                            <i class="far fa-user mr-2"></i> Social Welfare Dept
                        </div>
                        <h3 class="text-xl font-bold text-gray-900 mb-3 hover:text-methodist-red transition">Diocesan Outreach: Medical Mission</h3>
                        <p class="text-gray-600 text-sm mb-4 line-clamp-3">
                            The Diocese conducted a successful medical outreach in Igede-Ekiti, providing free healthcare services to over 500 community members. This is part of our commitment to holistic ministry.
                        </p>
                        <a href="#" class="text-methodist-red font-semibold text-sm hover:underline">Read More →</a>
                    </div>
                </article>
            </div>

            <div class="mt-12 text-center">
                <button class="bg-methodist-dark text-white px-8 py-3 rounded-full font-semibold hover:bg-gray-800 transition shadow-lg">
                    <i class="fas fa-newspaper mr-2"></i> View All Articles
                </button>
            </div>
        </div>
    </section>

    <!-- Online Giving Section -->
    <section id="giving" class="py-24 bg-white relative overflow-hidden">
        <div class="absolute inset-0 bg-gradient-to-br from-methodist-red/5 to-methodist-gold/5"></div>
        
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 relative z-10">
            <div class="text-center mb-16 section-fade">
                <div class="inline-block p-4 bg-methodist-red/10 rounded-full mb-4">
                    <i class="fas fa-heart text-4xl text-methodist-red"></i>
                </div>
                <h2 class="font-serif text-4xl md:text-5xl font-bold text-gray-900 mb-4">Online Giving</h2>
                <p class="text-xl text-gray-600 max-w-3xl mx-auto">
                    "Each of you should give what you have decided in your heart to give, not reluctantly or under compulsion, for God loves a cheerful giver." — 2 Corinthians 9:7
                </p>
            </div>

            <div class="grid md:grid-cols-2 lg:grid-cols-4 gap-6 mb-12">
                <!-- Tithe -->
                <div class="bg-white rounded-2xl shadow-xl p-8 border-t-4 border-methodist-red card-hover section-fade text-center">
                    <div class="w-16 h-16 bg-methodist-red/10 rounded-full flex items-center justify-center mx-auto mb-4">
                        <i class="fas fa-percentage text-2xl text-methodist-red"></i>
                    </div>
                    <h3 class="text-xl font-bold text-gray-900 mb-2">Tithes</h3>
                    <p class="text-gray-600 text-sm mb-4">Return unto God the tenth of all He has blessed you with.</p>
                    <button onclick="openGiveModal('tithes')" class="w-full bg-methodist-red text-white py-3 rounded-lg font-semibold hover:bg-red-900 transition">
                        Give Tithe
                    </button>
                </div>

                <!-- Offering -->
                <div class="bg-white rounded-2xl shadow-xl p-8 border-t-4 border-methodist-gold card-hover section-fade text-center">
                    <div class="w-16 h-16 bg-methodist-gold/10 rounded-full flex items-center justify-center mx-auto mb-4">
                        <i class="fas fa-gift text-2xl text-methodist-gold"></i>
                    </div>
                    <h3 class="text-xl font-bold text-gray-900 mb-2">Offering</h3>
                    <p class="text-gray-600 text-sm mb-4">Freewill offerings for the work of the ministry.</p>
                    <button onclick="openGiveModal('offering')" class="w-full bg-methodist-gold text-methodist-dark py-3 rounded-lg font-semibold hover:bg-yellow-600 hover:text-white transition">
                        Give Offering
                    </button>
                </div>

                <!-- Project -->
                <div class="bg-white rounded-2xl shadow-xl p-8 border-t-4 border-methodist-red card-hover section-fade text-center">
                    <div class="w-16 h-16 bg-methodist-red/10 rounded-full flex items-center justify-center mx-auto mb-4">
                        <i class="fas fa-building text-2xl text-methodist-red"></i>
                    </div>
                    <h3 class="text-xl font-bold text-gray-900 mb-2">Building Project</h3>
                    <p class="text-gray-600 text-sm mb-4">Support the Cathedral Building Project and renovations.</p>
                    <button onclick="openGiveModal('project')" class="w-full bg-methodist-red text-white py-3 rounded-lg font-semibold hover:bg-red-900 transition">
                        Support Project
                    </button>
                </div>

                <!-- Welfare -->
                <div class="bg-white rounded-2xl shadow-xl p-8 border-t-4 border-methodist-gold card-hover section-fade text-center">
                    <div class="w-16 h-16 bg-methodist-gold/10 rounded-full flex items-center justify-center mx-auto mb-4">
                        <i class="fas fa-hands-helping text-2xl text-methodist-gold"></i>
                    </div>
                    <h3 class="text-xl font-bold text-gray-900 mb-2">Welfare</h3>
                    <p class="text-gray-600 text-sm mb-4">Support the needy, widows, and less privileged in our Diocese.</p>
                    <button onclick="openGiveModal('welfare')" class="w-full bg-methodist-gold text-methodist-dark py-3 rounded-lg font-semibold hover:bg-yellow-600 hover:text-white transition">
                        Give Welfare
                    </button>
                </div>
            </div>

            <!-- Bank Details -->
            <div class="bg-methodist-dark rounded-2xl p-8 md:p-12 text-white section-fade">
                <div class="grid md:grid-cols-2 gap-8 items-center">
                    <div>
                        <h3 class="font-serif text-2xl font-bold mb-4 text-methodist-gold">Bank Transfer Details</h3>
                        <p class="text-gray-300 mb-6">You can also give directly through bank transfer. Please include your name and purpose in the description.</p>
                        
                        <div class="space-y-4">
                            <div class="bg-white/10 rounded-lg p-4 border border-white/20">
                                <div class="flex justify-between items-center mb-2">
                                    <span class="text-gray-400 text-sm">Bank Name</span>
                                    <button onclick="copyToClipboard('First Bank of Nigeria')" class="text-methodist-gold hover:text-white transition">
                                        <i class="far fa-copy"></i>
                                    </button>
                                </div>
                                <p class="font-bold text-lg">First Bank of Nigeria</p>
                            </div>
                            
                            <div class="bg-white/10 rounded-lg p-4 border border-white/20">
                                <div class="flex justify-between items-center mb-2">
                                    <span class="text-gray-400 text-sm">Account Name</span>
                                    <button onclick="copyToClipboard('Methodist Church Nigeria, Diocese of Ado-Ekiti')" class="text-methodist-gold hover:text-white transition">
                                        <i class="far fa-copy"></i>
                                    </button>
                                </div>
                                <p class="font-bold text-lg">Methodist Church Nigeria, Diocese of Ado-Ekiti</p>
                            </div>
                            
                            <div class="bg-white/10 rounded-lg p-4 border border-white/20">
                                <div class="flex justify-between items-center mb-2">
                                    <span class="text-gray-400 text-sm">Account Number</span>
                                    <button onclick="copyToClipboard('2034567890')" class="text-methodist-gold hover:text-white transition">
                                        <i class="far fa-copy"></i>
                                    </button>
                                </div>
                                <p class="font-bold text-2xl text-methodist-gold">2034567890</p>
                            </div>
                        </div>
                    </div>
                    
                    <div class="bg-white/5 rounded-xl p-6 border border-white/10">
                        <h4 class="font-bold text-lg mb-4 text-methodist-gold">Giving Categories</h4>
                        <ul class="space-y-3 text-sm">
                            <li class="flex items-center justify-between py-2 border-b border-white/10">
                                <span>Diocesan Apportionment</span>
                                <i class="fas fa-check text-green-400"></i>
                            </li>
                            <li class="flex items-center justify-between py-2 border-b border-white/10">
                                <span>Circuit Assessment</span>
                                <i class="fas fa-check text-green-400"></i>
                            </li>
                            <li class="flex items-center justify-between py-2 border-b border-white/10">
                                <span>Ministers' Welfare</span>
                                <i class="fas fa-check text-green-400"></i>
                            </li>
                            <li class="flex items-center justify-between py-2 border-b border-white/10">
                                <span>Evangelism & Mission</span>
                                <i class="fas fa-check text-green-400"></i>
                            </li>
                            <li class="flex items-center justify-between py-2">
                                <span>Education Fund</span>
                                <i class="fas fa-check text-green-400"></i>
                            </li>
                        </ul>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Footer -->
    <footer class="bg-gray-900 text-white pt-16 pb-8 border-t-4 border-methodist-gold">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="grid md:grid-cols-4 gap-8 mb-12">
                <div class="col-span-2">
                    <div class="flex items-center space-x-3 mb-4">
                        <div class="w-10 h-10 bg-methodist-red rounded-full flex items-center justify-center text-white font-bold border-2 border-methodist-gold">
                            M
                        </div>
                        <div>
                            <h3 class="font-serif text-lg font-bold">Methodist Church Nigeria</h3>
                            <p class="text-xs text-gray-400">Diocese of Ado-Ekiti</p>
                        </div>
                    </div>
                    <p class="text-gray-400 text-sm leading-relaxed mb-4 max-w-md">
                        Continuing the legacy of faith since 1842. The Diocese of Ado-Ekiti is committed to preaching the Gospel, making disciples, and serving humanity across Ekiti State.
                    </p>
                    <div class="flex space-x-4">
                        <a href="#" class="w-10 h-10 bg-white/10 rounded-full flex items-center justify-center hover:bg-methodist-red transition">
                            <i class="fab fa-facebook-f"></i>
                        </a>
                        <a href="#" class="w-10 h-10 bg-white/10 rounded-full flex items-center justify-center hover:bg-methodist-red transition">
                            <i class="fab fa-youtube"></i>
                        </a>
                        <a href="#" class="w-10 h-10 bg-white/10 rounded-full flex items-center justify-center hover:bg-methodist-red transition">
                            <i class="fab fa-instagram"></i>
                        </a>
                        <a href="#" class="w-10 h-10 bg-white/10 rounded-full flex items-center justify-center hover:bg-methodist-red transition">
                            <i class="fab fa-twitter"></i>
                        </a>
                    </div>
                </div>

                <div>
                    <h4 class="font-bold text-lg mb-4 text-methodist-gold">Quick Links</h4>
                    <ul class="space-y-2 text-sm text-gray-400">
                        <li><a href="#home" class="hover:text-white transition">Home</a></li>
                        <li><a href="#history" class="hover:text-white transition">Our History</a></li>
                        <li><a href="#circuits" class="hover:text-white transition">Circuits & Sections</a></li>
                        <li><a href="#sermons" class="hover:text-white transition">Video Sermons</a></li>
                        <li><a href="#podcast" class="hover:text-white transition">Podcast</a></li>
                        <li><a href="#giving" class="hover:text-white transition">Online Giving</a></li>
                    </ul>
                </div>

                <div>
                    <h4 class="font-bold text-lg mb-4 text-methodist-gold">Contact Us</h4>
                    <ul class="space-y-3 text-sm text-gray-400">
                        <li class="flex items-start space-x-3">
                            <i class="fas fa-map-marker-alt text-methodist-red mt-1"></i>
                            <span>Cathedral Church of the Ascension<br>Oke-Bola, Ado-Ekiti<br>Ekiti State, Nigeria</span>
                        </li>
                        <li class="flex items-center space-x-3">
                            <i class="fas fa-phone text-methodist-red"></i>
                            <span>+234 803 XXX XXXX</span>
                        </li>
                        <li class="flex items-center space-x-3">
                            <i class="fas fa-envelope text-methodist-red"></i>
                            <span>info@methodistadodiocese.org</span>
                        </li>
                    </ul>
                </div>
            </div>

            <div class="border-t border-gray-800 pt-8 flex flex-col md:flex-row justify-between items-center">
                <p class="text-gray-500 text-sm mb-4 md:mb-0">
                    © 2024 Methodist Church Nigeria, Diocese of Ado-Ekiti. All rights reserved.
                </p>
                <p class="text-gray-600 text-xs">
                    Under the Episcopacy of <span class="text-methodist-gold">Rt. Rev. Jeremiah Abidemi M. Shittu</span>
                </p>
            </div>
        </div>
    </footer>

    <!-- Giving Modal -->
    <div id="giveModal" class="fixed inset-0 bg-black/80 backdrop-blur-sm z-50 hidden flex items-center justify-center p-4">
        <div class="bg-white rounded-2xl max-w-md w-full p-8 relative animate-[fadeIn_0.3s_ease-out]">
            <button onclick="closeGiveModal()" class="absolute top-4 right-4 text-gray-400 hover:text-gray-600">
                <i class="fas fa-times text-xl"></i>
            </button>
            
            <div class="text-center mb-6">
                <div class="w-16 h-16 bg-methodist-red/10 rounded-full flex items-center justify-center mx-auto mb-4">
                    <i class="fas fa-heart text-2xl text-methodist-red"></i>
                </div>
                <h3 class="text-2xl font-bold text-gray-900" id="modalTitle">Give Tithe</h3>
                <p class="text-gray-600 text-sm mt-2">Secure online payment</p>
            </div>

            <form class="space-y-4" onsubmit="handleGive(event)">
                <div>
                    <label class="block text-sm font-medium text-gray-700 mb-1">Amount (₦)</label>
                    <input type="number" placeholder="Enter amount" class="w-full px-4 py-3 rounded-lg border border-gray-300 focus:ring-2 focus:ring-methodist-red focus:border-transparent outline-none" required>
                </div>
                
                <div>
                    <label class="block text-sm font-medium text-gray-700 mb-1">Full Name</label>
                    <input type="text" placeholder="Your name" class="w-full px-4 py-3 rounded-lg border border-gray-300 focus:ring-2 focus:ring-methodist-red focus:border-transparent outline-none" required>
                </div>

                <div>
                    <label class="block text-sm font-medium text-gray-700 mb-1">Email</label>
                    <input type="email" placeholder="your@email.com" class="w-full px-4 py-3 rounded-lg border border-gray-300 focus:ring-2 focus:ring-methodist-red focus:border-transparent outline-none" required>
                </div>

                <div>
                    <label class="block text-sm font-medium text-gray-700 mb-1">Circuit/Local Church</label>
                    <select class="w-full px-4 py-3 rounded-lg border border-gray-300 focus:ring-2 focus:ring-methodist-red focus:border-transparent outline-none">
                        <option>Select your church</option>
                        <option>Cathedral Church of the Ascension</option>
                        <option>St. Paul's Methodist Church, Ikere</option>
                        <option>Methodist Church, Igede</option>
                        <option>Trinity Methodist Church, Iyin</option>
                        <option>Other</option>
                    </select>
                </div>

                <button type="submit" class="w-full bg-methodist-red text-white py-4 rounded-lg font-bold text-lg hover:bg-red-900 transition shadow-lg mt-6">
                    Proceed to Payment
                </button>
                
                <p class="text-xs text-center text-gray-500 mt-4">
                    <i class="fas fa-lock mr-1"></i> Secured by Paystack
                </p>
            </form>
        </div>
    </div>

    <script>
        // Mobile Menu Toggle
        function toggleMobileMenu() {
            const menu = document.getElementById('mobileMenu');
            menu.classList.toggle('hidden');
        }

        // Smooth Scroll
        document.querySelectorAll('a[href^="#"]').forEach(anchor => {
            anchor.addEventListener('click', function (e) {
                e.preventDefault();
                const target = document.querySelector(this.getAttribute('href'));
                if (target) {
                    target.scrollIntoView({ behavior: 'smooth', block: 'start' });
                    document.getElementById('mobileMenu').classList.add('hidden');
                }
            });
        });

        // Scroll Animation
        const observerOptions = {
            threshold: 0.1,
            rootMargin: '0px 0px -50px 0px'
        };

        const observer = new IntersectionObserver((entries) => {
            entries.forEach(entry => {
                if (entry.isIntersecting) {
                    entry.target.classList.add('visible');
                }
            });
        }, observerOptions);

        document.querySelectorAll('.section-fade').forEach(el => observer.observe(el));

        // Sermon Filter
        function filterSermons(category) {
            const cards = document.querySelectorAll('.sermon-card');
            const buttons = document.querySelectorAll('.sermon-filter');
            
            buttons.forEach(btn => {
                btn.classList.remove('bg-methodist-red', 'text-white');
                btn.classList.add('bg-gray-200', 'text-gray-700');
            });
            
            event.target.classList.remove('bg-gray-200', 'text-gray-700');
            event.target.classList.add('bg-methodist-red', 'text-white');
            
            cards.forEach(card => {
                if (category === 'all' || card.dataset.category === category) {
                    card.style.display = 'block';
                    setTimeout(() => card.style.opacity = '1', 10);
                } else {
                    card.style.opacity = '0';
                    setTimeout(() => card.style.display = 'none', 300);
                }
            });
        }

        // Podcast Player Simulation
        let isPlaying = false;
        let currentTrack = 0;
        let progress = 0;
        let progressInterval;

        const tracks = [
            { title: "Episode 24: The Wesleyan Heritage", author: "Rt. Rev. J.A.M. Shittu", duration: "32:15" },
            { title: "Episode 23: Living in Grace", author: "Rev. Dr. Sunday Oni", duration: "28:45" },
            { title: "Episode 22: Circuit Leadership", author: "Rev. John Adeyemi", duration: "45:20" },
            { title: "Episode 21: Youth and Mission", author: "Rev. Mrs. Grace Adeyemi", duration: "36:10" }
        ];

        function togglePlay() {
            isPlaying = !isPlaying;
            const btn = document.getElementById('playBtn');
            const icon = btn.querySelector('i');
            
            if (isPlaying) {
                icon.classList.remove('fa-play');
                icon.classList.add('fa-pause');
                startProgress();
            } else {
                icon.classList.remove('fa-pause');
                icon.classList.add('fa-play');
                stopProgress();
            }
        }

        function startProgress() {
            progressInterval = setInterval(() => {
                progress += 0.5;
                if (progress > 100) {
                    progress = 0;
                    togglePlay();
                }
                document.getElementById('progressBar').style.width = progress + '%';
                
                // Update time simulation
                const currentSeconds = Math.floor((progress / 100) * 1935); // 32:15 in seconds
                const mins = Math.floor(currentSeconds / 60);
                const secs = currentSeconds % 60;
                document.getElementById('currentTime').textContent = `${mins}:${secs.toString().padStart(2, '0')}`;
            }, 1000);
        }

        function stopProgress() {
            clearInterval(progressInterval);
        }

        function loadTrack(index) {
            currentTrack = index;
            const track = tracks[index];
            document.getElementById('trackTitle').textContent = track.title;
            document.querySelector('#playBtn').nextElementSibling.querySelector('p').textContent = `${track.author} • ${track.duration}`;
            document.getElementById('duration').textContent = track.duration;
            progress = 0;
            document.getElementById('progressBar').style.width = '0%';
            document.getElementById('currentTime').textContent = '0:00';
            if (isPlaying) {
                stopProgress();
                startProgress();
            }
        }

        function seek(event) {
            const bar = event.currentTarget;
            const clickX = event.offsetX;
            const width = bar.offsetWidth;
            progress = (clickX / width) * 100;
            document.getElementById('progressBar').style.width = progress + '%';
        }

        // Giving Modal
        function openGiveModal(type) {
            const titles = {
                'tithes': 'Give Your Tithe',
                'offering': 'Give Offering',
                'project': 'Support Building Project',
                'welfare': 'Give to Welfare'
            };
            document.getElementById('modalTitle').textContent = titles[type];
            document.getElementById('giveModal').classList.remove('hidden');
        }

        function closeGiveModal() {
            document.getElementById('giveModal').classList.add('hidden');
        }

        function handleGive(e) {
            e.preventDefault();
            alert('Thank you for your generosity! This would connect to Paystack in production.');
            closeGiveModal();
        }

        function copyToClipboard(text) {
            navigator.clipboard.writeText(text).then(() => {
                alert('Copied to clipboard: ' + text);
            });
        }

        // Close modal on outside click
        document.getElementById('giveModal').addEventListener('click', function(e) {
            if (e.target === this) closeGiveModal();
        });
    </script>
</body>
</html>
