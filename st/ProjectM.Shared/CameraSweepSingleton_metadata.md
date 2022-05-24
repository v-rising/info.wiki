Type: ProjectM.CameraSweepSingleton:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Entities.IComponentData
		Unity.Entities.ISingletonData

	Field: HasReplayTimeOnStart
		Type: System.Boolean
		Offset in Defining Type: 0x0
		Has Default: False

	Field: ReplayTimeOnStart
		Type: System.Double
		Offset in Defining Type: 0x8
		Has Default: False

	Method: Serialize:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00FBB850
		Ram Offset 0x180fbc450
		Virtual Method Slot: 65535

		Parameter 0:
			Name: writer
			Type: System.IO.BinaryWriter
			Default Value: 
		Parameter 1:
			Name: data
			Type: ProjectM.CameraSweepSingleton
			Default Value: 
	Method: Deserialize:
		Accessibility: Public
		Return Type: ProjectM.CameraSweepSingleton
		File Offset 0x00FBB7E0
		Ram Offset 0x180fbc3e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: reader
			Type: System.IO.BinaryReader
			Default Value: 