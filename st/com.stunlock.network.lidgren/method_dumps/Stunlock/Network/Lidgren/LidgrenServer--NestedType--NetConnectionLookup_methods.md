Type: NetConnectionLookup


	Generated Pseudocode:

	Declaring Type: Stunlock.Network.Lidgren.LidgrenServer/NetConnectionLookup
	System.Void .ctor(System.Int32 capacity)

		base..ctor()
		System.Collections.Generic.Dictionary`2<Stunlock.Network.Lidgren.LidgrenNetConnectionId,Lidgren.Network.NetConnection> dictionary = new System.Collections.Generic.Dictionary`2<Stunlock.Network.Lidgren.LidgrenNetConnectionId,Lidgren.Network.NetConnection>()

		dictionary..ctor(capacity) //(Int32 capacity)
		this._ConnectionIdToConnection = dictionary
		System.Collections.Generic.Dictionary`2<System.Net.IPEndPoint,Stunlock.Network.Lidgren.LidgrenNetConnectionId> dictionary2 = new System.Collections.Generic.Dictionary`2<System.Net.IPEndPoint,Stunlock.Network.Lidgren.LidgrenNetConnectionId>()

		dictionary2..ctor(capacity) //(Int32 capacity)
		this._EndPointToConnectionId = dictionary2



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.Lidgren.LidgrenServer/NetConnectionLookup
	Stunlock.Network.Lidgren.LidgrenNetConnectionId Register(Lidgren.Network.NetConnection connection)
		Stunlock.Network.Lidgren.LidgrenNetConnectionId lidgrenNetConnectionId = new Stunlock.Network.Lidgren.LidgrenNetConnectionId()

		lidgrenNetConnectionId..ctor()
		System.Net.IPEndPoint m_remoteEndPoint = connection.m_remoteEndPoint
		lidgrenNetConnectionId.IPEndPoint = m_remoteEndPoint
		System.Collections.Generic.Dictionary`2<System.Net.IPEndPoint,Stunlock.Network.Lidgren.LidgrenNetConnectionId> _EndPointToConnectionId = this._EndPointToConnectionId
		throw new System.NullReferenceException()
		System.Collections.Generic.Dictionary`2<Stunlock.Network.Lidgren.LidgrenNetConnectionId,Lidgren.Network.NetConnection> _ConnectionIdToConnection = this._ConnectionIdToConnection
		throw new System.NullReferenceException()
		return lidgrenNetConnectionId
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.Lidgren.LidgrenServer/NetConnectionLookup
	System.Void Unregister(System.Net.IPEndPoint endPoint)
		System.Collections.Generic.Dictionary`2<System.Net.IPEndPoint,Stunlock.Network.Lidgren.LidgrenNetConnectionId> _EndPointToConnectionId = this._EndPointToConnectionId

		System.Boolean boolean = _EndPointToConnectionId.TryGetValue()

		if (boolean != False)
		    System.Collections.Generic.Dictionary`2<System.Net.IPEndPoint,Stunlock.Network.Lidgren.LidgrenNetConnectionId> _EndPointToConnectionId2 = this._EndPointToConnectionId

		    System.Boolean boolean2 = _EndPointToConnectionId2.Remove(endPoint) //(TKey key)
		    System.Collections.Generic.Dictionary`2<Stunlock.Network.Lidgren.LidgrenNetConnectionId,Lidgren.Network.NetConnection> _ConnectionIdToConnection = this._ConnectionIdToConnection

		    System.Boolean boolean3 = _ConnectionIdToConnection.Remove()
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.Lidgren.LidgrenServer/NetConnectionLookup
	System.Boolean TryGetConnectionId(System.Net.IPEndPoint endPoint, Stunlock.Network.Lidgren.LidgrenNetConnectionId& connectionId)
		System.Collections.Generic.Dictionary`2<System.Net.IPEndPoint,Stunlock.Network.Lidgren.LidgrenNetConnectionId> _EndPointToConnectionId = this._EndPointToConnectionId

		System.Boolean boolean = _EndPointToConnectionId.TryGetValue()
		return boolean
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.Lidgren.LidgrenServer/NetConnectionLookup
	System.Boolean TryGetConnection(Stunlock.Network.Lidgren.LidgrenNetConnectionId connectionId, Lidgren.Network.NetConnection& connection)
		System.Collections.Generic.Dictionary`2<Stunlock.Network.Lidgren.LidgrenNetConnectionId,Lidgren.Network.NetConnection> _ConnectionIdToConnection = this._ConnectionIdToConnection

		System.Boolean boolean = _ConnectionIdToConnection.TryGetValue()
		return boolean
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.Lidgren.LidgrenServer/NetConnectionLookup
	System.Boolean TryGetConnection(Stunlock.Network.NetConnectionId connectionId, Lidgren.Network.NetConnection& connection)
		ulong local3 = 0

		if (connectionId != 0)
		    //UNKNOWN CLASS OFFSET READ HERE
		    //UNKNOWN CLASS OFFSET READ HERE
		    ulong local4 = 0

		    if (connectionId != 0)
		        //UNKNOWN CLASS OFFSET READ HERE

		        if ( == LidgrenNetConnectionId)
		        else
		            ulong local5 = 0
		        endif
                

		        if (connectionId == 0)
                    goto INSN_184577DE8
                endif
		        System.Collections.Generic.Dictionary`2<Stunlock.Network.Lidgren.LidgrenNetConnectionId,Lidgren.Network.NetConnection> _ConnectionIdToConnection = this._ConnectionIdToConnection

		        System.Boolean boolean = _ConnectionIdToConnection.TryGetValue()
		    else
		        connection. = local3
		        ulong local9 = 0
		    endif
            
		    return local9
		    throw new System.NullReferenceException()

		    INSN_184577DE8:


