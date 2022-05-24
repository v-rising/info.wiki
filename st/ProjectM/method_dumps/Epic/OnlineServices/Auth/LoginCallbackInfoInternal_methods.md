Type: LoginCallbackInfoInternal


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Auth.LoginCallbackInfoInternal
	Epic.OnlineServices.Result get_ResultCode()
		return constant1



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Auth.LoginCallbackInfoInternal
	System.Object get_ClientData()
		System.IntPtr m_ClientData = this.m_ClientData

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet(m_ClientData, local2) //(IntPtr source, Object& target)
		return local2



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Auth.LoginCallbackInfoInternal
	System.IntPtr get_ClientDataAddress()
		System.IntPtr m_ClientData = this.m_ClientData
		return m_ClientData



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Auth.LoginCallbackInfoInternal
	Epic.OnlineServices.EpicAccountId get_LocalUserId()
		System.IntPtr m_LocalUserId = this.m_LocalUserId

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.EpicAccountId>()
		return local2



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Auth.LoginCallbackInfoInternal
	Epic.OnlineServices.Auth.PinGrantInfo get_PinGrantInfo()
		System.IntPtr m_PinGrantInfo = this.m_PinGrantInfo

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.Auth.PinGrantInfoInternal, Epic.OnlineServices.Auth.PinGrantInfo>()
		return local2



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Auth.LoginCallbackInfoInternal
	Epic.OnlineServices.ContinuanceToken get_ContinuanceToken()
		System.IntPtr m_ContinuanceToken = this.m_ContinuanceToken

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.ContinuanceToken>()
		return local2



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Auth.LoginCallbackInfoInternal
	Epic.OnlineServices.Auth.AccountFeatureRestrictedInfo get_AccountFeatureRestrictedInfo()
		System.IntPtr m_AccountFeatureRestrictedInfo = this.m_AccountFeatureRestrictedInfo

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.Auth.AccountFeatureRestrictedInfoInternal, Epic.OnlineServices.Auth.AccountFeatureRestrictedInfo>()
		return local2



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Auth.LoginCallbackInfoInternal
	Epic.OnlineServices.EpicAccountId get_SelectedAccountId()
		System.IntPtr m_SelectedAccountId = this.m_SelectedAccountId

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.EpicAccountId>()
		return local2


