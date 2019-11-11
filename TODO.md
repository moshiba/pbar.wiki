### MONITOR THREAD
1. per class single monitor thread to reduce unneeded high-frequency GUI updates.
2. class -> acquire lock
    - -> create if doesn't exist: defaultWriteLock for thread AND multiprocessing(for python?) safety
      - multiprocessing lock
      - thread lock
3. enables monitor thread if monitor_interval > 0
4. sets class.monitor = TMonitor(class, class.monitor_interval)
5. Monitor thread monitors if bars are taking too much time displaying, then re-adjusts "Minimum progress display update interval" accordingly
6. [**tqdm thread implementation**](https://github.com/tqdm/tqdm/blob/69179d8bf877aa8df49324cd59ae44dcc1422fce/tqdm/_monitor.py#L14)

### CONSTRUCTOR OPTIONS
- [**tqdm original implementation**](https://github.com/tqdm/tqdm/blob/69179d8bf877aa8df49324cd59ae44dcc1422fce/tqdm/std.py#L772)
- `__init__(self, iterable=None, desc=None, total=None, leave=True, file=None, ncols=None, mininterval=0.1, maxinterval=10.0, miniters=None, ascii=None, disable=False, unit='it', unit_scale=False, dynamic_ncols=False, smoothing=0.3, bar_format=None, initial=0, position=None, postfix=None, unit_divisor=1000, write_bytes=None, lock_args=None, gui=False, **kwargs)`
```text
Parameters
----------
iterable  : iterable, optional
    Iterable to decorate with a progressbar.
    Leave blank to manually manage the updates.
desc  : str, optional
    Prefix for the progressbar.
total  : int, optional
    The number of expected iterations. If unspecified,
    len(iterable) is used if possible. If float("inf") or as a last
    resort, only basic progress statistics are displayed
    (no ETA, no progressbar).
    If `gui` is True and this parameter needs subsequent updating,
    specify an initial arbitrary large positive integer,
    e.g. int(9e9).
leave  : bool, optional
    If [default: True], keeps all traces of the progressbar
    upon termination of iteration.
    If `None`, will leave only if `position` is `0`.
file  : `io.TextIOWrapper` or `io.StringIO`, optional
    Specifies where to output the progress messages
    (default: sys.stderr). Uses `file.write(str)` and `file.flush()`
    methods.  For encoding, see `write_bytes`.
ncols  : int, optional
    The width of the entire output message. If specified,
    dynamically resizes the progressbar to stay within this bound.
    If unspecified, attempts to use environment width. The
    fallback is a meter width of 10 and no limit for the counter and
    statistics. If 0, will not print any meter (only stats).
mininterval  : float, optional
    Minimum progress display update interval [default: 0.1] seconds.
maxinterval  : float, optional
    Maximum progress display update interval [default: 10] seconds.
    Automatically adjusts `miniters` to correspond to `mininterval`
    after long display update lag. Only works if `dynamic_miniters`
    or monitor thread is enabled.
miniters  : int, optional
    Minimum progress display update interval, in iterations.
    If 0 and `dynamic_miniters`, will automatically adjust to equal
    `mininterval` (more CPU efficient, good for tight loops).
    If > 0, will skip display of specified number of iterations.
    Tweak this and `mininterval` to get very efficient loops.
    If your progress is erratic with both fast and slow iterations
    (network, skipping items, etc) you should set miniters=1.
ascii  : bool or str, optional
    If unspecified or False, use unicode (smooth blocks) to fill
    the meter. The fallback is to use ASCII characters " 123456789#".
disable  : bool, optional
    Whether to disable the entire progressbar wrapper
    [default: False]. If set to None, disable on non-TTY.
unit  : str, optional
    String that will be used to define the unit of each iteration
    [default: it].
unit_scale  : bool or int or float, optional
    If 1 or True, the number of iterations will be reduced/scaled
    automatically and a metric prefix following the
    International System of Units standard will be added
    (kilo, mega, etc.) [default: False]. If any other non-zero
    number, will scale `total` and `n`.
dynamic_ncols  : bool, optional
    If set, constantly alters `ncols` to the environment (allowing
    for window resizes) [default: False].
smoothing  : float, optional
    Exponential moving average smoothing factor for speed estimates
    (ignored in GUI mode). Ranges from 0 (average speed) to 1
    (current/instantaneous speed) [default: 0.3].
bar_format  : str, optional
    Specify a custom bar string formatting. May impact performance.
    [default: '{l_bar}{bar}{r_bar}'], where
    l_bar='{desc}: {percentage:3.0f}%|' and
    r_bar='| {n_fmt}/{total_fmt} [{elapsed}<{remaining}, '
      '{rate_fmt}{postfix}]'
    Possible vars: l_bar, bar, r_bar, n, n_fmt, total, total_fmt,
      percentage, elapsed, elapsed_s, ncols, desc, unit,
      rate, rate_fmt, rate_noinv, rate_noinv_fmt,
      rate_inv, rate_inv_fmt, postfix, unit_divisor,
      remaining, remaining_s.
    Note that a trailing ": " is automatically removed after {desc}
    if the latter is empty.
initial  : int, optional
    The initial counter value. Useful when restarting a progress
    bar [default: 0].
position  : int, optional
    Specify the line offset to print this bar (starting from 0)
    Automatic if unspecified.
    Useful to manage multiple bars at once (eg, from threads).
postfix  : dict or *, optional
    Specify additional stats to display at the end of the bar.
    Calls `set_postfix(**postfix)` if possible (dict).
unit_divisor  : float, optional
    [default: 1000], ignored unless `unit_scale` is True.
write_bytes  : bool, optional
    If (default: None) and `file` is unspecified,
    bytes will be written in Python 2. If `True` will also write
    bytes. In all other cases will default to unicode.
lock_args  : tuple, optional
    Passed to `refresh` for intermediate output
    (initialisation, iterating, and updating).
gui  : bool, optional
    WARNING: internal parameter - do not use.
    Use tqdm.gui.tqdm(...) instead. If set, will attempt to use
    matplotlib animations for a graphical output [default: False].
Returns
-------
out  : decorated iterator.
```
- public interface: (SOME SUBSET ONLY)
  - `__del__`: calls `close()`
  - `__iter__`:
  - `__len__`:
  - `clear`: clears current bar display
  - `close`: cleanup and (if leave=False)close the progressbar
  - `update`:
- private but seems interesting: run **`python3 -c "from tqdm import tqdm; print(dir(tqdm))"`** to get full list
  - [`display`](https://github.com/tqdm/tqdm/blob/69179d8bf877aa8df49324cd59ae44dcc1422fce/tqdm/std.py#L1403): displays msg by sth
  - [`reflesh`](https://github.com/tqdm/tqdm/blob/69179d8bf877aa8df49324cd59ae44dcc1422fce/tqdm/std.py#L1275): force refresh the display of this bar
  - [`reset`](https://github.com/tqdm/tqdm/blob/69179d8bf877aa8df49324cd59ae44dcc1422fce/tqdm/std.py#L1308): reset to 0 iterations for repeated use
  - `unpause`
  - `update`:manually update the progress bar, useful for streams
  - `write`