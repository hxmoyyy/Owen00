# 工具用途

Owen_hhtpx.exe 是一款轻量级的批量URL存活探测工具，用于快速检测大量网站或IP地址的连通性和HTTP状态。

✓ 批量URL检测 - 支持从txt文件批量读取URL
✓ 状态码识别 - 精准返回HTTP状态码（200/301/302/403/404/500等）
✓ 重定向跟踪 - 自动识别并显示重定向链
✓ 标题提取 - 获取网页标题，方便识别网站用途
✓ 多线程探测 - 支持多线程并发，大幅提升检测速度
✓ Excel导出 - 检测结果自动保存为Excel文件，方便归档分析
✓ 随机UA轮换 - 内置多种User-Agent，降低被拦截概率

# 安装与使用方法

1、双击允许Owen00_httpx.exe

2、输入要探测存活的url路径：D:\xxx\urls.txt,注意：txt文件尽量再工具同一级目录下。

3、回车等待探测就好了，探测的资产会保存当前目录的xx.xlsx文件

<img width="1082" height="506" alt="image" src="https://github.com/user-attachments/assets/f5f62d62-a6bf-4efd-99c1-00d68ce62768" />


# 依赖说明

**#爬虫库 - 发送HTTP请求**

​	pip install requests

**#Excel处理库 - 读写xlsx文件**

​	pip install openpyxl

