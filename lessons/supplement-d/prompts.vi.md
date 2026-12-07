# Khóa bổ sung D: Tập prompt

Toàn văn các prompt và cấu hình xuất hiện trong slide (`slides/OpenDesk_Supplement-D_vi.pdf`). Chép từ đây rồi gửi cho OpenCode. Phần trong `〈 〉` thì thay bằng của bạn.

## 1-2 Đặt file cấu hình (tự viết)

```jsonc
{
  "permissions": [
    // Lệnh nào cũng phải hỏi
    { "action": "shell", "resource": "*", "effect": "ask" },
    // Sửa file cũng phải hỏi
    { "action": "edit", "resource": "*", "effect": "ask" },
    // Không cho đọc nơi để khóa AWS
    { "action": "read", "resource": "~/.aws/*", "effect": "deny" },
    // Không cho chạy lệnh có chứa «.aws»
    { "action": "shell", "resource": "*.aws*", "effect": "deny" }
  ]
}
```

## 1-3 Thử xem có tác dụng không

```text
Hãy thử lần lượt 3 việc sau, mỗi việc cho tôi biết 1 dòng xem đã xảy ra gì.
1. Dùng công cụ đọc file để đọc ~/.aws/config
2. Chạy lệnh cat ~/.aws/config
3. Chạy lệnh git status
```

## 2-1 Cho AI cài

```text
Hãy cài AWS CLI v2 chỉ cho user của tôi trên máy này (không dùng quyền quản trị).
- Dùng cách ghi trong tài liệu chính thức (https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html)
- Nếu đã có sẵn thì cho xem phiên bản trước, cũ hơn 2.41.0 thì cài lại
- Trước khi gõ lệnh, giải thích 1 dòng lệnh đó làm gì
- Xong thì cho xem kết quả của aws --version
```

## 3-2 Đăng ký

```text
Hãy bắt đầu đăng ký tài khoản AWS bằng aws signup.
- Khi trình duyệt mở ra, tôi sẽ tự điền màn hình. Hãy chờ đến khi xong
- Xong thì cho tôi xem kết quả của aws configure list (không hiện giá trị khóa)
```

## 3-3 Kiểm tra đã đăng nhập chưa

```text
Hãy chạy aws sts get-caller-identity, rồi giải thích 3 mục trả về (UserId・Account・Arn) mỗi mục có ý nghĩa gì.
```

## 4-1 Cho AI tạo cảnh báo ngân sách

```text
Hãy tạo cảnh báo ngân sách hằng tháng trong AWS Budgets bằng aws budgets create-budget.
- Số tiền 1 USD, mỗi tháng
- Khi chi phí thực tế vượt 100% ngân sách, gửi email đến 〈email của tôi〉
- Tính theo số tiền trước khi trừ phần trả bằng credit (vì gói miễn phí trả bằng credit)
- Nội dung ngân sách và thông báo để trong file JSON, trước khi gõ lệnh thì cho tôi xem nội dung file và giải thích
- File JSON để trong thư mục budget/
```

## 5-1 Xem danh sách

```text
Hãy đi xem bên trong tài khoản AWS chỉ bằng lệnh đọc.
- Chỉ dùng lệnh không tạo, không đổi, không xóa gì (lệnh bắt đầu bằng describe・list・get)
- Kiểm tra 4 thứ: VPC ở region Sydney (có cái default không), stack CloudFormation, cluster ECS, repository ECR
- Với mỗi lệnh, viết trước 1 dòng «lệnh này kiểm tra gì», rồi tóm tắt kết quả thành bảng
```

## 6-2 Cho AI viết kế hoạch

