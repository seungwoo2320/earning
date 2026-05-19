# earning
<!DOCTYPE html>
<html lang="ko">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>떡잎방범대 BEP 시뮬레이터</title>
    <!-- Tailwind CSS (CDN) -->
    <script src="https://cdn.tailwindcss.com"></script>
    <script>
        tailwind.config = {
            theme: {
                extend: {
                    colors: {
                        brand: {
                            50: '#f0fdf4',
                            100: '#dcfce7',
                            500: '#22c55e',
                            600: '#16a34a',
                            700: '#15803d',
                            900: '#14532d',
                        }
                    }
                }
            }
        }
    </script>
    <style>
        /* Custom range slider styling */
        input[type=range] {
            -webkit-appearance: none;
            width: 100%;
            background: transparent;
        }
        input[type=range]::-webkit-slider-thumb {
            -webkit-appearance: none;
            height: 20px;
            width: 20px;
            border-radius: 50%;
            background: #16a34a;
            cursor: pointer;
            margin-top: -8px;
            box-shadow: 0 1px 3px rgba(0,0,0,0.3);
        }
        input[type=range]::-webkit-slider-runnable-track {
            width: 100%;
            height: 6px;
            cursor: pointer;
            background: #d1d5db;
            border-radius: 3px;
        }
        input[type=range]:focus {
            outline: none;
        }
    </style>
