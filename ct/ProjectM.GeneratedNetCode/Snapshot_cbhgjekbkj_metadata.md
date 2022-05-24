Type: ProjectM.Network.Snapshot_cbhgjekbkj:
	Base Class: 
		System.ValueType

	Interfaces:

	Field: EntityOwner_Owner
		Type: ProjectM.Network.NetworkId
		Offset in Defining Type: 0x0
		Has Default: False

	Static Field: FrameChangedIndex_SpawnSequenceForEntity
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 2

	Static Field: FrameChangedIndex_Team
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 3

	Static Field: FrameChangedIndex_EntityOwner_Owner
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 4

	Static Field: FrameChangedIndex_LifeTime_Duration
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 5

	Static Field: FrameChangedIndex_SpawnSequenceForEntity_PlayOnSelf
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 6

	Static Field: FrameChangedIndex_SpawnSequenceForEntity_Scale
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 7

	Static Field: FrameChangedIndex_SpawnSequenceForEntity_SecondaryTarget
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 8

	Static Field: FrameChangedIndex_LifeTime
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: FrameChangedIndex_SpawnSequenceForEntity_SequenceGuid
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 9

	Static Field: FrameChangedIndex_Team_Value
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 11

	Static Field: ComponentDataStartOffset_EntityOwner
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 0

	Static Field: ComponentDataSize_EntityOwner
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 8

	Static Field: ComponentDataStartOffset_LifeTime
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 8

	Static Field: ComponentDataSize_LifeTime
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 4

	Static Field: ComponentDataStartOffset_SpawnSequenceForEntity
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 12

	Static Field: ComponentDataSize_SpawnSequenceForEntity
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 25

	Static Field: FrameChangedIndex_SpawnSequenceForEntity_Target
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 10

	Static Field: ComponentDataStartOffset_Team
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 37

	Static Field: FrameChangedIndex_EntityOwner
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 0

	Static Field: FrameChangedFields_Team_Start
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 11

	Static Field: FrameChangedFields_Team_Count
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: FrameChanged_IndexCount
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 12

	Static Field: FrameChanged_ComponentCount
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 4

	Static Field: FrameChangedFields_EntityOwner_Start
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 4

	Static Field: CodeGen_EstimatedSnapshotSize
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 48

	Static Field: FrameChangedFields_LifeTime_Start
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 5

	Static Field: FrameChangedFields_LifeTime_Count
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: FrameChangedFields_SpawnSequenceForEntity_Start
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 6

	Static Field: FrameChangedFields_SpawnSequenceForEntity_Count
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 5

	Static Field: FrameChangedFields_EntityOwner_Count
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: ComponentDataSize_Team
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 8

	Field: LifeTime_Duration
		Type: System.Single
		Offset in Defining Type: 0x8
		Has Default: False

	Field: SpawnSequenceForEntity_PlayOnSelf
		Type: System.Boolean
		Offset in Defining Type: 0xC
		Has Default: False

	Field: SpawnSequenceForEntity_Scale
		Type: System.Single
		Offset in Defining Type: 0xD
		Has Default: False

	Field: SpawnSequenceForEntity_SecondaryTarget
		Type: ProjectM.Network.NetworkId
		Offset in Defining Type: 0x11
		Has Default: False

	Field: SpawnSequenceForEntity_SequenceGuid
		Type: ProjectM.SequenceGUID
		Offset in Defining Type: 0x19
		Has Default: False

	Field: SpawnSequenceForEntity_Target
		Type: ProjectM.Network.NetworkId
		Offset in Defining Type: 0x1D
		Has Default: False

	Field: Team_Value
		Type: ProjectM.Network.NetworkId
		Offset in Defining Type: 0x25
		Has Default: False

	Method: SerializeSnapshot:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04D110C0
		Ram Offset 0x184d122c0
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
		File Offset 0x04D10D40
		Ram Offset 0x184d11f40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: netBuffer
			Type: Stunlock.Network.NetBufferIn
			Default Value: 
		Parameter 1:
			Name: data
			Type: ProjectM.Network.DeserializeEntityParams
			Default Value: 