# 《图解设计模式》阅读笔记

## Iterator 模式

用于在数据集合中按照顺序遍历集合。

- next() 返回当前元素，并指向下一个元素；
- hasNext() 确认接下来是否可以调用 next 方法。

<img src="https://zxk-pic.oss-cn-beijing.aliyuncs.com/md/image-20220423175824810.png" alt="image-20220423175824810" style="zoom:80%;" />

## Adapter 模式

- target 负责定义所需要的方法；
- client 负责使用 target 所定义的方法，即具体的业务实现；
- adaptee 被适配的一方，即提供方法具体实现的一方；
- adapter 使用 adaptee 已有的功能满足 target 的需求，适配器本体。

### 类适配器模式

使用继承类和继承要求实现方法的接口，重写接口方法时调用父类方法实现包装。

<img src="https://zxk-pic.oss-cn-beijing.aliyuncs.com/md/image-20220423175913707.png" alt="image-20220423175913707" style="zoom: 80%;" />

### 对象适配器模式

利用被包装类的具体实现的方法调用实现包装，即在适配器中创建一个被包装类的实例。

<img src="https://zxk-pic.oss-cn-beijing.aliyuncs.com/md/image-20220423175928970.png" alt="image-20220423175928970" style="zoom: 80%;" />

## Template Method 模式

在父类中定义处理流程的框架，在子类中实现具体处理

- AbstractClass 负责声明在模板方法中所使用到的抽象方法和实现模板方法；
- ConcreteClass 负责实现 AbstractClass 定义的抽象方法。

<img src="https://zxk-pic.oss-cn-beijing.aliyuncs.com/md/image-20220423180005880.png" alt="image-20220423180005880" style="zoom: 80%;" />

## Factory Method 模式

- Product 属于框架的一部分，是一个抽象类，定义了工厂生产出的实例所持有的接口，具体的实现由子类决定；
- Creator 属于框架的一部分，是负责生产产品的抽象类，**不使用 new 关键字来生产实例，而是调用生产实例的专门方法（即在 create 方法中对 createProduct 抽象方法的调用），这样可以防止父类与其他具体类的实现**。
- ConcreteProduct Product 的具体实现；
- ConcreteCreator Creator 的具体实现。

<img src="https://zxk-pic.oss-cn-beijing.aliyuncs.com/md/image-20220423180041030.png" alt="image-20220423180041030" style="zoom: 50%;" />

## Singleton 模式

单例。

<img src="https://zxk-pic.oss-cn-beijing.aliyuncs.com/md/image-20220423180115824.png" alt="image-20220423180115824" style="zoom: 67%;" />

## Prototype 模式

根据实例来生成新实例。

- Prototype 负责定义用于复制现有实例来生成新实例的方法，构成 client 与 prototype 具体实现类的中介，达成解耦；
- ConcretePrototype 负责实现复制现有实例并生成新实例的方法，即实现 createClone 方法；
- Client 负责使用复制实例的方法生成新的实例，采用注册中心的形式，调用 Prototype 的 createClone 方法实现复制。

<img src="https://zxk-pic.oss-cn-beijing.aliyuncs.com/md/image-20220423180146891.png" alt="image-20220423180146891" style="zoom: 50%;" />

## Builder 模式

- Builder 负责定义用于生成实例的接口；
- ConcreteBuilder Builder 的具体实现，还定义了处理结果的返回方法；
- Direct 负责使用 Builder 的接口来生成实例，不直接依赖于 ConcreteBuilder，只与 Builder 发生关系；
- Client Builder 模式的使用者，调用Direct 后传入ConcreteBuilder 的实例实现 build 过程。

<img src="https://zxk-pic.oss-cn-beijing.aliyuncs.com/md/image-20220424095255061.png" alt="image-20220424095255061" style="zoom: 50%;" />

## Abstract Factory 模式

- AbstractProduct 负责定义 AbstractFactory 所生产的抽象零件和产品的接口；
- AbstractFactory 负责定义用于生成抽象产品的接口；
- Client 调用AbstractProduct 和 AbstractFactory 的接口来工作；
- ConcreteProduct 负责实现 AbstractProduct 的接口；
- ConcreteFactory 负责实现 AbstractFactory 的接口；

