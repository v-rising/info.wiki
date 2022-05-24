Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.RadialDamageDebuffSystem_Server/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.RadialDamageDebuff& radialDamageDebuff, ProjectM.Buff& buff, ProjectM.EntityCreator& entityCreator)
		ulong local5 = 0

		Unity.Entities.EntityManager entityManager = .EntityManager

		Unity.Transforms.Translation componentData = .GetComponentData<Unity.Transforms.Translation>(local5) //(Entity entity)
		  = componentData.
		ulong local8 = 0

		Unity.Entities.EntityManager entityManager2 = .EntityManager

		Unity.Transforms.Rotation componentData2 = .GetComponentData<Unity.Transforms.Rotation>(local8) //(Entity entity)
		ulong local11 = 0

		Unity.Entities.EntityManager entityManager3 = .EntityManager
		//UNKNOWN CLASS OFFSET READ HERE

		Unity.Transforms.Translation componentData3 = .GetComponentData<Unity.Transforms.Translation>(local11) //(Entity entity)
		  = componentData3.
		ulong local15 = 0

		[instruction error - managed method being called is null]

		if (Math == 0)
		endif
        

		[instruction error - managed method being called is null]
		ulong local18 = 0

		if (Math != 0)
            goto INSN_1806913ED
        endif

		if (local18 <= 0x3F800000)
            goto INSN_1806913F0
        endif

		INSN_1806913ED:

		INSN_1806913F0:

		Unity.Entities.EntityManager entityManager4 = .EntityManager

		System.Boolean boolean = .HasComponent<ProjectM.RadialDamageTarget>()

		if (boolean == False)
            goto INSN_1806916B7
        endif
		ulong local23 = 0

		Unity.Entities.EntityManager entityManager5 = .EntityManager

		ProjectM.UnitStats componentData4 = .GetComponentData<ProjectM.UnitStats>(local23) //(Entity entity)
		System.Int64 local26 = 3

		if (constant43 != 0)
            goto INSN_180691480
        endif

		Unity.Entities.EntityManager entityManager6 = .EntityManager

		ProjectM.ResistanceData componentData5 = .GetComponentData<ProjectM.ResistanceData>()
		ProjectM.MainDamageType damageType = radialDamageDebuff.DamageType

		if (damageType > 5)
            goto INSN_1806916B7
        endif
		local26 += constant54

		[instruction error - managed method being called is null]

		System.Single damageReductionVsFire = ProjectM.ResistanceHelper.GetDamageReductionVsFire()

		System.Single damageReductionVsHoly = ProjectM.ResistanceHelper.GetDamageReductionVsHoly()

		System.Single damageReductionVsSilver = ProjectM.ResistanceHelper.GetDamageReductionVsSilver()

		System.Single damageReductionVsGarlic = ProjectM.ResistanceHelper.GetDamageReductionVsGarlic()
		this.modifier = 0x3F800000

		INSN_1806916B7:
		System.Single local44 = local18 * this.modifier
		System.Single local45 = local44 * this.deltaTime
		radialDamageDebuff.DamageSum = local45
		System.Single damageIncrements = radialDamageDebuff.DamageIncrements
		EntityCommandBufferSafe healthCommandBuffer = this.healthCommandBuffer
		radialDamageDebuff.DamageSum = local45
		ProjectM.MainDamageType damageType2 = radialDamageDebuff.DamageType

		ProjectM.EntityTypeModifiers default = ProjectM.EntityTypeModifiers.Default
		System.Int32 local54 = damageType2.value__

		Unity.Entities.Entity entity = ProjectM.DealDamageEvent.CreateDealDamageEvent()

		.AssertEntitySpawnedWithinECB(entity) //(Entity entity)

		[instruction error - managed method being called is null]

		.AssertEntitySpawnedWithinECB(entity) //(Entity entity)

		[instruction error - managed method being called is null]
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.RadialDamageDebuffSystem_Server/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.Gameplay.Systems.RadialDamageDebuffSystem_Server/<>c__DisplayClass3_0& displayClass)
		this.<>4__this = constant1
		System.Single modifier = displayClass.modifier
		EntityCommandBufferSafe healthCommandBuffer = displayClass.healthCommandBuffer
		this.modifier = modifier
		System.Single deltaTime = displayClass.deltaTime
		this.healthCommandBuffer = healthCommandBuffer
		this.deltaTime = deltaTime
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.RadialDamageDebuffSystem_Server/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.Gameplay.Systems.RadialDamageDebuffSystem_Server/<>c__DisplayClass3_0& displayClass)
		displayClass.<>4__this = constant1
		System.Single modifier = this.modifier
		EntityCommandBufferSafe healthCommandBuffer = this.healthCommandBuffer
		displayClass.modifier = modifier
		System.Single deltaTime = this.deltaTime
		displayClass.healthCommandBuffer = healthCommandBuffer
		displayClass.deltaTime = deltaTime
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.RadialDamageDebuffSystem_Server/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.Gameplay.Systems.RadialDamageDebuffSystem_Server/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_IComponentData`1/Runtime<ProjectM.Buff> runtime_buff = runtimes.runtime_buff
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.RadialDamageDebuffSystem_Server/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Gameplay.Systems.RadialDamageDebuffSystem_Server/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.RadialDamageDebuff radialDamageDebuff = .For(local5) //(Int32 i)

		    ProjectM.Buff buff = .For(local5) //(Int32 i)

		    ProjectM.EntityCreator entityCreator = .For(local5) //(Int32 i)

		    .OriginalLambdaBody()
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.RadialDamageDebuffSystem_Server/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.Gameplay.Systems.RadialDamageDebuffSystem_Server componentSystem, ProjectM.Gameplay.Systems.RadialDamageDebuffSystem_Server/<>c__DisplayClass3_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(RadialDamageDebuffSystem_Server componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass3_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.RadialDamageDebuffSystem_Server/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Gameplay.Systems.RadialDamageDebuffSystem_Server/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Gameplay.Systems.RadialDamageDebuffSystem_Server/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.Gameplay.Systems.RadialDamageDebuffSystem_Server/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0>()
		return


