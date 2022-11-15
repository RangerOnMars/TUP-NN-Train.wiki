大概是一些本仓库的正确使用姿势捏
# 安装
安装本仓库的方式与安装YOLOX的方式类似:
  
```bash
pip install -r requirements.txt
python3 setup.py develop
```
# 训练
TODO:数据集准备部分
```bash
python tools/train.py -d 1 -b 24 -n nano-poly --fp16
```
P.S.读取网络架构部分一直想写成类似NanoDet那种文件读取,但鉴于懒狗本质加本赛季任务重,暂时没有修改,如果有有缘人改了可以提个PR捏
# Demo
```bash
python tools/demo.py video --path /home/rangeronmars/RM/Demo/TUP-AutoAim-NN-Demo/sample01.mp4 -n shufflev2-PAFPN --fp16 --conf 0.7 --device gpu
```