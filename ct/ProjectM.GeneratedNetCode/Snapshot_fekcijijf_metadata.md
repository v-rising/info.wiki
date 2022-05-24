Type: ProjectM.Network.Snapshot_fekcijijf:
	Base Class: 
		System.ValueType

	Interfaces:

	Field: AbilityGroupComboState_ComboIndex
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: False

	Static Field: ComponentDataSize_AbilityGroupState
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 16

	Static Field: ComponentDataStartOffset_AbilityGroupState
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 4

	Static Field: ComponentDataSize_AbilityGroupComboState
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 4

	Static Field: ComponentDataStartOffset_AbilityGroupComboState
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 0

	Static Field: FrameChangedIndex_EntityOwner_Owner
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 8

	Static Field: FrameChangedIndex_AbilityGroupState_SlotIndex
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 7

	Static Field: FrameChangedIndex_AbilityGroupState_GroupId
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 6

	Static Field: FrameChangedIndex_AbilityGroupState_Character
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 5

	Static Field: FrameChangedIndex_AbilityGroupComboState_ComboIndex
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 4

	Static Field: FrameChangedIndex_AbilityStateBuffer
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 3

	Static Field: FrameChangedIndex_EntityOwner
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 2

	Static Field: FrameChangedIndex_AbilityGroupState
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: ComponentDataStartOffset_EntityOwner
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 20

	Static Field: FrameChangedIndex_AbilityGroupComboState
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 0

	Static Field: FrameChangedFields_EntityOwner_Start
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 8

	Static Field: FrameChangedFields_AbilityGroupState_Count
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 3

	Static Field: FrameChangedFields_AbilityGroupState_Start
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 5

	Static Field: FrameChangedFields_AbilityGroupComboState_Count
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: FrameChangedFields_AbilityGroupComboState_Start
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
		Default Value: 9

	Static Field: CodeGen_EstimatedSnapshotSize
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 32

	Static Field: FrameChangedFields_EntityOwner_Count
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: ComponentDataSize_EntityOwner
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 8

	Field: AbilityGroupState_Character
		Type: ProjectM.Network.NetworkId
		Offset in Defining Type: 0x4
		Has Default: False

	Field: AbilityGroupState_GroupId
		Type: ProjectM.PrefabGUID
		Offset in Defining Type: 0xC
		Has Default: False

	Field: AbilityGroupState_SlotIndex
		Type: System.Int32
		Offset in Defining Type: 0x10
		Has Default: False

	Field: EntityOwner_Owner
		Type: ProjectM.Network.NetworkId
		Offset in Defining Type: 0x14
		Has Default: False

	Method: SerializeSnapshot:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04DB6E60
		Ram Offset 0x184db8060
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
		File Offset 0x04DB6B00
		Ram Offset 0x184db7d00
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