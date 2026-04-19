姓名：厍增
学号：2023214532

1.使用的大语言模型：deepseek
2.输入提示词：根据文件要求，编写python代码完成任务1-3，详细列出每一步的操作步骤，我使用的平台jupyter notebook。 “请帮我写一个 Python 3 脚本 task1_unsalted.py。要求：1. 读取 unsalted_hashes.csv...”
3.我对模型生成代码做过哪些检查或修改：
   检查了文件读写路径是否正确
   修改了重复哈希检测部分的逻辑，确保 usernames 用分号连接
   将计时函数从 time.time() 改为 time.perf_counter()
   
4. 我成功生成了哪些结果文件：
   recovered_unsalted.csv, duplicate_hashes.csv, recovered_salted.csv, pbkdf2_timing.csv
5. 运行中是否出现报错，如何解决：
   第一次运行时忘记将字典密码编码为 bytes，导致哈希错误，已修正为 .encode()。