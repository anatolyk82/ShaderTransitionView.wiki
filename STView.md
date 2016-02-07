### STView

**STView** is a QML element which provides a stack-based navigation model with different animation effects between two views.

Import Statement: *import ShaderTransitionView 1.0*

Properties:

* *int* **duration** - the property defines how long the animation lasts (milliseconds).
* *int* **depth** - the property defines the number of items currently pushed onto the stack.
* *string* **currentItem** - the property defines the current QML file. If the current view is a QML component it returns a string *ShaderTranstionView::component:N* where *N* is a number of a QML component in the stack.
* *Array* **transitionOptions** - a javascript array to set options for the current transition.
* *enum* **transition** - the property defines which shader effect will be applied for the next transition.
* *real* **progress** - it shows the progress of animation. The value changes from 0.0 to 1.0.
* *alias* **easing** - it specifies the easing curve used for the animation.

Methods:

* *void* **push(** *string* qmlfile **)** - it takes a path to a QML file as an argument which represents the next QML view and puts it into the stack. An animation will be applied to change the current view.
* *void* **pushItem(** *QQmlComponent* item **)** - it puts the next view represented as a QML component into the stack. An animation will be applied to change the current view.
* *void* **pop()** - it removes the last view from the stack. An animation will be applied to change the current view.
* *void* **clear()** - it removes all views from the stack.
* *void* **completeTransition()** - It immediately completes any transition.
* *TYPE* **top()** - it returns the stack's top item. If the top element is a path than *TYPE* is a string, otherwise it is *QQmlComponent*.

Signals:
* **animationStarted()** - this signal is emitted when the animation starts.
* **animationCompleted()** - this signal is emitted when the animation finishes.
