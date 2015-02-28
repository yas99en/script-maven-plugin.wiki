# Maven central repositoryへのアップロード

## 公式ガイドライン

* Guide to uploading artifacts to the Central Repository
 - 全体のアウトライン
 - http://maven.apache.org/guides/mini/guide-central-repository-upload.html
* Requirements
 - pom.xmlやartifactなどに対する要求事項
 - ただし、ossrhに関する設定は、後述
 - http://central.sonatype.org/pages/requirements.html
* Choosing your Coordinates
 - groupIdの付け方
 - 自分用のドメイン名をとって、名前空間として使いましょうという話
 - http://central.sonatype.org/pages/choosing-your-coordinates.html
* Working with PGP Signatures
 - gpgの使い方など
 - ほとんどが一般的な話。
 - http://central.sonatype.org/pages/working-with-pgp-signatures.html
* OSSRH Guide
 - ossrhのガイド。アウトライン。
 - mavenのcentralリポジトリは複数あるが、普通はここを利用することになる
 - http://central.sonatype.org/pages/ossrh-guide.html
* Apache Maven
 - mavenでossrhを利用するときの設定方法など
 - http://central.sonatype.org/pages/apache-maven.html
* Releasing the Deployment
 - staging repositoryの使い方など
 - http://central.sonatype.org/pages/releasing-the-deployment.html

## OSSRH

* JIRA
 - https://issues.sonatype.org/
* script-maven-repository
 - https://issues.sonatype.org/browse/OSSRH-13990
* Nexus
 - https://oss.sonatype.org/
* Release Repository
 - https://oss.sonatype.org/content/repositories/releases/
* script-maven-plugin release
 - https://oss.sonatype.org/content/repositories/releases/io/github/yas99en/script-maven-plugin/
* Snapshot Repository
 - https://oss.sonatype.org/content/repositories/snapshots/
* script-maven-plugin snapshot
 - https://oss.sonatype.org/content/repositories/snapshots/io/github/yas99en/script-maven-plugin/

## 参考ページ

* 【最新版】Maven Central Repository へのライブラリ登録方法 #maven
 - http://samuraism.jp/diary/2012/05/03/1336047480000.html
* appendix. mavenセントラルリポジトリに公開する
 - https://sites.google.com/site/yasuda/maven/appendex-mavensentoraruripojitorini-gong-kaisuru
* Javaのライブラリを作成してからMavenセントラルリポジトリに登録するまで
 - http://den2sn.hatenablog.com/entry/2013/08/06/233551
* Meven 自作のライブラリを Maven Central Repository で公開する
 - http://hondou.homedns.org/pukiwiki/pukiwiki.php?Meven%20%BC%AB%BA%EE%A4%CE%A5%E9%A5%A4%A5%D6%A5%E9%A5%EA%A4%F2%20Maven%20Central%20Repository%20%A4%C7%B8%F8%B3%AB%A4%B9%A4%EB
