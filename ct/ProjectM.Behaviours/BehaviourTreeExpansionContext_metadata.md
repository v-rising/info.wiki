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
		File Offset 0x0109A1C0
		Ram Offset 0x18109b3c0
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02693890
		Ram Offset 0x182694a90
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
		File Offset 0x02693840
		Ram Offset 0x182694a40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: nodeIndex
			Type: System.UInt16
			Default Value: 
	Method: IsAborted:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x026937F0
		Ram Offset 0x1826949f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: nodeIndex
			Type: System.UInt16
			Default Value: 
	Method: WriteToBlackboard:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01C6F4C0
		Ram Offset 0x181c706c0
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
		File Offset 0x01C6F350
		Ram Offset 0x181c70550
		Virtual Method Slot: 65535

		Parameter 0:
			Name: registerIndex
			Type: System.Int32
			Default Value: 
	Method: WriteToBlackboard:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01C6F430
		Ram Offset 0x181c70630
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
		File Offset 0x01C6F430
		Ram Offset 0x181c70630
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
		File Offset 0x01C6F490
		Ram Offset 0x181c70690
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
		File Offset 0x01C6F350
		Ram Offset 0x181c70550
		Virtual Method Slot: 65535

		Parameter 0:
			Name: register
			Type: ProjectM.Behaviours.PrivateField`1<T>
			Default Value: 
	Method: ReadFromBlackboard:
		Accessibility: Public
		Return Type: T
		File Offset 0x01C6F350
		Ram Offset 0x181c70550
		Virtual Method Slot: 65535

		Parameter 0:
			Name: register
			Type: ProjectM.Behaviours.SharedField`1<T>
			Default Value: 
	Method: ReadFromBlackboard:
		Accessibility: Public
		Return Type: T
		File Offset 0x01C6F370
		Ram Offset 0x181c70570
		Virtual Method Slot: 65535

		Parameter 0:
			Name: register
			Type: ProjectM.Behaviours.OptionalSharedField`1<T>
			Default Value: 