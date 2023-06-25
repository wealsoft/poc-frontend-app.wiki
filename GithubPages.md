# 基本

- [サブドメインの設定](https://docs.github.com/ja/pages/configuring-a-custom-domain-for-your-github-pages-site/about-custom-domains-and-github-pages)
 - PagesのサブドメインをDNSプロバイダーのCNAMEレコードから参照するように設定する
- [Actionsを使用したPagesへのデプロイ](https://docs.github.com/ja/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site#%E3%82%AB%E3%82%B9%E3%82%BF%E3%83%A0-github-actions-%E3%83%AF%E3%83%BC%E3%82%AF%E3%83%95%E3%83%AD%E3%83%BC%E3%81%AB%E3%82%88%E3%82%8B%E5%85%AC%E9%96%8B)

# 統合テスト

## jekyll

GithubPagesへ公開する前にSeleniumを使用した自動統合テストを実施するためのナレッジ
- GithubPagesは[jekyllを利用しているよう](https://docs.github.com/ja/pages/setting-up-a-github-pages-site-with-jekyll/testing-your-github-pages-site-locally-with-jekyll)
- [jekyllは公式のDockerイメージがある](https://hub.docker.com/r/jekyll/jekyll/)ためこれを使用するのが最も低コスト
 - 2023/6/25現在、[ローカルでコンテナー起動するとwebrickが見つからない](https://tex2e.github.io/blog/ruby/jekyll-cannot-load-webrick)と怒られたため、Dockerfileを自分で書く必要はありそう

```Dockerfile
FROM jekyll/jekyll@sha256:8bac87ae717c04e2440ccac450cceb504894970b01a10e99a41529dc20476106
RUN gem install webrick
WORKDIR /srv/jekyll
# jekyllでホストするファイルをローカル上からコピーする（今回はSSGでエクスポートしたファイル）
COPY ./out/. .
RUN chown -R jekyll:jekyll .
EXPOSE 4000
CMD jekyll server --force_polling
```

```bash
$ docker build -t github_pages_test_env .
$ docker run --rm -it -p 4000:4000 github_pages_test_env
```

## Serviceコンテナー

https://docs.github.com/ja/actions/using-containerized-services/about-service-containers

# 関連ページ

- https://qiita.com/shifumin/items/8d5d26dfa18d4b62d873
- https://docs.github.com/ja/actions/using-containerized-services/about-service-containers
