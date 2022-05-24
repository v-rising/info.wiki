Type: Epic.OnlineServices.PlayerDataStorage.WriteFileOptionsInternal:
	Base Class: 
		System.ValueType

	Interfaces:
		Epic.OnlineServices.ISettable
		System.IDisposable

	Field: m_ApiVersion
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: False

	Static Field: s_WriteFileDataCallback
		Type: Epic.OnlineServices.PlayerDataStorage.OnWriteFileDataCallbackInternal
		Offset in Defining Type: 0x0
		Has Default: False

	Field: m_LocalUserId
		Type: System.IntPtr
		Offset in Defining Type: 0x8
		Has Default: False

	Static Field: s_FileTransferProgressCallback
		Type: Epic.OnlineServices.PlayerDataStorage.OnFileTransferProgressCallbackInternal
		Offset in Defining Type: 0x8
		Has Default: False

	Field: m_Filename
		Type: System.IntPtr
		Offset in Defining Type: 0x10
		Has Default: False

	Field: m_ChunkLengthBytes
		Type: System.UInt32
		Offset in Defining Type: 0x18
		Has Default: False

	Field: m_WriteFileDataCallback
		Type: System.IntPtr
		Offset in Defining Type: 0x20
		Has Default: False

	Field: m_FileTransferProgressCallback
		Type: System.IntPtr
		Offset in Defining Type: 0x28
		Has Default: False

	Method: set_LocalUserId:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04A74170
		Ram Offset 0x184a74d70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.ProductUserId
			Default Value: 
	Method: set_Filename:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04A74100
		Ram Offset 0x184a74d00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: set_ChunkLengthBytes:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x005DA210
		Ram Offset 0x1805dae10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.UInt32
			Default Value: 
	Method: get_WriteFileDataCallback:
		Accessibility: Public
		Return Type: Epic.OnlineServices.PlayerDataStorage.OnWriteFileDataCallbackInternal
		File Offset 0x04A74050
		Ram Offset 0x184a74c50
		Virtual Method Slot: 65535

	Method: get_FileTransferProgressCallback:
		Accessibility: Public
		Return Type: Epic.OnlineServices.PlayerDataStorage.OnFileTransferProgressCallbackInternal
		File Offset 0x04A73FA0
		Ram Offset 0x184a74ba0
		Virtual Method Slot: 65535

	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04A73C40
		Ram Offset 0x184a74840
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: Epic.OnlineServices.PlayerDataStorage.WriteFileOptions
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04A73F10
		Ram Offset 0x184a74b10
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: System.Object
			Default Value: 
	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04A73BC0
		Ram Offset 0x184a747c0
		Virtual Method Slot: 5
