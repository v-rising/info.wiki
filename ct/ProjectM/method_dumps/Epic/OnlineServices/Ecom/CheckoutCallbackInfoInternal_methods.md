Type: CheckoutCallbackInfoInternal


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Ecom.CheckoutCallbackInfoInternal
	Epic.OnlineServices.Result get_ResultCode()
		return constant1



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Ecom.CheckoutCallbackInfoInternal
	System.Object get_ClientData()
		System.IntPtr m_ClientData = this.m_ClientData

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet(m_ClientData, local2) //(IntPtr source, Object& target)
		return local2



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Ecom.CheckoutCallbackInfoInternal
	System.IntPtr get_ClientDataAddress()
		System.IntPtr m_ClientData = this.m_ClientData
		return m_ClientData



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Ecom.CheckoutCallbackInfoInternal
	Epic.OnlineServices.EpicAccountId get_LocalUserId()
		System.IntPtr m_LocalUserId = this.m_LocalUserId

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.EpicAccountId>()
		return local2



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Ecom.CheckoutCallbackInfoInternal
	System.String get_TransactionId()
		System.IntPtr m_TransactionId = this.m_TransactionId

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet()
		return local2


