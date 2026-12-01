# Báo cáo Day 16 · Triển khai chatbot trên cloud

## Lượt chạy

| Trường | Giá trị |
| --- | --- |
| Họ tên và MSSV | Kiều Đình Văn · 2A202603376 |
| Cloud và cách triển khai | AWS · CLI (`./aws/lab.sh deploy v1`, CloudFormation + ECS Fargate) |
| Tên lab và Region | `day16-2a202603376` · `us-east-1` |
| Release, provider và model | `v1` · `openai` · `gpt-4.1-mini` |
| Image digest | `sha256:68ac4e9c4f60a18da3d2dc95b58eb7cb18268307571263520f135923278b53f3` |

## Deploy và kiểm chứng API

Dòng xác nhận deploy:

```text
Successfully created/updated stack - day16-2a202603376
Deployed v1 (sha256:68ac4e9c4f60a18da3d2dc95b58eb7cb18268307571263520f135923278b53f3). Run aws/lab.sh endpoint to get the task URL.
```

Kết quả `./aws/lab.sh verify` (gọi `/healthz`, `/version`, `/chat` trên task Fargate):

```text
DAY16_SMOKE {"status": "ok", "version": "v1", "model": "gpt-4.1-mini", "provider": "openai", "request_id": "0be1103956cc48c995b4e324e01a65fc", "reply": "Theo ghi chú Day 16, triển khai chatbot trên cloud gồm các bước chính sau: Đầu tiên, sử dụng ECR để lưu trữ ảnh container của chatbot. Tiếp theo, dùng ECS để lập lịch và quản lý dịch vụ chatbot. Fargate sẽ cung cấp tài nguyên tính toán cho dịch vụ chạy. Cuối cùng, CloudWatch nhận và quản lý các log của chatbot để theo dõi hoạt động."}
```

- **Health:** trường `status: ok` lấy từ `GET /healthz`. `smoke.py` dừng với lỗi nếu health khác `ok`.
- **Release, provider, model:** `v1` · `openai` · `gpt-4.1-mini`. `smoke.py` đối chiếu ba trường này giữa `/chat` và `/version` và báo lỗi nếu lệch nhau.
- **Câu trả lời thật từ `/chat`:** trường `reply` là câu trả lời do `gpt-4.1-mini` sinh ra, có gọi tool một lần (xem `tool_calls=1` trong log).
- **`request_id`:** `0be1103956cc48c995b4e324e01a65fc`.

## Đối chiếu log

Dòng `chat_ok` trong CloudWatch Logs (`/ecs/day16-2a202603376`, lấy bằng `./aws/lab.sh logs`):

```text
2026-11-30T10:39:43.587000+00:00 ecs/chatbot/f88952d09ebb4b2b88edcc8b5d5dcec8 INFO:     chat_ok request_id=0be1103956cc48c995b4e324e01a65fc version=v1 latency_ms=2754 tool_calls=1
```

- `request_id` khớp với response của `verify`: `0be1103956cc48c995b4e324e01a65fc`.
- Release: `v1`. Số tool calls: `1`. Độ trễ: `2754 ms`.

## Danh tính, đường request và secret

- **Danh tính deploy:** IAM user `day16-admin` (profile AWS CLI `day16`, không dùng root). User này gọi CloudFormation để tạo VPC, Security Group, ECR, ECS cluster, log group và IAM role, đồng thời đăng nhập ECR để push image.
- **Danh tính runtime:** IAM role `TaskExecutionRole` do stack tạo, chỉ được assume bởi `ecs-tasks.amazonaws.com` trong đúng account. Role chỉ có quyền: kéo image từ ECR repo của stack, ghi log vào log group của stack, và `secretsmanager:GetSecretValue` trên **đúng ARN secret** của lab. Container không có task role vì code chỉ gọi provider LLM, không gọi dịch vụ AWS nào.
- **Đường request:** máy học viên → Internet → public IPv4 của task Fargate, cổng TCP 8080. Security Group chỉ cho vào từ IP `/32` của học viên; trong lượt chạy IP mạng thay đổi nên phải deploy lại với `STUDENT_CIDR` mới. Task nằm trong public subnet của VPC lab, đi ra Internet Gateway. Container gọi OpenAI qua HTTPS (egress chỉ mở cổng 443).
- **Secret:** học viên tự tạo secret trong AWS Secrets Manager bằng `./aws/lab.sh create-secret`, tên `day16/day16-2a202603376/llm-api-key/openai`. Key không nằm trong image hay code. Khi task khởi động, ECS dùng execution role đọc secret theo ARN và inject vào container dưới biến môi trường `LLM_API_KEY` (trường `Secrets` của task definition).

