Type: ProjectM.Behaviours.BehaviourTreeDebugScrubData:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Entities.IComponentData

	Field: SnapshotIdTracker
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: False

	Field: SnapshotCount
		Type: System.Int32
		Offset in Defining Type: 0x4
		Has Default: False

	Field: BlackboardSize
		Type: System.Int32
		Offset in Defining Type: 0x8
		Has Default: False

	Method: GetSnapshotIndexForId:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x026937E0
		Ram Offset 0x1826949e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: snapshotId
			Type: System.Int32
			Default Value: 