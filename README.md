# minion-html<!DOCTYPE html>
<html lang="th">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>โปรแกรมคำนวณดัชนีมวลกาย (BMI) มาตรฐานคนไทย</title>
    <!-- โหลด Tailwind CSS สำหรับตกแต่ง UI -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- โหลดฟอนต์ Prompt และ Sarabun จาก Google Fonts เพื่อความสวยงามในการอ่านภาษาไทย -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Prompt:wght@300;400;500;600;700&family=Sarabun:wght@400;500;600&display=swap" rel="stylesheet">
    <!-- โหลด Lucide Icons สำหรับไอคอนที่ทันสมัย -->
    <script src="https://unpkg.com/lucide@latest"></script>
    <style>
        body {
            font-family: 'Prompt', sans-serif;
        }
        .font-sarabun {
            font-family: 'Sarabun', sans-serif;
        }
        /* ซ่อนลูกศรขึ้นลงในช่องกรอกตัวเลข */
        input[type=number]::-webkit-inner-spin-button, 
        input[type=number]::-webkit-outer-spin-button { 
            -webkit-appearance: none; 
            margin: 0; 
        }
        input[type=number] {
            -moz-appearance: textfield;
        }
    </style>
</head>
<body class="bg-slate-50 text-slate-800 min-h-screen flex flex-col justify-between selection:bg-teal-200 selection:text-teal-900">

    <!-- ส่วนหัวของเว็บไซต์ (Header) -->
    <header class="bg-gradient-to-r from-teal-600 to-emerald-600 text-white shadow-md">
        <div class="max-w-5xl mx-auto px-4 py-6 sm:px-6 lg:px-8 flex flex-col sm:flex-row items-center justify-between gap-4">
            <div class="flex items-center gap-3">
                <div class="bg-white/20 p-3 rounded-2xl backdrop-blur-sm">
                    <i data-lucide="activity" class="w-8 h-8 text-white"></i>
                </div>
                <div>
                    <h1 class="text-2xl sm:text-3xl font-bold tracking-tight">คำนวณดัชนีมวลกาย (BMI)</h1>
                    <p class="text-teal-100 text-sm sm:text-base font-light">อ้างอิงเกณฑ์มาตรฐานสำหรับคนไทยและชาวเอเชีย (กระทรวงสาธารณสุข)</p>
                </div>
            </div>
            <div class="hidden md:flex items-center gap-2 bg-white/10 px-4 py-2 rounded-full text-sm border border-white/20">
                <i data-lucide="shield-check" class="w-4 h-4 text-emerald-200"></i>
                <span>ข้อมูลเพื่อการประเมินสุขภาพเบื้องต้น</span>
            </div>
        </div>
    </header>

    <!-- เนื้อหาหลัก (Main Content) -->
    <main class="max-w-5xl mx-auto px-4 py-8 sm:px-6 lg:px-8 w-full flex-grow">
        
        <!-- กล่องแจ้งเตือนข้อผิดพลาด (แทนการใช้ alert) -->
        <div id="errorMessageBox" class="hidden mb-6 bg-rose-50 border-l-4 border-rose-500 p-4 rounded-r-xl shadow-sm transition-all duration-300">
            <div class="flex items-center justify-between">
                <div class="flex items-center gap-3">
                    <i data-lucide="alert-circle" class="w-6 h-6 text-rose-500 flex-shrink-0"></i>
                    <p id="errorText" class="text-rose-800 font-medium text-sm sm:text-base">กรุณากรอกข้อมูลให้ครบถ้วนและถูกต้อง</p>
                </div>
                <button onclick="hideError()" class="text-rose-400 hover:text-rose-600 p-1 rounded-lg">
                    <i data-lucide="x" class="w-5 h-5"></i>
                </button>
            </div>
        </div>

        <div class="grid grid-cols-1 lg:grid-cols-12 gap-8 items-start">
            
            <!-- คอลัมน์ซ้าย: ฟอร์มกรอกข้อมูล (5 ส่วน) -->
            <div class="lg:col-span-5 bg-white rounded-3xl shadow-sm border border-slate-200/80 p-6 sm:p-8">
                <div class="flex items-center gap-2 mb-6 pb-4 border-b border-slate-100">
                    <i data-lucide="calculator" class="w-6 h-6 text-teal-600"></i>
                    <h2 class="text-xl font-semibold text-slate-800">กรอกข้อมูลร่างกายของคุณ</h2>
                </div>

                <form id="bmiForm" onsubmit="handleCalculate(event)" class="space-y-6">
                    
                    <!-- เลือกเพศ (ใช้ประกอบคำแนะนำเพิ่มเติมและน้ำหนักที่เหมาะสม) -->
                    <div>
                        <label class="block text-sm font-medium text-slate-700 mb-2">เพศ (สำหรับคำแนะนำเพิ่มเติม)</label>
                        <div class="grid grid-cols-2 gap-3">
                            <label class="cursor-pointer">
                                <input type="radio" name="gender" value="male" class="peer sr-only" checked>
                                <div class="flex items-center justify-center gap-2 p-3 rounded-2xl border-2 border-slate-200 text-slate-600 peer-checked:border-teal-600 peer-checked:bg-teal-50 peer-checked:text-teal-700 font-medium transition-all">
                                    <i data-lucide="user" class="w-5 h-5"></i>
                                    <span>ชาย</span>
                                </div>
                            </label>
                            <label class="cursor-pointer">
                                <input type="radio" name="gender" value="female" class="peer sr-only">
                                <div class="flex items-center justify-center gap-2 p-3 rounded-2xl border-2 border-slate-200 text-slate-600 peer-checked:border-teal-600 peer-checked:bg-teal-50 peer-checked:text-teal-700 font-medium transition-all">
                                    <i data-lucide="user-check" class="w-5 h-5"></i>
                                    <span>หญิง</span>
                                </div>
                            </label>
                        </div>
                    </div>

                    <!-- ช่องกรอกน้ำหนัก -->
                    <div>
                        <label for="weight" class="block text-sm font-medium text-slate-700 mb-2">
                            น้ำหนักตัว <span class="text-rose-500">*</span>
                        </label>
                        <div class="relative flex items-center">
                            <div class="absolute left-4 text-slate-400">
                                <i data-lucide="scale" class="w-5 h-5"></i>
                            </div>
                            <input type="number" id="weight" step="0.1" min="10" max="400" placeholder="เช่น 65.5" 
                                class="w-full pl-12 pr-20 py-3.5 bg-slate-50 border border-slate-300 rounded-2xl text-lg font-medium text-slate-800 focus:outline-none focus:ring-2 focus:ring-teal-500 focus:border-teal-500 focus:bg-white transition-all">
                            <span class="absolute right-4 text-slate-500 font-medium text-sm bg-slate-200/70 px-2.5 py-1 rounded-lg">กิโลกรัม</span>
                        </div>
                    </div>

                    <!-- ช่องกรอกส่วนสูง -->
                    <div>
                        <label for="height" class="block text-sm font-medium text-slate-700 mb-2">
                            ส่วนสูง <span class="text-rose-500">*</span>
                        </label>
                        <div class="relative flex items-center">
                            <div class="absolute left-4 text-slate-400">
                                <i data-lucide="ruler" class="w-5 h-5"></i>
                            </div>
                            <input type="number" id="height" step="0.1" min="50" max="260" placeholder="เช่น 170" 
                                class="w-full pl-12 pr-20 py-3.5 bg-slate-50 border border-slate-300 rounded-2xl text-lg font-medium text-slate-800 focus:outline-none focus:ring-2 focus:ring-teal-500 focus:border-teal-500 focus:bg-white transition-all">
                            <span class="absolute right-4 text-slate-500 font-medium text-sm bg-slate-200/70 px-2.5 py-1 rounded-lg">เซนติเมตร</span>
                        </div>
                    </div>

                    <!-- ปุ่มกดคำนวณ และ ปุ่มล้างข้อมูล -->
                    <div class="pt-2 flex flex-col sm:flex-row gap-3">
                        <button type="submit" 
                            class="flex-1 bg-teal-600 hover:bg-teal-700 active:scale-[0.99] text-white font-semibold py-3.5 px-6 rounded-2xl shadow-md shadow-teal-600/20 flex items-center justify-center gap-2 transition-all cursor-pointer">
                            <i data-lucide="sparkles" class="w-5 h-5"></i>
                            <span>คำนวณค่า BMI</span>
                        </button>
                        <button type="button" onclick="resetForm()" 
                            class="bg-slate-100 hover:bg-slate-200 text-slate-600 font-medium py-3.5 px-5 rounded-2xl flex items-center justify-center gap-2 transition-all cursor-pointer" title="ล้างข้อมูล">
                            <i data-lucide="rotate-ccw" class="w-5 h-5"></i>
                            <span class="sm:hidden">ล้างข้อมูล</span>
                        </button>
                    </div>
                </form>

                <!-- คำอธิบายสูตรคำนวณ -->
                <div class="mt-6 pt-5 border-t border-slate-100 text-xs text-slate-500 flex items-start gap-2 font-sarabun">
                    <i data-lucide="info" class="w-4 h-4 text-teal-600 flex-shrink-0 mt-0.5"></i>
                    <p>สูตรการคำนวณ: <strong>BMI = น้ำหนักตัว (กก.) ÷ [ส่วนสูง (ม.) × ส่วนสูง (ม.)]</strong> เหมาะสำหรับผู้ใหญ่ที่มีอายุ 20 ปีขึ้นไป</p>
                </div>
            </div>

            <!-- คอลัมน์ขวา: ผลลัพธ์และคำแนะนำ (7 ส่วน) -->
            <div class="lg:col-span-7 space-y-6">
                
                <!-- สถานะเริ่มต้น (ก่อนกดคำนวณ) -->
                <div id="emptyState" class="bg-white rounded-3xl shadow-sm border border-slate-200/80 p-8 sm:p-12 text-center flex flex-col items-center justify-center min-h-[360px]">
                    <div class="w-20 h-20 bg-teal-50 text-teal-600 rounded-full flex items-center justify-center mb-4">
                        <i data-lucide="heart-pulse" class="w-10 h-10"></i>
                    </div>
                    <h3 class="text-xl font-semibold text-slate-800 mb-2">พร้อมประเมินสุขภาพของคุณ</h3>
                    <p class="text-slate-500 max-w-md text-sm sm:text-base font-sarabun leading-relaxed">
                        กรอกน้ำหนักและส่วนสูงของคุณทางด้านซ้าย เพื่อคำนวณค่าดัชนีมวลกาย (BMI) พร้อมรับคำแนะนำการดูแลสุขภาพที่เหมาะสมตามเกณฑ์มาตรฐานของคนไทย
                    </p>
                </div>

                <!-- การ์ดแสดงผลลัพธ์ (ซ่อนไว้จนกว่าจะคำนวณ) -->
                <div id="resultSection" class="hidden space-y-6">
                    
                    <!-- การ์ดสรุปตัวเลข BMI และแถบวัดระดับ -->
                    <div class="bg-white rounded-3xl shadow-sm border border-slate-200/80 p-6 sm:p-8 relative overflow-hidden">
                        <div class="flex flex-col sm:flex-row items-center justify-between gap-6">
                            <div class="text-center sm:text-left">
                                <span class="text-sm font-medium text-slate-500 uppercase tracking-wider">ค่าดัชนีมวลกายของคุณ</span>
                                <div class="flex items-baseline justify-center sm:justify-start gap-3 mt-1">
                                    <span id="bmiValue" class="text-5xl sm:text-6xl font-bold text-slate-900">0.0</span>
                                    <span class="text-slate-500 font-medium">kg/m²</span>
                                </div>
                                <div id="bmiBadge" class="inline-flex items-center gap-2 mt-3 px-4 py-1.5 rounded-full text-sm font-semibold bg-emerald-100 text-emerald-800">
                                    <span id="bmiStatusDot" class="w-2.5 h-2.5 rounded-full bg-emerald-500"></span>
                                    <span id="bmiCategoryText">ปกติ (สุขภาพดี)</span>
                                </div>
                            </div>

                            <!-- ข้อมูลน้ำหนักที่เหมาะสมสำหรับส่วนสูงนี้ -->
                            <div class="bg-slate-50 rounded-2xl p-4 sm:p-5 border border-slate-200/70 w-full sm:w-auto text-center sm:text-right">
                                <div class="text-xs text-slate-500 mb-1">น้ำหนักมาตรฐานที่เหมาะสมของคุณ</div>
                                <div id="idealWeightRange" class="text-xl font-bold text-teal-700">00.0 - 00.0 กก.</div>
                                <div id="weightDiffText" class="text-xs text-slate-600 mt-1 font-sarabun">อยู่ในเกณฑ์ที่เหมาะสมแล้ว</div>
                            </div>
                        </div>

                        <!-- แถบกราฟิกแสดงตำแหน่ง BMI (Visual Gauge) -->
                        <div class="mt-8 pt-4">
                            <div class="relative h-4 w-full rounded-full flex overflow-hidden bg-slate-200">
                                <!-- ผอม < 18.5 -->
                                <div class="h-full bg-sky-400" style="width: 20%" title="ผอม (< 18.5)"></div>
                                <!-- ปกติ 18.5 - 22.9 -->
                                <div class="h-full bg-emerald-500" style="width: 25%" title="ปกติ (18.5 - 22.9)"></div>
                                <!-- ท้วม 23.0 - 24.9 -->
                                <div class="h-full bg-amber-400" style="width: 15%" title="ท้วม / โรคอ้วนระดับ 1 (23.0 - 24.9)"></div>
                                <!-- อ้วน 25.0 - 29.9 -->
                                <div class="h-full bg-orange-500" style="width: 20%" title="อ้วน / โรคอ้วนระดับ 2 (25.0 - 29.9)"></div>
                                <!-- อ้วนมาก >= 30.0 -->
                                <div class="h-full bg-rose-600" style="width: 20%" title="อ้วนมาก / โรคอ้วนระดับ 3 (≥ 30.0)"></div>
                            </div>
                            
                            <!-- เข็มชี้ตำแหน่ง BMI ปัจจุบัน -->
                            <div class="relative w-full h-6 mt-1">
                                <div id="bmiPointer" class="absolute -translate-x-1/2 transition-all duration-700 ease-out flex flex-col items-center" style="left: 50%;">
                                    <div class="w-0 h-0 border-l-[6px] border-l-transparent border-r-[6px] border-r-transparent border-b-[8px] border-b-slate-800"></div>
                                    <span class="text-[11px] font-bold text-slate-800 bg-slate-200 px-1.5 rounded">คุณ</span>
                                </div>
                            </div>

                            <!-- ตัวเลขกำกับใต้แถบ -->
                            <div class="flex justify-between text-[11px] text-slate-400 px-1">
                                <span>15</span>
                                <span>18.5</span>
                                <span>23.0</span>
                                <span>25.0</span>
                                <span>30.0</span>
                                <span>35+</span>
                            </div>
                        </div>
                    </div>

                    <!-- การ์ดคำแนะนำหลังคำนวณ -->
                    <div id="adviceCard" class="bg-white rounded-3xl shadow-sm border border-slate-200/80 p-6 sm:p-8">
                        <div class="flex items-center justify-between mb-4 pb-3 border-b border-slate-100">
                            <div class="flex items-center gap-2.5">
                                <div id="adviceIconBg" class="p-2 rounded-xl bg-teal-100 text-teal-700">
                                    <i data-lucide="stethoscope" class="w-5 h-5"></i>
                                </div>
                                <h3 class="text-lg font-semibold text-slate-800">คำแนะนำการดูแลสุขภาพสำหรับคุณ</h3>
                            </div>
                            <button onclick="copyResultToClipboard()" class="text-xs sm:text-sm text-teal-600 hover:text-teal-800 bg-teal-50 hover:bg-teal-100 px-3 py-1.5 rounded-xl flex items-center gap-1.5 transition-colors cursor-pointer">
                                <i data-lucide="copy" class="w-4 h-4"></i>
                                <span id="copyBtnText">คัดลอกผล</span>
                            </button>
                        </div>

                        <!-- ระดับความเสี่ยงโรค -->
                        <div class="mb-4 p-3.5 rounded-2xl bg-slate-50 border border-slate-200/60 flex items-center justify-between">
                            <span class="text-sm text-slate-600">ภาวะเสี่ยงต่อโรคแทรกซ้อน:</span>
                            <span id="riskLevelText" class="text-sm font-semibold text-slate-800">เท่าคนปกติ</span>
                        </div>

                        <!-- รายละเอียดคำแนะนำ -->
                        <p id="adviceSummary" class="text-slate-700 font-sarabun leading-relaxed mb-5 text-sm sm:text-base">
                            คำอธิบายภาพรวม...
                        </p>

                        <!-- รายการแนวทางปฏิบัติ -->
                        <div class="space-y-3">
                            <h4 class="text-sm font-semibold text-slate-800 flex items-center gap-1.5">
                                <i data-lucide="check-circle-2" class="w-4 h-4 text-teal-600"></i>
                                <span>แนวทางปฏิบัติที่แนะนำ:</span>
                            </h4>
                            <ul id="adviceList" class="space-y-2.5 text-sm text-slate-600 font-sarabun pl-1">
                                <!-- รายการคำแนะนำจะถูกแทรกที่นี่ด้วย JavaScript -->
                            </ul>
                        </div>

                        <!-- คำแนะนำเพิ่มเติมเรื่องรอบเอว (มาตรฐานคนไทย) -->
                        <div class="mt-6 pt-4 border-t border-slate-100 bg-amber-50/60 p-4 rounded-2xl text-xs sm:text-sm text-amber-900 font-sarabun flex items-start gap-3">
                            <i data-lucide="alert-triangle" class="w-5 h-5 text-amber-600 flex-shrink-0 mt-0.5"></i>
                            <div id="waistAdviceText">
                                <strong>ข้อแนะนำเพิ่มเติม:</strong> ควรวัดเส้นรอบเอวควบคู่ไปด้วย โดยคนไทยไม่ควรมีรอบเอวเกินส่วนสูงหารสอง (หรือชายไม่เกิน 90 ซม. / หญิงไม่เกิน 80 ซม.) เพื่อลดความเสี่ยงโรคอ้วนลงพุง
                            </div>
                        </div>
                    </div>

                </div>
            </div>
        </div>

        <!-- ตารางเกณฑ์มาตรฐาน BMI สำหรับคนไทยและชาวเอเชีย (กระทรวงสาธารณสุข) -->
        <section class="mt-10 bg-white rounded-3xl shadow-sm border border-slate-200/80 overflow-hidden">
            <div class="p-6 sm:p-8 border-b border-slate-100 flex flex-col sm:flex-row sm:items-center justify-between gap-2">
                <div>
                    <h2 class="text-lg sm:text-xl font-semibold text-slate-800 flex items-center gap-2">
                        <i data-lucide="table" class="w-5 h-5 text-teal-600"></i>
                        <span>ตารางเกณฑ์มาตรฐานดัชนีมวลกาย (BMI) สำหรับคนไทยและชาวเอเชีย</span>
                    </h2>
                    <p class="text-xs sm:text-sm text-slate-500 mt-1 font-sarabun">
                        อ้างอิงข้อมูลจากกรมอนามัย กระทรวงสาธารณสุข (เกณฑ์เอเชีย-แปซิฟิก ซึ่งเหมาะสมกับโครงสร้างร่างกายของคนไทยมากกว่าเกณฑ์สากล)
                    </p>
                </div>
            </div>

            <div class="overflow-x-auto">
                <table class="w-full text-left border-collapse">
                    <thead>
                        <tr class="bg-slate-50 text-slate-600 text-xs sm:text-sm border-b border-slate-200">
                            <th class="py-3.5 px-6 font-semibold">ค่าดัชนีมวลกาย (BMI)</th>
                            <th class="py-3.5 px-6 font-semibold">อยู่ในเกณฑ์</th>
                            <th class="py-3.5 px-6 font-semibold">ภาวะเสี่ยงต่อโรค</th>
                        </tr>
                    </thead>
                    <tbody id="referenceTableBody" class="divide-y divide-slate-100 text-sm font-sarabun">
                        <tr id="row-underweight" class="transition-colors hover:bg-slate-50">
                            <td class="py-3.5 px-6 font-medium text-slate-800">น้อยกว่า 18.50</td>
                            <td class="py-3.5 px-6">
                                <span class="inline-flex items-center gap-1.5 px-2.5 py-0.5 rounded-full text-xs font-medium bg-sky-100 text-sky-800">
                                    <span class="w-2 h-2 rounded-full bg-sky-500"></span>น้ำหนักน้อย / ผอม
                                </span>
                            </td>
                            <td class="py-3.5 px-6 text-slate-600">มากกว่าคนปกติ (เสี่ยงขาดสารอาหาร ภูมิคุ้มกันต่ำ)</td>
                        </tr>
                        <tr id="row-normal" class="transition-colors hover:bg-slate-50">
                            <td class="py-3.5 px-6 font-medium text-slate-800">18.50 – 22.90</td>
                            <td class="py-3.5 px-6">
                                <span class="inline-flex items-center gap-1.5 px-2.5 py-0.5 rounded-full text-xs font-medium bg-emerald-100 text-emerald-800">
                                    <span class="w-2 h-2 rounded-full bg-emerald-500"></span>ปกติ (สุขภาพดี)
                                </span>
                            </td>
                            <td class="py-3.5 px-6 text-slate-600">เท่าคนปกติ (ความเสี่ยงโรคแทรกซ้อนน้อยที่สุด)</td>
                        </tr>
                        <tr id="row-overweight" class="transition-colors hover:bg-slate-50">
                            <td class="py-3.5 px-6 font-medium text-slate-800">23.00 – 24.90</td>
                            <td class="py-3.5 px-6">
                                <span class="inline-flex items-center gap-1.5 px-2.5 py-0.5 rounded-full text-xs font-medium bg-amber-100 text-amber-800">
                                    <span class="w-2 h-2 rounded-full bg-amber-500"></span>ท้วม / โรคอ้วนระดับ 1
                                </span>
                            </td>
                            <td class="py-3.5 px-6 text-slate-600">อันตรายระดับ 1 (เริ่มมีความเสี่ยงโรคเบาหวาน ความดันโลหิตสูง)</td>
                        </tr>
                        <tr id="row-obese1" class="transition-colors hover:bg-slate-50">
                            <td class="py-3.5 px-6 font-medium text-slate-800">25.00 – 29.90</td>
                            <td class="py-3.5 px-6">
                                <span class="inline-flex items-center gap-1.5 px-2.5 py-0.5 rounded-full text-xs font-medium bg-orange-100 text-orange-800">
                                    <span class="w-2 h-2 rounded-full bg-orange-500"></span>อ้วน / โรคอ้วนระดับ 2
                                </span>
                            </td>
                            <td class="py-3.5 px-6 text-slate-600">อันตรายระดับ 2 (เสี่ยงสูงต่อโรค NCDs ไขมันพอกตับ โรคหัวใจ)</td>
                        </tr>
                        <tr id="row-obese2" class="transition-colors hover:bg-slate-50">
                            <td class="py-3.5 px-6 font-medium text-slate-800">ตั้งแต่ 30.00 ขึ้นไป</td>
                            <td class="py-3.5 px-6">
                                <span class="inline-flex items-center gap-1.5 px-2.5 py-0.5 rounded-full text-xs font-medium bg-rose-100 text-rose-800">
                                    <span class="w-2 h-2 rounded-full bg-rose-500"></span>อ้วนมาก / โรคอ้วนระดับ 3
                                </span>
                            </td>
                            <td class="py-3.5 px-6 text-slate-600">อันตรายระดับ 3 (เสี่ยงรุนแรง ควรปรึกษาแพทย์เพื่อวางแผนลดน้ำหนัก)</td>
                        </tr>
                    </tbody>
                </table>
            </div>
        </section>

    </main>

    <!-- ส่วนท้ายเว็บไซต์ (Footer) -->
    <footer class="bg-slate-100 border-t border-slate-200 mt-12 py-6">
        <div class="max-w-5xl mx-auto px-4 sm:px-6 lg:px-8 text-center text-xs sm:text-sm text-slate-500 font-sarabun space-y-1">
            <p>หมายเหตุ: ค่า BMI เป็นการประเมินเบื้องต้นไม่สามารถแยกแยะมวลกล้ามเนื้อออกจากมวลไขมันได้ (เช่น นักกีฬาอาจมีค่า BMI สูงแต่มีไขมันต่ำ)</p>
            <p>ไม่ควรใช้เกณฑ์นี้กับหญิงตั้งครรภ์ หญิงให้นมบุตร และเด็กอายุต่ำกว่า 20 ปี</p>
        </div>
    </footer>

    <!-- สคริปต์การทำงานของแอปพลิเคชัน -->
    <script>
        // เริ่มต้นการทำงานของไอคอน Lucide
        document.addEventListener('DOMContentLoaded', () => {
            lucide.createIcons();
        });

        // ฐานข้อมูลเกณฑ์ BMI สำหรับคนไทยและคำแนะนำละเอียด
        const thaiBmiStandards = [
            {
                id: 'underweight',
                max: 18.49,
                category: 'น้ำหนักน้อย / ผอม',
                risk: 'มากกว่าคนปกติ (เสี่ยงขาดสารอาหารและภูมิคุ้มกันต่ำ)',
                badgeBg: 'bg-sky-100',
                badgeText: 'text-sky-800',
                dotColor: 'bg-sky-500',
                iconBg: 'bg-sky-100 text-sky-700',
                rowHighlight: 'bg-sky-50/80',
                summary: 'น้ำหนักตัวของคุณน้อยกว่าเกณฑ์มาตรฐานของคนไทย ซึ่งอาจทำให้ร่างกายได้รับพลังงานและสารอาหารไม่เพียงพอ ส่งผลให้อ่อนเพลียง่าย ภูมิคุ้มกันต่ำ และเสี่ยงต่อภาวะกระดูกบางในระยะยาว',
                tips: [
                    'รับประทานอาหารให้ครบ 5 หมู่ และเพิ่มมื้ออาหารเป็นวันละ 4-5 มื้อย่อย เพื่อเพิ่มพลังงานอย่างค่อยเป็นค่อยไป',
                    'เน้นอาหารที่มีโปรตีนคุณภาพดี เช่น เนื้อปลา ไข่ นม ถั่วเหลือง เพื่อช่วยเสริมสร้างมวลกล้ามเนื้อ',
                    'ออกกำลังกายแบบแรงต้าน (Weight Training) เช่น ยกน้ำหนัก วิดพื้น หรือสควอท สัปดาห์ละ 2-3 ครั้ง เพื่อเพิ่มกล้ามเนื้อแทนการเพิ่มไขมัน',
                    'นอนหลับพักผ่อนให้เพียงพออย่างน้อย 7-8 ชั่วโมงต่อวัน เพื่อให้ร่างกายซ่อมแซมและสร้างกล้ามเนื้อได้อย่างเต็มที่'
                ]
            },
            {
                id: 'normal',
                max: 22.99,
                category: 'ปกติ (สุขภาพดี)',
                risk: 'เท่าคนปกติ (ความเสี่ยงต่อโรคแทรกซ้อนน้อยที่สุด)',
                badgeBg: 'bg-emerald-100',
                badgeText: 'text-emerald-800',
                dotColor: 'bg-emerald-500',
                iconBg: 'bg-emerald-100 text-emerald-700',
                rowHighlight: 'bg-emerald-50/80',
                summary: 'ยินดีด้วย! คุณมีดัชนีมวลกายอยู่ในเกณฑ์มาตรฐานที่เหมาะสมสำหรับคนไทย ซึ่งช่วยลดความเสี่ยงในการเกิดโรคไม่ติดต่อเรื้อรัง (NCDs) เช่น เบาหวาน ความดันโลหิตสูง และโรคหัวใจได้อย่างดีเยี่ยม',
                tips: [
                    'รักษาระดับน้ำหนักตัวให้อยู่ในช่วงนี้ต่อไป โดยรับประทานอาหารตามหลักโภชนาการ "2:1:1" (ผัก 2 ส่วน : ข้าวแป้งไม่ขัดสี 1 ส่วน : เนื้อสัตว์ไขมันต่ำ 1 ส่วน)',
                    'ออกกำลังกายอย่างสม่ำเสมอ อย่างน้อยสัปดาห์ละ 150 นาที (เช่น เดินเร็ว วิ่งเหยาะๆ ว่ายน้ำ หรือปั่นจักรยาน)',
                    'ดื่มน้ำสะอาดให้เพียงพอวันละ 6-8 แก้ว และลดเครื่องดื่มที่มีน้ำตาลสูง',
                    'ตรวจสุขภาพประจำปีอย่างสม่ำเสมอ เพื่อติดตามค่าความดันโลหิต ระดับน้ำตาล และไขมันในเลือด'
                ]
            },
            {
                id: 'overweight',
                max: 24.99,
                category: 'ท้วม / โรคอ้วนระดับ 1',
                risk: 'อันตรายระดับ 1 (เริ่มมีความเสี่ยงต่อโรคเบาหวานและความดันโลหิตสูง)',
                badgeBg: 'bg-amber-100',
                badgeText: 'text-amber-800',
                dotColor: 'bg-amber-500',
                iconBg: 'bg-amber-100 text-amber-700',
                rowHighlight: 'bg-amber-50/80',
                summary: 'คุณเริ่มมีน้ำหนักเกินเกณฑ์มาตรฐานของคนไทยแล้ว แม้ในเกณฑ์สากลอาจจะยังดูไม่สูงมาก แต่สำหรับสรีระของคนเอเชีย ระดับนี้เริ่มมีไขมันสะสมในช่องท้องมากขึ้น ซึ่งเพิ่มความเสี่ยงต่อโรคเบาหวานและไขมันในเลือดสูง',
                tips: [
                    'ปรับลดปริมาณอาหารประเภทแป้งขัดขาว ของทอด ของมัน และขนมหวาน รวมถึงงดเครื่องดื่มรสหวานหรือชานมไข่มุก',
                    'เพิ่มการรับประทานผักใบเขียวและผลไม้รสไม่หวานจัด (เช่น ฝรั่ง ชมพู่ แก้วมังกร) เพื่อเพิ่มใยอาหารและช่วยให้อิ่มนาน',
                    'เพิ่มกิจกรรมทางกายในชีวิตประจำวัน เช่น เดินขึ้นบันไดแทนการใช้ลิฟต์ และออกกำลังกายแบบคาร์ดิโอ 30-45 นาที สัปดาห์ละ 3-5 วัน',
                    'ตั้งเป้าหมายลดน้ำหนักอย่างปลอดภัย ประมาณ 0.5 กิโลกรัมต่อสัปดาห์ โดยไม่อดอาหารมื้อใดมื้อหนึ่ง'
                ]
            },
            {
                id: 'obese1',
                max: 29.99,
                category: 'อ้วน / โรคอ้วนระดับ 2',
                risk: 'อันตรายระดับ 2 (เสี่ยงสูงต่อโรคหัวใจ ไขมันพอกตับ และข้อเข่าเสื่อม)',
                badgeBg: 'bg-orange-100',
                badgeText: 'text-orange-800',
                dotColor: 'bg-orange-500',
                iconBg: 'bg-orange-100 text-orange-700',
                rowHighlight: 'bg-orange-50/80',
                summary: 'คุณอยู่ในภาวะอ้วนตามเกณฑ์มาตรฐานของคนไทย ส่งผลให้ร่างกายต้องแบกรับน้ำหนักส่วนเกิน และมีความเสี่ยงสูงต่อโรคเรื้อรังต่างๆ เช่น โรคความดันโลหิตสูง เบาหวานชนิดที่ 2 ไขมันพอกตับ และภาวะหยุดหายใจขณะหลับ',
                tips: [
                    'ควบคุมพลังงานที่ได้รับต่อวันอย่างจริงจัง เลือกใช้วิธีปรุงอาหารแบบ ต้ม นึ่ง ย่าง ยำ แทนการทอดและผัดน้ำมัน',
                    'เลือกรับประทานโปรตีนไขมันต่ำ เช่น อกไก่ เนื้อปลา ไข่ขาว เต้าหู้ เพื่อรักษามวลกล้ามเนื้อขณะลดน้ำหนัก',
                    'เลือกการออกกำลังกายที่มีแรงกระแทกต่ำเพื่อถนอมข้อเข่า เช่น เดินเร็ว ว่ายน้ำ ปั่นจักรยาน หรือเดินในน้ำ ครั้งละ 30-60 นาที',
                    'ตั้งเป้าหมายลดน้ำหนักลง 5-10% ของน้ำหนักตัวปัจจุบันภายใน 6 เดือน ซึ่งจะช่วยลดความเสี่ยงโรคแทรกซ้อนได้อย่างชัดเจน'
                ]
            },
            {
                id: 'obese2',
                max: Infinity,
                category: 'อ้วนมาก / โรคอ้วนระดับ 3',
                risk: 'อันตรายระดับ 3 (เสี่ยงรุนแรงต่อภาวะแทรกซ้อนทางสุขภาพ)',
                badgeBg: 'bg-rose-100',
                badgeText: 'text-rose-800',
                dotColor: 'bg-rose-600',
                iconBg: 'bg-rose-100 text-rose-700',
                rowHighlight: 'bg-rose-50/80',
                summary: 'คุณอยู่ในเกณฑ์อ้วนระดับรุนแรง ซึ่งส่งผลกระทบโดยตรงต่อระบบหัวใจและหลอดเลือด ระบบทางเดินหายใจ รวมถึงข้อต่อต่างๆ การลดน้ำหนักอย่างถูกวิธีและปลอดภัยเป็นสิ่งสำคัญเร่งด่วนสำหรับสุขภาพของคุณ',
                tips: [
                    'แนะนำให้ปรึกษาแพทย์หรือนักกำหนดอาหารเพื่อวางแผนการลดน้ำหนักและตรวจคัดกรองโรคประจำตัวแฝงอย่างละเอียด',
                    'หลีกเลี่ยงการใช้ยาลดความอ้วนหรือสูตรลดน้ำหนักแบบหักโหม เพราะอาจเกิดอันตรายต่อระบบหัวใจและเกิดโยโย่เอฟเฟกต์',
                    'เริ่มต้นขยับร่างกายเบาๆ อย่างสม่ำเสมอ เช่น การเดินช้าๆ หรือการบริหารร่างกายในท่านั่ง/นอน เพื่อป้องกันการบาดเจ็บของข้อเข่าและข้อเท้า',
                    'จดบันทึกอาหารที่รับประทานในแต่ละวัน (Food Diary) เพื่อช่วยให้ควบคุมปริมาณแคลอรีและน้ำตาลได้อย่างมีประสิทธิภาพ'
                ]
            }
        ];

        // ตัวแปรเก็บข้อมูลผลลัพธ์ล่าสุดสำหรับการคัดลอก
        let latestResultSummary = '';

        // ฟังก์ชันจัดการเมื่อกดปุ่มคำนวณ
        function handleCalculate(event) {
            event.preventDefault();
            hideError();

            try {
                const weightInput = document.getElementById('weight').value.trim();
                const heightInput = document.getElementById('height').value.trim();
                const gender = document.querySelector('input[name="gender"]:checked').value;

                const weight = parseFloat(weightInput);
                const heightCm = parseFloat(heightInput);

                // ตรวจสอบความถูกต้องของข้อมูล (Validation)
                if (isNaN(weight) || isNaN(heightCm)) {
                    showError('กรุณากรอกทั้งน้ำหนักและส่วนสูงเป็นตัวเลขให้ครบถ้วน');
                    return;
                }

                if (weight < 15 || weight > 350) {
                    showError('กรุณากรอกน้ำหนักให้อยู่ในช่วง 15 - 350 กิโลกรัม');
                    return;
                }

                if (heightCm < 80 || heightCm > 250) {
                    showError('กรุณากรอกส่วนสูงให้อยู่ในช่วง 80 - 250 เซนติเมตร');
                    return;
                }

                // คำนวณค่า BMI
                const heightM = heightCm / 100;
                const bmi = weight / (heightM * heightM);
                const bmiFormatted = bmi.toFixed(2);

                // คำนวณช่วงน้ำหนักที่เหมาะสมตามเกณฑ์คนไทย (BMI 18.5 - 22.9)
                const minIdealWeight = (18.5 * heightM * heightM).toFixed(1);
                const maxIdealWeight = (22.9 * heightM * heightM).toFixed(1);

                // ค้นหาเกณฑ์มาตรฐานที่ตรงกับค่า BMI
                const matchedStandard = thaiBmiStandards.find(item => bmi <= item.max);

                // แสดงผลลัพธ์บนหน้าจอ
                displayResults(bmi, bmiFormatted, weight, heightCm, minIdealWeight, maxIdealWeight, matchedStandard, gender);

            } catch (error) {
                console.error('Calculation Error:', error);
                showError('เกิดข้อผิดพลาดในการคำนวณ กรุณาลองใหม่อีกครั้ง');
            }
        }

        // ฟังก์ชันอัปเดต UI เพื่อแสดงผลลัพธ์และคำแนะนำ
        function displayResults(bmi, bmiFormatted, weight, heightCm, minIdeal, maxIdeal, standard, gender) {
            // ซ่อนหน้าเริ่มต้น และแสดงส่วนผลลัพธ์
            document.getElementById('emptyState').classList.add('hidden');
            const resultSection = document.getElementById('resultSection');
            resultSection.classList.remove('hidden');

            // แสดงตัวเลข BMI
            document.getElementById('bmiValue').textContent = bmiFormatted;

            // อัปเดตป้ายสถานะ (Badge)
            const badge = document.getElementById('bmiBadge');
            badge.className = `inline-flex items-center gap-2 mt-3 px-4 py-1.5 rounded-full text-sm font-semibold ${standard.badgeBg} ${standard.badgeText}`;
            
            const statusDot = document.getElementById('bmiStatusDot');
            statusDot.className = `w-2.5 h-2.5 rounded-full ${standard.dotColor}`;
            
            document.getElementById('bmiCategoryText').textContent = standard.category;

            // แสดงช่วงน้ำหนักมาตรฐานที่เหมาะสม
            document.getElementById('idealWeightRange').textContent = `${minIdeal} - ${maxIdeal} กก.`;

            // คำนวณส่วนต่างน้ำหนักจากเกณฑ์ปกติ
            const weightDiffEl = document.getElementById('weightDiffText');
            if (weight < parseFloat(minIdeal)) {
                const diff = (parseFloat(minIdeal) - weight).toFixed(1);
                weightDiffEl.innerHTML = `ควรเพิ่มน้ำหนักอีกประมาณ <strong class="text-sky-700">${diff} กก.</strong> เพื่อเข้าสู่เกณฑ์ปกติ`;
            } else if (weight > parseFloat(maxIdeal)) {
                const diff = (weight - parseFloat(maxIdeal)).toFixed(1);
                weightDiffEl.innerHTML = `ควรลดน้ำหนักลงประมาณ <strong class="text-amber-700">${diff} กก.</strong> เพื่อเข้าสู่เกณฑ์ปกติ`;
            } else {
                weightDiffEl.innerHTML = `<span class="text-emerald-700 font-medium">น้ำหนักของคุณอยู่ในเกณฑ์ที่เหมาะสมแล้ว</span>`;
            }

            // คำนวณตำแหน่งเข็มชี้บนแถบกราฟิก (ช่วงสเกล 15 ถึง 35)
            // 15-18.5 = 20%, 18.5-23 = 25%, 23-25 = 15%, 25-30 = 20%, 30-35+ = 20%
            let pointerPercent = 0;
            if (bmi < 18.5) {
                pointerPercent = Math.max(2, ((bmi - 15) / (18.5 - 15)) * 20);
            } else if (bmi < 23.0) {
                pointerPercent = 20 + ((bmi - 18.5) / (23.0 - 18.5)) * 25;
            } else if (bmi < 25.0) {
                pointerPercent = 45 + ((bmi - 23.0) / (25.0 - 23.0)) * 15;
            } else if (bmi < 30.0) {
                pointerPercent = 60 + ((bmi - 25.0) / (30.0 - 25.0)) * 20;
            } else {
                pointerPercent = Math.min(98, 80 + ((bmi - 30.0) / 5.0) * 20);
            }
            document.getElementById('bmiPointer').style.left = `${pointerPercent}%`;

            // อัปเดตการ์ดคำแนะนำ
            const adviceIconBg = document.getElementById('adviceIconBg');
            adviceIconBg.className = `p-2 rounded-xl ${standard.iconBg}`;
            
            document.getElementById('riskLevelText').textContent = standard.risk;
            document.getElementById('adviceSummary').textContent = standard.summary;

            // สร้างรายการคำแนะนำ
            const adviceListEl = document.getElementById('adviceList');
            adviceListEl.innerHTML = '';
            standard.tips.forEach(tip => {
                const li = document.createElement('li');
                li.className = 'flex items-start gap-2.5 bg-slate-50/80 p-3 rounded-xl border border-slate-100';
                li.innerHTML = `
                    <span class="w-1.5 h-1.5 rounded-full bg-teal-500 mt-2 flex-shrink-0"></span>
                    <span>${tip}</span>
                `;
                adviceListEl.appendChild(li);
            });

            // ปรับคำแนะนำรอบเอวตามเพศและส่วนสูง
            const maxWaistByHeight = (heightCm / 2).toFixed(0);
            const genderWaistLimit = gender === 'male' ? '90 ซม. (ประมาณ 35.5 นิ้ว)' : '80 ซม. (ประมาณ 31.5 นิ้ว)';
            document.getElementById('waistAdviceText').innerHTML = `
                <strong>ข้อแนะนำเพิ่มเติมเรื่องรอบเอว:</strong> ตามเกณฑ์กระทรวงสาธารณสุขสำหรับเพศ${gender === 'male' ? 'ชาย' : 'หญิง'} เส้นรอบเอวไม่ควรเกิน <strong>${genderWaistLimit}</strong> และไม่ควรเกินครึ่งหนึ่งของส่วนสูงคุณ (<strong>${maxWaistByHeight} ซม.</strong>) เพื่อป้องกันภาวะอ้วนลงพุง
            `;

            // ไฮไลต์แถวในตารางด้านล่าง
            highlightTableRow(standard.id);

            // บันทึกข้อความสรุปสำหรับปุ่มคัดลอก
            latestResultSummary = `ผลการคำนวณดัชนีมวลกาย (BMI มาตรฐานคนไทย)\n` +
                `- น้ำหนัก: ${weight} กก. | ส่วนสูง: ${heightCm} ซม.\n` +
                `- ค่า BMI: ${bmiFormatted} kg/m²\n` +
                `- อยู่ในเกณฑ์: ${standard.category}\n` +
                `- ภาวะเสี่ยงต่อโรค: ${standard.risk}\n` +
                `- น้ำหนักที่เหมาะสม: ${minIdeal} - ${maxIdeal} กก.`;

            // เลื่อนหน้าจอไปยังผลลัพธ์อย่างนุ่มนวลบนอุปกรณ์พกพา
            if (window.innerWidth < 1024) {
                resultSection.scrollIntoView({ behavior: 'smooth', block: 'start' });
            }
        }

        // ฟังก์ชันไฮไลต์แถวที่ตรงกับผลลัพธ์ในตารางอ้างอิง
        function highlightTableRow(activeId) {
            thaiBmiStandards.forEach(item => {
                const row = document.getElementById(`row-${item.id}`);
                if (row) {
                    // ลบคลาสไฮไลต์เก่าออกทั้งหมดก่อน
                    row.className = 'transition-colors hover:bg-slate-50';
                    if (item.id === activeId) {
                        row.classList.add(item.rowHighlight, 'font-semibold');
                    }
                }
            });
        }

        // ฟังก์ชันรีเซ็ตฟอร์มกลับสู่ค่าเริ่มต้น
        function resetForm() {
            document.getElementById('bmiForm').reset();
            hideError();
            document.getElementById('resultSection').classList.add('hidden');
            document.getElementById('emptyState').classList.remove('hidden');
            
            // ล้างไฮไลต์ในตาราง
            thaiBmiStandards.forEach(item => {
                const row = document.getElementById(`row-${item.id}`);
                if (row) {
                    row.className = 'transition-colors hover:bg-slate-50';
                }
            });
        }

        // ฟังก์ชันแสดงข้อความแจ้งเตือนข้อผิดพลาด
        function showError(message) {
            const errorBox = document.getElementById('errorMessageBox');
            document.getElementById('errorText').textContent = message;
            errorBox.classList.remove('hidden');
            errorBox.scrollIntoView({ behavior: 'smooth', block: 'center' });
        }

        // ฟังก์ชันซ่อนข้อความแจ้งเตือนข้อผิดพลาด
        function hideError() {
            document.getElementById('errorMessageBox').classList.add('hidden');
        }

        // ฟังก์ชันคัดลอกผลลัพธ์ไปยังคลิปบอร์ด
        function copyResultToClipboard() {
            if (!latestResultSummary) return;

            const tempTextarea = document.createElement('textarea');
            tempTextarea.value = latestResultSummary;
            document.body.appendChild(tempTextarea);
            tempTextarea.select();
            
            try {
                document.execCommand('copy');
                const btnText = document.getElementById('copyBtnText');
                const originalText = btnText.textContent;
                btnText.textContent = 'คัดลอกแล้ว!';
                setTimeout(() => {
                    btnText.textContent = originalText;
                }, 2000);
            } catch (err) {
                console.error('Failed to copy text:', err);
            } finally {
                document.body.removeChild(tempTextarea);
            }
        }
    </script>
</body>
</html>
