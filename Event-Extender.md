This plugin focuses on creating new and/or modifying existing events, endings, or streams.

There are three main classes on this plugin, each focusing on different events.


***


# Event Extender

This manager focuses on custom events. 

## NgoExtEvent

      public abstract class NgoExtEvent : NgoEvent
      {
          public abstract bool SetCondition();
      }

When creating custom events, this is the class you'd mostly use (to make other subclasses that inherits from this one). `NgoExtEvent` inherits from `NgoEvent`, so it has access to all of its methods like `startEvent`, which is where your custom event will be written.

`NgoExtEvent` also have a method called `SetCondition`, useful if you want your event to only happen at a certain time if `SetCondition` returns true. Some methods however don't read from `SetCondition`, so keep that in mind (well... actually it's only one method, but still).

## HijackOriginalEvent

Probably one of the more powerful methods in this class. The method allows you to replace a queued original event from the game with your own. It's especially useful if you want to do things like creating alternate versions of endings, or even replace an ending with your own.

### Example

Let's say you wanted to replace a specific ending in the game with your own. For instance, Nerdy Girl Overload. You only want your ending to happen when you have 1 million followers or more. Here's how you would format your custom event:

    public class MyEnding : NgoExtEvent
    {
       public override bool SetCondition()
       {
             if (SingletonMonoBehaviour<StatusManager>.Instance.GetStatus(StatusType.Follower) >= 1000000)
             {
                 return true;
             }
             return false;
       };

       public override async UniTask startEvent()
       {
          //your event
       };
    }

...and here's how you would use `HijackOriginalEvent` to replace that ending with your own:

    HijackOriginalEvent<Ending_Yarisute, MyEnding>();

Note: `Ending_Yarisute` is the class that represents Nerdy Girl Overload.

### Overloads

#### HijackOriginalEvent<T, ExT>()

    public static void HijackOriginalEvent<T, ExT>()

**Type Parameters**
    
| Name     | Description |
| ----------- | ----------- |
| T (NgoEvent)     | The event to replace. |
| ExT (NgoExtEvent)  | The event that will be loaded instead. |


# Ending Extender

This manager focuses on custom endings.

# Stream Extender

This manager focuses on custom streams.


***

