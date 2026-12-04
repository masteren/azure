# テスト前お助け掲示板 / Pre-Exam Help Board / 考前互助留言板

**[日本語](#日本語) · [English](#english) · [中文](#中文)**

---

## 日本語

HAL東京の Azure の授業課題です。定期テスト前に、同じ学校の高校生どうしが「わからない問題」を質問し合い、教え合える掲示板です。

- **機能**：質問の投稿（問題集やノートの写真も添付可）、回答、「わたしも知りたい」、解決済みにする
- **技術**：Python / Flask、Azure Table Storage（質問・回答）、Azure Blob Storage（画像）
- **要件定義**：[requirements.md](requirements.md)

依存パッケージを入れ、`AZURE_STORAGE_CONNECTION_STRING` を環境変数に設定してから起動します。

```bash
pip install -r requirements.txt
export AZURE_STORAGE_CONNECTION_STRING="..."
python app.py
```

## English

A class assignment for the Azure course at HAL Tokyo: a board where high school students at the same school can ask each other about problems they don't understand before exams, and teach each other.

- **Features**: post questions (with photos of workbooks or notes), answer, "me too", mark as solved
- **Tech**: Python / Flask, Azure Table Storage (questions and answers), Azure Blob Storage (images)
- **Requirements** (Japanese): [requirements.md](requirements.md)

Install the dependencies, set `AZURE_STORAGE_CONNECTION_STRING` as an environment variable, then run the app.

```bash
pip install -r requirements.txt
export AZURE_STORAGE_CONNECTION_STRING="..."
python app.py
```

## 中文

HAL 东京 Azure 课程的作业。定期考试前，同一所学校的高中生可以互相提问「不会的题」、互相讲解的留言板。

- **功能**：发布问题（可附习题册或笔记的照片）、回答、「我也想知道」、标记为已解决
- **技术**：Python / Flask、Azure Table Storage（问题和回答）、Azure Blob Storage（图片）
- **需求定义**（日文）：[requirements.md](requirements.md)

先安装依赖，把 `AZURE_STORAGE_CONNECTION_STRING` 设为环境变量，再启动应用。

```bash
pip install -r requirements.txt
export AZURE_STORAGE_CONNECTION_STRING="..."
python app.py
```
