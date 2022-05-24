Type: Epic.OnlineServices.PlayerDataStorage.ReadFileOptionsInternal:
	Base Class: 
		System.ValueType

	Interfaces:
		Epic.OnlineServices.ISettable
		System.IDisposable

	Field: m_ApiVersion
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: False

	Static Field: s_ReadFileDataCallback
		Type: Epic.OnlineServices.PlayerDataStorage.OnReadFileDataCallbackInternal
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

	Field: m_ReadChunkLengthBytes
		Type: System.UInt32
		Offset in Defining Type: 0x18
		Has Default: False

	Field: m_ReadFileDataCallback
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
		File Offset 0x025B7370
		Ram Offset 0x1825b8570
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.ProductUserId
			Default Value: 
	Method: set_Filename:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x025B7290
		Ram Offset 0x1825b8490
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: set_ReadChunkLengthBytes:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00E10B80
		Ram Offset 0x180e11d80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.UInt32
			Default Value: 
	Method: get_ReadFileDataCallback:
		Accessibility: Public
		Return Type: Epic.OnlineServices.PlayerDataStorage.OnReadFileDataCallbackInternal
		File Offset 0x025B70C0
		Ram Offset 0x1825b82c0
		Virtual Method Slot: 65535

	Method: get_FileTransferProgressCallback:
		Accessibility: Public
		Return Type: Epic.OnlineServices.PlayerDataStorage.OnFileTransferProgressCallbackInternal
		File Offset 0x025B6F60
		Ram Offset 0x1825b8160
		Virtual Method Slot: 65535

	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x025B6C90
		Ram Offset 0x1825b7e90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: Epic.OnlineServices.PlayerDataStorage.ReadFileOptions
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x025B6C00
		Ram Offset 0x1825b7e00
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: System.Object
			Default Value: 
	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x025B6820
		Ram Offset 0x1825b7a20
		Virtual Method Slot: 5
