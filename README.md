Last updated: 2026-12-02

# مكتبة fiona للغة APL

قراءة البيانات المتجهة الجغرافية. كلمات عربية للغة APL تلف حزمة Python الحقيقية `fiona`.

## التثبيت

```
عمار مكتبة تحميل fiona
```

أو من داخل مشروعك:

```apl
استورد fiona
```

## الاستخدام

المكتبة بتلف حزمة Python اسمها `fiona`، فلازم تكون متسطبة:

```
pip install fiona
```

## الكلمات اللي بتضيفها

**251 عنصراً عربياً** (الدوال: 227، الثوابت: 24).

| الكلمة | تقابل في Python | النوع |
|---|---|---|
| `فيونا_احذف` | `fiona.remove` | دالة |
| `فيونا_افتح` | `fiona.open` | دالة |
| `فيونا_باوندس` | `fiona.bounds` | دالة |
| `فيونا_بروب_نوع` | `fiona.prop_type` | دالة |
| `فيونا_بروب_ويدث` | `fiona.prop_width` | دالة |
| `فيونا_ترانسفورم_ترانسفورم` | `fiona.transform.transform` | دالة |
| `فيونا_ترانسفورم_ترانسفورم_جيوم` | `fiona.transform.transform_geom` | دالة |
| `فيونا_درفسوبورت_دريفير_فروم_يكستينسيون` | `fiona.drvsupport.driver_from_extension` | دالة |
| `فيونا_درفسوبورت_فيكتور_دريفير_يكستينسيونس` | `fiona.drvsupport.vector_driver_extensions` | دالة |
| `فيونا_دريفيرس` | `fiona.drivers` | دالة |
| `فيونا_رفك_3339_بارس_تاريخ` | `fiona.rfc3339.parse_date` | دالة |
| `فيونا_رفك_3339_بارس_تاريخ_ووقت` | `fiona.rfc3339.parse_datetime` | دالة |
| `فيونا_رفك_3339_بارس_وقت` | `fiona.rfc3339.parse_time` | دالة |
| `فيونا_رفك_3339_جمّع_اكسيسور` | `fiona.rfc3339.group_accessor` | دالة |
| `فيونا_رفك_3339_جمّع_اكسيسور_جمّع` | `fiona.rfc3339.group_accessor.group` | دالة |
| `فيونا_ستشيما_فيونا_JSON_نوع` | `fiona.schema.FionaJSONType` | دالة |
| `فيونا_ستشيما_فيونا_بولين_نوع` | `fiona.schema.FionaBooleanType` | دالة |
| `فيونا_ستشيما_فيونا_بيناري_نوع` | `fiona.schema.FionaBinaryType` | دالة |
| `فيونا_ستشيما_فيونا_تاريخ_نوع` | `fiona.schema.FionaDateType` | دالة |
| `فيونا_ستشيما_فيونا_تاريخ_وقت_نوع` | `fiona.schema.FionaDateTimeType` | دالة |
| `فيونا_ستشيما_فيونا_ريل_نوع` | `fiona.schema.FionaRealType` | دالة |
| `فيونا_ستشيما_فيونا_صحيح_16_نوع` | `fiona.schema.FionaInt16Type` | دالة |
| `فيونا_ستشيما_فيونا_نص_قائمة_نوع` | `fiona.schema.FionaStringListType` | دالة |
| `فيونا_ستشيما_فيونا_نص_نوع` | `fiona.schema.FionaStringType` | دالة |
| `فيونا_ستشيما_فيونا_وقت_نوع` | `fiona.schema.FionaTimeType` | دالة |
| `فيونا_ستشيما_فيونا_ينتيجير_64_نوع` | `fiona.schema.FionaInteger64Type` | دالة |
| `فيونا_ستشيما_فيونا_ينتيجير_نوع` | `fiona.schema.FionaIntegerType` | دالة |
| `فيونا_سيسيون_AWS_سيسيون` | `fiona.session.AWSSession` | دالة |
| `فيونا_سيسيون_AWS_سيسيون_جلب_كريدينتيال_خيارات` | `fiona.session.AWSSession.get_credential_options` | دالة |
| `فيونا_سيسيون_AWS_سيسيون_هاسكريدس` | `fiona.session.AWSSession.hascreds` | دالة |
| `فيونا_سيسيون_GS_سيسيون` | `fiona.session.GSSession` | دالة |
| `فيونا_سيسيون_GS_سيسيون_جلب_كريدينتيال_خيارات` | `fiona.session.GSSession.get_credential_options` | دالة |
| `فيونا_سيسيون_GS_سيسيون_هاسكريدس` | `fiona.session.GSSession.hascreds` | دالة |
| `فيونا_سيسيون_OSS_سيسيون` | `fiona.session.OSSSession` | دالة |
| `فيونا_سيسيون_OSS_سيسيون_جلب_كريدينتيال_خيارات` | `fiona.session.OSSSession.get_credential_options` | دالة |
| `فيونا_سيسيون_OSS_سيسيون_هاسكريدس` | `fiona.session.OSSSession.hascreds` | دالة |
| `فيونا_سيسيون_ازور_سيسيون` | `fiona.session.AzureSession` | دالة |
| `فيونا_سيسيون_ازور_سيسيون_جلب_كريدينتيال_خيارات` | `fiona.session.AzureSession.get_credential_options` | دالة |
| `فيونا_سيسيون_ازور_سيسيون_هاسكريدس` | `fiona.session.AzureSession.hascreds` | دالة |
| `فيونا_سيسيون_دومي_سيسيون` | `fiona.session.DummySession` | دالة |
| `فيونا_سيسيون_دومي_سيسيون_جلب_كريدينتيال_خيارات` | `fiona.session.DummySession.get_credential_options` | دالة |
| `فيونا_سيسيون_دومي_سيسيون_هاسكريدس` | `fiona.session.DummySession.hascreds` | دالة |
| `فيونا_سيسيون_سويفت_سيسيون` | `fiona.session.SwiftSession` | دالة |
| `فيونا_سيسيون_سويفت_سيسيون_جلب_كريدينتيال_خيارات` | `fiona.session.SwiftSession.get_credential_options` | دالة |
| `فيونا_سيسيون_سويفت_سيسيون_هاسكريدس` | `fiona.session.SwiftSession.hascreds` | دالة |
| `فيونا_سيسيون_سيسيون` | `fiona.session.Session` | دالة |
| `فيونا_سيسيون_سيسيون_اوس_ور_دومي` | `fiona.session.Session.aws_or_dummy` | دالة |
| `فيونا_سيسيون_سيسيون_جلب_كريدينتيال_خيارات` | `fiona.session.Session.get_credential_options` | دالة |
| `فيونا_سيسيون_سيسيون_فروم_فوريجن_سيسيون` | `fiona.session.Session.from_foreign_session` | دالة |
| `فيونا_سيسيون_سيسيون_فروم_مسار` | `fiona.session.Session.from_path` | دالة |
| `فيونا_سيسيون_سيسيون_فروم_ينفيرون` | `fiona.session.Session.from_environ` | دالة |
| `فيونا_سيسيون_سيسيون_كلس_فروم_مسار` | `fiona.session.Session.cls_from_path` | دالة |
| `فيونا_سيسيون_سيسيون_هاسكريدس` | `fiona.session.Session.hascreds` | دالة |
| `فيونا_فس_بارس_باثس` | `fiona.vfs.parse_paths` | دالة |
| `فيونا_فس_فاليد_فسي` | `fiona.vfs.valid_vsi` | دالة |
| `فيونا_فس_فسي_مسار` | `fiona.vfs.vsi_path` | دالة |
| `فيونا_فس_هل_ريموت` | `fiona.vfs.is_remote` | دالة |
| `فيونا_فيتوريس_بيناري_بروجيكتابل_بروبيرتي_غلاف` | `fiona.features.binary_projectable_property_wrapper` | دالة |
| `فيونا_فيتوريس_ريدوك_فيتوريس` | `fiona.features.reduce_features` | دالة |
| `فيونا_فيتوريس_طبّق_فيتور` | `fiona.features.map_feature` | دالة |
| `فيونا_فيتوريس_فرّغ` | `fiona.features.dump` | دالة |
| `فيونا_فيتوريس_فونك_مابير` | `fiona.features.FuncMapper` | دالة |
| `فيونا_فيتوريس_فيرتيكس_عدد` | `fiona.features.vertex_count` | دالة |
| `فيونا_فيتوريس_كوليكت` | `fiona.features.collect` | دالة |
| `فيونا_فيتوريس_وناري_بروجيكتابل_بروبيرتي_غلاف` | `fiona.features.unary_projectable_property_wrapper` | دالة |
| `فيونا_فيتوريس_وناري_بروجيكتابل_كونستروكتيف_غلاف` | `fiona.features.unary_projectable_constructive_wrapper` | دالة |
| `فيونا_فيتوريس_يدينتيتي` | `fiona.features.identity` | دالة |
| `فيونا_فيو_خيارات_فاليدات_مولتيلير_ملف_فهرس` | `fiona.fio.options.validate_multilayer_file_index` | دالة |
| `فيونا_فيو_خيارات_كب_لير` | `fiona.fio.options.cb_layer` | دالة |
| `فيونا_فيو_خيارات_كب_مفتاح_فال` | `fiona.fio.options.cb_key_val` | دالة |
| `فيونا_فيو_خيارات_كب_مولتيلير` | `fiona.fio.options.cb_multilayer` | دالة |
| `فيونا_فيو_مين_كونفيجور_تسجيل` | `fiona.fio.main.configure_logging` | دالة |
| `فيونا_فيو_هيلبيرس_ريكورسيف_راوند` | `fiona.fio.helpers.recursive_round` | دالة |
| `فيونا_فيو_هيلبيرس_ماك_لد_كونتيكست` | `fiona.fio.helpers.make_ld_context` | دالة |
| `فيونا_فيو_هيلبيرس_نولابل` | `fiona.fio.helpers.nullable` | دالة |
| `فيونا_فيو_هيلبيرس_وبج_جين` | `fiona.fio.helpers.obj_gen` | دالة |
| `فيونا_فيو_هيلبيرس_يد_ريكورد` | `fiona.fio.helpers.id_record` | دالة |
| `فيونا_فيو_هيلبيرس_يفال_فيتور_يكسبريسيون` | `fiona.fio.helpers.eval_feature_expression` | دالة |
| `فيونا_فيو_ويث_كونتيكست_ينف` | `fiona.fio.with_context_env` | دالة |
| `فيونا_كرس_CRS` | `fiona.crs.CRS` | دالة |
| `فيونا_كرس_CRS_إلى_اوثوريتي` | `fiona.crs.CRS.to_authority` | دالة |
| `فيونا_كرس_CRS_إلى_بروج_4` | `fiona.crs.CRS.to_proj4` | دالة |
| `فيونا_كرس_CRS_إلى_قاموس` | `fiona.crs.CRS.to_dict` | دالة |
| `فيونا_كرس_CRS_إلى_نص` | `fiona.crs.CRS.to_string` | دالة |
| `فيونا_كرس_CRS_إلى_وكت` | `fiona.crs.CRS.to_wkt` | دالة |
| `فيونا_كرس_CRS_إلى_يبسج` | `fiona.crs.CRS.to_epsg` | دالة |
| `فيونا_كرس_CRS_جلب` | `fiona.crs.CRS.get` | دالة |
| `فيونا_كرس_CRS_عناصر` | `fiona.crs.CRS.items` | دالة |
| `فيونا_كرس_CRS_فروم_اوثوريتي` | `fiona.crs.CRS.from_authority` | دالة |
| `فيونا_كرس_CRS_فروم_بروج_4` | `fiona.crs.CRS.from_proj4` | دالة |
| `فيونا_كرس_CRS_فروم_قاموس` | `fiona.crs.CRS.from_dict` | دالة |
| `فيونا_كرس_CRS_فروم_نص` | `fiona.crs.CRS.from_string` | دالة |
| `فيونا_كرس_CRS_فروم_وسير_ينبوت` | `fiona.crs.CRS.from_user_input` | دالة |
| `فيونا_كرس_CRS_فروم_وكت` | `fiona.crs.CRS.from_wkt` | دالة |
| `فيونا_كرس_CRS_فروم_يبسج` | `fiona.crs.CRS.from_epsg` | دالة |
| `فيونا_كرس_CRS_قيم` | `fiona.crs.CRS.values` | دالة |
| `فيونا_كرس_CRS_مفاتيح` | `fiona.crs.CRS.keys` | دالة |
| `فيونا_كومبات_سترينكود` | `fiona.compat.strencode` | دالة |
| `فيونا_لوجوتيلس_سجل_فيلتيرينج` | `fiona.logutils.LogFiltering` | دالة |
| `فيونا_لوجوتيلس_فيلد_سكيب_سجل_صفّي` | `fiona.logutils.FieldSkipLogFilter` | دالة |
| `فيونا_لوجوتيلس_فيلد_سكيب_سجل_صفّي_صفّي` | `fiona.logutils.FieldSkipLogFilter.filter` | دالة |
| `فيونا_ليستدير` | `fiona.listdir` | دالة |
| `فيونا_ليستليرس` | `fiona.listlayers` | دالة |
| `فيونا_موديل_OGR_جيوميتري_نوع` | `fiona.model.OGRGeometryType` | دالة |
| `فيونا_موديل_إلى_قاموس` | `fiona.model.to_dict` | دالة |
| `فيونا_موديل_بروبيرتيس` | `fiona.model.Properties` | دالة |
| `فيونا_موديل_بروبيرتيس_فروم_قاموس` | `fiona.model.Properties.from_dict` | دالة |
| `فيونا_موديل_جيوميتري` | `fiona.model.Geometry` | دالة |
| `فيونا_موديل_جيوميتري_فروم_قاموس` | `fiona.model.Geometry.from_dict` | دالة |
| `فيونا_موديل_ديكود_وبجيكت` | `fiona.model.decode_object` | دالة |
| `فيونا_موديل_فيتور` | `fiona.model.Feature` | دالة |
| `فيونا_موديل_فيتور_فروم_قاموس` | `fiona.model.Feature.from_dict` | دالة |
| `فيونا_موديل_وبجيكت` | `fiona.model.Object` | دالة |
| `فيونا_موديل_وبجيكت_ينكودير` | `fiona.model.ObjectEncoder` | دالة |
| `فيونا_موديل_وبجيكت_ينكودير_افتراضي` | `fiona.model.ObjectEncoder.default` | دالة |
| `فيونا_ميتا_برينت_دريفير_خيارات` | `fiona.meta.print_driver_options` | دالة |
| `فيونا_ميتا_داتاسيت_افتح_خيارات` | `fiona.meta.dataset_open_options` | دالة |
| `فيونا_ميتا_داتاسيت_كريتيون_خيارات` | `fiona.meta.dataset_creation_options` | دالة |
| `فيونا_ميتا_سوبورتس_فسي` | `fiona.meta.supports_vsi` | دالة |
| `فيونا_ميتا_سوبورتيد_سوب_فيلد_أنواع` | `fiona.meta.supported_sub_field_types` | دالة |
| `فيونا_ميتا_سوبورتيد_فيلد_أنواع` | `fiona.meta.supported_field_types` | دالة |
| `فيونا_ميتا_لير_كريتيون_خيارات` | `fiona.meta.layer_creation_options` | دالة |
| `فيونا_ميتا_ميتاداتا_عنصر` | `fiona.meta.MetadataItem` | دالة |
| `فيونا_ميتا_يكستينسيون` | `fiona.meta.extension` | دالة |
| `فيونا_ميتا_يكستينسيونس` | `fiona.meta.extensions` | دالة |
| `فيونا_وجريكست_JSON_فيلد` | `fiona.ogrext.JSONField` | دالة |
| `فيونا_وجريكست_OGR_فيتور_بويلدير` | `fiona.ogrext.OGRFeatureBuilder` | دالة |
| `فيونا_وجريكست_TZ` | `fiona.ogrext.TZ` | دالة |
| `فيونا_وجريكست_TZ_وتكوفسيت` | `fiona.ogrext.TZ.utcoffset` | دالة |
| `فيونا_وجريكست_بولين_فيلد` | `fiona.ogrext.BooleanField` | دالة |
| `فيونا_وجريكست_بيناري_فيلد` | `fiona.ogrext.BinaryField` | دالة |
| `فيونا_وجريكست_تاريخ_فيلد` | `fiona.ogrext.DateField` | دالة |
| `فيونا_وجريكست_تاريخ_وقت_فيلد` | `fiona.ogrext.DateTimeField` | دالة |
| `فيونا_وجريكست_ريل_فيلد` | `fiona.ogrext.RealField` | دالة |
| `فيونا_وجريكست_سيسيون` | `fiona.ogrext.Session` | دالة |
| `فيونا_وجريكست_سيسيون_إيقاف` | `fiona.ogrext.Session.stop` | دالة |
| `فيونا_وجريكست_سيسيون_بدء` | `fiona.ogrext.Session.start` | دالة |
| `فيونا_وجريكست_سيسيون_تاجس` | `fiona.ogrext.Session.tags` | دالة |
| `فيونا_وجريكست_سيسيون_جلب` | `fiona.ogrext.Session.get` | دالة |
| `فيونا_وجريكست_سيسيون_جلب_تاج_عنصر` | `fiona.ogrext.Session.get_tag_item` | دالة |
| `فيونا_وجريكست_سيسيون_جلب_دريفير` | `fiona.ogrext.Session.get_driver` | دالة |
| `فيونا_وجريكست_سيسيون_جلب_ستشيما` | `fiona.ogrext.Session.get_schema` | دالة |
| `فيونا_وجريكست_سيسيون_جلب_طول` | `fiona.ogrext.Session.get_length` | دالة |
| `فيونا_وجريكست_سيسيون_جلب_فيتور` | `fiona.ogrext.Session.get_feature` | دالة |
| `فيونا_وجريكست_سيسيون_جلب_فيلينكودينج` | `fiona.ogrext.Session.get_fileencoding` | دالة |
| `فيونا_وجريكست_سيسيون_جلب_كرس` | `fiona.ogrext.Session.get_crs` | دالة |
| `فيونا_وجريكست_سيسيون_جلب_كرس_وكت` | `fiona.ogrext.Session.get_crs_wkt` | دالة |
| `فيونا_وجريكست_سيسيون_جلب_يكستينت` | `fiona.ogrext.Session.get_extent` | دالة |
| `فيونا_وجريكست_سيسيون_يساكتيف` | `fiona.ogrext.Session.isactive` | دالة |
| `فيونا_وجريكست_سيسيون_يملك_فيتور` | `fiona.ogrext.Session.has_feature` | دالة |
| `فيونا_وجريكست_صحيح_16_فيلد` | `fiona.ogrext.Int16Field` | دالة |
| `فيونا_وجريكست_عناصر_مكرر` | `fiona.ogrext.ItemsIterator` | دالة |
| `فيونا_وجريكست_فيتور_بويلدير` | `fiona.ogrext.FeatureBuilder` | دالة |
| `فيونا_وجريكست_مجرد_فيلد` | `fiona.ogrext.AbstractField` | دالة |
| `فيونا_وجريكست_مفاتيح_مكرر` | `fiona.ogrext.KeysIterator` | دالة |
| `فيونا_وجريكست_مكرر` | `fiona.ogrext.Iterator` | دالة |
| `فيونا_وجريكست_ميموري_ملف_أساس` | `fiona.ogrext.MemoryFileBase` | دالة |
| `فيونا_وجريكست_ميموري_ملف_أساس_أغلق` | `fiona.ogrext.MemoryFileBase.close` | دالة |
| `فيونا_وجريكست_ميموري_ملف_أساس_ابحث` | `fiona.ogrext.MemoryFileBase.seek` | دالة |
| `فيونا_وجريكست_ميموري_ملف_أساس_اقرأ` | `fiona.ogrext.MemoryFileBase.read` | دالة |
| `فيونا_وجريكست_ميموري_ملف_أساس_اكتب` | `fiona.ogrext.MemoryFileBase.write` | دالة |
| `فيونا_وجريكست_ميموري_ملف_أساس_تيل` | `fiona.ogrext.MemoryFileBase.tell` | دالة |
| `فيونا_وجريكست_ميموري_ملف_أساس_جيتبوفير` | `fiona.ogrext.MemoryFileBase.getbuffer` | دالة |
| `فيونا_وجريكست_ميموري_ملف_أساس_يكسيستس` | `fiona.ogrext.MemoryFileBase.exists` | دالة |
| `فيونا_وجريكست_نص_فيلد` | `fiona.ogrext.StringField` | دالة |
| `فيونا_وجريكست_نص_قائمة_فيلد` | `fiona.ogrext.StringListField` | دالة |
| `فيونا_وجريكست_وريتينج_سيسيون` | `fiona.ogrext.WritingSession` | دالة |
| `فيونا_وجريكست_وريتينج_سيسيون_بدء` | `fiona.ogrext.WritingSession.start` | دالة |
| `فيونا_وجريكست_وريتينج_سيسيون_تزامن` | `fiona.ogrext.WritingSession.sync` | دالة |
| `فيونا_وجريكست_وريتينج_سيسيون_حدّث_تاج_عنصر` | `fiona.ogrext.WritingSession.update_tag_item` | دالة |
| `فيونا_وجريكست_وريتينج_سيسيون_حدّث_تاجس` | `fiona.ogrext.WritingSession.update_tags` | دالة |
| `فيونا_وجريكست_وريتينج_سيسيون_وريتيريكس` | `fiona.ogrext.WritingSession.writerecs` | دالة |
| `فيونا_وجريكست_وقت_فيلد` | `fiona.ogrext.TimeField` | دالة |
| `فيونا_وجريكست_ينتيجير_64_فيلد` | `fiona.ogrext.Integer64Field` | دالة |
| `فيونا_وجريكست_ينتيجير_فيلد` | `fiona.ogrext.IntegerField` | دالة |
| `فيونا_يرورس_CRS_خطأ` | `fiona.errors.CRSError` | دالة |
| `فيونا_يرورس_GDAL_فيرسيون_خطأ` | `fiona.errors.GDALVersionError` | دالة |
| `فيونا_يرورس_اتريبوت_صفّي_خطأ` | `fiona.errors.AttributeFilterError` | دالة |
| `فيونا_يرورس_بيانات_IO_خطأ` | `fiona.errors.DataIOError` | دالة |
| `فيونا_يرورس_ترانساكتيون_خطأ` | `fiona.errors.TransactionError` | دالة |
| `فيونا_يرورس_ترانسفورم_خطأ` | `fiona.errors.TransformError` | دالة |
| `فيونا_يرورس_جيوميتري_نوع_فاليداتيون_خطأ` | `fiona.errors.GeometryTypeValidationError` | دالة |
| `فيونا_يرورس_داتاسيت_احذف_خطأ` | `fiona.errors.DatasetDeleteError` | دالة |
| `فيونا_يرورس_دريفير_IO_خطأ` | `fiona.errors.DriverIOError` | دالة |
| `فيونا_يرورس_دريفير_خطأ` | `fiona.errors.DriverError` | دالة |
| `فيونا_يرورس_دريفير_سوبورت_خطأ` | `fiona.errors.DriverSupportError` | دالة |
| `فيونا_يرورس_ريدوك_خطأ` | `fiona.errors.ReduceError` | دالة |
| `فيونا_يرورس_ستشيما_خطأ` | `fiona.errors.SchemaError` | دالة |
| `فيونا_يرورس_فيتور_وارنينج` | `fiona.errors.FeatureWarning` | دالة |
| `فيونا_يرورس_فيلد_اسم_ينكود_خطأ` | `fiona.errors.FieldNameEncodeError` | دالة |
| `فيونا_يرورس_فيونا_خطأ` | `fiona.errors.FionaError` | دالة |
| `فيونا_يرورس_فيونا_ديبريكاتيون_وارنينج` | `fiona.errors.FionaDeprecationWarning` | دالة |
| `فيونا_يرورس_فيونا_قيمة_خطأ` | `fiona.errors.FionaValueError` | دالة |
| `فيونا_يرورس_مسار_خطأ` | `fiona.errors.PathError` | دالة |
| `فيونا_يرورس_وبينير_ريجيستراتيون_خطأ` | `fiona.errors.OpenerRegistrationError` | دالة |
| `فيونا_يرورس_ونسوبورتيد_جيوميتري_نوع_خطأ` | `fiona.errors.UnsupportedGeometryTypeError` | دالة |
| `فيونا_يرورس_ونسوبورتيد_وبيراتيون` | `fiona.errors.UnsupportedOperation` | دالة |
| `فيونا_يرورس_ينف_خطأ` | `fiona.errors.EnvError` | دالة |
| `فيونا_ينسبيكتور_مين` | `fiona.inspector.main` | دالة |
| `فيونا_ينف_GDAL_فيرسيون` | `fiona.env.GDALVersion` | دالة |
| `فيونا_ينف_GDAL_فيرسيون_بارس` | `fiona.env.GDALVersion.parse` | دالة |
| `فيونا_ينف_GDAL_فيرسيون_رونتيم` | `fiona.env.GDALVersion.runtime` | دالة |
| `فيونا_ينف_GDAL_فيرسيون_عند_ليست` | `fiona.env.GDALVersion.at_least` | دالة |
| `فيونا_ينف_ثريد_ينف` | `fiona.env.ThreadEnv` | دالة |
| `فيونا_ينف_جيتينف` | `fiona.env.getenv` | دالة |
| `فيونا_ينف_ديفينف` | `fiona.env.defenv` | دالة |
| `فيونا_ينف_ديلينف` | `fiona.env.delenv` | دالة |
| `فيونا_ينف_ريكوير_جدال_فيرسيون` | `fiona.env.require_gdal_version` | دالة |
| `فيونا_ينف_سيتينف` | `fiona.env.setenv` | دالة |
| `فيونا_ينف_نول_كونتيكست_ماناجير` | `fiona.env.NullContextManager` | دالة |
| `فيونا_ينف_هاسكريدس` | `fiona.env.hascreds` | دالة |
| `فيونا_ينف_هاسينف` | `fiona.env.hasenv` | دالة |
| `فيونا_ينف_ينسور_ينف` | `fiona.env.ensure_env` | دالة |
| `فيونا_ينف_ينسور_ينف_ويث_كريدينتيالس` | `fiona.env.ensure_env_with_credentials` | دالة |
| `فيونا_ينف_ينف` | `fiona.env.Env` | دالة |
| `فيونا_ينف_ينف_افتراضي_خيارات` | `fiona.env.Env.default_options` | دالة |
| `فيونا_ينف_ينف_دريفيرس` | `fiona.env.Env.drivers` | دالة |
| `فيونا_ينف_ينف_فروم_ديفاولتس` | `fiona.env.Env.from_defaults` | دالة |
| `فيونا_ينف_ينف_كتكس_يف_نيديد` | `fiona.env.env_ctx_if_needed` | دالة |
| `فيونا_ينف_ينف_كريدينتياليز` | `fiona.env.Env.credentialize` | دالة |
| `فيونا_ينومس_وكت_فيرسيون` | `fiona.enums.WktVersion` | دالة |
| `فيونا_يو_اضمم_ميموري_ملف` | `fiona.io.ZipMemoryFile` | دالة |
| `فيونا_يو_اضمم_ميموري_ملف_افتح` | `fiona.io.ZipMemoryFile.open` | دالة |
| `فيونا_يو_ميموري_ملف` | `fiona.io.MemoryFile` | دالة |
| `فيونا_يو_ميموري_ملف_افتح` | `fiona.io.MemoryFile.open` | دالة |
| `فيونا_يو_ميموري_ملف_ليستدير` | `fiona.io.MemoryFile.listdir` | دالة |
| `فيونا_يو_ميموري_ملف_ليستليرس` | `fiona.io.MemoryFile.listlayers` | دالة |
| `فيونا_ميتا_ميتاداتا_عنصر_LAYER_كريتيون_خيار_LIST` | `fiona.meta.MetadataItem.LAYER_CREATION_OPTION_LIST` | ثابت |
| `فيونا_ميتا_ميتاداتا_عنصر_NOT_NULL_جيوميتري_فيلدس` | `fiona.meta.MetadataItem.NOT_NULL_GEOMETRY_FIELDS` | ثابت |
| `فيونا_ميتا_ميتاداتا_عنصر_NOT_NULL_فيلدس` | `fiona.meta.MetadataItem.NOT_NULL_FIELDS` | ثابت |
| `فيونا_ميتا_ميتاداتا_عنصر_OPEN` | `fiona.meta.MetadataItem.OPEN` | ثابت |
| `فيونا_ميتا_ميتاداتا_عنصر_إنشاء` | `fiona.meta.MetadataItem.CREATE` | ثابت |
| `فيونا_ميتا_ميتاداتا_عنصر_افتراضي_فيلدس` | `fiona.meta.MetadataItem.DEFAULT_FIELDS` | ثابت |
| `فيونا_ميتا_ميتاداتا_عنصر_داتاسيت_OPEN_خيارات` | `fiona.meta.MetadataItem.DATASET_OPEN_OPTIONS` | ثابت |
| `فيونا_ميتا_ميتاداتا_عنصر_فريد_فيلدس` | `fiona.meta.MetadataItem.UNIQUE_FIELDS` | ثابت |
| `فيونا_ميتا_ميتاداتا_عنصر_فيرتوال_IO` | `fiona.meta.MetadataItem.VIRTUAL_IO` | ثابت |
| `فيونا_ميتا_ميتاداتا_عنصر_كريتيون_FIELD_DATA_SUB_TYPES` | `fiona.meta.MetadataItem.CREATION_FIELD_DATA_SUB_TYPES` | ثابت |
| `فيونا_ميتا_ميتاداتا_عنصر_كريتيون_FIELD_DATA_TYPES` | `fiona.meta.MetadataItem.CREATION_FIELD_DATA_TYPES` | ثابت |
| `فيونا_ميتا_ميتاداتا_عنصر_كريتيون_خيار_LIST` | `fiona.meta.MetadataItem.CREATION_OPTION_LIST` | ثابت |
| `فيونا_ميتا_ميتاداتا_عنصر_يكستينسيون` | `fiona.meta.MetadataItem.EXTENSION` | ثابت |
| `فيونا_ميتا_ميتاداتا_عنصر_يكستينسيونس` | `fiona.meta.MetadataItem.EXTENSIONS` | ثابت |
| `فيونا_وجريكست_افتراضي_ترانساكتيون_SIZE` | `fiona.ogrext.DEFAULT_TRANSACTION_SIZE` | ثابت |
| `فيونا_وجريكست_وجرير_NONE` | `fiona.ogrext.OGRERR_NONE` | ثابت |
| `فيونا_وجريكست_وجرير_NOT_يناوغ_DATA` | `fiona.ogrext.OGRERR_NOT_ENOUGH_DATA` | ثابت |
| `فيونا_وجريكست_وجرير_NOT_يناوغ_ميموري` | `fiona.ogrext.OGRERR_NOT_ENOUGH_MEMORY` | ثابت |
| `فيونا_وجريكست_وجرير_فيلور` | `fiona.ogrext.OGRERR_FAILURE` | ثابت |
| `فيونا_وجريكست_وجرير_كوروبت_DATA` | `fiona.ogrext.OGRERR_CORRUPT_DATA` | ثابت |
| `فيونا_وجريكست_وجرير_ونسوبورتيد_SRS` | `fiona.ogrext.OGRERR_UNSUPPORTED_SRS` | ثابت |
| `فيونا_وجريكست_وجرير_ونسوبورتيد_جيوميتري_TYPE` | `fiona.ogrext.OGRERR_UNSUPPORTED_GEOMETRY_TYPE` | ثابت |
| `فيونا_وجريكست_وجرير_ونسوبورتيد_وبيراتيون` | `fiona.ogrext.OGRERR_UNSUPPORTED_OPERATION` | ثابت |
| `فيونا_وجريكست_وجرير_ينفاليد_هاندل` | `fiona.ogrext.OGRERR_INVALID_HANDLE` | ثابت |
