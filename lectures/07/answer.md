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

- 変更したところと理由：I changed the value of `model_id` because I wanted the system to run faster so that the user can get the output more quickly.
- plan の差分（最後の行と、変わるリソース）：

```text
# aws_lambda_function.chat will be updated in-place
  ~ resource "aws_lambda_function" "chat" {
        id                             = "simplechat-chat"
        tags                           = {}
        # (32 unchanged attributes hidden)

      ~ environment {
          ~ variables = {
              ~ "MODEL_ID"                = "us.amazon.nova-lite-v1:0" -> "us.amazon.nova-micro-v1:0"
                # (1 unchanged element hidden)
            }
        }

        # (3 unchanged blocks hidden)
    }
```

- 変更の前後の結果（同じ質問での違い）：
  The results of after:

```text
2026-12-05T14:12:56.662000+00:00 2026/12/05/[$LATEST]1984219bc6504baab3a5eab4e1b5f61d Using model: us.amazon.nova-lite-v1:0
2026-12-05T14:12:59.387000+00:00 2026/12/05/[$LATEST]1984219bc6504baab3a5eab4e1b5f61d Bedrock response: {"output": {"message": {"content": [{"text": "RAG (Retrieval-Augmented Generation) and fine-tuning are both techniques used to improve the performance of language models, but they serve different purposes and work in fundamentally different ways.\n\n### Fine-Tuning\n- **Definition**: Fine-tuning is the process of taking a pre-trained language model and further training it on a specific dataset to adapt it to a particular task or domain.\n- **Process**: \n  - Start with a pre-trained model (e.g., BERT, RoBERTa).\n  - Add a small, task-specific dataset.\n  - Train the model on this new dataset, allowing the model to adjust its weights to better suit the specific task.\n- **Outcome**: The model's parameters are updated, and it becomes specialized in the domain or task it was fine-tuned on.\n- **Pros**:\n  - Can achieve high performance on specific tasks.\n  - Retains the general knowledge from the pre-trained model.\n- **Cons**:\n  - Requires a labeled dataset for the specific task.\n  - Computationally expensive and time-consuming.\n  - Risk of overfitting to the fine-tuning dataset if not managed properly.\n\n### RAG (Retrieval-Augmented Generation)\n- **Definition**: RAG is a technique that combines retrieval-based and generation-based approaches to enhance the performance of language models, especially for tasks that require access to external information.\n- **Process**:\n  - A retrieval system (usually a dense vector representation model like DPR - Dense Passage Retrieval) retrieves relevant documents or passages based on the input query.\n  - The retrieved passages are then used as context to generate an answer by a language model (e.g., T5, BERT).\n- **Outcome**: The model can generate more accurate and contextually relevant responses by leveraging external information that it wasn't necessarily trained on.\n- **Pros**:\n  - Can access and utilize external information dynamically.\n  - Avoids the need to retrain the entire model for new information.\n  - More flexible and can be updated with new information without retraining.\n- **Cons**:\n  - Performance can depend on the effectiveness of the retrieval system.\n  - May produce less coherent answers if the retrieved passages are not perfectly relevant.\n\n### Key Differences\n- **Objective**:\n  - Fine-tuning aims to adapt a pre-trained model to a specific task.\n  - RAG aims to augment a language model with external information for better performance on"}], "role": "assistant"}}, "stopReason": "max_tokens", "usage": {"inputTokens": 11, "outputTokens": 512, "totalTokens": 523, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-05T14:12:59.404000+00:00 2026/12/05/[$LATEST]1984219bc6504baab3a5eab4e1b5f61d REPORT RequestId: fc537348-d136-496c-bb5e-101cdda233d3    Duration: 4497.29 ms  Billed Duration: 4837 ms        Memory Size: 128 MB     Max Memory Used: 90 MB  Init Duration: 338.91 ms
```

- 戻し方と、戻した結果：
- how to go back: moved to the previous value of `model_id` on `terraform.tfvars`
- This is the results

