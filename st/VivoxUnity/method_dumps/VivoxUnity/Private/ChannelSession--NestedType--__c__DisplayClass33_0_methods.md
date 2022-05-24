Type: <>c__DisplayClass33_0


	Generated Pseudocode:

	Declaring Type: VivoxUnity.Private.ChannelSession/<>c__DisplayClass33_0
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: VivoxUnity.Private.ChannelSession/<>c__DisplayClass33_0
	System.Void <BeginConnect>b__0(System.IAsyncResult result)
		ulong local4 = 0

		VivoxUnity.VxClient instance = VivoxUnity.VxClient.Instance

		vx_resp_base_t vx_resp_base_t = instance.EndIssueRequest(result) //(IAsyncResult result)
		VivoxUnity.AsyncNoResult asyncNoResult = this.ar

		asyncNoResult.SetComplete()
		ulong local10 = 0

		VivoxUnity.VivoxDebug instance2 = VivoxUnity.VivoxDebug.Instance

		System.Type type = local10.GetType()

		System.String name = type.Name

		System.String string = System.String.Format()

		instance2.VxExceptionMessage(string) //(String message)
		ulong local19 = 0

		instance2.AudioState = local19
		ulong local21 = 0

		instance2.TextState = local21

		instance2.SetComplete()
		ulong local23 = 0

		VivoxUnity.VivoxDebug instance3 = VivoxUnity.VivoxDebug.Instance

		if (instance3.throwInternalExcepetions == False)
		    return
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()
		endif
        


