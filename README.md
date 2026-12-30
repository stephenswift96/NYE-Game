# NYE-Game
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>NYE '26: Don't Get Got</title>
    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Google Fonts: Inter -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet">
    <!-- Lucide Icons -->
    <script src="https://unpkg.com/lucide@latest"></script>
    <script>
        tailwind.config = {
            theme: {
                extend: {
                    fontFamily: {
                        sans: ['Inter', 'sans-serif'],
                    },
                    colors: {
                        midnight: {
                            950: '#070B14',
                            900: '#0C1222',
                            800: '#151E35',
                            700: '#1F2B49',
                        },
                        champagne: {
                            300: '#F3E3B3',
                            400: '#E8CC7D',
                            500: '#D4AF37',
                            600: '#B59224',
                        },
                    },
                    boxShadow: {
                        'gold-glow': '0 0 25px rgba(212, 175, 55, 0.25)',
                        'emerald-glow': '0 0 20px rgba(16, 185, 129, 0.2)',
                    }
                }
            }
        }
    </script>
    <style>
        body {
            background-color: #070B14;
            background-image:
                radial-gradient(circle at 15% 10%, rgba(212, 175, 55, 0.08) 0%, transparent 40%),
                radial-gradient(circle at 85% 90%, rgba(16, 185, 129, 0.06) 0%, transparent 40%);
            color: #F8FAFC;
            -webkit-tap-highlight-color: transparent;
        }
        /* Smooth privacy blur transition */
        .privacy-blur {
            filter: blur(18px);
            user-select: none;
            pointer-events: none;
            opacity: 0.4;
        }
        /* Subtle card entrance */
        @keyframes fadeSlideUp {
            from {
                opacity: 0;
                transform: translateY(12px);
            }
            to {
                opacity: 1;
                transform: translateY(0);
            }
        }
        .animate-card {
            animation: fadeSlideUp 0.35s ease-out forwards;
        }
        .card-delay-1 { animation-delay: 0.05s; opacity: 0; }
        .card-delay-2 { animation-delay: 0.12s; opacity: 0; }
        .card-delay-3 { animation-delay: 0.19s; opacity: 0; }

        /* Hide scrollbars nicely */
        ::-webkit-scrollbar {
            width: 6px;
        }
        ::-webkit-scrollbar-track {
            background: #0C1222;
        }
        ::-webkit-scrollbar-thumb {
            background: #1F2B49;
            border-radius: 3px;
        }
    </style>
</head>
<body class="min-h-screen flex flex-col justify-between antialiased selection:bg-champagne-500/30 selection:text-champagne-300">

    <!-- Confetti Canvas (for 2/3 Winner Celebration) -->
    <canvas id="confetti-canvas" class="fixed inset-0 pointer-events-none z-50 w-full h-full hidden"></canvas>

    <!-- Main App Container -->
    <div class="w-full max-w-md mx-auto px-4 py-6 flex-1 flex flex-col">

        <!-- ==================== ENTRY SCREEN ==================== -->
        <section id="