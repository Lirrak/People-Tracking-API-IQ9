# IWR6843AOP Modular Radar Viewer & API Server

Phiên bản này kế thừa cấu trúc phân tách gói tin UART gốc và bổ sung quy trình xử lý dữ liệu đám mây điểm (point-cloud pipeline) nâng cao kết hợp với HTTP Web API Server & Systemd Service để chạy ngầm trên thiết bị nhúng IQ9 Linux:

1. **Bộ lọc ROI**: Lọc chiều cao và không gian hoạt động của con người.
2. **Thuật toán DBSCAN**: Gộp cụm đám mây điểm (sử dụng `scikit-learn` hoặc bộ tự động fallback).
3. **Thang điểm tin cậy**: Tính toán độ tin cậy để xác định đối tượng người (`humanScore`).
4. **Liên kết `target_index`**: Định danh điểm mây nào thuộc về ID người nào.
5. **Đồng bộ Fusion**: Kết hợp mục tiêu của phần cứng (firmware) và cụm ảo tự sinh.
6. **Watchdog khép kín**: Tự động phát hiện cắm/rút radar để reset và nạp lại cấu hình mà không làm sập Server.
7. **HTTP API Server**: Chạy ngầm trên cổng `5002` (hoặc cấu hình tùy ý) để xuất dữ liệu JSON.

---

## 🚀 Hướng dẫn khởi chạy

### Chạy giao diện kiểm thử trực quan (GUI 3D)
```bash
python main.py
```

### Chạy độc lập ngầm (Headless API Daemon)
```bash
python api_server.py
```

---

## ⚙️ Cài đặt chạy tự động (Systemd Service) trên IQ9 Linux

Để dịch vụ tự chạy mỗi khi **khởi động lại máy (reboot)**, **bật nguồn**, hoặc **tự động phục hồi khi cắm lại cáp radar**, thực hiện đăng ký Systemd Service:

1. Copy tệp dịch vụ hệ thống vào thư mục quản lý:
   ```bash
   sudo cp "/home/ubuntu/sensor/People Tracking/radar_api.service" /etc/systemd/system/
   ```
2. Nạp lại cấu hình dịch vụ:
   ```bash
   sudo systemctl daemon-reload
   ```
3. Bật dịch vụ tự khởi động cùng hệ thống:
   ```bash
   sudo systemctl enable radar_api.service
   ```
4. Khởi chạy dịch vụ ngay lập tức:
   ```bash
   sudo systemctl start radar_api.service
   ```
5. Xem nhật ký log thời gian thực:
   ```bash
   journalctl -u radar_api.service -f -n 100
   ```

---

## 🌐 API Endpoints (WebSocket & HTTP)

Cổng API `5002` hỗ trợ song song hai giao thức (Dual-protocol):

