本次專案建立翻譯流程與測試網站，使用 Weblate 與 Github 搭建翻譯平台，協助譯者與校閱者在翻譯、校閱過程中的溝通與作業。

## 工作平台簡介

### Weblate

Weblate 主要是整合版本控制（如：git）在網頁介面上編輯的翻譯工具且支援多格式的輸出，並可共用字彙庫，方便譯者達成翻譯一致信。

Weblate 使用 GNU GPLv3+ 方式授權釋出，本次專案使用「自行架設」方案建構翻譯平台。https://weblate.org/zh-hant/hosting/

目前主要開源軟體在地化使用 weblate 為翻譯平台：openSUSE, Mattermost, F-Droid, Tor Project … 與約 900 開源專案使用。https://hosted.weblate.org/projects/

### Github

GitHub 是一個線上軟體原始碼代管服務平台，使用 Git 作為版本控制軟體並支援建立私有倉庫。


## 翻譯平台建構

本次專案使用 Weblate (docker-compose) 版本建立，並依軟體基本需求，在 AWS EC2 建立一個 t4g.medium instance、Ubuntu 22.04.1 LTS（20 GB），並全程連線使用 TLS1.3（憑證發行商 Let's Encrypt）確保資料傳遞安全與避免網絡連線被攔截和竄改。

* AWS EC2：t4g.medium
* OS/Arch: Ubuntu 22.04.1 LTS, linux/arm64
* Docker Engine - Community: 20.10.21
* Weblate (docker-compose): 4.14.2 https://github.com/WeblateOrg/docker-compose

### Weblate 下載

本次專案使用 weblate (docker compose) 版本，可直接使用 git 將此版本下載。

```bash
git clone https://github.com/WeblateOrg/docker-compose.git
cd docker-compose
```

### Weblate 設定檔

調整以下設定檔至合適的資訊：

```yaml
version: '3'
services:
  weblate:
  image: weblate/weblate:latest
  ports:
    - 127.0.0.1:8787:8080
  environment:
    WEBLATE_DEBUG: 0
    WEBLATE_ADMIN_EMAIL: {admin mail}
    WEBLATE_ADMIN_PASSWORD: {admin password}
    WEBLATE_SERVER_EMAIL: {server admin mail}
    WEBLATE_DEFAULT_FROM_EMAIL: {sender mail}
    WEBLATE_EMAIL_HOST: email-smtp.us-east-1.amazonaws.com
    WEBLATE_EMAIL_HOST_USER: {AWS SES API Token}
    WEBLATE_EMAIL_HOST_PASSWORD: {AWS SES API Key}
    WEBLATE_TIME_ZONE: "Asia/Taipei"
    WEBLATE_SITE_DOMAIN: {website domain}
    WEBLATE_ENABLE_HTTPS: 1
    WEBLATE_REGISTRATION_OPEN: 0
    WEBLATE_WORKERS: 1
    CELERY_MAIN_OPTIONS: --concurrency=1
    CELERY_NOTIFY_OPTIONS: --concurrency=1
    CELERY_TRANSLATE_OPTIONS: --concurrency=1
```

### Weblate 啟動

設定檔完成後可以在 weblate 資料夾建立與啟動。

```bash
docker compose up –build
```

第一次執行需要等待些許時間初始化。

## GOV.UK Forms

### 建立翻譯設定檔

在 weblate 翻譯介面建立翻譯元件，元件的設定可以參考以下設定方式。

由於 Forms 的翻譯文檔依官方專案的設計是拆成 18 份檔案，因此依其架構需為 18 份翻譯位置設定。

#### Forms Main

* 檔案格式：`Ruby Yaml 檔`
* 語言篩選：`^[^.]+$`
* 檔案遮罩：`config/locales/*.yml`
* 單語的基底語言檔：`config/locales/en.yml`
* 新翻譯模版：`config/locales/en.yml`

#### Forms / address_settings

