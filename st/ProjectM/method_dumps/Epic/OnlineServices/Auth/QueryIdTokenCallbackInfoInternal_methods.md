Type: QueryIdTokenCallbackInfoInternal


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Auth.QueryIdTokenCallbackInfoInternal
	Epic.OnlineServices.Result get_ResultCode()
		return constant1



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Auth.QueryIdTokenCallbackInfoInternal
	System.Object get_ClientData()

		if (constant1 == 0)
		endif
        
		System.IntPtr m_ClientData = this.m_ClientData

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet(m_ClientData, local2) //(IntPtr source, Object& target)
		return local2



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Auth.QueryIdTokenCallbackInfoInternal
	System.IntPtr get_ClientDataAddress()
		System.IntPtr m_ClientData = this.m_ClientData
		return m_ClientData



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Auth.QueryIdTokenCallbackInfoInternal
	Epic.OnlineServices.EpicAccountId get_LocalUserId()
		System.IntPtr m_LocalUserId = this.m_LocalUserId

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.EpicAccountId>()
		return local2



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Auth.QueryIdTokenCallbackInfoInternal
	Epic.OnlineServices.EpicAccountId get_TargetAccountId()
		System.IntPtr m_TargetAccountId = this.m_TargetAccountId

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.EpicAccountId>()
		return local2


