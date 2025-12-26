# 学生信息管理系统作业说明

- 优化版说明文档见：`docs/学生信息管理系统上机作业（优化版）.md`
- 对照 PRD：`/.trae/documents/student_management_prd.md`
- 对照架构：`/.trae/documents/student_management_architecture.md`

快速运行（前端）：
- `npm install`
- `npm run dev` 打开 `http://localhost:5173/`

占位接口：
- 登录：`POST /api/auth/login`
- 验证码：`GET /api/auth/captcha`
- 学生：`GET /api/student/list`、`POST /api/student/add`、`PUT /api/student/:id`、`DELETE /api/student/:id`

提交要求、评分标准、测试用例详见优化版说明文档。

