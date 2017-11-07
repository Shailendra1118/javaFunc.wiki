## Spring circular dependency - 

* How spring initialize beans while loading IoC, first low level bean then dependent bean.
* It can happen in Spring when using **constructor injection**; if you use other types of injections you should not find this problem since the dependencies will be injected when they are needed and not on the context loading.

### How to resolve it in existing code without design refactoring -

* @Lazy annotation

		@Component
		public class CircularDependencyA {
		 
			private CircularDependencyB circB;
		 
			@Autowired
			public CircularDependencyA(@Lazy CircularDependencyB circB) {
				this.circB = circB;
			}
		}

* Use setter injection - Simply put if you change the ways your beans are wired to use setter injection (or field injection) instead of constructor injection – that does address the problem. This way Spring creates the beans, but the dependencies are not injected until they are needed.

* Use @PostContruct -

	
		@Component
		public class CircularDependencyA {
		 
			@Autowired
			private CircularDependencyB circB;
		 
			@PostConstruct
			public void init() {
				circB.setCircA(this);
			}
		 
			public CircularDependencyB getCircB() {
				return circB;
			}
		}

		@Component
		public class CircularDependencyB {
		 
			private CircularDependencyA circA;
			 
			private String message = "Hi!";
		 
			public void setCircA(CircularDependencyA circA) {
				this.circA = circA;
			}
			 
			public String getMessage() {
				return message;
			}
		}

* If one of the beans implements ApplicationContextAware, the bean has access to Spring context and can extract the other bean from there. Implementing InitializingBean we indicate that this bean has to do some actions after all its properties have been set; in this case, we want to manually set our dependency.










