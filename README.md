<!DOCTYPE html>
<html lang="fa" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>توضیح درباره لینکدونی</title>
    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.0/dist/css/bootstrap.min.css" rel="stylesheet">
    <link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/bootstrap-icons@1.10.5/font/bootstrap-icons.css">
    <style>
        :root {
            --primary-color: #3498db;
            --secondary-color: #2980b9;
            --accent-color: #e74c3c;
            --light-bg: #f8f9fa;
            --dark-text: #2c3e50;
        }
        
        body {
            font-family: 'Vazir', 'Tanha', 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background: linear-gradient(135deg, #f5f7fa 0%, #c3cfe2 100%);
            color: var(--dark-text);
            line-height: 1.6;
            padding: 0;
            margin: 0;
        }
        
        .header {
            background: linear-gradient(135deg, var(--primary-color) 0%, var(--secondary-color) 100%);
            color: white;
            padding: 2rem 0;
            text-align: center;
            margin-bottom: 2rem;
            box-shadow: 0 4px 12px rgba(0,0,0,0.1);
        }
        
        .header h1 {
            font-weight: 700;
            font-size: 2.5rem;
            margin-bottom: 0.5rem;
        }
        
        .header p {
            font-size: 1.2rem;
            opacity: 0.9;
        }
        
        .container {
            max-width: 1200px;
            margin: 0 auto;
            padding: 0 15px;
        }
        
        .section {
            background: white;
            border-radius: 12px;
            padding: 2rem;
            margin-bottom: 2rem;
            box-shadow: 0 5px 15px rgba(0,0,0,0.08);
            transition: transform 0.3s ease;
        }
        
        .section:hover {
            transform: translateY(-5px);
        }
        
        .section-title {
            color: var(--primary-color);
            border-bottom: 2px solid var(--primary-color);
            padding-bottom: 0.5rem;
            margin-bottom: 1.5rem;
            font-weight: 700;
            display: flex;
            align-items: center;
        }
        
        .section-title i {
            margin-left: 10px;
            font-size: 1.5rem;
        }
        
        .feature-box {
            text-align: center;
            padding: 1.5rem;
            border-radius: 10px;
            background: var(--light-bg);
            margin-bottom: 1.5rem;
            height: 100%;
            transition: all 0.3s ease;
        }
        
        .feature-box:hover {
            background: linear-gradient(135deg, var(--primary-color) 0%, var(--secondary-color) 100%);
            color: white;
            transform: scale(1.03);
        }
        
        .feature-icon {
            font-size: 2.5rem;
            color: var(--primary-color);
            margin-bottom: 1rem;
        }
        
        .feature-box:hover .feature-icon {
            color: white;
        }
        
        .feature-box h4 {
            font-weight: 600;
            margin-bottom: 0.5rem;
        }
        
        .usage-box {
            padding: 1.5rem;
            border-right: 4px solid var(--primary-color);
            background: var(--light-bg);
            margin-bottom: 1.5rem;
            border-radius: 8px;
        }
        
        .usage-number {
            display: inline-block;
            width: 35px;
            height: 35px;
            background: var(--primary-color);
            color: white;
            border-radius: 50%;
            text-align: center;
            line-height: 35px;
            margin-left: 10px;
            font-weight: bold;
        }
        
        .screenshot {
            border-radius: 10px;
            overflow: hidden;
            box-shadow: 0 5px 15px rgba(0,0,0,0.1);
            margin-bottom: 1.5rem;
            transition: transform 0.3s ease;
        }
        
        .screenshot:hover {
            transform: scale(1.02);
        }
        
        .screenshot img {
            width: 100%;
            height: auto;
            display: block;
        }
        
        .screenshot-caption {
            padding: 1rem;
            background: white;
            text-align: center;
            font-weight: 500;
        }
        
        .footer {
            background: var(--dark-text);
            color: white;
            text-align: center;
            padding: 2rem 0;
            margin-top: 3rem;
        }
        
        .highlight {
            color: var(--primary-color);
            font-weight: 700;
        }
        
        .btn-primary {
            background: linear-gradient(135deg, var(--primary-color) 0%, var(--secondary-color) 100%);
            border: none;
            padding: 0.7rem 1.5rem;
            border-radius: 50px;
            font-weight: 600;
            transition: all 0.3s ease;
        }
        
        .btn-primary:hover {
            transform: translateY(-3px);
            box-shadow: 0 5px 15px rgba(0,0,0,0.2);
        }
        
        @media (max-width: 768px) {
            .header h1 {
                font-size: 2rem;
            }
            
            .header p {
                font-size: 1rem;
            }
            
            .section {
                padding: 1.5rem;
            }
        }
    </style>
</head>
<body>
    <div class="header">
        <div class="container">
            <h1>لینکدونی (LINK VIPZEXNET)</h1>
            <p>پلتفرم اشتراک‌گذاری لینک و بنرهای تبلیغاتی</p>
        </div>
    </div>

    <div class="container">
        <div class="section">
            <h2 class="section-title"><i class="bi bi-info-circle"></i> معرفی لینکدونی</h2>
            <p>لینکدونی (LINK VIPZEXNET) یک پلتفرم آنلاین برای اشتراک‌گذاری و مدیریت لینک‌ها و بنرهای تبلیغاتی است که به کاربران اجازه می‌دهد محتوای خود را به صورت ساختاریافته به اشتراک بگذارند و با دیگران تعامل داشته باشند.</p>
            
            <div class="row mt-4">
                <div class="col-md-6">
                    <div class="screenshot">
                        <img src="https://via.placeholder.com/600x400/3498db/ffffff?text=صفحه+اصلی+لینکدونی" alt="صفحه اصلی لینکدونی">
                        <div class="screenshot-caption">صفحه اصلی با نمایش بنرها</div>
                    </div>
                </div>
                <div class="col-md-6">
                    <div class="screenshot">
                        <img src="https://via.placeholder.com/600x400/2980b9/ffffff?text=ثبت+بنر+جدید" alt="ثبت بنر جدید">
                        <div class="screenshot-caption">فرم ثبت بنر جدید</div>
                    </div>
                </div>
            </div>
        </div>

        <div class="section">
            <h2 class="section-title"><i class="bi bi-star"></i> ویژگی‌های اصلی</h2>
            <div class="row">
                <div class="col-md-4">
                    <div class="feature-box">
                        <div class="feature-icon">
                            <i class="bi bi-images"></i>
                        </div>
                        <h4>سیستم مدیریت بنرها</h4>
                        <p>ایجاد و مدیریت بنرهای تبلیغاتی با تصاویر جذاب و دسته‌بندی‌های مختلف</p>
                    </div>
                </div>
                <div class="col-md-4">
                    <div class="feature-box">
                        <div class="feature-icon">
                            <i class="bi bi-chat-dots"></i>
                        </div>
                        <h4>محیط تعاملی و چت</h4>
                        <p>چت روم عمومی و خصوصی برای تعامل بین کاربران</p>
                    </div>
                </div>
                <div class="col-md-4">
                    <div class="feature-box">
                        <div class="feature-icon">
                            <i class="bi bi-person-gear"></i>
                        </div>
                        <h4>پنل کاربری پیشرفته</h4>
                        <p>مدیریت حساب کاربری و پیگیری فعالیت‌ها</p>
                    </div>
                </div>
                <div class="col-md-4">
                    <div class="feature-box">
                        <div class="feature-icon">
                            <i class="bi bi-shield-check"></i>
                        </div>
                        <h4>پنل مدیریت حرفه‌ای</h4>
                        <p>مدیریت کاربران و محتوا برای ادمین‌ها</p>
                    </div>
                </div>
                <div class="col-md-4">
                    <div class="feature-box">
                        <div class="feature-icon">
                            <i class="bi bi-headset"></i>
                        </div>
                        <h4>سیستم پشتیبانی</h4>
                        <p>پشتیبانی آنلاین و راهنمایی کاربران</p>
                    </div>
                </div>
                <div class="col-md-4">
                    <div class="feature-box">
                        <div class="feature-icon">
                            <i class="bi bi-graph-up"></i>
                        </div>
                        <h4>آمار و گزارشات</h4>
                        <p>پیگیری عملکرد بنرها و فعالیت کاربران</p>
                    </div>
                </div>
            </div>
        </div>

        <div class="section">
            <h2 class="section-title"><i class="bi bi-lightbulb"></i> کاربردهای لینکدونی</h2>
            
            <div class="usage-box">
                <h4><span class="usage-number">1</span> تبلیغات و بازاریابی</h4>
                <p>کسب‌وکارها می‌توانند بنرهای تبلیغاتی خود را به اشتراک بگذارند و به مخاطبان هدف دسترسی پیدا کنند.</p>
            </div>
            
            <div class="usage-box">
                <h4><span class="usage-number">2</span> اشتراک‌گذاری محتوا</h4>
                <p>کاربران می‌توانند لینک‌های مفید، مقالات جالب و منابع ارزشمند را با جامعه به اشتراک بگذارند.</p>
            </div>
            
            <div class="usage-box">
                <h4><span class="usage-number">3</span> شبکه‌سازی</h4>
                <p>ایجاد ارتباط بین کاربران با علایق مشترک و گسترش شبکه‌های حرفه‌ای و اجتماعی.</p>
            </div>
            
            <div class="usage-box">
                <h4><span class="usage-number">4</span> کسب درآمد</h4>
                <p>امکان تبلیغات و معرفی محصولات برای کسب درآمد از طریق بازاریابی affiliante.</p>
            </div>
        </div>

        <div class="section">
            <h2 class="section-title"><i class="bi bi-gear"></i> نحوه استفاده از لینکدونی</h2>
            <div class="row">
                <div class="col-md-6">
                    <div class="screenshot">
                        <img src="https://via.placeholder.com/600x400/e74c3c/ffffff?text=ثبت+نام+در+لینکدونی" alt="ثبت نام در لینکدونی">
                        <div class="screenshot-caption">فرم ثبت نام در سامانه</div>
                    </div>
                </div>
                <div class="col-md-6">
                    <div class="screenshot">
                        <img src="https://via.placeholder.com/600x400/2c3e50/ffffff?text=پنل+کاربری" alt="پنل کاربری">
                        <div class="screenshot-caption">پنل کاربری شخصی</div>
                    </div>
                </div>
            </div>
            
            <div class="mt-4">
                <h4>مراحل شروع به کار:</h4>
                <ol>
                    <li>ثبت‌نام در سیستم و تکمیل پروفایل کاربری</li>
                    <li>ایجاد بنرهای تبلیغاتی با استفاده از ابزارهای موجود</li>
                    <li>دسته‌بندی مناسب برای بنرها انتخاب کنید</li>
                    <li>به اشتراک‌گذاری بنرها با دیگر کاربران</li>
                    <li>تعامل با کاربران دیگر از طریق سیستم چت</li>
                    <li>پیگیری عملکرد بنرها through آمار و گزارشات</li>
                </ol>
            </div>
        </div>

        <div class="section text-center">
            <h2 class="section-title"><i class="bi bi-link-45deg"></i> همین حالا شروع کنید!</h2>
            <p>به جامعه لینکدونی بپیوندید و از امکانات پیشرفته آن بهره‌مند شوید</p>
            <a href="#" class="btn btn-primary btn-lg mt-3">ثبت نام در لینکدونی</a>
            <p class="mt-3">یا اگر قبلاً حساب کاربری دارید <a href="#">وارد شوید</a></p>
        </div>
    </div>

    <div class="footer">
        <div class="container">
            <p>© 2023 لینکدونی (LINK VIPZEXNET) - تمام حقوق محفوظ است.</p>
            <p>پشتیبانی: <a href="mailto:support@vipzexnet.ir" style="color: #3498db;">support@vipzexnet.ir</a></p>
        </div>
    </div>

    <script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.0/dist/js/bootstrap.bundle.min.js"></script>
</body>
</html>
