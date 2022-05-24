Type: <>c__DisplayClass_UpdateCrittersHybrid


	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.CritterSystem/ProjectM.Hybrid.<>c__DisplayClass_UpdateCrittersHybrid
	System.Void OriginalLambdaBody(HybridCritterComponent hc, ProjectM.Hybrid.HybridModel& hm)
		ulong local3 = 0

		Unity.Entities.EntityManager entityManager = .EntityManager

		ProjectM.CritterData componentData = .GetComponentData<ProjectM.CritterData>(local3) //(Entity entity)
		System.Single rotationSpeed = componentData.RotationSpeed
		System.Single onAggroDuration = componentData.OnAggroDuration
		System.Single single = componentData.EscapePosition.z
		System.Single currentAggroTime = componentData.CurrentAggroTime
		System.Single single2 = componentData.EscapePosition.z

		if (single2 <= 7.006492321624085E-45)
		     += constant13
		    UnityEngine.Animator animator = hc.Animator
		    System.Int32 float_idleSpeedMultiplier = ProjectM.Hybrid.CritterConstants.float_idleSpeedMultiplier

		    animator.SetFloatID()
		endif
        
		return
		UnityEngine.Animator animator2 = hc.Animator
		System.Int64 local17 = 1
		System.Int32 bool_escape = ProjectM.Hybrid.CritterConstants.bool_escape

		animator2.SetBool(bool_escape, local17) //(Int32 id, Boolean value)

		Unity.Entities.EntityManager entityManager2 = .EntityManager

		.SetComponentData<ProjectM.CritterData>()
		  = animator2.
		System.Int32 float_onAggroSpeedMultiplier = ProjectM.Hybrid.CritterConstants.float_onAggroSpeedMultiplier
		  = animator2.
		System.Int32 float_additiveTurn = ProjectM.Hybrid.CritterConstants.float_additiveTurn

		[instruction error - managed method being called is null]
		  = animator2.
		System.Int32 float_runSpeedMultiplier = ProjectM.Hybrid.CritterConstants.float_runSpeedMultiplier
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.CritterSystem/ProjectM.Hybrid.<>c__DisplayClass_UpdateCrittersHybrid
	System.Void ReadFromDisplayClass(ProjectM.Hybrid.CritterSystem/<>c__DisplayClass16_0& displayClass)
		this.<>4__this = constant1



	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.CritterSystem/ProjectM.Hybrid.<>c__DisplayClass_UpdateCrittersHybrid
	System.Void WriteToDisplayClass(ProjectM.Hybrid.CritterSystem/<>c__DisplayClass16_0& displayClass)
		displayClass.<>4__this = constant1



	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.CritterSystem/ProjectM.Hybrid.<>c__DisplayClass_UpdateCrittersHybrid
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.Hybrid.CritterSystem/ProjectM.Hybrid.<>c__DisplayClass_UpdateCrittersHybrid/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		  = runtimes.
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.CritterSystem/ProjectM.Hybrid.<>c__DisplayClass_UpdateCrittersHybrid
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Hybrid.CritterSystem/ProjectM.Hybrid.<>c__DisplayClass_UpdateCrittersHybrid/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    HybridCritterComponent hybridCritterComponent = runtimes.For(local5) //(Int32 i)

		    ProjectM.Hybrid.HybridModel hybridModel = .For(local5) //(Int32 i)

		    this.OriginalLambdaBody(hybridCritterComponent, hybridModel) //(HybridCritterComponent hc, HybridModel& hm)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.CritterSystem/ProjectM.Hybrid.<>c__DisplayClass_UpdateCrittersHybrid
	System.Void ScheduleTimeInitialize(ProjectM.Hybrid.CritterSystem componentSystem, ProjectM.Hybrid.CritterSystem/<>c__DisplayClass16_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(CritterSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass16_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.CritterSystem/ProjectM.Hybrid.<>c__DisplayClass_UpdateCrittersHybrid
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Hybrid.CritterSystem/ProjectM.Hybrid.<>c__DisplayClass_UpdateCrittersHybrid <>c__DisplayClass_UpdateCrittersHybrid = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Hybrid.CritterSystem/ProjectM.Hybrid.<>c__DisplayClass_UpdateCrittersHybrid>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.Hybrid.CritterSystem/ProjectM.Hybrid.<>c__DisplayClass_UpdateCrittersHybrid>()
		return


