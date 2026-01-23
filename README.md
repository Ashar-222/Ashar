[the muscle factory.html](https://github.com/user-attachments/files/24821570/the.muscle.factory.html)[Uploading the muscle fac<html lang="en" class="scroll-smooth"><head><meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>The Muscle Factory | Karachi, PK</title>
<script src="https://cdn.tailwindcss.com"></script>
<script src="https://code.iconify.design/iconify-icon/1.0.7/iconify-icon.min.js"></script>
<link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600&amp;display=swap" rel="stylesheet">
<style>
body { font-family: 'Inter', sans-serif; }
/* Custom scrollbar */
::-webkit-scrollbar { width: 8px; }
::-webkit-scrollbar-track { background: #0a0a0a; }
::-webkit-scrollbar-thumb { background: #333; border-radius: 4px; }
::-webkit-scrollbar-thumb:hover { background: #4d4d4d; }
/* Background Noise */
.bg-noise {
background-image: url("data:image/svg+xml,%3Csvg viewBox='0 0 200 200' xmlns='http://www.w3.org/2000/svg'%3E%3Cfilter id='noiseFilter'%3E%3CfeTurbulence type='fractalNoise' baseFrequency='0.65' numOctaves='3' stitchTiles='stitch'/%3E%3C/filter%3E%3Crect width='100%25' height='100%25' filter='url(%23noiseFilter)' opacity='0.05'/%3E%3C/svg%3E");
}
/* Animation Classes */
.reveal {
opacity: 0;
transform: translateY(30px);
transition: opacity 1s cubic-bezier(0.16, 1, 0.3, 1), transform 1s cubic-bezier(0.16, 1, 0.3, 1);
will-change: opacity, transform;
}
.reveal.active {
opacity: 1;
transform: translateY(0);
}
/* Stagger Delays */
.delay-100 { transition-delay: 100ms; }
.delay-200 { transition-delay: 200ms; }
.delay-300 { transition-delay: 300ms; }
.delay-400 { transition-delay: 400ms; }
/* Smooth Card Hover */
.card-hover {
transition: all 0.4s cubic-bezier(0.16, 1, 0.3, 1);
}
.card-hover:hover {
transform: translateY(-4px);
box-shadow: 0 20px 40px -10px rgba(0, 0, 0, 0.5);
}
</style></head>
<body class="bg-neutral-950 text-neutral-200 antialiased selection:bg-lime-400 selection:text-black overflow-x-hidden">

    <!-- Navigation -->
    <nav class="fixed w-full z-50 top-0 bg-neutral-950/80 backdrop-blur-md border-b border-white/5 transition-all duration-300">
        <div class="max-w-7xl mx-auto px-6 h-16 flex items-center justify-between">
            <div class="flex items-center gap-2 reveal active">
                <iconify-icon icon="lucide:dumbbell" class="text-lime-400 text-xl" stroke-width="1.5"></iconify-icon>
                <span class="text-white font-semibold tracking-tight text-lg uppercase">The Muscle<span class="text-neutral-500">Factory</span></span>
            </div>
            <a href="https://maps.app.goo.gl/TzcWAESuB72iRJoX6" target="_blank" class="hidden md:flex items-center gap-2 text-xs font-medium uppercase tracking-widest text-neutral-400 hover:text-white transition-colors reveal active delay-100">
                Karachi, PK
                <div class="h-1.5 w-1.5 rounded-full bg-lime-500 animate-pulse"></div>
            </a>
            <a href="#booking" class="bg-white text-black text-sm font-medium py-2 px-4 rounded hover:bg-neutral-200 transition-all reveal active delay-200">
                Book Intro
            </a>
        </div>
    </nav>

    <!-- 1. Hero Section -->
    <section class="relative min-h-screen flex items-center justify-center overflow-hidden pt-16">
        <!-- Background Image with Overlay -->
        <div class="absolute inset-0 z-0">
            <!-- Provided Hero Image -->
            <img src="https://img.sanishtech.com/u/57ec2bd889c3c9f6423fb1428a6c9e63.png" alt="The Muscle Factory Hero" class="w-full h-full object-cover opacity-40 scale-100">
            <div class="absolute inset-0 bg-gradient-to-t from-neutral-950 via-neutral-950/60 to-transparent"></div>
            <div class="absolute inset-0 bg-noise opacity-30 mix-blend-overlay"></div>
        </div>

        <div class="relative z-10 max-w-4xl mx-auto px-6 text-center">
            <div class="reveal">
                <a href="https://maps.app.goo.gl/TzcWAESuB72iRJoX6" target="_blank" class="inline-flex items-center gap-2 px-3 py-1 rounded-full border border-lime-500/30 bg-lime-500/10 text-lime-400 text-xs font-medium tracking-wide mb-8 uppercase hover:bg-lime-500/20 transition-colors">
                    <iconify-icon icon="lucide:map-pin" width="14" stroke-width="1.5"></iconify-icon>
                    Qayyumabad, Karachi
                </a>
            </div>
            
            <h1 class="reveal delay-100 text-5xl md:text-7xl lg:text-8xl font-semibold text-white tracking-tighter leading-tight mb-6">
                Build Your Legacy.<br>
                <span class="text-transparent bg-clip-text bg-gradient-to-r from-neutral-200 to-neutral-600">At The Muscle Factory.</span>
            </h1>
            
            <p class="reveal delay-200 text-lg md:text-xl text-neutral-400 max-w-2xl mx-auto mb-10 leading-relaxed font-light">
                The premier 24-hour training facility in Karachi. Built for those who don't make excuses.
            </p>
            
            <div class="reveal delay-300 flex flex-col sm:flex-row items-center justify-center gap-4">
                <a href="#booking" class="group w-full sm:w-auto bg-lime-400 hover:bg-lime-500 text-black text-sm font-semibold py-4 px-8 rounded transition-all transform hover:-translate-y-1 text-center shadow-[0_0_20px_rgba(163,230,53,0.3)] hover:shadow-[0_0_30px_rgba(163,230,53,0.5)]">
                    Book a Free Intro
                </a>
                <a href="https://wa.me/923212812232" target="_blank" class="group w-full sm:w-auto bg-transparent border border-white/20 hover:border-green-500 hover:text-green-400 text-white text-sm font-medium py-4 px-8 rounded transition-all hover:bg-white/5 text-center flex items-center justify-center gap-2">
                    <iconify-icon icon="lucide:message-circle" width="16" stroke-width="1.5"></iconify-icon>
                    WhatsApp Us
                </a>
            </div>
        </div>
    </section>

    <!-- 2. Who This Is For / Not For -->
    <section class="py-24 bg-neutral-950 border-t border-white/5">
        <div class="max-w-7xl mx-auto px-6">
            <div class="grid grid-cols-1 md:grid-cols-2 gap-px bg-neutral-800 border border-neutral-800 overflow-hidden rounded-lg reveal">
                
                <!-- This is for you -->
                <div class="bg-neutral-900/50 p-10 md:p-16 relative group transition-colors duration-500 hover:bg-neutral-900">
                    <div class="absolute top-0 left-0 w-full h-1 bg-lime-500 origin-left scale-x-0 group-hover:scale-x-100 transition-transform duration-500 ease-out"></div>
                    <h3 class="text-2xl font-semibold text-white tracking-tight mb-8 flex items-center gap-3">
                        <span class="text-lime-400">THIS IS FOR YOU</span> IF...
                    </h3>
                    <ul class="space-y-6">
                        <li class="flex items-start gap-4">
                            <div class="mt-1 text-lime-400">
                                <iconify-icon icon="lucide:check-circle-2" width="24" stroke-width="1.5"></iconify-icon>
                            </div>
                            <div>
                                <h4 class="text-white font-medium">You need 24/7 Access</h4>
                                <p class="text-sm text-neutral-400 mt-1">We are open 24 hours a day, Mon-Sat. Your schedule is no longer an excuse.</p>
                            </div>
                        </li>
                        <li class="flex items-start gap-4">
                            <div class="mt-1 text-lime-400">
                                <iconify-icon icon="lucide:check-circle-2" width="24" stroke-width="1.5"></iconify-icon>
                            </div>
                            <div>
                                <h4 class="text-white font-medium">You value serious equipment</h4>
                                <p class="text-sm text-neutral-400 mt-1">Professional grade machinery maintained to perfection.</p>
                            </div>
                        </li>
                        <li class="flex items-start gap-4">
                            <div class="mt-1 text-lime-400">
                                <iconify-icon icon="lucide:check-circle-2" width="24" stroke-width="1.5"></iconify-icon>
                            </div>
                            <div>
                                <h4 class="text-white font-medium">You’re serious about results</h4>
                                <p class="text-sm text-neutral-400 mt-1">You are ready to invest time, effort, and resources into your health.</p>
                            </div>
                        </li>
                    </ul>
                </div>

                <!-- This is NOT for you -->
                <div class="bg-neutral-950 p-10 md:p-16 relative transition-colors duration-500 hover:bg-neutral-900/80">
                    <h3 class="text-2xl font-semibold text-neutral-400 tracking-tight mb-8 flex items-center gap-3">
                        <span class="text-neutral-600">THIS IS NOT FOR YOU</span> IF...
                    </h3>
                    <ul class="space-y-6 opacity-60">
                        <li class="flex items-start gap-4 grayscale">
                            <div class="mt-1 text-neutral-500">
                                <iconify-icon icon="lucide:x-circle" width="24" stroke-width="1.5"></iconify-icon>
                            </div>
                            <div>
                                <h4 class="text-neutral-300 font-medium">You want a crowded social club</h4>
                                <p class="text-sm text-neutral-500 mt-1">We are here to train. If you want to socialize on the machines, look elsewhere.</p>
                            </div>
                        </li>
                        <li class="flex items-start gap-4 grayscale">
                            <div class="mt-1 text-neutral-500">
                                <iconify-icon icon="lucide:x-circle" width="24" stroke-width="1.5"></iconify-icon>
                            </div>
                            <div>
                                <h4 class="text-neutral-300 font-medium">You avoid hard work</h4>
                                <p class="text-sm text-neutral-500 mt-1">Results require sweat. If you want a magic pill, we can't help you.</p>
                            </div>
                        </li>
                        <li class="flex items-start gap-4 grayscale">
                            <div class="mt-1 text-neutral-500">
                                <iconify-icon icon="lucide:x-circle" width="24" stroke-width="1.5"></iconify-icon>
                            </div>
                            <div>
                                <h4 class="text-neutral-300 font-medium">You’re not ready to commit</h4>
                                <p class="text-sm text-neutral-500 mt-1">Inconsistency kills progress. We work with committed individuals.</p>
                            </div>
                        </li>
                    </ul>
                </div>

            </div>
        </div>
    </section>

    <!-- 3. Programs Section -->
    <section id="programs" class="py-24 bg-neutral-950 relative">
        <div class="max-w-7xl mx-auto px-6">
            <div class="mb-16 reveal">
                <h2 class="text-3xl md:text-5xl font-semibold text-white tracking-tight mb-6">Elite Programming</h2>
                <p class="text-neutral-400 max-w-xl text-lg">Choose the vehicle for your transformation. No hidden fees, just pure value.</p>
            </div>

            <div class="grid grid-cols-1 lg:grid-cols-3 gap-6">
                
                <!-- Card 1 -->
                <div class="card-hover reveal bg-neutral-900 border border-white/5 rounded-xl p-8 hover:border-lime-500/30 flex flex-col group">
                    <div class="mb-6 p-3 bg-neutral-800 w-fit rounded-lg text-white group-hover:text-lime-400 transition-colors">
                        <iconify-icon icon="lucide:users" width="24" stroke-width="1.5"></iconify-icon>
                    </div>
                    <h3 class="text-xl font-semibold text-white mb-2 tracking-tight">Open Gym Access</h3>
                    <p class="text-neutral-400 text-sm mb-8 h-10">Access to our premium facility during all opening hours.</p>
                    <ul class="space-y-4 mb-8 flex-1">
                        <li class="flex items-center gap-3 text-sm text-neutral-300">
                            <iconify-icon icon="lucide:check" class="text-lime-500" stroke-width="1.5"></iconify-icon> Open 24 Hours (Mon-Sat)
                        </li>
                        <li class="flex items-center gap-3 text-sm text-neutral-300">
                            <iconify-icon icon="lucide:check" class="text-lime-500" stroke-width="1.5"></iconify-icon> High Energy Atmosphere
                        </li>
                        <li class="flex items-center gap-3 text-sm text-neutral-300">
                            <iconify-icon icon="lucide:check" class="text-lime-500" stroke-width="1.5"></iconify-icon> Most Affordable Entry
                        </li>
                    </ul>
                    <a href="#booking" class="w-full block text-center border border-white/10 hover:bg-white hover:text-black text-white py-3 rounded text-sm font-medium transition-colors">Inquire Now</a>
                </div>

                <!-- Card 2 (Popular) -->
                <div class="card-hover reveal delay-100 bg-neutral-900 border border-lime-500/50 rounded-xl p-8 relative shadow-[0_0_30px_rgba(132,204,22,0.1)] flex flex-col transform md:-translate-y-4 group">
                    <div class="absolute -top-3 left-1/2 -translate-x-1/2 bg-lime-500 text-black text-[10px] font-bold uppercase tracking-widest py-1 px-3 rounded-full">
                        Most Popular
                    </div>
                    <div class="mb-6 p-3 bg-lime-500 w-fit rounded-lg text-black">
                        <iconify-icon icon="lucide:dumbbell" width="24" stroke-width="1.5"></iconify-icon>
                    </div>
                    <h3 class="text-xl font-semibold text-white mb-2 tracking-tight">1-on-1 Personal Training</h3>
                    <p class="text-neutral-400 text-sm mb-8 h-10">The gold standard. 100% focus on you, your mechanics, and your goals.</p>
                    <ul class="space-y-4 mb-8 flex-1">
                        <li class="flex items-center gap-3 text-sm text-white">
                            <iconify-icon icon="lucide:check" class="text-lime-400" stroke-width="1.5"></iconify-icon> Fully Customized Plan
                        </li>
                        <li class="flex items-center gap-3 text-sm text-white">
                            <iconify-icon icon="lucide:check" class="text-lime-400" stroke-width="1.5"></iconify-icon> Nutrition Guidance
                        </li>
                        <li class="flex items-center gap-3 text-sm text-white">
                            <iconify-icon icon="lucide:check" class="text-lime-400" stroke-width="1.5"></iconify-icon> Maximum Accountability
                        </li>
                        <li class="flex items-center gap-3 text-sm text-white">
                            <iconify-icon icon="lucide:check" class="text-lime-400" stroke-width="1.5"></iconify-icon> Biometrics Tracking
                        </li>
                    </ul>
                    <a href="#booking" class="w-full block text-center bg-lime-400 hover:bg-lime-500 text-black py-3 rounded text-sm font-semibold transition-colors shadow-lg shadow-lime-500/20">Inquire Now</a>
                </div>

                <!-- Card 3 -->
                <div class="card-hover reveal delay-200 bg-neutral-900 border border-white/5 rounded-xl p-8 hover:border-lime-500/30 flex flex-col group">
                    <div class="mb-6 p-3 bg-neutral-800 w-fit rounded-lg text-white group-hover:text-lime-400 transition-colors">
                        <iconify-icon icon="lucide:smartphone" width="24" stroke-width="1.5"></iconify-icon>
                    </div>
                    <h3 class="text-xl font-semibold text-white mb-2 tracking-tight">Hybrid Coaching</h3>
                    <p class="text-neutral-400 text-sm mb-8 h-10">Best of both worlds. Train with us in-person and follow our app at home.</p>
                    <ul class="space-y-4 mb-8 flex-1">
                        <li class="flex items-center gap-3 text-sm text-neutral-300">
                            <iconify-icon icon="lucide:check" class="text-lime-500" stroke-width="1.5"></iconify-icon> In-Person + Remote
                        </li>
                        <li class="flex items-center gap-3 text-sm text-neutral-300">
                            <iconify-icon icon="lucide:check" class="text-lime-500" stroke-width="1.5"></iconify-icon> Flexible Schedule
                        </li>
                        <li class="flex items-center gap-3 text-sm text-neutral-300">
                            <iconify-icon icon="lucide:check" class="text-lime-500" stroke-width="1.5"></iconify-icon> App Access 24/7
                        </li>
                    </ul>
                    <a href="#booking" class="w-full block text-center border border-white/10 hover:bg-white hover:text-black text-white py-3 rounded text-sm font-medium transition-colors">Inquire Now</a>
                </div>

            </div>
        </div>
    </section>

    <!-- 4. Location Details & Hours -->
    <section class="py-24 bg-neutral-900 border-y border-white/5">
        <div class="max-w-7xl mx-auto px-6">
            <div class="grid grid-cols-1 lg:grid-cols-2 gap-12 items-center">
                <!-- Info -->
                <div class="reveal">
                    <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full border border-lime-500/30 bg-lime-500/10 text-lime-400 text-xs font-medium tracking-wide mb-6 uppercase">
                        <iconify-icon icon="lucide:clock" width="14" stroke-width="1.5"></iconify-icon>
                        Open Now
                    </div>
                    <h2 class="text-3xl md:text-4xl font-semibold text-white tracking-tight mb-6">Visit Our Facility</h2>
                    <p class="text-neutral-400 mb-8 leading-relaxed">
                        Located conveniently in Qayyumabad, we provide a safe, secure, and fully equipped environment for your training needs day or night.
                    </p>

                    <div class="space-y-6">
                        <!-- Address -->
                        <div class="flex items-start gap-4">
                            <div class="w-10 h-10 rounded bg-neutral-800 flex items-center justify-center text-lime-400 shrink-0">
                                <iconify-icon icon="lucide:map-pin" width="20"></iconify-icon>
                            </div>
                            <div>
                                <h4 class="text-white font-medium mb-1">Location</h4>
                                <p class="text-neutral-400 text-sm">Street No. 6, C Area<br>Qayyumabad, Karachi, 75640<br>Pakistan</p>
                                <p class="text-neutral-500 text-xs mt-2 font-mono">Plus Code: R3FM+RC Qayyumabad</p>
                            </div>
                        </div>

                        <!-- Hours -->
                        <div class="flex items-start gap-4">
                            <div class="w-10 h-10 rounded bg-neutral-800 flex items-center justify-center text-lime-400 shrink-0">
                                <iconify-icon icon="lucide:calendar-clock" width="20"></iconify-icon>
                            </div>
                            <div>
                                <h4 class="text-white font-medium mb-1">Opening Hours</h4>
                                <div class="grid grid-cols-2 gap-x-8 gap-y-2 text-sm text-neutral-400">
                                    <div class="flex justify-between w-40"><span>Monday</span> <span class="text-white">24 Hours</span></div>
                                    <div class="flex justify-between w-40"><span>Tuesday</span> <span class="text-white">24 Hours</span></div>
                                    <div class="flex justify-between w-40"><span>Wednesday</span> <span class="text-white">24 Hours</span></div>
                                    <div class="flex justify-between w-40"><span>Thursday</span> <span class="text-white">24 Hours</span></div>
                                    <div class="flex justify-between w-40"><span>Friday</span> <span class="text-white">24 Hours</span></div>
                                    <div class="flex justify-between w-40"><span>Saturday</span> <span class="text-white">24 Hours</span></div>
                                    <div class="flex justify-between w-40 text-red-400"><span>Sunday</span> <span>Closed</span></div>
                                </div>
                            </div>
                        </div>

                        <!-- Phone -->
                        <div class="flex items-start gap-4">
                            <div class="w-10 h-10 rounded bg-neutral-800 flex items-center justify-center text-lime-400 shrink-0">
                                <iconify-icon icon="lucide:phone" width="20"></iconify-icon>
                            </div>
                            <div>
                                <h4 class="text-white font-medium mb-1">Contact</h4>
                                <a href="tel:+923212812232" class="text-neutral-400 text-sm hover:text-lime-400 transition-colors block">+92 321 2812232</a>
                                <a href="https://wa.me/923212812232" class="text-neutral-400 text-sm hover:text-lime-400 transition-colors mt-1 inline-flex items-center gap-1">
                                    Chat on WhatsApp <iconify-icon icon="lucide:external-link" width="12"></iconify-icon>
                                </a>
                            </div>
                        </div>
                    </div>
                </div>

                <!-- Map / Image Area -->
                <div class="relative h-[500px] bg-neutral-800 rounded-2xl overflow-hidden border border-white/5 reveal delay-100 group">
                    <!-- Placeholder Image for Map Location -->
                    <img src="https://images.unsplash.com/photo-1571902943202-507ec2618e8f?q=80&w=1975&auto=format&fit=crop" alt="Gym Interior" class="w-full h-full object-cover opacity-60 group-hover:opacity-40 transition-opacity duration-500">
                    
                    <div class="absolute inset-0 flex items-center justify-center">
                        <a href="https://maps.app.goo.gl/TzcWAESuB72iRJoX6" target="_blank" class="bg-lime-500 hover:bg-lime-400 text-black font-semibold py-3 px-6 rounded-full flex items-center gap-2 transform transition-all hover:scale-105 shadow-xl">
                            <iconify-icon icon="lucide:map" width="18"></iconify-icon>
                            Get Directions
                        </a>
                    </div>
                    <div class="absolute bottom-4 right-4 bg-black/80 backdrop-blur px-3 py-1 rounded text-xs text-white">
                        <iconify-icon icon="lucide:navigation" class="inline mr-1"></iconify-icon> Qayyumabad, Karachi
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- 5. Coach Intro -->
    <section class="py-24 bg-neutral-950">
        <div class="max-w-5xl mx-auto px-6">
            <div class="flex flex-col md:flex-row items-center gap-12">
                <div class="w-full md:w-1/2 relative reveal">
                    <div class="aspect-[3/4] rounded-lg overflow-hidden bg-neutral-900 relative group">
                        <!-- Provided Trainer Image -->
                        <img src="https://img.sanishtech.com/u/4da9af3982108481c996572ba1dfaa47.png" alt="The Muscle Factory Trainer" class="w-full h-full object-cover grayscale group-hover:grayscale-0 transition-all duration-700 ease-out scale-100 group-hover:scale-105">
                        <div class="absolute inset-0 bg-gradient-to-t from-black/80 via-black/20 to-transparent"></div>
                        
                        <!-- Location Link Overlay -->
                        <div class="absolute inset-0 flex items-center justify-center opacity-0 group-hover:opacity-100 transition-opacity duration-300">
                            <a href="https://maps.app.goo.gl/TzcWAESuB72iRJoX6" target="_blank" class="bg-lime-500 text-black font-semibold py-3 px-6 rounded-full flex items-center gap-2 transform hover:scale-105 shadow-xl transition-transform">
                                <iconify-icon icon="lucide:map-pin" width="18"></iconify-icon>
                                View Location
                            </a>
                        </div>

                        <div class="absolute bottom-6 left-6 translate-y-2 opacity-90 group-hover:translate-y-0 group-hover:opacity-100 transition-all duration-500 pointer-events-none">
                            <p class="text-white text-xl font-semibold tracking-tight">The Muscle Factory</p>
                            <p class="text-lime-400 text-sm font-medium">Karachi, Pakistan</p>
                        </div>
                    </div>
                </div>
                <div class="w-full md:w-1/2 reveal delay-100">
                    <h2 class="text-3xl font-semibold text-white tracking-tight mb-6">Built on Experience.<br>Focused on Longevity.</h2>
                    <p class="text-neutral-400 leading-relaxed mb-8">
                        The Muscle Factory was founded to bring elite level training to Karachi. We don't just provide equipment; we provide a roadmap to a better, healthier you.
                    </p>
                    <ul class="space-y-4">
                        <li class="flex items-center gap-3 group">
                            <div class="w-8 h-8 rounded bg-neutral-900 border border-white/5 flex items-center justify-center text-lime-400 group-hover:bg-lime-500 group-hover:text-black transition-colors duration-300">
                                <iconify-icon icon="lucide:award" width="16" stroke-width="1.5"></iconify-icon>
                            </div>
                            <span class="text-neutral-200 text-sm">Certified Personal Trainers</span>
                        </li>
                        <li class="flex items-center gap-3 group">
                            <div class="w-8 h-8 rounded bg-neutral-900 border border-white/5 flex items-center justify-center text-lime-400 group-hover:bg-lime-500 group-hover:text-black transition-colors duration-300">
                                <iconify-icon icon="lucide:clock" width="16" stroke-width="1.5"></iconify-icon>
                            </div>
                            <span class="text-neutral-200 text-sm">Open 24/6 for Flexibility</span>
                        </li>
                        <li class="flex items-center gap-3 group">
                            <div class="w-8 h-8 rounded bg-neutral-900 border border-white/5 flex items-center justify-center text-lime-400 group-hover:bg-lime-500 group-hover:text-black transition-colors duration-300">
                                <iconify-icon icon="lucide:trending-up" width="16" stroke-width="1.5"></iconify-icon>
                            </div>
                            <span class="text-neutral-200 text-sm">Focus on Sustainable Results</span>
                        </li>
                    </ul>
                </div>
            </div>
        </div>
    </section>

    <!-- 6. Strong CTA -->
    <section class="py-24 bg-lime-500 text-neutral-950 relative overflow-hidden reveal">
        <div class="absolute top-0 right-0 p-32 bg-lime-400 rounded-full blur-3xl opacity-30 translate-x-1/2 -translate-y-1/2"></div>
        
        <div class="max-w-4xl mx-auto px-6 text-center relative z-10">
            <h2 class="text-4xl md:text-6xl font-bold tracking-tighter mb-6 leading-tight">
                Your First Session Is Free.<br>Your Results Aren’t.
            </h2>
            <p class="text-neutral-800 text-lg font-medium mb-10 max-w-2xl mx-auto">
                We only accept a limited number of new clients each month to maintain quality. Claim your spot before the roster fills up.
            </p>
            <a href="https://wa.me/923212812232" target="_blank" class="inline-flex items-center gap-2 bg-black text-white px-8 py-4 rounded text-sm font-semibold hover:bg-neutral-800 transition-all hover:scale-105 shadow-xl">
                Contact via WhatsApp
                <iconify-icon icon="lucide:arrow-right" width="16" stroke-width="1.5"></iconify-icon>
            </a>
            <p class="mt-4 text-xs font-semibold uppercase tracking-widest text-neutral-700 flex items-center justify-center gap-2">
                <span class="w-2 h-2 bg-red-500 rounded-full animate-pulse"></span>
                Limited spots available this month
            </p>
        </div>
    </section>

    <!-- 7. Contact / Booking -->
    <section id="booking" class="py-24 bg-neutral-950">
        <div class="max-w-xl mx-auto px-6 reveal">
            <div class="text-center mb-12">
                <h2 class="text-3xl font-semibold text-white tracking-tight mb-4">Apply for Membership</h2>
                <p class="text-neutral-400 text-sm">Fill out the form below or visit us in Qayyumabad.</p>
            </div>

            <form class="space-y-6">
                <div>
                    <label class="block text-xs font-medium text-neutral-500 uppercase tracking-wider mb-2">Full Name</label>
                    <input type="text" class="w-full bg-neutral-900 border border-neutral-800 text-white px-4 py-3 rounded focus:outline-none focus:border-lime-500 focus:ring-1 focus:ring-lime-500 transition-colors placeholder-neutral-600 focus:bg-neutral-900/80" placeholder="Ali Khan">
                </div>
                
                <div class="grid grid-cols-1 md:grid-cols-2 gap-6">
                    <div>
                        <label class="block text-xs font-medium text-neutral-500 uppercase tracking-wider mb-2">Email Address</label>
                        <input type="email" class="w-full bg-neutral-900 border border-neutral-800 text-white px-4 py-3 rounded focus:outline-none focus:border-lime-500 focus:ring-1 focus:ring-lime-500 transition-colors placeholder-neutral-600 focus:bg-neutral-900/80" placeholder="ali@example.com">
                    </div>
                    <div>
                        <label class="block text-xs font-medium text-neutral-500 uppercase tracking-wider mb-2">Phone Number</label>
                        <input type="tel" class="w-full bg-neutral-900 border border-neutral-800 text-white px-4 py-3 rounded focus:outline-none focus:border-lime-500 focus:ring-1 focus:ring-lime-500 transition-colors placeholder-neutral-600 focus:bg-neutral-900/80" placeholder="0321 2812232">
                    </div>
                </div>

                <div class="relative">
                    <label class="block text-xs font-medium text-neutral-500 uppercase tracking-wider mb-2">Primary Goal</label>
                    <select class="w-full bg-neutral-900 border border-neutral-800 text-white px-4 py-3 rounded focus:outline-none focus:border-lime-500 focus:ring-1 focus:ring-lime-500 transition-colors appearance-none cursor-pointer focus:bg-neutral-900/80">
                        <option>Lose Weight &amp; Tone Up</option>
                        <option>Build Muscle &amp; Strength</option>
                        <option>Improve Athletic Performance</option>
                        <option>General Health &amp; Longevity</option>
                    </select>
                    <div class="absolute right-4 bottom-3.5 text-neutral-500 pointer-events-none">
                        <iconify-icon icon="lucide:chevron-down" width="16" stroke-width="1.5"></iconify-icon>
                    </div>
                </div>

                <button type="submit" class="w-full bg-lime-400 hover:bg-lime-500 text-black font-semibold py-4 rounded transition-all transform hover:-translate-y-1 flex items-center justify-center gap-2 group shadow-lg hover:shadow-lime-500/20">
                    Apply Now
                    <iconify-icon icon="lucide:arrow-up-right" width="18" stroke-width="1.5" class="group-hover:translate-x-0.5 group-hover:-translate-y-0.5 transition-transform"></iconify-icon>
                </button>
            </form>
        </div>
    </section>

    <footer class="py-12 bg-black border-t border-white/5 text-center reveal">
        <div class="flex items-center justify-center gap-2 mb-6 opacity-50 hover:opacity-100 transition-opacity">
            <iconify-icon icon="lucide:dumbbell" class="text-white text-lg" stroke-width="1.5"></iconify-icon>
            <span class="text-white font-semibold tracking-tight uppercase text-sm">The Muscle<span class="text-neutral-500">Factory</span></span>
        </div>
        <p class="text-neutral-600 text-xs">
            © 2024 The Muscle Factory. Qayyumabad, Karachi. All Rights Reserved.
        </p>
    </footer>

    <!-- Animation Scripts -->
    <script>
        document.addEventListener('DOMContentLoaded', () => {
            // 1. General Reveal Animation
            const revealElements = document.querySelectorAll('.reveal');
            
            const revealObserver = new IntersectionObserver((entries) => {
                entries.forEach(entry => {
                    if (entry.isIntersecting) {
                        entry.target.classList.add('active');
                    }
                });
            }, {
                threshold: 0.1,
                rootMargin: "0px 0px -50px 0px"
            });

            revealElements.forEach(element => revealObserver.observe(element));
        });
    </script>

</body></html>tory.html…]()
