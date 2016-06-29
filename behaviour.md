#Behaviour#
The robots behaviour is derived from its state machine. This state machine encodes the state transition graph shown [here] (https://www.draw.io/?state=%7B%22ids%22:%5B%220B-BrrjpBrRmXVEE1ZHpDV1psQUk%22%5D,%22action%22:%22open%22,%22userId%22:%22106545499976099637756%22%7D#G0B-BrrjpBrRmXVEE1ZHpDV1psQUk). This file can also be found on the google Drive, under the name StateDiagram.html in the behaviour folder.
## NOTE: This is the simple behaviour model, a more advanced one is in progress ##

#Superstates#
Superstates implement superbehaviours. Interact and Navigating are abstract classes, because they don't implement any behaviour themselves, as can be seen in the state diagram. However, they can provide functions to their classes, allowing you to only have to declare this function one time for a group of subbehaviours.
Idle does not (yet) have any subbehaviours.

#Substates#
Substates implement concrete subbehaviours.
A number of states are implemented at the moment, more will be added. 
