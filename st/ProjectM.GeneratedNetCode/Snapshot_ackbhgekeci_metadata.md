Type: ProjectM.Network.Snapshot_ackbhgekeci:
	Base Class: 
		System.ValueType

	Interfaces:

	Field: StaticTransformCompatible_NonStaticTransform_Height
		Type: System.Single
		Offset in Defining Type: 0x0
		Has Default: False

	Static Field: ComponentDataSize_StaticTransformCompatible
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 30

	Static Field: ComponentDataStartOffset_StaticTransformCompatible
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 0

	Static Field: FrameChangedIndex_TileModel_DisabledTileTypes
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 7

	Static Field: FrameChangedIndex_StaticTransformCompatible_UseStaticTransform
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 6

	Static Field: FrameChangedIndex_StaticTransformCompatible_StaticTransform
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 5

	Static Field: FrameChangedIndex_StaticTransformCompatible_NonStaticTransform_Rotation
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 4

	Static Field: FrameChangedIndex_StaticTransformCompatible_NonStaticTransform_Pos
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 3

	Static Field: FrameChangedIndex_StaticTransformCompatible_NonStaticTransform_Height
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 2

	Static Field: FrameChangedIndex_TileModel
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: FrameChangedIndex_StaticTransformCompatible
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 0

	Static Field: ComponentDataStartOffset_TileModel
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 30

	Static Field: FrameChangedFields_TileModel_Count
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: FrameChangedFields_StaticTransformCompatible_Count
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 5

	Static Field: FrameChangedFields_StaticTransformCompatible_Start
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 2

	Static Field: FrameChanged_ComponentCount
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 2

	Static Field: FrameChanged_IndexCount
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 8

	Static Field: CodeGen_EstimatedSnapshotSize
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 32

	Static Field: FrameChangedFields_TileModel_Start
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 7

	Static Field: ComponentDataSize_TileModel
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Field: StaticTransformCompatible_NonStaticTransform_Pos
		Type: Unity.Mathematics.float2
		Offset in Defining Type: 0x4
		Has Default: False

	Field: StaticTransformCompatible_NonStaticTransform_Rotation
		Type: ProjectM.Tiles.TileRotation
		Offset in Defining Type: 0xC
		Has Default: False

	Field: StaticTransformCompatible_StaticTransform
		Type: ProjectM.StaticTransformIndex
		Offset in Defining Type: 0xD
		Has Default: False

	Field: StaticTransformCompatible_UseStaticTransform
		Type: System.Boolean
		Offset in Defining Type: 0x1D
		Has Default: False

	Field: TileModel_DisabledTileTypes
		Type: ProjectM.TileType
		Offset in Defining Type: 0x1E
		Has Default: False

	Method: SerializeSnapshot:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0377AE10
		Ram Offset 0x18377ba10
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
		File Offset 0x0377AC00
		Ram Offset 0x18377b800
		Virtual Method Slot: 65535

		Parameter 0:
			Name: netBuffer
			Type: Stunlock.Network.NetBufferIn
			Default Value: 
		Parameter 1:
			Name: data
			Type: ProjectM.Network.DeserializeEntityParams
			Default Value: 