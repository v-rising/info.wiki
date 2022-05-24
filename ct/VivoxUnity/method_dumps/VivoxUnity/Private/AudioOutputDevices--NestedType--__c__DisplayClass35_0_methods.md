Type: <>c__DisplayClass35_0


	Generated Pseudocode:

	Declaring Type: VivoxUnity.Private.AudioOutputDevices/<>c__DisplayClass35_0
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: VivoxUnity.Private.AudioOutputDevices/<>c__DisplayClass35_0
	System.Void <set_VolumeAdjustment>b__0(System.IAsyncResult ar)
		VivoxUnity.Private.AudioOutputDevices <>4__this = this.<>4__this
		VivoxUnity.VxClient _client = <>4__this._client

		vx_resp_base_t vx_resp_base_t = _client.EndIssueRequest(ar) //(IAsyncResult result)
		ulong local7 = 0

		VivoxUnity.VivoxDebug instance = VivoxUnity.VivoxDebug.Instance

		System.Type type = .GetType()

		System.String name = type.Name

		System.String string = System.String.Format()

		instance.VxExceptionMessage(string) //(String message)
		return
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()


