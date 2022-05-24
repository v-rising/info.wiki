Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.BloodQualitySpawnSystem/ProjectM.Shared.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, Unity.Entities.DynamicBuffer`1<ProjectM.RandomBloodTypeBuffer> randomBloodTypeBuffer, ProjectM.BloodConsumeSource& bloodConsumeSource, ProjectM.UnitLevel& unitLevel)
		ulong local5 = 0
		ulong local6 = 0

		if (local6 > bloodConsumeSource.BloodQuality)
		    this.randomHelper = constant7
		    ProjectM.CurveCollection curveDataMap = this.curveDataMap

		    System.Single single = .Evaluate()
		    ulong local12 = 0

		    System.Single single2 = UnityEngine.Mathf.Max(local12, single) //(Single a, Single b)

		    System.Single single3 = UnityEngine.Mathf.Min(single2, 100) //(Single a, Single b)
		    bloodConsumeSource.BloodQuality = single3
		endif
        

		System.Int32 length = randomBloodTypeBuffer.Length

		if (length <= 0)
            goto INSN_180FA6136
        endif

		System.Int32 length2 = randomBloodTypeBuffer.Length
		this.randomHelper = constant13

		ProjectM.RandomBloodTypeBuffer item = randomBloodTypeBuffer.Item
		bloodConsumeSource.UnitBloodType = item

		INSN_180FA6136:
		ProjectM.Shared.Systems.BloodQualitySpawnSystem <>4__this = this.<>4__this

		Unity.Entities.EntityManager entityManager = <>4__this.EntityManager

		System.Boolean boolean = .HasComponent<ProjectM.VBloodUnit>(entity) //(Entity entity)

		if (boolean != False)
            goto INSN_180FA61C8
        endif
		System.Single bloodQuality = bloodConsumeSource.BloodQuality

		INSN_180FA61C8:
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.BloodQualitySpawnSystem/ProjectM.Shared.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.Shared.Systems.BloodQualitySpawnSystem/<>c__DisplayClass2_0& displayClass)
		ProjectM.CurveCollection curveDataMap = displayClass.curveDataMap
		ProjectM.Shared.Systems.BloodQualitySpawnSystem <>4__this = displayClass.<>4__this
		this.curveDataMap = curveDataMap
		this.randomHelper = constant1
		this.<>4__this = <>4__this



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.BloodQualitySpawnSystem/ProjectM.Shared.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.Shared.Systems.BloodQualitySpawnSystem/<>c__DisplayClass2_0& displayClass)
		ProjectM.CurveCollection curveDataMap = this.curveDataMap
		displayClass.randomHelper = constant1
		displayClass.curveDataMap = curveDataMap
		ProjectM.Shared.Systems.BloodQualitySpawnSystem <>4__this = this.<>4__this
		displayClass.<>4__this = <>4__this



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.BloodQualitySpawnSystem/ProjectM.Shared.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.Shared.Systems.BloodQualitySpawnSystem/ProjectM.Shared.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		  = runtimes.
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_IComponentData`1/Runtime<ProjectM.BloodConsumeSource> runtime_bloodConsumeSource = runtimes.runtime_bloodConsumeSource
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.BloodQualitySpawnSystem/ProjectM.Shared.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Shared.Systems.BloodQualitySpawnSystem/ProjectM.Shared.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    Unity.Entities.DynamicBuffer`1<T> dynamicBuffer = .For()

		    ProjectM.BloodConsumeSource bloodConsumeSource = .For(local5) //(Int32 i)

		    ProjectM.UnitLevel unitLevel = .For(local5) //(Int32 i)

		    .OriginalLambdaBody()
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.BloodQualitySpawnSystem/ProjectM.Shared.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.Shared.Systems.BloodQualitySpawnSystem componentSystem, ProjectM.Shared.Systems.BloodQualitySpawnSystem/<>c__DisplayClass2_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(BloodQualitySpawnSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass2_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.BloodQualitySpawnSystem/ProjectM.Shared.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Shared.Systems.BloodQualitySpawnSystem/ProjectM.Shared.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Shared.Systems.BloodQualitySpawnSystem/ProjectM.Shared.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.Shared.Systems.BloodQualitySpawnSystem/ProjectM.Shared.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0>()
		return


