Welcome to the SignalsAndSlotsJavaScriptImplementation wiki!

# Usage:

**1.** Include SignalsAndSlots.js:

     <script src="./SignalsAndSlots.js"></script>

**2.** Create class which extends SignalSlot:

     class Child extends SignalSlot{
        ...
     }

**3.** Create empty methods with "signal_" prefix that they represent signals:

     signal_giveMeBagOfCandy(){}

**4.** Call the signals, wherever you want in the class:

     this.signal_giveMeBagOfCandy();

**5.** Connect the signals with slots by using connect method on the object of the class: 

     this.child.connect("signal_giveMeBagOfCandy", this, "giveChildCandyBag");

First argument is name of signal, second: object with slot method, and third: name of the method.


Live preview: https://jsbin.com/puwasuboza/edit?html,js,output
**Enjoy :)**