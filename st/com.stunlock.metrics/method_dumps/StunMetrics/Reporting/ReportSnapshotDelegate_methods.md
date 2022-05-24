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
            goto INSN_18259C5A2
        endif
		System.Int64 local8 = 0xFFFF

		if ( != local8)
            goto INSN_18259C28E
        endif
		throw new System.ExecutionEngineException()

		INSN_18259C28E:

		if (local9 == 0)
            goto INSN_18259C2DB
        endif
		System.Byte generation = listenerId.Generation

		if ( != 2)
            goto INSN_18259C2BC
        endif

		INSN_18259C2BC:

		INSN_18259C2DB:

		if ( == 0)
            goto INSN_18259C568
        endif
		System.Int64 local11 = 0xFFFF

		if ( == local11)
            goto INSN_18259C53B
        endif
		  = local11.

		if (constant7 != 1)
            goto INSN_18259C53B
        endif

		if ( == 0)
            goto INSN_18259C53B
        endif

		if (local11 == 0)
            goto INSN_18259C436
        endif

		if (local11 == 0)
            goto INSN_18259C3F0
        endif
		ulong local12 = 0
		System.Byte generation2 = listenerId.Generation

		if (local12 >= il2cppMethodInfo)
            goto INSN_18259C387
        endif
		local12 += local12

		if (constant14 == )
            goto INSN_18259C3D4
        endif
		local12 += 1

		INSN_18259C387:
		  = local12.

		INSN_18259C3D4:
		 += constant15
		local11 += 312
		local11 += 

		INSN_18259C3F0:
		local12 += 20
		System.Byte generation3 = listenerId.Generation
		local12 += local12

		INSN_18259C436:

		if (local11 == 0)
            goto INSN_18259C4FC
        endif
		System.Byte generation4 = listenerId.Generation
		ulong local16 = 0

		if (local16 >= constant19)
            goto INSN_18259C499
        endif
		local16 += local16

		if (constant21 == local11)
            goto INSN_18259C4E0
        endif
		local16 += 1

		INSN_18259C499:
		  = local11.

		INSN_18259C4E0:
		snapshot += snapshot
		generation3 += 

		INSN_18259C4FC:
		System.Byte generation5 = listenerId.Generation
		local16 += 312
		 += local16
		//UNKNOWN CLASS OFFSET READ HERE

		INSN_18259C53B:
		System.Byte generation6 = listenerId.Generation

		INSN_18259C568:
		local6 += 1

		INSN_18259C5A2:
		return



	Generated Pseudocode:

	Declaring Type: StunMetrics.Reporting.ReportSnapshotDelegate
	System.IAsyncResult BeginInvoke(StunMetrics.DataId listenerId, StunMetrics.Reporting.MetricSnapshot snapshot, System.AsyncCallback callback, System.Object object)
		ulong local5 = 0
		return local5



	Generated Pseudocode:

	Declaring Type: StunMetrics.Reporting.ReportSnapshotDelegate
	System.Void EndInvoke(System.IAsyncResult result)


