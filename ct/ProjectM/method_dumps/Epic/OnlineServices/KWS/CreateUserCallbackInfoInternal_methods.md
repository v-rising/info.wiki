Type: CreateUserCallbackInfoInternal


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.KWS.CreateUserCallbackInfoInternal
	Epic.OnlineServices.Result get_ResultCode()
		return constant1



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.KWS.CreateUserCallbackInfoInternal
	System.Object get_ClientData()
		System.IntPtr m_ClientData = this.m_ClientData

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet(m_ClientData, local2) //(IntPtr source, Object& target)
		return local2



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.KWS.CreateUserCallbackInfoInternal
	System.IntPtr get_ClientDataAddress()
		System.IntPtr m_ClientData = this.m_ClientData
		return m_ClientData



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.KWS.CreateUserCallbackInfoInternal
	Epic.OnlineServices.ProductUserId get_LocalUserId()
		System.IntPtr m_LocalUserId = this.m_LocalUserId

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.ProductUserId>()
		return local2



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.KWS.CreateUserCallbackInfoInternal
	System.String get_KWSUserId()
		System.IntPtr m_KWSUserId = this.m_KWSUserId

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet()
		return local2



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.KWS.CreateUserCallbackInfoInternal
	System.Boolean get_IsMinor()
		System.Int32 m_IsMinor = this.m_IsMinor

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet()
		return local2


