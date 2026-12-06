# មគ្គុទ្ទេសក៍ដំឡើង BBU Student Management System (Local)

## ១. តម្រូវការ
- Python 3.10 ឬថ្មីជាងនេះ (គម្រោងកំណត់ Django 5.2 ក្នុង `requirements.txt`)
- pip
- Terminal / PowerShell

## ២. Extract និងបើក Project
Extract `StudentManagementSystem.zip` រួចចូលទៅក្នុង Folder ដែលមាន `manage.py` និង `requirements.txt`។

## ៣. បង្កើត Virtual Environment

Windows PowerShell:
```powershell
py -m venv venv
.\venv\Scripts\Activate.ps1
```

macOS / Linux:
```bash
python3 -m venv venv
source venv/bin/activate
```

## ៤. ដំឡើង Dependencies និង Environment

```bash
python -m pip install --upgrade pip
pip install -r requirements.txt
```

Windows PowerShell:
```powershell
Copy-Item .env.example .env
```

macOS / Linux:
```bash
cp .env.example .env
```

សម្រាប់ Local Development អាចរក្សា `DEBUG=True`។ បង្កើត `SECRET_KEY` ផ្ទាល់ខ្លួនដោយ៖
```bash
python -c "from django.core.management.utils import get_random_secret_key; print(get_random_secret_key())"
```
ចម្លងលទ្ធផលទៅក្នុង `.env` ជា `SECRET_KEY=...`។ កុំ Upload `.env` ទៅ Git ឬផ្ញើទៅអ្នកដទៃ។

## ៥. បង្កើត Database

```bash
python manage.py migrate
```

គម្រោងប្រើ SQLite តាម Default ដូច្នេះមិនចាំបាច់ដំឡើង Database Server បន្ថែមសម្រាប់ការសាកល្បង Local ទេ។

## ៦. បង្កើតគណនី Admin, Teacher និង Student

Command ខាងក្រោមប្រើ username តាម Default គឺ `admin`, `teacher`, `student` ហើយកំណត់ Password តាមដែលអ្នកបញ្ចូល៖

```bash
python manage.py setup_test_data --admin-pass "BbuAdmin!2026#Campus" --teacher-pass "BbuTeach!2026#Campus" --student-pass "BbuStudent!2026#Campus"
```

គណនីចូលប្រើ៖

| Role | Username | Password ដែលកំណត់ក្នុង Command ខាងលើ |
|---|---|---|
| Admin | `admin` | `BbuAdmin!2026#Campus` |
| Teacher | `teacher` | `BbuTeach!2026#Campus` |
| Student | `student` | `BbuStudent!2026#Campus` |

**សុវត្ថិភាព៖** Password ខាងលើគ្រាន់តែជាគំរូសម្រាប់ Local Demo ប៉ុណ្ណោះ។ គួរប្ដូរទៅជា Password ផ្ទាល់ខ្លួន មុនពេលប្រើប្រាស់ពិត ឬ Deploy។ ការបញ្ចូល `--admin-pass`, `--teacher-pass`, `--student-pass` នឹងកំណត់/ប្ដូរ Password របស់គណនីនោះ។ បើមិនបញ្ចូល Password flags ទេ Command នឹងបង្កើត Password random ប៉ុន្តែមិនបង្ហាញវាចេញ ដូច្នេះសម្រាប់ការចូលសាកល្បង សូមកំណត់ Password ដោយ flags ដូចឧទាហរណ៍ខាងលើ។

Command នេះអាចបញ្ចូលទិន្នន័យសាកល្បង Khmer ចំនួន 100 records ប្រសិនបើ Database នៅទទេ ឬមានតែ Student profile មួយ។

## ៧. ដំណើរការ Server

```bash
python manage.py runserver
```

បើក Browser៖
- Website: http://127.0.0.1:8000/
- Admin Panel: http://127.0.0.1:8000/admin/
- Login: http://127.0.0.1:8000/accounts/login/

## ៨. ពិនិត្យ និង Test

```bash
python manage.py check
python manage.py test
```

## ៩. បញ្ហាដែលអាចជួប
- `ModuleNotFoundError`: ពិនិត្យថា Virtual Environment បាន Activate និង `pip install -r requirements.txt` រួចហើយ។
- `no such table`: ដំណើរការ `python manage.py migrate`។
- `Invalid username or password`: ពិនិត្យ username/password ឬដំណើរការ `setup_test_data` ម្ដងទៀតជាមួយ password flags ដើម្បីកំណត់ password ថ្មី។
- Static CSS មិនបង្ហាញ: ពិនិត្យថា `DEBUG=True` នៅ Local ហើយបើក Hard Refresh ក្នុង Browser។

## ១០. ចំណាំអំពី UI និង Backend
UI ប្រើ Navy `#315B78` និង Muted Teal `#4C9990` ជាពណ៌ accent ពីរប៉ុណ្ណោះ បន្ថែម White/Neutral Grey ជាពណ៌ផ្ទៃ។ កាត់បន្ថយ Icon និងប្រើ layout Sidebar + Dashboard ដែលខុសពីទំព័រ Bootstrap top-navigation ធម្មតា។ Backend, Database Models, URL routing និង REST API permission rules មិនត្រូវបានកែប្រែក្នុងការកែ UI នេះទេ។
