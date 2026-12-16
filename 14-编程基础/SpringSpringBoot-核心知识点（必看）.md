# Spring/SpringBoot 核心知识点（必看）

**日期**: 2026-12-16 | **类型**: Theory | **原始分类**: Spring | **路线图模块**: 14-编程基础 | **难度**: 中级 | **来源**: GitHub

## 解答

Spring/SpringBoot 面试高频考点梳理：1) IoC 与 DI：控制反转由容器管理 Bean 生命周期，依赖注入方式有构造器、Setter、字段注入，推荐构造器注入（不可变、便于测试）；2) Bean 作用域与生命周期：singleton/prototype 等，实例化→属性注入→Aware 回调→BeanPostProcessor 前置→初始化（@PostConstruct/afterPropertiesSet）→后置处理→销毁；3) AOP：动态代理实现（JDK 代理基于接口，CGLIB 基于子类），核心概念有切点、通知、切面，常用于事务、日志、权限；4) 事务管理：@Transactional 的传播行为（REQUIRED、REQUIRES_NEW 等）、隔离级别、失效场景（自调用、非 public 方法、异常被吞）；5) SpringBoot 自动配置原理：@SpringBootApplication → @EnableAutoConfiguration → spring.factories/AutoConfiguration.imports 加载配置类，配合 @ConditionalOnClass 等条件注解按需装配；6) 常用注解：@ComponentScan、@Configuration、@Bean、@Value、@ConfigurationProperties。常见追问：循环依赖三级缓存如何解决？SpringBoot 启动流程中 SpringApplication.run 做了什么？

## 核心考点

- IoC与依赖注入
- Bean生命周期
- AOP动态代理
- @Transactional事务失效
- 自动配置原理

## 常见追问

> Spring 如何通过三级缓存解决循环依赖，为什么构造器注入无法解决？

**参考链接**: [https://github.com/Snailclimb/JavaGuide](https://github.com/Snailclimb/JavaGuide)
