Type: LobbyMemberStatusReceivedCallbackInfoInternal


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.LobbyMemberStatusReceivedCallbackInfoInternal
	System.Object get_ClientData()

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet()
		return local1



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.LobbyMemberStatusReceivedCallbackInfoInternal
	System.IntPtr get_ClientDataAddress()
		return constant1



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.LobbyMemberStatusReceivedCallbackInfoInternal
	System.String get_LobbyId()
		System.IntPtr m_LobbyId = this.m_LobbyId

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet()
		return local2



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.LobbyMemberStatusReceivedCallbackInfoInternal
	Epic.OnlineServices.ProductUserId get_TargetUserId()
		System.IntPtr m_TargetUserId = this.m_TargetUserId

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.ProductUserId>()
		return local2



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.LobbyMemberStatusReceivedCallbackInfoInternal
	Epic.OnlineServices.Lobby.LobbyMemberStatus get_CurrentStatus()
		Epic.OnlineServices.Lobby.LobbyMemberStatus m_CurrentStatus = this.m_CurrentStatus
		return m_CurrentStatus


