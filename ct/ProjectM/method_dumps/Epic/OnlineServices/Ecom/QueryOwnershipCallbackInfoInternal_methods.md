Type: QueryOwnershipCallbackInfoInternal


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Ecom.QueryOwnershipCallbackInfoInternal
	Epic.OnlineServices.Result get_ResultCode()
		return constant1



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Ecom.QueryOwnershipCallbackInfoInternal
	System.Object get_ClientData()
		System.IntPtr m_ClientData = this.m_ClientData

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet(m_ClientData, local2) //(IntPtr source, Object& target)
		return local2



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Ecom.QueryOwnershipCallbackInfoInternal
	System.IntPtr get_ClientDataAddress()
		System.IntPtr m_ClientData = this.m_ClientData
		return m_ClientData



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Ecom.QueryOwnershipCallbackInfoInternal
	Epic.OnlineServices.EpicAccountId get_LocalUserId()
		System.IntPtr m_LocalUserId = this.m_LocalUserId

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.EpicAccountId>()
		return local2



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Ecom.QueryOwnershipCallbackInfoInternal
	Epic.OnlineServices.Ecom.ItemOwnership[] get_ItemOwnership()
		System.IntPtr m_ItemOwnership = this.m_ItemOwnership

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.Ecom.ItemOwnershipInternal, Epic.OnlineServices.Ecom.ItemOwnership>()
		return local3


