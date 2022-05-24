Type: ProjectM.Network.Snapshot_gfkeekbkb:
	Base Class: 
		System.ValueType

	Interfaces:

	Field: CastleAreaConnection_CastleAreaIndex
		Type: System.Byte
		Offset in Defining Type: 0x0
		Has Default: False

	Static Field: FrameChangedIndex_CastleAreaConnection_FromChunk
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 5

	Static Field: FrameChangedIndex_CastleAreaConnection_ChunkId
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 4

	Static Field: FrameChangedIndex_CastleAreaConnection_CastleAreaParentTileModel
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 3

	Static Field: FrameChangedIndex_CastleAreaConnection_CastleAreaIndex
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 2

	Static Field: FrameChangedIndex_TeamAllies
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: FrameChangedIndex_CastleAreaConnection
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 0

	Static Field: ComponentDataStartOffset_CastleAreaConnection
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 0

	Static Field: FrameChangedFields_CastleAreaConnection_Count
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 4

	Static Field: FrameChanged_ComponentCount
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 2

	Static Field: FrameChanged_IndexCount
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 6

	Static Field: CodeGen_EstimatedSnapshotSize
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 24

	Static Field: FrameChangedFields_CastleAreaConnection_Start
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 2

	Static Field: ComponentDataSize_CastleAreaConnection
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 22

	Field: CastleAreaConnection_CastleAreaParentTileModel
		Type: ProjectM.Network.NetworkId
		Offset in Defining Type: 0x1
		Has Default: False

	Field: CastleAreaConnection_ChunkId
		Type: ProjectM.Terrain.ChunkSceneId
		Offset in Defining Type: 0x9
		Has Default: False

	Field: CastleAreaConnection_FromChunk
		Type: System.Boolean
		Offset in Defining Type: 0x15
		Has Default: False

	Method: SerializeSnapshot:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x036E9D00
		Ram Offset 0x1836ea900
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
		Parameter 3:
			Name: buffer_TeamAllies
			Type: Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_TeamAllies>
			Default Value: 
	Method: DeserializeSnapshot:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x036E9A30
		Ram Offset 0x1836ea630
		Virtual Method Slot: 65535

		Parameter 0:
			Name: netBuffer
			Type: Stunlock.Network.NetBufferIn
			Default Value: 
		Parameter 1:
			Name: data
			Type: ProjectM.Network.DeserializeEntityParams
			Default Value: 
		Parameter 2:
			Name: buffer_TeamAllies
			Type: Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_TeamAllies>
			Default Value: 