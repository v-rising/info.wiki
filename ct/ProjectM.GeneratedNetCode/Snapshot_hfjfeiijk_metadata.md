Type: ProjectM.Network.Snapshot_hfjfeiijk:
	Base Class: 
		System.ValueType

	Interfaces:

	Field: DayNightCycle_CastlePvPEnabled
		Type: System.Boolean
		Offset in Defining Type: 0x0
		Has Default: False

	Static Field: FrameChangedIndex_DayNightCycle_ServerTime
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 6

	Static Field: FrameChangedIndex_DayNightCycle_PlayerPvPEnabled
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 5

	Static Field: FrameChangedIndex_DayNightCycle_NextBloodMoonDay
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 4

	Static Field: FrameChangedIndex_DayNightCycle_DayDurationInSeconds
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 3

	Static Field: FrameChangedIndex_DayNightCycle_Cloudiness
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 2

	Static Field: FrameChangedIndex_DayNightCycle_CastlePvPEnabled
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: FrameChangedIndex_DayNightCycle
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 0

	Static Field: FrameChangedFields_DayNightCycle_Count
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 6

	Static Field: FrameChangedFields_DayNightCycle_Start
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: FrameChanged_ComponentCount
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: FrameChanged_IndexCount
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 7

	Static Field: CodeGen_EstimatedSnapshotSize
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 24

	Static Field: ComponentDataStartOffset_DayNightCycle
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 0

	Static Field: ComponentDataSize_DayNightCycle
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 22

	Field: DayNightCycle_Cloudiness
		Type: System.Single
		Offset in Defining Type: 0x1
		Has Default: False

	Field: DayNightCycle_DayDurationInSeconds
		Type: System.Single
		Offset in Defining Type: 0x5
		Has Default: False

	Field: DayNightCycle_NextBloodMoonDay
		Type: System.Int32
		Offset in Defining Type: 0x9
		Has Default: False

	Field: DayNightCycle_PlayerPvPEnabled
		Type: System.Boolean
		Offset in Defining Type: 0xD
		Has Default: False

	Field: DayNightCycle_ServerTime
		Type: System.Double
		Offset in Defining Type: 0xE
		Has Default: False

	Method: SerializeSnapshot:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03C87000
		Ram Offset 0x183c88200
		Virtual Method Slot: 65535

		Parameter 0:
			Name: netBuffer
			Type: Stunlock.Network.NetBufferOut
			Default Value: 
		Parameter 1:
			Name: frameChanged
			Type: Unity.Entities.DynamicBuffer`1<ProjectM.Network.SnapshotFrameChangedBuffer>
			Default Value: 
		Parameter 2:
			Name: data
			Type: ProjectM.Network.SerializeEntityParams
			Default Value: 
	Method: DeserializeSnapshot:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03C86E20
		Ram Offset 0x183c88020
		Virtual Method Slot: 65535

		Parameter 0:
			Name: netBuffer
			Type: Stunlock.Network.NetBufferIn
			Default Value: 
		Parameter 1:
			Name: data
			Type: ProjectM.Network.DeserializeEntityParams
			Default Value: 