Type: WriteFileDataCallbackInfoInternal


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.PlayerDataStorage.WriteFileDataCallbackInfoInternal
	System.Object get_ClientData()

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet()
		return local1



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.PlayerDataStorage.WriteFileDataCallbackInfoInternal
	System.IntPtr get_ClientDataAddress()
		return constant1



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.PlayerDataStorage.WriteFileDataCallbackInfoInternal
	Epic.OnlineServices.ProductUserId get_LocalUserId()
		System.IntPtr m_LocalUserId = this.m_LocalUserId

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.ProductUserId>()
		return local2



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.PlayerDataStorage.WriteFileDataCallbackInfoInternal
	System.String get_Filename()
		System.IntPtr m_Filename = this.m_Filename

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet()
		return local2



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.PlayerDataStorage.WriteFileDataCallbackInfoInternal
	System.UInt32 get_DataBufferLengthBytes()
		System.UInt32 m_DataBufferLengthBytes = this.m_DataBufferLengthBytes
		return m_DataBufferLengthBytes


