* Simple way to verify this is to test for problems that non-thread safe data structures face, like race condition.

> How to test concurrentHashMap ? Have a look at below class - 

public class RaceCondition {

	static ExecutorService e = Executors.newFixedThreadPool(5);
	public static void main(String[] args) {	
	
		test(new HashMap<Object,Object>()); //will probably go into an infinite loop
		//test(new ConcurrentHashMap<Object,Object>()); //will *never* go into an infinite loop

	}
	
	private static void test(final Map<Object, Object> hashMap) {
		 for(int i =0; i < 5000; i++){
			 System.out.println("i "+i);
	           e.submit((new Runnable(){
	               public void run(){
	            	   hashMap.put(new Object(),new Object());
	               } 
	           }));
	       }
		 
		 e.shutdown();
	}
}