```text
2026-12-05T14:12:56.662000+00:00 2026/12/05/[$LATEST]1984219bc6504baab3a5eab4e1b5f61d Using model: us.amazon.nova-lite-v1:0
2026-12-05T14:12:59.387000+00:00 2026/12/05/[$LATEST]1984219bc6504baab3a5eab4e1b5f61d Bedrock response: {"output": {"message": {"content": [{"text": "RAG (Retrieval-Augmented Generation) and fine-tuning are both techniques used to improve the performance of language models, but they serve different purposes and work in fundamentally different ways.\n\n### Fine-Tuning\n- **Definition**: Fine-tuning is the process of taking a pre-trained language model and further training it on a specific dataset to adapt it to a particular task or domain.\n- **Process**: \n  - Start with a pre-trained model (e.g., BERT, RoBERTa).\n  - Add a small, task-specific dataset.\n  - Train the model on this new dataset, allowing the model to adjust its weights to better suit the specific task.\n- **Outcome**: The model's parameters are updated, and it becomes specialized in the domain or task it was fine-tuned on.\n- **Pros**:\n  - Can achieve high performance on specific tasks.\n  - Retains the general knowledge from the pre-trained model.\n- **Cons**:\n  - Requires a labeled dataset for the specific task.\n  - Computationally expensive and time-consuming.\n  - Risk of overfitting to the fine-tuning dataset if not managed properly.\n\n### RAG (Retrieval-Augmented Generation)\n- **Definition**: RAG is a technique that combines retrieval-based and generation-based approaches to enhance the performance of language models, especially for tasks that require access to external information.\n- **Process**:\n  - A retrieval system (usually a dense vector representation model like DPR - Dense Passage Retrieval) retrieves relevant documents or passages based on the input query.\n  - The retrieved passages are then used as context to generate an answer by a language model (e.g., T5, BERT).\n- **Outcome**: The model can generate more accurate and contextually relevant responses by leveraging external information that it wasn't necessarily trained on.\n- **Pros**:\n  - Can access and utilize external information dynamically.\n  - Avoids the need to retrain the entire model for new information.\n  - More flexible and can be updated with new information without retraining.\n- **Cons**:\n  - Performance can depend on the effectiveness of the retrieval system.\n  - May produce less coherent answers if the retrieved passages are not perfectly relevant.\n\n### Key Differences\n- **Objective**:\n  - Fine-tuning aims to adapt a pre-trained model to a specific task.\n  - RAG aims to augment a language model with external information for better performance on"}], "role": "assistant"}}, "stopReason": "max_tokens", "usage": {"inputTokens": 11, "outputTokens": 512, "totalTokens": 523, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-05T14:12:59.404000+00:00 2026/12/05/[$LATEST]1984219bc6504baab3a5eab4e1b5f61d REPORT RequestId: fc537348-d136-496c-bb5e-101cdda233d3    Duration: 4497.29 ms   Billed Duration: 4837 ms        Memory Size: 128 MB     Max Memory Used: 90 MB  Init Duration: 338.91 ms
2026-12-05T14:16:59.702000+00:00 2026/12/05/[$LATEST]1984219bc6504baab3a5eab4e1b5f61d Using model: us.amazon.nova-lite-v1:0
2026-12-05T14:17:03.053000+00:00 2026/12/05/[$LATEST]1984219bc6504baab3a5eab4e1b5f61d Bedrock response: {"output": {"message": {"content": [{"text": "RAG (Retrieval-Augmented Generation) and fine-tuning are two different approaches used in natural language processing, particularly in the context of language models like BERT, T5, and others. Here’s a detailed comparison of the two:\n\n### Fine-Tuning\n\n**Definition:**\nFine-tuning involves taking a pre-trained language model and training it further on a specific dataset to adapt it to a particular task or domain.\n\n**Process:**\n1. **Initialization:** Start with a pre-trained model that has already been trained on a large corpus of text.\n2. **Training:** The pre-trained model is then trained (or \"fine-tuned\") on a smaller, task-specific dataset. This dataset is usually labeled and relevant to the specific task.\n3. **Learning:** During fine-tuning, the model adjusts its weights to better perform the specific task.\n\n**Advantages:**\n- **Efficiency:** Fine-tuning is usually faster and requires fewer computational resources than training a model from scratch.\n- **Performance:** Often achieves good performance on the specific task because the model has already learned a lot from the pre-trained data.\n\n**Disadvantages:**\n- **Overfitting:** There’s a risk of overfitting to the fine-tuning dataset, especially if the dataset is small.\n- **Data Requirements:** Still requires a significant amount of labeled data for effective fine-tuning.\n- **Knowledge Limitation:** The model's knowledge is limited to the data it was fine-tuned on, and it cannot generalize beyond that data without additional fine-tuning.\n\n### RAG (Retrieval-Augmented Generation)\n\n**Definition:**\nRAG is a method that combines the strengths of retrieval-based and generation-based models. It involves retrieving relevant documents or passages from a large corpus and using them to augment the generation process.\n\n**Process:**\n1. **Document Retrieval:** When a query is input, the model retrieves relevant documents or passages from a large corpus.\n2. **Contextualization:** The retrieved documents are used as additional context for the language model.\n3. **Generation:** The language model then generates a response based on the original query and the retrieved context.\n\n**Advantages:**\n- **Up-to-date Knowledge:** Can incorporate information from external sources that were not part of the initial pre-training data.\n- **Flexibility:** Can handle a wide range of queries by retrieving relevant information dynamically.\n- **Reduction of Hallucination:** Reduces"}], "role": "assistant"}}, "stopReason": "max_tokens", "usage": {"inputTokens": 11, "outputTokens": 512, "totalTokens": 523, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-05T14:17:03.063000+00:00 2026/12/05/[$LATEST]1984219bc6504baab3a5eab4e1b5f61d REPORT RequestId: 365530c5-2d1c-4733-8541-e0e95d6ceb01    Duration: 3379.39 ms   Billed Duration: 3380 ms        Memory Size: 128 MB     Max Memory Used: 90 MB
```