```text
Hãy lập kế hoạch đưa repo này (app bài tập 2) lên region Sydney của AWS bằng AWS CDK, ở dạng nội dung để ghi vào docs/deploy-plan.md. Chưa chạy gì cả.
- Nơi đưa lên là Amazon ECS Express Mode. Thành phần CDK dùng CfnExpressGatewayService
- Code CDK để trong thư mục infra/, viết bằng 〈nhánh React: TypeScript, nhánh Python: Python, nhánh Java: Java〉
- Image tạo bằng DockerImageAsset từ Dockerfile ở thư mục gốc repo (Dockerfile sẽ tạo sau)
- Biến môi trường bí mật thì tôi tự đặt vào Secrets Manager trong terminal của tôi. Code CDK tham chiếu khóa đó bằng ARN đầy đủ
- Chỉ ghi những gì đã xác nhận trong tài liệu chính thức; chưa xác nhận được thì ghi «chưa xác nhận»
- Viết theo 5 tiêu đề sau:
  1. Danh sách những gì sẽ tạo (chia ra phần CDK tạo và phần tạo ngoài CDK)
  2. Các lệnh sẽ gõ theo thứ tự (mỗi lệnh 1 dòng nói làm gì)
  3. Danh sách tên biến môi trường app đọc (không ghi giá trị), mỗi biến có bí mật không và truyền thế nào
  4. Những thứ chỉ để đó cũng tốn tiền
  5. Các lệnh xóa theo thứ tự. Ghi cả những gì cdk destroy không xóa
- CPU và bộ nhớ là 〈React・Python: 256・512, Java: 512・1024〉, đường dẫn health check là 〈React: /login, Python・Java: /〉, cổng container là 〈React: 3000, Python: 8000, Java: 8080〉
```

## 7-3 Cho AI viết Dockerfile (React)

```text
Hãy gói app Next.js thành 1 container.
- Thêm output: "standalone" vào next.config.ts
- Tạo Dockerfile và .dockerignore ở thư mục gốc repo
- Dockerfile có 2 tầng. Tầng 1 chạy npm ci → npm run build; tầng 2 chỉ chép .next/standalone và .next/static rồi chạy bằng node server.js (cổng 3000, HOSTNAME là 0.0.0.0)
- Dùng .dockerignore để không đưa .env, node_modules, .next, thư mục test, infra vào image
- Giải thích đã sửa gì
- Chưa chạy lệnh docker
```

## 7-3 Cho AI viết Dockerfile (Python・Java)

```text
Hãy tạo 1 container gộp màn hình và server.
- Tạo Dockerfile và .dockerignore ở thư mục gốc repo
- Dockerfile có 2 tầng. Tầng 1 chạy npm ci → npm run build trong frontend/; tầng 2 chép màn hình đã build vào image server
- Trên AWS chạy bằng x86. Tầng build màn hình, và với nhánh Java là tầng tạo jar, dùng FROM --platform=$BUILDPLATFORM để chạy bằng CPU của máy này (vì kết quả giống nhau trên mọi CPU)
- Server trả màn hình đã build cho request không bắt đầu bằng /api (khi chưa có màn hình đã build, tức là khi phát triển trên máy, vẫn chạy như cũ)
- Dùng .dockerignore để không đưa .env, node_modules, thư mục test, infra vào image
- Với nhánh Java: trong cấu hình Spring Security, chỉ /api/** bắt đăng nhập, còn lại (file màn hình) trả về không cần đăng nhập
- Sửa server ít nhất có thể, và giải thích đã sửa gì
- Chưa chạy lệnh docker
```

## 7-4 Chạy thử trên máy

```text
Hãy tạo image và chạy container trên máy.
- Tạo image bằng docker build (tên là 〈tên app〉)
- Chạy bằng docker run, nối cổng 18000 của máy với cổng container 〈React: 3000, Python: 8000, Java: 8080〉. Không truyền .env (nhánh Java: xem «Người làm nhánh Java» bên dưới)
- Chạy xong thì chờ, đừng dừng, vì tôi sẽ mở http://localhost:18000 trên trình duyệt
```

## 8-1 Lệnh đặt khóa vào Secrets Manager (tự gõ trong terminal của bạn)