</head>
<body class="bg-gray-50 text-gray-800 font-sans antialiased p-4 md:p-8">

    <div class="max-w-6xl mx-auto">
        <!-- Header -->
        <div class="text-center mb-10">
            <h1 class="text-3xl md:text-4xl font-bold text-brand-900 mb-3 flex items-center justify-center gap-2">
                <svg xmlns="http://www.w3.org/2000/svg" class="h-8 w-8 text-brand-500" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 12l2 2 4-4m5.618-4.016A11.955 11.955 0 0112 2.944a11.955 11.955 0 01-8.618 3.04A12.02 12.02 0 003 9c0 5.591 3.824 10.29 9 11.622 5.176-1.332 9-6.03 9-11.622 0-1.042-.133-2.052-.382-3.016z" />
                </svg>
                떡잎방범대 BEP 시뮬레이터
            </h1>
            <p class="text-gray-600">사업의 목표 매출과 필요 고객 수를 실시간으로 계산해 보세요.</p>
        </div>

        <div class="grid grid-cols-1 lg:grid-cols-12 gap-8">
            
            <!-- Left Column: Inputs -->
            <div class="lg:col-span-5 space-y-6">
                <!-- Section 1: Fixed Cost -->
                <div class="bg-white p-6 rounded-2xl shadow-sm border border-gray-100">
                    <h2 class="text-xl font-bold text-gray-800 mb-4 flex items-center gap-2">
                        <span class="bg-brand-100 text-brand-700 p-1.5 rounded-lg">🏢</span> 월 고정비
                    </h2>
                    <div>
                        <label class="block text-sm font-medium text-gray-600 mb-1">예상 월 고정비 (원)</label>
                        <input type="number" id="fixedCost" value="3500000" class="w-full px-4 py-3 rounded-lg bg-gray-50 border border-gray-200 focus:border-brand-500 focus:ring-2 focus:ring-brand-200 outline-none transition-all font-semibold text-lg" oninput="calculateBEP()">
                        <p class="text-xs text-gray-400 mt-2">* 임대료, 인건비, 마케팅비, 서버 유지비 등 매월 숨만 쉬어도 나가는 비용</p>
                    </div>
                </div>

                <!-- Section 2: Services -->
                <div class="bg-white p-6 rounded-2xl shadow-sm border border-gray-100 space-y-6">
                    <h2 class="text-xl font-bold text-gray-800 flex items-center gap-2">
                        <span class="bg-blue-100 text-blue-700 p-1.5 rounded-lg">💼</span> 서비스별 단가 및 비용
                    </h2>
                    
                    <!-- Service A -->
                    <div class="p-4 bg-gray-50 rounded-xl border border-gray-200">
                        <h3 class="font-bold text-gray-700 mb-3 text-lg">방문 컨설팅 (Service 1)</h3>
                        <div class="grid grid-cols-2 gap-4">
                            <div>
                                <label class="block text-xs font-medium text-gray-500 mb-1">고객 결제 단가 (원)</label>
                                <input type="number" id="priceA" value="99000" class="w-full px-3 py-2 rounded-md border border-gray-300 focus:border-brand-500 outline-none" oninput="calculateBEP()">
                            </div>
                            <div>
                                <label class="block text-xs font-medium text-gray-500 mb-1">1회당 변동비 (원)</label>
                                <input type="number" id="vcA" value="39000" class="w-full px-3 py-2 rounded-md border border-gray-300 focus:border-brand-500 outline-none" oninput="calculateBEP()">
                            </div>
                        </div>
                    </div>

                    <!-- Service B -->
                    <div class="p-4 bg-gray-50 rounded-xl border border-gray-200">
                        <h3 class="font-bold text-gray-700 mb-3 text-lg">전문팀 시공 (Service 2)</h3>
                        <div class="grid grid-cols-2 gap-4">
                            <div>
                                <label class="block text-xs font-medium text-gray-500 mb-1">고객 결제 단가 (원)</label>
                                <input type="number" id="priceB" value="249000" class="w-full px-3 py-2 rounded-md border border-gray-300 focus:border-brand-500 outline-none" oninput="calculateBEP()">
                            </div>
                            <div>
                                <label class="block text-xs font-medium text-gray-500 mb-1">1회당 변동비 (원)</label>
                                <input type="number" id="vcB" value="129000" class="w-full px-3 py-2 rounded-md border border-gray-300 focus:border-brand-500 outline-none" oninput="calculateBEP()">
                            </div>
                        </div>
                    </div>
                </div>

                <!-- Section 3: Sales Mix -->
                <div class="bg-white p-6 rounded-2xl shadow-sm border border-gray-100">
                    <h2 class="text-xl font-bold text-gray-800 mb-4 flex items-center gap-2">
                        <span class="bg-purple-100 text-purple-700 p-1.5 rounded-lg">📊</span> 예상 판매 비율
                    </h2>
                    <div class="mb-4">
                        <div class="flex justify-between text-sm font-semibold mb-2">
                            <span class="text-blue-600">방문 컨설팅: <span id="ratioALabel">70</span>%</span>
                            <span class="text-purple-600">전문팀 시공: <span id="ratioBLabel">30</span>%</span>
                        </div>
                        <input type="range" id="ratioA" min="0" max="100" value="70" class="w-full" oninput="updateRatioLabels(); calculateBEP();">
                        <div class="flex justify-between text-xs text-gray-400 mt-1">
                            <span>0%</span>
                            <span>유료 고객 10명 중 몇 명이 컨설팅을 선택할까요?</span>
                            <span>100%</span>
                        </div>
                    </div>
                </div>
            </div>

            <!-- Right Column: Results Dashboard -->
            <div class="lg:col-span-7">
                <div class="bg-brand-900 rounded-3xl shadow-xl overflow-hidden sticky top-8 text-white">
                    <div class="p-8 pb-6 border-b border-brand-700">
                        <h2 class="text-2xl font-bold text-brand-50 mb-6">분석 결과 리포트</h2>
                        
                        <div class="bg-white/10 rounded-2xl p-6 backdrop-blur-sm">
                            <p class="text-brand-100 font-medium mb-1">적자를 면하기 위한 월 최소 고객 수</p>
                            <div class="flex items-baseline gap-2">
                                <span class="text-5xl font-extrabold text-white" id="totalCustomers">0</span>
                                <span class="text-xl text-brand-200">명 / 월</span>
                            </div>
                            <p class="text-sm text-brand-200 mt-3 pt-3 border-t border-brand-700/50">
                                무료 AI 진단 후 유료 결제로 전환되는 <strong class="text-white">최종 고객 수</strong> 기준입니다.
                            </p>
                        </div>
                    </div>

                    <div class="p-8 pt-6 grid grid-cols-1 md:grid-cols-2 gap-4">
                        <!-- Breakdown -->
                        <div class="bg-white/5 rounded-xl p-5 border border-white/10">
                            <h3 class="text-sm font-medium text-brand-200 mb-3">서비스별 필요 목표치</h3>
                            <div class="flex justify-between items-center mb-2">
                                <span class="text-gray-300">방문 컨설팅</span>
                                <span class="font-bold text-lg"><span id="targetA">0</span>명</span>
                            </div>
                            <div class="flex justify-between items-center">
                                <span class="text-gray-300">전문팀 시공</span>
                                <span class="font-bold text-lg"><span id="targetB">0</span>명</span>
                            </div>
                        </div>

                        <!-- Margin Info -->
                        <div class="bg-white/5 rounded-xl p-5 border border-white/10">
                            <h3 class="text-sm font-medium text-brand-200 mb-3">1인당 평균 공헌이익(마진)</h3>
                            <div class="text-3xl font-bold text-brand-400 mb-1">
                                <span id="avgMargin">0</span><span class="text-lg font-normal text-brand-200 ml-1">원</span>
                            </div>
                            <p class="text-xs text-brand-200/70">판매 비율을 가중 평균한 고객 1명당 순수익입니다.</p>
                        </div>

                        <!-- Target Revenue -->
                        <div class="md:col-span-2 bg-gradient-to-r from-brand-600 to-brand-500 rounded-xl p-6 shadow-inner mt-2">
                            <h3 class="text-sm font-medium text-white/80 mb-1">손익분기점 달성 시 월 예상 매출액</h3>
                            <div class="flex items-baseline gap-2">
                                <span class="text-3xl md:text-4xl font-bold text-white" id="targetRevenue">0</span>
                                <span class="text-lg text-white/90">원</span>
                            </div>
                            <p class="text-xs text-brand-100 mt-2">이 매출을 달성하면 고정비 100% 회수 완료! (이후부터는 흑자 전환)</p>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </div>

    <script>
        // Number formatter
        const formatter = new Intl.NumberFormat('ko-KR');

        function updateRatioLabels() {
            const ratioA = document.getElementById('ratioA').value;
            const ratioB = 100 - ratioA;
            document.getElementById('ratioALabel').innerText = ratioA;
            document.getElementById('ratioBLabel').innerText = ratioB;
        }

        function calculateBEP() {
            // Get input values
            const fixedCost = Number(document.getElementById('fixedCost').value) || 0;
            
            const priceA = Number(document.getElementById('priceA').value) || 0;
            const vcA = Number(document.getElementById('vcA').value) || 0;
            
            const priceB = Number(document.getElementById('priceB').value) || 0;
            const vcB = Number(document.getElementById('vcB').value) || 0;
            
            const ratioA = Number(document.getElementById('ratioA').value) / 100;
            const ratioB = 1 - ratioA;

            // Calculate Margins (Contribution Margin)
            const marginA = priceA - vcA;
            const marginB = priceB - vcB;

            // Calculate Weighted Average Margin
            const weightedMargin = (marginA * ratioA) + (marginB * ratioB);

            // Avoid division by zero or negative margins
            if (weightedMargin <= 0) {
                document.getElementById('totalCustomers').innerText = "측정불가";
                document.getElementById('targetA').innerText = "-";
                document.getElementById('targetB').innerText = "-";
                document.getElementById('avgMargin').innerText = "0";
                document.getElementById('targetRevenue').innerText = "0";
                return;
            }

            // Calculate Required Customers (Total)
            // Math.ceil is used because we can't have a fraction of a customer in reality
            const totalCustomers = Math.ceil(fixedCost / weightedMargin);

            // Calculate breakdown
            const targetA = Math.round(totalCustomers * ratioA);
            const targetB = Math.round(totalCustomers * ratioB);

            // Calculate Target Revenue
            const targetRevenue = (targetA * priceA) + (targetB * priceB);

            // Update UI
            document.getElementById('totalCustomers').innerText = formatter.format(totalCustomers);
            document.getElementById('targetA').innerText = formatter.format(targetA);
            document.getElementById('targetB').innerText = formatter.format(targetB);
            document.getElementById('avgMargin').innerText = formatter.format(Math.round(weightedMargin));
            document.getElementById('targetRevenue').innerText = formatter.format(targetRevenue);
        }

        // Initialize on load
        window.onload = () => {
            updateRatioLabels();
            calculateBEP();
        };
    </script>
</body>
</html>
