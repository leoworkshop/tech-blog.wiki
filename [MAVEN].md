# 現象

netbeans8.0.2　でMavenプロジェクトを作成する時、途中で下記のようなエラーが発生してプロジェクトは作成できません。

Failed to execute goal org.apache.maven.plugins:maven-archetype-plugin:3.1.1:generate (default-cli) on project standalone-pom: The desired archetype does not exist (org.codehaus.mojo.archetypes:webapp-javaee6:1.5) -> [Help 1]


# エラー情報
501 HTTPS Required. 
Use https://repo.maven.apache.org/maven2/
More information at https://links.sonatype.com/central/501-https-required


# 原因

The Central Repository is Moving to HTTPS

https://blog.sonatype.com/central-repository-moving-to-https


# 対応

Central Repository に以下の設定をしている方は https://~ に変更必要そうです。

http://repo1.maven.org/maven2/ → https://repo1.maven.org/maven2/

↓

http://repo.maven.apache.org/maven2/ → https://repo.maven.apache.org/maven2/

ただ、置換方法は難しいそうです。

できれば開発ツールをバージョンアップしたら方が良さそうです。

Netbeans 11.0 LTS (or 11.2)

Maven 3.3.9 version
