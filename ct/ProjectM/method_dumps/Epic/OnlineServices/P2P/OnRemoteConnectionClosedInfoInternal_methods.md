Type: OnRemoteConnectionClosedInfoInternal


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.P2P.OnRemoteConnectionClosedInfoInternal
	System.Object get_ClientData()

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet()
		return local1



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.P2P.OnRemoteConnectionClosedInfoInternal
	System.IntPtr get_ClientDataAddress()
		return constant1



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.P2P.OnRemoteConnectionClosedInfoInternal
	Epic.OnlineServices.ProductUserId get_LocalUserId()
		System.IntPtr m_LocalUserId = this.m_LocalUserId

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.ProductUserId>()
		return local2



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.P2P.OnRemoteConnectionClosedInfoInternal
	Epic.OnlineServices.ProductUserId get_RemoteUserId()
		System.IntPtr m_RemoteUserId = this.m_RemoteUserId

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.ProductUserId>()
		return local2



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.P2P.OnRemoteConnectionClosedInfoInternal
	Epic.OnlineServices.P2P.SocketId get_SocketId()
		System.IntPtr m_SocketId = this.m_SocketId

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.P2P.SocketIdInternal, Epic.OnlineServices.P2P.SocketId>()
		return local2



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.P2P.OnRemoteConnectionClosedInfoInternal
	Epic.OnlineServices.P2P.ConnectionClosedReason get_Reason()
		Epic.OnlineServices.P2P.ConnectionClosedReason m_Reason = this.m_Reason
		return m_Reason


