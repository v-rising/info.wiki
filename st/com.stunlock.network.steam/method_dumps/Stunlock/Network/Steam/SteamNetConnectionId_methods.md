Type: SteamNetConnectionId


	Generated Pseudocode:

	Declaring Type: Stunlock.Network.Steam.SteamNetConnectionId
	System.Void .ctor(Steamworks.HSteamNetConnection id)
		System.UInt32 local2 = id.m_HSteamNetConnection

		base..ctor()
		this.ID = local2
		return



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.Steam.SteamNetConnectionId
	System.Boolean Equals(Stunlock.Network.NetConnectionId other)

		if (other != 0)
		    //UNKNOWN CLASS OFFSET READ HERE
		    ulong local2 = 0

		    if (other != 0)
		        Steamworks.HSteamNetConnection hSteamNetConnection = this.ID
		        //UNKNOWN CLASS OFFSET READ HERE

		        if ( == SteamNetConnectionId)
		        else
		            ulong local5 = 0
		        endif
                
		        //UNKNOWN CLASS OFFSET READ HERE

		        if ( != SteamNetConnectionId)
                    goto INSN_184470ED6
                endif

		        INSN_184470ED6:
		        ulong local6 = 0
		          = other.
		        System.UInt32 local8 = hSteamNetConnection.m_HSteamNetConnection

		        [instruction error - managed method being called is null]
		        return local6
		    endif
            
		    ulong local9 = 0
		    return local9
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.Steam.SteamNetConnectionId
	System.Boolean Equals(System.Object obj)

		if (obj != 0)
		    //UNKNOWN CLASS OFFSET READ HERE
		    //UNKNOWN CLASS OFFSET READ HERE
		    ulong local2 = 0

		    if (obj != 0)
		        //UNKNOWN CLASS OFFSET READ HERE

		        if ( == NetConnectionId)
		        else
		            ulong local4 = 0
		        endif
                

		        if (obj == 0)
                    goto INSN_184471007
                endif

		        System.Object defaultObject = base.GetDefaultObject()
		        return defaultObject
		    endif
            
		    ulong local6 = 0
		    return local6

		    INSN_184471007:



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.Steam.SteamNetConnectionId
	System.Int32 GetHashCode()

		[instruction error - managed method being called is null]
		return 



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.Steam.SteamNetConnectionId
	System.String ToString()
		Steamworks.HSteamNetConnection hSteamNetConnection = this.ID

		System.String string = System.String.Format("{{Steam {0}}}", hSteamNetConnection) //(String format, Object arg0)
		return string


