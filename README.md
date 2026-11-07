<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=5.0" />
<meta name="theme-color" content="#310b7d" />
<meta name="description" content="VULP+ Estudos — Plataforma inteligente de organização, planejamento e acompanhamento de estudos para concursos públicos. Sua aprovação merece estratégia." />
<title>VULP+ Estudos · Sua aprovação merece estratégia</title>
<link rel="icon" type="image/png" href="https://res.cloudinary.com/dk8ta3dfy/image/upload/v1794088226/Mascote_estudantil_Vulpm_is_em_destaque_fvb5hb.png" />
<link rel="preconnect" href="https://fonts.googleapis.com" />
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
<link href="https://fonts.googleapis.com/css2?family=Inter:opsz,wght@14..32,400;14..32,500;14..32,600;14..32,700;14..32,800;14..32,900&display=swap" rel="stylesheet" />
<link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.0/css/all.min.css" />
<script src="https://cdn.jsdelivr.net/npm/chart.js@4.4.1/dist/chart.umd.min.js"></script>
<script src="https://cdnjs.cloudflare.com/ajax/libs/pdf.js/2.16.105/pdf.min.js"></script>
<script src="https://cdn.jsdelivr.net/npm/@supabase/supabase-js@2"></script>

<style>
/* ============================================================
   PLATAFORMA — tokens, layout, componentes internos
   ============================================================ */
*,*::before,*::after{margin:0;padding:0;box-sizing:border-box}
:root{
--sidebar-w:260px;--header-h:64px;--bottom-nav-h:64px;
--radius-sm:8px;--radius-md:12px;--radius-lg:16px;--radius-pill:999px;
--transition:all .2s cubic-bezier(.4,0,.2,1);
--purple-deep:#310b7d;--purple-deep-2:#1a0547;--purple-main:#4b3fa2;
--violet:#8c52ff;--violet-hover:#7a3fee;
--lime:#e6fc62;--lime-dark:#c8d943;--lime-soft:#ddf578;
--bg-body:#fafafa;--bg-card:#ffffff;--bg-card-hover:#f8f9fb;--bg-sidebar:#310b7d;--bg-header:rgba(255,255,255,.92);
--border-light:#eceef2;--border-medium:#e2e5eb;
--text-primary:#1a1d23;--text-secondary:#5a6270;--text-muted:#8b93a1;--text-inverse:#fff;
--text-dark:#292633;
--accent:#8c52ff;--accent-hover:#7a3fee;--accent-light:rgba(140,82,255,.09);--accent-lighter:rgba(140,82,255,.04);
--lime-light:rgba(230,252,98,.18);
--success:#16a34a;--success-light:rgba(22,163,74,.09);
--danger:#dc2626;--danger-light:rgba(220,38,38,.09);
--warning:#d97706;--warning-light:rgba(217,119,6,.09);
--info:#6354c9;--info-light:rgba(99,84,201,.08);
--shadow-xs:0 1px 2px rgba(49,11,125,.04);
--shadow-sm:0 1px 3px rgba(49,11,125,.06),0 1px 2px rgba(16,24,40,.03);
--shadow-md:0 4px 14px rgba(49,11,125,.09);
--shadow-lg:0 12px 32px rgba(49,11,125,.13);
--shadow-xl:0 24px 48px rgba(49,11,125,.18);
--shadow-focus:0 0 0 3px rgba(140,82,255,.22);
--gradient-primary:linear-gradient(135deg,#8c52ff,#6f3ae0);
--gradient-lime:linear-gradient(135deg,#e6fc62,#c8d943);
--gradient-success:linear-gradient(135deg,#16a34a,#22c55e);
--gradient-danger:linear-gradient(135deg,#dc2626,#ef4444);
--ultra-ease:cubic-bezier(.22,.61,.36,1);
--ultra-ease-out:cubic-bezier(.16,1,.3,1);
}
body.dark{
--bg-body:#0f1117;--bg-card:#171a21;--bg-card-hover:#1e222b;--bg-sidebar:#1a0547;--bg-header:rgba(20,23,32,.92);
--border-light:#262b36;--border-medium:#333a48;
--text-primary:#eef1f6;--text-secondary:#b0b8c4;--text-muted:#7d8798;
--accent:#a07fff;--accent-hover:#b599ff;--accent-light:rgba(160,127,255,.15);--accent-lighter:rgba(160,127,255,.06);
--info:#9d8ff0;--info-light:rgba(157,143,240,.12);
--shadow-xs:0 1px 2px rgba(0,0,0,.25);--shadow-sm:0 1px 3px rgba(0,0,0,.35);
--shadow-md:0 4px 12px rgba(0,0,0,.4);--shadow-lg:0 12px 32px rgba(0,0,0,.5);--shadow-xl:0 24px 48px rgba(0,0,0,.6);
}
html{font-size:16px;scroll-behavior:smooth;-webkit-text-size-adjust:100%}
body{font-family:'Inter',-apple-system,BlinkMacSystemFont,'Segoe UI',sans-serif;background:var(--bg-body);color:var(--text-primary);min-height:100vh;overflow-x:hidden;transition:background .3s,color .3s;-webkit-font-smoothing:antialiased;line-height:1.5}
a{color:var(--accent);text-decoration:none}
button{font-family:inherit;cursor:pointer}
::-webkit-scrollbar{width:8px;height:8px}
::-webkit-scrollbar-track{background:transparent}
::-webkit-scrollbar-thumb{background:var(--border-medium);border-radius:10px}
::-webkit-scrollbar-thumb:hover{background:var(--text-muted)}
.hidden{display:none!important}
img{max-width:100%;display:block}

/* ===== LANDING MODE (guards) ===== */
body.landing-mode{background:#fff;color:var(--text-dark);line-height:1.6;overflow-x:hidden}
body.landing-mode a{color:inherit;text-decoration:none}
body.landing-mode button{font-family:inherit;cursor:pointer;border:none;background:none;color:inherit}
body.landing-mode #appContainer{display:none!important}

/* ===== LOGIN OVERLAY ===== */
.login-overlay{position:fixed;inset:0;z-index:10000;display:flex;background:#0a0418;overflow:hidden}
.login-overlay.hidden{display:none!important}
.login-shell{display:flex;width:100%;height:100%}
.login-left{width:38%;min-width:400px;max-width:540px;background:radial-gradient(circle at 30% 15%,rgba(140,82,255,.32),transparent 55%),radial-gradient(circle at 75% 85%,rgba(230,252,98,.08),transparent 50%),linear-gradient(165deg,#310b7d 0%,#1a0547 100%);color:#fff;display:flex;flex-direction:column;align-items:center;justify-content:center;text-align:center;padding:40px 52px 28px;position:relative;overflow:hidden;flex-shrink:0}
.login-left::before{content:'';position:absolute;top:-140px;right:-120px;width:360px;height:360px;border-radius:50%;background:radial-gradient(circle,rgba(140,82,255,.42) 0%,transparent 68%);pointer-events:none}
.login-left::after{content:'';position:absolute;bottom:-160px;left:-100px;width:320px;height:320px;border-radius:50%;background:radial-gradient(circle,rgba(230,252,98,.14) 0%,transparent 70%);pointer-events:none}
.login-brand{position:relative;z-index:1;margin:0 auto 20px;display:flex;justify-content:center;align-items:center;width:100%}
.login-brand img{max-width:180px;max-height:100px;width:auto;height:auto;object-fit:contain;display:block;filter:drop-shadow(0 10px 28px rgba(0,0,0,.5)) drop-shadow(0 0 20px rgba(140,82,255,.25))}
.login-form-wrap{display:flex;flex-direction:column;position:relative;z-index:1;max-width:380px;width:100%;margin:0 auto;align-items:stretch}
.login-form-header{margin-bottom:20px;text-align:center}
.login-title{font-size:1.5rem;font-weight:800;letter-spacing:-.6px;line-height:1.2;margin-bottom:6px;background:linear-gradient(135deg,#ffffff,#d9c8ff);-webkit-background-clip:text;background-clip:text;-webkit-text-fill-color:transparent}
.login-subtitle{font-size:.85rem;color:rgba(255,255,255,.65);line-height:1.5;text-align:center}
.login-tabs{display:flex;gap:6px;margin-bottom:18px;background:rgba(255,255,255,.06);padding:5px;border-radius:10px}
.login-tab{flex:1;padding:9px;border:none;border-radius:7px;background:transparent;color:rgba(255,255,255,.7);font-weight:700;font-size:.82rem;cursor:pointer;font-family:inherit;transition:all .2s}
.login-tab.active{background:linear-gradient(135deg,#8c52ff,#6f3ae0);color:#fff;box-shadow:0 3px 10px rgba(140,82,255,.4)}
.login-field{margin-bottom:14px;text-align:left}
.login-field label{display:block;font-size:.7rem;font-weight:600;text-transform:uppercase;letter-spacing:.9px;color:rgba(255,255,255,.72);margin-bottom:6px}
.login-input-wrap{position:relative;display:flex;align-items:center}
.login-input-icon{position:absolute;left:14px;color:rgba(255,255,255,.55);font-size:.85rem;pointer-events:none;transition:color .2s}
.login-input-wrap input{width:100%;padding:12px 44px 12px 40px;background:rgba(255,255,255,.05);border:1.5px solid rgba(255,255,255,.16);border-radius:10px;color:#fff;font-size:.9rem;font-family:inherit;outline:none;transition:all .25s;appearance:none}
.login-input-wrap input::placeholder{color:rgba(255,255,255,.4)}
.login-input-wrap input:focus{border-color:var(--lime);background:rgba(255,255,255,.12);box-shadow:0 0 0 3px rgba(230,252,98,.15)}
.login-input-wrap:focus-within .login-input-icon{color:var(--lime)}
.toggle-pass{position:absolute;right:10px;background:transparent;border:none;color:rgba(255,255,255,.55);font-size:.85rem;padding:6px;cursor:pointer;display:flex;align-items:center;justify-content:center;border-radius:6px;transition:all .2s}
.toggle-pass:hover{color:var(--lime);background:rgba(255,255,255,.08)}
.login-error{display:none;padding:10px 14px;background:rgba(220,38,38,.18);color:#fecaca;border-radius:10px;font-size:.83rem;font-weight:500;line-height:1.45;margin-bottom:14px;border-left:3px solid #ef4444;text-align:left}
.login-error.show{display:block;animation:loginSlideDown .3s ease}
@keyframes loginSlideDown{from{opacity:0;transform:translateY(-6px)}to{opacity:1;transform:translateY(0)}}
.btn-login{width:100%;padding:14px 22px;background:linear-gradient(135deg,#8c52ff 0%,#6f3ae0 60%,#5b2bd0 100%);color:#fff;border:none;border-radius:10px;font-size:.95rem;font-weight:700;letter-spacing:.4px;cursor:pointer;transition:all .25s;font-family:inherit;display:flex;align-items:center;justify-content:center;gap:10px;margin-top:8px;box-shadow:0 8px 28px rgba(140,82,255,.45);position:relative;overflow:hidden}
.btn-login:hover:not(:disabled){transform:translateY(-1px);box-shadow:0 14px 36px rgba(140,82,255,.6)}
.btn-login:disabled{opacity:.7;cursor:not-allowed;transform:none}
.login-back{margin-top:18px;text-align:center;font-size:.8rem;display:flex;flex-direction:column;gap:8px;align-items:center}
.login-back button{background:none;border:none;color:rgba(255,255,255,.62);font-weight:500;cursor:pointer;font-family:inherit;font-size:.8rem;display:inline-flex;align-items:center;gap:6px;transition:color .2s}
.login-back button:hover{color:var(--lime)}
.login-left-footer{margin-top:20px;font-size:.72rem;color:rgba(255,255,255,.42);position:relative;z-index:1;text-align:center;align-self:center}
.login-right{flex:1;position:relative;overflow:hidden;background-image:url('https://res.cloudinary.com/dk8ta3dfy/image/upload/v1792582323/Espa%C3%A7o_de_Estudos_Neon_e_Motivacional_1_xqzlpe.png');background-size:cover;background-position:center;background-repeat:no-repeat}
.login-right-overlay{position:absolute;inset:0;background:linear-gradient(135deg,rgba(49,11,125,.78) 0%,rgba(49,11,125,.6) 40%,rgba(140,82,255,.55) 100%);pointer-events:none}
@media (max-width:900px){
.login-shell{flex-direction:column}
.login-left{width:100%;min-width:0;max-width:none;flex:1;background:linear-gradient(160deg,rgba(49,11,125,.93) 0%,rgba(26,5,71,.97) 100%),url('https://res.cloudinary.com/dk8ta3dfy/image/upload/v1792582323/Espa%C3%A7o_de_Estudos_Neon_e_Motivacional_1_xqzlpe.png');background-size:cover;background-position:center;padding:32px 26px 24px}
.login-right{display:none}
}

/* ===== SPLASH ===== */
.splash-overlay{position:fixed;inset:0;background:radial-gradient(circle at 50% 40%,rgba(140,82,255,.08),transparent 60%),#fafafa;z-index:9999;display:flex;align-items:center;justify-content:center;transition:opacity .4s ease}
body.dark .splash-overlay{background:radial-gradient(circle at 50% 40%,rgba(140,82,255,.12),transparent 60%),#0f1117}
.splash-overlay.hidden{opacity:0;pointer-events:none;display:none}
.splash-content{text-align:center;padding:20px;display:flex;flex-direction:column;align-items:center}
.splash-logo{margin-bottom:28px}
.splash-logo-img{max-width:260px;width:78%;height:auto;object-fit:contain;display:block;margin:0 auto;filter:drop-shadow(0 10px 28px rgba(49,11,125,.22))}
.splash-spinner{width:28px;height:28px;border:2.5px solid var(--border-light);border-top-color:var(--accent);border-radius:50%;margin:0 auto 18px;animation:spin .9s linear infinite}
.splash-message{font-size:.85rem;color:var(--text-muted)}
@keyframes spin{to{transform:rotate(360deg)}}

/* ===== WELCOME ===== */
.welcome-overlay{position:fixed;inset:0;background:rgba(15,23,42,.6);backdrop-filter:blur(8px);z-index:10001;display:flex;align-items:center;justify-content:center;padding:20px;animation:fadeIn .3s ease}
.welcome-overlay.hidden{display:none!important}
.welcome-card{background:var(--bg-card);border:1px solid var(--border-light);border-radius:var(--radius-lg);max-width:440px;width:100%;padding:34px 30px;box-shadow:0 24px 56px rgba(49,11,125,.3);text-align:center;position:relative;overflow:hidden;animation:modalIn .4s cubic-bezier(.4,0,.2,1)}
.welcome-card::before{content:'';position:absolute;top:0;left:0;right:0;height:4px;background:linear-gradient(90deg,var(--accent),var(--lime),var(--accent));background-size:200% 100%;animation:ultraHeroBar 6s linear infinite}
.welcome-char{max-height:150px;width:auto;margin:0 auto 16px;display:block;animation:floatY 3s ease-in-out infinite}
@keyframes floatY{0%,100%{transform:translateY(0)}50%{transform:translateY(-8px)}}
.welcome-title{font-size:1.3rem;font-weight:800;letter-spacing:-.4px;line-height:1.25;margin-bottom:10px;background:linear-gradient(135deg,var(--accent),var(--purple-deep));-webkit-background-clip:text;background-clip:text;-webkit-text-fill-color:transparent}
.welcome-message{font-size:1.02rem;font-weight:600;line-height:1.5;color:var(--text-primary);margin-bottom:14px}
.welcome-sub{font-size:.88rem;color:var(--text-secondary);line-height:1.6;margin-bottom:22px;background:var(--accent-lighter);padding:12px 16px;border-radius:10px;border-left:3px solid var(--accent);text-align:left}
.welcome-sub strong{color:var(--accent);font-weight:700}
.welcome-btn{padding:12px 28px;background:linear-gradient(135deg,#8c52ff,#6f3ae0);color:#fff;border:none;border-radius:var(--radius-md);font-size:.9rem;font-weight:700;cursor:pointer;transition:var(--transition);font-family:inherit;box-shadow:0 4px 14px rgba(140,82,255,.3);display:inline-flex;align-items:center;gap:8px}
.welcome-btn:hover{transform:translateY(-2px);box-shadow:0 6px 20px rgba(140,82,255,.4)}

/* ===== LOADING ===== */
.vulp-loading-overlay{position:fixed;inset:0;z-index:9998;display:none;align-items:center;justify-content:center;background:radial-gradient(circle at 50% 45%,rgba(140,82,255,.18) 0%,transparent 55%),radial-gradient(circle at 80% 20%,rgba(230,252,98,.08) 0%,transparent 50%),rgba(10,4,24,.72);backdrop-filter:blur(14px) saturate(120%);opacity:0;pointer-events:none;transition:opacity .5s var(--ultra-ease)}
.vulp-loading-overlay.visible{display:flex;opacity:1;pointer-events:auto}
.vulp-loading-card{position:relative;display:flex;flex-direction:column;align-items:center;gap:22px;padding:38px 46px 34px;background:linear-gradient(160deg,rgba(49,11,125,.92),rgba(26,5,71,.96));border:1px solid rgba(140,82,255,.35);border-radius:22px;box-shadow:0 32px 80px rgba(0,0,0,.55),0 0 0 1px rgba(255,255,255,.04) inset,0 0 60px rgba(140,82,255,.22);min-width:280px;overflow:hidden;transform:translateY(8px) scale(.98);transition:transform .55s var(--ultra-ease-out),opacity .5s;opacity:0}
.vulp-loading-overlay.visible .vulp-loading-card{transform:translateY(0) scale(1);opacity:1}
.vulp-loading-ring{position:relative;width:88px;height:88px;display:flex;align-items:center;justify-content:center}
.vulp-loading-ring svg{width:88px;height:88px;transform:rotate(-90deg);filter:drop-shadow(0 0 12px rgba(140,82,255,.6))}
.vulp-loading-ring .track{stroke:rgba(140,82,255,.14);stroke-width:4;fill:none}
.vulp-loading-ring .arc{stroke:url(#vulpArcGrad);stroke-width:4;fill:none;stroke-linecap:round;stroke-dasharray:200;stroke-dashoffset:200;animation:ultraArc 1.6s var(--ultra-ease) infinite}
@keyframes ultraArc{0%{stroke-dashoffset:200}45%{stroke-dashoffset:40}100%{stroke-dashoffset:-120}}
.vulp-loading-icon{position:absolute;inset:0;display:flex;align-items:center;justify-content:center;color:var(--lime);font-size:1.15rem;animation:ultraIconFloat 2.2s ease-in-out infinite}
@keyframes ultraIconFloat{0%,100%{transform:translateY(0);opacity:.85}50%{transform:translateY(-3px);opacity:1}}
.vulp-loading-text{font-size:.92rem;font-weight:600;color:rgba(255,255,255,.92);letter-spacing:.02em;text-align:center;min-height:1.4em}
.vulp-loading-bar{width:180px;height:3px;background:rgba(255,255,255,.08);border-radius:999px;overflow:hidden;position:relative}
.vulp-loading-bar span{position:absolute;inset:0;background:linear-gradient(90deg,transparent,var(--violet),var(--lime),var(--violet),transparent);background-size:200% 100%;animation:ultraBarSlide 1.6s linear infinite;border-radius:999px}
@keyframes ultraBarSlide{0%{background-position:200% 0}100%{background-position:-200% 0}}
.vulp-loading-sub{font-size:.72rem;color:rgba(255,255,255,.5);letter-spacing:.06em;text-transform:uppercase;font-weight:600;margin-top:-8px}

/* ============================================================
   SIDEBAR — NOVA ARQUITETURA
   ============================================================ */
.app-container{min-height:100vh;position:relative}
.sidebar{position:fixed;top:0;left:0;width:260px;height:100vh;height:100dvh;background:radial-gradient(circle at 20% 0%,rgba(140,82,255,.22),transparent 55%),linear-gradient(180deg,#310b7d 0%,#1a0547 100%);box-shadow:4px 0 24px rgba(49,11,125,.3),inset -1px 0 0 rgba(255,255,255,.05);display:flex;flex-direction:column;padding:20px 14px;overflow:hidden;box-sizing:border-box;color:#fff;z-index:1000;transition:transform .3s cubic-bezier(.22,.61,.36,1),box-shadow .3s}
body.dark .sidebar{background:linear-gradient(180deg,#240660 0%,#120338 100%);box-shadow:4px 0 24px rgba(0,0,0,.4)}
.sidebar-collapse-btn{position:absolute;top:14px;right:10px;z-index:10;width:32px;height:32px;border-radius:8px;background:rgba(255,255,255,.08);border:1px solid rgba(255,255,255,.14);color:rgba(255,255,255,.75);display:flex;align-items:center;justify-content:center;font-size:.8rem;cursor:pointer;transition:var(--transition)}
.sidebar-collapse-btn:hover{background:rgba(230,252,98,.18);color:var(--lime);border-color:rgba(230,252,98,.4)}
.sidebar-logo{display:flex;align-items:center;justify-content:center;padding:8px 10px 18px;border-bottom:1px solid rgba(255,255,255,.14);margin-bottom:18px;flex-shrink:0}
.sidebar-logo-img{max-height:84px;max-width:100%;width:auto;object-fit:contain;display:block;filter:drop-shadow(0 6px 16px rgba(0,0,0,.3));transition:transform .4s cubic-bezier(.16,1,.3,1)}
.sidebar-logo:hover .sidebar-logo-img{transform:scale(1.04)}
.sidebar-nav{flex:1 1 auto;display:flex;flex-direction:column;gap:2px;overflow-y:auto;overscroll-behavior:contain;min-height:0;padding-right:4px}
.menu-label{font-size:.65rem;text-transform:uppercase;letter-spacing:1px;color:rgba(255,255,255,.5);font-weight:700;padding:16px 12px 6px}
.nav-item{display:flex;align-items:center;gap:12px;padding:10px 12px;border-radius:var(--radius-sm);color:rgba(255,255,255,.72);font-weight:500;font-size:.88rem;transition:all .25s;position:relative;user-select:none;cursor:pointer}
.nav-item i{width:20px;text-align:center;font-size:.95rem;transition:color .2s}
.nav-item span{flex:1}
.nav-item:hover{background:rgba(255,255,255,.08);color:#fff;transform:translateX(2px)}
.nav-item.active{background:linear-gradient(90deg,rgba(230,252,98,.16),rgba(140,82,255,.14));color:#fff;font-weight:600;box-shadow:inset 0 0 0 1px rgba(255,255,255,.08),0 4px 16px rgba(0,0,0,.2),0 0 24px rgba(230,252,98,.08)}
.nav-item.active::before{content:'';position:absolute;left:0;top:18%;bottom:18%;width:4px;background:var(--lime);border-radius:0 3px 3px 0;box-shadow:0 0 16px rgba(230,252,98,.9)}
.nav-item.active i{color:var(--lime)}
.sidebar-footer{border-top:1px solid rgba(255,255,255,.14);padding-top:16px;display:flex;flex-direction:column;gap:10px;flex-shrink:0}
.btn-logout{display:flex;align-items:center;justify-content:center;gap:8px;padding:8px 12px;background:transparent;border:1px solid rgba(255,255,255,.16);border-radius:var(--radius-sm);color:rgba(255,255,255,.72);font-size:.8rem;font-weight:600;transition:var(--transition);font-family:inherit;width:100%}
.btn-logout:hover{background:rgba(220,38,38,.22);color:#fff;border-color:var(--danger)}
.version-info{text-align:center;font-size:.68rem;color:rgba(255,255,255,.5)}
.main-wrapper{margin-left:260px;display:flex;flex-direction:column;min-height:100vh;min-width:0;transition:margin-left .3s cubic-bezier(.22,.61,.36,1)}
body.sidebar-collapsed .sidebar{transform:translateX(-100%);box-shadow:none}
body.sidebar-collapsed .main-wrapper{margin-left:0}
.sidebar-backdrop{position:fixed;inset:0;background:rgba(15,23,42,.5);backdrop-filter:blur(4px);z-index:1400;opacity:0;pointer-events:none;transition:opacity .3s ease}
.sidebar-backdrop.show{opacity:1;pointer-events:auto}
@media (min-width:1025px){.sidebar-backdrop{display:none}}

/* Header */
.header{height:var(--header-h);background:var(--bg-header);backdrop-filter:blur(16px);border-bottom:1px solid rgba(140,82,255,.12);display:flex;align-items:center;justify-content:space-between;padding:0 24px;position:sticky;top:0;z-index:90;transition:background .3s;box-shadow:0 1px 0 rgba(49,11,125,.04),0 4px 20px -8px rgba(49,11,125,.06)}
.header-left{display:flex;align-items:center;gap:12px}
.hamburger{display:none;background:none;border:none;color:var(--text-primary);font-size:1.2rem;padding:8px;border-radius:var(--radius-sm);transition:var(--transition);cursor:pointer}
.hamburger:hover{background:var(--accent-lighter)}
body.sidebar-collapsed .hamburger{display:flex}
.header-logo-collapsed{display:none;max-height:32px;width:auto;object-fit:contain;filter:drop-shadow(0 2px 6px rgba(49,11,125,.25))}
body.sidebar-collapsed .header-logo-collapsed{display:block}
.header-title{font-size:1.05rem;font-weight:700;color:var(--text-primary);letter-spacing:-.3px}
.header-right{display:flex;align-items:center;gap:10px}
.icon-btn{width:38px;height:38px;border-radius:var(--radius-sm);background:var(--bg-card);border:1px solid var(--border-light);color:var(--text-secondary);font-size:.95rem;display:flex;align-items:center;justify-content:center;transition:var(--transition);cursor:pointer}
.icon-btn:hover{background:var(--accent-lighter);color:var(--accent);border-color:var(--accent)}
.header-user{display:flex;align-items:center;gap:10px;padding:5px 12px 5px 5px;background:var(--bg-card);border:1px solid var(--border-light);border-radius:var(--radius-pill);transition:all .25s}
.header-user:hover{border-color:var(--accent);box-shadow:0 6px 20px rgba(140,82,255,.15);transform:translateY(-1px)}
.user-avatar{width:30px;height:30px;border-radius:50%;background:linear-gradient(135deg,#8c52ff,#6f3ae0);color:#fff;display:flex;align-items:center;justify-content:center;font-weight:700;font-size:.8rem;box-shadow:0 0 0 2px rgba(140,82,255,.25),0 4px 12px rgba(140,82,255,.35)}
.user-info{line-height:1.15}
.user-info strong{display:block;font-size:.82rem;font-weight:600;color:var(--text-primary)}
.user-info span{font-size:.68rem;color:var(--text-muted)}

/* Mobile */
@media (max-width:1024px){
.sidebar{transform:translateX(-100%);box-shadow:8px 0 32px rgba(49,11,125,.4);z-index:1500;transition:transform .3s ease}
.sidebar.open{transform:translateX(0)}
.main-wrapper{margin-left:0}
body.sidebar-collapsed .main-wrapper{margin-left:0}
body.sidebar-collapsed .sidebar{transform:translateX(-100%)}
.sidebar-collapse-btn{display:none}
.hamburger{display:flex}
.content{padding:20px 20px 90px}
.header{padding:0 16px}
.header-logo-collapsed{display:none}
body.sidebar-collapsed .header-logo-collapsed{display:block}
body.sidebar-collapsed .sidebar.open{transform:translateX(0)}
}

/* ============================================================
   COMPONENTES INTERNOS (preservados do arquivo 2)
   ============================================================ */
.content{flex:1;padding:24px 32px 80px;max-width:1400px;width:100%;margin:0 auto}
.page{display:none}
.page.active{display:block;animation:ultraPageIn .4s cubic-bezier(.16,1,.3,1)}
@keyframes ultraPageIn{from{opacity:0;transform:translateY(10px) scale(.99)}to{opacity:1;transform:translateY(0) scale(1)}}
@keyframes fadeIn{from{opacity:0}to{opacity:1}}
.page-hero{background:radial-gradient(circle at 100% 0%,rgba(230,252,98,.08),transparent 45%),linear-gradient(135deg,rgba(140,82,255,.06),rgba(140,82,255,.02)),var(--bg-card);border:1px solid rgba(140,82,255,.14);border-radius:var(--radius-lg);padding:30px 34px;margin-bottom:24px;position:relative;overflow:hidden;box-shadow:0 1px 0 rgba(255,255,255,.5) inset,0 8px 28px -16px rgba(140,82,255,.15)}
.page-hero::before{content:'';position:absolute;top:0;left:0;right:0;height:4px;background:linear-gradient(90deg,var(--accent),var(--lime),var(--accent));background-size:200% 100%;animation:ultraHeroBar 6s linear infinite}
@keyframes ultraHeroBar{0%{background-position:0% 50%}100%{background-position:200% 50%}}
.page-hero h1{font-size:1.6rem;font-weight:800;letter-spacing:-.5px;margin-bottom:6px;background:linear-gradient(135deg,var(--text-primary) 30%,var(--accent));-webkit-background-clip:text;background-clip:text;-webkit-text-fill-color:transparent}
.page-hero p{color:var(--text-secondary);font-size:.95rem}
.page-header{display:flex;justify-content:space-between;align-items:center;margin-bottom:24px;flex-wrap:wrap;gap:12px}
.page-header h1{font-size:1.5rem;font-weight:800;letter-spacing:-.5px;display:flex;align-items:center;gap:10px}
.page-header h1 i{width:36px;height:36px;display:inline-flex;align-items:center;justify-content:center;background:linear-gradient(135deg,rgba(140,82,255,.18),rgba(140,82,255,.06));color:var(--accent);border-radius:10px;font-size:.95rem;flex-shrink:0}
.subtitle{font-size:.82rem;color:var(--text-secondary);background:var(--bg-card);padding:6px 16px;border-radius:var(--radius-pill);border:1px solid var(--border-light);font-weight:500}
.metrics-grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(200px,1fr));gap:16px;margin-bottom:24px}
.metric-card{background:linear-gradient(160deg,rgba(140,82,255,.06),rgba(49,11,125,.02)),var(--bg-card);border:1px solid rgba(140,82,255,.14);border-radius:16px;padding:22px;box-shadow:0 1px 0 rgba(255,255,255,.5) inset,0 2px 6px rgba(49,11,125,.05),0 12px 28px -16px rgba(140,82,255,.18);transition:transform .35s,box-shadow .35s,border-color .35s;position:relative;overflow:hidden}
body.dark .metric-card{background:linear-gradient(160deg,rgba(140,82,255,.06),rgba(49,11,125,.02)),var(--bg-card);border-color:rgba(140,82,255,.22)}
.metric-card:hover{box-shadow:0 12px 36px -10px rgba(140,82,255,.32),0 0 0 1px rgba(140,82,255,.28);transform:translateY(-4px);border-color:rgba(140,82,255,.3)}
.metric-card::after{content:'';position:absolute;top:0;left:0;right:0;height:3px;background:linear-gradient(90deg,var(--violet),var(--lime),var(--violet));background-size:200% 100%;animation:metricBarShift 8s linear infinite;opacity:.75}
@keyframes metricBarShift{0%{background-position:0% 50%}100%{background-position:200% 50%}}
.metric-card.success{background:linear-gradient(160deg,rgba(22,163,74,.08),rgba(230,252,98,.03)),var(--bg-card)}
.metric-card.warning{background:linear-gradient(160deg,rgba(217,119,6,.08),rgba(230,252,98,.03)),var(--bg-card)}
.metric-card.danger{background:linear-gradient(160deg,rgba(220,38,38,.08),rgba(140,82,255,.03)),var(--bg-card)}
.metric-card.info{background:linear-gradient(160deg,rgba(99,84,201,.1),rgba(140,82,255,.03)),var(--bg-card)}
.metric-card.gold{background:linear-gradient(160deg,rgba(255,200,87,.12),rgba(140,82,255,.03)),var(--bg-card)}
.metric-label{display:flex;align-items:center;gap:8px;font-size:.68rem;font-weight:700;text-transform:uppercase;letter-spacing:.06em;color:var(--text-muted);margin-bottom:10px}
.metric-label i{width:26px;height:26px;display:flex;align-items:center;justify-content:center;border-radius:8px;font-size:.72rem;background:linear-gradient(135deg,rgba(140,82,255,.2),rgba(140,82,255,.08));color:var(--violet)}
.metric-card.success .metric-label i{background:linear-gradient(135deg,rgba(22,163,74,.2),rgba(22,163,74,.06));color:var(--success)}
.metric-card.danger .metric-label i{background:linear-gradient(135deg,rgba(220,38,38,.18),rgba(220,38,38,.06));color:var(--danger)}
.metric-card.warning .metric-label i{background:linear-gradient(135deg,rgba(217,119,6,.18),rgba(217,119,6,.06));color:var(--warning)}
.metric-card.info .metric-label i{background:linear-gradient(135deg,rgba(99,84,201,.18),rgba(99,84,201,.06));color:var(--info)}
.metric-card.gold .metric-label i{background:linear-gradient(135deg,rgba(255,200,87,.25),rgba(255,200,87,.06));color:var(--warning)}
.metric-value{font-size:2rem;font-weight:800;letter-spacing:-.6px;line-height:1.1;background:linear-gradient(135deg,var(--text-primary),var(--violet));-webkit-background-clip:text;background-clip:text;-webkit-text-fill-color:transparent}
body.dark .metric-value{background:linear-gradient(135deg,var(--text-primary),var(--lime));-webkit-background-clip:text;background-clip:text;-webkit-text-fill-color:transparent}
.metric-sub{font-size:.78rem;color:var(--text-muted);margin-top:4px}
.section-block{background:var(--bg-card);border:1px solid var(--border-light);border-radius:var(--radius-lg);padding:26px;margin-bottom:24px;box-shadow:0 1px 0 rgba(255,255,255,.5) inset,0 4px 20px -12px rgba(49,11,125,.12)}
body.dark .section-block{box-shadow:0 1px 0 rgba(255,255,255,.03) inset,0 4px 20px -8px rgba(0,0,0,.4)}
.section-header{display:flex;justify-content:space-between;align-items:center;margin-bottom:18px;flex-wrap:wrap;gap:10px}
.section-header h2{font-size:1.05rem;font-weight:700;display:flex;align-items:center;gap:10px}
.section-header h2 i{width:30px;height:30px;display:inline-flex;align-items:center;justify-content:center;background:linear-gradient(135deg,rgba(140,82,255,.16),rgba(140,82,255,.05));color:var(--accent);border-radius:8px;font-size:.78rem;flex-shrink:0}
.btn-link{background:none;border:none;color:var(--accent);font-size:.82rem;font-weight:600;display:inline-flex;align-items:center;gap:6px;transition:var(--transition);cursor:pointer}
.btn-link:hover{gap:10px}
.btn{display:inline-flex;align-items:center;justify-content:center;gap:8px;padding:10px 18px;border:1px solid var(--border-light);border-radius:var(--radius-sm);font-size:.85rem;font-weight:600;cursor:pointer;transition:var(--transition);background:var(--bg-card);color:var(--text-primary);font-family:inherit;line-height:1.2;white-space:nowrap;user-select:none}
.btn:hover{transform:translateY(-1px);box-shadow:var(--shadow-sm)}
.btn:disabled{opacity:.5;cursor:not-allowed;transform:none}
.btn-primary{background:linear-gradient(135deg,#8c52ff 0%,#6f3ae0 100%);color:#fff;border:none;box-shadow:0 6px 20px rgba(140,82,255,.36)}
.btn-primary:hover{background:linear-gradient(135deg,#9d6bff 0%,#7a3fee 100%);box-shadow:0 10px 28px rgba(140,82,255,.5)}
.btn-success{background:var(--success);color:#fff;border:none}
.btn-danger{background:var(--danger);color:#fff;border:none}
.btn-outline{background:transparent;border-color:var(--border-medium);color:var(--text-secondary)}
.btn-outline:hover{border-color:var(--accent);color:var(--accent);background:var(--accent-lighter)}
.btn-sm{padding:6px 12px;font-size:.78rem;border-radius:6px}
.btn-icon{width:36px;height:36px;padding:0;display:flex;align-items:center;justify-content:center;border-radius:var(--radius-sm);background:transparent;border:1px solid var(--border-light);color:var(--text-secondary);transition:var(--transition)}
.btn-icon:hover{background:var(--danger-light);color:var(--danger);border-color:var(--danger)}
.form-group{margin-bottom:16px}
.form-group label{display:block;font-size:.75rem;font-weight:600;text-transform:uppercase;letter-spacing:.4px;color:var(--text-muted);margin-bottom:6px}
.form-group input,.form-group select,.form-group textarea{width:100%;padding:10px 14px;background:var(--bg-body);border:1px solid var(--border-light);border-radius:var(--radius-sm);color:var(--text-primary);font-size:.9rem;font-family:inherit;outline:none;transition:var(--transition)}
.form-group input:focus,.form-group select:focus,.form-group textarea:focus{border-color:var(--accent);box-shadow:var(--shadow-focus);background:var(--bg-card)}
.form-group textarea{min-height:80px;resize:vertical;line-height:1.5}
.form-row{display:grid;grid-template-columns:1fr 1fr;gap:12px}
.badge{display:inline-flex;align-items:center;gap:4px;padding:3px 10px;border-radius:var(--radius-pill);font-size:.68rem;font-weight:600;text-transform:uppercase;letter-spacing:.3px}
.badge-accent{background:var(--accent-light);color:var(--accent)}
.badge-success{background:linear-gradient(135deg,rgba(22,163,74,.14),rgba(230,252,98,.08));color:var(--success)}
.badge-danger{background:linear-gradient(135deg,rgba(220,38,38,.14),rgba(220,38,38,.05));color:var(--danger)}
.badge-warning{background:linear-gradient(135deg,rgba(217,119,6,.16),rgba(230,252,98,.08));color:var(--warning)}
.badge-info{background:linear-gradient(135deg,rgba(99,84,201,.16),rgba(140,82,255,.05));color:var(--info)}
.badge-neutral{background:var(--border-light);color:var(--text-secondary)}
.badge-gold{background:linear-gradient(135deg,rgba(255,200,87,.25),rgba(255,200,87,.08));color:#b45309}
.progress-bar{height:8px;background:var(--border-light);border-radius:var(--radius-pill);overflow:hidden}
.progress-fill{height:100%;border-radius:var(--radius-pill);transition:width .6s;background:linear-gradient(90deg,var(--accent),#a17bff);position:relative;overflow:hidden}
.progress-fill.green{background:var(--gradient-success)}
.progress-fill.red{background:var(--gradient-danger)}
.progress-fill.orange{background:linear-gradient(90deg,var(--warning),#f59e0b)}
.progress-fill.gold{background:linear-gradient(90deg,#fbbf24,#f59e0b)}
.charts-filters{background:var(--bg-card);border:1px solid var(--border-light);border-radius:var(--radius-lg);padding:20px;margin-bottom:24px;box-shadow:var(--shadow-sm)}
.charts-filters-title{font-size:.85rem;font-weight:700;color:var(--text-secondary);margin-bottom:14px;display:flex;align-items:center;gap:8px}
.charts-filters-title i{color:var(--accent)}
.charts-filters-grid{display:grid;grid-template-columns:repeat(auto-fill,minmax(160px,1fr));gap:10px}
.charts-filter-group{display:flex;flex-direction:column;gap:4px}
.charts-filter-group label{font-size:.68rem;font-weight:600;text-transform:uppercase;letter-spacing:.5px;color:var(--text-muted)}
.charts-filter-group select{padding:8px 10px;background:var(--bg-body);border:1px solid var(--border-light);border-radius:var(--radius-sm);color:var(--text-primary);font-size:.82rem;outline:none;font-family:inherit;cursor:pointer}
.charts-filter-group select:focus{border-color:var(--accent);box-shadow:var(--shadow-focus)}
.charts-grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(340px,1fr));gap:20px;margin-bottom:24px}
.chart-card{background:var(--bg-card);border:1px solid var(--border-light);border-radius:var(--radius-lg);padding:20px;box-shadow:0 1px 0 rgba(255,255,255,.5) inset,0 4px 20px -12px rgba(49,11,125,.12);position:relative}
.chart-card.full-width{grid-column:1/-1}
.chart-header{display:flex;justify-content:space-between;align-items:center;margin-bottom:16px;flex-wrap:wrap;gap:8px}
.chart-header h3{font-size:.95rem;font-weight:700;display:flex;align-items:center;gap:8px}
.chart-header h3 i{width:26px;height:26px;display:inline-flex;align-items:center;justify-content:center;background:linear-gradient(135deg,rgba(140,82,255,.15),rgba(140,82,255,.05));color:var(--accent);border-radius:7px;font-size:.72rem;flex-shrink:0}
.chart-sub{font-size:.72rem;color:var(--text-muted);font-weight:500}
.chart-toggle{display:flex;gap:4px;background:var(--bg-body);padding:3px;border-radius:var(--radius-pill);border:1px solid var(--border-light);flex-wrap:wrap}
.chart-toggle button{padding:5px 12px;background:transparent;border:none;border-radius:var(--radius-pill);color:var(--text-muted);font-size:.72rem;font-weight:600;transition:var(--transition);cursor:pointer}
.chart-toggle button.active{background:linear-gradient(135deg,#8c52ff,#6f3ae0);color:#fff}
.chart-body{position:relative;height:280px;width:100%}
.chart-body.tall{height:340px}
.chart-empty{display:flex;flex-direction:column;align-items:center;justify-content:center;height:100%;color:var(--text-muted);text-align:center;font-size:.85rem;gap:8px}
.chart-empty i{font-size:2rem;opacity:.4}
.heatmap-wrap{overflow-x:auto;padding:4px 0}
.heatmap-grid{display:grid;grid-template-columns:repeat(53,1fr);gap:3px;min-width:720px}
.heatmap-cell{aspect-ratio:1/1;border-radius:2px;background:var(--border-light);transition:transform .15s}
.heatmap-cell:hover{transform:scale(1.4);box-shadow:0 0 0 2px var(--accent)}
.heatmap-cell.l1{background:rgba(140,82,255,.18)}
.heatmap-cell.l2{background:rgba(140,82,255,.38)}
.heatmap-cell.l3{background:rgba(140,82,255,.62)}
.heatmap-cell.l4{background:rgba(140,82,255,.92)}
.heatmap-legend{display:flex;align-items:center;gap:6px;justify-content:flex-end;margin-top:8px;font-size:.7rem;color:var(--text-muted)}
.heatmap-legend span.box{width:11px;height:11px;border-radius:2px;background:var(--border-light);display:inline-block}
.heatmap-legend span.l1{background:rgba(140,82,255,.18)}
.heatmap-legend span.l2{background:rgba(140,82,255,.38)}
.heatmap-legend span.l3{background:rgba(140,82,255,.62)}
.heatmap-legend span.l4{background:rgba(140,82,255,.92)}
.insights-grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(240px,1fr));gap:14px}
.insight-card{background:var(--bg-body);border-radius:var(--radius-md);padding:16px;border-left:4px solid var(--accent);display:flex;gap:10px;align-items:flex-start;transition:var(--transition)}
.insight-card:hover{transform:translateY(-2px);box-shadow:0 6px 20px rgba(140,82,255,.12)}
.insight-card.success{border-left-color:var(--success)}.insight-card.success i{color:var(--success)}
.insight-card.warning{border-left-color:var(--warning)}.insight-card.warning i{color:var(--warning)}
.insight-card.danger{border-left-color:var(--danger)}.insight-card.danger i{color:var(--danger)}
.insight-card.info{border-left-color:var(--info)}.insight-card.info i{color:var(--info)}
.insight-card i{font-size:1rem;margin-top:2px;color:var(--accent)}
.insight-text{font-size:.85rem;line-height:1.5;color:var(--text-secondary)}
.insight-text strong{color:var(--text-primary)}
.desempenho-list{display:flex;flex-direction:column;gap:14px}
.desempenho-item{display:flex;flex-direction:column;gap:6px}
.desempenho-header{display:flex;justify-content:space-between;align-items:center;font-size:.88rem}
.desempenho-nome{font-weight:600;color:var(--text-primary)}
.desempenho-pct{font-weight:700;color:var(--text-secondary)}
.filtros-panel{background:var(--bg-card);border:1px solid var(--border-light);border-radius:var(--radius-lg);padding:16px;margin-bottom:20px;display:flex;flex-wrap:wrap;gap:12px;align-items:end;box-shadow:var(--shadow-sm)}
.filtros-panel .filtro-group{display:flex;flex-direction:column;gap:4px;min-width:150px;flex:1}
.filtros-panel .filtro-group label{font-size:.68rem;font-weight:600;text-transform:uppercase;letter-spacing:.5px;color:var(--text-muted)}
.filtros-panel .filtro-group select,.filtros-panel .filtro-group input{padding:8px 12px;background:var(--bg-body);border:1px solid var(--border-light);border-radius:var(--radius-sm);color:var(--text-primary);font-size:.85rem;font-family:inherit;outline:none}
.filtros-panel .filtro-group select:focus,.filtros-panel .filtro-group input:focus{border-color:var(--accent);box-shadow:var(--shadow-focus)}
.disciplina-card{background:var(--bg-card);border:1px solid var(--border-light);border-radius:var(--radius-lg);margin-bottom:14px;overflow:hidden;box-shadow:var(--shadow-sm);transition:var(--transition)}
.disciplina-card:hover{border-color:rgba(140,82,255,.25);box-shadow:0 8px 24px -12px rgba(140,82,255,.2)}
.disciplina-header{display:flex;align-items:center;justify-content:space-between;padding:18px 20px;cursor:pointer;gap:16px;flex-wrap:wrap;transition:background .2s}
.disciplina-header:hover{background:var(--bg-card-hover)}
.disc-info{display:flex;flex-direction:column;gap:4px;flex:1;min-width:200px}
.disc-nome{font-weight:700;font-size:1rem;display:flex;align-items:center;gap:10px}
.disc-nome .num{background:linear-gradient(135deg,#8c52ff,#6f3ae0);color:#fff;width:28px;height:28px;border-radius:50%;display:inline-flex;align-items:center;justify-content:center;font-size:.75rem;font-weight:700;flex-shrink:0}
.disc-meta{display:flex;gap:16px;flex-wrap:wrap;font-size:.75rem;color:var(--text-muted)}
.disc-meta span{display:inline-flex;align-items:center;gap:4px}
.disc-meta i{color:var(--accent);font-size:.7rem}
.disc-stats{display:flex;align-items:center;gap:12px;flex-wrap:wrap}
.disc-pct{font-size:1.3rem;font-weight:800}
.toggle-icon{font-size:1rem;color:var(--text-muted);transition:transform .3s}
.disciplina-card.expanded .toggle-icon{transform:rotate(180deg)}
.disciplina-body{display:none;border-top:1px solid var(--border-light)}
.disciplina-card.expanded .disciplina-body{display:block}
.disc-acoes{padding:10px 20px;display:flex;gap:6px;flex-wrap:wrap;background:var(--bg-body)}
.assunto-row{display:grid;grid-template-columns:2fr 60px 60px 60px 90px 110px auto;align-items:center;gap:10px;padding:10px 20px;border-bottom:1px solid var(--border-light);font-size:.82rem;transition:background .2s}
.assunto-row:last-child{border-bottom:none}
.assunto-row .a-nome{font-weight:500;display:flex;align-items:center;gap:8px}
.assunto-row .a-num{font-size:.7rem;color:var(--text-muted);font-weight:600;min-width:24px}
.assunto-row .a-num-val,.assunto-row .a-acertos,.assunto-row .a-erros,.assunto-row .a-pct{text-align:center;font-weight:600}
.assunto-row .a-acertos{color:var(--success)}
.assunto-row .a-erros{color:var(--danger)}
.assunto-row .a-acoes{display:flex;gap:4px;justify-content:flex-end}
.empty-state{text-align:center;padding:60px 20px;color:var(--text-muted)}
.empty-state i{font-size:3rem;opacity:.4;margin-bottom:16px;display:block;color:var(--accent)}
.empty-state h3{font-size:1.1rem;font-weight:600;color:var(--text-secondary);margin-bottom:6px}
.empty-state p{font-size:.88rem;max-width:400px;margin:0 auto 20px;line-height:1.5}
.modal-overlay{position:fixed;inset:0;background:rgba(15,23,42,.45);backdrop-filter:blur(6px);z-index:2000;display:none;align-items:center;justify-content:center;padding:20px}
.modal-overlay.open{display:flex;animation:fadeIn .2s ease}
.modal{background:var(--bg-card);border:1px solid var(--border-light);border-radius:var(--radius-lg);max-width:540px;width:100%;max-height:90vh;display:flex;flex-direction:column;box-shadow:0 32px 80px rgba(49,11,125,.3);animation:modalIn .3s}
@keyframes modalIn{from{opacity:0;transform:scale(.95) translateY(20px)}to{opacity:1;transform:scale(1) translateY(0)}}
.modal-header{display:flex;justify-content:space-between;align-items:center;padding:20px 24px;border-bottom:1px solid var(--border-light);background:linear-gradient(180deg,rgba(140,82,255,.04),transparent)}
.modal-header h2{font-size:1.1rem;font-weight:700;display:flex;align-items:center;gap:10px}
.modal-header h2 i{width:32px;height:32px;display:inline-flex;align-items:center;justify-content:center;background:linear-gradient(135deg,rgba(140,82,255,.16),rgba(140,82,255,.05));color:var(--accent);border-radius:8px;font-size:.85rem}
.modal-close{width:32px;height:32px;border-radius:var(--radius-sm);background:transparent;border:none;color:var(--text-muted);font-size:1rem;display:flex;align-items:center;justify-content:center;transition:var(--transition)}
.modal-close:hover{background:var(--danger-light);color:var(--danger)}
.modal-body{padding:24px;overflow-y:auto;flex:1;font-size:.92rem;line-height:1.6;color:var(--text-secondary)}
.modal-footer{display:flex;gap:10px;justify-content:flex-end;padding:16px 24px;border-top:1px solid var(--border-light);flex-wrap:wrap}
.toast-container{position:fixed;bottom:24px;right:24px;display:flex;flex-direction:column;gap:10px;z-index:3000;max-width:400px}
.toast{padding:14px 20px;background:var(--bg-card);border:1px solid var(--border-light);border-radius:var(--radius-md);box-shadow:0 12px 32px rgba(49,11,125,.18);font-size:.88rem;font-weight:500;color:var(--text-primary);display:flex;align-items:center;gap:10px;animation:slideInRight .35s;border-left:4px solid var(--accent);backdrop-filter:blur(8px)}
.toast.success{border-left-color:var(--success)}.toast.success i{color:var(--success)}
.toast.error{border-left-color:var(--danger)}.toast.error i{color:var(--danger)}
.toast.info{border-left-color:var(--info)}.toast.info i{color:var(--info)}
.toast.gold{border-left-color:#f59e0b}.toast.gold i{color:#f59e0b}
@keyframes slideInRight{from{opacity:0;transform:translateX(40px)}to{opacity:1;transform:translateX(0)}}
.bottom-nav{display:none;position:fixed;bottom:0;left:0;right:0;height:var(--bottom-nav-h);background:var(--bg-card);border-top:1px solid var(--border-light);z-index:800;padding:4px 0;box-shadow:0 -2px 12px rgba(49,11,125,.08)}
.bottom-nav-item{flex:1;display:flex;flex-direction:column;align-items:center;justify-content:center;gap:3px;color:var(--text-muted);font-size:.65rem;font-weight:500;transition:var(--transition);text-decoration:none;padding:4px;cursor:pointer}
.bottom-nav-item i{font-size:1.05rem}
.bottom-nav-item.active{color:var(--accent)}
.table-responsive{overflow-x:auto;background:var(--bg-card);border:1px solid var(--border-light);border-radius:var(--radius-lg);box-shadow:var(--shadow-sm)}
.table{width:100%;border-collapse:collapse;font-size:.85rem}
.table th{text-align:left;padding:12px 16px;background:var(--bg-body);color:var(--text-muted);font-weight:600;font-size:.7rem;text-transform:uppercase;letter-spacing:.5px;border-bottom:1px solid var(--border-light);white-space:nowrap}
.table td{padding:12px 16px;border-bottom:1px solid var(--border-light);vertical-align:middle}
.table tbody tr:last-child td{border-bottom:none}
.table tbody tr:nth-child(even){background:rgba(140,82,255,.035)}
.table tbody tr:hover{background:var(--accent-light)!important}
.cg-toolbar{display:flex;justify-content:space-between;align-items:center;gap:12px;flex-wrap:wrap;margin-bottom:20px;background:var(--bg-card);padding:14px 18px;border-radius:var(--radius-md);border:1px solid var(--border-light);box-shadow:var(--shadow-sm)}
.cg-nav{display:flex;align-items:center;gap:10px}
.cg-nav strong{font-size:.9rem;color:var(--text-primary);min-width:180px;text-align:center}
.cg-week{display:grid;grid-template-columns:repeat(7,1fr);gap:12px}
.cg-day{background:var(--bg-card);border:1px solid var(--border-light);border-radius:var(--radius-md);padding:10px;min-height:160px;display:flex;flex-direction:column;gap:8px;box-shadow:var(--shadow-xs);transition:var(--transition)}
.cg-day.today{border-color:var(--accent);box-shadow:0 0 0 2px rgba(140,82,255,.18)}
.cg-day-header{font-size:.72rem;font-weight:700;text-transform:uppercase;letter-spacing:.5px;color:var(--text-muted);text-align:center;padding:4px 0;border-bottom:1px dashed var(--border-light)}
.cg-day.today .cg-day-header{color:var(--accent)}
.grade-bloco{position:relative;padding:8px 10px;border-radius:8px;font-size:.74rem;line-height:1.35;border-left:4px solid var(--border-medium);background:var(--bg-card);margin-bottom:6px;cursor:grab;transition:transform .15s,box-shadow .15s;user-select:none}
.grade-bloco:hover{transform:translateY(-1px);box-shadow:0 6px 18px rgba(140,82,255,.15)}
.grade-bloco .g-disc{font-weight:800;color:var(--text-primary);font-size:.78rem}
.grade-bloco .g-meta{font-size:.68rem;color:var(--text-muted);margin-top:2px;display:flex;gap:6px;flex-wrap:wrap;align-items:center}
.grade-bloco .g-tipo{display:inline-block;font-size:.58rem;padding:1px 6px;border-radius:999px;font-weight:800;text-transform:uppercase;letter-spacing:.3px}
.grade-bloco.s-pendente{border-left-color:#6366f1}
.grade-bloco.s-em_andamento{border-left-color:#f59e0b}
.grade-bloco.s-parcial{border-left-color:#f97316;background:rgba(249,115,22,.06)}
.grade-bloco.s-concluida{opacity:.65;border-left-color:#16a34a;background:rgba(22,163,74,.05)}
.grade-bloco.s-concluida .g-disc{text-decoration:line-through;color:var(--text-muted)}
.grade-bloco.tipo-revisao{background:rgba(140,82,255,.08);border-left-color:#8c52ff}
.grade-mes-wrap{background:var(--bg-card);border:1px solid var(--border-light);border-radius:var(--radius-lg);overflow:hidden;box-shadow:var(--shadow-sm)}
.grade-mes-header{display:grid;grid-template-columns:repeat(7,1fr);background:var(--bg-body);border-bottom:1px solid var(--border-light)}
.grade-mes-header div{padding:10px 6px;text-align:center;font-size:.72rem;font-weight:800;text-transform:uppercase;letter-spacing:.5px;color:var(--text-muted)}
.grade-mes{display:grid;grid-template-columns:repeat(7,1fr);gap:1px;background:var(--border-light)}
.grade-mes-cell{background:var(--bg-card);min-height:120px;padding:6px;display:flex;flex-direction:column;gap:3px;transition:background .2s;position:relative}
.grade-mes-cell.outro-mes{background:var(--bg-body);opacity:.55}
.grade-mes-cell.hoje{box-shadow:inset 0 0 0 2px var(--success);background:rgba(22,163,74,.04)}
.grade-mes-cell .cell-num{font-size:.75rem;font-weight:800;color:var(--text-secondary);margin-bottom:3px;display:flex;justify-content:space-between;align-items:center}
.grade-mes-cell .cell-badge{font-size:.6rem;padding:1px 5px;border-radius:999px;background:var(--accent-light);color:var(--accent);font-weight:800}
.grade-mini-bloco{font-size:.64rem;padding:2px 6px;border-radius:4px;font-weight:700;color:var(--text-primary);background:var(--bg-body);border-left:2px solid var(--accent);cursor:pointer;overflow:hidden;text-overflow:ellipsis;white-space:nowrap}
.cron-tabs{display:flex;gap:6px;margin-bottom:20px;padding:6px;background:var(--bg-card);border:1px solid var(--border-light);border-radius:12px;overflow-x:auto}
.cron-tab{flex:1;min-width:140px;padding:10px 18px;background:transparent;border:none;border-radius:8px;color:var(--text-secondary);font-weight:600;font-size:.88rem;cursor:pointer;transition:var(--transition);font-family:inherit;display:flex;align-items:center;justify-content:center;gap:8px}
.cron-tab.active{background:linear-gradient(135deg,#8c52ff,#6f3ae0);color:#fff;box-shadow:0 4px 14px rgba(140,82,255,.35)}
.ciclo-chooser{display:grid;grid-template-columns:1fr 1fr;gap:20px;margin-bottom:24px}
.ciclo-chooser-card{background:var(--bg-card);border:2px solid var(--border-light);border-radius:var(--radius-lg);padding:32px 26px;cursor:pointer;transition:all .25s;position:relative;overflow:hidden;text-align:center}
.ciclo-chooser-card:hover{border-color:var(--accent);transform:translateY(-4px);box-shadow:0 16px 40px -12px rgba(140,82,255,.35)}
.ciclo-chooser-icon{width:64px;height:64px;margin:0 auto 16px;display:flex;align-items:center;justify-content:center;background:linear-gradient(135deg,rgba(140,82,255,.15),rgba(140,82,255,.05));border-radius:16px;font-size:1.8rem;color:var(--accent)}
.ciclo-chooser-card h3{font-size:1.15rem;font-weight:800;margin-bottom:8px}
.ciclo-chooser-card p{font-size:.85rem;color:var(--text-secondary);line-height:1.55}
@media (max-width:700px){.ciclo-chooser{grid-template-columns:1fr}}
.wizard-container{background:var(--bg-card);border:1px solid var(--border-light);border-radius:var(--radius-lg);padding:26px;margin-bottom:20px;box-shadow:var(--shadow-md)}
.wizard-steps{display:flex;justify-content:center;gap:8px;margin-bottom:24px;flex-wrap:wrap}
.wizard-step-dot{display:flex;align-items:center;gap:6px;padding:6px 14px;border-radius:999px;background:var(--bg-body);color:var(--text-muted);font-size:.78rem;font-weight:700;border:1px solid var(--border-light)}
.wizard-step-dot.active{background:linear-gradient(135deg,#8c52ff,#6f3ae0);color:#fff;border-color:transparent;box-shadow:0 4px 12px rgba(140,82,255,.3)}
.wizard-step-dot.done{background:rgba(22,163,74,.12);color:var(--success);border-color:rgba(22,163,74,.3)}
.wizard-step-dot .num{width:20px;height:20px;border-radius:50%;background:rgba(255,255,255,.2);display:inline-flex;align-items:center;justify-content:center;font-size:.7rem;font-weight:800}
.wizard-body{min-height:200px;margin-bottom:20px}
.wizard-body h3{font-size:1.05rem;font-weight:800;margin-bottom:8px}
.wizard-body .desc{font-size:.85rem;color:var(--text-secondary);margin-bottom:16px}
.wizard-actions{display:flex;justify-content:space-between;gap:10px;flex-wrap:wrap}
.wizard-disc-list{display:grid;gap:8px;grid-template-columns:repeat(auto-fill,minmax(220px,1fr))}
.wizard-disc-check{display:flex;align-items:center;gap:10px;padding:12px 14px;background:var(--bg-body);border:1.5px solid var(--border-light);border-radius:10px;cursor:pointer;transition:var(--transition);font-size:.88rem}
.wizard-disc-check.selected{border-color:var(--accent);background:rgba(140,82,255,.08)}
.wizard-disc-check input{width:18px;height:18px;accent-color:var(--accent);cursor:pointer;flex-shrink:0}
.wizard-days{display:grid;grid-template-columns:repeat(7,1fr);gap:6px;margin-top:8px}
.wizard-day-btn{padding:10px 4px;border:1.5px solid var(--border-light);background:var(--bg-body);border-radius:8px;cursor:pointer;font-weight:700;font-size:.75rem;transition:var(--transition);color:var(--text-secondary);font-family:inherit}
.wizard-day-btn.selected{background:linear-gradient(135deg,#8c52ff,#6f3ae0);color:#fff;border-color:transparent}
.ciclo-view{display:grid;grid-template-columns:1.4fr 1fr;gap:20px;margin-bottom:20px}
@media (max-width:900px){.ciclo-view{grid-template-columns:1fr}}
.ciclo-panel{background:var(--bg-card);border:1px solid var(--border-light);border-radius:var(--radius-lg);padding:22px;box-shadow:var(--shadow-sm)}
.ciclo-panel h3{font-size:1rem;font-weight:800;margin-bottom:14px;display:flex;align-items:center;gap:10px}
.ciclo-panel h3 i{color:var(--accent)}
.ciclo-sessoes-list{display:flex;flex-direction:column;gap:8px;max-height:500px;overflow-y:auto;padding-right:4px}
.ciclo-sessao-item{display:grid;grid-template-columns:36px 1fr auto;gap:10px;padding:10px 12px;background:var(--bg-body);border-radius:10px;border-left:4px solid;align-items:center;transition:var(--transition)}
.ciclo-sessao-num{width:32px;height:32px;border-radius:50%;background:var(--bg-card);border:1px solid var(--border-light);display:flex;align-items:center;justify-content:center;font-weight:800;font-size:.78rem;color:var(--text-muted)}
.ciclo-sessao-info strong{display:block;font-weight:700;font-size:.88rem;color:var(--text-primary);margin-bottom:2px}
.ciclo-sessao-info span{font-size:.72rem;color:var(--text-muted)}
.ciclo-sessao-dur{font-weight:800;font-size:.85rem;color:var(--accent);padding:4px 10px;background:rgba(140,82,255,.1);border-radius:999px}
.ciclo-chart-wrap{position:relative;height:280px}
.ciclo-progress{background:linear-gradient(160deg,rgba(140,82,255,.08),rgba(49,11,125,.02)),var(--bg-card);border:1px solid rgba(140,82,255,.2);border-radius:var(--radius-lg);padding:22px;margin-bottom:20px;box-shadow:var(--shadow-sm)}
.ciclo-progress-head{display:flex;justify-content:space-between;align-items:center;margin-bottom:12px;flex-wrap:wrap;gap:10px}
.ciclo-progress-title{font-size:.78rem;font-weight:800;text-transform:uppercase;letter-spacing:.6px;color:var(--text-secondary);display:flex;align-items:center;gap:8px}
.ciclo-progress-title i{color:var(--accent)}
.ciclo-progress-count{font-size:1.6rem;font-weight:900;background:linear-gradient(135deg,var(--accent),var(--violet));-webkit-background-clip:text;background-clip:text;-webkit-text-fill-color:transparent}
.ciclo-progress-bar{height:14px;background:var(--border-light);border-radius:999px;overflow:hidden;margin-bottom:10px;box-shadow:inset 0 2px 4px rgba(0,0,0,.1)}
.ciclo-progress-fill{height:100%;background:linear-gradient(90deg,var(--violet),var(--lime));border-radius:999px;transition:width .6s;box-shadow:0 0 16px rgba(140,82,255,.4)}
.ciclo-progress-stats{display:flex;gap:18px;flex-wrap:wrap;font-size:.82rem;color:var(--text-secondary);font-weight:500;align-items:center}
.cronometro-wrapper{display:flex;flex-direction:column;align-items:center;padding:20px 0}
.cronometro-circle{position:relative;width:280px;height:280px;margin:20px auto}
.cronometro-circle svg{transform:rotate(-90deg);width:100%;height:100%}
.bg-circle{fill:none;stroke:var(--border-light);stroke-width:6}
.progress-circle{fill:none;stroke:url(#gradientCron);stroke-width:6;stroke-linecap:round;transition:stroke-dashoffset .5s}
.cronometro-time{position:absolute;inset:0;display:flex;flex-direction:column;align-items:center;justify-content:center}
.time-display{font-size:3rem;font-weight:700;letter-spacing:1px;font-variant-numeric:tabular-nums;color:var(--text-primary)}
.disciplina-label{font-size:.85rem;color:var(--text-secondary);margin-top:4px;font-weight:500}
.cronometro-controls{display:flex;gap:14px;margin-top:24px;flex-wrap:wrap;justify-content:center}
.cronometro-selector{display:flex;gap:12px;align-items:center;margin-bottom:16px;flex-wrap:wrap;justify-content:center}
.cronometro-selector select{padding:10px 18px;background:var(--bg-card);border:1px solid var(--border-light);border-radius:var(--radius-sm);color:var(--text-primary);font-size:.9rem;outline:none;min-width:200px;font-family:inherit}
.foco-overlay{position:fixed;inset:0;z-index:8000;display:none;flex-direction:column;align-items:center;justify-content:center;padding:20px;overflow:hidden;background:radial-gradient(ellipse at 20% 10%,rgba(140,82,255,.18) 0%,transparent 55%),radial-gradient(ellipse at 80% 85%,rgba(230,252,98,.06) 0%,transparent 50%),rgba(11,4,32,.82);backdrop-filter:blur(28px) saturate(120%)}
.foco-overlay.open{display:flex;animation:focoIn .7s cubic-bezier(.16,1,.3,1)}
@keyframes focoIn{from{opacity:0}to{opacity:1}}
.foco-box{position:relative;background:rgba(255,255,255,.035);border:1px solid rgba(140,82,255,.22);border-radius:28px;padding:38px 42px 34px;max-width:560px;width:100%;box-shadow:0 40px 100px rgba(0,0,0,.55),0 0 80px rgba(140,82,255,.12),inset 0 1px 0 rgba(255,255,255,.06);text-align:center;backdrop-filter:blur(20px);animation:focoCardIn .6s cubic-bezier(.16,1,.3,1);z-index:1}
@keyframes focoCardIn{from{opacity:0;transform:translateY(24px) scale(.96)}to{opacity:1;transform:translateY(0) scale(1)}}
.foco-logo{max-height:90px;width:auto;object-fit:contain;display:block;margin:0 auto 8px;filter:drop-shadow(0 8px 30px rgba(140,82,255,.45));animation:focoFloat 4s ease-in-out infinite}
@keyframes focoFloat{0%,100%{transform:translateY(0)}50%{transform:translateY(-7px)}}
.foco-tag{font-size:.62rem;font-weight:800;letter-spacing:.2em;text-transform:uppercase;color:var(--lime);opacity:.85;margin-bottom:16px}
.foco-disciplina-nome{font-size:1.05rem;font-weight:700;color:#fff;margin-bottom:2px;letter-spacing:-.2px}
.foco-assunto-nome{font-size:.78rem;color:rgba(255,255,255,.5);margin-bottom:14px}
.foco-cronometro-wrap{position:relative;width:240px;height:240px;margin:8px auto 18px}
.foco-cronometro-wrap svg{transform:rotate(-90deg);width:100%;height:100%}
.foco-cronometro-wrap .foco-bg-circle{fill:none;stroke:rgba(255,255,255,.08);stroke-width:5}
.foco-cronometro-wrap .foco-progress-circle{fill:none;stroke:url(#gradientCron);stroke-width:5;stroke-linecap:round;transition:stroke-dashoffset .5s;filter:drop-shadow(0 0 8px rgba(140,82,255,.45))}
.foco-cronometro-tempo{position:absolute;inset:0;display:flex;flex-direction:column;align-items:center;justify-content:center}
.foco-time-display{font-size:2.6rem;font-weight:800;letter-spacing:2px;font-variant-numeric:tabular-nums;color:#fff;text-shadow:0 0 40px rgba(140,82,255,.4);line-height:1.1}
.foco-status-txt{font-size:.7rem;color:rgba(255,255,255,.45);font-weight:500;margin-top:4px;letter-spacing:.06em;text-transform:uppercase}
.foco-controles{display:flex;gap:10px;justify-content:center;flex-wrap:wrap;margin-top:6px}
.foco-controles .btn{padding:11px 20px;border-radius:12px;font-size:.82rem;font-weight:700}
.foco-sair{margin-top:18px}
.foco-sair .btn{background:transparent;border:1px solid rgba(255,255,255,.12);color:rgba(255,255,255,.55);font-size:.75rem;padding:8px 18px;border-radius:10px}
@media (max-width:640px){.foco-box{padding:28px 22px 26px;border-radius:22px}.foco-cronometro-wrap{width:190px;height:190px}.foco-time-display{font-size:2.1rem}.foco-logo{max-height:70px}}
.pdf-accordion{margin-bottom:12px;border:1px solid var(--border-light);border-radius:var(--radius-md);background:var(--bg-card);box-shadow:var(--shadow-sm);overflow:hidden}
.pdf-accordion-header{display:flex;justify-content:space-between;align-items:center;padding:14px 18px;cursor:pointer;background:var(--bg-card-hover);transition:background .2s}
.pdf-accordion-header:hover{background:var(--bg-card)}
.pdf-accordion-header .left{display:flex;align-items:center;gap:10px;flex-wrap:wrap}
.pdf-accordion-header .left i{color:var(--accent)}
.pdf-accordion-header .left .titulo{font-weight:700;font-size:.95rem}
.pdf-accordion-header .left .resumo{font-size:.78rem;color:var(--text-muted)}
.pdf-accordion-header .toggle-icon{transition:transform .3s}
.pdf-accordion-header.open .toggle-icon{transform:rotate(180deg)}
.pdf-accordion-content{display:none}
.pdf-accordion-content.open{display:block}
.prog-inline{display:flex;align-items:center;gap:8px;font-size:.8rem}
.prog-inline .progress-bar{flex:1;height:6px}

/* QG */
.qg-wrap{display:flex;flex-direction:column;gap:22px}
.qg-hud{display:flex;gap:10px;flex-wrap:wrap;align-items:center;justify-content:flex-end}
.qg-chip{display:inline-flex;align-items:center;gap:8px;padding:8px 16px;border-radius:var(--radius-pill);font-size:.85rem;font-weight:800;letter-spacing:.2px}
.qg-chip.coins{background:linear-gradient(180deg,#FFD670,#F0A73C);color:#2A1400;box-shadow:0 3px 0 #B87416,0 6px 16px rgba(255,200,87,.45),inset 0 1px 0 rgba(255,255,255,.6)}
.qg-chip.coins i{color:#8B5500}
.qg-chip.coins.bump{animation:qgBump .45s var(--ultra-ease-out)}
@keyframes qgBump{0%{transform:scale(1)}45%{transform:scale(1.16) rotate(-2deg)}100%{transform:scale(1)}}
.qg-chip.streak{background:linear-gradient(180deg,#FF7A5C,#E63B2E);color:#fff;box-shadow:0 3px 0 #8B1F16,0 6px 16px rgba(230,59,46,.45),inset 0 1px 0 rgba(255,255,255,.3)}
.qg-chip.streak i{color:#FFE07A}
.qg-chip.best{background:var(--accent-light);color:var(--accent);border:1px solid rgba(140,82,255,.3)}
.qg-gerencial{display:flex;flex-direction:column;gap:16px;padding:20px;background:linear-gradient(160deg,rgba(140,82,255,.03),rgba(49,11,125,.01)),var(--bg-card);border:1px solid rgba(140,82,255,.14);border-radius:var(--radius-lg);box-shadow:0 1px 0 rgba(255,255,255,.5) inset,0 4px 20px -12px rgba(49,11,125,.12)}
.qg-gerencial .metrics-grid{gap:12px;grid-template-columns:repeat(auto-fit,minmax(140px,1fr));margin-bottom:0}
.qg-gerencial .metric-card{padding:16px;border-radius:12px}
.qg-gerencial .metric-value{font-size:1.6rem}
.qg-thermo{background:radial-gradient(circle at 0% 0%,rgba(140,82,255,.2),transparent 45%),linear-gradient(160deg,var(--bg-card),var(--bg-card-hover));border:1px solid rgba(140,82,255,.3);border-radius:var(--radius-lg);padding:20px 24px 22px;position:relative;overflow:hidden;box-shadow:var(--shadow-md);transition:all .35s}
.qg-thermo::before{content:'';position:absolute;top:0;left:0;right:0;height:3px;background:linear-gradient(90deg,var(--violet),var(--lime),#f59e0b);opacity:.85}
.qg-thermo.elite{border-color:rgba(255,200,87,.55);box-shadow:var(--shadow-lg),0 0 40px rgba(255,200,87,.35);animation:qgElitePulse 2.4s ease-in-out infinite}
@keyframes qgElitePulse{0%,100%{box-shadow:var(--shadow-lg),0 0 40px rgba(255,200,87,.35)}50%{box-shadow:var(--shadow-lg),0 0 60px rgba(255,200,87,.55)}}
.qg-thermo-head{display:flex;justify-content:space-between;align-items:center;margin-bottom:16px;flex-wrap:wrap;gap:8px}
.qg-thermo-label{display:flex;align-items:center;gap:10px;font-size:.78rem;font-weight:800;text-transform:uppercase;letter-spacing:.8px;color:var(--text-secondary)}
.qg-thermo-label i{color:var(--accent)}
.qg-thermo-value{font-size:1.8rem;font-weight:900;letter-spacing:-.8px;background:linear-gradient(135deg,var(--accent),var(--lime));-webkit-background-clip:text;background-clip:text;-webkit-text-fill-color:transparent}
.qg-thermo-bar-wrap{position:relative;padding:8px 0 24px}
.qg-thermo-bar{height:16px;background:var(--border-light);border-radius:999px;position:relative;box-shadow:inset 0 2px 6px rgba(0,0,0,.15)}
.qg-thermo-fill{height:100%;width:0%;border-radius:999px;background:linear-gradient(90deg,var(--violet),#a47cff);transition:width .7s,background .4s;position:relative;box-shadow:0 0 16px rgba(140,82,255,.5)}
.qg-thermo-fill.warm{background:linear-gradient(90deg,var(--violet),var(--lime))}
.qg-thermo-fill.hot{background:linear-gradient(90deg,var(--lime),#f59e0b)}
.qg-thermo-fill.elite{background:linear-gradient(90deg,#fbbf24,#f59e0b,#fbbf24);background-size:200% 100%;animation:qgBarShift 1.8s linear infinite}
@keyframes qgBarShift{0%{background-position:0% 50%}100%{background-position:200% 50%}}
.qg-thermo-goal{position:absolute;left:90%;top:-6px;bottom:-22px;width:2px;background:linear-gradient(180deg,#fbbf24,#f59e0b);transform:translateX(-50%);z-index:2}
.qg-thermo-goal::before{content:'';position:absolute;top:-5px;left:50%;transform:translateX(-50%);width:9px;height:9px;background:#fbbf24;border-radius:50%}
.qg-thermo-goal-label{position:absolute;bottom:-2px;left:50%;transform:translateX(-50%);font-size:.66rem;font-weight:900;color:#f59e0b;background:var(--bg-card);padding:1px 7px;border-radius:999px;border:1px solid rgba(255,200,87,.45);white-space:nowrap}
.qg-thermo-stats{display:flex;flex-wrap:wrap;gap:18px;font-size:.82rem;color:var(--text-secondary);margin-top:8px;font-weight:500}
.qg-thermo-stats span{display:inline-flex;align-items:center;gap:6px}
.qg-thermo-stats i.fa-check{color:var(--success)}
.qg-thermo-stats i.fa-times{color:var(--danger)}
.qg-thermo-msg{margin-top:12px;padding:11px 15px;background:rgba(140,82,255,.1);border-radius:var(--radius-sm);border-left:3px solid var(--violet);font-size:.85rem;color:var(--text-secondary);font-weight:600;transition:all .3s}
.qg-thermo.elite .qg-thermo-msg{background:rgba(255,200,87,.12);border-left-color:#f59e0b;color:#b45309}
.qg-import{background:var(--bg-card);border:1px solid var(--border-light);border-radius:var(--radius-lg);padding:22px;box-shadow:var(--shadow-sm);position:relative;overflow:hidden}
.qg-import h3{font-size:.98rem;font-weight:800;margin-bottom:6px;display:flex;align-items:center;gap:10px}
.qg-import h3 i{color:var(--accent)}
.qg-import p{font-size:.82rem;color:var(--text-muted);margin-bottom:12px;line-height:1.55}
.qg-textarea{width:100%;padding:14px;background:var(--bg-body);border:1.5px solid var(--border-light);border-radius:var(--radius-md);color:var(--text-primary);font-size:.86rem;font-family:'Inter',ui-monospace,monospace;line-height:1.6;resize:vertical;outline:none;transition:var(--transition);min-height:130px;box-shadow:inset 0 2px 6px rgba(0,0,0,.04)}
.qg-textarea:focus{border-color:var(--accent);box-shadow:inset 0 2px 6px rgba(0,0,0,.04),0 0 0 4px rgba(140,82,255,.15)}
.qg-import-actions{display:flex;gap:10px;margin-top:14px;flex-wrap:wrap}
.qg-questao-card{background:var(--bg-card);border:1px solid var(--border-light);border-radius:14px;padding:20px 22px 18px;margin-bottom:16px;box-shadow:0 1px 2px rgba(49,11,125,.04);transition:box-shadow .2s,border-color .2s;position:relative;overflow:hidden}
.qg-questao-card::before{content:'';position:absolute;top:0;left:0;right:0;height:3px;background:linear-gradient(90deg,var(--violet),var(--lime));opacity:.35;transition:opacity .3s}
.qg-questao-card:hover{border-color:rgba(140,82,255,.25);box-shadow:0 6px 20px -8px rgba(140,82,255,.18)}
.qg-questao-card.acerto::before{background:linear-gradient(90deg,var(--success),#22c55e);opacity:1}
.qg-questao-card.erro::before{background:linear-gradient(90deg,var(--danger),#ef4444);opacity:1}
.qg-q-header{display:flex;justify-content:space-between;align-items:center;margin-bottom:12px;flex-wrap:wrap;gap:8px}
.qg-q-num{font-size:.76rem;font-weight:800;letter-spacing:.4px;color:var(--accent);background:linear-gradient(180deg,rgba(140,82,255,.14),rgba(140,82,255,.04));border:1px solid rgba(140,82,255,.28);padding:5px 13px;border-radius:var(--radius-pill);display:inline-flex;align-items:center;gap:7px}
.qg-q-vinculo{font-size:.68rem;font-weight:700;color:var(--text-muted);padding:3px 10px;border-radius:var(--radius-pill);background:var(--accent-lighter);border:1px solid var(--border-light)}
.qg-q-status{font-size:.72rem;font-weight:700;padding:5px 12px;border-radius:var(--radius-pill);background:var(--bg-body);color:var(--text-muted);border:1px solid var(--border-light)}
.qg-q-status.ok{background:rgba(22,163,74,.12);color:var(--success);border-color:rgba(22,163,74,.3)}
.qg-q-status.no{background:rgba(220,38,38,.12);color:var(--danger);border-color:rgba(220,38,38,.3)}
.qg-q-enunciado{font-size:.95rem;line-height:1.72;color:var(--text-primary);margin:14px 0 18px;padding:0 2px;white-space:pre-wrap;word-break:break-word}
.qg-q-acoes{display:flex;gap:10px;flex-wrap:wrap;align-items:center}
.qg-btn-op{padding:11px 20px;border-radius:10px;font-weight:700;font-size:.85rem;display:inline-flex;align-items:center;gap:8px;cursor:pointer;transition:all .18s;border:1.5px solid var(--border-medium);font-family:inherit;background:var(--bg-body);color:var(--text-secondary)}
.qg-btn-op:hover:not(:disabled){transform:translateY(-1px);box-shadow:0 4px 12px rgba(0,0,0,.08)}
.qg-btn-op.certo{color:var(--success);border-color:rgba(22,163,74,.35);background:rgba(22,163,74,.05)}
.qg-btn-op.certo.sel{background:rgba(22,163,74,.16);box-shadow:0 0 0 3px rgba(22,163,74,.14)}
.qg-btn-op.errado{color:var(--danger);border-color:rgba(220,38,38,.35);background:rgba(220,38,38,.05)}
.qg-btn-op.errado.sel{background:rgba(220,38,38,.16);box-shadow:0 0 0 3px rgba(220,38,38,.14)}
.qg-btn-op:disabled{opacity:.65;cursor:default}
.qg-feedback{margin-top:12px;padding:12px 16px;border-radius:var(--radius-sm);font-size:.86rem;line-height:1.55;border-left:4px solid;display:none}
.qg-feedback.show{display:block}
.qg-feedback.ok{background:rgba(22,163,74,.1);color:var(--success);border-left-color:var(--success)}
.qg-feedback.no{background:rgba(220,38,38,.1);color:var(--danger);border-left-color:var(--danger)}
.qg-feedback strong{display:block;margin-bottom:3px;font-weight:800}
.qg-comentario{margin-top:10px;padding:14px 16px;background:rgba(140,82,255,.05);border-radius:10px;border-left:3px solid var(--violet);font-size:.88rem;line-height:1.72;color:var(--text-secondary);display:none}
.qg-comentario.show{display:block}
.qg-comentario strong{color:var(--violet);display:block;margin-bottom:5px;font-size:.78rem;text-transform:uppercase;letter-spacing:.5px;font-weight:800}
.qg-comentario p{white-space:pre-wrap;line-height:1.72}
.qg-comentario-btn{margin-top:12px;padding:7px 15px;background:rgba(140,82,255,.08);border:1px solid rgba(140,82,255,.25);border-radius:8px;color:var(--violet);font-size:.78rem;font-weight:700;cursor:pointer;display:inline-flex;align-items:center;gap:6px;font-family:inherit;transition:all .2s}
.qg-comentario-btn:hover{background:rgba(140,82,255,.16)}
.qg-comment-modal-body{font-size:.95rem;line-height:1.85;color:var(--text-primary);white-space:pre-wrap;word-break:break-word;padding:4px}
.qg-pag{display:flex;justify-content:center;align-items:center;gap:14px;margin-top:22px;flex-wrap:wrap}
.qg-pag button{padding:9px 18px;background:var(--bg-card);border:1px solid var(--border-medium);border-radius:var(--radius-sm);color:var(--text-secondary);font-size:.82rem;font-weight:700;transition:var(--transition);display:inline-flex;align-items:center;gap:6px;font-family:inherit;cursor:pointer}
.qg-pag button:hover:not(:disabled){border-color:var(--accent);color:var(--accent)}
.qg-pag button:disabled{opacity:.4;cursor:not-allowed}
.qg-pag-info{font-size:.82rem;color:var(--text-muted);font-weight:600}
.qg-session-card{background:var(--bg-card);border:1px solid var(--border-light);border-radius:var(--radius-md);padding:16px 20px;display:flex;justify-content:space-between;align-items:center;gap:14px;margin-bottom:10px;transition:var(--transition)}
.qg-session-card:hover{border-color:rgba(140,82,255,.35);box-shadow:var(--shadow-sm)}
.qg-session-card.current{border-color:var(--accent);box-shadow:0 0 0 2px rgba(140,82,255,.15)}
.qg-session-card .info{flex:1;min-width:0}
.qg-session-card .info strong{display:block;font-size:.9rem;font-weight:800;color:var(--text-primary);margin-bottom:4px}
.qg-session-card .info span{font-size:.76rem;color:var(--text-muted)}
.qg-session-badge{font-size:.6rem;padding:2px 9px;border-radius:var(--radius-pill);background:rgba(230,252,98,.18);border:1px solid rgba(230,252,98,.4);color:#4a5200;font-weight:800;text-transform:uppercase;letter-spacing:.4px;margin-left:6px}
.qg-slide-overlay{position:fixed;inset:0;z-index:1800;background:var(--bg-body);display:flex;flex-direction:column;overflow:hidden;animation:qgSlideIn .3s}
.qg-slide-overlay.hidden{display:none!important}
@keyframes qgSlideIn{from{opacity:0;transform:translateY(14px)}to{opacity:1;transform:translateY(0)}}
.qg-slide-toolbar{display:flex;align-items:center;justify-content:space-between;padding:12px 20px;background:var(--bg-card);border-bottom:1px solid var(--border-light);gap:10px;flex-shrink:0;box-shadow:0 2px 12px rgba(49,11,125,.06)}
.qg-slide-btn{display:inline-flex;align-items:center;gap:6px;padding:8px 14px;background:var(--bg-body);border:1px solid var(--border-medium);border-radius:var(--radius-sm);color:var(--text-primary);font-size:.84rem;font-weight:700;transition:var(--transition);font-family:inherit;cursor:pointer}
.qg-slide-btn:hover{border-color:var(--accent);color:var(--accent)}
.qg-slide-btn:disabled{opacity:.4;cursor:not-allowed}
.qg-slide-progress{font-size:.84rem;font-weight:800;padding:6px 14px;border-radius:var(--radius-pill);background:var(--accent-light);border:1px solid rgba(140,82,255,.3);color:var(--accent);white-space:nowrap}
.qg-slide-tool-center{display:flex;align-items:center;gap:12px;flex:1;justify-content:center;min-width:0}
.qg-slide-mini-thermo{display:flex;align-items:center;gap:8px;flex:1;max-width:220px;min-width:0}
.qg-slide-mini-bar{flex:1;height:8px;background:var(--border-light);border-radius:999px;overflow:hidden}
.qg-slide-mini-fill{height:100%;width:0%;background:linear-gradient(90deg,var(--violet),#a47cff);border-radius:999px;transition:width .5s}
.qg-slide-mini-pct{font-size:.76rem;font-weight:800;color:var(--accent);white-space:nowrap}
.qg-slide-main{flex:1;overflow-y:auto;padding:26px 18px;display:flex;justify-content:center}
.qg-slide-card{width:100%;max-width:860px;display:flex;flex-direction:column;gap:16px;font-size:calc(16px * var(--slide-zoom,1))}
.qg-slide-card-inner{background:var(--bg-card);border:1px solid var(--border-light);border-radius:var(--radius-lg);padding:28px 32px;box-shadow:var(--shadow-lg);position:relative;overflow:hidden}
.qg-slide-q-num{display:inline-flex;align-items:center;gap:6px;font-size:.76rem;font-weight:800;color:#4a5200;background:rgba(230,252,98,.24);border:1px solid rgba(200,217,67,.5);padding:5px 12px;border-radius:var(--radius-pill);margin-bottom:16px;letter-spacing:.4px;text-transform:uppercase}
.qg-slide-enunciado{font-size:1.08rem;line-height:1.78;color:var(--text-primary);white-space:pre-wrap;word-break:break-word;margin-bottom:20px}
.qg-slide-alts{display:flex;flex-direction:column;gap:10px}
.qg-slide-alt{display:flex;align-items:center;gap:14px;padding:14px 18px;border:2px solid var(--border-medium);border-radius:var(--radius-md);background:var(--bg-body);color:var(--text-primary);font-size:.96rem;font-weight:600;transition:all .22s;font-family:inherit;text-align:left;width:100%;cursor:pointer}
.qg-slide-alt:hover:not(:disabled){border-color:var(--accent);transform:translateY(-2px);box-shadow:0 8px 22px rgba(140,82,255,.2)}
.qg-slide-alt:disabled{cursor:default}
.qg-slide-alt .letra{width:32px;height:32px;border-radius:50%;background:var(--bg-card);color:var(--text-secondary);display:flex;align-items:center;justify-content:center;font-weight:800;flex-shrink:0;border:1px solid var(--border-light)}
.qg-slide-alt.sel{border-color:var(--accent);background:rgba(140,82,255,.1);box-shadow:0 0 0 3px rgba(140,82,255,.12)}
.qg-slide-alt.sel .letra{background:var(--accent);color:#fff}
.qg-slide-alt.correct{border-color:var(--success);background:rgba(22,163,74,.1);color:var(--success)}
.qg-slide-alt.correct .letra{background:var(--success);color:#fff}
.qg-slide-alt.wrong{border-color:var(--danger);background:rgba(220,38,38,.1);color:var(--danger)}
.qg-slide-alt.wrong .letra{background:var(--danger);color:#fff}
.qg-slide-feedback{margin-top:16px;padding:12px 16px;border-radius:var(--radius-md);font-size:.9rem;border-left:4px solid}
.qg-slide-feedback.ok{background:rgba(22,163,74,.1);color:var(--success);border-left-color:var(--success)}
.qg-slide-feedback.no{background:rgba(220,38,38,.1);color:var(--danger);border-left-color:var(--danger)}
.qg-slide-comment{background:var(--bg-card);border:1px solid var(--border-light);border-radius:var(--radius-lg);overflow:hidden;box-shadow:var(--shadow-sm)}
.qg-slide-comment-toggle{display:flex;align-items:center;justify-content:space-between;width:100%;padding:14px 20px;background:transparent;border:none;color:var(--text-primary);font-size:.9rem;font-weight:700;font-family:inherit;text-align:left;transition:background .2s;cursor:pointer}
.qg-slide-comment-toggle:hover{background:var(--accent-lighter)}
.qg-slide-comment-toggle span{display:inline-flex;align-items:center;gap:8px}
.qg-slide-comment-toggle span i{color:var(--accent)}
.qg-slide-comment-toggle .arrow{transition:transform .25s;color:var(--text-muted)}
.qg-slide-comment-toggle.open .arrow{transform:rotate(180deg)}
.qg-slide-comment-body{display:none;padding:0 20px 18px;font-size:.9rem;line-height:1.76;color:var(--text-secondary);white-space:pre-wrap;word-break:break-word}
.qg-slide-comment-body.open{display:block}
.qg-slide-footer{display:flex;align-items:center;justify-content:space-between;padding:12px 20px;background:var(--bg-card);border-top:1px solid var(--border-light);gap:10px;flex-shrink:0;box-shadow:0 -2px 12px rgba(49,11,125,.06)}
.qg-slide-nav-btn{display:inline-flex;align-items:center;gap:8px;padding:10px 20px;background:var(--bg-body);border:1px solid var(--border-medium);border-radius:var(--radius-md);color:var(--text-primary);font-size:.86rem;font-weight:700;transition:var(--transition);font-family:inherit;cursor:pointer}
.qg-slide-nav-btn:hover:not(:disabled){border-color:var(--accent);color:var(--accent)}
.qg-slide-nav-btn:disabled{opacity:.35;cursor:not-allowed}
.qg-slide-nav-btn.primary{background:linear-gradient(135deg,var(--violet),#6f3ae0);color:#fff;border-color:transparent}
.qg-slide-nav-info{font-size:.84rem;font-weight:600;color:var(--text-muted);text-align:center;flex:1}
.qg-trophy-overlay{position:fixed;inset:0;z-index:6000;background:radial-gradient(circle at 50% 45%,rgba(255,200,87,.3) 0%,rgba(13,10,24,.94) 55%,rgba(0,0,0,.97) 100%);display:flex;align-items:center;justify-content:center;padding:20px}
.qg-trophy-overlay.hidden{display:none}
.qg-trophy-box{text-align:center;max-width:560px;width:100%;padding:24px}
.qg-trophy-img{max-width:260px;width:70%;height:auto;display:block;margin:0 auto 20px;filter:drop-shadow(0 0 40px rgba(255,200,87,.85))}
.qg-trophy-title{font-size:1.8rem;font-weight:900;background:linear-gradient(135deg,#FFD670,#FFB347);-webkit-background-clip:text;background-clip:text;-webkit-text-fill-color:transparent;margin-bottom:10px}
.qg-trophy-sub{font-size:1rem;color:rgba(255,255,255,.88);margin-bottom:18px;line-height:1.55}
.qg-trophy-pct{display:inline-block;font-size:2.8rem;font-weight:900;color:#fbbf24;filter:drop-shadow(0 0 30px rgba(255,200,87,.7));margin:8px 0 20px}
.qg-trophy-btn{padding:13px 28px;background:linear-gradient(180deg,#FFD670,#F59E0B);border:none;border-radius:var(--radius-md);color:#1a1d23;font-weight:900;font-size:.92rem;cursor:pointer;box-shadow:0 5px 0 #B87416,0 8px 24px rgba(255,200,87,.5);font-family:inherit;display:inline-flex;align-items:center;gap:8px}
.qg-coin-popup{position:fixed;top:20%;left:50%;transform:translate(-50%,-50%);background:linear-gradient(180deg,#FFD670,#F0A73C);color:#2A1400;font-weight:900;padding:.7rem 1.6rem;border-radius:60px;box-shadow:0 10px 26px rgba(0,0,0,.35);z-index:4000;font-size:1.1rem;display:flex;align-items:center;gap:10px;animation:qgCoinPop 1.2s ease-out forwards;pointer-events:none;white-space:nowrap}
@keyframes qgCoinPop{0%{opacity:0;transform:translate(-50%,30px) scale(.8)}20%{opacity:1;transform:translate(-50%,-10px) scale(1.05)}80%{opacity:1;transform:translate(-50%,-20px) scale(1)}100%{opacity:0;transform:translate(-50%,-60px) scale(.9)}}
.qg-reward-popup{position:fixed;bottom:30%;left:50%;transform:translate(-50%,30px);background:var(--bg-card);border-radius:60px;padding:.9rem 1.8rem;display:flex;align-items:center;gap:14px;box-shadow:0 20px 40px -10px rgba(49,11,125,.4);z-index:4000;border:1px solid rgba(255,200,87,.6);opacity:0;pointer-events:none;transition:all .35s}
.qg-reward-popup.show{opacity:1;transform:translate(-50%,0)}
.qg-jackpot{position:fixed;inset:0;z-index:5000;background:radial-gradient(circle at 50% 50%,rgba(255,200,87,.28),rgba(49,11,125,.9) 60%);backdrop-filter:blur(10px);display:flex;align-items:center;justify-content:center;padding:20px}
.qg-jackpot.hidden{display:none!important}
.qg-jackpot-box{background:var(--bg-card);border-radius:24px;padding:38px 34px;text-align:center;border:2px solid #fbbf24;box-shadow:0 0 80px rgba(255,200,87,.5);max-width:520px;width:100%}
.qg-jackpot-box .crown{font-size:3.8rem;margin-bottom:10px;display:block}
.qg-jackpot-box h2{font-size:2rem;font-weight:900;background:linear-gradient(135deg,#fbbf24,#f59e0b);-webkit-background-clip:text;background-clip:text;-webkit-text-fill-color:transparent;margin-bottom:8px}
.qg-jackpot-box .prize{font-size:2.2rem;font-weight:900;color:#f59e0b;margin:14px 0}
.qg-confetti{position:fixed;width:10px;height:16px;background:#fbbf24;pointer-events:none;z-index:5999;border-radius:2px;animation:qgConfettiFall linear forwards}
@keyframes qgConfettiFall{to{transform:translateY(100vh) rotate(720deg);opacity:0}}
.qg-setting-row{display:flex;align-items:center;justify-content:space-between;gap:16px;padding:14px 0;border-bottom:1px solid var(--border-light)}
.qg-setting-row:last-child{border-bottom:none}
.qg-setting-row.column{flex-direction:column;align-items:stretch}
.qg-setting-info strong{display:block;font-size:.9rem;color:var(--text-primary);margin-bottom:2px}
.qg-setting-info span{font-size:.78rem;color:var(--text-muted)}
.qg-switch{position:relative;width:48px;height:26px;flex-shrink:0;cursor:pointer;display:inline-block}
.qg-switch input{display:none}
.qg-switch-slider{position:absolute;inset:0;background:var(--border-medium);border-radius:999px;transition:background .25s}
.qg-switch-slider::before{content:'';position:absolute;width:18px;height:18px;left:4px;top:4px;background:#fff;border-radius:50%;transition:transform .25s;box-shadow:0 2px 4px rgba(0,0,0,.3)}
.qg-switch input:checked + .qg-switch-slider{background:linear-gradient(180deg,#a475ff,#7a3bee)}
.qg-switch input:checked + .qg-switch-slider::before{transform:translateX(22px)}
.qg-range{width:100%;-webkit-appearance:none;appearance:none;height:6px;background:var(--border-light);border-radius:999px;outline:none;margin-top:8px;cursor:pointer}
.qg-range::-webkit-slider-thumb{-webkit-appearance:none;width:20px;height:20px;background:linear-gradient(180deg,#a475ff,#7a3bee);border-radius:50%;cursor:pointer;box-shadow:0 2px 8px rgba(140,82,255,.5)}
.qg-assuntos-list{max-height:160px;overflow-y:auto;padding:8px;background:var(--bg-body);border:1px solid var(--border-light);border-radius:var(--radius-sm);display:flex;flex-direction:column;gap:4px}
.qg-assunto-check{display:flex;align-items:center;gap:8px;padding:6px 10px;border-radius:6px;cursor:pointer;font-size:.84rem;color:var(--text-secondary);transition:background .15s}
.qg-assunto-check:hover{background:var(--accent-lighter);color:var(--text-primary)}
.qg-assunto-check input{width:16px;height:16px;accent-color:var(--accent);cursor:pointer}
.qg-assunto-check.todos{font-weight:700;color:var(--accent);border-bottom:1px solid var(--border-light);padding-bottom:8px;margin-bottom:2px;border-radius:0}
.help-overlay{position:fixed;inset:0;z-index:9500;display:none;align-items:center;justify-content:center;padding:20px;background:rgba(10,4,24,.65);backdrop-filter:blur(12px)}
.help-overlay.open{display:flex}
.help-modal{background:var(--bg-card);border:1px solid var(--border-light);border-radius:24px;width:100%;max-width:880px;max-height:88vh;display:flex;flex-direction:column;box-shadow:0 40px 120px rgba(0,0,0,.5);overflow:hidden}
.help-header{display:flex;justify-content:space-between;align-items:center;padding:22px 28px;border-bottom:1px solid var(--border-light);background:linear-gradient(135deg,rgba(140,82,255,.07),rgba(230,252,98,.03));flex-shrink:0;gap:12px;flex-wrap:wrap}
.help-header h2{font-size:1.15rem;font-weight:800;display:flex;align-items:center;gap:10px;color:var(--text-primary)}
.help-header h2 i{color:var(--accent)}
.help-close{width:34px;height:34px;border-radius:10px;background:transparent;border:none;color:var(--text-muted);font-size:1rem;display:flex;align-items:center;justify-content:center;transition:var(--transition);cursor:pointer}
.help-close:hover{background:var(--danger-light);color:var(--danger)}
.help-search{padding:14px 28px;border-bottom:1px solid var(--border-light);flex-shrink:0}
.help-search-wrap{position:relative}
.help-search-input{width:100%;padding:11px 16px 11px 42px;background:var(--bg-body);border:1px solid var(--border-light);border-radius:12px;color:var(--text-primary);font-size:.88rem;font-family:inherit;outline:none;transition:var(--transition)}
.help-search-input:focus{border-color:var(--accent);box-shadow:var(--shadow-focus)}
.help-search-wrap i{position:absolute;left:15px;top:50%;transform:translateY(-50%);color:var(--text-muted);font-size:.85rem;pointer-events:none}
.help-body{padding:20px 28px 28px;overflow-y:auto;flex:1}
.help-grid{display:grid;grid-template-columns:repeat(auto-fill,minmax(240px,1fr));gap:14px}
.help-card{background:var(--bg-body);border:1px solid var(--border-light);border-radius:14px;padding:20px;cursor:pointer;transition:all .25s}
.help-card:hover{transform:translateY(-3px);border-color:rgba(140,82,255,.35);box-shadow:0 10px 28px -10px rgba(140,82,255,.25)}
.help-card-icon{width:42px;height:42px;border-radius:11px;background:linear-gradient(135deg,rgba(140,82,255,.16),rgba(140,82,255,.05));color:var(--accent);display:flex;align-items:center;justify-content:center;font-size:1rem;margin-bottom:12px}
.help-card h3{font-size:.95rem;font-weight:700;color:var(--text-primary);margin-bottom:6px;display:flex;align-items:center;gap:6px;flex-wrap:wrap}
.help-card .help-tag{font-size:.6rem;font-weight:700;text-transform:uppercase;letter-spacing:.5px;padding:2px 7px;border-radius:999px;background:var(--accent-light);color:var(--accent)}
.help-card .help-tag.iniciante{background:rgba(22,163,74,.12);color:var(--success)}
.help-card p{font-size:.78rem;color:var(--text-muted);line-height:1.5}
.help-detail{display:none}
.help-detail.active{display:block}
.help-back{display:inline-flex;align-items:center;gap:8px;padding:8px 14px;background:var(--accent-lighter);border:1px solid var(--border-light);border-radius:10px;color:var(--accent);font-size:.8rem;font-weight:600;cursor:pointer;margin-bottom:18px;transition:var(--transition);font-family:inherit}
.help-detail h2{font-size:1.3rem;font-weight:800;color:var(--text-primary);margin-bottom:6px;display:flex;align-items:center;gap:10px}
.help-detail h2 i{color:var(--accent);font-size:1.1rem}
.help-detail .help-desc{font-size:.88rem;color:var(--text-secondary);margin-bottom:22px;line-height:1.6}
.help-section{margin-bottom:22px}
.help-section h3{font-size:.82rem;font-weight:700;text-transform:uppercase;letter-spacing:.6px;color:var(--accent);margin-bottom:10px;display:flex;align-items:center;gap:8px;padding-bottom:6px;border-bottom:1px dashed var(--border-light)}
.help-section ol,.help-section ul{padding-left:22px;margin-bottom:8px}
.help-section li{font-size:.86rem;line-height:1.7;color:var(--text-secondary);margin-bottom:6px}
.prog-hoje-item{display:grid;grid-template-columns:auto 1fr auto;gap:14px;align-items:center;padding:12px 14px;background:var(--bg-body);border:1px solid var(--border-light);border-left:4px solid var(--accent);border-radius:10px;margin-bottom:8px;cursor:pointer;transition:var(--transition)}
.prog-hoje-item:hover{background:var(--accent-lighter);transform:translateX(2px);box-shadow:var(--shadow-sm)}
.prog-hoje-item.concluida{opacity:.6;border-left-color:var(--success);background:rgba(22,163,74,.04)}
.prog-hoje-item.prog-revisao{border-left-color:var(--violet);background:rgba(140,82,255,.04)}
.prog-hoje-hora{font-size:.78rem;font-weight:700;color:var(--text-secondary);display:flex;align-items:center;gap:6px;white-space:nowrap}
.prog-hoje-info strong{display:block;font-size:.9rem;color:var(--text-primary);font-weight:700}
.prog-hoje-info span{font-size:.76rem;color:var(--text-muted)}
@media(max-width:600px){.prog-hoje-item{grid-template-columns:1fr;gap:6px}}
.empty-dashboard{padding:40px 20px;text-align:center;display:flex;flex-direction:column;align-items:center;justify-content:center;min-height:400px}
.empty-dashboard img{max-width:380px;width:80%;height:auto;margin-bottom:24px;filter:drop-shadow(0 16px 40px rgba(140,82,255,.2))}
.empty-dashboard h2{font-size:1.3rem;font-weight:800;color:var(--text-primary);max-width:520px;line-height:1.4;margin-bottom:12px}
.empty-dashboard p{font-size:.92rem;color:var(--text-secondary);max-width:460px;margin-bottom:20px;line-height:1.6}
.grade-toolbar{display:flex;justify-content:space-between;align-items:center;gap:12px;flex-wrap:wrap;background:var(--bg-card);padding:14px 18px;border-radius:var(--radius-md);border:1px solid var(--border-light);box-shadow:var(--shadow-sm);margin-bottom:16px}
.grade-nav{display:flex;align-items:center;gap:8px;flex-wrap:wrap}
.grade-nav strong{font-size:.9rem;color:var(--text-primary);min-width:200px;text-align:center}
.grade-view-toggle{display:flex;gap:4px;background:var(--bg-body);padding:3px;border-radius:var(--radius-pill);border:1px solid var(--border-light)}
.grade-view-toggle button{padding:6px 14px;background:transparent;border:none;border-radius:var(--radius-pill);color:var(--text-muted);font-size:.78rem;font-weight:700;cursor:pointer;transition:var(--transition);font-family:inherit}
.grade-view-toggle button.active{background:linear-gradient(135deg,#8c52ff,#6f3ae0);color:#fff}
.grade-filters{display:flex;gap:14px;flex-wrap:wrap;align-items:center;font-size:.8rem;color:var(--text-secondary);font-weight:600}
.grade-filters label{display:inline-flex;align-items:center;gap:6px;cursor:pointer;user-select:none}
.grade-filters input[type="checkbox"]{width:15px;height:15px;accent-color:var(--accent);cursor:pointer}
.grade-acoes{display:flex;gap:8px;flex-wrap:wrap}
.global-filter{display:flex;gap:6px;flex-wrap:wrap;padding:6px;background:var(--bg-card);border:1px solid var(--border-light);border-radius:12px;margin-bottom:20px;box-shadow:var(--shadow-sm)}
.global-filter button{padding:8px 16px;background:transparent;border:none;border-radius:8px;color:var(--text-secondary);font-size:.8rem;font-weight:700;cursor:pointer;transition:var(--transition);font-family:inherit;white-space:nowrap}
.global-filter button.active{background:linear-gradient(135deg,#8c52ff,#6f3ae0);color:#fff;box-shadow:0 3px 10px rgba(140,82,255,.3)}
.global-filter .custom-range{display:none;gap:6px;align-items:center;padding:6px 10px;background:var(--bg-body);border-radius:8px}
.global-filter .custom-range.show{display:flex}
.global-filter .custom-range input{padding:5px 8px;background:var(--bg-card);border:1px solid var(--border-light);border-radius:6px;color:var(--text-primary);font-size:.78rem;font-family:inherit}
.revisao-item{background:var(--bg-card);border:1px solid var(--border-light);border-left:4px solid var(--accent);border-radius:var(--radius-md);padding:14px 18px;margin-bottom:10px;display:flex;justify-content:space-between;align-items:center;gap:12px;flex-wrap:wrap}
.revisao-item.status-pendente{border-left-color:#6366f1}
.revisao-item.status-atrasada{border-left-color:#dc2626;background:linear-gradient(90deg,rgba(220,38,38,.05),transparent)}
.revisao-item.status-realizada{border-left-color:#16a34a;opacity:.75}
.revisao-item .rev-info strong{display:block;font-size:.88rem;color:var(--text-primary);margin-bottom:2px}
.revisao-item .rev-info span{font-size:.75rem;color:var(--text-muted)}
.revisao-item .rev-acoes{display:flex;gap:6px;flex-wrap:wrap}
.pv-disc-row{display:grid;grid-template-columns:1fr 90px 90px 70px;gap:10px;padding:12px 14px;background:var(--bg-body);border:1.5px solid var(--border-light);border-radius:10px;margin-bottom:8px;align-items:end}
.pv-disc-row .pv-nome{font-weight:700;font-size:.88rem;color:var(--text-primary);padding-bottom:8px;grid-column:1/-1;margin-bottom:-6px}
.pv-disc-row label{font-size:.65rem;font-weight:700;text-transform:uppercase;color:var(--text-muted);display:block;margin-bottom:3px}
.pv-disc-row select{width:100%;padding:7px 8px;background:var(--bg-card);border:1px solid var(--border-light);border-radius:6px;color:var(--text-primary);font-size:.84rem;font-family:inherit}
.pv-disc-row .pv-peso{text-align:center;font-weight:900;color:var(--accent);font-size:.95rem;padding-bottom:8px}
.pv-dias-grid{display:grid;grid-template-columns:repeat(7,1fr);gap:8px;margin-top:8px}
.pv-dia{display:flex;flex-direction:column;gap:4px}
.pv-dia label{font-size:.68rem;font-weight:700;text-transform:uppercase;color:var(--text-muted);text-align:center}
.pv-dia input{width:100%;padding:8px 4px;text-align:center;background:var(--bg-body);border:1.5px solid var(--border-light);border-radius:6px;color:var(--text-primary);font-size:.85rem;font-weight:700;font-family:inherit}

/* Mobile-specific bottom nav */
@media (max-width:640px){
.metrics-grid{grid-template-columns:repeat(2,1fr);gap:12px}
.metric-value{font-size:1.55rem}
.page-hero{padding:22px 20px}
.page-hero h1{font-size:1.25rem}
.page-header h1{font-size:1.2rem}
.charts-grid{grid-template-columns:1fr}
.chart-body{height:240px}
.chart-body.tall{height:280px}
.charts-filters-grid{grid-template-columns:1fr 1fr}
.bottom-nav{display:flex}
.content{padding:16px 14px 90px}
.header-user .user-info{display:none}
.header-user{padding:4px}
.modal{max-height:95vh}
.modal-header{padding:16px 20px}
.modal-body{padding:20px}
.toast-container{left:14px;right:14px;bottom:80px;max-width:none}
.form-row{grid-template-columns:1fr}
.assunto-row{display:flex;flex-wrap:wrap;gap:6px 14px;padding:10px 14px}
.assunto-row .a-nome{flex:1 1 100%}
.assunto-row .a-acoes{flex:1 1 100%;justify-content:flex-end;margin-top:4px}
.cronometro-circle{width:210px;height:210px}
.time-display{font-size:2.4rem}
.qg-gerencial{padding:14px}
.qg-gerencial .metric-value{font-size:1.3rem}
.qg-import{padding:16px}
.qg-questao-card{padding:16px 16px 14px}
.qg-q-enunciado{font-size:.9rem;line-height:1.65}
.qg-btn-op{flex:1;justify-content:center;padding:10px 12px;font-size:.8rem}
}
@media (prefers-reduced-motion:reduce){*,*::before,*::after{animation-duration:.01ms!important;animation-iteration-count:1!important;transition-duration:.01ms!important}}

/* ============================================================
   LANDING PAGE — escopo `lp-`
   ============================================================ */
body.landing-mode{background:#fff}
.lp-landing{font-family:'Inter',-apple-system,BlinkMacSystemFont,'Segoe UI',sans-serif;color:#292633;line-height:1.6;overflow-x:hidden;background:#fff}
.lp-landing img{max-width:100%;display:block}
.lp-container{max-width:1200px;margin:0 auto;padding:0 28px}
@media(max-width:640px){.lp-container{padding:0 20px}}

.lp-header{position:fixed;top:0;left:0;right:0;z-index:1000;background:rgba(255,255,255,.85);backdrop-filter:blur(20px) saturate(180%);-webkit-backdrop-filter:blur(20px) saturate(180%);border-bottom:1px solid transparent;transition:all .25s cubic-bezier(.22,.61,.36,1)}
.lp-header.scrolled{border-bottom-color:#ececf2;box-shadow:0 4px 24px -12px rgba(49,11,125,.1)}
.lp-header-inner{display:flex;align-items:center;justify-content:space-between;height:72px;gap:24px}
.lp-brand{display:flex;align-items:center;gap:10px;flex-shrink:0}
.lp-brand img{height:38px;width:auto;object-fit:contain}
.lp-brand-text{font-weight:800;font-size:1.05rem;letter-spacing:-.4px;color:#310b7d}
.lp-brand-text span{color:#8c52ff}
.lp-nav{display:flex;align-items:center;gap:28px;flex:1;justify-content:center}
.lp-nav a{font-size:.9rem;font-weight:600;color:#5a5668;transition:all .25s;position:relative;padding:6px 0}
.lp-nav a:hover{color:#310b7d}
.lp-nav a::after{content:'';position:absolute;bottom:0;left:0;right:0;height:2px;background:#8c52ff;transform:scaleX(0);transform-origin:left;transition:transform .25s;border-radius:2px}
.lp-nav a:hover::after{transform:scaleX(1)}
.lp-actions{display:flex;align-items:center;gap:10px;flex-shrink:0}
.lp-hamburger{display:none;width:40px;height:40px;border-radius:10px;background:#f4f4f8;color:#310b7d;font-size:1.1rem;align-items:center;justify-content:center;border:none;cursor:pointer}
@media(max-width:1024px){.lp-nav{display:none}.lp-hamburger{display:flex}.lp-actions .lp-btn-login{display:none}}
@media(max-width:480px){.lp-header-inner{height:64px;gap:12px}.lp-brand img{height:32px}.lp-brand-text{font-size:.95rem}.lp-btn{font-size:.82rem!important;padding:9px 14px!important}}

.lp-mobile-menu{position:fixed;inset:0;background:#fff;z-index:999;display:flex;flex-direction:column;padding:88px 24px 32px;transform:translateX(100%);transition:transform .35s cubic-bezier(.16,1,.3,1);overflow-y:auto}
.lp-mobile-menu.open{transform:translateX(0)}
.lp-mobile-menu a{display:flex;align-items:center;gap:12px;padding:16px 4px;font-size:1rem;font-weight:600;color:#292633;border-bottom:1px solid #ececf2}
.lp-mobile-menu a i{width:20px;color:#8c52ff}
.lp-mobile-actions{display:flex;flex-direction:column;gap:12px;margin-top:24px}

.lp-btn{display:inline-flex;align-items:center;justify-content:center;gap:8px;padding:13px 22px;border-radius:12px;font-size:.92rem;font-weight:700;letter-spacing:-.1px;transition:all .25s;cursor:pointer;white-space:nowrap;font-family:inherit;border:1.5px solid transparent;text-decoration:none}
.lp-btn-primary{background:linear-gradient(135deg,#8c52ff,#6f3ae0);color:#fff;box-shadow:0 8px 24px -8px rgba(140,82,255,.5),inset 0 1px 0 rgba(255,255,255,.2)}
.lp-btn-primary:hover{transform:translateY(-2px);box-shadow:0 14px 32px -8px rgba(140,82,255,.65)}
.lp-btn-ghost{background:transparent;color:#310b7d;border-color:#e2e2eb}
.lp-btn-ghost:hover{border-color:#8c52ff;color:#8c52ff;background:rgba(140,82,255,.04)}
.lp-btn-lime{background:#e6fc62;color:#310b7d;box-shadow:0 8px 24px -8px rgba(230,252,98,.7)}
.lp-btn-lime:hover{background:#ddf578;transform:translateY(-2px)}
.lp-btn-lg{padding:16px 32px;font-size:1rem;border-radius:14px}
.lp-btn-xl{padding:18px 40px;font-size:1.05rem;border-radius:16px}

.lp-section{padding:100px 0;position:relative}
@media(max-width:768px){.lp-section{padding:72px 0}}
.lp-section-light{background:#f4f4f8}
.lp-section-dark{background:linear-gradient(165deg,#310b7d 0%,#1a0547 100%);color:#fff;position:relative;overflow:hidden}
.lp-section-dark::before{content:'';position:absolute;top:-200px;right:-200px;width:600px;height:600px;border-radius:50%;background:radial-gradient(circle,rgba(140,82,255,.3) 0%,transparent 70%);pointer-events:none}
.lp-section-dark::after{content:'';position:absolute;bottom:-200px;left:-100px;width:500px;height:500px;border-radius:50%;background:radial-gradient(circle,rgba(230,252,98,.1) 0%,transparent 70%);pointer-events:none}
.lp-section-dark .lp-container{position:relative;z-index:1}
.lp-eyebrow{display:inline-flex;align-items:center;gap:8px;padding:6px 14px;border-radius:999px;background:rgba(140,82,255,.1);color:#8c52ff;font-size:.78rem;font-weight:700;text-transform:uppercase;letter-spacing:.08em;margin-bottom:20px}
.lp-section-dark .lp-eyebrow{background:rgba(230,252,98,.14);color:#e6fc62}
.lp-h1{font-size:clamp(2rem,4.6vw,3.6rem);font-weight:800;line-height:1.1;letter-spacing:-.03em;margin-bottom:22px}
.lp-h2{font-size:clamp(1.7rem,3.4vw,2.6rem);font-weight:800;line-height:1.15;letter-spacing:-.025em;margin-bottom:18px;color:#292633}
.lp-section-dark .lp-h2{color:#fff}
.lp-h3{font-size:1.2rem;font-weight:800;line-height:1.3;letter-spacing:-.015em;margin-bottom:10px}
.lp-lead{font-size:clamp(1rem,1.4vw,1.15rem);color:#5a5668;line-height:1.65;max-width:640px;margin:0 auto 12px}
.lp-section-dark .lp-lead{color:rgba(255,255,255,.72)}
.lp-section-header{text-align:center;margin-bottom:64px;max-width:780px;margin-left:auto;margin-right:auto}
@media(max-width:768px){.lp-section-header{margin-bottom:44px}}

.lp-hero{padding:140px 0 80px;background:radial-gradient(ellipse 80% 60% at 20% 10%,rgba(140,82,255,.08) 0%,transparent 60%),radial-gradient(ellipse 60% 50% at 90% 90%,rgba(230,252,98,.08) 0%,transparent 60%),linear-gradient(180deg,#fff 0%,#f4f4f8 100%);position:relative;overflow:hidden}
.lp-hero-grid{display:grid;grid-template-columns:1.05fr 1fr;gap:56px;align-items:center}
@media(max-width:960px){.lp-hero-grid{grid-template-columns:1fr;gap:44px}.lp-hero{padding:120px 0 60px}}
.lp-hero-tag{display:inline-flex;align-items:center;gap:8px;padding:8px 16px;border-radius:999px;background:#fff;border:1px solid #ececf2;font-size:.78rem;font-weight:700;color:#310b7d;box-shadow:0 2px 8px rgba(49,11,125,.06);margin-bottom:24px}
.lp-hero-tag-dot{width:8px;height:8px;border-radius:50%;background:#e6fc62;box-shadow:0 0 0 3px rgba(230,252,98,.3);animation:pulseDot 2s ease-in-out infinite}
@keyframes pulseDot{0%,100%{box-shadow:0 0 0 3px rgba(230,252,98,.3)}50%{box-shadow:0 0 0 6px rgba(230,252,98,.1)}}
.lp-hero h1{color:#310b7d}
.lp-hero h1 .lp-accent{background:linear-gradient(135deg,#8c52ff,#4b3fa2);-webkit-background-clip:text;background-clip:text;-webkit-text-fill-color:transparent}
.lp-hero-ctas{display:flex;gap:14px;flex-wrap:wrap;margin-bottom:20px}
.lp-hero-note{font-size:.9rem;color:#8b8794;display:flex;align-items:center;gap:8px}
.lp-hero-note i{color:#8c52ff}
@media(max-width:480px){.lp-hero-ctas{flex-direction:column}.lp-hero-ctas .lp-btn{width:100%}}
.lp-hero-mockup{position:relative;perspective:1600px}
.lp-hero-glow{position:absolute;inset:-30px;background:radial-gradient(circle at 50% 50%,rgba(140,82,255,.22) 0%,transparent 70%);filter:blur(40px);z-index:0}
.lp-browser{position:relative;z-index:1;background:#fff;border-radius:16px;overflow:hidden;box-shadow:0 40px 80px -20px rgba(49,11,125,.35),0 0 0 1px rgba(49,11,125,.06);transform:rotateY(-4deg) rotateX(2deg);transition:transform .5s}
.lp-hero-mockup:hover .lp-browser{transform:rotateY(0) rotateX(0)}
.lp-browser-bar{display:flex;align-items:center;gap:8px;padding:12px 16px;background:#f6f6fa;border-bottom:1px solid #ececf2}
.lp-browser-dots{display:flex;gap:6px}
.lp-browser-dots span{width:10px;height:10px;border-radius:50%}
.lp-browser-dots span:nth-child(1){background:#ff5f57}
.lp-browser-dots span:nth-child(2){background:#febc2e}
.lp-browser-dots span:nth-child(3){background:#28c840}
.lp-browser-url{flex:1;padding:4px 12px;background:#fff;border-radius:6px;font-size:.7rem;color:#8b8794;border:1px solid #ececf2}
.lp-mini-app{display:flex;height:360px;background:#f4f4f8;font-size:11px}
.lp-mini-side{width:44px;background:linear-gradient(180deg,#310b7d,#1a0547);padding:10px 6px;display:flex;flex-direction:column;gap:8px;align-items:center}
.lp-mini-side-icon{width:24px;height:24px;border-radius:6px;background:rgba(255,255,255,.1);display:flex;align-items:center;justify-content:center;color:rgba(255,255,255,.5);font-size:9px}
.lp-mini-side-icon.active{background:rgba(230,252,98,.2);color:#e6fc62}
.lp-mini-main{flex:1;padding:12px;display:flex;flex-direction:column;gap:8px;overflow:hidden}
.lp-mini-header{display:flex;justify-content:space-between;align-items:center;margin-bottom:4px}
.lp-mini-hello{font-size:11px;font-weight:800;color:#310b7d}
.lp-mini-date{font-size:8px;color:#8b8794;background:#fff;padding:2px 6px;border-radius:999px;border:1px solid #ececf2}
.lp-mini-metrics{display:grid;grid-template-columns:repeat(3,1fr);gap:6px}
.lp-mini-metric{background:#fff;border-radius:8px;padding:8px;border-left:3px solid #8c52ff;box-shadow:0 1px 3px rgba(49,11,125,.05)}
.lp-mini-metric.green{border-left-color:#16a34a}
.lp-mini-metric.gold{border-left-color:#f59e0b}
.lp-mini-metric-label{font-size:7px;font-weight:700;text-transform:uppercase;letter-spacing:.05em;color:#8b8794;margin-bottom:2px}
.lp-mini-metric-val{font-size:14px;font-weight:900;color:#310b7d;letter-spacing:-.03em;line-height:1}
.lp-mini-metric.green .lp-mini-metric-val{color:#16a34a}
.lp-mini-metric.gold .lp-mini-metric-val{color:#f59e0b}
.lp-mini-chart{background:#fff;border-radius:8px;padding:8px;flex:1;display:flex;flex-direction:column;box-shadow:0 1px 3px rgba(49,11,125,.05)}
.lp-mini-chart-title{font-size:8px;font-weight:800;color:#5a5668;margin-bottom:4px}
.lp-mini-bars{display:flex;align-items:flex-end;gap:4px;height:60px;flex:1}
.lp-mini-bar{flex:1;background:linear-gradient(180deg,#8c52ff,#b599ff);border-radius:3px 3px 0 0;min-height:8px}
.lp-mini-bar:nth-child(2){background:linear-gradient(180deg,#16a34a,#22c55e)}
.lp-mini-bar:nth-child(3){background:linear-gradient(180deg,#f59e0b,#fbbf24)}
.lp-mini-bar:nth-child(5){background:linear-gradient(180deg,#dc2626,#ef4444)}
.lp-float-badge{position:absolute;bottom:-18px;left:-18px;z-index:2;background:#fff;border-radius:14px;padding:12px 16px;box-shadow:0 20px 48px rgba(49,11,125,.12);border:1px solid #ececf2;display:flex;align-items:center;gap:10px;animation:floatY 3.5s ease-in-out infinite}
.lp-float-badge-icon{width:36px;height:36px;border-radius:10px;background:linear-gradient(135deg,#e6fc62,#c8d943);display:flex;align-items:center;justify-content:center;color:#310b7d;font-size:.95rem}
.lp-float-badge-text strong{display:block;font-size:.85rem;font-weight:800;color:#310b7d}
.lp-float-badge-text span{font-size:.72rem;color:#8b8794}
@media(max-width:960px){.lp-float-badge{bottom:14px;left:14px}.lp-browser{transform:none}}

.lp-problem-grid{display:grid;grid-template-columns:repeat(3,1fr);gap:20px;margin-bottom:48px}
@media(max-width:900px){.lp-problem-grid{grid-template-columns:repeat(2,1fr)}}
@media(max-width:560px){.lp-problem-grid{grid-template-columns:1fr}}
.lp-problem-card{background:#fff;border:1px solid #ececf2;border-radius:16px;padding:24px;position:relative;transition:all .25s}
.lp-problem-card:hover{transform:translateY(-4px);box-shadow:0 8px 24px rgba(49,11,125,.08);border-color:rgba(140,82,255,.25)}
.lp-problem-card-icon{width:44px;height:44px;border-radius:11px;background:linear-gradient(135deg,rgba(220,38,38,.1),rgba(220,38,38,.04));color:#dc2626;display:flex;align-items:center;justify-content:center;font-size:1rem;margin-bottom:14px}
.lp-problem-card p{font-size:.92rem;color:#5a5668;line-height:1.55;font-weight:500}
.lp-solution-box{background:linear-gradient(135deg,rgba(140,82,255,.06),rgba(230,252,98,.06));border:1px solid rgba(140,82,255,.2);border-radius:20px;padding:32px 36px;text-align:center;position:relative;overflow:hidden}
.lp-solution-box::before{content:'';position:absolute;top:0;left:0;right:0;height:3px;background:linear-gradient(90deg,#8c52ff,#e6fc62,#8c52ff);background-size:200% 100%;animation:barShift 6s linear infinite}
@keyframes barShift{0%{background-position:0% 50%}100%{background-position:200% 50%}}
.lp-solution-box p{font-size:1.05rem;font-weight:700;color:#310b7d;line-height:1.55;position:relative;z-index:1}
@media(max-width:560px){.lp-solution-box{padding:24px 20px}.lp-solution-box p{font-size:.95rem}}

.lp-steps{display:grid;grid-template-columns:repeat(4,1fr);gap:24px}
@media(max-width:900px){.lp-steps{grid-template-columns:repeat(2,1fr)}}
@media(max-width:560px){.lp-steps{grid-template-columns:1fr}}
.lp-step{position:relative;background:#fff;border:1px solid #ececf2;border-radius:18px;padding:28px 24px;transition:all .25s}
.lp-step:hover{transform:translateY(-4px);box-shadow:0 8px 24px rgba(49,11,125,.08)}
.lp-step-num{display:inline-flex;align-items:center;justify-content:center;width:44px;height:44px;border-radius:12px;background:linear-gradient(135deg,#8c52ff,#6f3ae0);color:#fff;font-weight:900;font-size:1.1rem;margin-bottom:18px;box-shadow:0 8px 20px -6px rgba(140,82,255,.5)}
.lp-step h3{font-size:1.05rem;font-weight:800;margin-bottom:8px;letter-spacing:-.01em;color:#292633}
.lp-step p{font-size:.88rem;color:#5a5668;line-height:1.6}

.lp-features-grid{display:grid;grid-template-columns:repeat(3,1fr);gap:20px;margin-bottom:56px}
@media(max-width:900px){.lp-features-grid{grid-template-columns:repeat(2,1fr)}}
@media(max-width:560px){.lp-features-grid{grid-template-columns:1fr}}
.lp-feature-card{background:#fff;border:1px solid #ececf2;border-radius:18px;padding:28px 24px;transition:all .25s;position:relative;overflow:hidden}
.lp-feature-card::before{content:'';position:absolute;top:0;left:0;right:0;height:3px;background:linear-gradient(90deg,#8c52ff,#e6fc62);opacity:0;transition:opacity .3s}
.lp-feature-card:hover{transform:translateY(-4px);box-shadow:0 8px 24px rgba(49,11,125,.08);border-color:rgba(140,82,255,.25)}
.lp-feature-card:hover::before{opacity:1}
.lp-feature-icon{width:48px;height:48px;border-radius:12px;background:linear-gradient(135deg,rgba(140,82,255,.12),rgba(140,82,255,.04));color:#8c52ff;display:flex;align-items:center;justify-content:center;font-size:1.1rem;margin-bottom:16px}
.lp-feature-card h3{font-size:1.05rem;font-weight:800;margin-bottom:8px;letter-spacing:-.01em;color:#292633}
.lp-feature-card p{font-size:.88rem;color:#5a5668;line-height:1.6}
.lp-feature-row{display:grid;grid-template-columns:1fr 1fr;gap:48px;align-items:center;margin-bottom:56px}
.lp-feature-row.reverse .lp-feature-row-text{order:2}
.lp-feature-row.reverse .lp-feature-row-visual{order:1}
@media(max-width:900px){.lp-feature-row,.lp-feature-row.reverse{grid-template-columns:1fr;gap:32px}.lp-feature-row.reverse .lp-feature-row-text{order:1}.lp-feature-row.reverse .lp-feature-row-visual{order:2}}
.lp-feature-row-text .lp-eyebrow{margin-bottom:14px}
.lp-feature-row-text h3{font-size:clamp(1.4rem,2.2vw,1.9rem);font-weight:800;line-height:1.2;letter-spacing:-.02em;margin-bottom:14px;color:#292633}
.lp-feature-row-text p{font-size:.95rem;color:#5a5668;line-height:1.7;margin-bottom:16px}
.lp-feature-list{display:flex;flex-direction:column;gap:10px;margin-top:16px}
.lp-feature-list li{display:flex;align-items:flex-start;gap:10px;font-size:.9rem;color:#5a5668;font-weight:500;list-style:none}
.lp-feature-list li i{color:#8c52ff;margin-top:3px;font-size:.85rem;flex-shrink:0}
.lp-feature-visual{background:linear-gradient(165deg,rgba(140,82,255,.06),rgba(230,252,98,.03));border:1px solid #ececf2;border-radius:20px;padding:28px;position:relative;overflow:hidden;min-height:340px;display:flex;align-items:center;justify-content:center}
.lp-mock-week{display:grid;grid-template-columns:repeat(7,1fr);gap:6px;width:100%}
.lp-mock-day{background:#fff;border-radius:8px;padding:6px;border:1px solid #ececf2;min-height:90px}
.lp-mock-day.today{border-color:#8c52ff;box-shadow:0 0 0 2px rgba(140,82,255,.15)}
.lp-mock-day-title{font-size:8px;font-weight:800;text-transform:uppercase;letter-spacing:.04em;color:#8b8794;text-align:center;margin-bottom:4px;padding-bottom:4px;border-bottom:1px dashed #ececf2}
.lp-mock-day.today .lp-mock-day-title{color:#8c52ff}
.lp-mock-block{background:linear-gradient(135deg,rgba(140,82,255,.15),rgba(140,82,255,.06));border-left:2px solid #8c52ff;border-radius:3px;padding:4px 5px;font-size:7px;font-weight:700;color:#310b7d;margin-bottom:3px;line-height:1.2}
.lp-mock-block.green{background:linear-gradient(135deg,rgba(22,163,74,.15),rgba(22,163,74,.06));border-left-color:#16a34a}
.lp-mock-block.gold{background:linear-gradient(135deg,rgba(245,158,11,.15),rgba(245,158,11,.06));border-left-color:#f59e0b}
.lp-mock-qg{background:#fff;border-radius:12px;padding:16px;box-shadow:0 8px 24px rgba(49,11,125,.08);width:100%;max-width:380px}
.lp-mock-qg-head{display:flex;justify-content:space-between;align-items:center;margin-bottom:12px;padding-bottom:10px;border-bottom:1px solid #ececf2}
.lp-mock-qg-chip{font-size:8px;font-weight:800;padding:3px 8px;border-radius:999px;background:rgba(140,82,255,.1);color:#8c52ff;text-transform:uppercase;letter-spacing:.05em}
.lp-mock-qg-text{font-size:11px;line-height:1.55;color:#292633;margin-bottom:12px}
.lp-mock-qg-btns{display:flex;gap:6px;margin-bottom:10px}
.lp-mock-qg-btn{flex:1;padding:6px;border-radius:6px;font-size:9px;font-weight:800;text-align:center;border:1.5px solid #ececf2;color:#5a5668}
.lp-mock-qg-btn.correct{background:rgba(22,163,74,.08);border-color:rgba(22,163,74,.35);color:#16a34a}
.lp-mock-qg-bar{height:6px;background:#ececf2;border-radius:999px;overflow:hidden;margin-bottom:6px}
.lp-mock-qg-fill{height:100%;width:85%;background:linear-gradient(90deg,#8c52ff,#e6fc62);border-radius:999px}
.lp-mock-qg-meta{display:flex;justify-content:space-between;font-size:8px;color:#8b8794;font-weight:700}
.lp-features-secondary{display:grid;grid-template-columns:repeat(auto-fit,minmax(180px,1fr));gap:16px;padding:24px;background:#fff;border:1px solid #ececf2;border-radius:20px}
.lp-secondary-item{display:flex;align-items:center;gap:12px;padding:8px 4px}
.lp-secondary-item i{width:36px;height:36px;border-radius:10px;background:rgba(140,82,255,.1);color:#8c52ff;display:flex;align-items:center;justify-content:center;font-size:.9rem;flex-shrink:0}
.lp-secondary-item strong{font-size:.88rem;font-weight:700;color:#292633;line-height:1.3}
.lp-secondary-item span{display:block;font-size:.75rem;color:#8b8794;font-weight:500;margin-top:2px}

.lp-diff-grid{display:grid;grid-template-columns:repeat(3,1fr);gap:24px;margin-top:16px}
@media(max-width:900px){.lp-diff-grid{grid-template-columns:1fr}}
.lp-diff-card{background:rgba(255,255,255,.04);border:1px solid rgba(255,255,255,.1);border-radius:20px;padding:36px 28px;position:relative;transition:all .25s;backdrop-filter:blur(10px)}
.lp-diff-card:hover{transform:translateY(-4px);background:rgba(255,255,255,.06);border-color:rgba(230,252,98,.3)}
.lp-diff-icon{width:56px;height:56px;border-radius:14px;background:linear-gradient(135deg,#e6fc62,#c8d943);display:flex;align-items:center;justify-content:center;color:#310b7d;font-size:1.3rem;margin-bottom:20px}
.lp-diff-card h3{font-size:1.15rem;font-weight:800;color:#fff;letter-spacing:.02em;margin-bottom:10px}
.lp-diff-card p{font-size:.9rem;line-height:1.65;color:rgba(255,255,255,.7)}
.lp-diff-num{position:absolute;top:24px;right:28px;font-size:.72rem;font-weight:800;color:rgba(230,252,98,.5);letter-spacing:.15em}

.lp-audience-grid{display:grid;grid-template-columns:repeat(2,1fr);gap:20px}
@media(max-width:768px){.lp-audience-grid{grid-template-columns:1fr}}
.lp-audience-card{background:#fff;border:1px solid #ececf2;border-radius:18px;padding:28px;transition:all .25s;position:relative;overflow:hidden}
.lp-audience-card:hover{transform:translateY(-4px);box-shadow:0 8px 24px rgba(49,11,125,.08);border-color:rgba(140,82,255,.25)}
.lp-audience-card.highlight{background:linear-gradient(135deg,rgba(140,82,255,.06),rgba(230,252,98,.06));border-color:rgba(140,82,255,.25)}
.lp-audience-card.highlight::before{content:'';position:absolute;top:0;left:0;right:0;height:3px;background:linear-gradient(90deg,#8c52ff,#e6fc62,#8c52ff);background-size:200% 100%;animation:barShift 6s linear infinite}
.lp-audience-icon{width:44px;height:44px;border-radius:12px;background:linear-gradient(135deg,#8c52ff,#6f3ae0);color:#fff;display:flex;align-items:center;justify-content:center;font-size:1rem;margin-bottom:16px}
.lp-audience-card.highlight .lp-audience-icon{background:linear-gradient(135deg,#e6fc62,#c8d943);color:#310b7d}
.lp-audience-card h3{font-size:1.05rem;font-weight:800;margin-bottom:8px;color:#292633}
.lp-audience-card p{font-size:.9rem;color:#5a5668;line-height:1.6}

.lp-plan-card{max-width:560px;margin:0 auto;background:#fff;border:1px solid #ececf2;border-radius:24px;padding:44px 40px;position:relative;overflow:hidden;box-shadow:0 20px 48px rgba(49,11,125,.12)}
.lp-plan-card::before{content:'';position:absolute;top:0;left:0;right:0;height:4px;background:linear-gradient(90deg,#8c52ff,#e6fc62,#8c52ff);background-size:200% 100%;animation:barShift 6s linear infinite}
.lp-plan-head{text-align:center;margin-bottom:28px}
.lp-plan-badge{display:inline-block;font-size:.72rem;font-weight:800;text-transform:uppercase;letter-spacing:.08em;padding:5px 14px;border-radius:999px;background:rgba(230,252,98,.35);color:#4a5200;margin-bottom:16px}
.lp-plan-head h3{font-size:1.5rem;font-weight:800;letter-spacing:-.02em;margin-bottom:8px;color:#292633}
.lp-plan-head p{font-size:.9rem;color:#5a5668;line-height:1.55}
.lp-plan-features{list-style:none;padding:0;margin-bottom:28px;display:flex;flex-direction:column;gap:12px}
.lp-plan-features li{display:flex;align-items:center;gap:10px;font-size:.9rem;color:#5a5668;font-weight:500}
.lp-plan-features li i{color:#16a34a;font-size:.9rem;flex-shrink:0}
.lp-plan-note{text-align:center;font-size:.78rem;color:#8b8794;margin-top:16px;line-height:1.55}
.lp-plan-card .lp-btn{width:100%;justify-content:center}

.lp-cta{text-align:center;padding:80px 32px;background:linear-gradient(165deg,#310b7d,#1a0547);border-radius:28px;position:relative;overflow:hidden}
.lp-cta::before{content:'';position:absolute;top:-100px;left:50%;transform:translateX(-50%);width:400px;height:400px;border-radius:50%;background:radial-gradient(circle,rgba(140,82,255,.4) 0%,transparent 70%);pointer-events:none}
.lp-cta::after{content:'';position:absolute;bottom:-150px;right:-100px;width:400px;height:400px;border-radius:50%;background:radial-gradient(circle,rgba(230,252,98,.12) 0%,transparent 70%);pointer-events:none}
.lp-cta-mascot{position:relative;z-index:1;max-width:180px;margin:0 auto 24px;filter:drop-shadow(0 16px 40px rgba(0,0,0,.4))}
.lp-cta h2{position:relative;z-index:1;font-size:clamp(1.6rem,3.2vw,2.4rem);font-weight:800;letter-spacing:-.025em;color:#fff;line-height:1.2;margin-bottom:16px}
.lp-cta p{position:relative;z-index:1;font-size:1rem;color:rgba(255,255,255,.75);max-width:560px;margin:0 auto 32px;line-height:1.6}
.lp-cta .lp-btn{position:relative;z-index:1}
.lp-cta-note{position:relative;z-index:1;font-size:.85rem;color:rgba(255,255,255,.55);margin-top:20px;display:flex;align-items:center;justify-content:center;gap:8px}
.lp-cta-note i{color:#e6fc62}

.lp-faq{max-width:780px;margin:0 auto}
.lp-faq-item{background:#fff;border:1px solid #ececf2;border-radius:14px;margin-bottom:12px;overflow:hidden;transition:all .25s}
.lp-faq-item:hover{border-color:rgba(140,82,255,.25)}
.lp-faq-item.open{border-color:rgba(140,82,255,.35);box-shadow:0 2px 8px rgba(49,11,125,.06)}
.lp-faq-q{width:100%;display:flex;justify-content:space-between;align-items:center;gap:16px;padding:20px 24px;font-size:.98rem;font-weight:700;color:#292633;text-align:left;cursor:pointer;font-family:inherit;transition:color .2s;background:none;border:none}
.lp-faq-q:hover{color:#8c52ff}
.lp-faq-icon{width:28px;height:28px;border-radius:50%;background:rgba(140,82,255,.1);color:#8c52ff;display:flex;align-items:center;justify-content:center;font-size:.7rem;transition:transform .3s;flex-shrink:0}
.lp-faq-item.open .lp-faq-icon{transform:rotate(180deg);background:#8c52ff;color:#fff}
.lp-faq-a{max-height:0;overflow:hidden;transition:max-height .35s}
.lp-faq-a-inner{padding:0 24px 22px;font-size:.92rem;color:#5a5668;line-height:1.7}

.lp-footer{background:#0d0525;color:rgba(255,255,255,.65);padding:72px 0 32px}
.lp-footer-grid{display:grid;grid-template-columns:1.5fr 1fr 1fr 1fr;gap:48px;margin-bottom:48px}
@media(max-width:900px){.lp-footer-grid{grid-template-columns:1fr 1fr;gap:32px}}
@media(max-width:560px){.lp-footer-grid{grid-template-columns:1fr;gap:28px}}
.lp-footer-brand{display:flex;align-items:center;gap:10px;margin-bottom:16px}
.lp-footer-brand img{height:38px}
.lp-footer-brand span{font-size:1.05rem;font-weight:800;color:#fff;letter-spacing:-.03em}
.lp-footer-brand span em{color:#e6fc62;font-style:normal}
.lp-footer-brand-desc{font-size:.88rem;line-height:1.65;color:rgba(255,255,255,.55);max-width:340px}
.lp-footer-col h4{font-size:.82rem;font-weight:800;text-transform:uppercase;letter-spacing:.1em;color:#fff;margin-bottom:16px}
.lp-footer-col a{display:block;font-size:.85rem;color:rgba(255,255,255,.6);margin-bottom:10px;transition:color .2s}
.lp-footer-col a:hover{color:#e6fc62}
.lp-footer-bottom{border-top:1px solid rgba(255,255,255,.08);padding-top:24px;display:flex;justify-content:space-between;align-items:center;gap:16px;flex-wrap:wrap;font-size:.8rem;color:rgba(255,255,255,.4)}
.lp-footer-bottom a{color:rgba(255,255,255,.5);transition:color .2s}
.lp-footer-bottom a:hover{color:#e6fc62}
.lp-reveal{opacity:0;transform:translateY(24px);transition:opacity .7s cubic-bezier(.16,1,.3,1),transform .7s cubic-bezier(.16,1,.3,1)}
.lp-reveal.visible{opacity:1;transform:translateY(0)}
@media(prefers-reduced-motion:reduce){.lp-reveal{opacity:1;transform:none}}
</style>
</head>
<body class="landing-mode">

<svg style="position:absolute;width:0;height:0;" aria-hidden="true"><defs>
<linearGradient id="gradientCron" x1="0%" y1="0%" x2="100%" y2="100%"><stop offset="0%" stop-color="#8c52ff"/><stop offset="100%" stop-color="#310b7d"/></linearGradient>
<linearGradient id="vulpArcGrad" x1="0%" y1="0%" x2="100%" y2="100%"><stop offset="0%" stop-color="#8c52ff"/><stop offset="55%" stop-color="#b599ff"/><stop offset="100%" stop-color="#e6fc62"/></linearGradient>
</defs></svg>

<!-- ============ LANDING PAGE ============ -->
<div id="landingPage" class="lp-landing">
  <header class="lp-header" id="lpHeader">
    <div class="lp-container">
      <div class="lp-header-inner">
        <a href="#" class="lp-brand">
          <img src="https://res.cloudinary.com/dk8ta3dfy/image/upload/v1794088226/Mascote_estudantil_Vulpm_is_em_destaque_fvb5hb.png" alt="VULP+ Estudos" />
          <span class="lp-brand-text">VULP<span>+</span></span>
        </a>
        <nav class="lp-nav">
          <a href="#funcionalidades">Funcionalidades</a>
          <a href="#como-funciona">Como funciona</a>
          <a href="#beneficios">Benefícios</a>
          <a href="#planos">Planos</a>
          <a href="#faq">Dúvidas</a>
        </nav>
        <div class="lp-actions">
          <button type="button" class="lp-btn lp-btn-ghost lp-btn-login" data-auth="login">Entrar</button>
          <button type="button" class="lp-btn lp-btn-primary" data-auth="register">Começar agora</button>
          <button class="lp-hamburger" id="lpHamburger" aria-label="Abrir menu"><i class="fas fa-bars"></i></button>
        </div>
      </div>
    </div>
  </header>

  <div class="lp-mobile-menu" id="lpMobileMenu">
    <a href="#funcionalidades"><i class="fas fa-grip"></i> Funcionalidades</a>
    <a href="#como-funciona"><i class="fas fa-route"></i> Como funciona</a>
    <a href="#beneficios"><i class="fas fa-star"></i> Benefícios</a>
    <a href="#planos"><i class="fas fa-tag"></i> Planos</a>
    <a href="#faq"><i class="fas fa-circle-question"></i> Dúvidas</a>
    <div class="lp-mobile-actions">
      <button type="button" class="lp-btn lp-btn-ghost" data-auth="login">Entrar</button>
      <button type="button" class="lp-btn lp-btn-primary" data-auth="register">Começar agora</button>
    </div>
  </div>

  <section class="lp-hero">
    <div class="lp-container">
      <div class="lp-hero-grid">
        <div class="lp-hero-content">
          <div class="lp-hero-tag"><span class="lp-hero-tag-dot"></span> Plataforma de gestão para concurseiros</div>
          <h1 class="lp-h1">Sua aprovação merece mais do que horas de estudo. <span class="lp-accent">Merece estratégia.</span></h1>
          <p class="lp-lead">Organize sua rotina, planeje seus estudos, pratique questões e acompanhe sua evolução em um só lugar. Com o VULP+, você transforma seus esforços em uma preparação mais estratégica e organizada.</p>
          <div class="lp-hero-ctas">
            <button type="button" class="lp-btn lp-btn-primary lp-btn-lg" data-auth="register">Quero conhecer o VULP+ <i class="fas fa-arrow-right"></i></button>
            <button type="button" class="lp-btn lp-btn-ghost lp-btn-lg" data-auth="login">Já tenho uma conta</button>
          </div>
          <p class="lp-hero-note"><i class="fas fa-check-circle"></i> Menos tempo tentando organizar os estudos. Mais tempo estudando com direção.</p>
        </div>
        <div class="lp-hero-mockup">
          <div class="lp-hero-glow"></div>
          <div class="lp-browser">
            <div class="lp-browser-bar">
              <div class="lp-browser-dots"><span></span><span></span><span></span></div>
              <div class="lp-browser-url">vulpmais.app/dashboard</div>
            </div>
            <div class="lp-mini-app">
              <div class="lp-mini-side">
                <div class="lp-mini-side-icon active"><i class="fas fa-chart-pie"></i></div>
                <div class="lp-mini-side-icon"><i class="fas fa-book-open"></i></div>
                <div class="lp-mini-side-icon"><i class="fas fa-calendar-plus"></i></div>
                <div class="lp-mini-side-icon"><i class="fas fa-stopwatch"></i></div>
                <div class="lp-mini-side-icon"><i class="fas fa-flag"></i></div>
                <div class="lp-mini-side-icon"><i class="fas fa-file-lines"></i></div>
              </div>
              <div class="lp-mini-main">
                <div class="lp-mini-header">
                  <div class="lp-mini-hello">Bom dia, estudante 👋</div>
                  <div class="lp-mini-date">Hoje</div>
                </div>
                <div class="lp-mini-metrics">
                  <div class="lp-mini-metric"><div class="lp-mini-metric-label">Questões</div><div class="lp-mini-metric-val">142</div></div>
                  <div class="lp-mini-metric green"><div class="lp-mini-metric-label">Aproveitamento</div><div class="lp-mini-metric-val">84%</div></div>
                  <div class="lp-mini-metric gold"><div class="lp-mini-metric-label">Horas</div><div class="lp-mini-metric-val">36h</div></div>
                </div>
                <div class="lp-mini-chart">
                  <div class="lp-mini-chart-title">Evolução semanal</div>
                  <div class="lp-mini-bars">
                    <div class="lp-mini-bar" style="height:40%"></div>
                    <div class="lp-mini-bar" style="height:65%"></div>
                    <div class="lp-mini-bar" style="height:50%"></div>
                    <div class="lp-mini-bar" style="height:80%"></div>
                    <div class="lp-mini-bar" style="height:70%"></div>
                  </div>
                </div>
              </div>
            </div>
          </div>
          <div class="lp-float-badge">
            <div class="lp-float-badge-icon"><i class="fas fa-fire"></i></div>
            <div class="lp-float-badge-text"><strong>+7 dias seguidos</strong><span>Sequência ativa</span></div>
          </div>
        </div>
      </div>
    </div>
  </section>

  <section class="lp-section lp-section-light" id="problema">
    <div class="lp-container">
      <div class="lp-section-header lp-reveal">
        <div class="lp-eyebrow"><i class="fas fa-bullseye"></i> O problema</div>
        <h2 class="lp-h2">Você não precisa estudar mais desorganizado.<br/>Precisa estudar com método.</h2>
        <p class="lp-lead">A maioria dos concurseiros sabe que precisa estudar. O que falta, muitas vezes, é um sistema que ajude a organizar, executar e acompanhar a preparação.</p>
      </div>
      <div class="lp-problem-grid">
        <div class="lp-problem-card lp-reveal"><div class="lp-problem-card-icon"><i class="fas fa-question"></i></div><p>Não saber exatamente o que estudar em cada dia.</p></div>
        <div class="lp-problem-card lp-reveal"><div class="lp-problem-card-icon"><i class="fas fa-list"></i></div><p>Perder o controle das disciplinas e dos assuntos do edital.</p></div>
        <div class="lp-problem-card lp-reveal"><div class="lp-problem-card-icon"><i class="fas fa-chart-simple"></i></div><p>Resolver questões sem acompanhar o próprio desempenho.</p></div>
        <div class="lp-problem-card lp-reveal"><div class="lp-problem-card-icon"><i class="fas fa-repeat"></i></div><p>Estudar determinados conteúdos repetidamente e esquecer outros.</p></div>
        <div class="lp-problem-card lp-reveal"><div class="lp-problem-card-icon"><i class="fas fa-eye-slash"></i></div><p>Ter dificuldade para visualizar a evolução da preparação.</p></div>
        <div class="lp-problem-card lp-reveal"><div class="lp-problem-card-icon"><i class="fas fa-clock"></i></div><p>Gastar tempo criando planilhas e organizando informações manualmente.</p></div>
      </div>
      <div class="lp-solution-box lp-reveal">
        <p>O problema nem sempre é a falta de dedicação. Muitas vezes, é a falta de um sistema que ajude você a organizar, executar e acompanhar sua preparação. <br><br><i class="fas fa-arrow-down" style="color:#8c52ff"></i><br><br>O <strong>VULP+</strong> reúne as principais ferramentas de organização e acompanhamento dos estudos em um único ambiente.</p>
      </div>
    </div>
  </section>

  <section class="lp-section" id="como-funciona">
    <div class="lp-container">
      <div class="lp-section-header lp-reveal">
        <div class="lp-eyebrow"><i class="fas fa-route"></i> Como funciona</div>
        <h2 class="lp-h2">Da organização à evolução:<br/>sua preparação em um só lugar.</h2>
        <p class="lp-lead">Quatro passos simples que transformam a forma como você estuda — do planejamento até a análise dos seus resultados.</p>
      </div>
      <div class="lp-steps">
        <div class="lp-step lp-reveal"><div class="lp-step-num">01</div><h3>Organize suas disciplinas</h3><p>Cadastre ou selecione as disciplinas e os assuntos que fazem parte da sua preparação.</p></div>
        <div class="lp-step lp-reveal"><div class="lp-step-num">02</div><h3>Planeje sua rotina</h3><p>Organize sua semana, distribua as matérias e estabeleça metas de estudo.</p></div>
        <div class="lp-step lp-reveal"><div class="lp-step-num">03</div><h3>Pratique e registre</h3><p>Resolva questões, acompanhe acertos e erros e identifique os conteúdos que precisam de mais atenção.</p></div>
        <div class="lp-step lp-reveal"><div class="lp-step-num">04</div><h3>Analise sua evolução</h3><p>Utilize os indicadores e gráficos para acompanhar seu progresso e ajustar sua estratégia.</p></div>
      </div>
    </div>
  </section>

  <section class="lp-section lp-section-light" id="funcionalidades">
    <div class="lp-container">
      <div class="lp-section-header lp-reveal">
        <div class="lp-eyebrow"><i class="fas fa-grip"></i> Funcionalidades</div>
        <h2 class="lp-h2">Tudo o que você precisa para gerenciar sua preparação.</h2>
        <p class="lp-lead">Uma plataforma completa, construída do zero para o dia a dia do concurseiro sério.</p>
      </div>
      <div class="lp-feature-row lp-reveal">
        <div class="lp-feature-row-text">
          <div class="lp-eyebrow"><i class="fas fa-calendar-week"></i> Planejamento</div>
          <h3>Grade Inteligente: seu cronograma semanal, organizado.</h3>
          <p>Distribua as disciplinas na semana, visualize o que estudar em cada dia e acompanhe a execução do seu planejamento. Arraste blocos, registre o tempo real e mantenha o controle.</p>
          <ul class="lp-feature-list">
            <li><i class="fas fa-check"></i> Planejamento automático com base em importância e conhecimento</li>
            <li><i class="fas fa-check"></i> Grade semanal e mensal com drag &amp; drop</li>
            <li><i class="fas fa-check"></i> Registro de execução integrado ao cronômetro</li>
          </ul>
        </div>
        <div class="lp-feature-visual">
          <div class="lp-mock-week">
            <div class="lp-mock-day"><div class="lp-mock-day-title">Dom</div></div>
            <div class="lp-mock-day today"><div class="lp-mock-day-title">Seg</div><div class="lp-mock-block">Português</div><div class="lp-mock-block green">Questões</div></div>
            <div class="lp-mock-day"><div class="lp-mock-day-title">Ter</div><div class="lp-mock-block">Raciocínio</div></div>
            <div class="lp-mock-day"><div class="lp-mock-day-title">Qua</div><div class="lp-mock-block gold">Revisão</div><div class="lp-mock-block">Direito Adm.</div></div>
            <div class="lp-mock-day"><div class="lp-mock-day-title">Qui</div><div class="lp-mock-block">Informática</div></div>
            <div class="lp-mock-day"><div class="lp-mock-day-title">Sex</div><div class="lp-mock-block green">Simulado</div></div>
            <div class="lp-mock-day"><div class="lp-mock-day-title">Sáb</div><div class="lp-mock-block">Português</div></div>
          </div>
        </div>
      </div>
      <div class="lp-feature-row reverse lp-reveal">
        <div class="lp-feature-row-text">
          <div class="lp-eyebrow"><i class="fas fa-flag"></i> QG das Questões</div>
          <h3>Pratique com foco. Aprenda com retorno.</h3>
          <p>Importe questões no formato CESPE/CEBRASPE, responda no modo slide, receba feedback imediato e acompanhe seu aproveitamento em tempo real. Cada resposta atualiza automaticamente o desempenho da disciplina vinculada.</p>
          <ul class="lp-feature-list">
            <li><i class="fas fa-check"></i> Importação por texto, PDF ou gerador de prompt com IA</li>
            <li><i class="fas fa-check"></i> Modo Slide imersivo com feedback e comentários</li>
            <li><i class="fas fa-check"></i> Gamificação com moedas, sequência e conquistas</li>
          </ul>
        </div>
        <div class="lp-feature-visual">
          <div class="lp-mock-qg">
            <div class="lp-mock-qg-head"><span class="lp-mock-qg-chip">Questão 05</span><span style="font-size:9px;color:#16a34a;font-weight:800">✓ 84% aproveitamento</span></div>
            <div class="lp-mock-qg-text">A moralidade administrativa é princípio autônomo e vinculante previsto expressamente na Constituição Federal.</div>
            <div class="lp-mock-qg-btns"><div class="lp-mock-qg-btn correct">Certo</div><div class="lp-mock-qg-btn">Errado</div></div>
            <div class="lp-mock-qg-bar"><div class="lp-mock-qg-fill"></div></div>
            <div class="lp-mock-qg-meta"><span>● 142 questões</span><span>● 84% acertos</span><span>🔥 7 dias</span></div>
          </div>
        </div>
      </div>
      <div class="lp-features-grid">
        <div class="lp-feature-card lp-reveal"><div class="lp-feature-icon"><i class="fas fa-chart-pie"></i></div><h3>Dashboard inteligente</h3><p>Visão completa da preparação: indicadores, desempenho, evolução e gráficos — em um único painel.</p></div>
        <div class="lp-feature-card lp-reveal"><div class="lp-feature-icon"><i class="fas fa-book-open"></i></div><h3>Controle de disciplinas</h3><p>Gerencie disciplinas e assuntos. Acompanhe o progresso e identifique o que precisa de mais atenção.</p></div>
        <div class="lp-feature-card lp-reveal"><div class="lp-feature-icon"><i class="fas fa-stopwatch"></i></div><h3>Cronômetro integrado</h3><p>Registre sessões reais de estudo. O tempo é contabilizado no seu ciclo e na sua grade automaticamente.</p></div>
        <div class="lp-feature-card lp-reveal"><div class="lp-feature-icon"><i class="fas fa-sync-alt"></i></div><h3>Ciclos de estudo</h3><p>Construa ciclos automáticos ou manuais e acompanhe quantas voltas já completou.</p></div>
        <div class="lp-feature-card lp-reveal"><div class="lp-feature-icon"><i class="fas fa-rotate"></i></div><h3>Central de revisões</h3><p>Programe revisões de 24h, 7 e 30 dias. Mantenha o conteúdo revisado e a retenção alta.</p></div>
        <div class="lp-feature-card lp-reveal"><div class="lp-feature-icon"><i class="fas fa-file-lines"></i></div><h3>Relatórios completos</h3><p>Analise tempo por disciplina, tipo de atividade e exporte relatórios em CSV.</p></div>
      </div>
      <div class="lp-features-secondary lp-reveal">
        <div class="lp-secondary-item"><i class="fas fa-bullseye"></i><div><strong>Modo Foco</strong><span>Tela cheia imersiva</span></div></div>
        <div class="lp-secondary-item"><i class="fas fa-file-pdf"></i><div><strong>Leitor de PDFs</strong><span>Controle de leitura</span></div></div>
        <div class="lp-secondary-item"><i class="fas fa-scale-balanced"></i><div><strong>Leis e legislação</strong><span>Acompanhe leituras</span></div></div>
        <div class="lp-secondary-item"><i class="fas fa-link"></i><div><strong>Links importantes</strong><span>Centralize fontes</span></div></div>
        <div class="lp-secondary-item"><i class="fas fa-database"></i><div><strong>Backup seguro</strong><span>Exporte e importe</span></div></div>
        <div class="lp-secondary-item"><i class="fas fa-robot"></i><div><strong>Gerador de prompt IA</strong><span>Monte questões</span></div></div>
      </div>
    </div>
  </section>

  <section class="lp-section lp-section-dark" id="beneficios">
    <div class="lp-container">
      <div class="lp-section-header lp-reveal">
        <div class="lp-eyebrow"><i class="fas fa-star"></i> O diferencial</div>
        <h2 class="lp-h2">Não basta estudar. É preciso saber onde você está evoluindo.</h2>
        <p class="lp-lead">Três pilares que tornam a preparação com o VULP+ mais inteligente — e mais honesta com o seu progresso.</p>
      </div>
      <div class="lp-diff-grid">
        <div class="lp-diff-card lp-reveal"><span class="lp-diff-num">01</span><div class="lp-diff-icon"><i class="fas fa-eye"></i></div><h3>VISÃO</h3><p>Tenha clareza sobre sua preparação. Saiba o que já estudou, o que falta estudar e como está seu desempenho em cada disciplina.</p></div>
        <div class="lp-diff-card lp-reveal"><span class="lp-diff-num">02</span><div class="lp-diff-icon"><i class="fas fa-diagram-project"></i></div><h3>LÓGICA</h3><p>Organize suas prioridades com base na incidência dos conteúdos, no desempenho e nos seus objetivos de aprovação.</p></div>
        <div class="lp-diff-card lp-reveal"><span class="lp-diff-num">03</span><div class="lp-diff-icon"><i class="fas fa-arrow-trend-up"></i></div><h3>PROGRESSO</h3><p>Acompanhe sua evolução, identifique dificuldades e tome decisões mais inteligentes ao longo de toda a preparação.</p></div>
      </div>
    </div>
  </section>

  <section class="lp-section" id="para-quem">
    <div class="lp-container">
      <div class="lp-section-header lp-reveal">
        <div class="lp-eyebrow"><i class="fas fa-users"></i> Para quem é</div>
        <h2 class="lp-h2">Uma plataforma para quem leva a aprovação a sério.</h2>
        <p class="lp-lead">O VULP+ foi pensado para concurseiros em diferentes momentos da jornada — do primeiro edital ao pós-prova.</p>
      </div>
      <div class="lp-audience-grid">
        <div class="lp-audience-card lp-reveal"><div class="lp-audience-icon"><i class="fas fa-seedling"></i></div><h3>Quem está começando</h3><p>Precisa organizar a rotina e construir uma base de estudos consistente, sem se perder entre disciplinas e materiais.</p></div>
        <div class="lp-audience-card lp-reveal"><div class="lp-audience-icon"><i class="fas fa-graduation-cap"></i></div><h3>Quem já estuda há algum tempo</h3><p>Quer acompanhar o desempenho, controlar assuntos e melhorar a eficiência da preparação com dados objetivos.</p></div>
        <div class="lp-audience-card lp-reveal"><div class="lp-audience-icon"><i class="fas fa-fire"></i></div><h3>Quem está no pós-edital</h3><p>Precisa de organização, controle de prioridades e acompanhamento mais próximo da evolução até a prova.</p></div>
        <div class="lp-audience-card highlight lp-reveal"><div class="lp-audience-icon"><i class="fas fa-briefcase"></i></div><h3>Concursos administrativos</h3><p>Preparação organizada para cargos de nível médio e superior, especialmente na área administrativa — federal, estadual e municipal.</p></div>
      </div>
    </div>
  </section>

  <section class="lp-section lp-section-light" id="planos">
    <div class="lp-container">
      <div class="lp-section-header lp-reveal">
        <div class="lp-eyebrow"><i class="fas fa-tag"></i> Acesso</div>
        <h2 class="lp-h2">Sua preparação merece uma estrutura melhor.</h2>
        <p class="lp-lead">Acesse a plataforma completa e comece a estudar com método. Sem burocracia e sem compromisso de longo prazo.</p>
      </div>
      <div class="lp-plan-card lp-reveal">
        <div class="lp-plan-head">
          <div class="lp-plan-badge">Acesso completo</div>
          <h3>VULP+ Estudos</h3>
          <p>Todas as funcionalidades em uma única conta, acessível em computador, tablet e celular.</p>
        </div>
        <ul class="lp-plan-features">
          <li><i class="fas fa-check-circle"></i> Dashboard inteligente com gráficos e indicadores</li>
          <li><i class="fas fa-check-circle"></i> Controle ilimitado de disciplinas e assuntos</li>
          <li><i class="fas fa-check-circle"></i> Grade Inteligente com planejamento automático</li>
          <li><i class="fas fa-check-circle"></i> QG das Questões com importação por texto, PDF e IA</li>
          <li><i class="fas fa-check-circle"></i> Cronômetro, ciclos e central de revisões</li>
          <li><i class="fas fa-check-circle"></i> Relatórios completos e exportação CSV</li>
          <li><i class="fas fa-check-circle"></i> Modo Foco imersivo com tela cheia</li>
          <li><i class="fas fa-check-circle"></i> Leitor de PDFs, leis e central de links</li>
          <li><i class="fas fa-check-circle"></i> Backup e restauração de dados</li>
        </ul>
        <button type="button" class="lp-btn lp-btn-primary lp-btn-lg" data-auth="register">Criar minha conta agora <i class="fas fa-arrow-right"></i></button>
        <p class="lp-plan-note">Ao criar sua conta você concorda com nossos Termos de Uso e Política de Privacidade.</p>
      </div>
    </div>
  </section>

  <section class="lp-section" id="comecar">
    <div class="lp-container">
      <div class="lp-cta lp-reveal">
        <img src="https://res.cloudinary.com/dk8ta3dfy/image/upload/v1794088226/Mascote_estudantil_Vulpm_is_em_destaque_fvb5hb.png" alt="VULP+ Estudos" class="lp-cta-mascot" />
        <h2>Você já tem o objetivo.<br/>Agora tenha uma estratégia para chegar lá.</h2>
        <p>Cada hora de estudo importa. Organize sua rotina, acompanhe seu desempenho e transforme sua preparação em uma jornada com mais clareza, direção e consistência.</p>
        <button type="button" class="lp-btn lp-btn-lime lp-btn-xl" data-auth="register">COMECE SUA JORNADA COM O VULP+ <i class="fas fa-arrow-right"></i></button>
        <p class="lp-cta-note"><i class="fas fa-check-circle"></i> Organização, planejamento e evolução em um só lugar.</p>
      </div>
    </div>
  </section>

  <section class="lp-section lp-section-light" id="faq">
    <div class="lp-container">
      <div class="lp-section-header lp-reveal">
        <div class="lp-eyebrow"><i class="fas fa-circle-question"></i> Dúvidas frequentes</div>
        <h2 class="lp-h2">Perguntas que costumam aparecer antes de começar.</h2>
        <p class="lp-lead">Reunimos as dúvidas mais comuns. Se a sua não estiver aqui, fale com o suporte.</p>
      </div>
      <div class="lp-faq">
        <div class="lp-faq-item lp-reveal"><button class="lp-faq-q">O que é o VULP+?<span class="lp-faq-icon"><i class="fas fa-chevron-down"></i></span></button><div class="lp-faq-a"><div class="lp-faq-a-inner">O VULP+ é uma plataforma de gestão de estudos para concursos públicos. Ele reúne organização de disciplinas, planejamento semanal, cronômetro, ciclos, central de revisões, QG das Questões, relatórios e muito mais — em um só ambiente.</div></div></div>
        <div class="lp-faq-item lp-reveal"><button class="lp-faq-q">Para quais concursos posso utilizar a plataforma?<span class="lp-faq-icon"><i class="fas fa-chevron-down"></i></span></button><div class="lp-faq-a"><div class="lp-faq-a-inner">O VULP+ funciona para qualquer concurso público. Você pode cadastrar suas próprias disciplinas e assuntos de acordo com o edital do seu certame — federal, estadual, municipal, área administrativa, jurídica, fiscal, policial ou qualquer outra.</div></div></div>
        <div class="lp-faq-item lp-reveal"><button class="lp-faq-q">Preciso ter experiência com ferramentas de organização?<span class="lp-faq-icon"><i class="fas fa-chevron-down"></i></span></button><div class="lp-faq-a"><div class="lp-faq-a-inner">Não. A plataforma foi desenhada para ser usada por quem nunca teve contato com planilhas ou ferramentas de produtividade. Tudo é feito com poucos cliques.</div></div></div>
        <div class="lp-faq-item lp-reveal"><button class="lp-faq-q">Posso cadastrar minhas próprias disciplinas e assuntos?<span class="lp-faq-icon"><i class="fas fa-chevron-down"></i></span></button><div class="lp-faq-a"><div class="lp-faq-a-inner">Sim. Você tem controle total sobre as disciplinas e assuntos do seu edital.</div></div></div>
        <div class="lp-faq-item lp-reveal"><button class="lp-faq-q">Consigo acompanhar meu desempenho por assunto?<span class="lp-faq-icon"><i class="fas fa-chevron-down"></i></span></button><div class="lp-faq-a"><div class="lp-faq-a-inner">Sim. Cada assunto tem seu próprio histórico de acertos, erros e percentual de aproveitamento.</div></div></div>
        <div class="lp-faq-item lp-reveal"><button class="lp-faq-q">O VULP+ possui banco de questões?<span class="lp-faq-icon"><i class="fas fa-chevron-down"></i></span></button><div class="lp-faq-a"><div class="lp-faq-a-inner">O VULP+ permite importar questões no formato CESPE/CEBRASPE, colar textos ou PDFs, e oferece um gerador de prompt com IA.</div></div></div>
        <div class="lp-faq-item lp-reveal"><button class="lp-faq-q">Posso utilizar a plataforma no computador e no celular?<span class="lp-faq-icon"><i class="fas fa-chevron-down"></i></span></button><div class="lp-faq-a"><div class="lp-faq-a-inner">Sim. O VULP+ é totalmente responsivo: funciona em computadores, notebooks, tablets e celulares.</div></div></div>
        <div class="lp-faq-item lp-reveal"><button class="lp-faq-q">Como faço para criar minha conta?<span class="lp-faq-icon"><i class="fas fa-chevron-down"></i></span></button><div class="lp-faq-a"><div class="lp-faq-a-inner">Clique em "Começar agora" em qualquer parte da página. Você será direcionado para o cadastro.</div></div></div>
        <div class="lp-faq-item lp-reveal"><button class="lp-faq-q">Como funciona o acesso aos planos?<span class="lp-faq-icon"><i class="fas fa-chevron-down"></i></span></button><div class="lp-faq-a"><div class="lp-faq-a-inner">O cadastro é gratuito e imediato. Ao criar sua conta, você tem acesso à plataforma completa.</div></div></div>
        <div class="lp-faq-item lp-reveal"><button class="lp-faq-q">Como entro em contato com o suporte?<span class="lp-faq-icon"><i class="fas fa-chevron-down"></i></span></button><div class="lp-faq-a"><div class="lp-faq-a-inner">O suporte está disponível dentro da plataforma, na área de contato e na Central de Ajuda.</div></div></div>
      </div>
    </div>
  </section>

  <footer class="lp-footer">
    <div class="lp-container">
      <div class="lp-footer-grid">
        <div>
          <div class="lp-footer-brand">
            <img src="https://res.cloudinary.com/dk8ta3dfy/image/upload/v1794088226/Mascote_estudantil_Vulpm_is_em_destaque_fvb5hb.png" alt="VULP+" />
            <span>VULP<em>+</em> Estudos</span>
          </div>
          <p class="lp-footer-brand-desc">Plataforma inteligente de organização, planejamento e acompanhamento de estudos para concursos públicos. Sua aprovação merece estratégia.</p>
        </div>
        <div class="lp-footer-col">
          <h4>Plataforma</h4>
          <a href="#" data-auth="login">Entrar</a>
          <a href="#" data-auth="register">Criar conta</a>
          <a href="#funcionalidades">Funcionalidades</a>
          <a href="#como-funciona">Como funciona</a>
        </div>
        <div class="lp-footer-col">
          <h4>Recursos</h4>
          <a href="#beneficios">Benefícios</a>
          <a href="#para-quem">Para quem é</a>
          <a href="#planos">Acesso</a>
          <a href="#faq">Dúvidas</a>
        </div>
        <div class="lp-footer-col">
          <h4>Legal</h4>
          <a href="#termos">Termos de uso</a>
          <a href="#privacidade">Política de privacidade</a>
          <a href="#" data-auth="login">Suporte</a>
        </div>
      </div>
      <div class="lp-footer-bottom">
        <span>© <span id="lpYear"></span> VULP+ Estudos. Todos os direitos reservados.</span>
        <span>Feito para quem leva a aprovação a sério.</span>
      </div>
    </div>
  </footer>
</div>
<!-- ============ FIM LANDING ============ -->

<!-- Splash -->
<div class="splash-overlay" id="splashOverlay">
  <div class="splash-content">
    <div class="splash-logo"><img src="https://res.cloudinary.com/dk8ta3dfy/image/upload/v1794088226/Mascote_estudantil_Vulpm_is_em_destaque_fvb5hb.png" alt="VULP+ Estudos" class="splash-logo-img" /></div>
    <div class="splash-spinner"></div>
    <p class="splash-message">Preparando seu ambiente de estudos...</p>
  </div>
</div>

<!-- Login -->
<div class="login-overlay hidden" id="loginOverlay">
  <div class="login-shell">
    <aside class="login-left">
      <div class="login-brand"><img src="https://res.cloudinary.com/dk8ta3dfy/image/upload/v1794088226/Mascote_estudantil_Vulpm_is_em_destaque_fvb5hb.png" alt="VULP+ Estudos" /></div>
      <div class="login-form-wrap">
        <div class="login-form-header">
          <h1 class="login-title">Bem-vindo ao VULP+ Estudos</h1>
          <p class="login-subtitle">Entre ou crie sua conta para continuar sua jornada.</p>
        </div>
        <div class="login-tabs">
          <button type="button" class="login-tab active" data-tab="login">Entrar</button>
          <button type="button" class="login-tab" data-tab="register">Criar conta</button>
        </div>
        <form id="loginForm" novalidate>
          <div class="login-field">
            <label for="loginUser">E-mail ou usuário</label>
            <div class="login-input-wrap">
              <i class="fas fa-user login-input-icon"></i>
              <input type="text" id="loginUser" placeholder="Digite seu e-mail ou usuário" autocomplete="username" spellcheck="false" autocapitalize="off" />
            </div>
          </div>
          <div class="login-field">
            <label for="loginPass">Senha</label>
            <div class="login-input-wrap">
              <i class="fas fa-lock login-input-icon"></i>
              <input type="password" id="loginPass" placeholder="Digite sua senha" autocomplete="current-password" />
              <button type="button" class="toggle-pass" id="togglePass" aria-label="Mostrar senha"><i class="fas fa-eye"></i></button>
            </div>
          </div>
          <div class="login-error" id="loginError" role="alert"></div>
          <button type="submit" class="btn-login" id="btnLoginSubmit"><span>Entrar</span><i class="fas fa-arrow-right-to-bracket"></i></button>
          <div style="text-align:right;margin-top:10px;">
            <button type="button" id="btnForgotPass" style="background:none;border:none;color:rgba(255,255,255,.6);font-size:.78rem;font-weight:500;cursor:pointer;font-family:inherit;">Esqueci minha senha</button>
          </div>
        </form>
        <form id="registerForm" novalidate style="display:none;">
          <div class="login-field"><label for="regName">Nome</label><div class="login-input-wrap"><i class="fas fa-user login-input-icon"></i><input type="text" id="regName" placeholder="Seu nome completo" autocomplete="name" /></div></div>
          <div class="login-field"><label for="regEmail">E-mail</label><div class="login-input-wrap"><i class="fas fa-envelope login-input-icon"></i><input type="email" id="regEmail" placeholder="seu@email.com" autocomplete="email" /></div></div>
          <div class="login-field"><label for="regPass">Senha (mín. 8 caracteres)</label><div class="login-input-wrap"><i class="fas fa-lock login-input-icon"></i><input type="password" id="regPass" placeholder="Mínimo 8 caracteres" autocomplete="new-password" /></div></div>
          <div class="login-field"><label for="regPassConfirm">Confirmar senha</label><div class="login-input-wrap"><i class="fas fa-lock login-input-icon"></i><input type="password" id="regPassConfirm" placeholder="Repita a senha" autocomplete="new-password" /></div></div>
          <div class="login-error" id="registerError" role="alert"></div>
          <button type="submit" class="btn-login" id="btnRegisterSubmit"><span>Criar minha conta</span><i class="fas fa-user-plus"></i></button>
        </form>
        <div class="login-back">
          <button type="button" id="btnBackToLanding"><i class="fas fa-arrow-left"></i> Voltar ao site</button>
          <button type="button" id="btnSkipLogin" style="opacity:.6;font-size:.72rem;"><i class="fas fa-user-shield"></i> Acesso rápido (convidado)</button>
        </div>
      </div>
      <div class="login-left-footer">© <span id="loginYear"></span> VULP+ Estudos</div>
    </aside>
    <aside class="login-right" aria-hidden="true"><div class="login-right-overlay"></div></aside>
  </div>
</div>

<!-- Welcome -->
<div class="welcome-overlay hidden" id="welcomeOverlay">
  <div class="welcome-card">
    <img class="welcome-char" src="https://res.cloudinary.com/dk8ta3dfy/image/upload/v1794088226/Mascote_estudantil_Vulpm_is_em_destaque_fvb5hb.png" alt="Boas-vindas" />
    <h2 class="welcome-title">Bem-vindo ao VULP+ Estudos!</h2>
    <p class="welcome-message">Seu ambiente de estudos está pronto! 🎯</p>
    <p class="welcome-sub"><strong>Novo:</strong> Landing page integrada, barra lateral profissional fixa e retrátil, gráfico radar, programação diária integrada e QG reorganizado.</p>
    <button class="welcome-btn" id="welcomeBtn"><i class="fas fa-check"></i> Entendi, vamos estudar!</button>
  </div>
</div>

<!-- Loading -->
<div class="vulp-loading-overlay" id="vulpLoadingOverlay" role="status" aria-live="polite" aria-hidden="true">
  <div class="vulp-loading-card">
    <div class="vulp-loading-ring">
      <svg viewBox="0 0 100 100" aria-hidden="true"><circle class="track" cx="50" cy="50" r="32"/><circle class="arc" cx="50" cy="50" r="32"/></svg>
      <div class="vulp-loading-icon"><i class="fas fa-bolt"></i></div>
    </div>
    <div class="vulp-loading-text" id="vulpLoadingText">Carregando...</div>
    <div class="vulp-loading-bar" aria-hidden="true"><span></span></div>
    <div class="vulp-loading-sub">VULP+ · Gestão de Estudos</div>
  </div>
</div>

<!-- Foco -->
<div class="foco-overlay" id="focoOverlay">
  <div class="foco-box">
    <img class="foco-logo" src="https://res.cloudinary.com/dk8ta3dfy/image/upload/v1794088226/Mascote_estudantil_Vulpm_is_em_destaque_fvb5hb.png" alt="VULP+ Estudos" />
    <div class="foco-tag">Modo Foco</div>
    <div class="foco-disciplina-nome" id="focoDisciplina">Nenhuma disciplina</div>
    <div class="foco-assunto-nome" id="focoAssunto"></div>
    <div class="foco-cronometro-wrap">
      <svg viewBox="0 0 120 120"><circle class="foco-bg-circle" cx="60" cy="60" r="52"/><circle class="foco-progress-circle" id="focoCircle" cx="60" cy="60" r="52" stroke-dasharray="326.73" stroke-dashoffset="0"/></svg>
      <div class="foco-cronometro-tempo">
        <div class="foco-time-display" id="focoTempo">00:00:00</div>
        <div class="foco-status-txt" id="focoStatusTxt">Pronto para começar</div>
      </div>
    </div>
    <div class="foco-controles">
      <button class="btn btn-success" id="focoStartBtn"><i class="fas fa-play"></i> Iniciar</button>
      <button class="btn btn-primary" id="focoPauseBtn" style="display:none;"><i class="fas fa-pause"></i> Pausar</button>
      <button class="btn btn-primary" id="focoResumeBtn" style="display:none;"><i class="fas fa-play"></i> Continuar</button>
      <button class="btn btn-danger" id="focoStopBtn" style="display:none;"><i class="fas fa-stop"></i> Finalizar</button>
      <button class="btn btn-outline" id="focoResetBtn"><i class="fas fa-undo"></i> Zerar</button>
    </div>
    <div class="foco-sair"><button class="btn" id="focoSairBtn"><i class="fas fa-times"></i> Sair do foco</button></div>
  </div>
</div>

<!-- App -->
<div class="app-container" id="appContainer" style="display:none;">
  <aside class="sidebar" id="sidebar">
    <button class="sidebar-collapse-btn" id="sidebarCollapseBtn" title="Recolher menu" aria-label="Recolher menu"><i class="fas fa-chevron-left"></i></button>
    <div class="sidebar-logo"><img src="https://res.cloudinary.com/dk8ta3dfy/image/upload/v1794088226/Mascote_estudantil_Vulpm_is_em_destaque_fvb5hb.png" alt="VULP+ Estudos" class="sidebar-logo-img" /></div>
    <nav class="sidebar-nav">
      <div class="menu-label">Principal</div>
      <a class="nav-item active" data-page="dashboard"><i class="fas fa-chart-pie"></i><span>Dashboard</span></a>
      <a class="nav-item" data-page="disciplinas"><i class="fas fa-book-open"></i><span>Disciplinas</span></a>
      <a class="nav-item" data-page="cronograma"><i class="fas fa-calendar-plus"></i><span>Cronograma</span></a>
      <a class="nav-item" data-page="cronometro"><i class="fas fa-stopwatch"></i><span>Cronômetro</span></a>
      <a class="nav-item" data-page="qg"><i class="fas fa-flag"></i><span>QG das Questões</span></a>
      <a class="nav-item" data-page="relatorios"><i class="fas fa-file-lines"></i><span>Relatórios</span></a>
      <div class="menu-label">Materiais</div>
      <a class="nav-item" data-page="pdfs"><i class="fas fa-file-pdf"></i><span>PDFs</span></a>
      <a class="nav-item" data-page="leis"><i class="fas fa-scale-balanced"></i><span>Leis</span></a>
      <a class="nav-item" data-page="links"><i class="fas fa-link"></i><span>Links</span></a>
      <a class="nav-item" data-page="ia"><i class="fas fa-robot"></i><span>IA</span></a>
      <div class="menu-label">Sistema</div>
      <a class="nav-item" data-page="backup"><i class="fas fa-database"></i><span>Backup</span></a>
      <a class="nav-item" data-page="configuracoes"><i class="fas fa-sliders"></i><span>Configurações</span></a>
    </nav>
    <div class="sidebar-footer">
      <button class="btn-logout" id="btnLogout"><i class="fas fa-right-from-bracket"></i> Sair</button>
      <div class="version-info">VULP+ Estudos v4.1 · Premium</div>
    </div>
  </aside>

  <div class="main-wrapper">
    <header class="header">
      <div class="header-left">
        <button class="hamburger" id="hamburgerBtn"><i class="fas fa-bars"></i></button>
        <img src="https://res.cloudinary.com/dk8ta3dfy/image/upload/v1794088226/Mascote_estudantil_Vulpm_is_em_destaque_fvb5hb.png" alt="VULP+" class="header-logo-collapsed" />
        <div class="header-title" id="headerTitle">Dashboard</div>
      </div>
      <div class="header-right">
        <div id="streakBadge" style="display:none;background:linear-gradient(135deg,#e6fc62,#c8d943);color:#310b7d;padding:4px 12px;border-radius:999px;font-size:.75rem;font-weight:800;align-items:center;gap:6px;box-shadow:0 3px 10px rgba(230,252,98,.45);"><i class="fas fa-fire"></i><span id="streakText">0</span></div>
        <button class="icon-btn" id="helpButton" title="Como usar?"><i class="fas fa-circle-question"></i></button>
        <button class="icon-btn" id="themeToggle" title="Alternar tema"><i class="fas fa-moon"></i></button>
        <div class="header-user">
          <div class="user-avatar" id="userAvatar">C</div>
          <div class="user-info">
            <strong id="userNameHeader">Estudante</strong>
            <span id="headerProgress">0h estudadas</span>
          </div>
        </div>
      </div>
    </header>

    <main class="content" id="content">
      <!-- DASHBOARD -->
      <section class="page active" id="page-dashboard">
        <div class="page-hero"><h1 id="dashGreeting">Olá, estudante 👋</h1><p id="dashSub">Veja seu progresso e continue firme na jornada.</p></div>
        <div class="global-filter" id="globalFilter">
          <button data-range="hoje">Hoje</button>
          <button data-range="7d" class="active">7 dias</button>
          <button data-range="30d">30 dias</button>
          <button data-range="90d">90 dias</button>
          <button data-range="mes_atual">Este mês</button>
          <button data-range="mes_anterior">Mês anterior</button>
          <button data-range="custom">Personalizado</button>
          <span class="custom-range" id="customRange">
            <input type="date" id="customRangeIni">
            <span>até</span>
            <input type="date" id="customRangeFim">
            <button class="btn btn-sm btn-primary" id="customRangeAplicar">Aplicar</button>
          </span>
        </div>
        <div class="section-block" id="programacaoHojeBlock">
          <div class="section-header">
            <h2><i class="fas fa-calendar-day"></i> Minha programação de hoje</h2>
            <button class="btn-link" onclick="App.navigateTo('cronograma')">Ir para Cronograma <i class="fas fa-arrow-right"></i></button>
          </div>
          <div id="programacaoHojeContainer"></div>
        </div>
        <div class="metrics-grid" id="metricsGrid"></div>
        <div class="charts-filters">
          <div class="charts-filters-title"><i class="fas fa-filter"></i> Filtros da análise</div>
          <div class="charts-filters-grid" id="chartsFiltersGrid"></div>
        </div>
        <div class="section-block">
          <div class="section-header"><h2><i class="fas fa-chart-pie"></i> Visão geral do desempenho</h2><span class="subtitle" id="chartsPeriodoLabel">Todo o período</span></div>
          <div class="charts-grid">
            <div class="chart-card full-width">
              <div class="chart-header"><h3><i class="fas fa-chart-line"></i> Evolução das horas estudadas</h3>
                <div class="chart-toggle" id="linePeriodToggle"><button data-days="7">7d</button><button data-days="30" class="active">30d</button><button data-days="90">90d</button><button data-days="0">Tudo</button></div>
              </div>
              <div class="chart-body tall"><canvas id="chartEvolucao"></canvas></div>
            </div>
            <div class="chart-card"><div class="chart-header"><h3><i class="fas fa-chart-column"></i> Tempo por disciplina</h3></div><div class="chart-body"><canvas id="chartDisciplinas"></canvas></div></div>
            <div class="chart-card"><div class="chart-header"><h3><i class="fas fa-chart-pie"></i> Distribuição por tipo</h3></div><div class="chart-body"><canvas id="chartTipos"></canvas></div></div>
            <div class="chart-card full-width">
              <div class="chart-header"><h3><i class="fas fa-bullseye"></i> Disciplinas mais estudadas (Radar)</h3><span class="chart-sub" id="radarPeriodoLabel">Período atual</span></div>
              <div class="chart-body tall"><canvas id="chartRadarDisciplinas"></canvas></div>
            </div>
            <div class="chart-card full-width">
              <div class="chart-header"><h3><i class="fas fa-calendar-check"></i> Mapa de atividade (últimos 12 meses)</h3></div>
              <div class="heatmap-wrap"><div class="heatmap-grid" id="heatmapGrid"></div></div>
              <div class="heatmap-legend"><span>Menos</span><span class="box"></span><span class="box l1"></span><span class="box l2"></span><span class="box l3"></span><span class="box l4"></span><span>Mais</span></div>
            </div>
          </div>
        </div>
        <div class="section-block">
          <div class="section-header"><h2><i class="fas fa-chart-simple"></i> Desempenho por disciplina</h2></div>
          <div class="desempenho-list" id="desempenhoDisciplinas"></div>
        </div>
        <div class="section-block">
          <div class="section-header"><h2><i class="fas fa-lightbulb"></i> Análise Inteligente</h2></div>
          <div class="insights-grid" id="insightsContainer"></div>
        </div>
      </section>

      <!-- DISCIPLINAS -->
      <section class="page" id="page-disciplinas">
        <div class="page-header">
          <h1><i class="fas fa-book-open"></i> Disciplinas e Assuntos</h1>
          <div style="display:flex;gap:8px;flex-wrap:wrap;">
            <button class="btn btn-primary" id="btnNovaDisciplina"><i class="fas fa-plus"></i> Nova Disciplina</button>
            <button class="btn btn-outline" id="btnExpandirTudo"><i class="fas fa-expand-alt"></i> Expandir</button>
            <button class="btn btn-outline" id="btnRecolherTudo"><i class="fas fa-compress-alt"></i> Recolher</button>
          </div>
        </div>
        <div class="filtros-panel">
          <div class="filtro-group"><label>Filtro</label>
            <select id="filtroClassif">
              <option value="todos">Todos</option>
              <option value="excelente">Excelente</option>
              <option value="muito-bom">Muito Bom</option>
              <option value="bom">Bom</option>
              <option value="regular">Regular</option>
              <option value="baixo">Baixo</option>
              <option value="muito-baixo">Muito Baixo</option>
              <option value="nao-avaliado">Não avaliados</option>
              <option value="abaixo-meta">Abaixo da meta</option>
            </select>
          </div>
          <div class="filtro-group"><label>Ordenar</label>
            <select id="filtroOrdem">
              <option value="original">Ordem do edital</option>
              <option value="maior-pct">Maior % acertos</option>
              <option value="menor-pct">Menor % acertos</option>
              <option value="maior-questoes">Mais questões</option>
              <option value="menor-questoes">Menos questões</option>
              <option value="ultima-atualizacao">Última atualização</option>
            </select>
          </div>
          <div class="filtro-group" style="min-width:200px;flex:2;"><label>Buscar</label><input type="text" id="filtroBusca" placeholder="Buscar assunto..."></div>
        </div>
        <div id="disciplinasMetrics" class="metrics-grid" style="margin-bottom:20px;"></div>
        <div id="disciplinasContainer"></div>
      </section>

      <!-- CRONOGRAMA -->
      <section class="page" id="page-cronograma">
        <div class="page-header"><h1><i class="fas fa-calendar-plus"></i> Cronograma</h1><span class="subtitle">Ciclos de Estudo + Grade Inteligente</span></div>
        <div class="cron-tabs">
          <button class="cron-tab active" data-cron-tab="ciclos"><i class="fas fa-sync-alt"></i> Ciclos de Estudo</button>
          <button class="cron-tab" data-cron-tab="agenda"><i class="fas fa-calendar-week"></i> Grade Inteligente</button>
        </div>
        <div id="cronCiclosView"></div>
        <div id="cronAgendaView" style="display:none;">
          <div class="grade-toolbar">
            <div class="grade-nav">
              <button class="btn btn-sm btn-outline" id="gradeNavPrev"><i class="fas fa-chevron-left"></i></button>
              <strong id="gradeNavLabel"></strong>
              <button class="btn btn-sm btn-outline" id="gradeNavNext"><i class="fas fa-chevron-right"></i></button>
              <button class="btn btn-sm btn-outline" id="gradeNavHoje"><i class="fas fa-calendar-day"></i> Hoje</button>
            </div>
            <div class="grade-view-toggle">
              <button data-grade-view="semana" class="active"><i class="fas fa-calendar-week"></i> Semana</button>
              <button data-grade-view="mes"><i class="fas fa-calendar"></i> Mês</button>
            </div>
            <div class="grade-filters">
              <label><input type="checkbox" id="gradeFilterPlanejamento" checked> Planejamentos</label>
              <label><input type="checkbox" id="gradeFilterRevisoes" checked> Revisões</label>
              <label><input type="checkbox" id="gradeFilterHistorico" checked> Histórico</label>
            </div>
            <div class="grade-acoes">
              <button class="btn btn-sm btn-primary" id="gradePlanejarVULP"><i class="fas fa-wand-magic-sparkles"></i> Planejar com VULP+</button>
              <button class="btn btn-sm btn-outline" id="gradeCentralRevisoes"><i class="fas fa-rotate"></i> Revisões</button>
              <button class="btn btn-sm btn-outline" id="gradeNovaAtividade"><i class="fas fa-plus"></i> Nova</button>
            </div>
          </div>
          <div id="gradeSemanaView"><div class="cg-week" id="gradeWeek"></div></div>
          <div id="gradeMesView" style="display:none;">
            <div class="grade-mes-wrap">
              <div class="grade-mes-header"><div>Dom</div><div>Seg</div><div>Ter</div><div>Qua</div><div>Qui</div><div>Sex</div><div>Sáb</div></div>
              <div class="grade-mes" id="gradeMes"></div>
            </div>
          </div>
        </div>
      </section>

      <!-- CRONÔMETRO -->
      <section class="page" id="page-cronometro">
        <div class="page-header"><h1><i class="fas fa-stopwatch"></i> Cronômetro de Estudos</h1><button class="btn btn-primary" id="abrirFocoBtn"><i class="fas fa-bullseye"></i> Modo Foco</button></div>
        <div class="cronometro-wrapper">
          <div class="cronometro-selector">
            <select id="cronometroDisciplinaSelect"><option value="">Selecione disciplina</option></select>
            <select id="cronometroAssuntoSelect"><option value="">Selecione assunto</option></select>
            <select id="cronometroTipoSelect">
              <option value="teoria">Teoria</option><option value="questoes">Questões</option><option value="revisao">Revisão</option>
              <option value="legislacao">Legislação</option><option value="simulado">Simulado</option><option value="leitura">Leitura</option>
            </select>
            <select id="cronometroCicloSelect"><option value="">Sessão do ciclo (opcional)</option></select>
          </div>
          <div class="cronometro-circle">
            <svg viewBox="0 0 120 120"><circle class="bg-circle" cx="60" cy="60" r="52"/><circle class="progress-circle" id="cronometroCircle" cx="60" cy="60" r="52" stroke-dasharray="326.73" stroke-dashoffset="0"/></svg>
            <div class="cronometro-time"><div class="time-display" id="cronometroDisplay">00:00:00</div><div class="disciplina-label" id="cronometroDisciplinaLabel">Nenhuma disciplina</div></div>
          </div>
          <div class="cronometro-controls">
            <button class="btn btn-success" id="cronStartBtn"><i class="fas fa-play"></i> Iniciar</button>
            <button class="btn btn-primary" id="cronPauseBtn" style="display:none;"><i class="fas fa-pause"></i> Pausar</button>
            <button class="btn btn-primary" id="cronResumeBtn" style="display:none;"><i class="fas fa-play"></i> Continuar</button>
            <button class="btn btn-danger" id="cronStopBtn" style="display:none;"><i class="fas fa-stop"></i> Finalizar</button>
            <button class="btn btn-outline" id="cronResetBtn"><i class="fas fa-undo"></i> Zerar</button>
          </div>
        </div>
        <div class="section-block" style="margin-top:32px;">
          <div class="section-header"><h2><i class="fas fa-history"></i> Histórico de Sessões</h2></div>
          <div class="table-responsive"><table class="table"><thead><tr><th>Data</th><th>Disciplina</th><th>Assunto</th><th>Tipo</th><th>Duração</th><th>Ações</th></tr></thead><tbody id="historicoBody"></tbody></table></div>
        </div>
      </section>

      <!-- QG -->
      <section class="page" id="page-qg">
        <div class="page-header"><h1><i class="fas fa-flag"></i> QG das Questões</h1>
          <div class="qg-hud">
            <div class="qg-chip coins" id="qgCoinsChip" title="Moedas"><i class="fas fa-coins"></i> <span id="qgCoinsValue">0</span></div>
            <div class="qg-chip streak" id="qgStreakChip" title="Sequência"><i class="fas fa-fire"></i> <span id="qgStreakValue">0</span></div>
            <div class="qg-chip best" title="Recorde"><i class="fas fa-trophy"></i> <span id="qgBestValue">0</span></div>
          </div>
        </div>
        <div class="qg-wrap">
          <div style="display:flex;gap:8px;flex-wrap:wrap;">
            <button class="btn btn-primary" id="qgSlideModeBtn"><i class="fas fa-expand"></i> Modo Slide</button>
            <button class="btn btn-outline" id="qgNovaSessaoBtn"><i class="fas fa-plus"></i> Nova Sessão</button>
            <button class="btn btn-outline" id="qgHistBtn"><i class="fas fa-history"></i> Histórico</button>
            <button class="btn btn-outline" id="qgSoundBtn"><i class="fas fa-volume-high"></i> Som</button>
            <button class="btn btn-danger" id="qgLimparBtn"><i class="fas fa-trash"></i> Limpar</button>
          </div>

          <div class="qg-gerencial">
            <div class="metrics-grid" id="qgMetricsGrid" style="grid-template-columns:repeat(auto-fit,minmax(140px,1fr));margin-bottom:0;"></div>
            <div class="qg-thermo" id="qgThermo">
              <div class="qg-thermo-head"><div class="qg-thermo-label"><i class="fas fa-gauge-high"></i> Termômetro de desempenho</div><div class="qg-thermo-value" id="qgThermoValue">0%</div></div>
              <div class="qg-thermo-bar-wrap"><div class="qg-thermo-bar"><div class="qg-thermo-fill" id="qgThermoFill"></div><div class="qg-thermo-goal"><span class="qg-thermo-goal-label">90%</span></div></div></div>
              <div class="qg-thermo-stats">
                <span><i class="fas fa-check"></i> <span id="qgThermoAcertos">0</span> acertos</span>
                <span><i class="fas fa-times"></i> <span id="qgThermoErros">0</span> erros</span>
                <span id="qgThermoCount">0 respondidas</span>
              </div>
              <div class="qg-thermo-msg" id="qgThermoMsg">Aguardando primeira resposta</div>
            </div>
            <div class="section-block" style="margin-bottom:0;">
              <div class="section-header"><h2><i class="fas fa-chart-line"></i> Estatísticas e evolução</h2></div>
              <div class="charts-grid">
                <div class="chart-card"><div class="chart-header"><h3><i class="fas fa-chart-pie"></i> Acertos vs Erros</h3></div><div class="chart-body"><canvas id="qgChartPie"></canvas></div></div>
                <div class="chart-card"><div class="chart-header"><h3><i class="fas fa-chart-column"></i> Aproveitamento por sessão</h3></div><div class="chart-body"><canvas id="qgChartSessions"></canvas></div></div>
                <div class="chart-card full-width"><div class="chart-header"><h3><i class="fas fa-chart-line"></i> Evolução recente</h3></div><div class="chart-body"><canvas id="qgChartEvol"></canvas></div></div>
              </div>
            </div>
          </div>

          <div class="qg-import">
            <h3><i class="fas fa-upload"></i> Importar questões</h3>
            <p>Cole as questões no formato CESPE/CEBRASPE ou envie PDF. Opcionalmente vincule a uma disciplina.</p>
            <div class="form-row" style="margin-bottom:12px;">
              <div class="form-group" style="margin-bottom:0;"><label>Disciplina (opcional)</label><select id="qgImportDisc"><option value="">Sem vínculo</option></select></div>
              <div class="form-group" style="margin-bottom:0;"><label>Assunto</label><select id="qgImportAss"><option value="">Selecione disciplina</option></select></div>
            </div>
            <textarea class="qg-textarea" id="qgRawInput" placeholder="Cole aqui as questões no formato:&#10;&#10;Questão 1&#10;Julgue o item a seguir:&#10;... enunciado ...&#10;( ) Certo&#10;( ) Errado&#10;Gabarito: Certo&#10;Comentário técnico: ..."></textarea>
            <div class="qg-import-actions">
              <button class="btn btn-primary" id="qgImportarTexto"><i class="fas fa-database"></i> Importar texto</button>
              <label class="btn btn-outline" style="cursor:pointer;"><i class="fas fa-file-pdf"></i> Importar PDF<input type="file" id="qgPdfUpload" accept=".pdf" style="display:none;"></label>
              <button class="btn btn-outline" id="qgExemploBtn"><i class="fas fa-code"></i> Exemplo</button>
            </div>
            <div id="qgImportStatus" style="margin-top:10px;font-size:.85rem;"></div>
          </div>

          <div class="qg-import">
            <h3><i class="fas fa-robot"></i> Gerador de prompt IA</h3>
            <p>Monte o prompt usando as disciplinas e assuntos cadastrados — ou informe um tema manual.</p>
            <div class="form-row" style="margin-bottom:10px;">
              <div class="form-group" style="margin-bottom:0;"><label>Disciplina</label><select id="qgPromptDisc"><option value="">— Selecione disciplina —</option></select></div>
              <div class="form-group" style="margin-bottom:0;"><label>Tema manual (opcional)</label><input type="text" id="qgTemaPrompt" placeholder="Ex: Direito Constitucional"></div>
            </div>
            <div class="form-group"><label>Assuntos (selecione um ou mais)</label><div id="qgPromptAssuntos" class="qg-assuntos-list"><p class="text-muted" style="font-size:.8rem;margin:0;padding:8px;">Selecione uma disciplina primeiro</p></div></div>
            <div class="form-row" style="margin-bottom:10px;">
              <div class="form-group" style="margin-bottom:0;"><label>Quantidade</label><input type="number" id="qgPromptQtd" value="5" min="1" max="50"></div>
              <div class="form-group" style="margin-bottom:0;"><label>Dificuldade</label><select id="qgPromptDif"><option value="Fácil">Fácil</option><option value="Médio" selected>Médio</option><option value="Difícil">Difícil</option></select></div>
            </div>
            <button class="btn btn-primary" id="qgGerarPrompt" style="width:100%;margin-top:6px;"><i class="fas fa-magic"></i> Gerar prompt</button>
            <textarea class="qg-textarea" id="qgPromptOutput" readonly placeholder="Clique em 'Gerar prompt'..." style="margin-top:10px;min-height:100px;"></textarea>
            <div style="display:flex;gap:8px;margin-top:10px;flex-wrap:wrap;">
              <button class="btn btn-sm btn-outline" id="qgCopiarPrompt"><i class="fas fa-copy"></i> Copiar</button>
              <a href="https://chatgpt.com/" target="_blank" class="btn btn-sm btn-outline"><i class="fas fa-external-link-alt"></i> ChatGPT</a>
              <a href="https://gemini.google.com/app" target="_blank" class="btn btn-sm btn-outline"><i class="fas fa-external-link-alt"></i> Gemini</a>
              <a href="https://chat.deepseek.com/" target="_blank" class="btn btn-sm btn-outline"><i class="fas fa-external-link-alt"></i> DeepSeek</a>
            </div>
          </div>

          <div id="qgQuestoesContainer"></div>
          <div id="qgPagination"></div>

          <div id="qgSessionHistory" style="display:none;">
            <div class="section-header"><h2><i class="fas fa-list-ul"></i> Sessões anteriores</h2><button class="btn btn-sm btn-outline" id="qgFecharHist">Fechar</button></div>
            <div id="qgSessionList"></div>
          </div>
        </div>
      </section>

      <!-- RELATÓRIOS -->
      <section class="page" id="page-relatorios">
        <div class="page-header"><h1><i class="fas fa-file-lines"></i> Relatórios</h1><button class="btn btn-outline" id="btnPrintRelatorios"><i class="fas fa-print"></i> Imprimir / PDF</button></div>
        <div id="relatoriosContainer"></div>
      </section>

      <!-- PDFs -->
      <section class="page" id="page-pdfs">
        <div class="page-header"><h1><i class="fas fa-file-pdf"></i> Leitura de PDFs</h1><button class="btn btn-primary" id="btnAddPdf"><i class="fas fa-plus"></i> Adicionar Aula</button></div>
        <div id="pdfsContainer"></div>
      </section>

      <!-- LEIS -->
      <section class="page" id="page-leis">
        <div class="page-header"><h1><i class="fas fa-scale-balanced"></i> Leitura de Leis</h1><button class="btn btn-primary" id="btnAddLei"><i class="fas fa-plus"></i> Adicionar Lei</button></div>
        <div id="leisContainer"></div>
      </section>

      <!-- LINKS -->
      <section class="page" id="page-links">
        <div class="page-header"><h1><i class="fas fa-link"></i> Links Importantes</h1>
          <div style="display:flex;gap:8px;flex-wrap:wrap;">
            <button class="btn btn-primary" id="btnAddLink"><i class="fas fa-plus"></i> Adicionar Link</button>
            <button class="btn btn-outline" id="btnAddCategoria"><i class="fas fa-folder-plus"></i> Nova Categoria</button>
          </div>
        </div>
        <div id="linksContainer"></div>
      </section>

      <!-- IA -->
      <section class="page" id="page-ia">
        <div class="page-header"><h1><i class="fas fa-robot"></i> Inteligência Artificial</h1><span class="subtitle">Ferramentas para potencializar seus estudos</span></div>
        <div id="iaContainer" class="charts-grid"></div>
      </section>

      <!-- BACKUP -->
      <section class="page" id="page-backup">
        <div class="page-header"><h1><i class="fas fa-database"></i> Backup e dados</h1></div>
        <div class="section-block">
          <div class="section-header"><h2><i class="fas fa-download"></i> Exportar</h2></div>
          <p class="text-muted mb-16" style="font-size:.85rem;">Baixe um arquivo JSON com todos os seus dados.</p>
          <button class="btn btn-primary" id="btnExportBackup"><i class="fas fa-download"></i> Exportar Backup</button>
        </div>
        <div class="section-block">
          <div class="section-header"><h2><i class="fas fa-upload"></i> Importar</h2></div>
          <p class="text-muted mb-16" style="font-size:.85rem;">Restaure a partir de um arquivo.</p>
          <input type="file" id="importFile" accept=".json" hidden>
          <button class="btn btn-outline" id="btnImportBackup"><i class="fas fa-upload"></i> Importar Backup</button>
        </div>
        <div class="section-block" style="border-left:4px solid var(--danger);">
          <div class="section-header"><h2 style="color:var(--danger);"><i class="fas fa-broom"></i> Limpar dados</h2></div>
          <p class="text-muted mb-16" style="font-size:.85rem;">Apaga apenas os dados da sua conta neste navegador.</p>
          <button class="btn btn-danger" id="btnLimparTudo"><i class="fas fa-trash"></i> Limpar todos os dados</button>
        </div>
      </section>

      <!-- CONFIGURAÇÕES -->
      <section class="page" id="page-configuracoes">
        <div class="page-header"><h1><i class="fas fa-sliders"></i> Configurações</h1></div>
        <div class="section-block">
          <div class="section-header"><h2><i class="fas fa-user"></i> Perfil</h2></div>
          <div class="form-row">
            <div class="form-group"><label>Nome</label><input type="text" id="cfgNome" placeholder="Seu nome"></div>
            <div class="form-group"><label>Concurso alvo</label><input type="text" id="cfgConcurso" placeholder="Ex: UFPB — Assistente"></div>
          </div>
          <div class="form-group"><label>Data da prova</label><input type="date" id="cfgDataProva"></div>
          <button class="btn btn-primary" id="btnSalvarConfig"><i class="fas fa-save"></i> Salvar</button>
        </div>
        <div class="section-block">
          <div class="section-header"><h2><i class="fas fa-bullseye"></i> Metas</h2></div>
          <div class="form-row">
            <div class="form-group"><label>Meta diária (min)</label><input type="number" id="cfgMetaDiaria" min="0" value="60"></div>
            <div class="form-group"><label>Meta semanal (min)</label><input type="number" id="cfgMetaSemanal" min="0" value="420"></div>
          </div>
          <div class="form-group"><label>Meta mensal (min)</label><input type="number" id="cfgMetaMensal" min="0" value="1800"></div>
          <button class="btn btn-primary" id="btnSalvarMetas"><i class="fas fa-save"></i> Salvar metas</button>
        </div>
        <div class="section-block">
          <div class="section-header"><h2><i class="fas fa-volume-high"></i> Som do QG</h2></div>
          <div id="qgAudioSettings"></div>
        </div>
        <div class="section-block">
          <div class="section-header"><h2><i class="fas fa-chart-bar"></i> Classificações</h2></div>
          <div id="classifConfigContainer"></div>
          <div style="display:flex;gap:8px;margin-top:16px;flex-wrap:wrap;">
            <button class="btn btn-primary btn-sm" id="btnSalvarClassif"><i class="fas fa-save"></i> Salvar</button>
            <button class="btn btn-outline btn-sm" id="btnRestaurarClassif"><i class="fas fa-undo"></i> Restaurar</button>
          </div>
        </div>
      </section>
    </main>

    <nav class="bottom-nav">
      <a class="bottom-nav-item active" data-page="dashboard"><i class="fas fa-house"></i><span>Início</span></a>
      <a class="bottom-nav-item" data-page="disciplinas"><i class="fas fa-book-open"></i><span>Disciplinas</span></a>
      <a class="bottom-nav-item" data-page="cronograma"><i class="fas fa-calendar-plus"></i><span>Agenda</span></a>
      <a class="bottom-nav-item" data-page="qg"><i class="fas fa-flag"></i><span>QG</span></a>
      <a class="bottom-nav-item" data-page="relatorios"><i class="fas fa-file-lines"></i><span>Relatórios</span></a>
    </nav>
  </div>
</div>

<!-- Modals -->
<div class="modal-overlay" id="modalOverlay">
  <div class="modal">
    <div class="modal-header"><h2 id="modalTitle">Título</h2><button class="modal-close" id="modalClose"><i class="fas fa-times"></i></button></div>
    <div class="modal-body" id="modalBody"></div>
    <div class="modal-footer" id="modalFooter">
      <button class="btn btn-outline" id="modalCancel">Cancelar</button>
      <button class="btn btn-primary" id="modalConfirm">Salvar</button>
    </div>
  </div>
</div>

<div class="modal-overlay" id="qgCommentModal">
  <div class="modal" style="max-width:820px;">
    <div class="modal-header"><h2><i class="fas fa-comment-dots"></i> Comentário técnico completo</h2><button class="modal-close" id="qgCommentModalClose"><i class="fas fa-times"></i></button></div>
    <div class="modal-body"><div class="qg-comment-modal-body" id="qgCommentModalText"></div></div>
    <div class="modal-footer"><button class="btn btn-primary" id="qgCommentModalClose2">Fechar</button></div>
  </div>
</div>

<div class="modal-overlay" id="revisoesModal">
  <div class="modal" style="max-width:760px;">
    <div class="modal-header"><h2><i class="fas fa-rotate"></i> Central de Revisões</h2><button class="modal-close" id="revisoesModalClose"><i class="fas fa-times"></i></button></div>
    <div class="modal-body">
      <div class="cron-tabs" style="margin-bottom:16px;">
        <button class="cron-tab active" data-rev-tab="pendentes">Pendentes</button>
        <button class="cron-tab" data-rev-tab="atrasadas">Atrasadas</button>
        <button class="cron-tab" data-rev-tab="realizadas">Realizadas</button>
      </div>
      <div id="revisoesList"></div>
    </div>
    <div class="modal-footer"><button class="btn btn-primary" id="revisoesModalClose2">Fechar</button></div>
  </div>
</div>

<div class="modal-overlay" id="histDiscModal">
  <div class="modal" style="max-width:760px;">
    <div class="modal-header"><h2 id="histDiscTitle"><i class="fas fa-history"></i> Histórico</h2><button class="modal-close" id="histDiscClose"><i class="fas fa-times"></i></button></div>
    <div class="modal-body" id="histDiscBody"></div>
    <div class="modal-footer"><button class="btn btn-primary" id="histDiscClose2">Fechar</button></div>
  </div>
</div>

<div class="help-overlay" id="helpOverlay">
  <div class="help-modal">
    <div class="help-header"><h2><i class="fas fa-circle-question"></i> Central de Ajuda</h2><button class="help-close" id="helpClose"><i class="fas fa-times"></i></button></div>
    <div class="help-search"><div class="help-search-wrap"><i class="fas fa-search"></i><input type="text" class="help-search-input" id="helpSearch" placeholder="Pesquisar tutorial..."></div></div>
    <div class="help-body">
      <div class="help-grid" id="helpGrid"></div>
      <div class="help-detail" id="helpDetail"></div>
    </div>
  </div>
</div>

<div class="qg-slide-overlay hidden" id="qgSlideOverlay">
  <div style="display:flex;flex-direction:column;height:100vh;width:100%;">
    <header class="qg-slide-toolbar">
      <button class="qg-slide-btn" id="qgSlideCloseBtn"><i class="fas fa-arrow-left"></i><span>Voltar</span></button>
      <div class="qg-slide-tool-center">
        <div class="qg-slide-progress" id="qgSlideProgress">0 / 0</div>
        <div class="qg-slide-mini-thermo"><div class="qg-slide-mini-bar"><div class="qg-slide-mini-fill" id="qgSlideThermoFill"></div></div><span class="qg-slide-mini-pct" id="qgSlideThermoPct">0%</span></div>
      </div>
      <div style="display:flex;gap:6px;">
        <button class="qg-slide-btn" id="qgSlideZoomOut" title="Diminuir"><i class="fas fa-magnifying-glass-minus"></i></button>
        <button class="qg-slide-btn" id="qgSlideZoomReset">100%</button>
        <button class="qg-slide-btn" id="qgSlideZoomIn" title="Aumentar"><i class="fas fa-magnifying-glass-plus"></i></button>
      </div>
    </header>
    <main class="qg-slide-main" id="qgSlideMain"><div class="qg-slide-card" id="qgSlideCard"></div></main>
    <footer class="qg-slide-footer">
      <button class="qg-slide-nav-btn" id="qgSlidePrevBtn"><i class="fas fa-chevron-left"></i><span>Anterior</span></button>
      <span class="qg-slide-nav-info" id="qgSlideNavInfo">Questão 1 de 1</span>
      <button class="qg-slide-nav-btn primary" id="qgSlideNextBtn"><span>Próxima</span><i class="fas fa-chevron-right"></i></button>
    </footer>
  </div>
</div>

<div class="qg-trophy-overlay hidden" id="qgTrophyOverlay">
  <div class="qg-trophy-box">
    <img src="https://res.cloudinary.com/dk8ta3dfy/image/upload/v1792871461/Trof%C3%A9u_dourado_de_respostas_perfeitas_pna9tf.png" alt="Troféu dourado" class="qg-trophy-img" />
    <h2 class="qg-trophy-title" id="qgTrophyTitle">META SUPERADA!</h2>
    <p class="qg-trophy-sub" id="qgTrophySub">Você está no nível de elite!</p>
    <div class="qg-trophy-pct" id="qgTrophyPct">0%</div>
    <div><button class="qg-trophy-btn" id="qgTrophyCloseBtn"><i class="fas fa-crown"></i> Continuar</button></div>
  </div>
</div>

<div class="qg-jackpot hidden" id="qgJackpotOverlay">
  <div class="qg-jackpot-box">
    <span class="crown">👑</span>
    <h2>JACKPOT!</h2>
    <div class="sub">15 acertos consecutivos!</div>
    <div class="prize">+10.000 moedas</div>
    <p style="color:var(--text-secondary);font-size:.9rem;margin-bottom:20px;">Você é imparável! Continue assim!</p>
    <button class="btn btn-primary" id="qgJackpotCloseBtn">Continuar</button>
  </div>
</div>

<div class="modal-overlay" id="qgSoundModal">
  <div class="modal">
    <div class="modal-header"><h2><i class="fas fa-volume-high"></i> Configurações de som</h2><button class="modal-close" data-close-qgsound><i class="fas fa-times"></i></button></div>
    <div class="modal-body" id="qgSoundModalBody"></div>
    <div class="modal-footer"><button class="btn btn-primary" data-close-qgsound><i class="fas fa-check"></i> Concluir</button></div>
  </div>
</div>

<div class="toast-container" id="toastContainer"></div>

<audio id="audioAcerto" preload="auto" src="https://res.cloudinary.com/dk8ta3dfy/video/upload/v1792587703/som_de_certo_zjltb1.mp3"></audio>
<audio id="audioErro" preload="auto" src="https://res.cloudinary.com/dk8ta3dfy/video/upload/v1792587703/som_de_errado_vtqdsk.mp3"></audio>
<audio id="audioCoin" preload="auto" src="https://assets.mixkit.co/sfx/preview/mixkit-coins-handling-1939.mp3"></audio>
<audio id="audioVictory" preload="auto" src="https://assets.mixkit.co/sfx/preview/mixkit-winning-chimes-2015.mp3"></audio>
<audio id="audioTrophy" preload="auto" src="https://res.cloudinary.com/dk8ta3dfy/video/upload/v1792871460/campe%C3%A3o_kbuey6.mp3"></audio>

<script>
(function(){
'use strict';

/* ============================================================
   CONSTANTES E UTILITÁRIOS
   ============================================================ */
const STORAGE_KEY = 'vulp_estudos_v2';
const STORAGE_KEY_LEGACY = 'jornada_data';
const THEME_KEY = 'vulp_estudos_tema';
const SIDEBAR_KEY = 'vulp_sidebar_collapsed';
const CICLO_CORES = ['#8c52ff','#16a34a','#d97706','#dc2626','#6354c9','#06b6d4','#a17bff','#f59e0b','#10b981','#ec4899','#14b8a6','#f97316'];

const SUPABASE_CONFIG = {
    enabled: false,
    url: 'https://SEU-PROJETO.supabase.co',
    anonKey: 'SUA-ANON-KEY'
};

function gerarId(){ return Date.now().toString(36) + Math.random().toString(36).substr(2,6); }
function hojeISO(){ const d = new Date(); return d.toISOString().slice(0,10); }
function formatarData(iso){
    if(!iso) return '—';
    try{ const d = iso.length === 10 ? new Date(iso+'T00:00:00') : new Date(iso); if(isNaN(d.getTime())) return iso; return d.toLocaleDateString('pt-BR', {day:'2-digit',month:'2-digit',year:'numeric'}); }catch{ return iso; }
}
function formatarDataHora(iso){
    if(!iso) return '—';
    try{ const d = new Date(iso); if(isNaN(d.getTime())) return iso; return d.toLocaleDateString('pt-BR', {day:'2-digit',month:'2-digit',year:'numeric',hour:'2-digit',minute:'2-digit'}); }catch{ return iso; }
}
function formatarTempo(seg){
    if(!seg && seg !== 0) return '00:00:00';
    const h = Math.floor(seg/3600), m = Math.floor((seg%3600)/60), s = Math.floor(seg%60);
    return `${String(h).padStart(2,'0')}:${String(m).padStart(2,'0')}:${String(s).padStart(2,'0')}`;
}
function formatarHorasMinLong(seg){
    if(!seg) return '0h';
    const h = Math.floor(seg/3600), m = Math.floor((seg%3600)/60);
    if(h>0 && m>0) return `${h}h ${m}min`;
    if(h>0) return `${h}h`;
    return `${m}min`;
}
function escapeHtml(str){
    if(str === null || str === undefined) return '';
    return String(str).replace(/&/g,'&amp;').replace(/</g,'&lt;').replace(/>/g,'&gt;').replace(/"/g,'&quot;').replace(/'/g,'&#039;');
}
function calcPct(acertos, erros){
    const t = (acertos||0) + (erros||0);
    if(t === 0) return null;
    return ((acertos||0) / t) * 100;
}
function normalizarResposta(v){
    if(v === true || v === 'certo' || v === 'Certo' || v === 'C') return 'certo';
    if(v === false || v === 'errado' || v === 'Errado' || v === 'E') return 'errado';
    return null;
}
function acertouQuestao(q){
    if(!q || q.respostaUsuario == null) return false;
    const resp = normalizarResposta(q.respostaUsuario);
    const gab = normalizarResposta(q.gabarito);
    return resp !== null && gab !== null && resp === gab;
}
function getDefaultClassificacoes(){
    return [
        {id:'excelente', nome:'Excelente', min:90, max:100},
        {id:'muito-bom', nome:'Muito Bom', min:80, max:89.9},
        {id:'bom', nome:'Bom', min:70, max:79.9},
        {id:'regular', nome:'Regular', min:60, max:69.9},
        {id:'baixo', nome:'Baixo', min:40, max:59.9},
        {id:'muito-baixo', nome:'Muito Baixo', min:0, max:39.9}
    ];
}
function getClassifCor(id){
    const map = { 'excelente':'var(--success)','muito-bom':'var(--info)','bom':'var(--success)','regular':'var(--warning)','baixo':'var(--danger)','muito-baixo':'var(--danger)','nao-avaliado':'var(--text-muted)' };
    return map[id] || 'var(--text-muted)';
}
function getClassifBadge(id){
    const map = { 'excelente':'badge-success','muito-bom':'badge-info','bom':'badge-success','regular':'badge-warning','baixo':'badge-danger','muito-baixo':'badge-danger','nao-avaliado':'badge-neutral' };
    return map[id] || 'badge-neutral';
}
function classificarDesempenho(pct){
    if(pct === null || pct === undefined) return {id:'nao-avaliado', nome:'Não avaliado', badge:'badge-neutral'};
    const classifs = (state.data && state.data.classificacoes) || getDefaultClassificacoes();
    for(const c of classifs){ if(pct >= c.min && pct <= c.max) return {id:c.id, nome:c.nome, badge:getClassifBadge(c.id)}; }
    return {id:'nao-avaliado', nome:'Não avaliado', badge:'badge-neutral'};
}

const SUMARIO_MESTRE = [
  {nome:'Língua Portuguesa', assuntos:['Compreensão e interpretação de textos','Tipologia e gêneros textuais','Coesão e coerência','Semântica','Classes de palavras','Verbos','Sintaxe','Concordância','Regência','Crase','Pontuação','Ortografia e acentuação','Redação oficial']},
  {nome:'Raciocínio Lógico e Matemática', assuntos:['Matemática básica','Porcentagem','Matemática financeira','Conjuntos numéricos','Raciocínio lógico','Problemas lógicos','Estatística básica']},
  {nome:'Informática', assuntos:['Conceitos básicos','Windows','Linux','Microsoft Word','Microsoft Excel','Microsoft PowerPoint','LibreOffice','Internet e Intranet','Correio eletrônico','Segurança da informação','Computação em nuvem']},
  {nome:'Administração Geral', assuntos:['Fundamentos da Administração','Processo administrativo','Planejamento','Organização','Direção','Controle','Gestão da qualidade','Gestão por processos','Racionalização do trabalho']},
  {nome:'Administração Pública', assuntos:['Estado, governo e Administração Pública','Princípios da Administração Pública','Modelos de Administração Pública','Organização administrativa','Serviços públicos','Atendimento ao cidadão']},
  {nome:'Administração de Materiais e Patrimônio', assuntos:['Administração de materiais','Compras','Almoxarifado','Gestão de estoques','Patrimônio público']},
  {nome:'Licitações e Contratos Administrativos', assuntos:['Lei nº 14.133/2021','Modalidades de licitação','Planejamento da contratação','Fases do procedimento licitatório','Participação e habilitação','Procedimentos auxiliares','Contratação direta','Contratos administrativos','Gestão e fiscalização contratual','Infrações, sanções e recursos','Publicidade, controle e disposições finais']},
  {nome:'Gestão de Pessoas', assuntos:['Fundamentos','Recrutamento e seleção','Desenvolvimento','Avaliação de desempenho','Motivação','Trabalho em equipe']},
  {nome:'Arquivo e Gestão Documental', assuntos:['Arquivologia','Classificação dos arquivos','Gestão documental','Protocolo','Classificação e temporalidade','Arquivo digital']},
  {nome:'Legislação do Servidor Público Federal', assuntos:['Constituição Federal','Lei nº 8.112/1990']},
  {nome:'Processo Administrativo Federal', assuntos:['Lei nº 9.784/1999 — Processo Administrativo Federal']},
  {nome:'Transparência, Acesso à Informação e Proteção de Dados', assuntos:['Lei de Acesso à Informação — Lei nº 12.527/2011','LGPD — Lei nº 13.709/2018']},
  {nome:'Ética no Serviço Público', assuntos:['Ética','Ética na Administração Pública','Código de Ética']},
  {nome:'Improbidade Administrativa', assuntos:['Lei nº 8.429/1992 — Improbidade Administrativa']},
  {nome:'Responsabilidade Civil do Estado', assuntos:['Responsabilidade Civil do Estado']},
  {nome:'Universidade Federal e Rede Federal de Educação', assuntos:['Organização da educação federal','Lei nº 11.091/2005','Lei nº 11.892/2008','Organização universitária','Legislação educacional']},
  {nome:'Administração Financeira e Orçamentária', assuntos:['Orçamento público','PPA','LDO','LOA','Receita pública','Despesa pública','Noções de responsabilidade fiscal']},
  {nome:'Administração de Recursos e Rotinas Administrativas', assuntos:['Rotinas administrativas','Documentos administrativos','Gestão do tempo','Comunicação administrativa']},
  {nome:'Atendimento ao Público', assuntos:['Atendimento','Atendimento no serviço público','Situações difíceis','Acessibilidade']},
  {nome:'Governança, Gestão de Riscos e Controles', assuntos:['Governança pública','Gestão de riscos','Controles internos','Integridade']},
  {nome:'Direito Administrativo — Base para o Cargo', assuntos:['Princípios administrativos','Atos administrativos','Poderes administrativos','Agentes públicos','Serviços públicos','Responsabilidade do Estado','Controle da Administração Pública']},
  {nome:'Controle e Fiscalização', assuntos:['Controle administrativo','Controle legislativo','Controle judicial','Controle interno','Controle externo','Tribunal de Contas']},
  {nome:'Prova Discursiva', assuntos:['Fundamentos da escrita','Texto administrativo','Temas de Administração Pública','Treinamento']}
];

function getDefaultData(){
    return {
        versao: 6,
        usuario: { nome:'Estudante', concurso:'', dataProva:'' },
        disciplinas: [], sessoes: [], cronograma: [], pdfs: [], leis: [], categorias: [],
        classificacoes: getDefaultClassificacoes(),
        metas: { diaria:60, semanal:420, mensal:1800 },
        cronogramaModelo: '3h',
        planejamento: { ciclos: [], cicloAtivoId: null, ciclosConcluidos: 0, historico: [], corDisciplinas: {}, ultimaConfig: null, gradeConfig: null },
        revisoes: [],
        qg: {
            questoes: [], respostas: {}, sessaoAtual: null, sessoesAnteriores: [],
            coins: 0, currentStreak: 0, bestStreak: 0, jackpots: 0,
            lastBonus5: false, lastBonus10: false, jackpotTriggered: false,
            som: { habilitado: true, musica: false, volume: 0.7 }
        },
        migradoEm: new Date().toISOString()
    };
}

function migrarDadosLegados(){
    return SUMARIO_MESTRE.map((d, i) => ({
        id: gerarId(), nome: d.nome, ativo: true, ordem: i,
        assuntos: d.assuntos.map((a, j) => ({
            id: gerarId(), nome: a, num: j+1, acertos: 0, erros: 0, estudado: false, meta: null, historico: [], ultimaAtualizacao: null
        }))
    }));
}

function migrarLegado(legacy){
    const novo = getDefaultData();
    novo.usuario.nome = legacy.usuario?.nome || 'Estudante';
    novo.usuario.concurso = legacy.concurso?.nome || '';
    novo.usuario.dataProva = legacy.concurso?.dataProva || '';
    if(legacy.disciplinas && Array.isArray(legacy.disciplinas)){
        novo.disciplinas = legacy.disciplinas.map((d, i) => ({
            id: d.id || gerarId(), nome: d.nome, ativo: d.ativo !== false, ordem: d.ordem !== undefined ? d.ordem : i,
            assuntos: (d.assuntos || []).map((a, j) => ({
                id: a.id || gerarId(), nome: a.nome, num: a.num || j+1, acertos: a.acertos || 0, erros: a.erros || 0,
                estudado: !!a.estudado, meta: a.meta || null, historico: a.historico || [], ultimaAtualizacao: a.ultimaAtualizacao || null
            }))
        }));
    }
    if(legacy.estudos && Array.isArray(legacy.estudos)){
        novo.sessoes = legacy.estudos.map(e => ({
            id: e.id || gerarId(), disciplinaId: e.disciplinaId, assuntoId: e.assuntoId || null,
            data: e.data || new Date().toISOString(), duracaoSegundos: e.duracaoSegundos || 0, tipo: 'estudo', observacoes: ''
        }));
    }
    if(legacy.cronogramaEstudos && Array.isArray(legacy.cronogramaEstudos)){
        novo.cronograma = legacy.cronogramaEstudos.map(a => ({
            id: a.id || gerarId(), data: a.data, horarioInicio: a.horarioInicio, horarioFim: a.horarioFim,
            duracaoMin: a.duracaoMin || 0, duracaoRealizadaMin: 0, disciplinaId: a.disciplinaId, assuntoId: null,
            conteudo: a.conteudo || '', tipo: a.tipo || 'estudo', status: a.status || 'pendente'
        }));
    }
    novo.pdfs = legacy.pdfs || [];
    novo.leis = legacy.leis || [];
    novo.categorias = legacy.categorias || [];
    novo.classificacoes = legacy.classificacoes || getDefaultClassificacoes();
    return novo;
}

/* ===== IndexedDB cache ===== */
const VulpCache = {
    _db: null, _ready: false,
    async init(){
        if (this._ready || !('indexedDB' in window)) return;
        try{
            this._db = await new Promise((resolve, reject) => {
                const req = indexedDB.open('vulp_cache', 1);
                req.onupgradeneeded = () => {
                    const db = req.result;
                    if (!db.objectStoreNames.contains('kv')) db.createObjectStore('kv', { keyPath: 'k' });
                };
                req.onsuccess = () => resolve(req.result);
                req.onerror = () => reject(req.error);
            });
            this._ready = true;
        }catch(e){ console.warn('IndexedDB indisponível:', e); }
    },
    async put(key, value){
        await this.init();
        if (!this._ready) return;
        try{
            const tx = this._db.transaction('kv', 'readwrite');
            tx.objectStore('kv').put({ k:key, v: value, ts: Date.now() });
        }catch(e){}
    }
};

/* ===== AUTH ===== */
const Auth = {
    currentUserId: null,
    currentUser: null,
    async _hash(password, salt){
        const enc = new TextEncoder();
        const km = await crypto.subtle.importKey('raw', enc.encode(password), 'PBKDF2', false, ['deriveBits']);
        const bits = await crypto.subtle.deriveBits(
            { name:'PBKDF2', salt: enc.encode(salt), iterations:100000, hash:'SHA-256' },
            km, 256
        );
        return btoa(String.fromCharCode(...new Uint8Array(bits)));
    },
    _salt(){ return crypto.getRandomValues(new Uint8Array(16)).reduce((s,b)=>s+b.toString(16).padStart(2,'0'),''); },
    _users(){ try{ return JSON.parse(localStorage.getItem('vulp_users') || '[]'); }catch{ return []; } },
    _saveUsers(u){ try{ localStorage.setItem('vulp_users', JSON.stringify(u)); }catch(e){} },
    isLoggedIn(){ try{ return !!sessionStorage.getItem('vulp_session_uid'); }catch{ return false; } },
    _loadSession(){
        try{
            const uid = sessionStorage.getItem('vulp_session_uid');
            if (!uid) return false;
            const user = this._users().find(u => u.id === uid);
            if (!user) return false;
            this.currentUserId = uid;
            this.currentUser = user;
            return true;
        }catch{ return false; }
    },
    _persistSession(user){
        this.currentUserId = user.id;
        this.currentUser = user;
        try{ sessionStorage.setItem('vulp_session_uid', user.id); }catch(e){}
    },
    dataKey(userId){ return 'vulp_estudos_v2_' + userId; },
    async login(identifier, password){
        const id = String(identifier||'').trim().toLowerCase();
        const pwd = String(password||'');
        if (!id || !pwd) return { ok:false, msg:'Preencha e-mail/usuário e senha.' };

        if (SUPABASE_CONFIG.enabled && window._supabase){
            try{
                const { data, error } = await window._supabase.auth.signInWithPassword({ email:id, password:pwd });
                if (error) return { ok:false, msg: this._supabaseMsg(error.message) };
                this.currentUserId = data.user.id;
                this.currentUser = { id:data.user.id, name:data.user.user_metadata?.name || data.user.email, email:data.user.email, supabase:true };
                this._persistSession(this.currentUser);
                return { ok:true };
            }catch(e){ return { ok:false, msg:'Erro ao conectar.' }; }
        }

        const user = this._users().find(u => u.email === id || u.name.toLowerCase() === id);
        if (!user) return { ok:false, msg:'Usuário não encontrado.' };
        const hash = await this._hash(pwd, user.salt);
        if (hash !== user.passwordHash) return { ok:false, msg:'Senha incorreta.' };
        this._persistSession(user);
        return { ok:true };
    },
    async register({ name, email, password, passwordConfirm }){
        name = String(name||'').trim();
        email = String(email||'').trim().toLowerCase();
        if (!name || name.length < 2) return { ok:false, msg:'Informe seu nome completo.' };
        if (!email || !/^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(email)) return { ok:false, msg:'E-mail inválido.' };
        if (!password || password.length < 8) return { ok:false, msg:'Senha deve ter ao menos 8 caracteres.' };
        if (password !== passwordConfirm) return { ok:false, msg:'As senhas não coincidem.' };

        if (SUPABASE_CONFIG.enabled && window._supabase){
            try{
                const { data, error } = await window._supabase.auth.signUp({ email, password, options:{ data:{ name } } });
                if (error) return { ok:false, msg: this._supabaseMsg(error.message) };
                if (data.user && data.session){
                    this.currentUserId = data.user.id;
                    this.currentUser = { id:data.user.id, name, email, supabase:true };
                    this._persistSession(this.currentUser);
                    return { ok:true };
                }
                return { ok:false, msg:'Cadastro criado. Verifique seu e-mail para confirmar.' };
            }catch(e){ return { ok:false, msg:'Erro ao cadastrar.' }; }
        }

        const users = this._users();
        if (users.some(u => u.email === email)) return { ok:false, msg:'E-mail já cadastrado.' };
        const salt = this._salt();
        const passwordHash = await this._hash(password, salt);
        const user = { id: 'u_' + Date.now().toString(36) + Math.random().toString(36).slice(2,6),
                       name, email, salt, passwordHash, createdAt: new Date().toISOString() };
        users.push(user);
        this._saveUsers(users);
        this._persistSession(user);
        try{
            const legacy = localStorage.getItem(STORAGE_KEY);
            const newKey = this.dataKey(user.id);
            if (legacy && !localStorage.getItem(newKey)) localStorage.setItem(newKey, legacy);
        }catch(e){}
        return { ok:true };
    },
    async recover(email){
        email = String(email||'').trim().toLowerCase();
        if (SUPABASE_CONFIG.enabled && window._supabase){
            try{
                const { error } = await window._supabase.auth.resetPasswordForEmail(email, { redirectTo: window.location.origin });
                if (error) return { ok:false, msg: this._supabaseMsg(error.message) };
                return { ok:true, msg:'Enviamos um link de recuperação para seu e-mail.' };
            }catch(e){ return { ok:false, msg:'Erro ao enviar e-mail.' }; }
        }
        return { ok:false, msg:'Recuperação de senha requer Supabase configurado.' };
    },
    async logout(){
        if (SUPABASE_CONFIG.enabled && window._supabase){
            try{ await window._supabase.auth.signOut(); }catch(e){}
        }
        this.currentUserId = null;
        this.currentUser = null;
        try{ sessionStorage.removeItem('vulp_session_uid'); }catch(e){}
    },
    _supabaseMsg(msg){
        if (/Invalid login/i.test(msg)) return 'E-mail ou senha incorretos.';
        if (/already registered/i.test(msg)) return 'E-mail já cadastrado.';
        if (/Password should be/i.test(msg)) return 'Senha muito fraca.';
        return msg || 'Erro de autenticação.';
    }
};

/* ===== DATA ===== */
function carregarDados(){
    let d = null;
    const userId = Auth.currentUserId;
    const key = userId ? Auth.dataKey(userId) : STORAGE_KEY;
    try{ const raw = localStorage.getItem(key); if(raw) d = JSON.parse(raw); }catch(e){}
    if (!d && userId){
        try{ const raw = localStorage.getItem(STORAGE_KEY); if (raw){ d = JSON.parse(raw); localStorage.setItem(key, raw); } }catch(e){}
    }
    if (!d){
        try{ const legacyRaw = localStorage.getItem(STORAGE_KEY_LEGACY); if (legacyRaw) d = migrarLegado(JSON.parse(legacyRaw)); }catch(e){}
    }
    if (!d) d = getDefaultData();
    const def = getDefaultData();
    for (const k in def){ if (!(k in d)) d[k] = def[k]; }
    if (!d.disciplinas || d.disciplinas.length === 0) d.disciplinas = migrarDadosLegados();
    d.disciplinas.forEach(disc => {
        if (!disc.assuntos) disc.assuntos = [];
        if (disc.assuntos.length === 0){
            const ref = SUMARIO_MESTRE.find(s => s.nome.toLowerCase() === disc.nome.toLowerCase());
            if (ref) disc.assuntos = ref.assuntos.map((a, i) => ({
                id: gerarId(), nome: a, num: i+1, acertos:0, erros:0, estudado:false, meta:null, historico:[], ultimaAtualizacao:null
            }));
        }
    });
    if (!d.qg) d.qg = getDefaultData().qg;
    const qgDef = getDefaultData().qg;
    for (const k in qgDef){ if (!(k in d.qg)) d.qg[k] = qgDef[k]; }
    if (!d.planejamento) d.planejamento = getDefaultData().planejamento;
    const pDef = getDefaultData().planejamento;
    for (const k in pDef){ if (!(k in d.planejamento)) d.planejamento[k] = pDef[k]; }
    if (!Array.isArray(d.revisoes)) d.revisoes = [];
    return d;
}
function salvarDados(){
    try{
        if (state.qg) state.data.qg = state.qg;
        const userId = Auth.currentUserId;
        const key = userId ? Auth.dataKey(userId) : STORAGE_KEY;
        const payload = JSON.stringify(state.data);
        localStorage.setItem(key, payload);
        if (userId) localStorage.setItem(STORAGE_KEY, payload);
        if (window.VulpCache) VulpCache.put(key, state.data);
        if (SUPABASE_CONFIG.enabled && window._supabase && userId){
            window._supabase.from('user_data').upsert({ user_id: userId, payload: state.data, updated_at: new Date().toISOString() }).then(({error}) => { if (error) console.warn('Sync falhou', error); });
        }
    }catch(e){ console.warn('Erro ao salvar:', e); }
}

const state = {
    data: null,
    paginaAtual: 'dashboard',
    disciplinasExpandidas: new Set(),
    chartsFiltros: { dias: 30, disciplina: '', tipo: '' },
    linePeriod: 30,
    cronometro: { segundos:0, ativo:false, pausado:false, disciplinaId:'', assuntoId:'', tipo:'teoria', intervalo:null, inicioTs:null, cicloSessaoId:null, _blocoId:null },
    semanaAtual: new Date(),
    cgViewMode: 'semana',
    cronTab: 'ciclos',
    qg: null,
    qgPagina: 1,
    qgPorPagina: 6,
    qgSlide: { active:false, index:0, zoom:1, comentarioOpen:false },
    qgTrophy: { sessionId:null, triggered:false, showing:false },
    qgImportando: false,
    navegando: false
};
state.semanaAtual.setDate(state.semanaAtual.getDate() - state.semanaAtual.getDay());

const Calc = {
    sessoesFiltradas(filtros){
        let s = [...(state.data.sessoes || [])];
        if(filtros.dias && filtros.dias > 0){ const lim = Date.now() - filtros.dias*86400000; s = s.filter(x => new Date(x.data).getTime() >= lim); }
        if(filtros.disciplina) s = s.filter(x => x.disciplinaId === filtros.disciplina);
        if(filtros.tipo) s = s.filter(x => x.tipo === filtros.tipo);
        return s;
    },
    totalSegundos(sessoes){ return sessoes.reduce((acc,s)=>acc+(s.duracaoSegundos||0), 0); },
    hojeSegundos(){ const hoje = hojeISO(); return (state.data.sessoes||[]).filter(s => (s.data||'').slice(0,10) === hoje).reduce((a,s)=>a+(s.duracaoSegundos||0), 0); },
    diasEstudados(){ return new Set((state.data.sessoes||[]).map(s => (s.data||'').slice(0,10))).size; },
    sequenciaAtual(){
        const dias = new Set((state.data.sessoes||[]).map(s => (s.data||'').slice(0,10)));
        let streak = 0; const hoje = new Date();
        for(let i=0;i<365;i++){ const d = new Date(hoje); d.setDate(hoje.getDate()-i); const k = d.toISOString().slice(0,10); if(dias.has(k)) streak++; else if(i>0) break; }
        return streak;
    },
    mediaSessao(){ const s = state.data.sessoes || []; return s.length === 0 ? 0 : Calc.totalSegundos(s) / s.length; },
    tempoPorDisciplina(filtros){ const map = {}; Calc.sessoesFiltradas(filtros || {}).forEach(s => { map[s.disciplinaId] = (map[s.disciplinaId] || 0) + (s.duracaoSegundos||0); }); return map; },
    tempoPorTipo(filtros){ const map = {}; Calc.sessoesFiltradas(filtros || {}).forEach(s => { const t = s.tipo || 'estudo'; map[t] = (map[t] || 0) + (s.duracaoSegundos||0); }); return map; },
    progressoAssuntos(){ let total = 0, estudados = 0; (state.data.disciplinas||[]).forEach(d => d.assuntos.forEach(a => { total++; if(a.estudado || (a.acertos+a.erros) > 0) estudados++; })); return { total, estudados, pct: total > 0 ? (estudados/total)*100 : 0 }; },
    performanceDisciplina(disc){ let acertos = 0, erros = 0; disc.assuntos.forEach(a => { acertos += a.acertos||0; erros += a.erros||0; }); return { acertos, erros, pct: calcPct(acertos, erros) }; },
    compararPeriodo(atualIniDias, atualFimDias, anteriorIniDias, anteriorFimDias){
        const agora = Date.now();
        const atual = (state.data.sessoes||[]).filter(s => { const t = new Date(s.data).getTime(); return t >= agora - atualIniDias*86400000 && t <= agora - atualFimDias*86400000; }).reduce((a,s)=>a+(s.duracaoSegundos||0),0);
        const anterior = (state.data.sessoes||[]).filter(s => { const t = new Date(s.data).getTime(); return t >= agora - anteriorIniDias*86400000 && t <= agora - anteriorFimDias*86400000; }).reduce((a,s)=>a+(s.duracaoSegundos||0),0);
        const diff = atual - anterior;
        const pct = anterior > 0 ? (diff/anterior)*100 : null;
        return { atual, anterior, diff, pct };
    }
};

/* ===== TOAST / MODAL / LOADER ===== */
function toast(msg, tipo='info'){
    const c = document.getElementById('toastContainer'); if(!c) return;
    const el = document.createElement('div');
    el.className = `toast ${tipo}`;
    const icons = {success:'fa-check-circle', error:'fa-exclamation-circle', info:'fa-info-circle', gold:'fa-coins'};
    el.innerHTML = `<i class="fas ${icons[tipo]||icons.info}"></i><span>${escapeHtml(msg)}</span>`;
    c.appendChild(el);
    setTimeout(()=>{ el.style.opacity='0'; el.style.transform='translateX(30px)'; el.style.transition='all .3s'; setTimeout(()=>el.remove(), 300); }, 4000);
}

let modalCb = null;
function abrirModal(titulo, html, callback, opcoes){
    document.getElementById('modalTitle').textContent = titulo;
    document.getElementById('modalBody').innerHTML = html;
    const footer = document.getElementById('modalFooter');
    if(opcoes && opcoes.botoes){
        footer.innerHTML = opcoes.botoes.map((b,i)=>`<button class="btn ${b.classe||'btn-primary'}" data-mb="${i}">${b.texto}</button>`).join('');
        footer.querySelectorAll('[data-mb]').forEach((btn,i) => { btn.onclick = () => opcoes.botoes[i].action && opcoes.botoes[i].action(); });
    }else{
        footer.innerHTML = `<button class="btn btn-outline" id="modalCancel">Cancelar</button><button class="btn btn-primary" id="modalConfirm">Salvar</button>`;
        document.getElementById('modalCancel').onclick = fecharModal;
        document.getElementById('modalConfirm').onclick = () => { if(modalCb) modalCb(); };
    }
    document.getElementById('modalOverlay').classList.add('open');
    modalCb = callback;
}
function fecharModal(){ document.getElementById('modalOverlay').classList.remove('open'); modalCb = null; }

const UltraLoader = {
    _overlay:null, _textEl:null, _timer:null, _hideTimer:null, _contador:0, _inicioMostra:0,
    DURACAO_MINIMA_MS: 900,
    MENSAGENS:['Preparando seu ambiente de estudos','Sincronizando seu progresso','Carregando sua jornada','Organizando seus dados','Preparando a próxima etapa'],
    _ensure(){ if(this._overlay) return; this._overlay = document.getElementById('vulpLoadingOverlay'); this._textEl = document.getElementById('vulpLoadingText'); },
    _setMsg(msg){ if(this._textEl) this._textEl.innerHTML = `${msg}...`; },
    show(msg){
        this._ensure(); if(!this._overlay) return;
        this._contador++;
        if(this._contador > 1) return;
        if(this._hideTimer){ clearTimeout(this._hideTimer); this._hideTimer = null; }
        this._inicioMostra = Date.now();
        this._setMsg(msg || this.MENSAGENS[0]);
        this._overlay.classList.add('visible');
        this._overlay.setAttribute('aria-hidden','false');
        let idx = 0;
        this._timer = setInterval(() => { idx = (idx+1) % this.MENSAGENS.length; this._setMsg(this.MENSAGENS[idx]); }, 2000);
    },
    hide(){
        this._ensure(); if(!this._overlay) return;
        this._contador = Math.max(0, this._contador-1);
        if(this._contador > 0) return;
        if(this._timer){ clearInterval(this._timer); this._timer = null; }
        if(this._hideTimer) clearTimeout(this._hideTimer);
        const restante = this.DURACAO_MINIMA_MS - (Date.now() - this._inicioMostra);
        this._hideTimer = setTimeout(() => {
            this._overlay.classList.remove('visible');
            this._overlay.setAttribute('aria-hidden','true');
        }, Math.max(0, restante) + 100);
    }
};

function aplicarTemaSalvo(){ try{ if(localStorage.getItem(THEME_KEY) === 'dark') document.body.classList.add('dark'); }catch{} atualizarIconeTema(); }
function atualizarIconeTema(){ const icon = document.querySelector('#themeToggle i'); if(icon) icon.className = document.body.classList.contains('dark') ? 'fas fa-sun' : 'fas fa-moon'; }
function toggleTema(){
    document.body.classList.toggle('dark');
    try{ localStorage.setItem(THEME_KEY, document.body.classList.contains('dark') ? 'dark':'light'); }catch{}
    atualizarIconeTema();
    Charts.renderAll(); QG.renderAllCharts();
    if(state.cronTab === 'ciclos') Ciclo.render(); else Grade.render();
}

/* ===== QG AUDIO ===== */
const QGAudio = {
    _els: {}, _enabled: true, _volume: 0.7, _unlocked: false, _pending: [],
    init(){
        try{
            const s = state.data && state.data.qg && state.data.qg.som;
            if(s){ this._enabled = !!s.habilitado; this._volume = (s.volume != null) ? s.volume : 0.7; }
        }catch(_){}
        ['acerto','erro','coin','victory','trophy'].forEach(k => {
            const el = document.getElementById('audio' + k.charAt(0).toUpperCase() + k.slice(1));
            if(el){ el.volume = this._volume; this._els[k] = el; }
        });
        const unlock = () => {
            if(this._unlocked) return;
            this._unlocked = true;
            document.removeEventListener('click', unlock);
            document.removeEventListener('touchstart', unlock);
            document.removeEventListener('keydown', unlock);
            const p = this._pending; this._pending = [];
            p.forEach(k => this._safePlay(k));
        };
        document.addEventListener('click', unlock);
        document.addEventListener('touchstart', unlock);
        document.addEventListener('keydown', unlock);
    },
    _safePlay(k){
        if(!this._enabled) return;
        const el = this._els[k]; if(!el) return;
        try{ el.currentTime = 0; el.volume = this._volume; const p = el.play(); if(p && p.catch) p.catch(()=>{}); }catch(_){}
    },
    play(k){ if(!this._enabled) return; if(!this._unlocked){ this._pending.push(k); return; } this._safePlay(k); },
    setEnabled(v){ this._enabled = !!v; if(state.data && state.data.qg && state.data.qg.som) state.data.qg.som.habilitado = this._enabled; salvarDados(); },
    setVolume(pct){ const v = Math.max(0, Math.min(100, pct))/100; this._volume = v; Object.values(this._els).forEach(el => { if(el) el.volume = v; }); if(state.data && state.data.qg && state.data.qg.som) state.data.qg.som.volume = v; salvarDados(); },
    getVolume(){ return Math.round(this._volume * 100); },
    isEnabled(){ return this._enabled; }
};

/* ===== PARSER ===== */
const QGParser = {
    parse(rawText){
        const questions = [];
        const cleaned = rawText.replace(/\*\*(.*?)\*\*/g, '$1').replace(/__(.*?)__/g, '$1');
        const blocks = cleaned.split(/\n(?=\s*Questão\s+\d+|\d+\.\s)/i);
        for (let block of blocks) {
            if (!block.trim()) continue;
            let enunciado = '';
            let gabarito = null;
            let comentario = '';
            const match = block.match(/Julgue o item a seguir:\s*\n?(.*?)(?=\n\s*\(\s*\)\s*Certo|\n\s*\(\s*\)\s*Errado|\n\s*Gabarito)/is);
            if (match) enunciado = match[1].trim();
            if (!enunciado) {
                const fallback = block.match(/^(?:Questão\s+\d+\s*)?(.*?)(?=\n\s*\(\s*\)|\n\s*Gabarito)/is);
                if (fallback) enunciado = fallback[1].trim();
            }
            const gabMatch = block.match(/(?:Gabarito|Resposta|Gab)\s*:\s*(Certo|Errado)/i);
            if (gabMatch) gabarito = gabMatch[1].toLowerCase() === 'certo';
            const comentMatch = block.match(/Comentário(?:\s+técnico)?\s*:\s*(.+?)(?=\n\s*Questão|\n*$)/is);
            if (comentMatch) comentario = comentMatch[1].trim();
            if (enunciado && gabarito !== null) {
                questions.push({ id: gerarId(), enunciado: enunciado.replace(/^"|"$/g, '').trim(), gabarito, comentario });
            }
        }
        return questions;
    }
};

/* ===== QG ===== */
const QG = {
    MIN_TROPHY: 10,
    get q(){ return state.qg; },
    ensure(){
        if(!state.qg){
            const def = getDefaultData().qg;
            state.qg = Object.assign({}, def, (state.data && state.data.qg) || {});
        }
        if(!state.qg.questoes) state.qg.questoes = [];
        if(!state.qg.respostas) state.qg.respostas = {};
        if(!state.qg.sessoesAnteriores) state.qg.sessoesAnteriores = [];
        if(typeof state.qg.coins !== 'number') state.qg.coins = 0;
        if(typeof state.qg.currentStreak !== 'number') state.qg.currentStreak = 0;
        if(typeof state.qg.bestStreak !== 'number') state.qg.bestStreak = 0;
        if(typeof state.qg.jackpots !== 'number') state.qg.jackpots = 0;
        if(!state.qg.som) state.qg.som = { habilitado:true, musica:false, volume:0.7 };
        state.data.qg = state.qg;
    },
    _vincularResultadoDisciplina(q, acertou){
        if(!q || !q.disciplinaId || !q.assuntoId) return;
        const disc = (state.data.disciplinas || []).find(d => d.id === q.disciplinaId);
        if(!disc) return;
        const ass = disc.assuntos.find(a => a.id === q.assuntoId);
        if(!ass) return;
        if(!ass.historico) ass.historico = [];
        if(ass.historico.some(h => h.questaoId === q.id)) return;
        if(acertou) ass.acertos = (ass.acertos || 0) + 1;
        else ass.erros = (ass.erros || 0) + 1;
        ass.ultimaAtualizacao = new Date().toISOString();
        ass.historico.push({ id: gerarId(), data: new Date().toISOString(), acertos: acertou ? 1 : 0, erros: acertou ? 0 : 1, pct: acertou ? 100 : 0, origem: 'qg', questaoId: q.id, sessaoId: state.qg.sessaoAtual || null });
        if((ass.acertos + ass.erros) > 0) ass.estudado = true;
        salvarDados();
    },
    iniciarSessao(){
        this.ensure();
        if(state.qg.questoes.length > 0 && state.qg.questoes.some(q => q.respostaUsuario != null)){ this._arquivarSessaoAtual(); }
        state.qg.sessaoAtual = gerarId();
        state.qg.questoes = [];
        state.qg.respostas = {};
        state.qgTrophy = { sessionId: state.qg.sessaoAtual, triggered:false, showing:false };
        state.qgPagina = 1;
        state.qg._celebrado = false;
        salvarDados();
        toast('Nova sessão criada!', 'info');
        this.render();
    },
    _arquivarSessaoAtual(){
        const qs = state.qg.questoes || [];
        const respondidas = qs.filter(q => q.respostaUsuario != null);
        if(respondidas.length === 0) return;
        const acertos = respondidas.filter(q => acertouQuestao(q)).length;
        const erros = respondidas.length - acertos;
        const pct = respondidas.length > 0 ? (acertos/respondidas.length)*100 : 0;
        state.qg.sessoesAnteriores.unshift({ id: state.qg.sessaoAtual || gerarId(), data: new Date().toISOString(), total: qs.length, respondidas: respondidas.length, acertos, erros, pct });
        if(state.qg.sessoesAnteriores.length > 50) state.qg.sessoesAnteriores.length = 50;
    },
    limparTudo(){
        if(!confirm('Limpar todas as questões e o histórico de sessões do QG? Suas moedas e perfil serão mantidos.')) return;
        state.qg.questoes = []; state.qg.respostas = {}; state.qg.sessaoAtual = null; state.qg.sessoesAnteriores = [];
        state.qgTrophy = { sessionId:null, triggered:false, showing:false };
        state.qgPagina = 1; state.qg._celebrado = false;
        salvarDados(); this.render(); toast('QG limpo.', 'success');
    },
    _bumpCoin(){ const c = document.getElementById('qgCoinsChip'); if(c){ c.classList.remove('bump'); void c.offsetWidth; c.classList.add('bump'); } },
    _coinPopup(n){ const el = document.createElement('div'); el.className = 'qg-coin-popup'; el.innerHTML = `<i class="fas fa-coins"></i> +${n} moedas`; document.body.appendChild(el); setTimeout(()=>el.remove(), 1400); },
    _rewardPopup(icon, text){ const el = document.createElement('div'); el.className = 'qg-reward-popup'; el.innerHTML = `<span style="font-size:1.8rem">${icon}</span><span style="font-weight:900;color:#b45309">${escapeHtml(text)}</span>`; document.body.appendChild(el); requestAnimationFrame(()=>el.classList.add('show')); setTimeout(()=>{ el.classList.remove('show'); setTimeout(()=>el.remove(), 350); }, 2200); },
    _onAcerto(qNumber){
        this.ensure();
        const earned = qNumber;
        state.qg.coins += earned; state.qg.currentStreak++;
        if(state.qg.currentStreak > state.qg.bestStreak) state.qg.bestStreak = state.qg.currentStreak;
        this._coinPopup(earned); this._bumpCoin();
        QGAudio.play('acerto'); setTimeout(()=>QGAudio.play('coin'), 180);
        if(state.qg.currentStreak === 5 && !state.qg.lastBonus5){ state.qg.lastBonus5 = true; state.qg.coins += 100; this._rewardPopup('🔥', '+100 bônus de sequência!'); QGAudio.play('victory'); }
        else if(state.qg.currentStreak === 10 && !state.qg.lastBonus10){ state.qg.lastBonus10 = true; state.qg.coins += 300; this._rewardPopup('💎', '+300 mega combo!'); QGAudio.play('victory'); }
        else if(state.qg.currentStreak === 15 && !state.qg.jackpotTriggered){ state.qg.jackpotTriggered = true; state.qg.jackpots++; state.qg.coins += 10000; this._showJackpot(); }
        if(state.qg.currentStreak === 13 || state.qg.currentStreak === 14){ this._rewardPopup('🚨', `Faltam ${15 - state.qg.currentStreak} para o jackpot!`); }
        salvarDados();
    },
    _onErro(){
        this.ensure();
        state.qg.currentStreak = 0; state.qg.lastBonus5 = false; state.qg.lastBonus10 = false; state.qg.jackpotTriggered = false;
        QGAudio.play('erro'); salvarDados();
    },
    _showJackpot(){ const overlay = document.getElementById('qgJackpotOverlay'); if(!overlay) return; overlay.classList.remove('hidden'); QGAudio.play('victory'); this._confetti(); const btn = document.getElementById('qgJackpotCloseBtn'); const handler = () => { overlay.classList.add('hidden'); btn.removeEventListener('click', handler); }; btn.addEventListener('click', handler); },
    _confetti(){ const colors = ['#FFC857','#F59E0B','#8C52FF','#E6FC62','#FF5470','#35D07F']; for(let i=0;i<80;i++){ const el = document.createElement('div'); el.className = 'qg-confetti'; el.style.left = Math.random()*100 + '%'; el.style.background = colors[Math.floor(Math.random()*colors.length)]; el.style.animationDuration = (Math.random()*2+1.5)+'s'; el.style.animationDelay = (Math.random()*0.5)+'s'; document.body.appendChild(el); setTimeout(()=>el.remove(), 4000); } },
    responder(idx, resp){
        this.ensure();
        const q = state.qg.questoes[idx];
        if(!q || q.respostaUsuario != null) return;
        q.respostaUsuario = resp;
        const acertou = normalizarResposta(resp) === normalizarResposta(q.gabarito);
        if(acertou) this._onAcerto(idx+1); else this._onErro();
        this._vincularResultadoDisciplina(q, acertou);
        salvarDados(); this.render();
        setTimeout(()=>this._checkSessaoCompleta(), 300);
        this._updateThermometer(); this._checkTrophy();
    },
    _checkSessaoCompleta(){
        this.ensure();
        const qs = state.qg.questoes;
        if(qs.length === 0) return;
        if(!qs.every(q => q.respostaUsuario != null)) return;
        if(state.qg._celebrado) return;
        state.qg._celebrado = true;
        const acertos = qs.filter(q => acertouQuestao(q)).length;
        const pct = (acertos/qs.length)*100;
        if(pct > 80){ setTimeout(()=>{ toast(`🎉 Parabéns! ${pct.toFixed(0)}% de aproveitamento na sessão!`, 'success'); QGAudio.play('victory'); }, 400); }
        salvarDados();
    },
    _updateThermometer(){
        const qs = state.qg.questoes || [];
        const answered = qs.filter(q => q.respostaUsuario != null);
        const total = answered.length;
        const acertos = answered.filter(q => acertouQuestao(q)).length;
        const erros = total - acertos;
        const pct = total > 0 ? (acertos/total)*100 : 0;
        const isElite = total >= this.MIN_TROPHY && pct >= 90;
        const thermo = document.getElementById('qgThermo');
        const value = document.getElementById('qgThermoValue');
        const fill = document.getElementById('qgThermoFill');
        const aEl = document.getElementById('qgThermoAcertos');
        const eEl = document.getElementById('qgThermoErros');
        const cEl = document.getElementById('qgThermoCount');
        const mEl = document.getElementById('qgThermoMsg');
        if(thermo){
            thermo.classList.toggle('elite', isElite);
            value.textContent = pct.toFixed(0) + '%';
            fill.style.width = Math.min(100, pct) + '%';
            fill.classList.remove('warm','hot','elite');
            if(isElite) fill.classList.add('elite');
            else if(pct >= 75) fill.classList.add('hot');
            else if(pct >= 50) fill.classList.add('warm');
            aEl.textContent = acertos; eEl.textContent = erros;
            cEl.textContent = total + ' respondida' + (total === 1 ? '' : 's');
            let msg;
            if(total === 0) msg = 'Aguardando primeira resposta';
            else if(total < this.MIN_TROPHY && pct >= 90) msg = `📊 ${total}/${this.MIN_TROPHY} respostas — continue para validar seu desempenho!`;
            else if(isElite) msg = '🌟 Meta atingida! Você desbloqueou uma conquista!';
            else if(pct >= 75) msg = '🔥 Você está perto da zona de excelência!';
            else if(pct >= 50) msg = '💪 Boa evolução! Continue avançando.';
            else msg = '🚀 Sua jornada começou. Vamos buscar os 90%!';
            mEl.textContent = msg;
        }
        const slideFill = document.getElementById('qgSlideThermoFill');
        const slidePct = document.getElementById('qgSlideThermoPct');
        if(slideFill && slidePct){ slideFill.style.width = Math.min(100, pct) + '%'; slideFill.classList.toggle('elite', isElite); slidePct.textContent = pct.toFixed(0) + '%'; slidePct.classList.toggle('elite', isElite); }
    },
    _checkTrophy(){
        if(state.qgTrophy.showing) return;
        if(state.qgTrophy.sessionId !== state.qg.sessaoAtual){ state.qgTrophy = { sessionId: state.qg.sessaoAtual, triggered:false, showing:false }; }
        const qs = state.qg.questoes || [];
        const answered = qs.filter(q => q.respostaUsuario != null);
        const total = answered.length;
        if(total === 0) return;
        const acertos = answered.filter(q => acertouQuestao(q)).length;
        const pct = (acertos/total)*100;
        const isElite = total >= this.MIN_TROPHY && pct >= 90;
        if(isElite && !state.qgTrophy.triggered){ state.qgTrophy.triggered = true; this._showTrophy(pct); }
        else if(state.qgTrophy.triggered && pct < 90){ state.qgTrophy.triggered = false; }
    },
    _showTrophy(pct){
        if(state.qgTrophy.showing) return;
        state.qgTrophy.showing = true;
        const overlay = document.getElementById('qgTrophyOverlay');
        if(!overlay){ state.qgTrophy.showing = false; return; }
        const titles = ['META SUPERADA!', 'PERFORMANCE EXCELENTE!', 'VOCÊ ESTÁ NO NÍVEL DE ELITE!'];
        const subs = ['Sua dedicação está valendo a pena. Continue nesse ritmo!','Acima de 90% de aproveitamento. Você é fera!','Uma performance digna de campeão!'];
        const i = Math.floor(Math.random()*titles.length);
        document.getElementById('qgTrophyTitle').textContent = titles[i];
        document.getElementById('qgTrophySub').textContent = subs[i];
        document.getElementById('qgTrophyPct').textContent = pct.toFixed(1) + '%';
        overlay.classList.remove('hidden');
        QGAudio.play('trophy'); this._confetti();
        const btn = document.getElementById('qgTrophyCloseBtn');
        const handler = () => { overlay.classList.add('hidden'); state.qgTrophy.showing = false; btn.removeEventListener('click', handler); };
        btn.addEventListener('click', handler);
    },
    _getImportVinculo(){
        const discId = document.getElementById('qgImportDisc')?.value || null;
        const assId = document.getElementById('qgImportAss')?.value || null;
        if(discId && assId) return { disciplinaId: discId, assuntoId: assId };
        return { disciplinaId: null, assuntoId: null };
    },
    importarTexto(){
        if(state.qgImportando) return;
        state.qgImportando = true;
        setTimeout(()=>{ state.qgImportando = false; }, 800);
        const raw = document.getElementById('qgRawInput').value;
        if(!raw.trim()){ toast('Cole as questões primeiro!', 'error'); return; }
        const parsed = QGParser.parse(raw);
        if(parsed.length === 0){ toast('Nenhuma questão válida encontrada.', 'error'); return; }
        this.ensure();
        if(state.qg.questoes.length > 0 && state.qg.questoes.some(q => q.respostaUsuario != null)){ this._arquivarSessaoAtual(); }
        const vinculo = this._getImportVinculo();
        state.qg.sessaoAtual = gerarId();
        state.qg.questoes = parsed.map(q => ({ ...q, respostaUsuario: null, showComentario: false, disciplinaId: vinculo.disciplinaId, assuntoId: vinculo.assuntoId, sessaoId: state.qg.sessaoAtual, origem: 'texto' }));
        state.qg.respostas = {};
        state.qg._celebrado = false;
        state.qgPagina = 1;
        state.qgTrophy = { sessionId: state.qg.sessaoAtual, triggered:false, showing:false };
        document.getElementById('qgRawInput').value = '';
        document.getElementById('qgImportStatus').innerHTML = `<span style="color:var(--success);">✓ ${parsed.length} questão(ões) importada(s)${vinculo.disciplinaId ? ' · vinculada(s) à disciplina' : ''}!</span>`;
        salvarDados(); this.render();
        toast(`${parsed.length} questões importadas!`, 'success');
        QGAudio.play('victory');
    },
    importarExemplo(){
        const exemplo = `Questão 1\nJulgue o item a seguir:\nA moralidade administrativa é princípio autônomo e vinculante previsto expressamente na Constituição Federal.\n( ) Certo\n( ) Errado\nGabarito: Certo\nComentário técnico: A moralidade administrativa está prevista no art. 37, caput, da CF/88.\n\nQuestão 2\nJulgue o item a seguir:\nA auditoria interna é facultativa para empresas de capital aberto no Brasil.\n( ) Certo\n( ) Errado\nGabarito: Errado\nComentário técnico: A auditoria interna é obrigatória para empresas de capital aberto.\n\nQuestão 3\nJulgue o item a seguir:\nA Declaração Universal dos Direitos Humanos foi adotada pela ONU em 1948.\n( ) Certo\n( ) Errado\nGabarito: Certo\nComentário técnico: Adotada em 10/12/1948 pela Assembleia Geral da ONU.`;
        document.getElementById('qgRawInput').value = exemplo;
        this.importarTexto();
    },
    async importarPDF(e){
        const file = e.target.files[0];
        if(!file) return;
        const status = document.getElementById('qgImportStatus');
        status.innerHTML = '<span style="color:var(--accent);"><i class="fas fa-spinner fa-spin"></i> Processando PDF...</span>';
        try{
            if(typeof pdfjsLib === 'undefined') throw new Error('PDF.js não carregado');
            const arrayBuffer = await file.arrayBuffer();
            const pdf = await pdfjsLib.getDocument({ data: arrayBuffer }).promise;
            let text = '';
            for(let i=1; i<=pdf.numPages; i++){
                const page = await pdf.getPage(i);
                const content = await page.getTextContent();
                text += content.items.map(it => it.str).join(' ') + '\n';
            }
            const parsed = QGParser.parse(text);
            if(parsed.length === 0) throw new Error('Nenhuma questão encontrada no PDF.');
            this.ensure();
            if(state.qg.questoes.length > 0 && state.qg.questoes.some(q => q.respostaUsuario != null)){ this._arquivarSessaoAtual(); }
            const vinculo = this._getImportVinculo();
            state.qg.sessaoAtual = gerarId();
            state.qg.questoes = parsed.map(q => ({ ...q, respostaUsuario: null, showComentario: false, disciplinaId: vinculo.disciplinaId, assuntoId: vinculo.assuntoId, sessaoId: state.qg.sessaoAtual, origem: 'pdf' }));
            state.qg.respostas = {}; state.qg._celebrado = false; state.qgPagina = 1;
            state.qgTrophy = { sessionId: state.qg.sessaoAtual, triggered:false, showing:false };
            status.innerHTML = `<span style="color:var(--success);">✓ ${parsed.length} questões importadas do PDF!</span>`;
            salvarDados(); this.render();
            toast(`${parsed.length} questões do PDF!`, 'success');
            QGAudio.play('victory');
        }catch(err){ status.innerHTML = `<span style="color:var(--danger);">⚠️ ${escapeHtml(err.message)}</span>`; }
        e.target.value = '';
    },
    _populatePromptDisciplinas(){
        const sel = document.getElementById('qgPromptDisc'); if(!sel) return;
        sel.innerHTML = '<option value="">— Selecione disciplina —</option>' + (state.data.disciplinas || []).filter(d => d.ativo !== false).map(d => `<option value="${d.id}">${escapeHtml(d.nome)}</option>`).join('');
    },
    _populateImportDisciplinas(){
        const sel = document.getElementById('qgImportDisc'); if(!sel) return;
        sel.innerHTML = '<option value="">Sem vínculo</option>' + (state.data.disciplinas || []).filter(d => d.ativo !== false).map(d => `<option value="${d.id}">${escapeHtml(d.nome)}</option>`).join('');
        const assSel = document.getElementById('qgImportAss');
        if(assSel) assSel.innerHTML = '<option value="">Selecione disciplina</option>';
    },
    _onPromptDiscChange(){
        const discId = document.getElementById('qgPromptDisc')?.value;
        const list = document.getElementById('qgPromptAssuntos'); if(!list) return;
        if(!discId){ list.innerHTML = '<p class="text-muted" style="font-size:.8rem;margin:0;padding:8px;">Selecione uma disciplina primeiro</p>'; return; }
        const disc = (state.data.disciplinas || []).find(d => d.id === discId);
        if(!disc || disc.assuntos.length === 0){ list.innerHTML = '<p class="text-muted" style="font-size:.8rem;margin:0;padding:8px;">Nenhum assunto cadastrado</p>'; return; }
        list.innerHTML = `<label class="qg-assunto-check todos"><input type="checkbox" id="qgAssTodos"> Selecionar todos</label>` + disc.assuntos.map(a => `<label class="qg-assunto-check"><input type="checkbox" value="${a.id}"> ${escapeHtml(a.nome)}</label>`).join('');
        document.getElementById('qgAssTodos')?.addEventListener('change', e => { list.querySelectorAll('input[type="checkbox"]:not(#qgAssTodos)').forEach(cb => { cb.checked = e.target.checked; }); });
    },
    _onImportDiscChange(){
        const discId = document.getElementById('qgImportDisc')?.value;
        const assSel = document.getElementById('qgImportAss'); if(!assSel) return;
        if(!discId){ assSel.innerHTML = '<option value="">Selecione disciplina</option>'; return; }
        const disc = (state.data.disciplinas || []).find(d => d.id === discId);
        if(!disc){ assSel.innerHTML = '<option value="">Selecione disciplina</option>'; return; }
        assSel.innerHTML = '<option value="">Selecione assunto</option>' + disc.assuntos.map(a => `<option value="${a.id}">${escapeHtml(a.nome)}</option>`).join('');
    },
    gerarPrompt(){
        const discId = document.getElementById('qgPromptDisc')?.value || '';
        const qtd = parseInt(document.getElementById('qgPromptQtd')?.value) || 5;
        const dif = document.getElementById('qgPromptDif')?.value || 'Médio';
        const temaManual = document.getElementById('qgTemaPrompt')?.value.trim() || '';
        let disciplina = ''; let assuntos = [];
        if(discId){
            const d = (state.data.disciplinas || []).find(x => x.id === discId);
            if(d){
                disciplina = d.nome;
                const checks = document.querySelectorAll('#qgPromptAssuntos input[type="checkbox"]:checked:not(#qgAssTodos)');
                assuntos = Array.from(checks).map(cb => { const a = d.assuntos.find(x => x.id === cb.value); return a ? a.nome : null; }).filter(Boolean);
            }
        }
        if(!disciplina && !temaManual){ toast('Selecione disciplina ou informe um tema.','error'); return; }
        const temaStr = disciplina ? `${disciplina}${assuntos.length > 0 ? ' — ' + assuntos.join(', ') : ''}` : temaManual;
        const prompt = `Crie ${qtd} questões no estilo CESPE/CEBRASPE, formato certo ou errado, com rigor técnico.\n\nTema: ${temaStr}\nNível de dificuldade: ${dif}\n\nRegras obrigatórias:\n- Enunciado técnico, objetivo e juridicamente preciso\n- Apenas uma assertiva por questão\n- Formato: ( ) Certo / ( ) Errado\n- Gabarito obrigatório após cada questão\n- Comentário técnico detalhado com fundamentação legal\n- Não use negrito ou markdown\n\nFormato (obrigatório):\n\nQuestão 1\nJulgue o item a seguir:\n[enunciado]\n( ) Certo\n( ) Errado\nGabarito: [Certo/Errado]\nComentário técnico: [explicação]\n\n[... continue até a questão ${qtd}]`;
        document.getElementById('qgPromptOutput').value = prompt;
        toast('Prompt gerado!', 'success');
    },
    copiarPrompt(){ const out = document.getElementById('qgPromptOutput'); if(!out.value){ toast('Gere um prompt primeiro.', 'error'); return; } out.select(); try{ document.execCommand('copy'); toast('Prompt copiado!', 'success'); }catch(e){ toast('Não foi possível copiar.','error'); } },
    render(){
        this.ensure();
        this._populatePromptDisciplinas();
        this._populateImportDisciplinas();
        this._updateHUD();
        this._updateThermometer();
        this._renderMetrics();
        this._renderQuestoes();
        this._renderHistoricoSessoes();
        this.renderAllCharts();
    },
    _updateHUD(){
        const coinsEl = document.getElementById('qgCoinsValue');
        const streakEl = document.getElementById('qgStreakValue');
        const bestEl = document.getElementById('qgBestValue');
        if(coinsEl) coinsEl.textContent = state.qg.coins.toLocaleString('pt-BR');
        if(streakEl) streakEl.textContent = state.qg.currentStreak;
        if(bestEl) bestEl.textContent = state.qg.bestStreak;
    },
    _renderMetrics(){
        const el = document.getElementById('qgMetricsGrid'); if(!el) return;
        const qs = state.qg.questoes || [];
        const total = qs.length;
        const resp = qs.filter(q => q.respostaUsuario != null).length;
        const acertos = qs.filter(q => acertouQuestao(q)).length;
        const erros = resp - acertos;
        const pct = resp > 0 ? (acertos/resp*100).toFixed(0) : 0;
        el.innerHTML = `
            <div class="metric-card info"><div class="metric-label"><i class="fas fa-question-circle"></i><span>Total</span></div><div class="metric-value">${total}</div></div>
            <div class="metric-card"><div class="metric-label"><i class="fas fa-list-check"></i><span>Respondidas</span></div><div class="metric-value">${resp}</div></div>
            <div class="metric-card success"><div class="metric-label"><i class="fas fa-check"></i><span>Acertos</span></div><div class="metric-value">${acertos}</div></div>
            <div class="metric-card danger"><div class="metric-label"><i class="fas fa-times"></i><span>Erros</span></div><div class="metric-value">${erros}</div></div>
            <div class="metric-card gold"><div class="metric-label"><i class="fas fa-percent"></i><span>Aproveitamento</span></div><div class="metric-value">${pct}%</div></div>
        `;
    },
    _vincText(q){
        if(!q.disciplinaId || !q.assuntoId) return '';
        const d = (state.data.disciplinas||[]).find(x => x.id === q.disciplinaId);
        const a = d?.assuntos.find(x => x.id === q.assuntoId);
        if(!d || !a) return '';
        return `<span class="qg-q-vinculo" title="Vinculada à disciplina"><i class="fas fa-link"></i> ${escapeHtml(d.nome)} › ${escapeHtml(a.nome)}</span>`;
    },
    _renderQuestoes(){
        const container = document.getElementById('qgQuestoesContainer'); if(!container) return;
        const qs = state.qg.questoes;
        if(qs.length === 0){
            container.innerHTML = `<div class="empty-state"><i class="fas fa-inbox"></i><h3>Nenhuma questão ainda</h3><p>Importe questões usando o campo acima (texto ou PDF).</p></div>`;
            document.getElementById('qgPagination').innerHTML = ''; return;
        }
        const totalPag = Math.ceil(qs.length / state.qgPorPagina);
        if(state.qgPagina > totalPag) state.qgPagina = totalPag;
        if(state.qgPagina < 1) state.qgPagina = 1;
        const start = (state.qgPagina - 1) * state.qgPorPagina;
        const pageQs = qs.slice(start, start + state.qgPorPagina);
        let html = '';
        pageQs.forEach((q, idxRel) => {
            const idx = start + idxRel;
            const respondida = q.respostaUsuario != null;
            const acertou = acertouQuestao(q);
            const cls = respondida ? (acertou ? 'acerto' : 'erro') : '';
            const vincHtml = this._vincText(q);
            html += `
                <div class="qg-questao-card ${cls}" data-idx="${idx}">
                    <div class="qg-q-header">
                        <span class="qg-q-num"><i class="fas fa-question-circle"></i> Questão ${idx+1}</span>
                        ${vincHtml}
                        <span class="qg-q-status ${respondida ? (acertou?'ok':'no') : ''}">${respondida ? (acertou ? '✅ Acertou' : '❌ Errou') : '⏳ Não respondida'}</span>
                    </div>
                    <div class="qg-q-enunciado">${escapeHtml(q.enunciado).replace(/\n/g,'<br>')}</div>
                    <div class="qg-q-acoes">
                        <button class="qg-btn-op certo ${q.respostaUsuario === 'certo' ? 'sel' : ''}" data-op="certo" ${respondida?'disabled':''}><i class="fas fa-check-circle"></i> Certo</button>
                        <button class="qg-btn-op errado ${q.respostaUsuario === 'errado' ? 'sel' : ''}" data-op="errado" ${respondida?'disabled':''}><i class="fas fa-times-circle"></i> Errado</button>
                        <button class="btn btn-sm btn-outline" data-comentario><i class="fas fa-comment-dots"></i> ${q.showComentario ? 'Ocultar' : 'Comentário'}</button>
                    </div>
                    <div class="qg-feedback ${respondida ? 'show ' + (acertou?'ok':'no') : ''}">${respondida ? `<strong>${acertou ? '✅ Você acertou!' : '❌ Você errou.'}</strong>Gabarito: ${q.gabarito ? 'Certo' : 'Errado'}` : ''}</div>
                    <div class="qg-comentario ${q.showComentario?'show':''}" id="qg-cm-${idx}">
                        <strong>💬 Comentário técnico</strong>
                        <p>${escapeHtml(q.comentario || 'Comentário não disponível.').replace(/\n/g,'<br>')}</p>
                        <button class="qg-comentario-btn" data-expand="${idx}"><i class="fas fa-expand"></i> Ler comentário completo</button>
                    </div>
                </div>
            `;
        });
        container.innerHTML = html;
        container.querySelectorAll('.qg-questao-card').forEach(card => {
            const idx = parseInt(card.dataset.idx);
            const q = state.qg.questoes[idx];
            const certoBtn = card.querySelector('[data-op="certo"]');
            const erradoBtn = card.querySelector('[data-op="errado"]');
            const comentBtn = card.querySelector('[data-comentario]');
            const expandBtn = card.querySelector('[data-expand]');
            if(certoBtn) certoBtn.addEventListener('click', () => this.responder(idx, 'certo'));
            if(erradoBtn) erradoBtn.addEventListener('click', () => this.responder(idx, 'errado'));
            if(comentBtn) comentBtn.addEventListener('click', () => {
                q.showComentario = !q.showComentario;
                const cm = document.getElementById('qg-cm-'+idx);
                if(cm) cm.classList.toggle('show', q.showComentario);
                comentBtn.innerHTML = `<i class="fas fa-comment-dots"></i> ${q.showComentario ? 'Ocultar' : 'Comentário'}`;
                salvarDados();
            });
            if(expandBtn) expandBtn.addEventListener('click', () => this._abrirComentarioModal(q));
        });
        const pag = document.getElementById('qgPagination');
        if(totalPag > 1){
            pag.innerHTML = `<div class="qg-pag"><button id="qgPrev" ${state.qgPagina===1?'disabled':''}><i class="fas fa-chevron-left"></i> Anterior</button><span class="qg-pag-info">Página ${state.qgPagina} de ${totalPag}</span><button id="qgNext" ${state.qgPagina===totalPag?'disabled':''}>Próxima <i class="fas fa-chevron-right"></i></button></div>`;
            document.getElementById('qgPrev')?.addEventListener('click', () => { if(state.qgPagina > 1){ state.qgPagina--; this.render(); } });
            document.getElementById('qgNext')?.addEventListener('click', () => { if(state.qgPagina < totalPag){ state.qgPagina++; this.render(); } });
        } else { pag.innerHTML = ''; }
    },
    _abrirComentarioModal(q){
        const modal = document.getElementById('qgCommentModal');
        const txt = document.getElementById('qgCommentModalText');
        if(!modal || !txt) return;
        txt.textContent = q.comentario || 'Comentário não disponível.';
        modal.classList.add('open');
    },
    _renderHistoricoSessoes(){
        const el = document.getElementById('qgSessionList'); if(!el) return;
        const sessoes = state.qg.sessoesAnteriores || [];
        if(sessoes.length === 0){ el.innerHTML = '<p class="text-muted" style="font-size:.85rem;">Nenhuma sessão anterior.</p>'; return; }
        el.innerHTML = sessoes.map(s => `
            <div class="qg-session-card">
                <div class="info">
                    <strong>${formatarDataHora(s.data)} ${s.id === state.qg.sessaoAtual ? '<span class="qg-session-badge">atual</span>' : ''}</strong>
                    <span>${s.total} questões · ${s.respondidas} respondidas · ${s.pct.toFixed(0)}%</span>
                </div>
                <div style="display:flex;gap:6px;flex-wrap:wrap;"><button class="btn btn-sm btn-danger" data-del="${s.id}"><i class="fas fa-trash"></i></button></div>
            </div>
        `).join('');
        el.querySelectorAll('[data-del]').forEach(b => b.addEventListener('click', () => { if(confirm('Excluir esta sessão?')) { state.qg.sessoesAnteriores = state.qg.sessoesAnteriores.filter(x => x.id !== b.dataset.del); salvarDados(); this._renderHistoricoSessoes(); } }));
    },
    mostrarHistorico(){ const el = document.getElementById('qgSessionHistory'); if(el) el.style.display = 'block'; this._renderHistoricoSessoes(); },
    renderAllCharts(){
        if(typeof Chart === 'undefined') return;
        this.ensure();
        const isDark = document.body.classList.contains('dark');
        const textColor = isDark ? '#B9B0CC' : '#4A3B6B';
        const gridColor = isDark ? 'rgba(140,82,255,.08)' : 'rgba(140,82,255,.1)';
        let acertosTotal = 0, errosTotal = 0;
        (state.qg.sessoesAnteriores||[]).forEach(s => { acertosTotal += s.acertos; errosTotal += s.erros; });
        const qs = state.qg.questoes || [];
        qs.forEach(q => { if(q.respostaUsuario != null){ if(acertouQuestao(q)) acertosTotal++; else errosTotal++; } });
        const pieCtx = document.getElementById('qgChartPie');
        if(pieCtx){
            if(window._qgPieChart) window._qgPieChart.destroy();
            window._qgPieChart = new Chart(pieCtx, { type:'doughnut', data:{ labels:['Acertos','Erros'], datasets:[{ data:[acertosTotal, errosTotal || (acertosTotal === 0 ? 1 : 0)], backgroundColor:['#16a34a','#dc2626'], borderWidth:0, hoverOffset:8 }] }, options:{ responsive:true, maintainAspectRatio:false, cutout:'70%', plugins:{ legend:{ position:'bottom', labels:{ color:textColor, boxWidth:10, padding:14 } } } } });
        }
        const sessCtx = document.getElementById('qgChartSessions');
        if(sessCtx){
            const sessoes = [...(state.qg.sessoesAnteriores||[])].reverse();
            const labels = sessoes.map((s,i)=>'S'+(i+1));
            const pcts = sessoes.map(s => s.pct);
            if(window._qgSessChart) window._qgSessChart.destroy();
            window._qgSessChart = new Chart(sessCtx, { type:'bar', data:{ labels, datasets:[{ label:'% Acertos', data:pcts, backgroundColor: pcts.map(p => p>=80?'#16a34a':p>=60?'#8c52ff':p>=40?'#f59e0b':'#dc2626'), borderRadius:8 }] }, options:{ responsive:true, maintainAspectRatio:false, plugins:{ legend:{ display:false } }, scales:{ x:{ grid:{display:false}, ticks:{color:textColor} }, y:{ beginAtZero:true, max:100, grid:{color:gridColor}, ticks:{color:textColor, callback:v=>v+'%'} } } } });
        }
        const evolCtx = document.getElementById('qgChartEvol');
        if(evolCtx){
            const recentes = [...(state.qg.sessoesAnteriores||[])].slice(0,7).reverse();
            const labels = recentes.map((s,i)=>'Sessão '+(i+1));
            const pcts = recentes.map(s => s.pct);
            if(window._qgEvolChart) window._qgEvolChart.destroy();
            window._qgEvolChart = new Chart(evolCtx, { type:'line', data:{ labels, datasets:[{ label:'% Acertos', data:pcts, borderColor:'#8c52ff', backgroundColor:'rgba(140,82,255,.12)', tension:.38, fill:true, pointRadius:5, pointBackgroundColor:'#8c52ff', pointBorderColor:'#fff', pointBorderWidth:2 }] }, options:{ responsive:true, maintainAspectRatio:false, plugins:{ legend:{ display:false } }, scales:{ x:{ grid:{color:gridColor}, ticks:{color:textColor} }, y:{ beginAtZero:true, max:100, grid:{color:gridColor}, ticks:{color:textColor, callback:v=>v+'%'} } } } });
        }
    },
    abrirSlide(){
        if(state.qg.questoes.length === 0){ toast('Importe questões primeiro.', 'error'); return; }
        state.qgSlide.active = true;
        state.qgSlide.index = Math.max(0, state.qg.questoes.findIndex(q => q.respostaUsuario == null));
        if(state.qgSlide.index < 0) state.qgSlide.index = 0;
        state.qgSlide.comentarioOpen = false;
        document.getElementById('qgSlideOverlay').classList.remove('hidden');
        document.body.style.overflow = 'hidden';
        this._renderSlide();
    },
    fecharSlide(){ state.qgSlide.active = false; document.getElementById('qgSlideOverlay').classList.add('hidden'); document.body.style.overflow = ''; this.render(); },
    _renderSlide(){
        const qs = state.qg.questoes;
        if(qs.length === 0){ this.fecharSlide(); return; }
        if(state.qgSlide.index >= qs.length) state.qgSlide.index = qs.length-1;
        if(state.qgSlide.index < 0) state.qgSlide.index = 0;
        const q = qs[state.qgSlide.index];
        const idx = state.qgSlide.index;
        const respondida = q.respostaUsuario != null;
        const acertou = acertouQuestao(q);
        document.getElementById('qgSlideProgress').textContent = `${idx+1} / ${qs.length}`;
        document.getElementById('qgSlideNavInfo').textContent = `Questão ${idx+1} de ${qs.length}`;
        document.getElementById('qgSlideZoomReset').textContent = Math.round(state.qgSlide.zoom*100)+'%';
        const card = document.getElementById('qgSlideCard');
        card.style.setProperty('--slide-zoom', state.qgSlide.zoom);
        const certoCls = 'qg-slide-alt' + (q.respostaUsuario === 'certo' ? ' sel' : '') + (respondida ? (q.gabarito ? ' correct' : '') : '');
        const erradoCls = 'qg-slide-alt' + (q.respostaUsuario === 'errado' ? ' sel' : '') + (respondida ? (!q.gabarito ? ' correct' : '') : '');
        card.innerHTML = `
            <div class="qg-slide-card-inner">
                <span class="qg-slide-q-num"><i class="fas fa-question-circle"></i> Questão ${idx+1}</span>
                <div class="qg-slide-enunciado">${escapeHtml(q.enunciado).replace(/\n/g,'<br>')}</div>
                <div class="qg-slide-alts">
                    <button class="${certoCls}" data-slide-op="certo" ${respondida?'disabled':''}><span class="letra">C</span> Certo</button>
                    <button class="${erradoCls}" data-slide-op="errado" ${respondida?'disabled':''}><span class="letra">E</span> Errado</button>
                </div>
                ${respondida ? `<div class="qg-slide-feedback ${acertou?'ok':'no'}"><strong>${acertou?'✅ Você acertou!':'❌ Você errou.'}</strong>Gabarito: ${q.gabarito ? 'Certo' : 'Errado'}</div>` : ''}
            </div>
            <div class="qg-slide-comment">
                <button class="qg-slide-comment-toggle ${state.qgSlide.comentarioOpen?'open':''}" id="qgSlideCommentToggle"><span><i class="fas fa-comment-dots"></i> Comentário técnico</span><i class="fas fa-chevron-down arrow"></i></button>
                <div class="qg-slide-comment-body ${state.qgSlide.comentarioOpen?'open':''}" id="qgSlideCommentBody">${escapeHtml(q.comentario || 'Comentário não disponível.').replace(/\n/g,'<br>')}</div>
            </div>
        `;
        card.querySelectorAll('[data-slide-op]').forEach(btn => { btn.addEventListener('click', () => this._responderSlide(btn.dataset.slideOp)); });
        document.getElementById('qgSlideCommentToggle')?.addEventListener('click', () => {
            state.qgSlide.comentarioOpen = !state.qgSlide.comentarioOpen;
            document.getElementById('qgSlideCommentToggle').classList.toggle('open', state.qgSlide.comentarioOpen);
            document.getElementById('qgSlideCommentBody').classList.toggle('open', state.qgSlide.comentarioOpen);
        });
        document.getElementById('qgSlidePrevBtn').disabled = idx === 0;
        document.getElementById('qgSlideNextBtn').disabled = idx === qs.length-1;
    },
    _responderSlide(resp){
        const q = state.qg.questoes[state.qgSlide.index];
        if(!q || q.respostaUsuario != null) return;
        q.respostaUsuario = resp;
        const acertou = normalizarResposta(resp) === normalizarResposta(q.gabarito);
        if(acertou) this._onAcerto(state.qgSlide.index+1); else this._onErro();
        this._vincularResultadoDisciplina(q, acertou);
        salvarDados(); this._renderSlide(); this._updateThermometer(); this._checkTrophy();
        setTimeout(()=>this._checkSessaoCompleta(), 300);
    },
    slideNext(){ if(state.qgSlide.index < state.qg.questoes.length-1){ state.qgSlide.index++; state.qgSlide.comentarioOpen = false; this._renderSlide(); document.getElementById('qgSlideMain').scrollTop = 0; } },
    slidePrev(){ if(state.qgSlide.index > 0){ state.qgSlide.index--; state.qgSlide.comentarioOpen = false; this._renderSlide(); document.getElementById('qgSlideMain').scrollTop = 0; } },
    slideZoom(delta){ const next = Math.max(0.85, Math.min(1.8, state.qgSlide.zoom + delta)); state.qgSlide.zoom = Math.round(next*100)/100; document.getElementById('qgSlideCard').style.setProperty('--slide-zoom', state.qgSlide.zoom); document.getElementById('qgSlideZoomReset').textContent = Math.round(state.qgSlide.zoom*100)+'%'; },
    slideZoomReset(){ state.qgSlide.zoom = 1; document.getElementById('qgSlideCard').style.setProperty('--slide-zoom', 1); document.getElementById('qgSlideZoomReset').textContent = '100%'; },
    renderAudioSettings(){
        const el = document.getElementById('qgAudioSettings'); if(!el) return;
        el.innerHTML = `
            <div class="qg-setting-row"><div class="qg-setting-info"><strong>Efeitos sonoros</strong><span>Ativar sons de acerto, erro e recompensas</span></div><label class="qg-switch"><input type="checkbox" id="qgSoundEnabled" ${QGAudio.isEnabled()?'checked':''}><span class="qg-switch-slider"></span></label></div>
            <div class="qg-setting-row column"><div class="qg-setting-info" style="display:flex;justify-content:space-between;align-items:center;"><div><strong>Volume geral</strong><span>Efeitos e recompensas</span></div><strong id="qgVolumeLabel" style="color:var(--accent);font-size:.95rem;">${QGAudio.getVolume()}%</strong></div><input type="range" id="qgVolumeRange" min="0" max="100" value="${QGAudio.getVolume()}" class="qg-range"></div>
        `;
        document.getElementById('qgSoundEnabled')?.addEventListener('change', e => { QGAudio.setEnabled(e.target.checked); });
        document.getElementById('qgVolumeRange')?.addEventListener('input', e => { const v = parseInt(e.target.value); const lbl = document.getElementById('qgVolumeLabel'); if(lbl) lbl.textContent = v+'%'; QGAudio.setVolume(v); });
    },
    abrirSoundModal(){
        const body = document.getElementById('qgSoundModalBody'); if(!body) return;
        body.innerHTML = `
            <div class="qg-setting-row"><div class="qg-setting-info"><strong>Efeitos sonoros</strong><span>Ativar sons</span></div><label class="qg-switch"><input type="checkbox" id="qgSoundEnabledModal" ${QGAudio.isEnabled()?'checked':''}><span class="qg-switch-slider"></span></label></div>
            <div class="qg-setting-row column"><div class="qg-setting-info" style="display:flex;justify-content:space-between;align-items:center;"><div><strong>Volume</strong></div><strong id="qgVolumeLabelModal" style="color:var(--accent);font-size:.95rem;">${QGAudio.getVolume()}%</strong></div><input type="range" id="qgVolumeRangeModal" min="0" max="100" value="${QGAudio.getVolume()}" class="qg-range"></div>
        `;
        document.getElementById('qgSoundEnabledModal')?.addEventListener('change', e => { QGAudio.setEnabled(e.target.checked); QG.renderAudioSettings(); });
        document.getElementById('qgVolumeRangeModal')?.addEventListener('input', e => { const v = parseInt(e.target.value); const lbl = document.getElementById('qgVolumeLabelModal'); if(lbl) lbl.textContent = v+'%'; QGAudio.setVolume(v); QG.renderAudioSettings(); });
        document.getElementById('qgSoundModal').classList.add('open');
    }
};

/* ===== CICLO / REVISÕES / GRADE — preservados ===== */
const Ciclo = {
    wizard: { step:0, disciplinas:[], config:{}, sessoes:[] },
    manual: null,
    chartInstance: null,
    get plan(){ return state.data.planejamento; },
    ensure(){
        if(!state.data.planejamento){ state.data.planejamento = { ciclos:[], cicloAtivoId:null, ciclosConcluidos:0, historico:[], corDisciplinas:{}, ultimaConfig:null, gradeConfig:null }; }
        const p = state.data.planejamento;
        if(!Array.isArray(p.ciclos)) p.ciclos = [];
        if(!Array.isArray(p.historico)) p.historico = [];
        if(!p.corDisciplinas) p.corDisciplinas = {};
        if(typeof p.ciclosConcluidos !== 'number') p.ciclosConcluidos = 0;
        (state.data.disciplinas||[]).forEach((d, i) => { if(!p.corDisciplinas[d.id]) p.corDisciplinas[d.id] = CICLO_CORES[i % CICLO_CORES.length]; });
    },
    corDisc(discId){ this.ensure(); return this.plan.corDisciplinas[discId] || '#8c52ff'; },
    getCicloAtivo(){ this.ensure(); if(!this.plan.cicloAtivoId) return null; return this.plan.ciclos.find(c => c.id === this.plan.cicloAtivoId) || null; },
    calcProgresso(ciclo){
        if(!ciclo || ciclo.cargaHorariaTotalMin <= 0) return { pct:0, horas:0, totalHoras:0, voltas: ciclo?.voltasCompletas || 0 };
        const horasAcum = ciclo.horasAcumuladasMin || 0;
        const totalHoras = ciclo.cargaHorariaTotalMin / 60;
        const pct = Math.min(100, (horasAcum / ciclo.cargaHorariaTotalMin) * 100);
        return { pct, horas: horasAcum/60, totalHoras, voltas: ciclo.voltasCompletas || 0 };
    },
    registrarEstudo(duracaoMin){
        this.ensure();
        const ciclo = this.getCicloAtivo();
        if(!ciclo || ciclo.cargaHorariaTotalMin <= 0) return;
        ciclo.horasAcumuladasMin = (ciclo.horasAcumuladasMin || 0) + duracaoMin;
        let concluiu = false;
        while(ciclo.horasAcumuladasMin >= ciclo.cargaHorariaTotalMin){
            ciclo.horasAcumuladasMin -= ciclo.cargaHorariaTotalMin;
            ciclo.voltasCompletas = (ciclo.voltasCompletas || 0) + 1;
            this.plan.ciclosConcluidos++;
            this.plan.historico.unshift({ id: gerarId(), cicloId: ciclo.id, nome: ciclo.nome, volta: ciclo.voltasCompletas, concluidoEm: new Date().toISOString() });
            concluiu = true;
        }
        if(concluiu){ setTimeout(() => toast(`🎉 Ciclo "${ciclo.nome}" — volta ${ciclo.voltasCompletas} concluída!`, 'success'), 100); QGAudio.play('victory'); }
        salvarDados();
    },
    temMovimentacoes(){
        if((state.data.sessoes || []).length > 0) return true;
        if((state.data.cronograma || []).some(a => a.status === 'concluida' && (a.duracaoRealizadaMin || 0) > 0)) return true;
        QG.ensure();
        if(state.qg.questoes.some(q => q.respostaUsuario != null)) return true;
        return false;
    },
    render(){
        this.ensure();
        const view = document.getElementById('cronCiclosView'); if(!view) return;
        if(this.wizard.step > 0) { this.renderWizard(); return; }
        if(this.manual) { this.renderManual(); return; }
        const cicloAtivo = this.getCicloAtivo();
        if(cicloAtivo) this.renderCicloAtivo(cicloAtivo);
        else this.renderHome();
    },
    renderHome(){
        const view = document.getElementById('cronCiclosView'); if(!view) return;
        const ciclos = this.plan.ciclos;
        let html = '';
        if(ciclos.length === 0){
            html = `<div class="ciclo-chooser">
                <div class="ciclo-chooser-card" onclick="App.Ciclo.iniciarWizardAuto()"><div class="ciclo-chooser-icon"><i class="fas fa-magic"></i></div><h3>Quero ajuda do VULP+</h3><p>Planejamento automático.</p><button class="btn btn-primary" style="margin-top:16px;width:100%;justify-content:center;"><i class="fas fa-wand-magic-sparkles"></i> Começar</button></div>
                <div class="ciclo-chooser-card" onclick="App.Ciclo.iniciarManual()"><div class="ciclo-chooser-icon"><i class="fas fa-hand-pointer"></i></div><h3>Vou criar sozinho</h3><p>Monte seu próprio ciclo.</p><button class="btn btn-outline" style="margin-top:16px;width:100%;justify-content:center;"><i class="fas fa-plus"></i> Criar manual</button></div>
            </div>`;
        } else {
            html = `<div class="section-block"><div class="section-header"><h2><i class="fas fa-list"></i> Seus ciclos</h2><button class="btn btn-sm btn-primary" onclick="App.Ciclo.iniciarWizardAuto()"><i class="fas fa-plus"></i> Novo</button></div>
                ${ciclos.map(c => this._renderCicloCard(c)).join('')}
            </div>`;
            html += this._renderProgresso();
        }
        view.innerHTML = html;
    },
    _renderCicloCard(ciclo){
        const ativo = this.plan.cicloAtivoId === ciclo.id;
        return `<div class="qg-session-card ${ativo?'current':''}" style="margin-bottom:10px;">
            <div class="info"><strong>${escapeHtml(ciclo.nome)} ${ativo?'<span class="qg-session-badge">ativo</span>':''}</strong><span>${ciclo.sessoes.length} sessões · ${(ciclo.cargaHorariaTotalMin/60).toFixed(1)}h · ${ciclo.voltasCompletas||0} volta(s)</span></div>
            <div style="display:flex;gap:6px;flex-wrap:wrap;">
                <button class="btn btn-sm ${ativo?'btn-outline':'btn-primary'}" onclick="App.Ciclo.setAtivo('${ciclo.id}')"><i class="fas fa-play"></i> ${ativo?'Ativo':'Ativar'}</button>
                <button class="btn btn-sm btn-outline" onclick="App.Ciclo.editarCiclo('${ciclo.id}')"><i class="fas fa-edit"></i></button>
                <button class="btn btn-sm btn-danger" onclick="App.Ciclo.excluirCiclo('${ciclo.id}')"><i class="fas fa-trash"></i></button>
            </div>
        </div>`;
    },
    _renderProgresso(){
        const cicloAtivo = this.getCicloAtivo();
        const plan = this.plan;
        if(!cicloAtivo){ return `<div class="ciclo-progress"><div class="ciclo-progress-head"><div class="ciclo-progress-title"><i class="fas fa-trophy"></i> Ciclos concluídos</div><div class="ciclo-progress-count">${plan.ciclosConcluidos}</div></div><p style="font-size:.85rem;color:var(--text-secondary);">Ative um ciclo para contabilizar horas.</p></div>`; }
        const prog = this.calcProgresso(cicloAtivo);
        return `<div class="ciclo-progress"><div class="ciclo-progress-head"><div><div class="ciclo-progress-title"><i class="fas fa-gauge-high"></i> Progresso do ciclo ativo</div><div style="font-size:.9rem;font-weight:700;margin-top:2px;">${escapeHtml(cicloAtivo.nome)}</div></div><div style="text-align:right;"><div class="ciclo-progress-count">${plan.ciclosConcluidos}</div><div style="font-size:.68rem;text-transform:uppercase;letter-spacing:.5px;color:var(--text-muted);font-weight:700;">Concluídos</div></div></div><div class="ciclo-progress-bar"><div class="ciclo-progress-fill" style="width:${prog.pct}%"></div></div><div class="ciclo-progress-stats"><span><i class="fas fa-clock" style="color:var(--accent)"></i> <strong>${prog.horas.toFixed(1)}h</strong> de ${prog.totalHoras.toFixed(1)}h</span><span>Restam <strong>${(prog.totalHoras - prog.horas).toFixed(1)}h</strong></span><span>Voltas: <strong>${prog.voltas}</strong></span></div></div>`;
    },
    renderCicloAtivo(ciclo){
        const view = document.getElementById('cronCiclosView'); if(!view) return;
        const sessoes = [...ciclo.sessoes].sort((a,b) => a.ordem - b.ordem);
        const totalMin = sessoes.reduce((s, x) => s + x.duracaoMin, 0);
        const porDisc = {};
        sessoes.forEach(s => { porDisc[s.disciplinaId] = (porDisc[s.disciplinaId] || 0) + s.duracaoMin; });
        let html = this._renderProgresso();
        html += `<div class="ciclo-view"><div class="ciclo-panel"><h3><i class="fas fa-list-ol"></i> Sequência do ciclo</h3><div style="font-size:.78rem;color:var(--text-muted);margin-bottom:12px;">${sessoes.length} sessões · ${(totalMin/60).toFixed(1)}h</div><div class="ciclo-sessoes-list">${sessoes.map((s, i) => { const d = state.data.disciplinas.find(x => x.id === s.disciplinaId); const cor = this.corDisc(s.disciplinaId); const pct = totalMin > 0 ? ((porDisc[s.disciplinaId] / totalMin) * 100).toFixed(0) : 0; return `<div class="ciclo-sessao-item" style="border-left-color:${cor}"><div class="ciclo-sessao-num">${i+1}</div><div class="ciclo-sessao-info"><strong style="color:${cor}">${d ? escapeHtml(d.nome) : 'Disciplina removida'}</strong><span>${pct}% do ciclo</span></div><div class="ciclo-sessao-dur">${s.duracaoMin}min</div></div>`; }).join('')}</div></div><div class="ciclo-panel"><h3><i class="fas fa-chart-pie"></i> Distribuição</h3><div class="ciclo-chart-wrap"><canvas id="cicloChart"></canvas></div></div></div><div style="display:flex;gap:8px;justify-content:space-between;flex-wrap:wrap;"><button class="btn btn-outline" onclick="App.Ciclo.iniciarWizardAuto()"><i class="fas fa-magic"></i> Novo ciclo automático</button><button class="btn btn-outline" onclick="App.Ciclo.iniciarManual()"><i class="fas fa-plus"></i> Novo manual</button></div>`;
        view.innerHTML = html;
        setTimeout(() => this._renderChart(ciclo), 50);
    },
    _renderChart(ciclo){
        const c = ciclo || this.getCicloAtivo(); if(!c) return;
        const ctx = document.getElementById('cicloChart'); if(!ctx || typeof Chart === 'undefined') return;
        if(this.chartInstance){ this.chartInstance.destroy(); this.chartInstance = null; }
        const porDisc = {};
        c.sessoes.forEach(s => { porDisc[s.disciplinaId] = (porDisc[s.disciplinaId] || 0) + s.duracaoMin; });
        const labels = [], data = [], colors = [];
        Object.entries(porDisc).sort((a,b) => b[1]-a[1]).forEach(([discId, min]) => {
            const d = state.data.disciplinas.find(x => x.id === discId);
            labels.push(d ? d.nome : '?'); data.push(+(min/60).toFixed(2)); colors.push(this.corDisc(discId));
        });
        const isDark = document.body.classList.contains('dark');
        this.chartInstance = new Chart(ctx, { type: 'doughnut', data: { labels, datasets: [{ data, backgroundColor: colors, borderColor: isDark ? '#171a21' : '#fff', borderWidth: 2 }] }, options: { responsive: true, maintainAspectRatio: false, cutout: '60%', plugins: { legend: { position: 'bottom', labels: { boxWidth: 10, padding: 8, usePointStyle: true, font: { size: 10 }, color: isDark ? '#b0b8c4' : '#5a6270' } }, tooltip: { callbacks: { label: c => `${c.label}: ${c.parsed.toFixed(2)}h` } } } } });
    },
    iniciarWizardAuto(){ this.ensure(); this.wizard = { step:1, disciplinas:[], config:{}, sessoes:[] }; this.manual = null; this.render(); },
    renderWizard(){
        const view = document.getElementById('cronCiclosView'); if(!view) return;
        const html = `<div class="wizard-container"><div class="wizard-steps">${[1,2,3,4].map(n => `<div class="wizard-step-dot ${this.wizard.step===n?'active':this.wizard.step>n?'done':''}"><span class="num">${this.wizard.step>n?'✓':n}</span> ${['Disciplinas','Importância','Disponibilidade','Ciclo'][n-1]}</div>`).join('')}</div><div class="wizard-body">${this._renderWizardBody()}</div><div class="wizard-actions"><button class="btn btn-outline" onclick="App.Ciclo.wizardVoltar()"><i class="fas fa-arrow-left"></i> ${this.wizard.step===1?'Cancelar':'Voltar'}</button><button class="btn btn-primary" onclick="App.Ciclo.wizardAvancar()">${this.wizard.step===4?'Salvar ciclo':'Próximo'} <i class="fas fa-arrow-right"></i></button></div></div>`;
        view.innerHTML = html;
        if(this.wizard.step === 1) this._bindWizardStep1();
        if(this.wizard.step === 2) this._bindWizardStep2();
        if(this.wizard.step === 3) this._bindWizardStep3();
        if(this.wizard.step === 4) this.renderCicloPreview();
    },
    _renderWizardBody(){
        const step = this.wizard.step;
        if(step === 1){
            const discs = (state.data.disciplinas||[]).filter(d => d.ativo !== false);
            if(discs.length === 0) return `<h3>Nenhuma disciplina</h3><p class="desc">Cadastre disciplinas primeiro.</p>`;
            return `<h3><i class="fas fa-book-open" style="color:var(--accent);margin-right:6px;"></i> Selecione as disciplinas</h3><p class="desc">Escolha as disciplinas do ciclo.</p><div class="wizard-disc-list">${discs.map(d => `<label class="wizard-disc-check ${this.wizard.disciplinas.includes(d.id)?'selected':''}" data-disc-id="${d.id}"><input type="checkbox" ${this.wizard.disciplinas.includes(d.id)?'checked':''}><span>${escapeHtml(d.nome)}</span></label>`).join('')}</div>`;
        }
        if(step === 2){
            const discs = this.wizard.disciplinas.map(id => state.data.disciplinas.find(d => d.id === id)).filter(Boolean);
            const prios = discs.map(d => { const cfg = this.wizard.config[d.id] || {}; const imp = cfg.importancia || 3; const con = cfg.conhecimento || 3; return { id: d.id, nome: d.nome, imp, con, prio: imp * (6 - con) }; });
            const soma = prios.reduce((s, p) => s + p.prio, 0) || 1;
            prios.forEach(p => p.peso = (p.prio / soma) * 100);
            return `<h3><i class="fas fa-star" style="color:var(--accent);margin-right:6px;"></i> Importância e conhecimento</h3><p class="desc">Importância × (6 − Conhecimento).</p>${prios.map(p => `<div class="wizard-disc-config" data-cfg-id="${p.id}"><div class="wdc-name">${escapeHtml(p.nome)}</div><div><label>Importância</label><select data-imp>${[1,2,3,4,5].map(n=>`<option value="${n}" ${p.imp===n?'selected':''}>${n}</option>`).join('')}</select></div><div><label>Conhecimento</label><select data-con>${[1,2,3,4,5].map(n=>`<option value="${n}" ${p.con===n?'selected':''}>${n}</option>`).join('')}</select></div><div class="wdc-peso"><span>${p.peso.toFixed(0)}%</span></div></div>`).join('')}`;
        }
        if(step === 3){
            const cfg = this.wizard.config._disp || { horas: 20, dias: [1,2,3,4,5,6], min: 45, max: 90 };
            const dias = ['Dom','Seg','Ter','Qua','Qui','Sex','Sáb'];
            return `<h3><i class="fas fa-clock" style="color:var(--accent);margin-right:6px;"></i> Disponibilidade</h3><p class="desc">Defina sua disponibilidade semanal.</p><div class="form-group"><label>Horas semanais</label><input type="number" id="wzHoras" min="1" max="80" value="${cfg.horas}"></div><div class="form-group"><label>Dias</label><div class="wizard-days">${dias.map((d, i) => `<button type="button" class="wizard-day-btn ${cfg.dias.includes(i)?'selected':''}" data-day="${i}">${d}</button>`).join('')}</div></div><div class="form-row"><div class="form-group"><label>Sessão mín (min)</label><input type="number" id="wzMin" min="15" max="180" value="${cfg.min}"></div><div class="form-group"><label>Sessão máx (min)</label><input type="number" id="wzMax" min="15" max="240" value="${cfg.max}"></div></div>`;
        }
        if(step === 4){ return `<h3><i class="fas fa-wand-magic-sparkles" style="color:var(--accent);margin-right:6px;"></i> Ciclo gerado!</h3><p class="desc">Revise o ciclo abaixo.</p><div class="form-group"><label>Nome do ciclo</label><input type="text" id="wzNome" value="${escapeHtml(this.wizard.config._nome || 'Meu ciclo automático')}"></div><div id="wzPreview"></div>`; }
    },
    _bindWizardStep1(){
        document.querySelectorAll('.wizard-disc-check').forEach(el => {
            const id = el.dataset.discId;
            const cb = el.querySelector('input');
            const toggle = (checked) => { if(checked){ if(!this.wizard.disciplinas.includes(id)) this.wizard.disciplinas.push(id); el.classList.add('selected'); } else { this.wizard.disciplinas = this.wizard.disciplinas.filter(x => x !== id); el.classList.remove('selected'); } };
            el.onclick = (e) => { if(e.target.tagName === 'INPUT') return; e.preventDefault(); cb.checked = !cb.checked; toggle(cb.checked); };
            cb.onchange = () => toggle(cb.checked);
        });
    },
    _bindWizardStep2(){
        document.querySelectorAll('.wizard-disc-config').forEach(el => {
            const id = el.dataset.cfgId;
            if(!this.wizard.config[id]) this.wizard.config[id] = { importancia: 3, conhecimento: 3 };
            const imp = el.querySelector('[data-imp]'), con = el.querySelector('[data-con]');
            const update = () => { this.wizard.config[id].importancia = parseInt(imp.value); this.wizard.config[id].conhecimento = parseInt(con.value); this._recalcPesosWizard(); };
            imp.onchange = update; con.onchange = update;
        });
    },
    _recalcPesosWizard(){
        const discs = this.wizard.disciplinas.map(id => state.data.disciplinas.find(d => d.id === id)).filter(Boolean);
        const prios = discs.map(d => { const cfg = this.wizard.config[d.id] || { importancia: 3, conhecimento: 3 }; return cfg.importancia * (6 - cfg.conhecimento); });
        const soma = prios.reduce((a,b) => a+b, 0) || 1;
        document.querySelectorAll('.wizard-disc-config').forEach((el, i) => { const span = el.querySelector('.wdc-peso span'); if(span) span.textContent = ((prios[i] / soma) * 100).toFixed(0) + '%'; });
    },
    _bindWizardStep3(){ document.querySelectorAll('.wizard-day-btn').forEach(btn => { btn.onclick = () => { btn.classList.toggle('selected'); }; }); },
    wizardVoltar(){ if(this.wizard.step === 1){ this.wizard = { step:0, disciplinas:[], config:{}, sessoes:[] }; this.render(); return; } this.wizard.step--; this.renderWizard(); },
    wizardAvancar(){
        const step = this.wizard.step;
        if(step === 1){ if(this.wizard.disciplinas.length === 0){ toast('Selecione ao menos uma disciplina.','error'); return; } this.wizard.disciplinas.forEach(id => { if(!this.wizard.config[id]) this.wizard.config[id] = { importancia: 3, conhecimento: 3 }; }); this.wizard.step = 2; this.renderWizard(); }
        else if(step === 2){ this.wizard.step = 3; this.renderWizard(); }
        else if(step === 3){
            const disp = this.wizard.config._disp || {};
            disp.horas = parseInt(document.getElementById('wzHoras').value) || 20;
            disp.min = parseInt(document.getElementById('wzMin').value) || 45;
            disp.max = parseInt(document.getElementById('wzMax').value) || 90;
            disp.dias = Array.from(document.querySelectorAll('.wizard-day-btn.selected')).map(b => parseInt(b.dataset.day));
            if(disp.dias.length === 0){ toast('Selecione ao menos um dia.','error'); return; }
            if(disp.min < 15 || disp.max > 300 || disp.min > disp.max){ toast('Durações inválidas.','error'); return; }
            this.wizard.config._disp = disp;
            const result = this._gerarCicloAuto();
            if(!result.ok){ toast(result.msg, 'error'); return; }
            this.wizard.sessoes = result.sessoes;
            this.wizard.cargaTotalMin = result.cargaTotalMin;
            this.wizard.step = 4; this.renderWizard();
        }
        else if(step === 4){ this._salvarCicloAuto(); }
    },
    _gerarCicloAuto(){
        const discIds = this.wizard.disciplinas;
        const cfgDisp = this.wizard.config._disp;
        if(!discIds.length || !cfgDisp) return { ok:false, msg:'Configuração incompleta.' };
        const prios = discIds.map(id => { const cfg = this.wizard.config[id]; return { id, prioridade: cfg.importancia * (6 - cfg.conhecimento) }; });
        const soma = prios.reduce((s, p) => s + p.prioridade, 0);
        if(soma <= 0) return { ok:false, msg:'Prioridades inválidas.' };
        const totalMin = cfgDisp.horas * 60;
        prios.forEach(p => p.minutos = (p.prioridade / soma) * totalMin);
        const sessoes = [];
        prios.forEach(p => {
            let restante = Math.round(p.minutos);
            if(restante <= 0) return;
            const nSessoes = Math.max(1, Math.ceil(restante / cfgDisp.max));
            const durBase = Math.floor(restante / nSessoes);
            const sobra = restante - durBase * nSessoes;
            for(let i = 0; i < nSessoes; i++){
                let dur = durBase + (i < sobra ? 1 : 0);
                if(dur < cfgDisp.min) dur = Math.min(cfgDisp.min, restante);
                sessoes.push({ disciplinaId: p.id, duracaoMin: dur });
            }
        });
        const porDisc = {};
        sessoes.forEach(s => { if(!porDisc[s.disciplinaId]) porDisc[s.disciplinaId] = []; porDisc[s.disciplinaId].push(s); });
        const interleaved = [];
        const maxLen = Math.max(...Object.values(porDisc).map(a => a.length));
        for(let i = 0; i < maxLen; i++){ for(const discId in porDisc){ if(porDisc[discId][i]) interleaved.push(porDisc[discId][i]); } }
        const dias = [...cfgDisp.dias].sort((a,b) => a-b);
        interleaved.forEach((s, i) => { s.ordem = i; s.diaSemana = dias[i % dias.length]; });
        const cargaTotal = interleaved.reduce((s, x) => s + x.duracaoMin, 0);
        return { ok:true, sessoes: interleaved, cargaTotalMin: cargaTotal };
    },
    renderCicloPreview(){
        const preview = document.getElementById('wzPreview'); if(!preview) return;
        const sessoes = this.wizard.sessoes;
        const porDisc = {};
        sessoes.forEach(s => { porDisc[s.disciplinaId] = (porDisc[s.disciplinaId]||0) + s.duracaoMin; });
        const totalMin = sessoes.reduce((a,s) => a+s.duracaoMin, 0);
        preview.innerHTML = `<div style="background:var(--bg-body);border-radius:12px;padding:14px;margin-bottom:12px;display:flex;justify-content:space-around;flex-wrap:wrap;gap:10px;"><div><div style="font-size:.68rem;text-transform:uppercase;color:var(--text-muted);font-weight:700;">Sessões</div><div style="font-size:1.2rem;font-weight:900;color:var(--accent);">${sessoes.length}</div></div><div><div style="font-size:.68rem;text-transform:uppercase;color:var(--text-muted);font-weight:700;">Carga</div><div style="font-size:1.2rem;font-weight:900;color:var(--accent);">${(totalMin/60).toFixed(1)}h</div></div><div><div style="font-size:.68rem;text-transform:uppercase;color:var(--text-muted);font-weight:700;">Disciplinas</div><div style="font-size:1.2rem;font-weight:900;color:var(--accent);">${Object.keys(porDisc).length}</div></div></div><div style="max-height:240px;overflow-y:auto;display:flex;flex-direction:column;gap:6px;">${sessoes.map((s, i) => { const d = state.data.disciplinas.find(x => x.id === s.disciplinaId); const cor = this.corDisc(s.disciplinaId); return `<div style="display:flex;align-items:center;gap:8px;padding:6px 10px;background:var(--bg-body);border-radius:6px;border-left:3px solid ${cor};font-size:.82rem;"><span style="font-weight:700;color:var(--text-muted);min-width:20px;">${i+1}</span><span style="flex:1;font-weight:600;">${d ? escapeHtml(d.nome) : '?'}</span><span style="color:${cor};font-weight:800;">${s.duracaoMin}min</span></div>`; }).join('')}</div>`;
    },
    _salvarCicloAuto(){
        const nome = (document.getElementById('wzNome').value || 'Ciclo automático').trim();
        const ciclo = { id: gerarId(), nome, tipo: 'auto', criadoEm: new Date().toISOString(), config: { disciplinas: this.wizard.disciplinas.map(id => ({ id, ...this.wizard.config[id] })), ...this.wizard.config._disp }, sessoes: this.wizard.sessoes.map(s => ({ ...s, id: gerarId() })), cargaHorariaTotalMin: this.wizard.cargaTotalMin, horasAcumuladasMin: 0, voltasCompletas: 0 };
        this.plan.ciclos.push(ciclo);
        if(!this.plan.cicloAtivoId) this.plan.cicloAtivoId = ciclo.id;
        this.plan.ultimaConfig = ciclo.config;
        this.wizard = { step:0, disciplinas:[], config:{}, sessoes:[] };
        salvarDados(); toast('Ciclo criado!','success'); this.render();
    },
    iniciarManual(){ this.ensure(); this.manual = { cicloId:null, nome:'Meu ciclo manual', sessoes:[], editingId:null }; this.renderManual(); },
    editarCiclo(id){
        const ciclo = this.plan.ciclos.find(c => c.id === id); if(!ciclo) return;
        this.manual = { cicloId: id, nome: ciclo.nome, sessoes: ciclo.sessoes.map(s => ({...s})), editingId: id };
        this.renderManual();
    },
    renderManual(){
        const view = document.getElementById('cronCiclosView'); if(!view) return;
        const discs = (state.data.disciplinas||[]).filter(d => d.ativo !== false);
        if(discs.length === 0){ view.innerHTML = `<div class="section-block" style="text-align:center;padding:40px 20px;"><i class="fas fa-book-open" style="font-size:2.5rem;color:var(--accent);margin-bottom:12px;display:block;"></i><h3>Cadastre disciplinas primeiro</h3><button class="btn btn-primary" onclick="App.navigateTo('disciplinas')">Ir para Disciplinas</button></div>`; return; }
        const sessoes = this.manual.sessoes;
        view.innerHTML = `<div class="section-block"><div class="section-header"><h2><i class="fas fa-edit"></i> ${this.manual.editingId ? 'Editar ciclo' : 'Novo ciclo manual'}</h2><button class="btn btn-sm btn-outline" onclick="App.Ciclo.cancelarManual()"><i class="fas fa-times"></i> Cancelar</button></div><div class="form-group"><label>Nome</label><input type="text" id="manualNome" value="${escapeHtml(this.manual.nome)}"></div><div class="form-row"><div class="form-group"><label>Disciplina</label><select id="manualDisc">${discs.map(d => `<option value="${d.id}">${escapeHtml(d.nome)}</option>`).join('')}</select></div><div class="form-group"><label>Duração (min)</label><input type="number" id="manualDur" min="10" max="300" value="60"></div></div><button class="btn btn-primary" onclick="App.Ciclo.adicionarSessaoManual()" style="width:100%;"><i class="fas fa-plus"></i> Adicionar</button></div><div class="ciclo-panel" style="margin-bottom:16px;"><h3><i class="fas fa-list-ol"></i> Sessões (${sessoes.length})</h3><div class="ciclo-sessoes-list">${sessoes.length === 0 ? '<p style="color:var(--text-muted);font-size:.85rem;text-align:center;padding:20px;">Nenhuma sessão.</p>' : sessoes.map((s, i) => { const d = state.data.disciplinas.find(x => x.id === s.disciplinaId); const cor = this.corDisc(s.disciplinaId); return `<div class="ciclo-sessao-item" style="border-left-color:${cor}"><div class="ciclo-sessao-num">${i+1}</div><div class="ciclo-sessao-info"><strong style="color:${cor}">${d ? escapeHtml(d.nome) : '?'}</strong><span>${s.duracaoMin}min</span></div><div style="display:flex;gap:4px;"><button class="btn btn-sm btn-danger" onclick="App.Ciclo.removerSessaoManual(${i})"><i class="fas fa-trash"></i></button></div></div>`; }).join('')}</div></div><div style="display:flex;gap:8px;justify-content:flex-end;flex-wrap:wrap;"><button class="btn btn-outline" onclick="App.Ciclo.cancelarManual()">Cancelar</button><button class="btn btn-primary" onclick="App.Ciclo.salvarManual()" ${sessoes.length===0?'disabled':''}><i class="fas fa-save"></i> Salvar</button></div>`;
    },
    adicionarSessaoManual(){
        const discId = document.getElementById('manualDisc').value;
        const dur = parseInt(document.getElementById('manualDur').value) || 60;
        if(!discId || dur < 10){ toast('Dados inválidos.','error'); return; }
        this.manual.nome = document.getElementById('manualNome').value.trim() || this.manual.nome;
        this.manual.sessoes.push({ id:gerarId(), disciplinaId:discId, duracaoMin:dur, ordem:this.manual.sessoes.length });
        this.renderManual();
    },
    removerSessaoManual(idx){
        this.manual.sessoes.splice(idx, 1);
        this.manual.sessoes.forEach((s, i) => s.ordem = i);
        this.manual.nome = document.getElementById('manualNome')?.value.trim() || this.manual.nome;
        this.renderManual();
    },
    salvarManual(){
        const nome = (document.getElementById('manualNome').value || this.manual.nome || 'Ciclo manual').trim();
        const sessoes = this.manual.sessoes.map((s, i) => ({ ...s, ordem: i }));
        if(sessoes.length === 0){ toast('Adicione pelo menos uma sessão.','error'); return; }
        const carga = sessoes.reduce((a,s) => a+s.duracaoMin, 0);
        if(this.manual.editingId){ const ciclo = this.plan.ciclos.find(c => c.id === this.manual.editingId); if(ciclo){ ciclo.nome = nome; ciclo.sessoes = sessoes; ciclo.cargaHorariaTotalMin = carga; } toast('Ciclo atualizado!','success'); }
        else { const ciclo = { id: gerarId(), nome, tipo: 'manual', criadoEm: new Date().toISOString(), sessoes, cargaHorariaTotalMin: carga, horasAcumuladasMin: 0, voltasCompletas: 0 }; this.plan.ciclos.push(ciclo); if(!this.plan.cicloAtivoId) this.plan.cicloAtivoId = ciclo.id; toast('Ciclo criado!','success'); }
        salvarDados(); this.manual = null; this.render();
    },
    cancelarManual(){ this.manual = null; this.render(); },
    setAtivo(id){ this.plan.cicloAtivoId = id; salvarDados(); this.render(); toast('Ciclo ativado!','success'); },
    excluirCiclo(id){
        if(!confirm('Excluir este ciclo?')) return;
        this.plan.ciclos = this.plan.ciclos.filter(c => c.id !== id);
        if(this.plan.cicloAtivoId === id){ this.plan.cicloAtivoId = this.plan.ciclos[0]?.id || null; }
        salvarDados(); this.render(); toast('Ciclo excluído.','info');
    }
};

const Revisoes = {
    ensure(){ if(!Array.isArray(state.data.revisoes)) state.data.revisoes = []; },
    _tabAtiva: 'pendentes',
    programar({ disciplinaId, assuntoId, tipo, dataBase, sessaoOrigemId, diasCustom }){
        this.ensure();
        if(!disciplinaId) return null;
        const base = dataBase ? new Date(dataBase) : new Date();
        let dias = 0;
        if(tipo === '24h') dias = 1; else if(tipo === '7d') dias = 7; else if(tipo === '30d') dias = 30; else if(tipo === 'custom') dias = Math.max(1, parseInt(diasCustom) || 1); else return null;
        const data = new Date(base); data.setDate(data.getDate() + dias);
        const dataISO = data.toISOString().slice(0,10);
        const jaExiste = state.data.revisoes.some(r => r.disciplinaId === disciplinaId && r.assuntoId === (assuntoId||null) && r.tipo === tipo && r.dataAgendada === dataISO && r.status === 'pendente');
        if(jaExiste) return null;
        const rev = { id: gerarId(), disciplinaId, assuntoId: assuntoId || null, tipo, dataAgendada: dataISO, dataBase: base.toISOString(), status: 'pendente', dataConclusao: null, sessaoOrigemId: sessaoOrigemId || null, criadaEm: new Date().toISOString() };
        state.data.revisoes.push(rev);
        return rev;
    },
    statusDe(rev){
        if(rev.status === 'realizada') return 'realizada';
        const hoje = hojeISO();
        if(rev.dataAgendada < hoje) return 'atrasada';
        return 'pendente';
    },
    concluir(id){
        this.ensure();
        const rev = state.data.revisoes.find(r => r.id === id); if(!rev) return;
        rev.status = 'realizada'; rev.dataConclusao = new Date().toISOString();
        salvarDados(); this.render(); if(Grade) Grade.render(); toast('Revisão concluída!','success');
    },
    reagendar(id, novaData){
        this.ensure();
        const rev = state.data.revisoes.find(r => r.id === id); if(!rev) return;
        rev.dataAgendada = novaData; salvarDados(); this.render(); if(Grade) Grade.render(); toast('Revisão reagendada.','info');
    },
    excluir(id){
        if(!confirm('Excluir esta revisão?')) return;
        state.data.revisoes = state.data.revisoes.filter(r => r.id !== id);
        salvarDados(); this.render(); if(Grade) Grade.render();
    },
    paraDia(dataISO){ return (state.data.revisoes||[]).filter(r => r.dataAgendada === dataISO && r.status === 'pendente'); },
    abrirCentral(){
        this._tabAtiva = 'pendentes';
        document.querySelectorAll('[data-rev-tab]').forEach(t => t.classList.toggle('active', t.dataset.revTab === 'pendentes'));
        this.render();
        document.getElementById('revisoesModal').classList.add('open');
    },
    render(){
        const el = document.getElementById('revisoesList'); if(!el) return;
        this.ensure();
        const hoje = hojeISO();
        let lista = [];
        if(this._tabAtiva === 'pendentes') lista = state.data.revisoes.filter(r => r.status === 'pendente' && r.dataAgendada >= hoje);
        else if(this._tabAtiva === 'atrasadas') lista = state.data.revisoes.filter(r => r.status === 'pendente' && r.dataAgendada < hoje);
        else lista = state.data.revisoes.filter(r => r.status === 'realizada');
        lista.sort((a,b) => a.dataAgendada.localeCompare(b.dataAgendada));
        if(lista.length === 0){ el.innerHTML = `<div class="empty-state" style="padding:30px 10px;"><i class="fas fa-rotate"></i><p>Nenhuma revisão ${this._tabAtiva}.</p></div>`; return; }
        el.innerHTML = lista.map(rev => {
            const d = state.data.disciplinas.find(x => x.id === rev.disciplinaId);
            const a = d?.assuntos.find(x => x.id === rev.assuntoId);
            const status = this.statusDe(rev);
            const tipoLabel = { '24h':'24 horas', '7d':'7 dias', '30d':'30 dias', 'custom':'Personalizada' }[rev.tipo] || rev.tipo;
            return `<div class="revisao-item status-${status}"><div class="rev-info"><strong>${d ? escapeHtml(d.nome) : 'Disciplina removida'}${a ? ' › ' + escapeHtml(a.nome) : ''}</strong><span>Revisão ${tipoLabel} · Agendada para ${formatarData(rev.dataAgendada)}${status === 'atrasada' ? ' · ⚠️ ATRASADA' : ''}</span></div><div class="rev-acoes">${status !== 'realizada' ? `<button class="btn btn-sm btn-primary" onclick="App.Revisoes.concluir('${rev.id}')"><i class="fas fa-check"></i> Concluir</button>` : ''}${status !== 'realizada' ? `<button class="btn btn-sm btn-outline" onclick="App.Revisoes.pedirReagendamento('${rev.id}')"><i class="fas fa-calendar"></i> Reagendar</button>` : ''}<button class="btn btn-sm btn-danger" onclick="App.Revisoes.excluir('${rev.id}')"><i class="fas fa-trash"></i></button></div></div>`;
        }).join('');
    },
    pedirReagendamento(id){
        const rev = state.data.revisoes.find(r => r.id === id); if(!rev) return;
        abrirModal('Reagendar Revisão', `<div class="form-group"><label>Nova data</label><input type="date" id="revNovaData" value="${rev.dataAgendada}"></div>`, () => {
            const nova = document.getElementById('revNovaData').value;
            if(!nova) return;
            this.reagendar(id, nova);
            fecharModal();
        });
    }
};

const Grade = {
    view: 'semana',
    dataAtual: new Date(),
    filtros: { planejamento: true, revisoes: true, historico: true },
    wizard: null,
    ensure(){ Revisoes.ensure(); if(!state.data.planejamento) Ciclo.ensure(); if(!state.data.planejamento.gradeConfig) state.data.planejamento.gradeConfig = null; },
    _primeiroDiaSemana(d){ const r = new Date(d); r.setHours(0,0,0,0); r.setDate(r.getDate() - r.getDay()); return r; },
    irSemanaAnterior(){ this.dataAtual.setDate(this.dataAtual.getDate() - 7); this.render(); },
    irSemanaProxima(){ this.dataAtual.setDate(this.dataAtual.getDate() + 7); this.render(); },
    irHoje(){ this.dataAtual = new Date(); this.render(); },
    setView(v){ this.view = v; document.querySelectorAll('[data-grade-view]').forEach(b => b.classList.toggle('active', b.dataset.gradeView === v)); this.render(); },
    _sessoesDoDia(dataISO){ const cron = (state.data.cronograma || []).filter(a => a.data === dataISO); const revs = this.filtros.revisoes ? Revisoes.paraDia(dataISO) : []; return { planejadas: this.filtros.planejamento ? cron : [], revisoes: revs }; },
    render(){
        this.ensure();
        if(this.wizard) return this.renderWizard();
        const sem = document.getElementById('gradeSemanaView'), mes = document.getElementById('gradeMesView');
        if(sem) sem.style.display = this.view === 'semana' ? 'block' : 'none';
        if(mes) mes.style.display = this.view === 'mes' ? 'block' : 'none';
        if(this.view === 'semana') this.renderSemana(); else this.renderMes();
        document.querySelectorAll('[data-grade-view]').forEach(b => b.classList.toggle('active', b.dataset.gradeView === this.view));
    },
    renderSemana(){
        const c = document.getElementById('gradeWeek'); if(!c) return;
        const ini = this._primeiroDiaSemana(this.dataAtual);
        const hoje = hojeISO();
        const diasNomes = ['Dom','Seg','Ter','Qua','Qui','Sex','Sáb'];
        let html = '';
        for(let i = 0; i < 7; i++){
            const dia = new Date(ini); dia.setDate(dia.getDate() + i);
            const key = dia.toISOString().slice(0,10);
            const isHoje = key === hoje;
            const { planejadas, revisoes } = this._sessoesDoDia(key);
            html += `<div class="cg-day ${isHoje?'today':''}" data-date="${key}"><div class="cg-day-header">${diasNomes[dia.getDay()]} ${dia.getDate()}/${dia.getMonth()+1}</div>`;
            revisoes.forEach(r => { const d = state.data.disciplinas.find(x => x.id === r.disciplinaId); html += `<div class="grade-bloco tipo-revisao s-pendente tem-revisao" onclick="App.Grade.abrirRevisaoDetalhe('${r.id}')"><div class="g-disc">🔁 ${d ? escapeHtml(d.nome) : '?'}</div><div class="g-meta"><span>Revisão</span></div></div>`; });
            planejadas.sort((a,b) => (a.horarioInicio||'').localeCompare(b.horarioInicio||'')).forEach(a => {
                const d = state.data.disciplinas.find(x => x.id === a.disciplinaId);
                const tipoLbl = { teoria:'Teoria', questoes:'Questões', revisao:'Revisão', legislacao:'Legislação', simulado:'Simulado', leitura:'Leitura' }[a.tipo] || a.tipo;
                html += `<div class="grade-bloco s-${a.status||'pendente'}" data-id="${a.id}" draggable="true" onclick="App.Grade.abrirDetalhes('${a.id}')"><div class="g-disc">${d ? escapeHtml(d.nome) : '?'}</div><div class="g-meta"><span>${a.horarioInicio} — ${a.horarioFim}</span></div><span class="g-tipo" style="background:rgba(140,82,255,.12);color:#8c52ff;">${tipoLbl}</span></div>`;
            });
            if(planejadas.length === 0 && revisoes.length === 0){ html += `<div style="font-size:.72rem;color:var(--text-muted);text-align:center;padding:12px 0;">—</div>`; }
            html += `</div>`;
        }
        c.innerHTML = html;
        const fim = new Date(ini); fim.setDate(fim.getDate() + 6);
        document.getElementById('gradeNavLabel').textContent = `${ini.toLocaleDateString('pt-BR',{day:'2-digit',month:'short'})} — ${fim.toLocaleDateString('pt-BR',{day:'2-digit',month:'short',year:'numeric'})}`;
        c.querySelectorAll('.grade-bloco[data-id]').forEach(card => { card.addEventListener('dragstart', e => { e.dataTransfer.setData('text/plain', card.dataset.id); }); });
        c.querySelectorAll('.cg-day').forEach(day => {
            day.addEventListener('dragover', e => e.preventDefault());
            day.addEventListener('drop', e => { e.preventDefault(); const id = e.dataTransfer.getData('text/plain'); const atv = state.data.cronograma.find(x => x.id === id); if(!atv) return; atv.data = day.dataset.date; salvarDados(); this.render(); toast('Sessão movida!','success'); });
        });
    },
    renderMes(){
        const c = document.getElementById('gradeMes'); if(!c) return;
        const base = new Date(this.dataAtual.getFullYear(), this.dataAtual.getMonth(), 1);
        const primeiroDia = this._primeiroDiaSemana(base);
        const hoje = hojeISO();
        let html = '';
        for(let i = 0; i < 42; i++){
            const dia = new Date(primeiroDia); dia.setDate(dia.getDate() + i);
            const key = dia.toISOString().slice(0,10);
            const isHoje = key === hoje;
            const outroMes = dia.getMonth() !== base.getMonth();
            const { planejadas, revisoes } = this._sessoesDoDia(key);
            const total = planejadas.length + revisoes.length;
            html += `<div class="grade-mes-cell ${isHoje?'hoje':''} ${outroMes?'outro-mes':''}"><div class="cell-num"><span>${dia.getDate()}</span>${total>0?`<span class="cell-badge">${total}</span>`:''}</div>`;
            planejadas.sort((a,b)=>(a.horarioInicio||'').localeCompare(b.horarioInicio||'')).slice(0,3).forEach(item => { const d = state.data.disciplinas.find(x => x.id === item.disciplinaId); html += `<div class="grade-mini-bloco s-${item.status||'pendente'}" onclick="App.Grade.abrirDetalhes('${item.id}')">${item.horarioInicio||''} ${d ? escapeHtml(d.nome) : '?'}</div>`; });
            html += `</div>`;
        }
        c.innerHTML = html;
        document.getElementById('gradeNavLabel').textContent = base.toLocaleDateString('pt-BR',{month:'long',year:'numeric'});
    },
    abrirDetalhes(id){
        const a = state.data.cronograma.find(x => x.id === id); if(!a) return;
        const disc = state.data.disciplinas.find(x => x.id === a.disciplinaId);
        const statusLbl = { pendente:'Pendente', em_andamento:'Em andamento', parcial:'Parcial', concluida:'Concluída', cancelada:'Cancelada' }[a.status||'pendente'];
        const html = `<div style="padding:14px;background:var(--bg-body);border-radius:10px;margin-bottom:14px;"><div style="font-size:1.05rem;font-weight:800;">${disc ? escapeHtml(disc.nome) : '?'}</div><div style="display:grid;grid-template-columns:repeat(auto-fit,minmax(100px,1fr));gap:10px;margin-top:10px;font-size:.8rem;"><div><div style="font-size:.65rem;color:var(--text-muted);font-weight:700;">Data</div><div>${formatarData(a.data)}</div></div><div><div style="font-size:.65rem;color:var(--text-muted);font-weight:700;">Horário</div><div>${a.horarioInicio} — ${a.horarioFim}</div></div><div><div style="font-size:.65rem;color:var(--text-muted);font-weight:700;">Duração</div><div>${a.duracaoMin}min</div></div><div><div style="font-size:.65rem;color:var(--text-muted);font-weight:700;">Status</div><div>${statusLbl}</div></div></div></div><div style="display:flex;gap:8px;flex-wrap:wrap;"><button class="btn btn-primary" onclick="App.Grade.entrarFoco('${id}')"><i class="fas fa-bullseye"></i> Modo Foco</button><button class="btn btn-outline" onclick="App.Grade.registrarManual('${id}')"><i class="fas fa-pen"></i> Registrar</button><button class="btn btn-outline" onclick="App.Grade.programarRev('${id}', '24h')"><i class="fas fa-rotate"></i> Rev. 24h</button><button class="btn btn-outline" onclick="App.Grade.programarRev('${id}', '7d')">7d</button><button class="btn btn-outline" onclick="App.Grade.programarRev('${id}', '30d')">30d</button><button class="btn btn-danger" onclick="App.Grade.excluirBloco('${id}')"><i class="fas fa-trash"></i></button></div>`;
        abrirModal('Detalhes', html, null, { botoes: [{ texto:'Fechar', classe:'btn-outline', action: fecharModal }] });
    },
    abrirRevisaoDetalhe(revId){
        const rev = state.data.revisoes.find(r => r.id === revId); if(!rev) return;
        const d = state.data.disciplinas.find(x => x.id === rev.disciplinaId);
        const a = d?.assuntos.find(x => x.id === rev.assuntoId);
        const html = `<div style="padding:14px;background:var(--bg-body);border-radius:10px;margin-bottom:14px;"><div style="font-size:1.05rem;font-weight:800;">🔁 ${d ? escapeHtml(d.nome) : '?'}</div>${a ? `<div style="font-size:.82rem;color:var(--text-muted);margin-top:2px;">${escapeHtml(a.nome)}</div>` : ''}<div style="margin-top:10px;font-size:.85rem;"><strong>Agendada:</strong> ${formatarData(rev.dataAgendada)}</div></div><div style="display:flex;gap:8px;flex-wrap:wrap;"><button class="btn btn-primary" onclick="App.Revisoes.concluir('${rev.id}')"><i class="fas fa-check"></i> Concluir</button><button class="btn btn-outline" onclick="App.Revisoes.pedirReagendamento('${rev.id}')"><i class="fas fa-calendar"></i> Reagendar</button></div>`;
        abrirModal('Revisão', html, null, { botoes: [{ texto:'Fechar', classe:'btn-outline', action: fecharModal }] });
    },
    excluirBloco(id){
        if(!confirm('Excluir este bloco?')) return;
        state.data.cronograma = state.data.cronograma.filter(x => x.id !== id);
        salvarDados(); this.render(); fecharModal(); toast('Bloco excluído.','info');
    },
    registrarManual(id){
        const a = state.data.cronograma.find(x => x.id === id); if(!a) return;
        abrirModal('Registrar Execução', `<div class="form-group"><label>Duração realizada (min)</label><input type="number" id="regDur" min="0" value="${a.duracaoMin}"></div><div class="form-group"><label>Observações</label><input type="text" id="regObs"></div><div class="form-group"><label>Programar revisão?</label><select id="regRev"><option value="">Não</option><option value="24h">24h</option><option value="7d">7 dias</option><option value="30d">30 dias</option></select></div>`, () => {
            const dur = parseInt(document.getElementById('regDur').value) || 0;
            const obs = document.getElementById('regObs').value.trim();
            const rev = document.getElementById('regRev').value;
            if(dur <= 0) return toast('Informe a duração.','error');
            const sessao = { id: gerarId(), disciplinaId: a.disciplinaId, assuntoId: a.assuntoId || null, data: new Date().toISOString(), duracaoSegundos: dur * 60, tipo: a.tipo || 'teoria', observacoes: obs, blocoId: a.id };
            state.data.sessoes.push(sessao);
            a.duracaoRealizadaMin = (a.duracaoRealizadaMin||0) + dur;
            if(a.duracaoRealizadaMin >= a.duracaoMin) a.status = 'concluida'; else a.status = 'parcial';
            Ciclo.registrarEstudo(dur);
            if(rev){ Revisoes.programar({ disciplinaId: a.disciplinaId, assuntoId: a.assuntoId, tipo: rev, dataBase: new Date(), sessaoOrigemId: sessao.id }); }
            salvarDados(); this.render(); fecharModal();
            toast(`Registrado: ${dur}min`, 'success');
        });
    },
    entrarFoco(id){
        const a = state.data.cronograma.find(x => x.id === id); if(!a) return;
        const d = state.data.disciplinas.find(x => x.id === a.disciplinaId); if(!d) return;
        state.cronometro.disciplinaId = a.disciplinaId;
        state.cronometro.assuntoId = a.assuntoId || '';
        state.cronometro.tipo = a.tipo || 'teoria';
        state.cronometro._blocoId = a.id;
        const sel = document.getElementById('cronometroDisciplinaSelect'); if(sel) sel.value = a.disciplinaId;
        atualizarAssuntosCron();
        const selA = document.getElementById('cronometroAssuntoSelect'); if(selA) selA.value = a.assuntoId || '';
        const selT = document.getElementById('cronometroTipoSelect'); if(selT) selT.value = a.tipo || 'teoria';
        document.getElementById('focoDisciplina').textContent = d.nome;
        const ass = d.assuntos.find(x => x.id === a.assuntoId);
        document.getElementById('focoAssunto').textContent = ass ? ass.nome : '';
        document.getElementById('focoOverlay').classList.add('open');
        fecharModal();
        iniciarCronometro();
        atualizarFocoBtns();
    },
    programarRev(id, tipo){
        const a = state.data.cronograma.find(x => x.id === id); if(!a) return;
        const rev = Revisoes.programar({ disciplinaId: a.disciplinaId, assuntoId: a.assuntoId, tipo, dataBase: new Date() });
        if(rev) toast('Revisão programada!','success'); else toast('Revisão já existe.','info');
    },
    abrirPlanejarVULP(){
        this.ensure();
        this.wizard = { step: 1, disciplinas: {}, disponibilidade: [0,2,2,2,2,2,0], dataInicio: hojeISO(), minSessao: 45, maxSessao: 90, horaInicio: '08:00', intervalo: 10 };
        this.render();
    },
    _wizardCancelar(){ this.wizard = null; this.render(); },
    renderWizard(){
        const container = document.getElementById('gradeSemanaView');
        const mes = document.getElementById('gradeMesView');
        if(!container) return;
        if(mes) mes.style.display = 'none';
        container.style.display = 'block';
        const v = this.wizard;
        container.innerHTML = `<div class="wizard-container" style="grid-column:1/-1;"><div class="wizard-steps">${[1,2,3,4].map(n => `<div class="wizard-step-dot ${v.step===n?'active':v.step>n?'done':''}"><span class="num">${v.step>n?'✓':n}</span> ${['Disciplinas','Importância','Disponibilidade','Sessões'][n-1]}</div>`).join('')}</div><div class="wizard-body">${this._wizardBody()}</div><div class="wizard-actions"><button class="btn btn-outline" onclick="App.Grade._wizardVoltar()"><i class="fas fa-arrow-left"></i> ${v.step===1?'Cancelar':'Voltar'}</button><button class="btn btn-primary" onclick="App.Grade._wizardAvancar()">${v.step===4?'Gerar Grade':'Próximo'} <i class="fas fa-arrow-right"></i></button></div></div>`;
        this._wizardBind();
    },
    _wizardBody(){
        const v = this.wizard;
        const discs = (state.data.disciplinas||[]).filter(d => d.ativo !== false);
        if(v.step === 1){
            return `<h3><i class="fas fa-book-open" style="color:var(--accent);margin-right:6px;"></i> Selecione as disciplinas</h3><p class="desc">Escolha as disciplinas do planejamento.</p>${discs.length === 0 ? '<p class="text-muted">Cadastre disciplinas primeiro.</p>' : `<div class="wizard-disc-list">${discs.map(d => `<label class="wizard-disc-check ${v.disciplinas[d.id]?'selected':''}" data-wd-id="${d.id}"><input type="checkbox" ${v.disciplinas[d.id]?'checked':''} onchange="App.Grade._toggleDiscWizard('${d.id}', this.checked)"><span>${escapeHtml(d.nome)}</span></label>`).join('')}</div>`}`;
        }
        if(v.step === 2){
            const sel = Object.keys(v.disciplinas).filter(id => v.disciplinas[id]).map(id => discs.find(d => d.id === id)).filter(Boolean);
            const prios = sel.map(d => { const cfg = v.disciplinas[d.id]; return { d, imp: cfg.imp || 3, con: cfg.con || 3, peso: (cfg.imp||3) * (6 - (cfg.con||3)) }; });
            const soma = prios.reduce((s,p) => s+p.peso, 0) || 1;
            prios.forEach(p => p.pct = p.peso/soma*100);
            return `<h3><i class="fas fa-star" style="color:var(--accent);margin-right:6px;"></i> Importância e conhecimento</h3><p class="desc">Prioridade = Importância × (6 − Conhecimento).</p>${prios.map(p => `<div class="pv-disc-row" data-pv-id="${p.d.id}"><div class="pv-nome">${escapeHtml(p.d.nome)}</div><div><label>Imp.</label><select data-pv-imp>${[1,2,3,4,5].map(n => `<option value="${n}" ${p.imp===n?'selected':''}>${n}</option>`).join('')}</select></div><div><label>Conh.</label><select data-pv-con>${[1,2,3,4,5].map(n => `<option value="${n}" ${p.con===n?'selected':''}>${n}</option>`).join('')}</select></div><div class="pv-peso" data-pv-peso>${p.pct.toFixed(0)}%</div></div>`).join('')}`;
        }
        if(v.step === 3){
            const dias = ['Dom','Seg','Ter','Qua','Qui','Sex','Sáb'];
            return `<h3><i class="fas fa-calendar-day" style="color:var(--accent);margin-right:6px;"></i> Disponibilidade semanal</h3><p class="desc">Defina as horas disponíveis por dia.</p><div class="form-group"><label>Data de início</label><input type="date" id="pvDataInicio" value="${v.dataInicio}"></div><div class="pv-dias-grid">${dias.map((d,i) => `<div class="pv-dia"><label>${d}</label><input type="number" min="0" max="16" step="0.5" value="${v.disponibilidade[i]||0}" data-pv-dia="${i}"></div>`).join('')}</div><div style="margin-top:14px;padding:12px;background:var(--bg-body);border-radius:8px;font-size:.85rem;"><strong>Total semanal:</strong> <span id="pvTotalSemana">${v.disponibilidade.reduce((a,b)=>a+b,0)}h</span></div>`;
        }
        if(v.step === 4){ return `<h3><i class="fas fa-clock" style="color:var(--accent);margin-right:6px;"></i> Duração das sessões</h3><div class="form-row"><div class="form-group"><label>Mínima (min)</label><input type="number" id="pvMin" min="15" max="180" value="${v.minSessao}"></div><div class="form-group"><label>Máxima (min)</label><input type="number" id="pvMax" min="15" max="240" value="${v.maxSessao}"></div></div><div class="form-group"><label>Horário de início</label><input type="time" id="pvHoraInicio" value="${v.horaInicio}"></div><div class="form-group"><label>Intervalo (min)</label><input type="number" id="pvIntervalo" min="0" max="60" value="${v.intervalo}"></div>`; }
    },
    _wizardBind(){
        const v = this.wizard;
        if(v.step === 2){
            document.querySelectorAll('[data-pv-id]').forEach(row => {
                const id = row.dataset.pvId;
                row.querySelector('[data-pv-imp]').onchange = e => { v.disciplinas[id].imp = parseInt(e.target.value); this._recalcPesosWizard(); };
                row.querySelector('[data-pv-con]').onchange = e => { v.disciplinas[id].con = parseInt(e.target.value); this._recalcPesosWizard(); };
            });
        }
        if(v.step === 3){
            document.querySelectorAll('[data-pv-dia]').forEach(inp => {
                inp.oninput = () => { const i = parseInt(inp.dataset.pvDia); v.disponibilidade[i] = parseFloat(inp.value) || 0; const total = document.getElementById('pvTotalSemana'); if(total) total.textContent = v.disponibilidade.reduce((a,b)=>a+b,0) + 'h'; };
            });
            const di = document.getElementById('pvDataInicio'); if(di) di.onchange = e => { v.dataInicio = e.target.value; };
        }
        if(v.step === 4){
            const mn = document.getElementById('pvMin'), mx = document.getElementById('pvMax'), hi = document.getElementById('pvHoraInicio'), it = document.getElementById('pvIntervalo');
            if(mn) mn.onchange = e => v.minSessao = parseInt(e.target.value) || 45;
            if(mx) mx.onchange = e => v.maxSessao = parseInt(e.target.value) || 90;
            if(hi) hi.onchange = e => v.horaInicio = e.target.value;
            if(it) it.onchange = e => v.intervalo = parseInt(e.target.value) || 10;
        }
    },
    _recalcPesosWizard(){
        const v = this.wizard;
        const discs = (state.data.disciplinas||[]).filter(d => d.ativo !== false);
        const sel = Object.keys(v.disciplinas).filter(id => v.disciplinas[id]).map(id => discs.find(d => d.id === id)).filter(Boolean);
        const pesos = sel.map(d => ({ id: d.id, peso: (v.disciplinas[d.id].imp||3) * (6 - (v.disciplinas[d.id].con||3)) }));
        const soma = pesos.reduce((s,p) => s+p.peso, 0) || 1;
        pesos.forEach(p => { const el = document.querySelector(`[data-pv-id="${p.id}"] [data-pv-peso]`); if(el) el.textContent = ((p.peso/soma)*100).toFixed(0) + '%'; });
    },
    _toggleDiscWizard(id, checked){ if(checked){ this.wizard.disciplinas[id] = { imp: 3, con: 3 }; } else { delete this.wizard.disciplinas[id]; } const el = document.querySelector(`[data-wd-id="${id}"]`); if(el) el.classList.toggle('selected', checked); },
    _wizardVoltar(){ if(this.wizard.step === 1){ this._wizardCancelar(); return; } this.wizard.step--; this.render(); },
    _wizardAvancar(){
        const v = this.wizard;
        if(v.step === 1){ const sel = Object.keys(v.disciplinas).filter(id => v.disciplinas[id]); if(sel.length === 0) return toast('Selecione ao menos uma disciplina.','error'); v.step = 2; }
        else if(v.step === 2){ v.step = 3; }
        else if(v.step === 3){ const total = v.disponibilidade.reduce((a,b)=>a+b,0); if(total <= 0) return toast('Defina ao menos uma hora.','error'); v.step = 4; }
        else if(v.step === 4){ this._gerarGradeFinal(); return; }
        this.render();
    },
    _gerarGradeFinal(){
        const v = this.wizard;
        const selIds = Object.keys(v.disciplinas).filter(id => v.disciplinas[id]);
        const pesos = selIds.map(id => ({ id, peso: (v.disciplinas[id].imp||3) * (6 - (v.disciplinas[id].con||3)) }));
        const somaPesos = pesos.reduce((s,p) => s+p.peso, 0) || 1;
        const totalSemanaMin = v.disponibilidade.reduce((a,b)=>a+b,0) * 60;
        const alocacao = pesos.map(p => ({ id: p.id, minutos: Math.round((p.peso/somaPesos) * totalSemanaMin) }));
        const restante = {};
        alocacao.forEach(a => restante[a.id] = a.minutos);
        const sessoes = [];
        const dataBase = new Date(v.dataInicio + 'T00:00:00');
        const domingoBase = new Date(dataBase); domingoBase.setDate(dataBase.getDate() - dataBase.getDay());
        const SEMANAS = 4;
        const intervalo = v.intervalo || 10;
        for(let s = 0; s < SEMANAS; s++){
            for(let d = 0; d < 7; d++){
                const dia = new Date(domingoBase); dia.setDate(domingoBase.getDate() + s*7 + d);
                if(dia < dataBase) continue;
                const diaSemana = dia.getDay();
                const horasDia = v.disponibilidade[diaSemana] || 0;
                if(horasDia <= 0) continue;
                let minRestantes = Math.round(horasDia * 60);
                let [h, m] = v.horaInicio.split(':').map(Number);
                let minAtual = h*60 + m;
                let guard = 0;
                while(minRestantes >= v.minSessao && guard++ < 20){
                    let escolhido = null, maxRest = 0;
                    for(const al of alocacao){ if(restante[al.id] > maxRest && restante[al.id] >= v.minSessao){ maxRest = restante[al.id]; escolhido = al.id; } }
                    if(!escolhido){ alocacao.forEach(a => restante[a.id] += a.minutos); for(const al of alocacao){ if(restante[al.id] > maxRest) { maxRest = restante[al.id]; escolhido = al.id; } } if(!escolhido) break; }
                    let dur = Math.min(v.maxSessao, minRestantes, restante[escolhido]);
                    if(dur < v.minSessao) dur = Math.min(v.minSessao, minRestantes);
                    const hIni = Math.floor(minAtual/60), mIni = minAtual % 60;
                    const hFim = Math.floor((minAtual+dur)/60), mFim = (minAtual+dur) % 60;
                    sessoes.push({ id: gerarId(), data: dia.toISOString().slice(0,10), horarioInicio: String(hIni).padStart(2,'0') + ':' + String(mIni).padStart(2,'0'), horarioFim: String(hFim).padStart(2,'0') + ':' + String(mFim).padStart(2,'0'), duracaoMin: dur, duracaoRealizadaMin: 0, disciplinaId: escolhido, assuntoId: null, tipo: 'teoria', status: 'pendente', geradoPor: 'vulp-grade' });
                    restante[escolhido] -= dur;
                    minRestantes -= dur;
                    minAtual += dur + intervalo;
                }
            }
        }
        state.data.planejamento.gradeConfig = { disciplinas: selIds.map(id => ({ id, ...v.disciplinas[id] })), disponibilidade: [...v.disponibilidade], dataInicio: v.dataInicio, minSessao: v.minSessao, maxSessao: v.maxSessao, horaInicio: v.horaInicio, intervalo: v.intervalo, geradoEm: new Date().toISOString() };
        state.data.cronograma = (state.data.cronograma || []).filter(a => a.geradoPor !== 'vulp-grade');
        state.data.cronograma.push(...sessoes);
        salvarDados();
        this.wizard = null;
        this.render();
        toast(`Grade gerada! ${sessoes.length} sessões.`, 'success');
    }
};

/* ===== CHARTS ===== */
const Charts = {
    instances:{},
    _gf: { range: '7d', ini: null, fim: null },
    isDark(){ return document.body.classList.contains('dark'); },
    gridColor(){ return this.isDark() ? 'rgba(148,163,184,.1)' : 'rgba(148,163,184,.15)'; },
    textColor(){ return this.isDark() ? '#b0b8c4' : '#5a6270'; },
    cores: { violet:'#8c52ff', lime:'#e6fc62', success:'#16a34a', danger:'#dc2626', warning:'#d97706', info:'#6354c9', palette:['#8c52ff','#a17bff','#16a34a','#22c55e','#d97706','#f59e0b','#dc2626','#ef4444','#6354c9','#06b6d4'] },
    _destroy(k){ if(this.instances[k]){ this.instances[k].destroy(); delete this.instances[k]; } },
    _empty(id, msg){
        const canvas = document.getElementById(id); if(!canvas) return;
        const parent = canvas.parentElement; this._destroy(id);
        canvas.style.display = 'none';
        let e = parent.querySelector('.chart-empty');
        if(!e){ e = document.createElement('div'); e.className = 'chart-empty'; parent.appendChild(e); }
        e.innerHTML = `<i class="fas fa-chart-simple"></i><span>${msg}</span>`;
        e.style.display = 'flex';
    },
    _show(id){
        const canvas = document.getElementById(id); if(!canvas) return;
        canvas.style.display = 'block';
        const e = canvas.parentElement.querySelector('.chart-empty');
        if(e) e.style.display = 'none';
    },
    init(){
        if(typeof Chart === 'undefined') return;
        Chart.defaults.font.family = "'Inter', sans-serif";
        Chart.defaults.font.size = 11;
        Chart.defaults.color = this.textColor();
        this.renderFiltros();
        this.bindToggles();
        this.renderAll();
    },
    _sessoesFiltroGlobal(){
        let sessoes = [...(state.data.sessoes||[])];
        if(this._gf.ini && this._gf.fim){
            sessoes = sessoes.filter(s => { const d = (s.data||'').slice(0,10); return d >= this._gf.ini && d <= this._gf.fim; });
        } else if(this._gf.range === 'hoje'){
            const h = hojeISO();
            sessoes = sessoes.filter(s => (s.data||'').slice(0,10) === h);
        } else if(state.chartsFiltros.dias > 0){
            const lim = Date.now() - state.chartsFiltros.dias * 86400000;
            sessoes = sessoes.filter(s => new Date(s.data).getTime() >= lim);
        }
        return sessoes;
    },
    _calcTempoPorDisciplina(){ const map = {}; this._sessoesFiltroGlobal().forEach(s => { map[s.disciplinaId] = (map[s.disciplinaId]||0) + (s.duracaoSegundos||0); }); return map; },
    _calcTempoPorTipo(){ const map = {}; this._sessoesFiltroGlobal().forEach(s => { const t = s.tipo||'estudo'; map[t] = (map[t]||0) + (s.duracaoSegundos||0); }); return map; },
    applyGlobalFilter(r){
        this._gf.range = r;
        this._gf.ini = null; this._gf.fim = null;
        if(r === 'hoje') state.chartsFiltros.dias = 1;
        else if(r === '7d') state.chartsFiltros.dias = 7;
        else if(r === '30d') state.chartsFiltros.dias = 30;
        else if(r === '90d') state.chartsFiltros.dias = 90;
        else if(r === 'mes_atual'){ const now = new Date(); this._gf.ini = new Date(now.getFullYear(), now.getMonth(), 1).toISOString().slice(0,10); this._gf.fim = hojeISO(); state.chartsFiltros.dias = 0; }
        else if(r === 'mes_anterior'){ const now = new Date(); const ini = new Date(now.getFullYear(), now.getMonth()-1, 1); const fim = new Date(now.getFullYear(), now.getMonth(), 0); this._gf.ini = ini.toISOString().slice(0,10); this._gf.fim = fim.toISOString().slice(0,10); state.chartsFiltros.dias = 0; }
        this.renderAll();
    },
    applyCustomRange(ini, fim){ this._gf = { range:'custom', ini, fim }; state.chartsFiltros.dias = 0; this.renderAll(); },
    renderFiltros(){
        const c = document.getElementById('chartsFiltersGrid'); if(!c) return;
        const disciplinas = (state.data.disciplinas||[]).filter(d=>d.ativo!==false);
        let html = `<div class="charts-filter-group"><label>Período</label><select data-cf="dias"><option value="7" ${state.chartsFiltros.dias===7?'selected':''}>Últimos 7 dias</option><option value="30" ${state.chartsFiltros.dias===30?'selected':''}>Últimos 30 dias</option><option value="90" ${state.chartsFiltros.dias===90?'selected':''}>Últimos 90 dias</option><option value="365" ${state.chartsFiltros.dias===365?'selected':''}>Último ano</option><option value="0" ${state.chartsFiltros.dias===0?'selected':''}>Todo o período</option></select></div>`;
        html += `<div class="charts-filter-group"><label>Disciplina</label><select data-cf="disciplina"><option value="">Todas</option>${disciplinas.map(d => `<option value="${d.id}" ${state.chartsFiltros.disciplina===d.id?'selected':''}>${escapeHtml(d.nome)}</option>`).join('')}</select></div>`;
        html += `<div class="charts-filter-group"><label>Tipo</label><select data-cf="tipo"><option value="">Todos</option><option value="teoria" ${state.chartsFiltros.tipo==='teoria'?'selected':''}>Teoria</option><option value="questoes" ${state.chartsFiltros.tipo==='questoes'?'selected':''}>Questões</option><option value="revisao" ${state.chartsFiltros.tipo==='revisao'?'selected':''}>Revisão</option><option value="legislacao" ${state.chartsFiltros.tipo==='legislacao'?'selected':''}>Legislação</option><option value="simulado" ${state.chartsFiltros.tipo==='simulado'?'selected':''}>Simulado</option><option value="leitura" ${state.chartsFiltros.tipo==='leitura'?'selected':''}>Leitura</option></select></div>`;
        c.innerHTML = html;
        c.querySelectorAll('[data-cf]').forEach(sel => {
            sel.onchange = () => { const k = sel.dataset.cf; if(k === 'dias'){ state.chartsFiltros.dias = parseInt(sel.value)||0; state.linePeriod = state.chartsFiltros.dias; } else state.chartsFiltros[k] = sel.value; Charts.renderAll(); };
        });
    },
    bindToggles(){
        document.querySelectorAll('#linePeriodToggle button').forEach(btn => {
            btn.onclick = () => {
                document.querySelectorAll('#linePeriodToggle button').forEach(b => b.classList.remove('active'));
                btn.classList.add('active');
                state.linePeriod = parseInt(btn.dataset.days)||0;
                state.chartsFiltros.dias = state.linePeriod;
                const sel = document.querySelector('[data-cf="dias"]'); if(sel) sel.value = String(state.linePeriod);
                Charts.renderLine();
            };
        });
    },
    renderAll(){ this.renderMetrics(); this.renderLine(); this.renderDisciplinasChart(); this.renderTiposChart(); this.renderHeatmap(); this.renderRadar(); this.updatePeriodoLabel(); },
    updatePeriodoLabel(){
        const el = document.getElementById('chartsPeriodoLabel'); if(!el) return;
        const labels = {7:'Últimos 7 dias', 30:'Últimos 30 dias', 90:'Últimos 90 dias', 365:'Último ano', 0:'Todo o período'};
        el.textContent = labels[state.chartsFiltros.dias] || 'Todo o período';
    },
    renderMetrics(){
        const c = document.getElementById('metricsGrid'); if(!c) return;
        const sessoes = this._sessoesFiltroGlobal();
        const totalSeg = sessoes.reduce((a,s) => a + (s.duracaoSegundos||0), 0);
        const diasComRegistro = new Set(sessoes.map(s => (s.data||'').slice(0,10)));
        const mediaDiaria = diasComRegistro.size > 0 ? totalSeg / diasComRegistro.size : 0;
        QG.ensure();
        const qs = state.qg.questoes || [];
        const respondidas = qs.filter(q => q.respostaUsuario != null);
        const acertos = respondidas.filter(q => acertouQuestao(q)).length;
        const erros = respondidas.length - acertos;
        const pctAproveitamento = respondidas.length > 0 ? (acertos/respondidas.length)*100 : 0;
        const prog = Calc.progressoAssuntos();
        const cards = [
            { label:'Questões', icon:'fa-question-circle', value: respondidas.length, sub: `${acertos} ✓ / ${erros} ✗`, classe:'info' },
            { label:'Aproveitamento', icon:'fa-percent', value: pctAproveitamento.toFixed(1)+'%', sub: 'sobre questões respondidas', classe: pctAproveitamento>=80?'success':pctAproveitamento>=60?'info':'warning' },
            { label:'Horas estudadas', icon:'fa-hourglass-half', value: formatarHorasMinLong(totalSeg), sub: `${diasComRegistro.size} dias ativos`, classe:'' },
            { label:'Média diária', icon:'fa-chart-line', value: formatarHorasMinLong(mediaDiaria), sub: 'por dia com estudo', classe:'info' },
            { label:'Avanço edital', icon:'fa-bookmark', value: `${prog.pct.toFixed(0)}%`, sub: `${prog.estudados}/${prog.total} assuntos`, classe:'gold' }
        ];
        c.innerHTML = cards.map(x => `<div class="metric-card ${x.classe}"><div class="metric-label"><i class="fas ${x.icon}"></i><span>${x.label}</span></div><div class="metric-value">${x.value}</div>${x.sub?`<div class="metric-sub">${x.sub}</div>`:''}</div>`).join('');
    },
    renderLine(){
        const id = 'chartEvolucao';
        const sessoes = this._sessoesFiltroGlobal();
        const map = {};
        sessoes.forEach(s => { const k = (s.data||'').slice(0,10); if(k) map[k] = (map[k]||0) + (s.duracaoSegundos||0); });
        const entries = Object.entries(map).sort((a,b)=>a[0].localeCompare(b[0]));
        if(entries.length === 0){ this._empty(id, 'Registre sessões para ver a evolução'); return; }
        this._show(id);
        const labels = entries.map(([k]) => { const [y,m,d] = k.split('-'); return `${d}/${m}`; });
        const horas = entries.map(([,v]) => +(v/3600).toFixed(2));
        this._destroy(id);
        const ctx = document.getElementById(id).getContext('2d');
        const grad = ctx.createLinearGradient(0,0,0,300); grad.addColorStop(0,'rgba(140,82,255,.3)'); grad.addColorStop(1,'rgba(140,82,255,0)');
        this.instances[id] = new Chart(ctx,{ type:'line', data:{ labels, datasets:[{ label:'Horas', data:horas, borderColor:this.cores.violet, backgroundColor:grad, borderWidth:2.5, tension:.35, fill:true, pointRadius:3, pointHoverRadius:6 }] }, options:{ responsive:true, maintainAspectRatio:false, plugins:{ legend:{display:false}, tooltip:{ backgroundColor:this.isDark()?'#1e222b':'#1a1d23', callbacks:{ label:c=>` ${c.parsed.y.toFixed(2)} h` } } }, scales:{ x:{ grid:{color:this.gridColor()}, ticks:{color:this.textColor(), maxRotation:0, autoSkip:true, maxTicksLimit:12} }, y:{ beginAtZero:true, grid:{color:this.gridColor()}, ticks:{color:this.textColor(), callback:v=>v+'h'} } } } });
    },
    renderDisciplinasChart(){
        const id = 'chartDisciplinas';
        const map = this._calcTempoPorDisciplina();
        const entries = Object.entries(map).filter(([,v])=>v>0).sort((a,b)=>b[1]-a[1]).slice(0,10);
        if(entries.length === 0){ this._empty(id, 'Sem tempo registrado por disciplina'); return; }
        this._show(id);
        const labels = entries.map(([did]) => { const d = state.data.disciplinas.find(x=>x.id===did); return d ? (d.nome.length>18 ? d.nome.slice(0,16)+'…' : d.nome) : 'Removida'; });
        const horas = entries.map(([,v]) => +(v/3600).toFixed(2));
        this._destroy(id);
        const ctx = document.getElementById(id).getContext('2d');
        this.instances[id] = new Chart(ctx,{ type:'bar', data:{ labels, datasets:[{ label:'Horas', data:horas, backgroundColor:this.cores.palette.slice(0,labels.length), borderRadius:6 }] }, options:{ indexAxis:'y', responsive:true, maintainAspectRatio:false, plugins:{ legend:{display:false}, tooltip:{ backgroundColor:this.isDark()?'#1e222b':'#1a1d23', callbacks:{ label:c=>` ${c.parsed.x.toFixed(2)} h` } } }, scales:{ x:{ beginAtZero:true, grid:{color:this.gridColor()}, ticks:{color:this.textColor(), callback:v=>v+'h'} }, y:{ grid:{display:false}, ticks:{color:this.textColor(), font:{size:10}} } } } });
    },
    renderTiposChart(){
        const id = 'chartTipos';
        const map = this._calcTempoPorTipo();
        const entries = Object.entries(map).filter(([,v])=>v>0);
        if(entries.length === 0){ this._empty(id, 'Sem sessões no período'); return; }
        this._show(id);
        const nomeMap = { teoria:'Teoria', questoes:'Questões', revisao:'Revisão', legislacao:'Legislação', simulado:'Simulado', leitura:'Leitura', estudo:'Estudo' };
        const labels = entries.map(([k]) => nomeMap[k] || k);
        const values = entries.map(([,v]) => +(v/3600).toFixed(2));
        this._destroy(id);
        const ctx = document.getElementById(id).getContext('2d');
        this.instances[id] = new Chart(ctx,{ type:'doughnut', data:{ labels, datasets:[{ data:values, backgroundColor:this.cores.palette.slice(0,labels.length), borderColor:this.isDark()?'#171a21':'#fff', borderWidth:2 }] }, options:{ responsive:true, maintainAspectRatio:false, cutout:'62%', plugins:{ legend:{ position:'bottom', labels:{boxWidth:10, padding:8, usePointStyle:true, font:{size:10}} }, tooltip:{ backgroundColor:this.isDark()?'#1e222b':'#1a1d23', callbacks:{ label:c=>` ${c.label}: ${c.parsed.toFixed(2)} h` } } } } });
    },
    renderHeatmap(){
        const c = document.getElementById('heatmapGrid'); if(!c) return;
        const map = {};
        (state.data.sessoes||[]).forEach(s => { const k = (s.data||'').slice(0,10); if(k) map[k] = (map[k]||0) + (s.duracaoSegundos||0); });
        const hoje = new Date(); hoje.setHours(0,0,0,0);
        const dias = [];
        for(let i=364;i>=0;i--){ const d = new Date(hoje); d.setDate(hoje.getDate()-i); dias.push(d); }
        let html = '';
        dias.forEach(d => {
            const key = d.toISOString().slice(0,10);
            const seg = map[key] || 0;
            let lvl = 0;
            if(seg > 0 && seg < 1800) lvl = 1; else if(seg < 3600) lvl = 2; else if(seg < 7200) lvl = 3; else if(seg >= 7200) lvl = 4;
            html += `<div class="heatmap-cell ${lvl?'l'+lvl:''}" title="${key}: ${formatarHorasMinLong(seg)}"></div>`;
        });
        c.innerHTML = html;
    },
    renderRadar(){
        const id = 'chartRadarDisciplinas';
        const map = this._calcTempoPorDisciplina();
        const entries = Object.entries(map).filter(([,v]) => v > 0).sort((a,b) => b[1]-a[1]).slice(0, 8);
        if (entries.length < 3){ this._empty(id, 'Registre estudos em pelo menos 3 disciplinas para visualizar o radar'); return; }
        this._show(id);
        const labels = entries.map(([did]) => { const d = state.data.disciplinas.find(x => x.id === did); if (!d) return '?'; return d.nome.length > 20 ? d.nome.slice(0, 18) + '…' : d.nome; });
        const horas = entries.map(([,v]) => +(v/3600).toFixed(2));
        this._destroy(id);
        const ctx = document.getElementById(id).getContext('2d');
        const isDark = this.isDark();
        this.instances[id] = new Chart(ctx, { type: 'radar', data: { labels, datasets: [{ label: 'Horas estudadas', data: horas, backgroundColor: isDark ? 'rgba(140,82,255,.28)' : 'rgba(140,82,255,.20)', borderColor: '#8c52ff', borderWidth: 2, pointBackgroundColor: '#e6fc62', pointBorderColor: '#8c52ff', pointBorderWidth: 2, pointRadius: 4, pointHoverRadius: 7 }] }, options: { responsive: true, maintainAspectRatio: false, plugins: { legend: { display: false }, tooltip: { backgroundColor: isDark ? '#1e222b' : '#1a1d23', callbacks: { label: c => ` ${c.label}: ${c.parsed.r.toFixed(2)} h` } } }, scales: { r: { beginAtZero: true, grid: { color: this.gridColor() }, angleLines: { color: this.gridColor() }, pointLabels: { color: this.textColor(), font: { size: 10, weight: '600' } }, ticks: { color: this.textColor(), backdropColor: 'transparent', font: { size: 9 }, callback: v => v + 'h' } } } } });
        const lbl = document.getElementById('radarPeriodoLabel');
        if (lbl) lbl.textContent = document.getElementById('chartsPeriodoLabel')?.textContent || 'Período atual';
    }
};

/* ===== PROGRAMAÇÃO DE HOJE ===== */
function renderProgramacaoHoje(){
    const c = document.getElementById('programacaoHojeContainer'); if (!c) return;
    const hoje = hojeISO();
    const itens = [];
    (state.data.cronograma || []).filter(a => a.data === hoje && a.status !== 'cancelada').forEach(a => itens.push({ tipo: 'bloco', item: a }));
    (state.data.revisoes || []).filter(r => r.dataAgendada === hoje && r.status === 'pendente').forEach(r => itens.push({ tipo: 'revisao', item: r }));
    if (itens.length === 0){
        c.innerHTML = `<div class="empty-state" style="padding:30px 20px;"><i class="fas fa-calendar-check"></i><h3>Sem programação para hoje</h3><p>Você não tem atividades agendadas. Que tal planejar sua semana?</p><button class="btn btn-primary" onclick="App.navigateTo('cronograma')"><i class="fas fa-calendar-plus"></i> Abrir Cronograma</button></div>`;
        return;
    }
    itens.sort((a, b) => { const ha = a.tipo === 'bloco' ? (a.item.horarioInicio || '99:99') : '99:99'; const hb = b.tipo === 'bloco' ? (b.item.horarioInicio || '99:99') : '99:99'; return ha.localeCompare(hb); });
    const statusMap = { 'pendente': { lbl: 'Pendente', cls: 'badge-info' }, 'em_andamento':{ lbl: 'Em andamento', cls: 'badge-warning' }, 'concluida':{ lbl: 'Concluída', cls: 'badge-success' }, 'parcial':{ lbl: 'Parcial', cls: 'badge-warning' }, 'cancelada':{ lbl: 'Cancelada', cls: 'badge-danger' } };
    const tipoLabel = { teoria:'Teoria', questoes:'Questões', revisao:'Revisão', legislacao:'Legislação', simulado:'Simulado', leitura:'Leitura' };
    c.innerHTML = itens.map(({ tipo, item }) => {
        if (tipo === 'revisao'){
            const d = state.data.disciplinas.find(x => x.id === item.disciplinaId);
            return `<div class="prog-hoje-item prog-revisao" onclick="App.Grade.abrirRevisaoDetalhe('${item.id}')"><div class="prog-hoje-hora"><i class="fas fa-rotate"></i> Revisão</div><div class="prog-hoje-info"><strong>${d ? escapeHtml(d.nome) : 'Disciplina removida'}</strong><span>Revisão ${item.tipo} · pendente</span></div><span class="badge badge-warning">Revisão</span></div>`;
        }
        const a = item;
        const d = state.data.disciplinas.find(x => x.id === a.disciplinaId);
        const st = statusMap[a.status || 'pendente'] || statusMap.pendente;
        const tl = tipoLabel[a.tipo] || a.tipo || 'Estudo';
        return `<div class="prog-hoje-item ${a.status === 'concluida' ? 'concluida' : ''}" onclick="App.Grade.abrirDetalhes('${a.id}')"><div class="prog-hoje-hora"><i class="fas fa-clock"></i> ${a.horarioInicio} — ${a.horarioFim}</div><div class="prog-hoje-info"><strong>${d ? escapeHtml(d.nome) : 'Disciplina removida'}</strong><span>${tl} · ${a.duracaoMin}min${a.conteudo ? ' · ' + escapeHtml(a.conteudo) : ''}</span></div><span class="badge ${st.cls}">${st.lbl}</span></div>`;
    }).join('');
}

/* ===== DASHBOARD ===== */
function renderDashboard(){
    if(!Ciclo.temMovimentacoes()){ renderDashboardEmpty(); renderProgramacaoHoje(); atualizarHeader(); return; }
    const empty = document.getElementById('emptyDashboard'); if(empty) empty.style.display = 'none';
    const hero = document.querySelector('#page-dashboard > .page-hero'); if(hero) hero.style.display = '';
    document.querySelectorAll('#page-dashboard > .metrics-grid, #page-dashboard > .charts-filters, #page-dashboard > .section-block, #page-dashboard > .global-filter').forEach(el => el.style.display = '');
    const h = new Date().getHours();
    const saud = h<12?'Bom dia':h<18?'Boa tarde':'Boa noite';
    document.getElementById('dashGreeting').textContent = `${saud}, ${state.data.usuario.nome || 'estudante'} 👋`;
    document.getElementById('dashSub').textContent = state.data.usuario.concurso ? `Foco: ${state.data.usuario.concurso}` : 'Defina seu concurso alvo nas configurações.';
    renderProgramacaoHoje();
    Charts.renderFiltros(); Charts.renderAll();
    renderDesempenhoDisciplinasDash(); renderInsights(); atualizarHeader();
}
function renderDashboardEmpty(){
    const hero = document.querySelector('#page-dashboard > .page-hero'); if(hero) hero.style.display = 'none';
    document.querySelectorAll('#page-dashboard > .metrics-grid, #page-dashboard > .charts-filters, #page-dashboard > .section-block:not(#programacaoHojeBlock), #page-dashboard > .global-filter').forEach(el => el.style.display = 'none');
    let empty = document.getElementById('emptyDashboard');
    if(!empty){
        empty = document.createElement('div'); empty.id = 'emptyDashboard'; empty.className = 'empty-dashboard';
        empty.innerHTML = `<img src="https://res.cloudinary.com/dk8ta3dfy/image/upload/v1794074024/o-negocio_ux20dd.png" alt="Sem movimentações"><h2>Ops, parece que você ainda não tem movimentações na plataforma.</h2><p>Comece registrando uma sessão de estudo no Cronômetro, responda questões no QG ou crie um planejamento na Grade Inteligente.</p><div style="display:flex;gap:10px;flex-wrap:wrap;justify-content:center;"><button class="btn btn-primary" onclick="App.navigateTo('cronometro')"><i class="fas fa-stopwatch"></i> Iniciar cronômetro</button><button class="btn btn-outline" onclick="App.navigateTo('qg')"><i class="fas fa-flag"></i> Ir para o QG</button><button class="btn btn-outline" onclick="App.navigateTo('cronograma')"><i class="fas fa-calendar-plus"></i> Planejar semana</button></div>`;
        document.getElementById('page-dashboard').appendChild(empty);
    }
    empty.style.display = 'flex';
}
function renderDesempenhoDisciplinasDash(){
    const c = document.getElementById('desempenhoDisciplinas'); if(!c) return;
    const entries = (state.data.disciplinas||[]).map(d => { const perf = Calc.performanceDisciplina(d); const tempo = (state.data.sessoes||[]).filter(s=>s.disciplinaId===d.id).reduce((a,s)=>a+(s.duracaoSegundos||0),0); return { d, perf, tempo }; }).filter(x => x.perf.acertos + x.perf.erros > 0 || x.tempo > 0).sort((a,b) => (b.perf.pct||0)-(a.perf.pct||0));
    if(entries.length === 0){ c.innerHTML = `<div class="empty-state" style="padding:30px 10px;"><i class="fas fa-chart-simple"></i><p>Registre questões ou sessões para ver o desempenho.</p></div>`; return; }
    c.innerHTML = entries.slice(0,10).map(({d,perf,tempo}) => { const pct = perf.pct; return `<div class="desempenho-item"><div class="desempenho-header"><span class="desempenho-nome">${escapeHtml(d.nome)}</span><span class="desempenho-pct">${pct!==null?pct.toFixed(1)+'%':'—'} <small style="color:var(--text-muted);font-weight:400;">· ${formatarHorasMinLong(tempo)}</small></span></div><div class="progress-bar"><div class="progress-fill ${pct>=80?'green':pct>=60?'':pct>=40?'orange':'red'}" style="width:${pct||0}%"></div></div></div>`; }).join('');
}
function renderInsights(){
    const c = document.getElementById('insightsContainer'); if(!c) return;
    const insights = [];
    const sessoes = state.data.sessoes || [];
    if(sessoes.length === 0){ insights.push({tipo:'info', icone:'fa-info-circle', texto:'Nenhuma sessão registrada. Use o cronômetro para começar.'}); }
    else{
        const cmp = Calc.compararPeriodo(7,0,14,7);
        if(cmp.pct !== null){
            if(cmp.pct > 10) insights.push({tipo:'success', icone:'fa-arrow-trend-up', texto:`Você aumentou seu tempo em <strong>${cmp.pct.toFixed(1)}%</strong> nesta semana.`});
            else if(cmp.pct < -10) insights.push({tipo:'warning', icone:'fa-arrow-trend-down', texto:`Seu tempo caiu <strong>${Math.abs(cmp.pct).toFixed(1)}%</strong> nesta semana.`});
            else insights.push({tipo:'info', icone:'fa-equals', texto:'Seu tempo de estudo está estável.'});
        }
        const tpd = Calc.tempoPorDisciplina({dias:7});
        const arr = Object.entries(tpd).filter(([,v])=>v>0).sort((a,b)=>b[1]-a[1]);
        if(arr.length > 0){ const d = state.data.disciplinas.find(x=>x.id===arr[0][0]); if(d) insights.push({tipo:'success', icone:'fa-trophy', texto:`Disciplina mais estudada: <strong>${escapeHtml(d.nome)}</strong> (${formatarHorasMinLong(arr[0][1])}).`}); }
        const streak = Calc.sequenciaAtual();
        if(streak >= 3) insights.push({tipo:'success', icone:'fa-fire', texto:`Sequência de <strong>${streak} dias</strong> consecutivos!`});
        else if(streak === 0) insights.push({tipo:'danger', icone:'fa-calendar-times', texto:'Nenhum estudo hoje. Comece uma sessão!'});
        QG.ensure();
        if(state.qg.questoes.length > 0){
            const resp = state.qg.questoes.filter(q=>q.respostaUsuario!=null).length;
            const acertos = state.qg.questoes.filter(q => acertouQuestao(q)).length;
            const pct = resp>0?(acertos/resp*100):0;
            if(resp>0) insights.push({tipo:pct>=80?'success':'info', icone:'fa-flag', texto:`QG: <strong>${resp}</strong> respondidas, <strong>${pct.toFixed(0)}%</strong> de acerto.`});
        }
    }
    c.innerHTML = insights.map(i => `<div class="insight-card ${i.tipo}"><i class="fas ${i.icone}"></i><div class="insight-text">${i.texto}</div></div>`).join('');
}

/* ===== DISCIPLINAS ===== */
function renderDisciplinas(){
    const c = document.getElementById('disciplinasContainer'); if(!c) return;
    const filtros = { classif: document.getElementById('filtroClassif')?.value || 'todos', ordem: document.getElementById('filtroOrdem')?.value || 'original', busca: (document.getElementById('filtroBusca')?.value || '').toLowerCase().trim() };
    const disciplinas = (state.data.disciplinas||[]).filter(d=>d.ativo!==false);
    let totalQ=0, acertos=0, erros=0, totalAss=0, estudados=0;
    disciplinas.forEach(d => d.assuntos.forEach(a => { totalQ += (a.acertos||0)+(a.erros||0); acertos += a.acertos||0; erros += a.erros||0; totalAss++; if(a.estudado || (a.acertos+a.erros)>0) estudados++; }));
    const pctGeral = calcPct(acertos, erros);
    const classGeral = classificarDesempenho(pctGeral);
    const metricsDiv = document.getElementById('disciplinasMetrics');
    if(metricsDiv){
        metricsDiv.innerHTML = `<div class="metric-card"><div class="metric-label"><i class="fas fa-book"></i><span>Disciplinas</span></div><div class="metric-value">${disciplinas.length}</div></div><div class="metric-card info"><div class="metric-label"><i class="fas fa-layer-group"></i><span>Assuntos</span></div><div class="metric-value">${totalAss}</div><div class="metric-sub">${estudados} estudados</div></div><div class="metric-card"><div class="metric-label"><i class="fas fa-question-circle"></i><span>Questões</span></div><div class="metric-value">${totalQ}</div><div class="metric-sub">Acertos: ${acertos} · Erros: ${erros}</div></div><div class="metric-card ${pctGeral>=80?'success':pctGeral>=60?'info':pctGeral>=40?'warning':'danger'}"><div class="metric-label"><i class="fas fa-percent"></i><span>Aproveitamento</span></div><div class="metric-value">${pctGeral!==null?pctGeral.toFixed(1)+'%':'—'}</div><div class="metric-sub"><span class="badge ${classGeral.badge}">${classGeral.nome}</span></div></div>`;
    }
    let lista = disciplinas.map(d => {
        const filtrados = d.assuntos.filter(a => {
            if(filtros.busca && !a.nome.toLowerCase().includes(filtros.busca)) return false;
            const pct = calcPct(a.acertos, a.erros);
            if(filtros.classif === 'todos') return true;
            if(filtros.classif === 'nao-avaliado') return pct === null;
            if(filtros.classif === 'abaixo-meta') return pct !== null && pct < (state.data.metas?.disciplina||70);
            return classificarDesempenho(pct).id === filtros.classif;
        });
        return { ...d, filtrados };
    }).filter(d => d.filtrados.length > 0 || (filtros.classif === 'todos' && !filtros.busca));
    lista.forEach(d => {
        const arr = d.filtrados; const ord = filtros.ordem;
        if(ord === 'maior-pct') arr.sort((a,b)=>{ const pa=calcPct(a.acertos,a.erros), pb=calcPct(b.acertos,b.erros); return (pb===null?-1:pb)-(pa===null?-1:pa); });
        else if(ord === 'menor-pct') arr.sort((a,b)=>{ const pa=calcPct(a.acertos,a.erros), pb=calcPct(b.acertos,b.erros); return (pa===null?999:pa)-(pb===null?999:pb); });
        else arr.sort((a,b)=>(a.num||0)-(b.num||0));
    });
    if(lista.length === 0){ c.innerHTML = `<div class="empty-state"><i class="fas fa-book-open"></i><h3>Nenhum resultado</h3><p>Ajuste os filtros ou adicione disciplinas.</p></div>`; return; }
    let html = '';
    lista.forEach(d => {
        const totalQd = d.filtrados.reduce((s,a)=>s+a.acertos+a.erros,0);
        const acertosD = d.filtrados.reduce((s,a)=>s+a.acertos,0);
        const errosD = d.filtrados.reduce((s,a)=>s+a.erros,0);
        const pct = calcPct(acertosD, errosD);
        const classif = classificarDesempenho(pct);
        const estudadosD = d.filtrados.filter(a=>a.estudado || (a.acertos+a.erros)>0).length;
        const expanded = state.disciplinasExpandidas.has(d.id);
        const idx = state.data.disciplinas.indexOf(d) + 1;
        html += `<div class="disciplina-card ${expanded?'expanded':''}"><div class="disciplina-header" onclick="App.toggleDisciplina('${d.id}')"><div class="disc-info"><div class="disc-nome"><span class="num">${idx}</span> ${escapeHtml(d.nome)}</div><div class="disc-meta"><span><i class="fas fa-layer-group"></i> ${d.filtrados.length} assuntos</span><span><i class="fas fa-check-circle"></i> ${estudadosD} estudados</span><span><i class="fas fa-question-circle"></i> ${totalQd} questões</span></div></div><div class="disc-stats"><div class="disc-pct" style="color:${pct!==null?getClassifCor(classif.id):'var(--text-muted)'};">${pct!==null?pct.toFixed(1)+'%':'—'}</div><span class="badge ${classif.badge}">${classif.nome}</span><div class="toggle-icon"><i class="fas fa-chevron-down"></i></div></div></div><div class="disciplina-body"><div class="disc-acoes"><button class="btn btn-sm btn-primary" onclick="event.stopPropagation();App.abrirRegistrarQuestoes('${d.id}')"><i class="fas fa-plus-circle"></i> Registrar questões</button><button class="btn btn-sm btn-outline" onclick="event.stopPropagation();App.abrirNovoAssunto('${d.id}')"><i class="fas fa-plus"></i> Novo assunto</button><button class="btn btn-sm btn-outline" onclick="event.stopPropagation();App.editarDisciplina('${d.id}')"><i class="fas fa-edit"></i> Editar</button><button class="btn btn-sm btn-danger" onclick="event.stopPropagation();App.removerDisciplina('${d.id}')"><i class="fas fa-trash"></i></button></div>${d.filtrados.length === 0 ? '<div style="padding:16px 20px;color:var(--text-muted);font-size:.85rem;">Nenhum assunto corresponde aos filtros.</div>' : d.filtrados.map(a => { const p = calcPct(a.acertos,a.erros); const cf = classificarDesempenho(p); return `<div class="assunto-row"><div class="a-nome"><span class="a-num">${a.num||''}</span> ${escapeHtml(a.nome)}</div><div class="a-num-val" title="Total">${a.acertos+a.erros}</div><div class="a-acertos" title="Acertos">${a.acertos}</div><div class="a-erros" title="Erros">${a.erros}</div><div class="a-pct" style="color:${p!==null?getClassifCor(cf.id):'var(--text-muted)'};">${p!==null?p.toFixed(1)+'%':'—'}</div><div class="a-status"><span class="badge ${cf.badge}">${cf.nome}</span></div><div class="a-acoes"><button class="btn btn-sm btn-outline" title="Registrar" onclick="App.abrirRegistrarQuestoes('${d.id}','${a.id}')"><i class="fas fa-plus"></i></button><button class="btn btn-sm btn-outline" title="Histórico" onclick="App.abrirHistorico('${d.id}','${a.id}')"><i class="fas fa-history"></i></button><button class="btn btn-sm btn-outline" title="Editar" onclick="App.editarAssunto('${d.id}','${a.id}')"><i class="fas fa-edit"></i></button><button class="btn btn-sm btn-danger" title="Excluir" onclick="App.removerAssunto('${d.id}','${a.id}')"><i class="fas fa-trash"></i></button></div></div>`; }).join('')}</div></div>`;
    });
    c.innerHTML = html;
}
function toggleDisciplina(id){ if(state.disciplinasExpandidas.has(id)) state.disciplinasExpandidas.delete(id); else state.disciplinasExpandidas.add(id); renderDisciplinas(); }
function expandirTudo(){ state.data.disciplinas.forEach(d=>state.disciplinasExpandidas.add(d.id)); renderDisciplinas(); }
function recolherTudo(){ state.disciplinasExpandidas.clear(); renderDisciplinas(); }
function abrirNovaDisciplina(){
    abrirModal('Nova Disciplina', `<div class="form-group"><label>Nome</label><input type="text" id="mdNome" placeholder="Ex: Direito Constitucional"></div>`, () => {
        const nome = document.getElementById('mdNome').value.trim();
        if(!nome){ toast('Informe o nome.','error'); return; }
        if(state.data.disciplinas.some(d=>d.nome.toLowerCase()===nome.toLowerCase())){ toast('Disciplina já existe.','error'); return; }
        state.data.disciplinas.push({ id:gerarId(), nome, ativo:true, ordem:state.data.disciplinas.length, assuntos:[] });
        Ciclo.ensure(); salvarDados(); renderAll(); toast('Disciplina criada!','success'); fecharModal();
    });
    setTimeout(()=>document.getElementById('mdNome')?.focus(), 100);
}
function editarDisciplina(id){
    const d = state.data.disciplinas.find(x=>x.id===id); if(!d) return;
    abrirModal('Editar Disciplina', `<div class="form-group"><label>Nome</label><input type="text" id="edNome" value="${escapeHtml(d.nome)}"></div><div class="form-group"><label><input type="checkbox" id="edAtivo" ${d.ativo!==false?'checked':''}> Ativa</label></div>`, () => {
        const nome = document.getElementById('edNome').value.trim();
        if(!nome){ toast('Informe o nome.','error'); return; }
        d.nome = nome; d.ativo = document.getElementById('edAtivo').checked;
        salvarDados(); renderAll(); toast('Disciplina atualizada!','success'); fecharModal();
    });
}
function removerDisciplina(id){
    if(!confirm('Remover esta disciplina e todos os seus assuntos?')) return;
    state.data.disciplinas = state.data.disciplinas.filter(d=>d.id!==id);
    salvarDados(); renderAll(); toast('Disciplina removida.','info');
}
function abrirNovoAssunto(discId){
    const d = state.data.disciplinas.find(x=>x.id===discId); if(!d) return;
    abrirModal('Novo Assunto — '+d.nome, `<div class="form-group"><label>Nome do assunto</label><input type="text" id="maNome"></div>`, () => {
        const nome = document.getElementById('maNome').value.trim();
        if(!nome){ toast('Informe o nome.','error'); return; }
        d.assuntos.push({ id:gerarId(), nome, num:d.assuntos.length+1, acertos:0, erros:0, estudado:false, meta:null, historico:[], ultimaAtualizacao:null });
        salvarDados(); renderAll(); toast('Assunto adicionado!','success'); fecharModal();
    });
}
function editarAssunto(discId, assId){
    const d = state.data.disciplinas.find(x=>x.id===discId);
    const a = d?.assuntos.find(x=>x.id===assId); if(!a) return;
    abrirModal('Editar Assunto', `<div class="form-group"><label>Nome</label><input type="text" id="eaNome" value="${escapeHtml(a.nome)}"></div><div class="form-group"><label>Número</label><input type="number" id="eaNum" value="${a.num||1}" min="1"></div>`, () => {
        a.nome = document.getElementById('eaNome').value.trim() || a.nome;
        a.num = parseInt(document.getElementById('eaNum').value)||a.num;
        salvarDados(); renderAll(); toast('Assunto atualizado!','success'); fecharModal();
    });
}
function removerAssunto(discId, assId){
    if(!confirm('Remover este assunto?')) return;
    const d = state.data.disciplinas.find(x=>x.id===discId); if(!d) return;
    d.assuntos = d.assuntos.filter(a=>a.id!==assId);
    salvarDados(); renderAll(); toast('Assunto removido.','info');
}
function abrirRegistrarQuestoes(discId, assId){
    const d = state.data.disciplinas.find(x=>x.id===discId); if(!d) return;
    if(d.assuntos.length === 0){ toast('Adicione um assunto primeiro.','error'); return; }
    const opts = d.assuntos.map(a=>`<option value="${a.id}" ${a.id===assId?'selected':''}>${escapeHtml(a.nome)}</option>`).join('');
    abrirModal('Registrar Questões — '+d.nome, `<div class="form-group"><label>Assunto</label><select id="rqAss">${opts}</select></div><div class="form-row"><div class="form-group"><label>Acertos</label><input type="number" id="rqAcertos" value="0" min="0"></div><div class="form-group"><label>Erros</label><input type="number" id="rqErros" value="0" min="0"></div></div>`, () => {
        const aid = document.getElementById('rqAss').value;
        const ac = parseInt(document.getElementById('rqAcertos').value)||0;
        const er = parseInt(document.getElementById('rqErros').value)||0;
        if(ac === 0 && er === 0){ toast('Registre pelo menos uma questão.','error'); return; }
        const a = d.assuntos.find(x=>x.id===aid); if(!a) return;
        a.acertos += ac; a.erros += er;
        if(!a.historico) a.historico = [];
        a.historico.push({ id:gerarId(), data:new Date().toISOString(), acertos:ac, erros:er, pct:calcPct(ac,er), origem:'manual' });
        a.ultimaAtualizacao = new Date().toISOString();
        if(a.acertos+a.erros > 0) a.estudado = true;
        salvarDados(); renderAll(); toast(`+${ac} acertos, +${er} erros.`,'success'); fecharModal();
    });
}
function abrirHistorico(discId, assId){
    const d = state.data.disciplinas.find(x=>x.id===discId);
    const a = d?.assuntos.find(x=>x.id===assId); if(!a) return;
    const hist = (a.historico||[]).sort((x,y)=>new Date(y.data)-new Date(x.data));
    const html = hist.length === 0 ? '<p class="text-muted">Nenhum registro.</p>' : hist.map(h => `<div style="padding:8px 12px;border-bottom:1px solid var(--border-light);display:flex;justify-content:space-between;align-items:center;gap:8px;"><span style="font-size:.8rem;color:var(--text-muted);">${formatarDataHora(h.data)}</span><span style="font-size:.85rem;">+${h.acertos} ✓ · +${h.erros} ✗ ${h.origem==='qg'?'<span class="badge badge-accent" style="font-size:.6rem;">QG</span>':''}</span><button class="btn btn-sm btn-danger" onclick="App.excluirLancamento('${discId}','${assId}','${h.id}')"><i class="fas fa-trash"></i></button></div>`).join('');
    abrirModal('Histórico — '+a.nome, `<div style="max-height:400px;overflow-y:auto;">${html}</div>`, null, { botoes:[{texto:'Fechar', classe:'btn-primary', action:fecharModal}] });
}
function excluirLancamento(discId, assId, histId){
    if(!confirm('Excluir este lançamento?')) return;
    const d = state.data.disciplinas.find(x=>x.id===discId);
    const a = d?.assuntos.find(x=>x.id===assId); if(!a) return;
    const h = a.historico.find(x=>x.id===histId); if(!h) return;
    a.acertos = Math.max(0, a.acertos-h.acertos);
    a.erros = Math.max(0, a.erros-h.erros);
    a.historico = a.historico.filter(x=>x.id!==histId);
    salvarDados(); renderAll(); toast('Lançamento excluído.','info'); fecharModal();
}

/* ===== CRONOGRAMA ===== */
const TIPOS_CG = [{ id:'teoria', nome:'Teoria' },{ id:'questoes', nome:'Questões' },{ id:'revisao', nome:'Revisão' },{ id:'legislacao', nome:'Legislação' },{ id:'simulado', nome:'Simulado' },{ id:'leitura', nome:'Leitura' }];
function abrirNovaAtividade(){
    if((state.data.disciplinas||[]).length === 0){ toast('Cadastre uma disciplina primeiro.','error'); return; }
    const opts = state.data.disciplinas.map(d=>`<option value="${d.id}">${escapeHtml(d.nome)}</option>`).join('');
    const tiposOpts = TIPOS_CG.map(t=>`<option value="${t.id}">${t.nome}</option>`).join('');
    abrirModal('Nova Atividade', `<div class="form-group"><label>Data</label><input type="date" id="naData" value="${hojeISO()}"></div><div class="form-row"><div class="form-group"><label>Início</label><input type="time" id="naIni" value="08:00"></div><div class="form-group"><label>Fim</label><input type="time" id="naFim" value="09:00"></div></div><div class="form-group"><label>Disciplina</label><select id="naDisc">${opts}</select></div><div class="form-group"><label>Tipo</label><select id="naTipo">${tiposOpts}</select></div><div class="form-group"><label>Conteúdo</label><input type="text" id="naCont"></div>`, () => {
        const data = document.getElementById('naData').value;
        const ini = document.getElementById('naIni').value;
        const fim = document.getElementById('naFim').value;
        const discId = document.getElementById('naDisc').value;
        const cont = document.getElementById('naCont').value.trim();
        const tipo = document.getElementById('naTipo').value;
        if(!data || !ini || !fim){ toast('Preencha data e horários.','error'); return; }
        const [h1,m1]=ini.split(':').map(Number), [h2,m2]=fim.split(':').map(Number);
        const dur = (h2*60+m2)-(h1*60+m1);
        if(dur <= 0){ toast('Fim deve ser após início.','error'); return; }
        state.data.cronograma.push({ id:gerarId(), data, horarioInicio:ini, horarioFim:fim, duracaoMin:dur, duracaoRealizadaMin:0, disciplinaId:discId, assuntoId:null, conteudo:cont, tipo, status:'pendente' });
        salvarDados(); renderAll(); toast('Atividade criada!','success'); fecharModal();
    });
}

/* ===== CRONÔMETRO ===== */
function renderCronometroSelects(){
    const selD = document.getElementById('cronometroDisciplinaSelect');
    const selA = document.getElementById('cronometroAssuntoSelect');
    if(!selD || !selA) return;
    const cur = selD.value;
    selD.innerHTML = '<option value="">Selecione disciplina</option>' + (state.data.disciplinas||[]).filter(d=>d.ativo!==false).map(d=>`<option value="${d.id}" ${d.id===cur?'selected':''}>${escapeHtml(d.nome)}</option>`).join('');
    atualizarAssuntosCron();
    const selCiclo = document.getElementById('cronometroCicloSelect');
    if(selCiclo){
        Ciclo.ensure();
        const ciclo = Ciclo.getCicloAtivo();
        selCiclo.innerHTML = '<option value="">Sessão do ciclo (opcional)</option>';
        if(ciclo){
            const sessoes = [...ciclo.sessoes].sort((a,b)=>a.ordem-b.ordem);
            sessoes.forEach((s, i) => { const d = state.data.disciplinas.find(x => x.id === s.disciplinaId); selCiclo.innerHTML += `<option value="${s.id}">${i+1}. ${d?escapeHtml(d.nome):'?'} — ${s.duracaoMin}min</option>`; });
        }
    }
}
function atualizarAssuntosCron(){
    const selD = document.getElementById('cronometroDisciplinaSelect');
    const selA = document.getElementById('cronometroAssuntoSelect');
    if(!selD || !selA) return;
    const discId = selD.value;
    selA.innerHTML = '<option value="">Selecione assunto</option>';
    if(discId){ const d = state.data.disciplinas.find(x=>x.id===discId); if(d) d.assuntos.forEach(a => { selA.innerHTML += `<option value="${a.id}">${escapeHtml(a.nome)}</option>`; }); }
}
function iniciarCronometro(){
    const discId = document.getElementById('cronometroDisciplinaSelect').value;
    if(!discId){ toast('Selecione uma disciplina.','error'); return; }
    if(state.cronometro.ativo){ toast('Já em andamento.','info'); return; }
    state.cronometro.disciplinaId = discId;
    state.cronometro.assuntoId = document.getElementById('cronometroAssuntoSelect').value || '';
    state.cronometro.tipo = document.getElementById('cronometroTipoSelect').value || 'teoria';
    state.cronometro.cicloSessaoId = document.getElementById('cronometroCicloSelect')?.value || null;
    state.cronometro.ativo = true;
    state.cronometro.pausado = false;
    state.cronometro.inicioTs = Date.now() - state.cronometro.segundos*1000;
    document.getElementById('cronStartBtn').style.display='none';
    document.getElementById('cronPauseBtn').style.display='inline-flex';
    document.getElementById('cronResumeBtn').style.display='none';
    document.getElementById('cronStopBtn').style.display='inline-flex';
    const d = state.data.disciplinas.find(x=>x.id===discId);
    document.getElementById('cronometroDisciplinaLabel').textContent = d ? d.nome : 'Estudando';
    const a = d?.assuntos.find(x=>x.id===state.cronometro.assuntoId);
    const focoDisc = document.getElementById('focoDisciplina');
    const focoAss = document.getElementById('focoAssunto');
    if(focoDisc) focoDisc.textContent = d ? d.nome : 'Estudando';
    if(focoAss) focoAss.textContent = a ? a.nome : '';
    if(state.cronometro.intervalo) clearInterval(state.cronometro.intervalo);
    state.cronometro.intervalo = setInterval(tickCron, 1000);
    tickCron(); atualizarFocoBtns();
}
function pausarCronometro(){
    if(!state.cronometro.ativo || state.cronometro.pausado) return;
    state.cronometro.pausado = true;
    if(state.cronometro.intervalo) clearInterval(state.cronometro.intervalo);
    document.getElementById('cronPauseBtn').style.display='none';
    document.getElementById('cronResumeBtn').style.display='inline-flex';
    atualizarFocoBtns();
}
function continuarCronometro(){
    if(!state.cronometro.ativo || !state.cronometro.pausado) return;
    state.cronometro.pausado = false;
    state.cronometro.inicioTs = Date.now() - state.cronometro.segundos*1000;
    if(state.cronometro.intervalo) clearInterval(state.cronometro.intervalo);
    state.cronometro.intervalo = setInterval(tickCron, 1000);
    tickCron();
    document.getElementById('cronPauseBtn').style.display='inline-flex';
    document.getElementById('cronResumeBtn').style.display='none';
    atualizarFocoBtns();
}
function finalizarCronometro(){
    if(!state.cronometro.ativo) return;
    if(state.cronometro.segundos < 5){ toast('Tempo muito curto.','error'); return; }
    const dur = state.cronometro.segundos;
    const cicloSessaoId = state.cronometro.cicloSessaoId || null;
    const blocoId = state.cronometro._blocoId || null;
    state.data.sessoes.push({ id:gerarId(), disciplinaId:state.cronometro.disciplinaId, assuntoId:state.cronometro.assuntoId || null, data:new Date().toISOString(), duracaoSegundos:dur, tipo:state.cronometro.tipo, observacoes:'', cicloSessaoId, blocoId });
    Ciclo.registrarEstudo(Math.round(dur/60));
    if(blocoId){
        const bloco = state.data.cronograma.find(x => x.id === blocoId);
        if(bloco){ const totalRealizado = (bloco.duracaoRealizadaMin||0) + Math.round(dur/60); bloco.duracaoRealizadaMin = totalRealizado; if(totalRealizado >= bloco.duracaoMin) bloco.status = 'concluida'; else bloco.status = 'parcial'; }
    }
    salvarDados();
    const durFmt = formatarHorasMinLong(dur);
    zerarCronometro(); renderAll();
    toast(`Sessão registrada: ${durFmt}`,'success');
}
function zerarCronometro(){
    if(state.cronometro.intervalo) clearInterval(state.cronometro.intervalo);
    state.cronometro = { segundos:0, ativo:false, pausado:false, disciplinaId:'', assuntoId:'', tipo:'teoria', intervalo:null, inicioTs:null, cicloSessaoId:null, _blocoId:null };
    const disp = document.getElementById('cronometroDisplay'); if(disp) disp.textContent = '00:00:00';
    const lbl = document.getElementById('cronometroDisciplinaLabel'); if(lbl) lbl.textContent = 'Nenhuma disciplina';
    const c = document.getElementById('cronometroCircle'); if(c) c.style.strokeDashoffset = '326.73';
    const s = document.getElementById('cronStartBtn'); if(s) s.style.display='inline-flex';
    const p = document.getElementById('cronPauseBtn'); if(p) p.style.display='none';
    const r = document.getElementById('cronResumeBtn'); if(r) r.style.display='none';
    const st = document.getElementById('cronStopBtn'); if(st) st.style.display='none';
    const focoTempo = document.getElementById('focoTempo'); if(focoTempo) focoTempo.textContent = '00:00:00';
    const focoCircle = document.getElementById('focoCircle'); if(focoCircle) focoCircle.style.strokeDashoffset = '326.73';
    const focoDisc = document.getElementById('focoDisciplina'); if(focoDisc) focoDisc.textContent = 'Nenhuma disciplina';
    const focoAss = document.getElementById('focoAssunto'); if(focoAss) focoAss.textContent = '';
    const focoStatus = document.getElementById('focoStatusTxt'); if(focoStatus) focoStatus.textContent = 'Pronto para começar';
    atualizarFocoBtns();
}
function tickCron(){
    if(!state.cronometro.ativo || state.cronometro.pausado) return;
    state.cronometro.segundos = Math.floor((Date.now() - state.cronometro.inicioTs)/1000);
    const disp = document.getElementById('cronometroDisplay'); if(disp) disp.textContent = formatarTempo(state.cronometro.segundos);
    const focoTempo = document.getElementById('focoTempo'); if(focoTempo) focoTempo.textContent = formatarTempo(state.cronometro.segundos);
    const c = document.getElementById('cronometroCircle');
    if(c){ const total = 326.73; const prog = Math.min(state.cronometro.segundos/3600, 1); c.style.strokeDashoffset = total - prog*total; }
    const focoCircle = document.getElementById('focoCircle');
    if(focoCircle){ const total = 326.73; const prog = Math.min(state.cronometro.segundos/3600, 1); focoCircle.style.strokeDashoffset = total - prog*total; }
}
function atualizarFocoBtns(){
    const s = document.getElementById('focoStartBtn');
    const p = document.getElementById('focoPauseBtn');
    const r = document.getElementById('focoResumeBtn');
    const st = document.getElementById('focoStopBtn');
    if(!s) return;
    if(state.cronometro.ativo && !state.cronometro.pausado){ s.style.display='none'; p.style.display='inline-flex'; r.style.display='none'; st.style.display='inline-flex'; }
    else if(state.cronometro.ativo && state.cronometro.pausado){ s.style.display='none'; p.style.display='none'; r.style.display='inline-flex'; st.style.display='inline-flex'; }
    else { s.style.display='inline-flex'; p.style.display='none'; r.style.display='none'; st.style.display='none'; }
    const focoStatus = document.getElementById('focoStatusTxt');
    if(focoStatus){ if(state.cronometro.ativo && !state.cronometro.pausado) focoStatus.textContent = 'Sessão em andamento'; else if(state.cronometro.pausado) focoStatus.textContent = 'Sessão pausada'; else focoStatus.textContent = 'Pronto para começar'; }
}
function renderHistoricoSessoes(){
    const c = document.getElementById('historicoBody'); if(!c) return;
    const s = [...(state.data.sessoes||[])].sort((a,b)=>new Date(b.data)-new Date(a.data));
    if(s.length === 0){ c.innerHTML = `<tr><td colspan="6" style="text-align:center;padding:30px;color:var(--text-muted);">Nenhuma sessão registrada.</td></tr>`; return; }
    c.innerHTML = s.slice(0,100).map(se => {
        const d = state.data.disciplinas.find(x=>x.id===se.disciplinaId);
        const a = d?.assuntos.find(x=>x.id===se.assuntoId);
        const tipo = TIPOS_CG.find(t=>t.id===se.tipo) || {nome:se.tipo||'—'};
        return `<tr><td>${formatarDataHora(se.data)}</td><td>${d?escapeHtml(d.nome):'—'}</td><td>${a?escapeHtml(a.nome):'—'}</td><td><span class="badge badge-info">${tipo.nome}</span></td><td>${formatarHorasMinLong(se.duracaoSegundos)}</td><td><button class="btn btn-sm btn-danger" onclick="App.excluirSessao('${se.id}')"><i class="fas fa-trash"></i></button></td></tr>`;
    }).join('');
}
function excluirSessao(id){ if(!confirm('Excluir esta sessão?')) return; state.data.sessoes = state.data.sessoes.filter(s=>s.id!==id); salvarDados(); renderAll(); toast('Sessão excluída.','info'); }

/* ===== RELATÓRIOS ===== */
function renderRelatorios(){
    const c = document.getElementById('relatoriosContainer'); if(!c) return;
    const porDisc = Calc.tempoPorDisciplina({});
    const porTipo = Calc.tempoPorTipo({});
    const sessoes = state.data.sessoes || [];
    const totalSeg = Calc.totalSegundos(sessoes);
    const nomeTipo = { teoria:'Teoria', questoes:'Questões', revisao:'Revisão', legislacao:'Legislação', simulado:'Simulado', leitura:'Leitura', estudo:'Estudo' };
    QG.ensure();
    let html = `<div class="section-block"><div class="section-header"><h2><i class="fas fa-clock"></i> Resumo geral</h2></div><p>Total de horas: <strong>${formatarHorasMinLong(totalSeg)}</strong> · Sessões: <strong>${sessoes.length}</strong> · Média: <strong>${formatarHorasMinLong(Calc.mediaSessao())}</strong></p><button class="btn btn-sm btn-outline" onclick="App.exportCSV('sessoes')" style="margin-top:12px;"><i class="fas fa-file-csv"></i> Exportar CSV</button></div><div class="section-block"><div class="section-header"><h2><i class="fas fa-book"></i> Horas por disciplina</h2></div><table class="table"><thead><tr><th>Disciplina</th><th>Tempo</th><th>%</th></tr></thead><tbody>${Object.entries(porDisc).sort((a,b)=>b[1]-a[1]).map(([did,v])=>{ const d = state.data.disciplinas.find(x=>x.id===did); const pct = totalSeg > 0 ? (v/totalSeg)*100 : 0; return `<tr><td>${d?escapeHtml(d.nome):'Removida'}</td><td>${formatarHorasMinLong(v)}</td><td>${pct.toFixed(1)}%</td></tr>`; }).join('') || '<tr><td colspan="3" class="text-muted">Sem dados</td></tr>'}</tbody></table></div><div class="section-block"><div class="section-header"><h2><i class="fas fa-tags"></i> Tempo por tipo</h2></div><table class="table"><thead><tr><th>Tipo</th><th>Tempo</th></tr></thead><tbody>${Object.entries(porTipo).sort((a,b)=>b[1]-a[1]).map(([k,v])=>`<tr><td>${nomeTipo[k]||k}</td><td>${formatarHorasMinLong(v)}</td></tr>`).join('') || '<tr><td colspan="2" class="text-muted">Sem dados</td></tr>'}</tbody></table></div><div class="section-block"><div class="section-header"><h2><i class="fas fa-flag"></i> QG das Questões</h2></div><p>Moedas: <strong>${state.qg.coins.toLocaleString('pt-BR')}</strong> · Streak: <strong>${state.qg.currentStreak}</strong> · Recorde: <strong>${state.qg.bestStreak}</strong></p></div>`;
    c.innerHTML = html;
}
function exportCSV(tipo){
    if(tipo === 'sessoes'){
        const headers = ['Data','Disciplina','Assunto','Tipo','Duração (s)','Observações'];
        const rows = (state.data.sessoes||[]).map(s => { const d = state.data.disciplinas.find(x=>x.id===s.disciplinaId); const a = d?.assuntos.find(x=>x.id===s.assuntoId); return [s.data, d?d.nome:'', a?a.nome:'', s.tipo||'', s.duracaoSegundos||0, s.observacoes||'']; });
        const csv = [headers, ...rows].map(r => r.map(x=>`"${String(x).replace(/"/g,'""')}"`).join(',')).join('\n');
        const blob = new Blob(['\ufeff'+csv], {type:'text/csv;charset=utf-8'});
        const url = URL.createObjectURL(blob);
        const link = document.createElement('a'); link.href = url; link.download = `vulp-sessoes-${Date.now()}.csv`;
        document.body.appendChild(link); link.click(); document.body.removeChild(link); URL.revokeObjectURL(url);
        toast('CSV exportado!','success');
    }
}

/* ===== PDFs / LEIS / LINKS / IA ===== */
function renderPdfs(){
    const c = document.getElementById('pdfsContainer'); if(!c) return;
    if((state.data.pdfs||[]).length === 0){ c.innerHTML = `<div class="empty-state"><i class="fas fa-file-pdf"></i><h3>Nenhum PDF</h3><p>Adicione materiais para acompanhar sua leitura.</p><button class="btn btn-primary" onclick="App.abrirAddPdf()"><i class="fas fa-plus"></i> Adicionar</button></div>`; return; }
    const grupos = {};
    state.data.pdfs.forEach(p => { const d = state.data.disciplinas.find(x=>x.id===p.disciplinaId); const k = d ? d.id : 'sem'; if(!grupos[k]) grupos[k] = { nome: d?d.nome:'Sem disciplina', items:[] }; grupos[k].items.push(p); });
    let html = '';
    for(const [k,g] of Object.entries(grupos)){
        const totP = g.items.reduce((s,p)=>s+p.totalPaginas,0);
        const lidas = g.items.reduce((s,p)=>s+p.lidas,0);
        const pct = totP>0 ? (lidas/totP*100).toFixed(1) : 0;
        html += `<div class="pdf-accordion"><div class="pdf-accordion-header" onclick="this.classList.toggle('open');this.nextElementSibling.classList.toggle('open');"><div class="left"><i class="fas fa-folder-open"></i><span class="titulo">${escapeHtml(g.nome)}</span><span class="resumo">${lidas}/${totP} pág · ${pct}%</span></div><i class="fas fa-chevron-down toggle-icon"></i></div><div class="pdf-accordion-content"><table class="table"><thead><tr><th>Material</th><th>Páginas</th><th>Lidas</th><th>Avanço</th><th>Ações</th></tr></thead><tbody>${g.items.map(p => { const av = p.totalPaginas>0 ? (p.lidas/p.totalPaginas*100) : 0; return `<tr><td>${escapeHtml(p.nome)}${av>=100?' ✅':''}</td><td>${p.totalPaginas}</td><td>${p.lidas}</td><td><div class="prog-inline"><div class="progress-bar"><div class="progress-fill ${av>=100?'green':''}" style="width:${Math.min(av,100)}%"></div></div><span>${av.toFixed(0)}%</span></div></td><td style="white-space:nowrap;"><button class="btn btn-sm btn-outline" onclick="App.ajustarPdf('${p.id}',-1)"><i class="fas fa-minus"></i></button><button class="btn btn-sm btn-outline" onclick="App.ajustarPdf('${p.id}',1)"><i class="fas fa-plus"></i></button><button class="btn btn-sm btn-danger" onclick="App.removerPdf('${p.id}')"><i class="fas fa-trash"></i></button></td></tr>`; }).join('')}</tbody></table></div></div>`;
    }
    c.innerHTML = html;
}
function abrirAddPdf(){
    if((state.data.disciplinas||[]).length === 0){ toast('Cadastre uma disciplina.','error'); return; }
    const opts = state.data.disciplinas.map(d=>`<option value="${d.id}">${escapeHtml(d.nome)}</option>`).join('');
    abrirModal('Adicionar PDF', `<div class="form-group"><label>Disciplina</label><select id="pdfDisc">${opts}</select></div><div class="form-group"><label>Nome</label><input type="text" id="pdfNome" placeholder="Aula 00"></div><div class="form-row"><div class="form-group"><label>Total de páginas</label><input type="number" id="pdfTotal" min="1" value="100"></div><div class="form-group"><label>Lidas</label><input type="number" id="pdfLidas" min="0" value="0"></div></div>`, () => {
        const nome = document.getElementById('pdfNome').value.trim();
        const total = parseInt(document.getElementById('pdfTotal').value)||0;
        const lidas = parseInt(document.getElementById('pdfLidas').value)||0;
        if(!nome || total<1){ toast('Dados inválidos.','error'); return; }
        state.data.pdfs.push({ id:gerarId(), disciplinaId:document.getElementById('pdfDisc').value, nome, totalPaginas:total, lidas });
        salvarDados(); renderAll(); toast('PDF adicionado!','success'); fecharModal();
    });
}
function ajustarPdf(id, delta){ const p = state.data.pdfs.find(x=>x.id===id); if(!p) return; p.lidas = Math.max(0, Math.min(p.totalPaginas, p.lidas+delta)); salvarDados(); renderAll(); }
function removerPdf(id){ if(!confirm('Remover?')) return; state.data.pdfs = state.data.pdfs.filter(p=>p.id!==id); salvarDados(); renderAll(); }

function renderLeis(){
    const c = document.getElementById('leisContainer'); if(!c) return;
    if((state.data.leis||[]).length === 0){ c.innerHTML = `<div class="empty-state"><i class="fas fa-scale-balanced"></i><h3>Nenhuma lei</h3><p>Adicione leis para acompanhar.</p><button class="btn btn-primary" onclick="App.abrirAddLei()"><i class="fas fa-plus"></i> Adicionar</button></div>`; return; }
    c.innerHTML = `<div class="table-responsive"><table class="table"><thead><tr><th>Lei</th><th>Páginas</th><th>Lidas</th><th>Progresso</th><th>Ações</th></tr></thead><tbody>${state.data.leis.map(l => { const av = l.totalPaginas>0 ? (l.lidas/l.totalPaginas*100) : 0; return `<tr><td>${escapeHtml(l.nome)}${av>=100?' ✅':''}</td><td>${l.totalPaginas}</td><td>${l.lidas}</td><td><div class="prog-inline"><div class="progress-bar"><div class="progress-fill ${av>=100?'green':''}" style="width:${Math.min(av,100)}%"></div></div><span>${av.toFixed(0)}%</span></div></td><td style="white-space:nowrap;"><button class="btn btn-sm btn-outline" onclick="App.ajustarLei('${l.id}',-1)"><i class="fas fa-minus"></i></button><button class="btn btn-sm btn-outline" onclick="App.ajustarLei('${l.id}',1)"><i class="fas fa-plus"></i></button><button class="btn btn-sm btn-danger" onclick="App.removerLei('${l.id}')"><i class="fas fa-trash"></i></button></td></tr>`; }).join('')}</tbody></table></div>`;
}
function abrirAddLei(){
    abrirModal('Adicionar Lei', `<div class="form-group"><label>Nome</label><input type="text" id="leiNome" placeholder="Lei 8.112/1990"></div><div class="form-row"><div class="form-group"><label>Total de páginas</label><input type="number" id="leiTotal" min="1" value="100"></div><div class="form-group"><label>Lidas</label><input type="number" id="leiLidas" min="0" value="0"></div></div>`, () => {
        const nome = document.getElementById('leiNome').value.trim();
        const total = parseInt(document.getElementById('leiTotal').value)||0;
        if(!nome || total<1){ toast('Dados inválidos.','error'); return; }
        state.data.leis.push({ id:gerarId(), nome, totalPaginas:total, lidas:parseInt(document.getElementById('leiLidas').value)||0 });
        salvarDados(); renderAll(); toast('Lei adicionada!','success'); fecharModal();
    });
}
function ajustarLei(id, delta){ const l = state.data.leis.find(x=>x.id===id); if(!l) return; l.lidas = Math.max(0, Math.min(l.totalPaginas, l.lidas+delta)); salvarDados(); renderAll(); }
function removerLei(id){ if(!confirm('Remover?')) return; state.data.leis = state.data.leis.filter(l=>l.id!==id); salvarDados(); renderAll(); }

function renderLinks(){
    const c = document.getElementById('linksContainer'); if(!c) return;
    if((state.data.categorias||[]).length === 0){ c.innerHTML = `<div class="empty-state"><i class="fas fa-link"></i><h3>Nenhuma categoria</h3><p>Crie categorias para organizar seus links.</p><button class="btn btn-primary" onclick="App.abrirAddCategoria()"><i class="fas fa-plus"></i> Criar Categoria</button></div>`; return; }
    c.innerHTML = state.data.categorias.map(cat => `<div class="section-block"><div class="section-header"><h2><i class="fas fa-folder-open"></i> ${escapeHtml(cat.nome)}</h2><div style="display:flex;gap:6px;"><button class="btn btn-sm btn-outline" onclick="App.abrirAddLink('${cat.id}')"><i class="fas fa-plus"></i></button><button class="btn btn-sm btn-danger" onclick="App.removerCategoria('${cat.id}')"><i class="fas fa-trash"></i></button></div></div>${cat.links.length === 0 ? '<p class="text-muted" style="font-size:.85rem;">Nenhum link.</p>' : `<div style="display:grid;grid-template-columns:repeat(auto-fill,minmax(200px,1fr));gap:10px;">${cat.links.map(l => `<div style="padding:10px 14px;background:var(--bg-body);border-radius:var(--radius-sm);border:1px solid var(--border-light);display:flex;justify-content:space-between;align-items:center;gap:8px;"><a href="${escapeHtml(l.url)}" target="_blank" rel="noopener" style="flex:1;overflow:hidden;text-overflow:ellipsis;white-space:nowrap;font-size:.85rem;font-weight:500;">${escapeHtml(l.nome)}</a><button class="btn btn-sm btn-danger" onclick="App.removerLink('${cat.id}','${l.id}')"><i class="fas fa-times"></i></button></div>`).join('')}</div>`}</div>`).join('');
}
function abrirAddCategoria(){
    abrirModal('Nova Categoria', `<div class="form-group"><label>Nome</label><input type="text" id="catNome"></div>`, () => {
        const n = document.getElementById('catNome').value.trim();
        if(!n){ toast('Informe o nome.','error'); return; }
        state.data.categorias.push({ id:gerarId(), nome:n, links:[] });
        salvarDados(); renderAll(); toast('Categoria criada!','success'); fecharModal();
    });
}
function abrirAddLink(catId){
    abrirModal('Adicionar Link', `<div class="form-group"><label>Nome</label><input type="text" id="lnNome"></div><div class="form-group"><label>URL</label><input type="url" id="lnUrl" placeholder="https://..."></div>`, () => {
        const nome = document.getElementById('lnNome').value.trim();
        const url = document.getElementById('lnUrl').value.trim();
        if(!nome || !url){ toast('Preencha tudo.','error'); return; }
        try{ new URL(url); }catch{ toast('URL inválida.','error'); return; }
        const cat = state.data.categorias.find(c=>c.id===catId);
        if(cat){ cat.links.push({ id:gerarId(), nome, url }); salvarDados(); renderAll(); toast('Link adicionado!','success'); fecharModal(); }
    });
}
function removerCategoria(id){ if(!confirm('Remover categoria e links?')) return; state.data.categorias = state.data.categorias.filter(c=>c.id!==id); salvarDados(); renderAll(); }
function removerLink(catId, linkId){ if(!confirm('Remover link?')) return; const cat = state.data.categorias.find(c=>c.id===catId); if(cat){ cat.links = cat.links.filter(l=>l.id!==linkId); salvarDados(); renderAll(); } }

function renderIA(){
    const c = document.getElementById('iaContainer'); if(!c) return;
    const ferramentas = [
        { nome:'ChatGPT', desc:'Assistente de IA.', url:'https://chatgpt.com/', icon:'fa-robot' },
        { nome:'DeepSeek', desc:'Raciocínio avançado.', url:'https://chat.deepseek.com/', icon:'fa-brain' },
        { nome:'Gemini', desc:'IA multimodal.', url:'https://gemini.google.com/app', icon:'fa-gem' },
        { nome:'NotebookLM', desc:'Documentos com IA.', url:'https://notebooklm.google.com/', icon:'fa-book-open' }
    ];
    c.innerHTML = ferramentas.map(f => `<div class="chart-card" style="cursor:pointer;" onclick="window.open('${f.url}','_blank')"><div style="text-align:center;padding:20px;"><i class="fas ${f.icon}" style="font-size:2.5rem;color:var(--accent);margin-bottom:12px;display:block;"></i><h3 style="font-size:1.05rem;font-weight:700;margin-bottom:6px;">${f.nome}</h3><p style="font-size:.82rem;color:var(--text-muted);margin-bottom:12px;">${f.desc}</p><button class="btn btn-sm btn-primary">Acessar</button></div></div>`).join('');
}

/* ===== BACKUP / CONFIG ===== */
function exportarBackup(){
    state.data.qg = state.qg;
    const blob = new Blob([JSON.stringify(state.data, null, 2)], {type:'application/json'});
    const url = URL.createObjectURL(blob);
    const a = document.createElement('a');
    a.href = url; a.download = `vulp-estudos-backup-${new Date().toISOString().slice(0,10)}.json`;
    document.body.appendChild(a); a.click(); document.body.removeChild(a); URL.revokeObjectURL(url);
    toast('Backup exportado!','success');
}
function importarBackup(file){
    const reader = new FileReader();
    reader.onload = e => {
        try{
            const imp = JSON.parse(e.target.result);
            if(!imp.usuario || !imp.disciplinas){ toast('Arquivo inválido.','error'); return; }
            if(!confirm('Substituir dados atuais?')) return;
            try{ localStorage.setItem('vulp_estudos_backup_antes_import', JSON.stringify(state.data)); }catch{}
            const def = getDefaultData();
            for(const k in def){ if(!(k in imp)) imp[k] = def[k]; }
            state.data = imp;
            state.qg = state.data.qg || getDefaultData().qg;
            const qgDef = getDefaultData().qg;
            for(const k in qgDef){ if(!(k in state.qg)) state.qg[k] = qgDef[k]; }
            if(!state.data.planejamento) state.data.planejamento = getDefaultData().planejamento;
            if(!Array.isArray(state.data.revisoes)) state.data.revisoes = [];
            salvarDados(); renderAll(); QG.render();
            toast('Backup restaurado!','success');
        }catch(err){ toast('Erro ao ler arquivo.','error'); }
    };
    reader.readAsText(file);
}
function limparTudo(){
    if(!confirm('⚠️ ATENÇÃO: Todos os dados serão removidos. Continuar?') || !confirm('Última confirmação?')) return;
    state.data = getDefaultData();
    state.data.disciplinas = migrarDadosLegados();
    state.qg = state.data.qg;
    salvarDados(); renderAll(); QG.render(); toast('Dados limpos.','info');
}

function renderConfiguracoes(){
    document.getElementById('cfgNome').value = state.data.usuario.nome || '';
    document.getElementById('cfgConcurso').value = state.data.usuario.concurso || '';
    document.getElementById('cfgDataProva').value = state.data.usuario.dataProva || '';
    document.getElementById('cfgMetaDiaria').value = state.data.metas?.diaria || 60;
    document.getElementById('cfgMetaSemanal').value = state.data.metas?.semanal || 420;
    document.getElementById('cfgMetaMensal').value = state.data.metas?.mensal || 1800;
    QG.renderAudioSettings();
    renderClassifConfig();
}
function renderClassifConfig(){
    const c = document.getElementById('classifConfigContainer'); if(!c) return;
    const classifs = state.data.classificacoes || getDefaultClassificacoes();
    c.innerHTML = classifs.map(cl => `<div style="display:grid;grid-template-columns:2fr 1fr 1fr;gap:8px;margin-bottom:8px;align-items:center;"><input type="text" value="${escapeHtml(cl.nome)}" data-cl-id="${cl.id}" data-cl-f="nome" style="padding:8px;background:var(--bg-body);border:1px solid var(--border-light);border-radius:6px;color:var(--text-primary);font-size:.85rem;"><input type="number" value="${cl.min}" min="0" max="100" step="0.1" data-cl-id="${cl.id}" data-cl-f="min" style="padding:8px;background:var(--bg-body);border:1px solid var(--border-light);border-radius:6px;color:var(--text-primary);font-size:.85rem;"><input type="number" value="${cl.max}" min="0" max="100" step="0.1" data-cl-id="${cl.id}" data-cl-f="max" style="padding:8px;background:var(--bg-body);border:1px solid var(--border-light);border-radius:6px;color:var(--text-primary);font-size:.85rem;"></div>`).join('');
}
function salvarConfig(){
    state.data.usuario.nome = document.getElementById('cfgNome').value.trim() || 'Estudante';
    state.data.usuario.concurso = document.getElementById('cfgConcurso').value.trim();
    state.data.usuario.dataProva = document.getElementById('cfgDataProva').value;
    salvarDados(); renderAll(); toast('Configurações salvas!','success');
}
function salvarMetas(){
    state.data.metas = { diaria: parseInt(document.getElementById('cfgMetaDiaria').value)||60, semanal: parseInt(document.getElementById('cfgMetaSemanal').value)||420, mensal: parseInt(document.getElementById('cfgMetaMensal').value)||1800 };
    salvarDados(); renderAll(); toast('Metas salvas!','success');
}
function salvarClassif(){
    const inputs = document.querySelectorAll('#classifConfigContainer input');
    const novo = {};
    inputs.forEach(inp => { const id = inp.dataset.clId; if(!novo[id]) novo[id] = {}; const f = inp.dataset.clF; novo[id][f] = f === 'nome' ? inp.value.trim() : parseFloat(inp.value); });
    state.data.classificacoes = Object.entries(novo).map(([id,v]) => ({id, ...v}));
    salvarDados(); renderAll(); toast('Classificações salvas!','success');
}
function restaurarClassif(){ if(!confirm('Restaurar classificações padrão?')) return; state.data.classificacoes = getDefaultClassificacoes(); salvarDados(); renderAll(); toast('Restaurado.','info'); }

function atualizarHeader(){
    const nome = state.data?.usuario?.nome || 'Estudante';
    const el = document.getElementById('userNameHeader'); if(el) el.textContent = nome;
    const av = document.getElementById('userAvatar'); if(av) av.textContent = nome.charAt(0).toUpperCase();
    const pr = document.getElementById('headerProgress');
    if(pr){ const seg = Calc.totalSegundos(state.data.sessoes||[]); pr.textContent = formatarHorasMinLong(seg) + ' estudadas'; }
    const streak = Calc.sequenciaAtual();
    const sb = document.getElementById('streakBadge'); const st = document.getElementById('streakText');
    if(sb && st){ if(streak>0){ sb.style.display='inline-flex'; st.textContent = streak; } else sb.style.display='none'; }
}

const TITULOS = { dashboard:'Dashboard', disciplinas:'Disciplinas', cronograma:'Cronograma', cronometro:'Cronômetro', qg:'QG das Questões', relatorios:'Relatórios', pdfs:'PDFs', leis:'Leis', links:'Links', ia:'Inteligência Artificial', backup:'Backup', configuracoes:'Configurações' };

function navigateTo(page){
    if(!page || page === state.paginaAtual || state.navegando) return;
    state.navegando = true;
    UltraLoader.show();
    setTimeout(() => {
        document.querySelectorAll('.nav-item, .bottom-nav-item').forEach(el => el.classList.toggle('active', el.dataset.page === page));
        document.querySelectorAll('.page').forEach(el => el.classList.remove('active'));
        const target = document.getElementById('page-'+page);
        if(target){ target.classList.add('active'); void target.offsetWidth; }
        window.scrollTo({top:0,behavior:'smooth'});
        document.getElementById('headerTitle').textContent = TITULOS[page] || 'VULP+ Estudos';
        document.getElementById('sidebar')?.classList.remove('open');
        document.getElementById('sidebarBackdrop')?.classList.remove('show');
        state.paginaAtual = page;
        switch(page){
            case 'dashboard': renderDashboard(); break;
            case 'disciplinas': renderDisciplinas(); break;
            case 'cronograma': if(state.cronTab === 'agenda') Grade.render(); else Ciclo.render(); break;
            case 'cronometro': renderCronometroSelects(); renderHistoricoSessoes(); break;
            case 'qg': QG.render(); break;
            case 'relatorios': renderRelatorios(); break;
            case 'pdfs': renderPdfs(); break;
            case 'leis': renderLeis(); break;
            case 'links': renderLinks(); break;
            case 'ia': renderIA(); break;
            case 'configuracoes': renderConfiguracoes(); break;
        }
        UltraLoader.hide();
        state.navegando = false;
    }, 100);
}

function renderAll(){
    atualizarHeader();
    switch(state.paginaAtual){
        case 'dashboard': renderDashboard(); break;
        case 'disciplinas': renderDisciplinas(); break;
        case 'cronograma': if(state.cronTab === 'agenda') Grade.render(); else Ciclo.render(); break;
        case 'cronometro': renderCronometroSelects(); renderHistoricoSessoes(); break;
        case 'qg': QG.render(); break;
        case 'relatorios': renderRelatorios(); break;
        case 'pdfs': renderPdfs(); break;
        case 'leis': renderLeis(); break;
        case 'links': renderLinks(); break;
    }
}

/* ============================================================
   INTEGRAÇÃO LANDING ↔ APP
   ============================================================ */
function showLanding(){
    document.body.classList.add('landing-mode');
    document.getElementById('landingPage').style.display = 'block';
    document.getElementById('appContainer').style.display = 'none';
    document.getElementById('loginOverlay').classList.add('hidden');
    document.getElementById('welcomeOverlay').classList.add('hidden');
}

function showApp(){
    document.body.classList.remove('landing-mode');
    document.getElementById('landingPage').style.display = 'none';
    document.getElementById('loginOverlay').classList.add('hidden');
    document.getElementById('appContainer').style.display = 'flex';
    state.paginaAtual = 'dashboard';
    document.querySelectorAll('.nav-item, .bottom-nav-item').forEach(el => el.classList.toggle('active', el.dataset.page === 'dashboard'));
    document.querySelectorAll('.page').forEach(el => el.classList.remove('active'));
    document.getElementById('page-dashboard').classList.add('active');
    document.getElementById('headerTitle').textContent = 'Dashboard';
    renderDashboard();
    setTimeout(() => Charts.init(), 100);
    setTimeout(() => QG.renderAllCharts(), 150);
    setTimeout(() => syncSidebarState(), 150);
}

function openAuth(mode){
    if (Auth.isLoggedIn()){
        showApp();
        return;
    }
    const loginOverlay = document.getElementById('loginOverlay');
    loginOverlay.classList.remove('hidden');
    const isLogin = mode !== 'register';
    document.querySelectorAll('.login-tab').forEach(t => t.classList.toggle('active', t.dataset.tab === (isLogin ? 'login' : 'register')));
    document.getElementById('loginForm').style.display = isLogin ? '' : 'none';
    document.getElementById('registerForm').style.display = isLogin ? 'none' : '';
    document.getElementById('loginError').classList.remove('show');
    document.getElementById('registerError').classList.remove('show');
    setTimeout(() => { (isLogin ? document.getElementById('loginUser') : document.getElementById('regName'))?.focus(); }, 100);
}

function closeAuth(){ document.getElementById('loginOverlay').classList.add('hidden'); }

function bindLandingEvents(){
    // Botões de auth (topo, hero, planos, CTA, footer)
    document.querySelectorAll('#landingPage [data-auth]').forEach(btn => {
        btn.addEventListener('click', (e) => { e.preventDefault(); openAuth(btn.dataset.auth); });
    });

    // Header scroll
    const header = document.getElementById('lpHeader');
    if(header){
        let ticking = false;
        window.addEventListener('scroll', () => {
            if (!ticking){
                window.requestAnimationFrame(() => { header.classList.toggle('scrolled', window.scrollY > 20); ticking = false; });
                ticking = true;
            }
        });
    }

    // Hamburger mobile
    const hamburger = document.getElementById('lpHamburger');
    const mobileMenu = document.getElementById('lpMobileMenu');
    if (hamburger && mobileMenu){
        hamburger.onclick = () => {
            const open = mobileMenu.classList.toggle('open');
            hamburger.innerHTML = open ? '<i class="fas fa-times"></i>' : '<i class="fas fa-bars"></i>';
            document.body.style.overflow = open ? 'hidden' : '';
        };
        mobileMenu.querySelectorAll('a').forEach(a => {
            a.addEventListener('click', () => {
                mobileMenu.classList.remove('open');
                hamburger.innerHTML = '<i class="fas fa-bars"></i>';
                document.body.style.overflow = '';
            });
        });
        mobileMenu.querySelectorAll('[data-auth]').forEach(btn => {
            btn.addEventListener('click', () => {
                mobileMenu.classList.remove('open');
                hamburger.innerHTML = '<i class="fas fa-bars"></i>';
                document.body.style.overflow = '';
            });
        });
    }

    // Smooth scroll
    document.querySelectorAll('#landingPage a[href^="#"]').forEach(a => {
        a.addEventListener('click', (e) => {
            const href = a.getAttribute('href');
            if (!href || href === '#' || href.startsWith('#termos') || href.startsWith('#privacidade')) return;
            const target = document.querySelector(href);
            if (!target) return;
            e.preventDefault();
            const offset = 88;
            const top = target.getBoundingClientRect().top + window.scrollY - offset;
            window.scrollTo({ top, behavior: 'smooth' });
        });
    });

    // FAQ
    document.querySelectorAll('#landingPage .lp-faq-item').forEach(item => {
        const q = item.querySelector('.lp-faq-q');
        const a = item.querySelector('.lp-faq-a');
        if (!q || !a) return;
        q.addEventListener('click', () => {
            const isOpen = item.classList.contains('open');
            document.querySelectorAll('#landingPage .lp-faq-item.open').forEach(other => {
                other.classList.remove('open');
                const oa = other.querySelector('.lp-faq-a'); if(oa) oa.style.maxHeight = null;
            });
            if (!isOpen){ item.classList.add('open'); a.style.maxHeight = a.scrollHeight + 'px'; }
        });
    });

    // Reveal on scroll
    if ('IntersectionObserver' in window){
        const io = new IntersectionObserver((entries) => {
            entries.forEach(entry => { if (entry.isIntersecting){ entry.target.classList.add('visible'); io.unobserve(entry.target); } });
        }, { threshold: 0.12, rootMargin: '0px 0px -60px 0px' });
        document.querySelectorAll('#landingPage .lp-reveal').forEach(el => io.observe(el));
    } else {
        document.querySelectorAll('#landingPage .lp-reveal').forEach(el => el.classList.add('visible'));
    }

    const yearEl = document.getElementById('lpYear');
    if(yearEl) yearEl.textContent = new Date().getFullYear();
}

/* ===== SIDEBAR — nova arquitetura ===== */
function isMobileViewport(){ return window.innerWidth <= 1024; }

function syncSidebarState(){
    const sidebar = document.getElementById('sidebar');
    const backdrop = document.getElementById('sidebarBackdrop');
    if (!sidebar) return;
    if (isMobileViewport()){
        // mobile: collapsed nunca aplica; usa .open
        document.body.classList.remove('sidebar-collapsed');
        sidebar.classList.remove('open');
        backdrop?.classList.remove('show');
    } else {
        // desktop: aplica preferência salva
        const collapsed = (localStorage.getItem(SIDEBAR_KEY) === '1');
        document.body.classList.toggle('sidebar-collapsed', collapsed);
        sidebar.classList.remove('open');
        backdrop?.classList.remove('show');
    }
}

function resizeChartsAfterTransition(){
    setTimeout(() => {
        try{
            Object.values(Charts.instances || {}).forEach(ch => { try{ ch.resize(); }catch(e){} });
            if (window._qgPieChart) try{ window._qgPieChart.resize(); }catch(e){}
            if (window._qgSessChart) try{ window._qgSessChart.resize(); }catch(e){}
            if (window._qgEvolChart) try{ window._qgEvolChart.resize(); }catch(e){}
            if (Ciclo && Ciclo.chartInstance) try{ Ciclo.chartInstance.resize(); }catch(e){}
        }catch(e){ /* silent */ }
    }, 350);
}

function bindSidebarCollapse(){
    const sidebar = document.getElementById('sidebar');
    const backdrop = document.getElementById('sidebarBackdrop');
    const btnCollapse = document.getElementById('sidebarCollapseBtn');
    const btnHamburger = document.getElementById('hamburgerBtn');
    if (!sidebar) return;

    // Cria backdrop se não existir
    if (!backdrop){
        const bd = document.createElement('div');
        bd.id = 'sidebarBackdrop';
        bd.className = 'sidebar-backdrop';
        document.body.appendChild(bd);
    }
    const bd = document.getElementById('sidebarBackdrop');

    const openMobileSidebar = () => {
        sidebar.classList.add('open');
        bd.classList.add('show');
        document.body.style.overflow = 'hidden';
    };
    const closeMobileSidebar = () => {
        sidebar.classList.remove('open');
        bd.classList.remove('show');
        document.body.style.overflow = '';
    };

    // Botão dentro da sidebar (chevron) — só desktop
    if (btnCollapse){
        btnCollapse.onclick = () => {
            if (isMobileViewport()){ closeMobileSidebar(); return; }
            document.body.classList.add('sidebar-collapsed');
            try{ localStorage.setItem(SIDEBAR_KEY, '1'); }catch(e){}
            resizeChartsAfterTransition();
        };
    }

    // Botão hambúrguer do header
    if (btnHamburger){
        btnHamburger.onclick = () => {
            if (isMobileViewport()){
                if (sidebar.classList.contains('open')) closeMobileSidebar();
                else openMobileSidebar();
            } else {
                // desktop: alterna estado
                const isCollapsed = document.body.classList.contains('sidebar-collapsed');
                if (isCollapsed){
                    document.body.classList.remove('sidebar-collapsed');
                    try{ localStorage.setItem(SIDEBAR_KEY, '0'); }catch(e){}
                } else {
                    document.body.classList.add('sidebar-collapsed');
                    try{ localStorage.setItem(SIDEBAR_KEY, '1'); }catch(e){}
                }
                resizeChartsAfterTransition();
            }
        };
    }

    // Backdrop click → fecha mobile
    bd.onclick = () => { if (isMobileViewport()) closeMobileSidebar(); };

    // Clique fora (desktop seguro, mobile extra)
    document.addEventListener('click', (e) => {
        if (!isMobileViewport()) return;
        if (!sidebar.classList.contains('open')) return;
        if (sidebar.contains(e.target)) return;
        if (btnHamburger && btnHamburger.contains(e.target)) return;
        closeMobileSidebar();
    });

    // Nav item em mobile fecha o menu
    document.querySelectorAll('.nav-item').forEach(item => {
        item.addEventListener('click', () => { if (isMobileViewport()) closeMobileSidebar(); });
    });

    // Restaura preferência no início
    syncSidebarState();

    // Sincroniza em resize
    let prevMobile = isMobileViewport();
    window.addEventListener('resize', () => {
        const nowMobile = isMobileViewport();
        if (prevMobile !== nowMobile){
            prevMobile = nowMobile;
            syncSidebarState();
        } else if (nowMobile){
            // ao redimensionar em mobile mantém fechado se estava aberto
            if (!sidebar.classList.contains('open')){ bd.classList.remove('show'); document.body.style.overflow = ''; }
        }
    });
}

/* ===== LOGIN BINDINGS ===== */
function bindLogin(){
    document.querySelectorAll('.login-tab').forEach(tab => {
        tab.onclick = () => {
            document.querySelectorAll('.login-tab').forEach(t => t.classList.remove('active'));
            tab.classList.add('active');
            const isLogin = tab.dataset.tab === 'login';
            document.getElementById('loginForm').style.display = isLogin ? '' : 'none';
            document.getElementById('registerForm').style.display = isLogin ? 'none' : '';
        };
    });

    const form = document.getElementById('loginForm');
    const err = document.getElementById('loginError');
    const pass = document.getElementById('loginPass');
    const user = document.getElementById('loginUser');
    const toggle = document.getElementById('togglePass');
    toggle.onclick = () => {
        const isPass = pass.type === 'password';
        pass.type = isPass ? 'text' : 'password';
        toggle.innerHTML = isPass ? '<i class="fas fa-eye-slash"></i>' : '<i class="fas fa-eye"></i>';
        pass.focus();
    };
    [user, pass].forEach(el => el.addEventListener('input', () => { err.classList.remove('show'); err.textContent = ''; }));
    form.onsubmit = async (ev) => {
        ev.preventDefault();
        err.classList.remove('show');
        const btn = document.getElementById('btnLoginSubmit');
        btn.disabled = true;
        btn.innerHTML = '<i class="fas fa-circle-notch fa-spin"></i><span>Entrando...</span>';
        const result = await Auth.login(user.value, pass.value);
        if (!result.ok){
            err.textContent = result.msg; err.classList.add('show');
            btn.disabled = false;
            btn.innerHTML = '<span>Entrar</span><i class="fas fa-arrow-right-to-bracket"></i>';
            pass.value = '';
            return;
        }
        await entrarNoApp();
    };

    const rForm = document.getElementById('registerForm');
    const rErr = document.getElementById('registerError');
    rForm.onsubmit = async (ev) => {
        ev.preventDefault();
        rErr.classList.remove('show');
        const btn = document.getElementById('btnRegisterSubmit');
        btn.disabled = true;
        btn.innerHTML = '<i class="fas fa-circle-notch fa-spin"></i><span>Criando...</span>';
        const result = await Auth.register({ name: document.getElementById('regName').value, email: document.getElementById('regEmail').value, password: document.getElementById('regPass').value, passwordConfirm: document.getElementById('regPassConfirm').value });
        if (!result.ok){
            rErr.textContent = result.msg; rErr.classList.add('show');
            btn.disabled = false;
            btn.innerHTML = '<span>Criar minha conta</span><i class="fas fa-user-plus"></i>';
            return;
        }
        await entrarNoApp();
    };

    document.getElementById('btnForgotPass').onclick = async () => {
        const email = prompt('Digite o e-mail cadastrado:');
        if (!email) return;
        const res = await Auth.recover(email);
        toast(res.msg, res.ok ? 'success' : 'error');
    };

    document.getElementById('btnBackToLanding').onclick = () => closeAuth();

    document.getElementById('btnSkipLogin').onclick = async () => {
        let guests = Auth._users().filter(u => u.guest);
        let guest = guests[0];
        if (!guest){
            const salt = Auth._salt();
            const passwordHash = await Auth._hash('guest', salt);
            guest = { id:'guest_' + Date.now().toString(36), name:'Convidado', email:'convidado@local', salt, passwordHash, guest:true };
            const all = Auth._users(); all.push(guest); Auth._saveUsers(all);
        }
        Auth._persistSession(guest);
        await entrarNoApp();
    };
}

async function entrarNoApp(){
    UltraLoader.show('Preparando sua jornada');
    await new Promise(r => setTimeout(r, 900));
    state.data = carregarDados();
    QG.ensure(); Ciclo.ensure(); Grade.ensure();
    state.qg = state.data.qg;
    QGAudio.init();
    showApp();
    document.getElementById('welcomeOverlay').classList.remove('hidden');
    document.getElementById('welcomeBtn').onclick = () => document.getElementById('welcomeOverlay').classList.add('hidden');
    UltraLoader.hide();
}

async function logout(){
    await Auth.logout();
    zerarCronometro();
    state.data = getDefaultData();
    QG.ensure(); Ciclo.ensure(); Grade.ensure();
    state.qg = state.data.qg;
    showLanding();
    document.getElementById('loginPass').value = '';
    document.getElementById('loginError').classList.remove('show');
    document.getElementById('loginUser').value = '';
    toast('Sessão encerrada.', 'info');
}

/* ===== AJUDA ===== */
const HELP_TUTORIAIS = {
    dashboard: { titulo:'Dashboard', icone:'fa-chart-pie', tag:'iniciante', resumo:'Painel principal com indicadores, radar de disciplinas e programação do dia.', passos:['Acesse pelo menu.','Use o filtro temporal no topo.','Ajuste filtros nos gráficos.'], dicas:['Mantenha a sequência.'] },
    disciplinas: { titulo:'Disciplinas', icone:'fa-book-open', tag:'iniciante', resumo:'Cadastre matérias e assuntos.', passos:['Nova Disciplina.','Expanda e adicione assuntos.'], dicas:['Use ordem do edital.'] },
    cronograma: { titulo:'Cronograma', icone:'fa-calendar-plus', tag:'iniciante', resumo:'Ciclos + Grade Inteligente.', passos:['Escolha automático ou manual.','Arraste blocos entre dias.'], dicas:['Use Modo Foco a partir do bloco.'] },
    cronometro: { titulo:'Cronômetro', icone:'fa-stopwatch', tag:'iniciante', resumo:'Registre o tempo real.', passos:['Selecione disciplina.','Iniciar.','Finalize para registrar.'], dicas:['Finalize sempre.'] },
    qg: { titulo:'QG das Questões', icone:'fa-flag', tag:'iniciante', resumo:'Treine questões com gamificação.', passos:['Vincule disciplina.','Cole questões ou PDF.','Responda.'], dicas:['Use o Gerador de Prompt.'] },
    relatorios: { titulo:'Relatórios', icone:'fa-file-lines', tag:'iniciante', resumo:'Resumos consolidados.', passos:['Abra Relatórios.','Exporte CSV.'], dicas:['Compare mensalmente.'] },
    backup: { titulo:'Backup', icone:'fa-database', tag:'iniciante', resumo:'Proteja seus dados.', passos:['Exporte semanalmente.'], dicas:['Guarde em nuvem.'] },
    configuracoes: { titulo:'Configurações', icone:'fa-sliders', tag:'iniciante', resumo:'Perfil, metas e áudio.', passos:['Edite perfil.','Defina metas.'], dicas:['Metas realistas.'] }
};
function renderHelpGrid(filter){
    const grid = document.getElementById('helpGrid'); if(!grid) return;
    const termo = (filter || '').toLowerCase().trim();
    const entries = Object.entries(HELP_TUTORIAIS).filter(([key,t]) => !termo || t.titulo.toLowerCase().includes(termo) || t.resumo.toLowerCase().includes(termo) || key.includes(termo));
    if(entries.length === 0){ grid.innerHTML = `<p class="text-muted" style="grid-column:1/-1;text-align:center;padding:30px;">Nenhum tutorial para "${escapeHtml(filter)}".</p>`; return; }
    grid.innerHTML = entries.map(([key,t]) => `<div class="help-card" data-help-key="${key}"><div class="help-card-icon"><i class="fas ${t.icone}"></i></div><h3>${escapeHtml(t.titulo)} <span class="help-tag iniciante">${t.tag}</span></h3><p>${escapeHtml(t.resumo)}</p></div>`).join('');
    grid.querySelectorAll('.help-card').forEach(card => { card.onclick = () => abrirTutorial(card.dataset.helpKey); });
}
function abrirTutorial(key){
    const t = HELP_TUTORIAIS[key]; if(!t) return;
    document.getElementById('helpGrid').style.display = 'none';
    const detail = document.getElementById('helpDetail');
    detail.classList.add('active');
    detail.innerHTML = `<button class="help-back" id="helpBackBtn"><i class="fas fa-arrow-left"></i> Voltar</button><h2><i class="fas ${t.icone}"></i> ${escapeHtml(t.titulo)}</h2><p class="help-desc">${escapeHtml(t.resumo)}</p><div class="help-section"><h3><i class="fas fa-list-ol"></i> Passo a passo</h3><ol>${t.passos.map(p=>`<li>${p}</li>`).join('')}</ol></div><div class="help-section"><h3><i class="fas fa-lightbulb"></i> Dicas</h3><ul>${t.dicas.map(d=>`<li>${d}</li>`).join('')}</ul></div>`;
    document.getElementById('helpBackBtn').onclick = voltarListaAjuda;
}
function voltarListaAjuda(){ document.getElementById('helpDetail').classList.remove('active'); document.getElementById('helpGrid').style.display = ''; }
function abrirCentralAjuda(){ document.getElementById('helpOverlay').classList.add('open'); document.getElementById('helpSearch').value=''; renderHelpGrid(''); voltarListaAjuda(); }
function fecharCentralAjuda(){ document.getElementById('helpOverlay').classList.remove('open'); }
function bindAjuda(){
    document.getElementById('helpButton').onclick = abrirCentralAjuda;
    document.getElementById('helpClose').onclick = fecharCentralAjuda;
    document.getElementById('helpOverlay').addEventListener('click', e => { if(e.target === e.currentTarget) fecharCentralAjuda(); });
    document.getElementById('helpSearch').addEventListener('input', e => { renderHelpGrid(e.target.value); voltarListaAjuda(); });
    renderHelpGrid('');
}

/* ===== EVENTOS GLOBAIS ===== */
function bindEventos(){
    document.querySelectorAll('.nav-item, .bottom-nav-item').forEach(el => {
        el.onclick = (e) => { e.preventDefault(); navigateTo(el.dataset.page); };
    });
    document.getElementById('themeToggle').onclick = toggleTema;
    document.getElementById('btnLogout').onclick = () => { if(confirm('Sair?')) logout(); };

    document.getElementById('btnExpandirTudo').onclick = expandirTudo;
    document.getElementById('btnRecolherTudo').onclick = recolherTudo;
    document.getElementById('btnNovaDisciplina').onclick = abrirNovaDisciplina;
    ['filtroClassif','filtroOrdem','filtroBusca'].forEach(id => { const el = document.getElementById(id); if(el) el.addEventListener('input', renderDisciplinas); });

    document.querySelectorAll('.cron-tab[data-cron-tab]').forEach(tab => {
        tab.onclick = () => {
            document.querySelectorAll('.cron-tab[data-cron-tab]').forEach(t => t.classList.remove('active'));
            tab.classList.add('active');
            const view = tab.dataset.cronTab;
            state.cronTab = view;
            if(view === 'ciclos'){ document.getElementById('cronCiclosView').style.display = ''; document.getElementById('cronAgendaView').style.display = 'none'; Ciclo.render(); }
            else { document.getElementById('cronCiclosView').style.display = 'none'; document.getElementById('cronAgendaView').style.display = ''; Grade.render(); }
        };
    });

    document.getElementById('gradeNavPrev').onclick = () => Grade.irSemanaAnterior();
    document.getElementById('gradeNavNext').onclick = () => Grade.irSemanaProxima();
    document.getElementById('gradeNavHoje').onclick = () => Grade.irHoje();
    document.querySelectorAll('[data-grade-view]').forEach(b => { b.onclick = () => Grade.setView(b.dataset.gradeView); });
    document.getElementById('gradeFilterPlanejamento').onchange = e => { Grade.filtros.planejamento = e.target.checked; Grade.render(); };
    document.getElementById('gradeFilterRevisoes').onchange = e => { Grade.filtros.revisoes = e.target.checked; Grade.render(); };
    document.getElementById('gradeFilterHistorico').onchange = e => { Grade.filtros.historico = e.target.checked; Grade.render(); };
    document.getElementById('gradePlanejarVULP').onclick = () => Grade.abrirPlanejarVULP();
    document.getElementById('gradeCentralRevisoes').onclick = () => Revisoes.abrirCentral();
    document.getElementById('gradeNovaAtividade').onclick = () => abrirNovaAtividade();

    document.querySelectorAll('[data-rev-tab]').forEach(t => {
        t.onclick = () => {
            document.querySelectorAll('[data-rev-tab]').forEach(x => x.classList.remove('active'));
            t.classList.add('active');
            Revisoes._tabAtiva = t.dataset.revTab;
            Revisoes.render();
        };
    });
    document.getElementById('revisoesModalClose').onclick = () => document.getElementById('revisoesModal').classList.remove('open');
    document.getElementById('revisoesModalClose2').onclick = () => document.getElementById('revisoesModal').classList.remove('open');

    document.querySelectorAll('#globalFilter [data-range]').forEach(btn => {
        btn.onclick = () => {
            document.querySelectorAll('#globalFilter [data-range]').forEach(b => b.classList.remove('active'));
            btn.classList.add('active');
            const r = btn.dataset.range;
            if(r === 'custom'){ document.getElementById('customRange').classList.add('show'); return; }
            document.getElementById('customRange').classList.remove('show');
            Charts.applyGlobalFilter(r);
        };
    });
    document.getElementById('customRangeAplicar').onclick = () => {
        const ini = document.getElementById('customRangeIni').value;
        const fim = document.getElementById('customRangeFim').value;
        if(!ini || !fim) return toast('Informe as datas.','error');
        Charts.applyCustomRange(ini, fim);
    };

    document.getElementById('cronometroDisciplinaSelect').onchange = atualizarAssuntosCron;
    document.getElementById('cronStartBtn').onclick = iniciarCronometro;
    document.getElementById('cronPauseBtn').onclick = pausarCronometro;
    document.getElementById('cronResumeBtn').onclick = continuarCronometro;
    document.getElementById('cronStopBtn').onclick = finalizarCronometro;
    document.getElementById('cronResetBtn').onclick = zerarCronometro;

    document.getElementById('abrirFocoBtn').onclick = () => {
        if(!state.cronometro.disciplinaId && !state.cronometro.ativo){ toast('Selecione disciplina primeiro.','error'); return; }
        document.getElementById('focoOverlay').classList.add('open');
        const d = state.data.disciplinas.find(x=>x.id===state.cronometro.disciplinaId);
        const a = d?.assuntos.find(x=>x.id===state.cronometro.assuntoId);
        document.getElementById('focoDisciplina').textContent = d ? d.nome : 'Estudando';
        document.getElementById('focoAssunto').textContent = a ? a.nome : '';
        atualizarFocoBtns();
    };
    document.getElementById('focoSairBtn').onclick = () => document.getElementById('focoOverlay').classList.remove('open');
    document.getElementById('focoStartBtn').onclick = () => { iniciarCronometro(); atualizarFocoBtns(); };
    document.getElementById('focoPauseBtn').onclick = () => { pausarCronometro(); atualizarFocoBtns(); };
    document.getElementById('focoResumeBtn').onclick = () => { continuarCronometro(); atualizarFocoBtns(); };
    document.getElementById('focoStopBtn').onclick = () => { finalizarCronometro(); atualizarFocoBtns(); };
    document.getElementById('focoResetBtn').onclick = () => { zerarCronometro(); atualizarFocoBtns(); };

    QG.ensure();
    document.getElementById('qgImportarTexto').onclick = () => QG.importarTexto();
    document.getElementById('qgExemploBtn').onclick = () => QG.importarExemplo();
    document.getElementById('qgPdfUpload').onchange = (e) => QG.importarPDF(e);
    document.getElementById('qgGerarPrompt').onclick = () => QG.gerarPrompt();
    document.getElementById('qgCopiarPrompt').onclick = () => QG.copiarPrompt();
    document.getElementById('qgHistBtn').onclick = () => QG.mostrarHistorico();
    document.getElementById('qgFecharHist').onclick = () => { document.getElementById('qgSessionHistory').style.display='none'; };
    document.getElementById('qgNovaSessaoBtn').onclick = () => {
        if(state.qg.questoes.length > 0 && state.qg.questoes.some(q => q.respostaUsuario != null)){
            if(!confirm('Criar nova sessão? A atual será salva.')) return;
        }
        QG.iniciarSessao();
    };
    document.getElementById('qgLimparBtn').onclick = () => QG.limparTudo();
    document.getElementById('qgSoundBtn').onclick = () => QG.abrirSoundModal();
    document.querySelectorAll('[data-close-qgsound]').forEach(b => b.addEventListener('click', () => document.getElementById('qgSoundModal').classList.remove('open')));
    document.getElementById('qgSoundModal')?.addEventListener('click', e => { if(e.target.id === 'qgSoundModal') e.currentTarget.classList.remove('open'); });
    document.getElementById('qgPromptDisc')?.addEventListener('change', () => QG._onPromptDiscChange());
    document.getElementById('qgImportDisc')?.addEventListener('change', () => QG._onImportDiscChange());

    document.getElementById('qgSlideModeBtn').onclick = () => QG.abrirSlide();
    document.getElementById('qgSlideCloseBtn').onclick = () => QG.fecharSlide();
    document.getElementById('qgSlidePrevBtn').onclick = () => QG.slidePrev();
    document.getElementById('qgSlideNextBtn').onclick = () => QG.slideNext();
    document.getElementById('qgSlideZoomIn').onclick = () => QG.slideZoom(0.1);
    document.getElementById('qgSlideZoomOut').onclick = () => QG.slideZoom(-0.1);
    document.getElementById('qgSlideZoomReset').onclick = () => QG.slideZoomReset();
    document.getElementById('qgSlideOverlay')?.addEventListener('click', e => { if(e.target.id === 'qgSlideOverlay') QG.fecharSlide(); });
    document.addEventListener('keydown', e => {
        if(!state.qgSlide.active) return;
        if(e.key === 'ArrowLeft') QG.slidePrev();
        if(e.key === 'ArrowRight') QG.slideNext();
        if(e.key === 'Escape') QG.fecharSlide();
    });

    document.getElementById('qgCommentModalClose').onclick = () => document.getElementById('qgCommentModal').classList.remove('open');
    document.getElementById('qgCommentModalClose2').onclick = () => document.getElementById('qgCommentModal').classList.remove('open');

    document.getElementById('btnPrintRelatorios').onclick = () => window.print();
    document.getElementById('btnAddPdf').onclick = abrirAddPdf;
    document.getElementById('btnAddLei').onclick = abrirAddLei;
    document.getElementById('btnAddCategoria').onclick = abrirAddCategoria;
    document.getElementById('btnAddLink').onclick = () => { if((state.data.categorias||[]).length===0){ toast('Crie uma categoria.','error'); return; } abrirAddLink(state.data.categorias[0].id); };

    document.getElementById('btnExportBackup').onclick = exportarBackup;
    document.getElementById('btnImportBackup').onclick = () => document.getElementById('importFile').click();
    document.getElementById('importFile').onchange = e => { if(e.target.files[0]) importarBackup(e.target.files[0]); e.target.value=''; };
    document.getElementById('btnLimparTudo').onclick = limparTudo;

    document.getElementById('btnSalvarConfig').onclick = salvarConfig;
    document.getElementById('btnSalvarMetas').onclick = salvarMetas;
    document.getElementById('btnSalvarClassif').onclick = salvarClassif;
    document.getElementById('btnRestaurarClassif').onclick = restaurarClassif;

    // Modais genéricos
    document.getElementById('modalOverlay').addEventListener('click', e => { if(e.target === e.currentTarget) fecharModal(); });
    document.getElementById('modalClose').addEventListener('click', fecharModal);
}

/* ===== App API global ===== */
window.App = {
    toggleDisciplina, abrirRegistrarQuestoes, abrirNovoAssunto, editarDisciplina, editarAssunto,
    removerDisciplina, removerAssunto, abrirHistorico, excluirLancamento,
    abrirAddPdf, ajustarPdf, removerPdf,
    abrirAddLei, ajustarLei, removerLei,
    abrirAddCategoria, abrirAddLink, removerCategoria, removerLink,
    excluirSessao, exportCSV, navigateTo, abrirCentralAjuda,
    fecharModal,
    Ciclo, Grade, Revisoes, QG, Charts
};

/* ===== INIT ===== */
function init(){
    aplicarTemaSalvo();

    if (SUPABASE_CONFIG.enabled && window.supabase){
        try{ window._supabase = window.supabase.createClient(SUPABASE_CONFIG.url, SUPABASE_CONFIG.anonKey); }
        catch(e){ console.warn('Supabase init falhou', e); }
    }

    VulpCache.init();
    bindLandingEvents();
    const hasSession = Auth._loadSession();

    state.data = carregarDados();
    QG.ensure(); Ciclo.ensure(); Grade.ensure();
    state.qg = state.data.qg;
    QGAudio.init();
    salvarDados();

    if (hasSession && Auth.isLoggedIn()){
        // Entra direto na plataforma
        document.body.classList.remove('landing-mode');
        document.getElementById('landingPage').style.display = 'none';
        document.getElementById('loginOverlay').classList.add('hidden');
        document.getElementById('appContainer').style.display = 'flex';
        state.paginaAtual = 'dashboard';
        document.querySelectorAll('.nav-item, .bottom-nav-item').forEach(el => el.classList.toggle('active', el.dataset.page === 'dashboard'));
        document.querySelectorAll('.page').forEach(el => el.classList.remove('active'));
        document.getElementById('page-dashboard').classList.add('active');
        document.getElementById('headerTitle').textContent = 'Dashboard';
        setTimeout(() => { renderDashboard(); Charts.init(); QG.renderAllCharts(); }, 200);
    } else {
        showLanding();
    }

    setTimeout(() => document.getElementById('splashOverlay').classList.add('hidden'), 1200);
    bindLogin();
    bindEventos();
    bindAjuda();
    bindSidebarCollapse();
    document.getElementById('loginYear').textContent = new Date().getFullYear();
    if (typeof Chart !== 'undefined') setTimeout(() => { Charts.init(); QG.renderAllCharts(); }, 300);
}

if(document.readyState === 'loading') document.addEventListener('DOMContentLoaded', init);
else init();

})();
</script>
