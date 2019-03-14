# インフラストラクチャを自動化したい
## Infrastructure as Code
### CloudFormation
- JSON、YAMLでテンプレートを使用したAWSリソースの起動、設定、接続をする
- DependsOn属性：依存関係を表す（DBを立ち上げないとWebサーバは立ち上げないよ　等）
- 失敗になりうるものは何か？
  - 環境固有のもの（キーペア、セキュリティグループ名、サブネットIDとかベタ打ちできるけど失敗に至る可能性あり）

### Elastic Beanstalk
- PaaS
- Lambdaとだいたい一緒
- ブルー/グリーンデプロイ機能をもっている

### OpsWorks
- めっきりみません。
- Chefマネージドサービス

### Systems Manager
- 設定の自動化と大規模なシステムの継続的な管理を可能にする機能
- Run Commandが成長してSystems Managerになった
- OSのパッチ、イメージ作成、コマンド実行

