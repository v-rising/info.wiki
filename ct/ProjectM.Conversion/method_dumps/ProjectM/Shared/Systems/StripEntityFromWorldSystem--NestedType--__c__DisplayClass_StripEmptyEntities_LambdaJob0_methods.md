Type: <>c__DisplayClass_StripEmptyEntities_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.StripEntityFromWorldSystem/ProjectM.Shared.Systems.<>c__DisplayClass_StripEmptyEntities_LambdaJob0
	System.Void OriginalLambdaBody()
		ulong local3 = 0
		ulong local4 = 0
		ulong local5 = 0

		System.Int32 length = this.Length

		if (local5 < length)

		    Unity.Entities.EntityArchetype item = this.Item

		    [instruction error - managed method being called is null]

		    if (item != 0)
		        System.Int32 2 = 2

		        Unity.Collections.NativeArray`1<Unity.Entities.ComponentType> componentTypes = .GetComponentTypes()
		        ulong local14 = 0

		        while (local14 < )

		            System.Boolean boolean = .Contains()

		            if (boolean == False)
                        goto INSN_1836BBB77
                    endif

		            System.Boolean boolean2 = .Contains()

		            if (boolean2 == False)
                        goto INSN_1836BB99F
                    endif

		            [instruction error - managed method being called is null]

		            if (boolean2 == False)

		                [instruction error - managed method being called is null]

		                if (boolean2 == False)
                            goto INSN_1836BB9A7
                        endif
		                local14 += 1
		            endwhile
                    
		            goto INSN_1836BB9AE
                    
		            local14 += 1

		            INSN_1836BB99F:

		            INSN_1836BB9A7:
		            local14 += 1

		            INSN_1836BB9AE:

		            if (local17 == 0)
                        goto INSN_1836BBB77
                    endif

		            .Clear()

		            UnsafeChunkUtility.AppendChunksForArchetype()
		            ulong local25 = 0

		            System.Int32 length2 = .Length

		            if (local25 >= length2)
                        goto INSN_1836BBB46
                    endif

		            T item2 = .Item
		              = .

		            Unity.Collections.NativeArray`1<Unity.Entities.Entity> nativeArray = .GetNativeArray()
		            Unity.Collections.NativeHashSet`1<Unity.Entities.Entity> entitiesToCheckReferencesFor = this.entitiesToCheckReferencesFor

		            Unity.Collections.HashSetExtensions.UnionWith<Unity.Entities.Entity>()

		            if (local17 == 2)
                        goto INSN_1836BBB00
                    endif

		            if (local17 != 1)
                        goto INSN_1836BBB3E
                    endif
		            ulong local35 = 0

		            while (local35 < constant49)

		                .set_Item()

		                .set_Item()
		                local35 += 1
		            endwhile
                    
		            goto INSN_1836BBB32
                    
		            ulong local37 = 0

		            while (local37 < constant56)
		                ulong local38 = 0

		                .set_Item(local37, local38) //(TKey key, TValue value)
		                local37 += 1
		            endwhile
                    

		            INSN_1836BBB3E:
		            local25 += 1

		            INSN_1836BBB46:
		            local4 += 1

		            INSN_1836BBB77:
		            local4 += 1
		            throw new System.MissingMethodException()

		            if (local4 != 0)
                        goto INSN_1836BBC1B
                    endif

		            if (local4 == 0)
                        goto INSN_1836BBC00
                    endif
		            System.Int32 -1 = 4294967295
		        endif
                
		        local5 += 1
		    endif
            
		    return

		    INSN_1836BBC1B:



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.StripEntityFromWorldSystem/ProjectM.Shared.Systems.<>c__DisplayClass_StripEmptyEntities_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.Shared.Systems.StripEntityFromWorldSystem/<>c__DisplayClass7_0& displayClass)
		Unity.Entities.ComponentType linkedEntityGroupType = displayClass.linkedEntityGroupType
		this.linkedEntityGroupType = linkedEntityGroupType
		Unity.Entities.ComponentType staticHierarchyBufferType = displayClass.staticHierarchyBufferType
		this.allArchetypes = constant1
		this.staticHierarchyBufferType = staticHierarchyBufferType
		Unity.Collections.NativeHashSet`1<Unity.Entities.ComponentType> strippingCompatibleComponents = displayClass.strippingCompatibleComponents
		Unity.Entities.EntityManager entityManager = displayClass.entityManager
		this.entityManager = entityManager
		Unity.Entities.EntityTypeHandle entityTypeHandle = displayClass.entityTypeHandle
		this.strippingCompatibleComponents = strippingCompatibleComponents
		this.entityTypeHandle = entityTypeHandle
		Unity.Collections.NativeHashSet`1<Unity.Entities.ComponentType> blockingChildPointerComponents = displayClass.blockingChildPointerComponents
		this.blockingChildPointerComponents = blockingChildPointerComponents
		Unity.Collections.NativeList`1<Unity.Entities.ArchetypeChunk> tempChunkList = displayClass.tempChunkList
		this.tempChunkList = tempChunkList
		Unity.Collections.NativeHashSet`1<Unity.Entities.Entity> entitiesToCheckReferencesFor = displayClass.entitiesToCheckReferencesFor
		this.entitiesToCheckReferencesFor = entitiesToCheckReferencesFor
		Unity.Collections.NativeHashMap`2<Unity.Entities.Entity,System.Int32> allEntityRefCounters = displayClass.allEntityRefCounters
		this.allEntityRefCounters = allEntityRefCounters
		Unity.Collections.NativeHashMap`2<Unity.Entities.Entity,ProjectM.Shared.Systems.StripEntityFromWorldSystem/BlockingChildPointerComponents> blockedByPointersToChilds = displayClass.blockedByPointersToChilds
		this.blockedByPointersToChilds = blockedByPointersToChilds
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.StripEntityFromWorldSystem/ProjectM.Shared.Systems.<>c__DisplayClass_StripEmptyEntities_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.Shared.Systems.StripEntityFromWorldSystem/<>c__DisplayClass7_0& displayClass)
		Unity.Entities.ComponentType linkedEntityGroupType = this.linkedEntityGroupType
		displayClass.linkedEntityGroupType = linkedEntityGroupType
		Unity.Entities.ComponentType staticHierarchyBufferType = this.staticHierarchyBufferType
		displayClass.allArchetypes = constant1
		displayClass.staticHierarchyBufferType = staticHierarchyBufferType
		Unity.Collections.NativeHashSet`1<Unity.Entities.ComponentType> strippingCompatibleComponents = this.strippingCompatibleComponents
		Unity.Entities.EntityManager entityManager = this.entityManager
		displayClass.entityManager = entityManager
		Unity.Entities.EntityTypeHandle entityTypeHandle = this.entityTypeHandle
		displayClass.strippingCompatibleComponents = strippingCompatibleComponents
		displayClass.entityTypeHandle = entityTypeHandle
		Unity.Collections.NativeHashSet`1<Unity.Entities.ComponentType> blockingChildPointerComponents = this.blockingChildPointerComponents
		displayClass.blockingChildPointerComponents = blockingChildPointerComponents
		Unity.Collections.NativeList`1<Unity.Entities.ArchetypeChunk> tempChunkList = this.tempChunkList
		displayClass.tempChunkList = tempChunkList
		Unity.Collections.NativeHashSet`1<Unity.Entities.Entity> entitiesToCheckReferencesFor = this.entitiesToCheckReferencesFor
		displayClass.entitiesToCheckReferencesFor = entitiesToCheckReferencesFor
		Unity.Collections.NativeHashMap`2<Unity.Entities.Entity,System.Int32> allEntityRefCounters = this.allEntityRefCounters
		displayClass.allEntityRefCounters = allEntityRefCounters
		Unity.Collections.NativeHashMap`2<Unity.Entities.Entity,ProjectM.Shared.Systems.StripEntityFromWorldSystem/BlockingChildPointerComponents> blockedByPointersToChilds = this.blockedByPointersToChilds
		displayClass.blockedByPointersToChilds = blockedByPointersToChilds
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.StripEntityFromWorldSystem/ProjectM.Shared.Systems.<>c__DisplayClass_StripEmptyEntities_LambdaJob0
	System.Void Execute()



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.StripEntityFromWorldSystem/ProjectM.Shared.Systems.<>c__DisplayClass_StripEmptyEntities_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.Shared.Systems.StripEntityFromWorldSystem componentSystem, ProjectM.Shared.Systems.StripEntityFromWorldSystem/<>c__DisplayClass7_0& displayClass)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass7_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.StripEntityFromWorldSystem/ProjectM.Shared.Systems.<>c__DisplayClass_StripEmptyEntities_LambdaJob0
	static System.Void RunWithoutJobSystem(System.Void* jobData)
		ulong local1 = 0

		System.Boolean isEnabled = Unity.Burst.BurstCompiler.IsEnabled

		if (isEnabled != False)
		    System.IntPtr deferredCompilation = ProjectM.Shared.Systems.StripEntityFromWorldSystem/ProjectM.Shared.Systems.<>c__DisplayClass_StripEmptyEntities_LambdaJob0/ProjectM.Shared.Systems.RunWithoutJobSystem_00000099$BurstDirectCall.DeferredCompilation

		    System.Void* iLPPMethodFunctionPointer = Unity.Burst.BurstCompiler.GetILPPMethodFunctionPointer(deferredCompilation) //(IntPtr ilppMethod)
		    ProjectM.Shared.Systems.StripEntityFromWorldSystem/ProjectM.Shared.Systems.<>c__DisplayClass_StripEmptyEntities_LambdaJob0/ProjectM.Shared.Systems.RunWithoutJobSystem_00000099$BurstDirectCall.Pointer = iLPPMethodFunctionPointer
		    System.IntPtr pointer = ProjectM.Shared.Systems.StripEntityFromWorldSystem/ProjectM.Shared.Systems.<>c__DisplayClass_StripEmptyEntities_LambdaJob0/ProjectM.Shared.Systems.RunWithoutJobSystem_00000099$BurstDirectCall.Pointer

		    if (pointer != 0)
		    endif
            

		    ProjectM.Shared.Systems.StripEntityFromWorldSystem/ProjectM.Shared.Systems.<>c__DisplayClass_StripEmptyEntities_LambdaJob0.RunWithoutJobSystem$BurstManaged(jobData) //(Void* jobData)
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.StripEntityFromWorldSystem/ProjectM.Shared.Systems.<>c__DisplayClass_StripEmptyEntities_LambdaJob0
	static System.Void RunWithoutJobSystem$BurstManaged(System.Void* jobData)

		jobData.Execute()
		return


