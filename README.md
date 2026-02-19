<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Ficha RPG AI: Multi-Personaje</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <style>
        body {
            background-color: #0f172a;
            color: #f1f5f9;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            user-select: none;
        }
        .glass-card {
            background: rgba(30, 41, 59, 0.7);
            backdrop-filter: blur(10px);
            border: 1px solid rgba(255, 255, 255, 0.1);
        }
        .hp-bar-fill { background: linear-gradient(90deg, #ef4444, #f87171); transition: width 0.3s ease; }
        .tab-active { border-bottom: 3px solid #6366f1; color: #6366f1; }
        .modal { background: rgba(15, 23, 42, 0.95); backdrop-filter: blur(8px); }
        .suggestion-item:hover { background-color: #334155; }
        .loading-spinner {
            border: 2px solid rgba(255, 255, 255, 0.3); border-radius: 50%;
            border-top: 2px solid #6366f1; width: 14px; height: 14px;
            animation: spin 1s linear infinite;
        }
        @keyframes spin { 0% { transform: rotate(0deg); } 100% { transform: rotate(360deg); } }
        .slot-dot { width: 10px; height: 10px; border-radius: 50%; display: inline-block; margin: 1px; border: 1px solid #6366f1; }
        .slot-used { background-color: transparent; border-color: #475569; }
        .slot-active { background-color: #6366f1; box-shadow: 0 0 6px #6366f1; }
        .tag { background: rgba(99, 102, 241, 0.2); border: 1px solid rgba(99, 102, 241, 0.5); padding: 2px 8px; border-radius: 999px; font-size: 10px; }
    </style>
</head>
<body class="p-4 pb-24">
    <div class="max-w-md mx-auto">
        <!-- NAVEGACIÓN -->
        <nav class="flex justify-around mb-6 border-b border-slate-700 text-[10px] uppercase tracking-tighter font-bold">
            <button onclick="switchTab('profile')" id="tab-profile" class="pb-3 px-1 transition-all tab-active">Perfil</button>
            <button onclick="switchTab('stats')" id="tab-stats" class="pb-3 px-1 transition-all text-slate-500">Atributos</button>
            <button onclick="switchTab('tracker')" id="tab-tracker" class="pb-3 px-1 transition-all text-slate-500">Estado</button>
            <button onclick="switchTab('book')" id="tab-book" class="pb-3 px-1 transition-all text-slate-500">Hechizos</button>
            <button onclick="switchTab('inv')" id="tab-inv" class="pb-3 px-1 transition-all text-slate-500">Equipo</button>
        </nav>

        <!-- PESTAÑA PERFIL -->
        <div id="view-profile" class="space-y-4">
            
            <!-- GESTOR DE PERSONAJES -->
            <div class="glass-card p-4 rounded-xl border-l-4 border-indigo-500 mb-4">
                <h3 class="text-[10px] uppercase text-indigo-400 font-bold mb-3 tracking-widest flex justify-between items-center">
                    <span>Mis Personajes</span>
                    <button onclick="saveCurrentCharacter()" class="bg-indigo-600 px-3 py-1 rounded text-[9px] hover:bg-indigo-500 transition-colors uppercase">Guardar Actual</button>
                </h3>
                <div id="character-library" class="flex flex-wrap gap-2 max-h-32 overflow-y-auto pr-2">
                    <!-- Personajes cargados aquí -->
                </div>
            </div>

            <div class="glass-card p-5 rounded-2xl shadow-xl space-y-4">
                <div>
                    <label class="text-[10px] uppercase text-slate-400 font-bold">Nombre del Héroe</label>
                    <input type="text" id="char-name" onchange="updateProfileState()" class="w-full bg-transparent text-2xl font-bold border-b border-slate-700 focus:outline-none focus:border-indigo-500">
                </div>
                
                <div class="grid grid-cols-2 gap-4">
                    <div>
                        <label class="text-[10px] uppercase text-slate-400 font-bold">Clase</label>
                        <select id="char-class" onchange="updateProfileState()" class="w-full bg-slate-800 text-sm p-2 rounded mt-1 border border-slate-700">
                            <option value="Bárbaro">Bárbaro</option><option value="Bardo">Bardo</option>
                            <option value="Clérigo">Clérigo</option><option value="Druida">Druida</option>
                            <option value="Guerrero">Guerrero</option><option value="Monje">Monje</option>
                            <option value="Paladín">Paladín</option><option value="Explorador">Explorador</option>
                            <option value="Pícaro">Pícaro</option><option value="Hechicero">Hechicero</option>
                            <option value="Brujo">Brujo</option><option value="Mago">Mago</option>
                        </select>
                    </div>
                    
                    <div class="relative">
                        <label class="text-[10px] uppercase text-slate-400 font-bold">Raza (Búsqueda IA)</label>
                        <div class="flex gap-1 mt-1">
                            <input type="text" id="char-race-input" oninput="handleRaceInput(this.value)" placeholder="Ej: Elfo" class="flex-1 bg-slate-800 text-sm p-2 rounded border border-slate-700 outline-none">
                            <button onclick="searchRaceAI()" id="btn-search-race" class="bg-indigo-600 px-2 rounded">
                                <span id="race-search-icon">✨</span>
                                <div id="race-search-loading" class="loading-spinner hidden"></div>
                            </button>
                        </div>
                        <div id="race-suggestions" class="hidden absolute left-0 right-0 mt-1 bg-slate-800 border border-slate-700 rounded-lg shadow-2xl z-[50] max-h-40 overflow-y-auto"></div>
                    </div>
                </div>
            </div>

            <!-- SECCIÓN DE DOTES -->
            <div class="glass-card p-4 rounded-xl border-l-4 border-emerald-500">
                <h3 class="text-xs uppercase text-emerald-500 font-bold mb-3 tracking-widest flex justify-between items-center">
                    <span>Dotes / Mejoras</span>
                    <div class="flex gap-2">
                        <input type="text" id="feat-search-input" placeholder="Buscar dote..." class="text-[10px] bg-slate-900 border border-slate-700 rounded px-2 py-1 focus:outline-none w-24">
                        <button onclick="searchFeatAI()" id="btn-search-feat" class="bg-emerald-600 px-2 rounded text-xs">
                            <span id="feat-search-icon">✨</span>
                            <div id="feat-search-loading" class="loading-spinner hidden"></div>
                        </button>
                    </div>
                </h3>
                <div id="feats-list" class="space-y-3"></div>
            </div>

            <div class="glass-card p-4 rounded-xl border-l-4 border-indigo-400">
                <h3 class="text-xs uppercase text-indigo-400 font-bold mb-3 tracking-widest flex justify-between items-center">
                    <span>Idiomas</span>
                    <button onclick="addLanguagePrompt()" class="text-lg font-bold">+</button>
                </h3>
                <div id="languages-list" class="flex flex-wrap gap-2"></div>
            </div>

            <div class="glass-card p-4 rounded-xl">
                <h3 class="text-xs uppercase text-slate-400 font-bold mb-3 tracking-widest">Historia / Notas</h3>
                <textarea id="char-bio" onchange="updateProfileState()" rows="3" class="w-full bg-transparent text-sm text-slate-300 focus:outline-none resize-none"></textarea>
            </div>
        </div>

        <!-- PESTAÑA ATRIBUTOS -->
        <div id="view-stats" class="hidden space-y-6">
            <div id="main-stats-grid" class="grid grid-cols-3 gap-3"></div>
            <div class="glass-card p-4 rounded-xl">
                <h3 class="text-[10px] uppercase text-slate-500 font-bold mb-4">Habilidades y Competencias</h3>
                <div id="skills-list" class="space-y-1 text-xs"></div>
            </div>
            <div id="prof-checkbox-list" class="grid grid-cols-2 gap-x-4 gap-y-2 text-[10px] glass-card p-4 rounded-xl"></div>
        </div>

        <!-- PESTAÑA ESTADO (TRACKER) -->
        <div id="view-tracker" class="hidden space-y-6">
            <div class="glass-card p-6 rounded-2xl shadow-xl text-center">
                <h2 id="tracker-char-name" class="text-2xl font-bold text-indigo-400">---</h2>
                <div class="flex justify-center items-center gap-2 mb-4">
                    <span class="text-slate-500 text-[10px] uppercase">Nivel</span>
                    <input type="number" id="char-level" onchange="state.level=parseInt(this.value);save();renderStats();renderTracker();" class="w-8 bg-slate-800 text-center rounded text-xs border border-slate-700">
                </div>
                
                <div class="flex justify-between items-end mb-2 px-2">
                    <span id="hp-current" class="text-4xl font-bold">0</span>
                    <div class="flex flex-col items-end">
                        <span class="text-slate-500 text-[10px] uppercase">Máximo</span>
                        <input type="number" id="hp-max-input" onchange="state.hpMax=parseInt(this.value);save();renderTracker();" class="w-12 bg-transparent text-right font-bold focus:outline-none">
                    </div>
                </div>
                <div class="bg-slate-800 h-3 rounded-full overflow-hidden mb-6">
                    <div id="hp-fill" class="hp-bar-fill h-full"></div>
                </div>

                <div class="space-y-4">
                    <div class="flex gap-2 items-center bg-slate-900/50 p-2 rounded-xl border border-slate-700">
                        <input type="number" id="hp-modifier-input" placeholder="Cantidad..." class="flex-1 bg-transparent text-center font-bold text-xl outline-none">
                        <div class="flex flex-col gap-1 w-24">
                            <button onclick="applyHPChange('add')" class="bg-emerald-600/20 hover:bg-emerald-600/40 text-emerald-400 text-[10px] font-bold py-1 px-2 rounded border border-emerald-500/30 uppercase tracking-tighter transition-colors">Sumar</button>
                            <button onclick="applyHPChange('sub')" class="bg-red-600/20 hover:bg-red-600/40 text-red-400 text-[10px] font-bold py-1 px-2 rounded border border-red-500/30 uppercase tracking-tighter transition-colors">Restar</button>
                        </div>
                    </div>
                    <button onclick="longRest()" class="w-full bg-indigo-600 hover:bg-indigo-500 py-3 rounded-xl font-bold shadow-lg transition-transform active:scale-95">Descanso Largo</button>
                </div>
            </div>

            <div class="glass-card p-4 rounded-xl">
                <h3 class="text-xs uppercase text-indigo-400 font-bold mb-4 tracking-widest">Espacios de Conjuros</h3>
                <div id="spell-slots-config" class="space-y-3"></div>
            </div>
        </div>

        <!-- PESTAÑA LIBRO DE HECHIZOS -->
        <div id="view-book" class="hidden space-y-4">
            <div class="flex gap-2">
                <input type="text" id="search-spell-input" placeholder="Nombre del conjuro..." class="flex-1 bg-slate-800 p-3 rounded-xl text-sm border border-slate-700 outline-none">
                <button onclick="searchSpellAI()" id="btn-search-spell" class="bg-indigo-600 px-4 rounded-xl">
                    <span id="spell-search-icon">✨ AI</span>
                    <div id="spell-search-loading" class="loading-spinner hidden"></div>
                </button>
            </div>
            <div id="known-spells-list" class="space-y-4"></div>
        </div>

        <!-- PESTAÑA EQUIPO -->
        <div id="view-inv" class="hidden space-y-4">
            <button onclick="openItemModal()" class="w-full bg-amber-600 py-3 rounded-xl font-bold text-sm shadow-lg">+ Añadir Objeto</button>
            <div id="inventory-list" class="space-y-3"></div>
        </div>

        <!-- MODAL ITEMS -->
        <div id="item-modal" class="hidden fixed inset-0 z-[150] modal flex items-center justify-center p-4">
            <div class="bg-slate-800 border border-amber-500 w-full max-w-md rounded-2xl p-6 shadow-2xl">
                <h2 class="text-xl font-bold text-amber-500 mb-4 text-center">Nuevo Objeto</h2>
                <div class="space-y-4">
                    <input type="text" id="item-name" placeholder="Nombre" class="w-full p-2 bg-slate-900 rounded border border-slate-700">
                    <div class="grid grid-cols-2 gap-4">
                        <select id="item-stat" class="bg-slate-900 p-2 rounded border border-slate-700 text-xs">
                            <option value="NONE">Sin bono</option>
                            <option value="STR">Fuerza</option><option value="DEX">Destreza</option><option value="CON">Constitución</option><option value="INT">Inteligencia</option><option value="WIS">Sabiduría</option><option value="CHA">Carisma</option>
                        </select>
                        <input type="number" id="item-bonus" placeholder="Bono" class="bg-slate-900 p-2 rounded border border-slate-700 text-xs text-center">
                    </div>
                    <textarea id="item-effects" placeholder="Efectos..." class="w-full p-2 bg-slate-900 rounded text-xs border border-slate-700"></textarea>
                </div>
                <div class="flex gap-2 mt-6">
                    <button onclick="closeItemModal()" class="flex-1 text-slate-400">Cerrar</button>
                    <button onclick="saveItem()" class="flex-1 bg-amber-600 rounded-lg py-2 font-bold">Añadir</button>
                </div>
            </div>
        </div>

        <div id="toast" class="fixed bottom-8 left-1/2 -translate-x-1/2 bg-indigo-600 text-white px-6 py-2 rounded-full opacity-0 transition-all pointer-events-none z-[200] text-xs font-bold shadow-2xl"></div>
    </div>

    <script>
        const apiKey = "";
        
        const skillMap = [
            { name: "Acrobacias", stat: "DEX" }, { name: "Atletismo", stat: "STR" }, { name: "Arcanos", stat: "INT" },
            { name: "Engaño", stat: "CHA" }, { name: "Historia", stat: "INT" }, { name: "Perspicacia", stat: "WIS" },
            { name: "Intimidación", stat: "CHA" }, { name: "Investigación", stat: "INT" }, { name: "Medicina", stat: "WIS" },
            { name: "Naturaleza", stat: "INT" }, { name: "Percepción", stat: "WIS" }, { name: "Interpretación", stat: "CHA" },
            { name: "Persuasión", stat: "CHA" }, { name: "Religión", stat: "INT" }, { name: "Juego de Manos", stat: "DEX" },
            { name: "Sigilo", stat: "DEX" }, { name: "Supervivencia", stat: "WIS" }, { name: "Trato con Animales", stat: "WIS" }
        ];

        // --- SISTEMA DE PERSISTENCIA ---
        let state = JSON.parse(localStorage.getItem('rpg_active_char')) || getDefaultState();
        let library = JSON.parse(localStorage.getItem('rpg_library')) || {};

        function getDefaultState() {
            return {
                id: Date.now(),
                name: "Nuevo Héroe", class: "Mago", race: "Humano", bio: "",
                level: 1, hpCurrent: 10, hpMax: 10,
                attributes: { STR: 10, DEX: 10, CON: 10, INT: 10, WIS: 10, CHA: 10 },
                spells: Array.from({length:9}, (_,i)=>({level:i+1, max:0, used:0})),
                knownSpells: [], items: [], proficiencies: [], raceTraits: [],
                languages: ["Común"], feats: []
            };
        }

        const save = () => {
            localStorage.setItem('rpg_active_char', JSON.stringify(state));
            renderCharacterLibrary(); // Actualizar miniaturas por si cambió nombre
        };

        // --- GESTOR DE PERSONAJES ---
        function saveCurrentCharacter() {
            if (!state.name || state.name === "Nuevo Héroe") {
                const n = prompt("Ponle un nombre a tu personaje antes de guardar:");
                if (!n) return;
                state.name = n;
                document.getElementById('char-name').value = n;
            }
            library[state.name] = JSON.parse(JSON.stringify(state));
            localStorage.setItem('rpg_library', JSON.stringify(library));
            renderCharacterLibrary();
            showToast(`¡Personaje "${state.name}" guardado!`);
        }

        function loadCharacter(name) {
            if (confirm(`¿Cargar a ${name}? Los cambios no guardados en tu personaje actual se perderán.`)) {
                state = JSON.parse(JSON.stringify(library[name]));
                save();
                location.reload(); // Recarga completa para limpiar estados
            }
        }

        function deleteCharacter(name, e) {
            e.stopPropagation();
            if (confirm(`¿Seguro que quieres borrar a ${name}?`)) {
                delete library[name];
                localStorage.setItem('rpg_library', JSON.stringify(library));
                renderCharacterLibrary();
            }
        }

        function renderCharacterLibrary() {
            const container = document.getElementById('character-library');
            const keys = Object.keys(library);
            if (keys.length === 0) {
                container.innerHTML = `<span class="text-[9px] text-slate-500 italic">No hay personajes guardados</span>`;
                return;
            }
            container.innerHTML = keys.map(name => `
                <div class="flex items-center gap-1 bg-slate-800/80 border border-slate-700 rounded-lg pl-3 pr-1 py-1 cursor-pointer hover:bg-slate-700 transition-all" onclick="loadCharacter('${name}')">
                    <span class="text-[10px] font-bold text-slate-300 truncate max-w-[80px]">${name}</span>
                    <button onclick="deleteCharacter('${name}', event)" class="text-slate-500 hover:text-red-400 p-1">✕</button>
                </div>
            `).join('');
        }

        // --- LÓGICA DE JUEGO ---
        const getMod = (val) => Math.floor((val - 10) / 2);
        const fmtMod = (mod) => (mod >= 0 ? `+${mod}` : mod);

        function getAttributeTotal(attrKey) {
            const base = state.attributes[attrKey] || 10;
            const itemBonus = state.items.filter(i => i.stat === attrKey).reduce((a, c) => a + (parseInt(c.bonus) || 0), 0);
            const featBonus = state.feats.filter(f => f.bonusAttr === attrKey).reduce((a, c) => a + (parseInt(c.bonusVal) || 0), 0);
            return base + itemBonus + featBonus;
        }

        async function apiCall(prompt, system) {
            const resp = await fetch(`https://generativelanguage.googleapis.com/v1beta/models/gemini-2.5-flash-preview-09-2025:generateContent?key=${apiKey}`, {
                method: 'POST',
                headers: { 'Content-Type': 'application/json' },
                body: JSON.stringify({
                    contents: [{ parts: [{ text: prompt }] }],
                    systemInstruction: { parts: [{ text: system }] },
                    generationConfig: { responseMimeType: "application/json" }
                })
            });
            const data = await resp.json();
            return JSON.parse(data.candidates[0].content.parts[0].text);
        }

        // --- DOTES ---
        async function searchFeatAI() {
            const query = document.getElementById('feat-search-input').value;
            if (!query) return;
            const btn = document.getElementById('btn-search-feat');
            const loader = document.getElementById('feat-search-loading');
            btn.disabled = true; loader.classList.remove('hidden');
            try {
                const data = await apiCall(`Dote: ${query}`, "Experto RPG. JSON: title, desc (150 carac.), bonusAttr (STR... o NONE), bonusVal. Español.");
                state.feats.push(data);
                save(); renderProfile(); renderStats();
                showToast("Dote añadido ✨");
                document.getElementById('feat-search-input').value = "";
            } catch (e) { showToast("Error al buscar dote"); }
            finally { btn.disabled = false; loader.classList.add('hidden'); }
        }

        // --- RENDERIZADO GENERAL ---
        function switchTab(tab) {
            ['profile', 'stats', 'tracker', 'book', 'inv'].forEach(t => {
                document.getElementById(`view-${t}`).classList.add('hidden');
                document.getElementById(`tab-${t}`).classList.replace('tab-active', 'text-slate-500');
            });
            document.getElementById(`view-${tab}`).classList.remove('hidden');
            document.getElementById(`tab-${tab}`).classList.replace('text-slate-500', 'tab-active');
            if(tab === 'profile') renderProfile();
            if(tab === 'stats') renderStats();
            if(tab === 'tracker') renderTracker();
            if(tab === 'book') renderBook();
            if(tab === 'inv') renderInventory();
        }

        function renderProfile() {
            document.getElementById('char-name').value = state.name;
            document.getElementById('char-race-input').value = state.race;
            document.getElementById('char-class').value = state.class;
            document.getElementById('char-bio').value = state.bio;
            
            const featsList = document.getElementById('feats-list');
            featsList.innerHTML = state.feats.map((f, i) => `
                <div class="bg-slate-900/50 p-2 rounded-lg border border-slate-700 relative text-[10px]">
                    <button onclick="state.feats.splice(${i},1);save();renderProfile();renderStats();" class="absolute top-1 right-1 text-slate-500">✕</button>
                    <div class="font-bold text-emerald-400">${f.title} ${f.bonusAttr!=='NONE'?`(+${f.bonusVal} ${f.bonusAttr})`:''}</div>
                    <p class="text-slate-400">${f.desc}</p>
                </div>
            `).join('');

            const lList = document.getElementById('languages-list');
            lList.innerHTML = state.languages.map((l, i) => `<span class="tag">${l} <button onclick="state.languages.splice(${i},1);save();renderProfile();" class="ml-1 opacity-50">×</button></span>`).join('');
            renderCharacterLibrary();
        }

        function renderStats() {
            const grid = document.getElementById('main-stats-grid');
            grid.innerHTML = Object.keys(state.attributes).map(k => {
                const total = getAttributeTotal(k);
                const bonus = total - state.attributes[k];
                return `<div class="glass-card p-3 rounded-xl text-center relative">
                    <span class="text-[9px] uppercase font-bold text-slate-500">${k}</span>
                    <div class="text-2xl font-bold ${bonus > 0 ? 'text-indigo-400' : ''}">${fmtMod(getMod(total))}</div>
                    <input type="number" value="${state.attributes[k]}" onchange="state.attributes['${k}']=parseInt(this.value);save();renderStats();" class="w-10 bg-slate-800 rounded text-[10px] text-center mt-1 outline-none">
                    ${bonus > 0 ? `<div class="absolute -top-1 -right-1 bg-indigo-600 text-[8px] px-1 rounded-full">+${bonus}</div>` : ''}
                </div>`;
            }).join('');

            const bonusP = Math.ceil(state.level / 4) + 1;
            document.getElementById('skills-list').innerHTML = skillMap.map(s => {
                const mod = getMod(getAttributeTotal(s.stat));
                const isProf = state.proficiencies.includes(s.name);
                return `<div class="flex justify-between py-1 border-b border-slate-800/50 ${isProf?'text-indigo-300 font-bold':''}">
                    <span>${isProf?'●':'○'} ${s.name}</span><span>${fmtMod(mod + (isProf?bonusP:0))}</span>
                </div>`;
            }).join('');
            
            document.getElementById('prof-checkbox-list').innerHTML = skillMap.map(s => `
                <label class="flex items-center gap-2"><input type="checkbox" ${state.proficiencies.includes(s.name) ? 'checked' : ''} onchange="toggleProf('${s.name}')"> ${s.name}</label>
            `).join('');
        }

        function renderTracker() {
            document.getElementById('tracker-char-name').innerText = state.name;
            document.getElementById('hp-current').innerText = state.hpCurrent;
            document.getElementById('hp-max-input').value = state.hpMax;
            document.getElementById('hp-fill').style.width = (state.hpCurrent/state.hpMax*100) + '%';
            document.getElementById('char-level').value = state.level;
            
            document.getElementById('spell-slots-config').innerHTML = state.spells.map((s, i) => `
                <div class="flex items-center justify-between">
                    <div class="flex-1" onclick="useSlot(${i})">
                        <span class="text-[9px] font-bold text-slate-400">NIVEL ${s.level}</span>
                        <div class="flex gap-1 mt-1">
                            ${Array.from({length:s.max}, (_,j)=>`<span class="slot-dot ${j<s.used?'slot-used':'slot-active'}"></span>`).join('')}
                        </div>
                    </div>
                    <input type="number" value="${s.max}" onchange="state.spells[${i}].max=parseInt(this.value);save();renderTracker();" class="w-8 bg-slate-800 text-center rounded text-xs">
                </div>
            `).join('');
        }

        function renderInventory() {
            document.getElementById('inventory-list').innerHTML = state.items.map((item, idx) => `
                <div class="glass-card p-4 rounded-xl border-l-4 border-amber-500 flex justify-between">
                    <div>
                        <div class="font-bold text-sm">${item.name} ${item.bonus?`(+${item.bonus} ${item.stat})`:''}</div>
                        <p class="text-[10px] text-slate-400 mt-1 italic">${item.effects}</p>
                    </div>
                    <button onclick="state.items.splice(${idx},1);save();renderInventory();renderStats();" class="text-slate-500">✕</button>
                </div>
            `).join('');
        }

        // --- AUXILIARES ---
        function applyHPChange(mode) {
            const input = document.getElementById('hp-modifier-input');
            const amount = parseInt(input.value);
            if (isNaN(amount) || amount <= 0) return;
            if (mode === 'add') state.hpCurrent = Math.min(state.hpMax, state.hpCurrent + amount);
            else state.hpCurrent = Math.max(0, state.hpCurrent - amount);
            input.value = ""; save(); renderTracker();
        }

        function toggleProf(s) {
            const idx = state.proficiencies.indexOf(s);
            if(idx === -1) state.proficiencies.push(s); else state.proficiencies.splice(idx, 1);
            save(); renderStats();
        }

        function updateProfileState() {
            state.name = document.getElementById('char-name').value;
            state.class = document.getElementById('char-class').value;
            state.bio = document.getElementById('char-bio').value;
            save();
        }

        function useSlot(i) { if(state.spells[i].used < state.spells[i].max) state.spells[i].used++; else state.spells[i].used = 0; save(); renderTracker(); }
        function longRest() { state.hpCurrent = state.hpMax; state.spells.forEach(s => s.used = 0); save(); renderTracker(); showToast("Descanso completado"); }
        function showToast(m) { const t = document.getElementById('toast'); t.innerText = m; t.style.opacity = 1; setTimeout(()=>t.style.opacity=0, 2000); }
        function openItemModal() { document.getElementById('item-modal').classList.remove('hidden'); }
        function closeItemModal() { document.getElementById('item-modal').classList.add('hidden'); }
        function saveItem() {
            state.items.push({ 
                name: document.getElementById('item-name').value || "Objeto", 
                stat: document.getElementById('item-stat').value, 
                bonus: parseInt(document.getElementById('item-bonus').value)||0, 
                effects: document.getElementById('item-effects').value 
            });
            save(); closeItemModal(); renderInventory(); renderStats();
        }

        window.onload = () => { renderProfile(); switchTab('profile'); };
    </script>
</body>
</html>
