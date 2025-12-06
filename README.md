## A Research Project Based on Google Cloud API

This is an academic research project that uses the **Google Cloud YouTube Data API** to collect, process, and analyze YouTube video data.

The project automates large-scale video information retrieval, comment extraction, and basic statistical analysis for research purposes.

## Google colud api key

```url
https://console.cloud.google.com/
```



## Data Collection

|      | Item               | API      | Coding                                                       | Test         | Data type                                                    |
| ---- | ------------------ | -------- | ------------------------------------------------------------ | ------------ | ------------------------------------------------------------ |
| 1    | TY-VIDEO-META-DATA | 可以申请 | yt_meta.ipynb                                                | $\checkmark$ | ✔ 顶层评论（top-level comments）<br/>	•	评论内容：textDisplay / textOriginal<br/>	•	评论用户名称<br/>	•	评论时间（发布时间）<br/>	•	评论点赞数<br/>	•	回复数量<br/>	•	评论 ID（用于进一步抓回复）<br/><br/>✔ 回复（reply comments）<br/>	•	回复的内容<br/>	•	回复的时间<br/>	•	回复点赞数<br/>	•	回复作者名 |
| 2    | 微信视屏           | null     | 第三方代码实现 (可行,请提供相关网址提交:用于代码实现与测试)等更新 | ✘            | ✘                                                            |

## Data tool for Analysis

|      |                                               |              |
| ---- | --------------------------------------------- | ------------ |
| 1    | 算法                                          | $\checkmark$ |
| 2    | 中文评论采用SnowNLP库，英文评论采用TextBlob库 | $\checkmark$ |
| 3    | LDA 主题分析                                  | $\checkmark$ |

Dec 6, 2025 at 10:24:30
