Type: <>c__DisplayClass_CreateModifyRotationDuringPostCast


	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityModifyRotationDuringCastSystem_Shared/ProjectM.<>c__DisplayClass_CreateModifyRotationDuringPostCast
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.AbilityCastFinishedEvent& castFinishedEvent)
		Unity.Entities.Entity ability = castFinishedEvent.Ability

		System.Boolean boolean = .HasComponent(ability) //(Entity entity)

		if (boolean != False)

		    System.Boolean boolean2 = .HasComponent()

		    if (boolean2 == False)
                goto INSN_181BD729C
            endif

		    T item = .Item
		      = .
		      = .
		      = .
		      = .
		      = .
		      = .
		      = .
		      = .

		    Unity.Entities.EntityManager entityManager = .EntityManager

		    System.Boolean boolean3 = .Exists(entity) //(Entity entity)

		    if (boolean3 != False)

		        ProjectM.Shared.DestroyUtility.Destroy()
		    endif
            

		    T item2 = .Item
		      = .
		      = .
		      = .
		      = .
		      = .
		      = .
		      = .
		      = .
		      = .
		      = .

		    T item3 = .Item
		      = .
		      = .
		      = .
		      = .

		    [instruction error - managed method being called is null]
		      = .
		    ulong local19 = 0

		    ..ctor()

		    Unity.Entities.Entity entity = .CreateEntity()

		    .AssertEntitySpawnedWithinECB(entity) //(Entity entity)

		    [instruction error - managed method being called is null]

		    .AssertEntitySpawnedWithinECB(entity) //(Entity entity)

		    [instruction error - managed method being called is null]

		    .AssertEntitySpawnedWithinECB(entity) //(Entity entity)

		    .AddComponent<ProjectM.Age>(entity) //(Entity e)
		    Unity.Entities.Entity ability2 = castFinishedEvent.Ability

		    System.Boolean boolean4 = .HasComponent(ability2) //(Entity entity)

		    if (boolean4 == False)
                goto INSN_181BD7197
            endif

		    T item4 = .Item

		    .AssertEntitySpawnedWithinECB(entity) //(Entity entity)

		    [instruction error - managed method being called is null]

		    INSN_181BD7197:

		    .AssertEntitySpawnedWithinECB(entity) //(Entity entity)

		    [instruction error - managed method being called is null]

		    .SetComponent<ProjectM.ModifyRotationDuringCast>()
		endif
        
		return

		INSN_181BD729C:
		System.Object[] local35 = new System.Object[4]

		if (local35 == 0)
            goto INSN_181BD72F5
        endif

		if (local35 == 0)
            goto INSN_181BD7452
        endif

		INSN_181BD72F5:
		local35[0] = local35
		  = castFinishedEvent.

		if (local35 == 0)
            goto INSN_181BD734B
        endif

		if (local35 == 0)
            goto INSN_181BD7472
        endif

		INSN_181BD734B:
		local35[1] = local35

		if (local35 == 0)
            goto INSN_181BD7399
        endif

		if (local35 == 0)
            goto INSN_181BD7492
        endif

		INSN_181BD7399:
		local35[2] = local35

		if (local35 == 0)
            goto INSN_181BD73EB
        endif

		if (local35 == 0)
            goto INSN_181BD74B2
        endif

		INSN_181BD73EB:
		local35[3] = local35

		System.String string = System.String.Format("CreateModifyRotationDuringPostCast Owner: {0}:{1} does not have an AbilityBar. Entity: {2}:{3}", local35) //(String format, Object[] args)

		UnityEngine.Debug.LogError(string) //(Object message)
		throw new System.NullReferenceException()

		INSN_181BD7452:

		INSN_181BD7472:

		INSN_181BD7492:

		INSN_181BD74B2:



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityModifyRotationDuringCastSystem_Shared/ProjectM.<>c__DisplayClass_CreateModifyRotationDuringPostCast
	System.Void ReadFromDisplayClass(ProjectM.AbilityModifyRotationDuringCastSystem_Shared/<>c__DisplayClass0_0& displayClass)
		this.<>4__this = constant1
		EntityCommandBufferSafe commandBuffer = displayClass.commandBuffer
		this.commandBuffer = commandBuffer
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityModifyRotationDuringCastSystem_Shared/ProjectM.<>c__DisplayClass_CreateModifyRotationDuringPostCast
	System.Void WriteToDisplayClass(ProjectM.AbilityModifyRotationDuringCastSystem_Shared/<>c__DisplayClass0_0& displayClass)
		displayClass.<>4__this = constant1
		EntityCommandBufferSafe commandBuffer = this.commandBuffer
		displayClass.commandBuffer = commandBuffer
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityModifyRotationDuringCastSystem_Shared/ProjectM.<>c__DisplayClass_CreateModifyRotationDuringPostCast
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0
		firstEntityIndex = chunkIndex

		ProjectM.AbilityModifyRotationDuringCastSystem_Shared/ProjectM.<>c__DisplayClass_CreateModifyRotationDuringPostCast/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteOnEntitiesInMethod()
		this._runtimes = local4

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityModifyRotationDuringCastSystem_Shared/ProjectM.<>c__DisplayClass_CreateModifyRotationDuringPostCast
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.AbilityModifyRotationDuringCastSystem_Shared/ProjectM.<>c__DisplayClass_CreateModifyRotationDuringPostCast/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.AbilityCastFinishedEvent abilityCastFinishedEvent = .For(local5) //(Int32 i)

		    this.OriginalLambdaBody()
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityModifyRotationDuringCastSystem_Shared/ProjectM.<>c__DisplayClass_CreateModifyRotationDuringPostCast
	System.Void ScheduleTimeInitialize(ProjectM.AbilityModifyRotationDuringCastSystem_Shared componentSystem, ProjectM.AbilityModifyRotationDuringCastSystem_Shared/<>c__DisplayClass0_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(AbilityModifyRotationDuringCastSystem_Shared componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass0_0& displayClass)

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.ModifyRotationDuringCast> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.ModifyRotationDuringCast>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		this._ComponentDataFromEntity_ModifyRotationDuringCast_0 = constant15
		this._ComponentDataFromEntity_ModifyRotationDuringCast_0.m_Cache = m_Cache

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.AbilityBar_Shared> componentDataFromEntity2 = .GetComponentDataFromEntity<ProjectM.AbilityBar_Shared>()
		Unity.Entities.LookupCache m_Cache2 = componentDataFromEntity2.m_Cache
		this._ComponentDataFromEntity_AbilityBar_Shared_1 = constant19
		this._ComponentDataFromEntity_AbilityBar_Shared_1.m_Cache = m_Cache2

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.TargetDirection> componentDataFromEntity3 = .GetComponentDataFromEntity<ProjectM.TargetDirection>()
		Unity.Entities.LookupCache m_Cache3 = componentDataFromEntity3.m_Cache
		this._ComponentDataFromEntity_TargetDirection_2 = constant23
		this._ComponentDataFromEntity_TargetDirection_2.m_Cache = m_Cache3

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.AbilityTarget> componentDataFromEntity4 = .GetComponentDataFromEntity<ProjectM.AbilityTarget>()
		Unity.Entities.LookupCache m_Cache4 = componentDataFromEntity4.m_Cache
		this._ComponentDataFromEntity_AbilityTarget_3 = constant25
		this._ComponentDataFromEntity_AbilityTarget_3.m_Cache = m_Cache4
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityModifyRotationDuringCastSystem_Shared/ProjectM.<>c__DisplayClass_CreateModifyRotationDuringPostCast
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.AbilityModifyRotationDuringCastSystem_Shared/ProjectM.<>c__DisplayClass_CreateModifyRotationDuringPostCast <>c__DisplayClass_CreateModifyRotationDuringPostCast = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.AbilityModifyRotationDuringCastSystem_Shared/ProjectM.<>c__DisplayClass_CreateModifyRotationDuringPostCast>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.AbilityModifyRotationDuringCastSystem_Shared/ProjectM.<>c__DisplayClass_CreateModifyRotationDuringPostCast>()
		return


