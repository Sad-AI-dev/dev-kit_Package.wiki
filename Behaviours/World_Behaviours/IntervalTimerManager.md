*class in: [Behaviours](behaviours) /*
 *Inherits from: [MonoBehaviour](https://docs.unity3d.com/ScriptReference/MonoBehaviour.html)*

# Interval Timer Manager
The interval timer manager is a behaviour that allows for easy setting up and interacting with interval timers.  

[[/Img/Behaviours/World_Behaviours/IntervalTimerManagerInspector.PNG]]

## Properties

- *public* **Interval Timers** *[UnityDictionary](unityDictionary)\<string, IntervalTimer>*  
List of all timers managed by this behaviour.
    
## Public Methods

- **ActivateTimer**(timerName *string*) returns *Coroutine*  
Activates the timer with *Key* *timerName* and returns the activated *Coroutine*.  
If no timer with *Key* *timerName* is found, throws warning and returns *null*.

- **ActivateTimer**(timer *IntervalTimer*) returns *Coroutine*  
Activates the *timer* and returns the activated *Coroutine.*

- **GetTimer**(timerName *string*) returns *IntervalTimer*  
Returns the timer with *Key* *timerName*. If no timer with *Key* *timerName* is found, returns *null*.

## Data Types

### Interval Timer
[[/Img/Behaviours/World_Behaviours/IntervalTimerInspector.PNG]]  

The Interval timer is used to configure how a specific timer behaves.
Each Timer has the following properties:

- *public* **Activate On Start** *bool*  
When set to *true*, timer starts on start. Does nothing when set to *false*.

- *public* **Timer Length** *float*  
The length of the timer in seconds.
- *public* **Repeat Count** *int*  
Determines the amount of times the timer should be repeated. For example:
    - when 0, will not repeat.
    - when 1, timer will repeat once.
    - when set to a negative value, will repeat infinitely.

- *public* **Timer Length Mode** *enum*  
Determines how *Timer Length* is calculated when timer repeats.  
Has the following options:
    - *Set*: uses the *timerLength* variable on repeats.
    - *Random*: uses a random number between *minTimerLength* and *maxTimerLength*.

- *public* **Min Timer Length** *float*  
Only used when *Timer Length Mode* is set to *Random*. The minimum time in seconds *Timer length* can become.
- *public* **Max Timer Length** *float*  
Only used when *Timer Length Mode* is set to *Random*. The maximum time in seconds *Timer length* can become.

- *public* **On Timer Activated** *UnityEvent*  
The event that is invoked when the timer expires.
- *public* **On Timer Ended** *UnityEvent*  
This event is invoked when the timer finished repeating for the last time.