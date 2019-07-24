Welcome to the cta-lstchain wiki!



## cta-lstchain branches workflow

![lstchain-branches-workflow.png](lstchain-branches-workflow.png)

- lstchain master is based on a fixed ctapipe release (e.g. v0.7)

    - Ensures a stable environement for the development (and debugging) of lstchain

- lstchain ctapipe_master branch follows ctapipe master changes

    - Make sure that lstchain do not diverge too much from ctapipe

    - Develop features based on new features developed in ctapipe

- Possible intermediate merging of lstchain master into lstchain ctapipe_master to ensure compatibilities of the new features with current (and thus next release) of ctapipe
