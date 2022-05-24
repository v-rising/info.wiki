Type: ProjectM.Behaviours.DelayUntilDamageTakenShared:
	Base Class: 
		System.Object

	Interfaces:

	Method: Initialize:
		Accessibility: Public
		Return Type: ProjectM.Behaviours.BehaviourTreeResult
		File Offset 0x02837A60
		Ram Offset 0x182838c60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: context
			Type: ProjectM.Behaviours.BehaviourTreeExpansionContext
			Default Value: 
		Parameter 1:
			Name: jobData
			Type: ProjectM.Behaviours.BehaviourTreeJobData
			Default Value: 
		Parameter 2:
			Name: healthLossThreshold
			Type: System.Single
			Default Value: 
		Parameter 3:
			Name: healthThresholdRegister
			Type: ProjectM.Behaviours.PrivateField`1<System.Single>
			Default Value: 
	Method: CheckIfBelowThreshold:
		Accessibility: Public
		Return Type: ProjectM.Behaviours.BehaviourTreeResult
		File Offset 0x028379C0
		Ram Offset 0x182838bc0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: context
			Type: ProjectM.Behaviours.BehaviourTreeExpansionContext
			Default Value: 
		Parameter 1:
			Name: jobData
			Type: ProjectM.Behaviours.BehaviourTreeJobData
			Default Value: 
		Parameter 2:
			Name: healthThresholdRegister
			Type: ProjectM.Behaviours.PrivateField`1<System.Single>
			Default Value: 