# Python中的元类(metaclass)

**日期**: 2026-12-05 | **类型**: Theory | **原始分类**: Python基础 | **路线图模块**: 14-编程基础 | **难度**: 高级 | **来源**: GitHub

## 解答

元类是'类的类'：普通类是创建实例的模板，而元类是创建类的模板。Python中一切皆对象，类本身也是对象，它由元类创建，默认元类是type。

核心要点：
1. type的双重身份：type(x)查看类型，而type('Name', (bases,), dict)可动态创建类。
2. 类创建流程：解释器执行class语句时，先确定元类（通过metaclass参数或继承自基类），然后调用元类的__call__ → __new__ → __init__完成类对象的创建。
3. 自定义元类：继承type，重写__new__可在类创建时拦截、修改类的属性、方法、注解等。
4. __init_subclass__是更轻量的替代：在基类中定义，子类创建时自动调用，多数场景下优先使用，避免元类带来的复杂性和多继承冲突。

代码框架（Python）：
class Singleton(type):
    _instances = {}
    def __call__(cls, *args, **kwargs):
        if cls not in cls._instances:
            cls._instances[cls] = super().__call__(*args, **kwargs)
        return cls._instances[cls]

class Config(metaclass=Singleton):
    pass

典型应用：ORM模型注册（Django/SQLAlchemy）、接口抽象校验（ABC）、单例模式、API框架的自动路由注册。

常见追问：1) 元类与类装饰器的区别？装饰器在类创建后修改，元类在创建过程中介入；2) metaclass冲突如何解决？多个基类元类不同时需自定义兼容元类。

## 核心考点

- type是默认元类
- 类创建流程__new__/__init__
- 元类实现单例
- __init_subclass__替代方案
- ORM/ABC等实际应用

## 常见追问

> 为什么说'如果不确定是否需要元类，那就不需要'？哪些场景下类装饰器或__init_subclass__更合适？

**参考链接**: [https://github.com/taizilongxu/interview_python](https://github.com/taizilongxu/interview_python)
