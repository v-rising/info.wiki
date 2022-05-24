Type: ProjectM.Behaviours.BehaviourTreeDebugScrubBuffer:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Entities.IBufferElementData

	Field: SnapshotType
		Type: ProjectM.Behaviours.BehaviourSnapshotType
		Offset in Defining Type: 0x0
		Has Default: False

	Field: SnapshotId
		Type: System.Int32
		Offset in Defining Type: 0x4
		Has Default: False

	Field: ServerFrame
		Type: System.Int32
		Offset in Defining Type: 0x8
		Has Default: False

	Field: ExecutedNodeIndex
		Type: System.UInt16
		Offset in Defining Type: 0xC
		Has Default: False

	Field: ExecutionResult
		Type: System.Nullable`1<ProjectM.Behaviours.BehaviourTreeResult>
		Offset in Defining Type: 0x10
		Has Default: False

	Field: BlackboardSnapshotStartIndex
		Type: System.Int32
		Offset in Defining Type: 0x18
		Has Default: False

	Method: get_IsUsed:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00EA9F50
		Ram Offset 0x180eaab50
		Virtual Method Slot: 65535
