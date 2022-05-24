Type: ProjectM.Network.Snapshot_idjfhgckc:
	Base Class: 
		System.ValueType

	Interfaces:

	Field: ScrollingCombatTextMessage_BloodQuality
		Type: System.Single
		Offset in Defining Type: 0x0
		Has Default: False

	Static Field: FrameChangedIndex_ScrollingCombatTextMessage_Value
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 9

	Static Field: FrameChangedIndex_ScrollingCombatTextMessage_Type
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 8

	Static Field: FrameChangedIndex_ScrollingCombatTextMessage_Target
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 7

	Static Field: FrameChangedIndex_ScrollingCombatTextMessage_SourceObjectType
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 6

	Static Field: FrameChangedIndex_ScrollingCombatTextMessage_Source
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 5

	Static Field: FrameChangedIndex_ScrollingCombatTextMessage_Position
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 4

	Static Field: FrameChangedIndex_ScrollingCombatTextMessage_OverrideLocalizedText
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 3

	Static Field: FrameChangedIndex_ScrollingCombatTextMessage_OverrideColor
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 2

	Static Field: FrameChangedIndex_ScrollingCombatTextMessage_BloodQuality
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: FrameChangedIndex_ScrollingCombatTextMessage
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 0

	Static Field: FrameChangedFields_ScrollingCombatTextMessage_Count
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 9

	Static Field: FrameChangedFields_ScrollingCombatTextMessage_Start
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
		Default Value: 10

	Static Field: CodeGen_EstimatedSnapshotSize
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 76

	Static Field: ComponentDataStartOffset_ScrollingCombatTextMessage
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 0

	Static Field: ComponentDataSize_ScrollingCombatTextMessage
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 72

	Field: ScrollingCombatTextMessage_OverrideColor
		Type: Unity.Mathematics.float3
		Offset in Defining Type: 0x4
		Has Default: False

	Field: ScrollingCombatTextMessage_OverrideLocalizedText
		Type: System.Guid
		Offset in Defining Type: 0x10
		Has Default: False

	Field: ScrollingCombatTextMessage_Position
		Type: Unity.Mathematics.float3
		Offset in Defining Type: 0x20
		Has Default: False

	Field: ScrollingCombatTextMessage_Source
		Type: ProjectM.Network.NetworkId
		Offset in Defining Type: 0x2C
		Has Default: False

	Field: ScrollingCombatTextMessage_SourceObjectType
		Type: ProjectM.PrefabGUID
		Offset in Defining Type: 0x34
		Has Default: False

	Field: ScrollingCombatTextMessage_Target
		Type: ProjectM.Network.NetworkId
		Offset in Defining Type: 0x38
		Has Default: False

	Field: ScrollingCombatTextMessage_Type
		Type: ProjectM.PrefabGUID
		Offset in Defining Type: 0x40
		Has Default: False

	Field: ScrollingCombatTextMessage_Value
		Type: System.Single
		Offset in Defining Type: 0x44
		Has Default: False

	Method: SerializeSnapshot:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03C8FC20
		Ram Offset 0x183c90e20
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
		File Offset 0x03C8F8A0
		Ram Offset 0x183c90aa0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: netBuffer
			Type: Stunlock.Network.NetBufferIn
			Default Value: 
		Parameter 1:
			Name: data
			Type: ProjectM.Network.DeserializeEntityParams
			Default Value: 