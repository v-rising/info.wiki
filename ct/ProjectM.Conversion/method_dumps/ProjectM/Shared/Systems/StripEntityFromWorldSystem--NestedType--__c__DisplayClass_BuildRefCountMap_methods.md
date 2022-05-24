Type: <>c__DisplayClass_BuildRefCountMap


	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.StripEntityFromWorldSystem/ProjectM.Shared.Systems.<>c__DisplayClass_BuildRefCountMap
	System.Void OriginalLambdaBody()
		ulong local2 = 0

		System.Int32 length = this.Length

		if (length > 0)

		    T item = this.Item

		    [instruction error - managed method being called is null]

		    if (item == 0)

		        System.Boolean boolean = .Contains(this) //(T item)

		        if (boolean != False)
                    goto INSN_1836B83C0
                endif
		        Unity.Entities.ComponentType parentComponent = this.parentComponent

		        .set_Item()

		        System.Boolean boolean2 = .TryGetValue()
		        local2 += 1

		        .set_Item(this, local2) //(TKey key, TValue value)
		    else

		        this.RemoveAtSwapBack(local2) //(Int32 index)
		    endif
            
		    local2 += 1

		    System.Int32 length2 = this.Length
		endif
        

		Unity.Collections.NativeKeyValueArrays`2<TKey,TValue> keyValueArrays = this.GetKeyValueArrays()

		System.Int32 length3 = this.Length

		if (length3 <= 0)
            goto INSN_1836B848E
        endif

		System.Boolean boolean3 = .TryGetValue()

		if (boolean3 == False)
            goto INSN_1836B845A
        endif

		INSN_1836B845A:

		.Add()
		local2 += 1
		local2 += 4
		local2 += 8

		System.Int32 length4 = .Length

		INSN_1836B848E:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.StripEntityFromWorldSystem/ProjectM.Shared.Systems.<>c__DisplayClass_BuildRefCountMap
	System.Void ReadFromDisplayClass(ProjectM.Shared.Systems.StripEntityFromWorldSystem/<>c__DisplayClass8_0& displayClass)
		Unity.Entities.ComponentType parentComponent = displayClass.parentComponent
		this.parentComponent = parentComponent
		this.allEntityReferences = constant1
		Unity.Collections.NativeHashSet`1<Unity.Entities.ComponentType> acceptedComponentRefs = displayClass.acceptedComponentRefs
		this.acceptedComponentRefs = acceptedComponentRefs
		Unity.Collections.NativeHashMap`2<Unity.Entities.Entity,Unity.Entities.Entity> childToParent = displayClass.childToParent
		this.childToParent = childToParent
		Unity.Collections.NativeHashMap`2<Unity.Entities.Entity,System.Int32> blockingRefCounts = displayClass.blockingRefCounts
		this.blockingRefCounts = blockingRefCounts
		Unity.Collections.NativeHashMap`2<Unity.Entities.Entity,ProjectM.Shared.Systems.StripEntityFromWorldSystem/BlockingChildPointerComponents> blockedByPointersToChilds = displayClass.blockedByPointersToChilds
		this.blockedByPointersToChilds = blockedByPointersToChilds
		Unity.Collections.NativeList`1<Unity.Entities.Entity> newRemovableEntities = displayClass.newRemovableEntities
		this.newRemovableEntities = newRemovableEntities
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.StripEntityFromWorldSystem/ProjectM.Shared.Systems.<>c__DisplayClass_BuildRefCountMap
	System.Void WriteToDisplayClass(ProjectM.Shared.Systems.StripEntityFromWorldSystem/<>c__DisplayClass8_0& displayClass)
		Unity.Entities.ComponentType parentComponent = this.parentComponent
		displayClass.parentComponent = parentComponent
		displayClass.allEntityReferences = constant1
		Unity.Collections.NativeHashSet`1<Unity.Entities.ComponentType> acceptedComponentRefs = this.acceptedComponentRefs
		displayClass.acceptedComponentRefs = acceptedComponentRefs
		Unity.Collections.NativeHashMap`2<Unity.Entities.Entity,Unity.Entities.Entity> childToParent = this.childToParent
		displayClass.childToParent = childToParent
		Unity.Collections.NativeHashMap`2<Unity.Entities.Entity,System.Int32> blockingRefCounts = this.blockingRefCounts
		displayClass.blockingRefCounts = blockingRefCounts
		Unity.Collections.NativeHashMap`2<Unity.Entities.Entity,ProjectM.Shared.Systems.StripEntityFromWorldSystem/BlockingChildPointerComponents> blockedByPointersToChilds = this.blockedByPointersToChilds
		displayClass.blockedByPointersToChilds = blockedByPointersToChilds
		Unity.Collections.NativeList`1<Unity.Entities.Entity> newRemovableEntities = this.newRemovableEntities
		displayClass.newRemovableEntities = newRemovableEntities
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.StripEntityFromWorldSystem/ProjectM.Shared.Systems.<>c__DisplayClass_BuildRefCountMap
	System.Void Execute()



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.StripEntityFromWorldSystem/ProjectM.Shared.Systems.<>c__DisplayClass_BuildRefCountMap
	System.Void ScheduleTimeInitialize(ProjectM.Shared.Systems.StripEntityFromWorldSystem componentSystem, ProjectM.Shared.Systems.StripEntityFromWorldSystem/<>c__DisplayClass8_0& displayClass)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass8_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.StripEntityFromWorldSystem/ProjectM.Shared.Systems.<>c__DisplayClass_BuildRefCountMap
	static System.Void RunWithoutJobSystem(System.Void* jobData)
		ulong local1 = 0

		System.Boolean isEnabled = Unity.Burst.BurstCompiler.IsEnabled

		if (isEnabled != False)
		    System.IntPtr deferredCompilation = ProjectM.Shared.Systems.StripEntityFromWorldSystem/ProjectM.Shared.Systems.<>c__DisplayClass_BuildRefCountMap/ProjectM.Shared.Systems.RunWithoutJobSystem_000000A8$BurstDirectCall.DeferredCompilation

		    System.Void* iLPPMethodFunctionPointer = Unity.Burst.BurstCompiler.GetILPPMethodFunctionPointer(deferredCompilation) //(IntPtr ilppMethod)
		    ProjectM.Shared.Systems.StripEntityFromWorldSystem/ProjectM.Shared.Systems.<>c__DisplayClass_BuildRefCountMap/ProjectM.Shared.Systems.RunWithoutJobSystem_000000A8$BurstDirectCall.Pointer = iLPPMethodFunctionPointer
		    System.IntPtr pointer = ProjectM.Shared.Systems.StripEntityFromWorldSystem/ProjectM.Shared.Systems.<>c__DisplayClass_BuildRefCountMap/ProjectM.Shared.Systems.RunWithoutJobSystem_000000A8$BurstDirectCall.Pointer

		    if (pointer != 0)
		    endif
            

		    ProjectM.Shared.Systems.StripEntityFromWorldSystem/ProjectM.Shared.Systems.<>c__DisplayClass_BuildRefCountMap.RunWithoutJobSystem$BurstManaged(jobData) //(Void* jobData)
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.StripEntityFromWorldSystem/ProjectM.Shared.Systems.<>c__DisplayClass_BuildRefCountMap
	static System.Void RunWithoutJobSystem$BurstManaged(System.Void* jobData)

		jobData.Execute()
		return


