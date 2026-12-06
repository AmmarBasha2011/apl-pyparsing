# مكتبة pyparsing للغة APL

تحليل النصوص وبناء القواعد النحوية. كلمات عربية للغة APL تلف حزمة Python الحقيقية `pyparsing`.

## التثبيت

```
عمار مكتبة تحميل pyparsing
```

أو من داخل مشروعك:

```apl
استورد pyparsing
```

## الاستخدام

المكتبة بتلف حزمة Python اسمها `pyparsing`، فلازم تكون متسطبة:

```
pip install pyparsing
```

## الكلمات اللي بتضيفها

**267 عنصراً عربياً** (الدوال: 265، الثوابت: 2).

| الكلمة | تقابل في Python | النوع |
|---|---|---|
| `بايبارسنج_اكتيونس_احذف_كوتيس` | `pyparsing.actions.remove_quotes` | دالة |
| `بايبارسنج_اكتيونس_ريبلاك_ويث` | `pyparsing.actions.replace_with` | دالة |
| `بايبارسنج_اكتيونس_طابق_فقط_عند_كول` | `pyparsing.actions.match_only_at_col` | دالة |
| `بايبارسنج_اكتيونس_فقط_ونك` | `pyparsing.actions.OnlyOnce` | دالة |
| `بايبارسنج_اكتيونس_فقط_ونك_ريسيت` | `pyparsing.actions.OnlyOnce.reset` | دالة |
| `بايبارسنج_اكتيونس_ويث_اتريبوت` | `pyparsing.actions.with_attribute` | دالة |
| `بايبارسنج_اكتيونس_ويث_كلاس` | `pyparsing.actions.with_class` | دالة |
| `بايبارسنج_ريسولتس_بارس_ريسولتس` | `pyparsing.results.ParseResults` | دالة |
| `بايبارسنج_ريسولتس_بارس_ريسولتس_أدرج` | `pyparsing.results.ParseResults.insert` | دالة |
| `بايبارسنج_ريسولتس_بارس_ريسولتس_ألحق` | `pyparsing.results.ParseResults.append` | دالة |
| `بايبارسنج_ريسولتس_بارس_ريسولتس_اس_قائمة` | `pyparsing.results.ParseResults.asList` | دالة |
| `بايبارسنج_ريسولتس_بارس_ريسولتس_اس_قائمة_2` | `pyparsing.results.ParseResults.as_list` | دالة |
| `بايبارسنج_ريسولتس_بارس_ريسولتس_اس_قاموس` | `pyparsing.results.ParseResults.asDict` | دالة |
| `بايبارسنج_ريسولتس_بارس_ريسولتس_اس_قاموس_2` | `pyparsing.results.ParseResults.as_dict` | دالة |
| `بايبارسنج_ريسولتس_بارس_ريسولتس_اسحب` | `pyparsing.results.ParseResults.pop` | دالة |
| `بايبارسنج_ريسولتس_بارس_ريسولتس_امسح` | `pyparsing.results.ParseResults.clear` | دالة |
| `بايبارسنج_ريسولتس_بارس_ريسولتس_انسخ` | `pyparsing.results.ParseResults.copy` | دالة |
| `بايبارسنج_ريسولتس_بارس_ريسولتس_برينت` | `pyparsing.results.ParseResults.pprint` | دالة |
| `بايبارسنج_ريسولتس_بارس_ريسولتس_جلب` | `pyparsing.results.ParseResults.get` | دالة |
| `بايبارسنج_ريسولتس_بارس_ريسولتس_جلب_اسم` | `pyparsing.results.ParseResults.getName` | دالة |
| `بايبارسنج_ريسولتس_بارس_ريسولتس_جلب_اسم_2` | `pyparsing.results.ParseResults.get_name` | دالة |
| `بايبارسنج_ريسولتس_بارس_ريسولتس_ديبكوبي` | `pyparsing.results.ParseResults.deepcopy` | دالة |
| `بايبارسنج_ريسولتس_بارس_ريسولتس_عناصر` | `pyparsing.results.ParseResults.items` | دالة |
| `بايبارسنج_ريسولتس_بارس_ريسولتس_فروم_قاموس` | `pyparsing.results.ParseResults.from_dict` | دالة |
| `بايبارسنج_ريسولتس_بارس_ريسولتس_فرّغ` | `pyparsing.results.ParseResults.dump` | دالة |
| `بايبارسنج_ريسولتس_بارس_ريسولتس_قيم` | `pyparsing.results.ParseResults.values` | دالة |
| `بايبارسنج_ريسولتس_بارس_ريسولتس_مدّد` | `pyparsing.results.ParseResults.extend` | دالة |
| `بايبارسنج_ريسولتس_بارس_ريسولتس_مفاتيح` | `pyparsing.results.ParseResults.keys` | دالة |
| `بايبارسنج_ريسولتس_بارس_ريسولتس_هاسكيس` | `pyparsing.results.ParseResults.haskeys` | دالة |
| `بايبارسنج_فيرسيون_معلومات` | `pyparsing.version_info` | دالة |
| `بايبارسنج_كور_أغلق_طابق` | `pyparsing.core.CloseMatch` | دالة |
| `بايبارسنج_كور_أغلق_طابق_بارس_يمبل` | `pyparsing.core.CloseMatch.parseImpl` | دالة |
| `بايبارسنج_كور_اند` | `pyparsing.core.And` | دالة |
| `بايبارسنج_كور_اند_بارس_يمبل` | `pyparsing.core.And.parseImpl` | دالة |
| `بايبارسنج_كور_اند_ستريملين` | `pyparsing.core.And.streamline` | دالة |
| `بايبارسنج_كور_اوتونام_يليمينتس` | `pyparsing.core.autoname_elements` | دالة |
| `بايبارسنج_كور_بارس_يكسبريسيون` | `pyparsing.core.ParseExpression` | دالة |
| `بايبارسنج_كور_بارس_يكسبريسيون_ألحق` | `pyparsing.core.ParseExpression.append` | دالة |
| `بايبارسنج_كور_بارس_يكسبريسيون_انسخ` | `pyparsing.core.ParseExpression.copy` | دالة |
| `بايبارسنج_كور_بارس_يكسبريسيون_ريكورس` | `pyparsing.core.ParseExpression.recurse` | دالة |
| `بايبارسنج_كور_بارس_يكسبريسيون_ستريملين` | `pyparsing.core.ParseExpression.streamline` | دالة |
| `بايبارسنج_كور_بارس_يكسبريسيون_فاليدات` | `pyparsing.core.ParseExpression.validate` | دالة |
| `بايبارسنج_كور_بارس_يكسبريسيون_ليف_وهيتيسباك` | `pyparsing.core.ParseExpression.leaveWhitespace` | دالة |
| `بايبارسنج_كور_بارس_يكسبريسيون_ليف_وهيتيسباك_2` | `pyparsing.core.ParseExpression.leave_whitespace` | دالة |
| `بايبارسنج_كور_بارس_يكسبريسيون_يجنور` | `pyparsing.core.ParseExpression.ignore` | دالة |
| `بايبارسنج_كور_بارس_يكسبريسيون_يجنور_وهيتيسباك` | `pyparsing.core.ParseExpression.ignoreWhitespace` | دالة |
| `بايبارسنج_كور_بارس_يكسبريسيون_يجنور_وهيتيسباك_2` | `pyparsing.core.ParseExpression.ignore_whitespace` | دالة |
| `بايبارسنج_كور_بارس_يليمينت_ينهانك` | `pyparsing.core.ParseElementEnhance` | دالة |
| `بايبارسنج_كور_بارس_يليمينت_ينهانك_بارس_يمبل` | `pyparsing.core.ParseElementEnhance.parseImpl` | دالة |
| `بايبارسنج_كور_بارس_يليمينت_ينهانك_ريكورس` | `pyparsing.core.ParseElementEnhance.recurse` | دالة |
| `بايبارسنج_كور_بارس_يليمينت_ينهانك_ستريملين` | `pyparsing.core.ParseElementEnhance.streamline` | دالة |
| `بايبارسنج_كور_بارس_يليمينت_ينهانك_فاليدات` | `pyparsing.core.ParseElementEnhance.validate` | دالة |
| `بايبارسنج_كور_بارس_يليمينت_ينهانك_ليف_وهيتيسباك` | `pyparsing.core.ParseElementEnhance.leaveWhitespace` | دالة |
| `بايبارسنج_كور_بارس_يليمينت_ينهانك_ليف_وهيتيسباك_2` | `pyparsing.core.ParseElementEnhance.leave_whitespace` | دالة |
| `بايبارسنج_كور_بارس_يليمينت_ينهانك_يجنور` | `pyparsing.core.ParseElementEnhance.ignore` | دالة |
| `بايبارسنج_كور_بارس_يليمينت_ينهانك_يجنور_وهيتيسباك` | `pyparsing.core.ParseElementEnhance.ignoreWhitespace` | دالة |
| `بايبارسنج_كور_بارس_يليمينت_ينهانك_يجنور_وهيتيسباك_2` | `pyparsing.core.ParseElementEnhance.ignore_whitespace` | دالة |
| `بايبارسنج_كور_بارسير_يليمينت` | `pyparsing.core.ParserElement` | دالة |
| `بايبارسنج_كور_بارسير_يليمينت_أضف_بارس_اكتيون` | `pyparsing.core.ParserElement.addParseAction` | دالة |
| `بايبارسنج_كور_بارسير_يليمينت_أضف_بارس_اكتيون_2` | `pyparsing.core.ParserElement.add_parse_action` | دالة |
| `بايبارسنج_كور_بارسير_يليمينت_أضف_شرط` | `pyparsing.core.ParserElement.addCondition` | دالة |
| `بايبارسنج_كور_بارسير_يليمينت_أضف_شرط_2` | `pyparsing.core.ParserElement.add_condition` | دالة |
| `بايبارسنج_كور_بارسير_يليمينت_إنشاء_دياجرام` | `pyparsing.core.ParserElement.create_diagram` | دالة |
| `بايبارسنج_كور_بارسير_يليمينت_انسخ` | `pyparsing.core.ParserElement.copy` | دالة |
| `بايبارسنج_كور_بارسير_يليمينت_بارس_ملف` | `pyparsing.core.ParserElement.parseFile` | دالة |
| `بايبارسنج_كور_بارسير_يليمينت_بارس_ملف_2` | `pyparsing.core.ParserElement.parse_file` | دالة |
| `بايبارسنج_كور_بارسير_يليمينت_بارس_نص` | `pyparsing.core.ParserElement.parseString` | دالة |
| `بايبارسنج_كور_بارسير_يليمينت_بارس_نص_2` | `pyparsing.core.ParserElement.parse_string` | دالة |
| `بايبارسنج_كور_بارسير_يليمينت_بارس_ويث_تابس` | `pyparsing.core.ParserElement.parseWithTabs` | دالة |
| `بايبارسنج_كور_بارسير_يليمينت_بارس_ويث_تابس_2` | `pyparsing.core.ParserElement.parse_with_tabs` | دالة |
| `بايبارسنج_كور_بارسير_يليمينت_بارس_يمبل` | `pyparsing.core.ParserElement.parseImpl` | دالة |
| `بايبارسنج_كور_بارسير_يليمينت_بر_بارس` | `pyparsing.core.ParserElement.preParse` | دالة |
| `بايبارسنج_كور_بارسير_يليمينت_بوست_بارس` | `pyparsing.core.ParserElement.postParse` | دالة |
| `بايبارسنج_كور_بارسير_يليمينت_ترانسفورم_نص` | `pyparsing.core.ParserElement.transformString` | دالة |
| `بايبارسنج_كور_بارسير_يليمينت_ترانسفورم_نص_2` | `pyparsing.core.ParserElement.transform_string` | دالة |
| `بايبارسنج_كور_بارسير_يليمينت_تري_بارس` | `pyparsing.core.ParserElement.tryParse` | دالة |
| `بايبارسنج_كور_بارسير_يليمينت_تري_بارس_2` | `pyparsing.core.ParserElement.try_parse` | دالة |
| `بايبارسنج_كور_بارسير_يليمينت_ديسابل_ميمويزاتيون_2` | `pyparsing.core.ParserElement.disable_memoization` | دالة |
| `بايبارسنج_كور_بارسير_يليمينت_ريسيت_ذاكرة_مؤقتة` | `pyparsing.core.ParserElement.resetCache` | دالة |
| `بايبارسنج_كور_بارسير_يليمينت_ريسيت_ذاكرة_مؤقتة_2` | `pyparsing.core.ParserElement.reset_cache` | دالة |
| `بايبارسنج_كور_بارسير_يليمينت_ريكورس` | `pyparsing.core.ParserElement.recurse` | دالة |
| `بايبارسنج_كور_بارسير_يليمينت_ستريملين` | `pyparsing.core.ParserElement.streamline` | دالة |
| `بايبارسنج_كور_بارسير_يليمينت_سكان_نص` | `pyparsing.core.ParserElement.scanString` | دالة |
| `بايبارسنج_كور_بارسير_يليمينت_سكان_نص_2` | `pyparsing.core.ParserElement.scan_string` | دالة |
| `بايبارسنج_كور_بارسير_يليمينت_سوبريس` | `pyparsing.core.ParserElement.suppress` | دالة |
| `بايبارسنج_كور_بارسير_يليمينت_سوبريس_وارنينج` | `pyparsing.core.ParserElement.suppress_warning` | دالة |
| `بايبارسنج_كور_بارسير_يليمينت_سيرتش_نص` | `pyparsing.core.ParserElement.searchString` | دالة |
| `بايبارسنج_كور_بارسير_يليمينت_سيرتش_نص_2` | `pyparsing.core.ParserElement.search_string` | دالة |
| `بايبارسنج_كور_بارسير_يليمينت_شغّل_تيستس` | `pyparsing.core.ParserElement.runTests` | دالة |
| `بايبارسنج_كور_بارسير_يليمينت_شغّل_تيستس_2` | `pyparsing.core.ParserElement.run_tests` | دالة |
| `بايبارسنج_كور_بارسير_يليمينت_ضبط_اسم` | `pyparsing.core.ParserElement.setName` | دالة |
| `بايبارسنج_كور_بارسير_يليمينت_ضبط_اسم_2` | `pyparsing.core.ParserElement.set_name` | دالة |
| `بايبارسنج_كور_بارسير_يليمينت_ضبط_افتراضي_وهيتيسباك_تشارس` | `pyparsing.core.ParserElement.setDefaultWhitespaceChars` | دالة |
| `بايبارسنج_كور_بارسير_يليمينت_ضبط_افتراضي_وهيتيسباك_تشارس_2` | `pyparsing.core.ParserElement.set_default_whitespace_chars` | دالة |
| `بايبارسنج_كور_بارسير_يليمينت_ضبط_بارس_اكتيون` | `pyparsing.core.ParserElement.setParseAction` | دالة |
| `بايبارسنج_كور_بارسير_يليمينت_ضبط_بارس_اكتيون_2` | `pyparsing.core.ParserElement.set_parse_action` | دالة |
| `بايبارسنج_كور_بارسير_يليمينت_ضبط_بريك` | `pyparsing.core.ParserElement.setBreak` | دالة |
| `بايبارسنج_كور_بارسير_يليمينت_ضبط_بريك_2` | `pyparsing.core.ParserElement.set_break` | دالة |
| `بايبارسنج_كور_بارسير_يليمينت_ضبط_ديبوج` | `pyparsing.core.ParserElement.setDebug` | دالة |
| `بايبارسنج_كور_بارسير_يليمينت_ضبط_ديبوج_2` | `pyparsing.core.ParserElement.set_debug` | دالة |
| `بايبارسنج_كور_بارسير_يليمينت_ضبط_ديبوج_اكتيونس` | `pyparsing.core.ParserElement.setDebugActions` | دالة |
| `بايبارسنج_كور_بارسير_يليمينت_ضبط_ديبوج_اكتيونس_2` | `pyparsing.core.ParserElement.set_debug_actions` | دالة |
| `بايبارسنج_كور_بارسير_يليمينت_ضبط_ريسولتس_اسم` | `pyparsing.core.ParserElement.setResultsName` | دالة |
| `بايبارسنج_كور_بارسير_يليمينت_ضبط_ريسولتس_اسم_2` | `pyparsing.core.ParserElement.set_results_name` | دالة |
| `بايبارسنج_كور_بارسير_يليمينت_ضبط_فيل_اكتيون` | `pyparsing.core.ParserElement.setFailAction` | دالة |
| `بايبارسنج_كور_بارسير_يليمينت_ضبط_فيل_اكتيون_2` | `pyparsing.core.ParserElement.set_fail_action` | دالة |
| `بايبارسنج_كور_بارسير_يليمينت_ضبط_وهيتيسباك_تشارس` | `pyparsing.core.ParserElement.setWhitespaceChars` | دالة |
| `بايبارسنج_كور_بارسير_يليمينت_ضبط_وهيتيسباك_تشارس_2` | `pyparsing.core.ParserElement.set_whitespace_chars` | دالة |
| `بايبارسنج_كور_بارسير_يليمينت_فاليدات` | `pyparsing.core.ParserElement.validate` | دالة |
| `بايبارسنج_كور_بارسير_يليمينت_فيسيت_كل` | `pyparsing.core.ParserElement.visit_all` | دالة |
| `بايبارسنج_كور_بارسير_يليمينت_قسّم` | `pyparsing.core.ParserElement.split` | دالة |
| `بايبارسنج_كور_بارسير_يليمينت_كان_بارس_التالي` | `pyparsing.core.ParserElement.canParseNext` | دالة |
| `بايبارسنج_كور_بارسير_يليمينت_كان_بارس_التالي_2` | `pyparsing.core.ParserElement.can_parse_next` | دالة |
| `بايبارسنج_كور_بارسير_يليمينت_ليف_وهيتيسباك` | `pyparsing.core.ParserElement.leaveWhitespace` | دالة |
| `بايبارسنج_كور_بارسير_يليمينت_ليف_وهيتيسباك_2` | `pyparsing.core.ParserElement.leave_whitespace` | دالة |
| `بايبارسنج_كور_بارسير_يليمينت_مطابقات` | `pyparsing.core.ParserElement.matches` | دالة |
| `بايبارسنج_كور_بارسير_يليمينت_وسينج_يتش` | `pyparsing.core.ParserElement.using_each` | دالة |
| `بايبارسنج_كور_بارسير_يليمينت_يجنور` | `pyparsing.core.ParserElement.ignore` | دالة |
| `بايبارسنج_كور_بارسير_يليمينت_يجنور_وهيتيسباك` | `pyparsing.core.ParserElement.ignoreWhitespace` | دالة |
| `بايبارسنج_كور_بارسير_يليمينت_يجنور_وهيتيسباك_2` | `pyparsing.core.ParserElement.ignore_whitespace` | دالة |
| `بايبارسنج_كور_بارسير_يليمينت_ينابل_باكرات` | `pyparsing.core.ParserElement.enablePackrat` | دالة |
| `بايبارسنج_كور_بارسير_يليمينت_ينابل_باكرات_2` | `pyparsing.core.ParserElement.enable_packrat` | دالة |
| `بايبارسنج_كور_بارسير_يليمينت_ينابل_يسار_ريكورسيون` | `pyparsing.core.ParserElement.enableLeftRecursion` | دالة |
| `بايبارسنج_كور_بارسير_يليمينت_ينابل_يسار_ريكورسيون_2` | `pyparsing.core.ParserElement.enable_left_recursion` | دالة |
| `بايبارسنج_كور_بارسير_يليمينت_ينلين_ليتيرالس_وسينج` | `pyparsing.core.ParserElement.inlineLiteralsUsing` | دالة |
| `بايبارسنج_كور_بارسير_يليمينت_ينلين_ليتيرالس_وسينج_2` | `pyparsing.core.ParserElement.inline_literals_using` | دالة |
| `بايبارسنج_كور_بريسيديد_حسب` | `pyparsing.core.PrecededBy` | دالة |
| `بايبارسنج_كور_بريسيديد_حسب_بارس_يمبل` | `pyparsing.core.PrecededBy.parseImpl` | دالة |
| `بايبارسنج_كور_بوسيتيون_توكين` | `pyparsing.core.PositionToken` | دالة |
| `بايبارسنج_كور_تراك_بارس_اكتيون` | `pyparsing.core.trace_parse_action` | دالة |
| `بايبارسنج_كور_تشارس_نوت_ين` | `pyparsing.core.CharsNotIn` | دالة |
| `بايبارسنج_كور_تشارس_نوت_ين_بارس_يمبل` | `pyparsing.core.CharsNotIn.parseImpl` | دالة |
| `بايبارسنج_كور_توكين` | `pyparsing.core.Token` | دالة |
| `بايبارسنج_كور_توكين_طبّق` | `pyparsing.core.token_map` | دالة |
| `بايبارسنج_كور_توكين_كونفيرتير` | `pyparsing.core.TokenConverter` | دالة |
| `بايبارسنج_كور_جمّع` | `pyparsing.core.Group` | دالة |
| `بايبارسنج_كور_جمّع_بوست_بارس` | `pyparsing.core.Group.postParse` | دالة |
| `بايبارسنج_كور_جو_إلى_كولومن` | `pyparsing.core.GoToColumn` | دالة |
| `بايبارسنج_كور_جو_إلى_كولومن_بارس_يمبل` | `pyparsing.core.GoToColumn.parseImpl` | دالة |
| `بايبارسنج_كور_جو_إلى_كولومن_بر_بارس` | `pyparsing.core.GoToColumn.preParse` | دالة |
| `بايبارسنج_كور_حرف` | `pyparsing.core.Char` | دالة |
| `بايبارسنج_كور_دياجنوستيكس` | `pyparsing.core.Diagnostics` | دالة |
| `بايبارسنج_كور_ديسابل_دياج` | `pyparsing.core.disable_diag` | دالة |
| `بايبارسنج_كور_ديليميتيد_قائمة` | `pyparsing.core.DelimitedList` | دالة |
| `بايبارسنج_كور_ريجيكس` | `pyparsing.core.Regex` | دالة |
| `بايبارسنج_كور_ريجيكس_بارس_يمبل` | `pyparsing.core.Regex.parseImpl` | دالة |
| `بايبارسنج_كور_ريجيكس_بارس_يمبل_اس_جمّع_قائمة` | `pyparsing.core.Regex.parseImplAsGroupList` | دالة |
| `بايبارسنج_كور_ريجيكس_بارس_يمبل_اس_طابق` | `pyparsing.core.Regex.parseImplAsMatch` | دالة |
| `بايبارسنج_كور_ريجيكس_ري` | `pyparsing.core.Regex.re` | دالة |
| `بايبارسنج_كور_ريجيكس_ري_طابق` | `pyparsing.core.Regex.re_match` | دالة |
| `بايبارسنج_كور_ريجيكس_سوب` | `pyparsing.core.Regex.sub` | دالة |
| `بايبارسنج_كور_ريجيكس_مي_ريتورن_يمبتي` | `pyparsing.core.Regex.mayReturnEmpty` | دالة |
| `بايبارسنج_كور_زيرو_ور_مور` | `pyparsing.core.ZeroOrMore` | دالة |
| `بايبارسنج_كور_زيرو_ور_مور_بارس_يمبل` | `pyparsing.core.ZeroOrMore.parseImpl` | دالة |
| `بايبارسنج_كور_سرانج` | `pyparsing.core.srange` | دالة |
| `بايبارسنج_كور_سطر_بدء` | `pyparsing.core.LineStart` | دالة |
| `بايبارسنج_كور_سطر_بدء_بارس_يمبل` | `pyparsing.core.LineStart.parseImpl` | دالة |
| `بايبارسنج_كور_سطر_بدء_بر_بارس` | `pyparsing.core.LineStart.preParse` | دالة |
| `بايبارسنج_كور_سطر_نهاية` | `pyparsing.core.LineEnd` | دالة |
| `بايبارسنج_كور_سطر_نهاية_بارس_يمبل` | `pyparsing.core.LineEnd.parseImpl` | دالة |
| `بايبارسنج_كور_سكيب_إلى` | `pyparsing.core.SkipTo` | دالة |
| `بايبارسنج_كور_سكيب_إلى_بارس_يمبل` | `pyparsing.core.SkipTo.parseImpl` | دالة |
| `بايبارسنج_كور_سكيب_إلى_يجنور` | `pyparsing.core.SkipTo.ignore` | دالة |
| `بايبارسنج_كور_سوبريس` | `pyparsing.core.Suppress` | دالة |
| `بايبارسنج_كور_سوبريس_بوست_بارس` | `pyparsing.core.Suppress.postParse` | دالة |
| `بايبارسنج_كور_سوبريس_سوبريس` | `pyparsing.core.Suppress.suppress` | دالة |
| `بايبارسنج_كور_شرط_اس_بارس_اكتيون` | `pyparsing.core.condition_as_parse_action` | دالة |
| `بايبارسنج_كور_طابق_أول` | `pyparsing.core.MatchFirst` | دالة |
| `بايبارسنج_كور_طابق_أول_بارس_يمبل` | `pyparsing.core.MatchFirst.parseImpl` | دالة |
| `بايبارسنج_كور_طابق_أول_ستريملين` | `pyparsing.core.MatchFirst.streamline` | دالة |
| `بايبارسنج_كور_عند_سطر_بدء` | `pyparsing.core.AtLineStart` | دالة |
| `بايبارسنج_كور_عند_سطر_بدء_بارس_يمبل` | `pyparsing.core.AtLineStart.parseImpl` | دالة |
| `بايبارسنج_كور_عند_نص_بدء` | `pyparsing.core.AtStringStart` | دالة |
| `بايبارسنج_كور_عند_نص_بدء_بارس_يمبل` | `pyparsing.core.AtStringStart.parseImpl` | دالة |
| `بايبارسنج_كور_فوروارد` | `pyparsing.core.Forward` | دالة |
| `بايبارسنج_كور_فوروارد_انسخ` | `pyparsing.core.Forward.copy` | دالة |
| `بايبارسنج_كور_فوروارد_بارس_يمبل` | `pyparsing.core.Forward.parseImpl` | دالة |
| `بايبارسنج_كور_فوروارد_ستريملين` | `pyparsing.core.Forward.streamline` | دالة |
| `بايبارسنج_كور_فوروارد_فاليدات` | `pyparsing.core.Forward.validate` | دالة |
| `بايبارسنج_كور_فوروارد_ليف_وهيتيسباك` | `pyparsing.core.Forward.leaveWhitespace` | دالة |
| `بايبارسنج_كور_فوروارد_ليف_وهيتيسباك_2` | `pyparsing.core.Forward.leave_whitespace` | دالة |
| `بايبارسنج_كور_فوروارد_يجنور_وهيتيسباك` | `pyparsing.core.Forward.ignoreWhitespace` | دالة |
| `بايبارسنج_كور_فوروارد_يجنور_وهيتيسباك_2` | `pyparsing.core.Forward.ignore_whitespace` | دالة |
| `بايبارسنج_كور_فولويد_حسب` | `pyparsing.core.FollowedBy` | دالة |
| `بايبارسنج_كور_فولويد_حسب_بارس_يمبل` | `pyparsing.core.FollowedBy.parseImpl` | دالة |
| `بايبارسنج_كور_قاموس` | `pyparsing.core.Dict` | دالة |
| `بايبارسنج_كور_قاموس_بوست_بارس` | `pyparsing.core.Dict.postParse` | دالة |
| `بايبارسنج_كور_كاسيليس_كيورد` | `pyparsing.core.CaselessKeyword` | دالة |
| `بايبارسنج_كور_كاسيليس_ليتيرال` | `pyparsing.core.CaselessLiteral` | دالة |
| `بايبارسنج_كور_كاسيليس_ليتيرال_بارس_يمبل` | `pyparsing.core.CaselessLiteral.parseImpl` | دالة |
| `بايبارسنج_كور_كلمة` | `pyparsing.core.Word` | دالة |
| `بايبارسنج_كور_كلمة_بارس_يمبل` | `pyparsing.core.Word.parseImpl` | دالة |
| `بايبارسنج_كور_كلمة_بارس_يمبل_ريجيكس` | `pyparsing.core.Word.parseImpl_regex` | دالة |
| `بايبارسنج_كور_كلمة_بدء` | `pyparsing.core.WordStart` | دالة |
| `بايبارسنج_كور_كلمة_بدء_بارس_يمبل` | `pyparsing.core.WordStart.parseImpl` | دالة |
| `بايبارسنج_كور_كلمة_نهاية` | `pyparsing.core.WordEnd` | دالة |
| `بايبارسنج_كور_كلمة_نهاية_بارس_يمبل` | `pyparsing.core.WordEnd.parseImpl` | دالة |
| `بايبارسنج_كور_كوتيد_نص` | `pyparsing.core.QuotedString` | دالة |
| `بايبارسنج_كور_كوتيد_نص_بارس_يمبل` | `pyparsing.core.QuotedString.parseImpl` | دالة |
| `بايبارسنج_كور_كومبين` | `pyparsing.core.Combine` | دالة |
| `بايبارسنج_كور_كومبين_بوست_بارس` | `pyparsing.core.Combine.postParse` | دالة |
| `بايبارسنج_كور_كومبين_يجنور` | `pyparsing.core.Combine.ignore` | دالة |
| `بايبارسنج_كور_كيورد` | `pyparsing.core.Keyword` | دالة |
| `بايبارسنج_كور_كيورد_بارس_يمبل` | `pyparsing.core.Keyword.parseImpl` | دالة |
| `بايبارسنج_كور_كيورد_ضبط_افتراضي_كيورد_تشارس` | `pyparsing.core.Keyword.setDefaultKeywordChars` | دالة |
| `بايبارسنج_كور_كيورد_ضبط_افتراضي_كيورد_تشارس_2` | `pyparsing.core.Keyword.set_default_keyword_chars` | دالة |
| `بايبارسنج_كور_لوكاتيد` | `pyparsing.core.Located` | دالة |
| `بايبارسنج_كور_لوكاتيد_بارس_يمبل` | `pyparsing.core.Located.parseImpl` | دالة |
| `بايبارسنج_كور_ليتيرال` | `pyparsing.core.Literal` | دالة |
| `بايبارسنج_كور_ليتيرال_بارس_يمبل` | `pyparsing.core.Literal.parseImpl` | دالة |
| `بايبارسنج_كور_نص_بدء` | `pyparsing.core.StringStart` | دالة |
| `بايبارسنج_كور_نص_بدء_بارس_يمبل` | `pyparsing.core.StringStart.parseImpl` | دالة |
| `بايبارسنج_كور_نص_نهاية` | `pyparsing.core.StringEnd` | دالة |
| `بايبارسنج_كور_نص_نهاية_بارس_يمبل` | `pyparsing.core.StringEnd.parseImpl` | دالة |
| `بايبارسنج_كور_نو_طابق` | `pyparsing.core.NoMatch` | دالة |
| `بايبارسنج_كور_نو_طابق_بارس_يمبل` | `pyparsing.core.NoMatch.parseImpl` | دالة |
| `بايبارسنج_كور_نوت_أي` | `pyparsing.core.NotAny` | دالة |
| `بايبارسنج_كور_نوت_أي_بارس_يمبل` | `pyparsing.core.NotAny.parseImpl` | دالة |
| `بايبارسنج_كور_نول_ديبوج_اكتيون` | `pyparsing.core.null_debug_action` | دالة |
| `بايبارسنج_كور_واحد_ور_مور` | `pyparsing.core.OneOrMore` | دالة |
| `بايبارسنج_كور_وبت` | `pyparsing.core.Opt` | دالة |
| `بايبارسنج_كور_وبت_بارس_يمبل` | `pyparsing.core.Opt.parseImpl` | دالة |
| `بايبارسنج_كور_ور` | `pyparsing.core.Or` | دالة |
| `بايبارسنج_كور_ور_بارس_يمبل` | `pyparsing.core.Or.parseImpl` | دالة |
| `بايبارسنج_كور_ور_ستريملين` | `pyparsing.core.Or.streamline` | دالة |
| `بايبارسنج_كور_وهيت` | `pyparsing.core.White` | دالة |
| `بايبارسنج_كور_وهيت_بارس_يمبل` | `pyparsing.core.White.parseImpl` | دالة |
| `بايبارسنج_كور_يتش` | `pyparsing.core.Each` | دالة |
| `بايبارسنج_كور_يتش_بارس_يمبل` | `pyparsing.core.Each.parseImpl` | دالة |
| `بايبارسنج_كور_يتش_ستريملين` | `pyparsing.core.Each.streamline` | دالة |
| `بايبارسنج_كور_يمبتي` | `pyparsing.core.Empty` | دالة |
| `بايبارسنج_كور_يمبتي_بارس_يمبل` | `pyparsing.core.Empty.parseImpl` | دالة |
| `بايبارسنج_كور_ينابل_دياج` | `pyparsing.core.enable_diag` | دالة |
| `بايبارسنج_كور_ينابل_كل_وارنينجس` | `pyparsing.core.enable_all_warnings` | دالة |
| `بايبارسنج_كور_يندينتيد_بلوك` | `pyparsing.core.IndentedBlock` | دالة |
| `بايبارسنج_كور_يندينتيد_بلوك_بارس_يمبل` | `pyparsing.core.IndentedBlock.parseImpl` | دالة |
| `بايبارسنج_هيلبيرس_ريبلاك_هتمل_ينتيتي` | `pyparsing.helpers.replace_html_entity` | دالة |
| `بايبارسنج_هيلبيرس_طابق_بريفياوس_ليتيرال` | `pyparsing.helpers.match_previous_literal` | دالة |
| `بايبارسنج_هيلبيرس_طابق_بريفياوس_يكسبر` | `pyparsing.helpers.match_previous_expr` | دالة |
| `بايبارسنج_هيلبيرس_قاموس_من` | `pyparsing.helpers.dict_of` | دالة |
| `بايبارسنج_هيلبيرس_كاونتيد_اري` | `pyparsing.helpers.counted_array` | دالة |
| `بايبارسنج_هيلبيرس_لوكاتيد_يكسبر` | `pyparsing.helpers.locatedExpr` | دالة |
| `بايبارسنج_هيلبيرس_ماك_كسمل_تاجس` | `pyparsing.helpers.make_xml_tags` | دالة |
| `بايبارسنج_هيلبيرس_ماك_هتمل_تاجس` | `pyparsing.helpers.make_html_tags` | دالة |
| `بايبارسنج_هيلبيرس_نيستيد_يكسبر` | `pyparsing.helpers.nested_expr` | دالة |
| `بايبارسنج_هيلبيرس_واحد_من` | `pyparsing.helpers.one_of` | دالة |
| `بايبارسنج_هيلبيرس_وب_اسوك` | `pyparsing.helpers.OpAssoc` | دالة |
| `بايبارسنج_هيلبيرس_وريجينال_نص_فور` | `pyparsing.helpers.original_text_for` | دالة |
| `بايبارسنج_هيلبيرس_ونجراوب` | `pyparsing.helpers.ungroup` | دالة |
| `بايبارسنج_هيلبيرس_يندينتيد_بلوك` | `pyparsing.helpers.indentedBlock` | دالة |
| `بايبارسنج_هيلبيرس_ينفيكس_نوتاتيون` | `pyparsing.helpers.infix_notation` | دالة |
| `بايبارسنج_وتيل_LRU_ميمو` | `pyparsing.util.LRUMemo` | دالة |
| `بايبارسنج_وتيل_LRU_ميمو_امسح` | `pyparsing.util.LRUMemo.clear` | دالة |
| `بايبارسنج_وتيل_ريبلاسيد_حسب_بيب_8` | `pyparsing.util.replaced_by_pep8` | دالة |
| `بايبارسنج_وتيل_ونباونديد_ميمو` | `pyparsing.util.UnboundedMemo` | دالة |
| `بايبارسنج_يكسيبتيونس_استثناء_كلمة_ونيكود` | `pyparsing.exceptions.ExceptionWordUnicode` | دالة |
| `بايبارسنج_يكسيبتيونس_بارس_أساس_استثناء` | `pyparsing.exceptions.ParseBaseException` | دالة |
| `بايبارسنج_يكسيبتيونس_بارس_أساس_استثناء_مارك_ينبوت_سطر` | `pyparsing.exceptions.ParseBaseException.mark_input_line` | دالة |
| `بايبارسنج_يكسيبتيونس_بارس_أساس_استثناء_مارك_ينبوتلين` | `pyparsing.exceptions.ParseBaseException.markInputline` | دالة |
| `بايبارسنج_يكسيبتيونس_بارس_أساس_استثناء_يكسبلين` | `pyparsing.exceptions.ParseBaseException.explain` | دالة |
| `بايبارسنج_يكسيبتيونس_بارس_أساس_استثناء_يكسبلين_استثناء` | `pyparsing.exceptions.ParseBaseException.explain_exception` | دالة |
| `بايبارسنج_يكسيبتيونس_بارس_استثناء` | `pyparsing.exceptions.ParseException` | دالة |
| `بايبارسنج_يكسيبتيونس_بارس_سينتاكس_استثناء` | `pyparsing.exceptions.ParseSyntaxException` | دالة |
| `بايبارسنج_يكسيبتيونس_بارس_فاتال_استثناء` | `pyparsing.exceptions.ParseFatalException` | دالة |
| `بايبارسنج_يكسيبتيونس_ريكورسيف_جرامار_استثناء` | `pyparsing.exceptions.RecursiveGrammarException` | دالة |
| `بايبارسنج_كور_بارسير_يليمينت_افتراضي_WHITE_CHARS` | `pyparsing.core.ParserElement.DEFAULT_WHITE_CHARS` | ثابت |
| `بايبارسنج_كور_كيورد_افتراضي_كيورد_CHARS` | `pyparsing.core.Keyword.DEFAULT_KEYWORD_CHARS` | ثابت |
