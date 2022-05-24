Type: <RecordFrameInternal>d__5


	Generated Pseudocode:

	Declaring Type: ProjectM.FrameRecorder/<RecordFrameInternal>d__5
	System.Void .ctor(System.Int32 <>1__state)

		this.System.IDisposable.Dispose()
		this.<>1__state = <>1__state
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.FrameRecorder/<RecordFrameInternal>d__5
	System.Void System.IDisposable.Dispose()



	Generated Pseudocode:

	Declaring Type: ProjectM.FrameRecorder/<RecordFrameInternal>d__5
	System.Boolean MoveNext()
		System.Int32 <>1__state = this.<>1__state
		ProjectM.FrameRecorder <>4__this = this.<>4__this

		if (<>1__state == 0)
		    this.<>1__state = 4294967295
		    UnityEngine.WaitForEndOfFrame waitForEndOfFrame = new UnityEngine.WaitForEndOfFrame()

		    waitForEndOfFrame..ctor()
		    this.<>2__current = waitForEndOfFrame
		    this.<>1__state = 1
		    return True
		endif
        

		if (<>1__state != 1)
            goto INSN_18467B440
        endif
		ulong local5 = 0
		this.<>1__state = 4294967295

		UnityEngine.Texture2D texture2D = UnityEngine.ScreenCapture.CaptureScreenshotAsTexture()

		if (<>4__this.EnforceRgb24 != False)
            goto INSN_18467B45C
        endif
		System.Action`1<UnityEngine.Texture2D> onFrameRecorded = <>4__this.OnFrameRecorded

		onFrameRecorded.Invoke(texture2D) //(T obj)

		INSN_18467B440:
		ulong local8 = 0
		return local8

		INSN_18467B45C:

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]
		UnityEngine.Texture2D texture2D2 = new UnityEngine.Texture2D()

		texture2D2..ctor(local8, local8, 3, local13) //(Int32 width, Int32 height, TextureFormat textureFormat, Boolean mipChain)

		UnityEngine.Color[] pixels = .GetPixels()

		texture2D2.SetPixels(pixels) //(Color[] colors)

		texture2D2.Apply()

		texture2D2.Invoke(texture2D2) //(T obj)

		UnityEngine.Object.Destroy()
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.FrameRecorder/<RecordFrameInternal>d__5
	System.Object System.Collections.Generic.IEnumerator<System.Object>.get_Current()
		System.Object <>2__current = this.<>2__current
		return <>2__current



	Generated Pseudocode:

	Declaring Type: ProjectM.FrameRecorder/<RecordFrameInternal>d__5
	System.Void System.Collections.IEnumerator.Reset()
		System.NotSupportedException notSupportedException = new System.NotSupportedException()

		notSupportedException..ctor()



	Generated Pseudocode:

	Declaring Type: ProjectM.FrameRecorder/<RecordFrameInternal>d__5
	System.Object System.Collections.IEnumerator.get_Current()
		System.Object <>2__current = this.<>2__current
		return <>2__current


