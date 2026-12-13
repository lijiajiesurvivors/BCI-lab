# 从第一篇周报开始

普通组员用自己的 GitHub 账号提交，不需要仓库写权限。**个人副本和 PR 也会公开**，请在上传前去掉受试者信息、原始脑电数据、密钥、未经许可的论文全文和未获准公开的结果。

## 第一次提交

**黄智阳小组**的成员请使用[小组首页](Groups/黄智阳小组/)列出的个人目录。下面示例中的 Groups/comonlyh/student01 要换成自己的实际路径，例如 Groups/黄智阳小组/23黄智阳。已有个人链接的成员可跳过添加链接这一步。

1. 打开[实验室仓库](https://github.com/BCI-Lab-jqsj2019/BCI-lab)，点 **Fork → Create fork**。已有副本时，先在自己的副本点 **Sync fork → Update branch**。
2. 打开[周报模板](Templates/03-每周周报.md)，点 **Raw** 复制内容。回到个人副本根目录，点 **Add file → Create new file**。
3. 假设组长是 comonlyh，自己的账号是 student01，在文件名栏输入下面的完整路径。按实际情况替换组长、账号和日期，保留大小写。GitHub 会随文件一起创建目录。

   `Groups/comonlyh/student01/03-每周周报/2026-12-13.md`

4. 粘贴模板并填写，点 **Preview** 检查，再点 **Commit changes** 保存到副本的 main。首次提交时，在副本的 `Groups/comonlyh/README.md` 末尾加一行 `- [student01](student01/)`，替换两处用户名，保存到同一分支。
5. 在副本首页点 **Contribute → Open pull request**。确认目标为 `BCI-Lab-jqsj2019/BCI-lab` 的 `main`，标题可写「student01 · 12 月 13 日周报」。检查 **Files changed**，填写说明并点 **Create pull request**。草稿完成后点 **Ready for review**。
6. 如需修改，在原副本同一分支继续保存，已有 PR 会更新。合并后再同步副本。

## 以后交什么

每次只改自己小组的文件。按需建目录，其他笔记可用「日期-主题.md」命名。

| 目录 | 模板 |
| --- | --- |
| 01-学习笔记 | [学习笔记](Templates/01-学习笔记.md) |
| 02-论文阅读 | [论文阅读](Templates/02-论文阅读.md) |
| 03-每周周报 | [周报](Templates/03-每周周报.md) |
| 04-实验记录 | [实验记录](Templates/04-实验记录.md) |
| 05-代码复现 | [代码复现](Templates/05-代码复现.md) |

## 组长如何审核

打开 [待审核列表](https://github.com/BCI-Lab-jqsj2019/BCI-lab/pulls)，在 **Files changed** 核对提交者、组别、目录和公开范围。首次提交还要点开组员索引检查链接。不要直接运行陌生来源的代码。

- 需要修改时，点 **Review changes → Request changes**，写明文件和修改建议。
- 检查通过后，点 **Approve → Submit review**，再回到 **Conversation** 合并。作者不能批准自己的 PR。
- 组员退出时保留原目录，在小组首页标注已归档。如持有仓库权限，请另外撤销。组长交接时同步更新仓库首页、小组索引和审核人配置。

## 管理员维护

- 组长先接受仓库邀请，再打开 [CODEOWNERS](.github/CODEOWNERS) 确认其账号没有权限提示。如果旧 PR 未出现审核请求，在 Reviewers 手动选择已加入的组长。
- 新增小组时，在 Groups 下建组长目录，在首页加入口，并在 CODEOWNERS 末尾按现有格式增加目录规则。更换组长时同时核对仓库权限。
- main 要求通过 PR 更新。通常需要至少一位对应负责人批准。修改已审核内容后请重新审核，合并前处理完所有讨论。仅组织管理员可在 PR 内使用例外合并，例如唯一审核人本人提交时，请在 PR 说明原因。