易于增加具体的工厂，难以增加新的零件。

<img src="https://zxk-pic.oss-cn-beijing.aliyuncs.com/md/image-20220424104201204.png" alt="image-20220424104201204" style="zoom: 50%;" />

## Bridge 模式

将类的功能层次结构和实现层次结构连接，即对接口添加功能的需求和对接口规定 API 不同实现的需求。Bridge 模式将两者区隔开并创建一个连接通道。

- Abstraction 位于**功能层次结构**的最上层，在其中维持一个 Implementor 实现类，调用其方法；
- RefinedAbstraction 继承 Abstraction，添加新功能；
- Implementor 位于**实现层次结构**的最上层，作为接口规定 API ，并被 Abstraction 调用；
- ConcreteImplementor 实现 Implementor 接口。

<img src="https://zxk-pic.oss-cn-beijing.aliyuncs.com/md/image-20220424112822832.png" alt="image-20220424112822832" style="zoom:67%;" />

继承是强关联，委托是弱关联（方法调用）。

## Strategy 模式

整体替换。

- Strategy 负责提供策略所必须要的接口；
- ConcreteStrategy 具体实现策略；
- Context 负责使用 Strategy。

<img src="https://zxk-pic.oss-cn-beijing.aliyuncs.com/md/image-20220424121451058.png" alt="image-20220424121451058" style="zoom: 50%;" />

## Composite 模式

使容器和内容具有一致性，创造出递归结构。

- Leaf 表示内容，类似叶子节点，其中不能加入其他角色；
- Composite 容器，可放入容器与内容；
- Component Leaf 和 Composite 的父类，统一两者；
- Client 调用 Composite 模式者。

<img src="https://zxk-pic.oss-cn-beijing.aliyuncs.com/md/image-20220424144622823.png" alt="image-20220424144622823" style="zoom: 50%;" />

## Decorator 模式

嵌套装饰。

<img src="https://zxk-pic.oss-cn-beijing.aliyuncs.com/md/image-20220424151650643.png" alt="image-20220424151650643" style="zoom:50%;" />

- Component 增加功能时的核心角色，所有成员的最高父类；
- ConcreteComponent Component 的具体实现类；
- Decorator 装饰物，和 Component 具有相同的接口，内部保存了被装饰的对象；
- ConcreteDecorator Decorator 的具体实现，也可被装饰。

<img src="https://zxk-pic.oss-cn-beijing.aliyuncs.com/md/image-20220424151615062.png" alt="image-20220424151615062" style="zoom:50%;" />

重点在于装饰物与被装饰物具有一致性（具有相同的接口），装饰物包裹被装饰物后依旧可以调用接口，采用委托的形式实现了功能的叠加。

## Visitor 模式

在 Visitor 中规定 visit 方法（可重载以拓展功能），在被访问对象中定义 accept 方法，传入 Visitor 实例调用其 visit 方法，达到将处理都集中在 Visitor 中的目的。

- Visitor 负责对数据结构中的每个具体元素声明一个用于访问的方法；
- ConcreteVisitor 实现 Visitor 规定的接口，在 visit 方法进行中其内部状态可以变化，即是一种类似递归的状态；
- Element 访问对象的接口，声明 accept 方法；
- ConcreteElement 负责实现 Element 的接口；
- ObjectStructure 负责处理 Element 的集合。

<img src="https://zxk-pic.oss-cn-beijing.aliyuncs.com/md/image-20220425113425853.png" alt="image-20220425113425853" style="zoom:50%;" />

## Chain of Responsibility 模式

将多个对象组成一条职责链，按照顺序一个一个地找出到底应该谁来负责处理。

- Handler 定义了处理者的接口，维持了下一个处理者；
- ConcreteHandler 各种 Handler 的具体实现，组成处理链条；
- Client 向第一个 ConcreteHandler 发送请求的角色。

<img src="https://zxk-pic.oss-cn-beijing.aliyuncs.com/md/image-20220425121448804.png" alt="image-20220425121448804" style="zoom:50%;" />



