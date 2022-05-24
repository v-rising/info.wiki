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
            goto INSN_182AEDBA2
        endif
		System.Int64 local5 = 0xFFFF
		System.Delegate local6 = delegates[1]
		System.Delegate local7 = delegates[0]

		if (local6.method_info != local5)
            goto INSN_182AEDA1E
        endif
		throw new System.ExecutionEngineException()

		INSN_182AEDA1E:

		if (local8 == 0)
            goto INSN_182AEDA3E
        endif

		if ( != 0)
            goto INSN_182AEDB7A
        endif

		INSN_182AEDA3E:

		if (local7 == 0)
            goto INSN_182AEDB7A
        endif

		if (local6.method_info == local5)
            goto INSN_182AEDB7A
        endif
		//UNKNOWN CLASS OFFSET READ HERE

		if (local6 != 1)
            goto INSN_182AEDB7A
        endif

		if ( == 0)
            goto INSN_182AEDB7A
        endif

		if (constant8 == 0)
            goto INSN_182AEDB34
        endif

		if (constant8 == 0)
            goto INSN_182AEDB21
        endif
		ulong local10 = 0

		if (local10 >= local12)
            goto INSN_182AEDAD7
        endif
		local10 += local10

		if (local10 == local12)
            goto INSN_182AEDB05
        endif
		local10 += 1

		INSN_182AEDAD7:
		  = local10.
		System.Int64 local13 = 0xFFFF

		INSN_182AEDB05:
		local10 += local10
		local13 += 312
		local13 += constant13

		INSN_182AEDB21:
		local13 += 20
		local13 += local13
		//UNKNOWN CLASS OFFSET READ HERE

		INSN_182AEDB34:

		if (constant16 == 0)
            goto INSN_182AEDB55
        endif
		System.Int64 local14 = 0xFFFF

		INSN_182AEDB55:
		local14 += 312
		 += local14
		//UNKNOWN CLASS OFFSET READ HERE

		INSN_182AEDB7A:
		local4 += 1

		INSN_182AEDBA2:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode/VoidDelegate
	System.IAsyncResult BeginInvoke(System.AsyncCallback callback, System.Object object)
		return 



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceEditorNode/VoidDelegate
	System.Void EndInvoke(System.IAsyncResult result)


