Type: <>c__DisplayClass35_0


	Generated Pseudocode:

	Declaring Type: VivoxUnity.Private.AudioInputDevices/<>c__DisplayClass35_0
	System.Void .ctor()

		base.Dispose()
		return



	Generated Pseudocode:

	Declaring Type: VivoxUnity.Private.AudioInputDevices/<>c__DisplayClass35_0
	System.Void <set_VolumeAdjustment>b__0(System.IAsyncResult ar)
		VivoxUnity.Private.AudioInputDevices <>4__this = this.<>4__this
		VivoxUnity.VxClient _client = <>4__this._client

		vx_resp_base_t vx_resp_base_t = _client.EndIssueRequest(ar) //(IAsyncResult result)
		ulong local8 = 0

		VivoxUnity.VivoxDebug instance = VivoxUnity.VivoxDebug.Instance

		System.Type type = .GetType()

		System.String name = type.Name

		System.String string = System.String.Format()

		instance.VxExceptionMessage(string) //(String message)
		ulong local16 = 0

		VivoxUnity.VivoxDebug instance2 = VivoxUnity.VivoxDebug.Instance

		if (instance2.throwInternalExcepetions == False)
		    return
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()
		endif
        


