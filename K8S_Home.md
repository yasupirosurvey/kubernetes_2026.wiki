### kubeadmを使用したクラスターの作成
https://kubernetes.io/ja/docs/setup/production-environment/tools/kubeadm/create-cluster-kubeadm/
### kubernetes github
https://github.com/kubernetes/kubernetes/
### kubeadm upgrade コマンドを利用してクラスタをアップグレード
https://kubernetes.io/docs/tasks/administer-cluster/kubeadm/kubeadm-upgrade/

```
* plan
このコマンドは、インストールされたバージョンとリポジトリ内の最新バージョンを比較し、クラスタがアップグレード可能かを検証します。
* apply
クラスタの中のコントロールプレーンノード一台を、指定されたバージョンにアップグレードします。
* diff
apply –-dry-run と同様に、アップグレードによって適用される差分を表示します。
* node
ワーカノード上のローカルな kubelet の設定を更新します。コントロールプレーンノードが他に存在する場合、これらのノード上のコントロールプレーンを更新します。 アップグレードの手順を一つずつ実行するための phase コマンドが利用できます。
```


### メモ書き
* コンテナのイメージをビルド、テスト、検証するためにCIのパイプライン<BR>
* eBPF<BR>
* Docker Compose ファイルを Kubernetes オブジェクトに変換できる、 Kompose のような便利なコマンドも存在します。<BR>

