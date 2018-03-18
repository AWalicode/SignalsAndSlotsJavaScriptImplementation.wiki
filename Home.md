Welcome to the SignalsAndSlotsJavaScriptImplementation wiki!

# Usage:

**1.** Copy class SignalSlot:

`class SignalSlot {
	constructor(){
		//Array of slots
		this.handlers = [];

		//All Magic
		let regExp = new RegExp('^signal_');
		Object.getOwnPropertyNames(Object.getPrototypeOf(this)).map((signal) => {
			if(signal.match(regExp)){
				this[signal] = function(...args){
					this.handlers.filter(value => value.hasOwnProperty(signal)).map((handler) => {
						handler[signal].object[handler[signal].function](...args)
					})
				}
			}
		});
	}
 
	connect(signal, obj, fn){
		let o = {};
		o[signal] = { "object": obj, "function" : fn }
		this.handlers.push(o)
	}

	disconnect(signal, obj, fn){
		let index = -1;
		do{
			index = this.handlers.findIndex(data => data[signal]['function'] == fn && data[signal]['object'] == obj);
			if(index != -1){
				this.handlers.splice(index, 1);
			}
		}while(index != -1)
	}
}`

**2.** Create class which extends SignalSlot. Create empty methods with "signal_" prefix that they represent signals. Call the signals, wherever you want in the class:
`class Child extends SignalSlot{
	constructor(){
	}
	//Signals ===================================================================
		signal_limitOfCandiesReached(logicValue){}
		signal_giveMeBagOfCandy(){}
	//===========================================================================

	eatOneCandy(){
		//...
		//starting the signal=================================
			this.signal_limitOfCandiesReached(true);
		//====================================================
        }
}`

**3.** Connect the signals with slots by using connect method on the object: 
`class Parent{
	constructor(child, candyBag){
		this.child = child;
		this.candyBag = candyBag;
		//Function Connect =======================================================
			this.child.connect("signal_limitOfCandiesReached", this, "hideCandies");
			this.child.connect("signal_giveMeBagOfCandy", this, "giveChildCandyBag");
		//========================================================================
	}`
First argument is name of signal, second: object with slot method, and third: name of the method.

**Enjoy :)**