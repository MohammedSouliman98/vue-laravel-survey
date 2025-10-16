# Laravel Survey Vue

# Developer Name : Mohammed Souliman    
## Contact Me : mohammed.souliman1999@gmail.com



![Laravel](https://img.shields.io/badge/Laravel-12.x-red)  
![License](https://img.shields.io/github/license/MohammedSouliman98/Laravel-Survey-Vue)
<p align="center">
    <img src="public/screenshoots/home.png" width="45%" alt="Home Page" />
    <img src="public/screenshoots/dashboard.png" width="45%" alt="dashboard" />
</p>
## 📋 الوصف
مشروع موقع ل انشاء استبيانات  survey باستخدام Laravel و tialwind و vue . يتيح إدارة الاستطلاعات و التعديل عليها  و انشاء وابط خارجيه للاستطلاعات .

##🚀 الميزات
- لوحه تسجيل دخول للمستخدمين (Authentication )  
- عرض الاستطلاعات + تفاصيلها
- رفع صور المنتجات
- شكل واجهة مستخدم بسيط و متجاوب
- لوحه dashboard تعرض اخر استطلاع و عدد الاجابات و اخر الاجابات
-  
## screenShots

 <p>
      <img src="public/screenshoots/home.png" width="30%" alt="Home Page" />
  <img src="public/screenshoots/addquestions.png" width="30%" alt="add questions" />
  <img src="public/screenshoots/createsruvey.png" width="30%" alt="create sruvey" />
   <img src="public/screenshoots/editpage.png" width="30%" alt="edit page" />
   <img src="public/screenshoots/externallink.png" width="30%" alt="external link" />
   <img src="public/screenshoots/login.png" width="30%" alt="login" />
  <img src="public/screenshoots/dashboard.png" width="30%" alt="Dashboard" />
 <img src="public/screenshoots/register.png" width="30%" alt="register" />
 </p>


 
## 🛠 التقنيات المستخدمة
- Laravel 12
- قاعدة البيانات: MySQL
- vue js & vuex
- axios  
- واجهة Tailwind   
- حزم إضافية: (slagable library , laravel sanctum for auth) 

## 🧪 التثبيت محلياً
```bash
git clone https://github.com/MohammedSouliman98/laravel-vue-survey.git
cd laravel-vue-survey

composer install
cp .env.example .env
php artisan key:generate

npm install
npm run build

npm i -S axios@next


php artisan migrate

php artisan serve --host=127.0.0.1 --port=8000



