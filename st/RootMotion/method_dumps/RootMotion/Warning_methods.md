Type: Warning


	Generated Pseudocode:

	Declaring Type: RootMotion.Warning
	static System.Void Log(System.String message, RootMotion.Warning/Logger logger, System.Boolean logInEditMode)

		if (logInEditMode == False)
		    ulong local3 = 0

		    System.Boolean isPlaying = UnityEngine.Application.isPlaying

		    if (isPlaying == False)
                goto INSN_1839FE61C
            endif
		endif
        

		if (logger == 0)
            goto INSN_1839FE612
        endif

		logger.Invoke(message) //(String message)

		INSN_1839FE612:

		INSN_1839FE61C:
		return



	Generated Pseudocode:

	Declaring Type: RootMotion.Warning
	static System.Void Log(System.String message, UnityEngine.Transform context, System.Boolean logInEditMode)

		if (logInEditMode == False)
		    ulong local3 = 0

		    System.Boolean isPlaying = UnityEngine.Application.isPlaying

		    if (isPlaying == False)
                goto INSN_1839FE6D0
            endif
		endif
        

		UnityEngine.Debug.LogWarning(message, context) //(Object message, Object context)

		INSN_1839FE6D0:
		return


