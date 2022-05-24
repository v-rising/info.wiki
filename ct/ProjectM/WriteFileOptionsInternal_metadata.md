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
		File Offset 0x0272BE20
		Ram Offset 0x18272d020
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.ProductUserId
			Default Value: 
	Method: set_Filename:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0272BDB0
		Ram Offset 0x18272cfb0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: set_ChunkLengthBytes:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00E10B80
		Ram Offset 0x180e11d80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.UInt32
			Default Value: 
	Method: get_WriteFileDataCallback:
		Accessibility: Public
		Return Type: Epic.OnlineServices.PlayerDataStorage.OnWriteFileDataCallbackInternal
		File Offset 0x0272BD00
		Ram Offset 0x18272cf00
		Virtual Method Slot: 65535

	Method: get_FileTransferProgressCallback:
		Accessibility: Public
		Return Type: Epic.OnlineServices.PlayerDataStorage.OnFileTransferProgressCallbackInternal
		File Offset 0x0272BC50
		Ram Offset 0x18272ce50
		Virtual Method Slot: 65535

	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0272B8F0
		Ram Offset 0x18272caf0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: Epic.OnlineServices.PlayerDataStorage.WriteFileOptions
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0272BBC0
		Ram Offset 0x18272cdc0
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: System.Object
			Default Value: 
	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0272B870
		Ram Offset 0x18272ca70
		Virtual Method Slot: 5
