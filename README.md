<!DOCTYPE html>
<html lang="pt-br">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>EvoluaUp - O Próximo Nível do Seu Aprendizado</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;500;600;700;800;900&display=swap" rel="stylesheet">
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <style>
        body { font-family: 'Poppins', sans-serif; }
        
        /* Cores da Marca (Baseadas na Logo enviada) */
        .bg-brand-blue { background-color: #2D8CFF; }
        .text-brand-blue { color: #2D8CFF; }
        .bg-brand-dark { background-color: #1a5bb5; }
        
        /* Gradiente Hero */
        .hero-gradient { background: linear-gradient(135deg, #2D8CFF 0%, #004e9a 100%); }
        
        /* Elementos Visuais */
        .blob-red { color: #ef4444; }
        .blob-yellow { color: #facc15; }
        .blob-purple { color: #a855f7; }

        /* Estilo do Botão de Compra (CTA) */
        .btn-cta { 
            background: linear-gradient(to right, #22c55e, #16a34a); /* Verde Vendas */
            transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);
            color: white;
        }
        .btn-cta:hover {
            transform: translateY(-3px);
            box-shadow: 0 10px 20px rgba(34, 197, 94, 0.4);
            background: linear-gradient(to right, #16a34a, #15803d);
        }

        /* Efeito de Vidro */
        .glass-card { 
            background: rgba(255, 255, 255, 0.98); 
            border: 1px solid rgba(226, 232, 240, 0.8); 
            box-shadow: 0 10px 30px -10px rgba(0, 0, 0, 0.1);
        }
        
        /* Lista de Cursos */
        .course-item { 
            display: flex; 
            align-items: center; 
            font-size: 0.9rem; 
            color: #475569; 
            padding: 8px 0; 
            border-bottom: 1px dashed #e2e8f0; 
        }
        .course-item:last-child { border-bottom: none; }
        .course-item i { color: #2D8CFF; margin-right: 10px; font-size: 0.8rem; }
        
        /* Accordion Animado */
        .accordion-content { transition: max-height 0.4s ease-in-out, opacity 0.4s ease; max-height: 0; opacity: 0; overflow: hidden; }
        .accordion-open .accordion-content { max-height: 2000px; opacity: 1; }
        .rotate-icon { transition: transform 0.3s ease; }
        .accordion-open .rotate-icon { transform: rotate(180deg); }
    </style>
</head>
<body class="bg-slate-50 text-slate-800">

    <!-- Navbar -->
    <nav class="fixed w-full z-50 bg-white/95 backdrop-blur-md border-b border-slate-100 shadow-sm">
        <div class="max-w-7xl mx-auto px-4 h-20 flex justify-between items-center">
            <!-- Logo Recriada com CSS para alta qualidade -->
            <div class="flex items-center gap-3">
                <div class="relative w-10 h-10">
                    <div class="absolute inset-0 bg-blue-100 rounded-full flex items-center justify-center">
                        <i class="fas fa-chart-line text-brand-blue text-xl"></i>
                    </div>
                    <!-- Bolinhas decorativas da logo -->
                    <div class="absolute -top-1 -right-1 w-3 h-3 bg-red-500 rounded-full border-2 border-white"></div>
                    <div class="absolute -bottom-1 -left-1 w-3 h-3 bg-yellow-400 rounded-full border-2 border-white"></div>
                </div>
                <div class="flex flex-col leading-tight">
                    <span class="text-2xl font-black text-brand-blue tracking-tight">Evolua<span class="text-slate-800">Up</span></span>
                    <span class="text-[0.6rem] font-bold text-slate-400 uppercase tracking-widest">O próximo nível</span>
                </div>
            </div>

            <!-- Botão Navbar -->
            <a href="https://pay.hotmart.com/C104396234X" class="hidden md:flex btn-cta px-6 py-2.5 rounded-full font-bold text-white items-center gap-2 shadow-lg">
                <i class="fas fa-lock text-sm"></i>
                <span>MATRICULAR AGORA</span>
            </a>
        </div>
    </nav>

    <!-- Hero Section (Dobra Principal) -->
    <section class="pt-32 pb-20 px-4 hero-gradient relative overflow-hidden">
        <!-- Elementos de Fundo -->
        <div class="absolute top-0 right-0 w-96 h-96 bg-white opacity-5 rounded-full blur-3xl -translate-y-1/2 translate-x-1/3"></div>
        <div class="absolute bottom-0 left-0 w-80 h-80 bg-blue-400 opacity-20 rounded-full blur-3xl translate-y-1/3 -translate-x-1/4"></div>

        <div class="max-w-7xl mx-auto text-center relative z-10">
            <span class="inline-block py-1 px-3 rounded-full bg-blue-800/30 text-blue-100 text-sm font-bold mb-6 border border-blue-400/30 backdrop-blur-sm">
                🎓 OPORTUNIDADE ÚNICA - VAGAS LIMITADAS
            </span>
            
            <h1 class="text-4xl md:text-6xl lg:text-7xl font-extrabold mb-6 leading-tight text-white drop-shadow-lg">
                + DE <span class="text-yellow-400">110 CURSOS</span> <br>
                PARA TURBINAR SEU CURRÍCULO
            </h1>
            
            <p class="text-blue-100 text-lg md:text-xl mb-10 max-w-2xl mx-auto font-medium">
                Conquiste sua vaga no mercado de trabalho com qualificação profissional de verdade. Sem mensalidades!
            </p>
            
            <!-- Card de Oferta Irresistível -->
            <div class="max-w-4xl mx-auto bg-white rounded-3xl shadow-2xl p-2 mb-10 transform hover:scale-[1.01] transition duration-500">
                <div class="border-2 border-dashed border-blue-200 rounded-2xl p-6 md:p-8 flex flex-col md:flex-row items-center justify-between gap-6">
                    <div class="text-left md:w-1/2">
                        <p class="text-sm font-bold text-slate-500 uppercase tracking-wider mb-1">Oferta Especial de Cadastro</p>
                        <div class="flex items-baseline gap-2">
                            <span class="text-slate-400 line-through text-xl font-semibold">De R$ 97,00</span>
                            <span class="text-slate-300 text-sm">por apenas</span>
                        </div>
                        <div class="text-5xl md:text-6xl font-black text-brand-blue tracking-tighter">
                            R$ 29,90
                        </div>
                        <p class="text-green-600 font-bold text-sm mt-2 flex items-center">
                            <i class="fas fa-check-circle mr-1"></i> Taxa única - Sem mensalidades
                        </p>
                    </div>
                    
                    <div class="md:w-px md:h-24 bg-slate-200 hidden md:block"></div>
                    
                    <div class="text-left md:w-1/2 space-y-3">
                        <div class="flex items-center gap-3">
                            <div class="w-10 h-10 rounded-full bg-blue-50 flex items-center justify-center text-brand-blue">
                                <i class="fas fa-infinity"></i>
                            </div>
                            <div>
                                <p class="font-bold text-slate-800">Acesso Ilimitado</p>
                                <p class="text-xs text-slate-500">Acesse todos os cursos</p>
                            </div>
                        </div>
                        <div class="flex items-center gap-3">
                            <div class="w-10 h-10 rounded-full bg-purple-50 flex items-center justify-center text-purple-600">
                                <i class="fas fa-calendar-alt"></i>
                            </div>
                            <div>
                                <p class="font-bold text-slate-800">4 Anos de Acesso</p>
                                <p class="text-xs text-slate-500">Estude no seu tempo</p>
                            </div>
                        </div>
                    </div>
                </div>
            </div>

            <div class="flex flex-col sm:flex-row justify-center gap-4">
                <a href="#cursos" class="px-8 py-4 bg-white text-brand-blue rounded-xl font-bold text-lg hover:bg-blue-50 transition shadow-lg flex items-center justify-center gap-2">
                    <i class="fas fa-list"></i> Ver Lista de Cursos
                </a>
                <a href="https://pay.hotmart.com/C104396234X" class="px-8 py-4 btn-cta text-white rounded-xl font-bold text-lg shadow-xl shadow-green-500/30 flex items-center justify-center gap-2">
                    <i class="fas fa-check-circle text-xl"></i> QUERO MINHA VAGA
                </a>
            </div>
            
            <p class="mt-6 text-blue-200 text-sm flex items-center justify-center gap-2">
                <i class="fas fa-lock"></i> Compra 100% Segura e Garantida
            </p>
        </div>
    </section>

    <!-- Metodologia (Ícones) -->
    <section class="py-16 bg-white relative z-20 -mt-8 rounded-t-[3rem]">
        <div class="max-w-7xl mx-auto px-4">
            <div class="text-center mb-12">
                <span class="text-brand-blue font-bold tracking-wider text-sm uppercase">Nossa Metodologia</span>
                <h2 class="text-3xl font-bold text-slate-900 mt-2">Como você vai estudar?</h2>
            </div>
            
            <div class="grid grid-cols-2 md:grid-cols-4 gap-6">
                <div class="p-6 bg-slate-50 rounded-2xl hover:bg-blue-50 transition duration-300 text-center group">
                    <div class="w-14 h-14 mx-auto bg-white shadow-md rounded-full flex items-center justify-center text-2xl mb-4 group-hover:scale-110 transition">🎥</div>
                    <h3 class="font-bold text-slate-900">Vídeo Aulas</h3>
                    <p class="text-xs text-slate-500 mt-1">Conteúdo prático e direto</p>
                </div>
                <div class="p-6 bg-slate-50 rounded-2xl hover:bg-blue-50 transition duration-300 text-center group">
                    <div class="w-14 h-14 mx-auto bg-white shadow-md rounded-full flex items-center justify-center text-2xl mb-4 group-hover:scale-110 transition">📚</div>
                    <h3 class="font-bold text-slate-900">Apostilas PDF</h3>
                    <p class="text-xs text-slate-500 mt-1">Material de apoio completo</p>
                </div>
                <div class="p-6 bg-slate-50 rounded-2xl hover:bg-blue-50 transition duration-300 text-center group">
                    <div class="w-14 h-14 mx-auto bg-white shadow-md rounded-full flex items-center justify-center text-2xl mb-4 group-hover:scale-110 transition">🎧</div>
                    <h3 class="font-bold text-slate-900">Suporte 24h</h3>
                    <p class="text-xs text-slate-500 mt-1">Tire dúvidas a qualquer hora</p>
                </div>
                <div class="p-6 bg-slate-50 rounded-2xl hover:bg-blue-50 transition duration-300 text-center group">
                    <div class="w-14 h-14 mx-auto bg-white shadow-md rounded-full flex items-center justify-center text-2xl mb-4 group-hover:scale-110 transition">⏳</div>
                    <h3 class="font-bold text-slate-900">4 Anos</h3>
                    <p class="text-xs text-slate-500 mt-1">Tempo de acesso livre</p>
                </div>
            </div>
        </div>
    </section>

    <!-- Lista Completa de Cursos -->
    <section id="cursos" class="py-20 bg-slate-50">
        <div class="max-w-7xl mx-auto px-4">
            <div class="text-center mb-12">
                <h2 class="text-3xl md:text-4xl font-extrabold text-slate-900 mb-4">
                    CATÁLOGO COMPLETO <span class="text-brand-blue">EVOLUAUP</span>
                </h2>
                <p class="text-slate-500">Clique nas categorias abaixo para ver os cursos disponíveis.</p>
            </div>

            <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-6">

                <!-- 1. Administração -->
                <div class="glass-card rounded-xl overflow-hidden group">
                    <div class="p-6 cursor-pointer bg-white hover:bg-orange-50 transition" onclick="toggleCard(this)">
                        <div class="flex justify-between items-center">
                            <div class="flex items-center gap-3">
                                <span class="w-10 h-10 rounded-lg bg-orange-100 text-orange-500 flex items-center justify-center"><i class="fas fa-briefcase"></i></span>
                                <h3 class="font-bold text-lg text-slate-800">Admin & Negócios</h3>
                            </div>
                            <i class="fas fa-chevron-down text-slate-400 rotate-icon"></i>
                        </div>
                        <div class="accordion-content">
                            <div class="pt-4 space-y-1">
                                <div class="course-item"><i class="fas fa-check"></i> Administração — 120h</div>
                                <div class="course-item"><i class="fas fa-check"></i> Agente de Portaria — 80h</div>
                                <div class="course-item"><i class="fas fa-check"></i> Almoxarifado — 100h</div>
                                <div class="course-item"><i class="fas fa-check"></i> Aux. Corretor de Imóveis — 110h</div>
                                <div class="course-item"><i class="fas fa-check"></i> Conhecimentos Bancários — 70h</div>
                                <div class="course-item"><i class="fas fa-check"></i> Contabilidade — 95h</div>
                                <div class="course-item"><i class="fas fa-check"></i> Departamento Pessoal — 100h</div>
                                <div class="course-item"><i class="fas fa-check"></i> Elaboração de Currículo — 40h</div>
                                <div class="course-item"><i class="fas fa-check"></i> Empreendedorismo — 80h</div>
                                <div class="course-item"><i class="fas fa-check"></i> Estoque e Faturamento — 80h</div>
                                <div class="course-item"><i class="fas fa-check"></i> Gestão de RH (BH) — 80h</div>
                                <div class="course-item"><i class="fas fa-check"></i> Hotelaria e Turismo — 70h</div>
                                <div class="course-item"><i class="fas fa-check"></i> Investimentos Financeiros — 80h</div>
                                <div class="course-item"><i class="fas fa-check"></i> Jornalismo — 145h</div>
                                <div class="course-item"><i class="fas fa-check"></i> Matemática Financeira — 60h</div>
                                <div class="course-item"><i class="fas fa-check"></i> Operador de Caixa — 85h</div>
                                <div class="course-item"><i class="fas fa-check"></i> Oratória — 60h</div>
                                <div class="course-item"><i class="fas fa-check"></i> Técnicas de Vendas — 90h</div>
                                <div class="course-item"><i class="fas fa-check"></i> Telemarketing — 70h</div>
                            </div>
                        </div>
                    </div>
                </div>

                <!-- 2. Saúde -->
                <div class="glass-card rounded-xl overflow-hidden group">
                    <div class="p-6 cursor-pointer bg-white hover:bg-green-50 transition" onclick="toggleCard(this)">
                        <div class="flex justify-between items-center">
                            <div class="flex items-center gap-3">
                                <span class="w-10 h-10 rounded-lg bg-green-100 text-green-500 flex items-center justify-center"><i class="fas fa-heartbeat"></i></span>
                                <h3 class="font-bold text-lg text-slate-800">Saúde</h3>
                            </div>
                            <i class="fas fa-chevron-down text-slate-400 rotate-icon"></i>
                        </div>
                        <div class="accordion-content">
                            <div class="pt-4 space-y-1">
                                <div class="course-item"><i class="fas fa-check"></i> Agente Comunitário de Saúde — 140h</div>
                                <div class="course-item"><i class="fas fa-check"></i> Análises Clínicas — 110h</div>
                                <div class="course-item"><i class="fas fa-check"></i> Atendente de Farmácia — 130h</div>
                                <div class="course-item"><i class="fas fa-check"></i> Atualização em Radiologia — 120h</div>
                                <div class="course-item"><i class="fas fa-check"></i> Auxiliar de Necrópsia — 80h</div>
                                <div class="course-item"><i class="fas fa-check"></i> Auxiliar de Veterinária — 140h</div>
                                <div class="course-item"><i class="fas fa-check"></i> Cuidador de Idosos — 140h</div>
                                <div class="course-item"><i class="fas fa-check"></i> Socorrista (APH) — 150h</div>
                                <div class="course-item"><i class="fas fa-check"></i> Massagem Modeladora — 80h</div>
                            </div>
                        </div>
                    </div>
                </div>

                <!-- 3. Tecnologia -->
                <div class="glass-card rounded-xl overflow-hidden group">
                    <div class="p-6 cursor-pointer bg-white hover:bg-blue-50 transition" onclick="toggleCard(this)">
                        <div class="flex justify-between items-center">
                            <div class="flex items-center gap-3">
                                <span class="w-10 h-10 rounded-lg bg-blue-100 text-blue-500 flex items-center justify-center"><i class="fas fa-laptop-code"></i></span>
                                <h3 class="font-bold text-lg text-slate-800">Tecnologia</h3>
                            </div>
                            <i class="fas fa-chevron-down text-slate-400 rotate-icon"></i>
                        </div>
                        <div class="accordion-content">
                            <div class="pt-4 space-y-1">
                                <div class="course-item"><i class="fas fa-check"></i> Lógica de Programação — 50h</div>
                                <div class="course-item"><i class="fas fa-check"></i> JavaScript — 65h</div>
                                <div class="course-item"><i class="fas fa-check"></i> HTML e CSS — 170h</div>
                                <div class="course-item"><i class="fas fa-check"></i> PHP — 230h</div>
                                <div class="course-item"><i class="fas fa-check"></i> WordPress (Sites) — 50h</div>
                                <div class="course-item"><i class="fas fa-check"></i> WordPress V2 — 170h</div>
                                <div class="course-item"><i class="fas fa-check"></i> Criação de App (Android/iOS) — 120h</div>
                                <div class="course-item"><i class="fas fa-check"></i> Linux — 70h</div>
                                <div class="course-item"><i class="fas fa-check"></i> Segurança na Internet — 80h</div>
                                <div class="course-item"><i class="fas fa-check"></i> Inteligência Artificial — 220h</div>
                                <div class="course-item"><i class="fas fa-check"></i> Robótica — 120h</div>
                                <div class="course-item"><i class="fas fa-check"></i> Bitcoin — 40h</div>
                                <div class="course-item"><i class="fas fa-check"></i> Automação com Alexa — 120h</div>
                            </div>
                        </div>
                    </div>
                </div>

                <!-- 4. Informática -->
                <div class="glass-card rounded-xl overflow-hidden group">
                    <div class="p-6 cursor-pointer bg-white hover:bg-purple-50 transition" onclick="toggleCard(this)">
                        <div class="flex justify-between items-center">
                            <div class="flex items-center gap-3">
                                <span class="w-10 h-10 rounded-lg bg-purple-100 text-purple-500 flex items-center justify-center"><i class="fas fa-desktop"></i></span>
                                <h3 class="font-bold text-lg text-slate-800">Informática</h3>
                            </div>
                            <i class="fas fa-chevron-down text-slate-400 rotate-icon"></i>
                        </div>
                        <div class="accordion-content">
                            <div class="pt-4 space-y-1">
                                <div class="course-item"><i class="fas fa-check"></i> Introdução à Informática — 5h</div>
                                <div class="course-item"><i class="fas fa-check"></i> Digitação Interativa — 30h</div>
                                <div class="course-item"><i class="fas fa-check"></i> Celular para Idosos — 50h</div>
                                <div class="course-item"><i class="fas fa-check"></i> Access 2016 — 80h</div>
                                <div class="course-item"><i class="fas fa-check"></i> Excel (Básico e Avançado) — 100h</div>
                                <div class="course-item"><i class="fas fa-check"></i> Microsoft Word — 90h</div>
                                <div class="course-item"><i class="fas fa-check"></i> PowerPoint — 80h</div>
                                <div class="course-item"><i class="fas fa-check"></i> Power BI — 80h</div>
                                <div class="course-item"><i class="fas fa-check"></i> Google Drive — 10h</div>
                                <div class="course-item"><i class="fas fa-check"></i> Windows 10 — 100h</div>
                                <div class="course-item"><i class="fas fa-check"></i> Windows 11 — 100h</div>
                                <div class="course-item"><i class="fas fa-check"></i> Windows 11 Kids — 50h</div>
                                <div class="course-item"><i class="fas fa-check"></i> Word Kids — 70h</div>
                            </div>
                        </div>
                    </div>
                </div>

                <!-- 5. Design -->
                <div class="glass-card rounded-xl overflow-hidden group">
                    <div class="p-6 cursor-pointer bg-white hover:bg-pink-50 transition" onclick="toggleCard(this)">
                        <div class="flex justify-between items-center">
                            <div class="flex items-center gap-3">
                                <span class="w-10 h-10 rounded-lg bg-pink-100 text-pink-500 flex items-center justify-center"><i class="fas fa-palette"></i></span>
                                <h3 class="font-bold text-lg text-slate-800">Design & Edição</h3>
                            </div>
                            <i class="fas fa-chevron-down text-slate-400 rotate-icon"></i>
                        </div>
                        <div class="accordion-content">
                            <div class="pt-4 space-y-1">
                                <div class="course-item"><i class="fas fa-check"></i> Canva — 80h</div>
                                <div class="course-item"><i class="fas fa-check"></i> CorelDRAW X8 — 90h</div>
                                <div class="course-item"><i class="fas fa-check"></i> Illustrator 2022 — 70h</div>
                                <div class="course-item"><i class="fas fa-check"></i> InDesign — 90h</div>
                                <div class="course-item"><i class="fas fa-check"></i> Photoshop CC — 100h</div>
                                <div class="course-item"><i class="fas fa-check"></i> After Effects — 150h</div>
                                <div class="course-item"><i class="fas fa-check"></i> Premiere (Edição) — 95h</div>
                                <div class="course-item"><i class="fas fa-check"></i> 3ds Max (Básico) — 70h</div>
                                <div class="course-item"><i class="fas fa-check"></i> Blender 3D — 110h</div>
                                <div class="course-item"><i class="fas fa-check"></i> AutoCAD 2D e 3D — 110h</div>
                                <div class="course-item"><i class="fas fa-check"></i> SketchUp — 60h</div>
                            </div>
                        </div>
                    </div>
                </div>

                <!-- 6. Beleza -->
                <div class="glass-card rounded-xl overflow-hidden group">
                    <div class="p-6 cursor-pointer bg-white hover:bg-rose-50 transition" onclick="toggleCard(this)">
                        <div class="flex justify-between items-center">
                            <div class="flex items-center gap-3">
                                <span class="w-10 h-10 rounded-lg bg-rose-100 text-rose-500 flex items-center justify-center"><i class="fas fa-spa"></i></span>
                                <h3 class="font-bold text-lg text-slate-800">Beleza</h3>
                            </div>
                            <i class="fas fa-chevron-down text-slate-400 rotate-icon"></i>
                        </div>
                        <div class="accordion-content">
                            <div class="pt-4 space-y-1">
                                <div class="course-item"><i class="fas fa-check"></i> Barbeiro Profissional — 100h</div>
                                <div class="course-item"><i class="fas fa-check"></i> Design Cílios/Sobrancelhas — 50h</div>
                                <div class="course-item"><i class="fas fa-check"></i> Manicure e Pedicure — 70h</div>
                                <div class="course-item"><i class="fas fa-check"></i> Maquiagem — 50h</div>
                            </div>
                        </div>
                    </div>
                </div>

                <!-- 7. Elétrica & Manutenção -->
                <div class="glass-card rounded-xl overflow-hidden group">
                    <div class="p-6 cursor-pointer bg-white hover:bg-yellow-50 transition" onclick="toggleCard(this)">
                        <div class="flex justify-between items-center">
                            <div class="flex items-center gap-3">
                                <span class="w-10 h-10 rounded-lg bg-yellow-100 text-yellow-600 flex items-center justify-center"><i class="fas fa-bolt"></i></span>
                                <h3 class="font-bold text-lg text-slate-800">Elétrica & Manutenção</h3>
                            </div>
                            <i class="fas fa-chevron-down text-slate-400 rotate-icon"></i>
                        </div>
                        <div class="accordion-content">
                            <div class="pt-4 space-y-1">
                                <div class="course-item"><i class="fas fa-check"></i> Eletricista — 140h</div>
                                <div class="course-item"><i class="fas fa-check"></i> Energia Solar — 120h</div>
                                <div class="course-item"><i class="fas fa-check"></i> NR-10 — 70h</div>
                                <div class="course-item"><i class="fas fa-check"></i> Montagem/Manutenção PC — 150h</div>
                                <div class="course-item"><i class="fas fa-check"></i> Manutenção Celulares — 110h</div>
                            </div>
                        </div>
                    </div>
                </div>

                <!-- 8. Educação -->
                <div class="glass-card rounded-xl overflow-hidden group">
                    <div class="p-6 cursor-pointer bg-white hover:bg-cyan-50 transition" onclick="toggleCard(this)">
                        <div class="flex justify-between items-center">
                            <div class="flex items-center gap-3">
                                <span class="w-10 h-10 rounded-lg bg-cyan-100 text-cyan-600 flex items-center justify-center"><i class="fas fa-graduation-cap"></i></span>
                                <h3 class="font-bold text-lg text-slate-800">Educação</h3>
                            </div>
                            <i class="fas fa-chevron-down text-slate-400 rotate-icon"></i>
                        </div>
                        <div class="accordion-content">
                            <div class="pt-4 space-y-1">
                                <div class="course-item"><i class="fas fa-check"></i> Auxiliar de Creche — 120h</div>
                                <div class="course-item"><i class="fas fa-check"></i> Mediador Escolar — 30h</div>
                                <div class="course-item"><i class="fas fa-check"></i> Supervisão Pedagógica — 140h</div>
                                <div class="course-item"><i class="fas fa-check"></i> Libras — 120h</div>
                            </div>
                        </div>
                    </div>
                </div>

                <!-- 9. Operações & NRs -->
                <div class="glass-card rounded-xl overflow-hidden group">
                    <div class="p-6 cursor-pointer bg-white hover:bg-orange-50 transition" onclick="toggleCard(this)">
                        <div class="flex justify-between items-center">
                            <div class="flex items-center gap-3">
                                <span class="w-10 h-10 rounded-lg bg-orange-100 text-orange-600 flex items-center justify-center"><i class="fas fa-hard-hat"></i></span>
                                <h3 class="font-bold text-lg text-slate-800">Operações & NRs</h3>
                            </div>
                            <i class="fas fa-chevron-down text-slate-400 rotate-icon"></i>
                        </div>
                        <div class="accordion-content">
                            <div class="pt-4 space-y-1">
                                <div class="course-item"><i class="fas fa-check"></i> Pá-Carregadeira — 50h</div>
                                <div class="course-item"><i class="fas fa-check"></i> Ponte Rolante — 80h</div>
                                <div class="course-item"><i class="fas fa-check"></i> Empilhadeira — 60h</div>
                                <div class="course-item"><i class="fas fa-check"></i> Retroescavadeira — 80h</div>
                                <div class="course-item"><i class="fas fa-check"></i> Solda MIG/MAG — 70h</div>
                                <div class="course-item"><i class="fas fa-check"></i> Solda TIG — 80h</div>
                                <div class="course-item"><i class="fas fa-check"></i> NR-33 — 40h</div>
                                <div class="course-item"><i class="fas fa-check"></i> NR-34 — 40h</div>
                                <div class="course-item"><i class="fas fa-check"></i> NR-35 — 40h</div>
                            </div>
                        </div>
                    </div>
                </div>

                <!-- 10. Idiomas -->
                <div class="glass-card rounded-xl overflow-hidden group">
                    <div class="p-6 cursor-pointer bg-white hover:bg-indigo-50 transition" onclick="toggleCard(this)">
                        <div class="flex justify-between items-center">
                            <div class="flex items-center gap-3">
                                <span class="w-10 h-10 rounded-lg bg-indigo-100 text-indigo-500 flex items-center justify-center"><i class="fas fa-language"></i></span>
                                <h3 class="font-bold text-lg text-slate-800">Idiomas</h3>
                            </div>
                            <i class="fas fa-chevron-down text-slate-400 rotate-icon"></i>
                        </div>
                        <div class="accordion-content">
                            <div class="pt-4 space-y-1">
                                <div class="course-item"><i class="fas fa-check"></i> Inglês (Básico ao Avançado) — 150h</div>
                                <div class="course-item"><i class="fas fa-check"></i> Espanhol — 160h</div>
                                <div class="course-item"><i class="fas fa-check"></i> Libras — 120h</div>
                            </div>
                        </div>
                    </div>
                </div>

                <!-- 11. Preparatórios -->
                <div class="glass-card rounded-xl overflow-hidden group">
                    <div class="p-6 cursor-pointer bg-white hover:bg-emerald-50 transition" onclick="toggleCard(this)">
                        <div class="flex justify-between items-center">
                            <div class="flex items-center gap-3">
                                <span class="w-10 h-10 rounded-lg bg-emerald-100 text-emerald-600 flex items-center justify-center"><i class="fas fa-book-open"></i></span>
                                <h3 class="font-bold text-lg text-slate-800">Preparatórios</h3>
                            </div>
                            <i class="fas fa-chevron-down text-slate-400 rotate-icon"></i>
                        </div>
                        <div class="accordion-content">
                            <div class="pt-4 space-y-1">
                                <div class="course-item"><i class="fas fa-check"></i> Matemática para o ENEM — 45h</div>
                                <div class="course-item"><i class="fas fa-check"></i> Redação — 30h</div>
                                <div class="course-item"><i class="fas fa-check"></i> Português — 70h</div>
                                <div class="course-item"><i class="fas fa-check"></i> Matemática — 110h</div>
                                <div class="course-item"><i class="fas fa-check"></i> História — 80h</div>
                                <div class="course-item"><i class="fas fa-check"></i> Geografia — 70h</div>
                                <div class="course-item"><i class="fas fa-check"></i> Biologia — 40h</div>
                                <div class="course-item"><i class="fas fa-check"></i> Química — 55h</div>
                                <div class="course-item"><i class="fas fa-check"></i> Física — 45h</div>
                                <div class="course-item"><i class="fas fa-check"></i> Filosofia — 15h</div>
                                <div class="course-item"><i class="fas fa-check"></i> Sociologia — 20h</div>
                                <div class="course-item"><i class="fas fa-check"></i> Literatura — 35h</div>
                                <div class="course-item"><i class="fas fa-check"></i> Artes — 30h</div>
                                <div class="course-item"><i class="fas fa-check"></i> Educação Física — 25h</div>
                            </div>
                        </div>
                    </div>
                </div>

                <!-- 12. Outros -->
                <div class="glass-card rounded-xl overflow-hidden group">
                    <div class="p-6 cursor-pointer bg-white hover:bg-gray-50 transition" onclick="toggleCard(this)">
                        <div class="flex justify-between items-center">
                            <div class="flex items-center gap-3">
                                <span class="w-10 h-10 rounded-lg bg-gray-200 text-gray-600 flex items-center justify-center"><i class="fas fa-plus"></i></span>
                                <h3 class="font-bold text-lg text-slate-800">Outros</h3>
                            </div>
                            <i class="fas fa-chevron-down text-slate-400 rotate-icon"></i>
                        </div>
                        <div class="accordion-content">
                            <div class="pt-4 space-y-1">
                                <div class="course-item"><i class="fas fa-check"></i> TBO — 60h</div>
                                <div class="course-item"><i class="fas fa-check"></i> Teologia Histórica — 130h</div>
                            </div>
                        </div>
                    </div>
                </div>

            </div>
            
            <div class="mt-12 text-center">
                <a href="https://pay.hotmart.com/C104396234X" class="inline-flex items-center gap-2 px-10 py-4 btn-cta text-white rounded-xl font-bold text-xl transition shadow-lg transform hover:-translate-y-1">
                    <i class="fas fa-lock"></i> QUERO ME MATRICULAR AGORA
                </a>
                <p class="text-sm text-slate-400 mt-4">Vagas limitadas para essa promoção.</p>
            </div>
        </div>
    </section>

    <!-- Certificado (Autoridade e Legalidade) -->
    <section class="py-20 bg-white relative overflow-hidden">
        <div class="max-w-7xl mx-auto px-4">
            <div class="grid lg:grid-cols-2 gap-12 items-center">
                <!-- Imagem do Certificado -->
                <div class="relative group">
                    <div class="absolute -inset-1 bg-gradient-to-r from-blue-400 to-purple-500 rounded-lg blur opacity-30 group-hover:opacity-60 transition duration-1000"></div>
                    <div class="relative bg-white p-2 rounded-lg shadow-2xl transform rotate-1 hover:rotate-0 transition">
                        <img src="https://i.imgur.com/uG32k5o.jpeg" alt="Modelo de Certificado EvoluaUP" class="w-full rounded border border-gray-100">
                    </div>
                    <div class="absolute -bottom-5 -right-5 bg-yellow-400 text-blue-900 font-bold px-4 py-2 rounded-lg shadow-lg">
                        Válido em todo Brasil!
                    </div>
                </div>

                <!-- Texto Legal -->
                <div>
                    <h2 class="text-3xl md:text-4xl font-extrabold text-slate-900 mb-6">
                        Certificado com Amparo Legal <i class="fas fa-check-circle text-green-500 ml-2"></i>
                    </h2>
                    
                    <div class="bg-blue-50 p-6 rounded-xl border-l-4 border-brand-blue mb-8">
                        <p class="text-slate-700 text-sm leading-relaxed mb-4 text-justify">
                            Cursos livres são <strong>100% legais e reconhecidos no Brasil</strong>, regulamentados pelo <strong>Decreto nº 5.154/2004</strong> e pela <strong>Lei de Diretrizes e Bases da Educação (Lei nº 9.394/1996)</strong>.
                        </p>
                        <p class="text-slate-700 text-sm leading-relaxed text-justify">
                            Focados em capacitação profissional e atualização, não precisam de autorização ou reconhecimento do MEC, oferecendo liberdade na duração e formato, sendo válidos em todo o território nacional.
                        </p>
                    </div>

                    <div class="flex items-start gap-4 mb-8">
                        <div class="w-12 h-12 bg-yellow-100 rounded-full flex items-center justify-center text-yellow-600 flex-shrink-0">
                            <i class="fas fa-info"></i>
                        </div>
                        <div>
                            <h4 class="font-bold text-lg text-slate-800">Taxa de Emissão (Opcional)</h4>
                            <p class="text-slate-500 text-sm mt-1">
                                O curso é acessível apenas pelo valor do cadastro (R$ 29,90). Caso deseje emitir o certificado oficial ao final, há uma pequena taxa administrativa de <strong>R$ 30,00 por certificado</strong>.
                            </p>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Depoimentos (Prova Social) -->
    <section class="py-20 bg-slate-50">
        <div class="max-w-6xl mx-auto px-4">
            <h2 class="text-3xl font-bold text-center mb-12 text-slate-900">QUEM FEZ, APROVOU! 🌟</h2>
            <div class="grid md:grid-cols-3 gap-8">
                <!-- Relato 1 -->
                <div class="bg-white p-8 rounded-2xl shadow-sm border border-slate-100 relative">
                    <div class="text-yellow-400 text-sm mb-4"><i class="fas fa-star"></i><i class="fas fa-star"></i><i class="fas fa-star"></i><i class="fas fa-star"></i><i class="fas fa-star"></i></div>
                    <p class="text-slate-600 italic mb-6">"Estava desempregada há 8 meses. Fiz o curso de Atendente de Farmácia e em menos de 3 semanas consegui uma vaga. O certificado pesou muito!"</p>
                    <div class="flex items-center gap-3">
                        <div class="w-10 h-10 bg-purple-100 rounded-full flex items-center justify-center font-bold text-purple-600">J</div>
                        <div>
                            <h4 class="font-bold text-slate-900 text-sm">Júlia Mendes</h4>
                            <p class="text-xs text-slate-400">Farmácia</p>
                        </div>
                    </div>
                </div>
                <!-- Relato 2 -->
                <div class="bg-white p-8 rounded-2xl shadow-sm border border-slate-100 relative">
                    <div class="text-yellow-400 text-sm mb-4"><i class="fas fa-star"></i><i class="fas fa-star"></i><i class="fas fa-star"></i><i class="fas fa-star"></i><i class="fas fa-star"></i></div>
                    <p class="text-slate-600 italic mb-6">"O EvoluaUP me salvou nas horas complementares da faculdade. Além disso, aprendi Excel de verdade. O preço é surreal de barato."</p>
                    <div class="flex items-center gap-3">
                        <div class="w-10 h-10 bg-blue-100 rounded-full flex items-center justify-center font-bold text-brand-blue">R</div>
                        <div>
                            <h4 class="font-bold text-slate-900 text-sm">Ricardo Santos</h4>
                            <p class="text-xs text-slate-400">Excel Avançado</p>
                        </div>
                    </div>
                </div>
                <!-- Relato 3 -->
                <div class="bg-white p-8 rounded-2xl shadow-sm border border-slate-100 relative">
                    <div class="text-yellow-400 text-sm mb-4"><i class="fas fa-star"></i><i class="fas fa-star"></i><i class="fas fa-star"></i><i class="fas fa-star"></i><i class="fas fa-star"></i></div>
                    <p class="text-slate-600 italic mb-6">"Conteúdo prático. Já sou eletricista mas precisava da NR-10 e Solar. O certificado chegou certinho. Recomendo demais."</p>
                    <div class="flex items-center gap-3">
                        <div class="w-10 h-10 bg-green-100 rounded-full flex items-center justify-center font-bold text-green-600">M</div>
                        <div>
                            <h4 class="font-bold text-slate-900 text-sm">Marcos Paulo</h4>
                            <p class="text-xs text-slate-400">Elétrica</p>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Quem Somos (Storytelling Final) -->
    <section class="py-20 bg-white border-t border-slate-100">
        <div class="max-w-6xl mx-auto px-4">
            <div class="grid md:grid-cols-2 gap-12 items-center">
                <div class="order-2 md:order-1 bg-slate-50 p-8 rounded-3xl border border-slate-200">
                    <h2 class="text-2xl font-bold text-brand-blue mb-4">Sobre a EvoluaUP</h2>
                    <div class="space-y-4 text-slate-600 text-justify text-sm leading-relaxed">
                        <p>
                            <strong class="text-brand-blue">Evolua:</strong> Refere-se ao desenvolvimento pessoal e profissional, à busca constante por aprendizado e melhoria.
                        </p>
                        <p>
                            Somos uma plataforma de cursos online com foco em formação profissional e preparação para o futuro. 💼✨ Com mais de 10 anos de experiência e + de 110 cursos disponíveis.
                        </p>
                        <ul class="space-y-2 bg-white p-4 rounded-xl border border-slate-100 my-4">
                            <li class="flex items-start gap-3">
                                <span class="text-xl">📈</span>
                                <span><strong class="text-brand-blue">Evolua</strong> representa crescimento, aprendizado e evolução.</span>
                            </li>
                            <li class="flex items-start gap-3">
                                <span class="text-xl">⬆️</span>
                                <span><strong class="text-brand-dark">UP</strong> simboliza progresso, sucesso e transformação.</span>
                            </li>
                        </ul>
                        <p class="text-center font-medium text-brand-blue">
                            Juntos, EvoluaUp é sobre isso: ir além através do conhecimento.
                        </p>
                    </div>
                </div>
                
                <div class="order-1 md:order-2 text-center md:text-left">
                    <h3 class="text-4xl md:text-5xl font-black text-slate-900 mb-6">
                        O Próximo Nível do <br><span class="text-brand-blue">Seu Aprendizado!</span>
                    </h3>
                    <p class="text-slate-500 mb-8">
                        🎯 Aqui, você encontra cursos profissionalizantes, preparatórios e muito mais — tudo no seu ritmo, no seu tempo, do seu jeito.
                    </p>
                    <div class="flex gap-4 justify-center md:justify-start">
                        <div class="text-center px-4 py-2 border-l-4 border-red-500 bg-slate-50 rounded-r-lg">
                            <span class="block font-bold text-xl text-slate-900">+10 Anos</span>
                            <span class="text-xs text-slate-500">Experiência</span>
                        </div>
                        <div class="text-center px-4 py-2 border-l-4 border-yellow-400 bg-slate-50 rounded-r-lg">
                            <span class="block font-bold text-xl text-slate-900">+110</span>
                            <span class="text-xs text-slate-500">Cursos</span>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Footer / CTA Final -->
    <footer class="py-12 bg-slate-900 text-white">
        <div class="max-w-4xl mx-auto px-4 text-center">
            
            <div class="flex justify-center items-center gap-2 mb-8">
                <i class="fas fa-chart-line text-brand-blue text-3xl"></i>
                <span class="text-2xl font-black text-white">Evolua<span class="text-brand-blue">Up</span></span>
            </div>
            
            <div class="bg-gradient-to-br from-blue-600 to-blue-800 p-8 rounded-3xl shadow-2xl max-w-2xl mx-auto mb-12 transform hover:scale-105 transition duration-300">
                <h3 class="text-xl font-bold mb-4">Resumo da sua Oportunidade:</h3>
                <ul class="text-left space-y-2 mb-6 text-blue-100 text-sm">
                    <li class="flex items-center"><i class="fas fa-check text-yellow-400 mr-3"></i> Acesso Ilimitado a +110 Cursos</li>
                    <li class="flex items-center"><i class="fas fa-check text-yellow-400 mr-3"></i> 4 Anos de Acesso</li>
                    <li class="flex items-center"><i class="fas fa-check text-yellow-400 mr-3"></i> Suporte Pedagógico</li>
                </ul>
                <div class="text-center">
                    <p class="text-xs text-blue-200 mb-1">Taxa Única de Cadastro:</p>
                    <div class="text-4xl font-black text-white mb-6">R$ 29,90</div>
                    <a href="https://pay.hotmart.com/C104396234X" class="block w-full btn-cta py-4 rounded-xl font-bold text-white text-lg shadow-lg">
                        GARANTIR VAGA AGORA
                    </a>
                </div>
            </div>

            <p class="text-slate-500 text-xs">
                © 2024 EvoluaUP Cursos Online. Todos os direitos reservados. <br>
                Cursos livres autorizados pelo Decreto nº 5.154/2004.
            </p>
        </div>
    </footer>

    <script>
        function toggleCard(element) {
            const content = element.querySelector('.accordion-content');
            const icon = element.querySelector('.rotate-icon');
            const isOpen = element.classList.contains('accordion-open');
            
            // Fecha outros abertos (opcional, para focar na atenção)
            document.querySelectorAll('.accordion-open').forEach(opened => {
                if (opened !== element) {
                    opened.classList.remove('accordion-open');
                    opened.classList.remove('bg-blue-50');
                }
            });

            if (!isOpen) {
                element.classList.add('accordion-open');
                element.classList.add('bg-blue-50');
            } else {
                element.classList.remove('accordion-open');
                element.classList.remove('bg-blue-50');
            }
        }
    </script>
</body>
</html>