### 1. Luồng truyền dữ liệu thời gian thực (WebSocket - KHUYÊN DÙNG)
Kết nối tới địa chỉ sau bằng thư viện WebSocket của bất kỳ ngôn ngữ lập trình nào (Javascript, C++, C#, Python, v.v.):
* **Địa chỉ WebSocket**: `ws://<local_ip>:5002/`

**Hoạt động**: Ngay khi kết nối được thiết lập (handshake thành công), mỗi khi radar xử lý xong một khung hình mới (15-30 FPS), Server sẽ **tự động đẩy (push)** một chuỗi JSON chứa đầy đủ mây điểm và danh sách người bám vết đến client mà không cần gọi polling.

### 2. Giao thức tương thích ngược HTTP API

#### Lấy thông tin cảm biến (`GET /api/sensors`)
Phản hồi dữ liệu thời gian thực của radar gồm mây điểm phản xạ 3D và các mục tiêu người đang bám vết.

**Cổng kết nối**: `5002` (cấu hình trong `settings.py`)

#### Ví dụ JSON kết quả trả ra:
```json
{
  "status": "success",
  "data": {
    "frame_number": 1986,
    "presence": true,
    "point_cloud_count": 119,
    "point_cloud": [
      [0.1, 0.431, 1.142, -0.139, 15.2],
      [0.24, 1.039, 1.281, -0.209, 13.8],
      [0.095, 0.496, 1.118, -0.139, 16.2]
    ],
    "targets": [
      {
        "tid": 4,
        "posX": 0.074,
        "posY": 0.655,
        "posZ": 0.133,
        "velX": 0.433,
        "velY": 0.171,
        "velZ": 0.063,
        "humanScore": 34.6,
        "isVirtual": false,
        "height": 0.56
      }
    ],
    "mode": "PEOPLE_TRACKING",
    "timestamp": "2026-06-09 07:21:09"
  }
}
```

#### Giải thích ý nghĩa các trường dữ liệu:

* **`status`**: Trạng thái yêu cầu (`"success"` khi có dữ liệu ổn định, hoặc `"waiting"` khi radar đang khởi động).
* **`data`**: Chứa toàn bộ nội dung cảm biến giải mã được.
  * **`frame_number`**: Số thứ tự khung hình gửi từ radar (tăng dần liên tục).
  * **`presence`**: Xác định có người trong vùng quét hay không (`true`/`false`).
  * **`point_cloud_count`**: Tổng số lượng điểm mây phản xạ 3D quét được ở khung hình hiện tại.
  * **`point_cloud`**: Mảng 2 chiều chứa danh sách các điểm phản xạ, mỗi điểm là một mảng 5 phần tử: `[X, Y, Z, Vận tốc, SNR]`
    * **`X`**: Tọa độ ngang (trái/phải) của điểm so với radar (mét).
    * **`Y`**: Tọa độ khoảng cách (trước mặt) từ điểm tới radar (mét).
    * **`Z`**: Tọa độ chiều cao (trên/dưới) của điểm so với radar (mét).
    * **`Vận tốc`**: Vận tốc hướng tâm Doppler của điểm (m/s), giá trị âm là đang tiến lại gần, dương là đi ra xa.
    * **`SNR`**: Cường độ phản tín hiệu (Signal-to-Noise Ratio), càng cao tức là điểm phản xạ từ vật thể đặc/rõ nét (như cơ thể người).
  * **`targets`**: Danh sách các mục tiêu người (hộp bám vết) đang hoạt động:
    * **`tid`**: Mã định danh (ID) duy nhất của mục tiêu người đó.
    * **`posX`, `posY`, `posZ`**: Tọa độ tâm khối 3D của người (mét).
    * **`velX`, `velY`, `velZ`**: Vectơ vận tốc di chuyển thực tế theo 3 hướng X, Y, Z (m/s).
    * **`humanScore`**: Điểm số đánh giá hình thể (độ tin cậy cụm điểm này có phải là con người thực tế không).
    * **`isVirtual`**: Xác định mục tiêu ảo tự gộp (`true` nếu tự nội suy từ cụm điểm mây khi phần cứng chưa lock, `false` nếu nhận trực tiếp từ tracking phần cứng).
    * **`height`**: Chiều cao ước tính của hộp người quét được (mét).
  * **`mode`**: Chế độ hoạt động của radar (`"PEOPLE_TRACKING"`).
  * **`timestamp`**: Thời gian hệ thống ghi nhận khung hình (`YYYY-MM-DD HH:MM:SS`).

### 2. Trạng thái cảnh báo hiện diện (`GET /api/vitals/alert`)
Phản hồi trạng thái nhanh nhằm kích hoạt hệ thống báo động / tích hợp nhà thông minh.
* Trả về `"status": "normal"` khi có người trong phòng.
* Trả về `"status": "alert"` khi phòng trống hoàn toàn.

---

## 🛠️ Tùy chỉnh tham số hệ thống

Mọi tham số tinh chỉnh nằm trong [settings.py](file:///home/ubuntu/sensor/People%20Tracking/settings.py). 

Nếu muốn bật/tắt hoặc đổi cổng API HTTP/WebSocket, sửa:
```python
ENABLE_HTTP_API = True
HTTP_API_HOST = "0.0.0.0"
HTTP_API_PORT = 5002
```

---

## 🔌 Hướng dẫn tích hợp & Lập trình WebSocket

### 1. So sánh WebSocket vs HTTP API truyền thống

| Đặc điểm | HTTP API (Cách cũ) | WebSocket API (Cách mới) |
| :--- | :--- | :--- |
| **Cơ chế** | **Yêu cầu - Phản hồi (Request-Response)**<br>Client hỏi thì Server mới trả lời. | **Hai chiều liên tục (Bi-directional)**<br>Server chủ động đẩy dữ liệu ngay khi có. |
| **Trạng thái** | **Stateless**: Đóng kết nối ngay sau khi phản hồi. | **Persistent**: Kết nối luôn mở trong suốt phiên làm việc. |
| **Độ trễ (Latency)**| **Cao** (do tạo kết nối TCP mới và gửi gói HTTP Header nặng ~1KB mỗi lần gọi). | **Cực thấp** (Header chỉ nặng 2 - 10 bytes, đẩy dữ liệu đi ngay lập tức). |

### 2. Đường link kết nối WebSocket:
* **Kết nối cục bộ (trên cùng máy IQ9)**: `ws://127.0.0.1:5002/`
* **Kết nối mạng LAN (từ thiết bị khác)**: `ws://<IP_MÁY_IQ9>:5002/` (Ví dụ: `ws://192.168.1.37:5002/`)

---

### 3. Code mẫu lập trình phía Client

#### 🔹 Ví dụ 1: HTML & Javascript (Dành cho Web Frontend / Dashboard)
Trình duyệt web hỗ trợ WebSocket mặc định mà không cần cài thêm bất kỳ thư viện nào:

```html
<!DOCTYPE html>
<html lang="vi">
<head>
    <meta charset="UTF-8">
    <title>Radar Real-time Dashboard</title>
</head>
<body>
    <h2>Dữ liệu Radar thời gian thực</h2>
    <div id="status">Đang kết nối...</div>
    <pre id="data-output">Đang chờ dữ liệu...</pre>

    <script>
        const wsUrl = "ws://127.0.0.1:5002/"; 
        const ws = new WebSocket(wsUrl);

        ws.onopen = () => {
            document.getElementById("status").innerText = "Trạng thái: ĐÃ KẾT NỐI";
            document.getElementById("status").style.color = "green";
        };

        ws.onmessage = (event) => {
            const radarFrame = JSON.parse(event.data);
            document.getElementById("data-output").innerText = JSON.stringify(radarFrame, null, 2);
            if (radarFrame.presence) {
                console.log(`Phát hiện có ${radarFrame.targets.length} người!`);
            }
        };

        ws.onclose = () => {
            document.getElementById("status").innerText = "Trạng thái: MẤT KẾT NỐI";
            document.getElementById("status").style.color = "red";
        };
    </script>
</body>
</html>
```

#### 🔹 Ví dụ 2: Python Client (Dành cho phần mềm Backend / Lưu Database)
1. Cài đặt thư viện: `pip install websockets`
2. Viết file client:
```python
import asyncio
import websockets
import json

async def read_radar_stream():
    uri = "ws://127.0.0.1:5002"
    async with websockets.connect(uri) as websocket:
        print("[*] Đã kết nối tới Radar WebSocket Server.")
        while True:
            try:
                message = await websocket.recv()
                data = json.loads(message)
                print(f"Frame: {data['frame_number']} | Presence: {data['presence']} | Points: {data['point_cloud_count']}")
            except websockets.ConnectionClosed:
                print("[!] Kết nối bị đóng.")
                break

asyncio.run(read_radar_stream())
```

#### 🔹 Ví dụ 3: ESP32 / Arduino / C++ (Dành cho vi điều khiển bật tắt thiết bị ngoại vi)
* Sử dụng thư viện **`arduinoWebSockets`** của tác giả Markus Sattler:
```cpp
#include <WiFi.h>
#include <WebSocketsClient.h>

WebSocketsClient webSocket;

void webSocketEvent(WStype_t type, uint8_t * payload, size_t length) {
    switch(type) {
        case WStype_DISCONNECTED:
            Serial.printf("[WSc] Disconnected!\n");
            break;
        case WStype_CONNECTED:
            Serial.printf("[WSc] Connected to: %s\n", payload);
            break;
        case WStype_TEXT:
            Serial.printf("[WSc] Nhận JSON: %s\n", payload);
            // Sử dụng ArduinoJson để parse và điều khiển thiết bị ngoại vi ở đây
            break;
    }
}

void setup() {
    Serial.begin(115200);
    WiFi.begin("Tên_Wifi", "Mật_khẩu");
    
    webSocket.begin("192.168.1.37", 5002, "/"); // IP của máy IQ9
    webSocket.onEvent(webSocketEvent);
    webSocket.setReconnectInterval(5000);
}

void loop() {
    webSocket.loop();
}
```

