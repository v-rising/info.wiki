Type: ProjectM.Behaviours.Print:
	Base Class: 
		System.ValueType

	Interfaces:
		ProjectM.Behaviours.IInitializableBehaviourTreeNode

	Field: Message
		Type: Unity.Collections.FixedString64
		Offset in Defining Type: 0x0
		Has Default: False

	Method: Log:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02465390
		Ram Offset 0x182466590
		Virtual Method Slot: 65535

		Parameter 0:
			Name: str
			Type: Unity.Collections.FixedString64
			Default Value: 
	Method: Initialize:
		Accessibility: Public
		Return Type: ProjectM.Behaviours.BehaviourTreeResult
		File Offset 0x024652F0
		Ram Offset 0x1824664f0
		Virtual Method Slot: 4

		Parameter 0:
			Name: context
			Type: ProjectM.Behaviours.BehaviourTreeExpansionContext
			Default Value: 
		Parameter 1:
			Name: jobData
			Type: ProjectM.Behaviours.BehaviourTreeJobData
			Default Value: 