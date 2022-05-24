Type: <>c__DisplayClass36_2


	Generated Pseudocode:

	Declaring Type: VivoxUnity.Private.ChannelSession/<>c__DisplayClass36_2
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: VivoxUnity.Private.ChannelSession/<>c__DisplayClass36_2
	System.Void <BeginSetAudioConnected>b__1(System.IAsyncResult result)
		ulong local4 = 0

		VivoxUnity.VxClient instance = VivoxUnity.VxClient.Instance

		vx_resp_base_t vx_resp_base_t = instance.EndIssueRequest(result) //(IAsyncResult result)
		VivoxUnity.Private.ChannelSession/<>c__DisplayClass36_0 cS$<>8__locals2 = this.CS$<>8__locals2
		VivoxUnity.AsyncNoResult asyncNoResult = cS$<>8__locals2.ar

		asyncNoResult.SetComplete()
		ulong local11 = 0

		VivoxUnity.VivoxDebug instance2 = VivoxUnity.VivoxDebug.Instance

		System.Type type = local11.GetType()

		System.String name = type.Name

		System.String string = System.String.Format()

		instance2.VxExceptionMessage(string) //(String message)
		System.Int32 debugLocation = instance2.debugLocation

		debugLocation.SetComplete()
		ulong local21 = 0

		VivoxUnity.VivoxDebug instance3 = VivoxUnity.VivoxDebug.Instance

		if (instance3.throwInternalExcepetions == False)
		    return
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()
		endif
        


