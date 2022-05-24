Type: ProjectM.Network.Snapshot_acbiddcjjid:
	Base Class: 
		System.ValueType

	Interfaces:

	Field: LifeTime_Duration
		Type: System.Single
		Offset in Defining Type: 0x0
		Has Default: False

	Static Field: ComponentDataSize_SpawnSequenceForEntity
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 25

	Static Field: ComponentDataStartOffset_SpawnSequenceForEntity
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

	Static Field: FrameChangedIndex_SpellMovement_TargetPosition
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 10

	Static Field: FrameChangedIndex_SpellMovement_StartPosition
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 9

	Static Field: FrameChangedIndex_SpawnSequenceForEntity_Target
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 8

	Static Field: FrameChangedIndex_SpawnSequenceForEntity_SequenceGuid
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 7

	Static Field: FrameChangedIndex_SpawnSequenceForEntity_SecondaryTarget
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 6

	Static Field: FrameChangedIndex_SpawnSequenceForEntity_Scale
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 5

	Static Field: FrameChangedIndex_SpawnSequenceForEntity_PlayOnSelf
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 4

	Static Field: FrameChangedIndex_LifeTime_Duration
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 3

	Static Field: FrameChangedIndex_SpellMovement
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 2

	Static Field: FrameChangedIndex_SpawnSequenceForEntity
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: FrameChangedIndex_LifeTime
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 0

	Static Field: FrameChangedFields_SpellMovement_Count
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 2

	Static Field: FrameChangedFields_SpellMovement_Start
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 9

	Static Field: ComponentDataStartOffset_SpellMovement
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 29

	Static Field: CodeGen_EstimatedSnapshotSize
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 56

	Static Field: FrameChanged_IndexCount
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 11

	Static Field: FrameChanged_ComponentCount
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 3

	Static Field: ComponentDataSize_SpellMovement
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 24

	Static Field: FrameChangedFields_LifeTime_Count
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: FrameChangedFields_SpawnSequenceForEntity_Start
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 4

	Static Field: FrameChangedFields_SpawnSequenceForEntity_Count
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 5

	Static Field: FrameChangedFields_LifeTime_Start
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 3

	Field: SpawnSequenceForEntity_PlayOnSelf
		Type: System.Boolean
		Offset in Defining Type: 0x4
		Has Default: False

	Field: SpawnSequenceForEntity_Scale
		Type: System.Single
		Offset in Defining Type: 0x5
		Has Default: False

	Field: SpawnSequenceForEntity_SecondaryTarget
		Type: ProjectM.Network.NetworkId
		Offset in Defining Type: 0x9
		Has Default: False

	Field: SpawnSequenceForEntity_SequenceGuid
		Type: ProjectM.SequenceGUID
		Offset in Defining Type: 0x11
		Has Default: False

	Field: SpawnSequenceForEntity_Target
		Type: ProjectM.Network.NetworkId
		Offset in Defining Type: 0x15
		Has Default: False

	Field: SpellMovement_StartPosition
		Type: Unity.Mathematics.float3
		Offset in Defining Type: 0x1D
		Has Default: False

	Field: SpellMovement_TargetPosition
		Type: Unity.Mathematics.float3
		Offset in Defining Type: 0x29
		Has Default: False

	Method: SerializeSnapshot:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x036A4960
		Ram Offset 0x1836a5b60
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
		File Offset 0x036A4620
		Ram Offset 0x1836a5820
		Virtual Method Slot: 65535

		Parameter 0:
			Name: netBuffer
			Type: Stunlock.Network.NetBufferIn
			Default Value: 
		Parameter 1:
			Name: data
			Type: ProjectM.Network.DeserializeEntityParams
			Default Value: 