# AWS Infrastructure Portfolio

AWS上でネットワークとLinux Webサーバーを構築し、通信制御・セキュリティ設定・動作検証・基本監視まで実践した個人学習プロジェクトです。

## 1. 目的

AWS Certified Solutions Architect – Associate（SAA）の学習で得た知識を実際の構築に結び付け、インフラエンジニアに必要なネットワーク、Linux、セキュリティ、運用監視の基礎を身に付けることを目的としました。

- 構築日：2026年12月6日
- 構築方法：AWSマネジメントコンソールおよびMacのターミナル
- 学習方法：AIによる手順・エラー調査の支援を受けながら、自分で操作・設定・検証を実施

## 2. システム構成図

![AWS構成図](architecture.png)

東京リージョンにVPCを作成し、パブリックサブネットとプライベートサブネットを分離しました。Webサーバーはパブリックサブネットに配置し、接続元IPを限定しています。プライベートサブネットにはインスタンスを配置していません。

## 3. 使用技術・構成

| 項目 | 設定 |
| --- | --- |
| リージョン / AZ | ap-northeast-1 / ap-northeast-1a |
| VPC | study-vpc / 10.0.0.0/16 |
| パブリックサブネット | study-public-subnet / 10.0.1.0/24 |
| プライベートサブネット | study-private-subnet / 10.0.2.0/24 |
| Internet Gateway | study-igw |
| パブリックルートテーブル | study-public-rt / 0.0.0.0/0 → IGW |
| プライベート側ルートテーブル | VPC内のlocalルートのみ |
| EC2 | study-web-server / t3.micro |
| OS / Webサーバー | Amazon Linux 2023 / Apache HTTP Server |
| EBS | gp3 / 8 GiB / 暗号化済み |
| セキュリティグループ | study-web-sg |
| インスタンスメタデータ | IMDSv2必須 |
| 監視 | Amazon CloudWatch 基本モニタリング |

## 4. 設計意図とセキュリティ対策

- **ネットワーク分離：** インターネットへの経路を持つサブネットと、VPC内のローカル経路のみを持つサブネットを分けました。
- **アクセス制御：** SSH（TCP 22）とHTTP（TCP 80）のインバウンド通信を、管理端末のグローバルIPv4アドレス（/32）のみに限定しました。
- **認証・権限管理：** ルートユーザーと学習用IAMユーザーにMFAを設定し、構築作業にはEC2操作用のIAMユーザーを利用しました。学習用にAWS管理ポリシーを使用したため、操作単位へのさらなる権限縮小は今後の課題です。
- **データ保護：** EBSの暗号化を有効にし、IMDSv2を必須に設定しました。SSH秘密鍵は公開対象から除外しています。
- **コスト管理：** AWS Budgetsで通知を設定し、検証後にEC2を停止しました。

![VPCリソースマップ](public-images/vpc-resource-map.png)

![セキュリティグループ](public-images/security-group.png)

## 5. 動作検証

| 検証項目 | 結果 |
| --- | --- |
| SSHによるEC2への接続 | 成功 |
| Apacheの起動・自動起動設定 | 成功 |
| Webページのブラウザ表示 | 成功 |
| EC2内部からlocalhostへのHTTP通信 | HTTP 200 OK |
| 管理端末からEC2へのHTTP通信 | HTTP 200 OK |
| HTTP許可ルール削除後の外部通信 | タイムアウト |
| HTTP許可ルール復旧後の外部通信 | HTTP 200 OK |
| EC2ステータスチェック | 3/3合格 |
| EBS暗号化 / IMDSv2 | 暗号化済み / Required |

### Webページ表示

![Webページ](public-images/web-page.png)

### 通信遮断・復旧テスト

セキュリティグループのHTTP許可ルールを削除し、管理端末からの通信がタイムアウトすることを確認しました。その後、同じルールを復旧させてHTTP 200 OKが返ることを確認しました。

![通信遮断・復旧テストとApacheログ](public-images/security-group-test.png)

## 6. トラブルシューティング

構築中にHTTP 403 Forbiddenが発生しました。Apacheのエラーログには、ドキュメントルートにDirectoryIndexとして利用できるファイルがなく、ディレクトリ一覧表示も禁止されていることが記録されていました。

`/var/www/html/index.html` を配置した後、HTTP 200 OKとブラウザでの表示を確認しました。HTTP応答とログから原因を切り分けることの重要性を学びました。

また、Compute Optimizerなどの閲覧権限に関する警告が出ましたが、今回の構築・検証に不要な機能だったため、追加の権限付与は行いませんでした。

## 7. 運用監視・コスト管理

CloudWatchの基本モニタリングでCPU使用率、ネットワーク通信量、CPUクレジットなどを確認しました。EC2のシステム・インスタンス・EBSステータスチェックはすべて合格していました。

![CloudWatch](public-images/cloudwatch.png)

![EC2ステータスチェック](public-images/ec2-status-check.png)

検証終了後はEC2を停止しました。停止中もEBSの保存料金は発生するため、不要になったリソースは削除する必要があります。現在、常時公開しているWebサービスではありません。

## 8. 学んだこと・今後の改善

今回の実践を通じ、ネットワーク経路、セキュリティグループ、OS上のサービスの状態をそれぞれ確認する必要があることを学びました。

本構成は基礎学習用であり、本番環境を想定した可用性・運用設計までは実装していません。今後は以下に取り組みたいと考えています。

- HTTPS化と、プライベートサブネット内のWebサーバーへのALB経由のアクセス
- SSHの直接公開に代わるAWS Systems Manager Session Managerの利用
- 複数AZへの展開、バックアップ・復旧設計
- CloudWatchアラームやログ収集の設定
- IAM権限の細分化、TerraformまたはCloudFormationによるIaC化

## 9. 詳細資料

- [構築・検証手順書](build-guide.md)
- [構成図の編集用ファイル](architecture.drawio)
- [ルートテーブル](public-images/route-table.png)
- [EC2詳細 1](public-images/ec2-instance-1.png) / [EC2詳細 2](public-images/ec2-instance-2.png)
- [EBS設定](public-images/ebs-encryption-1.png) / [EBS暗号化](public-images/ebs-encryption-2.png)

※ スクリーンショットは構築時に取得し、公開不要なIPアドレス、アカウントID、リソースIDなどをマスキングしています。
