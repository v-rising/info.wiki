Type: SteamFriends


	Generated Pseudocode:

	Declaring Type: Steamworks.SteamFriends
	static System.String GetPersonaName()
		ulong local0 = 0

		Steamworks.InteropHelp.TestIfAvailableClient()
		System.IntPtr m_pSteamFriends = Steamworks.CSteamAPIContext.m_pSteamFriends

		System.String string = Steamworks.InteropHelp.PtrToStringUTF8({'constant10' (constant value of type System.IntPtr)}) //(IntPtr nativeUtf8)
		return string



	Generated Pseudocode:

	Declaring Type: Steamworks.SteamFriends
	static System.Int32 GetFriendCount(Steamworks.EFriendFlags iFriendFlags)
		System.Int32 local1 = iFriendFlags.value__
		ulong local2 = 0

		Steamworks.InteropHelp.TestIfAvailableClient()
		System.IntPtr m_pSteamFriends = Steamworks.CSteamAPIContext.m_pSteamFriends
		return constant10



	Generated Pseudocode:

	Declaring Type: Steamworks.SteamFriends
	static Steamworks.CSteamID GetFriendByIndex(System.Int32 iFriend, Steamworks.EFriendFlags iFriendFlags)
		System.Int32 local2 = iFriendFlags.value__
		ulong local3 = 0

		Steamworks.InteropHelp.TestIfAvailableClient()
		System.IntPtr m_pSteamFriends = Steamworks.CSteamAPIContext.m_pSteamFriends
		return constant13



	Generated Pseudocode:

	Declaring Type: Steamworks.SteamFriends
	static System.String GetFriendPersonaName(Steamworks.CSteamID steamIDFriend)
		ulong local1 = 0

		Steamworks.InteropHelp.TestIfAvailableClient()
		System.IntPtr m_pSteamFriends = Steamworks.CSteamAPIContext.m_pSteamFriends

		System.String string = Steamworks.InteropHelp.PtrToStringUTF8({'constant10' (constant value of type System.IntPtr)}) //(IntPtr nativeUtf8)
		return string



	Generated Pseudocode:

	Declaring Type: Steamworks.SteamFriends
	static System.Boolean SetRichPresence(System.String pchKey, System.String pchValue)
		ulong local4 = 0
		ulong local5 = 0

		Steamworks.InteropHelp.TestIfAvailableClient()
		Steamworks.InteropHelp/UTF8StringHandle uTF8StringHandle = new Steamworks.InteropHelp/UTF8StringHandle()

		uTF8StringHandle..ctor(pchKey) //(String str)
		Steamworks.InteropHelp/UTF8StringHandle uTF8StringHandle2 = new Steamworks.InteropHelp/UTF8StringHandle()

		uTF8StringHandle2..ctor(pchValue) //(String str)
		System.IntPtr m_pSteamFriends = Steamworks.CSteamAPIContext.m_pSteamFriends

		if (uTF8StringHandle != 0)

		    uTF8StringHandle.DangerousAddRef()

		    if (uTF8StringHandle2 == 0)
                goto INSN_184F1A62A
            endif

		    uTF8StringHandle2.DangerousAddRef()

		    if ( != 0)

		        uTF8StringHandle.DangerousRelease()
		    endif
            

		    if ( == 0)
                goto INSN_184F1A565
            endif

		    uTF8StringHandle2.DangerousRelease()

		    INSN_184F1A565:
		    System.Boolean local27 = constant15 != 0

		    if (uTF8StringHandle2 == 0)
                goto INSN_184F1A5AC
            endif

		    INSN_184F1A5AC:

		    if (local19 != 0)
                goto INSN_184F1A641
            endif

		    if (local29 == 0)
                goto INSN_184F1A5CA
            endif
		    System.UInt32 local31 = local29 - 1

		    if ( != 54)
                goto INSN_184F1A5CA
            endif

		    INSN_184F1A5CA:

		    if (uTF8StringHandle == 0)
                goto INSN_184F1A5EF
            endif

		    INSN_184F1A5EF:

		    if (local19 != 0)
                goto INSN_184F1A64C
            endif
		    return local3
		endif
        

		INSN_184F1A62A:

		INSN_184F1A641:

		INSN_184F1A64C:



	Generated Pseudocode:

	Declaring Type: Steamworks.SteamFriends
	static System.Void ClearRichPresence()
		ulong local0 = 0

		Steamworks.InteropHelp.TestIfAvailableClient()
		System.IntPtr m_pSteamFriends = Steamworks.CSteamAPIContext.m_pSteamFriends
		return



	Generated Pseudocode:

	Declaring Type: Steamworks.SteamFriends
	static System.String GetFriendRichPresence(Steamworks.CSteamID steamIDFriend, System.String pchKey)
		ulong local3 = 0
		ulong local4 = 0

		Steamworks.InteropHelp.TestIfAvailableClient()
		Steamworks.InteropHelp/UTF8StringHandle uTF8StringHandle = new Steamworks.InteropHelp/UTF8StringHandle()

		uTF8StringHandle..ctor(pchKey) //(String str)
		System.IntPtr m_pSteamFriends = Steamworks.CSteamAPIContext.m_pSteamFriends

		if (uTF8StringHandle != 0)

		    uTF8StringHandle.DangerousAddRef()

		    if ( != 0)

		        uTF8StringHandle.DangerousRelease()
		    endif
            

		    System.String string = Steamworks.InteropHelp.PtrToStringUTF8({'constant13' (constant value of type System.IntPtr)}) //(IntPtr nativeUtf8)

		    if (uTF8StringHandle == 0)
                goto INSN_184F1A299
            endif

		    INSN_184F1A299:

		    if (local16 != 0)
                goto INSN_184F1A2C9
            endif
		    return string
		endif
        

		INSN_184F1A2C9:


