
<details>
<summary>1. In which scenarios would you prefer an abstract class over an interface?</summary>

**Answer:**

I prefer an abstract class when multiple related classes share common properties, state, or method implementations.

For example, in an Employee Management System, different employee types can inherit common properties and methods from an abstract Employee class.

An interface is preferred when we want to define a common contract that different classes can implement.

**Example:**
- Abstract Class: Employee
- Interface: INotification

</details>
<details>
<summary>2. What is IDisposable? Why do we use it?</summary>

**Answer:**
- IDisposable is a built-in interface in C# that provides a standard way to release **unmanaged** resources when we no longer need them.
- It contain only one Method : Dispose();
  ```
  public IDisposable()
  {
  void Dispose();
  }
  ```
- **example:**

- Suppose your application open a database connection . After completing the database operation , you should release that connection instead of keeping it unnessarily occupied .

- Practical example without IDisposable :
  ```
  - SqlConnection connection = new SqlConnection(connectionString);
  connection.Open();
  SqlCommand command = new SqlCommand("SELECT * from Employee" , connection);
  command.ExecuteReader();
  ```

  WHat is the problem here ?
  - We opened a database connection but we didnt explicitly close or dispose it .
  - If an exception occur , the connection might not be released properly .
- So dispose or release those connection we used the IDisposable .
   - there are two common approach to dispose connection :
     1. Using Dispose() manually . 2. using the using statement(recommended)
     1. Using Dispose()
        
       **example:**
       ```
      SqlConnection connection = new SqlConnection(connectionString);
        try
        {
        connection.Open();
        // performed db operation
        }
        finally
        {
        connection.Dispose();
        }
        ```
       

     - Here , even if exception occur finalise block execute and disposes of the connection.

     2. Using the using statement ( recommended)
        **example:**
      ```   
     using(SqlConnection connection = new SqlConnection(connectionString))
        {
        connection.Open();
        //perform databse operation
        }
       ``` 
      - Once execution leaves the using block  , C# automatically calls the : connection.Dispose(); 
        
  

</details>
<details>
  <summary> 3. Explain different generations in Garbage Collection.</summary>

  **Answer**
  
  In .NET Garbage Collection divides managed object into three generations :  Understand through example of the reception dinner ( dinner k baad water bottle , tissue can be reused)
  
  **NOTE**   -  the memory to each Generation will be given by the Common Language Runtime ( CLR ) depending on the Project Size.

    
  1 . Generation 0 (Gen 0) 
  2. Generation 1 (Gen 1) -
  3. Generation 2 (Gen 2)

 1. Generation 0 ( Gen 0) - Marking phase
  - Here marking of reuable(live) obj/var is done and live obj/var are promoted for gen 1 phase .
  -  Non-marked(garbage) obj/var is clean by the garbage collector .
  -  All of the object that are not on the list of live objects are potentially deleted from the heap memory.
  -  example : G R G R R G R G G R ( G-> garbage , R-> Reusable)

2. Generation 1 ( Gen 1 ) - Relocating phase 
   - Contained object that survive Gen 0 collection .
   - reference of live(that is currently in use) obj/var are updated.
   - example : R  R R  R   R 
3. Generation 2 ( Gen 2 ) - Compacting phase
   - the heap get compacted in compacting phase as the space occupied by dead object is released and live objects remaining are moved.
   - all the live object that remain after the garbage collections are moved towards the older end of the heap memory in their original order.
   - example : RRRRR
</details>
