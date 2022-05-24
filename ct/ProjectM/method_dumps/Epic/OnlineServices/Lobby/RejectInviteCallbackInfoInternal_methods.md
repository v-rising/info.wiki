Type: RejectInviteCallbackInfoInternal


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.RejectInviteCallbackInfoInternal
	Epic.OnlineServices.Result get_ResultCode()
		return constant1



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.RejectInviteCallbackInfoInternal
	System.Object get_ClientData()
		System.IntPtr m_ClientData = this.m_ClientData

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet(m_ClientData, local2) //(IntPtr source, Object& target)
		return local2



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.RejectInviteCallbackInfoInternal
	System.IntPtr get_ClientDataAddress()
		System.IntPtr m_ClientData = this.m_ClientData
		return m_ClientData



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.RejectInviteCallbackInfoInternal
	System.String get_InviteId()
		System.IntPtr m_InviteId = this.m_InviteId

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet()
		return local2


