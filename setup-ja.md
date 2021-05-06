# セットアップ
- pom.xml
"pom.xml"の<dependencies＆gt;と</dependencies＆gt;に下記のソースコードを挿入してください。
```xml
      <dependency>
            <groupId>ml.pkom.jsonconfig</groupId>
            <artifactId>jsonconfig</artifactId>
            <version>1.0.0</version>
            <scope>provided</scope>
      </dependency>
```
上記のことができたら、プロジェクトをビルドしてください。(mvn clear install)