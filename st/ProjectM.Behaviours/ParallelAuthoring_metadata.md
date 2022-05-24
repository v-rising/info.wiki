Type: ProjectM.Behaviours.ParallelAuthoring:
	Base Class: 
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring

	Interfaces:

	Field: SuccessPolicy
		Type: ProjectM.Behaviours.ParallelPolicy
		Offset in Defining Type: 0x20
		Has Default: False

	Field: FailPolicy
		Type: ProjectM.Behaviours.ParallelPolicy
		Offset in Defining Type: 0x24
		Has Default: False

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00CF4F10
		Ram Offset 0x180cf5b10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: successPolicy
			Type: ProjectM.Behaviours.ParallelPolicy
			Default Value: 
		Parameter 1:
			Name: failPolicy
			Type: ProjectM.Behaviours.ParallelPolicy
			Default Value: 
		Parameter 2:
			Name: children
			Type: ProjectM.Behaviours.BehaviourTreeNodeAuthoring[]
			Default Value: 
	Method: Serialize:
		Accessibility: Public
		Return Type: System.Byte[]
		File Offset 0x00CF4DC0
		Ram Offset 0x180cf59c0
		Virtual Method Slot: 4

		Parameter 0:
			Name: blackboardBuilder
			Type: Stunlock.Sequencer.BlackboardBuilder
			Default Value: 
	Method: get_NodeType:
		Accessibility: Public
		Return Type: ProjectM.Behaviours.BehaviourTreeNodeType
		File Offset 0x0023D740
		Ram Offset 0x18023e340
		Virtual Method Slot: 5
