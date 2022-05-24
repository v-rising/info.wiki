Type: ReportSnapshotDelegate


	Generated Pseudocode:

	Declaring Type: StunMetrics.Reporting.ReportSnapshotDelegate
	System.Void .ctor(System.Object object, System.IntPtr method)
		this.method_ptr = constant1
		this.method = method
		this.m_target = object



	Generated Pseudocode:

	Declaring Type: StunMetrics.Reporting.ReportSnapshotDelegate
	System.Void Invoke(StunMetrics.DataId listenerId, StunMetrics.Reporting.MetricSnapshot snapshot)
		System.Delegate[] delegates = this.delegates

		if (delegates != 0)
		    System.Int32 length = delegates.Length
		else
		    System.Int64 local5 = 1
		endif
        
		ulong local6 = 0

		if (local5 == 0)
            goto INSN_183F10632
        endif
		System.Int64 local8 = 0xFFFF

		if ( != local8)
            goto INSN_183F1031E
        endif
		throw new System.ExecutionEngineException()

		INSN_183F1031E:

		if (local9 == 0)
            goto INSN_183F1036B
        endif
		System.Byte generation = listenerId.Generation

		if ( != 2)
            goto INSN_183F1034C
        endif

		INSN_183F1034C:

		INSN_183F1036B:

		if ( == 0)
            goto INSN_183F105F8
        endif
		System.Int64 local11 = 0xFFFF

		if ( == local11)
            goto INSN_183F105CB
        endif
		  = local11.

		if (constant7 != 1)
            goto INSN_183F105CB
        endif

		if ( == 0)
            goto INSN_183F105CB
        endif

		if (local11 == 0)
            goto INSN_183F104C6
        endif

		if (local11 == 0)
            goto INSN_183F10480
        endif
		ulong local12 = 0
		System.Byte generation2 = listenerId.Generation

		if (local12 >= il2cppMethodInfo)
            goto INSN_183F10417
        endif
		local12 += local12

		if (constant14 == )
            goto INSN_183F10464
        endif
		local12 += 1

		INSN_183F10417:
		  = local12.

		INSN_183F10464:
		 += constant15
		local11 += 312
		local11 += 

		INSN_183F10480:
		local12 += 20
		System.Byte generation3 = listenerId.Generation
		local12 += local12

		INSN_183F104C6:

		if (local11 == 0)
            goto INSN_183F1058C
        endif
		System.Byte generation4 = listenerId.Generation
		ulong local16 = 0

		if (local16 >= constant19)
            goto INSN_183F10529
        endif
		local16 += local16

		if (constant21 == local11)
            goto INSN_183F10570
        endif
		local16 += 1

		INSN_183F10529:
		  = local11.

		INSN_183F10570:
		snapshot += snapshot
		generation3 += 

		INSN_183F1058C:
		System.Byte generation5 = listenerId.Generation
		local16 += 312
		 += local16
		//UNKNOWN CLASS OFFSET READ HERE

		INSN_183F105CB:
		System.Byte generation6 = listenerId.Generation

		INSN_183F105F8:
		local6 += 1

		INSN_183F10632:
		return



	Generated Pseudocode:

	Declaring Type: StunMetrics.Reporting.ReportSnapshotDelegate
	System.IAsyncResult BeginInvoke(StunMetrics.DataId listenerId, StunMetrics.Reporting.MetricSnapshot snapshot, System.AsyncCallback callback, System.Object object)
		ulong local5 = 0
		return local5



	Generated Pseudocode:

	Declaring Type: StunMetrics.Reporting.ReportSnapshotDelegate
	System.Void EndInvoke(System.IAsyncResult result)


