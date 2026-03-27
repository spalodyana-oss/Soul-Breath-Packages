<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>LODYana Spa | Soul Breath Memberships</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Questrial&family=Marcellus&display=swap" rel="stylesheet">
    <style>
        body {
            font-family: 'Questrial', sans-serif;
            background-color: #FDFBF8;
            color: #4A4A4A;
        }
        h1, h2, h3 {
            font-family: 'Marcellus', serif;
        }
        .tab-active {
            background-color: #D4C2AD !important;
            color: #FFFFFF !important;
            border-color: #D4C2AD !important;
        }
        .chart-container {
            position: relative;
            width: 100%;
            max-width: 700px;
            margin-left: auto;
            margin-right: auto;
            height: 250px;
        }
    </style>
</head>
<body class="antialiased">

    <main class="container mx-auto px-4 py-8 md:py-16">
        
        <header class="text-center mb-12 md:mb-16">
            <h1 class="text-4xl md:text-6xl text-[#D4C2AD] font-extrabold tracking-tight">Soul Breath Packages</h1>
            <h2 class="text-2xl md:text-3xl font-bold text-[#333] tracking-tight mt-4 uppercase">Healing Breathing & Yoga Nidra</h2>
            <p class="max-w-3xl mx-auto mt-6 text-lg text-gray-600">
                <span class="font-extrabold text-[#8C7B6C] text-2xl">“Master the Art of Inner Calm”</span><br>
                At LODYana Spa, we blend ancient meditation with modern science. Our Soul Breath journeys are designed to help you release stress, balance your nervous system, and radiate beauty from the inside out.
            </p>
        </header>

        <section id="packages" class="w-full max-w-5xl mx-auto">
            <div class="flex flex-wrap justify-center mb-8 border-b-2 border-gray-200">
                <button data-package="0" class="package-tab text-sm md:text-xl py-3 px-4 md:px-6 -mb-0.5 border-b-4 border-transparent hover:border-[#D4C2AD] focus:outline-none">3-Month Awakening</button>
                <button data-package="1" class="package-tab text-sm md:text-xl py-3 px-4 md:px-6 -mb-0.5 border-b-4 border-transparent hover:border-[#D4C2AD] focus:outline-none">6-Month Vitality</button>
                <button data-package="2" class="package-tab text-sm md:text-xl py-3 px-4 md:px-6 -mb-0.5 border-b-4 border-transparent hover:border-[#D4C2AD] focus:outline-none">12-Month Mastery</button>
            </div>

            <div id="package-details" class="bg-white rounded-lg shadow-lg p-8 md:p-12 transition-all duration-500 min-h-[350px] border border-[#EAE3DB]">
                <div class="flex flex-col md:flex-row justify-between items-center">
                    <div>
                        <h3 id="package-title" class="text-3xl font-bold text-[#8C7B6C]"></h3>
                        <p class="text-gray-500 mt-1">Guided Healing Breathing & Yoga Nidra Sessions</p>
                    </div>
                    <div id="package-price" class="text-4xl md:text-5xl font-bold text-[#333] mt-4 md:mt-0"></div>
                </div>
                
                <div class="border-t border-gray-200 my-6"></div>
                
                <div class="grid md:grid-cols-3 gap-8">
                    <!-- Left Column: Bonuses -->
                    <div class="md:col-span-1">
                        <h4 class="text-xl font-semibold mb-3 text-[#A6907A]">Exclusive Bonuses:</h4>
                        <ul id="package-features" class="list-none space-y-2 text-gray-700 text-lg">
                        </ul>
                    </div>
                    
                    <!-- Middle Column: Member Privileges -->
                    <div class="md:col-span-1 bg-[#F9F6F2] p-6 rounded-lg border border-[#D4C2AD]">
                        <h4 class="text-lg font-bold text-[#333] mb-2">Member Privilege:</h4>
                        <p id="package-discount" class="text-[#8C7B6C] font-semibold text-xl italic"></p>
                        <p class="text-sm text-gray-500 mt-2">Special discount on additional customized treatment packages.</p>
                    </div>

                    <!-- Right Column: Freezing Policy (New Column) -->
                    <div class="md:col-span-1 border-l-0 md:border-l border-gray-100 md:pl-8">
                        <h4 class="text-lg font-bold text-[#333] mb-2">Freezing Option:</h4>
                        <div class="flex items-center text-[#8C7B6C]">
                            <svg class="w-5 h-5 mr-2" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 8v4l3 3m6-3a9 9 0 11-18 0 9 9 0 0118 0z"></path></svg>
                            <span id="package-freezing" class="text-xl font-bold"></span>
                        </div>
                        <p class="text-sm text-gray-500 mt-2 italic">Maximum freezing period allowed for travel or breaks.</p>
                    </div>
                </div>
            </div>
        </section>

        <section id="comparison" class="mt-16 text-center">
             <h2 class="text-2xl font-bold text-gray-800 mb-2">Investment Value Comparison</h2>
             <p class="max-w-2xl mx-auto text-sm text-gray-600 mb-8">
                 Experience deeper healing with long-term commitment. Longer plans offer the lowest average monthly rates and premium luxury bonuses.
             </p>
             <div class="chart-container">
                <canvas id="valueChart"></canvas>
            </div>
        </section>

        <section id="reward" class="mt-16">
            <div class="max-w-4xl mx-auto bg-gradient-to-r from-[#EAE3DB] to-[#FDFBF8] rounded-lg shadow-md p-8 text-center border border-[#D4C2AD]">
                 <h3 class="text-3xl font-bold text-[#8C7B6C]">Inside Out Beauty</h3>
                 <p class="text-xl mt-3 text-gray-700">
                     "Breath. Heal. Transform." <br>
                     Every package is a gateway to our full menu of <span class="font-bold text-[#333]">Ancient Arts & Modern Science</span>.
                 </p>
            </div>
        </section>

        <footer class="mt-16 text-center border-t pt-8">
            <h3 class="text-2xl font-bold text-[#333]">Reserve Your Soul Breath Experience</h3>
            <div class="flex flex-col md:flex-row justify-center items-center md:space-x-8 mt-6 text-lg">
                <p><span class="font-bold">Landline:</span> +971 2 585 7072</p>
                <p><span class="font-bold">WhatsApp:</span> +971 52 935 3900</p>
            </div>
            <p class="mt-4 text-lg"><a href="http://www.lodyanaspa.ae" class="text-[#8C7B6C] hover:underline font-bold">www.lodyanaspa.ae</a></p>
            <div class="mt-8">
                <a href="https://www.lodyanaspa.ae/contact-us/" class="inline-block bg-[#8C7B6C] text-white font-bold py-3 px-8 rounded-full shadow-lg transition-transform transform hover:scale-105" target="_blank">Book Your Membership</a>
            </div>
            <p class="text-xs text-gray-400 mt-12 uppercase tracking-widest">LODYana Spa Healing and Wellness Center | Abu Dhabi, Corniche</p>
        </footer>
    </main>

    <script>
        document.addEventListener('DOMContentLoaded', () => {
            const packageData = [
                {
                    title: '3-Month Awakening',
                    price: '3999 dhs',
                    priceVal: 3999,
                    duration: 3,
                    discount: '25% OFF on 6+ Sessions',
                    freezing: '2 Weeks Max',
                    features: [
                        'Healing Breathing & Yoga Nidra Program',
                        '<strong>BONUS:</strong> 1 Free Hand Lymphatic Therapy'
                    ]
                },
                {
                    title: '6-Month Vitality',
                    price: '5599 dhs',
                    priceVal: 5599,
                    duration: 6,
                    discount: '30% OFF on 6+ Sessions',
                    freezing: '2 Weeks Max',
                    features: [
                        'Extended Breathing & Meditation Journey',
                        '<strong>BONUS:</strong> 1 LODYana Signature Massage',
                        '<strong>BONUS:</strong> 1 Ancient Siberian Yoga Session',
                        '<strong>3+ Sessions</strong> Free Bonus'
                    ]
                },
                {
                    title: '12-Month Mastery',
                    price: '8999 dhs',
                    priceVal: 8999,
                    duration: 12,
                    discount: '25% OFF on 6+ Packages',
                    freezing: '1 Month Max',
                    features: [
                        'Ultimate Wellness Transformation',
                        '<strong>1 MONTH FREE</strong> (included)',
                        '<strong>BONUS:</strong> 2 Ancient Yoga Sessions',
                        '<strong>BONUS:</strong> 1 Hydra Facial (Featured Treatment)',
                        '<strong>BONUS:</strong> 1 Lymphatic Drainage'
                    ]
                }
            ];

            const packageTabs = document.querySelectorAll('.package-tab');
            const titleEl = document.getElementById('package-title');
            const priceEl = document.getElementById('package-price');
            const featuresEl = document.getElementById('package-features');
            const discountEl = document.getElementById('package-discount');
            const freezingEl = document.getElementById('package-freezing');
            
            let valueChart;
            const chartColors = {
                base: 'rgba(212, 194, 173, 0.4)',
                highlight: 'rgba(140, 123, 108, 0.9)'
            };

            function updateDisplay(packageIndex) {
                const selectedPackage = packageData[packageIndex];
                
                titleEl.textContent = selectedPackage.title;
                priceEl.textContent = selectedPackage.price;
                discountEl.textContent = selectedPackage.discount;
                freezingEl.textContent = selectedPackage.freezing;
                featuresEl.innerHTML = selectedPackage.features.map(feature => `<li><span class="text-[#D4C2AD] mr-2">✦</span>${feature}</li>`).join('');

                packageTabs.forEach((tab, index) => {
                    if (index === packageIndex) {
                        tab.classList.add('tab-active');
                    } else {
                        tab.classList.remove('tab-active');
                    }
                });

                if(valueChart) {
                    updateChartHighlight(packageIndex);
                }
            }
            
            function updateChartHighlight(selectedIndex) {
                const backgroundColors = packageData.map((_, index) => 
                    index === selectedIndex ? chartColors.highlight : chartColors.base
                );
                valueChart.data.datasets[0].backgroundColor = backgroundColors;
                valueChart.update();
            }

            packageTabs.forEach((tab, index) => {
                tab.addEventListener('click', () => {
                    updateDisplay(index);
                });
            });

            function createChart() {
                const ctx = document.getElementById('valueChart').getContext('2d');
                const monthlyCosts = packageData.map(p => Math.round(p.priceVal / p.duration));
                const labels = packageData.map(p => `${p.duration} Months`);
                
                valueChart = new Chart(ctx, {
                    type: 'bar',
                    data: {
                        labels: labels,
                        datasets: [{
                            label: 'Avg. Investment per Month (dhs)',
                            data: monthlyCosts,
                            backgroundColor: chartColors.base,
                            borderColor: '#8C7B6C',
                            borderWidth: 1,
                            borderRadius: 5
                        }]
                    },
                    options: {
                        indexAxis: 'y',
                        responsive: true,
                        maintainAspectRatio: false,
                        plugins: {
                            legend: { display: false },
                            tooltip: {
                                callbacks: {
                                    label: (context) => `~${context.raw} dhs / month`
                                }
                            }
                        },
                        scales: {
                            x: {
                                beginAtZero: true,
                                grid: { color: '#F3EFEA' },
                                title: { display: true, text: 'Average Monthly Cost (dhs)' }
                            },
                            y: { grid: { display: false } }
                        }
                    }
                });
            }

            createChart();
            updateDisplay(0);
        });
    </script>
</body>
</html>
