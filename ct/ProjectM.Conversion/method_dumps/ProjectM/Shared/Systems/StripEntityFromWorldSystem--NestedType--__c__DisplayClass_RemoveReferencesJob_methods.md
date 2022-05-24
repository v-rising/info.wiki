Type: <>c__DisplayClass_RemoveReferencesJob


	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.StripEntityFromWorldSystem/ProjectM.Shared.Systems.<>c__DisplayClass_RemoveReferencesJob
	System.Void OriginalLambdaBody()
		ulong local1 = 0
		ulong local2 = 0

		System.Int32 length = this.Length

		if (length > 0)

		    System.Int32 length2 = this.Length

		    if (length2 > 0)

		        Unity.Entities.Entity item = this.Item

		        System.Boolean boolean = .Add(item) //(T item)

		        System.Boolean boolean2 = .TryGetValue(item, local2) //(TKey key, TValue& item)

		        if (boolean2 != False)

		            System.Boolean boolean3 = .TryGetValue(local2, local2) //(TKey key, TValue& item)

		            if (boolean3 != False)

		                .set_Item(local2, local2) //(TKey key, TValue value)

		                if (local2 == 0)

		                    System.Boolean boolean4 = .TryGetValue(item, local2) //(TKey key, TValue& item)

		                    if (boolean4 != False)
		                    endif
                            

		                    this.Add(local2) //(T& value)
		                endif
                        
		                local2 += 1

		                System.Int32 length3 = this.Length
		            endif
                    

		            this.Clear()

		            System.Int32 length4 = .Length

		            if (length4 <= 0)
                        goto INSN_1836BB2D8
                    endif

		            T item2 = .Item
		              = .

		            System.Boolean boolean5 = .Contains()

		            if (boolean5 == False)
                        goto INSN_1836BB2BF
                    endif

		            .RemoveAtSwapBack(local2) //(Int32 index)

		            Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<Unity.Entities.LinkedEntityGroup>()

		            Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.StaticHierarchyBuffer>()

		            Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<ProjectM.DoorChildren>()

		            Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadOnly<ProjectM.EntityNameCollectionBuffer>()

		            if (local1 == this.publicEntityRefType)
                        goto INSN_1836BB2BF
                    endif

		            if (local1 == this.parentComponent)
                        goto INSN_1836BB2BF
                    endif

		            System.String string = System.String.Format("Non-implemented type {0} when stripping entities!", local21) //(String format, Object arg0)

		            UnityEngine.Debug.LogError(string) //(Object message)

		            Unity.Entities.DynamicBuffer`1<T> item3 = string.Item

		            System.Int32 length5 = string.Length

		            if (length5 <= 0)
                        goto INSN_1836BB2BF
                    endif

		            ProjectM.DoorChildren item4 = string.Item

		            [instruction error - managed method being called is null]

		            if (item4 != 0)
                        goto INSN_1836BAF21
                    endif
		            local2 += 1

		            System.Int32 length6 = item4.Length

		            INSN_1836BAF21:

		            item4.RemoveAt(local2) //(Int32 index)

		            Unity.Entities.DynamicBuffer`1<T> item5 = item4.Item

		            System.Int32 length7 = .Length

		            if (length7 <= 0)
                        goto INSN_1836BAFE0
                    endif

		            T item6 = .Item

		            [instruction error - managed method being called is null]

		            if (item6 != 0)
                        goto INSN_1836BAFD2
                    endif
		            local2 += 1

		            System.Int32 length8 = .Length

		            INSN_1836BAFD2:

		            .RemoveAt(local2) //(Int32 index)

		            INSN_1836BAFE0:

		            System.Int32 length9 = .Length

		            if (length9 != 0)
                        goto INSN_1836BB2BF
                    endif

		            .Add()

		            System.Boolean boolean6 = .TryGetValue()

		            if (boolean6 == False)
                        goto INSN_1836BB2BF
                    endif

		            if (local2 == 0)
                        goto INSN_1836BB2BF
                    endif

		            .set_Item()

		            if (local2 != 0)
                        goto INSN_1836BB2BF
                    endif

		            System.Boolean boolean7 = .TryGetValue()

		            if (boolean7 == False)
                        goto INSN_1836BB0FB
                    endif

		            INSN_1836BB0FB:

		            Unity.Entities.DynamicBuffer`1<T> item7 = .Item

		            System.Int32 length10 = .Length

		            if (length10 <= 0)
                        goto INSN_1836BB19E
                    endif

		            Unity.Entities.LinkedEntityGroup item8 = .Item

		            [instruction error - managed method being called is null]

		            if (item8 != 0)
                        goto INSN_1836BB190
                    endif
		            local2 += 1

		            System.Int32 length11 = .Length

		            INSN_1836BB190:

		            .RemoveAt(local2) //(Int32 index)

		            INSN_1836BB19E:

		            System.Int32 length12 = .Length

		            if (length12 != 1)
                        goto INSN_1836BB2BF
                    endif

		            .Add()

		            System.Boolean boolean8 = .TryGetValue()

		            if (boolean8 == False)
                        goto INSN_1836BB2BF
                    endif

		            if (local2 == 0)
                        goto INSN_1836BB2BF
                    endif

		            .set_Item()

		            if (local2 != 0)
                        goto INSN_1836BB2BF
                    endif

		            System.Boolean boolean9 = .TryGetValue()

		            if (boolean9 == False)
                        goto INSN_1836BB2AA
                    endif

		            INSN_1836BB2AA:

		            .Add()

		            INSN_1836BB2BF:
		            local2 += 1

		            System.Int32 length13 = .Length

		            INSN_1836BB2D8:

		            System.Int32 length14 = this.Length
		        endif
                
		        return



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.StripEntityFromWorldSystem/ProjectM.Shared.Systems.<>c__DisplayClass_RemoveReferencesJob
	System.Void ReadFromDisplayClass(ProjectM.Shared.Systems.StripEntityFromWorldSystem/<>c__DisplayClass8_0& displayClass)
		Unity.Collections.NativeList`1<Unity.Entities.Entity> newRemovableEntities = displayClass.newRemovableEntities
		System.Int32 removedRefCount = displayClass.removedRefCount
		this.removedRefCount = removedRefCount
		Unity.Entities.ComponentType publicEntityRefType = displayClass.publicEntityRefType
		this.newRemovableEntities = newRemovableEntities
		this.publicEntityRefType = publicEntityRefType
		Unity.Collections.NativeHashSet`1<Unity.Entities.Entity> removableEntitiesHashSet = displayClass.removableEntitiesHashSet
		Unity.Entities.ComponentType parentComponent = displayClass.parentComponent
		this.parentComponent = parentComponent
		this.removableEntitiesHashSet = removableEntitiesHashSet
		Unity.Collections.NativeHashMap`2<Unity.Entities.Entity,Unity.Entities.Entity> childToParent = displayClass.childToParent
		this.childToParent = childToParent
		Unity.Collections.NativeHashMap`2<Unity.Entities.Entity,System.Int32> blockingRefCounts = displayClass.blockingRefCounts
		this.blockingRefCounts = blockingRefCounts
		Unity.Collections.NativeHashMap`2<Unity.Entities.Entity,ProjectM.Shared.Systems.StripEntityFromWorldSystem/BlockingChildPointerComponents> blockedByPointersToChilds = displayClass.blockedByPointersToChilds
		this.blockedByPointersToChilds = blockedByPointersToChilds
		this.allEntityReferences = constant1
		Unity.Collections.NativeList`1<Unity.Entities.Entity> linkedEntityGroupsToRemove = displayClass.linkedEntityGroupsToRemove
		this.linkedEntityGroupsToRemove = linkedEntityGroupsToRemove
		Unity.Collections.NativeList`1<Unity.Entities.Entity> staticHierarchiesToRemove = displayClass.staticHierarchiesToRemove
		this.staticHierarchiesToRemove = staticHierarchiesToRemove
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.StripEntityFromWorldSystem/ProjectM.Shared.Systems.<>c__DisplayClass_RemoveReferencesJob
	System.Void WriteToDisplayClass(ProjectM.Shared.Systems.StripEntityFromWorldSystem/<>c__DisplayClass8_0& displayClass)
		System.Int32 removedRefCount = this.removedRefCount
		displayClass.removedRefCount = removedRefCount
		Unity.Entities.ComponentType publicEntityRefType = this.publicEntityRefType
		displayClass.newRemovableEntities = constant1
		displayClass.publicEntityRefType = publicEntityRefType
		Unity.Collections.NativeHashSet`1<Unity.Entities.Entity> removableEntitiesHashSet = this.removableEntitiesHashSet
		Unity.Entities.ComponentType parentComponent = this.parentComponent
		displayClass.parentComponent = parentComponent
		displayClass.removableEntitiesHashSet = removableEntitiesHashSet
		Unity.Collections.NativeHashMap`2<Unity.Entities.Entity,Unity.Entities.Entity> childToParent = this.childToParent
		displayClass.childToParent = childToParent
		Unity.Collections.NativeHashMap`2<Unity.Entities.Entity,System.Int32> blockingRefCounts = this.blockingRefCounts
		displayClass.blockingRefCounts = blockingRefCounts
		Unity.Collections.NativeHashMap`2<Unity.Entities.Entity,ProjectM.Shared.Systems.StripEntityFromWorldSystem/BlockingChildPointerComponents> blockedByPointersToChilds = this.blockedByPointersToChilds
		displayClass.blockedByPointersToChilds = blockedByPointersToChilds
		Unity.Collections.NativeList`1<ProjectM.SLSEntityRemapping/EntityReference> allEntityReferences = this.allEntityReferences
		displayClass.allEntityReferences = allEntityReferences
		Unity.Collections.NativeList`1<Unity.Entities.Entity> linkedEntityGroupsToRemove = this.linkedEntityGroupsToRemove
		displayClass.linkedEntityGroupsToRemove = linkedEntityGroupsToRemove
		Unity.Collections.NativeList`1<Unity.Entities.Entity> staticHierarchiesToRemove = this.staticHierarchiesToRemove
		displayClass.staticHierarchiesToRemove = staticHierarchiesToRemove
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.StripEntityFromWorldSystem/ProjectM.Shared.Systems.<>c__DisplayClass_RemoveReferencesJob
	System.Void Execute()



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.StripEntityFromWorldSystem/ProjectM.Shared.Systems.<>c__DisplayClass_RemoveReferencesJob
	System.Void ScheduleTimeInitialize(ProjectM.Shared.Systems.StripEntityFromWorldSystem componentSystem, ProjectM.Shared.Systems.StripEntityFromWorldSystem/<>c__DisplayClass8_0& displayClass)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass8_0& displayClass)

		Unity.Entities.BufferFromEntity`1<Unity.Entities.LinkedEntityGroup> bufferFromEntity = .GetBufferFromEntity<Unity.Entities.LinkedEntityGroup>()
		  = bufferFromEntity.
		this._BufferFromEntity_LinkedEntityGroup_0 = constant11
		this. = 

		Unity.Entities.BufferFromEntity`1<ProjectM.StaticHierarchyBuffer> bufferFromEntity2 = .GetBufferFromEntity<ProjectM.StaticHierarchyBuffer>()
		  = bufferFromEntity2.
		this._BufferFromEntity_StaticHierarchyBuffer_1 = constant14
		this. = 

		Unity.Entities.BufferFromEntity`1<ProjectM.DoorChildren> bufferFromEntity3 = .GetBufferFromEntity<ProjectM.DoorChildren>()
		  = bufferFromEntity3.
		this._BufferFromEntity_DoorChildren_2 = constant16
		this. = 
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.StripEntityFromWorldSystem/ProjectM.Shared.Systems.<>c__DisplayClass_RemoveReferencesJob
	static System.Void RunWithoutJobSystem(System.Void* jobData)
		ulong local1 = 0

		System.Boolean isEnabled = Unity.Burst.BurstCompiler.IsEnabled

		if (isEnabled != False)
		    System.IntPtr deferredCompilation = ProjectM.Shared.Systems.StripEntityFromWorldSystem/ProjectM.Shared.Systems.<>c__DisplayClass_RemoveReferencesJob/ProjectM.Shared.Systems.RunWithoutJobSystem_000000B7$BurstDirectCall.DeferredCompilation

		    System.Void* iLPPMethodFunctionPointer = Unity.Burst.BurstCompiler.GetILPPMethodFunctionPointer(deferredCompilation) //(IntPtr ilppMethod)
		    ProjectM.Shared.Systems.StripEntityFromWorldSystem/ProjectM.Shared.Systems.<>c__DisplayClass_RemoveReferencesJob/ProjectM.Shared.Systems.RunWithoutJobSystem_000000B7$BurstDirectCall.Pointer = iLPPMethodFunctionPointer
		    System.IntPtr pointer = ProjectM.Shared.Systems.StripEntityFromWorldSystem/ProjectM.Shared.Systems.<>c__DisplayClass_RemoveReferencesJob/ProjectM.Shared.Systems.RunWithoutJobSystem_000000B7$BurstDirectCall.Pointer

		    if (pointer != 0)
		    endif
            

		    ProjectM.Shared.Systems.StripEntityFromWorldSystem/ProjectM.Shared.Systems.<>c__DisplayClass_RemoveReferencesJob.RunWithoutJobSystem$BurstManaged(jobData) //(Void* jobData)
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.StripEntityFromWorldSystem/ProjectM.Shared.Systems.<>c__DisplayClass_RemoveReferencesJob
	static System.Void RunWithoutJobSystem$BurstManaged(System.Void* jobData)

		jobData.Execute()
		return


