### 文档样例  

<!-- toc -->

为统一文档规范，写了这一个文档样例。每个文档标题为一号标题

## 1 章节标题
每个文档分为几个章节， 章节标题使用二号标题。

### 1.1 分章节
每个章节可分为一些分章节，分章节标题为三号标题。以此类推。

#### 1.1.1 分章节还可有分章节
标题为四号标题。

##### 1.1.1.1 和分分章节
标题为五号标题。

### 1.2 章节标号
每一章节，分章节等标题前加上数字标号， 如这一分章节标题前的  `1.2`。

## 1.3 英文标题
英文标题单词首字母大写，下面是一个例子。

### 1.3.1 English Title
这是一个英文标题的小章节。

## 2 字体
### 2.1 字体颜色
正文用普通字体、黑色。 警告字体用 <font color="red"> 红色 </font>。
```
警告用 <span style="color:red">红色</span>
或者用 <font color="red">红色</font>font>
```

### 2.2 强调内容
强调内容可以用 `*倾斜*` - *倾斜*、`**加黑**` - **加黑**、 `倾斜加黑` - ***倾斜加黑***。

## 3 代码
### 3.1 行内代码
行内代码由两个反引号括起来， `行内代码`。 行内代码也可以用来表示 `强调`。

### 3.2 代码块
代码块可以由两行三个反引号夹起来。 也可以每一行前都加一个 `tab`。

### 3.3 引用块
引用可以在每行前加一个 `>`。
```bash
> 这是引用
```
> 这是引用。

可以添加 警告、危险警告等。
```bash
消息
> **[info] For 消息**

警告
> **[warning] For 警告**

危险警告
> **[danger] For 危险**

成功
> **[success] For 成功消息**
```

消息
> **[Info] 消息**

警告
> **[Warning] 警告**

危险警告
> **[Danger] 危险**

成功
> **[Success] 成功消息**

## 4 列表
`有序列表` 用来表示步骤等，`无序列表` 用来表示枚举等。

### 4.1 有序列表
把大象装进冰箱分几步：

格式  
```markdown
1. 把冰箱门打开
2. 把大象塞进去
3. 把冰箱门关上
```
实际效果  
1. 把冰箱门打开
2. 把大象塞进去
3. 把冰箱门关上

### 4.2 无序列表
无序列表有两种表示方式。
#### 4.2.1 无序列表 1
一种是用 `-` 表示。 下面的都是水果  

格式

```markdown
- 苹果
- 橘子
- 香蕉
```
实际效果  
- 苹果
- 橘子
- 香蕉
#### 4.2.2 无序列表 2
一种是用 `*` 表示。 下面的都动物    

格式
```markdown
* 猫
* 狗
* 鸡
```
实际效果 
* 猫
* 狗
* 鸡
## 5 目录
每个文档要有目录，可在文档标题后面加上下面一句， 就可以加上目录了。  
<\!-- toc --\>

## 6 图片
### 6.1 存放路径
图片存放在与`.md`文件同级路径下的`pic`文件夹中，则图片的引用格式为  
```
![image](./pic/image.png){width=xxx}
```

### 6.2 展示格式  
图片另起一行放置，将图片的题注置于图片前方。关键在于换行语法的使用   
```markdown  
...题注<br>  
![image](image.png){width=xxx}

或者  

...题注<空格><空格>
![image](image.png){width=xxx}
```  

## 7 中英文版本

### 7.1 中英互换
文档顶部有 `中文|English` 链接。点击后会中英版本互换。

### 7.2 图片复用

中英版本分别在 `en`、`zh` 两个目录下，图片可以通过相对路径方式进行复用。
```markdown
这是中文版本下的一个图片
![chinese](./chinese.png)

这是英文版本下的一个图片，放在中文版本下面
![english](../../../zh/path/to/chinese.png)
```
## 8 Mermaid

### 8.1 流程图
- 例子1  

```mermaid
flowchart TB
    c1-->a2
    subgraph one
    a1-->a2
    end
    subgraph two
    b1-->b2
    end
    subgraph three
    c1-->c2
    end

```

- 例子2  

```mermaid
flowchart TD
    A[Start] --> B{Is it?}
    B -- Yes --> C[OK]
    C --> D[Rethink]
    D --> B
    B -- No ----> E[End]

```

- 例子3  
```mermaid
flowchart LR
    A o--o B
    B <--> C
    C x--x D
```
### 8.2 序列图  

```mermaid
sequenceDiagram
    actor Alice
    actor Bob
    Alice->>Bob: Hi Bob
    Bob->>Alice: Hi Alice

```

### 8.3 类图

```mermaid
---
title: Animal example
---
classDiagram
    note "From Duck till Zebra"
    Animal <|-- Duck
    note for Duck "can fly\ncan swim\ncan dive\ncan help in debugging"
    Animal <|-- Fish
    Animal <|-- Zebra
    Animal : +int age
    Animal : +String gender
    Animal: +isMammal()
    Animal: +mate()
    class Duck{
        +String beakColor
        +swim()
        +quack()
    }
    class Fish{
        -int sizeInFeet
        -canEat()
    }
    class Zebra{
        +bool is_wild
        +run()
    }

```

### 8.4 甘特图
```mermaid
gantt
    title A Gantt Diagram
    dateFormat YYYY-MM-DD
    section Section
        A task          :a1, 2014-01-01, 30d
        Another task    :after a1, 20d
    section Another
        Task in Another :2014-01-12, 12d
        another task    :24d
```

### 8.5 思维导图

```mermaid
mindmap
  root((mindmap))
    Origins
      Long history
      ::icon(fa fa-book)
      Popularisation
        British popular psychology author Tony Buzan
    Research
      On effectiveness<br/>and features
      On Automatic creation
        Uses
            Creative techniques
            Strategic planning
            Argument mapping
    Tools
      Pen and paper
      Mermaid


```