* 檔案格式：`Ruby Yaml 檔`
* 語言篩選：`^[^.]+$`
* 檔案遮罩：`config/locales/forms/address_settings.*.yml`
* 單語的基底語言檔：`config/locales/forms/address_settings.yml`
* 新翻譯模版：`config/locales/forms/address_settings.yml`

#### Forms / change_name

* 檔案格式：`Ruby Yaml 檔`
* 語言篩選：`^[^.]+$`
* 檔案遮罩：`config/locales/forms/change_name.*.yml`
* 單語的基底語言檔：`config/locales/forms/change_name.yml`
* 新翻譯模版：`config/locales/forms/change_name.yml`


#### Forms / contact_details

* 檔案格式：`Ruby Yaml 檔`
* 語言篩選：`^[^.]+$`
* 檔案遮罩：`config/locales/forms/contact_details.*.yml`
* 單語的基底語言檔：`config/locales/forms/contact_details.yml`
* 新翻譯模版：`config/locales/forms/contact_details.yml`

#### Forms / date_settings

* 檔案格式：`Ruby Yaml 檔`
* 語言篩選：`^[^.]+$`
* 檔案遮罩：`config/locales/forms/date_settings.*.yml`
* 單語的基底語言檔：`config/locales/forms/date_settings.yml`
* 新翻譯模版：`config/locales/forms/date_settings.yml`

#### Forms / declaration

* 檔案格式：`Ruby Yaml 檔`
* 語言篩選：`^[^.]+$`
* 檔案遮罩：`config/locales/forms/declaration.*.yml`
* 單語的基底語言檔：`config/locales/forms/declaration.yml`
* 新翻譯模版：`config/locales/forms/declaration.yml`

#### Forms / delete_confirmation

* 檔案格式：`Ruby Yaml 檔`
* 語言篩選：`^[^.]+$`
* 檔案遮罩：`config/locales/forms/delete_confirmation.*.yml`
* 單語的基底語言檔：`config/locales/forms/delete_confirmation.yml`
* 新翻譯模版：`config/locales/forms/delete_confirmation.yml`

#### Forms / make_live

* 檔案格式：`Ruby Yaml 檔`
* 語言篩選：`^[^.]+$`
* 檔案遮罩：`config/locales/forms/make_live.*.yml`
* 單語的基底語言檔：`config/locales/forms/make_live.yml`
* 新翻譯模版：`config/locales/forms/make_live.yml`

#### Forms / mark_complete

* 檔案格式：`Ruby Yaml 檔`
* 語言篩選：`^[^.]+$`
* 檔案遮罩：`config/locales/forms/mark_complete.*.yml`
* 單語的基底語言檔：`config/locales/forms/mark_complete.yml`
* 新翻譯模版：`config/locales/forms/mark_complete.yml`

#### Forms / name_settings

* 檔案格式：`Ruby Yaml 檔`
* 語言篩選：`^[^.]+$`
* 檔案遮罩：`config/locales/forms/name_settings.*.yml`
* 單語的基底語言檔：`config/locales/forms/name_settings.yml`
* 新翻譯模版：`config/locales/forms/name_settings.yml`

#### Forms / privacy_policy

* 檔案格式：`Ruby Yaml 檔`
* 語言篩選：`^[^.]+$`
* 檔案遮罩：`config/locales/forms/privacy_policy.*.yml`
* 單語的基底語言檔：`config/locales/forms/privacy_policy.yml`
* 新翻譯模版：`config/locales/forms/privacy_policy.yml`

#### Forms / selections_settings_form

* 檔案格式：`Ruby Yaml 檔`
* 語言篩選：`^[^.]+$`
* 檔案遮罩：`config/locales/forms/selections_settings_form.*.yml`
* 單語的基底語言檔：`config/locales/forms/selections_settings_form.yml`
* 新翻譯模版：`config/locales/forms/selections_settings_form.yml`

#### Forms / submission_email_form

* 檔案格式：`Ruby Yaml 檔`
* 語言篩選：`^[^.]+$`
* 檔案遮罩：`config/locales/forms/submission_email_form.*.yml`
* 單語的基底語言檔：`config/locales/forms/submission_email_form.yml`
* 新翻譯模版：`config/locales/forms/submission_email_form.yml`

