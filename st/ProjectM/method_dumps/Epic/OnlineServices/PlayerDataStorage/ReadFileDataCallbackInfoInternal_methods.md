Type: ReadFileDataCallbackInfoInternal


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.PlayerDataStorage.ReadFileDataCallbackInfoInternal
	System.Object get_ClientData()

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet()
		return local1



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.PlayerDataStorage.ReadFileDataCallbackInfoInternal
	System.IntPtr get_ClientDataAddress()
		return constant1



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.PlayerDataStorage.ReadFileDataCallbackInfoInternal
	Epic.OnlineServices.ProductUserId get_LocalUserId()
		System.IntPtr m_LocalUserId = this.m_LocalUserId

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.ProductUserId>()
		return local2



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.PlayerDataStorage.ReadFileDataCallbackInfoInternal
	System.String get_Filename()
		System.IntPtr m_Filename = this.m_Filename

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet()
		return local2



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.PlayerDataStorage.ReadFileDataCallbackInfoInternal
	System.UInt32 get_TotalFileSizeBytes()
		System.UInt32 m_TotalFileSizeBytes = this.m_TotalFileSizeBytes
		return m_TotalFileSizeBytes



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.PlayerDataStorage.ReadFileDataCallbackInfoInternal
	System.Boolean get_IsLastChunk()
		System.Int32 m_IsLastChunk = this.m_IsLastChunk

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet()
		return local2



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.PlayerDataStorage.ReadFileDataCallbackInfoInternal
	System.Byte[] get_DataChunk()
		System.IntPtr m_DataChunk = this.m_DataChunk

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet<System.Byte>()
		return local3


