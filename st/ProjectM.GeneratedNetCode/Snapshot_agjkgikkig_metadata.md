Type: ProjectM.Network.Snapshot_agjkgikkig:
	Base Class: 
		System.ValueType

	Interfaces:

	Field: AbilityGroupState_Character
		Type: ProjectM.Network.NetworkId
		Offset in Defining Type: 0x0
		Has Default: False

	Static Field: FrameChangedIndex_PlaceTilemodelAbility
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 2

	Static Field: FrameChangedIndex_AbilityStateBuffer
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 3

	Static Field: FrameChangedIndex_AbilityGroupState_Character
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 4

	Static Field: FrameChangedIndex_AbilityGroupState_GroupId
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 5

	Static Field: FrameChangedIndex_AbilityGroupState_SlotIndex
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 6

	Static Field: FrameChangedIndex_EntityOwner_Owner
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 7

	Static Field: FrameChangedIndex_EntityOwner
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: FrameChangedIndex_PlaceTilemodelAbility_PrefabGuid
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 8

	Static Field: FrameChangedIndex_PlaceTilemodelAbility_SpawnTranslation
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 10

	Static Field: FrameChangedIndex_PlaceTilemodelAbility_TransformedTileModel
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 11

	Static Field: ComponentDataStartOffset_AbilityGroupState
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 0

	Static Field: ComponentDataSize_AbilityGroupState
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 16

	Static Field: ComponentDataStartOffset_EntityOwner
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 16

	Static Field: ComponentDataSize_EntityOwner
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 8

	Static Field: FrameChangedIndex_PlaceTilemodelAbility_SpawnTileRotation
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 9

	Static Field: ComponentDataStartOffset_PlaceTilemodelAbility
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 24

	Static Field: FrameChangedIndex_AbilityGroupState
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 0

	Static Field: FrameChangedFields_PlaceTilemodelAbility_Start
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 8

	Static Field: FrameChangedFields_PlaceTilemodelAbility_Count
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 4

	Static Field: CodeGen_EstimatedSnapshotSize
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 52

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

	Static Field: ComponentDataSize_PlaceTilemodelAbility
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 25

	Static Field: FrameChangedFields_AbilityGroupState_Count
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 3

	Static Field: FrameChangedFields_EntityOwner_Start
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 7

	Static Field: FrameChangedFields_EntityOwner_Count
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: FrameChangedFields_AbilityGroupState_Start
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 4

	Field: AbilityGroupState_GroupId
		Type: ProjectM.PrefabGUID
		Offset in Defining Type: 0x8
		Has Default: False

	Field: AbilityGroupState_SlotIndex
		Type: System.Int32
		Offset in Defining Type: 0xC
		Has Default: False

	Field: EntityOwner_Owner
		Type: ProjectM.Network.NetworkId
		Offset in Defining Type: 0x10
		Has Default: False

	Field: PlaceTilemodelAbility_PrefabGuid
		Type: ProjectM.PrefabGUID
		Offset in Defining Type: 0x18
		Has Default: False

	Field: PlaceTilemodelAbility_SpawnTileRotation
		Type: ProjectM.Tiles.TileRotation
		Offset in Defining Type: 0x1C
		Has Default: False

	Field: PlaceTilemodelAbility_SpawnTranslation
		Type: Unity.Mathematics.float3
		Offset in Defining Type: 0x1D
		Has Default: False

	Field: PlaceTilemodelAbility_TransformedTileModel
		Type: ProjectM.Network.NetworkId
		Offset in Defining Type: 0x29
		Has Default: False

	Method: SerializeSnapshot:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x035CC850
		Ram Offset 0x1835cd450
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
			Name: buffer_AbilityStateBuffer
			Type: Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_AbilityStateBuffer>
			Default Value: 
	Method: DeserializeSnapshot:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x035CC430
		Ram Offset 0x1835cd030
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
			Name: buffer_AbilityStateBuffer
			Type: Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_AbilityStateBuffer>
			Default Value: 