#### Forms / text_settings

* 檔案格式：`Ruby Yaml 檔`
* 語言篩選：`^[^.]+$`
* 檔案遮罩：`config/locales/forms/text_settings.*.yml`
* 單語的基底語言檔：`config/locales/forms/text_settings.yml`
* 新翻譯模版：`config/locales/forms/text_settings.yml`

#### Forms / type_of_answer

* 檔案格式：`Ruby Yaml 檔`
* 語言篩選：`^[^.]+$`
* 檔案遮罩：`config/locales/forms/type_of_answer.*.yml`
* 單語的基底語言檔：`config/locales/forms/type_of_answer.yml`
* 新翻譯模版：`config/locales/forms/type_of_answer.yml`

#### Forms / what_happens_next

* 檔案格式：`Ruby Yaml 檔`
* 語言篩選：`^[^.]+$`
* 檔案遮罩：`config/locales/forms/what_happens_next.*.yml`
* 單語的基底語言檔：`config/locales/forms/what_happens_next.yml`
* 新翻譯模版：`config/locales/forms/what_happens_next.yml`

## 建立測試網站

建立 Forms 的測試網站（alphagov.forms-admin）需要其他兩個後端專案 API（alphagov.forms-api）、Runner（alphagov.forms-runner），與 Redies（alphagov.forms-runner 相依使用）、PostgreSQL（alphagov.forms-admin 相依使用）。

### 預先啟動資料庫與快取

啟動 PostgreSQL 資料庫

```bash
docker run -d \
	-e POSTGRES_USER=rails \
	-e POSTGRES_PASSWORD=password \
	--name form_db \
	postgres
```

啟動 Redis 快取

```bash
docker run -d --name form_redis redis
```

### 建立與啟動後端專案

#### govuk-form-runner

建立 govuk-form-runner docker 映像檔

```bash
docker build -t govuk-form-runner .
```

啟動 govuk-form-runner 容器

```bash
docker run -it \
	--name govuk_form_runner \
	-e REDIS_URL='redis://redis:6379/0' \
	-e RAILS_ENV=development \
	-e NODE_ENV=development \
	--link form_redis:redis \
	--user root \
	-p 127.0.0.1:3001:3001 \
	govuk-form-runner sh
```

啟動容器後，執行 run_init_install.sh 在容器內進行設定與後端專案啟動。

```bash
sh run_init_install.sh
```

#### alphagov.forms-api

建立 alphagov.forms-api docker 映像檔

```bash
docker build -t govuk-form-api .
```

啟動 govuk-form-api 容器

```bash
docker run -it \
	--name govuk_form_api \
	--hostname govuk_form_api \
	-e RAILS_ENV=development \
	-e DATABASE_URL="postgres://rails:password@db/rails" \
	--link form_db:db \
	--link form_redis:redis \
	--user root \
	-p 9292:9292 \
	govuk-form-api sh
```

啟動容器後，執行 run_init_install.sh 在容器內進行設定與後端專案啟動。

```bash
sh run_init_install.sh
```

#### alphagov.forms-admin

建立 alphagov.forms-admin 映像檔

```bash
docker build -t govuk-form .
```

啟動 alphagov.forms-admin 容器

```bash
docker run -it \
	--name web_form \
	-e GOVUK_APP_DOMAIN=0.0.0.0 \
	-e PAAS_ENVIRONMENT=development \
	-e RAILS_ENV=development \
	-e NODE_ENV=development \
	-e DATABASE_URL="postgres://rails:password@db/rails" \
	-v $(pwd)/.cache:/root/.cache \
	--link form_db:db \
	--link govuk_form_runner \
	--link govuk_form_api \
	--user root \
	-p 127.0.0.1:3000:3000 \
	govuk-form:latest sh
```

啟動容器後，執行 run_init_install.sh 在容器內進行設定與後端專案啟動。

```bash
sh run_init_install.sh
```