## Dọn tài nguyên

Lệnh: `./aws/lab.sh destroy` với `LAB_NAME=day16-2a202603376`, Region `us-east-1`, cùng checkout và AWS account đã deploy.

```text
cleanup_ok lab=day16-2a202603376
```

Xóa secret tự tạo: `aws secretsmanager delete-secret --region us-east-1 --secret-id "$AWS_LLM_SECRET_ARN"`

```json
{
    "ARN": "arn:aws:secretsmanager:us-east-1:XXXXXXXXXXXX:secret:day16/day16-2a202603376/llm-api-key/openai-5rhrsF",
    "Name": "day16/day16-2a202603376/llm-api-key/openai",
    "DeletionDate": "2026-12-30T17:43:34.609000+07:00"
}
```

Kiểm tra sau khi dọn:

- CloudFormation: `Stack with id day16-2a202603376 does not exist`.
- ECS cluster `day16-2a202603376`: `INACTIVE`.
- ECR: `The repository with name 'day16-2a202603376' does not exist`.
- CloudWatch: không còn log group `/ecs/day16-...`.

## Phần tự chọn hoặc lỗi còn gặp

### L4 · Phát hành và quay lui `v1 → v2 → v1`

Chạy ở một lượt riêng sau khi hoàn tất và dọn xong core (ngày 2026-12-01, cùng lab `day16-2a202603376`, `us-east-1`, cùng IAM user `day16-admin`). Secret đang chờ xóa được khôi phục bằng `aws secretsmanager restore-secret` như hướng dẫn trong `aws/README.md`, sau đó chạy lần lượt:

```bash
./aws/lab.sh deploy v1 && ./aws/lab.sh verify
./aws/lab.sh deploy v2 && ./aws/lab.sh verify
./aws/lab.sh deploy v1 && ./aws/lab.sh verify   # quay lui
./aws/lab.sh logs
```

| Bước | `version` trong `verify` | `request_id` | `chat_ok` trong CloudWatch |
| --- | --- | --- | --- |
| 1 · deploy `v1` | `v1` | `314f21e815a44cc7908ada837c741ee2` | `version=v1 latency_ms=3454 tool_calls=1` |
| 2 · deploy `v2` | `v2` | `e4e34ce1d6954729b96c455dd1d1fc7a` | `version=v2 latency_ms=2582 tool_calls=1` |
| 3 · quay lui `v1` | `v1` | `acc0ce7ea8de4ad4b46a44e2346d0db2` | `version=v1 latency_ms=2591 tool_calls=1` |

Kết quả `verify` sau khi quay lui và `GET /version`:

```text
DAY16_SMOKE {"status": "ok", "version": "v1", "model": "gpt-4.1-mini", "provider": "openai", "request_id": "acc0ce7ea8de4ad4b46a44e2346d0db2", "reply": "Theo ghi chú Day 16, triển khai chatbot trên cloud gồm các bước sau: Lưu trữ hình ảnh chatbot trong ECR, lập lịch dịch vụ bằng ECS, sử dụng Fargate cung cấp tài nguyên tính toán, và nhận logs qua CloudWatch."}
{"version":"v1","provider":"openai","model":"gpt-4.1-mini"}
```

CloudWatch (`/ecs/day16-2a202603376`) cho thấy mỗi lần deploy ECS thay task mới, task sau khởi động với đúng release:

