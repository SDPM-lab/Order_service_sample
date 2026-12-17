# order_service

Demo service in microservice architecture

這是訂單服務（Order Service）的**練習用範本**：以 CodeIgniter 4 建立，透過 CodeIgniter4-Burner（`monken/codeigniter4-burner-roadrunner`）以 RoadRunner 執行，資料庫使用 PostgreSQL。路由、Filter、Entity、migration 與測試都已準備好，但 `app/app/Controllers/v1/OrderController.php` 的 `index`、`show`、`create`、`delete` 四個方法，以及 `app/app/Models/v1/OrderModel.php` 的 `createOrderTranscation`、`deleteOrderTranscation` 只有空的骨架，留給學員自行實作。完整實作版本請參考 [SDPM-lab/Order_service](https://github.com/SDPM-lab/Order_service)。

> **狀態：** 2023 年 12 月建立的課程範本，最後一次提交為 2023-12-12，之後未再維護。

## 環境需求

- Docker 與 Docker Compose

`docker-compose.yml` 會啟動兩個容器：

| 服務 | 映像檔 | 對外連接埠 |
| --- | --- | --- |
| `order-service` | `webdevops/php:8.1`（掛載 `./app`） | `8082` → 容器內 `8080` |
| `order_DB` | `postgres:11.12`（資料庫 `order`） | `8320` → 容器內 `5432` |

## 指令

### 初次部署
初次部署環境請記得建立 `anser_project_network` 網路，以利服務間的溝通。

```bash
docker network create anser_project_network
```

### 啟動環境
```bash
docker compose up
# 或在背景執行
docker compose up -d
```
當你執行 `docker compose up` 後，容器會執行 `app/start_service.sh`：若沒有 `vendor` 資料夾就先 `composer install`，若沒有 RoadRunner 執行檔就執行 `php spark burner:init RoadRunner`，最後以 `php spark burner:start` 打開伺服器。

`docker-compose.yml` 中的 `command` 預設為 Mac 版本；在 Windows 上請改用檔案中註解的 `command`（會先移除 `start_service.sh` 的 `\r` 換行字元）。

### 關閉開發環境
```bash
docker-compose down
```

### 初始化資料庫
建立 `order` 與 `order_product` 資料表：
```bash
docker-compose exec order-service php spark migrate
```

資料庫連線設定在 `app/.env`（`database.default.*`，主機為 `order_DB`、驅動為 `Postgre`）。

## 要實作的 API

請參考根目錄下的 `Order Service.postman_collection.json` 檔案，將 API 匯入 Postman 中。路由已定義在 `app/app/Config/Routes.php`，所有請求都會經過 `user` Filter，需要帶上 `X-User-key` 標頭，否則回傳 `401`。

| 方法 | 路徑 | 對應方法 | 說明 |
| --- | --- | --- | --- |
| `GET` | `/api/v1/order?limit=10&offset=0&isDesc=desc` | `OrderController::index` | 取得訂單清單 |
| `GET` | `/api/v1/order/{orderKey}` | `OrderController::show` | 取得單一訂單資訊 |
| `POST` | `/api/v1/order` | `OrderController::create` | 建立訂單 |
| `DELETE` | `/api/v1/order/{orderKey}` | `OrderController::delete` | 刪除訂單 |

## 測試

完成實作後，可在容器內執行測試：

```bash
docker-compose exec order-service ./vendor/bin/phpunit
```

## 專案結構

```
├── app/                         # CodeIgniter 4 專案
│   ├── app/Controllers/v1       # OrderController（待實作）
│   ├── app/Filters              # UserFilter（X-User-key）
│   ├── app/Models/v1            # 訂單 Model（交易方法待實作）與商業邏輯
│   ├── app/Database/Migrations  # order、order_product 資料表
│   ├── tests/v1/OrderTest.php   # API 測試，可用來檢查實作
│   └── start_service.sh         # 容器啟動腳本
├── docker-compose.yml
└── Order Service.postman_collection.json
```

## 授權

`app/LICENSE` 為 CodeIgniter 4 應用程式骨架附帶的 MIT 授權。
