## Data Structure Hierarchy for the dashboard
```
Board
  Rows => Each row has optional name, position, event emitter that sends events to board.
    Cells => Each cell has optional name, position, width, height, width mode, height mode etc
      UserControl that can acquire data config via UI as well as functions. This should implement an imterface with the
      following methods.
      InvokeConfigUI, SetDataCofig(IRelaventConfigInterface), GetConfig, GetConfigString,
      StopFetch, StartFetch (Handle the already running fetches), 
      Event Emitter that emits events to board via rows (like write in main console)
      StartViz, StopViz, GetCurrentVizData, GetVizData
      ShowContextMenu, HandleContextMenuSelection
      and more
```