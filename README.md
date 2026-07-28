<!DOCTYPE html>
<html lang="zh-TW">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>性別倡議看板提示詞產生器</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0/css/all.min.css" rel="stylesheet">
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Noto+Sans+TC:wght@400;500;700&display=swap');
        
        body {
            font-family: 'Noto Sans TC', sans-serif;
            background: linear-gradient(135deg, #fbc2eb 0%, #a18cd1 100%);
            background-attachment: fixed;
        }

        .step-container {
            display: none;
            animation: fadeIn 0.4s ease-out forwards;
        }

        .step-container.active {
            display: block;
        }

        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(10px); }
            to { opacity: 1; transform: translateY(0); }
        }

        .selectable-card {
            transition: all 0.2s ease-in-out;
            cursor: pointer;
        }

        .selectable-card:hover {
            transform: translateY(-2px);
            box-shadow: 0 4px 6px -1px rgba(0, 0, 0, 0.1), 0 2px 4px -1px rgba(0, 0, 0, 0.06);
        }

        .selectable-card.selected {
            border-color: #8b5cf6; /* Violet 500 */
            background-color: #f5f3ff; /* Violet 50 */
            box-shadow: 0 0 0 2px #8b5cf6;
        }

        /* Loader */
        .loader {
            border: 4px solid #f3f3f3;
            border-top: 4px solid #8b5cf6;
            border-radius: 50%;
            width: 40px;
            height: 40px;
            animation: spin 1s linear infinite;
        }

        @keyframes spin {
            0% { transform: rotate(0deg); }
            100% { transform: rotate(360deg); }
        }

        .shutter-flash {
            position: fixed;
            top: 0;
            left: 0;
            width: 100vw;
            height: 100vh;
            background-color: white;
            z-index: 9999;
            pointer-events: none;
            animation: flashAnimation 0.8s ease-out forwards;
        }

        @keyframes flashAnimation {
            0% { opacity: 1; }
            100% { opacity: 0; display: none; }
        }
    </style>
