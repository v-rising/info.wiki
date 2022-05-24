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
            goto INSN_181C12C35
        endif
		System.Int64 local11 = 0xFFFF

		if ( != local11)
            goto INSN_181C129FE
        endif
		throw new System.ExecutionEngineException()

		INSN_181C129FE:

		if (local12 == 0)
            goto INSN_181C12A27
        endif

		if ( != 3)
            goto INSN_181C12BF5
        endif

		INSN_181C12A27:

		if ( == 0)
            goto INSN_181C12BF5
        endif
		System.Int64 local13 = 0xFFFF

		if ( == local13)
            goto INSN_181C12BF5
        endif
		  = local13.

		if (platformId != 1)
            goto INSN_181C12BF5
        endif

		if ( == 0)
            goto INSN_181C12BF5
        endif

		if (local13 == 0)
            goto INSN_181C12B32
        endif

		if (local13 == 0)
            goto INSN_181C12B1F
        endif
		ulong local14 = 0

		if (local14 >= local5)
            goto INSN_181C12AC7
        endif
		local14 += local14

		if (constant12 == )
            goto INSN_181C12B03
        endif
		local14 += 1

		INSN_181C12AC7:
		  = local14.

		INSN_181C12B03:
		platformId += platformId
		 += 312
		 += 

		INSN_181C12B1F:
		 += 20
		 += constant14

		INSN_181C12B32:

		if (constant14 == 0)
            goto INSN_181C12BC2
        endif
		ulong local15 = 0

		if (local15 >= constant13)
            goto INSN_181C12B79
        endif
		local15 += local15

		if (constant16 == constant14)
            goto INSN_181C12BA6
        endif
		local15 += 1

		INSN_181C12B79:

		INSN_181C12BA6:
		local6 += local6
		 += 312
		 += 

		INSN_181C12BC2:
		 += 312
		 += constant17
		//UNKNOWN CLASS OFFSET READ HERE

		INSN_181C12BF5:
		local9 += 1

		INSN_181C12C35:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Auth.SteamPlatformSystem/OnAuthSessionResponseDelegate
	System.IAsyncResult BeginInvoke(System.UInt64 platformId, ProjectM.Auth.AuthSessionResponseEnum response, ProjectM.Shared.UserContentFlags userContent, System.AsyncCallback callback, System.Object object)
		ulong local6 = 0
		return local6



	Generated Pseudocode:

	Declaring Type: ProjectM.Auth.SteamPlatformSystem/OnAuthSessionResponseDelegate
	System.Void EndInvoke(System.IAsyncResult result)


