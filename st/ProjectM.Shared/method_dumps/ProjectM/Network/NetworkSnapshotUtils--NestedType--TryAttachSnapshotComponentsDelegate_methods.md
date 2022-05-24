Type: TryAttachSnapshotComponentsDelegate


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.NetworkSnapshotUtils/TryAttachSnapshotComponentsDelegate
	System.Void .ctor(System.Object object, System.IntPtr method)
		this.method_ptr = constant1
		this.method = method
		this.m_target = object



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.NetworkSnapshotUtils/TryAttachSnapshotComponentsDelegate
	System.Boolean Invoke(Unity.Entities.Entity entity, ProjectM.Network.NetworkSnapshotType snapshotType, Unity.Entities.EntityManager entityManager, Unity.Entities.EntityCommandBuffer entityCommandBuffer, System.Boolean isServerWorld)
		System.Delegate[] delegates = this.delegates

		if (delegates != 0)
		    System.Int32 length = delegates.Length
		else
		    System.Int64 local8 = 1
		endif
        

		if (local8 == 0)
            goto INSN_1807887E6
        endif
		System.Int64 local10 = 0xFFFF
		System.Delegate local11 = delegates[1]
		System.Delegate local12 = delegates[0]

		if (local11.method_info != local10)
            goto INSN_1807884AF
        endif
		throw new System.ExecutionEngineException()

		INSN_1807884AF:

		if (local13 == 0)
            goto INSN_1807884DA
        endif

		if ( != 5)
            goto INSN_180788753
        endif

		INSN_1807884DA:

		if (local12 == 0)
            goto INSN_180788778
        endif
		System.Int64 local14 = 0xFFFF

		if (local11.method_info == local14)
            goto INSN_180788748
        endif
		//UNKNOWN CLASS OFFSET READ HERE

		if (local11 != 1)
            goto INSN_180788748
        endif

		if ( == 0)
            goto INSN_180788748
        endif

		if (constant9 == 0)
            goto INSN_18078863B
        endif

		if (constant9 == 0)
            goto INSN_1807885EA
        endif
		ulong local15 = 0
		System.Reflection.MethodInfo method_info = local11.method_info

		if (local15 >= local18)
            goto INSN_180788578
        endif
		local15 += local15

		if (local15 == local18)
            goto INSN_1807885CD
        endif
		local15 += 1

		INSN_180788578:
		  = local15.

		INSN_1807885CD:
		 += constant9
		method_info += constant14

		INSN_1807885EA:
		System.Reflection.MethodInfo method_info2 = local11.method_info
		method_info2 += method_info2
		//UNKNOWN CLASS OFFSET READ HERE
		//UNKNOWN CLASS OFFSET READ HERE

		INSN_18078863B:
		System.Reflection.MethodInfo method_info3 = local11.method_info

		if (constant18 == 0)
            goto INSN_1807886FD
        endif
		ulong local23 = 0

		if (local23 >= local24)
            goto INSN_180788697
        endif
		local23 += local23

		if (local23 == local24)
            goto INSN_1807886E0
        endif
		local23 += 1

		INSN_180788697:
		  = local23.

		INSN_1807886E0:
		 += constant9
		method_info3 += constant21

		INSN_1807886FD:
		  = method_info3.

		INSN_180788748:

		INSN_180788753:

		INSN_180788778:
		local12 += 1
		return method_info3

		INSN_1807887E6:
		ulong local26 = 0
		return local26



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.NetworkSnapshotUtils/TryAttachSnapshotComponentsDelegate
	System.IAsyncResult BeginInvoke(Unity.Entities.Entity entity, ProjectM.Network.NetworkSnapshotType snapshotType, Unity.Entities.EntityManager entityManager, Unity.Entities.EntityCommandBuffer entityCommandBuffer, System.Boolean isServerWorld, System.AsyncCallback callback, System.Object object)
		ulong local8 = 0
		return local8



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.NetworkSnapshotUtils/TryAttachSnapshotComponentsDelegate
	System.Boolean EndInvoke(System.IAsyncResult result)
		local3 = result
		return local3
		throw new System.NullReferenceException()


