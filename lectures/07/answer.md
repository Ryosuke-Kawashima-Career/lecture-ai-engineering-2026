# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行：Changes to Outputs:
  + api_gateway_url            = (known after apply)
  + aws_account_id             = "<ACCOUNT_ID>"
  + aws_region                 = "us-east-1"
  + chat_api_endpoint          = (known after apply)
  + chat_lambda_function_name  = "simplechat-chat"
  + cloudfront_distribution_id = (known after apply)
  + cloudfront_url             = (known after apply)
  + model_id                   = "us.amazon.nova-lite-v1:0"
  + user_pool_client_id        = (known after apply)
  + user_pool_id               = (known after apply)
  + website_bucket_name        = (known after apply)
- STEP 3 の plan のうち、`aws_lambda_function.chat` のブロック（`# aws_lambda_function.chat will be created` の行から、対応する `}` まで）：

```text
# aws_lambda_function.chat will be created
  + resource "aws_lambda_function" "chat" {
      + architectures                  = (known after apply)
      + arn                            = (known after apply)
      + code_sha256                    = (known after apply)
      + filename                       = "./.build/chat_lambda.zip"
      + function_name                  = "simplechat-chat"
      + handler                        = "index.lambda_handler"
      + id                             = (known after apply)
      + invoke_arn                     = (known after apply)
      + last_modified                  = (known after apply)
      + memory_size                    = 128
      + package_type                   = "Zip"
      + publish                        = false
      + qualified_arn                  = (known after apply)
      + qualified_invoke_arn           = (known after apply)
      + region                         = "us-east-1"
      + reserved_concurrent_executions = -1
      + response_streaming_invoke_arn  = (known after apply)
      + role                           = (known after apply)
      + runtime                        = "python3.14"
      + signing_job_arn                = (known after apply)
      + signing_profile_version_arn    = (known after apply)
      + skip_destroy                   = false
      + source_code_hash               = "97za2F2JQ5p2DkQFhVZZKgsRebHPG5rElraaqnXIPoM="
      + source_code_size               = (known after apply)
      + tags_all                       = {
          + "Environment" = "Dev"
          + "ManagedBy"   = "Terraform"
          + "Project"     = "simplechat"
        }
      + timeout                        = 30
      + version                        = (known after apply)

      + environment {
          + variables = {
              + "MODEL_ID"                = "us.amazon.nova-lite-v1:0"
              + "SHARED_BEDROCK_ROLE_ARN" = "arn:aws:iam::<ACCOUNT_ID>:role/simplechat-shared-bedrock"
            }
        }

      + ephemeral_storage (known after apply)

      + logging_config (known after apply)

      + tracing_config (known after apply)
    }
```

