Listeners are invoked when the execution process reaches certain stages. These stages are: **tokenize**, **process** and **dispatch**. Each stage has it's own listener interface. `PreProcess` listeners are invoked after the *tokenize* and *before* the process stage.
```java
public class MyListener implements PreDispatchListener<CommandSource> {

}