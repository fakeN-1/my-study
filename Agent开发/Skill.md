# Skill

## Skill 出现的原因
- 由于ai agent只负责打包数据给llm,选择使用什么tool并不由我们决定,是由llm决定的.
- 所以 skill就是为了限制llm去更加稳定的选择,需要调用tool

## function tool | system prompt | skill 的关系
- prompt的问题:无论什么时候都会调用systemt prompt,由于每轮(每次调用)都在,就会出现多余的token消耗
- skill的优势:  skill是一个文件夹,核心是skill.md的文件,里面主要书写的是某类发任务需要如何去做,还可以在文件中添加脚本和参考资料
- skill的本质: 本质是prompt,skill可以一层一层的加载,也就是**渐进式披露**
- 加载skill本质是tool 的调用

## 如何制作一个skill
1. 把agent原本制作错误的地方放入skill当中
2. 补充agent不知道的东西在skill当中(不要书写废话)
3. 任务出错的代价越大需要书写的越详细,规则越具体(写死步骤)
4. 让agent自己检查,修改到通过位置(校验)
5. 写踩坑的清单,反面的例子(这可能是价值最高的)
6. 拆除去的文件,写明确什么时候去读.
7. skill.md的token限制在5000token以下.

## skill文件的内容
- skill.md
- assets/
- references/
- script/



