# RAG
- Retrieval-Augmented Generation

## RAG:检索增强生成
- 检索相关信息,追加到提示词,llm生成回答.是**在查询时取回相关的外部知识**
> 从知识库(资料库)检索相关信息,追加到用户的提示词里.
<img width="948" height="315" alt="image" src="https://github.com/user-attachments/assets/47f25f0c-525f-4f27-a9fe-6800154577c5" />
-  RAG不仅仅是知识库,而是整套行为范式.

## RAG解决的问题
- 可以减少幻觉,解决llm的消息滞后的问题.
- 减少上下文,减少消耗.解决llm的上下文有限输出不够内容的问题.

## 向量: 

## embedding模型的训练

## 索引和检索阶段
- 第一阶段:索引(预处理)
- 第二阶段:检索(生成阶段)
> 在前两个阶段的实现之前,需要有embedding模型.
> <img width="1163" height="254" alt="image" src="https://github.com/user-attachments/assets/809deafc-11fe-413d-aa46-9869fb27373c" />

### 文章如何变成向量:
1. 切token
2. 查向量表
3. 注意力
4. 池化
5. 归一化
### 注意力:
- 同一token在不同的语境下的表达含义不用,向量的位置也应该不一样.
### 归一化
L2归一化:
- 向量长度统一为1,并且保持夹角不变的情况下,使用这种更加简单的方法去衡量向量之间的相对长度
- 消除向量长度的影响(索引的时候文章的长度),让语义相似度的比较只关注向量的方向.



