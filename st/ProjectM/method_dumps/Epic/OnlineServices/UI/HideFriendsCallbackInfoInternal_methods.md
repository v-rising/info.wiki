Type: HideFriendsCallbackInfoInternal


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.UI.HideFriendsCallbackInfoInternal
	Epic.OnlineServices.Result get_ResultCode()
		return constant1



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.UI.HideFriendsCallbackInfoInternal
	System.Object get_ClientData()
		System.IntPtr m_ClientData = this.m_ClientData
		ulong local2 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryFetch<Epic.OnlineServices.BoxedData>(m_ClientData, local2) //(IntPtr source, T& target)

		if (boolean != False)
		      = local2.
		endif
        
		return local2
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.UI.HideFriendsCallbackInfoInternal
	System.IntPtr get_ClientDataAddress()
		System.IntPtr m_ClientData = this.m_ClientData
		return m_ClientData



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.UI.HideFriendsCallbackInfoInternal
	Epic.OnlineServices.EpicAccountId get_LocalUserId()
		System.IntPtr m_LocalUserId = this.m_LocalUserId

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.EpicAccountId>()
		return local2


