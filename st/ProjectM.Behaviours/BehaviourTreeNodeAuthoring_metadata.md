Type: ProjectM.Behaviours.BehaviourTreeNodeAuthoring:
	Base Class: 
		System.Object

	Interfaces:

	Field: _Children
		Type: System.Collections.Generic.List`1<ProjectM.Behaviours.BehaviourTreeNodeAuthoring>
		Offset in Defining Type: 0x10
		Has Default: False

	Field: _ReferencedBlackboardFields
		Type: System.Collections.Generic.List`1<System.Int32>
		Offset in Defining Type: 0x18
		Has Default: False

	Method: get_ChildCount:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x00EAA890
		Ram Offset 0x180eab490
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00EAA790
		Ram Offset 0x180eab390
		Virtual Method Slot: 65535

		Parameter 0:
			Name: children
			Type: ProjectM.Behaviours.BehaviourTreeNodeAuthoring[]
			Default Value: 
	Method: AddChild:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00EAA130
		Ram Offset 0x180eaad30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: child
			Type: ProjectM.Behaviours.BehaviourTreeNodeAuthoring
			Default Value: 
	Method: Convert:
		Accessibility: Public
		Return Type: System.UInt16
		File Offset 0x00EAA190
		Ram Offset 0x180eaad90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: builder
			Type: ProjectM.Behaviours.BehaviourTreeBlobBuilder
			Default Value: 
		Parameter 1:
			Name: blackboardBuilder
			Type: Stunlock.Sequencer.BlackboardBuilder
			Default Value: 
		Parameter 2:
			Name: parentIndex
			Type: System.UInt16
			Default Value: 
	Method: RegisterReferencedField:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00773890
		Ram Offset 0x180774490
		Virtual Method Slot: 65535

		Parameter 0:
			Name: field
			Type: ProjectM.Behaviours.SharedField`1<T>
			Default Value: 
	Method: RegisterReferencedField:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00773950
		Ram Offset 0x180774550
		Virtual Method Slot: 65535

		Parameter 0:
			Name: field
			Type: ProjectM.Behaviours.OptionalSharedField`1<T>
			Default Value: 
	Method: RegisterReferencedField:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x007738F0
		Ram Offset 0x1807744f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: field
			Type: ProjectM.Behaviours.PrivateField`1<T>
			Default Value: 
	Method: Serialize:
		Accessibility: Public
		Return Type: System.Byte[]
		File Offset 0x00EAA750
		Ram Offset 0x180eab350
		Virtual Method Slot: 4

		Parameter 0:
			Name: blackboardBuilder
			Type: Stunlock.Sequencer.BlackboardBuilder
			Default Value: 
	Method: get_NodeType:
		Accessibility: Public
		Return Type: ProjectM.Behaviours.BehaviourTreeNodeType
		File Offset 0x00000000
		Ram Offset 0x00000000
		Virtual Method Slot: 5

	Method: NewGuid:
		Accessibility: Family
		Return Type: System.String
		File Offset 0x00EAA6E0
		Ram Offset 0x180eab2e0
		Virtual Method Slot: 65535
