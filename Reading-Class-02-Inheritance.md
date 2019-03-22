Classical Inheritance vs. Prototype Inheritance
Javascript uses prototype as its inheritance chain
 EX: Javascrippt   vehicle.prototype and car.prototype (vehicle is the parent class with multiple instances of vehicle  ie.  vehicle1 and vehicle2) (car is a child class of vehicle with multiple instances of car ie. car1 and car2)
EX: other languages    vehicle   and   car

In Javascript, vehicle1 and vehicle2 both use the keyword:   new

EX:  vehicle1 = new Vehicle
     vehicle2 = new Vehicle
car1 and car2 are linked to car.prototype, and car.prototype is linked to vehicle.prototype

Full example:
// Vehicle - superclass
function Vehicle(name) {
  this.name = name;
}
// superclass method
Vehicle.prototype.start = function() {
  return "engine of "+this.name + " starting...";
};
// Car - subclass
function Car(name) {
  Vehicle.call(this,name); // call super constructor.
}
// subclass extends superclass
Car.prototype = Object.create(Vehicle.prototype);
// subclass method
Car.prototype.run = function() {
  console.log("Hello "+ this.start());
};
// instances of subclass
var c1 = new Car("Fiesta");
var c2 = new Car("Baleno");
// accessing the subclass method which internally access superclass method
c1.run();   // "Hello engine of Fiesta starting..."
c2.run();   // "Hello engine of Baleno starting..."