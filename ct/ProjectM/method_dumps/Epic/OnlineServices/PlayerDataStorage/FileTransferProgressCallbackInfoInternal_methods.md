Type: FileTransferProgressCallbackInfoInternal


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.PlayerDataStorage.FileTransferProgressCallbackInfoInternal
	System.Object get_ClientData()

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet()
		return local1



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.PlayerDataStorage.FileTransferProgressCallbackInfoInternal
	System.IntPtr get_ClientDataAddress()
		return constant1



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.PlayerDataStorage.FileTransferProgressCallbackInfoInternal
	Epic.OnlineServices.ProductUserId get_LocalUserId()
		System.IntPtr m_LocalUserId = this.m_LocalUserId

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.ProductUserId>()
		return local2



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.PlayerDataStorage.FileTransferProgressCallbackInfoInternal
	System.String get_Filename()
		System.IntPtr m_Filename = this.m_Filename

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet()
		return local2



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.PlayerDataStorage.FileTransferProgressCallbackInfoInternal
	System.UInt32 get_BytesTransferred()
		System.UInt32 m_BytesTransferred = this.m_BytesTransferred
		return m_BytesTransferred



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.PlayerDataStorage.FileTransferProgressCallbackInfoInternal
	System.UInt32 get_TotalFileSizeBytes()
		System.UInt32 m_TotalFileSizeBytes = this.m_TotalFileSizeBytes
		return m_TotalFileSizeBytes


