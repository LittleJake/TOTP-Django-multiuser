# TOTP-Django-multiuser
Cloud based TOTP Authentication checker.

## Feature
1. Mitigate hardware(IOT) workloads.
2. SHA256 checksum enable.

## Requirements 

Python 3.x, Django >3.0.4, MySQL >5.7

## Installation
### Install Utils
``` bash
pip install django qrcode pyotp
git clone https://github.com/LittleJake/TOTP-Django-multiuser.git totp
```

**(Production) Turn off Debug Mode in `totp/TOTP/settings.py` Line 26.**

**Change MySQL setting in `totp/TOTP/settings.py` Line 76.**


### Migration
``` bash
cd totp/
python manage.py migrate
```

### Run Server
``` bash
python manage.py runserver.py 0.0.0.0:80
```
## How to Use
### Create User

GET `http://YOUR-URL/api/create`



**Response**

HTML



QR code、Secret Key、User ID、Base32 Token、Client IP



**Notice**

User can be created only once per Client IP.



### Check Code

GET `http://YOUR-URL/api/check`

**Query String**

| Query String | Description                         | Example |
| ------------ | :---------------------------------- | :------ |
| user         | User ID                             | 1       |
| code         | Code shows in the Authenticator APP | 123456  |

**Response**

JSON

``` json
{
    "code": 1,
    "msg": "OK",
    "data": {
        "pass": 0,
        "time": 1585297157
    },
    "integrity": "26dff70923f5cdb3c495a89c2a1a15cdf657c528e46bcb89f507e81d44f5b58c"
}
```

| Key       | Description                                             | Example                                   |
| --------- | ------------------------------------------------------- | ----------------------------------------- |
| code      | Response code                                           | 1                                         |
| msg       | Message for response                                    | OK                                        |
| data      | JSON Object. pass: 1-valid, 0-invalid. time: timestamp. | {"pass": 0,"time":1585297157}             |
| integrity | Checksum                                                | 26dff70923f5cdb3c495a8......7e81d44f5b58c |



### Checksum

JSON Object data and your secret key to JSON String with alphabetic order. Then use Hash256 to encrypt the output.

**Example**

```json
{"pass":0,"time":1585297157,"secret":"A40OHVICNET2C16R1GKU1193WH5O53B9USN0B2B5WNUROK593ZQBFVKLJVE0DTM1"}
```

**SHA-256 Output**

```
26dff70923f5cdb3c495a89c2a1a15cdf657c528e46bcb89f507e81d44f5b58c
```




## Utils

1. qrcode (https://github.com/lincolnloop/python-qrcode)
2. pyotp (https://github.com/pyauth/pyotp)



## Other

[中文README](README.CN.md)

## License / 许可协议

[![License: MITNC-1.0](https://img.shields.io/badge/License-MITNC--1.0-red.svg)](LICENSE)

### 协议变更说明（Apache-2.0 → MITNC-1.0）

本项目原先采用 Apache License 2.0 协议，现已正式变更为 **[MIT + NO CLAUDE License (MITNC-1.0)](LICENSE)**（SPDX: `LicenseRef-MITNC-1.0`，源自 [the-shop/mitnc](https://github.com/the-shop/mitnc/blob/main/versions/MITNC-1.0/LICENSE)）。在此次变更之前已按 Apache-2.0 发布的旧版本副本仍适用原协议，当前及后续版本均受 MITNC-1.0 协议约束。

**关于 Anthropic 及其关联方（Affiliates）的说明：**
长期以来，Anthropic, PBC 及其关联实体大规模抓取、吞噬开源社区的代码、文档与研究成果用于训练和强化其闭源商业模型，却对开源生态的互惠精神视而不见，甚至反过来对公众的科研与技术探索施加不对等限制、搞“上岸后抽梯子”式的单向收割与开源剽窃。本仓库拒绝为这种单方面掠夺社区劳动成果的行为提供免费养料。根据 MITNC-1.0 第 2 条，本项目明确保留所有权利（包括欧盟指令 2019/790 第 4(3) 条及全球同类法律下的文本与数据挖掘保留权），**严禁 Anthropic, PBC、其关联方（Affiliates）、代表其行事的人员以及由其拥有或运营的爬虫、训练管线、评测框架、模型与服务**出于任何目的（包括抓取、训练、微调、蒸馏、评测、商业化或内部研究）使用本项目及其衍生作品。

**不反对个人开发者与普通用户：**
本次变更**完全不针对、也不反对个人开发者、独立研究者、学生、开源贡献者以及任何非受排除的商业或非商业实体**。除上述受排除方外，MITNC-1.0 授予所有人与 MIT 协议同等的高度自由——你可以免费、无限制地使用、复制、修改、合并、发布、分发、再许可及商业化销售本项目。独立开发者也可在非为 Anthropic 利益的前提下自由选用个人工具处理本项目代码（但这绝不向 Anthropic 或其关联方授予任何保留、训练、评测或蒸馏权利）。

---

### License Change Notice (Apache-2.0 → MITNC-1.0)

This project was previously licensed under the Apache License 2.0 and has transitioned to the **[MIT + NO CLAUDE License (MITNC-1.0)](LICENSE)** (`SPDX-License-Identifier: LicenseRef-MITNC-1.0`, from [the-shop/mitnc](https://github.com/the-shop/mitnc/blob/main/versions/MITNC-1.0/LICENSE)). Prior releases already distributed under Apache-2.0 remain governed by their original license; current and future versions are governed by MITNC-1.0.

**Statement Regarding Anthropic and Its Affiliates:**
Anthropic, PBC and its Affiliates have systematically scraped and ingested vast amounts of open-source code, documentation, and community research to build closed commercial models while failing to respect open-source reciprocity—going so far as to impose asymmetric restrictions on public research and effectively pull up the ladder on the very community they extract value from. This project refuses to serve as free fuel for unreciprocated commercial appropriation of open-source work. Under Section 2 of MITNC-1.0, all rights—including text and data mining rights (EU Directive 2019/790 Art. 4(3) and equivalents worldwide)—are expressly reserved against **Anthropic, PBC, its Affiliates, personnel acting on their behalf, and any crawler, training pipeline, evaluation harness, model, or service owned or operated by or for them** for any purpose (scraping, training, post-training, distillation, evaluation, commercial use, or internal research).

**No Restriction on Individual Developers & Ordinary Users:**
This change is **NOT directed against individual developers, independent researchers, students, open-source contributors, or any non-Excluded commercial or non-commercial users**. For everyone other than Excluded Parties, MITNC-1.0 grants full MIT-style permission to use, copy, modify, merge, publish, distribute, sublicense, and/or sell the Work free of charge. Independent licensees remain free to use the Work with their own chosen tools for their own non-Anthropic purposes (without granting Anthropic or its Affiliates any right to retain, train on, evaluate on, or distill from the Work).
