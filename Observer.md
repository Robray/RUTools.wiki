The observer pattern is an alternative to the CEvent system if you don't want to handle events through inheritance. Here you just have to declare an Observable that would act like the notifying object and as much Observers as you want, that you would have to subscribe to the Observable.

#### Observer.cs:
Observers contain the functions that will be called when the event is dispatched.

#### Observable.cs:
Observables are the object that are doing the event dispatching and notifying every subscribed observers that their functions must be invoked.

![](https://i.imgur.com/OYT5Kv1.jpg)

For more information check out the event demo ([example script](https://github.com/Robray/RUTools/blob/master/Assets/RUTools/Demo/Tools/Event/EventsExample1.cs)).