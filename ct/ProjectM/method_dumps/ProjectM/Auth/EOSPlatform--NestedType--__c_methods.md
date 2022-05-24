Type: <>c


	Generated Pseudocode:

	Declaring Type: ProjectM.Auth.EOSPlatform/<>c
	static System.Void .cctor()
		ProjectM.Auth.EOSPlatform/<>c enumeratorInstance = new ProjectM.Auth.EOSPlatform/<>c()

		enumeratorInstance..ctor()
		ProjectM.Auth.EOSPlatform/<>c.<>9 = enumeratorInstance



	Generated Pseudocode:

	Declaring Type: ProjectM.Auth.EOSPlatform/<>c
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Auth.EOSPlatform/<>c
	System.Void <TryInitPlatform>b__13_0(Epic.OnlineServices.Logging.LogMessage logMessage)
		System.String Message = logMessage.<Message>k__BackingField

		System.String string = System.String.Concat("[EOS] ", Message) //(String str0, String str1)

		UnityEngine.Debug.Log(string) //(Object message)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Auth.EOSPlatform/<>c
	System.Void <Auth_Login>b__17_0(Epic.OnlineServices.Auth.LoginCallbackInfo a)
		Epic.OnlineServices.Result ResultCode = a.<ResultCode>k__BackingField

		System.String string = System.String.Format(" -- EOS -- Auth Login - Result: {0}", ResultCode) //(String format, Object arg0)

		UnityEngine.Debug.Log(string) //(Object message)
		Epic.OnlineServices.EpicAccountId SelectedAccountId = a.<SelectedAccountId>k__BackingField

		System.String string2 = System.String.Format(" -- EOS -- Auth Login - SelectedAccountId: {0}", SelectedAccountId) //(String format, Object arg0)

		UnityEngine.Debug.Log(string2) //(Object message)
		Epic.OnlineServices.EpicAccountId LocalUserId = a.<LocalUserId>k__BackingField

		System.String string3 = System.String.Format(" -- EOS -- Auth Login - LocalUserId: {0}", LocalUserId) //(String format, Object arg0)

		UnityEngine.Debug.Log(string3) //(Object message)
		return
		throw new System.NullReferenceException()


