Type: WriteFileCallbackInfoInternal


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.PlayerDataStorage.WriteFileCallbackInfoInternal
	Epic.OnlineServices.Result get_ResultCode()
		return constant1



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.PlayerDataStorage.WriteFileCallbackInfoInternal
	System.Object get_ClientData()
		System.IntPtr m_ClientData = this.m_ClientData

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet(m_ClientData, local2) //(IntPtr source, Object& target)
		return local2



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.PlayerDataStorage.WriteFileCallbackInfoInternal
	System.IntPtr get_ClientDataAddress()
		System.IntPtr m_ClientData = this.m_ClientData
		return m_ClientData



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.PlayerDataStorage.WriteFileCallbackInfoInternal
	Epic.OnlineServices.ProductUserId get_LocalUserId()
		System.IntPtr m_LocalUserId = this.m_LocalUserId

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.ProductUserId>()
		return local2



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.PlayerDataStorage.WriteFileCallbackInfoInternal
	System.String get_Filename()
		System.IntPtr m_Filename = this.m_Filename

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet()
		return local2


