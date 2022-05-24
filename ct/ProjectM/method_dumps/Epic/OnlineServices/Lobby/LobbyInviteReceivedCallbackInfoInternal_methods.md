Type: LobbyInviteReceivedCallbackInfoInternal


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.LobbyInviteReceivedCallbackInfoInternal
	System.Object get_ClientData()

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet()
		return local1



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.LobbyInviteReceivedCallbackInfoInternal
	System.IntPtr get_ClientDataAddress()
		return constant1



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.LobbyInviteReceivedCallbackInfoInternal
	System.String get_InviteId()
		System.IntPtr m_InviteId = this.m_InviteId

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet()
		return local2



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.LobbyInviteReceivedCallbackInfoInternal
	Epic.OnlineServices.ProductUserId get_LocalUserId()
		System.IntPtr m_LocalUserId = this.m_LocalUserId

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.ProductUserId>()
		return local2



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.LobbyInviteReceivedCallbackInfoInternal
	Epic.OnlineServices.ProductUserId get_TargetUserId()
		System.IntPtr m_TargetUserId = this.m_TargetUserId

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.ProductUserId>()
		return local2


