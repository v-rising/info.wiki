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
            goto INSN_180786CBB
        endif
		System.Int64 local8 = 0xFFFF

		if ( != local8)
            goto INSN_180786A7E
        endif
		throw new System.ExecutionEngineException()

		INSN_180786A7E:

		if (local9 == 0)
            goto INSN_180786AA5
        endif

		if ( != 2)
            goto INSN_180786C87
        endif

		INSN_180786AA5:

		if ( == 0)
            goto INSN_180786C87
        endif
		System.Int64 local10 = 0xFFFF

		if ( == local10)
            goto INSN_180786C87
        endif
		  = local10.

		if (valueToSet != True)
            goto INSN_180786C87
        endif

		if ( == 0)
            goto INSN_180786C87
        endif

		if (local10 == 0)
            goto INSN_180786BD1
        endif

		if (local10 == 0)
            goto INSN_180786B9B
        endif
		ulong local11 = 0

		if (local11 >= settings)
            goto INSN_180786B47
        endif
		local11 += local11

		if ("{il2cpp array field il2cppMethodInfo->}" == )
            goto INSN_180786B7F
        endif
		local11 += 1

		INSN_180786B47:
		  = local11.

		INSN_180786B7F:
		valueToSet += valueToSet
		 += 312
		 += 

		INSN_180786B9B:
		 += 20
		 += constant14

		INSN_180786BD1:

		if (constant14 == 0)
            goto INSN_180786C5B
        endif
		ulong local12 = 0

		if (local12 >= constant13)
            goto INSN_180786C19
        endif
		local12 += local12
		local12 += 1

		INSN_180786C19:
		settings += settings
		 += 312
		 += 

		INSN_180786C5B:
		 += 312
		 += constant18
		//UNKNOWN CLASS OFFSET READ HERE

		INSN_180786C87:
		local6 += 1

		INSN_180786CBB:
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


