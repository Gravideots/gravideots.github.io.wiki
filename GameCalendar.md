## GameCalendar

GameCalendar is the successor of MonoBehaviour and provides the necessary set of methods and events for creating game calendar and work with events collections.

### Namespace

GameCalendar contains in main GameTime namespace, don't forget to include it to your header.

### `Fields`

* BaseEventsCollection -  Pregenerated events ScriptableObject, you can find generator in menu GameTime -> Event Object Creator.  
```csharp
  public EventsCollection BaseEventsCollection;
```
* StartYear, StartMonth, StartDay - Initial value. Here you can choose the year, month and date from which the time begins in the game.
```csharp
  public int StartYear;
  public int StartMonth;
  public int StartDay;
```
* StartWorkTime, EndWorkTime - Initial value. Here you can choose the StartWorkTime and EndWorkTime.
```csharp
   [Range(0, 23)]
   public int StartWorkTime;
   [Range(0, 23)]
   public int EndWorkTime;
```
* MinutesScale - This value provides the ability to set the number of seconds in one game minute. The minimum stable and guaranteed working value is one second for now.
```csharp
   [Range(.01f, 1f)]
   public float SecondsScale;
```
### `Events`

* CalendarTimeChangedEvent - CalendarTimeChangedEvent is event method which will be launched every game seconds.
```csharp
   public event EventHandler<GameClockEventObject> CalendarTimeChangedEvent;
```
* CalendarDayEndEvent - CalendarDayEndEvent is event method which will be launched at the end of the working day.
```csharp
   public event EventHandler<GameClockEventObject> CalendarDayEndEvent;
```
* CalendarEventStarted - CalendarEventStarted is event method which will be launched when and if new event started.
```csharp
   public event EventHandler<GameCalendarEventObjectList> CalendarEventStarted;
```
* CalendarEventEnded - CalendarEventEnded is event method which will be launched when any event ended.
```csharp
   public event EventHandler<GameCalendarEventObjectList> CalendarEventEnded;
```

### `Methods`

* StartNewDay is a method for starting new day.
```csharp
   public void StartNewDay()
```
* RestartDay is a method for restart current day.
```csharp
   public void RestartDay()
```
* PauseDay is a method for pause calendar time. Stops only calendar, not the all game.
```csharp
   public void PauseDay()
```
* ContinueDay is a method for continue calendar time if it was paused. Continue tick from paused moment.
```csharp
   public void ContinueDay()
```
* GetCurrentDate return current game date.
```csharp
   public DateTime GetCurrentDate()
```
* CreateEvent put new GameCalendarEventObject object to calendar events collection.
```csharp
   public void CreateEvent(GameCalendarEventObject newEvent)
```
* GetAllEventsByDate return all GameCalendarEventObject that matches requested date.
```csharp
   public GameCalendarEventObjectList GetAllEventsByDate(DateTime date)
```
* GetAllEvents return all GameCalendarEventObject.
```csharp
   public GameCalendarEventObjectList GetAllEvents()
```
* ChangeTimeScale change global timeScale to transmitted value.
```csharp
   public void ChangeTimeScale(float timeScale)
```