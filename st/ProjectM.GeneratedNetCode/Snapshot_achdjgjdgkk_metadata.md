Type: ProjectM.Network.Snapshot_achdjgjdgkk:
	Base Class: 
		System.ValueType

	Interfaces:

	Field: LifeTime_Duration
		Type: System.Single
		Offset in Defining Type: 0x0
		Has Default: False

	Static Field: ComponentDataSize_RotateOverTimeData
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 20

	Static Field: ComponentDataStartOffset_RotateOverTimeData
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 4

	Static Field: ComponentDataSize_LifeTime
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 4

	Static Field: ComponentDataStartOffset_LifeTime
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 0

	Static Field: FrameChangedIndex_Team_Value
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 6

	Static Field: FrameChangedIndex_RotateOverTimeData_RotationType
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 5

	Static Field: FrameChangedIndex_RotateOverTimeData_InitialRotation
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 4

	Static Field: FrameChangedIndex_LifeTime_Duration
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 3

	Static Field: FrameChangedIndex_Team
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 2

	Static Field: FrameChangedIndex_RotateOverTimeData
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: FrameChangedIndex_LifeTime
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 0

	Static Field: FrameChangedFields_Team_Count
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: FrameChangedFields_Team_Start
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 6

	Static Field: FrameChangedFields_RotateOverTimeData_Count
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 2

	Static Field: FrameChangedFields_RotateOverTimeData_Start
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 4

	Static Field: FrameChangedFields_LifeTime_Count
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: FrameChangedFields_LifeTime_Start
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 3

	Static Field: FrameChanged_ComponentCount
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 3

	Static Field: FrameChanged_IndexCount
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 7

	Static Field: CodeGen_EstimatedSnapshotSize
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 36

	Static Field: ComponentDataStartOffset_Team
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 24

	Static Field: ComponentDataSize_Team
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 8

	Field: RotateOverTimeData_InitialRotation
		Type: Unity.Mathematics.quaternion
		Offset in Defining Type: 0x4
		Has Default: False

	Field: RotateOverTimeData_RotationType
		Type: ProjectM.Gameplay.Scripting.RotationType
		Offset in Defining Type: 0x14
		Has Default: False

	Field: Team_Value
		Type: ProjectM.Network.NetworkId
		Offset in Defining Type: 0x18
		Has Default: False

	Method: SerializeSnapshot:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02FBE250
		Ram Offset 0x182fbee50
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
		File Offset 0x02FBE020
		Ram Offset 0x182fbec20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: netBuffer
			Type: Stunlock.Network.NetBufferIn
			Default Value: 
		Parameter 1:
			Name: data
			Type: ProjectM.Network.DeserializeEntityParams
			Default Value: 