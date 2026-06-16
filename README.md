# testing-app-practice

## 概要
COACHTECH 教材 Tutorial 10-5「テスト ハンズオン演習」で作成した成果物です。
Laravelのテスト機能を使用し、ユーザー作成機能の正常系・異常系テストを実装しました。

## 使用技術
- PHP 8.x
- Laravel 10.x
- PHPUnit（テスト）
- Eloquent / Factory

## 学んだこと
- Factoryを利用してテスト用データを簡単に作成できることを学んだ。
- assertDatabaseHasを使用してデータベースへの保存結果を検証できることを学んだ。
- expectExceptionを使用して例外発生を確認するテストの書き方を学んだ。

## 動作確認
./vendor/bin/sail up -d
./vendor/bin/sail artisan test --filter UserTest
以下を確認してください。
- ユーザー作成テストがPASSする
- メールアドレス重複テストがPASSする
- テスト結果が緑色で表示される
