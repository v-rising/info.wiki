Type: ProjectM.Network.NetworkSnapshotData:
	Base Class: 
		System.Object

	Interfaces:

	Field: SnapshotType
		Type: ProjectM.Network.NetworkSnapshotType
		Offset in Defining Type: 0x10
		Has Default: False

	Field: ComponentTypes
		Type: System.Type[]
		Offset in Defining Type: 0x18
		Has Default: False

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0386B2B0
		Ram Offset 0x18386c4b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: snapshotType
			Type: ProjectM.Network.NetworkSnapshotType
			Default Value: 
		Parameter 1:
			Name: componentTypes
			Type: System.Type[]
			Default Value: 