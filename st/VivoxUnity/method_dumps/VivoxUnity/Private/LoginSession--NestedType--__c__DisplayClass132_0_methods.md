Type: <>c__DisplayClass132_0


	Generated Pseudocode:

	Declaring Type: VivoxUnity.Private.LoginSession/<>c__DisplayClass132_0
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: VivoxUnity.Private.LoginSession/<>c__DisplayClass132_0
	System.Void <SetAllSessionsTransmitting>b__0(System.IAsyncResult result)
		ulong local4 = 0

		VivoxUnity.VxClient instance = VivoxUnity.VxClient.Instance

		vx_resp_base_t vx_resp_base_t = instance.EndIssueRequest(result) //(IAsyncResult result)
		ulong local8 = 0

		VivoxUnity.VivoxDebug instance2 = VivoxUnity.VivoxDebug.Instance

		System.Type type = .GetType()

		System.String name = type.Name

		System.String string = System.String.Format()

		instance2.VxExceptionMessage(string) //(String message)
		ulong local16 = 0

		VivoxUnity.VivoxDebug instance3 = VivoxUnity.VivoxDebug.Instance

		if (instance3.throwInternalExcepetions == False)
		    return
		    throw new System.NullReferenceException()
		endif
        


