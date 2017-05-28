# Egress TCP/IP addresses 

The buildraditor.org service can **lock down the viewing of radiators down to specific TCP/IP addresses**. Those are the 
[egress](https://en.wikipedia.org/wiki/Egress_filtering) IP addresses for your company. 

If you are 
mounting your SmartTV or FireStick in the guest Wi-Fi network, you will to first work out what the egress IP addresses that network uses. Google for 'what is my ip address' on each TV. You'll also need to know the the egress IP addresses of the 
nodes in the CI infrastructure that would update builds and steps. The radiator, [on creation](Creating-a-radiator), will be locked to those IP addresses.  Assuming you specified them. 

You can't change the egress IP addresses after the creation of the radiator - just create a new radiator.