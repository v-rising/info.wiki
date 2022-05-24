Type: LobbyInviteAcceptedCallbackInfoInternal


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.LobbyInviteAcceptedCallbackInfoInternal
	System.Object get_ClientData()

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet()
		return local1



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.LobbyInviteAcceptedCallbackInfoInternal
	System.IntPtr get_ClientDataAddress()
		return constant1



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.LobbyInviteAcceptedCallbackInfoInternal
	System.String get_InviteId()
		System.IntPtr m_InviteId = this.m_InviteId

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet()
		return local2



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.LobbyInviteAcceptedCallbackInfoInternal
	Epic.OnlineServices.ProductUserId get_LocalUserId()
		System.IntPtr m_LocalUserId = this.m_LocalUserId

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.ProductUserId>()
		return local2



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.LobbyInviteAcceptedCallbackInfoInternal
	Epic.OnlineServices.ProductUserId get_TargetUserId()
		System.IntPtr m_TargetUserId = this.m_TargetUserId

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.ProductUserId>()
		return local2



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.LobbyInviteAcceptedCallbackInfoInternal
	System.String get_LobbyId()
		System.IntPtr m_LobbyId = this.m_LobbyId

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet()
		return local2