### 発展1 の記録

<!-- 発展1 まで進んだら書きます。API キーは書きません。 -->

- 接続先と、使ったモデル：OpenAI API（Chat Completions, https://api.openai.com/v1/chat/completions）、モデル gpt-4o-mini
- API の仕様（認証・リクエストとレスポンスの形）：
  - 認証：ヘッダー `Authorization: Bearer <API キー>`（Bedrock は IAM ロール）
  - リクエスト：`{"model", "messages": [{"role": "user"|"assistant"|"system", "content": "文字列"}], "max_tokens", "temperature"}`。
    画面の conversationHistory と同じ role・content の形なので、Bedrock のように `[{"text": ...}]` に変換する必要がない
  - レスポンス：回答は `choices[0].message.content`、終了理由は `choices[0].finish_reason`、トークン数は `usage.prompt_tokens / completion_tokens`
- API キーの渡し方：Codespaces secret の OPENAI_API_KEY を AWS CLI で Secrets Manager（simplechat/openai-api-key）に保存
- 観測した失敗と、その原因・修正の根拠：curl で 429 insufficient_quotaが発生した。API の請求設定が無かったので、Billing でクレジットを追加して解消した。
- 動作の結果（Lambda のログなど）：the plan's last line, plus the Using model:, OpenAI response (the usage part) and REPORT log lines. Compare speed and token counts with Nova Lite.
- 元に戻した結果（発展2 に進む場合。plan の最後の行と、ログの `Using model:`）： Plan: 0 to add, 1 to change, 1 to destroy. and the log line Using model: us.amazon.nova-lite-v1:0.

### 発展2 の記録

<!-- 発展2 まで進んだら書きます。plan やログは、必要な部分を貼り付けてかまいません（アカウント ID・メールアドレスは伏せます。plan は STEP 3 の手順 5 のコマンドの結果から貼ります）。 -->

- 2-1 判断の基準（Green を出す前に決めたもの）：エラー 0 件、Green の平均 Durationが Blue の 2 倍以下かつ回答が質問に沿っている。Green が 3 回未満なら、もう 30 回呼ぶ
- 2-1 Green の変更：model_id を us.amazon.nova-lite-v1:0 → us.amazon.nova-micro-v1:0（応答を速くできるか確かめるため）
- 2-1 各段階の plan の最後の行：
  - エイリアス化：Plan: 3 to add, 3 to change, 2 to destroy.
  - カナリア：Plan: 0 to add, 2 to change, 0 to destroy.
  - 切り替え：Plan: 0 to add, 1 to change, 0 to destroy.
  - 切り戻し：Plan: 0 to add, 1 to change, 0 to destroy.
- 2-1 カナリアの結果：30 回中 version 1 が <n></n> 回、version 2 が <m></m> 回。ログの Using model は [1] が nova-lite、[2] が nova-micro。平均 Duration は v1 <x></x> ms、v2 <y></y> ms。エラー 0 件
- 2-1 切り替えたか、切り戻したか、その理由：基準を満たしたので切り替えた。その後、手順どおりに切り戻した
- 2-1 切り戻しにかかった時間：plan と apply で 約 40 秒
- 2-1 Terraform を通さずに切り戻したときの plan と、どちらにそろえたか：
  function_version = "2" -> "1" のずれが出た。terraform apply で 1 にそろえた。tfvars を 2 にして No changes にした。
- 2-2 使った AI と、指示（貼り付け）：Claude Code
  - 指示:
```text
  Situation: The user is working on 発展2 on @data/lectures/07/problem.md. 
Task: Help the user understand the canary development.
Action:
- propose a plan to finish this task.
```
- 2-2 ① デプロイの報告と、自分の判断：AI の要約とくにplan の件数・変わるリソース を自分でも読んで承認した。
- 2-2 ② カナリアの状況の報告と、自分の判断：回数・エラー・Duration の表、AI の提案を確かめ、切り戻しを指示した。
- 2-2 ③ 切り替えの報告と、自分の判断：plan の内容、適用後すべて version x になったので完了とした
- 2-2 AI の誤り・ルールに反した動き、自分で行った 2-1 との違い：回答が途中で切れていることを見ていなかった。承認前にコマンドを実行しようとした。

## 片付け

<!-- 宿題まで書き終え、もう AWS を使わないと決めたときに片付けて、この欄を書いて push します。
     期限を過ぎても発展を続ける場合は「後で行う」を選んで予定の時期を書き、片付けたらこの欄を書き直して push します。 -->

- 片付けの状況：済
- `terraform destroy` の最後の行：Destroy complete! Resources: 44 destroyed.
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：<the script's actual last line, with the account ID replaced by <ACCOUNT_ID>>
