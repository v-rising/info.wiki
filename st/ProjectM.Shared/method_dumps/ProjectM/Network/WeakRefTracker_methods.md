Type: WeakRefTracker


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.WeakRefTracker
	System.Void SetBufferLength(ProjectM.Network.NetworkId fromNetworkId, ProjectM.Network.WeakRefFieldId fieldId, System.Int32 length)
		ulong local4 = 0

		System.Boolean boolean = this.TryGetValue()

		if (boolean != False)

		    System.Boolean boolean2 = this.Remove()
		    Unity.Collections.NativeMultiHashMap`2<ProjectM.Network.NetworkId,ProjectM.Network.WeakRefTracker/WeakRefId> references_ToNetworkId_FromWeakRef = this.References_ToNetworkId_FromWeakRef

		    Unity.Collections.NativeHashMapExtensions.Remove<ProjectM.Network.NetworkId, ProjectM.Network.WeakRefTracker/WeakRefId>()
		    length += 1

		    System.Boolean boolean3 = this.TryGetValue()

		    if (boolean3 == False)
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.WeakRefTracker
	System.Void AddOrUpdateComponentWeakRef(ProjectM.Network.NetworkId from, ProjectM.Network.NetworkId to, ProjectM.Network.WeakRefFieldId fieldId)
		ulong local4 = 0

		this.AddOrUpdateWeakRef()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.WeakRefTracker
	System.Void AddOrUpdateBufferWeakRef(ProjectM.Network.NetworkId from, ProjectM.Network.NetworkId to, ProjectM.Network.WeakRefFieldId fieldId, System.Int32 bufferIndex)
		ulong local5 = 0

		this.AddOrUpdateWeakRef()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.WeakRefTracker
	System.Void AddOrUpdateWeakRef(ProjectM.Network.WeakRefTracker/WeakRefId weakRef, ProjectM.Network.NetworkId to)

		System.Boolean boolean = this.TryGetValue()

		if (boolean != False)

		    System.Boolean boolean2 = .Equals(to) //(NetworkId other)

		    if (boolean2 != False)
                goto INSN_180FEBD49
            endif
		    Unity.Collections.NativeMultiHashMap`2<ProjectM.Network.NetworkId,ProjectM.Network.WeakRefTracker/WeakRefId> references_ToNetworkId_FromWeakRef = this.References_ToNetworkId_FromWeakRef

		    Unity.Collections.NativeHashMapExtensions.Remove<ProjectM.Network.NetworkId, ProjectM.Network.WeakRefTracker/WeakRefId>()
		endif
        

		this.set_Item()

		.Add()

		INSN_180FEBD49:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.WeakRefTracker
	System.Void AddWeakRef(ProjectM.Network.WeakRefTracker/WeakRefId weakRef, ProjectM.Network.NetworkId to)

		this.set_Item()

		.Add()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.WeakRefTracker
	System.Void Dispose()

		.Dispose()

		this.Dispose()

		.Dispose()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.WeakRefTracker
	static ProjectM.Network.WeakRefTracker CreatePersistent()
		ulong local0 = 0
		System.Int32 4 = 4

		..ctor(0x800, 4) //(Int32 capacity, Allocator allocator)
		ulong local1 = 0
		System.Int32 4 = 4

		..ctor(0x800, 4) //(Int32 capacity, Allocator allocator)
		ulong local2 = 0
		System.Int32 4 = 4

		..ctor(4) //(Allocator allocator)
		il2cppMethodInfo. = local1
		il2cppMethodInfo. = local0
		il2cppMethodInfo. = local2
		return il2cppMethodInfo