- STEP 4 の apply の最後の行：website_bucket_name = "simplechat-web-1e4f1ef355afeeca6fc75adb2c"
- STEP 4 の `cloudfront_distribution_id`："E1HV6DRJ6JRKU1"
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：HTTP/2 401 
content-type: application/json
content-length: 26
date: Fri, 04 Dec 2026 15:37:59 GMT
x-amz-apigw-id: H3etsHINIAMEotw=
x-amzn-requestid: 2404e8ea-b79a-4915-aefd-5098a813d7da
access-control-allow-origin: *
access-control-allow-headers: Content-Type,X-Amz-Date,Authorization,X-Api-Key,X-Amz-Security-Token
x-amzn-errortype: UnauthorizedException
x-cache: Error from cloudfront
via: 1.1 b20b2466b25d82e16d99dbc5c99cfe3e.cloudfront.net (CloudFront)
x-amz-cf-pop: BOM54-P1
x-amz-cf-id: 7i_iDgkNPzMKgK875WQh5L0xh2pwRM9J76X2I0grUL5YqZzjfOD7FA==
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-12-04T15:39:41.541000+00:00 2026/12/04/[$LATEST]e25474ba955842d78980e912b5e2b3b9 Using model: us.amazon.nova-lite-v1:0
2026-12-04T15:39:45.613000+00:00 2026/12/04/[$LATEST]e25474ba955842d78980e912b5e2b3b9 Bedrock response: {"output": {"message": {"content": [{"text": "Retrieval-Augmented Generation (RAG) and fine-tuning are both techniques used in the context of natural language processing and machine learning, particularly for improving the performance of language models on specific tasks or domains. However, they serve different purposes and operate in different ways:\n\n### Fine-Tuning\n\n**Definition:**  \nFine-tuning involves taking a pre-trained language model and training it further on a specific dataset that is more targeted to a particular task or domain. This dataset is usually smaller than the one used to pre-train the model.\n\n**How It Works:**  \n- **Pre-trained Model:** A language model is first trained on a large, diverse dataset (e.g., billions of words from the internet).\n- **Fine-Tuning Dataset:** The pre-trained model is then fine-tuned on a smaller, task-specific dataset. During this phase, the model's weights are adjusted to better fit the new data.\n- **Learning:** The model learns to generalize from the pre-trained knowledge while also adapting to the specifics of the fine-tuning dataset.\n\n**Pros:**  \n- Can significantly improve the model's performance on the specific task or domain.\n- Retains the general knowledge it gained during pre-training.\n\n**Cons:**  \n- Requires a substantial amount of task-specific data for effective fine-tuning.\n- May still suffer from issues like overfitting if the fine-tuning dataset is too small or not diverse enough.\n\n### Retrieval-Augmented Generation (RAG)\n\n**Definition:**  \nRAG is a method that combines retrieval-based and generation-based approaches. It aims to improve the contextual understanding and relevance of generated text by retrieving relevant documents or passages from a large corpus during inference.\n\n**How It Works:**  \n- **Document Retrieval:** When generating text, the model first retrieves relevant documents or passages from a large corpus that are contextually relevant to the input prompt.\n- **Generation:** The retrieved information is then used to augment the generation process. This can be done by feeding the retrieved text into the language model or by using it to influence the model's attention mechanism.\n- **Dynamic Information:** Unlike fine-tuning, RAG allows the model to access up-to-date information dynamically, without needing to retrain the model.\n\n**Pros:**  \n- Can incorporate up-to-date and dynamic information into the generation process.\n- Reduces the need for extensive fine-tuning on specific datasets.\n- Can be more flexible and adaptable to new"}], "role": "assistant"}}, "stopReason": "max_tokens", "usage": {"inputTokens": 13, "outputTokens": 512, "totalTokens": 525, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-04T15:39:45.622000+00:00 2026/12/04/[$LATEST]e25474ba955842d78980e912b5e2b3b9 REPORT RequestId: b80fad76-b8f2-44b2-8bf7-f6a2ae7eaddf    Duration: 5975.09 ms    Billed Duration: 6335 ms    Memory Size: 128 MB     Max Memory Used: 90 MB  Init Duration: 359.58 ms
```

- 気づき・疑問：In the inital try I got stuck in the Step 3 to initialize terraform. However, after shutting down my codespace, I could finish this hands on without difficulties. I learned that when you faced technical issues such as log-in, it might be the best choice to restart the system instead of ingesting commands generated by AI coding tools.

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎 / 実装 / 発展1 / 発展2
- やったこと：
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
```text
Queries / month: 100 people X 10 times X 30 days = 30000.
Query: "usage": {"inputTokens": 13, "outputTokens": 512, "totalTokens": 525, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}
```
- AI ツールを使った箇所と、自分で確かめた範囲：

AI tool part: I calculated the amount of fees based on the model name and used tokens in the excercising part.
This is the cost estimation: $3.71 a month at standard on-demand rates.
My part: I configured the settings of the scenario of this system to get an estimate about expected queries per month.
- 気づき・疑問：I realized that different types of tokens cost differently, so I thought that if we could reduce the output tokens by prompt-engineering or finetuning, we can increase the profits by reducing the cost of ai-use.

### 実装 の記録

<!-- 実装まで進んだら書きます。 -->

- 変更したところと理由：
- plan の差分（最後の行と、変わるリソース）：
- 変更の前後の結果（同じ質問での違い）：
- 戻し方と、戻した結果：

### 発展1 の記録

<!-- 発展1 まで進んだら書きます。API キーは書きません。 -->

- 接続先と、使ったモデル：
- API の仕様（認証・リクエストとレスポンスの形）：
- API キーの渡し方：
- 観測した失敗と、その原因・修正の根拠：
- 動作の結果（Lambda のログなど）：
- 元に戻した結果（発展2 に進む場合。plan の最後の行と、ログの `Using model:`）：

### 発展2 の記録

<!-- 発展2 まで進んだら書きます。plan やログは、必要な部分を貼り付けてかまいません（アカウント ID・メールアドレスは伏せます。plan は STEP 3 の手順 5 のコマンドの結果から貼ります）。 -->

- 2-1 判断の基準（Green を出す前に決めたもの）：
- 2-1 Green の変更：
- 2-1 各段階の plan の最後の行（エイリアス化・カナリア・切り替え・切り戻し）：
- 2-1 カナリアの結果（バージョンごとの回数、ログで見た違い）：
- 2-1 切り替えたか、切り戻したか、その理由：
- 2-1 切り戻しにかかった時間：
- 2-1 Terraform を通さずに切り戻したときの plan と、どちらにそろえたか：
- 2-2 使った AI と、指示（貼り付け）：
- 2-2 ① デプロイの報告と、自分の判断：
- 2-2 ② カナリアの状況の報告と、自分の判断：
- 2-2 ③ 切り替えの報告と、自分の判断：
- 2-2 AI の誤り・ルールに反した動き、自分で行った 2-1 との違い：

## 片付け

<!-- 宿題まで書き終え、もう AWS を使わないと決めたときに片付けて、この欄を書いて push します。
     期限を過ぎても発展を続ける場合は「後で行う」を選んで予定の時期を書き、片付けたらこの欄を書き直して push します。 -->

- 片付けの状況：済 / 後で行う（予定の時期：　　）
- `terraform destroy` の最後の行：
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：
