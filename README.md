# yuqiang
251101_car detection yolov8
一、准备工作
（一）yolov8环境+必要的依赖包
pip install ultralytics
（二）数据集
1、VisDrone + 格式转换
下载 + visdrone2yolo.py脚本

2、组织数据集结构
Done. New layout rooted at: /home/zyq/yolov8/data/VisDrone/visdrone-yolo

（三）下载预训练权重
yolov8n.pt

二、训练
yolo detect train data=/home/zyq/yolov8/data/visdrone-yolo/visdrone.yaml model=/home/zyq/yolov8/cfg/yolov8n.pt imgsz=640 epochs=100 batch=112 device=0,1,2,3,4,5,6 workers=16 cache=True name=visdrone_yolov8n_multiGPU
完成


三、推理

四、网络结构可视化
方法一：
from ultralytics import YOLO
# 加载训练好的模型
model = YOLO("runs/detect/train/weights/best.pt")  # 使用你的权重文件路径
# 打印模型架构
model.model
方法二：
使用 YOLO.export 方法将网络结构导出
yolo export model=runs/detect/train/weights/best.pt format=onnx
然后使用 https://netron.app/  这样的工具来可视化 .onnx 文件，查看每一层的结构
方法三：
1.开启了 TensorBoard（在训练时加上 --tensorboard 参数），你可以通过 TensorBoard 查看模型的结构。运行训练时，添加 --tensorboard 参数：
yolo detect train data=... model=... epochs=... device=... --tensorboard 
2.启动 TensorBoard：
tensorboard --logdir=runs 
3.在浏览器中访问 http://localhost:6006，查看模型的 graph 部分，里面包含了网络架构的图示。



