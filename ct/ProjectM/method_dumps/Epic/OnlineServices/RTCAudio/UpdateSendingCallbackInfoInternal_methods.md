Type: UpdateSendingCallbackInfoInternal


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.RTCAudio.UpdateSendingCallbackInfoInternal
	Epic.OnlineServices.Result get_ResultCode()
		return constant1



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.RTCAudio.UpdateSendingCallbackInfoInternal
	System.Object get_ClientData()
		System.IntPtr m_ClientData = this.m_ClientData

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet(m_ClientData, local2) //(IntPtr source, Object& target)
		return local2



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.RTCAudio.UpdateSendingCallbackInfoInternal
	System.IntPtr get_ClientDataAddress()
		System.IntPtr m_ClientData = this.m_ClientData
		return m_ClientData



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.RTCAudio.UpdateSendingCallbackInfoInternal
	Epic.OnlineServices.ProductUserId get_LocalUserId()
		System.IntPtr m_LocalUserId = this.m_LocalUserId

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.ProductUserId>()
		return local2



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.RTCAudio.UpdateSendingCallbackInfoInternal
	System.String get_RoomName()
		System.IntPtr m_RoomName = this.m_RoomName

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet()
		return local2



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.RTCAudio.UpdateSendingCallbackInfoInternal
	Epic.OnlineServices.RTCAudio.RTCAudioStatus get_AudioStatus()
		Epic.OnlineServices.RTCAudio.RTCAudioStatus m_AudioStatus = this.m_AudioStatus
		return m_AudioStatus


