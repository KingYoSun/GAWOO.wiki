# 概要
* IPFSにDagJWSで署名する

-------------------DagJWSについて---------------------------
* [チュートリアル](https://blog.ceramic.network/how-to-store-signed-and-encrypted-data-on-ipfs/)
* https://developers.ceramic.network/reference/core-clients/did-jsonrpc/
* https://ceramicnetwork.github.io/js-did/classes/did.html#createdagjwe
* https://github.com/ceramicnetwork/js-dag-jose

-------------------ceramic networkについて-------------------------
* JSONで保存するツイートに相当するオブジェクト。iDXとCeramic Networkを合わせると本人確認のロジックをお任せできそう
* Ceramic Networkの永続性・可用性はノードに依存しているため大量のPOSTを記録するのには向かない
* iDXの証明だけを付属したJSON形式でIPFSに保存するのが望ましい？