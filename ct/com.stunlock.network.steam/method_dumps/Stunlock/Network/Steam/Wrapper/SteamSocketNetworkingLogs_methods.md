Type: SteamSocketNetworkingLogs


	Generated Pseudocode:

	Declaring Type: Stunlock.Network.Steam.Wrapper.SteamSocketNetworkingLogs
	static System.Boolean get_Initialized()
		return SteamSocketNetworkingLogs



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.Steam.Wrapper.SteamSocketNetworkingLogs
	static System.Void InitializeLogging(Steamworks.ESteamNetworkingSocketsDebugOutputType logLevel, System.Boolean captureSteamAPILogs, System.Boolean captureSteamNetworkingLogs)
		System.Int32 local3 = logLevel.value__
		ulong local4 = 0

		Stunlock.Network.Steam.Wrapper.SteamSocketNetworkingLogs.Shutdown()

		if (local3 != 0)
		    Stunlock.Network.Steam.Wrapper.Native/LogOutputCallback logOutputCallback = new Stunlock.Network.Steam.Wrapper.Native/LogOutputCallback()
		    logOutputCallback.method_ptr = OnLog
		    logOutputCallback.method = OnLog
		    . = logOutputCallback
		      = .
		    captureSteamNetworkingLogs = captureSteamAPILogs
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.Steam.Wrapper.SteamSocketNetworkingLogs
	static System.Void Shutdown()
		ulong local1 = 0

		Stunlock.Network.Steam.Wrapper.SteamNetworkLog.Exception()

		if (local1 == 0)
		    return
		endif
        



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.Steam.Wrapper.SteamSocketNetworkingLogs
	static System.Void OnLog(Stunlock.Network.Steam.Wrapper.LogSource source, Steamworks.ESteamNetworkingSocketsDebugOutputType type, System.IntPtr messagePtr)

		System.String string = System.Runtime.InteropServices.Marshal.PtrToStringAnsi(messagePtr) //(IntPtr ptr)

		if (constant15 <= 8)
		    messagePtr += constant17
		    System.Int64 local6 = 6
		    System.String[] local7 = new System.String[6]
		    local7[0] = "SteamLog ["

		    System.String string2 = local7.ToString()
		    local9 = local7
		    local7[1] = string2
		    local7[2] = " "

		    System.String string3 = local9.ToString()
		    local11 = local9
		    local7[3] = string3
		    local7[4] = "] "
		    local7[5] = string

		    System.String string4 = System.String.Concat(local7) //(String[] values)

		    UnityEngine.Debug.LogError(string4) //(Object message)
		    System.Int64 local15 = 6
		    System.String[] local16 = new System.String[6]
		    local16[0] = "SteamLog ["

		    System.String string5 = local16.ToString()
		    local18 = local16
		    local16[1] = string5
		    local16[2] = " "

		    System.String string6 = local18.ToString()
		    local20 = local18
		    local16[3] = string6
		    local16[4] = "] "
		    local16[5] = string

		    System.String string7 = System.String.Concat(local16) //(String[] values)

		    Stunlock.Network.Steam.Wrapper.SteamNetworkLog.Error(string7) //(String message)
		    System.Int64 local24 = 6
		    System.String[] local25 = new System.String[6]

		    if ("SteamLog [" != 0)

		        if ("SteamLog [" == 0)
                    goto INSN_185D7E1F4
                endif
		    endif
            
		    local25[0] = "SteamLog ["

		    if ("SteamLog [" == 0)
                goto INSN_185D7DB09
            endif

		    if ("SteamLog [" == 0)
                goto INSN_185D7E212
            endif

		    INSN_185D7DB09:
		    local25[1] = "SteamLog ["

		    if (" " == 0)
                goto INSN_185D7DB4D
            endif

		    if (" " == 0)
                goto INSN_185D7E230
            endif

		    INSN_185D7DB4D:
		    local25[2] = " "

		    if (" " == 0)
                goto INSN_185D7DBC4
            endif

		    if (" " == 0)
                goto INSN_185D7E24E
            endif

		    INSN_185D7DBC4:
		    local25[3] = " "

		    if ("] " == 0)
                goto INSN_185D7DC08
            endif

		    if ("] " == 0)
                goto INSN_185D7E26C
            endif

		    INSN_185D7DC08:
		    local25[4] = "] "

		    if (string == 0)
                goto INSN_185D7DC3E
            endif

		    if ("] " == 0)
                goto INSN_185D7E28A
            endif

		    INSN_185D7DC3E:
		    local25[5] = string

		    System.String string8 = System.String.Concat(local25) //(String[] values)

		    Stunlock.Network.Steam.Wrapper.SteamNetworkLog.Warning(string8) //(String message)
		    System.Int64 local31 = 6
		    System.String[] local32 = new System.String[6]

		    if ("SteamLog [" == 0)
                goto INSN_185D7DCB8
            endif

		    if ("SteamLog [" == 0)
                goto INSN_185D7E2B7
            endif

		    INSN_185D7DCB8:
		    local32[0] = "SteamLog ["

		    if ("SteamLog [" == 0)
                goto INSN_185D7DD2F
            endif

		    if ("SteamLog [" == 0)
                goto INSN_185D7E2D5
            endif

		    INSN_185D7DD2F:
		    local32[1] = "SteamLog ["

		    if (" " == 0)
                goto INSN_185D7DD73
            endif

		    if (" " == 0)
                goto INSN_185D7E2F3
            endif

		    INSN_185D7DD73:
		    local32[2] = " "

		    if (" " == 0)
                goto INSN_185D7DDEA
            endif

		    if (" " == 0)
                goto INSN_185D7E311
            endif

		    INSN_185D7DDEA:
		    local32[3] = " "

		    if ("] " == 0)
                goto INSN_185D7DE2E
            endif

		    if ("] " == 0)
                goto INSN_185D7E32F
            endif

		    INSN_185D7DE2E:
		    local32[4] = "] "

		    if (string == 0)
                goto INSN_185D7DE64
            endif

		    if ("] " == 0)
                goto INSN_185D7E34D
            endif

		    INSN_185D7DE64:
		    local32[5] = string

		    System.String string9 = System.String.Concat(local32) //(String[] values)

		    Stunlock.Network.Steam.Wrapper.SteamNetworkLog.Info(string9) //(String message)
		else
		    System.Int64 local38 = 6
		    System.String[] local39 = new System.String[6]

		    if ("SteamLog [" != 0)

		        if ("SteamLog [" == 0)
                    goto INSN_185D7E37A
                endif
		    endif
            
		    local39[0] = "SteamLog ["

		    if ("SteamLog [" == 0)
                goto INSN_185D7DF55
            endif

		    if ("SteamLog [" == 0)
                goto INSN_185D7E398
            endif

		    INSN_185D7DF55:
		    local39[1] = "SteamLog ["

		    if (" " == 0)
                goto INSN_185D7DF99
            endif

		    if (" " == 0)
                goto INSN_185D7E3B6
            endif

		    INSN_185D7DF99:
		    local39[2] = " "

		    if (" " == 0)
                goto INSN_185D7E010
            endif

		    if (" " == 0)
                goto INSN_185D7E3D4
            endif

		    INSN_185D7E010:
		    local39[3] = " "

		    if ("] " == 0)
                goto INSN_185D7E054
            endif

		    if ("] " == 0)
                goto INSN_185D7E3F2
            endif

		    INSN_185D7E054:
		    local39[4] = "] "

		    if (string == 0)
                goto INSN_185D7E08A
            endif

		    if ("] " == 0)
                goto INSN_185D7E410
            endif

		    INSN_185D7E08A:
		    local39[5] = string

		    System.String string10 = System.String.Concat(local39) //(String[] values)

		    UnityEngine.Debug.Log(string10) //(Object message)
		endif
        

		Stunlock.Network.Steam.Wrapper.SteamNetworkLog.Exception()
		return
		throw new System.IndexOutOfRangeException()
		throw new System.IndexOutOfRangeException()
		throw new System.IndexOutOfRangeException()
		throw new System.IndexOutOfRangeException()
		throw new System.IndexOutOfRangeException()
		throw new System.IndexOutOfRangeException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.IndexOutOfRangeException()
		throw new System.IndexOutOfRangeException()
		throw new System.IndexOutOfRangeException()
		throw new System.IndexOutOfRangeException()
		throw new System.IndexOutOfRangeException()
		throw new System.IndexOutOfRangeException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_185D7E1F4:
		throw new System.IndexOutOfRangeException()

		INSN_185D7E212:
		throw new System.IndexOutOfRangeException()

		INSN_185D7E230:
		throw new System.IndexOutOfRangeException()

		INSN_185D7E24E:
		throw new System.IndexOutOfRangeException()

		INSN_185D7E26C:
		throw new System.IndexOutOfRangeException()

		INSN_185D7E28A:
		throw new System.IndexOutOfRangeException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_185D7E2B7:
		throw new System.IndexOutOfRangeException()

		INSN_185D7E2D5:
		throw new System.IndexOutOfRangeException()

		INSN_185D7E2F3:
		throw new System.IndexOutOfRangeException()

		INSN_185D7E311:
		throw new System.IndexOutOfRangeException()

		INSN_185D7E32F:
		throw new System.IndexOutOfRangeException()

		INSN_185D7E34D:
		throw new System.IndexOutOfRangeException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_185D7E37A:
		throw new System.IndexOutOfRangeException()

		INSN_185D7E398:
		throw new System.IndexOutOfRangeException()

		INSN_185D7E3B6:
		throw new System.IndexOutOfRangeException()

		INSN_185D7E3D4:
		throw new System.IndexOutOfRangeException()

		INSN_185D7E3F2:
		throw new System.IndexOutOfRangeException()

		INSN_185D7E410:
		throw new System.IndexOutOfRangeException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()


