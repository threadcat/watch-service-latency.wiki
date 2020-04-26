### Notes
* Scripts configure gc to get it out of the way, not to optimize it. Gc overshadows actual time if intervene.
* There was no goal to write zero-gc code but get timing for analysis.

### Considerations
* WatchService combines events when frequency is high enough.