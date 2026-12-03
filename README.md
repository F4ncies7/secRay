# SecRay - 大语言模型安全评估与部署系统

![License](https://img.shields.io/badge/license-MIT-blue)
![Vue](https://img.shields.io/badge/Vue-3.x-green)
![SpringBoot](https://img.shields.io/badge/SpringBoot-3.x-brightgreen)
![GitHub stars](https://img.shields.io/github/stars/F4nc1est/SecRay?style=social)

**SecRay** 是一个任务驱动型的大语言模型安全评估与部署系统，旨在帮助用户测试、评估和优化大语言模型的安全性。通过提供全面的测试工具、任务管理和协作功能，SecRay 为模型开发者、测试人员和普通用户提供了一个高效的工作平台。

---

## **功能概述**

### **核心功能**
1. **模型安全测试**：
   - 支持多种测试方法（如 Prompt 注入、数据投毒等）。
   - 提供可视化测试结果和评分报告。

2. **任务与问题管理**：
   - 任务单：支持任务创建、指派、转派和结单。
   - 问题单：记录测试中发现的问题，支持问题跟踪和优化建议。

3. **AI 交互界面**：
   - 集成 DeepSeek API，提供类 ChatGPT 的交互功能。
   - 支持基于测试结果的优化建议。

4. **权限管理**：
   - 多角色权限控制（管理员、测试人员、普通用户）。
   - 支持菜单和界面权限的动态配置。

---

### **技术栈**
- **前端**：Vue 3 + Vite + Element Plus
- **后端**：Spring Boot + MySQL
- **测试引擎**：Python（基于 TextAttack、Garak 等工具）
- **部署**：Docker + Jenkins（CI/CD）

---

## **快速开始**

### **环境要求**
- Node.js 16+
- Java 17+
- Python 3.8+
- MySQL 8.0+

### **安装步骤**

#### **1. 克隆项目**
```bash
git clone https://github.com/F4nc1est/SecRay.git
cd SecRay
```

#### **2. 前端安装与运行**
```bash
cd frontend
npm install
npm run dev
```

#### **3. 后端安装与运行**
```bash
cd backend
mvn clean install
mvn spring-boot:run
```

#### **4. 测试引擎安装**
```bash
cd testing-engine
pip install -r requirements.txt
```

#### **5. 数据库初始化**
1. 创建 MySQL 数据库 `secray`。
2. 导入 `backend/sql/secray.sql` 文件。

---

## **项目结构**

```
SecRay/
├── frontend/              # 前端代码
│   ├── src/               # 前端源码
│   ├── public/            # 静态资源
│   └── package.json       # 前端依赖
├── backend/               # 后端代码
│   ├── src/               # 后端源码
│   └── pom.xml            # 后端依赖
├── testing-engine/        # 测试引擎
│   ├── tests/             # 测试脚本
│   └── requirements.txt   # Python 依赖
├── sql/                   # 数据库脚本
└── README.md              # 项目说明
```

---

## **功能截图**

### 待后续补充
---

## **贡献指南**

我们欢迎任何形式的贡献！以下是参与项目的步骤：

1. Fork 本项目。
2. 创建新的分支（`git checkout -b feature/YourFeature`）。
3. 提交你的修改（`git commit -m 'Add some feature'`）。
4. 推送到分支（`git push origin feature/YourFeature`）。
5. 提交 Pull Request。

---

## **许可证**

本项目基于 **MIT 许可证** 开源。详情请参阅 [LICENSE](LICENSE) 文件。

---

## **联系与支持**

如有任何问题或建议，请联系：
- **邮箱**：yuhuisoong@gmail.com
- **GitHub Issues**：[提交问题](https://github.com/F4nc1est/SecRay/issues)

---

## **致谢**

- 感谢 [Vue](https://vuejs.org/) 和 [Spring Boot](https://spring.io/projects/spring-boot) 提供的强大框架支持。
- 感谢 [TextAttack](https://github.com/QData/TextAttack) 提供的模型测试工具。

---

**SecRay** - 让大语言模型更安全、更可靠！ 🚀