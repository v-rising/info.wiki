Type: OnPeerConnectionEstablishedInfoInternal


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.P2P.OnPeerConnectionEstablishedInfoInternal
	System.Object get_ClientData()

		if (constant1 == 0)
		endif
        

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet()
		return local1



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.P2P.OnPeerConnectionEstablishedInfoInternal
	System.IntPtr get_ClientDataAddress()
		return constant1



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.P2P.OnPeerConnectionEstablishedInfoInternal
	Epic.OnlineServices.ProductUserId get_LocalUserId()
		System.IntPtr m_LocalUserId = this.m_LocalUserId

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.ProductUserId>()
		return local2



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.P2P.OnPeerConnectionEstablishedInfoInternal
	Epic.OnlineServices.ProductUserId get_RemoteUserId()
		System.IntPtr m_RemoteUserId = this.m_RemoteUserId

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.ProductUserId>()
		return local2



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.P2P.OnPeerConnectionEstablishedInfoInternal
	Epic.OnlineServices.P2P.SocketId get_SocketId()
		System.IntPtr m_SocketId = this.m_SocketId

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.P2P.SocketIdInternal, Epic.OnlineServices.P2P.SocketId>()
		return local2



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.P2P.OnPeerConnectionEstablishedInfoInternal
	Epic.OnlineServices.P2P.ConnectionEstablishedType get_ConnectionType()
		Epic.OnlineServices.P2P.ConnectionEstablishedType m_ConnectionType = this.m_ConnectionType
		return m_ConnectionType


