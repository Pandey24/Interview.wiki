### LTI mintree
```
 public static void Main(string[] args)
    {
        int[] array={1,0,1,0,0,1};
        int right=array.Length-1;
        int left=0;
        while (right > left)
        {
           if(array[left]==1 && array[right]==0)
           {
               int temp=array[left];
               array[right]=array[left];
               array[right]=temp;
               left++;
               right--;
               
           }
           else if(array[left]==0) left++;
            else if(array[right]==0) right--;
        }
        foreach(int i in array)
        {
            Console.WriteLine (i);
        }
        }
```

### Tech Mahindra
what is yield key word
why we use IDisposed
which design pattern you used in your project
CQRS
give output 
```
class baseclass
{
    public void func1() {}             // normal method
    public virtual void func2() {}     // virtual (can override)
    public virtual void func3() {}     // virtual (can override)
}

class derivedclass : baseclass
{
    new public void func1() {}         // hides base func1
    public override void func2() {}    // overrides base func2
    public new void func3() {}         // hides base func3 (NOT override!)
}

class Program
{
    static void Main(string[] args)
    {
        baseclass b = new derivedclass();
        b.func1();   // ?
        b.func2();   // ?
        b.func3();   // ?
    }
}
```

Ibuilder and Ihost in .net core
which logging method you used? have you used seri log menthod
Api versioning. which package we use for versioning
Authentication in api,in jwt how manage role

there is product and it have thousand request how to manage load in db side
what the use of Task.When all and Pareller.run difference on both 
--JS
Primitive vs Non-Primitive Data data type
let x = 10;
let y = 20;

console.log("total = " + x + y);
-- output1020
const arr = [1, 2, 3]; arr.forEach((num) => num * 2); console.log(arr);
-- put put 2 4 6

--sql
function vs store procedure
temp vs table variable

--azure
can we send empty method to bus
when we use azue storage quequ and service bus
how to declear azure function, have you implemented trigger, what are authentication level

### interview Persistent
what is virtual dom,how it work
life time react
what is ES6
what is  arrow fun, the difference between function and arrow fun, why we used.
latest version of react, which java
what is reduc

------
Solid=> DIP
 how to resolve dependency of below senario
interface Iproduct {}
controller productApi : Iproduct 
it is called by other client api, how resolved Iproduct dependancy


interface Iproduct {}
class productCar : Iproduct 
class productBike : Iproduct 

controller productApi : Iproduct 
here i have to use productCar , how we will achive

IOC container

how to implement jwt token with refress token.


which design pattern you have used in micro services.
what is SAGA design pattern
difference in #temp vas ##temp


