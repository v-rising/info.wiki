Type: ProjectM.Network.Snapshot_iicekghif:
	Base Class: 
		System.ValueType

	Interfaces:

	Field: Rotation_Value
		Type: Unity.Mathematics.quaternion
		Offset in Defining Type: 0x0
		Has Default: False

	Static Field: ComponentDataSize_TileModel
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: ComponentDataStartOffset_TileModel
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 24

	Static Field: ComponentDataSize_Team
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 8

	Static Field: ComponentDataStartOffset_Team
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 16

	Static Field: ComponentDataSize_Rotation
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 16

	Static Field: ComponentDataStartOffset_Rotation
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 0

	Static Field: FrameChangedIndex_Translation_Value
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 7

	Static Field: FrameChangedIndex_TileModel_DisabledTileTypes
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 6

	Static Field: FrameChangedIndex_Team_Value
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 5

	Static Field: FrameChangedIndex_Rotation_Value
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 4

	Static Field: FrameChangedIndex_Translation
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 3

	Static Field: FrameChangedIndex_TileModel
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 2

	Static Field: FrameChangedIndex_Team
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: ComponentDataStartOffset_Translation
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 25

	Static Field: FrameChangedIndex_Rotation
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 0

	Static Field: FrameChangedFields_Translation_Start
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 7

	Static Field: FrameChangedFields_TileModel_Count
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: FrameChangedFields_TileModel_Start
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 6

	Static Field: FrameChangedFields_Team_Count
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: FrameChangedFields_Team_Start
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 5

	Static Field: FrameChangedFields_Rotation_Count
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: FrameChangedFields_Rotation_Start
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 4

	Static Field: FrameChanged_ComponentCount
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 4

	Static Field: FrameChanged_IndexCount
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 8

	Static Field: CodeGen_EstimatedSnapshotSize
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 40

	Static Field: FrameChangedFields_Translation_Count
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: ComponentDataSize_Translation
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 12

	Field: Team_Value
		Type: ProjectM.Network.NetworkId
		Offset in Defining Type: 0x10
		Has Default: False

	Field: TileModel_DisabledTileTypes
		Type: ProjectM.TileType
		Offset in Defining Type: 0x18
		Has Default: False

	Field: Translation_Value
		Type: Unity.Mathematics.float3
		Offset in Defining Type: 0x19
		Has Default: False

	Method: SerializeSnapshot:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03C94340
		Ram Offset 0x183c95540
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
		File Offset 0x03C94100
		Ram Offset 0x183c95300
		Virtual Method Slot: 65535

		Parameter 0:
			Name: netBuffer
			Type: Stunlock.Network.NetBufferIn
			Default Value: 
		Parameter 1:
			Name: data
			Type: ProjectM.Network.DeserializeEntityParams
			Default Value: 