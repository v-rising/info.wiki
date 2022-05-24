Type: VivoxDebug


	Generated Pseudocode:

	Declaring Type: VivoxUnity.VivoxDebug
	static VivoxUnity.VivoxDebug get_Instance()
		VivoxUnity.VivoxDebug vivoxDebug = new VivoxUnity.VivoxDebug()
		vivoxDebug.throwInternalExcepetions = True

		vivoxDebug..ctor()
		VivoxUnity.VivoxDebug._instance = vivoxDebug
		VivoxUnity.VivoxDebug _instance = VivoxUnity.VivoxDebug._instance
		return _instance



	Generated Pseudocode:

	Declaring Type: VivoxUnity.VivoxDebug
	System.Void VxExceptionMessage(System.String message)
		System.Diagnostics.StackFrame stackFrame = new System.Diagnostics.StackFrame()
		System.Int32 1 = 1

		stackFrame..ctor(1) //(Int32 skipFrames)

		System.Reflection.MethodBase method = stackFrame.GetMethod()

		System.String name = method.Name

		System.String string = System.String.Concat(name, ": ", message) //(String str0, String str1, String str2)

		[instruction error - managed method being called is null]
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: VivoxUnity.VivoxDebug
	System.Void DebugMessage(System.Object message, vx_log_level severity)
		System.Int32 local4 = severity.value__

		if (local4 != -1)

		    if (local4 != 0)

		        if (local4 != 1)

		            if (this.debugLocation != 2)

		                UnityEngine.Debug.Log(message) //(Object message)
		            endif
                    

		            if (local4 != 1)
                        goto INSN_18198CD1A
                    endif
		        endif
                

		        if (this.debugLocation == 2)
                    goto INSN_18198CD1A
                endif

		        UnityEngine.Debug.LogWarning(message) //(Object message)

		        INSN_18198CD1A:

		        if (local4 != 0)
                    goto INSN_18198CD4C
                endif

		        if (this.debugLocation == 2)
                    goto INSN_18198CD4C
                endif

		        UnityEngine.Debug.LogError(message) //(Object message)

		        INSN_18198CD4C:
		    else

		        UnityEngine.Debug.LogError()
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: VivoxUnity.VivoxDebug
	System.Void .ctor()
		this.throwInternalExcepetions = True

		base..ctor()
		return


