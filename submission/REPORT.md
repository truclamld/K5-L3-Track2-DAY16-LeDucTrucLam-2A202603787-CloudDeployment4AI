# Báo cáo Day 16 · Triển khai chatbot trên cloud

## Lượt chạy

| Trường                     | Giá trị                                                                 |
|----------------------------|-------------------------------------------------------------------------|
| Họ tên và MSSV             | Lê Đức Trúc Lâm - 2A202603787                                           |
| Cloud và cách triển khai   | Amazon Web Service (AWS) - Triển khai qua AWS CLI                       |
| Tên lab và Region          | day16-nhom07-cli -- ap-southeast-2                                      |
| Release, provider và model | V1 - OpenRouter - openai/gpt-4.1-mini                                   |
| Image digest               | sha256:0b4d25aec5be2644994e716f5b58340b5544076f4747eb770a07582c79325413 |

## Deploy và kiểm chứng API

Dán dòng xác nhận deploy và kết quả `DAY16_SMOKE` từ lượt chạy cloud.

```bash
Successfully created/updated stack - day16-nhom07-cli
Deployed v1 (sha256:0b4d25aec5be2644994e716f5b58340b5544076f4747eb770a07582c79325413).
```

Trạng thái trên ECS:
![ecs_running.png](../screenshots/ecs_running.png)

Kết quả `DAY16_SMOKE`:

```bash
DAY16_SMOKE {"status": "ok", "version": "v1", "model": "openai/gpt-4.1-mini", "provider": "openrouter", "request_id": "546378a5e0e34a3baccaa20b67a22512", "reply": "Theo ghi chú Day 16, triển khai chatbot trên AWS gồm các bước chính sau: \n- Dùng ECR để lưu trữ image container của chatbot \n- Dùng ECS để lên lịch dịch vụ chạy container \n- Dùng Fargate để cung cấp tài nguyên tính toán cho container chạy \n- Dùng CloudWatch để nhận và quản lý log từ chatbot\n\nTrên Google Cloud, các bước tương tự là: \n- Lưu trữ image trên Artifact Registry \n- Dùng Cloud Run để phục vụ container chatbot \n- Nhận log qua Cloud Logging\n\nVề xử lý secret, cần cung cấp thông tin đăng nhập (credentials) khi container khởi động và tránh để giá trị này nằm trong image hoặc log của ứng dụng để bảo mật."}
```

## Đối chiếu log

Dán dòng `chat_ok` khớp `request_id`. Ghi lại release và `tool_calls`.

```bash
2026-12-01T04:35:08.484000+00:00 ecs/chatbot/800b040d616c4e9b826f155ed750c3f5 INFO:     chat_ok request_id=546378a5e0e34a3baccaa20b67a22512 version=v1 latency_ms=7138 tool_calls=3
```

## Danh tính, đường request và secret

Ghi ngắn gọn ai deploy, runtime dùng danh tính nào, request tới container bằng đường nào và runtime nhận key từ đâu.

1. Ai deploy?: Tác giả tự deploy bằng tài khoản IAM user tên `day16-demo-user` được tạo trong tài khoản AWS cá nhân, hoạt động trong profile `day16`.
```bash
aws sts get-caller-identity          
{
    "UserId": "AIDATKOWI62BU7HYWULPS",
    "Account": "228619515523",
    "Arn": "arn:aws:iam::228619515523:user/day16-demo-user"
}
```
Khi chatbot được deploy và cho chạy, ECS dùng task execution role của lab để kéo image từ ECR, ghi log vào CloudWatch và đọc secret. Ứng dụng chỉ gọi provider LLM nên không cần task role.

2. Đường request: API được gọi qua endpoint HTTP của ECS service. Request tới task Fargate đang có public IPv4; security group chỉ cho phép TCP 8080 từ IP /32 của tôi. Container kiểm tra /healthz, nhận request /chat và gọi provider LLM qua HTTPS. Log của container được gửi tới CloudWatch; tôi đối chiếu request_id trong response với dòng chat_ok.
3. Secret: Secret được tạo bằng lệnh `export AWS_LLM_SECRET_ARN="$(./aws/lab.sh create-secret)"` theo hướng dẫn trong `GUIDE.md`. ECS lấy key lúc khởi động theo ARN của secret, nhờ quyền đọc hẹp trên task execution role, rồi inject vào container. Key không nằm trong image.

## Dọn tài nguyên

Ghi lệnh, tên lab và bằng chứng hoàn tất. Với AWS, thêm kết quả xóa secret bạn đã tạo.

Lệnh dọn tài nguyên:
```bash
./aws/lab.sh destroy

cleanup_ok lab=day16-nhom07-cli
```

Lệnh xóa secret:
```bash
aws secretsmanager delete-secret --region "$AWS_REGION" --secret-id "$AWS_LLM_SECRET_ARN"

{
    "ARN": "arn:aws:secretsmanager:ap-southeast-2:228619515523:secret:day16/day16-nhom07-cli/llm-api-key/openrouter-LVbo7b",
    "Name": "day16/day16-nhom07-cli/llm-api-key/openrouter",
    "DeletionDate": "2026-12-31T14:15:38.363000+07:00"
}
```

## Phần tự chọn hoặc lỗi còn gặp

Nếu có, ghi kết quả `v1 → v2 → v1` hoặc bước bị chặn cùng thông báo lỗi và phần đã xác minh.

_Không có lỗi. Không thực hiện deploy v2._