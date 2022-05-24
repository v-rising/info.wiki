Type: ProjectM.InitialUnlockedProgressionEvent:
	Base Class: 
		System.ValueType

	Interfaces:
		ProjectM.Network.INetworkEventData
		Unity.Entities.IComponentData

	Nested Types:
		ProjectM.InitialUnlockedProgressionEvent/<Data>e__FixedBuffer

	Static Field: MAX_UNLOCKED_PROGRESSION
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 512

	Field: DataLength
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: False

	Static Field: MAX_DATA_LENGTH_BYTES
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 2050

	Field: Data
		Type: ProjectM.InitialUnlockedProgressionEvent/<Data>e__FixedBuffer
		Offset in Defining Type: 0x4
		Has Default: False

	Method: CreateEvent:
		Accessibility: Public
		Return Type: ProjectM.InitialUnlockedProgressionEvent
		File Offset 0x02960F20
		Ram Offset 0x182962120
		Virtual Method Slot: 65535

		Parameter 0:
			Name: unlockedProgression
			Type: Unity.Entities.DynamicBuffer`1<ProjectM.UnlockedProgressionElement>
			Default Value: 
	Method: ReadEvent:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02961310
		Ram Offset 0x182962510
		Virtual Method Slot: 65535

		Parameter 0:
			Name: initialUnlockedProgressionEvent
			Type: ProjectM.InitialUnlockedProgressionEvent
			Default Value: 
		Parameter 1:
			Name: unlockedProgression
			Type: Unity.Entities.DynamicBuffer`1<ProjectM.UnlockedProgressionElement>
			Default Value: 
	Method: Serialize:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02961510
		Ram Offset 0x182962710
		Virtual Method Slot: 4

		Parameter 0:
			Name: netBuffer
			Type: Stunlock.Network.NetBufferOut
			Default Value: 
	Method: Deserialize:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x029612A0
		Ram Offset 0x1829624a0
		Virtual Method Slot: 5

		Parameter 0:
			Name: netBuffer
			Type: Stunlock.Network.NetBufferIn
			Default Value: 