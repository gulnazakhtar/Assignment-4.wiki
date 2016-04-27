**QUEUE**
package queue;

/**
 *
 * @author Gulnaz
 */
public class Queue {
 int []que = new int[10];
 int front;
 int back;

    public Queue() {
        this.front = -1;
        this.back =-1;
    }
void enQueue( int num)
	{
		if(this.front== -1)
		this.front = 0;
		if(this.back == (10 - 1))
		System.out.print("overflow occurs cant add elements");
		else
		this.back=this.back+1;
		this.que[this.back]=num;
	}
	void deQueue()
	{
		int num;
		if((this.front == -1) || (this.front > this.back))
		System.out.print("underflow occurs no elements to delete");
		else
		num = this.que[this.front];
		this.front = this.front + 1;
		//return num;
        }
	void display()
	{
	if(this.front== -1)
		System.out.print("there is no element to display");
		else
		System.out.println(" The elements in queue are:");
		for(int i=this.front; i<= this.back;i++)
		System.out.println(this.que[i]);
		//System.out.println();
	}
    public static void main(String[] args) 
       {
    Queue obj = new Queue();
	obj.enQueue(1);
	obj.enQueue(2);
        obj.enQueue(3);
	obj.display();
	obj.deQueue();
	obj.display();
    } 
}

**STACK**

public class Stackinjava {
   public int[] stk=new int[10]; 
    public int top;
  public  Stackinjava() {
    this.top= -1;
}
  // is empty
     public boolean isempty(){
             if (this.top == -1)
                return true;
                else
                return false;
    }
   // isfull
    
    public boolean isfull(){
        if (this.top == (10-1))
                return true;
                else
                return false;
    }
    
     // push 
     public void push (int num){
         if (isfull()== true){
             
             System.out.println("stack is full");
         }
         else{
              //System.out.println("push elemnt");
             this.top=this.top+1;
            this.stk[this.top]=num;
         }
     }
     public int pop(){
    int num = 0;
         if(isempty() == true){
            System.out.println("stack is empty");
         }
         else{
              System.out.println("pop elemnt");
              num = this.stk[this.top];
              this.top=this.top-1;
               System.out.println(num+ " ");
         }
         return num;
     }
     public void display(){
    if(isempty()==true)
    {
        System.out.println("stack is empty");
    }
    else
    {
        System.out.println("display the stack elements:");
        for(int c=this.top;c>=0;c--) {
            System.out.print(stk[c] + " ");

        }
        System.out.println();
    }
     }
    
    public static void main(String[] args) {
        Stackinjava obj = new Stackinjava();
       obj.push(10); 
       obj.push(110); 
       obj.push(120); 
       obj.display();
       obj.pop(); 
       obj.display();
    }
       
    }
    
