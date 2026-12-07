# AWS インフラ構築・検証手順書

## 1. 概要

2026年12月6日に実施した学習用のAWS構築内容を、再現可能な手順として整理したものです。コマンド例は再現用に整理しており、実行履歴の完全な転記ではありません。IPアドレスやアカウント固有のIDは記載しません。

## 2. 事前準備

1. ルートユーザーのMFAを設定し、ルートアクセスキーが存在しないことを確認する。
2. AWS Budgetsで予算通知を設定する。
3. IAMユーザー `aws-study` を作成し、MFAを設定する。今回は学習用に `AmazonEC2FullAccess` を使用した。実環境では必要な操作に絞った権限設計を行う。
4. 学習用ユーザーでAWSコンソールへログインし、東京リージョンを選択する。

## 3. ネットワーク構築

| リソース | 設定 |
| --- | --- |
| VPC | study-vpc / 10.0.0.0/16 |
| Public Subnet | study-public-subnet / 10.0.1.0/24 / ap-northeast-1a |
| Private Subnet | study-private-subnet / 10.0.2.0/24 / ap-northeast-1a |
| IGW | study-igw |
| Public Route Table | study-public-rt |

1. VPCを作成する。
2. パブリック・プライベートの2つのサブネットを作成する。
3. IGWを作成し、VPCにアタッチする。
4. パブリック用ルートテーブルに `0.0.0.0/0 → IGW` を追加し、パブリックサブネットのみを明示的に関連付ける。
5. プライベートサブネットはメインルートテーブルを利用し、localルートのみとする。

![VPCリソースマップ](public-images/vpc-resource-map.png)

![ルートテーブル](public-images/route-table.png)

## 4. セキュリティグループ

`study-web-sg` を作成する。インバウンドルールは次のとおり。

| タイプ | プロトコル | ポート | ソース |
| --- | --- | --- | --- |
| SSH | TCP | 22 | 管理端末のグローバルIPv4 /32 |
| HTTP | TCP | 80 | 管理端末のグローバルIPv4 /32 |

アウトバウンドは既定の全許可ルールを使用した。HTTPは学習・検証用であり、本番運用ではHTTPS化や必要な通信に絞った制御を検討する。

![セキュリティグループ](public-images/security-group.png)

## 5. EC2の作成

| 項目 | 設定 |
| --- | --- |
| Name | study-web-server |
| AMI | Amazon Linux 2023 / x86_64 |
| インスタンスタイプ | t3.micro |
| サブネット | study-public-subnet |
| パブリックIPv4 | 自動割り当て有効 |
| セキュリティグループ | study-web-sg |
| キーペア | study-key |
| EBS | gp3 / 8 GiB / 暗号化有効 |
| CPUクレジット | standard |
| IMDSv2 | Required |
| 詳細モニタリング | 無効（基本モニタリングを利用） |

起動後、EBSの暗号化状態とIMDSv2の設定を確認する。

![EC2詳細](public-images/ec2-instance-1.png)

![EBS設定](public-images/ebs-encryption-1.png)

![EBS暗号化](public-images/ebs-encryption-2.png)

## 6. SSH接続とApacheの設定

Macのターミナルで秘密鍵の権限を変更し、EC2に接続する。`EC2_PUBLIC_IP` は実際のパブリックIPv4に置き換える。秘密鍵はGitHubに掲載しない。

```bash
chmod 400 ~/Downloads/study-key.pem
ssh -i ~/Downloads/study-key.pem ec2-user@EC2_PUBLIC_IP
```

初回接続時はSSHホスト鍵のフィンガープリントをAWSのシステムログと照合する。

接続後、Apacheをインストールして起動する。

```bash
sudo dnf install -y httpd
sudo systemctl start httpd
sudo systemctl enable httpd
sudo systemctl status httpd
```

ドキュメントルート `/var/www/html/` に学習用の `index.html` を配置する。配置するHTMLは、VPCやサブネット、OSなどの構成情報を記載した静的ページとする。

```bash
curl -I http://localhost
sudo ss -lntp
sudo tail -n 10 /var/log/httpd/access_log
sudo tail -n 10 /var/log/httpd/error_log
```

HTTP 200 OK、TCP 80の待ち受け、Apacheログを確認する。Macのブラウザからも `http://EC2_PUBLIC_IP` を開いて表示を確認する。

## 7. 通信制御の検証

SSHからログアウトし、Macのターミナル上で以下を実行する。

```bash
exit
```

```bash
curl -I --connect-timeout 5 http://EC2_PUBLIC_IP
```

| 手順 | 実測結果 |
| --- | --- |
| HTTP許可ルールがある状態 | HTTP 200 OK |
| HTTP許可ルールのみを削除 | 約5秒後にタイムアウト |
| HTTP許可ルールを同じ送信元 /32 で復旧 | HTTP 200 OK |

EC2内部でlocalhostにアクセスする試験と、管理端末からパブリックIPへアクセスする試験は目的が異なる。セキュリティグループの外部通信制御は管理端末から検証する。

![検証結果](public-images/security-group-test.png)

### HTTP 403の調査

Apacheエラーログの `AH01276` から、DirectoryIndexに対応するファイルが見つからず、ディレクトリ一覧表示が禁止されていることを確認した。`index.html` の配置後にHTTP 200 OKとなった。

## 8. 監視と正常性確認

EC2のモニタリングタブでCloudWatchの基本メトリクス（CPU使用率、ネットワーク送受信量、CPUクレジットなど）を確認する。

EC2のステータスとアラームタブでシステム、インスタンス、EBSの3つのチェックが合格したことを確認する。アラーム設定やCloudWatch Logsへのログ転送は今回の実施範囲外。

![CloudWatch](public-images/cloudwatch.png)

![ステータスチェック](public-images/ec2-status-check.png)

## 9. 終了処理・費用管理

1. 必要な検証結果を保存する。
2. EC2を停止し、状態が「停止済み」になったことを確認する。
3. AWSの請求情報を確認する。EC2停止後もEBSなどの料金は発生し得る。自動割り当てのパブリックIPv4は通常、停止時に解放される。
4. 学習環境が不要になったら、必要なデータを保管したうえでEC2の終了、不要なEBS等の削除を行う。今回は停止まで実施し、削除・最終請求確認は別途行う。

## 10. 参考・注意事項

- AWS公式ドキュメント：[Amazon VPC](https://docs.aws.amazon.com/vpc/latest/userguide/what-is-amazon-vpc.html)、[Amazon EC2](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/concepts.html)
- 本資料は学習用であり、可用性・バックアップ・HTTPS・アラーム・IaC等の本番向け構成は未実装。
- 公開用スクリーンショットのみをリポジトリに掲載し、元画像、秘密鍵、認証情報は含めない。
