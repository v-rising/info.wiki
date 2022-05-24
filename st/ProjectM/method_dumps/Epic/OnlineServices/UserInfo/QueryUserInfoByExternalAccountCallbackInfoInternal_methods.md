Type: QueryUserInfoByExternalAccountCallbackInfoInternal


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.UserInfo.QueryUserInfoByExternalAccountCallbackInfoInternal
	Epic.OnlineServices.Result get_ResultCode()
		return constant1



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.UserInfo.QueryUserInfoByExternalAccountCallbackInfoInternal
	System.Object get_ClientData()
		System.IntPtr m_ClientData = this.m_ClientData

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet(m_ClientData, local2) //(IntPtr source, Object& target)
		return local2



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.UserInfo.QueryUserInfoByExternalAccountCallbackInfoInternal
	System.IntPtr get_ClientDataAddress()
		System.IntPtr m_ClientData = this.m_ClientData
		return m_ClientData



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.UserInfo.QueryUserInfoByExternalAccountCallbackInfoInternal
	Epic.OnlineServices.EpicAccountId get_LocalUserId()
		System.IntPtr m_LocalUserId = this.m_LocalUserId

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.EpicAccountId>()
		return local2



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.UserInfo.QueryUserInfoByExternalAccountCallbackInfoInternal
	System.String get_ExternalAccountId()
		System.IntPtr m_ExternalAccountId = this.m_ExternalAccountId

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet()
		return local2



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.UserInfo.QueryUserInfoByExternalAccountCallbackInfoInternal
	Epic.OnlineServices.ExternalAccountType get_AccountType()
		Epic.OnlineServices.ExternalAccountType m_AccountType = this.m_AccountType
		return m_AccountType



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.UserInfo.QueryUserInfoByExternalAccountCallbackInfoInternal
	Epic.OnlineServices.EpicAccountId get_TargetUserId()
		System.IntPtr m_TargetUserId = this.m_TargetUserId

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.EpicAccountId>()
		return local2


