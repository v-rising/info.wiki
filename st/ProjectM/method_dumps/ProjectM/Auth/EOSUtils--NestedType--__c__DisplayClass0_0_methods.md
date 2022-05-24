Type: <>c__DisplayClass0_0


	Generated Pseudocode:

	Declaring Type: ProjectM.Auth.EOSUtils/<>c__DisplayClass0_0
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Auth.EOSUtils/<>c__DisplayClass0_0
	System.Void <CreateSession>b__0(Epic.OnlineServices.Sessions.UpdateSessionCallbackInfo x)
		Epic.OnlineServices.Result ResultCode = x.<ResultCode>k__BackingField

		System.String string = System.String.Format(" -- EOS - UpdateSession Result: {0}", ResultCode) //(String format, Object arg0)

		UnityEngine.Debug.Log(string) //(Object message)

		if (x.<ResultCode>k__BackingField == 0)
		    Epic.OnlineServices.Sessions.SessionsInterface sessionInterface = this.sessionInterface
		    Epic.OnlineServices.Sessions.StartSessionOptions startSessionOptions = new Epic.OnlineServices.Sessions.StartSessionOptions()

		    startSessionOptions..ctor()
		    System.String sessionName = this.sessionName
		    startSessionOptions.<SessionName>k__BackingField = sessionName
		    Epic.OnlineServices.Sessions.OnStartSessionCallback <>9__1 = this.<>9__1

		    if (<>9__1 == 0)
		        Epic.OnlineServices.Sessions.OnStartSessionCallback onStartSessionCallback = new Epic.OnlineServices.Sessions.OnStartSessionCallback()

		        onStartSessionCallback..ctor(this, {'<CreateSession>b__1' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		        this.<>9__1 = onStartSessionCallback
		    endif
            
		    ulong local14 = 0

		    sessionInterface.StartSession(startSessionOptions, local14, <>9__1) //(StartSessionOptions options, Object clientData, OnStartSessionCallback completionDelegate)
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Auth.EOSUtils/<>c__DisplayClass0_0
	System.Void <CreateSession>b__1(Epic.OnlineServices.Sessions.StartSessionCallbackInfo a)
		Epic.OnlineServices.Result ResultCode = a.<ResultCode>k__BackingField

		System.String string = System.String.Format(" -- EOS - StartSession Result: {0}", ResultCode) //(String format, Object arg0)
		ulong local5 = 0

		UnityEngine.Debug.Log(string) //(Object message)

		if (a.<ResultCode>k__BackingField == 0)
		    System.Action`1<System.Double> setNextSessionUpdate = this.setNextSessionUpdate

		    if (setNextSessionUpdate != 0)

		        setNextSessionUpdate.Invoke(local5) //(T obj)
		    endif
            
		    return
		    throw new System.NullReferenceException()


