Type: SteamUtils


	Generated Pseudocode:

	Declaring Type: Steamworks.SteamUtils
	static Steamworks.AppId_t GetAppID()
		ulong local0 = 0

		Steamworks.InteropHelp.TestIfAvailableClient()
		System.IntPtr m_pSteamUtils = Steamworks.CSteamAPIContext.m_pSteamUtils

		System.UInt32 iSteamUtils_GetAppID = Steamworks.NativeMethods.ISteamUtils_GetAppID(m_pSteamUtils) //(IntPtr instancePtr)
		return iSteamUtils_GetAppID



	Generated Pseudocode:

	Declaring Type: Steamworks.SteamUtils
	static System.Void SetOverlayNotificationPosition(Steamworks.ENotificationPosition eNotificationPosition)
		System.Int32 local1 = eNotificationPosition.value__
		ulong local2 = 0

		Steamworks.InteropHelp.TestIfAvailableClient()
		System.IntPtr m_pSteamUtils = Steamworks.CSteamAPIContext.m_pSteamUtils
		return



	Generated Pseudocode:

	Declaring Type: Steamworks.SteamUtils
	static System.Boolean InitFilterText(System.UInt32 unFilterOptions)
		ulong local1 = 0

		Steamworks.InteropHelp.TestIfAvailableClient()
		System.IntPtr m_pSteamUtils = Steamworks.CSteamAPIContext.m_pSteamUtils
		System.Boolean local11 = constant10 != 0
		return local11



	Generated Pseudocode:

	Declaring Type: Steamworks.SteamUtils
	static System.Int32 FilterText(Steamworks.ETextFilteringContext eContext, Steamworks.CSteamID sourceSteamID, System.String pchInputMessage, System.String& pchOutFilteredText, System.UInt32 nByteSizeOutFilteredText)
		. = 18446744073709551614
		ulong local5 = 0
		ulong local6 = 0

		Steamworks.InteropHelp.TestIfAvailableClient()

		System.IntPtr intPtr = System.Runtime.InteropServices.Marshal.AllocHGlobal()
		Steamworks.InteropHelp/UTF8StringHandle uTF8StringHandle = new Steamworks.InteropHelp/UTF8StringHandle()

		uTF8StringHandle..ctor(pchInputMessage) //(String str)
		System.IntPtr m_pSteamUtils = Steamworks.CSteamAPIContext.m_pSteamUtils

		if (uTF8StringHandle != 0)

		    uTF8StringHandle.DangerousAddRef()

		    if ( != 0)

		        uTF8StringHandle.DangerousRelease()
		    endif
            
		    m_pSteamUtils = intPtr

		    System.String string = Steamworks.InteropHelp.PtrToStringUTF8(m_pSteamUtils) //(IntPtr nativeUtf8)
		    pchOutFilteredText. = local5

		    System.Runtime.InteropServices.Marshal.FreeHGlobal(intPtr) //(IntPtr hglobal)

		    if (uTF8StringHandle == 0)
                goto INSN_183763B6D
            endif

		    INSN_183763B6D:

		    if (constant32 != 0)
                goto INSN_183763BA8
            endif
		    return local28
		endif
        

		INSN_183763BA8:


