# All topics that the base station receives from the pod:

> [!IMPORTANT]
> We will switch to CBOR so the data in the information is column tentative.
> This is currently derived from the code.

|Topic|payload|
|-|-|
|"hyped/:podId/state"|A string describing a state from the state machine. TODO: change it to numbers|
|"hyped/:podId/log"|logs. TODO: this right now sends raw strings; need to change to defmt logs|
|"hyped/:podId/warnings"|warnings. TODO: this right now sends raw strings; need to change to defmt logs|
|"hyped/:podId/warnings"|errors. TODO: we need to decide on an actual schema of errors|
|"hyped/:podId/control-status"|"{{\"canSetupMotor\":{can_setup_motor},\"canPrecharge\":{can_precharge},\"canReadyForPropulsion\":{can_ready_for_propulsion},\"canAccelerate\":{can_accelerate}}}", TODO: this needs to be changed to CBOR|
|"hyped/:podId/heartbeat"|nothing|
|"hyped/:podId/measurement/:measurement_id"|A number. TODO: CBOR. This one also needs some big refactoring, for now, assume this|

# All topics that the base station sends to the pod:

|Topic|payload|
|-|-|
|"hyped/:podId/heartbeat"|nothing|
|"hyped/the_podigal_son/controls"|operator command. TODO: this is a string.. need to change for magic number|