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
            goto INSN_181CF1066
        endif
		System.Int64 local10 = 0xFFFF
		System.Delegate local11 = delegates[1]
		System.Delegate local12 = delegates[0]

		if (local11.method_info != local10)
            goto INSN_181CF0D2F
        endif
		throw new System.ExecutionEngineException()

		INSN_181CF0D2F:

		if (local13 == 0)
            goto INSN_181CF0D5A
        endif

		if ( != 5)
            goto INSN_181CF0FD3
        endif

		INSN_181CF0D5A:

		if (local12 == 0)
            goto INSN_181CF0FF8
        endif
		System.Int64 local14 = 0xFFFF

		if (local11.method_info == local14)
            goto INSN_181CF0FC8
        endif
		//UNKNOWN CLASS OFFSET READ HERE

		if (local11 != 1)
            goto INSN_181CF0FC8
        endif

		if ( == 0)
            goto INSN_181CF0FC8
        endif

		if (constant9 == 0)
            goto INSN_181CF0EBB
        endif

		if (constant9 == 0)
            goto INSN_181CF0E6A
        endif
		ulong local15 = 0
		System.Reflection.MethodInfo method_info = local11.method_info

		if (local15 >= local18)
            goto INSN_181CF0DF8
        endif
		local15 += local15

		if (local15 == local18)
            goto INSN_181CF0E4D
        endif
		local15 += 1

		INSN_181CF0DF8:
		  = local15.

		INSN_181CF0E4D:
		 += constant9
		method_info += constant14

		INSN_181CF0E6A:
		System.Reflection.MethodInfo method_info2 = local11.method_info
		method_info2 += method_info2
		//UNKNOWN CLASS OFFSET READ HERE
		//UNKNOWN CLASS OFFSET READ HERE

		INSN_181CF0EBB:
		System.Reflection.MethodInfo method_info3 = local11.method_info

		if (constant18 == 0)
            goto INSN_181CF0F7D
        endif
		ulong local23 = 0

		if (local23 >= local24)
            goto INSN_181CF0F17
        endif
		local23 += local23

		if (local23 == local24)
            goto INSN_181CF0F60
        endif
		local23 += 1

		INSN_181CF0F17:
		  = local23.

		INSN_181CF0F60:
		 += constant9
		method_info3 += constant21

		INSN_181CF0F7D:
		  = method_info3.

		INSN_181CF0FC8:

		INSN_181CF0FD3:

		INSN_181CF0FF8:
		local12 += 1
		return method_info3

		INSN_181CF1066:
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


