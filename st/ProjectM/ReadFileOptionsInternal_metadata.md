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
		File Offset 0x049FAE20
		Ram Offset 0x1849fba20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.ProductUserId
			Default Value: 
	Method: set_Filename:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x049FAD40
		Ram Offset 0x1849fb940
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: set_ReadChunkLengthBytes:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x005DA210
		Ram Offset 0x1805dae10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.UInt32
			Default Value: 
	Method: get_ReadFileDataCallback:
		Accessibility: Public
		Return Type: Epic.OnlineServices.PlayerDataStorage.OnReadFileDataCallbackInternal
		File Offset 0x049FAB70
		Ram Offset 0x1849fb770
		Virtual Method Slot: 65535

	Method: get_FileTransferProgressCallback:
		Accessibility: Public
		Return Type: Epic.OnlineServices.PlayerDataStorage.OnFileTransferProgressCallbackInternal
		File Offset 0x049FAA10
		Ram Offset 0x1849fb610
		Virtual Method Slot: 65535

	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x049FA740
		Ram Offset 0x1849fb340
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: Epic.OnlineServices.PlayerDataStorage.ReadFileOptions
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x049FA6B0
		Ram Offset 0x1849fb2b0
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: System.Object
			Default Value: 
	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x049FA2D0
		Ram Offset 0x1849faed0
		Virtual Method Slot: 5
