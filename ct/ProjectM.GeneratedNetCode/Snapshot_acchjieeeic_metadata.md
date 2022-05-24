Type: ProjectM.Network.Snapshot_acchjieeeic:
	Base Class: 
		System.ValueType

	Interfaces:

	Field: ClanTeam_ClanGuid
		Type: System.Guid
		Offset in Defining Type: 0x0
		Has Default: False

	Static Field: FrameChangedIndex_ClanTeam_Tjena
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 5

	Static Field: FrameChangedIndex_ClanTeam_Name
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 4

	Static Field: FrameChangedIndex_ClanTeam_Motto
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 3

	Static Field: FrameChangedIndex_ClanTeam_ClanGuid
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 2

	Static Field: FrameChangedIndex_TeamAllies
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: FrameChangedIndex_ClanTeam
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 0

	Static Field: ComponentDataStartOffset_ClanTeam
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 0

	Static Field: FrameChangedFields_ClanTeam_Count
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
		Default Value: 152

	Static Field: FrameChangedFields_ClanTeam_Start
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 2

	Static Field: ComponentDataSize_ClanTeam
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 148

	Field: ClanTeam_Motto
		Type: Unity.Collections.FixedString64
		Offset in Defining Type: 0x10
		Has Default: False

	Field: ClanTeam_Name
		Type: Unity.Collections.FixedString64
		Offset in Defining Type: 0x50
		Has Default: False

	Field: ClanTeam_Tjena
		Type: System.Int32
		Offset in Defining Type: 0x90
		Has Default: False

	Method: SerializeSnapshot:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04FAD6A0
		Ram Offset 0x184fae8a0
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
		File Offset 0x04FAD3D0
		Ram Offset 0x184fae5d0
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