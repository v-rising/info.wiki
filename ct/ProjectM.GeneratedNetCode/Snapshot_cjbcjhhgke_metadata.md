Type: ProjectM.Network.Snapshot_cjbcjhhgke:
	Base Class: 
		System.ValueType

	Interfaces:

	Field: ServerTime_TimeOnServer
		Type: System.Double
		Offset in Defining Type: 0x0
		Has Default: False

	Static Field: CodeGen_EstimatedSnapshotSize
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 16

	Static Field: FrameChanged_IndexCount
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 2

	Static Field: FrameChanged_ComponentCount
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: FrameChangedFields_ServerTime_Start
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: FrameChangedFields_ServerTime_Count
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: FrameChangedIndex_ServerTime
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 0

	Static Field: FrameChangedIndex_ServerTime_TimeOnServer
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: ComponentDataStartOffset_ServerTime
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 0

	Static Field: ComponentDataSize_ServerTime
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 8

	Method: SerializeSnapshot:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x042565A0
		Ram Offset 0x1842577a0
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
		File Offset 0x042564D0
		Ram Offset 0x1842576d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: netBuffer
			Type: Stunlock.Network.NetBufferIn
			Default Value: 
		Parameter 1:
			Name: data
			Type: ProjectM.Network.DeserializeEntityParams
			Default Value: 