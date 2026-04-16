<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Comunidades de Estudo - Gran</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;600;700;800&display=swap" rel="stylesheet">
    <style>
        body {
            font-family: 'Inter', sans-serif;
            background-color: #f4f5f7;
        }
        /* Cores da Identidade Visual do Gran */
        .text-gran-dark { color: #181C2A; }
        .text-gran-red { color: #E8004C; }
        .bg-gran-red { background-color: #E8004C; }
        .border-gran-red { border-color: #E8004C; }
        .focus-gran-red:focus { 
            border-color: #E8004C; 
            box-shadow: 0 0 0 2px rgba(232, 0, 76, 0.2);
        }

        .career-card {
            transition: all 0.2s ease;
        }
        .career-card:hover {
            border-color: #E8004C;
            background-color: #ffffff;
            box-shadow: 0 4px 12px rgba(232, 0, 76, 0.08);
            transform: translateY(-2px);
        }
        
        /* Cores originais das marcas WhatsApp e Telegram para manter o reconhecimento */
        .bg-whatsapp { background-color: #25D366; }
        .bg-telegram { background-color: #0088cc; }
        
        .btn-link { transition: opacity 0.2s; }
        .btn-link:hover { opacity: 0.85; }
        .btn-disabled {
            background-color: #e2e8f0;
            color: #94a3b8;
            cursor: not-allowed;
        }
    </style>
</head>
<body class="min-h-screen py-10 px-4 sm:px-6 lg:px-8">

    <div class="max-w-6xl mx-auto">
        <!-- Cabeçalho Principal -->
        <header class="text-center mb-10">
            <h1 class="text-3xl md:text-4xl font-extrabold text-gran-dark mb-3">
                🚀 Venha fazer parte dos nossos grupos!
            </h1>
            <p class="text-slate-600 text-base md:text-lg max-w-2xl mx-auto">
                Escolha o Telegram ou o WhatsApp da carreira que você mais se identifica e impulsione seus estudos com o <strong class="text-gran-red">Gran</strong>.
            </p>
        </header>

        <!-- Barra de Pesquisa -->
        <div class="mb-12 max-w-lg mx-auto">
            <div class="relative">
                <input type="text" id="searchInput" placeholder="Pesquisar carreira (ex: Policial, OAB, TI...)" 
                    class="w-full px-5 py-4 rounded-xl border border-slate-200 shadow-sm outline-none transition-all focus-gran-red text-gran-dark font-medium placeholder-slate-400">
                <div class="absolute right-5 top-4 text-slate-400">
                    <svg xmlns="http://www.w3.org/2000/svg" class="h-6 w-6" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M21 21l-6-6m2-5a7 7 0 11-14 0 7 7 0 0114 0z" />
                    </svg>
                </div>
            </div>
        </div>

        <!-- Container das Categorias -->
        <div id="categorias-container" class="space-y-12">
            <!-- As seções serão geradas aqui via JS -->
        </div>

        <!-- Rodapé -->
        <footer class="mt-20 pt-8 border-t border-slate-200 text-center text-slate-500 text-sm font-semibold">
            <p>© 2024 Gran Cursos Online • Canais Ativos</p>
        </footer>
    </div>

    <script>
        // Dados Estruturados por Categorias com links atualizados
        const categoriasDeComunidades = [
            {
                titulo: "Geral",
                itens: [
                    { nome: "Gran Notícias (geral)", icon: "📰", wa: "https://whatsapp.com/channel/0029Va4DxBC9RZAOHywAaQ23", tg: "https://t.me/gconoticias" },
                    { nome: "Gran Faculdade", icon: "🎓", wa: "https://whatsapp.com/channel/0029VaG1sChI7Be7PNndhL43", tg: "https://t.me/GranFaculdade" },
                    { nome: "Concurseiro Iniciante", icon: "🌱", wa: null, tg: "https://t.me/concurseiroiniciantegran" }
                ]
            },
            {
                titulo: "Canais de Carreiras",
                itens: [
                    { nome: "ENAC e Cartórios", icon: "📑", wa: "https://whatsapp.com/channel/0029Vb4eDsu2ZjCnIRxjqb3Z", tg: null },
                    { nome: "ENAM e Jurídico", icon: "⚖️", wa: "https://whatsapp.com/channel/0029VazARfB17EmqYtM3qv0R", tg: "https://t.me/gcojuridico" },
                    { nome: "Tribunais", icon: "🏛️", wa: "https://whatsapp.com/channel/0029Vb3cHQC3rZZd3y3of92N", tg: "https://t.me/gcotribunais" },
                    { nome: "Legislativa", icon: "📜", wa: "https://whatsapp.com/channel/0029VazLTUNFSAsvOk8dgf1c", tg: "https://t.me/gcolegislativas" },
                    { nome: "Funções essenciais à justiça", icon: "🛡️", wa: "https://whatsapp.com/channel/0029Vb4f6em0G0XogzeYjw00", tg: "https://t.me/gcofuncoesjustica" },
                    { nome: "Policial", icon: "👮", wa: "https://whatsapp.com/channel/0029VaB90X047XeFm0n9O63W", tg: "https://t.me/gcopoliciais" },
                    { nome: "Saúde", icon: "🩺", wa: "https://whatsapp.com/channel/0029Va4msc37dmeR9hM8p61S", tg: "https://t.me/gcosaude" },
                    { nome: "Bancárias", icon: "💰", wa: "https://whatsapp.com/channel/0029Vb4FwWB8fewpuMjhpq44", tg: "https://t.me/gcobancarias" },
                    { nome: "Delegado", icon: "🕵️", wa: "https://whatsapp.com/channel/0029Vb4hgOm2ER6edEveC82i", tg: null },
                    { nome: "Administrativa", icon: "🏢", wa: "https://whatsapp.com/channel/0029VazQt5Y6hENvi93Nq42O", tg: "https://t.me/gcoadministrativas" },
                    { nome: "Militar", icon: "🎖️", wa: "https://whatsapp.com/channel/0029VazvxIeFcow5R36maW3a", tg: "https://t.me/gcomilitar" },
                    { nome: "Controle e Gestão", icon: "📊", wa: "https://whatsapp.com/channel/0029Vb4M5Wg4SpkBqkddiN2Z", tg: "https://t.me/gcogestaoecontrole" },
                    { nome: "Educação", icon: "🍎", wa: "https://whatsapp.com/channel/0029VazghqPKLaHrc66GnI2A", tg: "https://t.me/gcoeducacao" },
                    { nome: "Fiscais", icon: "🔍", wa: "https://whatsapp.com/channel/0029Vazw6KsAu3aXyXi45s11", tg: "https://t.me/gcofiscais" },
                    { nome: "Residências", icon: "🏥", wa: "https://whatsapp.com/channel/0029VayD3p46hENrlgtUUh1G", tg: "https://t.me/gcoresidencias" },
                    { nome: "TI", icon: "💻", wa: "https://whatsapp.com/channel/0029Vb3wini6hENqGqisoX3p", tg: "https://t.me/gcoti" },
                    { nome: "Diplomata", icon: "🌍", wa: "https://whatsapp.com/channel/0029Vb4JDf99MF8upRjxfK10", tg: "https://t.me/gcodiplomata" }
                ]
            },
            {
                titulo: "Canais de Concursos",
                itens: [
                    { nome: "Câmara dos Deputados", icon: "🏛️", wa: "https://whatsapp.com/channel/0029Vb6p4HlIXnlqgu66kX2y", tg: null },
                    { nome: "Operação PF/PRF", icon: "🚔", wa: null, tg: "https://t.me/gcoPFPRF" },
                    { nome: "CNU", icon: "🇧🇷", wa: "https://whatsapp.com/channel/0029Vb6GIRVAYlUKIHeuv43U", tg: null }
                ]
            },
            {
                titulo: "Exames Profissionais",
                itens: [
                    { nome: "CFC", icon: "🧮", wa: "https://whatsapp.com/channel/0029Vay33Vi6rsQk7aupcE3c", tg: "https://t.me/gcocfc" },
                    { nome: "OAB", icon: "💼", wa: "https://whatsapp.com/channel/0029VaKEdLD47Xe9mgZWvX2a", tg: "https://t.me/gcooab" }
                ]
            }
        ];

        const container = document.getElementById('categorias-container');
        const searchInput = document.getElementById('searchInput');

        function renderCards(filter = "") {
            container.innerHTML = "";
            let encontrouAlgum = false;
            const termo = filter.toLowerCase();

            categoriasDeComunidades.forEach(categoria => {
                const itensFiltrados = categoria.itens.filter(c => c.nome.toLowerCase().includes(termo));
                
                if (itensFiltrados.length > 0) {
                    encontrouAlgum = true;
                    const section = document.createElement('div');
                    
                    const titleWrapper = document.createElement('div');
                    titleWrapper.className = "mb-6 flex items-center gap-3";
                    titleWrapper.innerHTML = `
                        <h2 class="text-xl font-bold text-gran-dark">
                            ${categoria.titulo}
                        </h2>
                        <div class="h-[2px] flex-1 bg-slate-200 rounded-full overflow-hidden">
                            <div class="h-full bg-gran-red w-24"></div>
                        </div>
                    `;
                    section.appendChild(titleWrapper);

                    const grid = document.createElement('div');
                    grid.className = "grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-4";
                    
                    itensFiltrados.forEach(item => {
                        const card = document.createElement('div');
                        card.className = "career-card bg-white rounded-xl p-4 border border-slate-200 flex flex-col justify-between";
                        
                        const waBtn = item.wa 
                            ? `<a href="${item.wa}" target="_blank" class="btn-link bg-whatsapp flex-1 py-2 rounded-lg text-white font-bold text-xs text-center shadow-sm">WhatsApp</a>`
                            : `<div class="btn-disabled flex-1 py-2 rounded-lg text-xs font-bold text-center">N/A</div>`;

                        const tgBtn = item.tg
                            ? `<a href="${item.tg}" target="_blank" class="btn-link bg-telegram flex-1 py-2 rounded-lg text-white font-bold text-xs text-center shadow-sm">Telegram</a>`
                            : `<div class="btn-disabled flex-1 py-2 rounded-lg text-xs font-bold text-center">N/A</div>`;

                        card.innerHTML = `
                            <div class="flex items-center gap-3 mb-5">
                                <span class="text-2xl flex-shrink-0">${item.icon}</span>
                                <h3 class="font-bold text-gran-dark text-sm leading-tight">${item.nome}</h3>
                            </div>
                            <div class="flex gap-2 mt-auto">
                                ${waBtn}
                                ${tgBtn}
                            </div>
                        `;
                        grid.appendChild(card);
                    });

                    section.appendChild(grid);
                    container.appendChild(section);
                }
            });

            if (!encontrouAlgum) {
                container.innerHTML = `<div class="text-center py-10 text-slate-400 italic font-medium">Nenhuma carreira encontrada para "${filter}".</div>`;
            }
        }

        searchInput.addEventListener('input', (e) => renderCards(e.target.value));
        renderCards();
    </script>
</body>
</html>
