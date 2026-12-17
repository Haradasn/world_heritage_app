# world_heritage_app

世界遺産検定1級を想定した4択の練習問題を、AI がその場で作る Web アプリの試作です。地域を選ぶと、問題、解答、登録年や登録基準などの解説、写真が表示されます。

作った過程は Qiita の記事「[Vercel AI SDKで世界遺産検定のWEBアプリを作った](https://qiita.com/Haradasn/items/7f8ebf3dbe7ac9f5f905)」に書いています。

> 2023年11月に作ったもので、更新は終えています。Web での公開も2026年12月に終了しました。コードは記録として残しています。問題と解説は AI が作るため、誤りを含むことがあります。

## 技術

Next.js / TypeScript / Vercel AI SDK / OpenAI API / Google Custom Search API（写真の検索）/ Tailwind CSS・daisyUI

## 動かし方

`.env.local` に次の値を設定します。

| 名前 | 内容 |
| --- | --- |
| `OPENAI_API_KEY` | OpenAI の API キー |
| `NEXT_PUBLIC_GOOGLE_API_KEY` | Google Custom Search の API キー |
| `GOOGLE_API_CX_KEY` | 検索エンジンの ID |
| `NEXT_PUBLIC_SITE_URL` | サイトの URL（手元では `http://localhost:3000`） |

```bash
npm install
npm run dev
```
