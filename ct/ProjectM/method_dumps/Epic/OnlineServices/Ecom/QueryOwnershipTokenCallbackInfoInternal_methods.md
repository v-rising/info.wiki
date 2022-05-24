Type: QueryOwnershipTokenCallbackInfoInternal


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Ecom.QueryOwnershipTokenCallbackInfoInternal
	Epic.OnlineServices.Result get_ResultCode()
		return constant1



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Ecom.QueryOwnershipTokenCallbackInfoInternal
	System.Object get_ClientData()
		System.IntPtr m_ClientData = this.m_ClientData

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet(m_ClientData, local2) //(IntPtr source, Object& target)
		return local2



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Ecom.QueryOwnershipTokenCallbackInfoInternal
	System.IntPtr get_ClientDataAddress()
		System.IntPtr m_ClientData = this.m_ClientData
		return m_ClientData



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Ecom.QueryOwnershipTokenCallbackInfoInternal
	Epic.OnlineServices.EpicAccountId get_LocalUserId()
		System.IntPtr m_LocalUserId = this.m_LocalUserId

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.EpicAccountId>()
		return local2



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Ecom.QueryOwnershipTokenCallbackInfoInternal
	System.String get_OwnershipToken()
		System.IntPtr m_OwnershipToken = this.m_OwnershipToken

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet()
		return local2


