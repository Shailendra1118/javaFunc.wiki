## Spring circular dependency - 

* How spring initialize beans while loading IoC, first low level bean then dependent bean.
* It can happen in Spring when using constructor injection; if you use other types of injections you should not find this problem since the dependencies will be injected when they are needed and not on the context loading.