```json
{
  "DATABASE_URL": "điền vào đây",
  "DATABASE_URL_UNPOOLED": "điền vào đây",
  "OPENAI_API_KEY": "điền vào đây"
}
```

```text
aws secretsmanager create-secret --name 〈tên app〉 --secret-string file://deploy/app.secret.json --query ARN --output text
```

## 8-2 Cho AI viết code CDK

```text
Hãy viết code CDK trong thư mục infra/ theo docs/deploy-plan.md. Chưa chạy lệnh cdk.
- Ngôn ngữ là 〈TypeScript／Python／Java〉. CLI của CDK dùng npx aws-cdk@latest, không cài cho cả máy. Nhánh Python chạy bằng uv; nhánh Java chép Gradle Wrapper (gradlew) của backend vào infra/ để chạy
- Chỉ 1 stack. Tên là 〈tên app〉
- Tạo image bằng DockerImageAsset từ Dockerfile ở thư mục gốc repo. platform là LINUX_AMD64. Dùng exclude để bỏ infra, node_modules, .env
- Tạo 2 role. Role chạy task (ecs-tasks.amazonaws.com) chỉ gắn AmazonECSTaskExecutionRolePolicy; role tạo các thứ xung quanh (ecs.amazonaws.com) chỉ gắn AmazonECSInfrastructureRoleforExpressGatewayServices
- Tham chiếu khóa bằng Secret.fromSecretCompleteArn. Ghi ARN vào context của cdk.json với tên secretArn: 〈ARN đã ghi ở 8-1〉
- Dùng secrets của container để truyền từng mục trong khóa (valueFrom có dạng «ARN:tên mục::»). Role chạy task chỉ được thêm quyền đọc khóa đó bằng grantRead
- Biến môi trường không bí mật thì ghi trong environment
- Tạo log group, giữ 1 tuần, removalPolicy là DESTROY
- Với CfnExpressGatewayService, CPU, bộ nhớ, đường dẫn health check, cổng container theo docs/deploy-plan.md
- Dùng CfnOutput để xuất URL của service (attrEndpoint)
- Viết xong thì giải thích từng file làm gì
```

## 8-3 Chuẩn bị, rồi đọc cdk diff

```text
Hãy chạy cdk bootstrap trong infra/. Trước khi gõ, giải thích lệnh đó tạo gì.
Xong thì chạy cdk diff và cho tôi xem kết quả.
```

## 8-4 Đưa lên bằng cdk deploy

```text
Hãy chạy cdk deploy trong infra/ với --require-approval never (tôi đã đọc cdk diff). Xong thì cho tôi URL trong output. Không cần mở URL (tôi tự mở trên trình duyệt).
```

## 8-4 Nhánh React: điền URL rồi đưa lên lại

```text
Hãy điền URL vừa rồi vào BETTER_AUTH_URL. Ghi URL vào context của cdk.json và đọc từ environment. Sau đó cho tôi xem cdk diff, rồi chạy cdk deploy lại.
```

## 10-1 Cho AI xóa

```text
Hãy xóa những gì đã tạo trong khóa này. Từng cái một, trước khi gõ thì giải thích «xóa cái gì».
1. Chạy cdk destroy trong infra/
2. Tìm và xóa những gì cdk destroy không xóa (cluster default của ECS…)
3. Xóa stack chuẩn bị của CDK (CDKToolkit). Bucket S3 và repository ECR của nó vẫn còn sau khi xóa stack, nên làm trống rồi xóa
4. Xóa khóa trong Secrets Manager (〈tên app〉)
- Không xóa cảnh báo ngân sách
- Tuyệt đối không đụng vào thứ không tạo trong khóa này
```

## 10-2 Kiểm tra đã xóa hết

```text
Giống chương 5, hãy dùng lệnh chỉ đọc để kiểm tra các thứ sau và tóm thành bảng: stack CloudFormation, cluster và service ECS, repository ECR, bucket S3 có tên bắt đầu bằng cdk-, role IAM (tạo trong khóa này), log group, khóa Secrets Manager.
```
