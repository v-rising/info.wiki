Type: ProjectM.Behaviours.RepeaterAuthoring:
	Base Class: 
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring

	Interfaces:

	Field: Policy
		Type: ProjectM.Behaviours.RepeaterPolicy
		Offset in Defining Type: 0x20
		Has Default: False

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00B6AB00
		Ram Offset 0x180b6b700
		Virtual Method Slot: 65535

		Parameter 0:
			Name: policy
			Type: ProjectM.Behaviours.RepeaterPolicy
			Default Value: 
		Parameter 1:
			Name: children
			Type: ProjectM.Behaviours.BehaviourTreeNodeAuthoring[]
			Default Value: 
	Method: Serialize:
		Accessibility: Public
		Return Type: System.Byte[]
		File Offset 0x00CFB690
		Ram Offset 0x180cfc290
		Virtual Method Slot: 4

		Parameter 0:
			Name: blackboardBuilder
			Type: Stunlock.Sequencer.BlackboardBuilder
			Default Value: 
	Method: get_NodeType:
		Accessibility: Public
		Return Type: ProjectM.Behaviours.BehaviourTreeNodeType
		File Offset 0x000CA5B0
		Ram Offset 0x1800cb1b0
		Virtual Method Slot: 5
