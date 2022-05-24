Type: ProjectM.Behaviours.BehaviourTreeExpansionContext:
	Base Class: 
		System.ValueType

	Interfaces:

	Field: JobIndex
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: False

	Field: Subject
		Type: Unity.Entities.Entity
		Offset in Defining Type: 0x4
		Has Default: False

	Field: TreeInstance
		Type: ProjectM.Behaviours.BehaviourTreeInstance
		Offset in Defining Type: 0xC
		Has Default: False

	Field: _Blackboard
		Type: Stunlock.Sequencer.Blackboard
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _BlackboardBuffer
		Type: Unity.Entities.DynamicBuffer`1<Stunlock.Sequencer.BlackboardElement>
		Offset in Defining Type: 0x20
		Has Default: False

	Field: AbortedNodes
		Type: Unity.Collections.NativeHashSet`1<System.UInt16>
		Offset in Defining Type: 0x30
		Has Default: False

	Field: RunningNodesForSubject
		Type: Unity.Entities.DynamicBuffer`1<ProjectM.Behaviours.BehaviourTreeNodeInstanceElement>
		Offset in Defining Type: 0x40
		Has Default: False

	Method: GetBlackboardBuffer:
		Accessibility: Public
		Return Type: Unity.Entities.DynamicBuffer`1<Stunlock.Sequencer.BlackboardElement>
		File Offset 0x00EA9F70
		Ram Offset 0x180eaab70
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00EAA020
		Ram Offset 0x180eaac20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: blackboardBuffer
			Type: Unity.Entities.DynamicBuffer`1<Stunlock.Sequencer.BlackboardElement>
			Default Value: 
		Parameter 1:
			Name: subject
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 2:
			Name: treeInstance
			Type: ProjectM.Behaviours.BehaviourTreeInstance
			Default Value: 
		Parameter 3:
			Name: runningNodesForSubject
			Type: Unity.Entities.DynamicBuffer`1<ProjectM.Behaviours.BehaviourTreeNodeInstanceElement>
			Default Value: 
		Parameter 4:
			Name: jobIndex
			Type: System.Int32
			Default Value: 
	Method: SetAborted:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00EA9FD0
		Ram Offset 0x180eaabd0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: nodeIndex
			Type: System.UInt16
			Default Value: 
	Method: IsAborted:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00EA9F80
		Ram Offset 0x180eaab80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: nodeIndex
			Type: System.UInt16
			Default Value: 
	Method: WriteToBlackboard:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00773730
		Ram Offset 0x180774330
		Virtual Method Slot: 65535

		Parameter 0:
			Name: registerIndex
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: value
			Type: T
			Default Value: 
	Method: ReadFromBlackboard:
		Accessibility: Public
		Return Type: T
		File Offset 0x007735C0
		Ram Offset 0x1807741c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: registerIndex
			Type: System.Int32
			Default Value: 
	Method: WriteToBlackboard:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x007736A0
		Ram Offset 0x1807742a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: register
			Type: ProjectM.Behaviours.PrivateField`1<T>
			Default Value: 
		Parameter 1:
			Name: value
			Type: T
			Default Value: 
	Method: WriteToBlackboard:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x007736A0
		Ram Offset 0x1807742a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: register
			Type: ProjectM.Behaviours.SharedField`1<T>
			Default Value: 
		Parameter 1:
			Name: value
			Type: T
			Default Value: 
	Method: WriteToBlackboard:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00773700
		Ram Offset 0x180774300
		Virtual Method Slot: 65535

		Parameter 0:
			Name: register
			Type: ProjectM.Behaviours.OptionalSharedField`1<T>
			Default Value: 
		Parameter 1:
			Name: value
			Type: T
			Default Value: 
	Method: ReadFromBlackboard:
		Accessibility: Public
		Return Type: T
		File Offset 0x007735C0
		Ram Offset 0x1807741c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: register
			Type: ProjectM.Behaviours.PrivateField`1<T>
			Default Value: 
	Method: ReadFromBlackboard:
		Accessibility: Public
		Return Type: T
		File Offset 0x007735C0
		Ram Offset 0x1807741c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: register
			Type: ProjectM.Behaviours.SharedField`1<T>
			Default Value: 
	Method: ReadFromBlackboard:
		Accessibility: Public
		Return Type: T
		File Offset 0x007735E0
		Ram Offset 0x1807741e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: register
			Type: ProjectM.Behaviours.OptionalSharedField`1<T>
			Default Value: 