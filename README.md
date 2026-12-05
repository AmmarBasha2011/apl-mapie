# مكتبة mapie للغة APL

مكتبة mapie للغة APL. كلمات عربية للغة APL تلف حزمة Python الحقيقية `mapie`.

## التثبيت

```
عمار مكتبة تحميل mapie
```

أو من داخل مشروعك:

```apl
استورد mapie
```

## الاستخدام

المكتبة بتلف حزمة Python اسمها `mapie`، فلازم تكون متسطبة:

```
pip install MAPIE
```

## الكلمات اللي بتضيفها

**265 عنصراً عربياً** (الدوال: 254، الثوابت: 11).

| الكلمة | تقابل في Python | النوع |
|---|---|---|
| `مابي_اجريجاتيون_فونكتيونس_اجريجات_كل` | `mapie.aggregation_functions.aggregate_all` | دالة |
| `مابي_اجريجاتيون_فونكتيونس_في_1_D` | `mapie.aggregation_functions.phi1D` | دالة |
| `مابي_اجريجاتيون_فونكتيونس_في_2_D` | `mapie.aggregation_functions.phi2D` | دالة |
| `مابي_ريجريسيون_ريجريسيون_جاكنيف_بعد_بوتستراب_ريجريسور` | `mapie.regression.regression.JackknifeAfterBootstrapRegressor` | دالة |
| `مابي_ريجريسيون_ريجريسيون_جاكنيف_بعد_بوتستراب_ريجريسور_بريديكت` | `mapie.regression.regression.JackknifeAfterBootstrapRegressor.predict` | دالة |
| `مابي_ريجريسيون_ريجريسيون_جاكنيف_بعد_بوتستراب_ريجريسور_بريديكت_ينتيرفال` | `mapie.regression.regression.JackknifeAfterBootstrapRegressor.predict_interval` | دالة |
| `مابي_ريجريسيون_ريجريسيون_جاكنيف_بعد_بوتستراب_ريجريسور_ريسيت` | `mapie.regression.regression.JackknifeAfterBootstrapRegressor.reset` | دالة |
| `مابي_ريجريسيون_ريجريسيون_جاكنيف_بعد_بوتستراب_ريجريسور_فيت_كونفورماليز` | `mapie.regression.regression.JackknifeAfterBootstrapRegressor.fit_conformalize` | دالة |
| `مابي_ريجريسيون_ريجريسيون_قسّم_كونفورمال_ريجريسور` | `mapie.regression.regression.SplitConformalRegressor` | دالة |
| `مابي_ريجريسيون_ريجريسيون_قسّم_كونفورمال_ريجريسور_بريديكت` | `mapie.regression.regression.SplitConformalRegressor.predict` | دالة |
| `مابي_ريجريسيون_ريجريسيون_قسّم_كونفورمال_ريجريسور_بريديكت_ينتيرفال` | `mapie.regression.regression.SplitConformalRegressor.predict_interval` | دالة |
| `مابي_ريجريسيون_ريجريسيون_قسّم_كونفورمال_ريجريسور_فيت` | `mapie.regression.regression.SplitConformalRegressor.fit` | دالة |
| `مابي_ريجريسيون_ريجريسيون_قسّم_كونفورمال_ريجريسور_كونفورماليز` | `mapie.regression.regression.SplitConformalRegressor.conformalize` | دالة |
| `مابي_ريجريسيون_ريجريسيون_كروس_كونفورمال_ريجريسور` | `mapie.regression.regression.CrossConformalRegressor` | دالة |
| `مابي_ريجريسيون_ريجريسيون_كروس_كونفورمال_ريجريسور_بريديكت` | `mapie.regression.regression.CrossConformalRegressor.predict` | دالة |
| `مابي_ريجريسيون_ريجريسيون_كروس_كونفورمال_ريجريسور_بريديكت_ينتيرفال` | `mapie.regression.regression.CrossConformalRegressor.predict_interval` | دالة |
| `مابي_ريجريسيون_ريجريسيون_كروس_كونفورمال_ريجريسور_ريسيت` | `mapie.regression.regression.CrossConformalRegressor.reset` | دالة |
| `مابي_ريجريسيون_ريجريسيون_كروس_كونفورمال_ريجريسور_فيت_كونفورماليز` | `mapie.regression.regression.CrossConformalRegressor.fit_conformalize` | دالة |
| `مابي_ريجريسيون_كوانتيل_ريجريسيون_كروس_كونفورماليزيد_كوانتيل_ريجريسور` | `mapie.regression.quantile_regression.CrossConformalizedQuantileRegressor` | دالة |
| `مابي_ريجريسيون_كوانتيل_ريجريسيون_كروس_كونفورماليزيد_كوانتيل_ريجريسور_بريديكت` | `mapie.regression.quantile_regression.CrossConformalizedQuantileRegressor.predict` | دالة |
| `مابي_ريجريسيون_كوانتيل_ريجريسيون_كروس_كونفورماليزيد_كوانتيل_ريجريسور_بريديكت_ينتيرفال` | `mapie.regression.quantile_regression.CrossConformalizedQuantileRegressor.predict_interval` | دالة |
| `مابي_ريجريسيون_كوانتيل_ريجريسيون_كروس_كونفورماليزيد_كوانتيل_ريجريسور_فيت_كونفورماليز` | `mapie.regression.quantile_regression.CrossConformalizedQuantileRegressor.fit_conformalize` | دالة |
| `مابي_ريجريسيون_كوانتيل_ريجريسيون_كونفورماليزيد_كوانتيل_ريجريسور` | `mapie.regression.quantile_regression.ConformalizedQuantileRegressor` | دالة |
| `مابي_ريجريسيون_كوانتيل_ريجريسيون_كونفورماليزيد_كوانتيل_ريجريسور_بريديكت` | `mapie.regression.quantile_regression.ConformalizedQuantileRegressor.predict` | دالة |
| `مابي_ريجريسيون_كوانتيل_ريجريسيون_كونفورماليزيد_كوانتيل_ريجريسور_بريديكت_ينتيرفال` | `mapie.regression.quantile_regression.ConformalizedQuantileRegressor.predict_interval` | دالة |
| `مابي_ريجريسيون_كوانتيل_ريجريسيون_كونفورماليزيد_كوانتيل_ريجريسور_فيت` | `mapie.regression.quantile_regression.ConformalizedQuantileRegressor.fit` | دالة |
| `مابي_ريجريسيون_كوانتيل_ريجريسيون_كونفورماليزيد_كوانتيل_ريجريسور_كونفورماليز` | `mapie.regression.quantile_regression.ConformalizedQuantileRegressor.conformalize` | دالة |
| `مابي_ريجريسيون_وقت_سيريس_ريجريسيون_وقت_سيريس_ريجريسور` | `mapie.regression.time_series_regression.TimeSeriesRegressor` | دالة |
| `مابي_ريجريسيون_وقت_سيريس_ريجريسيون_وقت_سيريس_ريجريسور_ادابت_كونفورمال_ينفيرينك` | `mapie.regression.time_series_regression.TimeSeriesRegressor.adapt_conformal_inference` | دالة |
| `مابي_ريجريسيون_وقت_سيريس_ريجريسيون_وقت_سيريس_ريجريسور_بريديكت` | `mapie.regression.time_series_regression.TimeSeriesRegressor.predict` | دالة |
| `مابي_ريجريسيون_وقت_سيريس_ريجريسيون_وقت_سيريس_ريجريسور_حدّث` | `mapie.regression.time_series_regression.TimeSeriesRegressor.update` | دالة |
| `مابي_ريجريسيون_وقت_سيريس_ريجريسيون_وقت_سيريس_ريجريسور_ضبط_بريديكت_ريكويست` | `mapie.regression.time_series_regression.TimeSeriesRegressor.set_predict_request` | دالة |
| `مابي_ريجريسيون_وقت_سيريس_ريجريسيون_وقت_سيريس_ريجريسور_ضبط_سكور_ريكويست` | `mapie.regression.time_series_regression.TimeSeriesRegressor.set_score_request` | دالة |
| `مابي_ريجريسيون_وقت_سيريس_ريجريسيون_وقت_سيريس_ريجريسور_ضبط_فيت_ريكويست` | `mapie.regression.time_series_regression.TimeSeriesRegressor.set_fit_request` | دالة |
| `مابي_ريسك_كونترول_بيناري_كلاسيفيكاتيون_بيناري_كلاسيفيكاتيون_كونترولير` | `mapie.risk_control.binary_classification.BinaryClassificationController` | دالة |
| `مابي_ريسك_كونترول_بيناري_كلاسيفيكاتيون_بيناري_كلاسيفيكاتيون_كونترولير_كاليبرات` | `mapie.risk_control.binary_classification.BinaryClassificationController.calibrate` | دالة |
| `مابي_ريسك_كونترول_ريسكس_بويلد_بريسيسيون_وفر` | `mapie.risk_control.risks.build_precision_ovr` | دالة |
| `مابي_ريسك_كونترول_ريسكس_بويلد_ريكال_وفر` | `mapie.risk_control.risks.build_recall_ovr` | دالة |
| `مابي_ريسك_كونترول_ريسكس_بيناري_ريسك` | `mapie.risk_control.risks.BinaryRisk` | دالة |
| `مابي_ريسك_كونترول_ريسكس_بيناري_كلاسيفيكاتيون_ريسك` | `mapie.risk_control.risks.BinaryClassificationRisk` | دالة |
| `مابي_ريسك_كونترول_ريسكس_ريسك_لوس` | `mapie.risk_control.risks.RiskLoss` | دالة |
| `مابي_ريسك_كونترول_ريسكس_كلاس_سبيسيفيك_ريسك` | `mapie.risk_control.risks.ClassSpecificRisk` | دالة |
| `مابي_ريسك_كونترول_ريسكس_كونتينواوس_ريسك` | `mapie.risk_control.risks.ContinuousRisk` | دالة |
| `مابي_ريسك_كونترول_سيمانتيك_سيجمينتاتيون_سيمانتيك_سيجمينتاتيون_كونترولير` | `mapie.risk_control.semantic_segmentation.SemanticSegmentationController` | دالة |
| `مابي_ريسك_كونترول_سيمانتيك_سيجمينتاتيون_سيمانتيك_سيجمينتاتيون_كونترولير_بريديكت` | `mapie.risk_control.semantic_segmentation.SemanticSegmentationController.predict` | دالة |
| `مابي_ريسك_كونترول_فوير_كونترول_FWER_بروسيدور` | `mapie.risk_control.fwer_control.FWERProcedure` | دالة |
| `مابي_ريسك_كونترول_فوير_كونترول_FWER_بروسيدور_شغّل` | `mapie.risk_control.fwer_control.FWERProcedure.run` | دالة |
| `مابي_ريسك_كونترول_فوير_كونترول_FWER_بونفيروني_كوريكتيون` | `mapie.risk_control.fwer_control.FWERBonferroniCorrection` | دالة |
| `مابي_ريسك_كونترول_فوير_كونترول_FWER_بونفيروني_كوريكتيون_شغّل` | `mapie.risk_control.fwer_control.FWERBonferroniCorrection.run` | دالة |
| `مابي_ريسك_كونترول_فوير_كونترول_FWER_بونفيروني_هولم` | `mapie.risk_control.fwer_control.FWERBonferroniHolm` | دالة |
| `مابي_ريسك_كونترول_فوير_كونترول_FWER_ثابت_تسلسل_تيستينج` | `mapie.risk_control.fwer_control.FWERFixedSequenceTesting` | دالة |
| `مابي_ريسك_كونترول_فوير_كونترول_كونترول_فوير` | `mapie.risk_control.fwer_control.control_fwer` | دالة |
| `مابي_ريسك_كونترول_مولتي_كلاسيفيكاتيون_مولتي_كلاسيفيكاتيون_LTT_كونترولير` | `mapie.risk_control.multi_classification.MultiClassificationLTTController` | دالة |
| `مابي_ريسك_كونترول_مولتي_كلاسيفيكاتيون_مولتي_كلاسيفيكاتيون_LTT_كونترولير_كاليبرات` | `mapie.risk_control.multi_classification.MultiClassificationLTTController.calibrate` | دالة |
| `مابي_ريسك_كونترول_مولتي_لابيل_كلاسيفيكاتيون_مولتي_لابيل_كلاسيفيكاتيون_كونترولير` | `mapie.risk_control.multi_label_classification.MultiLabelClassificationController` | دالة |
| `مابي_ريسك_كونترول_مولتي_لابيل_كلاسيفيكاتيون_مولتي_لابيل_كلاسيفيكاتيون_كونترولير_بريديكت` | `mapie.risk_control.multi_label_classification.MultiLabelClassificationController.predict` | دالة |
| `مابي_ريسك_كونترول_مولتي_لابيل_كلاسيفيكاتيون_مولتي_لابيل_كلاسيفيكاتيون_كونترولير_كاليبرات` | `mapie.risk_control.multi_label_classification.MultiLabelClassificationController.calibrate` | دالة |
| `مابي_ريسك_كونترول_مولتي_لابيل_كلاسيفيكاتيون_مولتي_لابيل_كلاسيفيكاتيون_كونترولير_كومبوت_بيست_بريديكت_بارام` | `mapie.risk_control.multi_label_classification.MultiLabelClassificationController.compute_best_predict_param` | دالة |
| `مابي_ريسك_كونترول_مولتي_لابيل_كلاسيفيكاتيون_مولتي_لابيل_كلاسيفيكاتيون_كونترولير_كومبوت_ريسكس` | `mapie.risk_control.multi_label_classification.MultiLabelClassificationController.compute_risks` | دالة |
| `مابي_ريسك_كونترول_ميثودس_جد_بريسيسيون_بيست_بريديكت_بارام` | `mapie.risk_control.methods.find_precision_best_predict_param` | دالة |
| `مابي_ريسك_كونترول_ميثودس_جد_بيست_بريديكت_بارام` | `mapie.risk_control.methods.find_best_predict_param` | دالة |
| `مابي_ريسك_كونترول_ميثودس_جلب_ر_هات_زائد` | `mapie.risk_control.methods.get_r_hat_plus` | دالة |
| `مابي_ريسك_كونترول_ميثودس_كومبوت_هويفدينج_بينتكوس_ب_قيمة` | `mapie.risk_control.methods.compute_hoeffding_bentkus_p_value` | دالة |
| `مابي_سوبسامبل_بلوك_بوتستراب` | `mapie.subsample.BlockBootstrap` | دالة |
| `مابي_سوبسامبل_بلوك_بوتستراب_جلب_ن_سبليتس` | `mapie.subsample.BlockBootstrap.get_n_splits` | دالة |
| `مابي_سوبسامبل_بلوك_بوتستراب_قسّم` | `mapie.subsample.BlockBootstrap.split` | دالة |
| `مابي_سوبسامبل_سوبسامبل` | `mapie.subsample.Subsample` | دالة |
| `مابي_سوبسامبل_سوبسامبل_جلب_ن_سبليتس` | `mapie.subsample.Subsample.get_n_splits` | دالة |
| `مابي_سوبسامبل_سوبسامبل_قسّم` | `mapie.subsample.Subsample.split` | دالة |
| `مابي_كاليبراتيون_توب_لابيل_كاليبراتور` | `mapie.calibration.TopLabelCalibrator` | دالة |
| `مابي_كاليبراتيون_توب_لابيل_كاليبراتور_بريديكت` | `mapie.calibration.TopLabelCalibrator.predict` | دالة |
| `مابي_كاليبراتيون_توب_لابيل_كاليبراتور_بريديكت_بروبا` | `mapie.calibration.TopLabelCalibrator.predict_proba` | دالة |
| `مابي_كاليبراتيون_توب_لابيل_كاليبراتور_ضبط_سكور_ريكويست` | `mapie.calibration.TopLabelCalibrator.set_score_request` | دالة |
| `مابي_كاليبراتيون_توب_لابيل_كاليبراتور_ضبط_فيت_ريكويست` | `mapie.calibration.TopLabelCalibrator.set_fit_request` | دالة |
| `مابي_كاليبراتيون_توب_لابيل_كاليبراتور_فيت` | `mapie.calibration.TopLabelCalibrator.fit` | دالة |
| `مابي_كاليبراتيون_فين_ابيرس_كاليبراتور` | `mapie.calibration.VennAbersCalibrator` | دالة |
| `مابي_كاليبراتيون_فين_ابيرس_كاليبراتور_بريديكت` | `mapie.calibration.VennAbersCalibrator.predict` | دالة |
| `مابي_كاليبراتيون_فين_ابيرس_كاليبراتور_بريديكت_بروبا` | `mapie.calibration.VennAbersCalibrator.predict_proba` | دالة |
| `مابي_كاليبراتيون_فين_ابيرس_كاليبراتور_ضبط_بريديكت_بروبا_ريكويست` | `mapie.calibration.VennAbersCalibrator.set_predict_proba_request` | دالة |
| `مابي_كاليبراتيون_فين_ابيرس_كاليبراتور_ضبط_بريديكت_ريكويست` | `mapie.calibration.VennAbersCalibrator.set_predict_request` | دالة |
| `مابي_كاليبراتيون_فين_ابيرس_كاليبراتور_ضبط_سكور_ريكويست` | `mapie.calibration.VennAbersCalibrator.set_score_request` | دالة |
| `مابي_كاليبراتيون_فين_ابيرس_كاليبراتور_ضبط_فيت_ريكويست` | `mapie.calibration.VennAbersCalibrator.set_fit_request` | دالة |
| `مابي_كاليبراتيون_فين_ابيرس_كاليبراتور_فيت` | `mapie.calibration.VennAbersCalibrator.fit` | دالة |
| `مابي_كلاسيفيكاتيون_قسّم_كونفورمال_كلاسيفير` | `mapie.classification.SplitConformalClassifier` | دالة |
| `مابي_كلاسيفيكاتيون_قسّم_كونفورمال_كلاسيفير_بريديكت` | `mapie.classification.SplitConformalClassifier.predict` | دالة |
| `مابي_كلاسيفيكاتيون_قسّم_كونفورمال_كلاسيفير_بريديكت_ضبط` | `mapie.classification.SplitConformalClassifier.predict_set` | دالة |
| `مابي_كلاسيفيكاتيون_قسّم_كونفورمال_كلاسيفير_فيت` | `mapie.classification.SplitConformalClassifier.fit` | دالة |
| `مابي_كلاسيفيكاتيون_قسّم_كونفورمال_كلاسيفير_كونفورماليز` | `mapie.classification.SplitConformalClassifier.conformalize` | دالة |
| `مابي_كلاسيفيكاتيون_كروس_كونفورمال_كلاسيفير` | `mapie.classification.CrossConformalClassifier` | دالة |
| `مابي_كلاسيفيكاتيون_كروس_كونفورمال_كلاسيفير_بريديكت` | `mapie.classification.CrossConformalClassifier.predict` | دالة |
| `مابي_كلاسيفيكاتيون_كروس_كونفورمال_كلاسيفير_بريديكت_ضبط` | `mapie.classification.CrossConformalClassifier.predict_set` | دالة |
| `مابي_كلاسيفيكاتيون_كروس_كونفورمال_كلاسيفير_ريسيت` | `mapie.classification.CrossConformalClassifier.reset` | دالة |
| `مابي_كلاسيفيكاتيون_كروس_كونفورمال_كلاسيفير_فيت_كونفورماليز` | `mapie.classification.CrossConformalClassifier.fit_conformalize` | دالة |
| `مابي_كونديتيونال_كونفورمال_بريديكتيون_بيناري_سيرتش` | `mapie.conditional_conformal_prediction.binary_search` | دالة |
| `مابي_كونديتيونال_كونفورمال_بريديكتيون_سيتوب_كفكس_بروبليم` | `mapie.conditional_conformal_prediction.setup_cvx_problem` | دالة |
| `مابي_كونديتيونال_كونفورمال_بريديكتيون_فينيش_دوال_سيتوب` | `mapie.conditional_conformal_prediction.finish_dual_setup` | دالة |
| `مابي_كونديتيونال_كونفورمال_بريديكتيون_كونديتيونال_قسّم_كونفورمال_ريجريسور` | `mapie.conditional_conformal_prediction.ConditionalSplitConformalRegressor` | دالة |
| `مابي_كونديتيونال_كونفورمال_بريديكتيون_كونديتيونال_قسّم_كونفورمال_ريجريسور_بريديكت_ينتيرفال` | `mapie.conditional_conformal_prediction.ConditionalSplitConformalRegressor.predict_interval` | دالة |
| `مابي_كونديتيونال_كونفورمال_بريديكتيون_كونديتيونال_قسّم_كونفورمال_ريجريسور_كونفورماليز` | `mapie.conditional_conformal_prediction.ConditionalSplitConformalRegressor.conformalize` | دالة |
| `مابي_كونديتيونال_كونفورمال_بريديكتيون_كونديتيونال_قسّم_كونفورمال_كلاسيفير` | `mapie.conditional_conformal_prediction.ConditionalSplitConformalClassifier` | دالة |
| `مابي_كونديتيونال_كونفورمال_بريديكتيون_كونديتيونال_قسّم_كونفورمال_كلاسيفير_بريديكت_ضبط` | `mapie.conditional_conformal_prediction.ConditionalSplitConformalClassifier.predict_set` | دالة |
| `مابي_كونديتيونال_كونفورمال_بريديكتيون_كونديتيونال_قسّم_كونفورمال_كلاسيفير_كونفورماليز` | `mapie.conditional_conformal_prediction.ConditionalSplitConformalClassifier.conformalize` | دالة |
| `مابي_كونفورميتي_سكوريس_باوندس_ابسولوت_ابسولوت_كونفورميتي_سكور` | `mapie.conformity_scores.bounds.absolute.AbsoluteConformityScore` | دالة |
| `مابي_كونفورميتي_سكوريس_باوندس_ابسولوت_ابسولوت_كونفورميتي_سكور_جلب_سيجنيد_كونفورميتي_سكوريس` | `mapie.conformity_scores.bounds.absolute.AbsoluteConformityScore.get_signed_conformity_scores` | دالة |
| `مابي_كونفورميتي_سكوريس_باوندس_ابسولوت_ابسولوت_كونفورميتي_سكور_جلب_يستيماتيون_ديستريبوتيون` | `mapie.conformity_scores.bounds.absolute.AbsoluteConformityScore.get_estimation_distribution` | دالة |
| `مابي_كونفورميتي_سكوريس_باوندس_جاما_جاما_كونفورميتي_سكور` | `mapie.conformity_scores.bounds.gamma.GammaConformityScore` | دالة |
| `مابي_كونفورميتي_سكوريس_باوندس_جاما_جاما_كونفورميتي_سكور_جلب_سيجنيد_كونفورميتي_سكوريس` | `mapie.conformity_scores.bounds.gamma.GammaConformityScore.get_signed_conformity_scores` | دالة |
| `مابي_كونفورميتي_سكوريس_باوندس_جاما_جاما_كونفورميتي_سكور_جلب_يستيماتيون_ديستريبوتيون` | `mapie.conformity_scores.bounds.gamma.GammaConformityScore.get_estimation_distribution` | دالة |
| `مابي_كونفورميتي_سكوريس_باوندس_ريسيدوالس_ريسيدوال_نورماليسيد_سكور` | `mapie.conformity_scores.bounds.residuals.ResidualNormalisedScore` | دالة |
| `مابي_كونفورميتي_سكوريس_باوندس_ريسيدوالس_ريسيدوال_نورماليسيد_سكور_جلب_سيجنيد_كونفورميتي_سكوريس` | `mapie.conformity_scores.bounds.residuals.ResidualNormalisedScore.get_signed_conformity_scores` | دالة |
| `مابي_كونفورميتي_سكوريس_باوندس_ريسيدوالس_ريسيدوال_نورماليسيد_سكور_جلب_يستيماتيون_ديستريبوتيون` | `mapie.conformity_scores.bounds.residuals.ResidualNormalisedScore.get_estimation_distribution` | دالة |
| `مابي_كونفورميتي_سكوريس_باوندس_ستد_نورماليسيد_ستد_كونفورميتي_سكور` | `mapie.conformity_scores.bounds.std_normalised.StdConformityScore` | دالة |
| `مابي_كونفورميتي_سكوريس_باوندس_ستد_نورماليسيد_ستد_كونفورميتي_سكور_جلب_باوندس` | `mapie.conformity_scores.bounds.std_normalised.StdConformityScore.get_bounds` | دالة |
| `مابي_كونفورميتي_سكوريس_باوندس_ستد_نورماليسيد_ستد_كونفورميتي_سكور_جلب_سيجنيد_كونفورميتي_سكوريس` | `mapie.conformity_scores.bounds.std_normalised.StdConformityScore.get_signed_conformity_scores` | دالة |
| `مابي_كونفورميتي_سكوريس_باوندس_ستد_نورماليسيد_ستد_كونفورميتي_سكور_جلب_يستيماتيون_ديستريبوتيون` | `mapie.conformity_scores.bounds.std_normalised.StdConformityScore.get_estimation_distribution` | دالة |
| `مابي_كونفورميتي_سكوريس_باوندس_كوانتيل_ابسولوت_كوانتيل_ريجريسيون_سكور` | `mapie.conformity_scores.bounds.quantile.AbsoluteQuantileRegressionScore` | دالة |
| `مابي_كونفورميتي_سكوريس_باوندس_كوانتيل_ابسولوت_كوانتيل_ريجريسيون_سكور_جلب_كونفورميتي_سكوريس` | `mapie.conformity_scores.bounds.quantile.AbsoluteQuantileRegressionScore.get_conformity_scores` | دالة |
| `مابي_كونفورميتي_سكوريس_باوندس_كوانتيل_كوانتيل_ريجريسيون_سكور` | `mapie.conformity_scores.bounds.quantile.QuantileRegressionScore` | دالة |
| `مابي_كونفورميتي_سكوريس_باوندس_كوانتيل_كوانتيل_ريجريسيون_سكور_جلب_سيجنيد_كونفورميتي_سكوريس` | `mapie.conformity_scores.bounds.quantile.QuantileRegressionScore.get_signed_conformity_scores` | دالة |
| `مابي_كونفورميتي_سكوريس_باوندس_كوانتيل_كوانتيل_ريجريسيون_سكور_جلب_يستيماتيون_ديستريبوتيون` | `mapie.conformity_scores.bounds.quantile.QuantileRegressionScore.get_estimation_distribution` | دالة |
| `مابي_كونفورميتي_سكوريس_ريجريسيون_أساس_ريجريسيون_سكور` | `mapie.conformity_scores.regression.BaseRegressionScore` | دالة |
| `مابي_كونفورميتي_سكوريس_ريجريسيون_أساس_ريجريسيون_سكور_بريديكت_ضبط` | `mapie.conformity_scores.regression.BaseRegressionScore.predict_set` | دالة |
| `مابي_كونفورميتي_سكوريس_ريجريسيون_أساس_ريجريسيون_سكور_تشيك_كونسيستينسي` | `mapie.conformity_scores.regression.BaseRegressionScore.check_consistency` | دالة |
| `مابي_كونفورميتي_سكوريس_ريجريسيون_أساس_ريجريسيون_سكور_جلب_باوندس` | `mapie.conformity_scores.regression.BaseRegressionScore.get_bounds` | دالة |
| `مابي_كونفورميتي_سكوريس_ريجريسيون_أساس_ريجريسيون_سكور_جلب_سيجنيد_كونفورميتي_سكوريس` | `mapie.conformity_scores.regression.BaseRegressionScore.get_signed_conformity_scores` | دالة |
| `مابي_كونفورميتي_سكوريس_ريجريسيون_أساس_ريجريسيون_سكور_جلب_كونفورميتي_سكوريس` | `mapie.conformity_scores.regression.BaseRegressionScore.get_conformity_scores` | دالة |
| `مابي_كونفورميتي_سكوريس_ريجريسيون_أساس_ريجريسيون_سكور_جلب_يستيماتيون_ديستريبوتيون` | `mapie.conformity_scores.regression.BaseRegressionScore.get_estimation_distribution` | دالة |
| `مابي_كونفورميتي_سكوريس_ريجريسيون_أساس_ريجريسيون_سكور_جلب_يفيكتيف_كاليبراتيون_سامبليس` | `mapie.conformity_scores.regression.BaseRegressionScore.get_effective_calibration_samples` | دالة |
| `مابي_كونفورميتي_سكوريس_سيتس_ابس_APS_كونفورميتي_سكور` | `mapie.conformity_scores.sets.aps.APSConformityScore` | دالة |
| `مابي_كونفورميتي_سكوريس_سيتس_ابس_APS_كونفورميتي_سكور_جلب_بريديكتيون_سيتس` | `mapie.conformity_scores.sets.aps.APSConformityScore.get_prediction_sets` | دالة |
| `مابي_كونفورميتي_سكوريس_سيتس_ابس_APS_كونفورميتي_سكور_جلب_بريديكتيونس` | `mapie.conformity_scores.sets.aps.APSConformityScore.get_predictions` | دالة |
| `مابي_كونفورميتي_سكوريس_سيتس_ابس_APS_كونفورميتي_سكور_جلب_صحيح_لابيل_كومسوم_بروبا` | `mapie.conformity_scores.sets.aps.APSConformityScore.get_true_label_cumsum_proba` | دالة |
| `مابي_كونفورميتي_سكوريس_سيتس_ابس_APS_كونفورميتي_سكور_جلب_كونفورميتي_سكور_كوانتيليس` | `mapie.conformity_scores.sets.aps.APSConformityScore.get_conformity_score_quantiles` | دالة |
| `مابي_كونفورميتي_سكوريس_سيتس_ابس_APS_كونفورميتي_سكور_جلب_كونفورميتي_سكوريس` | `mapie.conformity_scores.sets.aps.APSConformityScore.get_conformity_scores` | دالة |
| `مابي_كونفورميتي_سكوريس_سيتس_توبك_توب_K_كونفورميتي_سكور` | `mapie.conformity_scores.sets.topk.TopKConformityScore` | دالة |
| `مابي_كونفورميتي_سكوريس_سيتس_توبك_توب_K_كونفورميتي_سكور_جلب_بريديكتيون_سيتس` | `mapie.conformity_scores.sets.topk.TopKConformityScore.get_prediction_sets` | دالة |
| `مابي_كونفورميتي_سكوريس_سيتس_توبك_توب_K_كونفورميتي_سكور_جلب_بريديكتيونس` | `mapie.conformity_scores.sets.topk.TopKConformityScore.get_predictions` | دالة |
| `مابي_كونفورميتي_سكوريس_سيتس_توبك_توب_K_كونفورميتي_سكور_جلب_كونفورميتي_سكور_كوانتيليس` | `mapie.conformity_scores.sets.topk.TopKConformityScore.get_conformity_score_quantiles` | دالة |
| `مابي_كونفورميتي_سكوريس_سيتس_توبك_توب_K_كونفورميتي_سكور_جلب_كونفورميتي_سكوريس` | `mapie.conformity_scores.sets.topk.TopKConformityScore.get_conformity_scores` | دالة |
| `مابي_كونفورميتي_سكوريس_سيتس_رابس_RAPS_كونفورميتي_سكور` | `mapie.conformity_scores.sets.raps.RAPSConformityScore` | دالة |
| `مابي_كونفورميتي_سكوريس_سيتس_رابس_RAPS_كونفورميتي_سكور_جلب_كونفورميتي_سكور_كوانتيليس` | `mapie.conformity_scores.sets.raps.RAPSConformityScore.get_conformity_score_quantiles` | دالة |
| `مابي_كونفورميتي_سكوريس_سيتس_رابس_RAPS_كونفورميتي_سكور_جلب_كونفورميتي_سكوريس` | `mapie.conformity_scores.sets.raps.RAPSConformityScore.get_conformity_scores` | دالة |
| `مابي_كونفورميتي_سكوريس_سيتس_رابس_RAPS_كونفورميتي_سكور_ضبط_يكستيرنال_اتريبوتيس` | `mapie.conformity_scores.sets.raps.RAPSConformityScore.set_external_attributes` | دالة |
| `مابي_كونفورميتي_سكوريس_سيتس_رابس_RAPS_كونفورميتي_سكور_قسّم_بيانات` | `mapie.conformity_scores.sets.raps.RAPSConformityScore.split_data` | دالة |
| `مابي_كونفورميتي_سكوريس_سيتس_لاك_LAC_كونفورميتي_سكور` | `mapie.conformity_scores.sets.lac.LACConformityScore` | دالة |
| `مابي_كونفورميتي_سكوريس_سيتس_لاك_LAC_كونفورميتي_سكور_جلب_بريديكتيون_سيتس` | `mapie.conformity_scores.sets.lac.LACConformityScore.get_prediction_sets` | دالة |
| `مابي_كونفورميتي_سكوريس_سيتس_لاك_LAC_كونفورميتي_سكور_جلب_بريديكتيونس` | `mapie.conformity_scores.sets.lac.LACConformityScore.get_predictions` | دالة |
| `مابي_كونفورميتي_سكوريس_سيتس_لاك_LAC_كونفورميتي_سكور_جلب_كونفورميتي_سكور_كوانتيليس` | `mapie.conformity_scores.sets.lac.LACConformityScore.get_conformity_score_quantiles` | دالة |
| `مابي_كونفورميتي_سكوريس_سيتس_لاك_LAC_كونفورميتي_سكور_جلب_كونفورميتي_سكوريس` | `mapie.conformity_scores.sets.lac.LACConformityScore.get_conformity_scores` | دالة |
| `مابي_كونفورميتي_سكوريس_سيتس_نيف_نيف_كونفورميتي_سكور` | `mapie.conformity_scores.sets.naive.NaiveConformityScore` | دالة |
| `مابي_كونفورميتي_سكوريس_سيتس_نيف_نيف_كونفورميتي_سكور_جلب_بريديكتيون_سيتس` | `mapie.conformity_scores.sets.naive.NaiveConformityScore.get_prediction_sets` | دالة |
| `مابي_كونفورميتي_سكوريس_سيتس_نيف_نيف_كونفورميتي_سكور_جلب_بريديكتيونس` | `mapie.conformity_scores.sets.naive.NaiveConformityScore.get_predictions` | دالة |
| `مابي_كونفورميتي_سكوريس_سيتس_نيف_نيف_كونفورميتي_سكور_جلب_كونفورميتي_سكور_كوانتيليس` | `mapie.conformity_scores.sets.naive.NaiveConformityScore.get_conformity_score_quantiles` | دالة |
| `مابي_كونفورميتي_سكوريس_سيتس_نيف_نيف_كونفورميتي_سكور_جلب_كونفورميتي_سكوريس` | `mapie.conformity_scores.sets.naive.NaiveConformityScore.get_conformity_scores` | دالة |
| `مابي_كونفورميتي_سكوريس_سيتس_وتيلس_تشيك_تضمين_آخر_لابيل` | `mapie.conformity_scores.sets.utils.check_include_last_label` | دالة |
| `مابي_كونفورميتي_سكوريس_سيتس_وتيلس_جلب_آخر_فهرس_ينكلوديد` | `mapie.conformity_scores.sets.utils.get_last_index_included` | دالة |
| `مابي_كونفورميتي_سكوريس_سيتس_وتيلس_جلب_صحيح_لابيل_بوسيتيون` | `mapie.conformity_scores.sets.utils.get_true_label_position` | دالة |
| `مابي_كونفورميتي_سكوريس_كلاسيفيكاتيون_أساس_كلاسيفيكاتيون_سكور` | `mapie.conformity_scores.classification.BaseClassificationScore` | دالة |
| `مابي_كونفورميتي_سكوريس_كلاسيفيكاتيون_أساس_كلاسيفيكاتيون_سكور_بريديكت_ضبط` | `mapie.conformity_scores.classification.BaseClassificationScore.predict_set` | دالة |
| `مابي_كونفورميتي_سكوريس_كلاسيفيكاتيون_أساس_كلاسيفيكاتيون_سكور_جلب_بريديكتيون_سيتس` | `mapie.conformity_scores.classification.BaseClassificationScore.get_prediction_sets` | دالة |
| `مابي_كونفورميتي_سكوريس_كلاسيفيكاتيون_أساس_كلاسيفيكاتيون_سكور_جلب_بريديكتيونس` | `mapie.conformity_scores.classification.BaseClassificationScore.get_predictions` | دالة |
| `مابي_كونفورميتي_سكوريس_كلاسيفيكاتيون_أساس_كلاسيفيكاتيون_سكور_جلب_سيتس` | `mapie.conformity_scores.classification.BaseClassificationScore.get_sets` | دالة |
| `مابي_كونفورميتي_سكوريس_كلاسيفيكاتيون_أساس_كلاسيفيكاتيون_سكور_جلب_كونفورميتي_سكور_كوانتيليس` | `mapie.conformity_scores.classification.BaseClassificationScore.get_conformity_score_quantiles` | دالة |
| `مابي_كونفورميتي_سكوريس_كلاسيفيكاتيون_أساس_كلاسيفيكاتيون_سكور_ضبط_يكستيرنال_اتريبوتيس` | `mapie.conformity_scores.classification.BaseClassificationScore.set_external_attributes` | دالة |
| `مابي_كونفورميتي_سكوريس_وتيلس_تشيك_اند_سيليكت_كونفورميتي_سكور` | `mapie.conformity_scores.utils.check_and_select_conformity_score` | دالة |
| `مابي_كونفورميتي_سكوريس_وتيلس_تشيك_تارجيت` | `mapie.conformity_scores.utils.check_target` | دالة |
| `مابي_كونفورميتي_سكوريس_وتيلس_تشيك_ريجريسيون_كونفورميتي_سكور` | `mapie.conformity_scores.utils.check_regression_conformity_score` | دالة |
| `مابي_كونفورميتي_سكوريس_وتيلس_تشيك_كلاسيفيكاتيون_كونفورميتي_سكور` | `mapie.conformity_scores.utils.check_classification_conformity_score` | دالة |
| `مابي_كونفورميتي_سكوريس_ينتيرفاك_أساس_كونفورميتي_سكور` | `mapie.conformity_scores.interface.BaseConformityScore` | دالة |
| `مابي_كونفورميتي_سكوريس_ينتيرفاك_أساس_كونفورميتي_سكور_بريديكت_ضبط` | `mapie.conformity_scores.interface.BaseConformityScore.predict_set` | دالة |
| `مابي_كونفورميتي_سكوريس_ينتيرفاك_أساس_كونفورميتي_سكور_جلب_كونفورميتي_سكوريس` | `mapie.conformity_scores.interface.BaseConformityScore.get_conformity_scores` | دالة |
| `مابي_كونفورميتي_سكوريس_ينتيرفاك_أساس_كونفورميتي_سكور_ضبط_ريف_بريديكتور` | `mapie.conformity_scores.interface.BaseConformityScore.set_ref_predictor` | دالة |
| `مابي_كونفورميتي_سكوريس_ينتيرفاك_أساس_كونفورميتي_سكور_ضبط_يكستيرنال_اتريبوتيس` | `mapie.conformity_scores.interface.BaseConformityScore.set_external_attributes` | دالة |
| `مابي_كونفورميتي_سكوريس_ينتيرفاك_أساس_كونفورميتي_سكور_قسّم_بيانات` | `mapie.conformity_scores.interface.BaseConformityScore.split_data` | دالة |
| `مابي_ميتريكس_ريجريسيون_ريجريسيون_سك` | `mapie.metrics.regression.regression_ssc` | دالة |
| `مابي_ميتريكس_ريجريسيون_ريجريسيون_سك_سكور` | `mapie.metrics.regression.regression_ssc_score` | دالة |
| `مابي_ميتريكس_ريجريسيون_ريجريسيون_كوفيراج_سكور` | `mapie.metrics.regression.regression_coverage_score` | دالة |
| `مابي_ميتريكس_ريجريسيون_ريجريسيون_متوسط_ويدث_سكور` | `mapie.metrics.regression.regression_mean_width_score` | دالة |
| `مابي_ميتريكس_ريجريسيون_ريجريسيون_موي_سكور` | `mapie.metrics.regression.regression_mwi_score` | دالة |
| `مابي_ميتريكس_ريجريسيون_كوفيراج_ويدث_باسيد` | `mapie.metrics.regression.coverage_width_based` | دالة |
| `مابي_ميتريكس_ريجريسيون_هسيك` | `mapie.metrics.regression.hsic` | دالة |
| `مابي_ميتريكس_كاليبراتيون_أضف_تذبذب` | `mapie.metrics.calibration.add_jitter` | دالة |
| `مابي_ميتريكس_كاليبراتيون_توب_لابيل_يك` | `mapie.metrics.calibration.top_label_ece` | دالة |
| `مابي_ميتريكس_كاليبراتيون_رتّب_كسي_حسب_ي` | `mapie.metrics.calibration.sort_xy_by_y` | دالة |
| `مابي_ميتريكس_كاليبراتيون_سبيجيلهالتير_ب_قيمة` | `mapie.metrics.calibration.spiegelhalter_p_value` | دالة |
| `مابي_ميتريكس_كاليبراتيون_سبيجيلهالتير_ستاتيستيك` | `mapie.metrics.calibration.spiegelhalter_statistic` | دالة |
| `مابي_ميتريكس_كاليبراتيون_طول_سكال` | `mapie.metrics.calibration.length_scale` | دالة |
| `مابي_ميتريكس_كاليبراتيون_كولموجوروف_سميرنوف_ب_قيمة` | `mapie.metrics.calibration.kolmogorov_smirnov_p_value` | دالة |
| `مابي_ميتريكس_كاليبراتيون_كولموجوروف_سميرنوف_ستاتيستيك` | `mapie.metrics.calibration.kolmogorov_smirnov_statistic` | دالة |
| `مابي_ميتريكس_كاليبراتيون_كولموجوروف_سميرنوف_كدف` | `mapie.metrics.calibration.kolmogorov_smirnov_cdf` | دالة |
| `مابي_ميتريكس_كاليبراتيون_كومولاتيف_ديفيرينسيس` | `mapie.metrics.calibration.cumulative_differences` | دالة |
| `مابي_ميتريكس_كاليبراتيون_كويبير_ب_قيمة` | `mapie.metrics.calibration.kuiper_p_value` | دالة |
| `مابي_ميتريكس_كاليبراتيون_كويبير_ستاتيستيك` | `mapie.metrics.calibration.kuiper_statistic` | دالة |
| `مابي_ميتريكس_كاليبراتيون_كويبير_كدف` | `mapie.metrics.calibration.kuiper_cdf` | دالة |
| `مابي_ميتريكس_كاليبراتيون_يكسبيكتيد_كاليبراتيون_خطأ` | `mapie.metrics.calibration.expected_calibration_error` | دالة |
| `مابي_ميتريكس_كلاسيفيكاتيون_كلاسيفيكاتيون_سك` | `mapie.metrics.classification.classification_ssc` | دالة |
| `مابي_ميتريكس_كلاسيفيكاتيون_كلاسيفيكاتيون_سك_سكور` | `mapie.metrics.classification.classification_ssc_score` | دالة |
| `مابي_ميتريكس_كلاسيفيكاتيون_كلاسيفيكاتيون_كوفيراج_سكور` | `mapie.metrics.classification.classification_coverage_score` | دالة |
| `مابي_ميتريكس_كلاسيفيكاتيون_كلاسيفيكاتيون_متوسط_ويدث_سكور` | `mapie.metrics.classification.classification_mean_width_score` | دالة |
| `مابي_ميتريكس_ونسيرتينتي_اوارك` | `mapie.metrics.uncertainty.auarc` | دالة |
| `مابي_ميتريكس_ونسيرتينتي_اوروك` | `mapie.metrics.uncertainty.auroc` | دالة |
| `مابي_وتيلس_ترين_كونفورماليز_تيست_قسّم` | `mapie.utils.train_conformalize_test_split` | دالة |
| `مابي_وتيلس_تشيك_بروبا_نورماليزيد` | `mapie.utils.check_proba_normalized` | دالة |
| `مابي_وتيلس_تشيك_سكليرن_وسير_موديل_هل_فيتيد` | `mapie.utils.check_sklearn_user_model_is_fitted` | دالة |
| `مابي_وتيلس_تشيك_فاليد_لت_بارامس_فهرس` | `mapie.utils.check_valid_ltt_params_index` | دالة |
| `مابي_وتيلس_تشيك_هل_فيتيد` | `mapie.utils.check_is_fitted` | دالة |
| `مابي_وتيلس_نوت_فيتيد_خطأ` | `mapie.utils.NotFittedError` | دالة |
| `مابي_يستيماتور_ريجريسور_ينسيمبل_ريجريسور` | `mapie.estimator.regressor.EnsembleRegressor` | دالة |
| `مابي_يستيماتور_ريجريسور_ينسيمبل_ريجريسور_بريديكت` | `mapie.estimator.regressor.EnsembleRegressor.predict` | دالة |
| `مابي_يستيماتور_ريجريسور_ينسيمبل_ريجريسور_بريديكت_كاليب` | `mapie.estimator.regressor.EnsembleRegressor.predict_calib` | دالة |
| `مابي_يستيماتور_ريجريسور_ينسيمبل_ريجريسور_فيت` | `mapie.estimator.regressor.EnsembleRegressor.fit` | دالة |
| `مابي_يستيماتور_ريجريسور_ينسيمبل_ريجريسور_فيت_سينجل_يستيماتور` | `mapie.estimator.regressor.EnsembleRegressor.fit_single_estimator` | دالة |
| `مابي_يستيماتور_ريجريسور_ينسيمبل_ريجريسور_فيت_مولتي_يستيماتورس` | `mapie.estimator.regressor.EnsembleRegressor.fit_multi_estimators` | دالة |
| `مابي_يستيماتور_ريجريسور_ينسيمبل_ستد_ريجريسور` | `mapie.estimator.regressor.EnsembleStdRegressor` | دالة |
| `مابي_يستيماتور_ريجريسور_ينسيمبل_ستد_ريجريسور_بريديكت_كاليب_ويث_ستد` | `mapie.estimator.regressor.EnsembleStdRegressor.predict_calib_with_std` | دالة |
| `مابي_يستيماتور_ريجريسور_ينسيمبل_ستد_ريجريسور_بريديكت_ويث_ستد` | `mapie.estimator.regressor.EnsembleStdRegressor.predict_with_std` | دالة |
| `مابي_يستيماتور_كلاسيفير_ينسيمبل_كلاسيفير` | `mapie.estimator.classifier.EnsembleClassifier` | دالة |
| `مابي_يستيماتور_كلاسيفير_ينسيمبل_كلاسيفير_بريديكت_اج_بروبا` | `mapie.estimator.classifier.EnsembleClassifier.predict_agg_proba` | دالة |
| `مابي_يستيماتور_كلاسيفير_ينسيمبل_كلاسيفير_بريديكت_بروبا_كاليب` | `mapie.estimator.classifier.EnsembleClassifier.predict_proba_calib` | دالة |
| `مابي_يستيماتور_كلاسيفير_ينسيمبل_كلاسيفير_فيت` | `mapie.estimator.classifier.EnsembleClassifier.fit` | دالة |
| `مابي_يكستشانجيبيليتي_تيستينج_باوندس_جاما_أسّي_ميكستور_باوند` | `mapie.exchangeability_testing.bounds.GammaExponentialMixtureBound` | دالة |
| `مابي_يكستشانجيبيليتي_تيستينج_باوندس_جاما_أسّي_ميكستور_باوند_باوند` | `mapie.exchangeability_testing.bounds.GammaExponentialMixtureBound.bound` | دالة |
| `مابي_يكستشانجيبيليتي_تيستينج_باوندس_جاما_أسّي_ميكستور_باوند_سجل_سوبيرمج` | `mapie.exchangeability_testing.bounds.GammaExponentialMixtureBound.log_supermg` | دالة |
| `مابي_يكستشانجيبيليتي_تيستينج_باوندس_كونجوجات_ميكستور_يمبيريكال_بيرنستين_باوند` | `mapie.exchangeability_testing.bounds.conjugate_mixture_empirical_bernstein_bound` | دالة |
| `مابي_يكستشانجيبيليتي_تيستينج_باوندس_هويفدينج_باوند` | `mapie.exchangeability_testing.bounds.hoeffding_bound` | دالة |
| `مابي_يكستشانجيبيليتي_تيستينج_تباديل_P_قيمة_بيرموتاتيون_تيست` | `mapie.exchangeability_testing.permutations.PValuePermutationTest` | دالة |
| `مابي_يكستشانجيبيليتي_تيستينج_تباديل_P_قيمة_بيرموتاتيون_تيست_شغّل` | `mapie.exchangeability_testing.permutations.PValuePermutationTest.run` | دالة |
| `مابي_يكستشانجيبيليتي_تيستينج_تباديل_أقصى_قسّم_متوسط_فرق_تيست_ستاتيستيك` | `mapie.exchangeability_testing.permutations.MaxSplitMeanDifferenceTestStatistic` | دالة |
| `مابي_يكستشانجيبيليتي_تيستينج_تباديل_أقصى_قسّم_متوسط_فرق_تيست_ستاتيستيك_كومبوت` | `mapie.exchangeability_testing.permutations.MaxSplitMeanDifferenceTestStatistic.compute` | دالة |
| `مابي_يكستشانجيبيليتي_تيستينج_تباديل_بيرموتاتيون_تيست` | `mapie.exchangeability_testing.permutations.PermutationTest` | دالة |
| `مابي_يكستشانجيبيليتي_تيستينج_تباديل_بيرموتاتيون_تيست_شغّل` | `mapie.exchangeability_testing.permutations.PermutationTest.run` | دالة |
| `مابي_يكستشانجيبيليتي_تيستينج_تباديل_تيست_ستاتيستيك` | `mapie.exchangeability_testing.permutations.TestStatistic` | دالة |
| `مابي_يكستشانجيبيليتي_تيستينج_تباديل_تيست_ستاتيستيك_كومبوت` | `mapie.exchangeability_testing.permutations.TestStatistic.compute` | دالة |
| `مابي_يكستشانجيبيليتي_تيستينج_تباديل_سيكوينتيال_مونت_كارلو_تيست` | `mapie.exchangeability_testing.permutations.SequentialMonteCarloTest` | دالة |
| `مابي_يكستشانجيبيليتي_تيستينج_تباديل_سيكوينتيال_مونت_كارلو_تيست_شغّل` | `mapie.exchangeability_testing.permutations.SequentialMonteCarloTest.run` | دالة |
| `مابي_يكستشانجيبيليتي_تيستينج_ريسك_مونيتورينج_ريسك_مونيتورينج` | `mapie.exchangeability_testing.risk_monitoring.RiskMonitoring` | دالة |
| `مابي_يكستشانجيبيليتي_تيستينج_ريسك_مونيتورينج_ريسك_مونيتورينج_حدّث` | `mapie.exchangeability_testing.risk_monitoring.RiskMonitoring.update` | دالة |
| `مابي_يكستشانجيبيليتي_تيستينج_ريسك_مونيتورينج_ريسك_مونيتورينج_سوماري` | `mapie.exchangeability_testing.risk_monitoring.RiskMonitoring.summary` | دالة |
| `مابي_يكستشانجيبيليتي_تيستينج_ريسك_مونيتورينج_ريسك_مونيتورينج_كومبوت_ثريشولد` | `mapie.exchangeability_testing.risk_monitoring.RiskMonitoring.compute_threshold` | دالة |
| `مابي_يكستشانجيبيليتي_تيستينج_مارتينجاليس_ونلين_مارتينجال_تيست` | `mapie.exchangeability_testing.martingales.OnlineMartingaleTest` | دالة |
| `مابي_يكستشانجيبيليتي_تيستينج_مارتينجاليس_ونلين_مارتينجال_تيست_حدّث` | `mapie.exchangeability_testing.martingales.OnlineMartingaleTest.update` | دالة |
| `مابي_يكستشانجيبيليتي_تيستينج_مارتينجاليس_ونلين_مارتينجال_تيست_حدّث_بلوجين_مارتينجال` | `mapie.exchangeability_testing.martingales.OnlineMartingaleTest.update_plugin_martingale` | دالة |
| `مابي_يكستشانجيبيليتي_تيستينج_مارتينجاليس_ونلين_مارتينجال_تيست_حدّث_سيمبل_جومبير_مارتينجال` | `mapie.exchangeability_testing.martingales.OnlineMartingaleTest.update_simple_jumper_martingale` | دالة |
| `مابي_يكستشانجيبيليتي_تيستينج_مارتينجاليس_ونلين_مارتينجال_تيست_سوماري` | `mapie.exchangeability_testing.martingales.OnlineMartingaleTest.summary` | دالة |
| `مابي_يكستشانجيبيليتي_تيستينج_مارتينجاليس_ونلين_مارتينجال_تيست_كومبوت_ب_قيمة` | `mapie.exchangeability_testing.martingales.OnlineMartingaleTest.compute_p_value` | دالة |
| `مابي_يكستشانجيبيليتي_تيستينج_يكستشانجيبيليتي_ثابت_داتاسيت_يكستشانجيبيليتي_تيست` | `mapie.exchangeability_testing.exchangeability.FixedDatasetExchangeabilityTest` | دالة |
| `مابي_يكستشانجيبيليتي_تيستينج_يكستشانجيبيليتي_ثابت_داتاسيت_يكستشانجيبيليتي_تيست_شغّل` | `mapie.exchangeability_testing.exchangeability.FixedDatasetExchangeabilityTest.run` | دالة |
| `مابي_يكستشانجيبيليتي_تيستينج_يكستشانجيبيليتي_رونابل_يكستشانجيبيليتي_تيست_بروتوكول` | `mapie.exchangeability_testing.exchangeability.RunnableExchangeabilityTestProtocol` | دالة |
| `مابي_يكستشانجيبيليتي_تيستينج_يكستشانجيبيليتي_رونابل_يكستشانجيبيليتي_تيست_بروتوكول_شغّل` | `mapie.exchangeability_testing.exchangeability.RunnableExchangeabilityTestProtocol.run` | دالة |
| `مابي_يكستشانجيبيليتي_تيستينج_يكستشانجيبيليتي_وبداتابل_يكستشانجيبيليتي_تيست_بروتوكول` | `mapie.exchangeability_testing.exchangeability.UpdatableExchangeabilityTestProtocol` | دالة |
| `مابي_يكستشانجيبيليتي_تيستينج_يكستشانجيبيليتي_وبداتابل_يكستشانجيبيليتي_تيست_بروتوكول_حدّث` | `mapie.exchangeability_testing.exchangeability.UpdatableExchangeabilityTestProtocol.update` | دالة |
| `مابي_يكستشانجيبيليتي_تيستينج_يكستشانجيبيليتي_ونلين_يكستشانجيبيليتي_تيست` | `mapie.exchangeability_testing.exchangeability.OnlineExchangeabilityTest` | دالة |
| `مابي_يكستشانجيبيليتي_تيستينج_يكستشانجيبيليتي_ونلين_يكستشانجيبيليتي_تيست_حدّث` | `mapie.exchangeability_testing.exchangeability.OnlineExchangeabilityTest.update` | دالة |
| `مابي_يكستشانجيبيليتي_تيستينج_يكستشانجيبيليتي_يكستشانجيبيليتي_تيست_بروتوكول` | `mapie.exchangeability_testing.exchangeability.ExchangeabilityTestProtocol` | دالة |
| `مابي_ريجريسيون_كوانتيل_ريجريسيون_اجريجات_POINT_بريديكتيونس_AUTO` | `mapie.regression.quantile_regression.AGGREGATE_POINT_PREDICTIONS_AUTO` | ثابت |
| `مابي_ريسك_كونترول_ريسكس_TYPE_تشيكينج` | `mapie.risk_control.risks.TYPE_CHECKING` | ثابت |
| `مابي_كونفورميتي_سكوريس_باوندس_ستد_نورماليسيد_يبسيلون` | `mapie.conformity_scores.bounds.std_normalised.EPSILON` | ثابت |
| `مابي_كونفورميتي_سكوريس_ريجريسيون_يبسيلون` | `mapie.conformity_scores.regression.EPSILON` | ثابت |
| `مابي_كونفورميتي_سكوريس_سيتس_ابس_يبسيلون` | `mapie.conformity_scores.sets.aps.EPSILON` | ثابت |
| `مابي_كونفورميتي_سكوريس_سيتس_توبك_يبسيلون` | `mapie.conformity_scores.sets.topk.EPSILON` | ثابت |
| `مابي_كونفورميتي_سكوريس_سيتس_رابس_يبسيلون` | `mapie.conformity_scores.sets.raps.EPSILON` | ثابت |
| `مابي_كونفورميتي_سكوريس_سيتس_لاك_يبسيلون` | `mapie.conformity_scores.sets.lac.EPSILON` | ثابت |
| `مابي_كونفورميتي_سكوريس_سيتس_نيف_يبسيلون` | `mapie.conformity_scores.sets.naive.EPSILON` | ثابت |
| `مابي_كونفورميتي_سكوريس_سيتس_وتيلس_يبسيلون` | `mapie.conformity_scores.sets.utils.EPSILON` | ثابت |
| `مابي_ميتريكس_كاليبراتيون_يبسيلون` | `mapie.metrics.calibration.EPSILON` | ثابت |
