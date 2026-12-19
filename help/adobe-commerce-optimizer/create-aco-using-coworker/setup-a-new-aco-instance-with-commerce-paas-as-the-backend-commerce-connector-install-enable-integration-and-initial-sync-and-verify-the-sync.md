---
title: Commerce Optimizer 커넥터 설치 및 동기화 확인
description: Adobe CX Enterprise Coworker을 사용하여 Commerce PaaS에 Commerce Optimizer 커넥터를 설치하고, 통합을 활성화하고, 초기 카탈로그 동기화를 확인합니다.
feature:
  - Paas
  - Install
  - Integration
  - Catalog Management
topic: Commerce
role: Admin, User
level: Intermediate
doc-type: Technical Video
duration: 328
last-substantial-update: 2026-12-14
jira: KT-23401
product_v2:
  - id: cdf0c6dd-1717-4e20-9530-a24eee57088b
    internal-label: Commerce on Cloud
  - id: d0a3eab4-7b10-4d96-a71e-6c0f8e7b7c87
    internal-label: CX Enterprise
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
  - id: ef0c45ae-6bee-4821-a65e-e1e118e8a01c
    internal-label: Commerce Optimizer
  - id: fdae8433-07cd-42e7-acce-738afe63f6bb
    internal-label: Coworker
feature_v2:
  - id: 00451af3-7b97-5414-9992-3a6c269e413f
    internal-label: Paas
  - id: 5a951749-fac9-5bc7-9a98-ebe4ff066437
    internal-label: Cloud
  - id: 6388cf7b-8a81-5248-a1e4-7bb57bbe250f
    internal-label: Install
  - id: bcd8874c-7b93-5596-bdaa-22660e84df14
    internal-label: Deploy
  - id: c18ed297-2187-4aec-affb-9d9654eca6fc
    internal-label: Catalog management
  - id: cc04bd17-78d5-5120-8c3d-1b8a57e49280
    internal-label: Integration
topic_v2:
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
TQID: https://experienceleague.adobe.com/nryhlpvV5S1RIrVY2wpG7i0vNmt0EMwCsN0IFEX6sC4
source-git-commit: 784cb93358e13c078cb3b29ebcf723c2cc0e10d6
workflow-type: tm+mt
source-wordcount: '229'
ht-degree: 0%
---
# Commerce Optimizer 커넥터 설치 및 동기화 확인

Adobe CX Enterprise Coworker이 Adobe Commerce on Cloud Infrastructure(PaaS)에 Adobe Commerce Optimizer 커넥터를 설치하고 통합을 활성화하고 초기 카탈로그 동기화를 확인하는 과정을 안내하는 방법에 대해 알아봅니다. 이 세션은 연결 세부 정보 및 API 자격 증명을 수집한 후 시리즈를 계속합니다.

## 이 비디오는 누구의 것입니까?

* Adobe Commerce 관리자
* Commerce 백엔드와 동료가 지원하는 Commerce Optimizer 통합을 설정하는 사용자

## 비디오 콘텐츠

* VS 코드에서 Coworker의 Composer 명령과 Copilot을 사용하여 커넥터를 설치하고 로컬 변경 사항을 확인한 다음 Commerce Cloud 환경에 배포합니다.
* 연결을 위해 수집된 조직 ID, 테넌트 ID, 클라이언트 ID 및 클라이언트 암호를 사용하여 `bin/magento aco:config:init`과의 통합을 사용하도록 설정하십시오. 테넌트 ID는 Commerce Optimizer 인스턴스 ID입니다.
* Commerce 관리자의 **시스템 > 데이터 전송 > 데이터 피드 동기화 상태** 및 Commerce Optimizer의 **데이터 동기화**&#x200B;에서 초기 동기화를 확인하십시오.

API 자격 증명, 특히 클라이언트 암호를 비공개로 유지합니다. 이 커넥터 연습은 Adobe Commerce cloud 또는 자체 호스팅되는 Commerce 백엔드에 적용됩니다. 다른 상거래 백엔드를 사용하는 경우 건너뜁니다.

커넥터가 설치되고 카탈로그 동기화가 확인된 상태에서 구현의 다음 단계를 위해 Coworker로 돌아갑니다.

>[!VIDEO](https://video.tv.adobe.com/v/3510544?captions=kor&learn=on)
