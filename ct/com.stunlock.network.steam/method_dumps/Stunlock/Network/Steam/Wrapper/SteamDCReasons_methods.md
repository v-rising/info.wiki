Type: SteamDCReasons


	Generated Pseudocode:

	Declaring Type: Stunlock.Network.Steam.Wrapper.SteamDCReasons
	static System.Void .cctor()
		ulong local1 = 0
		System.Collections.Generic.Dictionary`2<System.Int32,Stunlock.Network.ConnectionStatusChangeReason> dictionary = new System.Collections.Generic.Dictionary`2<System.Int32,Stunlock.Network.ConnectionStatusChangeReason>()

		dictionary..ctor()
		. = dictionary

		System.Type typeFromHandle = System.Type.GetTypeFromHandle({'ConnectionStatusChangeReason' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		System.Array values = System.Enum.GetValues(typeFromHandle) //(Type enumType)

		System.Collections.IEnumerator enumerator = values.GetEnumerator()

		if (local1 < local9)
		    local1 += local1
		    local1 += 1
		endif
        
		  = enumerator.

		if (enumerator == 0)
            goto INSN_185D79FFE
        endif

		if (local1 >= local11)
            goto INSN_185D79F4B
        endif
		local1 += local1
		local1 += 1

		INSN_185D79F4B:
		  = local1.
		local13 = local1
		  = .
		local13 += 1000
		throw new System.NullReferenceException()
		endwhile
    
		goto INSN_185D7A29C
    
		local13 += local13
		local14 += constant33
		local13 += local13
		local14 += constant33

		INSN_185D79FFE:
		ulong local16 = 0

		if (local1 == 0)
        goto INSN_185D7A07D
    endif

		if (local16 >= local17)
        goto INSN_185D7A066
    endif
		local16 += local16
		local16 += 1

		INSN_185D7A066:
		  = local16.

		INSN_185D7A07D:

		if (local15 != 0)
        goto INSN_185D7A2A2
    endif
		local1 += local1
		local16 += 312
		local16 += constant47
		  = .
		throw new System.NullReferenceException()
		  = .
		throw new System.NullReferenceException()
		  = .
		throw new System.NullReferenceException()
		  = .
		System.Int64 local28 = 6
		System.Int64 local29 = 0x138D

		.set_Item(local29, local28) //(TKey key, TValue value)
		return
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_185D7A29C:
		throw new System.NullReferenceException()

		INSN_185D7A2A2:



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.Steam.Wrapper.SteamDCReasons
	static System.Void BindReason(Stunlock.Network.ConnectionStatusChangeReason targetReason, Steamworks.ESteamNetConnectionEnd steamReason)
		System.Int32 local2 = steamReason.value__
		  = .

		.set_Item(local2, targetReason) //(TKey key, TValue value)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.Steam.Wrapper.SteamDCReasons
	static Steamworks.ESteamNetConnectionEnd NetToSteamDCReason(Stunlock.Network.ConnectionStatusChangeReason reason)
		return reason



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.Steam.Wrapper.SteamDCReasons
	static Stunlock.Network.ConnectionStatusChangeReason SteamToNetDCReason(Steamworks.ESteamNetConnectionEnd reason)
		System.Int32 local1 = reason.value__
		  = .

		System.Boolean boolean = .TryGetValue()
		ulong local4 = 0
		return local4
		throw new System.NullReferenceException()


