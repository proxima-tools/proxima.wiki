Every PROxIMA project follows the structure below.
* Root element: **ProximaModel**
  * **FTG** - 1 instance
  * **ProcessModel** - N instances, each using the same FTG
  * **ProcessesTree** - 1 instance, more of a list of processes, and a facility to create new processes
  * **ActivityTypingTable** and **ObjectTypingTable** - 1 instance, respectively