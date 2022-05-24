Type: LoginStatusChangedCallbackInfoInternal


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Connect.LoginStatusChangedCallbackInfoInternal
	System.Object get_ClientData()

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet()
		return local1



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Connect.LoginStatusChangedCallbackInfoInternal
	System.IntPtr get_ClientDataAddress()
		return constant1



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Connect.LoginStatusChangedCallbackInfoInternal
	Epic.OnlineServices.ProductUserId get_LocalUserId()
		System.IntPtr m_LocalUserId = this.m_LocalUserId

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.ProductUserId>()
		return local2



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Connect.LoginStatusChangedCallbackInfoInternal
	Epic.OnlineServices.LoginStatus get_PreviousStatus()
		Epic.OnlineServices.LoginStatus m_PreviousStatus = this.m_PreviousStatus
		return m_PreviousStatus



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Connect.LoginStatusChangedCallbackInfoInternal
	Epic.OnlineServices.LoginStatus get_CurrentStatus()
		Epic.OnlineServices.LoginStatus m_CurrentStatus = this.m_CurrentStatus
		return m_CurrentStatus


