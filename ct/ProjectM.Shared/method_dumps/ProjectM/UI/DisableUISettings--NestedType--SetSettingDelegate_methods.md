Type: SetSettingDelegate


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DisableUISettings/SetSettingDelegate
	System.Void .ctor(System.Object object, System.IntPtr method)
		this.method_ptr = constant1
		this.method = method
		this.m_target = object



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DisableUISettings/SetSettingDelegate
	System.Void Invoke(System.Boolean valueToSet, ProjectM.UI.DisableUISettingsSingleton& settings)
		System.Delegate[] delegates = this.delegates

		if (delegates != 0)
		    System.Int32 length = delegates.Length
		else
		    System.Int64 local5 = 1
		endif
        
		ulong local6 = 0

		if (local5 == 0)
            goto INSN_181CEF56B
        endif
		System.Int64 local8 = 0xFFFF

		if ( != local8)
            goto INSN_181CEF32E
        endif
		throw new System.ExecutionEngineException()

		INSN_181CEF32E:

		if (local9 == 0)
            goto INSN_181CEF355
        endif

		if ( != 2)
            goto INSN_181CEF537
        endif

		INSN_181CEF355:

		if ( == 0)
            goto INSN_181CEF537
        endif
		System.Int64 local10 = 0xFFFF

		if ( == local10)
            goto INSN_181CEF537
        endif
		  = local10.

		if (valueToSet != True)
            goto INSN_181CEF537
        endif

		if ( == 0)
            goto INSN_181CEF537
        endif

		if (local10 == 0)
            goto INSN_181CEF481
        endif

		if (local10 == 0)
            goto INSN_181CEF44B
        endif
		ulong local11 = 0

		if (local11 >= settings)
            goto INSN_181CEF3F7
        endif
		local11 += local11

		if ("{il2cpp array field il2cppMethodInfo->}" == )
            goto INSN_181CEF42F
        endif
		local11 += 1

		INSN_181CEF3F7:
		  = local11.

		INSN_181CEF42F:
		valueToSet += valueToSet
		 += 312
		 += 

		INSN_181CEF44B:
		 += 20
		 += constant14

		INSN_181CEF481:

		if (constant14 == 0)
            goto INSN_181CEF50B
        endif
		ulong local12 = 0

		if (local12 >= constant13)
            goto INSN_181CEF4C9
        endif
		local12 += local12
		local12 += 1

		INSN_181CEF4C9:
		settings += settings
		 += 312
		 += 

		INSN_181CEF50B:
		 += 312
		 += constant18
		//UNKNOWN CLASS OFFSET READ HERE

		INSN_181CEF537:
		local6 += 1

		INSN_181CEF56B:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DisableUISettings/SetSettingDelegate
	System.IAsyncResult BeginInvoke(System.Boolean valueToSet, ProjectM.UI.DisableUISettingsSingleton& settings, System.AsyncCallback callback, System.Object object)
		ulong local5 = 0
		return local5



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DisableUISettings/SetSettingDelegate
	System.Void EndInvoke(ProjectM.UI.DisableUISettingsSingleton& settings, System.IAsyncResult result)
		return


