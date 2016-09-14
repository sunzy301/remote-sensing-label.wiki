Welcome to the remote-sensing-label wiki!
1. 项目简介
    - 目的：以众包方式标记遥感图像
    - 困难：普通人难以识别遥感图像
    - 解决方式：利用待标记遥感样本周围地面图像，帮助普通人快速了解地物情况，从而做到精准标记
    - 工作流程：

        1. 由人在View端发起遥感众包标记任务，并填入相关参数。
        2. Controller收集参数，将其打包成接口类的JSON文件，发送给Model端。
        3. Model端接受初始化参数，进行初始化操作，包括生成RGB图像，建立相关数据库表项。返回生成的首次主动学习的训练参数。
        4. Controller在得到初始化过程完成之后，进行初始样本标记。初始样本由专业人士完成，需要指明标记的位置和类别。每个类生成大于三个样本。
        5. Controller当得到当前轮标记任务完成的情况下，将主动学习训练参数传送给Model端。
        6. Model端接受主动学习参数，从数据库中读出已标记样本的编号和样本值。训练并更新分类模型，在未标记样本池中选择最具有代表性的样本集，将这些样本的编号和信息存入数据库。返回更新之后的主动学习参数。
        7. Controller在数据库中检索没有标记的样本项，将其信息发送到Model端。
        8. Model端根据待标记样本相关信息检索周围照片，对于照片使用CNN提取特征并进行聚类，返回聚类中心点的结果。
        9. Controller根据聚类结果生成标记页面，进行众包标记，将标记结果存入数据库。
        10. Controller统计本轮中的标记数量，如果本轮标记完成，返回步骤5，进行下一轮主动学习与众包标记任务。

2. 实现
    - Model部分为Python3.4
    - Controller部分为C#
    - View部分为HTML
    - 部分为SQLITE3

3. 代码介绍
    1. 安装依赖：
        本段为项目中Model实现部分，使用python3.4。依赖包括python包：numpy，scikit，PIL等。在深度学习提取特征部分，使用Caffe，关于Caffe安装配置参考项目官方网站。
    2. 环境参数：
        Model设施的环境参数位于util.parameter.Para类中，需要根据系统实现实际情况进行修改。
    3. 接口文件：    
        Model部分与Controller部分交换数据使用JSON格式。主要有三种类型的数据交换，为主动学习初始化参数，主动学习训练参数，样本标记参数。
        - 主动学习初始化参数：active_learning.al_init_info.py中的AlInitInfo类
        - 主动学习训练参数：active_learning.al_train_info.py中的AlTrainInfo类
        - 样本标记参数：crowd_sourcing.label_process_info.py中的labelProcessInfo类
        所有参数类可以转换成JSON字符串，也可以根据JSON字符串进行产生实例。
    4. 运行脚本文件：
        - active_learning.al_init.py 主动学习初始化过程脚本文件。参数为AlInitInfo类JSON字符串的临时存储地址。
        - active_learning.al_train.py 主动学习训练过程脚本文件。参数为AlTrainInfo类JSON字符串的临时存储地址。
        - crowd_sourcing.label_process.py 标记过程脚本文件。参数参考代码中注释。
    5. 部分概念参考：
        1. rs_name，每一张遥感图像都有一个名称，其同时为整个标记任务的ID，并且用于数据库表名。
        2. RGB图像，遥感图像的真彩色图像，用于标记任务，会在初始化中生成，存储于临时文件夹，其名称和遥感图像名称相同。
        3. 标记类别：当前标记类别固定，为十种能够较好表述城市遥感图像的类别。
    6. 实现细节：