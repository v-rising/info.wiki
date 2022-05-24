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
                    goto INSN_184474644
                endif
		    endif
            
		    local25[0] = "SteamLog ["

		    if ("SteamLog [" == 0)
                goto INSN_184473F59
            endif

		    if ("SteamLog [" == 0)
                goto INSN_184474662
            endif

		    INSN_184473F59:
		    local25[1] = "SteamLog ["

		    if (" " == 0)
                goto INSN_184473F9D
            endif

		    if (" " == 0)
                goto INSN_184474680
            endif

		    INSN_184473F9D:
		    local25[2] = " "

		    if (" " == 0)
                goto INSN_184474014
            endif

		    if (" " == 0)
                goto INSN_18447469E
            endif

		    INSN_184474014:
		    local25[3] = " "

		    if ("] " == 0)
                goto INSN_184474058
            endif

		    if ("] " == 0)
                goto INSN_1844746BC
            endif

		    INSN_184474058:
		    local25[4] = "] "

		    if (string == 0)
                goto INSN_18447408E
            endif

		    if ("] " == 0)
                goto INSN_1844746DA
            endif

		    INSN_18447408E:
		    local25[5] = string

		    System.String string8 = System.String.Concat(local25) //(String[] values)

		    Stunlock.Network.Steam.Wrapper.SteamNetworkLog.Warning(string8) //(String message)
		    System.Int64 local31 = 6
		    System.String[] local32 = new System.String[6]

		    if ("SteamLog [" == 0)
                goto INSN_184474108
            endif

		    if ("SteamLog [" == 0)
                goto INSN_184474707
            endif

		    INSN_184474108:
		    local32[0] = "SteamLog ["

		    if ("SteamLog [" == 0)
                goto INSN_18447417F
            endif

		    if ("SteamLog [" == 0)
                goto INSN_184474725
            endif

		    INSN_18447417F:
		    local32[1] = "SteamLog ["

		    if (" " == 0)
                goto INSN_1844741C3
            endif

		    if (" " == 0)
                goto INSN_184474743
            endif

		    INSN_1844741C3:
		    local32[2] = " "

		    if (" " == 0)
                goto INSN_18447423A
            endif

		    if (" " == 0)
                goto INSN_184474761
            endif

		    INSN_18447423A:
		    local32[3] = " "

		    if ("] " == 0)
                goto INSN_18447427E
            endif

		    if ("] " == 0)
                goto INSN_18447477F
            endif

		    INSN_18447427E:
		    local32[4] = "] "

		    if (string == 0)
                goto INSN_1844742B4
            endif

		    if ("] " == 0)
                goto INSN_18447479D
            endif

		    INSN_1844742B4:
		    local32[5] = string

		    System.String string9 = System.String.Concat(local32) //(String[] values)

		    Stunlock.Network.Steam.Wrapper.SteamNetworkLog.Info(string9) //(String message)
		else
		    System.Int64 local38 = 6
		    System.String[] local39 = new System.String[6]

		    if ("SteamLog [" != 0)

		        if ("SteamLog [" == 0)
                    goto INSN_1844747CA
                endif
		    endif
            
		    local39[0] = "SteamLog ["

		    if ("SteamLog [" == 0)
                goto INSN_1844743A5
            endif

		    if ("SteamLog [" == 0)
                goto INSN_1844747E8
            endif

		    INSN_1844743A5:
		    local39[1] = "SteamLog ["

		    if (" " == 0)
                goto INSN_1844743E9
            endif

		    if (" " == 0)
                goto INSN_184474806
            endif

		    INSN_1844743E9:
		    local39[2] = " "

		    if (" " == 0)
                goto INSN_184474460
            endif

		    if (" " == 0)
                goto INSN_184474824
            endif

		    INSN_184474460:
		    local39[3] = " "

		    if ("] " == 0)
                goto INSN_1844744A4
            endif

		    if ("] " == 0)
                goto INSN_184474842
            endif

		    INSN_1844744A4:
		    local39[4] = "] "

		    if (string == 0)
                goto INSN_1844744DA
            endif

		    if ("] " == 0)
                goto INSN_184474860
            endif

		    INSN_1844744DA:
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

		INSN_184474644:
		throw new System.IndexOutOfRangeException()

		INSN_184474662:
		throw new System.IndexOutOfRangeException()

		INSN_184474680:
		throw new System.IndexOutOfRangeException()

		INSN_18447469E:
		throw new System.IndexOutOfRangeException()

		INSN_1844746BC:
		throw new System.IndexOutOfRangeException()

		INSN_1844746DA:
		throw new System.IndexOutOfRangeException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_184474707:
		throw new System.IndexOutOfRangeException()

		INSN_184474725:
		throw new System.IndexOutOfRangeException()

		INSN_184474743:
		throw new System.IndexOutOfRangeException()

		INSN_184474761:
		throw new System.IndexOutOfRangeException()

		INSN_18447477F:
		throw new System.IndexOutOfRangeException()

		INSN_18447479D:
		throw new System.IndexOutOfRangeException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_1844747CA:
		throw new System.IndexOutOfRangeException()

		INSN_1844747E8:
		throw new System.IndexOutOfRangeException()

		INSN_184474806:
		throw new System.IndexOutOfRangeException()

		INSN_184474824:
		throw new System.IndexOutOfRangeException()

		INSN_184474842:
		throw new System.IndexOutOfRangeException()

		INSN_184474860:
		throw new System.IndexOutOfRangeException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()


