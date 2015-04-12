
# Goal : build a shell. What is neccessary ?
* MMU
* Scheduler
* IO : communicate through a port ?
  * Pb : a keyboard is really complicated.
  * Just one button plus one led would be really easier. Morse code ?
* Filesystem
  * A real device is too complicated.
  * Virtual filesystem in RAM.
* Syscalls
  * Exit
  * Fork
  * Exec
  * Sbrk
  * Read/Write