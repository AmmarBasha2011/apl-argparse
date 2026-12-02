# مكتبة argparse للغة APL

كلمات عربية إضافية للغة APL (argparse).

## التثبيت

```
عمار مكتبة تحميل argparse
```

أو من داخل مشروعك:

```apl
استورد argparse
```

## الاستخدام

المكتبة مكتوبة بـ Python القياسي بس، مفيش أي حزمة خارجية.

## الكلمات اللي بتضيفها

| الكلمة | تقابل في Python | النوع |
|---|---|---|
| `محلل_وسائط` | `argparse.ArgumentParser` | دالة |
| `اسم_وسائط` | `parser.prog` | دالة |
| `وصف` | `parser.description` | دالة |
| `تلميح_استخدام` | `parser.usage` | دالة |
| `نهاية_مساعدة` | `parser.formatter_class` | دالة |
| `خاتمة_مساعدة` | `parser.epilog` | دالة |
| `بادئة_حجة` | `parser.prefix_chars` | دالة |
| `من_ملف_وسائط` | `parser.fromfile_prefix_chars` | دالة |
| `أب_وسائط` | `parser.parents` | دالة |
| `مُنسَق` | `parser.formatter_class` | دالة |
| `إضافة_مساعدة` | `parser.add_help` | دالة |
| `السماح_الاختصارات` | `parser.allow_abbrev` | دالة |
| `أضف_مجموعة` | `parser.add_argument_group` | دالة |
| `مجموعة_متنافية` | `parser.add_mutually_exclusive_group` | دالة |
| `مجموعة_حجة` | `parser.add_argument_group` | دالة |
| `مجموعة_حجج` | `parser.add_argument_group` | دالة |
| `أضف_حجة` | `parser.add_argument` | دالة |
| `حجة` | `parser.add_argument` | دالة |
| `أضف_حجة_وضعية` | `parser.add_argument` | دالة |
| `حجة_وضعية` | `parser.add_argument` | دالة |
| `أضف_خيار` | `parser.add_argument` | دالة |
| `خيار` | `parser.add_argument` | دالة |
| `أضف_علم` | `parser.add_argument` | دالة |
| `علم` | `parser.add_argument` | دالة |
| `اسم_حجة` | `name` | دالة |
| `وجهة` | `dest` | دالة |
| `نوع` | `type` | دالة |
| `افتراضي` | `default` | دالة |
| `مطلوب` | `required` | دالة |
| `تلميح` | `help` | دالة |
| `الإجراء` | `action` | دالة |
| `ثابت` | `const` | دالة |
| `خيارات_وسائط` | `choices` | دالة |
| ` nargs` | `nargs` | دالة |
| ` metavar` | `metavar` | دالة |
| `خزن` | `store` | دالة |
| `خزن_ثابت` | `store_const` | دالة |
| `خزن_صحيح` | `store_true` | دالة |
| `خزن_خطأ` | `store_false` | دالة |
| `أضف_قيمة` | `append` | دالة |
| `عد_مرات` | `count` | دالة |
| `أضف_وسيط` | `append` | دالة |
| `أضف_ثابت` | `append_const` | دالة |
| `عد_وسيط` | `count` | دالة |
| `مساعدة_وسائط` | `help` | دالة |
| `إصدار_وسائط` | `version` | دالة |
| `حلل` | `parser.parse_args` | دالة |
| `حلل_وسائط` | `parser.parse_args` | دالة |
| `حلل_معروف` | `parser.parse_known_args` | دالة |
| `حلل_من_سلسلة` | `parser.parse_args` | دالة |
| `وسائط` | `parser.parse_args` | دالة |
| `حلل_وسائط_من_ملف` | `parser.parse_args` | دالة |
| `إصدار_المحلل` | `parser.version` | دالة |
| `خطأ_وسائط` | `parser.error` | دالة |
| `خروج` | `parser.exit` | دالة |
| `استخدم_بعد_التحليل` | `parser.exit` | دالة |
| `اطبع_مساعدة` | `parser.print_help` | دالة |
| `اطبع_استخدام` | `parser.print_usage` | دالة |
| `مساعدة_كاملة` | `parser.format_help` | دالة |
| `استخدام_كامل` | `parser.format_usage` | دالة |
| `مساعدة_تلقائية` | `ArgumentDefaultsHelpFormatter` | دالة |
| `مساعدة_نصية` | `RawDescriptionHelpFormatter` | دالة |
| `مساعدة_نصية_فقط` | `RawTextHelpFormatter` | دالة |
| `مساعدة_Metavar` | `MetavarTypeHelpFormatter` | دالة |
| `من_ملف` | `parser.parse_args` | دالة |
| `إلى_ملف` | `parser.parse_args` | دالة |
| `قيمة_صحيح` | `True` | دالة |
| `قيمة_خطأ` | `False` | دالة |
| `قيمة_لا_شيء` | `None` | دالة |
| `فرعي` | `subparsers` | دالة |
| `أضف_فرعي` | `parser.add_subparsers` | دالة |
| `أضف_محلل_فرعي` | `subparsers.add_parser` | دالة |
| `محلل_فرعي` | `subparsers.add_parser` | دالة |
| `نوع_نص` | `str` | دالة |
| `نوع_عدد_صحيح` | `int` | دالة |
| `نوع_عدد_عشري` | `float` | دالة |
| `نوع_منطقي` | `bool` | دالة |
| `نوع_قائمة` | `list` | دالة |
| `نوع_صف` | `tuple` | دالة |
| `نوع_مجموعة` | `set` | دالة |
| `نوع_قاموس` | `dict` | دالة |
| `واحد` | `1` | دالة |
| `صفر` | `0` | دالة |
| `الكل` | `*` | دالة |
| `واحد_أو_أكثر` | `+` | دالة |
| `اختياري` | `?` | دالة |
| `Namespace` | `argparse.Namespace` | دالة |
| `FILE` | `argparse.FileType` | دالة |
| `وجهة` | `dest` | ثابت |
| `نوع` | `type` | ثابت |
| `افتراضي` | `default` | ثابت |
| `مطلوب` | `required` | ثابت |
| `تلميح` | `help` | ثابت |
| `الإجراء` | `action` | ثابت |
| `ثابت` | `const` | ثابت |
| `خيارات_وسائط` | `choices` | ثابت |
| `nargs` | `nargs` | ثابت |
| `metavar` | `metavar` | ثابت |
| `أنشئ_محلل` | `argparse.ArgumentParser` | دالة |
| `محلل` | `argparse.ArgumentParser` | دالة |

## الملفات

- `apl-library.json` — إعدادات المكتبة اللي مدير الحزم بيقراها.
- `argparse_funcs.py` — كود المكتبة.
- `LICENSE` — رخصة PSF-2.0 زي APL وبايثون.

## الرخصة

كود الربط والكلمات العربية هنا ملك APL ومترخّص PSF-2.0، زي APL وبايثون.

المكتبة بتستدعي وحدات من مكتبة Python القياسية، والحقوق هناك لمؤسسة Python وبرخصة PSF.
