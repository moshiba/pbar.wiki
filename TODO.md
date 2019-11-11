- MONITOR THREAD
  1. per class single monitor thread to reduce unneeded high-frequency GUI updates.
  2. class -> acquire lock
    - create if doesn't exist: defaultWriteLock for thread AND multiprocessing(for python?) safety
      - multiprocessing lock
      - thread lock
  3. enables monitor thread if monitor_interval > 0
  4. sets class.monitor = TMonitor(class, class.monitor_interval)
  5. Monitor thread monitors if bars are taking too much time displaying, then re-adjusts "Minimum progress display update interval" accordingly
  6. [tqdm thread implementation](https://github.com/tqdm/tqdm/blob/69179d8bf877aa8df49324cd59ae44dcc1422fce/tqdm/_monitor.py#L14)
