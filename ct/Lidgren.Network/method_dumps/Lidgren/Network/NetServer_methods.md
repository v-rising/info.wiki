Type: NetServer


	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetServer
	System.Void .ctor(Lidgren.Network.NetPeerConfiguration config)

		base..ctor(config) //(NetPeerConfiguration config)
		config.m_acceptIncomingConnections = True
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetServer
	System.String ToString()

		System.Int32 connectionsCount = base.ConnectionsCount

		System.String string = .ToString()

		System.String string2 = System.String.Concat("[NetServer ", string, " connections]") //(String str0, String str1, String str2)
		return string2


