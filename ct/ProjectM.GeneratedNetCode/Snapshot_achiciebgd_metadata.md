Type: ProjectM.Network.Snapshot_achiciebgd:
	Base Class: 
		System.ValueType

	Interfaces:

	Static Field: CodeGen_EstimatedSnapshotSize
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: FrameChanged_IndexCount
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 4

	Static Field: FrameChanged_ComponentCount
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 4

	Static Field: FrameChangedIndex_ProgressionBookBlueprintElement
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 0

	Static Field: FrameChangedIndex_ProgressionBookRecipeElement
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: FrameChangedIndex_ProgressionBookShapeshiftElement
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 2

	Static Field: FrameChangedIndex_ProgressionBookTechElement
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 3

	Method: SerializeSnapshot:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x048B4E50
		Ram Offset 0x1848b6050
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
			Name: buffer_ProgressionBookBlueprintElement
			Type: Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_ProgressionBookBlueprintElement>
			Default Value: 
		Parameter 4:
			Name: buffer_ProgressionBookRecipeElement
			Type: Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_ProgressionBookRecipeElement>
			Default Value: 
		Parameter 5:
			Name: buffer_ProgressionBookShapeshiftElement
			Type: Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_ProgressionBookShapeshiftElement>
			Default Value: 
		Parameter 6:
			Name: buffer_ProgressionBookTechElement
			Type: Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_ProgressionBookTechElement>
			Default Value: 
	Method: DeserializeSnapshot:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x048B4BB0
		Ram Offset 0x1848b5db0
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
			Name: buffer_ProgressionBookBlueprintElement
			Type: Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_ProgressionBookBlueprintElement>
			Default Value: 
		Parameter 3:
			Name: buffer_ProgressionBookRecipeElement
			Type: Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_ProgressionBookRecipeElement>
			Default Value: 
		Parameter 4:
			Name: buffer_ProgressionBookShapeshiftElement
			Type: Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_ProgressionBookShapeshiftElement>
			Default Value: 
		Parameter 5:
			Name: buffer_ProgressionBookTechElement
			Type: Unity.Entities.DynamicBuffer`1<ProjectM.Network.Snapshot_ProgressionBookTechElement>
			Default Value: 