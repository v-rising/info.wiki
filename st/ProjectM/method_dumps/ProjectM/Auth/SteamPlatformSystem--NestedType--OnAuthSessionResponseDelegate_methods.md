Type: OnAuthSessionResponseDelegate


	Generated Pseudocode:

	Declaring Type: ProjectM.Auth.SteamPlatformSystem/OnAuthSessionResponseDelegate
	System.Void .ctor(System.Object object, System.IntPtr method)
		this.method_ptr = constant1
		this.method = method
		this.m_target = object



	Generated Pseudocode:

	Declaring Type: ProjectM.Auth.SteamPlatformSystem/OnAuthSessionResponseDelegate
	System.Void Invoke(System.UInt64 platformId, ProjectM.Auth.AuthSessionResponseEnum response, ProjectM.Shared.UserContentFlags userContent)
		System.Delegate[] delegates = this.delegates
		System.Int32 local5 = userContent.value__
		System.Int32 local6 = response.value__

		if (delegates != 0)
		    System.Int32 length = delegates.Length
		else
		    System.Int64 local8 = 1
		endif
        
		ulong local9 = 0

		if (local8 == 0)
            goto INSN_1847C8E95
        endif
		System.Int64 local11 = 0xFFFF

		if ( != local11)
            goto INSN_1847C8C5E
        endif
		throw new System.ExecutionEngineException()

		INSN_1847C8C5E:

		if (local12 == 0)
            goto INSN_1847C8C87
        endif

		if ( != 3)
            goto INSN_1847C8E55
        endif

		INSN_1847C8C87:

		if ( == 0)
            goto INSN_1847C8E55
        endif
		System.Int64 local13 = 0xFFFF

		if ( == local13)
            goto INSN_1847C8E55
        endif
		  = local13.

		if (platformId != 1)
            goto INSN_1847C8E55
        endif

		if ( == 0)
            goto INSN_1847C8E55
        endif

		if (local13 == 0)
            goto INSN_1847C8D92
        endif

		if (local13 == 0)
            goto INSN_1847C8D7F
        endif
		ulong local14 = 0

		if (local14 >= local5)
            goto INSN_1847C8D27
        endif
		local14 += local14

		if (constant12 == )
            goto INSN_1847C8D63
        endif
		local14 += 1

		INSN_1847C8D27:
		  = local14.

		INSN_1847C8D63:
		platformId += platformId
		 += 312
		 += 

		INSN_1847C8D7F:
		 += 20
		 += constant14

		INSN_1847C8D92:

		if (constant14 == 0)
            goto INSN_1847C8E22
        endif
		ulong local15 = 0

		if (local15 >= constant13)
            goto INSN_1847C8DD9
        endif
		local15 += local15

		if (constant16 == constant14)
            goto INSN_1847C8E06
        endif
		local15 += 1

		INSN_1847C8DD9:

		INSN_1847C8E06:
		local6 += local6
		 += 312
		 += 

		INSN_1847C8E22:
		 += 312
		 += constant17
		//UNKNOWN CLASS OFFSET READ HERE

		INSN_1847C8E55:
		local9 += 1

		INSN_1847C8E95:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Auth.SteamPlatformSystem/OnAuthSessionResponseDelegate
	System.IAsyncResult BeginInvoke(System.UInt64 platformId, ProjectM.Auth.AuthSessionResponseEnum response, ProjectM.Shared.UserContentFlags userContent, System.AsyncCallback callback, System.Object object)
		ulong local6 = 0
		return local6



	Generated Pseudocode:

	Declaring Type: ProjectM.Auth.SteamPlatformSystem/OnAuthSessionResponseDelegate
	System.Void EndInvoke(System.IAsyncResult result)