```text
2026-12-01T16:56:07.601000+00:00 ecs/chatbot/0507335469ce4d1a8f805165decc2929 INFO:     agent_ready version=v1 provider=openai model=gpt-4.1-mini
2026-12-01T16:57:25.427000+00:00 ecs/chatbot/0507335469ce4d1a8f805165decc2929 INFO:     chat_ok request_id=314f21e815a44cc7908ada837c741ee2 version=v1 latency_ms=3454 tool_calls=1
2026-12-01T16:59:37.477000+00:00 ecs/chatbot/1554f77b2c6c4b45882cd7ce1e4e5e3d INFO:     agent_ready version=v2 provider=openai model=gpt-4.1-mini
2026-12-01T17:01:23.758000+00:00 ecs/chatbot/1554f77b2c6c4b45882cd7ce1e4e5e3d INFO:     chat_ok request_id=e4e34ce1d6954729b96c455dd1d1fc7a version=v2 latency_ms=2582 tool_calls=1
2026-12-01T17:02:55.274000+00:00 ecs/chatbot/eb645fdb73a145c395fe9c6fd1b79663 INFO:     agent_ready version=v1 provider=openai model=gpt-4.1-mini
2026-12-01T17:04:40.266000+00:00 ecs/chatbot/eb645fdb73a145c395fe9c6fd1b79663 INFO:     chat_ok request_id=acc0ce7ea8de4ad4b46a44e2346d0db2 version=v1 latency_ms=2591 tool_calls=1
```

Nhận xét:

- Quay lui chỉ cần `deploy v1`: tag `v1` vẫn còn trên ECR (tag bất biến), nên script không build lại mà lấy lại đúng digest của `v1` và cập nhật stack. Task definition mới trỏ tới `…/day16-2a202603376@sha256:68ac4e9c…53f3`, ECS rolling update sang task mới.
- Ở bước 1, ECR repo đã bị xóa khi dọn core nên `v1` được build và push lại. Digest thu được trùng với digest của lượt core.
- `v2` không đổi mã nguồn, nên image build ra có cùng digest `sha256:68ac4e9c…53f3` với `v1` (build tái lập được). Khác biệt giữa hai release nằm ở tham số `Release` của stack, được đưa vào container qua biến `APP_VERSION`. Vì vậy trường `version` và dòng `agent_ready` đổi theo release, còn digest giữ nguyên.

Dọn sau L4: `./aws/lab.sh destroy` và xóa lại secret.

```text
cleanup_ok lab=day16-2a202603376
```

```json
{
    "ARN": "arn:aws:secretsmanager:us-east-1:XXXXXXXXXXXX:secret:day16/day16-2a202603376/llm-api-key/openai-5rhrsF",
    "Name": "day16/day16-2a202603376/llm-api-key/openai",
    "DeletionDate": "2027-01-01T00:07:41.718000+07:00"
}
```

Kiểm tra sau khi dọn: stack `does not exist`, ECR repo `RepositoryNotFound`, ECS cluster `INACTIVE`, 0 log group `/ecs/day16...`.

### Lỗi gặp khi chạy trên Windows (Git Bash) và cách xử lý

- `create-secret` báo `Unable to load paramfile file:///tmp/...`: AWS CLI bản Windows không đọc được đường dẫn `/tmp` của Git Bash. Đặt `TMPDIR` sang thư mục Windows và dùng một wrapper đổi tham số `file:///...` sang đường dẫn Windows bằng `cygpath -m`. Không sửa script của lab.
- `verify` lần đầu báo `URLError`/timeout: IP công khai đổi từ lúc deploy, nên Security Group chặn. Lấy lại IP, chạy lại `deploy v1` (không build lại image vì tag đã có trên ECR, chỉ cập nhật rule), sau đó verify thành công.
- `verify` in lỗi `UnicodeEncodeError`: console Windows dùng `cp1252`, không in được tiếng Việt. Đặt `PYTHONIOENCODING=utf-8`.
- `logs` báo log group sai định dạng: Git Bash tự đổi `/ecs/...` thành đường dẫn thư mục. Đặt `MSYS_NO_PATHCONV=1`.
- (L4) Docker Desktop treo, `docker version` không phản hồi: khởi động lại Docker Desktop và distro WSL `docker-desktop`.
- (L4) Lần `deploy v1` đầu tiên lại báo `Unable to load paramfile file:///d/...`: wrapper AWS CLI không được dùng vì thư mục của nó được thêm vào `PATH` dưới dạng `C:/...`, dấu `:` làm hỏng `PATH`. Đổi sang dạng `/c/...` rồi chạy lại. Stack chưa được tạo ở lần lỗi nên không phải dọn gì thêm.
