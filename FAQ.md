# FAQ
Here we list some of the questions raised by students along with answers either given by students or the teachers

* Q: What is a subroutine?
* A: A subroutine is just a function, grouping code into a block, to be called from wherever the function is needed

* Q: How do you write an interrupt routine in AVR for timer overflow?
* A: Assuming that the timer have been set up properly and we are using timer1, it can be done like this:

    ISR(TIMER1_OVF_vect)
    {
        // handle the overflow here
    }