1. The authors of the VESC node have decided to define messages in their own package (unlike in the tutorials where the new message was created as part of package beginner_tutorials.) By inspecting the contents of this repo, can you tell what is the name of the package for the messages?

The name of the package which handles messages for the VESC node is vesc_msgs.


2. There are two types of messages in this package. What are they? Is there a relation between them?

The two types of messages are VescState.msg and VescStateStamped.msg. The VescState message contains all the actual data from the ESC. The VescStateStamped message contains a Header entry which gives a timestamp and a VescState type entry which contains the data itself.. This means that the VescStateStamped contains the VescState message with the addition of a timestamp. 


3. By examining the code in vesc_driver/src/vesc_driver.cpp, can you tell what is the topic to which the VESC messages, of type VescStateStamped, are published (i.e., advertized)?

Line 44 of vesc_driver.cpp refers advertises messages of type vesc_msgs::VescStateStamped to the topic sensors/core.
