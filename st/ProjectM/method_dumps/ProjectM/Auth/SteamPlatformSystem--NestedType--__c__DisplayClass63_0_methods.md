Type: <>c__DisplayClass63_0


	Generated Pseudocode:

	Declaring Type: ProjectM.Auth.SteamPlatformSystem/<>c__DisplayClass63_0
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Auth.SteamPlatformSystem/<>c__DisplayClass63_0
	System.Void <GetEncryptedAppTicket>b__0(Steamworks.EncryptedAppTicketResponse_t param, System.Boolean bIOFailure)
		Steamworks.EResult local3 = param.m_eResult
		ProjectM.Auth.SteamPlatformSystem <>4__this = this.<>4__this

		if (bIOFailure == False)

		    if (local3 != 1)

		        System.String logHeader = <>4__this.LogHeader

		        System.String string = System.String.Format("{0} OnEncryptedAppTicketResponse - Result Error! ({1})", logHeader, logHeader) //(String format, Object arg0, Object arg1)

		        UnityEngine.Debug.LogError(string) //(Object message)
		        System.Action`2<System.Byte[],ProjectM.Auth.SteamPlatformSystem/PlatformError> callback = this.callback
		    else

		        System.String logHeader2 = <>4__this.LogHeader

		        System.String string2 = System.String.Concat(logHeader2, " OnEncryptedAppTicketResponse - Success!") //(String str0, String str1)

		        UnityEngine.Debug.Log(string2) //(Object message)
		        ProjectM.Auth.SteamPlatformSystem <>4__this2 = this.<>4__this
		        System.Byte[] _AppTicketDownloadBuffer = <>4__this2._AppTicketDownloadBuffer
		        System.Int32 length = _AppTicketDownloadBuffer.Length

		        System.Boolean encryptedAppTicket = Steamworks.SteamUser.GetEncryptedAppTicket()
		        ProjectM.Auth.SteamPlatformSystem <>4__this3 = this.<>4__this

		        if (encryptedAppTicket != False)
                    goto INSN_1847CBC03
                endif

		        System.String logHeader3 = <>4__this3.LogHeader

		        System.String string3 = System.String.Concat(logHeader3, " GetEncryptedAppTicket - Failed!") //(String str0, String str1)

		        UnityEngine.Debug.LogError(string3) //(Object message)
		        System.Action`2<System.Byte[],ProjectM.Auth.SteamPlatformSystem/PlatformError> callback2 = this.callback
		    endif
            
		    System.Int32 2 = 2

		    callback2.Invoke()
		    return

		    INSN_1847CBC03:

		    System.String logHeader4 = callback2.LogHeader

		    System.String string4 = System.String.Concat(logHeader4, " GetEncryptedAppTicket - Success!") //(String str0, String str1)

		    UnityEngine.Debug.Log(string4) //(Object message)
		    System.Byte[] local35 = new System.Byte[0]

		    System.Array.Copy()
		endif
        

		System.String logHeader5 = <>4__this.LogHeader

		System.String string5 = System.String.Concat(logHeader5, " OnEncryptedAppTicketResponse - IO Failure!") //(String str0, String str1)

		UnityEngine.Debug.LogError(string5) //(Object message)
		System.Action`2<System.Byte[],ProjectM.Auth.SteamPlatformSystem/PlatformError> callback3 = this.callback
		System.Int32 1 = 1
		throw new System.NullReferenceException()


