Type: VerifyIdTokenCallbackInfoInternal


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Connect.VerifyIdTokenCallbackInfoInternal
	Epic.OnlineServices.Result get_ResultCode()
		return constant1



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Connect.VerifyIdTokenCallbackInfoInternal
	System.Object get_ClientData()
		System.IntPtr m_ClientData = this.m_ClientData

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet(m_ClientData, local2) //(IntPtr source, Object& target)
		return local2



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Connect.VerifyIdTokenCallbackInfoInternal
	System.IntPtr get_ClientDataAddress()
		System.IntPtr m_ClientData = this.m_ClientData
		return m_ClientData



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Connect.VerifyIdTokenCallbackInfoInternal
	Epic.OnlineServices.ProductUserId get_ProductUserId()
		System.IntPtr m_ProductUserId = this.m_ProductUserId

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.ProductUserId>()
		return local2



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Connect.VerifyIdTokenCallbackInfoInternal
	System.Boolean get_IsAccountInfoPresent()
		System.Int32 m_IsAccountInfoPresent = this.m_IsAccountInfoPresent

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet()
		return local2



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Connect.VerifyIdTokenCallbackInfoInternal
	Epic.OnlineServices.ExternalAccountType get_AccountIdType()
		Epic.OnlineServices.ExternalAccountType m_AccountIdType = this.m_AccountIdType
		return m_AccountIdType



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Connect.VerifyIdTokenCallbackInfoInternal
	System.String get_AccountId()
		System.IntPtr m_AccountId = this.m_AccountId

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet()
		return local2



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Connect.VerifyIdTokenCallbackInfoInternal
	System.String get_Platform()
		System.IntPtr m_Platform = this.m_Platform

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet()
		return local2



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Connect.VerifyIdTokenCallbackInfoInternal
	System.String get_DeviceType()
		System.IntPtr m_DeviceType = this.m_DeviceType

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet()
		return local2



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Connect.VerifyIdTokenCallbackInfoInternal
	System.String get_ClientId()
		System.IntPtr m_ClientId = this.m_ClientId

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet()
		return local2



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Connect.VerifyIdTokenCallbackInfoInternal
	System.String get_ProductId()
		System.IntPtr m_ProductId = this.m_ProductId

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet()
		return local2



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Connect.VerifyIdTokenCallbackInfoInternal
	System.String get_SandboxId()
		System.IntPtr m_SandboxId = this.m_SandboxId

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet()
		return local2



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Connect.VerifyIdTokenCallbackInfoInternal
	System.String get_DeploymentId()
		System.IntPtr m_DeploymentId = this.m_DeploymentId

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet()
		return local2


