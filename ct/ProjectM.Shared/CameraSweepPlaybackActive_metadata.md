Type: ProjectM.CameraSweepPlaybackActive:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Entities.IComponentData
		Unity.Entities.ISingletonData

	Field: LoopPlayback
		Type: System.Boolean
		Offset in Defining Type: 0x0
		Has Default: False

	Field: ElapsedOnPlaybackStart
		Type: System.Double
		Offset in Defining Type: 0x8
		Has Default: False

	Field: SyncToReplay
		Type: System.Boolean
		Offset in Defining Type: 0x10
		Has Default: False

	Field: CurrentFrameData
		Type: ProjectM.RecordedCameraFrame
		Offset in Defining Type: 0x18
		Has Default: False

	Method: Serialize:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x027B7EB0
		Ram Offset 0x1827b90b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: writer
			Type: System.IO.BinaryWriter
			Default Value: 
		Parameter 1:
			Name: data
			Type: ProjectM.CameraSweepPlaybackActive
			Default Value: 
	Method: Deserialize:
		Accessibility: Public
		Return Type: ProjectM.CameraSweepPlaybackActive
		File Offset 0x027B7DA0
		Ram Offset 0x1827b8fa0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: reader
			Type: System.IO.BinaryReader
			Default Value: 