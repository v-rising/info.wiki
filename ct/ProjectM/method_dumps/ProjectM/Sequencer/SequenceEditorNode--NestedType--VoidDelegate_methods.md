Type: VoidDelegate


	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode/VoidDelegate
	System.Void .ctor(System.Object object, System.IntPtr method)
		this.method_ptr = constant1
		this.method = method
		this.m_target = object



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode/VoidDelegate
	System.Void Invoke()
		System.Delegate[] delegates = this.delegates

		if (delegates != 0)
		    System.Int32 length = delegates.Length
		else
		    System.Int64 local3 = 1
		endif
        
		ulong local4 = 0

		if (local3 == 0)
            goto INSN_18106CF82
        endif
		System.Int64 local5 = 0xFFFF
		System.Delegate local6 = delegates[1]
		System.Delegate local7 = delegates[0]

		if (local6.method_info != local5)
            goto INSN_18106CDFE
        endif
		throw new System.ExecutionEngineException()

		INSN_18106CDFE:

		if (local8 == 0)
            goto INSN_18106CE1E
        endif

		if ( != 0)
            goto INSN_18106CF5A
        endif

		INSN_18106CE1E:

		if (local7 == 0)
            goto INSN_18106CF5A
        endif

		if (local6.method_info == local5)
            goto INSN_18106CF5A
        endif
		//UNKNOWN CLASS OFFSET READ HERE

		if (local6 != 1)
            goto INSN_18106CF5A
        endif

		if ( == 0)
            goto INSN_18106CF5A
        endif

		if (constant8 == 0)
            goto INSN_18106CF14
        endif

		if (constant8 == 0)
            goto INSN_18106CF01
        endif
		ulong local10 = 0

		if (local10 >= local12)
            goto INSN_18106CEB7
        endif
		local10 += local10

		if (local10 == local12)
            goto INSN_18106CEE5
        endif
		local10 += 1

		INSN_18106CEB7:
		  = local10.
		System.Int64 local13 = 0xFFFF

		INSN_18106CEE5:
		local10 += local10
		local13 += 312
		local13 += constant13

		INSN_18106CF01:
		local13 += 20
		local13 += local13
		//UNKNOWN CLASS OFFSET READ HERE

		INSN_18106CF14:

		if (constant16 == 0)
            goto INSN_18106CF35
        endif
		System.Int64 local14 = 0xFFFF

		INSN_18106CF35:
		local14 += 312
		 += local14
		//UNKNOWN CLASS OFFSET READ HERE

		INSN_18106CF5A:
		local4 += 1

		INSN_18106CF82:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode/VoidDelegate
	System.IAsyncResult BeginInvoke(System.AsyncCallback callback, System.Object object)
		return 



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode/VoidDelegate
	System.Void EndInvoke(System.IAsyncResult result)


