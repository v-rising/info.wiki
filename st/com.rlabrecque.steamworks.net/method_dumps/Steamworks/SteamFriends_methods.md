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
                goto INSN_18375F0BA
            endif

		    uTF8StringHandle2.DangerousAddRef()

		    if ( != 0)

		        uTF8StringHandle.DangerousRelease()
		    endif
            

		    if ( == 0)
                goto INSN_18375EFF5
            endif

		    uTF8StringHandle2.DangerousRelease()

		    INSN_18375EFF5:
		    System.Boolean local27 = constant15 != 0

		    if (uTF8StringHandle2 == 0)
                goto INSN_18375F03C
            endif

		    INSN_18375F03C:

		    if (local19 != 0)
                goto INSN_18375F0D1
            endif

		    if (local29 == 0)
                goto INSN_18375F05A
            endif
		    System.UInt32 local31 = local29 - 1

		    if ( != 54)
                goto INSN_18375F05A
            endif

		    INSN_18375F05A:

		    if (uTF8StringHandle == 0)
                goto INSN_18375F07F
            endif

		    INSN_18375F07F:

		    if (local19 != 0)
                goto INSN_18375F0DC
            endif
		    return local3
		endif
        

		INSN_18375F0BA:

		INSN_18375F0D1:

		INSN_18375F0DC:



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
                goto INSN_18375ED29
            endif

		    INSN_18375ED29:

		    if (local16 != 0)
                goto INSN_18375ED59
            endif
		    return string
		endif
        

		INSN_18375ED59:


