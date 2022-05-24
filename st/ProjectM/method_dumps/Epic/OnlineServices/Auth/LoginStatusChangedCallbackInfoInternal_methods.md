Type: LoginStatusChangedCallbackInfoInternal


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Auth.LoginStatusChangedCallbackInfoInternal
	System.Object get_ClientData()

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet()
		return local1



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Auth.LoginStatusChangedCallbackInfoInternal
	System.IntPtr get_ClientDataAddress()
		return constant1



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Auth.LoginStatusChangedCallbackInfoInternal
	Epic.OnlineServices.EpicAccountId get_LocalUserId()
		System.IntPtr m_LocalUserId = this.m_LocalUserId

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.EpicAccountId>()
		return local2



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Auth.LoginStatusChangedCallbackInfoInternal
	Epic.OnlineServices.LoginStatus get_PrevStatus()
		Epic.OnlineServices.LoginStatus m_PrevStatus = this.m_PrevStatus
		return m_PrevStatus



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Auth.LoginStatusChangedCallbackInfoInternal
	Epic.OnlineServices.LoginStatus get_CurrentStatus()
		Epic.OnlineServices.LoginStatus m_CurrentStatus = this.m_CurrentStatus
		return m_CurrentStatus


