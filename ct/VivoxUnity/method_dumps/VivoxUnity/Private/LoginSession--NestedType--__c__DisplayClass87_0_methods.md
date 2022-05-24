Type: <>c__DisplayClass87_0


	Generated Pseudocode:

	Declaring Type: VivoxUnity.Private.LoginSession/<>c__DisplayClass87_0
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: VivoxUnity.Private.LoginSession/<>c__DisplayClass87_0
	System.Void <BeginLogin>b__0(System.IAsyncResult ar2)
		. = 18446744073709551614
		VivoxUnity.Private.LoginSession <>4__this = this.<>4__this
		VivoxUnity.Client _client = <>4__this._client

		System.String string = _client.EndGetConnectorHandle(ar2) //(IAsyncResult result)
		VivoxUnity.Private.LoginSession <>4__this2 = this.<>4__this
		VivoxUnity.SubscriptionMode subscriptionMode = this.subscriptionMode

		..ctor(subscriptionMode) //(T value)

		<>4__this2.Login()
		return
		ulong local13 = 0

		VivoxUnity.VivoxDebug instance = VivoxUnity.VivoxDebug.Instance

		System.String string2 = System.String.Format()

		instance.VxExceptionMessage(string2) //(String message)
		  = local10.

		instance.SetComplete()
		ulong local19 = 0

		VivoxUnity.VivoxDebug instance2 = VivoxUnity.VivoxDebug.Instance

		if (instance2.throwInternalExcepetions == False)
		    throw new System.NullReferenceException()
		endif
        


