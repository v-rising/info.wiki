Type: <>c__DisplayClass35_0


	Generated Pseudocode:

	Declaring Type: VivoxUnity.Private.ChannelSession/<>c__DisplayClass35_0
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: VivoxUnity.Private.ChannelSession/<>c__DisplayClass35_0
	System.Void <Disconnect>b__0(System.IAsyncResult result)
		ulong local4 = 0

		VivoxUnity.VxClient instance = VivoxUnity.VxClient.Instance

		vx_resp_base_t vx_resp_base_t = instance.EndIssueRequest(result) //(IAsyncResult result)
		VivoxUnity.Private.ChannelSession <>4__this = this.<>4__this
		VivoxUnity.Private.LoginSession _loginSession = <>4__this._loginSession

		VivoxUnity.ChannelId key = <>4__this.Key

		_loginSession.ClearTransmittingChannel(key) //(ChannelId channelId)
		VivoxUnity.AsyncNoResult asyncNoResult = this.ar

		asyncNoResult.SetComplete()
		ulong local15 = 0

		VivoxUnity.VivoxDebug instance2 = VivoxUnity.VivoxDebug.Instance

		System.Type type = local15.GetType()

		System.String name = type.Name

		System.String string = System.String.Format()

		instance2.VxExceptionMessage(string) //(String message)

		instance2.SetComplete()
		ulong local24 = 0

		VivoxUnity.VivoxDebug instance3 = VivoxUnity.VivoxDebug.Instance

		if (instance3.throwInternalExcepetions == False)
		    return
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()
		endif
        


