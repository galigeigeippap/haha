
<!DOCTYPE html>
<html lang="zh-CN">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>清蓝水处理科技有限公司 - 专业泳池水处理解决方案</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0/css/all.min.css">
    <script>
        tailwind.config = {
            theme: {
                extend: {
                    colors: {
                        primary: '#0ea5e9',
                        secondary: '#06b6d4',
                        dark: '#0f172a',
                        darker: '#020617'
                    }
                }
            }
        }
    </script>
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700&display=swap');
        
        body {
            font-family: 'Inter', sans-serif;
            background-color: #0f172a;
            color: #e2e8f0;
        }
        
        .gradient-bg {
            background: linear-gradient(135deg, #0ea5e9 0%, #06b6d4 100%);
        }
        
        .card-hover:hover {
            transform: translateY(-5px);
            box-shadow: 0 20px 25px -5px rgba(0, 0, 0, 0.3), 0 10px 10px -5px rgba(0, 0, 0, 0.2);
        }
        
        .section-bg {
            background: radial-gradient(circle at top right, rgba(6, 182, 212, 0.1) 0%, transparent 30%),
                        radial-gradient(circle at bottom left, rgba(14, 165, 233, 0.1) 0%, transparent 30%);
        }
        
        .timeline-item::before {
            content: '';
            position: absolute;
            left: -18px;
            top: 8px;
            width: 12px;
            height: 12px;
            border-radius: 50%;
            background: #0ea5e9;
            border: 3px solid #0f172a;
        }
        
        .timeline-item:not(:last-child)::after {
            content: '';
            position: absolute;
            left: -15px;
            top: 25px;
            width: 2px;
            height: calc(100% + 20px);
            background: #0ea5e9;
        }
        
        .glow-effect {
            box-shadow: 0 0 15px rgba(14, 165, 233, 0.5);
        }
        
        .parallax-bg {
            background-attachment: fixed;
            background-position: center;
            background-repeat: no-repeat;
            background-size: cover;
        }
    </style>
</head>
<body class="bg-slate-900 text-slate-100">
    <!-- 导航栏 -->
    <nav class="bg-slate-900/90 backdrop-blur-sm border-b border-slate-800 sticky top-0 z-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="flex justify-between h-16 items-center">
                <div class="flex items-center space-x-2">
                    <div class="w-10 h-10 rounded-lg gradient-bg flex items-center justify-center">
                        <i class="fas fa-water text-white text-xl"></i>
                    </div>
                    <span class="text-xl font-bold bg-clip-text text-transparent gradient-bg">清蓝水处理</span>
                </div>
                <div class="hidden md:flex space-x-8">
                    <a href="#about" class="hover:text-cyan-400 transition duration-300">公司简介</a>
                    <a href="#culture" class="hover:text-cyan-400 transition duration-300">企业文化</a>
                    <a href="#qualifications" class="hover:text-cyan-400 transition duration-300">企业资质</a>
                    <a href="#history" class="hover:text-cyan-400 transition duration-300">发展历程</a>
                    <a href="#brand" class="hover:text-cyan-400 transition duration-300">品牌介绍</a>
                    <a href="#products" class="hover:text-cyan-400 transition duration-300">产品中心</a>
                    <a href="#cases" class="hover:text-cyan-400 transition duration-300">经典案例</a>
                </div>
                <button class="md:hidden text-slate-300">
                    <i class="fas fa-bars text-2xl"></i>
                </button>
            </div>
        </div>
    </nav>

    <!-- 首屏大图 -->
    <section class="relative h-screen flex items-center justify-center overflow-hidden">
        <div class="absolute inset-0 bg-gradient-to-br from-slate-900 via-slate-900/80 to-slate-900 z-10"></div>
        <div class="absolute inset-0 parallax-bg" style="background-image: url('https://picsum.photos/id/96/1920/1080?grayscale');"></div>
        <div class="relative z-20 text-center px-4 max-w-4xl">
            <h1 class="text-4xl md:text-6xl font-bold mb-6 leading-tight">
                专业泳池水处理<span class="block gradient-bg bg-clip-text text-transparent">解决方案提供商</span>
            </h1>
            <p class="text-xl md:text-2xl text-slate-300 mb-10 max-w-3xl mx-auto leading-relaxed">
                专注研发高效环保型泳池消毒设备及配套服务，为全球客户提供安全可靠的水质管理方案
            </p>
            <div class="flex flex-col sm:flex-row gap-4 justify-center">
                <a href="#contact" class="px-8 py-4 bg-gradient-to-r from-cyan-500 to-teal-500 rounded-lg font-semibold hover:from-cyan-600 hover:to-teal-600 transition-all duration-300 transform hover:-translate-y-1 shadow-lg glow-effect">
                    立即咨询
                </a>
                <a href="#products" class="px-8 py-4 bg-slate-800/50 border border-slate-700 rounded-lg font-semibold hover:bg-slate-700/50 transition-all duration-300">
                    了解产品
                </a>
            </div>
        </div>
        <div class="absolute bottom-8 left-1/2 transform -translate-x-1/2 animate-bounce">
            <i class="fas fa-chevron-down text-cyan-400 text-2xl"></i>
        </div>
    </section>

    <!-- 公司简介 -->
    <section id="about" class="py-20 section-bg">
        <div class="container mx-auto px-4">
            <div class="text-center mb-16">
                <h2 class="text-3xl md:text-4xl font-bold mb-4">关于我们</h2>
                <div class="w-24 h-1 bg-gradient-to-r from-cyan-500 to-teal-500 mx-auto rounded-full"></div>
            </div>
            <div class="grid grid-cols-1 lg:grid-cols-2 gap-12 items-center">
                <div class="space-y-6">
                    <h3 class="text-2xl font-bold gradient-bg bg-clip-text text-transparent">清蓝水处理科技有限公司</h3>
                    <p class="text-lg text-slate-300 leading-relaxed">
                        我们是一家专注于游泳池水质管理系统的高新技术企业，致力于提供安全高效的泳池清洁与维护方案。凭借多年的行业经验和技术积累，已成为国内领先的泳池水处理解决方案提供商。
                    </p>
                    <ul class="space-y-4">
                        <li class="flex items-start">
                            <i class="fas fa-check-circle text-cyan-500 mt-1 mr-3"></i>
                            <span>自主研发生产各类泳池专用化学品</span>
                        </li>
                        <li class="flex items-start">
                            <i class="fas fa-check-circle text-cyan-500 mt-1 mr-3"></i>
                            <span>配备先进检测工具保障出水达标排放</span>
                        </li>
                        <li class="flex items-start">
                            <i class="fas fa-check-circle text-cyan-500 mt-1 mr-3"></i>
                            <span>拥有多年行业经验的专业技术服务团队</span>
                        </li>
                    </ul>
                </div>
                <div class="rounded-2xl overflow-hidden shadow-2xl">
                    <img src="https://picsum.photos/id/1074/600/400" alt="实验室技术人员正在分析水质样本照片" class="w-full h-auto object-cover">
                </div>
            </div>
        </div>
    </section>

    <!-- 企业文化 -->
    <section id="culture" class="py-20 bg-slate-800/50">
        <div class="container mx-auto px-4">
            <div class="text-center mb-16">
                <h2 class="text-3xl md:text-4xl font-bold mb-4">我们的文化</h2>
                <div class="w-24 h-1 bg-gradient-to-r from-cyan-500 to-teal-500 mx-auto rounded-full"></div>
            </div>
            <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
                <div class="bg-slate-800/80 p-8 rounded-2xl card-hover transition-all duration-300 border border-slate-700">
                    <div class="w-16 h-16 rounded-xl gradient-bg flex items-center justify-center mb-6">
                        <i class="fa-solid fa-lightbulb text-2xl text-white"></i>
                    </div>
                    <h3 class="text-xl font-bold mb-4">创新引领未来</h3>
                    <p class="text-slate-400">持续投入科研力量推动技术创新升级，不断推出符合市场需求的新产品</p>
                </div>
                <div class="bg-slate-800/80 p-8 rounded-2xl card-hover transition-all duration-300 border border-slate-700">
                    <div class="w-16 h-16 rounded-xl gradient-bg flex items-center justify-center mb-6">
                        <i class="fa-solid fa-shield-halved text-2xl text-white"></i>
                    </div>
                    <h3 class="text-xl font-bold mb-4">品质赢得信赖</h3>
                    <p class="text-slate-400">严格执行ISO质量管理标准确保产品质量稳定可靠，为客户提供优质服务</p>
                </div>
                <div class="bg-slate-800/80 p-8 rounded-2xl card-hover transition-all duration-300 border border-slate-700">
                    <div class="w-16 h-16 rounded-xl gradient-bg flex items-center justify-center mb-6">
                        <i class="fa-solid fa-handshake-angle text-2xl text-white"></i>
                    </div>
                    <h3 class="text-xl font-bold mb-4">客户至上理念</h3>
                    <p class="text-slate-400">倾听客户需求打造个性化定制服务体系，建立长期合作伙伴关系</p>
                </div>
            </div>
        </div>
    </section>

    <!-- 企业资质 -->
    <section id="qualifications" class="py-20 section-bg">
        <div class="container mx-auto px-4">
            <div class="text-center mb-16">
                <h2 class="text-3xl md:text-4xl font-bold mb-4">权威认证荣誉</h2>
                <div class="w-24 h-1 bg-gradient-to-r from-cyan-500 to-teal-500 mx-auto rounded-full"></div>
            </div>
            <div class="grid grid-cols-2 md:grid-cols-4 gap-6">
                <div class="bg-slate-800/80 p-6 rounded-xl border border-slate-700 text-center card-hover transition-all duration-300">
                    <div class="w-16 h-16 mx-auto mb-4 rounded-lg bg-gradient-to-br from-cyan-500 to-teal-500 flex items-center justify-center">
                        <i class="fas fa-certificate text-white text-2xl"></i>
                    </div>
                    <h3 class="font-semibold">ISO9001认证</h3>
                    <p class="text-sm text-slate-400 mt-2">质量管理体系</p>
                </div>
                <div class="bg-slate-800/80 p-6 rounded-xl border border-slate-700 text-center card-hover transition-all duration-300">
                    <div class="w-16 h-16 mx-auto mb-4 rounded-lg bg-gradient-to-br from-cyan-500 to-teal-500 flex items-center justify-center">
                        <i class="fas fa-flask text-white text-2xl"></i>
                    </div>
                    <h3 class="font-semibold">卫生许可</h3>
                    <p class="text-sm text-slate-400 mt-2">国家级批件</p>
                </div>
                <div class="bg-slate-800/80 p-6 rounded-xl border border-slate-700 text-center card-hover transition-all duration-300">
                    <div class="w-16 h-16 mx-auto mb-4 rounded-lg bg-gradient-to-br from-cyan-500 to-teal-500 flex items-center justify-center">
                        <i class="fas fa-globe text-white text-2xl"></i>
                    </div>
                    <h3 class="font-semibold">CE认证</h3>
                    <p class="text-sm text-slate-400 mt-2">欧盟出口合格</p>
                </div>
                <div class="bg-slate-800/80 p-6 rounded-xl border border-slate-700 text-center card-hover transition-all duration-300">
                    <div class="w-16 h-16 mx-auto mb-4 rounded-lg bg-gradient-to-br from-cyan-500 to-teal-500 flex items-center justify-center">
                        <i class="fas fa-trophy text-white text-2xl"></i>
                    </div>
                    <h3 class="font-semibold">AAA信用</h3>
                    <p class="text-sm text-slate-400 mt-2">信用评级单位</p>
                </div>
            </div>
        </div>
    </section>

    <!-- 发展历程 -->
    <section id="history" class="py-20 bg-slate-800/50">
        <div class="container mx-auto px-4">
            <div class="text-center mb-16">
                <h2 class="text-3xl md:text-4xl font-bold mb-4">成长足迹</h2>
                <div class="w-24 h-1 bg-gradient-to-r from-cyan-500 to-teal-500 mx-auto rounded-full"></div>
            </div>
            <div class="max-w-4xl mx-auto">
                <div class="relative">
                    <div class="absolute left-4 top-0 bottom-0 w-0.5 bg-cyan-500/30"></div>
                    <div class="space-y-12 pl-12">
                        <div class="relative timeline-item">
                            <div class="absolute -left-16 top-0 w-12 h-12 rounded-full gradient-bg flex items-center justify-center">
                                <i class="fas fa-calendar-days text-white"></i>
                            </div>
                            <div class="bg-slate-800/80 p-6 rounded-2xl border border-slate-700">
                                <time class="text-cyan-400 font-semibold">2010年</time>
                                <h3 class="text-xl font-bold mt-2 mb-3">初创阶段奠定基础</h3>
                                <p class="text-slate-400">组建核心技术团队并建立首个研发中心，为后续发展打下坚实基础</p>
                            </div>
                        </div>
                        <div class="relative timeline-item">
                            <div class="absolute -left-16 top-0 w-12 h-12 rounded-full gradient-bg flex items-center justify-center">
                                <i class="fas fa-flask-vial text-white"></i>
                            </div>
                            <div class="bg-slate-800/80 p-6 rounded-2xl border border-slate-700">
                                <time class="text-cyan-400 font-semibold">2014年</time>
                                <h3 class="text-xl font-bold mt-2 mb-3">产品研发取得突破进展</h3>
                                <p class="text-slate-400">发布首款适用于中小型泳池使用的智能投加系统，获得市场认可</p>
                            </div>
                        </div>
                       
