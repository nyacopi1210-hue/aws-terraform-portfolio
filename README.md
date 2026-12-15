# TerraformによるAWSインフラ構築（作成中）

## 概要

Terraformを用いて、AWS上にマルチAZ・3層アーキテクチャを構築するポートフォリオです。

以前構築したAWS環境をIaC（Infrastructure as Code）によってコード化し、インフラ構築の自動化と再現性の向上を目指します。

※ AWSマネジメントコンソールを使用して構築した環境については、[こちら](https://github.com/nyacopi1210-hue/portfolio)をご参照ください。

## 改善点

- Terraformによるインフラのコード化
- NAT Gatewayの冗長化
- RDSのマルチAZ化

## 使用技術

- AWS
- Terraform
- Git / GitHub

## 構成図
<img src="architecture.png" alt="AWS構成図" width="600">

## 進捗状況

現在、構成図の作成および設定値の整理を行い、Terraformによる実装を進めています。
