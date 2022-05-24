Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.BonfireSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, Unity.Entities.DynamicBuffer`1<ProjectM.InventoryBuffer>& inventoryBuffer, ProjectM.Bonfire& bonfire, ProjectM.BurnContainer& burnContainer, ProjectM.EditableTileModel& editableTileModel)
		ulong local6 = 0
		ulong local7 = 0

		if (Add == 0)
		    bonfire.IsActive = Add
		else

		    if (constant10 != 0)

		        [instruction error - managed method being called is null]

		        if (constant5 == 0)
		        endif
                

		        [instruction error - managed method being called is null]

		        if (constant5 != 0)
                    goto INSN_181CD637B
                endif

		        if (local7 <= 0x3F800000)
                    goto INSN_181CD637E
                endif

		        INSN_181CD637B:
		        ulong local10 = 0

		        INSN_181CD637E:
		        bonfire.Strength = local10
		        . = 0

		        if (constant15 != 0)
                    goto INSN_181CD6451
                endif
		    endif
            

		    if (Add == 0)
                goto INSN_181CD640B
            endif

		    if (Add != 0)
                goto INSN_181CD63FC
            endif

		    Unity.Collections.NativeArray`1<T> nativeArray = .AsNativeArray()

		    System.Int32 itemAmount = ProjectM.InventoryUtilities.GetItemAmount()

		    if (itemAmount <= 0)
                goto INSN_181CD63FC
            endif

		    .Add()

		    INSN_181CD63FC:

		    if (constant21 <= local7)
                goto INSN_181CD640B
            endif

		    INSN_181CD640B:
		    System.Single strength = bonfire.Strength

		    [instruction error - managed method being called is null]

		    if (itemAmount != 0)
                goto INSN_181CD6432
            endif

		    if (strength <= 0x3F800000)
                goto INSN_181CD6436
            endif

		    INSN_181CD6432:

		    INSN_181CD6436:

		    [instruction error - managed method being called is null]

		    if (itemAmount != 0)
                goto INSN_181CD6449
            endif

		    if (local7 <= 0x3F800000)
                goto INSN_181CD644C
            endif

		    INSN_181CD6449:
		    ulong local19 = 0

		    INSN_181CD644C:
		    bonfire.Strength = local19

		    INSN_181CD6451:
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.BonfireSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.BonfireSystem_Server/<>c__DisplayClass0_0& displayClass)
		Unity.Collections.NativeList`1<Unity.Entities.Entity> startBonfire = displayClass.startBonfire
		this.deltaTime = constant1
		this.startBonfire = startBonfire
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.BonfireSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.BonfireSystem_Server/<>c__DisplayClass0_0& displayClass)
		Unity.Collections.NativeList`1<Unity.Entities.Entity> startBonfire = this.startBonfire
		displayClass.deltaTime = constant1
		displayClass.startBonfire = startBonfire
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.BonfireSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.BonfireSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		  = runtimes.
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_IComponentData`1/Runtime<ProjectM.Bonfire> runtime_bonfire = runtimes.runtime_bonfire
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.BonfireSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.BonfireSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)
		ulong local3 = 0

		System.Int32 count = chunk.Count
		ulong local6 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local6) //(Int32 i)

		    Unity.Entities.DynamicBuffer`1<T> dynamicBuffer = .For()

		    ProjectM.Bonfire bonfire = .For(local6) //(Int32 i)

		    ProjectM.BurnContainer burnContainer = .For(local6) //(Int32 i)

		    ProjectM.EditableTileModel editableTileModel = .For(local6) //(Int32 i)
		    local6 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.BonfireSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.BonfireSystem_Server componentSystem, ProjectM.BonfireSystem_Server/<>c__DisplayClass0_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(BonfireSystem_Server componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass0_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.BonfireSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.BonfireSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/ProjectM.RunWithoutJobSystem_000002F4$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.BonfireSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.BonfireSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.BonfireSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.BonfireSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>()
		return