</head>
<body class="min-h-screen text-gray-800 flex flex-col items-center py-10 px-4">

    <div class="max-w-2xl w-full bg-white/95 backdrop-blur-sm rounded-2xl shadow-xl overflow-hidden">
        
        <!-- Header -->
        <div class="bg-gradient-to-r from-violet-600 to-fuchsia-600 p-6 text-white text-center">
            <h1 class="text-3xl font-bold mb-2"><i class="fa-solid fa-rectangle-ad mr-2"></i>性別倡議看板產生器</h1>
            <p class="text-violet-100 text-sm">設計專屬你的平權與多元發聲看板</p>
        </div>

        <!-- Progress Bar -->
        <div class="px-6 pt-6 pb-2 border-b border-gray-100">
            <div class="flex justify-between items-center relative">
                <div class="absolute left-0 top-1/2 transform -translate-y-1/2 w-full h-1 bg-gray-200 z-0"></div>
                <div id="progress-bar" class="absolute left-0 top-1/2 transform -translate-y-1/2 h-1 bg-violet-600 z-0 transition-all duration-300" style="width: 0%;"></div>
                
                <div class="step-indicator relative z-10 flex flex-col items-center" data-step="1">
                    <div class="w-8 h-8 rounded-full bg-violet-600 text-white flex items-center justify-center font-bold text-sm shadow">1</div>
                </div>
                <div class="step-indicator relative z-10 flex flex-col items-center" data-step="2">
                    <div class="w-8 h-8 rounded-full bg-gray-200 text-gray-500 flex items-center justify-center font-bold text-sm shadow transition-colors duration-300">2</div>
                </div>
                <div class="step-indicator relative z-10 flex flex-col items-center" data-step="3">
                    <div class="w-8 h-8 rounded-full bg-gray-200 text-gray-500 flex items-center justify-center font-bold text-sm shadow transition-colors duration-300">3</div>
                </div>
                <div class="step-indicator relative z-10 flex flex-col items-center" data-step="4">
                    <div class="w-8 h-8 rounded-full bg-gray-200 text-gray-500 flex items-center justify-center font-bold text-sm shadow transition-colors duration-300">4</div>
                </div>
                <div class="step-indicator relative z-10 flex flex-col items-center" data-step="5">
                    <div class="w-8 h-8 rounded-full bg-gray-200 text-gray-500 flex items-center justify-center font-bold text-sm shadow transition-colors duration-300">5</div>
                </div>
            </div>
        </div>

        <div class="p-6 md:p-8">
            
            <!-- Step 1: Introduction -->
            <div id="step-1" class="step-container active">
                <h2 class="text-2xl font-bold text-gray-800 mb-4 text-center">歡迎使用看板提示詞產生器</h2>
                <div class="text-gray-600 space-y-4 mb-8 leading-relaxed">
                    <p>這款工具將帶領你一步步建立屬於你的「性別倡議看板」設計提示詞。無論你是支持性別平權、LGBTQ+ 權益，或是打破性別刻板印象，一個具象化的看板能傳遞強大的力量。</p>
                    <ul class="list-disc pl-5 space-y-2">
                        <li><strong>步驟一：</strong> 選擇或自訂你想要傳達的倡議標語。</li>
                        <li><strong>步驟二：</strong> 選擇看板的視覺風格（包含：青春校園風、清新手寫風、熱血漫畫風、潮流貼紙風、社團徽章風、夢幻柔光風）。</li>
                        <li><strong>步驟三：</strong> 拍照或上傳照片（這會讓 AI 將你的臉孔或專屬圖案融入看板設計）。</li>
                        <li><strong>步驟四：</strong> 確認內容與專屬的 AI 繪圖提示詞。</li>
                        <li><strong>步驟五：</strong> 送出製作，一鍵為你生成專屬看板圖片。</li>
                        <li><strong>步驟六：</strong> 完成並下載你的性別倡議看板！</li>
                    </ul>
                </div>
                <div class="flex justify-center">
                    <button onclick="goToStep(2)" class="bg-violet-600 hover:bg-violet-700 text-white font-bold py-3 px-8 rounded-full transition-colors shadow-md flex items-center">
                        開始設計 <i class="fa-solid fa-arrow-right ml-2"></i>
                    </button>
                </div>
            </div>

            <!-- Step 2: Choose Slogan -->
            <div id="step-2" class="step-container">
                <h2 class="text-2xl font-bold text-gray-800 mb-2">步驟 1：選擇倡議標語</h2>
                <p class="text-gray-500 mb-6 text-sm">請選擇一句最能代表你心聲的標語，這將會出現在看板上。</p>
                
                <div class="grid grid-cols-1 sm:grid-cols-2 gap-4 mb-6" id="slogan-grid">
                    <!-- Slogan Options injected via JS -->
                </div>

                <div class="mt-4 p-4 border rounded-xl bg-gray-50 selectable-card" id="custom-slogan-card" onclick="selectCustomSlogan()">
                    <div class="flex items-center mb-2">
                        <input type="radio" name="slogan" id="radio-custom" class="mr-3 text-violet-600 focus:ring-violet-500">
                        <label for="radio-custom" class="font-bold text-gray-700">自訂標語</label>
                    </div>
                    <input type="text" id="custom-slogan-input" placeholder="例如：My Body My Choice" class="w-full mt-2 p-2 border border-gray-300 rounded focus:ring-2 focus:ring-violet-500 focus:outline-none" onclick="event.stopPropagation(); selectCustomSlogan();">
                </div>

                <div class="flex justify-between mt-8">
                    <button onclick="goToStep(1)" class="text-gray-500 hover:text-gray-700 font-medium py-2 px-4 rounded transition-colors">返回</button>
                    <button onclick="validateAndGoToStep(3, 'slogan')" class="bg-violet-600 hover:bg-violet-700 text-white font-bold py-2 px-6 rounded-full transition-colors shadow-md">下一步</button>
                </div>
            </div>

            <!-- Step 3: Choose Style -->
            <div id="step-3" class="step-container">
                <h2 class="text-2xl font-bold text-gray-800 mb-2">步驟 2：選擇視覺風格</h2>
                <p class="text-gray-500 mb-6 text-sm">選擇你希望看板呈現的美術風格。</p>
                
                <div class="grid grid-cols-1 sm:grid-cols-2 gap-4 mb-6" id="style-grid">
                    <!-- Style Options injected via JS -->
                </div>

                <div class="flex justify-between mt-8">
                    <button onclick="goToStep(2)" class="text-gray-500 hover:text-gray-700 font-medium py-2 px-4 rounded transition-colors">返回</button>
                    <button onclick="validateAndGoToStep(4, 'style')" class="bg-violet-600 hover:bg-violet-700 text-white font-bold py-2 px-6 rounded-full transition-colors shadow-md">下一步</button>
                </div>
            </div>

            <!-- Step 4: Photo Upload / Capture -->
            <div id="step-4" class="step-container">
                <h2 class="text-2xl font-bold text-gray-800 mb-2">步驟 3：拍照或上傳相片 (選填)</h2>
                <p class="text-gray-500 mb-6 text-sm">想要一個有自己頭像或專屬圖案的看板嗎？請開啟相機拍張照，或是從相簿上傳圖片，AI 會參考你的照片並融合進設計中！</p>
                
                <div class="bg-violet-50 p-6 rounded-xl border border-violet-200 mb-6 text-center shadow-sm">
                    <!-- Hidden inputs for specific actions -->
                    <input type="file" id="camera-upload" accept="image/*" capture="user" class="hidden" onchange="handlePhotoUpload(event)">
                    <input type="file" id="gallery-upload" accept="image/*" class="hidden" onchange="handlePhotoUpload(event)">
                    
                    <div id="upload-btn-container" class="flex flex-col sm:flex-row gap-4 justify-center items-center">
                        <button onclick="openCamera()" class="bg-white border-2 border-violet-500 text-violet-700 font-bold py-3 px-6 rounded-full hover:bg-violet-100 transition-colors shadow-sm flex items-center w-full sm:w-auto justify-center">
                            <i class="fa-solid fa-camera text-xl mr-2"></i> 開啟相機自拍
                        </button>
                        <button onclick="document.getElementById('gallery-upload').click()" class="bg-violet-600 border-2 border-violet-600 text-white font-bold py-3 px-6 rounded-full hover:bg-violet-700 transition-colors shadow-sm flex items-center w-full sm:w-auto justify-center">
                            <i class="fa-solid fa-image text-xl mr-2"></i> 從相簿中選擇
                        </button>
                    </div>

                    <div id="photo-preview-container" class="hidden mt-4 flex flex-col items-center">
                        <div class="relative inline-block">
                            <img id="photo-preview" src="" alt="Preview" class="w-32 h-32 sm:w-48 sm:h-48 object-cover rounded-full border-4 border-white shadow-lg">
                            <button onclick="clearPhoto()" class="absolute -top-2 -right-2 bg-red-500 text-white w-8 h-8 rounded-full flex items-center justify-center hover:bg-red-600 shadow-md transition-transform hover:scale-110" title="移除圖片">
                                <i class="fa-solid fa-times"></i>
                            </button>
                        </div>
                        <p class="text-sm text-violet-700 mt-4 font-medium bg-violet-100 py-1.5 px-4 rounded-full"><i class="fa-solid fa-check-circle mr-1"></i> 照片已成功加入，將作為生成參考</p>
                    </div>
                </div>

                <div class="flex justify-between mt-8 items-center">
                    <button onclick="goToStep(3)" class="text-gray-500 hover:text-gray-700 font-medium py-2 px-4 rounded transition-colors">返回</button>
                    <div class="space-x-2 flex">
                        <button id="skip-photo-btn" onclick="goToStep(5)" class="text-violet-600 hover:text-violet-800 font-medium py-2 px-4 rounded transition-colors whitespace-nowrap">略過，不加照片</button>
                        <button id="confirm-photo-btn" onclick="goToStep(5)" class="hidden bg-violet-600 hover:bg-violet-700 text-white font-bold py-2 px-6 rounded-full transition-colors shadow-md whitespace-nowrap">確認照片</button>
                    </div>
                </div>
            </div>

            <!-- Step 5: Confirm & Generate -->
            <div id="step-5" class="step-container">
                <h2 class="text-2xl font-bold text-gray-800 mb-2">步驟 4：確認與生成提示詞</h2>
                <p class="text-gray-500 mb-6 text-sm">這是為你量身打造的 AI 繪圖提示詞，你可以直接複製使用，或確認無誤後，繼續進行下一步送出製作。</p>
                
                <div class="bg-gray-50 p-4 rounded-xl border border-gray-200 mb-6">
                    <h3 class="font-bold text-gray-700 mb-2 text-sm uppercase tracking-wider">你的選擇</h3>
                    <div class="flex flex-col sm:flex-row gap-4 text-sm">
                        <div class="flex-1 bg-white p-3 rounded shadow-sm border border-gray-100">
                            <span class="text-gray-500 block mb-1">標語 (Slogan)</span>
                            <span id="summary-slogan" class="font-semibold text-violet-700"></span>
                        </div>
                        <div class="flex-1 bg-white p-3 rounded shadow-sm border border-gray-100">
                            <span class="text-gray-500 block mb-1">風格 (Style)</span>
                            <span id="summary-style" class="font-semibold text-violet-700"></span>
                        </div>
                    </div>
                </div>

                <div class="mb-6">
                    <div class="flex justify-between items-end mb-2">
                        <label for="prompt-output" class="font-bold text-gray-700">AI 繪圖提示詞 (繁體中文)</label>
                        <button onclick="copyPrompt()" class="text-xs text-violet-600 hover:text-violet-800 flex items-center bg-violet-50 py-1 px-2 rounded">
                            <i class="fa-regular fa-copy mr-1"></i> 複製提示詞
                        </button>
                    </div>
                    <textarea id="prompt-output" rows="4" class="w-full p-3 border border-gray-300 rounded-lg focus:ring-2 focus:ring-violet-500 focus:outline-none text-gray-700 text-sm leading-relaxed"></textarea>
                    <p class="text-xs text-gray-400 mt-1">* 你可以自由修改這段文字，確認沒問題後即可點擊下方按鈕送出製作。</p>
                </div>

                <!-- Generation Area -->
                <div id="generation-area" class="border-t border-dashed border-gray-300 pt-8 mt-6">
                    <div class="flex flex-col items-center">
                        <h4 id="step-5-label" class="text-sm font-bold text-violet-600 mb-4 uppercase tracking-wide bg-violet-100 py-1 px-4 rounded-full shadow-sm">步驟 5：送出製作</h4>
                        <button id="generate-btn" onclick="generateBadgeImage()" class="bg-gradient-to-r from-violet-600 to-fuchsia-600 hover:from-violet-700 hover:to-fuchsia-700 text-white font-bold py-3 px-10 rounded-full transition-all shadow-lg flex items-center transform hover:scale-105 hover:shadow-xl duration-200 text-lg">
                            <i class="fa-solid fa-wand-magic-sparkles mr-2"></i> 一鍵生成專屬看板
                        </button>
                        
                        <div id="loading-state" class="hidden flex-col items-center mt-6">
                            <div class="loader mb-3"></div>
                            <p class="text-violet-600 font-medium animate-pulse">AI 正在為你繪製專屬看板中，請稍候...</p>
                        </div>

                        <div id="result-area" class="hidden mt-6 w-full flex flex-col items-center">
                            <h3 class="font-bold text-gray-800 mb-4 text-lg">✨ 你的專屬看板 ✨</h3>
                            <!-- 修改成適合 16:9 看板比例的預覽框 -->
                            <img id="generated-image" src="" alt="Generated Billboard" class="w-full aspect-video object-cover rounded-2xl shadow-2xl transition-transform hover:scale-105 duration-300">
                            
                            <!-- 新增的步驟六：下載區塊 -->
                            <div class="mt-8 w-full flex flex-col items-center border-t border-dashed border-gray-300 pt-6">
                                <h4 class="text-sm font-bold text-violet-600 mb-3 uppercase tracking-wide bg-violet-100 py-1 px-4 rounded-full">步驟 6：完成下載</h4>
                                <button onclick="downloadBadge()" class="bg-gray-900 hover:bg-black text-white font-bold py-3 px-8 rounded-full transition-all shadow-lg flex items-center transform hover:scale-105 duration-200">
                                    <i class="fa-solid fa-download mr-2"></i> 儲存我的看板
                                </button>
                                <p class="text-xs text-gray-500 mt-3 text-center max-w-sm">支援點擊按鈕下載，或直接對圖片長按/點擊右鍵儲存。</p>
                            </div>
                        </div>
                        <div id="error-area" class="hidden mt-6 text-red-500 text-sm text-center bg-red-50 p-3 rounded-lg w-full"></div>
                    </div>
                </div>

                <div class="flex justify-start mt-8 border-t border-gray-100 pt-4">
                    <button onclick="goToStep(4)" class="text-gray-500 hover:text-gray-700 font-medium py-2 px-4 rounded transition-colors">返回修改</button>
                </div>
            </div>

        </div>
    </div>

    <!-- 網頁版相機介面 Modal -->
    <div id="camera-modal" class="hidden fixed inset-0 bg-black bg-opacity-95 z-50 flex flex-col items-center justify-center">
        <div class="relative w-full max-w-md p-4 flex flex-col items-center">
            <h3 class="text-white mb-4 font-bold text-xl">拍攝相片</h3>
            <div class="relative w-full aspect-square bg-gray-900 rounded-2xl overflow-hidden border-2 border-gray-700 shadow-2xl flex items-center justify-center">
                <!-- 預覽畫面 (加上 scale-x-[-1] 達到鏡像效果，就像照鏡子一樣) -->
                <video id="webcam-video" autoplay playsinline class="w-full h-full object-cover transform scale-x-[-1]"></video>
                <div id="camera-loading" class="absolute text-white font-medium animate-pulse">啟動相機中...</div>
            </div>
            <canvas id="webcam-canvas" class="hidden"></canvas>
            
            <div class="mt-8 w-full flex justify-around items-center px-8">
                <button onclick="closeCamera()" class="text-gray-400 hover:text-white transition-colors flex flex-col items-center">
                    <i class="fa-solid fa-times text-3xl mb-1"></i>
                    <span class="text-xs mt-1">取消</span>
                </button>
                
                <button onclick="takeSnapshot()" class="bg-white text-gray-900 w-20 h-20 rounded-full flex items-center justify-center shadow-lg border-4 border-gray-300 hover:bg-gray-200 transition-transform hover:scale-105 active:scale-95 relative">
                    <div class="w-16 h-16 border-2 border-gray-900 rounded-full flex items-center justify-center">
                        <i class="fa-solid fa-camera text-2xl"></i>
                    </div>
                </button>
                
                <!-- 佔位用，保持置中對齊 -->
                <div class="w-10"></div> 
            </div>
            <p id="camera-error" class="text-red-400 text-sm mt-6 hidden text-center px-4"></p>
        </div>
    </div>

    <script>
        // Data Configuration
        const slogans = [
            { id: 's1', tw: '只要性別（齊）視，不要性別（歧）視', en: 'Gender Equality, No Discrimination', desc: '強調平等待遇，拒絕歧視' },
            { id: 's2', tw: '不為誰而活，只為自己驕傲！', en: 'Live for Yourself, Proud and Free', desc: '鼓勵自信與自我認同' },
            { id: 's3', tw: '尊重每一種樣子，世界更美好', en: 'Respect Every Form, Better World', desc: '擁抱多元與獨特性' },
            { id: 's4', tw: '性別不同，夢想相同', en: 'Different Genders, Same Dreams', desc: '強調追夢的權利平等' },
            { id: 's5', tw: '男女都珍貴，平等才是對', en: 'All Genders Precious, Equality is Right', desc: '提倡性別價值均等' },
            { id: 's6', tw: '拒絕偏見與標籤', en: 'Reject Biases and Labels', desc: '打破刻板印象的束縛' },
            { id: 's7', tw: '尊重彼此最耀眼', en: 'Respecting Each Other Shines Brightest', desc: '強調互相尊重帶來的美好' }
        ];

        const styles = [
            { id: 'st1', name: '青春校園風', en: 'Bright and refreshing youth campus anime style, energetic school club vibe, clear sky lighting, colorful and lively', desc: '明亮清爽，有校園活動感，適合班級展示', icon: 'fa-school' },
            { id: 'st2', name: '清新手寫風', en: 'Soft watercolor and hand-drawn doodle style, warm pastel colors, cute scrapbook sticker aesthetic, cozy and gentle', desc: '柔和溫暖，像手帳貼紙或青春筆記', icon: 'fa-pen-nib' },
            { id: 'st3', name: '熱血漫畫風', en: 'Passionate shonen manga style, bold dynamic ink lines, high contrast, energetic and powerful, strong advocacy', desc: '線條鮮明，表情有活力，適合強烈倡議', icon: 'fa-fire' },
            { id: 'st4', name: '潮流貼紙風', en: 'Trendy pop-art sticker style, vibrant colors, thick white borders, trendy social media aesthetic, youth culture', desc: '色彩鮮明，像社群貼圖，具有年輕感', icon: 'fa-face-smile-wink' },
            { id: 'st5', name: '社團徽章風', en: 'Formal embroidered scout patch style, geometric and symmetrical, official club emblem, highly detailed and recognizable', desc: '正式有識別感，像社團活動或任務象徵', icon: 'fa-shield-halved' },
            { id: 'st6', name: '夢幻柔光風', en: 'Dreamy soft glow aesthetic, ethereal lighting, sparkling light effects, hopeful and bright, gentle pastel gradients', desc: '溫柔明亮，有希望感，適合正向宣言', icon: 'fa-star' }
        ];

        // State variables
        let state = {
            step: 1,
            slogan: null, // object or custom string object
            style: null   // object
        };

        let userUploadedPhotoBase64 = null;
        let userUploadedMimeType = null;

        // DOM Elements
        const sloganGrid = document.getElementById('slogan-grid');
        const styleGrid = document.getElementById('style-grid');
        const customSloganInput = document.getElementById('custom-slogan-input');
        const customRadio = document.getElementById('radio-custom');
        const customCard = document.getElementById('custom-slogan-card');

        // Initialize UI
        function init() {
            // Render Slogans
            slogans.forEach(s => {
                const div = document.createElement('div');
                div.className = 'selectable-card border border-gray-200 rounded-xl p-4 flex items-start';
                div.onclick = () => selectItem('slogan', s, div);
                div.innerHTML = `
                    <input type="radio" name="slogan" class="mt-1 mr-3 text-violet-600 focus:ring-violet-500 pointer-events-none">
                    <div>
                        <h3 class="font-bold text-gray-800">${s.tw} <span class="text-sm font-normal text-gray-500 ml-1">(${s.en})</span></h3>
                        <p class="text-xs text-gray-500 mt-1">${s.desc}</p>
                    </div>
                `;
                sloganGrid.appendChild(div);
            });

            // Render Styles
            styles.forEach(st => {
                const div = document.createElement('div');
                div.className = 'selectable-card border border-gray-200 rounded-xl p-4 flex items-center flex-col text-center';
                div.onclick = () => selectItem('style', st, div);
                div.innerHTML = `
                    <div class="w-12 h-12 rounded-full bg-violet-100 text-violet-600 flex items-center justify-center text-xl mb-3">
                        <i class="fa-solid ${st.icon}"></i>
                    </div>
                    <h3 class="font-bold text-gray-800 w-full">${st.name}</h3>
                    <p class="text-xs text-gray-500 mt-2 leading-relaxed">${st.desc}</p>
                `;
                styleGrid.appendChild(div);
            });
        }

        // Navigation Logic
        function goToStep(step) {
            // Hide all steps
            document.querySelectorAll('.step-container').forEach(el => el.classList.remove('active'));
            // Show target step
            document.getElementById(`step-${step}`).classList.add('active');
            
            // Update progress bar
            const progress = ((step - 1) / 4) * 100;
            document.getElementById('progress-bar').style.width = `${progress}%`;

            // Update step indicators
            document.querySelectorAll('.step-indicator').forEach((el, index) => {
                const indicatorDiv = el.querySelector('div');
                if (index < step) {
                    indicatorDiv.classList.remove('bg-gray-200', 'text-gray-500');
                    indicatorDiv.classList.add('bg-violet-600', 'text-white');
                } else {
                    indicatorDiv.classList.remove('bg-violet-600', 'text-white');
                    indicatorDiv.classList.add('bg-gray-200', 'text-gray-500');
                }
            });

            state.step = step;

            if (step === 5) {
                generatePromptText();
            }
        }

        function validateAndGoToStep(nextStep, type) {
            if (type === 'slogan') {
                if (customRadio.checked) {
                    const val = customSloganInput.value.trim();
                    if (!val) {
                        alert('請輸入自訂標語內容！');
                        return;
                    }
                    state.slogan = { tw: val, en: val }; // Use input for both
                } else if (!state.slogan) {
                    alert('請選擇或自訂一個標語！');
                    return;
                }
            } else if (type === 'style') {
                if (!state.style) {
                    alert('請選擇一種視覺風格！');
                    return;
                }
            }
            goToStep(nextStep);
        }

        // Selection Logic
        function selectItem(type, item, element) {
            // Reset visuals in the same grid
            const grid = type === 'slogan' ? sloganGrid : styleGrid;
            grid.querySelectorAll('.selectable-card').forEach(card => {
                card.classList.remove('selected');
                const radio = card.querySelector('input[type="radio"]');
                if(radio) radio.checked = false;
            });

            if (type === 'slogan') {
                customCard.classList.remove('selected');
                customRadio.checked = false;
            }

            // Apply selected visual
            element.classList.add('selected');
            const radio = element.querySelector('input[type="radio"]');
            if(radio) radio.checked = true;

            // Update state
            state[type] = item;
        }

        function selectCustomSlogan() {
            // Reset grid selection
            sloganGrid.querySelectorAll('.selectable-card').forEach(card => {
                card.classList.remove('selected');
                const radio = card.querySelector('input[type="radio"]');
                if(radio) radio.checked = false;
            });

            customCard.classList.add('selected');
            customRadio.checked = true;
            customSloganInput.focus();
            state.slogan = null; // Will be read on validation
        }

        // Generate Prompt
        function generatePromptText() {
            // Update summary UI
            document.getElementById('summary-slogan').textContent = state.slogan.tw !== state.slogan.en ? 
                `${state.slogan.tw} (${state.slogan.en})` : state.slogan.tw;
            document.getElementById('summary-style').textContent = state.style.name;

            // Construct Traditional Chinese Prompt for AI (針對看板進行優化)
            const basePrompt = `這是一個高品質的大型戶外宣傳看板（或海報）設計。背景要求使用活潑亮麗的顏色（如明亮的漸層或充滿活力的色彩組合），整體排版吸睛且具備現代感。\n\n`;
            const sloganPrompt = `【文字設計】：看板上有清晰且美觀的文字設計，內容為：「${state.slogan.tw}」。\n\n`;
            const stylePrompt = `【藝術風格】：整體的視覺風格為「${state.style.name}」，特色是：${state.style.desc}。\n\n`;
            const finishPrompt = `【排版要求】：請確保畫面中「人物（若有）與標語的比例適當且協調」，文字與背景具備高對比度易於閱讀，擁有完美的打光與高畫質品質。`;
            
            let photoPrompt = '';
            if (userUploadedPhotoBase64) {
                // 修改提示詞：強調人物與標語的比例搭配
                photoPrompt = `\n\n【重要參考】：請務必參考隨附的圖片。請擷取圖片中的核心人物特徵，將其轉換為「${state.style.name}」的插畫風格。人物應生動自然地融入看板設計中，作為畫面的主要代言人，人物比例需與標語文字完美搭配，呈現極佳的視覺平衡。`;
            }

            const finalPrompt = `${basePrompt}${sloganPrompt}${stylePrompt}${finishPrompt}${photoPrompt}`;
            document.getElementById('prompt-output').value = finalPrompt;

            // Reset image area if navigating back and forth
            document.getElementById('result-area').classList.add('hidden');
            document.getElementById('generate-btn').classList.remove('hidden');
            document.getElementById('error-area').classList.add('hidden');
        }

        let videoStream = null;

        async function openCamera() {
            // 檢查瀏覽器是否支援網頁攝影機 API
            if (!navigator.mediaDevices || !navigator.mediaDevices.getUserMedia) {
                alert("您的瀏覽器環境不支援網頁相機功能，將自動切換為檔案選擇模式。");
                // 若不支援，降級回原本的 input 檔案選擇
                document.getElementById('camera-upload').click();
                return;
            }

            const modal = document.getElementById('camera-modal');
            const video = document.getElementById('webcam-video');
            const loading = document.getElementById('camera-loading');
            const errorMsg = document.getElementById('camera-error');
            
            modal.classList.remove('hidden');
            loading.classList.remove('hidden');
            errorMsg.classList.add('hidden');
            video.srcObject = null;

            try {
                // 請求攝影機權限，優先使用前置鏡頭 (user)
                videoStream = await navigator.mediaDevices.getUserMedia({ 
                    video: { facingMode: "user" },
                    audio: false 
                });
                video.srcObject = videoStream;
                video.onloadedmetadata = () => {
                    loading.classList.add('hidden');
                    video.play();
                };
            } catch (err) {
                console.error("相機啟動失敗:", err);
                loading.classList.add('hidden');
                errorMsg.textContent = "無法存取相機，請確認您已允許瀏覽器使用相機權限。";
                errorMsg.classList.remove('hidden');
            }
        }

        function closeCamera() {
            const modal = document.getElementById('camera-modal');
            modal.classList.add('hidden');
            // 關閉相機時，停止所有的串流以釋放資源並關閉鏡頭指示燈
            if (videoStream) {
                videoStream.getTracks().forEach(track => track.stop());
                videoStream = null;
            }
        }

        function takeSnapshot() {
            if (!videoStream) return;

            // 在畫面加上短暫的白色閃光特效模擬快門
            const videoContainer = document.getElementById('webcam-video').parentElement;
            const flash = document.createElement('div');
            flash.className = 'absolute inset-0 bg-white z-10 opacity-100 transition-opacity duration-300';
            videoContainer.appendChild(flash);
            setTimeout(() => { flash.style.opacity = '0'; }, 50);
            
            const video = document.getElementById('webcam-video');
            const canvas = document.getElementById('webcam-canvas');
            
            // 將畫布大小設為實際影像大小
            canvas.width = video.videoWidth;
            canvas.height = video.videoHeight;
            const ctx = canvas.getContext('2d');
            
            // 因為預覽畫面做了水平翻轉(鏡像)，為了讓儲存的照片跟預覽長得一樣，我們在畫布上也做翻轉
            ctx.translate(canvas.width, 0);
            ctx.scale(-1, 1);
            ctx.drawImage(video, 0, 0, canvas.width, canvas.height);
            
            // 將畫布內容轉為 Base64 圖片資料
            const dataURL = canvas.toDataURL('image/jpeg', 0.9);
            
            setTimeout(() => {
                videoContainer.removeChild(flash);
                closeCamera();
                
                // 將拍攝的照片存入系統狀態中
                userUploadedPhotoBase64 = dataURL.replace(/^data:image\/\w+;base64,/, "");
                userUploadedMimeType = 'image/jpeg';
                
                // 更新 UI 顯示照片
                document.getElementById('photo-preview').src = dataURL;
                document.getElementById('upload-btn-container').classList.add('hidden');
                document.getElementById('photo-preview-container').classList.remove('hidden');
                document.getElementById('skip-photo-btn').classList.add('hidden');
                document.getElementById('confirm-photo-btn').classList.remove('hidden');
                
                // 如果已經在最後一步，則重新生成提示詞
                if (state.step === 5) generatePromptText();
            }, 300);
        }

        // Photo Upload Handlers
        function handlePhotoUpload(event) {
            const file = event.target.files[0];
            if (!file) return;

            const reader = new FileReader();
            reader.onload = function(e) {
                const result = e.target.result;
                // 分離出 mime type 和 base64 資料
                userUploadedPhotoBase64 = result.replace(/^data:image\/\w+;base64,/, "");
                userUploadedMimeType = file.type;
                
                // 顯示預覽圖
                document.getElementById('photo-preview').src = result;
                document.getElementById('upload-btn-container').classList.add('hidden');
                document.getElementById('photo-preview-container').classList.remove('hidden');

                // 切換按鈕狀態
                document.getElementById('skip-photo-btn').classList.add('hidden');
                document.getElementById('confirm-photo-btn').classList.remove('hidden');

                // 更新提示詞以包含圖片參考的指示 (若已在最後一步)
                if (state.step === 5) generatePromptText(); 
            };
            reader.readAsDataURL(file);
        }

        function clearPhoto() {
            userUploadedPhotoBase64 = null;
            userUploadedMimeType = null;
            document.getElementById('camera-upload').value = '';
            document.getElementById('gallery-upload').value = '';
            
            // 恢復 UI 狀態
            document.getElementById('photo-preview-container').classList.add('hidden');
            document.getElementById('upload-btn-container').classList.remove('hidden');
            
            // 切換按鈕狀態
            document.getElementById('skip-photo-btn').classList.remove('hidden');
            document.getElementById('confirm-photo-btn').classList.add('hidden');

            // 更新提示詞，移除圖片參考的指示 (若已在最後一步)
            if (state.step === 5) generatePromptText();
        }

        function copyPrompt() {
            const promptText = document.getElementById('prompt-output');
            promptText.select();
            document.execCommand('copy');
            
            // Temporary feedback
            const btn = event.currentTarget;
            const originalHTML = btn.innerHTML;
            btn.innerHTML = '<i class="fa-solid fa-check mr-1"></i> 已複製';
            btn.classList.add('text-green-600');
            setTimeout(() => {
                btn.innerHTML = originalHTML;
                btn.classList.remove('text-green-600');
            }, 2000);
        }

        // Helper function for fetching with exponential backoff
        async function fetchWithRetry(url, options, maxRetries = 3) {
            let delay = 1000;
            for (let i = 0; i < maxRetries; i++) {
                try {
                    const response = await fetch(url, options);
                    // Check for throttling error (HTTP 429 Too Many Requests)
                    if (response.status === 429) {
                        if (i < maxRetries - 1) {
                            await new Promise(resolve => setTimeout(resolve, delay));
                            delay *= 2; // Exponential backoff
                            continue;
                        }
                    }
                    return response;
                } catch (error) {
                    if (i === maxRetries - 1) throw error;
                    await new Promise(resolve => setTimeout(resolve, delay));
                    delay *= 2;
                }
            }
            throw new Error("超過最大重試次數");
        }

        // API Call to Generate Image
        async function generateBadgeImage() {
            const prompt = document.getElementById('prompt-output').value;
            const btn = document.getElementById('generate-btn');
            const step5Label = document.getElementById('step-5-label');
            const loader = document.getElementById('loading-state');
            const resultArea = document.getElementById('result-area');
            const errorArea = document.getElementById('error-area');
            const imgElement = document.getElementById('generated-image');

            // UI State change
            btn.classList.add('hidden');
            if (step5Label) step5Label.classList.add('hidden');
            loader.classList.remove('hidden');
            loader.classList.add('flex');
            errorArea.classList.add('hidden');
            resultArea.classList.add('hidden');

            const parts = [{ text: prompt }];
            
            // 如果使用者有上傳照片，將照片加入 AI API 的 payload 中 (Image-to-Image editing)
            if (userUploadedPhotoBase64) {
                parts.push({
                    inlineData: {
                        mimeType: userUploadedMimeType,
                        data: userUploadedPhotoBase64
                    }
                });
            }

            const payload = {
                contents: [{
                    role: 'user',
                    parts: parts
                }],
                generationConfig: {
                    responseModalities: ['IMAGE'],
                    imageConfig: { aspectRatio: "16:9" } // 改為寬版比例以符合看板設計
                },
            };
            
            const apiKey = ""; // API key populated by environment
            const apiUrl = `https://generativelanguage.googleapis.com/v1beta/models/gemini-3.1-flash-image-preview:generateContent?key=${apiKey}`;

            try {
                // 使用帶有指數退避邏輯的 fetch 函式來避免被 API 頻率限制
                const response = await fetchWithRetry(apiUrl, {
                    method: 'POST',
                    headers: { 'Content-Type': 'application/json' },
                    body: JSON.stringify(payload)
                });

                const result = await response.json();
                
                if (response.ok && result.candidates && result.candidates.length > 0) {
                    const part = result.candidates[0].content?.parts?.find(p => p.inlineData);
                    if (part) {
                        const imageUrl = `data:${part.inlineData.mimeType};base64,${part.inlineData.data}`;
                        imgElement.src = imageUrl;
                        
                        // Show result
                        loader.classList.add('hidden');
                        loader.classList.remove('flex');
                        resultArea.classList.remove('hidden');
                    } else {
                        throw new Error('回應中未包含圖片資料。');
                    }
                } else {
                    console.error("API Error Response:", result);
                    const errorMsg = result.error?.message || '生成失敗，請稍後再試。';
                    throw new Error(`生成失敗: ${errorMsg}`);
                }

            } catch (error) {
                console.error("Generation Error:", error);
                loader.classList.add('hidden');
                loader.classList.remove('flex');
                btn.classList.remove('hidden'); // Show button again to retry
                if (step5Label) step5Label.classList.remove('hidden');
                
                errorArea.textContent = error.message;
                errorArea.classList.remove('hidden');
            }
        }

        // 新增下載徽章的函數
        function downloadBadge() {
            const imgElement = document.getElementById('generated-image');
            const imageUrl = imgElement.src;
            
            if (!imageUrl || !imageUrl.startsWith('data:')) {
                alert('找不到可下載的圖片！');
                return;
            }

            // 建立一個隱藏的超連結來觸發下載
            const link = document.createElement('a');
            link.href = imageUrl;
            // 設定下載的預設檔名，加上時間避免重複
            link.download = `equality-billboard-${new Date().getTime()}.png`;
            document.body.appendChild(link);
            link.click();
            document.body.removeChild(link);
        }

        // Initialize on load
        window.onload = init;

    </script>
</body>
</html>
