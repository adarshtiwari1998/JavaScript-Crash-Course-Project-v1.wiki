*****************************Tutorial Start 🔥 ********************************
### 1. What is DataTypes?
> Data type humko ye batata hai ki hum variables me kis type ka data rakhne wale hai.
> * Data Types represent ki hum kis type ki value store kar rhe hai apne variables me .
> * Example of Data Types are: number(1, 2, 3), string(abc), boolean(T/F)

>  <!--  Example 1 -->
     <!-- Water Bottle container hai matlab (variable) and hum is bottle me kya rakne wale
      hai, Like, 1. Milk, 2. water ye hume (DataType) batata hai
    -->
> * (DataTypes) humko batata hai ki "variables" kis type ki "value" store kar ne wala hai like,
        number, string, boolean etc.
> * (variables) basically aik container hai, jo ki apne andar koi value store karega.
> * Javascript is loosely type(dynamic type) programming language.
> * Humko javascript me variable ka type khud se batane ki jarurat nhi hai.

* **Example:**
` <script>
        let a = 50; /* yaha pe javascript khud se hi get karlega ki a kis type ka data type hai,
        "a" ke andar hum "50" store kia hai too "50" aik number hai too javascript usko (number) data
        type jaan jayega. Javascript is so much intelligent.
        */
        console.log(a);
         /* Example 2: Wahi humko java, c, me batana padhta tha ki ye kis type ka data type hai jaise,
         int a = 5;  // yaha "int" (Datatype) hai, "a" (variable), "50" (value) hai.               
         */
    </script>`

> * javascript me initerpreter khud se hi jaan jata hai ki ye kis type ka data type hai.
> * But agar humko datatype jaanana hai kisi variable ka too hum (typeof) operator se check kar sakte hai:

`   <script>
        //typeof operator
        let adarsh = 1999;
        console.log(typeof adarsh);
    </script>
`

***

### 2. Types of DataTypes
> 1. Primitive Data Types
> * Memory Types different types ke hota hai Pehla hai (Stack)
>  **Stack**
* number
* string
* boolean
* null
* undefined
* symbols (newly introduced) go on mozilla website to learn more

`<script>
            /* primitive data types example */
            /* ########## number Data Types Example ########## */
            let number = 50;
            let number = 100.2;    //decimal value
           /* ########## string Data Types Example ########## */
           let name = "Adarsh";
           let name = 'adarsh';
            /* ########### boolean Data Types Example ######### */
            let adarsh = true;
            let adarsh = false;
             /* ########### null Data Types Example ########## */
             let adarsh = null;
             /* hum intiansely kisi variable me null assign kar dete hai, taaki hum baad me
             check kar paaye ki voo null hai ki nhi hai.
             hum jaan bhuz ke kisi bhi variable me null value assign kar sakte hai
             "null means nothing" */
            /* ########### undefined Data Types Example ########### */
            let adarsh = undefined; 
            /* jab hum kisi variable ko nhi defined karte hai too voo undefined ban jaata hai */ 
        </script>`

> 2. Reference Data Types
> * Memory Types different types ke hota hai dusra hai (Heap)
> ** Heap**
* array
* object
* date
* function
* set
* map, and many more.

> ### Reference Data Types(RDT): Aisee datatype jo allocate hote hai, yaa jo banate hai (Heap) memory mai.
> (Heap) hamare "RAM" ke memory ka small parts hai.
> *  (Heap) data type dynamic hota hai and fixed nhi hota hai, "Not Fixed".
> * jo bhi hum variable baneye gye, agar voo reference type ka hai too voo (Heap) me declare hoga, (Heap) wali memory use karega.
> * Yaha pe hum "object" banate hai, ji ki fixed nhi hoti hai.

> ### Primitive Data Types(PDT): ye mool deta type hote hai, ji ki declare aur banate hai (Stack) memory mai.
> * (Stack) ka matlab "Fixed" hota hai.
> * yaha jo bhi hum variable declare karege voo (Stack) me jayega.
> * ye humko free me mil gya hai programing language se saath use karne ke lia.



*****************************Tutorial End 🚀 ********************************