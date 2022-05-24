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
		File Offset 0x00FBB6A0
		Ram Offset 0x180fbc2a0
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
		File Offset 0x00FBB590
		Ram Offset 0x180fbc190
		Virtual Method Slot: 65535

		Parameter 0:
			Name: reader
			Type: System.IO.BinaryReader
			Default Value: 