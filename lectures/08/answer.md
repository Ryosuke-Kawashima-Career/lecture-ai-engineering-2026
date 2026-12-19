# 第8回 解答

## 演習

<!-- 終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1〜3 の判定（合格／不合格）：
  - Step 1 has gotten the following two errors found by `mlflow`.
```text
2 minutes ago
{"user_prompt": "第1回で説明された、AIエンジニアリングの5つの工程を教えてください。", "model": {"_model_name": "gemini-3.5-flash-lite", "_provider": "GoogleProvider(name=google, base_url=https://generativelanguage.googleapis.com/)", "_settings": null, "_profile": null}}
-
263ms
Error
-
-

7 minutes ago
{"user_prompt": "第1回で説明された、AIエンジニアリングの5つの工程を教えてください。", "model": {"_model_name": "gemini-3.5-flash-lite", "_provider": "GoogleProvider(name=google, base_url=https://generativelanguage.googleapis.com/)", "_settings": null, "_profile": null}}
-
518ms
Error
```
  - It seems that my `AQ.` GEMINI APIKEY is not aligned with an APIKEY starting with `AIz`, which this course assumes.
  - Step 2
```text
28 passed in 4.37s
```
```text
39 seconds ago
{"user_prompt": "第1回で説明された、AIエンジニアリングの5つの工程を教えてください。", "model": {"_model_name": "gemini-3.5-flash-lite", "_provider": "GoogleProvider(name=google, base_url=https://generativelanguage.googleapis.com/)", "_settings": null, "_profile": null}}
-
227ms
Error
```
  - step3:
```text
diff --git a/lectures/08/answer.md b/lectures/08/answer.md
index c332f82..42c5a15 100644
--- a/lectures/08/answer.md
+++ b/lectures/08/answer.md
@@ -5,7 +5,35 @@
 <!-- 終わらなかった STEP は、空欄のままでかまいません。 -->
 
 - STEP 1〜3 の判定（合格／不合格）：
-- STEP 2 で不合格になった原因（run の比較とトレースから分かったこと）：
+  - Step 1 has gotten the following two errors found by `mlflow`.
+```text
+2 minutes ago
+{"user_prompt": "第1回で説明された、AIエンジニアリングの5つの工程を教えてください。", "model": {"_model_name": "gemini-3.5-flash-lite", "_provider": "GoogleProvider(name=google, base_url=https://generativelanguage.googleapis.com/)", "_settings": null, "_profile": null}}
+-
+263ms
+Error
+-
+-
+
+7 minutes ago
```

- STEP 2 で不合格になった原因（run の比較とトレースから分かったこと）：APIKEY error.
  
- 気づき・疑問：git restore helps us roll back to the previous version. It is necessary to undo mistaken operations.

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：発展
- やったこと：
  - On `lec08-gate-test` branch, I deleted the part on Phase 2 and pushed on git. In my fork, I made a PR from this branch to `lec08`.
  - on the same brach, ran `git revert --no-edt HEAD` and pushed and checked the change. I closed this PR without the merge.
- 結果：
  - when I deleted this line, the instruction changed and `3` cases became unpassable. The dropped rule was 出典根拠の回. The PR check failed.
  - When I rolled back to the previous one, there was nothing changed from the baseline. The three cases turned right and the passing rate became 1.00.
- 気づき・疑問：
  - On Phase 0, since we use TestModel, the reference vanished.
  - On phase 0, we can realize the instruction has been changed, so we thought that we could save time and cost by omitting PRS without any changes.
  - Q. This code only detects the format of rule changes, how about using the evaluate of changes in contents for PRs ?
