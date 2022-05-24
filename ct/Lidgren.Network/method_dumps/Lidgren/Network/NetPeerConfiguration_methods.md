Type: NetPeerConfiguration


	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetPeerConfiguration
	System.Void .ctor(System.String appIdentifier)

		base..ctor()

		[instruction error - managed method being called is null]

		if ("Lidgren network thread" == 0)
		    this.m_appIdentifier = appIdentifier
		    this.m_disabledTypes = 6278
		    this.m_networkThreadName = "Lidgren network thread"
		    System.Net.IPAddress iPAddress = System.Net.IPAddress.Any
		    this.m_localAddress = iPAddress
		    System.Net.IPAddress broadcast = System.Net.IPAddress.Broadcast
		    this.m_broadcastAddress = broadcast
		    ulong local6 = 0

		    System.Net.IPAddress broadcastAddress = Lidgren.Network.NetUtility.GetBroadcastAddress()

		    if (broadcastAddress != 0)
		        this.m_broadcastAddress = broadcastAddress
		    endif
            
		    ulong local8 = 0
		    this.m_receiveBufferSize = 131071
		    this.m_port = local8
		    this.m_acceptIncomingConnections = local8
		    this.m_suppressUnreliableUnorderedAcks = local8
		    this.m_autoExpandMTU = local8
		    this.m_unreliableSizeBehaviour = local8
		    this.m_minimumOneWayLatency = local8
		    this.m_duplicates = local8
		    this.m_isLocked = local8
		    this.m_sendBufferSize = 131071
		    this.m_maximumConnections = 32
		    this.m_defaultOutgoingMessageCapacity = 16
		    this.m_pingInterval = 4
		    this.m_connectionTimeout = 25
		    this.m_useMessageRecycling = True
		    this.m_recycledCacheMaxCount = 64
		    this.m_resendHandshakeInterval = 3
		    this.m_maximumHandshakeAttempts = 5
		    this.m_autoFlushSendQueue = True
		    this.m_maximumTransmissionUnit = 1408
		    this.m_expandMTUFrequency = 2
		    this.m_expandMTUFailAttempts = 5
		    return
		endif
        
		Lidgren.Network.NetException netException = new Lidgren.Network.NetException()

		netException..ctor("App identifier must be at least one character long") //(String message)



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetPeerConfiguration
	System.Void Lock()
		this.m_isLocked = True
		return



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetPeerConfiguration
	System.String get_AppIdentifier()
		System.String m_appIdentifier = this.m_appIdentifier
		return m_appIdentifier



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetPeerConfiguration
	System.Void DisableMessageType(Lidgren.Network.NetIncomingMessageType type)
		return



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetPeerConfiguration
	System.Void SetMessageTypeEnabled(Lidgren.Network.NetIncomingMessageType type, System.Boolean enabled)
		Lidgren.Network.NetIncomingMessageType m_disabledTypes = this.m_disabledTypes

		if (enabled == False)
		    this.m_disabledTypes = m_disabledTypes
		    return
		endif
        
		this.m_disabledTypes = type
		return



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetPeerConfiguration
	System.Boolean IsMessageTypeEnabled(Lidgren.Network.NetIncomingMessageType type)
		Lidgren.Network.NetIncomingMessageType m_disabledTypes = this.m_disabledTypes
		System.Boolean local3 = m_disabledTypes != type
		return local3



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetPeerConfiguration
	Lidgren.Network.NetUnreliableSizeBehaviour get_UnreliableSizeBehaviour()
		Lidgren.Network.NetUnreliableSizeBehaviour m_unreliableSizeBehaviour = this.m_unreliableSizeBehaviour
		return m_unreliableSizeBehaviour



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetPeerConfiguration
	System.Void set_UnreliableSizeBehaviour(Lidgren.Network.NetUnreliableSizeBehaviour value)
		this.m_unreliableSizeBehaviour = value
		return



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetPeerConfiguration
	System.String get_NetworkThreadName()
		System.String m_networkThreadName = this.m_networkThreadName
		return m_networkThreadName



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetPeerConfiguration
	System.Void set_NetworkThreadName(System.String value)

		if (this.m_isLocked == False)
		    this.m_networkThreadName = value
		endif
        
		Lidgren.Network.NetException netException = new Lidgren.Network.NetException()

		netException..ctor("NetworkThreadName may not be set after the NetPeer which uses the configuration has been started") //(String message)



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetPeerConfiguration
	System.Void set_MaximumConnections(System.Int32 value)
		this.m_maximumConnections = value
		return



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetPeerConfiguration
	System.Int32 get_MaximumTransmissionUnit()
		System.Int32 m_maximumTransmissionUnit = this.m_maximumTransmissionUnit
		return m_maximumTransmissionUnit



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetPeerConfiguration
	System.Boolean get_UseMessageRecycling()
		System.Boolean m_useMessageRecycling = this.m_useMessageRecycling
		return m_useMessageRecycling



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetPeerConfiguration
	System.Int32 get_RecycledCacheMaxCount()
		System.Int32 m_recycledCacheMaxCount = this.m_recycledCacheMaxCount
		return m_recycledCacheMaxCount



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetPeerConfiguration
	System.Void set_RecycledCacheMaxCount(System.Int32 value)

		if (this.m_isLocked == False)
		    this.m_recycledCacheMaxCount = value
		    return
		endif
        
		Lidgren.Network.NetException netException = new Lidgren.Network.NetException()

		netException..ctor("You may not modify the NetPeerConfiguration after it has been used to initialize a NetPeer") //(String message)



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetPeerConfiguration
	System.Void set_ConnectionTimeout(System.Single value)
		System.Single m_pingInterval = this.m_pingInterval

		if (m_pingInterval <= value)
		    this.m_connectionTimeout = value
		    return
		endif
        
		Lidgren.Network.NetException netException = new Lidgren.Network.NetException()

		netException..ctor("Connection timeout cannot be lower than ping interval!") //(String message)



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetPeerConfiguration
	System.Boolean get_SuppressUnreliableUnorderedAcks()
		System.Boolean m_suppressUnreliableUnorderedAcks = this.m_suppressUnreliableUnorderedAcks
		return m_suppressUnreliableUnorderedAcks



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetPeerConfiguration
	System.Net.IPAddress get_LocalAddress()
		System.Net.IPAddress m_localAddress = this.m_localAddress
		return m_localAddress



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetPeerConfiguration
	System.Void set_LocalAddress(System.Net.IPAddress value)

		if (this.m_isLocked == False)
		    this.m_localAddress = value
		endif
        
		Lidgren.Network.NetException netException = new Lidgren.Network.NetException()

		netException..ctor("You may not modify the NetPeerConfiguration after it has been used to initialize a NetPeer") //(String message)



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetPeerConfiguration
	System.Boolean get_DualStack()
		System.Boolean m_dualStack = this.m_dualStack
		return m_dualStack



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetPeerConfiguration
	System.Int32 get_Port()
		System.Int32 m_port = this.m_port
		return m_port



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetPeerConfiguration
	System.Void set_Port(System.Int32 value)

		if (this.m_isLocked == False)
		    this.m_port = value
		    return
		endif
        
		Lidgren.Network.NetException netException = new Lidgren.Network.NetException()

		netException..ctor("You may not modify the NetPeerConfiguration after it has been used to initialize a NetPeer") //(String message)



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetPeerConfiguration
	System.Int32 get_ReceiveBufferSize()
		System.Int32 m_receiveBufferSize = this.m_receiveBufferSize
		return m_receiveBufferSize



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetPeerConfiguration
	System.Int32 get_SendBufferSize()
		System.Int32 m_sendBufferSize = this.m_sendBufferSize
		return m_sendBufferSize



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetPeerConfiguration
	System.Void set_SendBufferSize(System.Int32 value)

		if (this.m_isLocked == False)
		    this.m_sendBufferSize = value
		    return
		endif
        
		Lidgren.Network.NetException netException = new Lidgren.Network.NetException()

		netException..ctor("You may not modify the NetPeerConfiguration after it has been used to initialize a NetPeer") //(String message)



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetPeerConfiguration
	System.Boolean get_AcceptIncomingConnections()
		System.Boolean m_acceptIncomingConnections = this.m_acceptIncomingConnections
		return m_acceptIncomingConnections



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetPeerConfiguration
	System.Void set_AcceptIncomingConnections(System.Boolean value)
		this.m_acceptIncomingConnections = value
		return



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetPeerConfiguration
	System.Void set_ResendHandshakeInterval(System.Single value)
		this.m_resendHandshakeInterval = value
		return



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetPeerConfiguration
	System.Void set_MaximumHandshakeAttempts(System.Int32 value)
		this.m_maximumHandshakeAttempts = value
		return
		Lidgren.Network.NetException netException = new Lidgren.Network.NetException()

		netException..ctor("MaximumHandshakeAttempts must be at least 1") //(String message)



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetPeerConfiguration
	System.Boolean get_AutoExpandMTU()
		System.Boolean m_autoExpandMTU = this.m_autoExpandMTU
		return m_autoExpandMTU



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetPeerConfiguration
	System.Single get_ExpandMTUFrequency()
		System.Single m_expandMTUFrequency = this.m_expandMTUFrequency
		return m_expandMTUFrequency



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetPeerConfiguration
	System.Int32 get_ExpandMTUFailAttempts()
		System.Int32 m_expandMTUFailAttempts = this.m_expandMTUFailAttempts
		return m_expandMTUFailAttempts


