Type: <VivoxUnityRun>d__7


	Generated Pseudocode:

	Declaring Type: VivoxUnity.VxUnityInterop/<VivoxUnityRun>d__7
	System.Void .ctor(System.Int32 <>1__state)

		this.System.IDisposable.Dispose()
		this.<>1__state = <>1__state
		return



	Generated Pseudocode:

	Declaring Type: VivoxUnity.VxUnityInterop/<VivoxUnityRun>d__7
	System.Void System.IDisposable.Dispose()



	Generated Pseudocode:

	Declaring Type: VivoxUnity.VxUnityInterop/<VivoxUnityRun>d__7
	System.Boolean MoveNext()
		System.Int32 <>1__state = this.<>1__state

		if (<>1__state != 0)

		    if (<>1__state == 1)
		    endif
            
		    this.<>1__state = 4294967295
		    ulong local3 = 0

		    VivoxUnity.VxClient instance = VivoxUnity.VxClient.Instance

		    System.Boolean started = instance.Started

		    if (started != False)
		        ulong local7 = 0

		        VivoxUnity.Client.RunOnce()
		          = started.

		        System.String string = System.String.Concat()

		        UnityEngine.Debug.LogError(string) //(Object message)
		        UnityEngine.WaitForSeconds waitForSeconds = new UnityEngine.WaitForSeconds()

		        waitForSeconds..ctor(0.009999999776482582) //(Single seconds)
		        waitForSeconds. = waitForSeconds
		        . = 1
		        return True
		    endif
            
		    ulong local13 = 0
		    return local13
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: VivoxUnity.VxUnityInterop/<VivoxUnityRun>d__7
	System.Object System.Collections.Generic.IEnumerator<System.Object>.get_Current()
		System.Object <>2__current = this.<>2__current
		return <>2__current



	Generated Pseudocode:

	Declaring Type: VivoxUnity.VxUnityInterop/<VivoxUnityRun>d__7
	System.Void System.Collections.IEnumerator.Reset()
		System.NotSupportedException notSupportedException = new System.NotSupportedException()

		notSupportedException..ctor()



	Generated Pseudocode:

	Declaring Type: VivoxUnity.VxUnityInterop/<VivoxUnityRun>d__7
	System.Object System.Collections.IEnumerator.get_Current()
		System.Object <>2__current = this.<>2__current
		return <>2__current


